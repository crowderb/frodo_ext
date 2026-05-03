# API Quirk: Log Source Naming

Loaded via `recall_guide("log-source-naming")` (api-quirks files are
addressed through the same `recall_guide` interface; see
`01-context-tiers.md`).

## The Quirk

PingAIC documentation, the admin console, and the actual log API do not
always agree on log source names. This causes operations that pass a
log source name to fail with `log_source_disabled` or empty results
when the name is technically wrong.

## Canonical Names (As Of This Document)

These are the names the cloud log API actually accepts:

- `am-everything`
- `am-access`
- `am-authentication`
- `am-config`
- `am-activity`
- `idm-everything`
- `idm-access`
- `idm-activity`
- `idm-sync`
- `idm-recon`
- `idm-authentication`
- `idm-config`
- `ctsstore-access`
- `userstore-access`
- `idrepo`

## Where Naming Drifts

- The console "Tail logs" UI shows shortened or capitalized variants
  (e.g., "AM Everything"). These are display labels, not API names.
- Older documentation references `am.everything` (dot-separated). Do
  not use this form; the cloud API expects hyphen-separated.
- Some IDM-side workflow logs are documented as `idm-workflow` but are
  actually delivered under `idm-everything`. There is no separate
  workflow source on the cloud API.

## Layer 2 Behavior

The Frodo Adapter normalizes log source names before calling the API:

- Unknown name → return `log_source_disabled` with the closest match
  in `error.context.suggested_source`.
- Display label (e.g., "AM Everything") → silently mapped to the
  canonical form, with a `warning` in the response envelope.
- Dot-separated legacy form → mapped to hyphen-separated, with a
  `warning`.

Operations that take a log source as input should accept any of these
forms; the adapter does the work.

## What To Tell The User

If the agent is helping a user pick a log source, prefer the canonical
hyphen-separated form. Do not echo the console display labels back to
the user — those are not stable.

## Related

- `cloud-log-format` (guide) — overall log API behavior.
- `pagination` (api-quirk) — log API pagination cursor behavior.
