# agent-ops

**A self-hosted control plane for AI agents that run on your own hardware.**

> Status: **design phase — no code committed yet.**
> This repository exists to document the architecture and roadmap *before*
> implementation, so the design can be reviewed by people who actually run
> agents in production. Feedback on the design is more valuable to me right
> now than a premature commit.

---

## Why

Running agents outside a hosted product means owning everything around them:
scheduling, retries, credential isolation, browser automation, remote hosts,
model routing, and observability. Most agent frameworks stop at the model call
and leave the rest as "deployment problems".

This project treats the **operational layer** as the product.

## What it does (target)

| Capability | Description |
|---|---|
| **Multi-surface runtime** | The same agent core driven from CLI, messaging gateways (Telegram, Discord, …), a web UI, and cron. One session model, many entry points. |
| **Profile isolation** | Separate state, memory, and credentials per profile. No cross-profile leakage, enforced at the filesystem level, not by convention. |
| **Model routing** | Per-task provider selection with cost ceilings and automatic fallback. Premium models only where output quality decides the outcome; cheap models for everything else. |
| **Tool layer** | Terminal, filesystem, browser automation, HTTP, and MCP servers, all with the same permission and audit model. |
| **Scheduled workloads** | Cron-driven pipelines with resume, backoff, and a persisted execution log. |
| **Remote operations** | Drive and diagnose Linux hosts and NAS devices over SSH, with read-only triage separated from mutating actions. |
| **Observability** | Every tool call, token spend, and failed run is recorded locally and queryable. |

## Non-goals

- Not a hosted SaaS. Everything runs on hardware I control.
- Not a model provider. The goal is to make whatever model is available *useful*.
- Not a general-purpose framework. It is shaped around my own workloads first.

## Roadmap

- [ ] **Phase 0 — Foundations**
  Profile-scoped state layout, secret handling, structured run logging.
- [ ] **Phase 1 — Scheduling & execution**
  Durable job queue, retry/backoff, execution journal, per-job model policy.
- [ ] **Phase 2 — Tooling**
  Unified tool permission model, MCP server registry, browser sandbox.
- [ ] **Phase 3 — Remote operations**
  SSH-backed host inventory, read-only diagnostic recipes, guarded mutations.
- [ ] **Phase 4 — Cost & routing**
  Token accounting per job, provider fallback chains, budget enforcement.
- [ ] **Phase 5 — Observability**
  Run replay, failure clustering, spend dashboards.

## Design principles

1. **The operational layer is the product.** Model quality is table stakes.
2. **Fail loud, fail early.** A silent partial success is worse than an error.
3. **Credentials never enter transcripts.** Values are masked at the boundary.
4. **Read-only by default.** Destructive actions require explicit intent.
5. **Local-first.** No external dependency that I cannot inspect or replace.

## Feedback wanted

I would particularly like input on:

- **Model routing policy** — how to decide per-task when a premium model is worth it.
- **Job durability** — checkpoint/resume semantics for long-running agent loops.
- **Tool permission granularity** — where the line between read-only and mutating should sit.
- **Cost visibility** — what level of spend reporting is actually useful in practice.

## Status

Design is in progress. Implementation starts after the roadmap above is settled.
If you are working on something similar, I would be glad to compare notes —
especially on the parts where I have not yet found a good answer.

---

*Repository intentionally contains no source code at this stage.*
