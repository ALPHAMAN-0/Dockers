# ADR-0003: Build the Angular app in a Node stage and serve it with Nginx

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
An Angular app needs Node and npm to build. It only needs a web server to serve the built files. The root README calls the Angular example a "multi-stage build": Node 18 builds the app, and Nginx Alpine serves it. The Dockerfile in `Angular 19/angular-docker-app/Dockerfile` follows that plan. The final image should be small and should not carry the build toolchain.

## Decision
We use a two-stage Dockerfile. The first stage uses `node:18` to run `npm install` and the production build. The final stage uses `nginx:alpine` and copies the build output into the Nginx web root. The image exposes port 80.

## Alternatives Considered
### Alternative 1: Single stage that runs the dev server in the image
- **Pros**: Simpler file. Matches the `npm start` command used in the compose file.
- **Cons**: The image keeps Node, npm and all dev dependencies.
- **Why not**: The repo does not say. (inferred) The compose file uses a separate dev path, so the production image was kept lean.

### Alternative 2: Serve the build with a Node static server
- **Pros**: One runtime for build and serve.
- **Cons**: A Node process must run in production.
- **Why not**: The repo does not say. (inferred) Nginx is a common static server.

### Alternative 3: Build on the host and copy `dist` into the image
- **Pros**: No Node stage. Faster rebuilds.
- **Cons**: The build depends on the host toolchain.
- **Why not**: The repo does not say. (inferred)

## Consequences
### Positive
- The final image contains only Nginx and static files.
- The pattern is common and easy to learn.

### Negative
- The final stage has no Node. The compose file runs `npm start`, which fails in that image. See [risk R-03](../architecture/11-risks-and-technical-debt.md).

### Risks
- The Dockerfile copies a lock file and the build reads files that `.dockerignore` excludes. Both break the build as written. See [risk R-01](../architecture/11-risks-and-technical-debt.md) and [risk R-02](../architecture/11-risks-and-technical-debt.md).
