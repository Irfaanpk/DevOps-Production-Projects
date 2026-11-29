# Docker Containerization and Registry Management

<div align="center">

![Docker](https://img.shields.io/badge/Docker-Containerization-2496ED?style=flat-square&logo=docker&logoColor=white)
![Docker Compose](https://img.shields.io/badge/Docker_Compose-Orchestration-2496ED?style=flat-square&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-Administration-FCC624?style=flat-square&logo=linux&logoColor=black)
![Nginx](https://img.shields.io/badge/NGINX-Reverse_Proxy-009639?style=flat-square&logo=nginx&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Python](https://img.shields.io/badge/Python-Application-3776AB?style=flat-square&logo=python&logoColor=white)
![Registry](https://img.shields.io/badge/Docker_Registry-Image_Management-0F172A?style=flat-square)
![Level](https://img.shields.io/badge/Level-Advanced-0F172A?style=flat-square)

**Production-oriented containerization, multi-container application deployment and private registry management using Docker.**

</div>

---

## 1. Project Overview

This project demonstrates the implementation of a production-oriented containerized application environment using Docker.

The implementation includes a three-tier application architecture consisting of an Nginx reverse proxy, a Python Flask backend and a PostgreSQL database.

The project covers advanced Docker image creation, multi-stage builds, BuildKit, container networking, persistent volumes, Docker Compose, resource isolation, health checks, container security, private registry deployment, TLS authentication, image versioning, registry maintenance and application recovery.

The entire application stack is deployed and managed using Docker without requiring Kubernetes or an external CI/CD platform.

## 2. Project Objectives

- Implement Docker Engine on Linux.
- Understand Docker architecture and container lifecycle.
- Create optimized Docker images.
- Implement multi-stage Docker builds.
- Configure Docker BuildKit and build caching.
- Implement non-root application containers.
- Configure Docker bridge networking.
- Implement network isolation between application tiers.
- Configure persistent Docker volumes.
- Implement bind mounts and temporary filesystems.
- Deploy multi-container applications using Docker Compose.
- Configure application and database health checks.
- Implement container resource limitations.
- Configure container restart policies.
- Implement container logging and log rotation.
- Configure Docker Compose secrets.
- Implement read-only container filesystems.
- Deploy a private Docker registry.
- Configure registry authentication.
- Implement TLS encryption for registry communication.
- Configure image tagging and version management.
- Implement multi-platform image builds.
- Manage registry image manifests and digests.
- Implement registry garbage collection.
- Configure database backup and recovery.
- Implement application upgrades and rollback.
- Troubleshoot container and registry failures.

## 3. Architecture

```mermaid
flowchart TD

    U[End User] -->|HTTP Port 8080| N[NGINX Reverse Proxy]

    subgraph DockerHost[Application Docker Host]

        subgraph Frontend[Frontend Network]

            N -->|Port 8000| A[Python Flask Application]

        end

        subgraph Backend[Internal Backend Network]

            A -->|Port 5432| D[PostgreSQL Database]

        end

        D --> V[(Persistent Database Volume)]

        A --> S[Application Secrets]

        D --> S

        D --> B[Database Backup]

    end

    subgraph RegistryHost[Private Registry Host]

        R[Docker Registry]

        T[TLS Certificate]

        H[Registry Authentication]

        RV[(Registry Storage Volume)]

        T --> R

        H --> R

        R --> RV

    end

    DEV[Developer] --> DF[Multi-Stage Dockerfile]

    DF --> BK[Docker BuildKit]

    BK -->|Authenticated Push| R

    R -->|Authenticated Pull| DockerHost
```

## 4. Technology Stack

| Technology | Purpose |
| :--- | :--- |
| Docker Engine | Container execution |
| Docker CLI | Container management |
| Docker Compose | Multi-container application management |
| Docker BuildKit | Optimized image builds |
| Docker Buildx | Multi-platform image builds |
| Docker Distribution Registry | Private image registry |
| Python Flask | Backend application |
| Gunicorn | Production application server |
| PostgreSQL | Relational database |
| Nginx | Reverse proxy |
| OpenSSL | TLS certificate management |
| Apache Utilities | Registry password authentication |
| Docker Networks | Container communication and isolation |
| Docker Volumes | Persistent storage |
| Bash | Administration and automation |
| Ubuntu Server | Container host operating system |

## 5. Lab Environment

| Component | Configuration |
| :--- | :--- |
| Operating System | Ubuntu Server 24.04 LTS |
| Application Host | docker-app-01 |
| Registry Host | docker-registry-01 |
| Application Host CPU | 2 vCPU |
| Application Host Memory | 4 GB |
| Registry Host CPU | 2 vCPU |
| Registry Host Memory | 2 GB |
| Application Host Storage | 30 GB |
| Registry Host Storage | 30 GB |
| Application Host IP | 192.168.56.10 |
| Registry Host IP | 192.168.56.20 |
| Registry Hostname | registry.devops.test |
| Registry Port | 5000 |
| Public Application Port | 8080 |
| Backend Application Port | 8000 |
| PostgreSQL Port | 5432 |

The IP addresses are examples. Replace them with the actual private IP addresses of your virtual machines.

Both virtual machines can be deployed locally using VirtualBox, VMware or another virtualization platform.

A single Linux VM can also be used for a resource-constrained lab, but two separate hosts provide a more realistic registry deployment architecture.

## 6. Prerequisites

- Basic Linux administration knowledge.
- Basic Docker commands.
- Understanding of TCP/IP networking.
- Understanding of application ports.
- Basic Python knowledge.
- Basic database knowledge.
- Internet connectivity for downloading container images.
- Administrative access to both Linux hosts.

> [!NOTE]
> This project can be implemented entirely on local virtual machines without purchasing cloud infrastructure.

---

## 7. Implementation

## Step 1 — Prepare the Linux Hosts

On the application host:

```bash
sudo hostnamectl set-hostname docker-app-01
```

On the registry host:

```bash
sudo hostnamectl set-hostname docker-registry-01
```

Execute the following commands on both hosts.

```bash
sudo apt update

sudo apt upgrade -y

sudo apt install -y \
    ca-certificates \
    curl \
    git \
    jq \
    openssl \
    apache2-utils \
    tree \
    dnsutils \
    ufw
```

Verify the operating system.

```bash
cat /etc/os-release
```

Verify network connectivity.

```bash
ip addr

ip route
```

## Step 2 — Install Docker Engine

Execute on both hosts.

Create the Docker repository key directory.

```bash
sudo install -m 0755 -d /etc/apt/keyrings
```

Download the Docker repository signing key.

```bash
sudo curl -fsSL \
    https://download.docker.com/linux/ubuntu/gpg \
    -o /etc/apt/keyrings/docker.asc
```

```bash
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

Configure the Docker APT repository.

```bash
echo \
  "deb [arch=$(dpkg --print-architecture) \
  signed-by=/etc/apt/keyrings/docker.asc] \
  https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" \
  | sudo tee /etc/apt/sources.list.d/docker.list
```

Install Docker Engine and its required plugins.

```bash
sudo apt update

sudo apt install -y \
    docker-ce \
    docker-ce-cli \
    containerd.io \
    docker-buildx-plugin \
    docker-compose-plugin
```

Enable Docker.

```bash
sudo systemctl enable --now docker
```

Verify installation.

```bash
sudo docker version

sudo docker info

sudo docker compose version

sudo docker buildx version
```

Test Docker.

```bash
sudo docker run --rm hello-world
```

## Step 3 — Configure Docker User Permissions

Add the current user to the Docker group.

```bash
sudo usermod -aG docker "$USER"
```

Log out and log in again.

Alternatively:

```bash
newgrp docker
```

Verify access.

```bash
docker ps
```

> [!WARNING]
> Docker group membership provides root-equivalent access to the host. Grant this permission only to trusted administrators.

## Step 4 — Configure Docker Daemon Settings

Create or update:

```text
/etc/docker/daemon.json
```

For a dedicated lab host, use the following configuration.

```json
{
    "log-driver": "json-file",
    "log-opts": {
        "max-size": "10m",
        "max-file": "3"
    },
    "live-restore": true
}
```

If an existing configuration is present, merge the settings instead of overwriting it.

Validate the configuration.

```bash
sudo dockerd \
    --validate \
    --config-file=/etc/docker/daemon.json
```

Restart Docker.

```bash
sudo systemctl restart docker
```

Verify the configuration.

```bash
docker info --format '{{.LoggingDriver}}'
```

```bash
docker info --format '{{.LiveRestoreEnabled}}'
```

The configuration enables:

- Container log rotation.
- Maximum log file size.
- Limited log file retention.
- Live restore during supported Docker daemon interruptions.

Existing containers may need to be recreated to inherit new logging settings.

## Step 5 — Create the Project Directory

Execute on the application host.

```bash
mkdir -p ~/docker-enterprise-project

cd ~/docker-enterprise-project
```

Create the required directories.

```bash
mkdir -p app

mkdir -p nginx

mkdir -p database

mkdir -p scripts

mkdir -p secrets

mkdir -p backups

mkdir -p documentation

mkdir -p screenshots
```

Verify the structure.

```bash
tree
```

## Step 6 — Create the Backend Application

Create:

```text
app/app.py
```

```python
import os

import psycopg
from flask import Flask, jsonify, request

app = Flask(__name__)


def get_db_connection():

    with open(
        os.getenv(
            "DB_PASSWORD_FILE",
            "/run/secrets/db_password"
        ),
        encoding="utf-8"
    ) as password_file:

        password = password_file.read().strip()

    return psycopg.connect(
        host=os.getenv("DB_HOST", "database"),
        port=os.getenv("DB_PORT", "5432"),
        dbname=os.getenv("DB_NAME", "enterprise"),
        user=os.getenv("DB_USER", "appuser"),
        password=password,
        connect_timeout=5
    )


@app.get("/")
def home():

    return jsonify({
        "application": "Docker Enterprise Application",
        "version": os.getenv("APP_VERSION", "development"),
        "environment": os.getenv("APP_ENV", "development")
    })


@app.get("/health")
def health():

    try:

        with get_db_connection() as connection:

            with connection.cursor() as cursor:

                cursor.execute("SELECT 1")

        return jsonify({
            "status": "healthy",
            "database": "connected"
        }), 200

    except Exception:

        app.logger.exception("Database health check failed")

        return jsonify({
            "status": "unhealthy",
            "database": "disconnected"
        }), 503


@app.get("/users")
def get_users():

    with get_db_connection() as connection:

        with connection.cursor() as cursor:

            cursor.execute(
                "SELECT id, name, email FROM users ORDER BY id"
            )

            users = cursor.fetchall()

    return jsonify([
        {
            "id": user[0],
            "name": user[1],
            "email": user[2]
        }
        for user in users
    ])


@app.post("/users")
def create_user():

    data = request.get_json(silent=True)

    if not isinstance(data, dict):

        return jsonify({
            "error": "Invalid JSON request"
        }), 400

    name = data.get("name")
    email = data.get("email")

    if (
        not isinstance(name, str)
        or not isinstance(email, str)
        or not name.strip()
        or not email.strip()
        or len(name) > 100
        or len(email) > 150
    ):

        return jsonify({
            "error": "Valid name and email are required"
        }), 400

    try:

        with get_db_connection() as connection:

            with connection.cursor() as cursor:

                cursor.execute(
                    """
                    INSERT INTO users (name, email)
                    VALUES (%s, %s)
                    RETURNING id
                    """,
                    (name, email)
                )

                user_id = cursor.fetchone()[0]

    except psycopg.errors.UniqueViolation:

        return jsonify({
            "error": "Email already exists"
        }), 409

    return jsonify({
        "message": "User created successfully",
        "id": user_id
    }), 201
```

The application provides the following endpoints.

| Endpoint | Method | Purpose |
| :--- | :--- | :--- |
| / | GET | Application information |
| /health | GET | Application and database health |
| /users | GET | Retrieve database records |
| /users | POST | Insert database records |

The application uses parameterized SQL queries to avoid direct SQL string interpolation.

This is a demonstration application. Authentication and authorization must be implemented before exposing the user endpoints publicly.

## Step 7 — Configure Application Dependencies

Create:

```text
app/requirements.txt
```

```text
Flask==3.1.2
gunicorn==23.0.0
psycopg[binary]==3.2.10
```

These are example pinned dependency versions.

Review supported security-patched versions before production deployment.

## Step 8 — Create the Database Initialization Script

Create:

```text
database/init.sql
```

```sql
CREATE TABLE IF NOT EXISTS users (

    id SERIAL PRIMARY KEY,

    name VARCHAR(100) NOT NULL,

    email VARCHAR(150) UNIQUE NOT NULL

);

INSERT INTO users (name, email)

VALUES

    ('DevOps Engineer', 'devops@example.com'),

    ('Cloud Engineer', 'cloud@example.com'),

    ('Platform Engineer', 'platform@example.com')

ON CONFLICT (email) DO NOTHING;
```

The PostgreSQL container executes initialization scripts when the database data directory is initialized for the first time.

These scripts do not automatically execute every time the container restarts.

## Step 9 — Create a Standard Dockerfile

Create:

```text
app/Dockerfile.single
```

```dockerfile
FROM python:3.12

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir \
    -r requirements.txt

COPY app.py .

EXPOSE 8000

CMD ["gunicorn", "--bind", "0.0.0.0:8000", "app:app"]
```

Build the standard image.

```bash
docker build \
    -f app/Dockerfile.single \
    -t enterprise-app:single-stage \
    app/
```

Inspect the image size.

```bash
docker images enterprise-app
```

Inspect the image layers.

```bash
docker history enterprise-app:single-stage
```

This image will be used as the baseline for comparing optimized multi-stage builds.

## Step 10 — Implement a Multi-Stage Dockerfile

Create:

```text
app/Dockerfile
```

```dockerfile
# syntax=docker/dockerfile:1

FROM python:3.12-slim AS builder

WORKDIR /build

RUN python -m venv /opt/venv

ENV PATH="/opt/venv/bin:$PATH"

COPY requirements.txt .

RUN --mount=type=cache,target=/root/.cache/pip \
    pip install -r requirements.txt


FROM python:3.12-slim AS runtime

ARG APP_VERSION=development

ENV APP_VERSION=${APP_VERSION}

ENV PYTHONUNBUFFERED=1

ENV PYTHONDONTWRITEBYTECODE=1

ENV PATH="/opt/venv/bin:$PATH"

WORKDIR /app

RUN groupadd --gid 10001 appgroup && \
    useradd \
    --uid 10001 \
    --gid appgroup \
    --no-create-home \
    --shell /usr/sbin/nologin \
    appuser

COPY --from=builder /opt/venv /opt/venv

COPY --chown=appuser:appgroup app.py .

USER 10001:10001

EXPOSE 8000

HEALTHCHECK --interval=30s \
    --timeout=10s \
    --start-period=30s \
    --retries=3 \
    CMD python -c "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/health', timeout=8)"

CMD ["gunicorn", \
     "--bind", "0.0.0.0:8000", \
     "--workers", "2", \
     "--access-logfile", "-", \
     "--error-logfile", "-", \
     "--worker-tmp-dir", "/tmp", \
     "app:app"]
```

### Multi-Stage Build Architecture

```mermaid
flowchart LR

    A[Python Base Image] --> B[Builder Stage]

    B --> C[Install Dependencies]

    C --> D[Python Virtual Environment]

    D --> E[Runtime Stage]

    F[Minimal Python Image] --> E

    E --> G[Copy Required Dependencies]

    G --> H[Copy Application]

    H --> I[Non-Root Runtime Image]
```

The multi-stage Dockerfile provides:

- Smaller runtime base image.
- Separation of build and runtime environments.
- Dependency caching.
- Non-root application execution.
- Application version metadata.
- Container health checks.
- Standard output and error logging.

## Step 11 — Configure Docker Ignore Rules

Create:

```text
app/.dockerignore
```

```text
.git
__pycache__
*.pyc
.venv
.env
*.log
.pytest_cache
.ruff_cache
Dockerfile.single
```

The `.dockerignore` file reduces unnecessary build context and prevents unwanted files from being included in the image build.

## Step 12 — Build and Compare Docker Images

Build the optimized image.

```bash
docker build \
    --build-arg APP_VERSION=1.0.0 \
    -t enterprise-app:1.0.0 \
    app/
```

Compare both images.

```bash
docker images enterprise-app
```

Inspect image sizes in bytes.

```bash
docker image inspect \
    enterprise-app:single-stage \
    --format '{{.Size}}'
```

```bash
docker image inspect \
    enterprise-app:1.0.0 \
    --format '{{.Size}}'
```

Compare image layers.

```bash
docker history enterprise-app:single-stage
```

```bash
docker history enterprise-app:1.0.0
```

Document the following results.

| Metric | Standard Image | Optimized Image |
| :--- | :--- | :--- |
| Image Size | Record result | Record result |
| Build Duration | Record result | Record result |
| Runtime User | Root | Non-root |
| Build Stages | Single | Multiple |
| Dependency Cache | Not configured | BuildKit cache |

Actual image sizes and build durations depend on the selected base images, dependencies and host environment.

## Step 13 — Configure Docker BuildKit

Verify the available builders.

```bash
docker buildx ls
```

Create a dedicated builder.

```bash
docker buildx create \
    --name enterprise-builder \
    --driver docker-container \
    --use
```

Initialize the builder.

```bash
docker buildx inspect --bootstrap
```

Build the application.

```bash
docker buildx build \
    --builder enterprise-builder \
    --build-arg APP_VERSION=1.0.0 \
    --tag enterprise-app:1.0.0 \
    --progress plain \
    --load \
    app/
```

Repeat the build.

```bash
docker buildx build \
    --builder enterprise-builder \
    --build-arg APP_VERSION=1.0.0 \
    --tag enterprise-app:1.0.0 \
    --progress plain \
    --load \
    app/
```

Observe the cached build steps.

Expected output includes:

```text
CACHED
```

BuildKit improves image build efficiency by reusing unchanged build layers and configured cache mounts.

## Step 14 — Create Docker Networks

Create the frontend network.

```bash
docker network create \
    --driver bridge \
    enterprise-frontend
```

Create an isolated backend network.

```bash
docker network create \
    --driver bridge \
    --internal \
    enterprise-backend
```

Verify the networks.

```bash
docker network ls
```

Inspect the frontend network.

```bash
docker network inspect enterprise-frontend
```

Inspect the backend network.

```bash
docker network inspect enterprise-backend
```

### Network Design

| Container | Frontend Network | Backend Network |
| :--- | :--- | :--- |
| Nginx | Connected | Not connected |
| Application | Connected | Connected |
| PostgreSQL | Not connected | Connected |

The backend network is internal.

The PostgreSQL container is not directly exposed to the host or external network.

The application container communicates with PostgreSQL through the backend network and with Nginx through the frontend network.

## Step 15 — Create Persistent Docker Volumes

Create the PostgreSQL data volume.

```bash
docker volume create enterprise-db-data
```

Create a separate registry volume later on the registry host.

Verify the database volume.

```bash
docker volume ls
```

```bash
docker volume inspect enterprise-db-data
```

Docker volumes allow application data to remain available independently of the container lifecycle.

### Storage Comparison

| Storage Type | Purpose |
| :--- | :--- |
| Named Volume | Persistent application data |
| Bind Mount | Host configuration files |
| tmpfs | Temporary in-memory filesystem |
| Container Writable Layer | Temporary container-specific changes |

## Step 16 — Configure Application Secrets

Generate a strong database password.

```bash
umask 077

openssl rand -hex 32 > secrets/db_password.txt
```

Restrict file permissions.

```bash
chmod 600 secrets/db_password.txt
```

The application runs with UID 10001.

For this local Compose lab, allow the application user to read the mounted secret through its numeric ownership.

```bash
sudo chown 10001:10001 secrets/db_password.txt
```

The PostgreSQL initialization process reads the secret during container startup.

Do not commit the secret file into Git.

Docker Compose file-based secrets are mounted as files inside containers.

They are not equivalent to an encrypted enterprise secrets management platform.

## Step 17 — Configure the Nginx Reverse Proxy

Create:

```text
nginx/default.conf
```

```nginx
server {

    listen 8080;

    server_name _;

    server_tokens off;

    client_max_body_size 1m;

    location / {

        proxy_pass http://application:8000;

        proxy_http_version 1.1;

        proxy_set_header Host $host;

        proxy_set_header X-Real-IP $remote_addr;

        proxy_set_header X-Forwarded-For
                         $proxy_add_x_forwarded_for;

        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_connect_timeout 10s;

        proxy_read_timeout 30s;

    }

}
```

Nginx receives requests from users and forwards them to the backend application.

The backend application is not directly exposed through a host port.

## Step 18 — Create the Docker Compose Configuration

Create:

```text
compose.yaml
```

```yaml
name: enterprise-container-platform

services:

  nginx:

    image: nginx:stable-alpine

    ports:
      - "8080:8080"

    volumes:
      - ./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro

    networks:
      - frontend

    depends_on:

      application:

        condition: service_healthy

    restart: unless-stopped

    mem_limit: 128m

    cpus: 0.25

    healthcheck:

      test:
        - CMD-SHELL
        - wget -qO- http://127.0.0.1:8080/health || exit 1

      interval: 30s

      timeout: 10s

      retries: 3


  application:

    image: ${APP_IMAGE:-enterprise-app:1.0.0}

    environment:

      APP_ENV: production

      DB_HOST: database

      DB_PORT: "5432"

      DB_NAME: enterprise

      DB_USER: appuser

      DB_PASSWORD_FILE: /run/secrets/db_password

    secrets:
      - db_password

    networks:
      - frontend
      - backend

    depends_on:

      database:

        condition: service_healthy

    restart: unless-stopped

    read_only: true

    tmpfs:
      - /tmp:size=64m,mode=1777

    security_opt:
      - no-new-privileges:true

    cap_drop:
      - ALL

    mem_limit: 512m

    cpus: 0.50

    pids_limit: 100

    stop_grace_period: 30s


  database:

    image: postgres:16-alpine

    environment:

      POSTGRES_DB: enterprise

      POSTGRES_USER: appuser

      POSTGRES_PASSWORD_FILE: /run/secrets/db_password

    secrets:
      - db_password

    volumes:

      - database-data:/var/lib/postgresql/data

      - ./database/init.sql:/docker-entrypoint-initdb.d/01-init.sql:ro

    networks:
      - backend

    restart: unless-stopped

    mem_limit: 768m

    cpus: 0.75

    healthcheck:

      test:
        - CMD-SHELL
        - pg_isready -U appuser -d enterprise

      interval: 10s

      timeout: 5s

      retries: 5

      start_period: 30s


networks:

  frontend:

    external: true

    name: enterprise-frontend

  backend:

    external: true

    name: enterprise-backend


volumes:

  database-data:

    external: true

    name: enterprise-db-data


secrets:

  db_password:

    file: ./secrets/db_password.txt
```

> [!NOTE]
> For simplicity, the initial PostgreSQL user is also the application user. In a production environment, use a separate database administrator and a restricted application role with only the required database privileges.

## Step 19 — Validate and Deploy the Application

Validate the Compose configuration.

```bash
docker compose config --quiet
```

Download the required public images.

```bash
docker compose pull nginx database
```

Start the application stack.

```bash
docker compose up -d --wait
```

Verify the services.

```bash
docker compose ps
```

```bash
docker ps
```

Review application logs.

```bash
docker compose logs
```

Expected service status:

```text
nginx         running (healthy)

application   running (healthy)

database      running (healthy)
```

## Step 20 — Validate Application Functionality

Access the application.

```bash
curl http://localhost:8080/
```

Expected response:

```json
{
    "application": "Docker Enterprise Application",
    "environment": "production",
    "version": "1.0.0"
}
```

Validate application health.

```bash
curl http://localhost:8080/health
```

Expected response:

```json
{
    "status": "healthy",
    "database": "connected"
}
```

Retrieve database records.

```bash
curl http://localhost:8080/users
```

Create a new user.

```bash
curl -X POST \
    http://localhost:8080/users \
    -H "Content-Type: application/json" \
    -d '{
        "name": "Site Reliability Engineer",
        "email": "sre@example.com"
    }'
```

Retrieve the updated records.

```bash
curl http://localhost:8080/users
```

Open the application from a browser.

```text
http://APPLICATION_HOST_IP:8080
```

## Step 21 — Validate Container Networking

Inspect the frontend network.

```bash
docker network inspect enterprise-frontend
```

Inspect the backend network.

```bash
docker network inspect enterprise-backend
```

Validate application-to-database DNS resolution.

```bash
docker compose exec application \
    python -c "import socket; print(socket.gethostbyname('database'))"
```

Validate database port connectivity.

```bash
docker compose exec application \
    python -c "import socket; socket.create_connection(('database', 5432), 5); print('Connection successful')"
```

Validate Nginx-to-application communication.

```bash
docker compose exec nginx \
    wget -qO- http://application:8000/health
```

Attempt database DNS resolution from Nginx.

```bash
docker compose exec nginx \
    nslookup database
```

Expected result:

```text
Database hostname cannot be resolved
```

Nginx is not connected to the backend network.

Verify published ports.

```bash
docker compose ps
```

Only the Nginx service should publish a host port.

## Step 22 — Validate Persistent Database Storage

Retrieve existing users.

```bash
curl http://localhost:8080/users
```

Remove the database container.

```bash
docker compose stop database

docker compose rm -f database
```

Recreate the database container.

```bash
docker compose up -d --wait
```

Retrieve the users again.

```bash
curl http://localhost:8080/users
```

The database records should remain available because PostgreSQL data is stored in the external named volume.

> [!WARNING]
> Removing the persistent database volume permanently deletes its stored data unless a valid backup is available.

## Step 23 — Validate Container Resource Limits

Monitor resource utilization.

```bash
docker stats
```

Inspect the application resource limits.

```bash
APP_CONTAINER=$(docker compose ps -q application)
```

```bash
docker inspect "$APP_CONTAINER" \
    --format 'Memory: {{.HostConfig.Memory}}'
```

```bash
docker inspect "$APP_CONTAINER" \
    --format 'CPU: {{.HostConfig.NanoCpus}}'
```

```bash
docker inspect "$APP_CONTAINER" \
    --format 'PID Limit: {{.HostConfig.PidsLimit}}'
```

Resource configuration:

| Service | Memory Limit | CPU Limit |
| :--- | :--- | :--- |
| Nginx | 128 MB | 0.25 CPU |
| Application | 512 MB | 0.50 CPU |
| PostgreSQL | 768 MB | 0.75 CPU |

Resource limits prevent individual containers from consuming unrestricted host resources.

## Step 24 — Validate Container Security Configuration

Verify the application runtime user.

```bash
docker compose exec application id
```

Expected result:

```text
uid=10001(appuser) gid=10001(appgroup)
```

Verify the read-only filesystem.

```bash
docker compose exec application \
    touch /app/test.txt
```

Expected result:

```text
Read-only file system
```

Validate temporary filesystem access.

```bash
docker compose exec application \
    touch /tmp/test.txt
```

Inspect dropped Linux capabilities.

```bash
docker inspect "$APP_CONTAINER" \
    --format '{{json .HostConfig.CapDrop}}'
```

Expected result:

```json
["ALL"]
```

Inspect security options.

```bash
docker inspect "$APP_CONTAINER" \
    --format '{{json .HostConfig.SecurityOpt}}'
```

The application container uses:

- Non-root execution.
- Read-only root filesystem.
- Temporary writable storage.
- Dropped Linux capabilities.
- No-new-privileges configuration.
- CPU and memory limitations.
- Process count restrictions.

## Step 25 — Validate Health Checks and Restart Policies

Inspect application health.

```bash
docker inspect "$APP_CONTAINER" \
    --format '{{json .State.Health}}' | jq
```

Inspect the restart policy.

```bash
docker inspect "$APP_CONTAINER" \
    --format '{{json .HostConfig.RestartPolicy}}'
```

Stop PostgreSQL.

```bash
docker compose stop database
```

Validate the application.

```bash
curl -i http://localhost:8080/health
```

Expected result:

```text
HTTP/1.1 503 Service Unavailable
```

Restore PostgreSQL.

```bash
docker compose start database
```

Wait until PostgreSQL becomes healthy.

```bash
docker compose ps
```

Validate the application again.

```bash
curl http://localhost:8080/health
```

> [!IMPORTANT]
> Docker health checks report container health status. A restart policy does not automatically restart a container solely because it becomes unhealthy. Restart policies respond to container termination.

## Step 26 — Prepare the Private Registry Host

Execute the following steps on docker-registry-01.

Create the registry directory.

```bash
mkdir -p ~/private-registry

cd ~/private-registry
```

Create configuration directories.

```bash
mkdir -p auth

mkdir -p certs

mkdir -p config
```

Create the persistent registry volume.

```bash
docker volume create enterprise-registry-data
```

Configure hostname resolution on both Docker hosts.

```bash
sudo nano /etc/hosts
```

Add:

```text
192.168.56.20 registry.devops.test
```

Verify resolution.

```bash
getent hosts registry.devops.test
```

Replace the example IP address with the actual registry host IP address.

## Step 27 — Generate Registry TLS Certificates

Create a private certificate authority.

```bash
openssl genrsa \
    -out certs/ca.key \
    4096
```

Generate the CA certificate.

```bash
openssl req \
    -x509 \
    -new \
    -nodes \
    -key certs/ca.key \
    -sha256 \
    -days 365 \
    -subj "/CN=DevOps Lab Root CA" \
    -out certs/ca.crt
```

Generate the registry private key.

```bash
openssl genrsa \
    -out certs/registry.key \
    2048
```

Generate the certificate signing request.

```bash
openssl req \
    -new \
    -key certs/registry.key \
    -subj "/CN=registry.devops.test" \
    -out certs/registry.csr
```

Create:

```text
certs/registry.ext
```

```text
basicConstraints=critical,CA:FALSE

keyUsage=critical,digitalSignature,keyEncipherment

extendedKeyUsage=serverAuth

subjectAltName=DNS:registry.devops.test
```

Sign the registry certificate.

```bash
openssl x509 \
    -req \
    -in certs/registry.csr \
    -CA certs/ca.crt \
    -CAkey certs/ca.key \
    -CAcreateserial \
    -out certs/registry.crt \
    -days 365 \
    -sha256 \
    -extfile certs/registry.ext
```

Restrict private key permissions.

```bash
chmod 600 certs/*.key
```

Verify the certificate.

```bash
openssl verify \
    -CAfile certs/ca.crt \
    certs/registry.crt
```

Inspect the certificate.

```bash
openssl x509 \
    -in certs/registry.crt \
    -text \
    -noout
```

The private CA key must not be distributed to Docker clients.

Only the CA certificate is distributed.

## Step 28 — Configure Registry Authentication

Create an authenticated registry user.

```bash
htpasswd -Bc auth/htpasswd registryadmin
```

Enter a strong password when prompted.

The `-B` option uses bcrypt password hashing.

To create another user:

```bash
htpasswd -B auth/htpasswd developer01
```

Restrict authentication file permissions.

```bash
chmod 600 auth/htpasswd
```

The Docker Distribution registry uses the htpasswd file to authenticate clients.

Basic htpasswd authentication does not provide fine-grained repository-level authorization or separate push and pull roles.

For enterprise RBAC, use a registry platform such as Harbor or a managed cloud container registry.

## Step 29 — Create the Registry Configuration

Create:

```text
config/config.yml
```

```yaml
version: 0.1

log:

  level: info

storage:

  filesystem:

    rootdirectory: /var/lib/registry

  delete:

    enabled: true

http:

  addr: :5000

  tls:

    certificate: /certs/registry.crt

    key: /certs/registry.key

auth:

  htpasswd:

    realm: Enterprise Private Registry

    path: /auth/htpasswd
```

The configuration enables:

- HTTPS communication.
- Authenticated registry access.
- Persistent image storage.
- Image manifest deletion.
- Registry operation logging.

## Step 30 — Deploy the Private Docker Registry

Create:

```text
compose.yaml
```

Inside the private registry directory.

```yaml
name: enterprise-private-registry

services:

  registry:

    image: registry:3

    ports:
      - "5000:5000"

    volumes:

      - registry-data:/var/lib/registry

      - ./auth/htpasswd:/auth/htpasswd:ro

      - ./certs/registry.crt:/certs/registry.crt:ro

      - ./certs/registry.key:/certs/registry.key:ro

      - ./config/config.yml:/etc/distribution/config.yml:ro

    command:
      - /etc/distribution/config.yml

    restart: unless-stopped

    mem_limit: 512m

    cpus: 0.50


volumes:

  registry-data:

    external: true

    name: enterprise-registry-data
```

Validate the configuration.

```bash
docker compose config --quiet
```

Deploy the registry.

```bash
docker compose up -d
```

Verify the registry.

```bash
docker compose ps

docker compose logs registry
```

Test unauthenticated access.

```bash
curl \
    --cacert certs/ca.crt \
    -i \
    https://registry.devops.test:5000/v2/
```

Expected result:

```text
HTTP/1.1 401 Unauthorized
```

Test authenticated access.

```bash
curl \
    --cacert certs/ca.crt \
    -u registryadmin \
    https://registry.devops.test:5000/v2/
```

Enter the registry password when prompted.

Expected response:

```json
{}
```

## Step 31 — Configure Registry Network Access

Restrict registry access to authorized hosts using a network firewall or upstream security group.

Docker-published ports can bypass ordinary UFW input rules because Docker manages its own forwarding and NAT rules.

For Docker installations using the iptables firewall backend, restrict forwarded registry traffic through the DOCKER-USER chain.

Example for the dedicated registry host:

```bash
export APP_HOST_IP=192.168.56.10

export REGISTRY_HOST_IP=192.168.56.20
```

Allow established connections.

```bash
sudo iptables -I DOCKER-USER 1 \
    -m conntrack \
    --ctstate ESTABLISHED,RELATED \
    -j ACCEPT
```

Allow the application host.

```bash
sudo iptables -I DOCKER-USER 2 \
    -p tcp \
    -s "$APP_HOST_IP" \
    -m conntrack \
    --ctorigdst "$REGISTRY_HOST_IP" \
    --ctorigdstport 5000 \
    -j ACCEPT
```

Block other forwarded connections to the registry port.

```bash
sudo iptables -I DOCKER-USER 3 \
    -p tcp \
    -m conntrack \
    --ctorigdst "$REGISTRY_HOST_IP" \
    --ctorigdstport 5000 \
    -j DROP
```

Review the rules.

```bash
sudo iptables -L DOCKER-USER \
    -n -v --line-numbers
```

These rules are examples for a dedicated IPv4 lab host using Docker's iptables backend.

Review existing firewall rules before applying them.

Configure equivalent persistent firewall rules and IPv6 restrictions where applicable.

## Step 32 — Configure Docker Registry Certificate Trust

Copy the CA certificate from the registry host to the application host using SCP or another secure transfer method.

Example:

```bash
scp \
    YOUR_USER@192.168.56.20:~/private-registry/certs/ca.crt \
    /tmp/registry-ca.crt
```

Verify the certificate fingerprint against the registry host.

```bash
openssl x509 \
    -in /tmp/registry-ca.crt \
    -noout \
    -fingerprint \
    -sha256
```

Create the Docker registry certificate directory.

```bash
sudo mkdir -p \
    /etc/docker/certs.d/registry.devops.test:5000
```

Install the CA certificate.

```bash
sudo cp /tmp/registry-ca.crt \
    /etc/docker/certs.d/registry.devops.test:5000/ca.crt
```

Configure operating system certificate trust.

```bash
sudo cp /tmp/registry-ca.crt \
    /usr/local/share/ca-certificates/devops-registry-ca.crt
```

```bash
sudo update-ca-certificates
```

Restart Docker if required.

```bash
sudo systemctl restart docker
```

Validate HTTPS connectivity.

```bash
curl -i \
    https://registry.devops.test:5000/v2/
```

Expected result:

```text
HTTP/1.1 401 Unauthorized
```

The connection is encrypted and trusted, but authentication is required.

Do not configure the registry as an insecure registry.

## Step 33 — Authenticate with the Private Registry

Execute on the application host.

```bash
docker login registry.devops.test:5000
```

Enter:

```text
Username: registryadmin

Password: YOUR_REGISTRY_PASSWORD
```

Expected result:

```text
Login Succeeded
```

Docker stores registry authentication information using its configured credential storage mechanism.

Configure a supported credential helper for production environments.

## Step 34 — Tag and Push Application Images

Tag the application image.

```bash
docker tag \
    enterprise-app:1.0.0 \
    registry.devops.test:5000/enterprise-app:1.0.0
```

Push the image.

```bash
docker push \
    registry.devops.test:5000/enterprise-app:1.0.0
```

List registry repositories.

```bash
curl -u registryadmin \
    https://registry.devops.test:5000/v2/_catalog
```

Expected response:

```json
{
    "repositories": [
        "enterprise-app"
    ]
}
```

List available image tags.

```bash
curl -u registryadmin \
    https://registry.devops.test:5000/v2/enterprise-app/tags/list
```

Expected response:

```json
{
    "name": "enterprise-app",
    "tags": [
        "1.0.0"
    ]
}
```

## Step 35 — Pull and Validate Registry Images

Remove the local registry-tagged image reference.

```bash
docker image rm \
    registry.devops.test:5000/enterprise-app:1.0.0
```

Pull the image from the registry.

```bash
docker pull \
    registry.devops.test:5000/enterprise-app:1.0.0
```

Inspect the downloaded image.

```bash
docker image inspect \
    registry.devops.test:5000/enterprise-app:1.0.0
```

Retrieve the image digest.

```bash
docker image inspect \
    registry.devops.test:5000/enterprise-app:1.0.0 \
    --format '{{json .RepoDigests}}'
```

### Image Tag vs Image Digest

| Feature | Image Tag | Image Digest |
| :--- | :--- | :--- |
| Example | 1.0.0 | sha256:... |
| Human Readable | Yes | No |
| Mutable | Usually yes | No |
| Content Identification | Indirect | Content-based |
| Deployment Consistency | Depends on tag management | Exact image reference |

A digest identifies specific image content and provides stronger deployment consistency than a mutable tag.

## Step 36 — Deploy the Application from the Private Registry

Create:

```text
.env
```

```dotenv
APP_IMAGE=registry.devops.test:5000/enterprise-app:1.0.0
```

Pull the application image.

```bash
docker compose pull application
```

Recreate the application service.

```bash
docker compose up -d \
    --no-deps \
    --force-recreate \
    --wait \
    application
```

Restart Nginx to refresh its upstream container resolution.

```bash
docker compose restart nginx
```

Validate the application.

```bash
curl http://localhost:8080/
```

Verify the deployed image.

```bash
docker compose images
```

The application is now running using an image distributed through the private registry.

## Step 37 — Implement Image Version Management

Build a new application release.

```bash
docker build \
    --build-arg APP_VERSION=1.1.0 \
    -t registry.devops.test:5000/enterprise-app:1.1.0 \
    app/
```

Push the new release.

```bash
docker push \
    registry.devops.test:5000/enterprise-app:1.1.0
```

List available registry tags.

```bash
curl -u registryadmin \
    https://registry.devops.test:5000/v2/enterprise-app/tags/list
```

Expected response:

```json
{
    "name": "enterprise-app",
    "tags": [
        "1.0.0",
        "1.1.0"
    ]
}
```

Follow semantic versioning.

| Version | Purpose |
| :--- | :--- |
| 1.0.0 | Initial stable release |
| 1.0.1 | Backward-compatible bug fix |
| 1.1.0 | Backward-compatible feature |
| 2.0.0 | Breaking application change |

Avoid using the latest tag as the sole production deployment reference.

Docker Distribution does not enforce immutable tags by default.

## Step 38 — Implement Multi-Platform Image Builds

Inspect the Buildx builder.

```bash
docker buildx inspect \
    enterprise-builder \
    --bootstrap
```

Verify supported platforms.

For this lab, build for:

```text
linux/amd64

linux/arm64
```

If the builder does not support ARM64 execution, configure a native ARM64 builder or QEMU/binfmt support.

For an isolated Linux lab, QEMU support can be installed using:

```bash
docker run --privileged --rm \
    tonistiigi/binfmt \
    --install arm64
```

This modifies host-level binary format registrations and should only be executed on a trusted, dedicated lab host.

Create a BuildKit configuration file.

```text
buildkitd.toml
```

```toml
[registry."registry.devops.test:5000"]

  ca = [
    "/etc/docker/certs.d/registry.devops.test:5000/ca.crt"
  ]
```

Create a registry-aware builder.

```bash
docker buildx create \
    --name registry-builder \
    --driver docker-container \
    --buildkitd-config buildkitd.toml \
    --use
```

Initialize the builder.

```bash
docker buildx inspect --bootstrap
```

Build and push the multi-platform image.

```bash
docker buildx build \
    --platform linux/amd64,linux/arm64 \
    --build-arg APP_VERSION=1.2.0 \
    --tag registry.devops.test:5000/enterprise-app:1.2.0 \
    --push \
    app/
```

Inspect the image manifest.

```bash
docker buildx imagetools inspect \
    registry.devops.test:5000/enterprise-app:1.2.0
```

Verify that the image contains manifests for both target architectures.

If an ARM64 build fails, verify dependency availability and builder emulation support.

## Step 39 — Implement Application Upgrade and Rollback

Update the application image in `.env`.

```dotenv
APP_IMAGE=registry.devops.test:5000/enterprise-app:1.1.0
```

Deploy the new version.

```bash
docker compose pull application
```

```bash
docker compose up -d \
    --no-deps \
    --force-recreate \
    --wait \
    application
```

```bash
docker compose restart nginx
```

Validate the application version.

```bash
curl http://localhost:8080/
```

Expected response:

```json
{
    "application": "Docker Enterprise Application",
    "environment": "production",
    "version": "1.1.0"
}
```

Perform a rollback by updating `.env`.

```dotenv
APP_IMAGE=registry.devops.test:5000/enterprise-app:1.0.0
```

Redeploy the previous version.

```bash
docker compose pull application

docker compose up -d \
    --no-deps \
    --force-recreate \
    --wait \
    application

docker compose restart nginx
```

Validate the restored version.

```bash
curl http://localhost:8080/
```

This single-replica deployment method may cause brief downtime.

Database schema changes require a separate backward-compatible migration and rollback strategy.

## Step 40 — Implement Automated Deployment Validation

Create:

```text
scripts/health-check.sh
```

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

APP_URL="${1:-http://localhost:8080}"

EXPECTED_VERSION="${2:?Expected version is required}"

for attempt in $(seq 1 20); do

    echo "Health check attempt: $attempt"

    if HEALTH=$(curl -fsS \
        --max-time 10 \
        "$APP_URL/health") && \
       APP=$(curl -fsS \
        --max-time 10 \
        "$APP_URL/"); then

        if echo "$HEALTH" | \
            jq -e '.status == "healthy"' \
            > /dev/null && \
           echo "$APP" | \
            jq -e \
            --arg version "$EXPECTED_VERSION" \
            '.version == $version' \
            > /dev/null; then

            echo "Application validation successful"

            exit 0

        fi

    fi

    sleep 5

done

echo "Application validation failed"

exit 1
```

Make the script executable.

```bash
chmod +x scripts/health-check.sh
```

Execute the validation script.

```bash
./scripts/health-check.sh \
    http://localhost:8080 \
    1.0.0
```

## Step 41 — Implement Database Backup Automation

Create:

```text
scripts/backup-database.sh
```

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

PROJECT_DIR="$(cd "$(dirname "$0")/.." && pwd)"

cd "$PROJECT_DIR"

umask 077

BACKUP_DIR="$PROJECT_DIR/backups"

TIMESTAMP=$(date +%Y%m%d-%H%M%S)

BACKUP_FILE="$BACKUP_DIR/database-$TIMESTAMP.dump"

mkdir -p "$BACKUP_DIR"

trap 'rm -f "$BACKUP_FILE.partial"' EXIT

echo "Starting PostgreSQL backup"

docker compose exec -T database \
    pg_dump \
    -U appuser \
    -d enterprise \
    -Fc \
    > "$BACKUP_FILE.partial"

test -s "$BACKUP_FILE.partial"

mv "$BACKUP_FILE.partial" "$BACKUP_FILE"

(
    cd "$BACKUP_DIR"

    sha256sum "$(basename "$BACKUP_FILE")" \
        > "$(basename "$BACKUP_FILE").sha256"
)

find "$BACKUP_DIR" \
    -maxdepth 1 \
    -type f \
    \( -name 'database-*.dump' \
    -o -name 'database-*.dump.sha256' \) \
    -mtime +7 \
    -delete

echo "Backup completed: $BACKUP_FILE"
```

Make the script executable.

```bash
chmod +x scripts/backup-database.sh
```

Execute the backup.

```bash
./scripts/backup-database.sh
```

Verify backup files.

```bash
ls -lh backups/
```

The script implements:

- PostgreSQL logical backup.
- Timestamp-based backup naming.
- Temporary file handling.
- SHA256 checksum generation.
- Seven-day local retention.
- Restricted backup file permissions.

For production, copy backups to an encrypted, independently protected storage destination.

## Step 42 — Validate Database Backup and Restore

Identify the latest backup.

```bash
BACKUP_FILE=$(ls -t backups/database-*.dump | head -n 1)
```

Verify its checksum.

```bash
(
    cd backups

    sha256sum -c \
        "$(basename "$BACKUP_FILE").sha256"
)
```

Create an isolated recovery database.

```bash
docker compose exec -T database \
    createdb \
    -U appuser \
    enterprise_restore
```

Restore the backup.

```bash
docker compose exec -T database \
    pg_restore \
    --exit-on-error \
    -U appuser \
    -d enterprise_restore \
    < "$BACKUP_FILE"
```

Validate the restored data.

```bash
docker compose exec -T database \
    psql \
    -U appuser \
    -d enterprise_restore \
    -c "SELECT * FROM users;"
```

Compare the restored records with the original database.

Remove the temporary recovery database after successful validation.

```bash
docker compose exec -T database \
    dropdb \
    -U appuser \
    enterprise_restore
```

The original application database remains unchanged during the recovery test.

## Step 43 — Schedule Database Backups

Verify that cron is installed.

```bash
sudo apt install -y cron
```

Enable the cron service.

```bash
sudo systemctl enable --now cron
```

Edit the current user's crontab.

```bash
crontab -e
```

Add:

```cron
0 2 * * * /usr/bin/flock -n /tmp/enterprise-db-backup.lock /home/YOUR_USER/docker-enterprise-project/scripts/backup-database.sh >> /home/YOUR_USER/docker-enterprise-project/backups/backup.log 2>&1
```

Replace YOUR_USER with the actual Linux username.

The backup runs every day at 02:00 according to the host's local timezone.

Verify the scheduled task.

```bash
crontab -l
```

Configure appropriate log rotation for the backup log in long-running environments.

## Step 44 — Implement Registry Backup

Execute on the registry host.

Create a backup directory.

```bash
mkdir -p ~/registry-backups
```

Stop the registry to ensure a consistent filesystem backup.

```bash
cd ~/private-registry

docker compose stop registry
```

Back up the registry storage volume.

```bash
docker run --rm \
    -v enterprise-registry-data:/registry:ro \
    -v "$HOME/registry-backups:/backup" \
    alpine \
    tar -czf \
    /backup/registry-data-$(date +%Y%m%d-%H%M%S).tar.gz \
    -C /registry .
```

Restart the registry.

```bash
docker compose start registry
```

Verify the backup.

```bash
ls -lh ~/registry-backups/
```

Separately back up the registry configuration, authentication file and TLS material using encrypted storage.

The CA private key should be stored securely and separately.

## Step 45 — Validate Registry Recovery

Create a temporary recovery volume.

```bash
docker volume create registry-restore-test
```

Identify a registry backup archive.

```bash
BACKUP_NAME=$(basename \
    "$(ls -t ~/registry-backups/registry-data-*.tar.gz | head -n 1)")
```

Restore the backup into the recovery volume.

```bash
docker run --rm \
    -v registry-restore-test:/restore \
    -v "$HOME/registry-backups:/backup:ro" \
    alpine \
    tar -xzf "/backup/$BACKUP_NAME" \
    -C /restore
```

Start an isolated recovery registry.

```bash
docker run -d \
    --name registry-restore-test \
    -p 127.0.0.1:5001:5000 \
    -v registry-restore-test:/var/lib/registry \
    -v "$PWD/auth/htpasswd:/auth/htpasswd:ro" \
    -v "$PWD/certs/registry.crt:/certs/registry.crt:ro" \
    -v "$PWD/certs/registry.key:/certs/registry.key:ro" \
    -v "$PWD/config/config.yml:/etc/distribution/config.yml:ro" \
    registry:3 \
    /etc/distribution/config.yml
```

Validate the recovered registry.

```bash
curl \
    --resolve registry.devops.test:5001:127.0.0.1 \
    --cacert certs/ca.crt \
    -u registryadmin \
    https://registry.devops.test:5001/v2/_catalog
```

Validate the recovered application tags.

```bash
curl \
    --resolve registry.devops.test:5001:127.0.0.1 \
    --cacert certs/ca.crt \
    -u registryadmin \
    https://registry.devops.test:5001/v2/enterprise-app/tags/list
```

Remove the temporary recovery environment.

```bash
docker rm -f registry-restore-test

docker volume rm registry-restore-test
```

This validates registry data restoration and API access without modifying the original registry.

## Step 46 — Implement Registry Image Lifecycle Management

Create a disposable test image.

On the application host:

```bash
docker tag \
    enterprise-app:1.0.0 \
    registry.devops.test:5000/disposable-test:delete-me
```

Push the test image.

```bash
docker push \
    registry.devops.test:5000/disposable-test:delete-me
```

Retrieve the manifest digest.

```bash
DIGEST=$(curl -fsSI \
    -u registryadmin \
    -H "Accept: application/vnd.oci.image.manifest.v1+json, application/vnd.oci.image.index.v1+json, application/vnd.docker.distribution.manifest.v2+json, application/vnd.docker.distribution.manifest.list.v2+json" \
    https://registry.devops.test:5000/v2/disposable-test/manifests/delete-me \
    | awk 'tolower($1)=="docker-content-digest:" {print $2}' \
    | tr -d '\r')
```

Verify the digest.

```bash
echo "$DIGEST"
```

Ensure that the digest is not empty.

```bash
test -n "$DIGEST"
```

Delete the disposable image manifest.

```bash
curl -fsS \
    -u registryadmin \
    -X DELETE \
    "https://registry.devops.test:5000/v2/disposable-test/manifests/$DIGEST"
```

Verify the tag listing.

```bash
curl -u registryadmin \
    https://registry.devops.test:5000/v2/disposable-test/tags/list
```

Deleting a manifest does not immediately remove all associated image blobs from storage.

Unreferenced blobs are removed through registry garbage collection.

> [!WARNING]
> Manifest deletion can affect multiple tags referencing the same manifest within a repository. Never delete a manifest without checking active deployments and rollback dependencies.

## Step 47 — Implement Registry Garbage Collection

Execute on the registry host.

Create a fresh registry backup before performing garbage collection.

Stop the registry to prevent concurrent image uploads.

```bash
docker compose stop registry
```

Perform a garbage collection dry run.

```bash
docker compose run \
    --rm \
    --no-deps \
    --entrypoint registry \
    registry \
    garbage-collect \
    --dry-run \
    /etc/distribution/config.yml
```

Review the identified unreferenced blobs.

Execute garbage collection.

```bash
docker compose run \
    --rm \
    --no-deps \
    --entrypoint registry \
    registry \
    garbage-collect \
    /etc/distribution/config.yml
```

Restart the registry.

```bash
docker compose start registry
```

Verify the registry.

```bash
docker compose ps
```

From the application host, verify that retained application images can still be pulled.

```bash
docker pull \
    registry.devops.test:5000/enterprise-app:1.0.0
```

```bash
docker pull \
    registry.devops.test:5000/enterprise-app:1.1.0
```

Registry garbage collection should be performed during an approved maintenance window.

## Step 48 — Configure Container Logging and Monitoring

View logs for all application services.

```bash
docker compose logs
```

Follow application logs.

```bash
docker compose logs -f application
```

View the last 100 log entries.

```bash
docker compose logs --tail 100 nginx
```

View recent database logs.

```bash
docker compose logs --since 10m database
```

Monitor container resources.

```bash
docker stats --no-stream
```

Inspect running processes.

```bash
docker compose top
```

Review Docker events.

```bash
docker events --since 10m
```

Press Ctrl+C to stop event streaming.

Inspect Docker disk utilization.

```bash
docker system df -v
```

Inspect Docker daemon logs.

```bash
sudo journalctl -u docker \
    --since "30 minutes ago"
```

Advanced centralized monitoring using Prometheus, Grafana and dedicated logging platforms is covered in separate projects.

## Step 49 — Implement Docker Host Maintenance

List unused images.

```bash
docker images --filter dangling=true
```

Remove dangling images.

```bash
docker image prune
```

List stopped containers.

```bash
docker ps -a \
    --filter status=exited
```

Remove stopped containers when no longer required.

```bash
docker container prune
```

Inspect build cache usage.

```bash
docker buildx du
```

Remove unused build cache when required.

```bash
docker buildx prune
```

Review disk utilization.

```bash
docker system df
```

```bash
df -h
```

Avoid running destructive cleanup commands without reviewing the resources they will remove.

In particular, avoid unrestricted volume pruning on hosts containing persistent application data.

## Step 50 — Configure Git Repository Management

Create:

```text
.gitignore
```

```text
.env

secrets/

backups/

*.key

*.pem

*.csr

*.srl

*.log

*.dump

*.sha256

__pycache__/

*.pyc

.venv/

.pytest_cache/

registry/auth/

registry/certs/

registry-backups/
```

Create an example environment file.

```text
.env.example
```

```dotenv
APP_IMAGE=enterprise-app:1.0.0
```

Initialize the repository if required.

```bash
git init
```

Review tracked files.

```bash
git status
```

Add the project files.

```bash
git add .
```

Commit the implementation.

```bash
git commit -m "feat: implement enterprise Docker container platform"
```

Never commit registry passwords, database passwords, private TLS keys or database backups.

---

## 8. Failure Simulation and Troubleshooting

## Scenario 1 — Container Port Conflict

Start a temporary container using the existing application port.

```bash
docker run --rm \
    -p 8080:80 \
    nginx:stable-alpine
```

Expected result:

```text
Bind for 0.0.0.0:8080 failed:
port is already allocated
```

Identify the existing port usage.

```bash
docker ps
```

```bash
sudo ss -lntp | grep 8080
```

Use a different host port or stop the conflicting service.

## Scenario 2 — Container Network Failure

Disconnect the application from the backend network.

```bash
APP_CONTAINER=$(docker compose ps -q application)
```

```bash
docker network disconnect \
    enterprise-backend \
    "$APP_CONTAINER"
```

Validate the application.

```bash
curl -i http://localhost:8080/health
```

Expected result:

```text
HTTP/1.1 503 Service Unavailable
```

Restore the declared Compose network configuration.

```bash
docker compose up -d \
    --no-deps \
    --force-recreate \
    --wait \
    application
```

```bash
docker compose restart nginx
```

## Scenario 3 — Database Container Failure

Stop the database.

```bash
docker compose stop database
```

Review application health.

```bash
curl -i http://localhost:8080/health
```

Restore the database.

```bash
docker compose start database
```

Validate recovery.

```bash
curl http://localhost:8080/health
```

## Scenario 4 — Registry Authentication Failure

Log out from the registry.

```bash
docker logout registry.devops.test:5000
```

Attempt to pull an image.

```bash
docker pull \
    registry.devops.test:5000/enterprise-app:1.0.0
```

Expected result:

```text
Unauthorized: authentication required
```

Restore authentication.

```bash
docker login registry.devops.test:5000
```

## Scenario 5 — Registry Certificate Failure

From a disposable Docker client without the private CA certificate, attempt to access the registry.

Expected result:

```text
x509: certificate signed by unknown authority
```

Resolve the issue by installing the verified CA certificate in the appropriate Docker certificate directory.

Do not disable TLS verification.

## Scenario 6 — Incorrect Image Tag

Attempt to pull a nonexistent image version.

```bash
docker pull \
    registry.devops.test:5000/enterprise-app:99.0.0
```

Expected result:

```text
manifest unknown
```

Review the available image tags using the registry API.

## Scenario 7 — Container Memory Limit Failure

Create a disposable container with a restricted memory limit.

```bash
docker run \
    --name memory-limit-test \
    --memory=64m \
    --memory-swap=64m \
    python:3.12-slim \
    python -c "data = bytearray(200 * 1024 * 1024)"
```

Inspect the container state.

```bash
docker inspect memory-limit-test \
    --format '{{json .State}}' | jq
```

The container is expected to terminate because the requested memory allocation exceeds its configured limit.

Check the OOMKilled status and exit code.

Remove the test container.

```bash
docker rm memory-limit-test
```

## Scenario 8 — Read-Only Filesystem Failure

Attempt to write inside the application directory.

```bash
docker compose exec application \
    touch /app/failure-test.txt
```

Expected result:

```text
Read-only file system
```

Use an explicitly configured writable volume or temporary filesystem for required runtime writes.

## Scenario 9 — Application Version Rollback

Deploy application version 1.1.0.

Validate the version.

Redeploy application version 1.0.0.

Verify:

- Previous application version is restored.
- Database records remain available.
- Application health checks succeed.
- Registry images remain accessible.

## Scenario 10 — Registry Service Failure

Stop the registry on the registry host.

```bash
docker compose stop registry
```

Attempt to pull an image from the application host.

Expected result:

- Registry connection fails.
- Existing running application containers continue operating.
- New image pulls are unavailable.

Restore the registry.

```bash
docker compose start registry
```

Validate image pulls again.

---

## 9. Troubleshooting Reference

| Issue | Possible Cause | Resolution |
| :--- | :--- | :--- |
| Docker daemon unavailable | Docker service stopped | Check systemctl and journalctl |
| Permission denied | Docker socket permission | Verify authorized Docker group membership |
| Image build failure | Invalid Dockerfile | Review build output |
| COPY instruction failure | Incorrect build context | Verify file paths and build context |
| Dependency installation failure | Invalid package version | Review requirements.txt |
| Container exits immediately | Invalid startup command | Inspect container logs |
| Container unhealthy | Application or dependency failure | Inspect health check output |
| Port already allocated | Existing host port usage | Review published ports |
| Container DNS failure | Incorrect Docker network | Inspect network membership |
| Database connection failure | Database unavailable | Review database health and credentials |
| Data missing after recreation | Incorrect volume configuration | Verify persistent volume mounts |
| Secret permission denied | Incorrect file ownership | Verify mounted secret permissions |
| Container OOMKilled | Memory limit exceeded | Review application resource usage |
| Registry unauthorized | Invalid credentials | Authenticate using Docker login |
| Registry certificate error | Missing CA trust | Install the verified CA certificate |
| Registry connection refused | Registry unavailable | Check service and network firewall |
| Manifest unknown | Incorrect image tag | Review available registry tags |
| Multi-platform build failure | Unsupported architecture | Verify Buildx and emulation support |
| Nginx returns 502 | Backend unavailable or stale upstream IP | Check application and restart Nginx |
| Registry storage full | Unused image blobs | Review retention and garbage collection |
| Backup restore failure | Invalid or incomplete backup | Verify checksum and database compatibility |

---

## 10. Final Project Structure

```text
Docker Containerization and Registry Management/
│
├── README.md
├── compose.yaml
├── .gitignore
├── .env.example
├── buildkitd.toml
│
├── app/
│   ├── app.py
│   ├── requirements.txt
│   ├── Dockerfile
│   ├── Dockerfile.single
│   └── .dockerignore
│
├── nginx/
│   └── default.conf
│
├── database/
│   └── init.sql
│
├── registry/
│   ├── compose.yaml
│   └── config/
│       └── config.yml
│
├── scripts/
│   ├── health-check.sh
│   └── backup-database.sh
│
├── architecture/
│   └── architecture.png
│
├── documentation/
│   ├── docker-installation.md
│   ├── image-optimization.md
│   ├── docker-networking.md
│   ├── persistent-storage.md
│   ├── container-security.md
│   ├── private-registry.md
│   ├── tls-configuration.md
│   ├── backup-and-recovery.md
│   └── troubleshooting.md
│
└── screenshots/
    ├── docker-engine.png
    ├── image-size-comparison.png
    ├── buildkit-cache.png
    ├── docker-networks.png
    ├── docker-volumes.png
    ├── compose-services.png
    ├── application-response.png
    ├── database-records.png
    ├── container-health.png
    ├── resource-utilization.png
    ├── registry-authentication.png
    ├── registry-image-tags.png
    ├── multi-platform-build.png
    ├── application-rollback.png
    ├── database-recovery.png
    └── registry-garbage-collection.png
```

Copy the non-sensitive registry configuration files from the registry host into the project repository.

Architecture images, documentation and screenshots should be added after completing the implementation.

Secret files, private certificates and backups must remain outside version control.

## 11. Security Best Practices

- Use trusted container base images.
- Pin production images to verified digests.
- Regularly update application dependencies.
- Implement multi-stage image builds.
- Run application containers as non-root users.
- Avoid privileged application containers.
- Drop unnecessary Linux capabilities.
- Configure read-only root filesystems.
- Enable no-new-privileges.
- Configure CPU, memory and process limitations.
- Restrict Docker socket access.
- Implement frontend and backend network isolation.
- Avoid publishing database ports.
- Store sensitive configuration outside container images.
- Use dedicated database application roles.
- Implement private registry authentication.
- Encrypt registry communication using TLS.
- Protect private certificate authority keys.
- Restrict registry network access.
- Avoid insecure registry configurations.
- Use credential helpers.
- Configure container log rotation.
- Implement regular backup and recovery testing.
- Maintain image lifecycle policies.
- Avoid exposing the Docker daemon through an unauthenticated TCP socket.
- Regularly review container images for vulnerabilities.

## 12. Production Considerations

| Area | Recommended Improvement |
| :--- | :--- |
| Container Images | Digest pinning and signed images |
| Application Security | Authentication and authorization |
| Database Security | Dedicated least-privilege database roles |
| Application Availability | Multiple replicas and load balancing |
| Container Orchestration | Kubernetes or another orchestrator |
| Registry Management | Harbor or managed cloud registry |
| Registry Authorization | Repository-level RBAC |
| Registry Availability | Highly available registry infrastructure |
| TLS Certificates | Trusted CA and automated certificate renewal |
| Secrets Management | HashiCorp Vault or cloud secrets manager |
| Container Security | Vulnerability scanning and runtime protection |
| Infrastructure Automation | Terraform and Ansible |
| Software Delivery | Automated CI/CD pipelines |
| Observability | Prometheus, Grafana and centralized logging |
| Backup Storage | Encrypted off-host backup storage |
| Disaster Recovery | Tested recovery procedures |
| Network Security | Private networks and controlled access |
| Deployment Strategy | Rolling, blue-green or canary deployment |

Docker Swarm, Kubernetes, advanced DevSecOps, CI/CD, GitOps and centralized observability are intentionally excluded from the main implementation because they are covered in dedicated projects.

## 13. Final Validation Checklist

- [ ] Linux application host configured.
- [ ] Linux registry host configured.
- [ ] Docker Engine installed.
- [ ] Docker Compose installed.
- [ ] Docker Buildx installed.
- [ ] Docker daemon logging configured.
- [ ] Python application implemented.
- [ ] PostgreSQL initialization script created.
- [ ] Standard Dockerfile created.
- [ ] Multi-stage Dockerfile implemented.
- [ ] Image optimization validated.
- [ ] BuildKit caching validated.
- [ ] Frontend network created.
- [ ] Internal backend network created.
- [ ] Persistent database volume configured.
- [ ] Docker Compose secrets configured.
- [ ] Nginx reverse proxy configured.
- [ ] Multi-container application deployed.
- [ ] Application endpoints validated.
- [ ] Database communication validated.
- [ ] Network isolation validated.
- [ ] Persistent storage validated.
- [ ] Resource limitations configured.
- [ ] Non-root execution validated.
- [ ] Read-only filesystem validated.
- [ ] Container health checks configured.
- [ ] Container restart policies configured.
- [ ] Private Docker registry deployed.
- [ ] Registry TLS certificates configured.
- [ ] Registry authentication configured.
- [ ] Registry network access restricted.
- [ ] Docker registry certificate trust configured.
- [ ] Application image pushed to registry.
- [ ] Application image pulled from registry.
- [ ] Registry-based deployment validated.
- [ ] Image version management implemented.
- [ ] Multi-platform image build validated.
- [ ] Application upgrade validated.
- [ ] Application rollback validated.
- [ ] Database backup automated.
- [ ] Database recovery validated.
- [ ] Scheduled backup configured.
- [ ] Registry backup completed.
- [ ] Registry recovery validated.
- [ ] Image manifest deletion validated.
- [ ] Registry garbage collection validated.
- [ ] Container logging validated.
- [ ] Failure simulation completed.
- [ ] Project documentation completed.

## 14. Project Deliverables

- Docker-based three-tier application architecture.
- Python Flask backend application.
- PostgreSQL database configuration.
- Nginx reverse proxy configuration.
- Standard and optimized Dockerfiles.
- Multi-stage image build configuration.
- Docker BuildKit configuration.
- Multi-platform container images.
- Docker Compose application stack.
- Isolated Docker networks.
- Persistent Docker volumes.
- Container resource limitations.
- Container security configuration.
- Private Docker registry.
- TLS certificate infrastructure.
- Registry authentication configuration.
- Versioned container images.
- Application upgrade and rollback procedures.
- Automated database backup scripts.
- Database recovery procedures.
- Registry backup and recovery procedures.
- Registry image lifecycle management.
- Container troubleshooting documentation.
- Architecture diagrams and validation evidence.

## 15. Resource Cleanup

Perform cleanup only after completing all validation and backup requirements.

Stop the application stack.

```bash
cd ~/docker-enterprise-project

docker compose down
```

Remove the application networks if no other containers depend on them.

```bash
docker network rm enterprise-frontend

docker network rm enterprise-backend
```

Remove the database volume only when its data is no longer required.

```bash
docker volume rm enterprise-db-data
```

Remove the dedicated builders.

```bash
docker buildx rm registry-builder

docker buildx rm enterprise-builder
```

Log out from the private registry.

```bash
docker logout registry.devops.test:5000
```

On the registry host:

```bash
cd ~/private-registry

docker compose down
```

Remove the registry storage volume only after confirming that all required images and backups have been preserved.

```bash
docker volume rm enterprise-registry-data
```

Remove the scheduled backup entry using:

```bash
crontab -e
```

Review unused Docker resources.

```bash
docker system df
```

Remove unused images and build cache where appropriate.

Remove lab-specific firewall rules, certificate trust entries and hostname mappings if they are no longer required.

Do not delete shared Docker volumes, networks, certificates or images used by other projects.

## 16. Learning Outcomes

After completing this project, you will have practical experience in:

- Docker Engine administration.
- Docker daemon configuration.
- Advanced Dockerfile development.
- Multi-stage container builds.
- Docker image optimization.
- BuildKit caching.
- Multi-platform image builds.
- Docker bridge networking.
- Container network isolation.
- Persistent storage management.
- Multi-container application deployment.
- Docker Compose configuration.
- Container health monitoring.
- Resource isolation.
- Container security hardening.
- Private registry administration.
- Registry authentication.
- TLS certificate management.
- Container image versioning.
- Image manifest and digest management.
- Registry garbage collection.
- Application upgrades and rollback.
- Database backup and recovery.
- Registry disaster recovery.
- Container troubleshooting.
- Production-oriented Docker administration.

## 17. Official References

- [Docker Documentation](https://docs.docker.com/)
- [Docker Engine Installation](https://docs.docker.com/engine/install/ubuntu/)
- [Dockerfile Reference](https://docs.docker.com/reference/dockerfile/)
- [Docker Multi-Stage Builds](https://docs.docker.com/build/building/multi-stage/)
- [Docker BuildKit](https://docs.docker.com/build/buildkit/)
- [Docker Buildx](https://docs.docker.com/reference/cli/docker/buildx/)
- [Docker Multi-Platform Builds](https://docs.docker.com/build/building/multi-platform/)
- [Docker Networking](https://docs.docker.com/engine/network/)
- [Docker Bridge Networks](https://docs.docker.com/engine/network/drivers/bridge/)
- [Docker Volumes](https://docs.docker.com/engine/storage/volumes/)
- [Docker Bind Mounts](https://docs.docker.com/engine/storage/bind-mounts/)
- [Docker Compose Documentation](https://docs.docker.com/compose/)
- [Docker Compose Specification](https://docs.docker.com/reference/compose-file/)
- [Docker Compose Secrets](https://docs.docker.com/compose/how-tos/use-secrets/)
- [Docker Resource Constraints](https://docs.docker.com/engine/containers/resource_constraints/)
- [Docker Security](https://docs.docker.com/engine/security/)
- [Docker Logging](https://docs.docker.com/engine/logging/)
- [Docker Registry Certificates](https://docs.docker.com/engine/security/certificates/)
- [Docker Distribution Registry](https://distribution.github.io/distribution/)
- [Registry HTTP API](https://distribution.github.io/distribution/spec/api/)
- [Registry Garbage Collection](https://distribution.github.io/distribution/about/garbage-collection/)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [Nginx Documentation](https://nginx.org/en/docs/)
- [Flask Documentation](https://flask.palletsprojects.com/)

---

<div align="center">

**Docker Containerization and Registry Management**

Part of the DevOps Advanced Projects Repository

[Back to Main Repository](../README.md)

</div>
