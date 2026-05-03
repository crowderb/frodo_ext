# Guide: Cloud Log Format

This is a reference document the agent loads via
`recall_guide("cloud-log-format")` when an operation points at it. It
captures things that are not in any catalog schema but matter for
correct reasoning about cloud log results.

## What The Cloud Log API Returns

PingAIC's cloud log API serves structured JSON log records from named
**log sources**. Each record carries:

- `timestamp` — ISO-8601 UTC.
- `transactionId` — correlation id propagated across AM and IDM for a
  single request. This is the txid that `trace.transaction` operates on.
- `payload` — the meaningful body of the event. Shape varies by source.
- `source` — the log source the record came from (see below).
- `type` — secondary classification within the source.

Records are returned in pages. Pagination state is hidden by Layer 2;
you do not need to handle cursors directly.

## Log Sources That Matter For Diagnostics

| Source | What it carries |
| --- | --- |
| `am-everything` | All AM events: journey traversal, node execution, scripted decision results, authentication outcomes. Primary source for journey debugging. |
| `am-access` | High-level AM access records. Useful for "did this request reach AM at all?" — too coarse for journey-level diagnosis. |
| `am-authentication` | Authentication subsystem events. Subset of `am-everything`. |
| `idm-everything` | All IDM events: managed object operations, mappings, scripts (IDM-side), workflow. |
| `idm-sync` | IDM synchronization events. Useful for mapping debugging. |
| `idm-recon` | IDM reconciliation events. |
| `ctsstore-access` / `userstore-access` / `idrepo` | Datastore-level access. Rarely needed for journey diagnosis. |

Important quirks are documented separately in
`api-quirks/log-source-naming.md`.

## How A Single Request Looks Across Logs

A user login that traverses AM → IDM produces records in both
`am-everything` and `idm-everything`, sharing the same
`transactionId`. The agent should:

1. Use the txid to query both sources when reconstructing a request.
2. Merge by timestamp.
3. Treat AM-side and IDM-side errors as distinct categories — IDM
   errors during a login often surface as "the journey succeeded but
   the post-login provisioning failed."

`trace.transaction` does this merge for the agent. Other operations
that take a txid should follow the same pattern.

## Identifying Script Errors In Log Records

AM script errors appear in `am-everything` records with:

- `payload.eventName` containing `AM-NODE-LOGIN-COMPLETED` (or similar)
  with an `outcome` of `ERROR`.
- A nested object with `script` metadata: `name`, `id`, `language`,
  and a `stack` or `message` field describing the failure.

The script id in the record is the AM script id, which is callable
through `inspect.script` to retrieve the body.

IDM script errors appear in `idm-everything` records with:

- A different shape, typically `payload.exception` containing the
  thrown error.
- Script source is **not** retrievable through a first-class operation
  for IDM scripts (current frodo gap). Layer 2 may surface this as a
  warning.

## Time Windows And Retention

- Cloud log retention is typically 30 days. Operations that allow a
  window check this and refuse windows that exceed retention with a
  `window_exceeds_retention` error.
- Wide windows are allowed but may rate-limit. The cloud log API
  applies per-tenant rate limits; the adapter surfaces these as
  `rate_limited` errors with `context.retry_after_seconds`.
- For interactive debugging, prefer narrow windows (the default 24h is
  usually right). Widen only when the txid is not found.

## What This Guide Does Not Cover

- Classic AM audit log format. The cloud log API is the only log surface
  the platform currently exposes.
- Custom log filtering syntax. The Layer 2 operations that take filter
  parameters document the supported filter shape per operation.
- Log forwarding to external SIEMs. That is a tenant-level
  configuration concern, not a platform one.

## Related

- `api-quirks/log-source-naming.md` — naming differences between
  documentation and actual API responses.
- `api-quirks/pagination.md` — pagination cursor semantics.
- `transaction-id-propagation` (guide) — how txids are generated and
  flow through the platform.
