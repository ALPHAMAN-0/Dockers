# 7. Deployment view

Everything runs on a developer machine with Docker. No hosting platform, cloud service or CI pipeline is configured in the repo. Hosting: Not applicable: the repo has no hosting or cloud configuration (no hosting config file, no workflow files).

## Infrastructure

```mermaid
flowchart TD
    host["Developer machine with Docker"]
    subgraph engine ["Docker Engine"]
        c1["Angular image on port 80"]
        c2["Angular compose dev service on port 4200"]
        c3["React container on port 3000"]
        c4["V8 Engine container on port 2222"]
        c5["Test Linux container on port 2223"]
        c6["WordPress container on port 8080"]
        c7["MySQL container, no published port"]
    end
    host --> engine
    c6 --> c7
```

## Run commands
| Example | Build and run | Host ports | Source |
|---------|---------------|------------|--------|
| Angular 19 (compose) | `docker-compose up --build` from `Angular 19/angular-docker-app` | 4200 | `Angular 19/angular-docker-app/docker-compose.yml` |
| Angular 19 (image) | `docker build -t angular-docker-app .` from `Angular 19/angular-docker-app` | 80 when run | `Angular 19/angular-docker-app/Dockerfile` |
| React | `docker build -t react-app .` then `docker run -p 3000:3000 react-app` from `React/myapp` | 3000 | `React/myapp/Dockerfile` |
| V8 Engine | `docker-compose up --build` from `V8 Engine` | 2222 | `V8 Engine/docker-compose.yml` |
| Test Linux | `docker-compose up --build` from `Test Linux OS Connect With VS code` | 2223 | `Test Linux OS Connect With VS code/docker-compose.yml` |
| WordPress | `docker-compose up` from `Wordpress` (not in the root README) | 8080 | `Wordpress/docker-compose.yml` |

Quote folder names that contain spaces in shell commands.

## Environment variable names
Values are not copied here. Each name is set in a compose file.

| Variable | Set in | Used by |
|----------|--------|---------|
| `CHOKIDAR_USEPOLLING` | `Angular 19/angular-docker-app/docker-compose.yml` | Angular dev server file watching (inferred) |
| `PASSWORD` | `V8 Engine/docker-compose.yml`, `Test Linux OS Connect With VS code/docker-compose.yml` | No file in the repo reads it. |
| `WORDPRESS_DB_HOST`, `WORDPRESS_DB_USER`, `WORDPRESS_DB_PASSWORD`, `WORDPRESS_DB_NAME` | `Wordpress/docker-compose.yml` | WordPress image |
| `MYSQL_DATABASE`, `MYSQL_USER`, `MYSQL_PASSWORD`, `MYSQL_ROOT_PASSWORD` | `Wordpress/docker-compose.yml` | MySQL image |

The WordPress passwords are placeholders. Change them before use.

## Build inputs
- Angular and React images run `npm install` at build time. The React image uses the committed lock file. The Angular Dockerfile names a lock file that is not in the repo. See [risk R-01](11-risks-and-technical-debt.md).
- The Ubuntu images run `apt-get update` and install packages at build time. Without a pinned tag, the result can change over time.
