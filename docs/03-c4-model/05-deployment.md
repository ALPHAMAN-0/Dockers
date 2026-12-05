# C4 deployment diagram: local Docker on a developer machine

The repo has no hosting, cloud or CI configuration. Every example runs on a developer machine
with Docker Engine. Production hosting is unknown and is not documented here. This diagram shows
how the containers run locally, with their published host ports.

```mermaid
flowchart TB
    subgraph machine ["Developer machine [Deployment node: laptop or desktop]"]
        subgraph engine ["Docker Engine [Deployment node: container runtime]"]
            angI["<b>Angular Example</b><br/>[Container instance: nginx:alpine]<br/>Port 80 from the image; port 4200 from the Compose dev service"]
            reactI["<b>React Example</b><br/>[Container instance: Node 20]<br/>Port 3000"]
            v8I["<b>V8 Engine Example</b><br/>[Container instance: Ubuntu]<br/>SSH on port 2222"]
            tlI["<b>Test Linux Example</b><br/>[Container instance: Ubuntu]<br/>SSH on port 2223"]
            wpI["<b>WordPress Example</b><br/>[Container instance: wordpress:latest]<br/>Port 8080"]
            dbI[("<b>WordPress Database</b><br/>[Container instance: MySQL 8.0]<br/>No published port")]
        end
    end
    wpI -->|"Reads and writes data using<br/>[SQL on the Compose network]"| dbI

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    class angI,reactI,v8I,tlI,wpI,dbI c4container
    style machine fill:none,stroke:#444444
    style engine fill:none,stroke:#444444
```

Legend: a container instance is a running copy of an image or a Compose service. The
Test Linux and V8 Engine Examples each run one container. The Angular Example's Compose dev
service (`npm start`) is broken as written (see [R-03](../02-arc42/11-risks-and-technical-debt.md)).

**Evidence:** `README.md`, `Angular 19/angular-docker-app/docker-compose.yml`, `React/myapp/Dockerfile`, `V8 Engine/docker-compose.yml`, `Test Linux OS Connect With VS code/docker-compose.yml`, `Wordpress/docker-compose.yml`
