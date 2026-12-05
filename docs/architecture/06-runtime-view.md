# 6. Runtime view

Four scenarios show how the parts work at run time. Each diagram follows the files named in its section.

## Scenario 1: build and serve the Angular app

The build stage and the serve stage are described in `Angular 19/angular-docker-app/Dockerfile`. Note: as written, this scenario fails at two steps. See [risk R-01](11-risks-and-technical-debt.md) and [risk R-02](11-risks-and-technical-debt.md).

```mermaid
sequenceDiagram
    participant U as Developer
    participant D as Docker build
    participant N as npm registry
    participant G as Nginx container
    participant B as Browser
    U->>D: docker build from the Angular folder
    D->>D: Stage 1 on node 18 copies package files
    D->>N: npm install
    N-->>D: packages
    D->>D: npm run build with production configuration
    D->>G: Stage 2 on nginx alpine copies the dist output
    U->>G: run the image, port 80
    B->>G: GET index page
    G-->>B: static files
```

## Scenario 2: start the React app in a container

Source: `React/myapp/Dockerfile`.

```mermaid
sequenceDiagram
    participant U as Developer
    participant D as Docker
    participant C as Container on node 20
    participant B as Browser
    U->>D: docker build then docker run with port 3000
    D->>C: copy project into /myapp
    C->>C: npm install
    C->>C: npm start runs react-scripts start
    B->>C: GET on port 3000
    C-->>B: development bundle
```

## Scenario 3: connect to an Ubuntu container over SSH

Source: `V8 Engine/Dockerfile`, `V8 Engine/docker-compose.yml`. The same pattern applies to the Test Linux example on port 2223.

```mermaid
sequenceDiagram
    participant U as Developer
    participant C as Compose
    participant S as sshd in container
    participant V as VS Code Remote-SSH
    U->>C: docker-compose up --build
    C->>S: start /usr/sbin/sshd in foreground
    V->>S: SSH to localhost on port 2222 as vscode
    S-->>V: login (see note)
    V->>S: open remote workspace
```

Note: the Dockerfile sets no password and no public key for `vscode`. The login step may fail as written. (inferred from the Dockerfile; not tested)

## Scenario 4: start WordPress and MySQL

Source: `Wordpress/docker-compose.yml`.

```mermaid
sequenceDiagram
    participant U as Developer
    participant C as Compose
    participant DB as MySQL 8.0 service
    participant WP as WordPress service
    participant B as Browser
    U->>C: docker-compose up
    C->>DB: start db service with named volume
    C->>WP: start wordpress after db is started
    WP->>DB: connect to host db
    B->>WP: GET on port 8080
    WP-->>B: WordPress setup page
```

Note: `depends_on` waits only for the container to start, not for MySQL to accept connections. (inferred from the file; no healthcheck is set)
