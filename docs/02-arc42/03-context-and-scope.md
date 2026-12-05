# 3. Context and scope

The system is teaching material. It has no users in the service sense, no backend, and no
customer data. Learners and developers clone the repo and run one example on their own machine.

## Business context

| Actor / partner | What it sends to the system | What it gets back |
|-----------------|-----------------------------|-------------------|
| Developer (learner) | Docker and Compose commands, and edits made in VS Code | Running containers, a web page on a local port, or an SSH login |
| Maintainer | Changes to Dockerfiles, Compose files and sample apps | The same examples, kept up to date |

## Technical context

| Interface | Protocol / format | Channel |
|-----------|-------------------|---------|
| Docker image registry (Docker Hub) | Image pull over HTTPS | Every Dockerfile and Compose file names base images. |
| npm registry | Package install over HTTPS | The Angular and React image builds run `npm install`. The React lock file pins versions. |
| SSH client (VS Code Remote-SSH) | SSH | Ports 2222 and 2223 on the host. Login user is `vscode`. |
| Web browser | HTTP | Ports 80 (Angular image), 3000 (React), 4200 (Angular Compose dev service), 8080 (WordPress). |
| Environment variables | Compose `environment:` entries | Names are listed in [§7](07-deployment-view.md). Values are not copied here. |

The diagram of this context is [C4 Level 1: System context](../03-c4-model/01-system-context.md).

## Scope

In scope: the Dockerfiles, the Compose files, the sample Angular and React apps, and the root
README and notes.

Out of scope: hosted deployment, production traffic, databases with real data, cloud services and
CI pipelines. None of these exist in the repo.

**Evidence:** `README.md`, `ARCHITECTURE.md`, `Angular 19/angular-docker-app/Dockerfile`, `React/myapp/Dockerfile`, `V8 Engine/docker-compose.yml`, `Test Linux OS Connect With VS code/docker-compose.yml`, `Wordpress/docker-compose.yml`
