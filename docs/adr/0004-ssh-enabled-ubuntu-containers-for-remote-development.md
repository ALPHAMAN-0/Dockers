# ADR-0004: Use SSH-enabled Ubuntu containers for remote development

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The `V8 Engine` and `Test Linux OS Connect With VS code` examples aim at developers who want a Linux build environment. The root README says they connect from VS Code with Remote-SSH. Both Dockerfiles start from `ubuntu:latest`, install git, OpenSSH, build-essential and Python 3, and run `sshd` in the foreground. Both create a user named `vscode`.

## Decision
We run an OpenSSH server inside an Ubuntu container. Each example maps the container's port 22 to a host port (2222 for V8 Engine, 2223 for Test Linux). The `vscode` user is the login account for Remote-SSH.

## Alternatives Considered
### Alternative 1: VS Code Dev Containers (devcontainer.json)
- **Pros**: VS Code builds and attaches to the container. No SSH setup.
- **Cons**: Needs a devcontainer config file, which the repo does not have.
- **Why not**: The repo does not say. (inferred) The examples predate or ignore this approach.

### Alternative 2: Attach a shell with docker exec
- **Pros**: No SSH server needed.
- **Cons**: Editors that expect SSH cannot use it.
- **Why not**: The repo does not say. (inferred)

## Consequences
### Positive
- Any SSH client, including VS Code Remote-SSH, can connect to a plain Linux environment.
- The environment stays the same across machines.

### Negative
- The Dockerfiles grant the `vscode` user passwordless sudo. That is a security risk, even for a learning environment.
- No password or public key is set for `vscode` in the Dockerfile, so the documented `ssh` command may not log in. (inferred from the Dockerfile, not tested)

### Risks
- The compose files set a `PASSWORD` variable that no file reads. Developers may assume it is the login password. See [risk R-07](../architecture/11-risks-and-technical-debt.md).
