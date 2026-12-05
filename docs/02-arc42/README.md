# arc42: architecture of the Dockers examples

The Dockers repository is a set of independent Docker examples. Each example is a folder with its
own `Dockerfile` and, in some cases, a Compose file. Two examples are Angular 19 and React apps.
Two are Ubuntu containers with an OpenSSH server for VS Code Remote-SSH. One is a WordPress site
with a MySQL 8.0 database. The repo has no shared code, no shared build and no hosting. Decisions
are in [04-adr](../04-adr/README.md); diagrams are in [03-c4-model](../03-c4-model/README.md); requirements are in
[05-rtm](../05-rtm/README.md).

| § | Section | Summary for this project |
|---|---------|--------------------------|
| 1 | [Introduction and goals](01-introduction-and-goals.md) | The five examples, the four quality goals, and the roles that use them. |
| 2 | [Architecture constraints](02-architecture-constraints.md) | Versions and ports fixed by the files; no CI, no LICENSE file, and the conventions for folders and Compose files. |
| 3 | [Context and scope](03-context-and-scope.md) | A learning repo that runs on a developer machine. The external systems are Docker, the registries, VS Code and the browser. |
| 4 | [Solution strategy](04-solution-strategy.md) | One folder per example, a two-stage Angular build, SSH containers for remote editing, and a Compose file for WordPress. |
| 5 | [Building block view](05-building-block-view.md) | The five example folders, and the source inside the Angular and React apps. |
| 6 | [Runtime view](06-runtime-view.md) | Four scenarios: the Angular build, the React start, the SSH login and the WordPress start. |
| 7 | [Deployment view](07-deployment-view.md) | Local Docker only; the run commands, the host ports and the environment variable names. |
| 8 | [Crosscutting concepts](08-crosscutting-concepts.md) | Access for the SSH user, configuration, persistence in named volumes, and the build approach. |
| 9 | [Architecture decisions](09-architecture-decisions.md) | The five ADRs, and the one choice that has no ADR. |
| 10 | [Quality requirements](10-quality-requirements.md) | Usability, portability, reliability and security, with scenarios. |
| 11 | [Risks and technical debt](11-risks-and-technical-debt.md) | Broken builds, weak default passwords, unpinned tags, and what the git history shows. |
| 12 | [Glossary](12-glossary.md) | Docker, Compose, Angular, React and the acronyms used in these docs. |

## Quick tour

For a ten-minute overview, read [§1](01-introduction-and-goals.md), [§3](03-context-and-scope.md),
[§4](04-solution-strategy.md) and [§5](05-building-block-view.md). Then open
[C4 Level 2](../03-c4-model/02-container.md) for the picture.

**Evidence:** `README.md`, `ARCHITECTURE.md`, `Angular 19/angular-docker-app/Dockerfile`, `React/myapp/Dockerfile`, `V8 Engine/Dockerfile`, `Wordpress/docker-compose.yml`
