---
status: accepted
date: 2026-02-07
decision-makers: project maintainers
---

# Use SSH-enabled Ubuntu containers for remote development

## Context and Problem Statement

The `V8 Engine` and `Test Linux OS Connect With VS code` examples aim at developers who want a
Linux build environment. The root README says they connect from VS Code with Remote-SSH. How
should the container give the editor a login to a plain Linux environment?

## Decision Drivers

* VS Code Remote-SSH must be able to connect without extra tooling
* The environment should be the same on every machine
* The setup should stay simple enough for a learning example

## Considered Options

* An OpenSSH server inside an `ubuntu:latest` container, with a `vscode` login user
* VS Code Dev Containers (`devcontainer.json`)
* Attaching a shell with `docker exec`

## Decision Outcome

Chosen option: "An OpenSSH server inside an `ubuntu:latest` container, with a `vscode` login
user", because any SSH client, including VS Code Remote-SSH, can connect to a plain Linux
environment, and the environment stays the same across machines. Each example maps the
container's port 22 to a host port: 2222 for V8 Engine and 2223 for Test Linux.

### Consequences

* Good, because any SSH client, including VS Code Remote-SSH, can connect to a plain Linux environment.
* Good, because the environment stays the same across machines.
* Bad, because both Dockerfiles grant the `vscode` user passwordless sudo. That is a security
  risk, even for a learning environment.
* Bad, because no password or public key is set for `vscode` in the Dockerfiles, so the
  documented `ssh` login may not work (inferred from the Dockerfiles, not tested).
* Bad, because the Compose files set a `PASSWORD` variable that no file reads. Developers may
  assume it is the login password. See [R-07](../02-arc42/11-risks-and-technical-debt.md).

### Confirmation

Both `V8 Engine/Dockerfile` and `Test Linux OS Connect With VS code/Dockerfile` start
`/usr/sbin/sshd -D` and create the `vscode` user. Their Compose files publish port 22 as 2222
and 2223. Compliance is checked by reading these files; the SSH login itself has not been run.

## Pros and Cons of the Options

### VS Code Dev Containers (`devcontainer.json`)

* Good, because VS Code builds and attaches to the container, and no SSH setup is needed.
* Bad, because it needs a devcontainer configuration file, which the repo does not have.
* Neutral, because the repo does not say why it was not chosen (inferred). The examples
  predate this approach or ignore it (inferred).

### Attaching a shell with `docker exec`

* Good, because no SSH server is needed.
* Bad, because editors that expect SSH cannot use it.
* Neutral, because the repo does not say why it was not chosen (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`V8 Engine/Dockerfile`, `V8 Engine/docker-compose.yml`,
`Test Linux OS Connect With VS code/Dockerfile`,
`Test Linux OS Connect With VS code/docker-compose.yml`, `README.md`. The earliest evidence is
2026-02-07, when the first of these Dockerfiles was added. The original reasoning was not
recorded; points marked (inferred) are reconstructed.
