# 7. Deployment view

Everything runs on a developer machine with Docker. The repo has no hosting platform, no cloud
service and no CI pipeline. Hosting: Not applicable: the repo has no hosting or cloud configuration
(no hosting config file and no workflow files). The local deployment is drawn in
[C4 deployment](../03-c4-model/05-deployment.md).

## Environments

Only one environment is visible: a local developer machine with Docker Engine. Each example is
reached on the host port listed in the run commands below.

## Build and run

Run these from the example folder. Quote folder names that contain spaces. The commands are as
documented in the root README and the Compose files. They have not been run for this page.

| Example | Build and run | Host ports | Source |
|---------|---------------|------------|--------|
| Angular Example (Compose) | `docker-compose up --build` from `Angular 19/angular-docker-app` | 4200 (see [R-03](11-risks-and-technical-debt.md)) | `Angular 19/angular-docker-app/docker-compose.yml` |
| Angular Example (image) | `docker build -t angular-docker-app .` from `Angular 19/angular-docker-app` | 80 when run with `docker run -p 80:80` | `Angular 19/angular-docker-app/Dockerfile` |
| React Example | `docker build -t react-app .`, then `docker run -p 3000:3000 react-app`, from `React/myapp` | 3000 | `React/myapp/Dockerfile` |
| V8 Engine Example | `docker-compose up --build` from `V8 Engine`, then `ssh vscode@localhost -p 2222` | 2222 | `V8 Engine/docker-compose.yml` |
| Test Linux Example | `docker-compose up --build` from `Test Linux OS Connect With VS code` | 2223 | `Test Linux OS Connect With VS code/docker-compose.yml` |
| WordPress Example | `docker-compose up` from `Wordpress` (not in the root README) | 8080 | `Wordpress/docker-compose.yml` |

## Configuration

The table lists environment variable names only. Values are not copied here. Each name is set in a
Compose file.

| Environment variable | Purpose | Required | Set in |
|----------------------|---------|----------|--------|
| `CHOKIDAR_USEPOLLING` | Makes the Angular dev server poll for file changes (inferred). | Set in the Compose file | `Angular 19/angular-docker-app/docker-compose.yml` |
| `PASSWORD` | Intended as a login password, but no file in the repo reads it. | Set in the Compose files, but unused | `V8 Engine/docker-compose.yml`, `Test Linux OS Connect With VS code/docker-compose.yml` |
| `WORDPRESS_DB_HOST`, `WORDPRESS_DB_USER`, `WORDPRESS_DB_PASSWORD`, `WORDPRESS_DB_NAME` | Connect the WordPress image to the database. | Set in the Compose file | `Wordpress/docker-compose.yml` |
| `MYSQL_DATABASE`, `MYSQL_USER`, `MYSQL_PASSWORD`, `MYSQL_ROOT_PASSWORD` | Create the MySQL database and users. | Set in the Compose file | `Wordpress/docker-compose.yml` |

The WordPress password values are placeholders. Change them before use. The `PASSWORD` variable
is covered by [R-07](11-risks-and-technical-debt.md).

## Build inputs

- The Angular and React images run `npm install` at build time. The React image uses the committed
  `package-lock.json`. The Angular Dockerfile names a lock file that is not in the repo
  (see [R-01](11-risks-and-technical-debt.md)).
- The Ubuntu images run `apt-get update` and install packages at build time. Without a pinned tag,
  the result can change over time (see [R-08](11-risks-and-technical-debt.md)).
- The WordPress and MySQL images are not pinned to a patch version (`wordpress:latest`, `mysql:8.0`).

**Evidence:** `README.md`, `Angular 19/angular-docker-app/docker-compose.yml`, `Angular 19/angular-docker-app/Dockerfile`, `React/myapp/Dockerfile`, `V8 Engine/docker-compose.yml`, `Test Linux OS Connect With VS code/docker-compose.yml`, `Wordpress/docker-compose.yml`
