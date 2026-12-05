# agent-ops — Roadmap

Companion document to the README. Tracks what is decided, what is open, and
what is deliberately deferred.

Last updated: 2026-12-05

---

## Status legend

- `[x]` decided
- `[~]` in progress
- `[ ]` open
- `[-]` deferred / out of scope

---

## Phase 0 — Foundations  `[~]`

| Item | Status | Notes |
|---|---|---|
| Profile-scoped state layout | `[x]` | Each profile owns its own home directory; no shared mutable state. |
| Secret handling at the boundary | `[x]` | Secrets are read from environment/credential files at call time, never written into transcripts or logs. |
| Structured run logging | `[~]` | JSONL run journal; needs a stable event schema before it can be queried. |
| Configuration layering | `[ ]` | Default → profile → job. Precedence rules still undefined. |

**Open questions**

- Should the run journal be a single append-only file per profile, or one per
  job? Per-job is easier to delete; per-profile is easier to query.
- How should a job record "I deliberately did not use a tool" so that it can
  be distinguished from "the tool was unavailable"?

---

## Phase 1 — Scheduling & execution  `[ ]`

| Item | Status | Notes |
|---|---|---|
| Durable job queue | `[ ]` | Must survive a host restart without double-running a job. |
| Retry / backoff policy | `[ ]` | Per-job; exponential with jitter, capped attempts, dead-letter state. |
| Execution journal | `[ ]` | Per-run record of tool calls, tokens, wall-clock, and outcome. |
| Per-job model policy | `[ ]` | Which provider/quality tier a job is allowed to use. |
| One-shot vs recurring | `[ ]` | Recurring jobs need "last successful run" semantics, not just "last run". |

**Open questions**

- Checkpoint/resume semantics for long agent loops: what is the unit of
  progress that can be checkpointed mid-loop? Tool call? Message turn?
  Neither feels right — a turn can contain a dozen tool calls.
- How should a scheduled job interact with an interactive session? Sharing
  state feels risky; isolation means re-reading context every run.

---

## Phase 2 — Tooling  `[ ]`

| Item | Status | Notes |
|---|---|---|
| Unified permission model | `[ ]` | One mechanism across terminal, filesystem, browser, HTTP, MCP. |
| MCP server registry | `[ ]` | Health checks, auth refresh, per-profile enablement. |
| Browser sandbox | `[ ]` | Isolated profile, residential egress, per-domain policy. |
| Output verification | `[ ]` | Rendered output must be inspected, not inferred from logs. |
| Credential redaction | `[ ]` | Mask at the tool boundary, before anything is logged. |

**Open questions**

- MCP servers authenticate with OAuth on remote hosts; the refresh flow is
  where the failure modes live. How should a failed refresh be surfaced so it
  is not mistaken for "the tool is broken"?
- Browser egress: a shared proxy pool means one bad IP degrades many jobs.
  Should egress be per-job or per-profile?

---

## Phase 3 — Remote operations  `[ ]`

| Item | Status | Notes |
|---|---|---|
| Host inventory | `[ ]` | Hosts, capabilities, OS, reachable services. |
| Read-only triage recipes | `[ ]` | Common failure modes encoded as composable checks. |
| Guarded mutations | `[ ]` | Destructive actions need explicit intent and an audit trail. |
| Unified timeline | `[ ]` | Correlate events across several hosts into one ordered view. |

**Open questions**

- Prove-it-is-broken requires a control group: a permission check that passes
  for the operator can still fail for the service account. Where should the
  control group live so it is always run?
- Evidence standards: "the log says skip" is not evidence of success. Which
  assertions are strong enough to report as verified?

---

## Phase 4 — Cost & routing  `[ ]`

| Item | Status | Notes |
|---|---|---|
| Token accounting per job | `[ ]` | Cost per run, per job, per provider. |
| Provider fallback chains | `[ ]` | Ordered by quality tier and cost, with explicit health checks. |
| Budget enforcement | `[ ]` | Hard ceilings per job and per period; refuse rather than warn. |
| Daily quota reset handling | `[ ]` | Some providers reset daily; schedule around the boundary. |

**Open questions**

- How to decide when a premium model is worth its price? The current heuristic
  is "output quality decides whether the run succeeds", but that is not
  measurable before the run.
- Fallback on rate-limit versus fallback on quality failure are different
  policies and should probably not share one mechanism.

---

## Phase 5 — Observability  `[ ]`

| Item | Status | Notes |
|---|---|---|
| Run replay | `[ ]` | Reconstruct a run's tool-call sequence exactly. |
| Failure clustering | `[ ]` | Group failures by signature across jobs and hosts. |
| Spend dashboard | `[ ]` | Daily/weekly cost per surface. |
| Notification routing | `[ ]` | Push only what needs a human; suppress the rest. |

**Open questions**

- Alert fatigue: a watchdog that fires on every blip trains you to ignore it.
  What is the right threshold, and what should the recovery signal look like?

---

## Deliberately out of scope

- `[-]` Multi-tenant SaaS deployment
- `[-]` Model fine-tuning or hosting
- `[-]` Mobile client
- `[-]` Public plugin marketplace

---

## Open questions across all phases

1. **What is the right unit of durable progress** in a long agent loop? (§1)
2. **How should a permission check be proven** to be meaningful for the process
   that actually runs the job? (§3)
3. **When is a premium model worth its price**, and can that be decided before
   the run rather than after? (§4)
4. **What is the correct alerting threshold** for a system that runs unattended
   for weeks? (§5)
