# Layer 2 — Domain Operations

## What Layer 2 Is

Layer 2 is the actual product. It is the set of deterministic, composable
operations that reflect the questions admins ask, expressed at the level
they ask them. Each Layer 2 operation:

- has a stable `operation_id` and a single catalog file (see
  `01-context-tiers.md`),
- takes structured inputs and returns structured outputs,
- composes 1..N Layer 1 (transport) calls,
- never speaks raw HTTP to the agent or the user,
- has explicit semantics for retries, partial results, and errors,
- can be called identically from the CLI and from the MCP server.

Layer 2 is **not** a wrapper around the PingAIC REST surface. The shape
of Layer 2 follows admin intent. If an intent maps cleanly to one API
call, the Layer 2 operation is thin. If an intent requires fan-out across
multiple endpoints, log queries, and result joining, the Layer 2
operation is thick. The Layer 1 boundary absorbs the difference.

## Operation Taxonomy

Five top-level categories. The taxonomy is closed — new operations
extend an existing category rather than creating a new one. This is what
keeps Tier 0's operation taxonomy from drifting.

### `inspect.*` — Read One Resolved Artifact

Returns a single artifact with all dependencies resolved into the same
response, suitable for both human inspection and agent reasoning.

Examples:
- `inspect.user` — managed user with selected fields and key cross-references.
- `inspect.journey` — journey with nodes, scripts, and resolved bindings.
- `inspect.script` — script source, metadata, and references back to journeys/nodes that use it.
- `inspect.realm` — realm config with feature flags and active services.

Resolution depth is part of the contract. `inspect.journey` always returns
nodes inline; whether it returns full script bodies inline vs script ids
is documented per operation.

### `diff.*` — Structured Comparison

Compares two artifacts, almost always across hosts (e.g., SANDBOX vs
DEV), and returns a structured diff classified by drift kind:

- `added` / `removed`
- `changed` (with field-level deltas)
- `equivalent` (semantically same but byte-different — e.g., reordered
  arrays, normalized whitespace)

Examples:
- `diff.journey` — compare two journeys including their referenced scripts.
- `diff.script` — compare two scripts, body and metadata.
- `diff.environment` — high-level scan of a class of artifacts (all
  journeys, all scripts) between two hosts; returns a manifest, not full
  bodies.

Diff outputs are the input to promotion planning (`apply.*_promotion`)
and to LLM reasoning about whether drift is intentional.

### `trace.*` — Follow Runtime Evidence

Operations that take a runtime identifier (transaction id, session id,
correlation id) and reconstruct what happened.

Examples:
- `trace.transaction` — txid → journey path, node sequence, script errors.
- `trace.user_journey` — user + time window → recent journey traversals
  with outcomes.

Trace operations always return **time-bounded** results and always cite
the underlying log source(s). They never silently skip events that fall
outside the queried window.

### `correlate.*` — Join Across Artifacts

Multi-source joins that cannot be expressed as a single inspect or trace.
These are typically the highest-value operations.

Examples:
- `correlate.script_error_to_users` — given a script id and a time
  window, return the set of users who hit the error.
- `correlate.journey_changes_to_failures` — given a journey id, recent
  changes (from audit), and recent failures (from logs), surface
  candidate causal links.

Correlate operations explicitly state the strength of their join
("definitive" / "heuristic") and the assumptions they made.

### `apply.*` — Writes (Gated)

Any operation that modifies tenant state. Always behind the
plan-and-confirm gate (see `04-agent-surfaces.md`). Returns:

- a structured **plan** before execution (the agent must surface this
  to the user),
- a structured **result** after execution that is itself diffable
  against the pre-state.

Examples:
- `apply.journey_promotion` — promote one journey from host A to host B,
  with optional script body inclusion.
- `apply.script_update` — update one script, given its source.
- `apply.esv_set` — set an ESV value (with explicit "secret" handling).

`apply.*` operations are the smallest set in the catalog. Most admin
work that *looks* like a write is actually diagnosis followed by a
deliberate, reviewed write — keeping the write surface narrow forces
that workflow.

## Operation Naming Conventions

`<category>.<noun>[.<qualifier>]`

- Lowercase, dot-separated.
- `<noun>` is from the domain vocabulary in Tier 0 (`user`, `journey`,
  `script`, `realm`, `esv`, `transaction`, `environment`, `policy`, …).
- `<qualifier>` is optional and only used when one noun has multiple
  meaningful operations in the same category — e.g.,
  `inspect.user.recent_logins` vs `inspect.user`.

The catalog file name matches the `operation_id` exactly:
`catalog/operations/<operation_id>.json`.

## Input Conventions

Every operation accepts at minimum a way to identify the tenant:

```
host:    string  (alias from connection profiles or full base URL)
realm:   string  (defaults to the host's default realm if applicable)
```

`diff.*` operations take two hosts:

```
host_a:  string
host_b:  string
realm_a: string  (optional — defaults to host_a's default realm)
realm_b: string  (optional — defaults to host_b's default realm)
```

Time-bounded operations take an explicit window:

```
start:                ISO-8601 timestamp
end:                  ISO-8601 timestamp
or
time_window_hours:    number  (relative to now)
```

Operations never silently default to "the last hour" — the window must
be explicit, even if the CLI fills it in from a flag.

## Output Conventions

Every operation returns a top-level envelope:

```json
{
  "operation_id": "trace.transaction",
  "catalog_version": "2026.05.0",
  "host": "alpha-prod",
  "ok": true,
  "result": { "...": "..." },
  "warnings": [
    { "code": "...", "message": "...", "context": { "...": "..." } }
  ],
  "diagnostics": {
    "underlying_calls": 4,
    "elapsed_ms": 812,
    "log_sources": ["am-everything", "idm-everything"]
  }
}
```

- `ok` is a boolean. A partial-success operation reports `ok: true` plus
  warnings, never `ok: false` with partial data.
- `result` shape is per the operation's `output_schema`.
- `warnings` are non-fatal issues the agent must surface to the user
  when relevant.
- `diagnostics` is metadata the LLM should not feed to the user verbatim
  but may use to choose follow-up actions.

## Error Model

Errors are returned as structured objects, never thrown across the Layer
2 boundary:

```json
{
  "operation_id": "trace.transaction",
  "ok": false,
  "error": {
    "code": "txid_not_found",
    "message": "No log entries match the supplied transaction id within the requested window.",
    "retryable": false,
    "suggested_action": "Widen the time window, or use trace.user_journey if only the user is known.",
    "context": {
      "txid": "abc-123",
      "window": "2026-05-01T00:00:00Z..2026-05-02T00:00:00Z"
    }
  },
  "diagnostics": { "...": "..." }
}
```

`error.code` values come from the operation's catalog file
(`error_modes`). The agent's reaction to each code is constrained by
`suggested_action`, which steers it away from blind retries.

Layer 1 transport errors (auth failure, network error, 5xx) are mapped
into a small fixed set of Layer 2 error codes:

- `auth_failed`
- `auth_token_refresh_failed`
- `transport_unreachable`
- `transport_5xx`
- `rate_limited` (with `retry_after_seconds` in `context`)
- `internal_unexpected` (a Layer 1 surprise that did not fit the above)

Operations may add their own domain-specific codes on top.

## Concurrency, Retries, And Idempotency

- Read operations (`inspect.*`, `diff.*`, `trace.*`, `correlate.*`) are
  idempotent and safe to retry. Layer 2 implementations may retry
  internal Layer 1 calls on `transport_5xx` and `rate_limited` (with
  exponential backoff capped at the operation's documented limit).
- Write operations (`apply.*`) are **never** retried automatically. A
  retry of an `apply.*` is the user's decision, surfaced as a new call.
- Concurrency: a single agent session may have multiple operations in
  flight against multiple hosts. The platform is responsible for
  isolating per-host transport state (token cache, refresh, etc.) so
  that concurrent calls cannot interleave credentials.

## Multi-Tenant Reasoning

Every artifact reference inside Layer 2 outputs is a tuple, not a string:

```json
{
  "ref": {
    "host": "alpha-prod",
    "realm": "alpha",
    "type": "journey",
    "id": "Login",
    "content_hash": "sha256:..."
  }
}
```

Why this matters:

- `diff.*` operations work on tuples; they cannot accidentally compare
  artifacts from the wrong host.
- The agent caches resolved artifacts by `content_hash` rather than by
  `(host, id)`, so cross-environment diffs are cheap when the artifacts
  happen to be identical.
- Promotion plans express their intent as "make `(host_b, realm, type, id)`
  match `(host_a, realm, type, id)` at `content_hash X`" — which is
  reviewable in a way that "promote the login journey" is not.

## Catalog ↔ Implementation Contract

The catalog file and the implementation are two views of the same thing.
Both are in the same repo and validated against each other at build
time.

CI checks (authoritative):

- Every catalog `operation_id` resolves to an implementation entry-point.
- Every implementation entry-point has a catalog file.
- The implementation's input/output schemas (generated from types or
  hand-authored) match the catalog file's referenced schemas exactly.
- Every `error_modes[].code` in the catalog file is producible by the
  implementation.
- Every `see_also.operations` and `see_also.guides` reference resolves.

A failed catalog/implementation contract check fails the build. There is
no "publish a catalog change in advance of the implementation" workflow.

## Adding A New Operation (Authoritative Workflow)

A new operation is one PR with three files:

1. `catalog/operations/<operation_id>.json` — the catalog file.
2. The implementation in the Layer 2 codebase, pointing at Layer 1
   transport calls.
3. A test that exercises the operation against a recorded fixture (no
   live tenant required for the basic CI gate; live-tenant tests are a
   separate, opt-in suite).

If the operation requires a new guide, add `catalog/guides/<topic>.md`
and reference it from `see_also.guides`.

If the operation surfaces a vendor quirk that other operations might
also hit, add `catalog/api-quirks/<quirk>.md` and reference it.

## What Layer 2 Does Not Do

- It does not own authentication. That is Layer 1.
- It does not own the LLM-facing protocol (MCP). That is Layer 3.
- It does not own user input parsing or chat history. That is Layer 3.
- It does not paginate for the agent's benefit. Operations either return
  a complete result or return a manifest the agent can use to fetch
  more — pagination concerns stay below Layer 2.

## Initial Operation Set (Phase 1 Targets)

The minimum set required to make the platform compelling on the
diagnostic use case. Each is a candidate first-PR deliverable.

- `inspect.user`
- `inspect.user.recent_logins`
- `inspect.journey`
- `inspect.script`
- `trace.transaction`
- `correlate.script_error_to_users`
- `diff.journey`
- `diff.environment`

Phase 1 is read-only by design. `apply.*` operations follow once the
diagnostic surface is exercised against a real tenant and the
plan-and-confirm gate is implemented in Layer 3.
