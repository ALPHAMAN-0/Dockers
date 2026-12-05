# arc42 architecture documentation

This is the architecture document for the `Dockers` repository, written in the arc42 template (see https://arc42.org). The repository is a set of independent Docker examples. Each example has its own folder with a `Dockerfile` and, in some cases, a Compose file. Two examples are Angular 19 and React apps. Two are Ubuntu containers with an SSH server for VS Code remote development. One is a WordPress site with a MySQL database. The repo has no shared code and no shared build.

## Sections

1. [Introduction and goals](01-introduction-and-goals.md)
2. [Architecture constraints](02-architecture-constraints.md)
3. [Context and scope](03-context-and-scope.md)
4. [Solution strategy](04-solution-strategy.md)
5. [Building block view](05-building-block-view.md)
6. [Runtime view](06-runtime-view.md)
7. [Deployment view](07-deployment-view.md)
8. [Crosscutting concepts](08-crosscutting-concepts.md)
9. [Architecture decisions](09-architecture-decisions.md)
10. [Quality requirements](10-quality-requirements.md)
11. [Risks and technical debt](11-risks-and-technical-debt.md)
12. [Glossary](12-glossary.md)

Decisions are recorded in [../adr/README.md](../adr/README.md). Requirements are in [../requirements/traceability-matrix.md](../requirements/traceability-matrix.md).
