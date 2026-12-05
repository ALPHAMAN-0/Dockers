---
status: accepted
date: 2026-07-10
decision-makers: project maintainers
---

# Run WordPress with a MySQL 8.0 service in one Compose file

## Context and Problem Statement

WordPress needs a MySQL-compatible database. The `Wordpress` folder holds only a Compose file.
How should WordPress and its database be started and kept together for a local learning setup?

## Decision Drivers

* One command should start a working WordPress site on a laptop
* Data should survive container restarts
* Everything should stay in one file for a local example

## Considered Options

* WordPress and `mysql:8.0` as two services in one Compose file
* MariaDB instead of MySQL
* A managed external database

## Decision Outcome

Chosen option: "WordPress and `mysql:8.0` as two services in one Compose file", because one
command starts both services, WordPress reaches the database at the service name `db`, and both
services keep their data in named volumes. WordPress is published on host port 8080.

### Consequences

* Good, because one command starts a working WordPress site on a laptop.
* Good, because data survives container restarts because of the named volumes.
* Bad, because the passwords are placeholder values in the Compose file. They must be changed by hand.
* Bad, because `depends_on` only orders container start. It does not wait for MySQL to accept
  connections, since no healthcheck is set (inferred from the file).
* Bad, because the image tag `wordpress:latest` is not pinned. A future image may behave
  differently. See [R-08](../02-arc42/11-risks-and-technical-debt.md).

### Confirmation

`Wordpress/docker-compose.yml` defines the `wordpress` service (image `wordpress:latest`,
published on 8080) and the `db` service (image `mysql:8.0`), with the named volumes
`wordpress_data` and `db_data`. Compliance is checked by reading the file; the stack has not been run.

## Pros and Cons of the Options

### MariaDB instead of MySQL

* Good, because MariaDB is a common pairing for WordPress.
* Bad, because it is a different server product from the one the example uses.
* Neutral, because the repo does not say why it was not chosen (inferred).

### A managed external database

* Good, because there is no database container to run.
* Bad, because it needs an account and network access.
* Neutral, because the repo does not say why it was not chosen (inferred). A local learning
  example keeps everything in one file (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`Wordpress/docker-compose.yml`. The earliest evidence is 2026-07-10, when the file was first
added. The original reasoning was not recorded; points marked (inferred) are reconstructed.
