# 3. Context and scope

## Business context
The repo is teaching material. It has no users, no service and no paying customer. The people who use it are learners and developers who clone the repo and run an example on their own machine.

## Scope
In scope: the Dockerfiles, Compose files and small sample apps listed in [section 5](05-building-block-view.md).

Out of scope: any hosted deployment, production traffic, databases with real data, and any cloud service.

## Technical context
```mermaid
flowchart LR
    learner["Learner or developer"]
    docker["Docker Engine and Compose"]
    vscode["VS Code with Remote-SSH"]
    browser["Web browser"]
    registry["Docker image registry"]
    npm["npm package registry"]
    subgraph repo ["Dockers repo examples"]
        ang["Angular 19 example"]
        rea["React example"]
        v8["V8 Engine container"]
        tl["Test Linux container"]
        wp["WordPress and MySQL"]
    end
    learner -->|"runs commands"| docker
    docker -->|"pulls base images"| registry
    docker -->|"builds and runs"| repo
    ang -->|"npm install at build"| npm
    rea -->|"npm install at build"| npm
    learner -->|"HTTP on 4200, 80, 3000, 8080"| browser
    browser --> ang
    browser --> rea
    browser --> wp
    vscode -->|"SSH on 2222 or 2223"| v8
    vscode -->|"SSH on 2223"| tl
```

## External interfaces
| Interface | Used by | Notes |
|-----------|---------|-------|
| Docker image registry (Docker Hub) | Every Dockerfile and compose file | Base images: `node:18`, `node:20`, `nginx:alpine`, `ubuntu:latest`, `wordpress:latest`, `mysql:8.0`. |
| npm registry | Angular and React builds | Packages come from the package manifests. The React lock file pins versions. |
| SSH client (for example VS Code Remote-SSH) | V8 Engine and Test Linux containers | Port mapping is set in each compose file. |
| Web browser | Angular, React and WordPress | Ports are listed in [section 7](07-deployment-view.md). |
