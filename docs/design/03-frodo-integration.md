# frodo Integration — Layer 1 Transport

## Position In The Architecture

Layer 1 is the transport layer: authentication, token cache, multi-tenant
state, REST calls to the PingAIC APIs, and the deployment-type quirks
(cloud / forgeops / classic). The platform reuses the existing
[frodo](https://github.com/rockcarver/frodo) project for Layer 1 rather
than reimplementing it.

This is a deliberate, time-bounded reuse. frodo solves a hard problem
(broad PingAIC API coverage with consistent auth across deployment
types) that the platform would otherwise have to solve from scratch.
Replacing parts of frodo is on the table, but only when a specific gap
or friction is observed and measured — see "Replacement Criteria" at
the end of this document.

## Why Reuse, Not Reimplement

frodo provides:

- A broad module catalog (~50 modules) covering AM admin, IDM
  configuration, ESVs, cloud logs, promotion APIs, journeys, scripts,
  policies, SAML, OAuth2, and more.
- Working authentication for service accounts, admin users, and bearer
  tokens, including auto-refresh.
- An encrypted connection profile store at `~/.frodo/Connections.json`
  with a master-key model (`~/.frodo/masterkey.key`) and per-profile
  AES-256-GCM encryption of secrets.
- An encrypted token cache at `~/.frodo/TokenCache.json` that persists
  across processes.
- Multi-instance state (since frodo-lib 4.x), so multiple tenants can
  be addressed in a single process.
- ESV crypto (encrypt/decrypt with source or target tenant keys).
- Deployment-type awareness (cloud vs forgeops vs classic) baked into
  the operations.

Reimplementing this surface in another language is months of work that
contributes nothing the user sees. The platform focuses its effort on
Layer 2 (domain operations) and Layer 3 (agent surfaces), which is
where the actual product value lives.

## Two Modes Of Reuse

The platform supports both modes, chosen per-deployment based on the
runtime language picked for Layer 2/3.

### Mode A — Subprocess (CLI invocation)

The platform shells out to `frodo` (the CLI from
[frodo-cli](https://github.com/rockcarver/frodo-cli)) for each transport
call.

**Pros**
- Works from any host language. No Node.js linkage required for Layer 2/3.
- Reuses frodo's existing connection profiles and token cache verbatim.
- Easy to upgrade frodo independently of the platform.

**Cons**
- Per-call subprocess startup cost (tens of milliseconds, sometimes more).
- Output parsing required; the CLI is human-oriented in places.
- Streaming results (e.g., log tails) is awkward through subprocess pipes.

This is the default for Phase 1. Latency is acceptable for interactive
agent sessions, and the language-agnostic property is worth the cost.

### Mode B — Sidecar (frodo-lib over local IPC)

A small Node.js sidecar process loads `frodo-lib` directly and exposes
the subset of operations Layer 2 needs over local IPC (Unix domain
socket or HTTP on localhost). Layer 2 (in any language) calls the
sidecar.

**Pros**
- No subprocess-per-call cost.
- Streaming and long-lived connections are natural.
- Can expose richer error objects than CLI exit codes.

**Cons**
- Adds a process to manage (lifecycle, health, restart).
- Sidecar protocol is custom; needs its own versioning.

Mode B is a Phase 2+ optimization, not a Phase 1 requirement. The
platform is designed so Layer 2 calls into a `Frodo Adapter` interface
(below) that hides which mode is in use; switching modes is a Layer 1
implementation change, invisible to Layer 2 and above.

## Frodo Adapter — The Layer 1 Interface Layer 2 Uses

Layer 2 never calls the `frodo` CLI or `frodo-lib` directly. It calls
the **Frodo Adapter**, a thin internal interface that exposes only what
Layer 2 needs and normalizes errors into the Layer 2 error model.

The adapter's surface is intentionally narrow. The catalog of Layer 2
operations is the only thing that determines which adapter methods
exist; we do not pre-emptively wrap all of frodo.

Adapter responsibilities:

1. **Connection resolution.** Given a host alias (or full base URL) +
   optional realm, hand back a handle the rest of the adapter can use.
   Internally, this consults frodo's connection profiles.

2. **Authentication and token management.** Ensure the handle has a
   valid token before each call; if not, trigger frodo's login flow
   (admin user, service account JWK, or bearer token, depending on the
   profile). The adapter relies on frodo's auto-refresh; it does not
   re-implement it.

3. **Per-domain transport methods.** A small set of methods, one per
   conceptual transport call needed by Layer 2. Examples:
   - `getManagedObject(handle, type, id, fields)`
   - `queryManagedObjects(handle, type, filter, fields)`
   - `exportJourney(handle, treeId, options)` — including resolved nodes and scripts
   - `getScript(handle, scriptId)`
   - `fetchLogs(handle, source, start, end, txid?, filter?)`
   - `listEsvs(handle, type)` and `getEsv(handle, type, name)`
   - `exportConfigManifest(handle, kinds)` — for `diff.environment`

4. **Error normalization.** Map frodo errors and exit codes into the
   fixed set of Layer 2 transport error codes (`auth_failed`,
   `transport_5xx`, `rate_limited`, etc.). Domain-specific errors
   (e.g., "txid not found in window") stay in Layer 2 — the adapter
   reports the API result, Layer 2 interprets it.

5. **Capability reporting.** Given a handle, report the deployment type
   (cloud / forgeops / classic) and any feature flags that gate Layer 2
   operations. This is what feeds `find_operation(host=...)` filtering
   in Tier 1.

The adapter does **not** expose:

- Raw HTTP, raw URLs, or raw response bodies.
- frodo's full module surface — only what Layer 2 calls.
- frodo's CLI flags or formatting options.

## Connection Profiles And Credentials

The platform reuses frodo's connection profile store as the source of
truth for "which tenants do I have credentials for."

- Profile creation and rotation is done with `frodo conn` commands. The
  platform documents this; it does not replicate it.
- The platform's CLI accepts a profile alias (matching frodo's alias
  matching rules) for any operation that takes `host`.
- Environment variable overrides (`FRODO_HOST`, `FRODO_USERNAME`,
  `FRODO_PASSWORD`, `FRODO_NO_CACHE`, `FRODO_TOKEN_CACHE_PATH`,
  `FRODO_MASTER_KEY_KEY`, `FRODO_CONNECTION_PROFILES_PATH_KEY`) work
  unchanged.
- The MCP server runs under a service identity that has read access to
  the relevant `~/.frodo/` directory. Multi-user deployment topology is
  out of scope for Phase 1.

The platform does not add its own credential store. If frodo's
encryption model is insufficient for an environment (e.g., HSM-backed
keys), that is a Layer 1 change to frodo or a sidecar that proxies
credential acquisition — not a parallel store inside the platform.

## Multi-Tenant Behavior

frodo-lib 4.x supports multiple instances per process. The adapter uses
this directly when in Mode B, holding one frodo instance per active
host. In Mode A, each subprocess invocation already has its own state,
so multi-tenancy comes for free.

Layer 2's tuple-based artifact references (`{host, realm, type, id,
content_hash}`) are the platform-side mechanism that makes multi-tenant
reasoning safe. The adapter only sees one host at a time per call;
joining across hosts is Layer 2's job.

## Streaming And Pagination

- **Pagination** is hidden inside the adapter. Layer 2 receives complete
  result sets or explicit "manifest + cursor" objects when sets are too
  large to materialize. Adapter callers never see raw `_pagedResultsCookie`.
- **Streaming logs** is supported via an adapter method that returns an
  async iterator (Mode B) or a chunked stdout reader (Mode A). Layer 2
  consumes the iterator; agent surfaces decide how to surface streaming
  to the user.

## Observed Frodo Gaps (As Of This Design)

The platform inherits frodo's gaps. These are documented here so they
inform Layer 2 operation design and replacement decisions.

- **No first-class IDM script source read.** `frodo.idm.script` exposes
  evaluation but not "read the source of stored IDM script X." If
  Layer 2 needs IDM script sources, it goes through `frodo.idm.config`
  raw export and parses.
- **No IDM custom endpoint script support.** Custom endpoints
  (`/openidm/endpoint/*`) are not exposed.
- **No IDM BPMN workflow support.** The `frodo.cloud.iga.workflow`
  module is IGA workflow templates, not IDM BPMN.
- **No self-service / progressive profile flows.**
- **No classic AM audit log API.** Only the cloud log API is wrapped.

If Layer 2 needs any of the above, the adapter grows a dedicated method
that calls the underlying API directly (still as a subprocess if Mode A,
or via a custom sidecar method if Mode B), and the operation file
documents that this path bypasses frodo proper.

## Replacement Criteria (When To Stop Using Frodo For Something)

Replacing parts of frodo is allowed but always justified by a measured
gap, not a preference. Triggers:

1. **Required API not in frodo.** Adapter has to call the API directly
   anyway; if more than two operations need the same un-wrapped API,
   build a small native client for that API surface and route through it.
2. **Performance floor unmet.** A common Layer 2 operation has its
   latency dominated by Layer 1 overhead in Mode A, and Mode B does not
   close the gap. (Measure first; subprocess cost is real but rarely
   the bottleneck for interactive agent sessions.)
3. **Streaming behavior fundamentally incompatible.** Logs or
   long-running operations cannot be expressed cleanly through frodo's
   surface.
4. **Frodo project health.** If frodo's release cadence or maintenance
   slows to the point where critical fixes are unavailable, the
   platform takes over the affected modules with a fork or
   reimplementation.

When a replacement is justified, it is scoped to **one adapter method**
or **one frodo module**, not the whole transport. The adapter's
internal switch ("for this operation, use frodo; for this one, use our
native client") is invisible to Layer 2.

## Versioning And Upgrade Strategy

- The platform pins a specific frodo-cli (Mode A) or frodo-lib (Mode B)
  version in its dependency manifest. Pinned versions are upgraded
  deliberately, with a CI run against the recorded fixture suite.
- The Frodo Adapter has its own internal version. Adapter upgrades are
  tested independently of frodo upgrades.
- When frodo introduces a breaking change (these have happened — e.g.,
  the 1.x → 2.x removal of singletons, the 4.x deprecations listed in
  frodo's README), the platform absorbs the change inside the adapter.
  Layer 2 and above do not see frodo version churn.

## Operating Notes For Phase 1

- Default to Mode A. Subprocess invocation works in any host language
  and is sufficient for interactive agent latencies.
- Pin frodo-cli at a known-good version in the platform's
  build/install instructions. Do not use floating versions.
- Use frodo's `~/.frodo/Connections.json` directly as the connection
  registry; the platform CLI's `agent describe` lists profiles by
  reading this store via the adapter.
- Document the two ways credentials reach frodo (profiles file +
  env vars) in the platform's user-facing usage doc, not just here.

## What Layer 2 Sees, Concretely

For a Layer 2 operation like `trace.transaction`:

1. Layer 2 calls `adapter.fetchLogs(handle, "am-everything", start, end, txid)`.
2. Adapter resolves `handle` to a frodo connection profile, ensures
   token validity (via frodo), and invokes the underlying call (Mode A:
   `frodo log fetch ...`; Mode B: `frodo.cloud.log.fetch(...)`).
3. Adapter returns log entries as a normalized array, or a
   `transport_*` error object.
4. Layer 2 parses entries into journey path + script error structure
   per its own logic.
5. Layer 2 returns the full operation envelope to Layer 3.

frodo is invisible to anything above the adapter. That invisibility is
what allows the platform to evolve its Layer 1 strategy without
disturbing the rest of the system.
