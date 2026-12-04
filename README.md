# Jenkins pipeline: from a push to Kubernetes

A small Flask app, and the real point of this repo: a Jenkins pipeline that takes every push on `main` all the way to a Kubernetes cluster. I built it to learn CI/CD end to end, with Jenkins itself running in Docker.

## What happens on a push

```mermaid
flowchart LR
  push[git push] --> jenkins[Jenkins]
  jenkins --> lint[flake8]
  lint --> tests[pytest, coverage 80% min]
  tests --> build[docker build]
  build --> hub[Docker Hub]
  hub --> helm[helm upgrade]
  helm --> k8s[Kubernetes, 3 replicas]
```

1. GitHub calls Jenkins with a webhook, so the pipeline starts by itself.
2. flake8 checks the code, only for real errors (syntax, undefined names).
3. pytest runs the tests, and if coverage is under 80% the build stops there.
4. The image is built and tagged twice: with the build number and with `latest`.
5. Both tags go to Docker Hub. The login comes from Jenkins credentials, so no password is in the repo.
6. Helm installs or upgrades the app on the cluster.

## What's in the repo

- `app/`: the Flask app (`/` and `/health`) and its tests
- `Jenkinsfile`: the pipeline
- `jenkins/`: my Jenkins image, with Python, Docker, kubectl, Helm and the plugins already in it
- `mon-app/`: the Helm chart
- `k8s/`: the plain manifests I used before moving to Helm

## Run the app locally

```bash
pip install -r requirements.txt
pytest app/tests/
gunicorn -b 0.0.0.0:5000 app.app:app
```

## What I'd fix now

- **Helm always deploys `latest`.** Jenkins pushes a new image with the build number, but the chart still asks for `latest` with `pullPolicy: IfNotPresent`. So a node that already has an old `latest` keeps using it, and Helm sees no change, so the pods don't even restart. The fix is to deploy the exact build: `helm upgrade --install mon-app ./mon-app --set image.tag=$BUILD_NUMBER`.
- **The Jenkins image gives the `jenkins` user sudo without a password.** That was fine on my laptop, but not on a real server.
