# Spec

Implementation of the Model Context Protocol, server and client, for the 2025-11-25 and
2026-07-28 revisions:
https://modelcontextprotocol.io/specification/2025-11-25
https://modelcontextprotocol.io/specification/2026-07-28

Technologies:
- Blood (pre-alpha), built from the local nixpkgs `blood` package
- `pkg/http` for HTTP request parsing and the client's HTTP
- `pkg/yaml` for skill frontmatter
- `std.json` for the wire format
- blood-testcontainers for Docker-backed tests

## Goal

A library that Blood programs use to serve MCP or to call MCP servers. The most important
thing is the user DSL: defining tools, resources and prompts has to fit Blood's services and
layers. Feature and validation parity with zio-http-mcp is the reference.

## Validation

- The official MCP conformance kit (`@modelcontextprotocol/conformance`), run from
  `blood test`: the server scenarios in Docker (0.1.16 for 2025-11-25, 0.2.0-alpha.12 for
  2026-07-28 and the extensions), the client scenarios with `npx`. All pass with no baseline.
- Interop tests against other client implementations, starting with the Python SDK.

## Scope

- JSON-RPC 2.0, lifecycle and capability negotiation, ping.
- Tools, resources (with templates and subscriptions), prompts, completions, logging.
- Progress, sampling and elicitation from handlers; multi-round requests on 2026-07-28.
- Streamable HTTP (sessions, SSE, resumption, Host and Origin checks, SEP-2243 headers) and
  stdio.
- 2026-07-28: `server/discover`, stateless requests, caching hints, `subscriptions/listen`.
- Extensions: Tasks and Skills, server and client; MCP Apps metadata.
- A client over Streamable HTTP that negotiates either revision.

- Authorization: bearer tokens and Protected Resource Metadata on the server; OAuth
  discovery, registration, PKCE, refresh and step-up on the client.

Later: the Events extension, server pagination, interactive consent, JWT and introspection
verifiers.
