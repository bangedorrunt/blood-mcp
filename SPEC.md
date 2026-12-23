# Spec

Implementation of the Model Context Protocol 2025-11-25 spec, server side:
https://modelcontextprotocol.io/specification/2025-11-25

Technologies:
- Blood (pre-alpha), built from the local nixpkgs `blood` package
- `pkg/http` for HTTP request parsing
- `std.json` for the wire format
- blood-testcontainers for Docker-backed tests

## Goal

A library that Blood programs use to add MCP server capabilities. The most important thing is
the user DSL: defining tools, resources and prompts has to fit Blood's services and layers.

## Validation

- The official MCP conformance kit (`@modelcontextprotocol/conformance`), run in Docker from
  `blood test`. Every 2025-11-25 server scenario passes with no baseline.
- Interop tests against other client implementations, starting with the Python SDK.

## Scope of v1

- JSON-RPC 2.0, lifecycle and capability negotiation, ping.
- Tools, resources (with templates and subscriptions), prompts, completions, logging.
- Progress, sampling and elicitation from handlers.
- Streamable HTTP (sessions, SSE, resumption, Host and Origin checks) and stdio.

Later: the 2026-07-28 revision, a client, authorization, extensions.
