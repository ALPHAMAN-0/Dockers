# 12. Glossary

| Term | Meaning in this repo |
|------|----------------------|
| arc42 | The architecture document template used in this folder. See [README](README.md). |
| ADR | Architecture Decision Record. A short file that records one decision. See [../adr/README.md](../adr/README.md). |
| Angular | A TypeScript web framework. The example uses version 19. |
| Build stage | The first `FROM` in a multi-stage Dockerfile. It builds the app. |
| Compose (Docker Compose) | A tool that starts several containers from one YAML file. The file is named docker-compose.yml in the examples. |
| Create React App | A starter tool for React projects. Its dev server runs on `npm start`. |
| Dockerfile | A text file with the steps to build a Docker image. |
| Image | A packaged, read-only template for containers, such as `node:18`. |
| Container | A running instance of an image. |
| Host port | A port on the developer's machine. Compose maps it to a container port, such as 2222 to 22. |
| Multi-stage build | A Dockerfile with more than one `FROM`. Only the last stage becomes the image. |
| Named volume | Docker-managed storage that outlives a container. |
| Nginx | A web server. The Angular image uses `nginx:alpine` to serve static files. |
| Node.js | A JavaScript runtime. The builds use Node 18 (Angular) and Node 20 (React). |
| npm | The package manager that installs Node dependencies. |
| Remote-SSH | A VS Code feature that edits files on a remote machine over SSH. |
| RTM | Requirements traceability matrix. See [../requirements/traceability-matrix.md](../requirements/traceability-matrix.md). |
| sshd | The OpenSSH server daemon. Runs in the Ubuntu containers. |
| sudo (NOPASSWD) | A sudo rule that runs commands without a password. |
| WordPress | A content management system. Runs from the `wordpress:latest` image. |
| MySQL | A database server. The example uses version 8.0. |
