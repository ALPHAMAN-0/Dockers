# 10. Quality requirements

The repo states no quality targets and no measurements. The tree below lists the qualities the code
points to, using ISO 25010 names. The scenarios describe what should happen. None of them has been
run. Requirement IDs refer to the [traceability matrix](../05-rtm/README.md).

## Quality tree

```mermaid
flowchart LR
    Q["Quality"] --> U["Usability: learnability"]
    Q --> P["Portability"]
    Q --> R["Reliability: reproducible builds"]
    Q --> S["Security: no real credentials"]
    U --> QS01["QS-01 React commands"]
    U --> QS02["QS-02 time to first run"]
    U --> QS05["QS-05 WordPress run command"]
    P --> QS07["QS-07 any host with Docker"]
    R --> QS03["QS-03 repeatable build"]
    R --> QS06["QS-06 automatic restart"]
    S --> QS04["QS-04 no real credentials"]
```

## Quality scenarios

| ID | Quality | Scenario | Measure | Related requirement |
|----|---------|----------|---------|---------------------|
| QS-01 | Usability (learnability) | A reader opens the root README and runs the React commands in `React/myapp`. Expected result: the app answers on port 3000. | Target not defined. The commands are documented; not run here. | [FR-10](../05-rtm/README.md#functional-requirements) |
| QS-02 | Usability (time to first run) | A reader runs `docker-compose up --build` in the `V8 Engine` folder. Expected result: the SSH server starts in the foreground. | Target not defined. The Dockerfile starts `sshd`; not run here. | [FR-06](../05-rtm/README.md#functional-requirements) |
| QS-03 | Reliability (reproducible builds) | A reader builds the Angular image twice on a clean machine. Expected result: both builds succeed with the same inputs. | Target not defined. It fails as written: the Dockerfile names a lock file that is not in the repo ([R-01](11-risks-and-technical-debt.md)). | [NFR-01](../05-rtm/README.md#non-functional-requirements) |
| QS-04 | Security | A reader inspects the committed Compose files. Expected result: no real credentials. | Target not defined. Weak literal default passwords are present in two SSH Compose files ([R-07](11-risks-and-technical-debt.md)). | [NFR-02](../05-rtm/README.md#non-functional-requirements) |
| QS-05 | Usability | A reader looks for the WordPress run command in the root README. Expected result: the command is listed. | Target not defined. Not in the root README; found only in the Compose file. | [FR-10](../05-rtm/README.md#functional-requirements) |
| QS-06 | Reliability (restart) | The WordPress container stops unexpectedly. Expected result: Docker restarts it. | Target not defined. `restart: always` is set; not run here. | [NFR-03](../05-rtm/README.md#non-functional-requirements) |
| QS-07 | Portability | A reader with Docker and Compose runs the V8 Engine example on another host. Expected result: the container builds and starts. | Target not defined. Only Linux-based images are used; not tested on other hosts. | [FR-09](../05-rtm/README.md#functional-requirements) |

**Evidence:** `README.md`, `V8 Engine/Dockerfile`, `V8 Engine/docker-compose.yml`, `Angular 19/angular-docker-app/Dockerfile`, `Wordpress/docker-compose.yml`, `React/myapp/Dockerfile`
