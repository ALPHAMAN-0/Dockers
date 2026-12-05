# 1. Introduction and goals

The repo shows how to package five stacks in Docker containers, so a learner can run each one from
its own folder.

## Requirements overview

The system is a set of examples, not a service. Its main features are:

- Each example runs from its own folder with the commands in the root README.
- The Angular example builds the app in a Node 18 stage and serves it with Nginx on port 80.
- The React example runs the Create React App dev server on Node 20 on port 3000.
- The V8 Engine and Test Linux examples run an Ubuntu container with an SSH server for VS Code
  Remote-SSH, on ports 2222 and 2223.
- The WordPress example runs WordPress and MySQL 8.0 from one Compose file, with WordPress on port 8080.

The full list of requirements, with IDs and status, is in the [RTM](../05-rtm/README.md).

## Quality goals

| Priority | Quality goal | Motivation |
|----------|--------------|------------|
| 1 | Usability (learnability): a reader can run each example with the commands in the README | The README gives a run command per example, and each example is short (inferred goal). See [NFR-01 and FR-10](../05-rtm/README.md#functional-requirements). |
| 2 | Portability: each example runs on any host with Docker and Docker Compose | The examples depend only on Docker and Compose (see [§2](02-architecture-constraints.md)). [FR-09](../05-rtm/README.md#functional-requirements). |
| 3 | Reliability (reproducible builds): the same inputs give the same image | The examples mention pinned inputs in places, but several tags float. (inferred goal). [NFR-01](../05-rtm/README.md#non-functional-requirements). |
| 4 | Security (for a learning environment): no real credentials in committed files | The WordPress file uses placeholders, but the SSH Compose files set weak literal passwords. [NFR-02](../05-rtm/README.md#non-functional-requirements). |

## Stakeholders

| Role | Expectation |
|------|-------------|
| Maintainer | Keeps the examples correct and current, and documents what they do. |
| Learner | Clones the repo, runs one example and understands it. |
| Reviewer | Checks that the docs and the code agree. |

The roles are inferred from the repo layout. The repo does not name them.

**Evidence:** `README.md`, `ARCHITECTURE.md`, `Angular 19/angular-docker-app/Dockerfile`, `React/myapp/Dockerfile`, `V8 Engine/docker-compose.yml`, `Wordpress/docker-compose.yml`
