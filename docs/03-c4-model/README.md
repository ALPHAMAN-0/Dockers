# C4 model: architecture diagrams

The [C4 model](https://c4model.com) shows the architecture as maps at different zoom levels.
Each level answers a different question. These pages are the single source of the diagrams;
[arc42](../02-arc42/README.md) links here instead of copying them.

| Level | Diagram | Page | Audience |
|-------|---------|------|----------|
| 1 | System context | [01-system-context.md](01-system-context.md) | Everyone |
| 2 | Container | [02-container.md](02-container.md) | Technical people |
| 3 | Component | [03-component.md](03-component.md) | Developers |
| 4 | Code | [04-code.md](04-code.md) | Developers, only where it helps |
| + | Deployment | [05-deployment.md](05-deployment.md) | Developers, operators |

## Legend

```mermaid
flowchart LR
    p(["<b>Person</b>"])
    s["<b>Software system</b><br/>this one"]
    c["<b>Container</b>"]
    k["<b>Component</b>"]
    x["<b>External system</b>"]
    d[("<b>Data store</b>")]
    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class p c4person
    class s c4system
    class c,d c4container
    class k c4component
    class x c4external
```

## Notation rules

1. Every element shows its name, its type in brackets, its technology (for containers and
   components) and a one-line responsibility.
2. Every arrow points one way and has a label: a verb phrase plus the protocol or technology.
3. Every diagram has a heading that says its level and scope.
4. At most about 15 to 20 elements per diagram.
5. Names are the same on every level, in arc42, in the ADRs and in the RTM. The names list is on
   [01-system-context.md](01-system-context.md).
6. Only what exists. Each element and arrow is backed by code or configuration. The Angular
   module file that `main.ts` imports is missing from the repo; it is drawn and marked as missing,
   because the code refers to it.

## Names used on every page

| Name | Kind | Pages |
|------|------|-------|
| Developer | Person | All levels |
| Dockers Examples | Software system (the whole repo) | Levels 1 to 2 |
| Angular Example | Container | Levels 2 to 3, deployment |
| React Example | Container | Levels 2 to 3, deployment |
| V8 Engine Example | Container | Levels 2, deployment |
| Test Linux Example | Container | Levels 2, deployment |
| WordPress Example | Container | Levels 2, deployment |
| WordPress Database | Data store (MySQL 8.0) | Levels 2, deployment |
| Docker Engine, Docker Hub, npm Registry, VS Code Remote-SSH, Web Browser | External systems | Levels 1 to 2 |

**Evidence:** `README.md`, `ARCHITECTURE.md`, `Angular 19/angular-docker-app/docker-compose.yml`, `Wordpress/docker-compose.yml`
