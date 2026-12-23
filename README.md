# blood-mcp

A [Model Context Protocol](https://modelcontextprotocol.io) server library for
[Blood](https://github.com/anomalyco/blood). It implements the
[2025-11-25 revision](https://modelcontextprotocol.io/specification/2025-11-25) over stdio and
Streamable HTTP.

> Blood is pre-alpha, and so is this library.

The official MCP conformance kit (`@modelcontextprotocol/conformance` 0.1.16) passes every
2025-11-25 server scenario: 39 checks, plus the 3 in `server-sse-polling`, with no expected
failures. The official Python SDK client (`mcp` 1.30.0) also works against it. Both run inside
`blood test`; see [Testing](#testing).

## A server

A server is a set of layers: one each for `mcp.Tools`, `mcp.Resources`, `mcp.Prompts` and
`mcp.Completions`, plus `mcp.Sessions.Memory` for session state. A feature you don't offer
gets its `.None` layer. The server advertises a capability when its list isn't empty.

```blood
@derive(std.Json)
priv struct GreetArgs { name: str }

priv layer GreeterTools: mcp.Tools {
    fn list() -> Vec<mcp.Tool> {
        [mcp.Tool {
            name: "greet",
            description: .Some("Says hello"),
            input_schema: "{\"type\":\"object\",\"properties\":{\"name\":{\"type\":\"string\"}},\"required\":[\"name\"]}",
        }]
    }
    fn call(_ctx: mcp.Ctx, name: str, args: std.json.Value) -> mcp.CallToolResult fails { mcp.ToolError, mcp.RpcError } {
        match name {
            "greet" => {
                let a = mcp.decode_args<GreetArgs>(args)?
                if a.name.is_empty() { fail mcp.ToolError { message: "name is empty" } }
                mcp.CallToolResult.text("Hello, ${a.name}!")
            },
            _ => fail mcp.RpcError.not_found("tool ${name}"),
        }
    }
}

pub fn main() -> u8 {
    provide { std.sys.Host, std.tasks.Tasks = std.tasks.PoolTasks, mcp.Sessions.Memory, GreeterTools, mcp.Resources.None, mcp.Prompts.None, mcp.Completions.None } {
        mcp.serve_stdio(mcp.Server { info: mcp.Implementation { name: "greeter", version: "1.0.0" } }, 4)
    }
    0
}
```

A tool fails in one of two ways:

- `mcp.ToolError` means the tool ran and failed. The client gets a result with `isError: true`,
  so the model can read the message.
- `mcp.RpcError` is a protocol error: an unknown tool, or arguments that don't fit.
  `mcp.decode_args<T>` fails with `INVALID_PARAMS` when the arguments don't decode as `T`.

## Streamable HTTP

```blood
let listener = mcp.listen_local(3000)?
mcp.serve_http(server, mcp.HttpConfig {}, listener)
```

`serve_http` runs until its task scope is cancelled. It serves `config.workers` connections at
a time (default 16), and each open SSE stream holds one. How it answers:

- A `tools/call`, `prompts/get` or `resources/read` gets an SSE stream. The stream starts with
  a priming event (an id and a `retry`), carries the handler's messages, and ends with the
  response. Other requests get a JSON response.
- Notifications and client responses get `202 Accepted`.
- `initialize` creates a session and returns its id in `Mcp-Session-Id`. Later requests
  without a session id get `400`, and an unknown session gets `404`.
- `GET` opens the session's standalone SSE stream. With `Last-Event-ID`, it resumes a stream
  instead and replays what the client missed.
- `DELETE` ends the session.
- An unsupported `MCP-Protocol-Version` gets `400`.

| `HttpConfig` field | Default | Meaning |
|---|---|---|
| `path` | `"/mcp"` | The MCP endpoint. |
| `workers` | `16` | Connections served at once. |
| `allowed_hosts` | `[]` | Hosts the `Host` and `Origin` headers may name. Empty allows only `localhost`, `127.0.0.1` and `[::1]`. |
| `idle_ms` | `30000` | How long an idle keep-alive connection stays open. |
| `max_body` | 4 MiB | The largest request body. |
| `retry_ms` | `500` | The `retry` a stream asks clients to wait before reconnecting. |

`listen_local` binds `127.0.0.1` only. A request whose `Host` or `Origin` names a host not in
`allowed_hosts` gets `403`, which protects a local server from DNS rebinding.

## While a request runs

Each handler gets an `mcp.Ctx`. Pass it on to send messages on the request's stream. The layer
then `needs { mcp.Sessions }` (and `std.sys.Clock` for the ones that wait).

| Call | What it sends |
|---|---|
| `mcp.log(ctx, .Info, "text")` | `notifications/message`, unless the client's `logging/setLevel` filters it out |
| `mcp.progress(ctx, done, total, "text")` | `notifications/progress`, only when the request carried a `progressToken` |
| `mcp.sample_text(ctx, prompt, max_tokens)` | `sampling/createMessage`, then waits for the reply's text |
| `mcp.elicit(ctx, message, schema)` | `elicitation/create`, then waits for `mcp.Elicited { action, content }` |
| `mcp.request(ctx, method, params, timeout_ms)` | Any request to the client, then waits for its result |
| `mcp.close_connection(ctx)` | Closes the HTTP connection without ending the stream (SEP-1699). The client reconnects with `Last-Event-ID`. |
| `mcp.resource_updated(uri)` | `notifications/resources/updated` to subscribed sessions' standalone streams |

`sample_text` and `elicit` fail with `ToolError` when the client didn't declare the capability.

```blood
priv layer SlowTools: mcp.Tools needs { mcp.Sessions, std.sys.Clock } {
    fn list() -> Vec<mcp.Tool> { [mcp.Tool { name: "count", description: .Some("Counts to three") }] }
    fn call(ctx: mcp.Ctx, _name: str, _args: std.json.Value) -> mcp.CallToolResult fails { mcp.ToolError, mcp.RpcError } {
        mcp.log(ctx, .Info, "counting")
        for i in 1..=3u64 {
            mcp.progress(ctx, i, 3, "step ${i}")
            std.sys.Clock.sleep(std.time.millis(10))
        }
        mcp.CallToolResult.text("done")
    }
}
```

## Resources, prompts and completions

```blood
priv layer Docs: mcp.Resources {
    fn list() -> Vec<mcp.Resource> {
        [mcp.Resource { uri: "docs://readme", name: "README", mime_type: .Some("text/markdown") }]
    }
    fn templates() -> Vec<mcp.ResourceTemplate> { [] }
    fn read(_ctx: mcp.Ctx, uri: str) -> Vec<mcp.ResourceContents> fails { mcp.RpcError } {
        if uri != "docs://readme" { fail mcp.RpcError { code: mcp.RESOURCE_NOT_FOUND, message: "no ${uri}" } }
        [mcp.ResourceContents { uri: uri.clone(), mime_type: .Some("text/markdown"), text: .Some("# Hello") }]
    }
}
```

`mcp.Prompts` has `list` and `get(ctx, name, args)`, which returns `mcp.GetPromptResult`.
`mcp.Completions` has `complete(req)`, which returns `mcp.Completion`. The conformance fixtures
in `conformance_fixtures_tests.blood` implement all four services.

## stdio

`mcp.serve_stdio(server, workers)` reads one message per line from standard input until it
ends. Requests run on up to `workers` tasks, so a handler waiting on the client (for sampling,
say) doesn't stop the server from reading the reply. Nothing else may write to standard
output; log to standard error.

## Not yet

- The 2026-07-28 revision (`server/discover`, stateless requests, multi-round tool calls).
- A client.
- Authorization.
- The Tasks, Events and Skills extensions.
- Cancellation: a cancelled request runs to the end.
- `listChanged` notifications and pagination: lists are returned whole.
- Typed tools derived from a Blood `service`. For now, input schemas are JSON text and
  arguments decode with `mcp.decode_args<T>`.

## Testing

```sh
blood test     # unit tests, plus Docker-backed tests when a daemon answers
blood check && blood lint
```

| File | Covers |
|---|---|
| `dispatch_tests.blood` | Parsing, every method, errors, logging levels, progress, a server-to-client request round trip |
| `http_transport_tests.blood` | Status codes and headers over a real socket |
| `stdio_transport_tests.blood` | stdio, including a sampling round trip |
| `readme_tests.blood` | The examples in this README |
| `conformance_tests.blood` | The official conformance kit in Docker (all 2025-11-25 scenarios, then `server-sse-polling` alone) |
| `python_sdk_tests.blood` | The Python SDK client in Docker |

The Docker-backed tests use
[blood-testcontainers](https://github.com/jamesward/blood-testcontainers). They run the kit and
the Python client on the host network, so these clients reach the server at a real `localhost`
URL. The first run builds the images `blood-mcp-conformance:0.1.16` and
`blood-mcp-python-sdk:1.30.0`. Without a Docker daemon, these tests return early and pass.
