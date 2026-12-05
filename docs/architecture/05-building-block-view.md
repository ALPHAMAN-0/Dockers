# 5. Building block view

## Level 1: example folders

```mermaid
flowchart TD
    root["Dockers repo root"]
    ang["Angular 19 example"]
    rea["React example"]
    v8["V8 Engine example"]
    tl["Test Linux example"]
    wp["WordPress example"]
    root --> ang
    root --> rea
    root --> v8
    root --> tl
    root --> wp
```

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Angular 19 example | Build and serve an Angular app in Docker. | `Angular 19/angular-docker-app` |
| React example | Run a Create React App project in a Node 20 container. | `React/myapp` |
| V8 Engine example | Ubuntu container with SSH for VS Code remote development, port 2222. | `V8 Engine` |
| Test Linux example | Same kind of container, port 2223. | `Test Linux OS Connect With VS code` |
| WordPress example | WordPress and MySQL run from one Compose file, port 8080. | `Wordpress` |
| Root docs | Index and run instructions for all examples. | `README.md` |

## Level 2: Angular 19 example

```mermaid
flowchart TD
    main["main.ts bootstrap"]
    app["AppComponent"]
    routes["AppRoutingModule routes"]
    cfg["AppConfig object"]
    env["Environment files"]
    html["index.html shell"]
    build["Build stage: node 18"]
    serve["Serve stage: nginx alpine"]
    main --> app
    main --> env
    routes --> app
    build --> serve
    html --> app
```

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Bootstrap | Starts the app and chooses production mode. | `Angular 19/angular-docker-app/src/main.ts` |
| AppComponent | Shows the welcome heading. | `Angular 19/angular-docker-app/src/app/app.component.ts`, `Angular 19/angular-docker-app/src/app/app.component.html` |
| Routes | Declares one route, the empty path, to AppComponent. Not imported anywhere (see [risk R-04](11-risks-and-technical-debt.md)). | `Angular 19/angular-docker-app/src/app/app.routes.ts` |
| AppConfig | Holds a fixed API address and feature flags. Not imported anywhere. | `Angular 19/angular-docker-app/src/app/app.config.ts` |
| Environment files | Development and production API URLs. Only the bootstrap file reads the production flag. | `Angular 19/angular-docker-app/src/environments/environment.ts`, `Angular 19/angular-docker-app/src/environments/environment.prod.ts` |
| Build and serve | Multi-stage Dockerfile. | `Angular 19/angular-docker-app/Dockerfile` |
| Dev service | Compose service that runs `npm start` with port 4200 published. | `Angular 19/angular-docker-app/docker-compose.yml` |

## Level 2: React example

```mermaid
flowchart TD
    idx["index.js entry"]
    app["App component"]
    vitals["reportWebVitals"]
    pub["public folder"]
    idx --> app
    idx --> vitals
    pub --> idx
```

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Entry | Renders App into the root element under StrictMode. | `React/myapp/src/index.js` |
| App | Shows a start page with a "Learn React" link. | `React/myapp/src/App.js` |
| Web vitals | Optional performance reporting, off by default. | `React/myapp/src/reportWebVitals.js` |
| Public assets | HTML shell and icons. | `React/myapp/public` |
| Tests | One render test for App. | `React/myapp/src/App.test.js` |

## Level 2: container examples and WordPress
The three container examples have no internal modules. Each one is a Dockerfile (or Compose file) with these parts:
- Base image (`ubuntu:latest`, or the WordPress and MySQL images).
- Package install step (Ubuntu examples only).
- Start command (`sshd` for the Ubuntu examples, WordPress entry point for WordPress).
- Published ports and named volumes (compose files).

Source paths: `V8 Engine/Dockerfile`, `V8 Engine/docker-compose.yml`, `Test Linux OS Connect With VS code/Dockerfile`, `Test Linux OS Connect With VS code/docker-compose.yml`, `Wordpress/docker-compose.yml`.
