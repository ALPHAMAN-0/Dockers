# ADR-0005: Run WordPress with a MySQL 8.0 service in one Compose file

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
WordPress needs a MySQL-compatible database. The `Wordpress` folder has only a Compose file. It runs the official `wordpress:latest` image and a `mysql:8.0` service. Database settings are passed as environment variables. Data is kept in named volumes.

## Decision
We run WordPress and MySQL 8.0 as two services in one Compose file. WordPress reaches the database at the service name `db`. Both services store data in named volumes. WordPress is published on host port 8080.

## Alternatives Considered
### Alternative 1: MariaDB instead of MySQL
- **Pros**: A common WordPress pairing.
- **Cons**: A different server product.
- **Why not**: The repo does not say. (inferred)

### Alternative 2: A managed external database
- **Pros**: No database container to run.
- **Cons**: Needs an account and network access.
- **Why not**: The repo does not say. (inferred) A local learning example keeps everything in one file.

## Consequences
### Positive
- One command starts a working WordPress site on a laptop.
- Data survives container restarts because of the named volumes.

### Negative
- Passwords are written as placeholder values in the Compose file. They must be changed by hand.
- `depends_on` only orders container start. It does not wait for MySQL to be ready. (inferred from the file; no healthcheck is set)

### Risks
- The image tag `wordpress:latest` is not pinned. A future image may behave differently. See [risk R-08](../architecture/11-risks-and-technical-debt.md).
