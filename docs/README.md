# Dockers documentation

This folder holds the project documentation for the `Dockers` repository. The repository is a collection of Docker examples. Each top-level folder shows how to containerize one stack. The examples are described in the [root README](../README.md).

Generated from the code on 2026-12-05.

## What is in this folder

| Folder or file | Holds |
|----------------|-------|
| [architecture/README.md](architecture/README.md) | The arc42 architecture document, one file per section (12 sections). |
| [adr/README.md](adr/README.md) | Architecture Decision Records: why the repo is built the way it is. |
| [adr/template.md](adr/template.md) | Blank template for a new ADR. |
| [requirements/traceability-matrix.md](requirements/traceability-matrix.md) | Requirements, the design that covers each one, the code that implements it, and its tests. |

## Docs as code

These rules apply to every change in this repository.

- Docs live in the repo next to the code. They are Markdown files with Mermaid diagrams. Mermaid renders on GitHub.
- A change to the code that changes its behaviour, structure or setup changes the matching docs in the same pull request.
- A new architectural decision gets a new ADR in [adr/](adr/README.md). Never rewrite an accepted ADR. Supersede it with a new one and mark the old one superseded.
- Every new requirement gets a row in the [traceability matrix](requirements/traceability-matrix.md).
- Docs describe only what the code and config show. Mark inferred statements `(inferred)`.
- Never put secrets, real credentials, or personal data in docs. Name environment variables, but do not copy their values.

## Related files outside this folder

- [ARCHITECTURE.md](../ARCHITECTURE.md) and [CLAUDE.md](../CLAUDE.md) at the repo root are older notes about the same repo. They are not part of this docs set.
