# Django Application

Dockerized Django web application with Nginx and PostgreSQL. Part of a GitOps CI/CD pipeline — this repository contains the application code and `Jenkinsfile`. Infrastructure code (Terraform, Helm charts, Argo CD) lives in a separate repository.

## CI/CD Flow

```
Push to main
      │
      ▼
  Jenkins (EKS pod, polls every 5 min)
  ├── Kaniko: docker build → ECR push (tag v1.0.<BUILD_NUMBER>)
  └── Git: update image tag in infra repo → push
      │
      ▼
  Argo CD (watches infra repo)
  └── Helm sync → Kubernetes Deployment updated
```

## Local Development

```bash
cp .env.example .env   # fill in DB credentials
docker-compose up --build
```

The application is available at **http://localhost**.

## Structure

```
.
├── django/
│   ├── Dockerfile
│   ├── manage.py
│   ├── requirements.txt
│   └── mysite/
├── nginx/
│   └── default.conf
├── docker-compose.yml
├── Jenkinsfile         # CI pipeline: build → ECR push → update infra chart tag
└── .env.example
```

## Pipeline Stages

The `Jenkinsfile` runs inside the Kubernetes cluster using dedicated containers per stage:

1. **Resolve ECR Registry** — `aws-cli` container gets the account ID via Pod Identity and writes ECR credentials to a shared volume
2. **Build & Push** — Kaniko reads credentials from the shared volume, builds the Docker image, and pushes it to ECR with tag `v1.0.<BUILD_NUMBER>`
3. **Update chart** — `alpine/git` clones the infra repository, updates `image.repository` and `tag` in `Project/charts/django-app/values.yaml`, commits and pushes

Argo CD detects the git change and automatically rolls out the new image.

## Requirements

- Jenkins deployed on EKS with a service account that has ECR push permissions via **EKS Pod Identity**
- GitHub credentials stored in a Kubernetes Secret (`jenkins-github-creds`), injected via JCasC — not stored in this repository
- Infrastructure repository with Helm chart and Argo CD Application configured
