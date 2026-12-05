# Architecture Decision Records

This folder records the significant technical decisions of the Dockers examples repository in the
[MADR](https://adr.github.io/madr/) format: one file per decision, numbered, never deleted.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](0002-self-contained-example-folders.md) | Keep each example in its own self-contained folder | accepted | 2026-02-07 |
| [0003](0003-multi-stage-build-with-nginx-for-angular.md) | Build the Angular app in a Node stage and serve it with Nginx | accepted | 2026-02-07 |
| [0004](0004-ssh-enabled-ubuntu-containers-for-remote-development.md) | Use SSH-enabled Ubuntu containers for remote development | accepted | 2026-02-07 |
| [0005](0005-mysql-8-with-wordpress-via-compose.md) | Run WordPress with a MySQL 8.0 service in one Compose file | accepted | 2026-07-10 |

The dates are the first git evidence for each decision (ADR-0002 to ADR-0005 are backfilled from
the code; see each record's More Information section).

## Adding a decision

1. Copy [template.md](template.md) to the next free number: `NNNN-short-title.md`.
2. Fill it in with `status: proposed`, and commit it in the same commit (or pull request) as the code change.
3. Set `status: accepted` when the change is merged, and add a row to this table and to
   [arc42 §9](../02-arc42/09-architecture-decisions.md).
4. To change an accepted decision, write a new ADR and set the old one to
   `superseded by ADR-NNNN`. Do not edit the old ADR's content.
