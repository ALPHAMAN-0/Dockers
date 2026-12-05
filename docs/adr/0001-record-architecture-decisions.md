# ADR-0001: Record architecture decisions

**Date**: 2026-12-05
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the date above is the day this record was written, not the date of any repo change.

## Context
The repository holds five Docker examples in separate folders. Each one makes choices about base images, ports, build steps and access. Those choices are visible only in the files themselves. No record explains why they were made. Future changes need a place to explain their reasons.

## Decision
We record architecture decisions as short Nygard-style ADRs in `docs/adr/`, one file per decision, using the template in [template.md](template.md).

## Alternatives Considered
### Alternative 1: Keep decisions only in the root README
- **Pros**: One file to read. Nothing new to maintain.
- **Cons**: The README describes how to run each example. It does not hold reasons or trade-offs, and it grows with every example.
- **Why not**: The README is the wrong place for reasons. (inferred)

### Alternative 2: Keep decisions in the root ARCHITECTURE.md only
- **Pros**: A file already exists at [ARCHITECTURE.md](../../ARCHITECTURE.md) and describes the stack and conventions.
- **Cons**: One long file. No numbering, status or history. Old decisions cannot be superseded cleanly.
- **Why not**: The file does not give each decision its own status and history. (inferred)

## Consequences
### Positive
- Each decision has a number, a status and a date (or `unknown`).
- Later changes can supersede an earlier ADR instead of rewriting it.

### Negative
- Authors must write a new file for each decision.

### Risks
- Decisions made before this record are backfilled from the code. Their reasons may be guesses, and those parts are marked `(inferred)`.
