# C4 Level 1: System context, Dockers Examples

This diagram shows the Dockers examples as one box, the developer who runs them, and the external
systems they depend on. Everyone can read it.

```mermaid
flowchart TB
    dev(["<b>Developer</b><br/>[Person]<br/>Runs the examples on a local machine"])
    sys["<b>Dockers Examples</b><br/>[Software System]<br/>Docker examples for Angular, React, Ubuntu SSH containers and WordPress"]
    engine["<b>Docker Engine</b><br/>[External System]<br/>Builds images and runs containers"]
    hub["<b>Docker Hub</b><br/>[External System]<br/>Provides base images"]
    npm["<b>npm Registry</b><br/>[External System]<br/>Provides JavaScript packages at build time"]
    vscode["<b>VS Code Remote-SSH</b><br/>[External System]<br/>Edits files inside a container over SSH"]
    browser["<b>Web Browser</b><br/>[External System]<br/>Shows the Angular, React and WordPress pages"]

    dev -->|"Runs examples with the Docker CLI using<br/>[Docker Compose]"| engine
    engine -->|"Builds and runs containers from<br/>[Dockerfile and Compose files]"| sys
    engine -->|"Pulls base images using<br/>[HTTPS]"| hub
    sys -->|"Installs packages at build time using<br/>[HTTPS]"| npm
    dev -->|"Opens pages in<br/>[HTTP]"| browser
    browser -->|"Loads pages from<br/>[HTTP on ports 80, 3000, 4200, 8080]"| sys
    dev -->|"Connects from the editor using<br/>[SSH]"| vscode
    vscode -->|"Connects to containers on ports 2222 and 2223 using<br/>[SSH]"| sys

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class dev c4person
    class sys c4system
    class engine,hub,npm,vscode,browser c4external
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Developer | Person | Docker CLI, Docker Compose, a web browser, VS Code | Runs one example at a time on a local machine |
| Dockers Examples | Software system | Dockerfiles, Compose files, small sample apps | Shows how to package five stacks in containers |
| Docker Engine | External system | Docker Engine and Docker Compose | Builds the images and runs the containers |
| Docker Hub | External system | Container image registry | Supplies the base images (`node`, `nginx`, `ubuntu`, `wordpress`, `mysql`) |
| npm Registry | External system | npm | Supplies the packages that the Angular and React builds install |
| VS Code Remote-SSH | External system | VS Code extension over SSH | Edits files in the Ubuntu containers |
| Web Browser | External system | Any browser | Shows the Angular, React and WordPress pages |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Developer | Docker Engine | Builds and runs the examples | Docker CLI and Compose |
| Docker Engine | Dockers Examples | Builds and runs containers from the Dockerfiles | Dockerfile and Compose files |
| Docker Engine | Docker Hub | Pulls base images | HTTPS |
| Dockers Examples | npm Registry | Installs packages during the Angular and React builds | HTTPS |
| Developer | Web Browser | Opens the example pages | HTTP |
| Web Browser | Dockers Examples | Loads the Angular, React and WordPress pages | HTTP on the published ports |
| Developer | VS Code Remote-SSH | Edits files in a container | SSH |
| VS Code Remote-SSH | Dockers Examples | Connects to the V8 Engine and Test Linux containers | SSH on ports 2222 and 2223 |

**Evidence:** `README.md`, `ARCHITECTURE.md`, `Angular 19/angular-docker-app/Dockerfile`, `React/myapp/Dockerfile`, `V8 Engine/docker-compose.yml`, `Test Linux OS Connect With VS code/docker-compose.yml`, `Wordpress/docker-compose.yml`
