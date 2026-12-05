# 1. Introduction and goals

## Purpose
The repository is a collection of Docker examples. Each example shows how to package one stack or environment in a container and run it. The root [README](../../README.md) describes the examples and how to run each one.

## Examples in the repo
- **Angular 19** (`Angular 19/angular-docker-app`): an Angular app. The Dockerfile builds it with Node 18 and serves it with Nginx.
- **React** (`React/myapp`): a Create React App project. The Dockerfile runs it on Node 20.
- **V8 Engine** (`V8 Engine`): an Ubuntu container with an SSH server for VS Code Remote-SSH, on port 2222.
- **Test Linux OS Connect With VS code** (`Test Linux OS Connect With VS code`): the same kind of container, on port 2223.
- **WordPress** (`Wordpress`): a Compose file that runs WordPress with MySQL 8.0, on port 8080.

## Key features
- Each example runs from its own folder.
- Angular and React images are built from a Dockerfile.
- Two Ubuntu containers accept SSH connections for remote development.
- WordPress and its database start together from one Compose file.

## Quality goals
1. **Learnability**: a reader can run each example from its folder with the commands in the README.
2. **Self-containment**: each example works without the others (see [ADR-0002](../adr/0002-self-contained-example-folders.md)).
3. **Reproducibility**: the same build gives the same result on another machine. (inferred goal; the code only partly supports it, see [section 10](10-quality-requirements.md))

## Stakeholders
| Role | Interest |
|------|----------|
| Repository maintainers | Keep the examples correct and current. |
| Learners who clone the repo | Run an example and understand it. |
| Reviewers of changes | Check that docs and code agree. |

Roles are inferred from the repo layout. The repo does not name them.
