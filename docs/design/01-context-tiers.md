# Context Tiers — Cold-Session Bootstrap For The Agent

## Goal

A new LLM session, started with no prior conversation history, must be able
to land on the correct domain operation in roughly one productive tool call.
It must do so without:

- loading the entire operation catalog into the system prompt,
- guessing-and-retrying its way through wrong tools,
- inventing operations that do not exist,
- missing vendor-specific quirks that determine whether an operation will
  actually succeed.

The platform achieves this through **progressive disclosure**: a small
permanent surface that teaches the agent how to ask for more, plus a
structured catalog the agent pulls from on demand.

## Why Not "Just Expose All The Tools"

A flat catalog of every Layer 2 operation as MCP tools, each with a rich
description, breaks down because:

- LLM tool selection quality degrades visibly past ~30-50 tools.
- System-prompt-resident tool descriptions consume tokens every turn,
  whether the agent uses them or not.
- Vendor quirks ("classic vs cloud," "alpha realm header behavior,"
  "log source naming") explode every operation's description if you try
  to document them inline.
- Adding an operation forces a system-prompt rewrite, not just a code
  change.

The fix is to keep the always-loaded surface small and make discovery
explicit. The pattern is the same one Anthropic uses for deferred tools:
a handful of tools always present, plus a search tool that pulls full
schemas just-in-time.

## The Three Tiers

### Tier 0 — Permanent System Prompt (~500-1000 tokens)

Always loaded into every session. Says *what* the platform is and *how* to
navigate it; deliberately never names specific operations.

Contains exactly four sections:

1. **Domain vocabulary.** The terms the agent is required to use when
   reasoning about artifacts: `Tenant`, `Host`, `DeploymentType`
   (cloud/forgeops/classic), `Realm`, `Journey` (a.k.a. Tree), `Node`,
   `Script` (with explicit AM-vs-IDM distinction), `ManagedObject`,
   `ESV` (Environment Secret/Variable), `TransactionId`, `LogSource`.
   This anchors the agent to language the operations expect.

2. **Operation taxonomy.** Five top-level categories with a one-line
   purpose each:
   - `inspect.*` — read a single artifact in resolved form.
   - `diff.*` — compare two artifacts (typically across hosts).
   - `trace.*` — follow runtime evidence to a specific event.
   - `correlate.*` — join evidence across multiple artifacts.
   - `apply.*` — write changes (gated; see write-gate protocol).

3. **The four discovery tools** (described below). Tier 0 explains
   *that* they exist and *when* to use each, not their full schemas.

4. **Operating rules:**
   - Always start by calling `describe_capability` if the user's intent
     is unclear, or `find_operation` if it is clear.
   - Never call an operation whose schema has not been loaded via
     `load_operation_schema` in the current session.
   - When an operation file lists `see_also` guides, load relevant ones
     before composing complex multi-step plans.
   - All write operations require an explicit confirmation step from the
     user before execution.

Tier 0 is short on purpose. It is the table of contents and the map
legend, not the atlas.

### Tier 1 — Discovery Tools (always loaded, four total)

#### `describe_capability(domain?: string)`

Returns a structured outline of available domains and the operation
categories each supports. No schemas. Pure navigation.

**Inputs:**
- `domain` (optional): if provided, returns detail only for that domain.

**Output shape:**
```json
{
  "catalog_version": "2026.05.0",
  "domains": [
    {
      "id": "identity",
      "summary": "Managed users and other identity objects in IDM.",
      "categories": ["inspect", "correlate"]
    },
    {
      "id": "journeys",
      "summary": "AM authentication journeys (trees), nodes, and bindings.",
      "categories": ["inspect", "diff", "trace"]
    }
  ]
}
```

Typical size: 1-3 KB.

#### `find_operation(intent: string, domain?: string, host?: string)`

Semantic/keyword search over the operation catalog. Returns ranked
candidates with disambiguation text — *not* full schemas.

**Inputs:**
- `intent`: free-text description of what the user wants to do.
- `domain` (optional): restrict to one domain from `describe_capability`.
- `host` (optional): restrict to operations valid for this host's
  deployment type (cloud / forgeops / classic).

**Output shape:**
```json
{
  "candidates": [
    {
      "operation_id": "trace.transaction",
      "summary": "Resolve a transaction id to journey path, node sequence, and any script errors.",
      "when_to_use": ["debugging a single failed login"],
      "when_not_to_use": ["bulk error analysis — see correlate.script_error_to_users"],
      "typical_inputs": ["host", "txid", "time_window_hours"]
    }
  ]
}
```

Returning 3-5 candidates with explicit `when_not_to_use` text is the
single highest-leverage hallucination guard. LLMs over-pick whatever
they read first; explicit negative examples redirect them.

Typical size: 2-5 KB per call.

#### `load_operation_schema(operation_id: string)`

Returns the full contract for one operation: input/output JSONSchema,
example call, example response (truncated), error modes, and the
underlying API endpoints it touches.

This is the **only place** full schemas live. Keeping schemas out of
`find_operation` is deliberate — it forces the agent to lock in a
contract before calling, which is what makes the discovery loop converge.

**Output shape:**
```json
{
  "operation_id": "trace.transaction",
  "summary": "...",
  "input_schema": { "...": "JSONSchema" },
  "output_schema": { "...": "JSONSchema" },
  "example_call": { "host": "alpha-prod", "txid": "..." },
  "example_response": { "...": "..." },
  "error_modes": [
    { "code": "txid_not_found", "meaning": "...", "suggested_action": "..." }
  ],
  "underlying_apis": ["GET /monitoring/logs?source=am-everything&txid=..."],
  "see_also": {
    "operations": ["correlate.script_error_to_users"],
    "guides": ["cloud-log-format", "transaction-id-propagation"]
  }
}
```

Schemas loaded in a session stick for the rest of that session; the
agent should not reload the same schema repeatedly.

#### `recall_guide(topic_id: string)`

Returns curated prose on a single topic from the guide catalog. Topics
are addressed by id, not searched by keyword — which keeps the agent
on rails. Topic ids appear in operation files' `see_also.guides` lists.

Examples of topics:
- `journey-script-binding` — how journey nodes reference scripts.
- `cloud-log-format` — log line shape, sources, txid propagation.
- `sandbox-vs-dev-promotion` — promotion model and what is/isn't promoted.
- `realm-vs-tenant` — the distinction and why headers matter.
- `classic-vs-cloud-deployment` — feature differences and quirks.

Each guide is 5-50 KB of markdown. Loaded only when an operation
points at one or the user explicitly asks for one.

### Tier 2 — On-Demand Catalog Files

The data backing Tiers 0 and 1. Stored as flat files in the repo, not
crammed into the MCP server's startup prompt. CI validates that every
catalog file has a matching Layer 2 implementation and vice versa.

```
catalog/
  domains.json
  operations/
    inspect.user.json
    inspect.journey.json
    inspect.script.json
    diff.journey.json
    diff.script.json
    diff.environment.json
    trace.transaction.json
    correlate.script_error_to_users.json
    apply.journey_promotion.json
    ...
  guides/
    journey-script-binding.md
    cloud-log-format.md
    sandbox-vs-dev-promotion.md
    realm-vs-tenant.md
    classic-vs-cloud-deployment.md
    transaction-id-propagation.md
    ...
  api-quirks/
    pagination.md
    realm-headers.md
    journey-export-shape.md
    log-source-naming.md
    ...
```

`api-quirks/*` files are pulled in by `recall_guide` like any other guide
but are kept in their own directory because they document *vendor
behavior*, not *platform behavior*. Different review cadence, different
ownership.

## Operation File Schema (Authoritative)

Every file in `catalog/operations/` follows this shape:

```json
{
  "operation_id": "trace.transaction",
  "domain": "logs",
  "category": "trace",
  "summary": "One short sentence describing the result.",
  "when_to_use": ["concrete intent phrases admins actually say"],
  "when_not_to_use": ["concrete near-miss intents this is wrong for"],
  "inputs": {
    "host": { "type": "string", "required": true, "description": "..." },
    "txid": { "type": "string", "required": true, "description": "..." },
    "time_window_hours": { "type": "number", "required": false, "default": 24 }
  },
  "outputs_shape": "Reference to the output JSONSchema or an inline shape.",
  "underlying_apis": ["GET /monitoring/logs?source=am-everything&txid=..."],
  "common_failures": [
    "txid not found within time window",
    "log source not enabled in this env"
  ],
  "deployment_types": ["cloud"],
  "see_also": {
    "operations": ["correlate.script_error_to_users", "inspect.journey"],
    "guides": ["cloud-log-format", "transaction-id-propagation"]
  },
  "write": false
}
```

Fields are deliberately small and human-authorable. The full input and
output JSONSchemas live next to the implementation and are joined into
the file at build time, so authors only edit one description per
operation.

## Discovery Loop Walkthrough

User: *"Why did user jdoe fail to log in around 14:32 UTC yesterday on
our alpha-prod tenant?"*

The agent's expected flow, cold session:

1. `describe_capability()` → sees `logs`, `journeys`, `identity` domains
   with `trace` and `correlate` categories available.
2. `find_operation("debug a single failed login for a specific user", host="alpha-prod")`
   → returns `trace.transaction` and `correlate.script_error_to_users`
   as candidates with disambiguation.
3. The agent recognizes the user has a username but not a txid, so it
   considers `find_operation("find a user's recent failed login attempts", domain="identity")`.
   Returns `inspect.user.recent_logins` (or equivalent).
4. `load_operation_schema("inspect.user.recent_logins")` → calls it →
   gets one or more txids.
5. `load_operation_schema("trace.transaction")` → calls it with the
   selected txid → gets resolved journey path + script error.
6. If the result references a script error, the agent reads
   `see_also.guides` and may call `recall_guide("journey-script-binding")`
   to compose a higher-quality explanation for the user.

Five round trips before the answer, but no wrong-tool retries and no
hallucinated operations.

## Design Rules (Authoritative)

1. **Tier 0 never names individual operations.** If the system prompt
   ever says "use `inspect.user` for X," Tier 2 has leaked into Tier 0.
2. **Every operation file has `when_not_to_use`.** Non-negotiable.
3. **Schemas live in exactly one place** (`load_operation_schema`).
   Do not duplicate input shapes into `find_operation` results.
4. **Guides are addressable, not searchable.** `recall_guide` takes a
   topic id, not free text. Topic ids reach the agent only through
   operation files' `see_also` references.
5. **Version the catalog.** `describe_capability` returns
   `catalog_version`. Bump it on breaking changes; surface it to the
   user when running diagnostic operations.
6. **Catalog mirrors implementation.** CI fails if any catalog
   `operation_id` lacks an implementation, or any implementation lacks
   a catalog file.
7. **Cache `load_operation_schema` within a session.** Tier 0 tells the
   agent so explicitly.
8. **Filter by deployment type when possible.** `find_operation(host=...)`
   and `describe_capability(host=...)` should hide operations that do
   not apply to that host's deployment type.
9. **Catalog files are language-agnostic.** They contain no code paths,
   import names, or runtime types — only operation contracts.

## Build And CI Integration

- The four discovery tools are implemented once, against the catalog
  filesystem layout above. They have no operation-specific logic.
- A build step compiles `catalog/` into a server-side index for
  `find_operation` (BM25 or embedding-backed; embeddings are nice-to-have,
  not required given a bounded operation count).
- CI checks:
  - Every operation file has a corresponding implementation.
  - Every implementation has a catalog file.
  - Every `see_also.guides` reference resolves to a guide file.
  - Every `see_also.operations` reference resolves to another operation file.
  - JSON schemas in operation files validate against a meta-schema.
  - Tier 0 system prompt does not mention any specific `operation_id`.

## Symmetry With The Human Surface

Each Tier 1 tool maps directly to a CLI subcommand so humans navigate
the system the same way the agent does:

| Discovery tool | CLI |
| --- | --- |
| `describe_capability` | `agent describe [<domain>]` |
| `find_operation` | `agent find "<intent>" [--domain D] [--host H]` |
| `load_operation_schema` | `agent show <operation_id>` |
| `recall_guide` | `agent docs <topic_id>` |

This is not aesthetic — it is operationally important. When the agent
does something surprising, an admin can replay the discovery flow by
hand and see exactly what the agent saw at each step.
