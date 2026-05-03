# Design Examples

Concrete reference artifacts that sit alongside the design documents in
`docs/design/*.md`. These are *examples*, not normative specs — they
exist so reviewers and implementers can see what the design actually
looks like in practice.

## Contents

- **`prompts/tier0-system-prompt.md`** — a fully-written Tier 0 system
  prompt. ~700 tokens. Conforms to all the rules in
  `01-context-tiers.md`.
- **`catalog/operations/trace.transaction.json`** — a complete example
  operation file for the `trace.transaction` operation, with full
  input/output schemas, error modes, and `see_also` references.
- **`catalog/operations/inspect.user.json`** — second example showing
  a simpler `inspect.*` operation, useful for contrast.
- **`catalog/guides/cloud-log-format.md`** — a guide that
  `trace.transaction` references via `see_also.guides`.
- **`catalog/api-quirks/log-source-naming.md`** — an API-quirk note
  that the same guide cross-references.

## How To Read These

Open `prompts/tier0-system-prompt.md` first to see what the agent
loads at session start. Then walk through the discovery flow as if you
were the agent:

1. The user asks: *"Why did user jdoe's login fail at 14:32 UTC
   yesterday on alpha-prod?"*
2. The agent reads Tier 0 (already loaded) and decides to call
   `find_operation("debug a single failed login for a specific user", host="alpha-prod")`.
3. `find_operation` returns candidates including `trace.transaction`
   (no txid yet, but the candidate's `when_to_use` hints that the
   agent will need one — this is also where it learns about
   `inspect.user.recent_logins`).
4. The agent calls `load_operation_schema("trace.transaction")`,
   which returns the contents of
   `catalog/operations/trace.transaction.json`.
5. Before composing the call, the agent notices `see_also.guides`
   contains `cloud-log-format`, and calls
   `recall_guide("cloud-log-format")` to understand log structure.

The example files mirror exactly what the agent receives at each step.
