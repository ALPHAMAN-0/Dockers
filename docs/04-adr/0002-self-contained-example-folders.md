---
status: accepted
date: 2026-02-07
decision-makers: project maintainers
---

# Keep each example in its own self-contained folder

## Context and Problem Statement

The repository holds five unrelated examples. They use different stacks: Angular 19 with
Node 18, React with Node 20, two Ubuntu containers with an SSH server, and WordPress with
MySQL 8.0. The root has no package manifest and no shared configuration, and the root README
tells the reader to `cd` into one folder and run it. How should the examples be laid out so
that a learner can open one example without understanding the others?

## Decision Drivers

* A reader who opens one example should not need to understand the others
* The JavaScript examples use different Node versions (18 and 20)
* Published host ports must not clash when examples run one at a time

## Considered Options

* One top-level folder per example, each with its own `Dockerfile` and, where needed, its own Compose file
* One root `docker-compose.yml` that starts every example
* A shared base Dockerfile used by all Ubuntu examples
* Root-level workspace tooling (for example npm workspaces)

## Decision Outcome

Chosen option: "One top-level folder per example, each with its own `Dockerfile` and, where
needed, its own Compose file", because each folder runs on its own, as the root README
describes, and changing one example cannot break another. We do not add shared root-level build
or orchestration files.

### Consequences

* Good, because each folder runs on its own, as the root README describes.
* Good, because changing one example cannot break another.
* Bad, because shared content is copied. The two Ubuntu examples have almost identical Dockerfiles.

### Confirmation

The repo root holds no Dockerfile, Compose file or package manifest. Each example keeps its files
in its own folder, for example `Angular 19/angular-docker-app/Dockerfile` and
`Wordpress/docker-compose.yml`. A root-level build or orchestration file would break this
decision and should be questioned in review.

## Pros and Cons of the Options

### One root `docker-compose.yml` that starts every example

* Good, because one command could start everything.
* Bad, because ports would clash: for example 2222 and 2223 for SSH, 3000 and 4200 for dev servers.
* Bad, because unrelated stacks would start together.

### A shared base Dockerfile used by all Ubuntu examples

* Good, because there is less duplication.
* Bad, because the two Ubuntu examples would need a shared file and build arguments.
* Neutral, because the repo does not say why it was not chosen (inferred). The two Ubuntu
  Dockerfiles are copies of each other, so duplication was accepted (inferred).

### Root-level workspace tooling (for example npm workspaces)

* Good, because one install step would cover the JavaScript examples.
* Bad, because Angular (Node 18) and React (Node 20) use different Node versions and toolchains.
* Neutral, because the repo does not say why it was not chosen (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`Angular 19/angular-docker-app/Dockerfile`, `React/myapp/Dockerfile`, `V8 Engine/Dockerfile`,
`Wordpress/docker-compose.yml`, `ARCHITECTURE.md`, `README.md`. The earliest evidence is
2026-02-07, when the first per-example Dockerfiles were added. The original reasoning was not
recorded; points marked (inferred) are reconstructed.
