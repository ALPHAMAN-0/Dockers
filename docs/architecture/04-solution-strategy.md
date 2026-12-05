# 4. Solution strategy

Each strategy point is a choice the code makes. Each one links to the ADR that explains it.

| Area | Choice | Why (source) | Decision record |
|------|--------|--------------|-----------------|
| Packaging | One Dockerfile per example, Compose where several services are needed. | Repo layout and root README. | [ADR-0002](../adr/0002-self-contained-example-folders.md) |
| Repo layout | One folder per example, no shared root build. | Root ARCHITECTURE.md conventions. | [ADR-0002](../adr/0002-self-contained-example-folders.md) |
| Angular build | Two-stage Dockerfile: Node 18 builds, Nginx Alpine serves. | `Angular 19/angular-docker-app/Dockerfile`. | [ADR-0003](../adr/0003-multi-stage-build-with-nginx-for-angular.md) |
| React runtime | Create React App dev server (`npm start`) on Node 20. | `React/myapp/Dockerfile`, `React/myapp/package.json`. | Not applicable: no ADR records this choice yet. Listed in [section 9](09-architecture-decisions.md). |
| Remote development | Ubuntu container with OpenSSH and a `vscode` user. | `V8 Engine/Dockerfile`. | [ADR-0004](../adr/0004-ssh-enabled-ubuntu-containers-for-remote-development.md) |
| Database | MySQL 8.0 as a separate Compose service, with named volumes. | `Wordpress/docker-compose.yml`. | [ADR-0005](../adr/0005-mysql-8-with-wordpress-via-compose.md) |
| Record of decisions | Nygard-style ADRs in `docs/adr/`. | This docs set. | [ADR-0001](../adr/0001-record-architecture-decisions.md) |

## Notes
- The strategy favours simple, runnable examples over shared code. Consequence: each example repeats setup steps.
- The React choice is inferred from the code. The repo does not explain it. (inferred)
