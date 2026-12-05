# C4 Level 2: Container, Dockers Examples

This diagram zooms into the Dockers Examples box. Each container is one example: an image or
Compose service that runs on its own. The examples do not call each other. Technical readers
use this page most.

```mermaid
flowchart TB
    dev(["<b>Developer</b><br/>[Person]"])
    subgraph boundary ["Dockers Examples [Software System]"]
        ang["<b>Angular Example</b><br/>[Container: Angular 19, Node 18 build, Nginx Alpine]<br/>Serves the built Angular app on port 80"]
        react["<b>React Example</b><br/>[Container: React 19, Create React App, Node 20]<br/>Runs the React dev server on port 3000"]
        v8["<b>V8 Engine Example</b><br/>[Container: Ubuntu, OpenSSH]<br/>Linux environment for Remote-SSH on port 2222"]
        tl["<b>Test Linux Example</b><br/>[Container: Ubuntu, OpenSSH]<br/>Linux environment for Remote-SSH on port 2223"]
        wp["<b>WordPress Example</b><br/>[Container: wordpress:latest]<br/>Serves the WordPress site on port 8080"]
        db[("<b>WordPress Database</b><br/>[Container: MySQL 8.0]<br/>Stores the WordPress tables in a named volume")]
    end
    browser["<b>Web Browser</b><br/>[External System]"]
    vscode["<b>VS Code Remote-SSH</b><br/>[External System]"]
    npm["<b>npm Registry</b><br/>[External System]"]
    hub["<b>Docker Hub</b><br/>[External System]"]

    dev -->|"Opens pages using<br/>[HTTP]"| browser
    browser -->|"Requests pages from<br/>[HTTP on ports 80, 3000, 8080]"| ang
    browser -->|"Requests pages from<br/>[HTTP on port 3000]"| react
    browser -->|"Requests pages from<br/>[HTTP on port 8080]"| wp
    dev -->|"Edits files using<br/>[SSH]"| vscode
    vscode -->|"Connects over<br/>[SSH on port 2222]"| v8
    vscode -->|"Connects over<br/>[SSH on port 2223]"| tl
    wp -->|"Reads and writes data using<br/>[SQL/TCP on the Compose network]"| db
    ang -->|"Installs packages at build time using<br/>[HTTPS]"| npm
    react -->|"Installs packages at build time using<br/>[HTTPS]"| npm
    ang -->|"Pulls base images using<br/>[HTTPS]"| hub
    v8 -->|"Pulls base images using<br/>[HTTPS]"| hub

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class dev c4person
    class ang,react,v8,tl,wp,db c4container
    class browser,vscode,npm,hub c4external
    style boundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Angular Example | Container | Angular 19 (`^19.0.0`), Node 18 build stage, `nginx:alpine` | Builds the Angular app and serves it on port 80. A Compose dev service also publishes port 4200 (see [R-03](../02-arc42/11-risks-and-technical-debt.md)). |
| React Example | Container | React 19, Create React App (`react-scripts` 5.0.1), Node 20 | Installs dependencies and runs the dev server (`npm start`) on port 3000. |
| V8 Engine Example | Container | Ubuntu (`ubuntu:latest`), OpenSSH server, `sshd` | Gives the editor a Linux shell over SSH on host port 2222. |
| Test Linux Example | Container | Ubuntu (`ubuntu:latest`), OpenSSH server, `sshd` | The same kind of container, on host port 2223. |
| WordPress Example | Container | `wordpress:latest` image | Serves WordPress on host port 8080. |
| WordPress Database | Data store | MySQL 8.0 (`mysql:8.0`), named volume `db_data` | Stores the WordPress data. |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Developer | Web Browser | Opens the example pages | HTTP |
| Web Browser | Angular Example | Requests the welcome page | HTTP, port 80 |
| Web Browser | React Example | Requests the start page | HTTP, port 3000 |
| Web Browser | WordPress Example | Requests the site and setup page | HTTP, port 8080 |
| Developer | VS Code Remote-SSH | Edits files in a container | SSH |
| VS Code Remote-SSH | V8 Engine Example | Opens a remote workspace | SSH, port 2222 |
| VS Code Remote-SSH | Test Linux Example | Opens a remote workspace | SSH, port 2223 |
| WordPress Example | WordPress Database | Reads and writes WordPress data | SQL over TCP, Compose network |
| Angular Example | npm Registry | Installs packages during the image build | HTTPS |
| React Example | npm Registry | Installs packages during the image build | HTTPS |
| Angular Example | Docker Hub | Pulls `node:18` and `nginx:alpine` | HTTPS |
| V8 Engine Example | Docker Hub | Pulls `ubuntu:latest` | HTTPS |

The Test Linux Example also pulls `ubuntu:latest` from Docker Hub, and the WordPress Example
pulls its images from Docker Hub. Those arrows are left out of the diagram to keep it readable.

**Evidence:** `Angular 19/angular-docker-app/Dockerfile`, `Angular 19/angular-docker-app/docker-compose.yml`, `React/myapp/Dockerfile`, `React/myapp/package.json`, `V8 Engine/Dockerfile`, `V8 Engine/docker-compose.yml`, `Test Linux OS Connect With VS code/Dockerfile`, `Test Linux OS Connect With VS code/docker-compose.yml`, `Wordpress/docker-compose.yml`
