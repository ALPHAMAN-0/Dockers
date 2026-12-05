# 8. Crosscutting concepts

## Authentication and access
- **SSH (V8 Engine, Test Linux)**: the `vscode` user is created in each Dockerfile. No password or key is set in the Dockerfile. (inferred: login may fail as written)
- **Sudo**: the `vscode` user has passwordless sudo, set by a sudoers line in each Ubuntu Dockerfile. This is a broad grant, acceptable only for a local learning container.
- **WordPress**: a database user is created by the MySQL image from environment variables. No application login is configured in the repo.
- **Angular and React**: no authentication code exists in the sample apps.

## Configuration
- Angular reads build-time settings from `Angular 19/angular-docker-app/src/environments/environment.ts` and `Angular 19/angular-docker-app/src/environments/environment.prod.ts`. Only the `production` flag is read, in `Angular 19/angular-docker-app/src/main.ts`.
- `Angular 19/angular-docker-app/src/app/app.config.ts` holds a second set of settings. Nothing imports it, so it has no effect.
- Container settings come from environment variables in compose files. Names are listed in [section 7](07-deployment-view.md).

## Validation and error handling
- No input validation exists. The sample apps take no input.
- Angular's bootstrap file logs bootstrap errors with a console error call. (observed)

## Logging and observability
- The apps use the browser console only.
- Container logs are read with `docker logs` or Compose output. (inferred: standard Docker behaviour)
- No metrics, tracing or health checks are configured.

## Persistence
- **WordPress**: named volumes `wordpress_data` (WordPress files) and `db_data` (MySQL data).
- **V8 Engine**: named volume `v8-volume` mounted at the `v8` folder in the vscode home directory.
- **Test Linux**: named volume `v8-volume` mounted at a `TestLinuxOSConnectWithVSCode` folder in the vscode home directory. The volume name is copied from the V8 example.
- **Angular compose**: the `src` folder is bind-mounted for live editing. `node_modules` is an anonymous volume.

## Build and packaging
- Angular uses a two-stage build (see [ADR-0003](../adr/0003-multi-stage-build-with-nginx-for-angular.md)).
- `.dockerignore` files exclude some build inputs. The Angular one is too broad (see [risk R-02](11-risks-and-technical-debt.md)). The React example has no `.dockerignore`.

## Internationalisation
Not applicable: the sample pages are in English only and no translation files exist.

## Testing
- React has one render test: `React/myapp/src/App.test.js`. It runs with `react-scripts test`.
- Angular has one spec file: `Angular 19/angular-docker-app/src/app/app.component.spec.ts`. Its runner config is missing (see [risk R-12](11-risks-and-technical-debt.md)).
- No test runs inside the Docker builds.
