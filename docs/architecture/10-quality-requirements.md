# 10. Quality requirements

The repo has no stated quality targets and no measurements. The tree below lists the qualities the code points to. The scenarios describe what should happen. None has been run. Requirement IDs refer to the [traceability matrix](../requirements/traceability-matrix.md).

## Quality tree
- **Usability**
  - Learnability: a reader finds the run command for each example in the root README.
  - Time to first run: the example starts after one documented command.
- **Portability**
  - Runs on any host with Docker and Docker Compose.
- **Reproducibility**
  - Same image build from the same inputs.
- **Security (for a learning environment)**
  - No real secrets in committed files.
  - Login to containers is controlled.

## Quality scenarios
| ID | Quality | Scenario | Expected result | Status today |
|----|---------|----------|-----------------|--------------|
| QS-01 | Learnability | A reader opens the root README and runs the React commands in `React/myapp`. | The app answers on port 3000. | Commands are documented. Not run here. |
| QS-02 | Time to first run | A reader runs `docker-compose up --build` in the `V8 Engine` folder. | The SSH server starts in the foreground. | Dockerfile starts `sshd`. Not run here. |
| QS-03 | Reproducibility | A reader builds the Angular image twice on a clean machine. | Both builds succeed with the same inputs. | Fails as written: the Dockerfile names a lock file that is not in the repo. See [R-01](11-risks-and-technical-debt.md). |
| QS-04 | Security | A reader inspects the committed Compose files. | No real credentials are present. | Weak default passwords are present in two files. See [R-07](11-risks-and-technical-debt.md). |
| QS-05 | Learnability | A reader looks for the WordPress run command in the root README. | The command is listed. | Not in the root README. Found only in the compose file. |
