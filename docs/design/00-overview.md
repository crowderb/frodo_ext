# PingAIC Agent Platform — Design Overview

## Purpose

Build an agentic platform for administering PingOne Advanced Identity Cloud
(formerly ForgeRock Identity Cloud, "AIC") that replaces the slow, dual-console,
multi-tool admin workflow with a single conversational interface backed by
deterministic operations.

The platform serves two surfaces from one backend:

- A **CLI/REPL** for power users on a jumphost or workstation.
- An **MCP server** so any MCP-capable client (Claude Code, Claude Desktop,
  custom tooling) can drive the same operations.

Both surfaces expose the same operation catalog. The CLI exists primarily so the
backend can be tested, debugged, and operated without an LLM in the loop.

## Problems It Solves

Today, an AIC admin diagnosing a real production issue moves between:

- the new console,
- the classic console (still required for some tasks),
- Postman collections (for Config and Logging APIs),
- log viewers,
- and ad-hoc scripts to glue artifacts together.

The questions admins actually want answered are not "show me the logs" or
"change this config." They are higher-order:

- *"Why did user X fail to log in last night, and was it the journey, the
  user data, or a script error?"*
- *"What changed in our SANDBOX journey that doesn't match DEV, and is the
  drift intentional?"*
- *"Which users are affected when this script throws, and what's the safe fix?"*

These questions require joining four artifact families that AIC stores in
different places:

1. **User data** (IDM managed objects)
2. **Configuration** (AM journeys, nodes, realm settings)
3. **Executable logic** (AM scripts, IDM scripts)
4. **Runtime evidence** (cloud debug/audit logs)

The platform's job is to make that join cheap, structured, and reliable.

## Architecture At A Glance

Three layers, plus a context-management strategy that lets cold LLM sessions
arrive at the right operation in roughly one tool call.

```
┌──────────────────────────────────────────────────────────────────────┐
│ Layer 3 — Agent Surfaces                                             │
│   CLI/REPL  •  MCP Server                                            │
│   Both consume Layer 2 through the same discovery protocol.          │
├──────────────────────────────────────────────────────────────────────┤
│ Layer 2 — Domain Operations  (the product)                           │
│   Deterministic, composable operations that reflect admin intents:   │
│   inspect.* • diff.* • trace.* • correlate.* • apply.*               │
│   Each operation calls 2..N transport calls and returns structured   │
│   results suitable for both LLM reasoning and human inspection.      │
├──────────────────────────────────────────────────────────────────────┤
│ Layer 1 — Transport (reused: frodo-cli + frodo-lib)                  │
│   Authentication, token cache, multi-tenant state, REST calls,       │
│   deployment-type quirks (cloud / forgeops / classic), ESV crypto.   │
└──────────────────────────────────────────────────────────────────────┘
```

A separate **Context Catalog** (operation files, guides, API quirk notes)
lives alongside Layer 2 and feeds both the discovery tools that the agent
loads at session start and the documentation surface humans use.

## Design Principles

1. **The LLM never calls Layer 1 directly.** All agent-visible operations
   are Layer 2 operations with structured inputs/outputs.
2. **Discovery is a first-class protocol.** Cold sessions navigate via
   four small discovery tools, not by scanning a giant tool catalog.
3. **Read-mostly first.** Diagnostic operations land first; write/apply
   operations require an explicit plan-and-confirm gate.
4. **Tenants are tuples, not strings.** Every artifact reference carries
   `(host, realm, type, id, content_hash)` so cross-environment
   reasoning is symmetric.
5. **Reuse before reinvention.** frodo-cli stays as Layer 1 until a
   measured gap justifies replacing parts of it.
6. **Catalog drives the agent and the docs.** One source of truth for
   what operations exist, what they take, and when to use them.

## Document Map

- **`00-overview.md`** — this document.
- **`01-context-tiers.md`** — how a cold agent session is bootstrapped,
  including the Tier 0 system prompt, the four discovery tools, and the
  Context Catalog file layout.
- **`02-layer-2-operations.md`** — design of the domain operation layer:
  taxonomy, naming, input/output conventions, error model, and the
  catalog ↔ implementation contract.
- **`03-frodo-integration.md`** — how the platform consumes frodo-cli
  and frodo-lib as Layer 1, the adapter surface, and the criteria for
  replacing parts of frodo with native code in a later phase.
- **`04-agent-surfaces.md`** — CLI/REPL and MCP server design, including
  how the same Layer 2 operations are exposed to both, write-gate
  behavior, and multi-tenant session model.
- **`examples/`** — concrete reference artifacts: a fully-written Tier 0
  system prompt, two example operation files, and one guide and one
  api-quirk file. See `examples/README.md` for a walkthrough of how
  the agent consumes them.

## Out Of Scope (for this design phase)

- Specific language or runtime choice for Layer 2/3. The plan is
  language-agnostic; the only fixed dependency is frodo-cli (Node.js).
- A web UI. The product is CLI + MCP. A web UI may follow if there is
  demand, but it would consume the same Layer 2 operations.
- Replacing frodo-cli wholesale. That is explicitly a later-phase
  decision, gated on observed gaps.
- Production deployment topology (single-binary vs. service vs. sidecar).
  Documented when a runtime is chosen.

## Goals And Non-Goals

**Goals**

- A cold agent session can answer *"why did user X's login fail at 14:32 UTC?"*
  in under five round trips, using only the discovery tools as its
  starting context.
- An admin can run the same operation from the CLI and get the same
  structured result the agent would consume.
- Adding a new domain operation is a single-PR change: implementation +
  catalog file, validated by CI.
- Cross-environment diff (e.g., SANDBOX vs DEV) is a first-class
  operation, not a bespoke script.

**Non-Goals**

- Wrapping every PingAIC API endpoint. The catalog grows by admin
  intent, not by API surface coverage.
- Real-time monitoring or alerting. The platform is interactive and
  on-demand; alerting belongs upstream.
- Replacing the official console for tasks where the console is already
  the right tool (e.g., visual journey editing).
