# ADR-0002: Keep each example in its own self-contained folder

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The repository holds five unrelated examples. They use different stacks: Angular with Node 18, React with Node 20, Ubuntu with SSH, and WordPress with MySQL. The root has no package manifest and no shared configuration. The root README tells the reader to `cd` into one folder and run it. The root ARCHITECTURE.md states that each example is independent. A learner who opens one example should not need to understand the others.

## Decision
We keep each example in its own top-level folder with its own `Dockerfile` and, where needed, its own Compose file. We do not add shared root-level build or orchestration files.

## Alternatives Considered
### Alternative 1: One root docker-compose.yml that starts every example
- **Pros**: One command could start everything.
- **Cons**: Ports would clash (for example 2222 and 2223 for SSH, 3000 and 4200 for dev servers). Unrelated stacks would start together.
- **Why not**: The repo does not say. (inferred) Port layout and the README's per-folder run steps suggest one example at a time.

### Alternative 2: Shared base Dockerfile used by all Ubuntu examples
- **Pros**: Less duplication.
- **Cons**: The two Ubuntu examples would need a shared file and build arguments.
- **Why not**: The repo does not say. The two Ubuntu Dockerfiles are copies of each other, so duplication was accepted. (inferred)

### Alternative 3: Workspace tooling (for example npm workspaces) at the root
- **Pros**: One install step for the JavaScript examples.
- **Cons**: Angular and React use different Node versions and toolchains.
- **Why not**: The repo does not say. (inferred)

## Consequences
### Positive
- Each folder runs on its own, as the root README describes.
- Changing one example cannot break another.

### Negative
- Shared content is copied. The two Ubuntu examples have almost identical Dockerfiles.

### Risks
- Copies drift apart over time. Changes to one Ubuntu example may not reach the other.
