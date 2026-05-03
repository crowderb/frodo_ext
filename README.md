# frodo_ext — An Agentic Platform For PingOne Advanced Identity Cloud

`frodo_ext` is a design-stage project for an agentic administration
platform on top of PingOne Advanced Identity Cloud (PingAIC, formerly
ForgeRock Identity Cloud). It is *not* a fork of `frodo-lib` or
`frodo-cli`. It builds on top of them.

The project's premise: admins do not actually want "another wrapper
around the API." They want answers to questions that span user data,
configuration, executable logic, and runtime evidence — questions like
*"why did this user fail to log in,"* *"what changed between SANDBOX
and DEV,"* and *"which users are affected by this script error."*
Those questions require joining four artifact families that PingAIC
keeps in different places. The platform's job is to make that join
cheap, structured, and reliable, exposed to both human admins (CLI/REPL)
and LLM agents (MCP server).

This repository currently contains **design documents and reference
artifacts only**. Implementation lands once the design has been
reviewed.

## Status

- **Phase 0 — Design.** Architecture, context-tier strategy, operation
  taxonomy, and integration plan documented. ← *we are here*
- **Phase 1 — Read-only product.** CLI + MCP, discovery tools, the
  initial operation set covering inspect/diff/trace/correlate.
- **Phase 2 — Write surface.** `apply.*` operations behind the
  plan-and-confirm gate.
- **Phase 3 — Operational hardening.** Streaming, multi-user MCP
  deployment, audit forwarding.

## Architecture (One Paragraph)

Three layers, plus a context catalog:

- **Layer 1 — Transport:** reuse `frodo-cli` / `frodo-lib` for
  authentication, REST, multi-tenant state, deployment-type quirks.
- **Layer 2 — Domain operations:** deterministic, composable operations
  (`inspect.*`, `diff.*`, `trace.*`, `correlate.*`, `apply.*`) that
  reflect admin intent. The product lives here.
- **Layer 3 — Agent surfaces:** a CLI/REPL and an MCP server, both
  consuming the same Layer 2 operations.
- **Context Catalog:** operation files, guides, and api-quirk notes
  that drive both the agent's discovery experience and the human
  documentation surface.

A cold LLM session bootstraps via four discovery tools
(`describe_capability`, `find_operation`, `load_operation_schema`,
`recall_guide`) plus one execution tool (`run_operation`). The agent
loads only the schemas it needs, on demand, instead of carrying a giant
tool catalog in its system prompt.

See `docs/design/00-overview.md` for the full picture.

## Repository Layout

```
docs/design/
  00-overview.md              # purpose, architecture, goals
  01-context-tiers.md         # cold-session bootstrap, discovery tools, catalog layout
  02-layer-2-operations.md    # operation taxonomy, conventions, error model
  03-frodo-integration.md     # how Layer 1 reuses frodo-cli/frodo-lib
  04-agent-surfaces.md        # CLI/REPL and MCP server design
  examples/
    README.md                 # how to read the examples
    prompts/
      tier0-system-prompt.md  # fully-written ~700-token Tier 0 prompt
    catalog/
      operations/
        trace.transaction.json
        inspect.user.json
      guides/
        cloud-log-format.md
      api-quirks/
        log-source-naming.md
```

## Relationship To `frodo-lib` And `frodo-cli`

This project depends on, but does not vendor,
[`frodo-lib`](https://github.com/rockcarver/frodo-lib) and
[`frodo-cli`](https://github.com/rockcarver/frodo-cli). They are the
upstream transport layer (Layer 1).

If you are working on integration, clone them as siblings to this
repository:

```sh
# in the parent directory of this repo
git clone https://github.com/rockcarver/frodo-lib.git
git clone https://github.com/rockcarver/frodo-cli.git
```

Both are listed in `.gitignore` so local working copies of either repo
inside this directory do not get committed by accident.

`docs/design/03-frodo-integration.md` documents:

- Two modes of reuse (subprocess CLI invocation vs Node.js sidecar
  loading `frodo-lib` directly).
- The Frodo Adapter — the narrow internal interface Layer 2 uses, so
  the rest of the platform never sees raw frodo internals.
- Observed gaps in frodo's coverage (IDM script source read, IDM
  custom endpoint scripts, BPMN workflow, classic AM audit logs) and
  the criteria under which the platform would extend or replace parts
  of frodo.

The default plan is to keep frodo as Layer 1 indefinitely. Replacement
is allowed but must be justified by a measured gap, scoped to a single
adapter method or module, not a wholesale rewrite.

## Language

The design is intentionally language-agnostic for Layer 2 and Layer 3.
The only fixed dependency is `frodo-cli` (Node.js) for transport. The
language for the platform itself will be chosen when implementation
starts and will be documented in a follow-up design note.

## How To Read The Design

1. Start with `docs/design/00-overview.md` for the architecture and
   the document map.
2. Read `01-context-tiers.md` next — it sets up the discovery
   protocol that the rest of the design depends on.
3. Then read `02-layer-2-operations.md` for the operation contract.
4. `03-frodo-integration.md` and `04-agent-surfaces.md` are
   independent and can be read in either order.
5. Walk through `docs/design/examples/` last — the example files show
   what the agent actually sees at each step of the discovery flow.

## Contributing

Implementation is not yet open. Design feedback is welcome via issues.
A more detailed contributing guide will follow when Phase 1 starts.

## License

License to be added when implementation starts. Design documents in
this repository are provided for review and reference.

## Upstream References

- `frodo-lib` — https://github.com/rockcarver/frodo-lib
- `frodo-cli` — https://github.com/rockcarver/frodo-cli
- PingOne Advanced Identity Cloud documentation —
  https://docs.pingidentity.com/pingoneaic/
