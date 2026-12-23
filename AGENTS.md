This is a Blood package (`package.blood` + `.blood` files).
Run `blood guide` for syntax/laws, `blood guide std` for typed stdlib signatures, and `blood guide list` for all topics.
Run `blood check` and `blood test` after edits (both auto-sync disk).

## Local workspace

This package builds inside the parent workspace `~/projects/workspace.blood`, which lists
`blood-mcp` and `blood-testcontainers` and holds the `http` grants. `package.blood` reaches
testcontainers by `.Path { path: "../blood-testcontainers" }`, so a standalone clone won't
resolve until that dependency moves to Git.

## Spec compliance

- Defaults follow the published MCP revision. A spec MUST is never optional.
- The spec is the truth, not the conformance kit. If they disagree, follow the spec and baseline the check with a comment quoting the spec and naming the kit version.
- Deviations for real clients live in opt-in quirk settings keyed on what identifies the client, each documented in the README and tested.
- Invalid input from a peer is refused one item at a time, not coerced.
- Every README code example has a matching test in `readme_tests.blood`.

## Testing

- `blood test` runs everything. The Docker-backed tests (`conformance_tests.blood`, `python_sdk_tests.blood`) return early without a daemon.
- The conformance kit version is `KIT_VERSION` in `conformance_tests.blood`; its image is `blood-mcp-conformance:<version>`, built on first use. Fixture names are fixed by the kit: read a scenario's source in the kit before changing one.
- `blood check` and `blood lint` must stay clean for this package before a commit.
