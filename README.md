# blood-mcp

A [Model Context Protocol](https://modelcontextprotocol.io) server and client library for
[Blood](https://github.com/anomalyco/blood). It implements the
[2025-11-25](https://modelcontextprotocol.io/specification/2025-11-25) and
[2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28) revisions, over stdio
and Streamable HTTP, the Tasks, Skills and MCP Apps extensions, and authorization on both sides.

> Blood is pre-alpha, and so is this library.

One server answers both revisions on the same endpoint, and the client negotiates whichever
the server speaks. What the official conformance kit (`@modelcontextprotocol/conformance`)
says, with no expected failures:

| Kit | Graded | Result |
|---|---|---|
| 0.1.16 | Every 2025-11-25 server scenario, then `server-sse-polling` | All pass |
| 0.2.0-alpha.12 | `--requirements 2026-07-28` (every scenario the revision requires) | All pass |
| 0.2.0-alpha.12 | The Tasks scenarios (`tasks-*`) on 2026-07-28 | All pass |
| 0.2.0-alpha.12 | The Skills server scenarios (`sep-2640-skills-*`) on both revisions | All pass |
| 0.2.0-alpha.12 | The client scenarios on every revision they're listed for, authorization and Skills included | All pass |

The official SDKs interoperate both ways, their clients against this server and this client
against their servers: the Python SDK (`mcp` 1.30.0) on 2025-11-25, and the TypeScript SDK v2
(`@modelcontextprotocol/client` and `/server` 2.6.0) on both revisions, multi-round input
and Skills included: its skills client verifies every file this server publishes, and this
client loads and verifies its skill catalog. An MCP Apps host built on it
(`@modelcontextprotocol/ext-apps` 2.2.0) reads this server's views and checks their metadata
with the extension's own schemas. All of this runs
inside `blood test`; see [Testing](#testing).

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
    provide { std.sys.Host, std.tasks.Tasks = std.tasks.PoolTasks, mcp.Sessions.Memory, readme.Greeter.Live, readme.Greeter.Tools, mcp.Resources.None, mcp.Prompts.None, mcp.Completions.None, mcp.Events.None, mcp.Webhooks.None } {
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

A struct field's doc comment becomes its `description`. The deriver can't read
`@std.Json(rename: ...)` and `rename_all`, so a schema names fields as they're declared, and a
type that renames its keys gets a schema that doesn't match its JSON. Enums whose variants
carry fields have no schema and are refused. When you need any of these, write the
`mcp.Tools` layer by hand.

### Writing the tools layer by hand

A hand-written `mcp.Tools` layer controls the schemas and the dispatch:

```blood
@derive(std.Json, mcp.JsonSchema)
priv struct GreetArgs {
    /// Who to greet.
    name: str
}

priv layer GreeterTools: mcp.Tools {
    fn list() -> Vec<mcp.Tool> {
        [mcp.Tool {
            name: "greet",
            description: .Some("Says hello"),
            input_schema: GreetArgs.json_schema(),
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

`@derive(mcp.JsonSchema)` writes `GreetArgs.json_schema()` from the struct, the same way the
tool deriver builds schemas, so the schema the client sees and the struct
`mcp.decode_args<GreetArgs>` decodes can't drift apart. `mcp.decode_args<T>` fails with
`INVALID_PARAMS` when the arguments don't decode as `T`.

## Streamable HTTP

```blood
let listener = mcp.listen_local(3000)?
mcp.serve_http(server, mcp.HttpConfig {}, listener)
```

`serve_http` runs until its task scope is cancelled. It serves `config.workers` connections at
a time (default 16), and each open SSE stream holds one. Notifications and client responses
get `202 Accepted`. Otherwise, on 2025-11-25:

- A `tools/call`, `prompts/get` or `resources/read` gets an SSE stream. The stream starts with
  a priming event (an id and a `retry`), carries the handler's messages, and ends with the
  response. Other requests get a JSON response.
- `initialize` creates a session and returns its id in `Mcp-Session-Id`. Later requests
  without a session id get `400`, and an unknown session gets `404`.
- `GET` opens the session's standalone SSE stream. With `Last-Event-ID`, it resumes a stream
  instead and replays what the client missed.
- `DELETE` ends the session.
- An unsupported `MCP-Protocol-Version` gets `400`.

On 2026-07-28:

- A request gets a JSON response, unless it's a `tools/call`, `prompts/get` or
  `resources/read` that asked for progress (a `progressToken`) or log messages (a log level in
  its `_meta`). Those get an SSE stream without event ids, ending with the response.
- `subscriptions/listen` gets an SSE stream that stays open until the client closes it.
- A header that doesn't match the body, or an unsupported version, gets `400`; an unknown
  method gets `404`.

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
| `mcp.resource_updated(uri)` | `notifications/resources/updated` to subscribed 2025-11-25 sessions and 2026-07-28 listen streams |
| `mcp.cancelled(ctx)` | Nothing: answers whether the client cancelled the request (see [Cancellation](#cancellation)) |

On 2025-11-25, `sample_text` and `elicit` fail with `ToolError` when the client didn't declare
the capability. On 2026-07-28 they become multi-round input; see [2026-07-28](#2026-07-28).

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
in `conformance_fixtures.blood` implement all four services, the Tasks tools and two
skills. `blood build mcp.conformance.main` builds them into a server on `$PORT`.

## 2026-07-28

The server tells the revisions apart per request: a 2026-07-28 request carries
`io.modelcontextprotocol/protocolVersion` in its `_meta` (and the `MCP-Protocol-Version`
header over HTTP). Handlers don't need to know which one they're serving.

- **Discovery:** `server/discover` answers the supported versions, the capabilities and
  `instructions`. There's no `initialize` and no session.
- **Headers:** an HTTP request's `Mcp-Method` and `Mcp-Name` headers must match its body, and
  so must any `Mcp-Param-*` header a tool's `x-mcp-header` annotations ask for. A mismatch is
  `400` with `-32020`.
- **Caching hints:** list and read results carry `ttlMs` and `cacheScope`, from
  `mcp.Server.ttl_ms` (default `0`) and `cache_scope` (default `"private"`).
- **Notifications:** `subscriptions/listen` opens a stream of the list changes and resource
  updates the client opts in to. `mcp.notify_change(.ToolsList)` (or `.PromptsList`,
  `.ResourcesList`, `.Resource(uri)`) reaches those streams and 2025-11-25 sessions alike.
- **Input from the client:** the server can't send requests, so input is a multi-round
  request (SEP-2322). `mcp.elicit`, `mcp.sample_text` and `mcp.ask` stop the handler when the
  client hasn't answered yet, and the client gets an `InputRequiredResult` listing what to
  answer. The client retries with `inputResponses`, and the handler runs again from the start,
  this time getting its answer. On 2025-11-25 the same calls send a request on the call's
  stream and wait.

```blood
@derive(std.Json, Copy, mcp.ElicitSchema)
priv struct Confirmation {
    /// Whether to go ahead.
    ok: bool
}

priv layer ConfirmTools: mcp.Tools needs { mcp.Sessions, std.sys.Clock } {
    fn list() -> Vec<mcp.Tool> { [mcp.Tool { name: "confirm", description: .Some("Asks before acting") }] }
    fn call(ctx: mcp.Ctx, _name: str, _args: std.json.Value) -> mcp.CallToolResult fails { mcp.ToolError, mcp.RpcError } {
        let answer = mcp.elicit(ctx, "Go ahead?", Confirmation.elicit_schema())?
        match mcp.accepted<Confirmation>(answer)? {
            .Some(c) => mcp.CallToolResult.text(if c.ok { "going ahead" } else { "stopped" }),
            .None => mcp.CallToolResult.text("action: ${answer.action}"),
        }
    }
}
```

`@derive(mcp.ElicitSchema)` writes `Confirmation.elicit_schema()` from the struct, and
`mcp.accepted<Confirmation>` decodes an accepted answer into it (`None` when the user declined
or cancelled). A field's literal default (`= true`, `= 3`, `= "Ada"`) becomes the schema's
`default`; an enum default isn't a literal to the deriver and is left out. An elicitation
asks only for a flat object, so the deriver refuses fields
other than strings, booleans, numbers, field-less enums (one choice), `Vec`s of them (several
choices), and `Option`s of these (optional).

Because the handler runs again on each round, anything it did before asking happens again.
`mcp.ask_all(ctx, requests, state)` asks for several inputs at once and sets the
`requestState` the client carries to the next round, readable there as `ctx.request_state`.
The server signs it with a per-process key, so a client can't forge it. A request for input
the client didn't declare a capability for fails `-32021`.

## Tasks

With `mcp.Server.tasks: true`, a tool whose `execution.taskSupport` is `optional` or
`required` runs as a task for a 2026-07-28 client that declares the
`io.modelcontextprotocol/tasks` extension. The client gets a `CreateTaskResult` at once and
polls with `tasks/get`. The handler keeps running and doesn't change:

```blood
priv layer ReportTools: mcp.Tools needs { std.sys.Clock } {
    fn list() -> Vec<mcp.Tool> {
        [mcp.Tool {
            name: "report",
            description: .Some("Builds a long report"),
            execution: .Some(mcp.ToolExecution { task_support: "optional" }),
        }]
    }
    fn call(_ctx: mcp.Ctx, _name: str, _args: std.json.Value) -> mcp.CallToolResult fails { mcp.ToolError, mcp.RpcError } {
        std.sys.Clock.sleep(std.time.millis(10))
        mcp.CallToolResult.text("report ready")
    }
}
```

- Input a task's handler asks for (`mcp.elicit`, `mcp.ask`) shows on `tasks/get` as
  `input_required`, and the handler waits for the client's `tasks/update`.
- `tasks/cancel` cancels the task; the handler sees `mcp.cancelled(ctx)`.
- A finished task stays readable for `task_ttl_ms` (default 10 minutes), and `tasks/get`
  suggests polling every `task_poll_ms` (default 500).
- A `required` tool fails `-32021` for a client without the extension.
- A tool named in `deferred_task_tools` doesn't start as a task. It can gather input through
  multi-round requests first, then call `mcp.start_task(ctx)` to answer with the task and
  continue in it.
- `subscriptions/listen` with `taskIds` streams `notifications/tasks` for those tasks.

## Skills

The Skills extension (SEP-2640) publishes [Agent Skills](https://agentskills.io) as resources:
each file of a skill is a `skill://` resource. Build a skill with `mcp.skill` and put it in
`mcp.Server.skills`:

```blood
let skill = mcp.skill("skill://git-workflow", [
    mcp.SkillFile.text("SKILL.md", "---\nname: git-workflow\ndescription: Follow this team's Git conventions\n---\n\nBranch from main.\n"),
])?
let server = mcp.Server { info: mcp.Implementation { name: "docs", version: "1.0.0" }, skills: [skill] }
```

`mcp.skill` parses the `SKILL.md` frontmatter as YAML and checks the skill: its name, its
description, that the URI's last segment is the name, and the per-skill limits (512 files,
16 MiB). It fails `mcp.SkillError` otherwise. `mcp.load_skills("skills", "skill://")` loads
every directory under `skills` that holds a `SKILL.md`, nested ones included.

The server then declares the extension with `directoryRead: true`, lists every skill file in
`resources/list`, serves them from `resources/read` (text, or base64 for binary files), and
answers `skills/list`, `skills/get` and `resources/directory/read`. Entries carry each file's
SHA-256 digest and size. This works on both revisions.

## MCP Apps

MCP Apps (`io.modelcontextprotocol/ui`, SEP-1865) lets a host render a tool's results in an
HTML view the server serves as a `ui://` resource. Set `mcp.Server.apps: true` to declare the
extension, name the view in the tool's `_meta.ui`, and serve the view from `mcp.Resources`:

```blood
let tool = mcp.app_tool(mcp.Tool { name: "weather", description: .Some("Shows the forecast") }, .View { resource_uri: "ui://weather/view.html" })?
let listed = mcp.app_resource("ui://weather/view.html", "Weather view", mcp.AppResourceMeta { prefers_border: .Some(true) })?
let read = mcp.app_contents("ui://weather/view.html", "<!doctype html><title>Weather</title>", mcp.AppResourceMeta { prefers_border: .Some(true) })
```

- `.View { resource_uri, visibility, entrypoint }` names the view. `visibility` defaults to
  the model and views both; `entrypoint: true` lets the user open the view from the host's
  list of apps. `.AppOnly` marks a tool only views call.
- `mcp.AppResourceMeta` holds the view's `csp`, `permissions`, `domain`, `prefers_border`
  and display modes. Put it on both the listed resource and the read contents; hosts read
  the contents first.
- A host that doesn't render views still calls the tool, so its result needs text.
  `mcp.client_renders_apps(ctx)` says whether this client renders them.
- On the client, `mcp.tool_view(tool)` answers the view a listed tool names, and
  `mcp.apps_client_extension()` is the capability to declare under `extensions`.

Tools, resources, contents and tool results all carry `_meta` as JSON text in their `meta`
field.

## Authorization

### On the server

`mcp.serve_http_auth(server, config, auth, listener)` serves like `serve_http`, but every
request needs a bearer token. Provide an `mcp.TokenVerifier`:

- `mcp.TokenVerifier.Jwt(config)` checks JWT access tokens (RFC 9068) with
  [blood-jwt](https://github.com/jamesward/blood-jwt): the signature against the issuer's keys,
  `iss` (`config.issuer`, exactly), `exp`, `nbf` and `iat` (with `leeway_s`, 30 s), and `typ`
  when `config.typ` is set. It takes the keys from a `jose.KeySet`, usually
  `jose.KeySet.Remote(jose.JwksSource { url: jwks_uri })`, which caches them and picks up
  rotated ones. RS256, PS256, ES256, ES384 and EdDSA are accepted by default; HS* never is,
  since an issuer's published keys are public. `scope` (or an `scp` array) and `client_id` (or
  `azp`) feed the principal.
- `mcp.TokenVerifier.Introspection(config)` asks the authorization server about each token
  (RFC 7662), authenticating with `config.client_id` and `client_secret`. A token is accepted
  only when the answer's `active` is `true` and its `exp` hasn't passed. Each request costs a
  round trip; nothing is cached.
- `mcp.TokenVerifier.Static(tokens)` accepts a fixed list of tokens, each with its
  `mcp.Principal`.

```blood
let auth = mcp.AuthConfig {
    resource: "http://localhost:3000/mcp",
    authorization_servers: ["https://auth.example.com"],
    required_scopes: ["mcp:read"],
}
mcp.serve_http_auth(server, mcp.HttpConfig {}, auth, listener)
```

- The token's `audience` must name `auth.resource` (RFC 8707), and it must hold every scope
  in `required_scopes`.
- A refused request gets `401` (`403` for a missing scope) with a `WWW-Authenticate`
  challenge naming the metadata URL and the scopes (RFC 6750, RFC 9728).
- The Protected Resource Metadata is served at
  `/.well-known/oauth-protected-resource` plus the resource's path, and at the root.
- A 2025-11-25 session belongs to the principal that created it; another principal's token
  gets `403` on it.
- `mcp.principal(ctx)` answers who called, on both revisions.

### On the client

Set `ClientConfig.oauth` and the client authorizes when a server answers `401`:

- It reads the server's Protected Resource Metadata (from the challenge's
  `resource_metadata`, else its well-known URLs), checks its `resource` names the server, and
  reads the authorization server's metadata, whose `issuer` must match exactly. A server
  without metadata is treated as a 2025-03-26 one.
- It identifies itself with `client_id` and `client_secret` when given, else its
  `client_metadata_url` (a Client ID Metadata Document) where the authorization server
  supports them, else by Dynamic Client Registration.
- It asks for the challenge's `scope`, else the metadata's `scopes_supported`, plus
  `offline_access` when offered; runs the authorization code flow with PKCE (S256), `state`,
  `resource` and the RFC 9207 `iss` check; and authenticates at the token endpoint with
  `client_secret_basic`, `client_secret_post` or nothing, as registered.
- A refused token is refreshed; a second refusal checks whether the server moved to another
  authorization server. A `403` with `insufficient_scope` asks for the extra scopes, at most
  twice per request.
- `client_credentials: true` uses that grant instead, for a client acting on its own behalf.

## Skills, views and other files

Keep skills, app views and other assets as ordinary files beside the server, and read them
at startup. `mcp.read_assets` reads every file under each directory into a
`Vec<mcp.AssetFile>` (a path starting with the directory, and the bytes).
`mcp.skills_of` builds the skills under one directory, and `mcp.asset_text` reads a file
by path:

```blood
let files = mcp.read_assets(["skills", "apps"])?
let skills = mcp.skills_of(files, "skills", "skill://")?
let view = mcp.app_contents("ui://weather/view.html", mcp.asset_text(files, "apps/weather/view.html") ?? "", mcp.AppResourceMeta {})
```

`mcp.load_skills("skills", "skill://")` does the first two steps for skills alone.

### Embedding them in the program

A program shipped as a single binary, such as a stdio CLI, can embed the files instead.
Blood can't read files while compiling yet, so `mcp.embed.main` writes them into a `.blood`
file to check in:

```sh
blood run mcp.embed.main -- --namespace myapp.assets -o assets.blood skills apps
```

`myapp.assets.files()` then returns the same `Vec<mcp.AssetFile>` that `mcp.read_assets`
would, so only the first line changes:

```blood
let files = myapp.assets.files()
```

Text files are embedded as strings and other files as bytes. Each byte of a binary file is
a literal in the source, so large files slow compiling; `mcp.embed.main` warns about files
over 1 MiB. So an edited file can't ship without regenerating, add a test that
`mcp.embed.check` passes:

```blood
assert mcp.embed.check(["skills", "apps"], "myapp.assets", "assets.blood")?
```

This package embeds its own conformance fixtures this way, from `fixtures/`.

## A client

`mcp.Client.connect` negotiates 2026-07-28 with `server/discover`, and falls back to
`initialize` and a session when the server doesn't speak it. Set `preferred: "2025-11-25"` to
skip discovery.

```blood
let c = mcp.Client.connect(mcp.ClientConfig { url: url.clone(), preferred: preferred.clone() })?
defer c.close()
let names = c.list_tools()?.map { t => t.name.clone() }
let result = c.call_tool("greet", std.json.Value.parse("{\"name\":\"Blood\"}") ?? std.json.Value.Null)?
```

The client `needs { mcp.ClientIo }`: `std.sys.Host`, `std.tasks.Tasks`, an `mcp.InputHandler`,
`http.DnsLookup`, and `http.TlsNone` (or `http.tls.Live` for `https://`).

- **Lists** (`list_tools`, `list_resources`, `list_prompts`, `list_resource_templates`) follow
  `nextCursor` across pages. A tool whose `inputSchema` isn't an object, or whose
  `x-mcp-header` annotations are invalid, is left out with a warning on standard error.
- **Calls:** `call_tool`, `read_resource`, `get_prompt`, `complete`, `ping`, and `request` for
  any other method. On 2026-07-28 the client sends `Mcp-Method`, `Mcp-Name` and the
  `Mcp-Param-*` headers a tool's annotations ask for.
- **Input:** `mcp.InputHandler.answer(method, params)` answers elicitation, sampling and roots
  requests. Declare `elicitation`, `sampling` and `roots` in `ClientConfig.capabilities` only
  when the handler answers them. On 2026-07-28 the client answers each `InputRequiredResult`
  and retries, up to `max_rounds` (default 8). On 2025-11-25 it answers requests on the call's
  stream and on the session's standalone stream.
- **Skills:** `list_skills`, `get_skill`, `load_skill(entry)`, `read_skill_file(entry, uri)`
  and `read_directory(uri)`. Loading reads only the `SKILL.md`, and reading checks each file's
  size and digest against the entry, and a `SKILL.md`'s frontmatter too. A mismatch, or a file
  the entry doesn't list, fails `ClientError.Verification`, and the content must not be used.
- **Failures:** `mcp.ClientError` is `Transport`, `Rpc { code, message, data }`, `Protocol`,
  `Verification`, `Auth`, or `Unauthorized` (a refusal authorizing didn't fix).

## stdio

`mcp.serve_stdio(server, workers)` reads one message per line from standard input until it
ends, on either revision. Requests run on up to `workers` tasks, so a handler waiting on the
client (for sampling, say) doesn't stop the server from reading the reply. Nothing else may
write to standard output; log to standard error.

## Limitations

### SSE streams

- **Every open stream holds a worker.** A `tools/call`, `prompts/get` or `resources/read`
  holds its connection's worker until the handler returns. So does a standalone `GET` stream
  or a `subscriptions/listen` stream for as long as the client keeps it open, and a resumed
  stream until it ends. With the default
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
- **No stream means no notification.** A message that isn't part of a request, such as
  `mcp.resource_updated`, goes only to 2025-11-25 standalone streams and 2026-07-28 listen
  streams. When none is open, the message is dropped.
- **Waiting is polling.** A resumed stream checks for new messages every 10 ms. A handler
  waiting on the client (`mcp.request`, `mcp.sample_text`, `mcp.elicit`) checks for the reply
  every 5 ms.
- **Writes to one socket aren't serialized.** On a standalone stream, the 15-second keep-alive
  comment and a notification from another task could interleave on the wire. Request streams
  are written by one task and aren't affected.
- **The HTTP subset is small.** HTTP/1.1 only, with no TLS. Request bodies need a
  `Content-Length`; a chunked request gets `411`.

### Cancellation

- **A handler stops only if it checks.** A cancelled request gets no response, but its
  handler runs to the end unless it calls `mcp.cancelled(ctx)`. `mcp.request`,
  `mcp.sample_text` and `mcp.elicit` check while they wait on a 2025-11-25 client.
- **How a client cancels depends on the transport.** On 2025-11-25 and on stdio it sends
  `notifications/cancelled`. On 2026-07-28 Streamable HTTP it closes the connection, as the
  spec says, and a `notifications/cancelled` there is ignored: with no session, it can't say
  whose request it means. A client that half-closes its connection while it waits for the
  answer reads as having cancelled.
- **A dropped 2025-11-25 connection doesn't cancel.** This follows that revision's spec:
  disconnection isn't cancellation. The handler finishes, and its messages wait for a resume.
- **A request to a client that went away waits.** `mcp.request` waits for its full timeout
  (60 s by default) when the client vanished without cancelling.
- **Stopping the server isn't immediate.** Cancelling the task scope of `serve_http` stops
  accepting connections and ends idle and streaming connections within about a second. A
  handler that's running continues until it next sleeps, waits on a socket or returns.

## Not yet

- In authorization: a browser for interactive consent (the client takes the code from the
  authorization server's redirect), and the kit's extension scenarios for JWT client
  authentication, DPoP, enterprise-managed authorization and workload identity.
- The Events extension.
- Pagination on the server: lists, `skills/list` and directory reads return one page.
- Skills whose content is generated (`"resources": "dynamic"`) on the server. The client
  accepts them, with nothing to verify.
- Derived resources and prompts: their layers are written by hand.
- On the client: stdio, `subscriptions/listen`, and calling tools as tasks.

## Testing

```sh
blood test     # unit tests, plus Docker-backed tests when a daemon answers
blood check && blood lint
```

| File | Covers |
|---|---|
| `dispatch_tests.blood` | Parsing, every method, errors, logging levels, progress, a server-to-client request round trip |
| `modern_tests.blood` | 2026-07-28: era detection, `_meta`, discovery, caching hints, multi-round input, signed state, headers, `subscriptions/listen`, tasks |
| `derive_tools_tests.blood` | `@derive(mcp.ToolService)`: schemas, argument decoding, results, failures, `mcp.Ctx` |
| `skills_tests.blood` | Frontmatter parsing, skill checks, digests, directory reads, `read_assets`, `load_skills`, embedding (`assets.blood` is current) |
| `auth_tests.blood` | Server authorization: the metadata document, challenges, scopes, audiences, sessions bound to their principal |
| `http_transport_tests.blood` | Status codes and headers over a real socket, and cancelling by closing the connection |
| `stdio_transport_tests.blood` | stdio, including a sampling round trip |
| `client_tests.blood` | The client against this server on both revisions: tools, input, resources, prompts, completions, skills |
| `readme_tests.blood` | The examples in this README |
| `conformance_tests.blood` | The conformance kit in Docker: 2025-11-25, `server-sse-polling`, 2026-07-28, Tasks, Skills |
| `client_conformance_tests.blood` | The kit's client scenarios, run with `npx` on the host |
| `ts_sdk_tests.blood` | The TypeScript SDK v2 in Docker, both ways and on both revisions, Skills and MCP Apps included |
| `apps_tests.blood` | MCP Apps metadata on tools, resources and contents |
| `python_sdk_tests.blood` | The Python SDK in Docker: its client against the fixtures and a derived service (the SDK checks structured content against the output schema), and this client against its server, elicitation and sampling included |

The Docker-backed tests use
[blood-testcontainers](https://github.com/jamesward/blood-testcontainers). They run the kit and
the Python client on the host network, so these clients reach the server at a real `localhost`
URL. The first run builds the images `blood-mcp-conformance:0.1.16`,
`blood-mcp-conformance:0.2.0-alpha.12`, `blood-mcp-python-sdk:1.30.0` and
`blood-mcp-ts-sdk:2.6.0-apps2.2.0`. Without a Docker
daemon, these tests return early and pass.

The client scenarios need the client binary. Build it and name it in `MCP_CONFORMANCE_CLIENT`;
without that variable (or without `npx`), the test returns early and passes:

```sh
blood build mcp.conformance_client.main -o /tmp/mcp-conformance-client
MCP_CONFORMANCE_CLIENT=/tmp/mcp-conformance-client blood test client_conformance_tests.blood
```
