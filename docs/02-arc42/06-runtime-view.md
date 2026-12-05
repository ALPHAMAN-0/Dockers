# 6. Runtime view

Four scenarios show how the parts work at run time. Each diagram uses the names from the
[C4 model](../03-c4-model/README.md#names-used-on-every-page).

## Build and serve the Angular app

The build stage and the serve stage are described in `Angular 19/angular-docker-app/Dockerfile`.
As written, the scenario fails at two steps: the `COPY` of a lock file that is not in the folder
([R-01](11-risks-and-technical-debt.md)), and the `.dockerignore` that excludes the HTML, CSS and
environment files that the build needs ([R-02](11-risks-and-technical-debt.md)).

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant Eng as Docker Engine
    participant Ang as Angular Example
    participant Npm as npm Registry
    participant Br as Web Browser
    Dev->>Eng: docker build from the Angular folder
    Eng->>Ang: Stage 1 on node:18 copies the package files
    Ang->>Npm: npm install
    Npm-->>Ang: packages
    Ang->>Ang: npm run build --prod (see R-06)
    Eng->>Ang: Stage 2 on nginx:alpine copies the dist output
    Dev->>Ang: run the image, port 80
    Br->>Ang: GET the index page
    Ang-->>Br: static files
```

## Start the React app in a container

Source: `React/myapp/Dockerfile`, `React/myapp/package.json`.

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant Eng as Docker Engine
    participant Rea as React Example
    participant Npm as npm Registry
    participant Br as Web Browser
    Dev->>Eng: docker build, then docker run with port 3000
    Eng->>Rea: copy the project into /myapp
    Rea->>Npm: npm install
    Npm-->>Rea: packages
    Rea->>Rea: npm start runs react-scripts start
    Br->>Rea: GET on port 3000
    Rea-->>Br: development bundle
```

Note: the image runs the development server, not a production build. It copies the whole folder,
including any local `node_modules` ([R-10](11-risks-and-technical-debt.md)).

## Connect to an Ubuntu container over SSH

Source: `V8 Engine/Dockerfile`, `V8 Engine/docker-compose.yml`. The same pattern applies to the
Test Linux Example on port 2223.

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant Eng as Docker Engine
    participant V8 as V8 Engine Example
    participant VS as VS Code Remote-SSH
    Dev->>Eng: docker-compose up --build
    Eng->>V8: start /usr/sbin/sshd -D in the foreground
    VS->>V8: SSH to localhost on port 2222 as vscode
    V8-->>VS: login (see note)
    VS->>V8: open the remote workspace
```

Note: the Dockerfile sets no password and no public key for `vscode`, so the login step may fail as
written (inferred from the Dockerfile; not tested). See [R-07](11-risks-and-technical-debt.md).

## Start WordPress and MySQL

Source: `Wordpress/docker-compose.yml`.

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant Eng as Docker Engine
    participant DB as WordPress Database
    participant WP as WordPress Example
    participant Br as Web Browser
    Dev->>Eng: docker-compose up
    Eng->>DB: start the db service with the db_data volume
    Eng->>WP: start the wordpress service after db has started
    WP->>DB: connect to host db
    Br->>WP: GET on port 8080
    WP-->>Br: WordPress setup page
```

Note: `depends_on` waits only for the container to start, not for MySQL to accept connections
(inferred from the file; no healthcheck is set, see [R-13](11-risks-and-technical-debt.md)).

**Evidence:** `Angular 19/angular-docker-app/Dockerfile`, `React/myapp/Dockerfile`, `V8 Engine/Dockerfile`, `V8 Engine/docker-compose.yml`, `Wordpress/docker-compose.yml`
