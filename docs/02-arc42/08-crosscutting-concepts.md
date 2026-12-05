# 8. Crosscutting concepts

These concepts apply across the examples. Each concept is described only where the code has it.

## Authentication and access

- **SSH (V8 Engine, Test Linux):** each Dockerfile creates the `vscode` user. No password or key is
  set in the Dockerfile, so the login may fail as written (inferred; not tested).
- **Sudo:** the `vscode` user has passwordless sudo, granted by a sudoers line in each Ubuntu
  Dockerfile. That is a broad grant, which suits only a local learning container.
- **WordPress:** the MySQL image creates the database user from environment variables. The repo
  configures no application login.
- **Angular and React:** the sample apps have no authentication code.

## Configuration

- The Angular app reads build-time settings from `Angular 19/angular-docker-app/src/environments/environment.ts`
  and `Angular 19/angular-docker-app/src/environments/environment.prod.ts`. Only the `production`
  flag is read, in `Angular 19/angular-docker-app/src/main.ts`.
- `Angular 19/angular-docker-app/src/app/app.config.ts` holds a second set of settings. Nothing
  imports it, so it has no effect.
- Container settings come from environment variables in the Compose files. The names are listed in
  [§7](07-deployment-view.md#configuration).

## Validation and error handling

- No input validation exists. The sample apps take no input.
- The Angular bootstrap file logs bootstrap errors with `console.error` (observed).

## Logging and observability

- The apps use the browser console only.
- Container logs are read with `docker logs` or the Compose output (inferred: standard Docker behaviour).
- No metrics, tracing or health checks are configured.

## Persistence

- **WordPress:** named volumes `wordpress_data` (WordPress files) and `db_data` (MySQL data).
- **V8 Engine:** named volume `v8-volume`, mounted at the `v8` folder in the `vscode` home directory.
- **Test Linux:** named volume `v8-volume`, mounted at a `TestLinuxOSConnectWithVSCode` folder in the
  `vscode` home directory. The volume name is copied from the V8 Engine example (see [R-14](11-risks-and-technical-debt.md)).
- **Angular Compose:** the `src` folder is bind-mounted for live editing. `node_modules` is an
  anonymous volume.
- The WordPress containers restart automatically (`restart: always`) and keep their data in the
  named volumes. See [NFR-03 in the RTM](../05-rtm/README.md#non-functional-requirements).

## Build and packaging

- The Angular image uses a two-stage build ([ADR-0003](../04-adr/0003-multi-stage-build-with-nginx-for-angular.md)).
- `.dockerignore` files exclude some build inputs. The Angular one is too broad
  ([R-02](11-risks-and-technical-debt.md)). The React example has no `.dockerignore`
  ([R-10](11-risks-and-technical-debt.md)).

## Domain model

Not applicable: the examples have no domain model. See [C4 Level 4](../03-c4-model/04-code.md).

## Internationalisation

Not applicable: the sample pages are in English only and no translation files exist.

## Testing

- React has one render test, `React/myapp/src/App.test.js`, which runs with `react-scripts test`.
- Angular has one spec file, `Angular 19/angular-docker-app/src/app/app.component.spec.ts`. Its
  runner config is missing (see [R-12](11-risks-and-technical-debt.md)).
- No test runs inside the Docker builds, and there is no CI workflow ([R-16](11-risks-and-technical-debt.md)).

**Evidence:** `Angular 19/angular-docker-app/src/main.ts`, `Angular 19/angular-docker-app/src/app/app.config.ts`, `Angular 19/angular-docker-app/src/environments/environment.ts`, `Angular 19/angular-docker-app/.dockerignore`, `React/myapp/src/App.test.js`, `V8 Engine/Dockerfile`, `V8 Engine/docker-compose.yml`, `Test Linux OS Connect With VS code/docker-compose.yml`, `Wordpress/docker-compose.yml`
