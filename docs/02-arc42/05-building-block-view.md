# 5. Building block view

This section lists the building blocks at each level. The diagrams are in
[C4 Level 2](../03-c4-model/02-container.md) and [C4 Level 3](../03-c4-model/03-component.md).

## Level 1: example folders

[C4 Level 2](../03-c4-model/02-container.md) draws these as containers. Each folder is one example
with no code shared with the others.

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Angular Example | Builds an Angular 19 app in Docker and serves it with Nginx. | `Angular 19/angular-docker-app` |
| React Example | Runs a Create React App project in a Node 20 container. | `React/myapp` |
| V8 Engine Example | Ubuntu container with SSH for VS Code, on port 2222. | `V8 Engine` |
| Test Linux Example | Same kind of container, on port 2223. | `Test Linux OS Connect With VS code` |
| WordPress Example | WordPress and MySQL from one Compose file, on port 8080. | `Wordpress` |
| Root documentation | Index and run commands for all examples. | `README.md`, `ARCHITECTURE.md`, `CLAUDE.md` |

## Level 2: Angular Example

The internal parts are drawn in [C4 Level 3, Angular Example](../03-c4-model/03-component.md#angular-example).

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Bootstrap | Starts the app and turns on production mode from the environment file. It imports an app module that is not in the repo (see [R-04](11-risks-and-technical-debt.md)). | `Angular 19/angular-docker-app/src/main.ts` |
| AppComponent | Shows the welcome heading and text. | `Angular 19/angular-docker-app/src/app/app.component.ts`, `Angular 19/angular-docker-app/src/app/app.component.html` |
| App routes | Maps the empty path to AppComponent. Not imported anywhere. | `Angular 19/angular-docker-app/src/app/app.routes.ts` |
| App config | A fixed API address and feature flags. Not imported anywhere. | `Angular 19/angular-docker-app/src/app/app.config.ts` |
| Environment files | Development and production settings. Only the production flag is read. | `Angular 19/angular-docker-app/src/environments/environment.ts`, `Angular 19/angular-docker-app/src/environments/environment.prod.ts` |
| Build and serve | Two-stage Dockerfile. | `Angular 19/angular-docker-app/Dockerfile` |
| Dev service | Compose service that runs `npm start` with port 4200 published (see [R-03](11-risks-and-technical-debt.md)). | `Angular 19/angular-docker-app/docker-compose.yml` |

## Level 2: React Example

The internal parts are drawn in [C4 Level 3, React Example](../03-c4-model/03-component.md#react-example).

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Entry | Renders App into the root element under StrictMode. | `React/myapp/src/index.js` |
| App | Shows the start page with a "Learn React" link. | `React/myapp/src/App.js` |
| Web vitals | Optional performance reporting, off by default. | `React/myapp/src/reportWebVitals.js` |
| Public assets | HTML shell and icons. | `React/myapp/public` |
| Tests | One render test for App. | `React/myapp/src/App.test.js` |

## Level 2: the other examples

The V8 Engine, Test Linux and WordPress examples have no internal modules. Each one is a Dockerfile
or a Compose file with these parts: a base image, a package install step (Ubuntu examples only), a
start command (`sshd` for the Ubuntu examples), and published ports and named volumes.

| Example | Source paths |
|---------|--------------|
| V8 Engine | `V8 Engine/Dockerfile`, `V8 Engine/docker-compose.yml` |
| Test Linux | `Test Linux OS Connect With VS code/Dockerfile`, `Test Linux OS Connect With VS code/docker-compose.yml` |
| WordPress | `Wordpress/docker-compose.yml` |

## Important interfaces

- **SSH:** the V8 Engine and Test Linux containers accept SSH on host ports 2222 and 2223. The
  login user is `vscode`.
- **HTTP:** the Angular image serves on port 80, the React dev server on port 3000, and WordPress
  on port 8080. The Angular Compose dev service publishes port 4200.
- **Database:** WordPress reaches MySQL at the Compose service name `db`.

**Evidence:** `README.md`, `Angular 19/angular-docker-app/src/main.ts`, `Angular 19/angular-docker-app/src/app/app.routes.ts`, `Angular 19/angular-docker-app/src/app/app.config.ts`, `Angular 19/angular-docker-app/docker-compose.yml`, `React/myapp/src/index.js`, `React/myapp/src/App.js`, `React/myapp/src/App.test.js`, `V8 Engine/Dockerfile`, `Test Linux OS Connect With VS code/Dockerfile`, `Wordpress/docker-compose.yml`
