# 2. Architecture constraints

## Technical constraints
| Constraint | Source |
|------------|--------|
| The host needs Docker and Docker Compose. | [README](../../README.md), Prerequisites section |
| Angular example uses Node 18 for its build stage. | `Angular 19/angular-docker-app/Dockerfile` |
| React example uses Node 20. | `React/myapp/Dockerfile` |
| Ubuntu examples start from `ubuntu:latest`. | `V8 Engine/Dockerfile`, `Test Linux OS Connect With VS code/Dockerfile` |
| WordPress uses `wordpress:latest` and `mysql:8.0`. | `Wordpress/docker-compose.yml` |
| Host ports used: 80 (Angular image), 3000 (React), 4200 (Angular compose), 2222 and 2223 (SSH), 8080 (WordPress). | Dockerfiles and compose files |
| Remote development uses SSH on port 22 in the container. | `V8 Engine/Dockerfile` |

## Organisational constraints
- No CI workflow, no test runner configuration at the root, and no lint configuration at the root. (observed: no GitHub workflow folder and no package manifest at the repo root)
- The repo is public. Changes go through pull requests. (inferred from the repo name and the docs-as-code brief)

## Conventions
- Each example is a top-level folder named after its stack. Several names contain spaces, so shell commands must quote them. Source: [ARCHITECTURE.md](../../ARCHITECTURE.md), [CLAUDE.md](../../CLAUDE.md).
- Each example has its own `Dockerfile` and, where needed, its own Compose file.
- Each example has a numbered entry in the root README.
- Compose files use `version: '3.8'` in some files and omit it in others.
