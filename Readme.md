# Jenkins CI/CD Pipeline with Docker

A Jenkins Declarative Pipeline that automates the CI/CD workflow for a small Python Flask application. The pipeline checks out source code, installs dependencies, runs linting and unit tests, builds a Docker image, pushes the image to Docker Hub, and deploys the new container on the Jenkins agent with a basic HTTP health check and rollback attempt.

> **Project scope:** This repository demonstrates a single-host Docker deployment. It is a learning project and is **not production-ready as-is**. See [Limitations and production considerations](#limitations-and-production-considerations).

## Table of contents

- [What the pipeline does](#what-the-pipeline-does)
- [Architecture and workflow](#architecture-and-workflow)
- [Repository structure](#repository-structure)
- [Technology stack](#technology-stack)
- [Prerequisites](#prerequisites)
- [Jenkins configuration](#jenkins-configuration)
- [Run the pipeline](#run-the-pipeline)
- [Verify the deployment](#verify-the-deployment)
- [Run the application locally](#run-the-application-locally)
- [Pipeline configuration](#pipeline-configuration)
- [Troubleshooting](#troubleshooting)
- [Limitations and production considerations](#limitations-and-production-considerations)

## What the pipeline does

The Jenkinsfile defines these stages:

| Stage | Description |
|---|---|
| Checkout | Checks out the source configured for the Jenkins job using `checkout scm`. |
| Install | Creates a Python virtual environment and installs the application requirements, `pytest`, and `flake8`. |
| Lint | Runs Flake8 against `app.py` and `test_app.py`. |
| Test | Runs the Pytest suite and writes a JUnit XML report to `test-results.xml`. |
| Docker Build | Builds the application image and tags it with the Jenkins build number and `latest`. |
| Push to Docker Hub | Authenticates using Jenkins credentials and pushes both image tags. |
| Deploy + Health Check | Replaces the named Docker container on the Jenkins agent, then checks `http://localhost:5050/health`. If the check fails, it attempts to start the previous image again. |

The pipeline also:

- Polls the configured SCM repository using `H/2 * * * *` (approximately every two minutes).
- Adds timestamps to console output.
- Stops a build that exceeds 15 minutes.
- Retains the 10 most recent Jenkins builds.
- Publishes the JUnit test report and performs Docker logout and dangling-image cleanup in the `post` section.

## Architecture and workflow

```text
Git repository
      |
      v
Jenkins Pipeline
      |
      +--> Checkout source
      |
      +--> Create Python venv / install dependencies
      |
      +--> Flake8 lint
      |
      +--> Pytest unit tests
      |
      +--> Build Docker image
      |       |-- natwar74/jenkins-cicd-app:<BUILD_NUMBER>
      |       `-- natwar74/jenkins-cicd-app:latest
      |
      +--> Push image to Docker Hub
      |
      `--> Deploy on Jenkins agent
              |
              +--> Run container on host port 5050
              |
              +--> Check /health endpoint
              |
              `--> On failure, attempt previous-image rollback
```

**Deployment model:** the Docker container is started on the machine where the Jenkins pipeline's shell steps run. The port mapping is host port `5050` to container port `5000`.

## Repository structure

```text
jenkins-cicd-pipeline-main/
├── .dockerignore
├── .gitignore
├── Dockerfile
├── Jenkinsfile
├── app.py
├── requirements.txt
├── test_app.py
└── README.md
```

| File | Purpose |
|---|---|
| `Jenkinsfile` | Defines the CI/CD stages, Docker image publishing, deployment, health check, and rollback attempt. |
| `app.py` | Flask application with `/` and `/health` routes. |
| `test_app.py` | Two basic endpoint tests using Flask's test client and Pytest. |
| `requirements.txt` | Pins the Flask application dependency. |
| `Dockerfile` | Builds the Python application image using `python:3.12-slim`. |
| `.dockerignore` | Excludes the virtual environment, Git metadata, Python cache, and test report from the Docker build context. |
| `.gitignore` | Excludes local virtual-environment and generated test/cache files from Git. |

## Technology stack

- **CI/CD:** Jenkins Declarative Pipeline
- **Application:** Python 3.12, Flask 3.1.0
- **Code quality:** Flake8
- **Testing:** Pytest
- **Containerization:** Docker
- **Image registry:** Docker Hub
- **Deployment:** Docker container on the Jenkins agent

## Prerequisites

The machine running the Jenkins pipeline (the Jenkins agent) needs:

1. Jenkins with Pipeline and Git support.
2. A Git repository containing this project.
3. Python 3 and the `venv` module.
4. Docker Engine and the Docker CLI.
5. `curl`.
6. Network access to the Git server and Docker Hub.
7. Permission for the Jenkins agent user to execute Docker commands.

The Jenkins agent must be able to create and run containers. Installing Docker on a separate machine is not enough unless the pipeline is configured to access that Docker daemon.

## Jenkins configuration

### 1. Add the Docker Hub credential

In Jenkins, open **Manage Jenkins → Credentials** and add a credential with:

- **Kind:** Username with password
- **Username:** your Docker Hub username
- **Password:** a Docker Hub access token (recommended) or password
- **ID:** `dockerhub-creds`

The ID must match the value used in the Jenkinsfile:

```groovy
DOCKERHUB = credentials('dockerhub-creds')
```

Do not put registry passwords or access tokens directly in the Jenkinsfile or commit them to Git.

### 2. Check the Docker Hub repository

The current Jenkinsfile publishes to:

```text
natwar74/jenkins-cicd-app
```

Make sure this repository exists in Docker Hub and that the credential configured above has permission to push to it. If you use a different Docker Hub namespace or repository, update `IMAGE_NAME` in the Jenkinsfile.

### 3. Create the Jenkins Pipeline job

1. Create a new **Pipeline** job in Jenkins.
2. Under Pipeline, select **Pipeline script from SCM**.
3. Select **Git** and enter the URL of your repository.
4. Configure the branch that contains this project (for example, `*/main`, if that is your branch).
5. Set the script path to `Jenkinsfile`.
6. Save the job and run **Build Now**.

The `pollSCM` trigger is declared in the Jenkinsfile. It checks the configured SCM for changes on its polling schedule; it is not a webhook trigger.

### 4. Confirm agent permissions and port availability

The Jenkins agent user must be able to run `docker build`, `docker login`, `docker push`, `docker run`, and other Docker commands used by the pipeline. Host port `5050` must also be available for the application container.

## Run the pipeline

After configuring the job, start a build from Jenkins. A successful run should complete all stages:

1. Source checkout
2. Dependency installation
3. Linting
4. Unit tests
5. Docker image build
6. Docker Hub push
7. Container deployment and health check

The image tags use the Jenkins `BUILD_NUMBER`, for example:

```text
natwar74/jenkins-cicd-app:12
natwar74/jenkins-cicd-app:latest
```

The actual numeric tag depends on the Jenkins job's build number.

## Verify the deployment

Run these commands on the Jenkins agent host (or the machine running the Docker daemon used by the pipeline):

```bash
docker ps
docker image ls natwar74/jenkins-cicd-app
```

Check the application's health endpoint:

```bash
curl http://localhost:5050/health
```

Expected response:

```json
{"status":"ok"}
```

Open the application route from a machine that can reach the Jenkins agent:

```text
http://<JENKINS-AGENT-HOST>:5050/
```

The application root route currently returns:

```text
Hello from Jenkins CI/CD Pipeline - version 2!
```

## Run the application locally

### Option A: Run with Python

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
pip install pytest flake8

flake8 app.py test_app.py --max-line-length=100
pytest -v
python app.py
```

In another terminal:

```bash
curl http://localhost:5000/
curl http://localhost:5000/health
```

### Option B: Run with Docker

Build the image:

```bash
docker build -t jenkins-cicd-app:local .
```

Run the container:

```bash
docker run -d --name jenkins-cicd-app-local -p 5050:5000 jenkins-cicd-app:local
```

Verify it:

```bash
curl http://localhost:5050/health
```

Stop and remove the local test container:

```bash
docker rm -f jenkins-cicd-app-local
```

## Pipeline configuration

The following values are currently defined in the `Jenkinsfile`:

| Setting | Current value | Meaning |
|---|---|---|
| Docker image | `natwar74/jenkins-cicd-app` | Docker Hub image repository |
| Image tag | `${BUILD_NUMBER}` | Unique tag based on the Jenkins build number |
| Additional tag | `latest` | Moving tag for the most recently pushed build |
| Jenkins credential ID | `dockerhub-creds` | Username/password credential used for Docker Hub |
| Container name | `jenkins-cicd-app` | Name assigned to the deployed container |
| Host/container ports | `5050:5000` | Host port 5050 forwards to container port 5000 |
| Build timeout | 15 minutes | Maximum pipeline execution time |
| Build retention | 10 builds | Number of recent builds retained |
| SCM polling | `H/2 * * * *` | Polls the configured SCM approximately every two minutes |

## Troubleshooting

| Problem | What to check |
|---|---|
| `python3` or `venv` not found | Install Python 3 and its venv support on the Jenkins agent. |
| `docker: command not found` | Install Docker CLI/Engine on the agent and ensure Docker is in the agent user's `PATH`. |
| Docker permission denied | Check Docker daemon availability and the Jenkins agent user's Docker permissions. |
| Docker Hub login or push fails | Verify the `dockerhub-creds` credential, token permissions, and `IMAGE_NAME`. |
| Port binding fails | Check whether another process or container is already using host port `5050`. |
| Health check fails | Inspect `docker logs jenkins-cicd-app` and confirm that the container starts and listens on port `5000`. |
| JUnit report is missing | Check the Test stage output and whether `test-results.xml` was generated. |

Useful container diagnostics:

```bash
docker ps -a
docker logs jenkins-cicd-app
docker inspect jenkins-cicd-app
```

## Limitations and production considerations

This project is a practical CI/CD learning foundation. The current implementation has important limitations that should be addressed before using it for a production service:

- **Single-host deployment:** the pipeline deploys directly to the Jenkins agent's Docker daemon. It does not deploy to a separate production environment or an orchestrator.
- **Deployment downtime:** the current script removes the existing container before starting the replacement. This can cause downtime. A rolling, blue/green, or reverse-proxy-based deployment strategy would reduce or avoid this.
- **Development server:** `app.py` starts Flask's built-in development server. A production WSGI server such as Gunicorn should be configured for a real production deployment.
- **Basic health check:** the pipeline checks one HTTP endpoint for a limited number of attempts. It does not provide readiness management, ongoing monitoring, or alerting.
- **Rollback is best-effort:** the script records the previous container image and attempts to run it if the new container fails its health check. It is not a fully tested release/rollback system and does not preserve all previous container configuration or application state.
- **Mutable `latest` tag:** `latest` changes with each push. Deployments should use immutable image digests or release tags where appropriate.
- **No image or dependency security scanning:** vulnerability scanning, dependency auditing, and a defined image-hardening process are not included.
- **No secrets-management strategy for the application:** only Docker Hub registry credentials are configured through Jenkins credentials.
- **Limited test coverage:** the repository contains two endpoint status-code tests. It does not include integration, load, or end-to-end tests.
- **No infrastructure automation or observability stack:** infrastructure provisioning, centralized logs, metrics, dashboards, and alerting are outside the current implementation.

These are improvement opportunities, not features that the current repository already provides.

## License

No license file is included in the supplied repository. Add a `LICENSE` file if you intend to publish or distribute this project under a specific open-source license.
