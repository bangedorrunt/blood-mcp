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

The easiest way to get the `mcp.Tools` layer is to derive it from a service:

```blood
@derive(mcp.ToolService)
pub shareable service readme.Greeter {
    /// Says hello.
    fn greet(name: str, excited: Option<bool>) -> str fails { mcp.ToolError };
}

pub layer readme.Greeter.Live: readme.Greeter {
    fn greet(name: str, excited: Option<bool>) -> str fails { mcp.ToolError } {
        if name.is_empty() { fail mcp.ToolError { message: "name is empty" } }
        if excited ?? false { "Hello, ${name}!" } else { "Hello, ${name}." }
    }
}

pub fn main() -> u8 {
    provide { std.sys.Host, std.tasks.Tasks = std.tasks.PoolTasks, mcp.Sessions.Memory, readme.Greeter.Live, readme.Greeter.Tools, mcp.Resources.None, mcp.Prompts.None, mcp.Completions.None } {
        mcp.serve_stdio(mcp.Server { info: mcp.Implementation { name: "greeter", version: "1.0.0" } }, 4)
    }
    0
}
```

`@derive(mcp.ToolService)` writes `layer readme.Greeter.Tools: mcp.Tools needs { readme.Greeter }`.
The service stays an ordinary Blood service: other code calls it directly, and a test can
provide a different layer for it. Each operation becomes a tool:

- **Name and description:** the operation's name and its doc comment.
- **Input schema:** built from the parameters' types:

  | Blood type | JSON Schema |
  |---|---|
  | `str` | `string` |
  | `bool` | `boolean` |
  | unsigned integers | `integer` with `minimum: 0` |
  | signed integers | `integer` |
  | `f32`, `f64` | `number` |
  | `Vec<T>` | `array` of `T` |
  | `Map<str, V>` | `object` whose values are `V` |
  | `std.json.Value` | any value |
  | a struct | `object` with one property per public field |
  | an enum without fields | `string` with an `enum` of the variant names |

  An `Option<T>` parameter or field is optional and also accepts `null`; everything else is
  required. A parameter of type `mcp.Ctx` isn't an argument: it receives the request's context
  (see [While a request runs](#while-a-request-runs)).
- **Arguments:** each one decodes with `std.Json`. A missing or mistyped argument is an
  `INVALID_PARAMS` protocol error, and so is an unknown tool name.
- **Result:** depends on the return type:

  | Return type | Result |
  |---|---|
  | `str` | Text content |
  | `mcp.CallToolResult` | Returned as is |
  | `()` | An empty result |
  | a struct | `structuredContent`, an `outputSchema` from the struct, and the same JSON as text |
  | any other `std.Json` type | Its JSON as text |

- **Failures:** an operation may fail only `mcp.ToolError` (the tool ran and failed; the client
  gets `isError: true` and the message) and `mcp.RpcError` (a protocol error). The deriver
  refuses any other failure type.

The deriver can't read `@std.Json(rename: ...)` and `rename_all`, so a schema names fields as
they're declared. A type that renames its keys gets a schema that doesn't match its JSON. It
also can't read doc comments on struct fields, so field schemas have no `description`. Enums
whose variants carry fields have no schema and are refused. When you need any of these, write
the `mcp.Tools` layer by hand.

### Writing the tools layer by hand

A hand-written `mcp.Tools` layer controls the schemas and the dispatch:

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
```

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

## Limitations

### SSE streams

- **Every open stream holds a worker.** A `tools/call`, `prompts/get` or `resources/read`
  holds its connection's worker until the handler returns. So does a standalone `GET` stream
  for as long as the client keeps it open, and a resumed stream until it ends. With the default
  `workers: 16`, 16 slow tool calls or open `GET` streams stop the server from accepting new
  connections, which then wait in the listen backlog. Raise `HttpConfig.workers` for servers
  with long calls or many listening clients.
- **Stream messages stay in memory.**
  - A request's stream keeps its messages until they're delivered. If the connection dropped
    (or the handler called `mcp.close_connection`), they wait for a client to resume with
    `Last-Event-ID`, or for the session to end.
  - A standalone `GET` stream keeps every message sent on it for as long as it's open.
  - Sessions never expire, so a client that never sends `DELETE` leaves its session and its
    streams behind until the server stops.
- **A standalone stream can't be resumed.** It's dropped when its connection closes. A
  `Last-Event-ID` naming it gets `404`, and what was sent while no client listened is lost.
- **No standalone stream means no notification.** A message that isn't part of a request,
  such as `mcp.resource_updated`, goes only to the session's standalone stream. When none is
  open, the message is dropped.
- **Waiting is polling.** A resumed stream checks for new messages every 10 ms. A handler
  waiting on the client (`mcp.request`, `mcp.sample_text`, `mcp.elicit`) checks for the reply
  every 5 ms.
- **Writes to one socket aren't serialized.** On a standalone stream, the 15-second keep-alive
  comment and a notification from another task could interleave on the wire. Request streams
  are written by one task and aren't affected.
- **The HTTP subset is small.** HTTP/1.1 only, with no TLS. Request bodies need a
  `Content-Length`; a chunked request gets `411`.

### Cancellation

- **`notifications/cancelled` is ignored.** The handler runs to the end, and its response is
  still sent. The spec says a receiver SHOULD NOT respond to a cancelled request.
- **A request to the client doesn't stop early.** `mcp.request`, `mcp.sample_text` and
  `mcp.elicit` wait for their full timeout (60 s by default) even when the client has gone
  away or cancelled the request.
- **A dropped connection doesn't cancel.** This follows the spec: disconnection isn't
  cancellation. The handler finishes, and its messages wait for a resume.
- **Stopping the server isn't immediate.** Cancelling the task scope of `serve_http` stops
  accepting connections and ends idle and streaming connections within about a second. A
  handler that's running continues until it next sleeps, waits on a socket or returns.

## Not yet

- The 2026-07-28 revision (`server/discover`, stateless requests, multi-round tool calls).
- A client.
- Authorization.
- The Tasks, Events and Skills extensions.
- `listChanged` notifications and pagination: lists are returned whole.
- Derived resources and prompts: their layers are written by hand.

## Testing

```sh
blood test     # unit tests, plus Docker-backed tests when a daemon answers
blood check && blood lint
```

| File | Covers |
|---|---|
| `dispatch_tests.blood` | Parsing, every method, errors, logging levels, progress, a server-to-client request round trip |
| `derive_tools_tests.blood` | `@derive(mcp.ToolService)`: schemas, argument decoding, results, failures, `mcp.Ctx` |
| `http_transport_tests.blood` | Status codes and headers over a real socket |
| `stdio_transport_tests.blood` | stdio, including a sampling round trip |
| `readme_tests.blood` | The examples in this README |
| `conformance_tests.blood` | The official conformance kit in Docker (all 2025-11-25 scenarios, then `server-sse-polling` alone) |
| `python_sdk_tests.blood` | The Python SDK client in Docker, against the fixtures and a derived service (the SDK checks structured content against the output schema) |

The Docker-backed tests use
[blood-testcontainers](https://github.com/jamesward/blood-testcontainers). They run the kit and
the Python client on the host network, so these clients reach the server at a real `localhost`
URL. The first run builds the images `blood-mcp-conformance:0.1.16` and
`blood-mcp-python-sdk:1.30.0`. Without a Docker daemon, these tests return early and pass.
