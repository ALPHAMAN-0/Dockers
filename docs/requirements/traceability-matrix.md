# Requirements traceability matrix

Generated from the code on 2026-12-05. This repo has no requirements document. The requirements below come from the root README, from the README in `Angular 19/angular-docker-app`, and from what the code does. Requirements marked `Inferred from code` are not written down in the repo.

## Status legend
- **Implemented**: the code or config does what the requirement says. Not run during this review.
- **Partial**: some of the code exists, but a step is missing or broken as written. See the Gaps list.
- **Not implemented**: described in docs but missing in code.
- **Unverified**: cannot be decided from static reading.

Design links point to the arc42 sections and ADRs. Verification shows test files where they exist.

## Requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| FR-01 | The Angular example builds the app in a Node stage and serves the build with Nginx on port 80. | README.md | [§7](../architecture/07-deployment-view.md), [ADR-0003](../adr/0003-multi-stage-build-with-nginx-for-angular.md) | `Angular 19/angular-docker-app/Dockerfile` | None (no automated test) | Partial |
| FR-02 | The Angular example runs a development server in Docker Compose on port 4200. | `Angular 19/angular-docker-app/README.md` | [§7](../architecture/07-deployment-view.md), [§11](../architecture/11-risks-and-technical-debt.md) | `Angular 19/angular-docker-app/docker-compose.yml` | None (no automated test) | Partial |
| FR-03 | The Angular welcome page shows a heading that says "Welcome to Angular Docker App!". | Inferred from code | [§5](../architecture/05-building-block-view.md) | `Angular 19/angular-docker-app/src/app/app.component.html` | `Angular 19/angular-docker-app/src/app/app.component.spec.ts` (cannot run as configured) | Partial |
| FR-04 | The React example runs on Node 20, installs dependencies and starts the dev server on port 3000. | README.md | [§7](../architecture/07-deployment-view.md) | `React/myapp/Dockerfile` | None (no automated test) | Implemented |
| FR-05 | The React start page shows a "Learn React" link. | Inferred from code | [§5](../architecture/05-building-block-view.md) | `React/myapp/src/App.js` | `React/myapp/src/App.test.js` | Implemented |
| FR-06 | The V8 Engine example runs an Ubuntu container with an SSH server on host port 2222 for VS Code Remote-SSH. | README.md | [§6](../architecture/06-runtime-view.md), [ADR-0004](../adr/0004-ssh-enabled-ubuntu-containers-for-remote-development.md) | `V8 Engine/Dockerfile`, `V8 Engine/docker-compose.yml` | None (no automated test) | Partial |
| FR-07 | The Test Linux example runs an Ubuntu container with an SSH server on host port 2223 for VS Code Remote-SSH. | README.md | [§6](../architecture/06-runtime-view.md), [ADR-0004](../adr/0004-ssh-enabled-ubuntu-containers-for-remote-development.md) | `Test Linux OS Connect With VS code/Dockerfile`, `Test Linux OS Connect With VS code/docker-compose.yml` | None (no automated test) | Partial |
| FR-08 | WordPress and MySQL 8.0 start together from one Compose file and WordPress is published on host port 8080. | Inferred from code | [§6](../architecture/06-runtime-view.md), [ADR-0005](../adr/0005-mysql-8-with-wordpress-via-compose.md) | `Wordpress/docker-compose.yml` | None (no automated test) | Implemented |
| FR-09 | Each example lives in its own folder with its own Dockerfile or Compose file. | README.md | [§4](../architecture/04-solution-strategy.md), [ADR-0002](../adr/0002-self-contained-example-folders.md) | `Angular 19/angular-docker-app/Dockerfile`, `React/myapp/Dockerfile`, `V8 Engine/Dockerfile`, `Wordpress/docker-compose.yml` | None (no automated test) | Implemented |
| FR-10 | The root README gives the run command for each example. | README.md | [§7](../architecture/07-deployment-view.md) | `README.md` | None (no automated test) | Partial |
| NFR-01 | Image builds use pinned inputs (lock files and fixed image tags) so results repeat. | Inferred from code | [§10](../architecture/10-quality-requirements.md), [§11](../architecture/11-risks-and-technical-debt.md) | `React/myapp/package-lock.json`, `Angular 19/angular-docker-app/Dockerfile` | None (no automated test) | Partial |
| NFR-02 | Committed config holds no real credentials. Passwords are placeholders or are set outside the repo. | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md), [§10](../architecture/10-quality-requirements.md) | `Wordpress/docker-compose.yml`, `V8 Engine/docker-compose.yml` | None (no automated test) | Partial |

## Coverage summary
- Requirements: 12 in total, 10 functional (FR) and 2 non-functional (NFR).
- With automated tests: 2 (FR-03, FR-05). FR-03's spec cannot run as configured, so only FR-05 has a runnable test.
- Status: 4 Implemented, 8 Partial, 0 Not implemented, 0 Unverified.
- Source: 4 from the README files, 8 inferred from code.

## Gaps

### Requirements without automated tests
FR-01, FR-02, FR-04, FR-06, FR-07, FR-08, FR-09, FR-10, NFR-01, NFR-02. Ten of twelve.

### Partial requirements (what is missing)
- FR-01: the Dockerfile copies a lock file that is not in the Angular folder. `.dockerignore` excludes HTML, CSS and environment files that the build needs. See [R-01](../architecture/11-risks-and-technical-debt.md) and [R-02](../architecture/11-risks-and-technical-debt.md).
- FR-02: the compose service builds the final Nginx stage, which has no Node, and runs `npm start` there. Port 4200 is published, but Nginx serves on port 80. See [R-03](../architecture/11-risks-and-technical-debt.md).
- FR-03: the bootstrap file imports an app module file, but that file does not exist. The component is not declared in a module. The spec expects different heading text. See [R-04](../architecture/11-risks-and-technical-debt.md) and [R-12](../architecture/11-risks-and-technical-debt.md).
- FR-06 and FR-07: no password or key is set for the `vscode` user, so the documented SSH login may fail. (inferred from the Dockerfiles) See [R-07](../architecture/11-risks-and-technical-debt.md).
- FR-10: the root README does not list the WordPress example, though its diagram does.
- NFR-01: the Angular lock file is missing, and image tags such as `ubuntu:latest` and `wordpress:latest` are not pinned.
- NFR-02: the two Ubuntu compose files set weak literal passwords for the SSH user. The WordPress file uses placeholders.

### Documented features missing from the code
- The Angular README says the project is MIT licensed. No LICENSE file exists in the repo. See [R-09](../architecture/11-risks-and-technical-debt.md).
- The Angular config file refers to a Karma config and a test entry file that are not in the repo. Its `npm test` script cannot run. See [R-12](../architecture/11-risks-and-technical-debt.md).
