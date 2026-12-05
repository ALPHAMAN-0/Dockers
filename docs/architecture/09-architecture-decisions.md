# 9. Architecture decisions

The decision records live in [../adr/](../adr/README.md). Each row links to one record.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](../adr/0001-record-architecture-decisions.md) | Record architecture decisions | accepted | 2026-12-05 |
| [0002](../adr/0002-self-contained-example-folders.md) | Keep each example in its own self-contained folder | accepted | unknown |
| [0003](../adr/0003-multi-stage-build-with-nginx-for-angular.md) | Build the Angular app in a Node stage and serve it with Nginx | accepted | unknown |
| [0004](../adr/0004-ssh-enabled-ubuntu-containers-for-remote-development.md) | Use SSH-enabled Ubuntu containers for remote development | accepted | unknown |
| [0005](../adr/0005-mysql-8-with-wordpress-via-compose.md) | Run WordPress with a MySQL 8.0 service in one Compose file | accepted | unknown |

## Choices without a record
- The React example runs the Create React App dev server on Node 20 in a container. No ADR covers this. A new ADR is needed if the choice changes. (inferred that it is a deliberate choice)
