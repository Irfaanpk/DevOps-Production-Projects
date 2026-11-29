# Cloud CI/CD with GitHub Actions

<div align="center">

![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-CI%2FCD-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-Cloud-232F3E?style=flat-square)
![Docker](https://img.shields.io/badge/Docker-Containers-2496ED?style=flat-square&logo=docker&logoColor=white)
![Python](https://img.shields.io/badge/Python-Application-3776AB?style=flat-square&logo=python&logoColor=white)
![Amazon ECS](https://img.shields.io/badge/Amazon_ECS-Deployment-FF9900?style=flat-square)
![Level](https://img.shields.io/badge/Level-Advanced-0F172A?style=flat-square)

**Automated, secure and cloud-native software delivery using GitHub Actions.**

</div>

---

## 1. Project Overview

This project demonstrates the implementation of a cloud-native Continuous Integration and Continuous Delivery pipeline using GitHub Actions and Amazon Web Services.

The pipeline automates source code validation, application testing, dependency caching, Docker image creation, container registry integration, staging deployment, production approval, deployment verification and automated rollback.

GitHub Actions authenticates with AWS using OpenID Connect (OIDC), eliminating the requirement to store long-lived AWS access keys inside GitHub.

The application is deployed to Amazon ECS using AWS Fargate, with separate staging and production services.

## 2. Project Objectives

- Implement GitHub Actions workflows.
- Configure GitHub-hosted runners.
- Implement event-based pipeline triggers.
- Configure pull request validation.
- Automate application testing and linting.
- Implement dependency caching.
- Execute matrix builds.
- Generate and upload build artifacts.
- Implement reusable workflows.
- Configure GitHub repository variables.
- Configure GitHub environments.
- Implement AWS authentication using OIDC.
- Configure least-privilege AWS IAM roles.
- Build and publish Docker images to Amazon ECR.
- Deploy applications to Amazon ECS Fargate.
- Implement staging and production environments.
- Configure production deployment approvals.
- Implement application health checks.
- Configure automated deployment rollback.
- Implement workflow concurrency controls.
- Configure branch protection and required status checks.
- Implement scheduled workflows.
- Troubleshoot CI/CD failures.

## 3. Architecture

```mermaid
flowchart TD

    A[Developer] --> B[GitHub Repository]

    B --> C{GitHub Event}

    C -->|Pull Request| D[CI Validation]
    C -->|Push to Main| E[Delivery Workflow]

    D --> F[Matrix Testing]
    F --> G[Lint and Unit Tests]
    G --> H[Build Reports]

    E --> I[Reusable CI Workflow]
    I --> J[GitHub Hosted Runner]

    J --> K[GitHub OIDC Provider]
    K --> L[AWS IAM Role]

    J --> M[Docker Image Build]
    L --> N[Amazon ECR]
    M --> N

    N --> O[Amazon ECS Staging]
    O --> P[Staging Health Check]

    P --> Q{Production Approval}

    Q -->|Approved| R[Amazon ECS Production]
    Q -->|Rejected| S[Deployment Aborted]

    R --> T{Deployment Validation}

    T -->|Success| U[Deployment Completed]
    T -->|Failure| V[Automated Rollback]
```

## 4. Technology Stack

| Technology | Purpose |
| :--- | :--- |
| GitHub Actions | CI/CD automation |
| GitHub Repositories | Source code management |
| GitHub-hosted Runners | Workflow execution |
| Python | Application development |
| Flask | Web application framework |
| Pytest | Automated unit testing |
| Ruff | Python code validation |
| Docker | Application containerization |
| Amazon ECR | Container image registry |
| Amazon ECS | Container orchestration |
| AWS Fargate | Serverless container execution |
| AWS IAM | Authentication and authorization |
| OpenID Connect | Temporary cloud authentication |
| Application Load Balancer | Application traffic distribution |
| Amazon CloudWatch | Application logs |
| AWS CLI | Cloud resource management |

## 5. Lab Environment

| Component | Configuration |
| :--- | :--- |
| GitHub Repository | github-actions-cloud-cicd |
| Runner | Ubuntu GitHub-hosted runner |
| AWS Region | ap-south-1 |
| Container Registry | Amazon ECR |
| ECS Cluster | github-actions-cluster |
| Staging Service | enterprise-staging |
| Production Service | enterprise-production |
| Container Port | 8080 |
| Fargate CPU | 0.25 vCPU |
| Fargate Memory | 0.5 GB |
| Staging Desired Count | 1 |
| Production Desired Count | 1 |
| Load Balancer | Application Load Balancer |

This lab uses a shared ECS cluster and load balancer to reduce infrastructure costs.

Actual enterprise environments should consider separate AWS accounts, networks, clusters and deployment roles for staging and production.

> [!WARNING]
> AWS Fargate, Application Load Balancer, public IPv4 addresses, ECR and CloudWatch may incur charges. Delete the lab infrastructure after completing the implementation.

## 6. Prerequisites

- Active GitHub account.
- Active AWS account.
- Git installed locally.
- AWS CLI configured.
- Python installed locally.
- Docker installed locally.
- Basic understanding of Git and GitHub.
- Basic understanding of AWS IAM, VPC, ECR and ECS.
- Permission to create AWS IAM roles and cloud resources.

Verify the local tools.

```bash
git --version
python --version
docker --version
aws --version
```

Verify AWS authentication.

```bash
aws sts get-caller-identity
```

---

## 7. Implementation

## Step 1 — Create the GitHub Repository

Create a GitHub repository named:

```text
github-actions-cloud-cicd
```

Initialize the repository with a README.

Clone the repository.

```bash
git clone https://github.com/YOUR_USERNAME/github-actions-cloud-cicd.git

cd github-actions-cloud-cicd
```

Create the project directories.

```bash
mkdir -p tests
mkdir -p scripts
mkdir -p ecs
mkdir -p .github/workflows
```

## Step 2 — Create the Python Application

Create `app.py`.

```python
import os

from flask import Flask, jsonify

app = Flask(__name__)


@app.get("/")
def home():
    return jsonify(
        {
            "application": "Cloud CI/CD with GitHub Actions",
            "environment": os.getenv("APP_ENV", "development"),
            "version": os.getenv("APP_VERSION", "development"),
        }
    )


@app.get("/health")
def health():
    return jsonify({"status": "healthy"}), 200


@app.get("/version")
def version():
    return jsonify(
        {
            "version": os.getenv("APP_VERSION", "development")
        }
    )
```

The application provides the following endpoints.

| Endpoint | Purpose |
| :--- | :--- |
| / | Application information |
| /health | Application health status |
| /version | Application version |

## Step 3 — Configure Application Dependencies

Create `requirements.txt`.

```text
Flask==3.1.2
gunicorn==23.0.0
```

Create `requirements-dev.txt`.

```text
-r requirements.txt
pytest==8.4.2
ruff==0.13.2
```

These are example pinned versions. Review and update them to supported security-patched versions before production use.

Create a Python virtual environment.

```bash
python -m venv .venv
```

Activate the virtual environment on Linux.

```bash
source .venv/bin/activate
```

For Windows Git Bash:

```bash
source .venv/Scripts/activate
```

Install dependencies.

```bash
python -m pip install --upgrade pip

pip install -r requirements-dev.txt
```

## Step 4 — Create Automated Unit Tests

Create `tests/test_app.py`.

```python
from app import app


def test_home():

    client = app.test_client()

    response = client.get("/")

    assert response.status_code == 200

    assert response.json["application"] == (
        "Cloud CI/CD with GitHub Actions"
    )


def test_health():

    client = app.test_client()

    response = client.get("/health")

    assert response.status_code == 200

    assert response.json["status"] == "healthy"


def test_version(monkeypatch):

    monkeypatch.setenv("APP_VERSION", "1.0.0")

    client = app.test_client()

    response = client.get("/version")

    assert response.status_code == 200

    assert response.json["version"] == "1.0.0"
```

Run the tests.

```bash
python -m pytest -v
```

Expected result:

```text
3 passed
```

Run code validation.

```bash
ruff check .
```

Expected result:

```text
All checks passed!
```

## Step 5 — Test the Application Locally

Run the Flask application.

```bash
python -m flask --app app run --port 8080
```

Open another terminal.

```bash
curl http://localhost:8080
```

```bash
curl http://localhost:8080/health
```

Expected response:

```json
{
    "status": "healthy"
}
```

Stop the development server after validation.

## Step 6 — Create the Dockerfile

Create `Dockerfile`.

```dockerfile
FROM python:3.12-slim

WORKDIR /app

ENV PYTHONUNBUFFERED=1
ENV PYTHONDONTWRITEBYTECODE=1

RUN groupadd --system appgroup && \
    useradd --system \
    --gid appgroup \
    --no-create-home appuser

COPY requirements.txt .

RUN pip install --no-cache-dir \
    -r requirements.txt

COPY --chown=appuser:appgroup app.py .

USER appuser

EXPOSE 8080

HEALTHCHECK --interval=30s \
    --timeout=5s \
    --start-period=15s \
    --retries=3 \
    CMD python -c "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8080/health', timeout=3)"

CMD ["gunicorn", "--bind", "0.0.0.0:8080", "--workers", "2", "app:app"]
```

Create `.dockerignore`.

```text
.git
.github
.venv
__pycache__
.pytest_cache
.ruff_cache
tests
scripts
ecs
*.log
.env
README.md
```

Build the Docker image.

```bash
docker build -t github-actions-app:local .
```

Run the container.

```bash
docker run -d \
    --name github-actions-app \
    -p 8090:8080 \
    -e APP_ENV=local \
    -e APP_VERSION=1.0.0 \
    github-actions-app:local
```

Validate the container.

```bash
docker ps

docker logs github-actions-app

curl http://localhost:8090/health

curl http://localhost:8090/version
```

Remove the test container.

```bash
docker rm -f github-actions-app
```

## Step 7 — Configure Git Ignore Rules

Create `.gitignore`.

```text
.venv/
__pycache__/
.pytest_cache/
.ruff_cache/
*.pyc
*.log
.env
*.pem
*.key
.aws/
reports/
```

Commit the application.

```bash
git add .

git commit -m "feat: initialize Python cloud application"

git push origin main
```

## Step 8 — Understand GitHub Actions Components

| Component | Description |
| :--- | :--- |
| Workflow | Automated process defined using YAML |
| Event | Activity that triggers a workflow |
| Job | Group of steps executed on a runner |
| Step | Individual command or action |
| Action | Reusable automation component |
| Runner | Machine responsible for workflow execution |
| Artifact | File generated and retained by a workflow |
| Cache | Reusable dependency or build data |
| Environment | Deployment target with protection rules |
| Secret | Encrypted sensitive configuration |
| Variable | Non-sensitive configuration value |
| Context | Runtime workflow information |
| Reusable Workflow | Workflow invoked by another workflow |

GitHub Actions workflow files are stored inside:

```text
.github/workflows/
```

## Step 9 — Create a Reusable CI Workflow

Create:

```text
.github/workflows/reusable-ci.yml
```

```yaml
name: Reusable CI

on:
  workflow_call:

permissions:
  contents: read

jobs:

  test:

    name: Python ${{ matrix.python-version }}

    runs-on: ubuntu-latest

    timeout-minutes: 15

    strategy:

      fail-fast: false

      matrix:

        python-version:
          - "3.11"
          - "3.12"
          - "3.13"

    steps:

      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Configure Python
        uses: actions/setup-python@v5

        with:

          python-version: ${{ matrix.python-version }}

          cache: pip

          cache-dependency-path: |
            requirements.txt
            requirements-dev.txt

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements-dev.txt

      - name: Validate application code
        run: ruff check .

      - name: Execute automated tests
        run: |
          mkdir -p reports

          python -m pytest -v \
            --junitxml=reports/test-results.xml

      - name: Upload test reports

        if: always()

        uses: actions/upload-artifact@v4

        with:

          name: test-results-python-${{ matrix.python-version }}

          path: reports/

          retention-days: 7

          if-no-files-found: warn
```

This workflow implements:

- Reusable workflow execution.
- GitHub-hosted runners.
- Parallel matrix testing.
- Dependency caching.
- Automated linting.
- Unit testing.
- Test report generation.
- Artifact retention.

The action major versions used throughout this lab are example compatible versions. Review current supported releases and pin actions to verified full commit SHAs for production environments.

## Step 10 — Create the Pull Request Validation Workflow

Create:

```text
.github/workflows/pull-request.yml
```

```yaml
name: Pull Request Validation

on:

  pull_request:

    branches:
      - main

  workflow_dispatch:

permissions:

  contents: read

concurrency:

  group: pr-${{ github.workflow }}-${{ github.ref }}

  cancel-in-progress: true

jobs:

  validate:

    uses: ./.github/workflows/reusable-ci.yml
```

This workflow validates pull requests before merging changes into the main branch.

It does not receive AWS deployment permissions.

Commit the workflow files.

```bash
git add .github/

git commit -m "feat: implement reusable CI workflows"

git push origin main
```

Navigate to:

```text
GitHub Repository → Actions
```

Select the Pull Request Validation workflow and execute it manually.

Verify that all three matrix jobs complete successfully.

## Step 11 — Configure Branch Protection

Navigate to:

```text
GitHub Repository
    → Settings
    → Rules
    → Rulesets
```

Alternatively, use the branch protection settings if available.

Configure protection for the `main` branch.

Enable:

- Require pull requests before merging.
- Require status checks to pass.
- Require conversation resolution.
- Block force pushes.
- Block branch deletion.
- Require approvals where multiple collaborators are available.

Select the CI validation checks after they have executed successfully.

For a single-user lab, configure approval requirements carefully to avoid preventing yourself from merging pull requests.

## Step 12 — Test Pull Request Validation

Create a feature branch.

```bash
git checkout -b feature/application-update
```

Modify the application or documentation.

```bash
git add .

git commit -m "feat: update application"

git push -u origin feature/application-update
```

Create a pull request targeting `main`.

Verify:

- GitHub Actions automatically starts.
- Matrix jobs execute in parallel.
- Code validation completes.
- Unit tests pass.
- Test artifacts are available.
- Required status checks pass.

Merge the pull request after successful validation.

Update the local repository.

```bash
git checkout main

git pull origin main
```

## Step 13 — Configure AWS Environment Variables

Execute the following commands using Bash or Git Bash.

```bash
export AWS_REGION=ap-south-1

export AWS_ACCOUNT_ID=$(aws sts get-caller-identity \
    --query Account \
    --output text)

export ECR_REPOSITORY=github-actions-app

export ECS_CLUSTER=github-actions-cluster

export GITHUB_OWNER=YOUR_GITHUB_USERNAME

export GITHUB_REPOSITORY=github-actions-cloud-cicd
```

Verify the configuration.

```bash
echo "$AWS_REGION"

echo "$AWS_ACCOUNT_ID"

echo "$ECR_REPOSITORY"
```

Replace the GitHub username with the actual repository owner.

## Step 14 — Create Amazon ECR Repository

Create the container registry.

```bash
aws ecr create-repository \
    --repository-name "$ECR_REPOSITORY" \
    --image-tag-mutability IMMUTABLE \
    --image-scanning-configuration scanOnPush=true \
    --region "$AWS_REGION"
```

Retrieve the repository URI.

```bash
export ECR_URI=$(aws ecr describe-repositories \
    --repository-names "$ECR_REPOSITORY" \
    --query 'repositories[0].repositoryUri' \
    --output text \
    --region "$AWS_REGION")
```

```bash
echo "$ECR_URI"
```

Expected format:

```text
ACCOUNT_ID.dkr.ecr.ap-south-1.amazonaws.com/github-actions-app
```

Immutable image tags prevent existing version tags from being overwritten.

## Step 15 — Publish the Initial Application Image

The initial image is required to create the ECS services before enabling automated deployment.

Authenticate Docker with Amazon ECR.

```bash
aws ecr get-login-password \
    --region "$AWS_REGION" | \
docker login \
    --username AWS \
    --password-stdin \
    "$AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com"
```

Build the image.

```bash
docker build \
    --platform linux/amd64 \
    -t "$ECR_URI:bootstrap" .
```

Push the image.

```bash
docker push "$ECR_URI:bootstrap"
```

Verify the image.

```bash
aws ecr list-images \
    --repository-name "$ECR_REPOSITORY" \
    --region "$AWS_REGION"
```

## Step 16 — Configure the AWS OIDC Identity Provider

GitHub Actions can authenticate with AWS using temporary credentials through OpenID Connect.

This removes the requirement for storing AWS access keys inside GitHub.

Navigate to:

```text
AWS Console
    → IAM
    → Identity Providers
    → Add Provider
```

Configure:

| Field | Value |
| :--- | :--- |
| Provider Type | OpenID Connect |
| Provider URL | https://token.actions.githubusercontent.com |
| Audience | sts.amazonaws.com |

Create the identity provider.

If the GitHub OIDC provider already exists in the AWS account, reuse it.

### OIDC Authentication Workflow

```mermaid
sequenceDiagram

    participant G as GitHub Actions
    participant O as GitHub OIDC
    participant S as AWS STS
    participant A as AWS Resources

    G->>O: Request OIDC token
    O-->>G: Signed identity token
    G->>S: AssumeRoleWithWebIdentity
    S->>S: Validate IAM trust policy
    S-->>G: Temporary AWS credentials
    G->>A: Authorized AWS API requests
```

## Step 17 — Create the ECR Publishing IAM Role

Create `github-build-trust.json`.

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Principal": {
                "Federated": "arn:aws:iam::ACCOUNT_ID:oidc-provider/token.actions.githubusercontent.com"
            },
            "Action": "sts:AssumeRoleWithWebIdentity",
            "Condition": {
                "StringEquals": {
                    "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
                    "token.actions.githubusercontent.com:sub": "repo:YOUR_USERNAME/github-actions-cloud-cicd:ref:refs/heads/main"
                }
            }
        }
    ]
}
```

Replace:

- ACCOUNT_ID
- YOUR_USERNAME

Create the IAM role.

```bash
aws iam create-role \
    --role-name GitHubActionsBuildRole \
    --assume-role-policy-document file://github-build-trust.json
```

Create `github-ecr-policy.json`.

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": "ecr:GetAuthorizationToken",
            "Resource": "*"
        },
        {
            "Effect": "Allow",
            "Action": [
                "ecr:BatchCheckLayerAvailability",
                "ecr:CompleteLayerUpload",
                "ecr:GetDownloadUrlForLayer",
                "ecr:InitiateLayerUpload",
                "ecr:PutImage",
                "ecr:UploadLayerPart",
                "ecr:BatchGetImage",
                "ecr:DescribeImages"
            ],
            "Resource": "arn:aws:ecr:ap-south-1:ACCOUNT_ID:repository/github-actions-app"
        }
    ]
}
```

Replace `ACCOUNT_ID`.

Attach the inline policy.

```bash
aws iam put-role-policy \
    --role-name GitHubActionsBuildRole \
    --policy-name ECRPublishPolicy \
    --policy-document file://github-ecr-policy.json
```

The build role can publish images only to the designated ECR repository.

## Step 18 — Create the ECS Task Execution Role

Navigate to:

```text
IAM → Roles → Create Role
```

Configure:

| Field | Value |
| :--- | :--- |
| Trusted Entity | AWS Service |
| Service | Elastic Container Service |
| Use Case | Elastic Container Service Task |
| Role Name | ecsTaskExecutionRole |

Attach the AWS-managed policy:

```text
AmazonECSTaskExecutionRolePolicy
```

This role allows ECS to:

- Retrieve container images from ECR.
- Publish container logs to CloudWatch.

The application does not require an ECS task role because it does not directly access AWS APIs.

## Step 19 — Create CloudWatch Log Groups

```bash
aws logs create-log-group \
    --log-group-name /ecs/github-actions-staging \
    --region "$AWS_REGION"
```

```bash
aws logs create-log-group \
    --log-group-name /ecs/github-actions-production \
    --region "$AWS_REGION"
```

Configure log retention.

```bash
aws logs put-retention-policy \
    --log-group-name /ecs/github-actions-staging \
    --retention-in-days 7 \
    --region "$AWS_REGION"
```

```bash
aws logs put-retention-policy \
    --log-group-name /ecs/github-actions-production \
    --retention-in-days 7 \
    --region "$AWS_REGION"
```

## Step 20 — Create the ECS Cluster

```bash
aws ecs create-cluster \
    --cluster-name "$ECS_CLUSTER" \
    --region "$AWS_REGION"
```

Verify the cluster.

```bash
aws ecs describe-clusters \
    --clusters "$ECS_CLUSTER" \
    --region "$AWS_REGION"
```

## Step 21 — Create the Staging Task Definition

Create:

```text
ecs/task-definition-staging.json
```

```json
{
    "family": "github-actions-staging",
    "networkMode": "awsvpc",
    "requiresCompatibilities": [
        "FARGATE"
    ],
    "cpu": "256",
    "memory": "512",
    "executionRoleArn": "arn:aws:iam::ACCOUNT_ID:role/ecsTaskExecutionRole",
    "runtimePlatform": {
        "cpuArchitecture": "X86_64",
        "operatingSystemFamily": "LINUX"
    },
    "containerDefinitions": [
        {
            "name": "application",
            "image": "ACCOUNT_ID.dkr.ecr.ap-south-1.amazonaws.com/github-actions-app:bootstrap",
            "essential": true,
            "portMappings": [
                {
                    "containerPort": 8080,
                    "protocol": "tcp"
                }
            ],
            "environment": [
                {
                    "name": "APP_ENV",
                    "value": "staging"
                },
                {
                    "name": "APP_VERSION",
                    "value": "bootstrap"
                }
            ],
            "healthCheck": {
                "command": [
                    "CMD-SHELL",
                    "python -c \"import urllib.request; urllib.request.urlopen('http://127.0.0.1:8080/health', timeout=3)\""
                ],
                "interval": 30,
                "timeout": 5,
                "retries": 3,
                "startPeriod": 20
            },
            "logConfiguration": {
                "logDriver": "awslogs",
                "options": {
                    "awslogs-group": "/ecs/github-actions-staging",
                    "awslogs-region": "ap-south-1",
                    "awslogs-stream-prefix": "application"
                }
            }
        }
    ]
}
```

Replace `ACCOUNT_ID` with the actual AWS account ID.

Register the task definition.

```bash
aws ecs register-task-definition \
    --cli-input-json file://ecs/task-definition-staging.json \
    --region "$AWS_REGION"
```

## Step 22 — Create the Production Task Definition

Generate the production task definition from the staging configuration.

```bash
sed \
    -e 's/github-actions-staging/github-actions-production/g' \
    -e 's/"staging"/"production"/g' \
    ecs/task-definition-staging.json \
    > ecs/task-definition-production.json
```

Review the generated file.

```bash
cat ecs/task-definition-production.json
```

Register the production task definition.

```bash
aws ecs register-task-definition \
    --cli-input-json file://ecs/task-definition-production.json \
    --region "$AWS_REGION"
```

## Step 23 — Configure the Application Network

For this lab, use an existing VPC or the AWS default VPC with two public subnets in different Availability Zones.

The public subnets must have a route to an Internet Gateway.

Create two security groups.

### Load Balancer Security Group

Name:

```text
github-actions-alb-sg
```

| Direction | Protocol | Port | Source |
| :--- | :--- | :--- | :--- |
| Inbound | TCP | 80 | 0.0.0.0/0 |
| Inbound | TCP | 8081 | 0.0.0.0/0 |
| Outbound | All | All | Allowed destinations |

### ECS Security Group

Name:

```text
github-actions-ecs-sg
```

| Direction | Protocol | Port | Source |
| :--- | :--- | :--- | :--- |
| Inbound | TCP | 8080 | ALB security group |
| Outbound | All | All | Allowed destinations |

Do not allow direct public inbound access to ECS application containers.

The ECS tasks require outbound connectivity to ECR and CloudWatch.

For this low-cost lab, assign public IP addresses to the Fargate tasks while restricting inbound access through security groups.

Actual production workloads should use private subnets and controlled outbound connectivity.

## Step 24 — Create the Application Load Balancer

Navigate to:

```text
EC2 → Load Balancers → Create Load Balancer
```

Select Application Load Balancer.

Configure:

| Field | Value |
| :--- | :--- |
| Name | github-actions-alb |
| Scheme | Internet-facing |
| IP Address Type | IPv4 |
| Availability Zones | Two public subnets |
| Security Group | github-actions-alb-sg |

Create two target groups.

### Staging Target Group

| Field | Value |
| :--- | :--- |
| Name | github-actions-staging-tg |
| Target Type | IP |
| Protocol | HTTP |
| Port | 8080 |
| Health Check Path | /health |

### Production Target Group

| Field | Value |
| :--- | :--- |
| Name | github-actions-production-tg |
| Target Type | IP |
| Protocol | HTTP |
| Port | 8080 |
| Health Check Path | /health |

Configure the load balancer listeners.

| Listener | Destination |
| :--- | :--- |
| HTTP:8081 | Staging target group |
| HTTP:80 | Production target group |

Do not manually register ECS task IP addresses.

ECS automatically registers and deregisters task IP addresses.

> [!NOTE]
> HTTP is used for this temporary lab. Actual production environments should use HTTPS with AWS Certificate Manager and appropriate access controls.

## Step 25 — Create the Staging ECS Service

Navigate to:

```text
Amazon ECS
    → Clusters
    → github-actions-cluster
    → Create Service
```

Configure:

| Field | Value |
| :--- | :--- |
| Launch Type | Fargate |
| Task Definition | github-actions-staging |
| Service Name | enterprise-staging |
| Desired Tasks | 1 |
| VPC | Selected lab VPC |
| Subnets | Two public subnets |
| Security Group | github-actions-ecs-sg |
| Public IP | Enabled |
| Load Balancer | github-actions-alb |
| Target Group | github-actions-staging-tg |
| Container | application |
| Container Port | 8080 |
| Deployment Type | Rolling update |
| Minimum Healthy Percent | 100 |
| Maximum Percent | 200 |
| Health Check Grace Period | 60 seconds |
| Deployment Circuit Breaker | Enabled |
| Rollback on Failure | Enabled |

Create the service.

Wait until the task is running and the target group reports a healthy target.

## Step 26 — Create the Production ECS Service

Repeat the previous procedure with the following values.

| Field | Value |
| :--- | :--- |
| Task Definition | github-actions-production |
| Service Name | enterprise-production |
| Target Group | github-actions-production-tg |
| Desired Tasks | 1 |
| Deployment Circuit Breaker | Enabled |
| Rollback on Failure | Enabled |

Verify both services.

```bash
aws ecs describe-services \
    --cluster "$ECS_CLUSTER" \
    --services enterprise-staging enterprise-production \
    --query 'services[].{Service:serviceName,Running:runningCount,Desired:desiredCount}' \
    --region "$AWS_REGION"
```

Retrieve the load balancer DNS name from the AWS Console.

Validate staging.

```bash
curl http://ALB_DNS_NAME:8081/health
```

Validate production.

```bash
curl http://ALB_DNS_NAME/health
```

Both environments should return:

```json
{
    "status": "healthy"
}
```

## Step 27 — Create GitHub Deployment Environments

Navigate to:

```text
GitHub Repository
    → Settings
    → Environments
```

Create two environments.

```text
staging
production
```

Configure the staging environment.

- Allow deployments from the main branch.
- No manual approval required.

Configure the production environment.

- Allow deployments from the main branch.
- Configure required reviewers where supported.
- Restrict deployment access.
- Prevent self-review where appropriate and supported.

Required reviewer availability depends on repository visibility and GitHub plan.

For a single-user lab without required reviewer support, use a separate manually triggered production workflow as an alternative release gate.

## Step 28 — Create Environment-Specific IAM Roles

Create two deployment roles.

```text
GitHubActionsStagingRole
GitHubActionsProductionRole
```

Create `github-staging-trust.json`.

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Principal": {
                "Federated": "arn:aws:iam::ACCOUNT_ID:oidc-provider/token.actions.githubusercontent.com"
            },
            "Action": "sts:AssumeRoleWithWebIdentity",
            "Condition": {
                "StringEquals": {
                    "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
                    "token.actions.githubusercontent.com:sub": "repo:YOUR_USERNAME/github-actions-cloud-cicd:environment:staging"
                }
            }
        }
    ]
}
```

Replace the account ID and repository owner.

Create the production trust policy.

```bash
sed 's/environment:staging/environment:production/g' \
    github-staging-trust.json \
    > github-production-trust.json
```

Create the roles.

```bash
aws iam create-role \
    --role-name GitHubActionsStagingRole \
    --assume-role-policy-document file://github-staging-trust.json
```

```bash
aws iam create-role \
    --role-name GitHubActionsProductionRole \
    --assume-role-policy-document file://github-production-trust.json
```

The environment-based OIDC trust policy restricts role assumption to the designated GitHub environment.

GitHub environment deployment branch restrictions are required because the environment-based subject does not contain the branch name.

## Step 29 — Configure ECS Deployment Permissions

Create `github-staging-policy.json`.

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "ecs:RegisterTaskDefinition",
                "ecs:DescribeTaskDefinition"
            ],
            "Resource": "*"
        },
        {
            "Effect": "Allow",
            "Action": [
                "ecs:UpdateService",
                "ecs:DescribeServices"
            ],
            "Resource": "arn:aws:ecs:ap-south-1:ACCOUNT_ID:service/github-actions-cluster/enterprise-staging"
        },
        {
            "Effect": "Allow",
            "Action": "iam:PassRole",
            "Resource": "arn:aws:iam::ACCOUNT_ID:role/ecsTaskExecutionRole",
            "Condition": {
                "StringEquals": {
                    "iam:PassedToService": "ecs-tasks.amazonaws.com"
                }
            }
        }
    ]
}
```

Replace `ACCOUNT_ID`.

Generate the production policy.

```bash
sed 's/enterprise-staging/enterprise-production/g' \
    github-staging-policy.json \
    > github-production-policy.json
```

Attach the staging policy.

```bash
aws iam put-role-policy \
    --role-name GitHubActionsStagingRole \
    --policy-name ECSStagingDeployment \
    --policy-document file://github-staging-policy.json
```

Attach the production policy.

```bash
aws iam put-role-policy \
    --role-name GitHubActionsProductionRole \
    --policy-name ECSProductionDeployment \
    --policy-document file://github-production-policy.json
```

The deployment roles have service-specific update permissions.

Task definition registration requires broader resource permissions and should be governed through additional IAM conditions and organizational policies in enterprise environments.

## Step 30 — Configure GitHub Repository Variables

Navigate to:

```text
Settings
    → Secrets and Variables
    → Actions
    → Variables
```

Create the following repository variables.

| Variable | Value |
| :--- | :--- |
| AWS_REGION | ap-south-1 |
| AWS_ACCOUNT_ID | Your AWS account ID |
| ECR_REPOSITORY | github-actions-app |
| ECS_CLUSTER | github-actions-cluster |
| AWS_BUILD_ROLE_ARN | arn:aws:iam::ACCOUNT_ID:role/GitHubActionsBuildRole |

Configure staging environment variables.

| Variable | Value |
| :--- | :--- |
| AWS_DEPLOY_ROLE_ARN | arn:aws:iam::ACCOUNT_ID:role/GitHubActionsStagingRole |
| ECS_SERVICE | enterprise-staging |
| TASK_DEFINITION | ecs/task-definition-staging.json |
| APP_URL | http://ALB_DNS_NAME:8081 |

Configure production environment variables.

| Variable | Value |
| :--- | :--- |
| AWS_DEPLOY_ROLE_ARN | arn:aws:iam::ACCOUNT_ID:role/GitHubActionsProductionRole |
| ECS_SERVICE | enterprise-production |
| TASK_DEFINITION | ecs/task-definition-production.json |
| APP_URL | http://ALB_DNS_NAME |

AWS role ARNs and account IDs are configuration values rather than authentication secrets.

No AWS access key or secret access key is required in GitHub.

## Step 31 — Create the Reusable Deployment Workflow

Create:

```text
.github/workflows/reusable-deploy.yml
```

```yaml
name: Reusable ECS Deployment

on:

  workflow_call:

    inputs:

      environment:

        required: true

        type: string

      image:

        required: true

        type: string

      version:

        required: true

        type: string

permissions:

  contents: read

  id-token: write

jobs:

  deploy:

    runs-on: ubuntu-latest

    timeout-minutes: 30

    environment: ${{ inputs.environment }}

    concurrency:

      group: ecs-${{ inputs.environment }}

      cancel-in-progress: false

    env:

      AWS_REGION: ${{ vars.AWS_REGION }}

      ECS_CLUSTER: ${{ vars.ECS_CLUSTER }}

      ECS_SERVICE: ${{ vars.ECS_SERVICE }}

      TASK_DEFINITION: ${{ vars.TASK_DEFINITION }}

      APP_URL: ${{ vars.APP_URL }}

      IMAGE_URI: ${{ inputs.image }}

      APP_VERSION: ${{ inputs.version }}

    steps:

      - name: Checkout repository

        uses: actions/checkout@v4

      - name: Configure AWS credentials

        uses: aws-actions/configure-aws-credentials@v4

        with:

          role-to-assume: ${{ vars.AWS_DEPLOY_ROLE_ARN }}

          aws-region: ${{ vars.AWS_REGION }}

          role-session-name: GitHubActionsDeployment

      - name: Verify AWS identity

        run: aws sts get-caller-identity

      - name: Capture previous task definition

        id: previous

        run: |

          PREVIOUS_TASK=$(aws ecs describe-services \
            --cluster "$ECS_CLUSTER" \
            --services "$ECS_SERVICE" \
            --query 'services[0].taskDefinition' \
            --output text)

          test -n "$PREVIOUS_TASK"

          test "$PREVIOUS_TASK" != "None"

          echo "task-definition=$PREVIOUS_TASK" \
            >> "$GITHUB_OUTPUT"

      - name: Render task definition

        run: |

          jq \
            --arg image "$IMAGE_URI" \
            --arg version "$APP_VERSION" \
            '
            (.containerDefinitions[] |
              select(.name == "application") |
              .image) = $image
            |
            (.containerDefinitions[] |
              select(.name == "application") |
              .environment[] |
              select(.name == "APP_VERSION") |
              .value) = $version
            ' "$TASK_DEFINITION" \
            > rendered-task-definition.json

      - name: Deploy application to ECS

        id: deploy

        uses: aws-actions/amazon-ecs-deploy-task-definition@v2

        with:

          task-definition: rendered-task-definition.json

          service: ${{ env.ECS_SERVICE }}

          cluster: ${{ env.ECS_CLUSTER }}

          wait-for-service-stability: true

      - name: Validate application

        run: |

          bash scripts/health-check.sh \
            "$APP_URL" \
            "$APP_VERSION"

      - name: Rollback failed deployment

        if: ${{ failure() && steps.previous.outcome == 'success' && steps.deploy.outcome != 'skipped' }}

        env:

          PREVIOUS_TASK: ${{ steps.previous.outputs.task-definition }}

        run: |

          echo "Restoring previous task definition"

          aws ecs update-service \
            --cluster "$ECS_CLUSTER" \
            --service "$ECS_SERVICE" \
            --task-definition "$PREVIOUS_TASK"

          aws ecs wait services-stable \
            --cluster "$ECS_CLUSTER" \
            --services "$ECS_SERVICE"

          CURRENT_TASK=$(aws ecs describe-services \
            --cluster "$ECS_CLUSTER" \
            --services "$ECS_SERVICE" \
            --query 'services[0].taskDefinition' \
            --output text)

          test "$CURRENT_TASK" = "$PREVIOUS_TASK"

          curl -fsS \
            --max-time 10 \
            "$APP_URL/health"

      - name: Deployment summary

        if: always()

        run: |

          {
            echo "## ECS Deployment"
            echo ""
            echo "- Service: $ECS_SERVICE"
            echo "- Image: $IMAGE_URI"
            echo "- Version: $APP_VERSION"
            echo "- Result: ${{ job.status }}"
          } >> "$GITHUB_STEP_SUMMARY"
```

This reusable workflow handles:

- Environment-specific AWS authentication.
- Previous deployment identification.
- Task definition rendering.
- ECS rolling deployment.
- Application health verification.
- Deployment rollback.
- Workflow execution summaries.

## Step 32 — Create the Application Health Check Script

Create:

```text
scripts/health-check.sh
```

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

APP_URL="${1:?Application URL is required}"

EXPECTED_VERSION="${2:?Application version is required}"

APP_URL="${APP_URL%/}"

for attempt in $(seq 1 30); do

    echo "Health check attempt: $attempt"

    if HEALTH=$(curl -fsS \
        --max-time 10 \
        "$APP_URL/health") && \
       VERSION=$(curl -fsS \
        --max-time 10 \
        "$APP_URL/version"); then

        if echo "$HEALTH" | \
            jq -e '.status == "healthy"' \
            > /dev/null && \
           echo "$VERSION" | \
            jq -e \
            --arg version "$EXPECTED_VERSION" \
            '.version == $version' \
            > /dev/null; then

            echo "Application validation successful"

            exit 0

        fi

    fi

    sleep 10

done

echo "Application validation failed"

exit 1
```

Make the script executable.

```bash
chmod +x scripts/health-check.sh
```

This script validates both application health and the deployed application version.

## Step 33 — Create the Main Delivery Workflow

Create:

```text
.github/workflows/delivery.yml
```

```yaml
name: Cloud CI-CD Delivery

on:

  push:

    branches:
      - main

  workflow_dispatch:

permissions:

  contents: read

concurrency:

  group: cloud-delivery

  cancel-in-progress: false

jobs:

  ci:

    uses: ./.github/workflows/reusable-ci.yml

  build:

    name: Build and Publish Image

    needs: ci

    if: github.ref == 'refs/heads/main'

    runs-on: ubuntu-latest

    timeout-minutes: 20

    permissions:

      contents: read

      id-token: write

    outputs:

      image: ${{ steps.publish.outputs.image }}

      version: ${{ steps.publish.outputs.version }}

    env:

      AWS_REGION: ${{ vars.AWS_REGION }}

      ECR_REPOSITORY: ${{ vars.ECR_REPOSITORY }}

    steps:

      - name: Checkout repository

        uses: actions/checkout@v4

      - name: Configure AWS credentials

        uses: aws-actions/configure-aws-credentials@v4

        with:

          role-to-assume: ${{ vars.AWS_BUILD_ROLE_ARN }}

          aws-region: ${{ vars.AWS_REGION }}

      - name: Verify AWS identity

        run: aws sts get-caller-identity

      - name: Authenticate with Amazon ECR

        id: ecr

        uses: aws-actions/amazon-ecr-login@v2

      - name: Build and publish Docker image

        id: publish

        env:

          REGISTRY: ${{ steps.ecr.outputs.registry }}

        run: |

          VERSION="${GITHUB_SHA::12}-${GITHUB_RUN_ID}-${GITHUB_RUN_ATTEMPT}"

          IMAGE="$REGISTRY/$ECR_REPOSITORY:$VERSION"

          docker build \
            --platform linux/amd64 \
            --tag "$IMAGE" .

          docker push "$IMAGE"

          DIGEST=$(aws ecr describe-images \
            --repository-name "$ECR_REPOSITORY" \
            --image-ids imageTag="$VERSION" \
            --query 'imageDetails[0].imageDigest' \
            --output text)

          test -n "$DIGEST"

          test "$DIGEST" != "None"

          IMMUTABLE_IMAGE="$REGISTRY/$ECR_REPOSITORY@$DIGEST"

          echo "image=$IMMUTABLE_IMAGE" \
            >> "$GITHUB_OUTPUT"

          echo "version=$VERSION" \
            >> "$GITHUB_OUTPUT"

      - name: Build summary

        run: |

          {
            echo "## Container Build"
            echo ""
            echo "Image published successfully."
            echo ""
            echo "Commit: $GITHUB_SHA"
          } >> "$GITHUB_STEP_SUMMARY"

  staging:

    name: Deploy to Staging

    needs: build

    permissions:

      contents: read

      id-token: write

    uses: ./.github/workflows/reusable-deploy.yml

    with:

      environment: staging

      image: ${{ needs.build.outputs.image }}

      version: ${{ needs.build.outputs.version }}

  production:

    name: Deploy to Production

    needs:
      - build
      - staging

    permissions:

      contents: read

      id-token: write

    uses: ./.github/workflows/reusable-deploy.yml

    with:

      environment: production

      image: ${{ needs.build.outputs.image }}

      version: ${{ needs.build.outputs.version }}
```

The same immutable container image digest is promoted from staging to production.

The production image is not rebuilt after staging validation.

> [!IMPORTANT]
> Configure production environment protection before enabling this workflow. Without a supported approval rule, the production job will proceed automatically after staging succeeds.

## Step 34 — Commit the Complete Delivery Pipeline

Create a feature branch.

```bash
git checkout -b feature/cloud-delivery
```

Add the workflow and configuration files.

```bash
git add .

git commit -m "feat: implement AWS cloud delivery pipeline"

git push -u origin feature/cloud-delivery
```

Create a pull request.

Review the CI validation results.

Merge the pull request into `main`.

The delivery workflow should start automatically.

## Step 35 — Validate the Complete Pipeline

Navigate to:

```text
GitHub Repository → Actions → Cloud CI-CD Delivery
```

Verify the workflow stages.

| Stage | Expected Result |
| :--- | :--- |
| CI Validation | All matrix tests passed |
| AWS Authentication | Temporary AWS credentials obtained |
| Docker Build | Container image created |
| ECR Publication | Versioned image published |
| Staging Deployment | ECS service updated |
| Staging Validation | Health and version checks passed |
| Production Approval | Authorized reviewer approves deployment |
| Production Deployment | ECS production service updated |
| Production Validation | Health and version checks passed |

Review:

- Workflow logs.
- Matrix job results.
- Uploaded artifacts.
- Deployment history.
- Workflow summaries.
- ECR image tags.
- ECS task definition revisions.
- ECS service events.
- CloudWatch application logs.

## Step 36 — Validate the Application Environments

Validate staging.

```bash
curl http://ALB_DNS_NAME:8081
```

```bash
curl http://ALB_DNS_NAME:8081/version
```

Validate production.

```bash
curl http://ALB_DNS_NAME
```

```bash
curl http://ALB_DNS_NAME/version
```

Expected production response format:

```json
{
    "application": "Cloud CI/CD with GitHub Actions",
    "environment": "production",
    "version": "COMMIT-RUN-ID-ATTEMPT"
}
```

Verify that staging and production use the same application version after successful production deployment.

## Step 37 — Configure a Scheduled Health Check Workflow

Create:

```text
.github/workflows/scheduled-health-check.yml
```

```yaml
name: Scheduled Application Health Check

on:

  schedule:

    - cron: "17 */6 * * *"

  workflow_dispatch:

permissions:

  contents: read

jobs:

  health-check:

    runs-on: ubuntu-latest

    timeout-minutes: 5

    env:

      STAGING_URL: ${{ vars.STAGING_HEALTH_URL }}

      PRODUCTION_URL: ${{ vars.PRODUCTION_HEALTH_URL }}

    steps:

      - name: Validate staging

        run: |

          curl -fsS \
            --retry 3 \
            --max-time 10 \
            "$STAGING_URL/health"

      - name: Validate production

        run: |

          curl -fsS \
            --retry 3 \
            --max-time 10 \
            "$PRODUCTION_URL/health"

      - name: Health check summary

        if: always()

        run: |

          echo "Health check result: ${{ job.status }}" \
            >> "$GITHUB_STEP_SUMMARY"
```

Create the repository variables.

| Variable | Value |
| :--- | :--- |
| STAGING_HEALTH_URL | http://ALB_DNS_NAME:8081 |
| PRODUCTION_HEALTH_URL | http://ALB_DNS_NAME |

The workflow runs approximately every six hours.

GitHub scheduled workflows use UTC and may experience execution delays.

This workflow is a periodic smoke test rather than a replacement for a production monitoring platform.

## Step 38 — Configure GitHub Actions Notifications

Navigate to:

```text
GitHub Account Settings → Notifications
```

Enable appropriate GitHub Actions notifications.

Configure email or web notifications for workflow failures.

Review repository deployment history through the GitHub environment interface.

For enterprise environments, integrate workflow notifications with approved communication platforms such as Slack or Microsoft Teams.

## Step 39 — Configure ECR Lifecycle Management

Create `ecr-lifecycle-policy.json`.

```json
{
    "rules": [
        {
            "rulePriority": 1,
            "description": "Remove untagged images older than seven days",
            "selection": {
                "tagStatus": "untagged",
                "countType": "sinceImagePushed",
                "countUnit": "days",
                "countNumber": 7
            },
            "action": {
                "type": "expire"
            }
        }
    ]
}
```

Apply the lifecycle policy.

```bash
aws ecr put-lifecycle-policy \
    --repository-name "$ECR_REPOSITORY" \
    --lifecycle-policy-text file://ecr-lifecycle-policy.json \
    --region "$AWS_REGION"
```

Retain tagged images required for active deployments and rollback.

Do not delete images solely based on age without checking deployment dependencies.

## Step 40 — Configure Manual Application Rollback

Identify the previous successful task definition revision.

```bash
aws ecs list-task-definitions \
    --family-prefix github-actions-production \
    --sort DESC \
    --region "$AWS_REGION"
```

Restore a known-good task definition.

```bash
aws ecs update-service \
    --cluster "$ECS_CLUSTER" \
    --service enterprise-production \
    --task-definition github-actions-production:PREVIOUS_REVISION \
    --region "$AWS_REGION"
```

Wait for the service to stabilize.

```bash
aws ecs wait services-stable \
    --cluster "$ECS_CLUSTER" \
    --services enterprise-production \
    --region "$AWS_REGION"
```

Validate the restored application.

```bash
curl http://ALB_DNS_NAME/health

curl http://ALB_DNS_NAME/version
```

In enterprise environments, manual rollback should be performed through an authorized release management workflow rather than unrestricted administrator access.

---

## 8. Failure Simulation and Troubleshooting

## Scenario 1 — Unit Test Failure

Create a feature branch.

```bash
git checkout -b test/unit-test-failure
```

Modify an expected value in `tests/test_app.py`.

Commit and push the changes.

Create a pull request.

Expected result:

- Automated unit tests fail.
- Required status checks fail.
- Pull request merging is prevented.
- No application deployment occurs.

Restore the correct test configuration.

## Scenario 2 — Code Validation Failure

Introduce an unused import inside `app.py`.

Push the change to a test branch.

Expected result:

- Ruff validation fails.
- CI workflow reports failure.
- Application delivery is prevented.

Remove the unused import.

## Scenario 3 — AWS OIDC Authentication Failure

Use a temporary test role with an incorrect repository subject condition.

Expected result:

```text
Not authorized to perform sts:AssumeRoleWithWebIdentity
```

Validate:

- OIDC provider URL.
- Audience configuration.
- Repository owner and name.
- Branch or environment subject.
- Workflow id-token permission.
- IAM role ARN.

Restore the correct configuration.

## Scenario 4 — ECR Publication Failure

Use a test IAM role without the required ECR publishing permissions.

Expected result:

- AWS authentication succeeds.
- Docker image publication fails.
- Staging deployment does not execute.
- Production deployment does not execute.

Restore the required permissions.

## Scenario 5 — ECS Deployment Failure

Perform this test in the staging environment only.

Create a separate test image with an invalid application startup command or failing container health check.

Deploy the image using the staging task definition.

Expected result:

- New ECS tasks fail to become healthy.
- ECS deployment circuit breaker detects the failure.
- ECS restores the previous successful deployment when available.
- Production deployment is prevented.

Review ECS service events.

## Scenario 6 — Application Version Validation Failure

Deploy a test image to staging with an incorrect expected version.

Expected result:

- ECS deployment may stabilize successfully.
- Application version validation fails.
- The reusable deployment workflow restores the previous task definition.
- The workflow reports failure.
- Production deployment does not execute.

## Scenario 7 — Production Approval Rejection

Trigger the delivery workflow.

Reject the production deployment when the approval request appears.

Expected result:

- Staging deployment remains available.
- Production continues running its previous version.
- Production deployment is not executed.

## Scenario 8 — Concurrent Workflow Execution

Trigger multiple delivery workflows using separate commits.

Expected result:

- Active deployment is not automatically cancelled.
- Workflow concurrency prevents simultaneous delivery executions.
- GitHub may replace an older pending run with a newer pending run.

Concurrency is not a guaranteed FIFO deployment queue.

---

## 9. Troubleshooting Reference

| Issue | Possible Cause | Resolution |
| :--- | :--- | :--- |
| Workflow not triggering | Incorrect event configuration | Review workflow triggers and branch filters |
| Workflow YAML error | Invalid indentation or syntax | Validate the workflow configuration |
| Matrix job failure | Python compatibility issue | Review dependency and test compatibility |
| Dependency installation failure | Invalid package version | Review requirements files |
| OIDC authentication failure | Incorrect trust policy | Verify repository subject and audience |
| ECR push denied | Missing IAM permissions | Review ECR publishing role |
| Image tag already exists | Immutable tag conflict | Generate a unique image tag |
| ECS task cannot start | Invalid image or configuration | Review stopped task details |
| Image pull failure | ECR permissions or connectivity | Verify task execution role and networking |
| ECS task unhealthy | Application startup failure | Review CloudWatch logs |
| ALB target unhealthy | Incorrect port or health path | Verify target group and security groups |
| Production job waiting | Environment approval required | Review pending deployment |
| Version mismatch | Incorrect application environment variable | Review rendered task definition |
| Rollback failure | Previous task definition or image unavailable | Restore a known-good deployment |
| Scheduled workflow delayed | GitHub scheduling limitations | Review workflow history |
| Unexpected AWS charges | Resources left running | Delete unused lab infrastructure |

Useful AWS troubleshooting commands:

```bash
aws sts get-caller-identity
```

```bash
aws ecs describe-services \
    --cluster "$ECS_CLUSTER" \
    --services enterprise-staging enterprise-production
```

```bash
aws ecs list-tasks \
    --cluster "$ECS_CLUSTER" \
    --desired-status STOPPED
```

```bash
aws ecs describe-tasks \
    --cluster "$ECS_CLUSTER" \
    --tasks TASK_ARN
```

```bash
aws logs tail \
    /ecs/github-actions-staging \
    --since 30m
```

```bash
aws logs tail \
    /ecs/github-actions-production \
    --since 30m
```

```bash
aws ecr describe-images \
    --repository-name "$ECR_REPOSITORY"
```

---

## 10. Final Project Structure

```text
Cloud CI-CD with GitHub Actions/
│
├── README.md
├── app.py
├── Dockerfile
├── requirements.txt
├── requirements-dev.txt
├── .gitignore
├── .dockerignore
│
├── .github/
│   └── workflows/
│       ├── reusable-ci.yml
│       ├── pull-request.yml
│       ├── delivery.yml
│       ├── reusable-deploy.yml
│       └── scheduled-health-check.yml
│
├── tests/
│   └── test_app.py
│
├── scripts/
│   └── health-check.sh
│
├── ecs/
│   ├── task-definition-staging.json
│   └── task-definition-production.json
│
├── iam/
│   ├── github-build-trust.json
│   ├── github-ecr-policy.json
│   ├── github-staging-trust.json
│   ├── github-production-trust.json
│   ├── github-staging-policy.json
│   └── github-production-policy.json
│
├── configurations/
│   └── ecr-lifecycle-policy.json
│
├── architecture/
│   └── architecture.png
│
├── documentation/
│   ├── oidc-authentication.md
│   ├── aws-infrastructure.md
│   ├── deployment-workflow.md
│   └── troubleshooting.md
│
└── screenshots/
    ├── github-actions-dashboard.png
    ├── matrix-build.png
    ├── pull-request-validation.png
    ├── oidc-provider.png
    ├── iam-roles.png
    ├── ecr-repository.png
    ├── ecs-cluster.png
    ├── staging-deployment.png
    ├── production-approval.png
    ├── production-deployment.png
    └── rollback-validation.png
```

Organize the IAM policies and ECR lifecycle configuration into their respective directories after completing the initial AWS setup.

Architecture images, additional documentation and screenshots should be added after implementation and validation.

## 11. Security Best Practices

- Use OIDC instead of long-lived AWS access keys.
- Restrict IAM trust policies to authorized repositories.
- Configure environment-specific deployment roles.
- Implement least-privilege IAM permissions.
- Restrict workflow token permissions.
- Protect the main branch.
- Require successful CI validation before merging.
- Require production deployment approvals.
- Restrict production environment deployment branches.
- Use immutable container image tags.
- Deploy container images using image digests.
- Run application containers as non-root users.
- Avoid exposing ECS tasks directly to the internet.
- Configure HTTPS for production applications.
- Pin third-party GitHub Actions to verified commit SHAs.
- Avoid executing untrusted code with deployment permissions.
- Never expose sensitive values in workflow logs.
- Configure artifact and log retention.
- Protect reusable workflow files from unauthorized changes.
- Regularly update dependencies and GitHub Actions versions.

## 12. Production Considerations

| Area | Recommended Improvement |
| :--- | :--- |
| AWS Accounts | Separate staging and production accounts |
| Network Architecture | Private subnets with controlled outbound access |
| Authentication | Environment-specific OIDC roles |
| Container Registry | Private ECR with lifecycle governance |
| Deployment | ECS rolling or progressive delivery |
| Application Availability | Multiple tasks across Availability Zones |
| Load Balancer | HTTPS with AWS Certificate Manager |
| Infrastructure Management | Terraform or AWS CloudFormation |
| Workflow Security | SHA-pinned actions and restricted permissions |
| Secrets Management | AWS Secrets Manager or Parameter Store |
| Observability | Centralized metrics, logs and tracing |
| Security Validation | Automated SAST, SCA and container scanning |
| Cost Management | Budgets, resource tagging and rightsizing |
| Release Management | Protected environments and approval workflows |
| Disaster Recovery | Tested backup and recovery procedures |

Advanced infrastructure automation, Kubernetes, DevSecOps, GitOps, observability and progressive delivery are covered in their respective dedicated projects.

## 13. Final Validation Checklist

- [ ] GitHub repository created.
- [ ] Python application implemented.
- [ ] Automated unit tests created.
- [ ] Code validation configured.
- [ ] Docker image created.
- [ ] Reusable CI workflow implemented.
- [ ] Matrix testing configured.
- [ ] Dependency caching configured.
- [ ] Test artifacts uploaded.
- [ ] Pull request validation implemented.
- [ ] Branch protection configured.
- [ ] Amazon ECR repository created.
- [ ] AWS OIDC provider configured.
- [ ] ECR publishing IAM role configured.
- [ ] ECS deployment IAM roles configured.
- [ ] ECS task execution role configured.
- [ ] CloudWatch log groups created.
- [ ] ECS cluster created.
- [ ] Staging task definition registered.
- [ ] Production task definition registered.
- [ ] Application Load Balancer configured.
- [ ] Staging ECS service deployed.
- [ ] Production ECS service deployed.
- [ ] GitHub environments configured.
- [ ] Repository variables configured.
- [ ] Reusable deployment workflow implemented.
- [ ] Delivery workflow implemented.
- [ ] Immutable image promotion validated.
- [ ] Staging health checks passed.
- [ ] Production approval configured.
- [ ] Production health checks passed.
- [ ] Automated rollback validated.
- [ ] Scheduled health check implemented.
- [ ] ECR lifecycle policy configured.
- [ ] Project documentation completed.
- [ ] Lab resources cleaned up.

## 14. Project Deliverables

- Python Flask application.
- Automated unit testing configuration.
- Dockerfile and container image.
- Reusable GitHub Actions CI workflow.
- Pull request validation workflow.
- Parallel matrix testing configuration.
- Dependency caching configuration.
- Automated test reports.
- AWS OIDC authentication configuration.
- Environment-specific IAM roles.
- Amazon ECR container registry.
- Amazon ECS Fargate infrastructure.
- Staging and production services.
- Reusable cloud deployment workflow.
- Immutable image promotion mechanism.
- Production deployment approval workflow.
- Automated rollback mechanism.
- Scheduled application health checks.
- Architecture and implementation documentation.
- Troubleshooting and validation evidence.

## 15. Resource Cleanup

Disable the delivery and scheduled health check workflows before deleting AWS resources.

Scale down the ECS services.

```bash
aws ecs update-service \
    --cluster "$ECS_CLUSTER" \
    --service enterprise-staging \
    --desired-count 0
```

```bash
aws ecs update-service \
    --cluster "$ECS_CLUSTER" \
    --service enterprise-production \
    --desired-count 0
```

Delete the ECS services.

```bash
aws ecs delete-service \
    --cluster "$ECS_CLUSTER" \
    --service enterprise-staging
```

```bash
aws ecs delete-service \
    --cluster "$ECS_CLUSTER" \
    --service enterprise-production
```

Wait until both services are inactive and all tasks have stopped.

Delete the ECS cluster.

```bash
aws ecs delete-cluster \
    --cluster "$ECS_CLUSTER"
```

Delete the following resources using the AWS Console:

1. Application Load Balancer.
2. Staging and production target groups.
3. Lab-specific security groups.
4. Unused ECS task definition revisions.
5. Amazon ECR repository.
6. CloudWatch log groups.
7. GitHub Actions IAM roles and inline policies.
8. Lab-specific networking resources, if created.

Delete the ECR repository only if its images are no longer required.

```bash
aws ecr delete-repository \
    --repository-name "$ECR_REPOSITORY" \
    --force
```

Delete the CloudWatch log groups if no longer required.

```bash
aws logs delete-log-group \
    --log-group-name /ecs/github-actions-staging
```

```bash
aws logs delete-log-group \
    --log-group-name /ecs/github-actions-production
```

Do not delete shared IAM roles, the default VPC or the GitHub OIDC provider if other projects depend on them.

Review AWS Billing and Cost Explorer to confirm that no unintended billable resources remain.

## 16. Learning Outcomes

After completing this project, you will have practical experience in:

- GitHub Actions architecture.
- GitHub-hosted runner execution.
- Event-driven workflow automation.
- Reusable workflow development.
- Matrix build strategies.
- Dependency caching.
- Artifact management.
- Pull request validation.
- GitHub environment management.
- AWS OIDC authentication.
- Temporary cloud credentials.
- Least-privilege IAM configuration.
- Amazon ECR image management.
- Amazon ECS Fargate deployments.
- Immutable artifact promotion.
- Environment-based deployment approvals.
- Automated application validation.
- Deployment rollback.
- Workflow concurrency management.
- Scheduled workflow automation.
- Cloud CI/CD troubleshooting.

## 17. Official References

- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [GitHub Actions Workflow Syntax](https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions)
- [GitHub Reusable Workflows](https://docs.github.com/en/actions/sharing-automations/reusing-workflows)
- [GitHub Deployment Environments](https://docs.github.com/en/actions/deployment/targeting-different-environments/managing-environments-for-deployment)
- [GitHub OIDC with AWS](https://docs.github.com/en/actions/security-for-github-actions/security-hardening-your-deployments/configuring-openid-connect-in-amazon-web-services)
- [AWS IAM Documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/)
- [Amazon ECR Documentation](https://docs.aws.amazon.com/AmazonECR/latest/userguide/)
- [Amazon ECS Documentation](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/)
- [AWS Fargate Documentation](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/AWS_Fargate.html)
- [Amazon ECS Deployment Action](https://github.com/aws-actions/amazon-ecs-deploy-task-definition)
- [AWS Credentials Action](https://github.com/aws-actions/configure-aws-credentials)
- [Docker Documentation](https://docs.docker.com/)
- [Pytest Documentation](https://docs.pytest.org/)

---

<div align="center">

**Cloud CI/CD with GitHub Actions**

Part of the DevOps Advanced Projects Repository

[Back to Main Repository](../README.md)

</div>
