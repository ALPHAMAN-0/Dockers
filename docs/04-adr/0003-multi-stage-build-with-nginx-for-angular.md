---
status: accepted
date: 2026-02-07
decision-makers: project maintainers
---

# Build the Angular app in a Node stage and serve it with Nginx

## Context and Problem Statement

An Angular app needs Node and npm to build, but it only needs a web server to serve the built
files. The final image should be small and should not carry the build toolchain. How should the
Angular example's Dockerfile be structured?

## Decision Drivers

* The final image should contain only what serves the static files
* The build should run in a known Node version (18)
* The pattern should be common and easy to learn

## Considered Options

* Two-stage Dockerfile: a Node 18 stage builds, an `nginx:alpine` stage serves
* A single stage that runs the dev server inside the image
* Serving the build with a Node static server
* Building on the host and copying `dist` into the image

## Decision Outcome

Chosen option: "Two-stage Dockerfile: a Node 18 stage builds, an `nginx:alpine` stage serves",
because the final image then contains only Nginx and the static files, and Nginx is a common
static server that is easy to learn.

### Consequences

* Good, because the final image contains only Nginx and static files.
* Good, because the pattern is common and easy to learn.
* Bad, because the final stage has no Node. The Compose service in the same folder runs
  `npm start` on that image, which fails there. See [R-03](../02-arc42/11-risks-and-technical-debt.md).

### Confirmation

`Angular 19/angular-docker-app/Dockerfile` has a `FROM node:18 AS build` stage and a final
`FROM nginx:alpine` stage that copies the build output to the Nginx web root and exposes port 80.
Two build inputs break the build as written: see [R-01](../02-arc42/11-risks-and-technical-debt.md)
and [R-02](../02-arc42/11-risks-and-technical-debt.md). Until they are fixed, the Confirmation
is only partly met.

## Pros and Cons of the Options

### A single stage that runs the dev server in the image

* Good, because the file is simpler and matches the `npm start` command used in the Compose file.
* Bad, because the image keeps Node, npm and all dev dependencies.
* Neutral, because the repo does not say why it was not chosen (inferred). The Compose file uses
  a separate dev path, so the production image was kept lean (inferred).

### Serving the build with a Node static server

* Good, because one runtime would build and serve the app.
* Bad, because a Node process must run in production.
* Neutral, because the repo does not say why it was not chosen (inferred).

### Building on the host and copying `dist` into the image

* Good, because there is no Node stage, and rebuilds are faster.
* Bad, because the build depends on the host toolchain.
* Neutral, because the repo does not say why it was not chosen (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`Angular 19/angular-docker-app/Dockerfile`, `Angular 19/angular-docker-app/docker-compose.yml`,
`Angular 19/angular-docker-app/.dockerignore`, `README.md`. The earliest evidence is 2026-02-07,
when the Dockerfile was first added. The original reasoning was not recorded; points marked
(inferred) are reconstructed.
