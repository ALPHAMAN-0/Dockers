# 12. Glossary

| Term | Definition |
|------|------------|
| ADR | Architecture Decision Record: a short file that records one decision. See [04-adr](../04-adr/README.md). |
| Angular | A TypeScript web framework. The example uses version 19. |
| arc42 | The architecture document template used in this folder. See [README](README.md). |
| Build stage | The first `FROM` in a multi-stage Dockerfile. It builds the app. |
| C4 model | A set of diagrams at four zoom levels. See [03-c4-model](../03-c4-model/README.md). |
| Compose (Docker Compose) | A tool that starts several containers from one YAML file. The examples name it `docker-compose.yml`. |
| Container | A running instance of an image. |
| Create React App | A starter tool for React projects. Its dev server runs on `npm start`. |
| Dockerfile | A text file with the steps to build a Docker image. |
| Host port | A port on the developer's machine. Compose maps it to a container port, such as 2222 to 22. |
| Image | A packaged, read-only template for containers, such as `node:18`. |
| MADR | Markdown Architectural Decision Records, the ADR format used here (version 4). |
| MySQL | A database server. The example uses version 8.0. |
| Multi-stage build | A Dockerfile with more than one `FROM`. Only the last stage becomes the image. |
| Named volume | Docker-managed storage that outlives a container. |
| Nginx | A web server. The Angular image uses `nginx:alpine` to serve static files. |
| Node.js | A JavaScript runtime. The builds use Node 18 (Angular) and Node 20 (React). |
| npm | The package manager that installs Node dependencies. |
| OpenSSH (`sshd`) | The OpenSSH server daemon. It runs in the Ubuntu containers. |
| Remote-SSH | A VS Code feature that edits files on a remote machine over SSH. |
| RTM | Requirements traceability matrix. See [05-rtm](../05-rtm/README.md). |
| sudo (NOPASSWD) | A sudo rule that runs commands without a password. |
| WordPress | A content management system. It runs from the `wordpress:latest` image. |
