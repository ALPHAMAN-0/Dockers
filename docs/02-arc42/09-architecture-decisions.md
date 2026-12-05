# 9. Architecture decisions

The decision records live in [04-adr](../04-adr/README.md). Each row links to one record.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](../04-adr/0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](../04-adr/0002-self-contained-example-folders.md) | Keep each example in its own self-contained folder | accepted | 2026-02-07 |
| [0003](../04-adr/0003-multi-stage-build-with-nginx-for-angular.md) | Build the Angular app in a Node stage and serve it with Nginx | accepted | 2026-02-07 |
| [0004](../04-adr/0004-ssh-enabled-ubuntu-containers-for-remote-development.md) | Use SSH-enabled Ubuntu containers for remote development | accepted | 2026-02-07 |
| [0005](../04-adr/0005-mysql-8-with-wordpress-via-compose.md) | Run WordPress with a MySQL 8.0 service in one Compose file | accepted | 2026-07-10 |

## Choices without a record

- The React Example runs the Create React App dev server on Node 20 inside a container. No ADR
  covers this. A new ADR is needed if the choice changes. The choice is inferred to be deliberate (inferred).
