# Requirements Traceability Matrix

The repo has no requirements document. The requirements below come from the root README, from the
README in `Angular 19/angular-docker-app`, from the run commands in the Compose files, and from what
the code does. Rows marked `Inferred from code` are not written down in the repo. The requirements were
traced against commit `c4cebfb` on 2026-12-06.

**Status legend:** `Implemented` (code exists and does what the requirement says) ·
`Partial` (some of it exists) · `Not implemented` (stated but missing in code) ·
`Unverified` (code exists, but reading it cannot tell whether it works) · `Removed`
(dropped, kept for history).

## Functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| FR-01 | The Angular example builds the app in a Node stage and serves the build with Nginx on port 80. | `README.md` | [§7](../02-arc42/07-deployment-view.md), [ADR-0003](../04-adr/0003-multi-stage-build-with-nginx-for-angular.md), [C4 L2](../03-c4-model/02-container.md) | `Angular 19/angular-docker-app/Dockerfile` | None (no automated test) | Partial |
| FR-02 | The Angular example runs a development server in Docker Compose on port 4200. | `Angular 19/angular-docker-app/README.md` | [§7](../02-arc42/07-deployment-view.md), [§11](../02-arc42/11-risks-and-technical-debt.md) | `Angular 19/angular-docker-app/docker-compose.yml` | None (no automated test) | Partial |
| FR-03 | The Angular welcome page shows the heading "Welcome to Angular Docker App!". | Inferred from code | [§5](../02-arc42/05-building-block-view.md), [C4 L3](../03-c4-model/03-component.md#angular-example) | `Angular 19/angular-docker-app/src/app/app.component.html` | `Angular 19/angular-docker-app/src/app/app.component.spec.ts` (cannot run as configured) | Partial |
| FR-04 | The React example runs on Node 20, installs dependencies and starts the dev server on port 3000. | `README.md` | [§7](../02-arc42/07-deployment-view.md), [§4](../02-arc42/04-solution-strategy.md) | `React/myapp/Dockerfile` | None (no automated test) | Implemented |
| FR-05 | The React start page shows a "Learn React" link. | Inferred from code | [§5](../02-arc42/05-building-block-view.md), [C4 L3](../03-c4-model/03-component.md#react-example) | `React/myapp/src/App.js` | `React/myapp/src/App.test.js` | Implemented |
| FR-06 | The V8 Engine example runs an Ubuntu container with an SSH server on host port 2222 for VS Code Remote-SSH. | `README.md` | [§6](../02-arc42/06-runtime-view.md), [ADR-0004](../04-adr/0004-ssh-enabled-ubuntu-containers-for-remote-development.md) | `V8 Engine/Dockerfile`, `V8 Engine/docker-compose.yml` | None (no automated test) | Partial |
| FR-07 | The Test Linux example runs an Ubuntu container with an SSH server on host port 2223 for VS Code Remote-SSH. | `README.md` | [§6](../02-arc42/06-runtime-view.md), [ADR-0004](../04-adr/0004-ssh-enabled-ubuntu-containers-for-remote-development.md) | `Test Linux OS Connect With VS code/Dockerfile`, `Test Linux OS Connect With VS code/docker-compose.yml` | None (no automated test) | Partial |
| FR-08 | WordPress and MySQL 8.0 start together from one Compose file, and WordPress is published on host port 8080. | Inferred from code | [§6](../02-arc42/06-runtime-view.md), [ADR-0005](../04-adr/0005-mysql-8-with-wordpress-via-compose.md), [C4 deployment](../03-c4-model/05-deployment.md) | `Wordpress/docker-compose.yml` | None (no automated test) | Implemented |
| FR-09 | Each example lives in its own folder with its own Dockerfile or Compose file. | `README.md` | [§4](../02-arc42/04-solution-strategy.md), [ADR-0002](../04-adr/0002-self-contained-example-folders.md) | `Angular 19/angular-docker-app/Dockerfile`, `React/myapp/Dockerfile`, `V8 Engine/Dockerfile`, `Wordpress/docker-compose.yml` | None (no automated test) | Implemented |
| FR-10 | The root README gives the run command for each example. | `README.md` | [§7](../02-arc42/07-deployment-view.md), [QS-05](../02-arc42/10-quality-requirements.md) | `README.md` | None (no automated test) | Partial |

## Non-functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| NFR-01 | Image builds use pinned inputs (lock files and fixed image tags) so that results repeat. | Inferred from code | [§10](../02-arc42/10-quality-requirements.md), [§11](../02-arc42/11-risks-and-technical-debt.md) | `React/myapp/package-lock.json`, `Angular 19/angular-docker-app/Dockerfile` | None (no automated test) | Partial |
| NFR-02 | Committed config holds no real credentials. Passwords are placeholders or are set outside the repo. | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md), [§10](../02-arc42/10-quality-requirements.md) | `Wordpress/docker-compose.yml`, `V8 Engine/docker-compose.yml`, `Test Linux OS Connect With VS code/docker-compose.yml` | None (no automated test) | Partial |
| NFR-03 | The WordPress and MySQL containers restart automatically and keep their data in named volumes. | Inferred from code | [§8 Persistence](../02-arc42/08-crosscutting-concepts.md#persistence), [QS-06](../02-arc42/10-quality-requirements.md) | `Wordpress/docker-compose.yml` | None (no automated test) | Implemented |

## Coverage summary

| Measure | Count |
|---------|-------|
| Requirements | 13 (10 FR, 3 NFR) |
| With an automated test | 2 (FR-05 runs; FR-03 has a spec file that cannot run as configured) |
| Implemented / Partial / Not implemented / Unverified / Removed | 5 / 8 / 0 / 0 / 0 |
| Source | 4 from README files, 9 inferred from code |

## Gaps

### Requirements without a runnable automated test

FR-01, FR-02, FR-03, FR-04, FR-06, FR-07, FR-08, FR-09, FR-10, NFR-01, NFR-02, NFR-03. Twelve of
thirteen. FR-03 has a spec file, but its runner config is missing and its expected text is wrong.

### Partial requirements (what is missing)

- FR-01: the Dockerfile copies a lock file that is not in the Angular folder, and `.dockerignore`
  excludes the HTML, CSS and environment files that the build needs. See [R-01](../02-arc42/11-risks-and-technical-debt.md) and [R-02](../02-arc42/11-risks-and-technical-debt.md).
- FR-02: the Compose service builds the final Nginx stage, which has no Node, and runs `npm start`
  there. Port 4200 is published, but Nginx serves on port 80. See [R-03](../02-arc42/11-risks-and-technical-debt.md).
- FR-03: the bootstrap file imports an app module file that does not exist, so the component is not
  declared in a module. The spec expects different heading text. See [R-04](../02-arc42/11-risks-and-technical-debt.md) and [R-12](../02-arc42/11-risks-and-technical-debt.md).
- FR-06 and FR-07: no password or key is set for the `vscode` user, so the documented SSH login may
  fail (inferred from the Dockerfiles, not tested). See [R-07](../02-arc42/11-risks-and-technical-debt.md).
- FR-10: the root README does not list the WordPress example, although its diagram includes it.
- NFR-01: the Angular lock file is missing, and image tags such as `ubuntu:latest` and
  `wordpress:latest` are not pinned. See [R-08](../02-arc42/11-risks-and-technical-debt.md).
- NFR-02: the two Ubuntu Compose files set weak literal passwords for the SSH user, which no file
  reads. The WordPress file uses placeholders. See [R-07](../02-arc42/11-risks-and-technical-debt.md).

### Documented features missing from the code

- The Angular README says the project is MIT licensed. No LICENSE file exists. See [R-09](../02-arc42/11-risks-and-technical-debt.md).
- The Angular config refers to a Karma config and a test entry file that are not in the repo, so its
  `npm test` script cannot run. See [R-12](../02-arc42/11-risks-and-technical-debt.md).

### Other notes

- No CI workflow exists, so no requirement has an automated check run on each change ([R-16](../02-arc42/11-risks-and-technical-debt.md)).
- Git history shows injected code that was removed in 2026 ([R-15](../02-arc42/11-risks-and-technical-debt.md)). This does not change any row above.
