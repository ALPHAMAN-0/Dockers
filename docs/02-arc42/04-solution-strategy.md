# 4. Solution strategy

The strategy favours simple, runnable examples over shared code. Each row is a choice the code
makes. The decision records are in [04-adr](../04-adr/README.md).

| Goal or problem | Approach | Decision |
|-----------------|----------|----------|
| Packaging of each stack | One Dockerfile per example, and a Compose file where several services are needed. | [ADR-0002](../04-adr/0002-self-contained-example-folders.md) |
| Repo layout | One folder per example and no shared root build. | [ADR-0002](../04-adr/0002-self-contained-example-folders.md) |
| Small Angular image | A two-stage Dockerfile: Node 18 builds, Nginx Alpine serves. | [ADR-0003](../04-adr/0003-multi-stage-build-with-nginx-for-angular.md) |
| React runtime | The Create React App dev server (`npm start`) on Node 20, in a single-stage image. | No ADR yet. See [§9](09-architecture-decisions.md#choices-without-a-record). |
| Remote editing in a Linux environment | An Ubuntu container with OpenSSH and a `vscode` user, for VS Code Remote-SSH. | [ADR-0004](../04-adr/0004-ssh-enabled-ubuntu-containers-for-remote-development.md) |
| WordPress data store | MySQL 8.0 as a separate Compose service, with named volumes. | [ADR-0005](../04-adr/0005-mysql-8-with-wordpress-via-compose.md) |
| Record of decisions | MADR records in `docs/04-adr/`. | [ADR-0001](../04-adr/0001-use-markdown-architectural-decision-records.md) |
| Quality goal 1 (usability) | A run command in the root README for each example. | [FR-10 in the RTM](../05-rtm/README.md#functional-requirements) |
| Quality goal 2 (portability) | Each example needs only Docker and Compose. | [ADR-0002](../04-adr/0002-self-contained-example-folders.md) |
| Quality goal 3 (reproducible builds) | Lock file for the React build and pinned tags for the database. Other tags float (see [R-08](11-risks-and-technical-debt.md)). | [NFR-01 in the RTM](../05-rtm/README.md#non-functional-requirements) |
| Quality goal 4 (security) | Placeholder passwords in the WordPress file. Weak literal passwords remain in the SSH files (see [R-07](11-risks-and-technical-debt.md)). | [NFR-02 in the RTM](../05-rtm/README.md#non-functional-requirements) |

## Notes

- The strategy trades duplication for independence. Each example repeats its setup steps, and the
  two Ubuntu examples have almost identical Dockerfiles.
- The React choice of a dev server in a container is inferred from the code. The repo does not
  explain it (inferred).

**Evidence:** `README.md`, `ARCHITECTURE.md`, `Angular 19/angular-docker-app/Dockerfile`, `React/myapp/Dockerfile`, `React/myapp/package.json`, `V8 Engine/Dockerfile`, `Wordpress/docker-compose.yml`
