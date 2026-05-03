# Layer 3 — Agent Surfaces (CLI And MCP)

## Two Surfaces, One Backend

The platform exposes Layer 2 operations through two surfaces:

- **CLI / REPL** — for human admins and for debugging Layer 2 without
  an LLM in the loop.
- **MCP server** — for any MCP-capable client (Claude Code, Claude
  Desktop, custom apps) to drive operations conversationally.

Both surfaces consume the same Layer 2 operation set and the same
Context Catalog. Anything an LLM can do via MCP, an admin can do via
CLI, and vice versa. This symmetry is operationally important: when
the agent does something surprising, an admin can replay it by hand.

## What Both Surfaces Share

- The four discovery primitives from `01-context-tiers.md`:
  `describe_capability`, `find_operation`, `load_operation_schema`,
  `recall_guide`.
- The full Layer 2 operation set.
- The connection profile registry (via the Frodo Adapter).
- The write-gate protocol for `apply.*` operations.
- The structured envelope for results, warnings, and errors.

What differs is how each surface presents these to its consumer (human
text vs. structured tool calls), and how it handles confirmation gates,
session state, and streaming.

## CLI / REPL Surface

### Purpose

- A first-class admin tool, not a debugging fallback. Admins comfortable
  with a terminal should be able to do any read operation here without
  ever invoking an LLM.
- A debug surface for the platform itself. Layer 2 changes can be
  validated against a real tenant from the CLI before they reach an
  LLM.

### Subcommand Layout

Discovery commands map one-to-one with the Tier 1 tools:

```
agent describe [<domain>]
agent find "<intent>" [--domain D] [--host H]
agent show <operation_id>
agent docs <topic_id>
```

Operation execution:

```
agent run <operation_id> [--host H] [--realm R] [<input flags>]
```

Profile and session helpers:

```
agent profiles list                    # reads frodo's connection profiles
agent profiles show <alias>
agent whoami --host <alias>            # confirms current auth + deployment type
```

Output mode flags:

```
--format json              # raw operation envelope
--format human (default)   # rendered for terminal
--quiet                    # suppress diagnostics
--explain                  # include decision rationale + warnings
```

### REPL Mode

`agent` with no subcommand drops into a REPL with:

- Tab completion for operation ids (read from the catalog).
- Tab completion for host aliases (read from frodo profiles).
- A persistent "current host" so admins do not retype `--host` for every
  call.
- History.

The REPL is plain — it is not an LLM session. LLM-driven sessions go
through the MCP surface.

### Write Gate (CLI)

`apply.*` commands print the structured plan and require explicit
confirmation:

```
$ agent run apply.journey_promotion --host-from sandbox --host-to dev --journey Login
Plan:
  Promote journey "Login" from sandbox → dev
  3 nodes will change, 1 script body will change
  Affected refs:
    - {host:dev,realm:alpha,type:journey,id:Login}    will become content_hash:sha256:abc...
    - {host:dev,realm:alpha,type:script,id:onLogin}   will become content_hash:sha256:def...

Type 'apply' to execute, anything else to abort:
```

The CLI never executes a write without a typed confirmation. There is
no `--yes` flag. Automation that needs unattended writes uses a
different, explicit non-interactive command (out of scope for Phase 1).

## MCP Surface

### Purpose

Expose the platform to MCP-capable clients with a tool surface that:

- stays small at session start (tier 0 + four discovery tools),
- grows on demand as the agent loads operation schemas,
- never exposes Layer 1 transport calls,
- enforces the write-gate protocol on `apply.*` operations.

### Tool Inventory At Session Start

Exactly four tools are advertised when an MCP session connects:

1. `describe_capability`
2. `find_operation`
3. `load_operation_schema`
4. `recall_guide`

Layer 2 operations are **not** advertised as MCP tools at session start.
They are loaded into the agent's working schema cache via
`load_operation_schema`, then invoked through a single dispatch tool:

5. `run_operation(operation_id, inputs)` — executes a Layer 2 operation
   whose schema has already been loaded in this session. Refuses to
   execute operations whose schema has not been loaded; the refusal
   message tells the agent to call `load_operation_schema` first.

This five-tool surface is the entire MCP advertisement. It does not
grow.

### System Prompt Injection

The MCP server provides the Tier 0 system prompt as MCP "instructions"
metadata. Clients that surface server instructions to the model
automatically pick this up; clients that do not are documented to
include it explicitly. Tier 0 content is identical across all sessions
of the same catalog version.

### Session State

Per-session state held by the MCP server:

- The set of `operation_id`s whose schemas have been loaded (so
  `run_operation` can validate before dispatch).
- The current host context, if the client has set one.
- Pending write plans awaiting confirmation (see below).

The server does **not** hold conversational history; that is the
client's responsibility.

### Write Gate (MCP)

`apply.*` operations follow a two-step protocol that is enforced by
`run_operation`:

1. **Plan step.** The agent calls `run_operation("apply.X", inputs,
   mode="plan")`. The server returns a structured plan envelope
   including a `confirmation_token`. No tenant state is changed. The
   plan is intended to be surfaced to the human user verbatim.

2. **Execute step.** The agent calls `run_operation("apply.X", inputs,
   mode="execute", confirmation_token=...)`. The server validates the
   token (which is bound to the inputs and a short TTL), executes the
   operation, and returns the result envelope.

If the agent calls `mode="execute"` without a valid token, or with
inputs that do not match the planned inputs, the server refuses and
returns an error. The agent cannot bypass the gate by claiming user
approval — approval is expressed by passing the token from the plan
step, which the human user (via the client) must explicitly authorize.

Read operations (`inspect.*`, `diff.*`, `trace.*`, `correlate.*`) do
not require `mode`; they execute on the first call.

### Streaming

Operations that produce streaming output (e.g., a tail of recent log
events) return MCP streaming results when the client supports it,
otherwise a chunked array with a continuation cursor. Layer 2 owns the
chunking; the MCP layer owns the framing.

### Multi-Tenant Sessions

A single MCP session can target multiple hosts. Operations always take
`host` (and optionally `realm`) explicitly; the server does not assume
a sticky host across calls. Clients may set a default host via a
session-level `set_default_host` extension, but operations still accept
explicit overrides.

## Discovery Behavior — Authoritative Rules

Both surfaces enforce the discovery protocol:

1. An operation cannot be executed unless its schema has been loaded in
   the current session. (CLI: `agent run` validates against the catalog
   directly. MCP: `run_operation` validates against the loaded set.)
2. The Tier 0 system prompt is the only place where the available
   discovery tools are introduced. Layer 2 operation ids never appear
   in Tier 0.
3. `find_operation` always returns at least one `when_not_to_use`
   field per candidate. Operations whose catalog file is missing
   `when_not_to_use` fail CI, so this is enforced by data, not by
   prompt discipline.
4. `load_operation_schema` results are cached for the rest of the
   session. The server tells the agent so explicitly in its response
   metadata to discourage repeated loads.
5. Catalog version is reported in every envelope. A mismatch between
   the catalog version the agent thinks it has and the server's actual
   version is surfaced as a warning.

## Observability And Audit

Every operation execution — regardless of surface — is logged with:

- Surface (CLI / MCP).
- Operation id and inputs (sensitive fields redacted per catalog
  metadata).
- Host, realm.
- Outcome (`ok` boolean, error code if any).
- Underlying transport call count and elapsed time.
- For `apply.*`: the plan, the confirmation token, and the executed
  result.

Logs are local by default. Forwarding to a SIEM is a deployment-time
concern, not a platform-level feature.

Sensitive field redaction is declared in each operation's catalog file
(an explicit list of input field names that must never be logged in
clear text — e.g., raw secrets passed to `apply.esv_set`). Redaction
is enforced before logging, not after.

## Failure Modes And Their Surfaces

| Layer | Failure | CLI behavior | MCP behavior |
| --- | --- | --- | --- |
| Discovery | Unknown operation id | Error with suggestion list | Error envelope with `code: unknown_operation` and `suggested_operations` array |
| Layer 2 | Operation returns structured error | Print human-readable error + `suggested_action` | Return error envelope |
| Layer 1 | Transport error | Print transport error + retry guidance | Map to one of the fixed transport error codes |
| Catalog | Version mismatch warning | Print warning banner | Include warning in response envelope |
| Write gate | Missing/invalid token | Re-prompt for confirmation | Return error with `code: confirmation_required` |
| Auth | Token refresh failed | Prompt to re-login (frodo flow) | Return `auth_token_refresh_failed`; client decides next step |

## Roadmap For This Layer

**Phase 1 — Read-only product**
- CLI: `describe`, `find`, `show`, `docs`, `run` (read operations only),
  `profiles`, `whoami`, REPL.
- MCP: discovery tools + `run_operation` (read operations only).
- Tier 0 prompt + catalog ship together.
- Logging and audit local-only.

**Phase 2 — Write surface**
- CLI: typed-confirmation workflow for `apply.*`.
- MCP: plan/execute/token protocol.
- Confirmation token persistence and TTL.
- Sensitive-field redaction enforced from catalog metadata.

**Phase 3 — Operational hardening**
- Streaming results in MCP for log-bearing operations.
- Multi-user MCP deployment (separate credential stores per identity).
- SIEM forwarding hooks for audit logs.
- `agent watch` / continuous correlation operations (if needed).

## What This Layer Does Not Do

- It does not embed an LLM. The LLM is the client of the MCP surface;
  the platform is the server. The CLI surface is plain code with no LLM.
- It does not interpret natural language outside `find_operation`'s
  catalog search. Free-text intent goes through that single chokepoint.
- It does not maintain conversational state. Clients own conversations.
- It does not paginate or chunk for the agent's convenience — it
  surfaces what Layer 2 returned and trusts the client to handle it.

## Why This Shape

The four-tool MCP surface plus a single `run_operation` dispatcher is
the smallest viable agent contract that:

- supports an unbounded operation catalog without growing the tool list,
- forces schema-locked execution (no calling an operation without
  loading its contract),
- gives the write-gate protocol a clean home (plan tokens are bound to
  loaded schemas),
- mirrors the CLI subcommands one-for-one so admins can shadow the
  agent's flow.

It is the simplest design that satisfies the cold-session goal in
`01-context-tiers.md` while leaving room for the operation catalog to
grow as admin use cases are added.
