# 2. Architecture constraints

These constraints come from the files in the repo. Versions are taken from the manifests and
Dockerfiles.

## Technical constraints

| Constraint | Background / evidence |
|------------|-----------------------|
| The host needs Docker and Docker Compose. | Root README, Prerequisites section. |
| The Angular example uses Angular `^19.0.0`, `@angular/cli` `^19.0.0` and TypeScript `~4.9.0`. | `Angular 19/angular-docker-app/package.json`. The TypeScript version is older than Angular 19 expects (inferred, see [R-05](11-risks-and-technical-debt.md)). |
| The Angular build stage uses `node:18`, and the serve stage uses `nginx:alpine`. | `Angular 19/angular-docker-app/Dockerfile`. |
| The React example uses React `^19.2.3`, `react-scripts` 5.0.1 and `node:20`. | `React/myapp/package.json`, `React/myapp/Dockerfile`. |
| The Ubuntu examples start from `ubuntu:latest` and install OpenSSH, git, sudo, curl, wget, build-essential and Python 3. | `V8 Engine/Dockerfile`, `Test Linux OS Connect With VS code/Dockerfile`. |
| The WordPress example uses `wordpress:latest` and `mysql:8.0`. | `Wordpress/docker-compose.yml`. |
| Published host ports: 80 (Angular image), 4200 (Angular Compose dev service), 3000 (React), 2222 and 2223 (SSH), 8080 (WordPress). | The Dockerfiles and Compose files. |
| Inside the Ubuntu containers, SSH listens on port 22 (`/usr/sbin/sshd -D`). | `V8 Engine/Dockerfile`, `Test Linux OS Connect With VS code/Dockerfile`. |
| The Angular build is run with `--prod`, which the Angular CLI may reject (inferred). | `Angular 19/angular-docker-app/Dockerfile`, see [R-06](11-risks-and-technical-debt.md). |

## Organisational constraints

Not applicable: none stated in the repo. The repo has no organisational rules, and the visible
facts are these. No CI workflow exists (no `.github/` folder). No LICENSE file exists, although the
Angular README says the project is MIT licensed (see [R-09](11-risks-and-technical-debt.md)).

## Conventions

- Each example is a top-level folder named after its stack. Several folder names contain spaces
  (`Angular 19`, `Test Linux OS Connect With VS code`), so shell commands quote them.
  Source: `ARCHITECTURE.md`, `CLAUDE.md`.
- Each example has its own `Dockerfile` and, where needed, its own Compose file. See
  [ADR-0002](../04-adr/0002-self-contained-example-folders.md).
- Each example has a numbered entry in the root README. The WordPress example has none.
- Three of the four Compose files start with `version: '3.8'`. The WordPress file has no version key.
- Commit messages in the history use prefixes such as `docs:`, `fix:` and `fix(security):`.

**Evidence:** `README.md`, `ARCHITECTURE.md`, `CLAUDE.md`, `Angular 19/angular-docker-app/package.json`, `Angular 19/angular-docker-app/Dockerfile`, `React/myapp/package.json`, `React/myapp/Dockerfile`, `V8 Engine/Dockerfile`, `Test Linux OS Connect With VS code/Dockerfile`, `Wordpress/docker-compose.yml`
