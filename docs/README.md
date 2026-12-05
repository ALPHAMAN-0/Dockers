# Dockers: documentation

The Dockers repository is a collection of Docker examples. Each top-level folder shows how to
containerize one stack: an Angular 19 app, a React app, two Ubuntu containers with SSH for
VS Code Remote-SSH, and a WordPress site with MySQL. The examples are described in the
[root README](../README.md).

## The five pillars

| # | Pillar | What it answers | Start here |
|---|--------|-----------------|------------|
| 1 | Docs as Code | How these docs are written, reviewed and kept current | [01-docs-as-code](01-docs-as-code/README.md) |
| 2 | arc42 | The whole architecture, in 12 standard sections | [02-arc42](02-arc42/README.md) |
| 3 | C4 model | Architecture diagrams: context → containers → components → code | [03-c4-model](03-c4-model/README.md) |
| 4 | ADR (MADR) | Why each significant technical decision was made | [04-adr](04-adr/README.md) |
| 5 | RTM | Requirement → design → code → test, and the gaps | [05-rtm](05-rtm/README.md) |

## Where to start

| You are… | Read |
|----------|------|
| New to the project | [arc42 §1 Introduction](02-arc42/01-introduction-and-goals.md), then [C4 Level 1](03-c4-model/01-system-context.md) and [Level 2](03-c4-model/02-container.md) |
| About to change the code | [Docs as Code guide](01-docs-as-code/README.md) and [ADR index](04-adr/README.md) |
| Reviewing or testing | [Traceability matrix](05-rtm/README.md) |
| Running or deploying it | [arc42 §7 Deployment view](02-arc42/07-deployment-view.md) |

## Other documentation

- [ARCHITECTURE.md](../ARCHITECTURE.md): older architecture notes for the same repo, written before this docs set. It is not part of this docs set.
- [CLAUDE.md](../CLAUDE.md): notes for coding assistants working in the repo. It is not part of this docs set.
- [README.md](../README.md): the root README that describes each example and its run command.

## Status

| Generated | Commit | Scope |
|-----------|--------|-------|
| 2026-12-06 | `c4cebfb` | Whole repository. Migrated from the 2026-12-05 layout (arc42 in `docs/architecture/`, ADRs in `docs/adr/`, RTM in `docs/requirements/`) to the five-pillar layout. |
