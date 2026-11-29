# Enterprise CI/CD with Azure DevOps

<div align="center">

![Azure DevOps](https://img.shields.io/badge/Azure_DevOps-CI%2FCD-0078D7?style=flat-square&logo=azuredevops&logoColor=white)
![Azure Pipelines](https://img.shields.io/badge/Azure_Pipelines-Automation-2560E0?style=flat-square&logo=azurepipelines&logoColor=white)
![Azure](https://img.shields.io/badge/Microsoft_Azure-Cloud-0078D4?style=flat-square)
![Docker](https://img.shields.io/badge/Docker-Containers-2496ED?style=flat-square&logo=docker&logoColor=white)
![Python](https://img.shields.io/badge/Python-Application-3776AB?style=flat-square&logo=python&logoColor=white)
![Level](https://img.shields.io/badge/Level-Advanced-0F172A?style=flat-square)

**Enterprise software delivery using Azure DevOps and Microsoft Azure.**

</div>

---

## 1. Project Overview

This project demonstrates the implementation of an enterprise Continuous Integration and Continuous Delivery pipeline using Azure DevOps and Microsoft Azure.

The pipeline automates source code validation, application testing, code coverage reporting, artifact management, Docker image creation, container registry integration, staging deployment, production approval, deployment slot swapping and application rollback.

Azure DevOps authenticates with Microsoft Azure using a service connection configured with workload identity federation, eliminating the requirement to maintain long-lived client secrets.

The application is deployed to Azure App Service using Azure Container Registry and managed identity authentication.

## 2. Project Objectives

- Configure an Azure DevOps organization and project.
- Implement source code management using Azure Repos.
- Configure repository permissions and branch policies.
- Configure Microsoft-hosted and self-hosted agents.
- Implement multi-stage YAML pipelines.
- Automate application testing and code validation.
- Generate code coverage reports.
- Implement pipeline artifact management.
- Configure pipeline variables and variable groups.
- Implement reusable YAML pipeline templates.
- Configure Azure Resource Manager service connections.
- Implement workload identity federation.
- Configure Azure Container Registry.
- Build and publish versioned Docker images.
- Configure Azure App Service for containers.
- Implement managed identity authentication.
- Configure staging deployment slots.
- Implement Azure DevOps Environments.
- Configure production approvals and checks.
- Implement deployment slot swapping.
- Configure application health validation.
- Implement production rollback.
- Configure pipeline retention and notifications.
- Troubleshoot Azure DevOps pipeline failures.

## 3. Architecture

```mermaid
flowchart TD

    A[Developer] --> B[Azure Repos]

    B --> C{Repository Event}

    C -->|Pull Request| D[Build Validation Pipeline]
    C -->|Merge to Main| E[Multi-Stage Delivery Pipeline]

    D --> F[Code Validation]
    F --> G[Unit Testing]
    G --> H[Code Coverage]

    E --> I[Azure Pipelines Agent]

    I --> J[Application Testing]
    J --> K[Pipeline Artifacts]
    K --> L[Docker Image Build]

    I --> M[Workload Identity Federation]
    M --> N[Microsoft Entra ID]
    N --> O[Azure Resource Manager]

    L --> P[Azure Container Registry]

    P --> Q[App Service Staging Slot]

    O --> Q

    Q --> R[Staging Health Validation]

    R --> S{Production Approval}

    S -->|Approved| T[Deployment Slot Swap]
    S -->|Rejected| U[Deployment Cancelled]

    T --> V[Production App Service]

    V --> W{Production Validation}

    W -->|Success| X[Release Completed]
    W -->|Failure| Y[Swap Back and Rollback]
```

## 4. Technology Stack

| Technology | Purpose |
| :--- | :--- |
| Azure DevOps | Software delivery platform |
| Azure Repos | Git source code management |
| Azure Pipelines | CI/CD automation |
| Azure Artifacts | Package feed management |
| Pipeline Artifacts | Build output management |
| Microsoft-hosted Agents | Managed pipeline execution |
| Self-hosted Agents | Dedicated pipeline execution |
| Microsoft Entra ID | Identity and authentication |
| Workload Identity Federation | Secretless Azure authentication |
| Azure Container Registry | Container image management |
| Azure App Service | Application hosting |
| Deployment Slots | Staging and production deployment |
| Managed Identity | Azure resource authentication |
| Python | Application development |
| Flask | Web application framework |
| Pytest | Automated application testing |
| Coverage.py | Code coverage analysis |
| Ruff | Python code validation |
| Docker | Application containerization |
| Azure CLI | Azure resource management |
| YAML | Pipeline configuration |
| Bash | Deployment automation |

## 5. Lab Environment

| Component | Configuration |
| :--- | :--- |
| Azure DevOps Project | Enterprise-DevOps |
| Azure Repository | azure-devops-enterprise-cicd |
| Azure Region | Central India |
| Resource Group | rg-azure-devops-lab |
| Container Registry SKU | Basic |
| App Service Operating System | Linux |
| App Service Plan | Standard S1 |
| Deployment Slot | staging |
| Container Port | 8080 |
| Hosted Agent | ubuntu-latest |
| Python Version | 3.12 |
| Production Environment | production |
| Staging Environment | staging |

> [!WARNING]
> Azure App Service Standard S1 and Azure Container Registry are billable resources. Deployment slots require an eligible App Service tier. Delete the resources after completing the lab to avoid unnecessary charges.

## 6. Prerequisites

- Active Microsoft Azure subscription.
- Azure DevOps organization.
- Git installed locally.
- Azure CLI installed.
- Python installed.
- Docker installed.
- Permission to create Azure resources.
- Permission to configure Azure RBAC role assignments.
- Permission to create Azure DevOps service connections.
- Basic understanding of Azure App Service and Azure Container Registry.

Verify the local tools.

```bash
git --version

az version

python --version

docker --version
```

Authenticate with Azure.

```bash
az login
```

Verify the active subscription.

```bash
az account show --output table
```

Select the required subscription if multiple subscriptions are available.

```bash
az account set --subscription "SUBSCRIPTION_ID"
```

---

## 7. Implementation

## Step 1 — Create an Azure DevOps Organization

Navigate to:

```text
https://dev.azure.com
```

Sign in using your Microsoft account.

Create a new organization.

Configure:

| Field | Value |
| :--- | :--- |
| Organization Name | YOUR_ORGANIZATION |
| Hosting Geography | Preferred available geography |

The Azure DevOps organization provides centralized management for:

- Azure Boards.
- Azure Repos.
- Azure Pipelines.
- Azure Artifacts.
- Azure Test Plans.

## Step 2 — Create an Azure DevOps Project

Navigate to:

```text
Azure DevOps Organization → New Project
```

Configure:

| Field | Value |
| :--- | :--- |
| Project Name | Enterprise-DevOps |
| Visibility | Private |
| Version Control | Git |
| Work Item Process | Agile |

Create the project.

## Step 3 — Create an Azure Repos Repository

Navigate to:

```text
Enterprise-DevOps
    → Repos
    → Files
    → New Repository
```

Configure:

| Field | Value |
| :--- | :--- |
| Repository Type | Git |
| Repository Name | azure-devops-enterprise-cicd |
| Add README | Enabled |

Clone the repository.

```bash
git clone https://dev.azure.com/YOUR_ORGANIZATION/Enterprise-DevOps/_git/azure-devops-enterprise-cicd
```

```bash
cd azure-devops-enterprise-cicd
```

Use Git Credential Manager or another supported Microsoft Entra authentication method when prompted.

Create the project directories.

```bash
mkdir -p tests

mkdir -p scripts

mkdir -p pipelines/templates

mkdir -p documentation
```

## Step 4 — Configure Repository Permissions

Navigate to:

```text
Project Settings
    → Repositories
    → azure-devops-enterprise-cicd
    → Security
```

Configure appropriate permissions for the following roles.

| Role | Responsibility |
| :--- | :--- |
| Project Administrator | Project and pipeline administration |
| Developer | Source code development |
| Build Administrator | Pipeline management |
| Release Manager | Production deployment approval |
| Reader | Read-only access |

Restrict the following permissions to authorized administrators:

- Force push.
- Repository deletion.
- Permission management.
- Bypass branch policies.
- Pipeline administration.

## Step 5 — Create the Application

Create `app.py`.

```python
import os

from flask import Flask, jsonify

app = Flask(__name__)


@app.get("/")
def home():
    return jsonify(
        {
            "application": "Enterprise Azure DevOps Pipeline",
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

Application endpoints:

| Endpoint | Purpose |
| :--- | :--- |
| / | Application information |
| /health | Application health status |
| /version | Application release version |

## Step 6 — Configure Application Dependencies

Create `requirements.txt`.

```text
Flask==3.1.2
gunicorn==23.0.0
```

Create `requirements-dev.txt`.

```text
-r requirements.txt
pytest==8.4.2
pytest-cov==7.0.0
ruff==0.13.2
```

These dependency versions are examples. Review supported security-patched releases before production use.

Create a Python virtual environment.

```bash
python -m venv .venv
```

Activate the environment on Linux.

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

## Step 7 — Create Automated Unit Tests

Create `tests/test_app.py`.

```python
from app import app


def test_home():

    client = app.test_client()

    response = client.get("/")

    assert response.status_code == 200

    assert response.json["application"] == (
        "Enterprise Azure DevOps Pipeline"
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


def test_environment(monkeypatch):

    monkeypatch.setenv("APP_ENV", "staging")

    client = app.test_client()

    response = client.get("/")

    assert response.json["environment"] == "staging"
```

Execute the tests.

```bash
python -m pytest -v
```

Generate code coverage.

```bash
python -m pytest \
    --cov=app \
    --cov-report=term-missing \
    --cov-report=xml \
    --cov-fail-under=80
```

Validate the source code.

```bash
ruff check .
```

Expected results:

```text
4 passed

Required test coverage of 80% reached

All checks passed!
```

## Step 8 — Test the Application Locally

Start the Flask application.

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

```bash
curl http://localhost:8080/version
```

Expected health response:

```json
{
    "status": "healthy"
}
```

Stop the application after validation.

## Step 9 — Create the Dockerfile

Create `Dockerfile`.

```dockerfile
FROM python:3.12-slim

WORKDIR /app

ENV PYTHONUNBUFFERED=1
ENV PYTHONDONTWRITEBYTECODE=1

ARG APP_VERSION=development

ENV APP_VERSION=${APP_VERSION}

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
.venv
__pycache__
.pytest_cache
.ruff_cache
.coverage
coverage.xml
tests
scripts
pipelines
documentation
reports
*.log
.env
README.md
```

Build the image.

```bash
docker build \
    --build-arg APP_VERSION=1.0.0 \
    -t azure-devops-app:local .
```

Run the container.

```bash
docker run -d \
    --name azure-devops-app \
    -p 8090:8080 \
    -e APP_ENV=local \
    azure-devops-app:local
```

Validate the container.

```bash
docker ps

docker logs azure-devops-app

curl http://localhost:8090/health

curl http://localhost:8090/version
```

Remove the test container.

```bash
docker rm -f azure-devops-app
```

## Step 10 — Configure Git Ignore Rules

Create `.gitignore`.

```text
.venv/
__pycache__/
.pytest_cache/
.ruff_cache/
.coverage
coverage.xml
reports/
*.pyc
*.log
*.pem
*.key
.env
.azure/
```

Commit the application.

```bash
git add .

git commit -m "feat: initialize enterprise Azure DevOps application"

git push origin main
```

## Step 11 — Configure Azure CLI Variables

Execute the following commands using Bash or Git Bash.

```bash
export LOCATION=centralindia

export RESOURCE_GROUP=rg-azure-devops-lab

export ACR_NAME=devopsacrYOURUNIQUEID

export APP_SERVICE_PLAN=asp-devops-lab

export WEBAPP_NAME=devops-app-YOURUNIQUEID

export IMAGE_NAME=enterprise-app

export SLOT_NAME=staging
```

Replace the unique identifiers.

Azure Container Registry and Azure App Service names must be globally unique.

The ACR name must contain only alphanumeric characters.

## Step 12 — Create the Azure Resource Group

```bash
az group create \
    --name "$RESOURCE_GROUP" \
    --location "$LOCATION"
```

Verify the resource group.

```bash
az group show \
    --name "$RESOURCE_GROUP" \
    --output table
```

## Step 13 — Create Azure Container Registry

```bash
az acr create \
    --resource-group "$RESOURCE_GROUP" \
    --name "$ACR_NAME" \
    --sku Basic \
    --admin-enabled false
```

Retrieve the registry login server.

```bash
export ACR_LOGIN_SERVER=$(az acr show \
    --name "$ACR_NAME" \
    --query loginServer \
    --output tsv)
```

```bash
echo "$ACR_LOGIN_SERVER"
```

Expected format:

```text
YOUR_REGISTRY.azurecr.io
```

The registry administrator account remains disabled.

Authentication will use Microsoft Entra ID, workload identity federation and managed identities.

This lab assumes the registry uses standard registry-level RBAC permissions rather than ABAC repository permissions.

## Step 14 — Publish the Initial Container Image

Authenticate Docker with ACR.

```bash
az acr login --name "$ACR_NAME"
```

Build the initial application image.

```bash
docker build \
    --platform linux/amd64 \
    --build-arg APP_VERSION=bootstrap \
    -t "$ACR_LOGIN_SERVER/$IMAGE_NAME:bootstrap" .
```

Push the image.

```bash
docker push "$ACR_LOGIN_SERVER/$IMAGE_NAME:bootstrap"
```

Verify the repository.

```bash
az acr repository list \
    --name "$ACR_NAME" \
    --output table
```

Verify the image tag.

```bash
az acr repository show-tags \
    --name "$ACR_NAME" \
    --repository "$IMAGE_NAME" \
    --output table
```

## Step 15 — Create the Azure App Service Plan

```bash
az appservice plan create \
    --name "$APP_SERVICE_PLAN" \
    --resource-group "$RESOURCE_GROUP" \
    --location "$LOCATION" \
    --is-linux \
    --sku S1
```

Verify the plan.

```bash
az appservice plan show \
    --name "$APP_SERVICE_PLAN" \
    --resource-group "$RESOURCE_GROUP" \
    --output table
```

The Standard tier is selected because deployment slots are required.

## Step 16 — Create the Azure App Service

Create a Linux container-based web application.

```bash
az webapp create \
    --resource-group "$RESOURCE_GROUP" \
    --plan "$APP_SERVICE_PLAN" \
    --name "$WEBAPP_NAME" \
    --container-image-name \
    "$ACR_LOGIN_SERVER/$IMAGE_NAME:bootstrap"
```

This lab uses the classic Linux custom-container configuration.

If the portal offers sidecar-enabled container configuration, select the classic container configuration for compatibility with the following commands.

The application may initially fail to pull the private container image until managed identity permissions are configured.

## Step 17 — Configure Managed Identity

Enable the system-assigned managed identity.

```bash
az webapp identity assign \
    --resource-group "$RESOURCE_GROUP" \
    --name "$WEBAPP_NAME"
```

Retrieve the identity principal ID.

```bash
export WEBAPP_PRINCIPAL_ID=$(az webapp identity show \
    --resource-group "$RESOURCE_GROUP" \
    --name "$WEBAPP_NAME" \
    --query principalId \
    --output tsv)
```

Retrieve the ACR resource ID.

```bash
export ACR_ID=$(az acr show \
    --name "$ACR_NAME" \
    --query id \
    --output tsv)
```

Assign the AcrPull role.

```bash
az role assignment create \
    --assignee-object-id "$WEBAPP_PRINCIPAL_ID" \
    --assignee-principal-type ServicePrincipal \
    --role AcrPull \
    --scope "$ACR_ID"
```

Configure App Service to use managed identity for registry authentication.

```bash
az webapp config set \
    --resource-group "$RESOURCE_GROUP" \
    --name "$WEBAPP_NAME" \
    --generic-configurations \
    '{"acrUseManagedIdentityCreds":true}'
```

Managed identity removes the requirement to store ACR usernames and passwords inside App Service.

Allow time for Azure RBAC permissions to propagate.

## Step 18 — Configure Application Settings

Configure the production application.

```bash
az webapp config appsettings set \
    --resource-group "$RESOURCE_GROUP" \
    --name "$WEBAPP_NAME" \
    --settings \
    WEBSITES_PORT=8080
```

Configure the environment name as a deployment slot setting.

```bash
az webapp config appsettings set \
    --resource-group "$RESOURCE_GROUP" \
    --name "$WEBAPP_NAME" \
    --slot-settings APP_ENV=production
```

Enable HTTPS-only access.

```bash
az webapp update \
    --resource-group "$RESOURCE_GROUP" \
    --name "$WEBAPP_NAME" \
    --https-only true
```

Configure Always On.

```bash
az webapp config set \
    --resource-group "$RESOURCE_GROUP" \
    --name "$WEBAPP_NAME" \
    --always-on true
```

Restart the application.

```bash
az webapp restart \
    --resource-group "$RESOURCE_GROUP" \
    --name "$WEBAPP_NAME"
```

Retrieve the application hostname.

```bash
export PRODUCTION_HOST=$(az webapp show \
    --resource-group "$RESOURCE_GROUP" \
    --name "$WEBAPP_NAME" \
    --query defaultHostName \
    --output tsv)
```

Validate the application.

```bash
curl "https://$PRODUCTION_HOST/health"
```

Allow sufficient time for the container image to download and start.

## Step 19 — Create the Staging Deployment Slot

```bash
az webapp deployment slot create \
    --resource-group "$RESOURCE_GROUP" \
    --name "$WEBAPP_NAME" \
    --slot "$SLOT_NAME" \
    --configuration-source "$WEBAPP_NAME"
```

Enable a managed identity for the staging slot.

```bash
az webapp identity assign \
    --resource-group "$RESOURCE_GROUP" \
    --name "$WEBAPP_NAME" \
    --slot "$SLOT_NAME"
```

Retrieve the staging identity.

```bash
export STAGING_PRINCIPAL_ID=$(az webapp identity show \
    --resource-group "$RESOURCE_GROUP" \
    --name "$WEBAPP_NAME" \
    --slot "$SLOT_NAME" \
    --query principalId \
    --output tsv)
```

Assign ACR pull permissions.

```bash
az role assignment create \
    --assignee-object-id "$STAGING_PRINCIPAL_ID" \
    --assignee-principal-type ServicePrincipal \
    --role AcrPull \
    --scope "$ACR_ID"
```

Enable managed identity authentication.

```bash
az webapp config set \
    --resource-group "$RESOURCE_GROUP" \
    --name "$WEBAPP_NAME" \
    --slot "$SLOT_NAME" \
    --generic-configurations \
    '{"acrUseManagedIdentityCreds":true}'
```

Configure the initial container image.

```bash
az webapp config container set \
    --resource-group "$RESOURCE_GROUP" \
    --name "$WEBAPP_NAME" \
    --slot "$SLOT_NAME" \
    --container-image-name \
    "$ACR_LOGIN_SERVER/$IMAGE_NAME:bootstrap" \
    --container-registry-url \
    "https://$ACR_LOGIN_SERVER"
```

Configure the application port.

```bash
az webapp config appsettings set \
    --resource-group "$RESOURCE_GROUP" \
    --name "$WEBAPP_NAME" \
    --slot "$SLOT_NAME" \
    --settings WEBSITES_PORT=8080
```

Configure the staging environment.

```bash
az webapp config appsettings set \
    --resource-group "$RESOURCE_GROUP" \
    --name "$WEBAPP_NAME" \
    --slot "$SLOT_NAME" \
    --slot-settings APP_ENV=staging
```

Retrieve the staging hostname.

```bash
export STAGING_HOST=$(az webapp show \
    --resource-group "$RESOURCE_GROUP" \
    --name "$WEBAPP_NAME" \
    --slot "$SLOT_NAME" \
    --query defaultHostName \
    --output tsv)
```

Validate the staging application.

```bash
curl "https://$STAGING_HOST/health"
```

## Step 20 — Understand Deployment Slot Behavior

Deployment slots provide separate application endpoints within the same App Service application.

```mermaid
flowchart LR

    A[Azure Container Registry] --> B[Staging Slot]

    B --> C[Testing and Validation]

    C --> D[Production Approval]

    D --> E[Slot Swap]

    E --> F[Production Slot]

    F --> G[Previous Production Version in Staging]

    G -->|Rollback Required| E
```

| Configuration | Swap Behavior |
| :--- | :--- |
| Application content | Swapped |
| Container image configuration | Swapped in classic container configuration |
| Normal application settings | Swapped |
| Deployment slot settings | Remain with their respective slots |
| Managed identities | Remain with their respective slots |
| Custom domains | Remain with their respective slots |

The application version is embedded in the Docker image.

The APP_ENV variable remains specific to its deployment slot.

This ensures the staging environment remains staging and production remains production after a swap.

## Step 21 — Configure Application Health Checks

Navigate to:

```text
Azure Portal
    → App Services
    → Production Web App
    → Monitoring
    → Health Check
```

Enable Health Check.

Configure:

```text
/health
```

Repeat the configuration for the staging deployment slot.

Configure swap warm-up settings on both slots.

Production:

```bash
az webapp config appsettings set \
    --resource-group "$RESOURCE_GROUP" \
    --name "$WEBAPP_NAME" \
    --settings \
    WEBSITE_SWAP_WARMUP_PING_PATH=/health \
    WEBSITE_SWAP_WARMUP_PING_STATUSES=200
```

Staging:

```bash
az webapp config appsettings set \
    --resource-group "$RESOURCE_GROUP" \
    --name "$WEBAPP_NAME" \
    --slot "$SLOT_NAME" \
    --settings \
    WEBSITE_SWAP_WARMUP_PING_PATH=/health \
    WEBSITE_SWAP_WARMUP_PING_STATUSES=200
```

App Service warms up the application during the slot swap process.

A single-instance App Service plan does not provide full production high availability.

## Step 22 — Configure Azure DevOps Service Connections

Navigate to:

```text
Azure DevOps
    → Project Settings
    → Service Connections
    → New Service Connection
```

Select:

```text
Azure Resource Manager
```

Select workload identity federation as the authentication method.

Depending on the available interface, select the automatic or manual app registration option.

Configure:

| Field | Value |
| :--- | :--- |
| Scope Level | Subscription |
| Subscription | Your Azure subscription |
| Resource Group | rg-azure-devops-lab |
| Service Connection Name | sc-azure-devops-lab |
| Authentication | Workload Identity Federation |
| Grant Access to All Pipelines | Disabled |

Save the service connection.

Authorize only the required pipelines.

### Workload Identity Federation Architecture

```mermaid
sequenceDiagram

    participant P as Azure Pipeline
    participant D as Azure DevOps
    participant E as Microsoft Entra ID
    participant A as Azure Resources

    P->>D: Request workload identity token
    D-->>P: Federated identity token
    P->>E: Exchange federated token
    E->>E: Validate federated credential
    E-->>P: Temporary Azure access token
    P->>A: Authorized Azure API request
```

No long-lived service principal client secret is required.

## Step 23 — Configure Service Connection RBAC

For the initial lab, the service connection can use resource-group-scoped Contributor permissions for App Service management.

The service connection identity also requires ACR image publishing permissions.

Retrieve the service principal object ID from Microsoft Entra ID or the service connection configuration.

Assign the AcrPush role.

```bash
az role assignment create \
    --assignee-object-id "SERVICE_PRINCIPAL_OBJECT_ID" \
    --assignee-principal-type ServicePrincipal \
    --role AcrPush \
    --scope "$ACR_ID"
```

For stronger enterprise separation, create separate identities and service connections.

| Service Connection | Purpose |
| :--- | :--- |
| sc-acr-build | Container image publication |
| sc-app-staging | Staging deployment |
| sc-app-production | Production deployment and slot swapping |

The production service connection should be protected using pipeline permissions and approvals or checks.

A single service connection is used in the initial lab to simplify implementation.

## Step 24 — Configure Pipeline Variable Groups

Navigate to:

```text
Pipelines
    → Library
    → Variable Groups
    → New Variable Group
```

Create a variable group named:

```text
vg-azure-devops-lab
```

Configure the following variables.

| Variable | Value |
| :--- | :--- |
| RESOURCE_GROUP | rg-azure-devops-lab |
| ACR_NAME | Your ACR name |
| ACR_LOGIN_SERVER | Your registry login server |
| IMAGE_NAME | enterprise-app |
| WEBAPP_NAME | Your App Service name |
| SLOT_NAME | staging |
| STAGING_URL | https://STAGING_HOST |
| PRODUCTION_URL | https://PRODUCTION_HOST |

Use the actual hostnames retrieved from Azure CLI.

Save the variable group.

Authorize the required pipeline to use the variable group.

Do not enable unrestricted access to sensitive variable groups.

The values used in this lab are configuration variables rather than authentication secrets.

## Step 25 — Configure Azure DevOps Environments

Navigate to:

```text
Pipelines → Environments → New Environment
```

Create the following environments.

```text
staging
production
```

Select no environment resource if prompted.

These environments provide:

- Deployment history.
- Deployment traceability.
- Pipeline permissions.
- Approval and check configuration.
- Environment-level security.

## Step 26 — Configure Production Approvals and Checks

Navigate to:

```text
Pipelines
    → Environments
    → production
    → Approvals and Checks
```

Add an approval check.

Configure:

| Field | Value |
| :--- | :--- |
| Approver | Authorized release manager |
| Timeout | 30 minutes |
| Instructions | Validate staging before approving production |
| Self-Approval | Disabled when another approver is available |

Add a Branch Control check.

Configure the allowed branch.

```text
refs/heads/main
```

Add an Exclusive Lock check to the staging environment.

This lock helps prevent concurrent delivery runs from overwriting the shared staging slot while another release is waiting for production approval.

Optionally configure an additional exclusive lock on the production environment.

Approvals and checks are managed outside the YAML pipeline, preventing developers from removing the environment approval requirement through a YAML change alone.

## Step 27 — Configure the Pipeline Agent

Navigate to:

```text
Project Settings → Agent Pools
```

Verify access to the Microsoft-hosted Azure Pipelines agent pool.

The main pipeline uses:

```yaml
pool:
  vmImage: ubuntu-latest
```

Microsoft-hosted agents provide temporary build environments with commonly used development tools.

> [!NOTE]
> New Azure DevOps organizations may not automatically receive Microsoft-hosted parallel job capacity. Request the available free grant, purchase parallel capacity or configure an eligible self-hosted agent.

## Step 28 — Create a Reusable CI Pipeline Template

Create:

```text
pipelines/templates/ci.yml
```

```yaml
parameters:

  - name: pythonVersion
    type: string
    default: '3.12'

  - name: minimumCoverage
    type: number
    default: 80

steps:

  - checkout: self
    clean: true

  - task: UsePythonVersion@0

    displayName: Configure Python

    inputs:

      versionSpec: '${{ parameters.pythonVersion }}'

  - task: Cache@2

    displayName: Cache Python Dependencies

    inputs:

      key: 'pip | "$(Agent.OS)" | requirements.txt | requirements-dev.txt'

      restoreKeys: |
        pip | "$(Agent.OS)"
        pip

      path: $(Pipeline.Workspace)/.pip

  - bash: |

      python -m pip install --upgrade pip

      pip install \
        --cache-dir "$(Pipeline.Workspace)/.pip" \
        -r requirements-dev.txt

    displayName: Install Dependencies

  - bash: |

      ruff check .

    displayName: Validate Application Code

  - bash: |

      mkdir -p reports

      python -m pytest -v \
        --junitxml=reports/test-results.xml \
        --cov=app \
        --cov-report=xml:reports/coverage.xml \
        --cov-report=term-missing \
        --cov-fail-under=${{ parameters.minimumCoverage }}

    displayName: Execute Unit Tests and Coverage

  - task: PublishTestResults@2

    displayName: Publish Test Results

    condition: succeededOrFailed()

    inputs:

      testResultsFormat: JUnit

      testResultsFiles: 'reports/test-results.xml'

      failTaskOnFailedTests: true

  - task: PublishCodeCoverageResults@2

    displayName: Publish Code Coverage

    condition: succeededOrFailed()

    inputs:

      summaryFileLocation: '$(System.DefaultWorkingDirectory)/reports/coverage.xml'

      failIfCoverageEmpty: false

  - task: PublishPipelineArtifact@1

    displayName: Publish Test Reports

    condition: succeededOrFailed()

    inputs:

      targetPath: '$(System.DefaultWorkingDirectory)/reports'

      artifact: 'test-reports-$(System.JobId)'

      publishLocation: pipeline
```

This template provides reusable application validation for multiple pipelines.

## Step 29 — Create the Pull Request Validation Pipeline

Create:

```text
pipelines/pr-validation.yml
```

```yaml
name: PR-Validation-$(Date:yyyyMMdd)-$(Rev:r)

trigger: none

pool:

  vmImage: ubuntu-latest

stages:

  - stage: Validate

    displayName: Pull Request Validation

    jobs:

      - job: ApplicationTests

        displayName: Application Tests

        timeoutInMinutes: 15

        steps:

          - template: templates/ci.yml

            parameters:

              pythonVersion: '3.12'

              minimumCoverage: 80
```

Azure Repos Git pull request validation is configured through branch policies rather than YAML pull request triggers.

Commit the pipeline files.

```bash
git add pipelines/

git commit -m "feat: implement reusable CI and PR validation"

git push origin main
```

## Step 30 — Register the Validation Pipeline

Navigate to:

```text
Pipelines → New Pipeline
```

Configure:

| Field | Value |
| :--- | :--- |
| Source | Azure Repos Git |
| Repository | azure-devops-enterprise-cicd |
| Configuration | Existing Azure Pipelines YAML File |
| YAML Path | /pipelines/pr-validation.yml |

Save and run the pipeline.

Rename the pipeline:

```text
enterprise-pr-validation
```

Verify:

- Dependency installation.
- Ruff validation.
- Automated unit tests.
- Code coverage.
- Test report publication.
- Pipeline artifact publication.

## Step 31 — Configure Branch Policies

Navigate to:

```text
Repos
    → Branches
    → main
    → Branch Policies
```

Configure the following policies.

| Policy | Configuration |
| :--- | :--- |
| Minimum Reviewers | 1 when another reviewer is available |
| Check for Linked Work Items | Optional |
| Check for Comment Resolution | Required |
| Build Validation | enterprise-pr-validation |
| Build Trigger | Automatic |
| Policy Requirement | Required |
| Build Expiration | Immediately when main is updated |
| Merge Types | Squash merge or approved strategy |

Restrict direct pushes and policy bypass permissions.

Create a test feature branch.

```bash
git checkout -b feature/application-update
```

Make a documentation or application change.

```bash
git add .

git commit -m "feat: update application"

git push -u origin feature/application-update
```

Create a pull request targeting main.

Verify that the validation pipeline executes automatically.

Merge the pull request after successful validation.

```bash
git checkout main

git pull origin main
```

## Step 32 — Create the Application Validation Script

Create:

```text
scripts/health-check.sh
```

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

APP_URL="${1:?Application URL is required}"

EXPECTED_VERSION="${2:?Expected version is required}"

APP_URL="${APP_URL%/}"

for attempt in $(seq 1 30); do

    echo "Application validation attempt: $attempt"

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

This script validates:

- Application availability.
- HTTP response status.
- Application health.
- Expected application version.

## Step 33 — Create the Container Build Template

Create:

```text
pipelines/templates/container-build.yml
```

```yaml
parameters:

  - name: serviceConnection
    type: string

steps:

  - checkout: self
    clean: true

  - task: AzureCLI@2

    displayName: Build and Publish Container Image

    inputs:

      azureSubscription: '${{ parameters.serviceConnection }}'

      scriptType: bash

      scriptLocation: inlineScript

      inlineScript: |

        set -Eeuo pipefail

        VERSION="$(Build.BuildId)-$(System.JobAttempt)"

        IMAGE="$(ACR_LOGIN_SERVER)/$(IMAGE_NAME):$VERSION"

        az acr login \
          --name "$(ACR_NAME)"

        docker build \
          --platform linux/amd64 \
          --build-arg APP_VERSION="$VERSION" \
          --tag "$IMAGE" .

        docker push "$IMAGE"

        DIGEST=$(az acr repository show \
          --name "$(ACR_NAME)" \
          --image "$(IMAGE_NAME):$VERSION" \
          --query digest \
          --output tsv)

        test -n "$DIGEST"

        mkdir -p "$(Build.ArtifactStagingDirectory)/release"

        jq -n \
          --arg image "$IMAGE" \
          --arg version "$VERSION" \
          --arg digest "$DIGEST" \
          --arg commit "$(Build.SourceVersion)" \
          '{
            image: $image,
            version: $version,
            digest: $digest,
            commit: $commit
          }' \
          > "$(Build.ArtifactStagingDirectory)/release/release.json"

        docker logout "$(ACR_LOGIN_SERVER)"

  - task: PublishPipelineArtifact@1

    displayName: Publish Release Metadata

    inputs:

      targetPath: '$(Build.ArtifactStagingDirectory)/release'

      artifact: release

      publishLocation: pipeline
```

The release artifact contains:

- Container image reference.
- Application version.
- Container image digest.
- Source code commit ID.

The image is built once and promoted between environments.

## Step 34 — Create the Staging Deployment Template

Create:

```text
pipelines/templates/deploy-staging.yml
```

```yaml
parameters:

  - name: serviceConnection
    type: string

steps:

  - checkout: self
    clean: true

  - download: current
    artifact: release

  - task: AzureCLI@2

    displayName: Deploy Container to Staging Slot

    inputs:

      azureSubscription: '${{ parameters.serviceConnection }}'

      scriptType: bash

      scriptLocation: inlineScript

      inlineScript: |

        set -Eeuo pipefail

        RELEASE_FILE="$(Pipeline.Workspace)/release/release.json"

        IMAGE=$(jq -r '.image' "$RELEASE_FILE")

        VERSION=$(jq -r '.version' "$RELEASE_FILE")

        EXPECTED_DIGEST=$(jq -r '.digest' "$RELEASE_FILE")

        ACTUAL_DIGEST=$(az acr repository show \
          --name "$(ACR_NAME)" \
          --image "$(IMAGE_NAME):$VERSION" \
          --query digest \
          --output tsv)

        test "$ACTUAL_DIGEST" = "$EXPECTED_DIGEST"

        az webapp config container set \
          --resource-group "$(RESOURCE_GROUP)" \
          --name "$(WEBAPP_NAME)" \
          --slot "$(SLOT_NAME)" \
          --container-image-name "$IMAGE" \
          --container-registry-url \
          "https://$(ACR_LOGIN_SERVER)"

        az webapp restart \
          --resource-group "$(RESOURCE_GROUP)" \
          --name "$(WEBAPP_NAME)" \
          --slot "$(SLOT_NAME)"

        bash scripts/health-check.sh \
          "$(STAGING_URL)" \
          "$VERSION"
```

This template deploys the versioned container image to staging and validates the deployed application.

## Step 35 — Create the Production Deployment and Rollback Template

Create:

```text
pipelines/templates/deploy-production.yml
```

```yaml
parameters:

  - name: serviceConnection
    type: string

steps:

  - checkout: self
    clean: true

  - download: current
    artifact: release

  - task: AzureCLI@2

    displayName: Promote Staging to Production

    inputs:

      azureSubscription: '${{ parameters.serviceConnection }}'

      scriptType: bash

      scriptLocation: inlineScript

      inlineScript: |

        set -Eeuo pipefail

        RELEASE_FILE="$(Pipeline.Workspace)/release/release.json"

        VERSION=$(jq -r '.version' "$RELEASE_FILE")

        EXPECTED_DIGEST=$(jq -r '.digest' "$RELEASE_FILE")

        ACTUAL_DIGEST=$(az acr repository show \
          --name "$(ACR_NAME)" \
          --image "$(IMAGE_NAME):$VERSION" \
          --query digest \
          --output tsv)

        test "$ACTUAL_DIGEST" = "$EXPECTED_DIGEST"

        PREVIOUS_VERSION=$(curl -fsS \
          --max-time 10 \
          "$(PRODUCTION_URL)/version" | \
          jq -er '.version')

        echo "Previous production version: $PREVIOUS_VERSION"

        echo "Validating staging before production promotion"

        bash scripts/health-check.sh \
          "$(STAGING_URL)" \
          "$VERSION"

        echo "Starting deployment slot swap"

        if ! az webapp deployment slot swap \
          --resource-group "$(RESOURCE_GROUP)" \
          --name "$(WEBAPP_NAME)" \
          --slot "$(SLOT_NAME)" \
          --target-slot production; then

          echo "Swap command failed."

          echo "Inspect both slots before attempting rollback."

          exit 1

        fi

        if bash scripts/health-check.sh \
          "$(PRODUCTION_URL)" \
          "$VERSION"; then

          echo "Production deployment successful"

        else

          echo "Production validation failed"

          echo "Validating previous release in staging"

          if ! bash scripts/health-check.sh \
            "$(STAGING_URL)" \
            "$PREVIOUS_VERSION"; then

            echo "Previous release could not be verified."

            echo "Manual recovery required."

            exit 1

          fi

          echo "Initiating rollback"

          az webapp deployment slot swap \
            --resource-group "$(RESOURCE_GROUP)" \
            --name "$(WEBAPP_NAME)" \
            --slot "$(SLOT_NAME)" \
            --target-slot production

          bash scripts/health-check.sh \
            "$(PRODUCTION_URL)" \
            "$PREVIOUS_VERSION"

          echo "Previous production version restored"

          exit 1

        fi
```

The production deployment process performs:

1. Release metadata retrieval.
2. Container digest verification.
3. Previous production version identification.
4. Staging application validation.
5. Deployment slot swapping.
6. Production health validation.
7. Automated swap-back when validation fails.
8. Previous production version verification.

A failed swap command is not automatically followed by another swap because the final deployment state must first be verified.

## Step 36 — Create the Main Multi-Stage Pipeline

Create:

```text
azure-pipelines.yml
```

```yaml
name: Enterprise-Delivery-$(Date:yyyyMMdd)-$(Rev:r)

trigger:

  batch: true

  branches:

    include:

      - main

  paths:

    exclude:

      - README.md
      - documentation/*

variables:

  - group: vg-azure-devops-lab

pool:

  vmImage: ubuntu-latest

lockBehavior: sequential

stages:

  - stage: CI

    displayName: Continuous Integration

    jobs:

      - job: ValidateApplication

        displayName: Validate Application

        timeoutInMinutes: 15

        steps:

          - template: pipelines/templates/ci.yml

            parameters:

              pythonVersion: '3.12'

              minimumCoverage: 80

  - stage: Build

    displayName: Build and Publish Container

    dependsOn: CI

    condition: |
      and(
        succeeded(),
        eq(variables['Build.SourceBranch'], 'refs/heads/main')
      )

    jobs:

      - job: BuildContainer

        displayName: Container Image Build

        timeoutInMinutes: 20

        steps:

          - template: pipelines/templates/container-build.yml

            parameters:

              serviceConnection: sc-azure-devops-lab

  - stage: Release

    displayName: Staging and Production Release

    dependsOn: Build

    condition: succeeded()

    jobs:

      - deployment: DeployStaging

        displayName: Deploy to Staging

        environment: staging

        timeoutInMinutes: 30

        strategy:

          runOnce:

            deploy:

              steps:

                - template: pipelines/templates/deploy-staging.yml

                  parameters:

                    serviceConnection: sc-azure-devops-lab

      - job: ProductionApproval

        displayName: Production Release Approval

        dependsOn: DeployStaging

        pool: server

        timeoutInMinutes: 35

        steps:

          - task: ManualValidation@1

            timeoutInMinutes: 30

            inputs:

              notifyUsers: 'RELEASE_MANAGER_EMAIL'

              approvers: 'RELEASE_MANAGER_EMAIL'

              allowApproversToApproveTheirOwnRuns: false

              instructions: |
                Validate the staging deployment.
                Review application health and test results.
                Approve the production release.

              onTimeout: reject

      - deployment: DeployProduction

        displayName: Deploy to Production

        dependsOn: ProductionApproval

        condition: succeeded()

        environment: production

        timeoutInMinutes: 40

        strategy:

          runOnce:

            deploy:

              steps:

                - template: pipelines/templates/deploy-production.yml

                  parameters:

                    serviceConnection: sc-azure-devops-lab
```

Replace RELEASE_MANAGER_EMAIL with an authorized Azure DevOps user.

The staging and production deployment jobs are intentionally placed in the same release stage so the staging exclusive lock can protect the shared staging slot throughout the release.

Azure DevOps environment approvals are evaluated before a stage starts. Therefore, the production environment approval configured earlier acts as a release-stage entry gate, while the ManualValidation task provides the approval after staging validation.

For this lab, use both gates to demonstrate their different behavior.

If only one approval is required after staging, retain the ManualValidation task and remove the additional production environment approval check.

## Step 37 — Register the Main Delivery Pipeline

Commit the new files using a feature branch.

```bash
git checkout -b feature/enterprise-delivery
```

```bash
git add .

git commit -m "feat: implement enterprise multi-stage delivery pipeline"

git push -u origin feature/enterprise-delivery
```

Create a pull request.

Merge after successful validation.

Navigate to:

```text
Pipelines → New Pipeline
```

Configure:

| Field | Value |
| :--- | :--- |
| Source | Azure Repos Git |
| Repository | azure-devops-enterprise-cicd |
| YAML Path | /azure-pipelines.yml |
| Pipeline Name | enterprise-cloud-delivery |

Authorize access to:

- Azure service connection.
- Variable group.
- Staging environment.
- Production environment.
- Agent pool.

Save and run the pipeline using the main branch.

## Step 38 — Validate Pipeline Execution

Review the pipeline stages.

| Stage | Expected Result |
| :--- | :--- |
| Continuous Integration | Code validation and unit tests passed |
| Code Coverage | Minimum 80% coverage achieved |
| Build Container | Docker image created |
| Publish Image | Container image pushed to ACR |
| Release Artifact | Release metadata published |
| Staging Deployment | New image deployed |
| Staging Validation | Health and version checks passed |
| Production Approval | Authorized approval received |
| Production Deployment | Slot swap completed |
| Production Validation | Expected release version running |

Review the following sections in Azure Pipelines:

- Pipeline logs.
- Stage execution.
- Job execution.
- Test results.
- Code coverage.
- Published artifacts.
- Environment deployment history.
- Approval history.

## Step 39 — Validate the Application Deployment

Validate production.

```bash
curl "https://$PRODUCTION_HOST/"
```

```bash
curl "https://$PRODUCTION_HOST/health"
```

```bash
curl "https://$PRODUCTION_HOST/version"
```

Expected production response:

```json
{
    "application": "Enterprise Azure DevOps Pipeline",
    "environment": "production",
    "version": "BUILD_ID-JOB_ATTEMPT"
}
```

Validate staging.

```bash
curl "https://$STAGING_HOST/"
```

```bash
curl "https://$STAGING_HOST/version"
```

After a successful slot swap, the previous production release should be available in staging.

This previous release can be used for immediate swap-back recovery until staging is updated by another deployment.

## Step 40 — Implement Azure Artifacts Package Management

Azure Artifacts provides package feeds for managing internal application dependencies.

Navigate to:

```text
Azure DevOps → Artifacts → Create Feed
```

Configure:

| Field | Value |
| :--- | :--- |
| Feed Name | enterprise-packages |
| Visibility | Authorized project users |
| Scope | Project |
| Upstream Sources | Configure as required |

Create the following directory.

```bash
mkdir -p packages/enterprise-utils/src/enterprise_utils
```

Create:

```text
packages/enterprise-utils/pyproject.toml
```

```toml
[build-system]

requires = ["setuptools>=68"]

build-backend = "setuptools.build_meta"

[project]

name = "enterprise-utils"

version = "1.0.0"

description = "Reusable enterprise application utilities"

requires-python = ">=3.10"
```

Create:

```text
packages/enterprise-utils/src/enterprise_utils/__init__.py
```

```python
def application_status():
    return "healthy"
```

Create:

```text
pipelines/package-publish.yml
```

```yaml
name: Package-Publish-$(Date:yyyyMMdd)-$(Rev:r)

trigger: none

pool:

  vmImage: ubuntu-latest

jobs:

  - job: PublishPythonPackage

    displayName: Publish Internal Python Package

    steps:

      - task: UsePythonVersion@0

        inputs:

          versionSpec: '3.12'

      - bash: |

          python -m pip install \
            build \
            twine

          python -m build \
            packages/enterprise-utils \
            --outdir "$(Build.ArtifactStagingDirectory)/packages"

        displayName: Build Python Package

      - task: TwineAuthenticate@1

        inputs:

          artifactFeed: 'Enterprise-DevOps/enterprise-packages'

      - bash: |

          python -m twine upload \
            --repository enterprise-packages \
            --config-file "$(PYPIRC_PATH)" \
            "$(Build.ArtifactStagingDirectory)"/packages/*

        displayName: Publish Package to Azure Artifacts
```

Grant the pipeline build service identity the Feed Publisher role.

Register and execute the package publishing pipeline manually.

Verify the package in Azure Artifacts.

```text
enterprise-utils
Version: 1.0.0
```

Use a new package version before publishing another release because published package versions are immutable.

Azure Artifacts package feeds and Pipeline Artifacts serve different purposes.

| Feature | Purpose |
| :--- | :--- |
| Azure Artifacts | Versioned reusable software packages |
| Pipeline Artifacts | Files associated with a pipeline execution |
| Azure Container Registry | Container image storage |

## Step 41 — Configure a Self-Hosted Azure DevOps Agent

This step demonstrates an alternative to Microsoft-hosted agents.

Use a dedicated Ubuntu Server 24.04 virtual machine.

Recommended configuration:

| Resource | Configuration |
| :--- | :--- |
| CPU | 2 vCPU |
| Memory | 4 GB |
| Disk | 30 GB |
| Operating System | Ubuntu 24.04 LTS |

Install the required tools.

```bash
sudo apt update

sudo apt install -y \
    curl \
    git \
    jq \
    python3 \
    python3-pip \
    python3-venv \
    docker.io
```

Enable Docker.

```bash
sudo systemctl enable --now docker
```

Install Azure CLI using the official Microsoft Linux installation procedure.

Create a dedicated agent user.

```bash
sudo adduser azureagent
```

Grant Docker access.

```bash
sudo usermod -aG docker azureagent
```

Navigate to:

```text
Project Settings
    → Agent Pools
    → Add Pool
```

Create:

```text
enterprise-linux-agents
```

Select:

```text
Agent Pool → New Agent → Linux → x64
```

Download the agent package using the URL provided by Azure DevOps.

Switch to the dedicated agent user.

```bash
sudo -iu azureagent
```

Create the agent directory.

```bash
mkdir -p ~/azagent

cd ~/azagent
```

Extract the downloaded agent package.

```bash
tar -xzf /path/to/downloaded-agent.tar.gz
```

Configure the agent.

```bash
./config.sh
```

Provide:

| Field | Value |
| :--- | :--- |
| Server URL | https://dev.azure.com/YOUR_ORGANIZATION |
| Authentication | Supported registration method |
| Agent Pool | enterprise-linux-agents |
| Agent Name | linux-build-agent-01 |
| Work Folder | _work |

If using a PAT for registration, use the minimum required Agent Pools scope and a short expiration period.

Install the agent as a service.

```bash
sudo ./svc.sh install azureagent
```

```bash
sudo ./svc.sh start
```

```bash
sudo ./svc.sh status
```

Verify that the agent appears online.

> [!WARNING]
> Docker group membership provides root-equivalent privileges. Use dedicated agents and do not execute untrusted pull request code on privileged self-hosted agents.

## Step 42 — Validate the Self-Hosted Agent

Create:

```text
pipelines/self-hosted-validation.yml
```

```yaml
name: Self-Hosted-Agent-Validation

trigger: none

pool:

  name: enterprise-linux-agents

jobs:

  - job: ValidateAgent

    steps:

      - bash: |

          hostname

          whoami

          git --version

          python3 --version

          docker --version

          docker ps

          az version

          jq --version

        displayName: Validate Agent Tools

      - bash: |

          python3 -m venv .venv

          source .venv/bin/activate

          pip install -r requirements-dev.txt

          python -m pytest -v

        displayName: Execute Application Tests
```

Register and execute the pipeline.

The main delivery pipeline continues using Microsoft-hosted agents.

The self-hosted validation pipeline demonstrates dedicated agent execution without requiring the hosted-agent Python tool cache.

## Step 43 — Configure Azure Boards Integration

Navigate to:

```text
Azure DevOps → Boards → Work Items
```

Create a work item.

Example:

```text
Title: Implement enterprise application delivery pipeline
Type: User Story
```

Create a feature branch from the work item.

Make an application change.

Reference the work item in the commit message.

```bash
git commit -m "feat: update application response #WORK_ITEM_ID"
```

Create a pull request and link the work item.

Verify traceability between:

- Work item.
- Source code commit.
- Pull request.
- Build execution.
- Deployment execution.

This provides an auditable software delivery lifecycle.

## Step 44 — Configure Pipeline Notifications

Navigate to:

```text
Project Settings → Notifications
```

Configure notifications for:

- Failed builds.
- Failed deployments.
- Pending approvals.
- Pull request updates.
- Completed releases.

Use authorized email recipients.

For enterprise environments, configure approved service hooks for Microsoft Teams or other communication platforms.

## Step 45 — Configure App Service Container Logging

Enable container logging.

```bash
az webapp log config \
    --resource-group "$RESOURCE_GROUP" \
    --name "$WEBAPP_NAME" \
    --docker-container-logging filesystem
```

Enable staging container logging.

```bash
az webapp log config \
    --resource-group "$RESOURCE_GROUP" \
    --name "$WEBAPP_NAME" \
    --slot "$SLOT_NAME" \
    --docker-container-logging filesystem
```

View production logs.

```bash
az webapp log tail \
    --resource-group "$RESOURCE_GROUP" \
    --name "$WEBAPP_NAME"
```

View staging logs.

```bash
az webapp log tail \
    --resource-group "$RESOURCE_GROUP" \
    --name "$WEBAPP_NAME" \
    --slot "$SLOT_NAME"
```

Review:

- Container startup.
- Image pull operations.
- Application errors.
- Gunicorn worker initialization.
- Container restart events.

## Step 46 — Configure Pipeline Retention

Navigate to:

```text
Project Settings → Pipelines → Settings
```

Review the available retention policies.

Configure retention according to project requirements.

Recommended lab configuration:

- Retain recent pipeline executions.
- Retain required test reports.
- Retain release metadata for successful deployments.
- Preserve important production release runs.
- Remove unnecessary historical artifacts.

Pipeline retention does not automatically remove container images from Azure Container Registry.

Maintain registry image retention separately.

## Step 47 — Protect Published Container Images

List available image tags.

```bash
az acr repository show-tags \
    --name "$ACR_NAME" \
    --repository "$IMAGE_NAME" \
    --output table
```

Protect an approved release tag from modification and deletion.

```bash
az acr repository update \
    --name "$ACR_NAME" \
    --image "$IMAGE_NAME:RELEASE_TAG" \
    --write-enabled false \
    --delete-enabled false
```

Replace RELEASE_TAG with a successful production release tag.

This protects important release images from accidental changes.

The lab uses unique versioned tags and verifies image digests before deployment.

For stronger production integrity, use digest-based deployment where supported, image signing and restricted registry write permissions.

## Step 48 — Implement Manual Production Rollback

Before performing a slot swap rollback, verify the version currently available in staging.

```bash
curl "https://$STAGING_HOST/version"
```

If staging contains the previous known-good production release, execute:

```bash
az webapp deployment slot swap \
    --resource-group "$RESOURCE_GROUP" \
    --name "$WEBAPP_NAME" \
    --slot "$SLOT_NAME" \
    --target-slot production
```

Validate production.

```bash
curl "https://$PRODUCTION_HOST/health"
```

```bash
curl "https://$PRODUCTION_HOST/version"
```

If staging no longer contains the previous release, redeploy the required image from ACR to staging.

```bash
az webapp config container set \
    --resource-group "$RESOURCE_GROUP" \
    --name "$WEBAPP_NAME" \
    --slot "$SLOT_NAME" \
    --container-image-name \
    "$ACR_LOGIN_SERVER/$IMAGE_NAME:PREVIOUS_RELEASE_TAG" \
    --container-registry-url \
    "https://$ACR_LOGIN_SERVER"
```

Validate the staging release before performing the swap.

```bash
bash scripts/health-check.sh \
    "https://$STAGING_HOST" \
    "PREVIOUS_RELEASE_TAG"
```

Perform the swap only after successful validation and authorized approval.

---

## 8. Failure Simulation and Troubleshooting

## Scenario 1 — Unit Test Failure

Create a test branch.

```bash
git checkout -b test/unit-test-failure
```

Modify an expected value in `tests/test_app.py`.

Commit and push the change.

Create a pull request.

Expected result:

- Unit tests fail.
- Build validation fails.
- Pull request merging is prevented.
- Production deployment does not execute.

Restore the correct test configuration.

## Scenario 2 — Code Coverage Failure

Temporarily increase the minimum coverage requirement beyond the achievable test coverage, or add untested application code.

Expected result:

- Unit tests may pass.
- Coverage validation fails.
- The pipeline reports failure.
- Application deployment is prevented.

Restore the original coverage requirement.

## Scenario 3 — Service Connection Authentication Failure

Create a test pipeline using an unauthorized or invalid service connection.

Expected result:

- Azure authentication fails.
- Azure CLI tasks do not execute successfully.
- Container publication or deployment is prevented.

Verify:

- Service connection permissions.
- Federated identity credential.
- Microsoft Entra application configuration.
- Azure RBAC assignments.

## Scenario 4 — Container Registry Authorization Failure

Use a temporary test identity without AcrPush permissions.

Expected result:

- Azure authentication succeeds.
- Container image publication fails.
- Staging deployment does not execute.

Restore the correct permissions.

## Scenario 5 — Managed Identity Image Pull Failure

Perform this test on the staging slot only.

Temporarily remove its AcrPull permission and attempt to deploy a new image that has not been cached.

Expected result:

- App Service cannot retrieve the private image.
- Container startup fails.
- Application validation fails.
- Production deployment is prevented.

Restore the AcrPull permission and allow RBAC propagation.

Restart the staging slot.

## Scenario 6 — Staging Health Check Failure

Create a test application image that returns HTTP 500 from the health endpoint.

Deploy the image to staging using a controlled test release.

Expected result:

- Staging application validation fails.
- Production approval is not reached.
- Production remains unchanged.

Restore the known-good staging image.

## Scenario 7 — Production Approval Rejection

Execute the delivery pipeline.

Reject the post-staging ManualValidation approval.

Expected result:

- Staging deployment remains available.
- Production deployment does not execute.
- Production continues running the previous release.

## Scenario 8 — Production Rollback Validation

Perform this test in the isolated lab environment.

Create a temporary application version that passes staging validation but fails the version endpoint when APP_ENV is production.

Ensure that staging still returns the correct release version.

Execute the delivery pipeline.

Expected result:

- Staging validation passes.
- Production approval is received.
- Deployment slot swap completes.
- Production version validation fails.
- Previous production release is verified in staging.
- Swap-back restores the previous production release.
- Pipeline reports failure.

Restore the application source code after completing the test.

## Scenario 9 — Concurrent Pipeline Execution

Trigger multiple delivery runs.

Expected result:

- The exclusive lock prevents concurrent release stages from modifying the same staging slot.
- Sequential lock behavior allows waiting release stages to proceed without automatically discarding all older runs.
- Each release validates the expected application version before promotion.

## Scenario 10 — Self-Hosted Agent Offline

Stop the agent service.

```bash
sudo ./svc.sh stop
```

Trigger the self-hosted validation pipeline.

Expected result:

- The job waits for an available agent.
- The pipeline cannot execute on the offline agent.

Restore the agent.

```bash
sudo ./svc.sh start
```

---

## 9. Troubleshooting Reference

| Issue | Possible Cause | Resolution |
| :--- | :--- | :--- |
| Pipeline not starting | No parallel job capacity | Configure hosted capacity or self-hosted agent |
| Pipeline YAML error | Incorrect indentation or syntax | Validate pipeline configuration |
| Repository checkout failure | Authentication or permission issue | Verify repository permissions |
| Pull request validation not triggering | Missing branch policy | Configure Build Validation |
| Python dependency failure | Invalid package version | Review requirements files |
| Code coverage failure | Insufficient test coverage | Add automated tests |
| Service connection unauthorized | Missing pipeline permission | Authorize the required pipeline |
| Azure authentication failure | Invalid federated identity | Verify workload identity configuration |
| ACR push denied | Missing AcrPush role | Review registry RBAC |
| ACR image pull failure | Missing AcrPull role | Review App Service managed identity |
| Application startup failure | Incorrect container command | Review container logs |
| HTTP 502 or 503 | Container startup or port issue | Verify WEBSITES_PORT and application binding |
| Deployment slot unavailable | Unsupported App Service tier | Use Standard or another eligible tier |
| Production approval pending | Approval check or manual validation | Review release approval |
| Version mismatch | Incorrect container image | Verify release metadata and deployed image |
| Slot swap failure | Application warm-up failure | Review application health and swap configuration |
| Rollback failure | Previous release unavailable | Redeploy known-good image to staging |
| Package publishing failure | Missing feed permission | Configure Feed Publisher access |
| Self-hosted agent offline | Agent service or connectivity issue | Check agent service and logs |
| Unexpected Azure charges | Resources left running | Delete unused lab infrastructure |

Useful troubleshooting commands:

```bash
az account show
```

```bash
az webapp show \
    --resource-group "$RESOURCE_GROUP" \
    --name "$WEBAPP_NAME"
```

```bash
az webapp deployment slot list \
    --resource-group "$RESOURCE_GROUP" \
    --name "$WEBAPP_NAME" \
    --output table
```

```bash
az webapp config container show \
    --resource-group "$RESOURCE_GROUP" \
    --name "$WEBAPP_NAME"
```

```bash
az webapp identity show \
    --resource-group "$RESOURCE_GROUP" \
    --name "$WEBAPP_NAME"
```

```bash
az role assignment list \
    --scope "$ACR_ID" \
    --output table
```

```bash
az acr repository list \
    --name "$ACR_NAME" \
    --output table
```

```bash
az webapp log tail \
    --resource-group "$RESOURCE_GROUP" \
    --name "$WEBAPP_NAME"
```

---

## 10. Final Project Structure

```text
Enterprise CI-CD with Azure DevOps/
│
├── README.md
├── azure-pipelines.yml
├── app.py
├── Dockerfile
├── requirements.txt
├── requirements-dev.txt
├── .gitignore
├── .dockerignore
│
├── pipelines/
│   ├── pr-validation.yml
│   ├── package-publish.yml
│   ├── self-hosted-validation.yml
│   │
│   └── templates/
│       ├── ci.yml
│       ├── container-build.yml
│       ├── deploy-staging.yml
│       └── deploy-production.yml
│
├── tests/
│   └── test_app.py
│
├── scripts/
│   └── health-check.sh
│
├── packages/
│   └── enterprise-utils/
│       ├── pyproject.toml
│       └── src/
│           └── enterprise_utils/
│               └── __init__.py
│
├── architecture/
│   └── architecture.png
│
├── documentation/
│   ├── azure-devops-setup.md
│   ├── service-connections.md
│   ├── workload-identity-federation.md
│   ├── agent-configuration.md
│   ├── deployment-slots.md
│   ├── rollback-procedure.md
│   └── troubleshooting.md
│
└── screenshots/
    ├── azure-devops-project.png
    ├── azure-repos.png
    ├── branch-policies.png
    ├── service-connection.png
    ├── variable-group.png
    ├── agent-pool.png
    ├── multi-stage-pipeline.png
    ├── unit-test-results.png
    ├── code-coverage.png
    ├── azure-container-registry.png
    ├── staging-deployment.png
    ├── production-approval.png
    ├── production-deployment.png
    ├── azure-artifacts.png
    └── rollback-validation.png
```

Architecture images, additional documentation and screenshots should be added after completing the implementation.

## 11. Security Best Practices

- Use workload identity federation instead of client secrets.
- Configure managed identities for application authentication.
- Disable the Azure Container Registry administrator account.
- Implement least-privilege Azure RBAC permissions.
- Use separate service connections for production environments.
- Restrict service connection access to authorized pipelines.
- Configure branch protection policies.
- Prevent unauthorized branch policy bypass.
- Require successful build validation before merging.
- Configure authorized production approvals.
- Protect pipeline variable groups.
- Avoid storing credentials in YAML files.
- Use unique container image versions.
- Verify container image digests.
- Protect approved release images from modification.
- Run application containers as non-root users.
- Enable HTTPS-only application access.
- Restrict access to self-hosted agents.
- Use dedicated agent identities.
- Restrict package feed publishing permissions.
- Maintain application dependency updates.
- Review Azure DevOps audit and deployment history.

## 12. Production Considerations

| Area | Recommended Improvement |
| :--- | :--- |
| Azure Subscriptions | Separate development and production subscriptions |
| Service Connections | Environment-specific federated identities |
| Agent Infrastructure | Isolated or ephemeral build agents |
| Container Registry | Private registry with restricted network access |
| App Service | Multiple instances and autoscaling |
| Networking | Private endpoints and VNet integration |
| Application Access | Azure Front Door or Application Gateway with WAF |
| Secrets Management | Azure Key Vault |
| Infrastructure Management | Terraform or Bicep |
| Pipeline Governance | Required templates and protected resources |
| Artifact Integrity | Image signing and digest-based deployment |
| Security Validation | SAST, SCA and container security scanning |
| Monitoring | Azure Monitor and Application Insights |
| Release Management | Controlled approvals and progressive delivery |
| Cost Management | Azure Budgets, tagging and resource rightsizing |
| Disaster Recovery | Documented and tested recovery procedures |

Advanced Terraform, Kubernetes, GitOps, DevSecOps, secrets management and observability implementations are covered in their respective dedicated projects.

## 13. Final Validation Checklist

- [ ] Azure DevOps organization created.
- [ ] Azure DevOps project configured.
- [ ] Azure Repos repository created.
- [ ] Repository permissions configured.
- [ ] Python application implemented.
- [ ] Automated unit tests created.
- [ ] Code coverage configured.
- [ ] Docker image built locally.
- [ ] Azure resource group created.
- [ ] Azure Container Registry configured.
- [ ] Initial container image published.
- [ ] Azure App Service Plan created.
- [ ] Azure App Service deployed.
- [ ] Production managed identity configured.
- [ ] Staging deployment slot created.
- [ ] Staging managed identity configured.
- [ ] ACR pull permissions configured.
- [ ] Application health checks configured.
- [ ] Workload identity federation configured.
- [ ] Azure service connection created.
- [ ] Pipeline variable group configured.
- [ ] Staging environment created.
- [ ] Production environment created.
- [ ] Production approval configured.
- [ ] Exclusive lock configured.
- [ ] Reusable CI template implemented.
- [ ] Pull request validation pipeline implemented.
- [ ] Branch policies configured.
- [ ] Container build template implemented.
- [ ] Release artifact published.
- [ ] Staging deployment template implemented.
- [ ] Production deployment template implemented.
- [ ] Multi-stage delivery pipeline implemented.
- [ ] Staging validation completed.
- [ ] Production slot swap validated.
- [ ] Automated rollback validated.
- [ ] Azure Artifacts feed configured.
- [ ] Internal Python package published.
- [ ] Self-hosted agent configured.
- [ ] Azure Boards integration validated.
- [ ] Pipeline notifications configured.
- [ ] Application logging configured.
- [ ] Pipeline retention reviewed.
- [ ] Manual rollback validated.
- [ ] Project documentation completed.
- [ ] Azure lab resources cleaned up.

## 14. Project Deliverables

- Azure DevOps organization and project.
- Azure Repos source code repository.
- Python Flask application.
- Automated application tests.
- Code coverage reports.
- Dockerfile and container images.
- Azure Container Registry.
- Azure App Service infrastructure.
- Staging deployment slot.
- Managed identity configuration.
- Workload identity federation configuration.
- Azure Resource Manager service connection.
- Pipeline variable groups.
- Azure DevOps Environments.
- Reusable YAML pipeline templates.
- Pull request validation pipeline.
- Multi-stage delivery pipeline.
- Release metadata artifacts.
- Production approval workflow.
- Deployment slot swapping mechanism.
- Automated production rollback.
- Azure Artifacts package feed.
- Internal Python package.
- Self-hosted pipeline agent.
- Azure Boards integration.
- Architecture and implementation documentation.
- Troubleshooting and validation evidence.

## 15. Resource Cleanup

Disable the delivery pipeline before deleting Azure resources.

Navigate to:

```text
Pipelines
    → enterprise-cloud-delivery
    → Settings
```

Disable new pipeline processing or automatic triggers.

Review the resources inside the lab resource group.

```bash
az resource list \
    --resource-group "$RESOURCE_GROUP" \
    --output table
```

Delete the resource group only if it contains resources dedicated to this lab.

```bash
az group delete \
    --name "$RESOURCE_GROUP" \
    --yes \
    --no-wait
```

Verify resource group deletion.

```bash
az group exists \
    --name "$RESOURCE_GROUP"
```

Expected result after deletion completes:

```text
false
```

If a self-hosted agent was configured, stop and uninstall its service.

```bash
cd ~/azagent
```

```bash
sudo ./svc.sh stop

sudo ./svc.sh uninstall
```

Remove the agent registration.

```bash
./config.sh remove
```

Remove the dedicated virtual machine if it is no longer required.

Review and remove unused:

- Azure DevOps service connections.
- Microsoft Entra application registrations created exclusively for the lab.
- Federated identity credentials.
- Agent pools.
- Temporary personal access tokens.
- Unused variable groups.
- Unused deployment environments.
- Unused package feeds.

Do not delete shared identities, service connections or resources required by other projects.

Review Azure Cost Management to confirm that no unintended billable resources remain.

Stopping an App Service application alone does not stop App Service Plan billing.

## 16. Learning Outcomes

After completing this project, you will have practical experience in:

- Enterprise Azure DevOps architecture.
- Azure Repos source code management.
- Azure DevOps repository permissions.
- Branch policies and pull request validation.
- Microsoft-hosted agent execution.
- Self-hosted agent administration.
- Multi-stage YAML pipelines.
- Reusable pipeline templates.
- Automated application testing.
- Code coverage reporting.
- Dependency caching.
- Pipeline artifact management.
- Azure Artifacts package management.
- Workload identity federation.
- Azure Resource Manager service connections.
- Azure RBAC configuration.
- Azure Container Registry integration.
- Managed identity authentication.
- Azure App Service container deployment.
- Staging deployment slots.
- Environment-based approvals and checks.
- Controlled production release management.
- Deployment slot swapping.
- Automated production rollback.
- Azure Boards integration.
- Pipeline governance.
- Enterprise CI/CD troubleshooting.

## 17. Official References

- [Azure DevOps Documentation](https://learn.microsoft.com/en-us/azure/devops/)
- [Azure Pipelines Documentation](https://learn.microsoft.com/en-us/azure/devops/pipelines/)
- [Azure Pipelines YAML Schema](https://learn.microsoft.com/en-us/azure/devops/pipelines/yaml-schema/)
- [Azure Repos Documentation](https://learn.microsoft.com/en-us/azure/devops/repos/)
- [Azure Repos Branch Policies](https://learn.microsoft.com/en-us/azure/devops/repos/git/branch-policies)
- [Azure Pipelines Service Connections](https://learn.microsoft.com/en-us/azure/devops/pipelines/library/service-endpoints)
- [Azure Resource Manager Service Connections](https://learn.microsoft.com/en-us/azure/devops/pipelines/library/connect-to-azure)
- [Azure Pipelines Approvals and Checks](https://learn.microsoft.com/en-us/azure/devops/pipelines/process/approvals)
- [Azure Pipelines Templates](https://learn.microsoft.com/en-us/azure/devops/pipelines/process/templates)
- [Azure Pipelines Environments](https://learn.microsoft.com/en-us/azure/devops/pipelines/process/environments)
- [Azure Pipelines Agents](https://learn.microsoft.com/en-us/azure/devops/pipelines/agents/agents)
- [Azure Artifacts Documentation](https://learn.microsoft.com/en-us/azure/devops/artifacts/)
- [Azure Container Registry Documentation](https://learn.microsoft.com/en-us/azure/container-registry/)
- [Azure App Service Documentation](https://learn.microsoft.com/en-us/azure/app-service/)
- [Azure App Service Custom Containers](https://learn.microsoft.com/en-us/azure/app-service/configure-custom-container)
- [Azure App Service Deployment Slots](https://learn.microsoft.com/en-us/azure/app-service/deploy-staging-slots)
- [Azure App Service Health Check](https://learn.microsoft.com/en-us/azure/app-service/monitor-instances-health-check)
- [Azure Managed Identities](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/)

---

<div align="center">

**Enterprise CI/CD with Azure DevOps**

Part of the DevOps Advanced Projects Repository

[Back to Main Repository](../README.md)

</div>
