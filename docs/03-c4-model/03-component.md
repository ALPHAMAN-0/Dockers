# C4 Level 3: Component, Dockers Examples

This level zooms into the containers that have internal source structure. Only two do: the
Angular Example and the React Example. The other three containers are one Dockerfile or Compose
file each.

## Angular Example

The Angular app is the most structured example, and it is also the most broken. Two parts are
not wired up: the module that `main.ts` imports is missing from the repo, and the routes and
config files are never imported. Those gaps are drawn so that a reader can see them.

```mermaid
flowchart TB
    dev(["<b>Developer</b><br/>[Person]"])
    subgraph angBoundary ["Angular Example [Container: Angular 19]"]
        main["<b>Bootstrap</b><br/>[Component: main.ts]<br/>Starts the app and turns on production mode from the environment file"]
        appmod["<b>App Module (missing from repo)</b><br/>[Component: app.module.ts]<br/>Imported by the bootstrap file, but the file is not in the repo"]
        comp["<b>AppComponent</b><br/>[Component: Angular]<br/>Shows the welcome heading and text"]
        routes["<b>App Routes</b><br/>[Component: Angular router]<br/>Maps the empty path to AppComponent; not imported anywhere"]
        cfg["<b>App Config</b><br/>[Component: TypeScript object]<br/>Fixed API address and feature flags; not imported anywhere"]
        env["<b>Environment Files</b><br/>[Component: TypeScript]<br/>Development and production settings"]
    end
    browser["<b>Web Browser</b><br/>[External System]"]

    dev -->|"Opens the welcome page in<br/>[HTTP]"| browser
    browser -->|"Loads the bundle that starts with<br/>[JavaScript]"| main
    main -->|"Reads the production flag from<br/>[TypeScript import]"| env
    main -->|"Bootstraps with<br/>[TypeScript import]"| appmod
    appmod -.->|"Would declare (inferred)<br/>[Angular module]"| comp
    routes -.->|"Would route the empty path to (inferred)<br/>[Angular router]"| comp
    cfg -.->|"Not read by any file<br/>[none]"| env

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class dev c4person
    class main,appmod,comp,routes,cfg,env c4component
    class browser c4external
    style angBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

| Element | Type | Technology | Responsibility | Source path |
|---------|------|------------|----------------|-------------|
| Bootstrap | Component | TypeScript | Starts the app and sets production mode | `Angular 19/angular-docker-app/src/main.ts` |
| App Module (missing) | Component | Angular module | Declares AppComponent. Imported by the bootstrap file but not in the repo | `Angular 19/angular-docker-app/src/app/app.module.ts` (missing) |
| AppComponent | Component | Angular | Shows the welcome heading | `Angular 19/angular-docker-app/src/app/app.component.ts`, `Angular 19/angular-docker-app/src/app/app.component.html` |
| App Routes | Component | Angular router | Maps the empty path to AppComponent. Not imported | `Angular 19/angular-docker-app/src/app/app.routes.ts` |
| App Config | Component | TypeScript object | A fixed API address and feature flags. Not imported | `Angular 19/angular-docker-app/src/app/app.config.ts` |
| Environment Files | Component | TypeScript | Development and production settings | `Angular 19/angular-docker-app/src/environments/environment.ts`, `Angular 19/angular-docker-app/src/environments/environment.prod.ts` |

## React Example

The React app is small. It has one entry file, one component and one optional performance
helper. The start page is `App.js`.

```mermaid
flowchart TB
    dev(["<b>Developer</b><br/>[Person]"])
    subgraph reactBoundary ["React Example [Container: React 19]"]
        idx["<b>Entry</b><br/>[Component: index.js]<br/>Renders App into the root element in StrictMode"]
        app["<b>App</b><br/>[Component: React]<br/>Shows the start page and a Learn React link"]
        vitals["<b>Web Vitals Reporter</b><br/>[Component: reportWebVitals.js]<br/>Optional performance reporting, off by default"]
    end
    browser["<b>Web Browser</b><br/>[External System]"]

    dev -->|"Opens the start page in<br/>[HTTP]"| browser
    browser -->|"Loads the bundle that starts with<br/>[JavaScript]"| idx
    idx -->|"Renders<br/>[JSX]"| app
    idx -->|"Calls<br/>[function call]"| vitals

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class dev c4person
    class idx,app,vitals c4component
    class browser c4external
    style reactBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

| Element | Type | Technology | Responsibility | Source path |
|---------|------|------------|----------------|-------------|
| Entry | Component | React 19 | Renders App into the root element under StrictMode | `React/myapp/src/index.js` |
| App | Component | React | Shows the start page with a "Learn React" link | `React/myapp/src/App.js` |
| Web Vitals Reporter | Component | web-vitals | Optional performance reporting, off by default | `React/myapp/src/reportWebVitals.js` |
| Tests | Component | Jest and Testing Library (via react-scripts) | One render test for App | `React/myapp/src/App.test.js` |

## Not drawn at Level 3

- **V8 Engine Example**: No component diagram. It is a single `Dockerfile` and `docker-compose.yml`
  with no internal modules.
- **Test Linux Example**: No component diagram. Same reason as the V8 Engine Example.
- **WordPress Example**: No component diagram. It is a Compose file that uses two published images.
- **WordPress Database**: No component diagram. It is a MySQL 8.0 image with a named volume.

**Evidence:** `Angular 19/angular-docker-app/src/main.ts`, `Angular 19/angular-docker-app/src/app/app.component.html`, `Angular 19/angular-docker-app/src/app/app.routes.ts`, `Angular 19/angular-docker-app/src/app/app.config.ts`, `Angular 19/angular-docker-app/src/environments/environment.ts`, `React/myapp/src/index.js`, `React/myapp/src/App.js`, `React/myapp/src/reportWebVitals.js`, `React/myapp/src/App.test.js`
