# Enterprise CI/CD with Jenkins

![Jenkins](https://img.shields.io/badge/Jenkins-CI%2FCD-D24939?style=flat-square&logo=jenkins&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Containers-2496ED?style=flat-square&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-Ubuntu-E95420?style=flat-square&logo=ubuntu&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-Version_Control-181717?style=flat-square&logo=github)
![Maven](https://img.shields.io/badge/Maven-Build_Automation-C71A36?style=flat-square&logo=apachemaven)
![Level](https://img.shields.io/badge/Level-Advanced-0F172A?style=flat-square)

---

## 1. Project Overview

This project demonstrates the implementation of an enterprise-style Continuous Integration and Continuous Delivery pipeline using Jenkins.

The pipeline automates application source code checkout, compilation, unit testing, artifact generation, container image creation, registry integration, staging deployment, production approval, application deployment, and rollback.

The infrastructure follows a distributed Jenkins architecture where the Jenkins controller manages pipelines and dedicated build agents execute application builds.

## 2. Project Objectives

- Configure a Jenkins controller and distributed build agents.
- Implement secure Jenkins authentication and authorization.
- Integrate GitHub repositories with Jenkins.
- Configure automated pipeline triggers using webhooks.
- Implement declarative pipelines using Jenkinsfile.
- Automate Java application compilation using Maven.
- Execute automated unit tests.
- Publish test reports and archive build artifacts.
- Build and publish versioned Docker images.
- Manage credentials securely using Jenkins Credentials.
- Configure staging and production environments.
- Implement manual production deployment approval.
- Implement application health checks.
- Configure automated deployment rollback.
- Implement multibranch pipelines.
- Implement Jenkins Shared Libraries.
- Configure pipeline notifications.
- Implement Jenkins backup and recovery.
- Troubleshoot pipeline and deployment failures.

## 3. Architecture

```mermaid
flowchart TD
    A[Developer] --> B[GitHub Repository]
    B -->|Webhook| C[Jenkins Controller]
    C --> D[Jenkins Build Agent]

    D --> E[Source Code Checkout]
    E --> F[Maven Build]
    F --> G[Unit Testing]
    G --> H[Artifact Archiving]
    H --> I[Docker Image Build]
    I --> J[Container Registry]

    J --> K[Staging Deployment]
    K --> L[Health Check]
    L --> M{Manual Approval}

    M -->|Approved| N[Production Deployment]
    M -->|Rejected| O[Pipeline Aborted]

    N --> P{Health Check}
    P -->|Success| Q[Deployment Completed]
    P -->|Failure| R[Rollback]

    Q --> S[Notifications]
    R --> S
```

## 4. Technology Stack

| Technology | Purpose |
| :--- | :--- |
| Jenkins | CI/CD orchestration |
| Git | Version control |
| GitHub | Source code repository |
| Java 21 | Application runtime |
| Spring Boot | Sample web application |
| Maven | Build and dependency management |
| JUnit | Automated unit testing |
| Docker | Application containerization |
| Docker Hub | Container image registry |
| SSH | Remote deployment |
| Linux | Infrastructure operating system |
| Bash | Deployment automation |
| Jenkins Shared Libraries | Reusable pipeline logic |
| GitHub Webhooks | Automated pipeline triggers |

## 5. Lab Environment

| Server | Purpose | Recommended Configuration |
| :--- | :--- | :--- |
| jenkins-controller | Pipeline orchestration | 2 vCPU, 4 GB RAM, 30 GB Disk |
| jenkins-agent | Build and test execution | 2 vCPU, 4 GB RAM, 30 GB Disk |
| staging-server | Application testing | 2 vCPU, 2 GB RAM, 20 GB Disk |
| production-server | Production deployment | 2 vCPU, 2 GB RAM, 20 GB Disk |

Operating System: Ubuntu Server 24.04 LTS

The infrastructure can be deployed using local virtual machines or cloud-based virtual machines.

For a resource-constrained lab, staging and production can run on the same deployment server using different ports. Separate servers are recommended for environment isolation.

## 6. Network Requirements

| Port | Protocol | Purpose |
| :--- | :--- | :--- |
| 22 | TCP | SSH and agent communication |
| 8080 | TCP | Jenkins web interface |
| 8081 | TCP | Staging application |
| 8082 | TCP | Production application |
| 443 | TCP | GitHub, registry and HTTPS communication |

Restrict SSH access to authorized administration and deployment hosts.

Do not expose the Jenkins controller or application management interfaces directly to the public internet without appropriate security controls.

---

## 7. Implementation

## Step 1 — Prepare the Linux Servers

Execute the following commands on all servers.

```bash
sudo apt update
sudo apt upgrade -y

sudo apt install -y \
    curl \
    wget \
    git \
    unzip \
    ca-certificates \
    openssh-server
```

Enable SSH.

```bash
sudo systemctl enable --now ssh
```

Configure the hostname on each respective server.

```bash
sudo hostnamectl set-hostname jenkins-controller
```

```bash
sudo hostnamectl set-hostname jenkins-agent
```

```bash
sudo hostnamectl set-hostname staging-server
```

```bash
sudo hostnamectl set-hostname production-server
```

Verify the server configuration.

```bash
hostnamectl
ip addr
free -h
df -h
```

## Step 2 — Install Java on the Jenkins Controller

```bash
sudo apt install -y openjdk-21-jdk
```

Verify Java.

```bash
java -version
javac -version
```

## Step 3 — Install Jenkins

Add the Jenkins LTS repository signing key.

```bash
sudo mkdir -p /etc/apt/keyrings

sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc \
https://pkg.jenkins.io/debian-stable/jenkins.io-2026.key
```

Add the Jenkins repository.

```bash
echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc] https://pkg.jenkins.io/debian-stable binary/" | \
sudo tee /etc/apt/sources.list.d/jenkins.list
```

Install Jenkins.

```bash
sudo apt update
sudo apt install -y jenkins
```

Start and enable Jenkins.

```bash
sudo systemctl enable --now jenkins
```

Verify Jenkins.

```bash
sudo systemctl status jenkins
sudo ss -lntp | grep 8080
```

Retrieve the initial administrator password.

```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

Access Jenkins using:

```text
http://JENKINS_CONTROLLER_IP:8080
```

Complete the initial setup:

1. Enter the initial administrator password.
2. Install suggested plugins.
3. Create an administrator account.
4. Configure the Jenkins instance URL.
5. Complete the installation.

> [!NOTE]
> Verify the current repository signing key and Java requirements using the official Jenkins installation documentation before installing.

## Step 4 — Install Required Jenkins Plugins

Navigate to:

```text
Manage Jenkins → Plugins → Available plugins
```

Install the following plugins.

| Plugin | Purpose |
| :--- | :--- |
| Pipeline | Pipeline automation |
| Git | Git repository integration |
| GitHub | GitHub integration |
| GitHub Branch Source | Multibranch pipelines |
| Credentials Binding | Secure credential injection |
| SSH Build Agents | Distributed SSH agents |
| SSH Agent | SSH authentication in pipelines |
| JUnit | Test report publishing |
| Pipeline: Stage View | Pipeline visualization |
| Matrix Authorization Strategy | Granular access control |
| Email Extension | Email notifications |
| Workspace Cleanup | Workspace management |
| Timestamper | Build log timestamps |

Restart Jenkins if required.

## Step 5 — Configure Jenkins Security

Navigate to:

```text
Manage Jenkins → Security
```

Configure the following:

- Disable public user registration.
- Disable anonymous access.
- Enable Matrix-based security.
- Restrict administrative permissions.
- Retain CSRF protection.
- Configure authenticated user permissions.
- Use HTTPS when exposing Jenkins through a reverse proxy.

Create separate Jenkins accounts for:

| User | Responsibility |
| :--- | :--- |
| jenkins-admin | Jenkins administration |
| developer | Build execution and pipeline access |
| release-manager | Production deployment approval |

Grant the release manager the necessary job access and approval permissions.

Ensure the administrator retains full administrative access before saving authorization changes.

## Step 6 — Prepare the Jenkins Build Agent

Execute on the Jenkins agent server.

```bash
sudo apt update

sudo apt install -y \
    openjdk-21-jdk \
    maven \
    git \
    docker.io \
    openssh-server
```

Start Docker.

```bash
sudo systemctl enable --now docker
```

Create a dedicated Jenkins agent user.

```bash
sudo adduser --disabled-password --gecos "" jenkins-agent
```

Add the agent user to the Docker group.

```bash
sudo usermod -aG docker jenkins-agent
```

Create the agent working directory.

```bash
sudo mkdir -p /opt/jenkins-agent

sudo chown -R jenkins-agent:jenkins-agent \
    /opt/jenkins-agent
```

Verify installed tools.

```bash
java -version
mvn -version
git --version
docker --version
```

> [!WARNING]
> Docker group membership provides root-equivalent privileges. Use a dedicated, isolated build agent and do not run untrusted builds on it.

## Step 7 — Configure SSH Authentication for the Build Agent

Execute on the Jenkins controller.

```bash
sudo -u jenkins mkdir -p /var/lib/jenkins/.ssh

sudo -u jenkins ssh-keygen \
    -t ed25519 \
    -f /var/lib/jenkins/.ssh/agent_key \
    -N ""
```

Display the public key.

```bash
sudo cat /var/lib/jenkins/.ssh/agent_key.pub
```

On the build agent, create the SSH directory.

```bash
sudo install -d \
    -m 700 \
    -o jenkins-agent \
    -g jenkins-agent \
    /home/jenkins-agent/.ssh
```

Add the public key to:

```text
/home/jenkins-agent/.ssh/authorized_keys
```

Configure permissions.

```bash
sudo chown jenkins-agent:jenkins-agent \
    /home/jenkins-agent/.ssh/authorized_keys

sudo chmod 600 \
    /home/jenkins-agent/.ssh/authorized_keys
```

Verify the agent server's SSH host key fingerprint using a trusted administration channel.

Test the connection from the controller.

```bash
sudo -u jenkins ssh \
    -i /var/lib/jenkins/.ssh/agent_key \
    jenkins-agent@AGENT_IP
```

## Step 8 — Add SSH Credentials to Jenkins

Navigate to:

```text
Manage Jenkins
    → Credentials
    → System
    → Global credentials
    → Add Credentials
```

Configure:

| Field | Value |
| :--- | :--- |
| Kind | SSH Username with private key |
| ID | jenkins-agent-ssh |
| Username | jenkins-agent |
| Private Key | Contents of agent_key |

Never commit the private key to GitHub.

## Step 9 — Register the Jenkins Build Agent

Navigate to:

```text
Manage Jenkins → Nodes → New Node
```

Configure:

| Field | Value |
| :--- | :--- |
| Node Name | linux-build-agent |
| Type | Permanent Agent |
| Number of Executors | 1 |
| Remote Root Directory | /opt/jenkins-agent |
| Labels | linux docker maven |
| Launch Method | Launch agents via SSH |
| Host | AGENT_IP |
| Credentials | jenkins-agent-ssh |
| Host Key Verification | Verified known host or manually provided key |

Save and launch the agent.

Verify that the agent status is online.

After confirming the agent works, configure the Jenkins built-in node with zero executors.

```text
Manage Jenkins → Nodes → Built-In Node → Configure
```

This prevents application builds from running directly on the Jenkins controller.

## Step 10 — Create the Application Repository

Create a GitHub repository named:

```text
jenkins-enterprise-cicd
```

Clone the repository.

```bash
git clone https://github.com/YOUR_USERNAME/jenkins-enterprise-cicd.git

cd jenkins-enterprise-cicd
```

Create the application structure.

```bash
mkdir -p src/main/java/com/devops/app
mkdir -p src/test/java/com/devops/app
mkdir -p scripts
```

## Step 11 — Create the Maven Configuration

Create `pom.xml`.

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         https://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.5.8</version>
        <relativePath/>
    </parent>

    <groupId>com.devops</groupId>
    <artifactId>enterprise-app</artifactId>
    <version>1.0.0</version>

    <properties>
        <java.version>21</java.version>
    </properties>

    <dependencies>

        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>

        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-actuator</artifactId>
        </dependency>

        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>

    </dependencies>

    <build>
        <finalName>enterprise-app</finalName>

        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>

</project>
```

Review the selected Spring Boot version and update to an appropriate supported security-patched release before production use.

## Step 12 — Create the Spring Boot Application

Create:

```text
src/main/java/com/devops/app/Application.java
```

```java
package com.devops.app;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@SpringBootApplication
@RestController
public class Application {

    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }

    @GetMapping("/")
    public String home() {
        return "Enterprise CI/CD Pipeline with Jenkins";
    }

    @GetMapping("/version")
    public String version() {
        return System.getenv()
                .getOrDefault("APP_VERSION", "development");
    }
}
```

The application provides the following endpoints.

| Endpoint | Purpose |
| :--- | :--- |
| / | Application homepage |
| /version | Deployed application version |
| /actuator/health | Application health status |

## Step 13 — Create Automated Unit Tests

Create:

```text
src/test/java/com/devops/app/ApplicationTest.java
```

```java
package com.devops.app;

import org.junit.jupiter.api.Test;

import static org.junit.jupiter.api.Assertions.assertEquals;

class ApplicationTest {

    @Test
    void testHomeEndpoint() {

        Application app = new Application();

        assertEquals(
            "Enterprise CI/CD Pipeline with Jenkins",
            app.home()
        );
    }
}
```

Run the unit tests locally if Java and Maven are installed.

```bash
mvn clean test
```

Expected result:

```text
Tests run: 1
Failures: 0
Errors: 0
BUILD SUCCESS
```

## Step 14 — Build and Test the Application Manually

```bash
mvn clean package
```

Verify the generated artifact.

```bash
ls -lh target/
```

Expected artifact:

```text
target/enterprise-app.jar
```

Run the application.

```bash
java -jar target/enterprise-app.jar
```

Open another terminal and test the application.

```bash
curl http://localhost:8080
```

```bash
curl http://localhost:8080/actuator/health
```

Expected health response:

```json
{"status":"UP"}
```

Stop the manually started application after testing.

## Step 15 — Create the Dockerfile

Create `Dockerfile`.

```dockerfile
FROM eclipse-temurin:21-jre

WORKDIR /app

RUN groupadd --system appgroup && \
    useradd --system \
    --gid appgroup \
    --no-create-home appuser

COPY --chown=appuser:appgroup \
    target/enterprise-app.jar app.jar

USER appuser

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]
```

Create `.dockerignore`.

```text
.git
.github
src
scripts
README.md
Jenkinsfile
target/*
!target/enterprise-app.jar
```

Build the Docker image.

```bash
docker build -t enterprise-app:local .
```

Run the container.

```bash
docker run -d \
    --name enterprise-app-test \
    -p 8090:8080 \
    enterprise-app:local
```

Validate the container.

```bash
docker ps
docker logs enterprise-app-test
curl http://localhost:8090/actuator/health
```

Remove the test container.

```bash
docker rm -f enterprise-app-test
```

## Step 16 — Configure Git Ignore Rules

Create `.gitignore`.

```text
target/
.env
*.pem
*.key
*.log
.idea/
.vscode/
```

Commit the application source code.

```bash
git add .

git commit -m "feat: initialize enterprise Java application"

git push origin main
```

## Step 17 — Configure Docker Hub Registry

Create a Docker Hub repository named:

```text
enterprise-app
```

Create a Docker Hub access token with the permissions required to publish images.

Navigate to Jenkins Credentials and create:

| Field | Value |
| :--- | :--- |
| Kind | Username with password |
| ID | dockerhub-credentials |
| Username | Docker Hub username |
| Password | Docker Hub access token |

Do not use plaintext registry passwords inside Jenkinsfiles.

For this lab, a public image repository simplifies deployment.

For private repositories, configure separate read-only registry credentials on the deployment servers.

## Step 18 — Prepare Staging and Production Servers

Execute on both deployment servers.

```bash
sudo apt update

sudo apt install -y \
    docker.io \
    curl \
    openssh-server
```

Enable Docker and SSH.

```bash
sudo systemctl enable --now docker
sudo systemctl enable --now ssh
```

Create a dedicated deployment user.

```bash
sudo adduser --disabled-password --gecos "" deploy
```

Grant Docker access.

```bash
sudo usermod -aG docker deploy
```

Create the deployment directory.

```bash
sudo mkdir -p /opt/enterprise-app

sudo chown deploy:deploy /opt/enterprise-app
```

Verify Docker.

```bash
sudo -u deploy docker ps
```

The deployment user has root-equivalent Docker privileges and must be treated as a privileged service account.

## Step 19 — Configure Deployment SSH Credentials

Generate a dedicated deployment SSH key on a trusted administration machine.

```bash
ssh-keygen -t ed25519 -f jenkins_deploy_key
```

Use a passphrase if supported by your credential workflow.

Add the public key to the deployment user's `authorized_keys` file on both deployment servers.

Configure the required ownership and permissions.

```bash
sudo chown -R deploy:deploy /home/deploy/.ssh

sudo chmod 700 /home/deploy/.ssh

sudo chmod 600 /home/deploy/.ssh/authorized_keys
```

Add the private key to Jenkins Credentials.

| Field | Value |
| :--- | :--- |
| Kind | SSH Username with private key |
| ID | deployment-ssh-key |
| Username | deploy |
| Private Key | Deployment private key |

Configure verified SSH host keys in the Jenkins agent user's `known_hosts` file.

Do not disable SSH host key verification.

For stronger environment isolation, use separate staging and production deployment keys.

## Step 20 — Create the Deployment Automation Script

Create:

```text
scripts/deploy.sh
```

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

IMAGE="${1:?Image is required}"
CONTAINER="${2:?Container name is required}"
PORT="${3:?Port is required}"
VERSION="${4:?Version is required}"

PREVIOUS_IMAGE=$(docker inspect \
    --format '{{.Config.Image}}' \
    "$CONTAINER" 2>/dev/null || true)

PREVIOUS_VERSION=$(docker inspect \
    --format '{{range .Config.Env}}{{println .}}{{end}}' \
    "$CONTAINER" 2>/dev/null | \
    sed -n 's/^APP_VERSION=//p' || true)

health_check() {

    for attempt in $(seq 1 30); do

        if curl -fsS --max-time 3 \
            "http://localhost:${PORT}/actuator/health" \
            > /dev/null; then

            return 0

        fi

        sleep 5

    done

    return 1
}

run_container() {

    docker run -d \
        --name "$CONTAINER" \
        --restart unless-stopped \
        -p "${PORT}:8080" \
        -e "APP_VERSION=$2" \
        "$1"
}

echo "Pulling image: $IMAGE"

docker pull "$IMAGE"

echo "Previous image: ${PREVIOUS_IMAGE:-none}"

docker rm -f "$CONTAINER" 2>/dev/null || true

if run_container "$IMAGE" "$VERSION" && health_check; then

    echo "Deployment successful"

else

    echo "Deployment failed. Initiating rollback."

    docker logs "$CONTAINER" 2>/dev/null || true

    docker rm -f "$CONTAINER" 2>/dev/null || true

    if [[ -n "$PREVIOUS_IMAGE" ]]; then

        if run_container \
            "$PREVIOUS_IMAGE" \
            "${PREVIOUS_VERSION:-unknown}" && health_check; then

            echo "Rollback successful"

        else

            echo "Rollback failed. Manual intervention required."

        fi

    else

        echo "No previous deployment available."

    fi

    exit 1

fi
```

Make the script executable.

```bash
chmod +x scripts/deploy.sh
```

This script implements:

- Image retrieval.
- Previous deployment identification.
- Container replacement.
- Application health validation.
- Automatic rollback.
- Deployment failure reporting.

This deployment strategy introduces a short application interruption during container replacement. Zero-downtime deployment strategies are covered separately in the Progressive Delivery project.

## Step 21 — Create the Jenkins Declarative Pipeline

Create `Jenkinsfile`.

Replace the following placeholders before executing the pipeline:

- YOUR_DOCKERHUB_USERNAME
- STAGING_SERVER_IP
- PRODUCTION_SERVER_IP

```groovy
pipeline {

    agent none

    options {
        timestamps()
        disableConcurrentBuilds()
        skipDefaultCheckout(true)

        buildDiscarder(
            logRotator(
                numToKeepStr: '15',
                artifactNumToKeepStr: '10'
            )
        )

        timeout(time: 60, unit: 'MINUTES')
    }

    environment {

        IMAGE_NAME = 'YOUR_DOCKERHUB_USERNAME/enterprise-app'

        STAGING_HOST = 'STAGING_SERVER_IP'

        PRODUCTION_HOST = 'PRODUCTION_SERVER_IP'

    }

    stages {

        stage('Build and Publish') {

            agent {
                label 'linux && docker && maven'
            }

            stages {

                stage('Checkout') {

                    steps {

                        checkout scm

                        script {

                            env.GIT_SHORT_COMMIT = sh(
                                script: 'git rev-parse --short HEAD',
                                returnStdout: true
                            ).trim()

                            env.IMAGE_TAG =
                                "${env.BUILD_NUMBER}-${env.GIT_SHORT_COMMIT}"

                            env.DEPLOY_IMAGE =
                                "${env.IMAGE_NAME}:${env.IMAGE_TAG}"

                        }

                    }

                }

                stage('Compile') {

                    steps {

                        sh 'mvn -B clean compile'

                    }

                }

                stage('Unit Testing') {

                    steps {

                        sh 'mvn -B test'

                    }

                    post {

                        always {

                            junit 'target/surefire-reports/*.xml'

                        }

                    }

                }

                stage('Package Application') {

                    steps {

                        sh 'mvn -B package -DskipTests'

                        archiveArtifacts(
                            artifacts: 'target/enterprise-app.jar',
                            fingerprint: true
                        )

                    }

                }

                stage('Build Docker Image') {

                    steps {

                        sh '''
                            docker build \
                                -t "$DEPLOY_IMAGE" .
                        '''

                    }

                }

                stage('Publish Docker Image') {

                    steps {

                        withCredentials([

                            usernamePassword(
                                credentialsId: 'dockerhub-credentials',
                                usernameVariable: 'DOCKER_USER',
                                passwordVariable: 'DOCKER_TOKEN'
                            )

                        ]) {

                            sh '''
                                set +x

                                export DOCKER_CONFIG=$(mktemp -d)

                                trap 'rm -rf "$DOCKER_CONFIG"' EXIT

                                printf '%s' "$DOCKER_TOKEN" | \
                                docker login \
                                    -u "$DOCKER_USER" \
                                    --password-stdin

                                docker push "$DEPLOY_IMAGE"

                                docker logout
                            '''

                        }

                    }

                }

                stage('Store Deployment Script') {

                    steps {

                        stash(
                            name: 'deployment-script',
                            includes: 'scripts/deploy.sh'
                        )

                    }

                }

            }

            post {

                always {

                    sh '''
                        if [ -n "${DEPLOY_IMAGE:-}" ]; then
                            docker image rm "$DEPLOY_IMAGE" || true
                        fi
                    '''

                    deleteDir()

                }

            }

        }

        stage('Deploy to Staging') {

            agent {
                label 'linux && docker && maven'
            }

            steps {

                unstash 'deployment-script'

                sshagent(credentials: ['deployment-ssh-key']) {

                    sh '''
                        ssh -o BatchMode=yes \
                            "deploy@$STAGING_HOST" \
                            bash -s -- \
                            "$DEPLOY_IMAGE" \
                            enterprise-staging \
                            8081 \
                            "$IMAGE_TAG" \
                            < scripts/deploy.sh
                    '''

                }

            }

            post {

                always {

                    deleteDir()

                }

            }

        }

        stage('Staging Validation') {

            agent {
                label 'linux'
            }

            steps {

                sh '''
                    curl -fsS \
                        "http://$STAGING_HOST:8081/actuator/health"

                    VERSION=$(curl -fsS \
                        "http://$STAGING_HOST:8081/version")

                    test "$VERSION" = "$IMAGE_TAG"
                '''

            }

        }

        stage('Production Approval') {

            steps {

                timeout(time: 15, unit: 'MINUTES') {

                    input(
                        message: "Deploy ${env.DEPLOY_IMAGE} to production?",
                        ok: 'Approve Deployment',
                        submitter: 'release-manager'
                    )

                }

            }

        }

        stage('Deploy to Production') {

            agent {
                label 'linux && docker && maven'
            }

            steps {

                unstash 'deployment-script'

                sshagent(credentials: ['deployment-ssh-key']) {

                    sh '''
                        ssh -o BatchMode=yes \
                            "deploy@$PRODUCTION_HOST" \
                            bash -s -- \
                            "$DEPLOY_IMAGE" \
                            enterprise-production \
                            8082 \
                            "$IMAGE_TAG" \
                            < scripts/deploy.sh
                    '''

                }

            }

            post {

                always {

                    deleteDir()

                }

            }

        }

        stage('Production Validation') {

            agent {
                label 'linux'
            }

            steps {

                sh '''
                    curl -fsS \
                        "http://$PRODUCTION_HOST:8082/actuator/health"

                    VERSION=$(curl -fsS \
                        "http://$PRODUCTION_HOST:8082/version")

                    test "$VERSION" = "$IMAGE_TAG"
                '''

            }

        }

    }

    post {

        success {

            echo 'Pipeline completed successfully.'

        }

        failure {

            echo 'Pipeline failed. Review the stage logs.'

        }

        aborted {

            echo 'Pipeline execution was aborted.'

        }

        always {

            echo "Build URL: ${env.BUILD_URL}"

        }

    }

}
```

## Step 22 — Push the Pipeline Configuration

```bash
git add Jenkinsfile scripts/

git commit -m "feat: implement enterprise Jenkins CI/CD pipeline"

git push origin main
```

## Step 23 — Create the Jenkins Pipeline Job

Navigate to:

```text
Jenkins Dashboard → New Item
```

Configure:

| Field | Value |
| :--- | :--- |
| Item Name | enterprise-cicd-pipeline |
| Job Type | Pipeline |
| Definition | Pipeline script from SCM |
| SCM | Git |
| Repository URL | GitHub application repository |
| Branch Specifier | */main |
| Script Path | Jenkinsfile |

For private repositories, configure appropriate GitHub repository credentials.

Save the pipeline.

Select:

```text
Build Now
```

## Step 24 — Validate the Pipeline Execution

Verify the following pipeline stages.

| Stage | Expected Result |
| :--- | :--- |
| Checkout | Source code retrieved |
| Compile | Java compilation successful |
| Unit Testing | All tests passed |
| Package Application | JAR artifact generated |
| Build Docker Image | Container image created |
| Publish Docker Image | Image pushed to Docker Hub |
| Deploy to Staging | Staging container running |
| Staging Validation | Health and version checks passed |
| Production Approval | Authorized approval received |
| Deploy to Production | Production container running |
| Production Validation | Health and version checks passed |

Navigate to the Jenkins build page and inspect:

- Console Output.
- Stage View.
- Test Results.
- Build Artifacts.
- Build Duration.
- Build History.

## Step 25 — Configure GitHub Webhooks

Open the GitHub application repository.

Navigate to:

```text
Settings → Webhooks → Add webhook
```

Configure:

| Field | Value |
| :--- | :--- |
| Payload URL | https://JENKINS_DOMAIN/github-webhook/ |
| Content Type | application/json |
| Secret | Strong webhook secret |
| Events | Push events |
| Active | Enabled |

Configure the matching webhook secret in the Jenkins GitHub integration.

Open the Jenkins pipeline configuration.

Enable:

```text
GitHub hook trigger for GITScm polling
```

Save the configuration.

Make a test commit.

```bash
git commit --allow-empty -m "test: verify GitHub webhook"

git push origin main
```

Verify that Jenkins automatically starts a new build.

> [!NOTE]
> GitHub must be able to reach the webhook endpoint. For a private local Jenkins lab, use an appropriately secured HTTPS endpoint or SCM polling instead of exposing an unsecured Jenkins controller.

## Step 26 — Configure SCM Polling as an Alternative

If the Jenkins controller cannot receive GitHub webhooks, configure:

```text
Build Triggers → Poll SCM
```

Use:

```text
H/5 * * * *
```

Jenkins checks the repository approximately every five minutes and starts a build when changes are detected.

Use either the webhook or polling strategy as appropriate for the environment.

## Step 27 — Validate Staging and Production Deployments

Access the staging application.

```bash
curl http://STAGING_SERVER_IP:8081
```

```bash
curl http://STAGING_SERVER_IP:8081/version
```

```bash
curl http://STAGING_SERVER_IP:8081/actuator/health
```

Access the production application.

```bash
curl http://PRODUCTION_SERVER_IP:8082
```

```bash
curl http://PRODUCTION_SERVER_IP:8082/version
```

```bash
curl http://PRODUCTION_SERVER_IP:8082/actuator/health
```

Verify the running containers on each deployment server.

```bash
docker ps
docker images
docker logs enterprise-production
```

Verify that staging and production use the same versioned application image after approval.

## Step 28 — Implement Multibranch Pipelines

Create a new Jenkins item.

```text
New Item → Multibranch Pipeline
```

Configure:

- Branch Source: GitHub.
- Repository: jenkins-enterprise-cicd.
- GitHub credentials.
- Branch discovery.
- Pull request discovery.
- Jenkinsfile path.

Before enabling branch discovery, create a separate CI-only Jenkinsfile for feature branches and pull requests.

```text
Jenkinsfile.ci
```

```groovy
pipeline {

    agent {
        label 'linux && maven'
    }

    options {

        timestamps()

        disableConcurrentBuilds()

    }

    stages {

        stage('Checkout') {

            steps {

                checkout scm

            }

        }

        stage('Build and Test') {

            steps {

                sh 'mvn -B clean verify'

            }

            post {

                always {

                    junit 'target/surefire-reports/*.xml'

                }

            }

        }

    }

    post {

        always {

            deleteDir()

        }

    }

}
```

Configure the multibranch pipeline script path as:

```text
Jenkinsfile.ci
```

Create a feature branch.

```bash
git checkout -b feature/application-update

git add .

git commit -m "feat: update application"

git push -u origin feature/application-update
```

Verify that Jenkins discovers and builds the feature branch.

The dedicated main-branch delivery pipeline remains responsible for registry publication and environment deployment.

Do not provide untrusted pull request builds with production credentials or privileged Docker access. Use isolated, non-privileged agents for external contributions.

## Step 29 — Implement Jenkins Shared Libraries

Create a separate GitHub repository.

```text
jenkins-shared-library
```

Create the following structure.

```text
jenkins-shared-library/
└── vars/
    └── mavenBuild.groovy
```

Create `vars/mavenBuild.groovy`.

```groovy
def call() {

    sh 'mvn -B clean verify'

}
```

Commit and push the library.

```bash
git add .

git commit -m "feat: add reusable Maven build function"

git push origin main
```

Navigate to:

```text
Manage Jenkins → System → Global Pipeline Libraries
```

Configure the library.

| Field | Value |
| :--- | :--- |
| Name | enterprise-library |
| Default Version | main |
| Retrieval Method | Modern SCM |
| SCM | Git |
| Repository URL | Shared library repository URL |

Prefer a versioned library release and restrict repository write access.

Use the library in the CI-only Jenkinsfile.

```groovy
@Library('enterprise-library') _

pipeline {

    agent {
        label 'linux && maven'
    }

    stages {

        stage('Build and Test') {

            steps {

                mavenBuild()

            }

            post {

                always {

                    junit 'target/surefire-reports/*.xml'

                }

            }

        }

    }

}
```

Shared libraries allow multiple Jenkins pipelines to reuse standardized build and automation logic.

## Step 30 — Configure Pipeline Notifications

Navigate to:

```text
Manage Jenkins → System → Extended E-mail Notification
```

Configure an authorized SMTP server.

Configure:

- SMTP hostname.
- SMTP port.
- Authentication credentials.
- TLS configuration.
- Sender address.

Add the following notification steps to the existing pipeline's `post` section.

```groovy
success {

    emailext(
        to: 'devops-team@example.com',
        subject: "SUCCESS: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
        body: "Pipeline completed successfully. ${env.BUILD_URL}"
    )

}

failure {

    emailext(
        to: 'devops-team@example.com',
        subject: "FAILURE: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
        body: "Pipeline failed. Review logs: ${env.BUILD_URL}"
    )

}
```

Replace the example email address with an authorized recipient.

Test both successful and failed build notifications.

## Step 31 — Configure Jenkins Backup

Jenkins stores its primary configuration and operational data inside:

```text
/var/lib/jenkins
```

Important backup components include:

- Jenkins configuration.
- Job configurations.
- Build history.
- Plugin files.
- User configurations.
- Credential encryption keys.
- Jenkins secrets.
- Shared library configurations.

Create a protected backup directory.

```bash
sudo install -d -m 700 /var/backups/jenkins
```

Schedule a maintenance window before performing an offline backup.

Stop Jenkins.

```bash
sudo systemctl stop jenkins
```

Create the backup.

```bash
sudo bash -c '
    umask 077

    tar -czf \
        /var/backups/jenkins/jenkins-$(date +%F-%H%M%S).tar.gz \
        -C /var/lib jenkins
'
```

Start Jenkins.

```bash
sudo systemctl start jenkins
```

Verify the backup.

```bash
sudo ls -lh /var/backups/jenkins/
```

Generate a checksum.

```bash
sudo sha256sum /var/backups/jenkins/*.tar.gz
```

Store Jenkins backups in encrypted, access-controlled storage.

Jenkins backups contain sensitive configuration and credential encryption material.

Never upload them to a public GitHub repository.

## Step 32 — Validate Jenkins Recovery

Perform recovery testing on a separate Jenkins recovery server.

Install a compatible Jenkins and Java version.

Stop Jenkins.

```bash
sudo systemctl stop jenkins
```

Preserve the existing Jenkins home.

```bash
sudo mv /var/lib/jenkins \
    /var/lib/jenkins-before-restore
```

Restore the backup.

```bash
sudo tar -xzf /path/to/jenkins-backup.tar.gz \
    -C /var/lib
```

Restore ownership.

```bash
sudo chown -R jenkins:jenkins /var/lib/jenkins
```

Start Jenkins.

```bash
sudo systemctl start jenkins
```

Validate:

- Jenkins dashboard.
- User authentication.
- Job configurations.
- Installed plugins.
- Build history.
- Credential availability.
- Agent configurations.

Keep the recovery server isolated from live webhooks, build agents, deployment servers, and production credentials until validation is complete.

---

## 8. Failure Simulation and Troubleshooting

## Scenario 1 — Unit Test Failure

Modify the expected value in `ApplicationTest.java`.

Push the change.

Expected result:

- Unit testing stage fails.
- Docker image publication does not execute.
- Staging deployment does not execute.
- Production deployment does not execute.

Restore the correct test value.

## Scenario 2 — Maven Compilation Failure

Introduce an invalid Java statement in a test branch.

Expected result:

- Compile or test stage fails.
- Jenkins reports the compilation error.
- Deployment is prevented.

Correct the source code and rerun the build.

## Scenario 3 — Docker Registry Authentication Failure

Temporarily configure an invalid registry credential in a test pipeline.

Expected result:

- Docker login fails.
- Image publication fails.
- Deployment is prevented.

Restore the valid credential.

## Scenario 4 — Jenkins Agent Offline

Stop the SSH service on the build agent using its local console.

```bash
sudo systemctl stop ssh
```

Trigger a pipeline.

Expected result:

- Jenkins cannot schedule the build on the offline agent.
- Pipeline waits for an available agent.
- The configured pipeline timeout eventually terminates the execution.

Restore SSH.

```bash
sudo systemctl start ssh
```

Reconnect the Jenkins agent.

## Scenario 5 — Production Approval Rejection

Execute the pipeline.

When the production approval stage appears, reject the deployment.

Expected result:

- Staging deployment remains available.
- Production deployment is not executed.
- Pipeline status becomes aborted.

## Scenario 6 — Application Deployment Failure

Perform this test on the staging environment.

Create an image that starts but does not provide a healthy application.

Execute the deployment script using the unhealthy image.

Expected result:

- New container fails the health check.
- Deployment script removes the failed container.
- Previous application image is restored.
- Pipeline reports failure.
- Production deployment is prevented.

## Scenario 7 — Manual Rollback

Identify a previously successful image tag.

```bash
docker images
```

Execute the deployment script with the previous version.

```bash
bash scripts/deploy.sh \
    YOUR_DOCKERHUB_USERNAME/enterprise-app:PREVIOUS_TAG \
    enterprise-staging \
    8081 \
    PREVIOUS_TAG
```

Validate the restored application.

```bash
curl http://localhost:8081/version

curl http://localhost:8081/actuator/health
```

---

## 9. Troubleshooting Reference

| Issue | Possible Cause | Resolution |
| :--- | :--- | :--- |
| Jenkins service not starting | Java incompatibility or port conflict | Check Java version and Jenkins logs |
| Maven release not supported | Incorrect JDK version | Configure Java 21 on the agent |
| Agent offline | SSH or network failure | Verify SSH connectivity and credentials |
| Docker permission denied | Missing Docker permissions | Verify agent group membership |
| Docker push denied | Invalid registry token | Update Jenkins registry credentials |
| Git checkout failure | Repository or authentication issue | Verify repository URL and credentials |
| Webhook not triggering | Jenkins endpoint unreachable | Check GitHub webhook deliveries |
| Application unavailable | Container or port configuration issue | Inspect container logs and port mapping |
| SSH host verification failed | Missing trusted host key | Verify and configure known_hosts |
| Production approval unavailable | Incorrect user permissions | Verify release manager authorization |
| Rollback failure | Previous image unavailable | Restore a known-good registry image |
| Disk space exhausted | Accumulated artifacts or images | Apply retention and cleanup policies |

Useful troubleshooting commands:

```bash
sudo journalctl -u jenkins -n 100 --no-pager

sudo systemctl status jenkins

java -version

mvn -version

docker ps -a

docker logs CONTAINER_NAME

docker system df

df -h

free -h

ss -lntp
```

---

## 10. Final Project Structure

```text
Enterprise CI-CD with Jenkins/
│
├── README.md
├── Jenkinsfile
├── Jenkinsfile.ci
├── Dockerfile
├── pom.xml
├── .gitignore
├── .dockerignore
│
├── src/
│   ├── main/
│   │   └── java/
│   │       └── com/devops/app/
│   │           └── Application.java
│   │
│   └── test/
│       └── java/
│           └── com/devops/app/
│               └── ApplicationTest.java
│
├── scripts/
│   └── deploy.sh
│
├── architecture/
│   └── architecture.png
│
├── documentation/
│   ├── installation.md
│   ├── security.md
│   ├── backup-recovery.md
│   └── troubleshooting.md
│
└── screenshots/
    ├── jenkins-dashboard.png
    ├── build-agent.png
    ├── pipeline-execution.png
    ├── unit-test-results.png
    ├── docker-registry.png
    ├── staging-deployment.png
    ├── production-approval.png
    ├── production-deployment.png
    └── rollback-validation.png
```

The Jenkins Shared Library is maintained in a separate Git repository.

Architecture images, documentation files, and screenshots should be added after completing the implementation.

## 11. Security Best Practices

- Use a dedicated Jenkins controller.
- Disable builds on the Jenkins controller.
- Use isolated build agents.
- Implement least-privilege authorization.
- Store credentials using Jenkins Credentials.
- Never hardcode credentials in Jenkinsfiles.
- Use dedicated deployment SSH keys.
- Enable SSH host key verification.
- Restrict production deployment access.
- Require authorized production approval.
- Use unique, versioned Docker image tags.
- Configure build and artifact retention.
- Protect Jenkins backup files.
- Use HTTPS for Jenkins access.
- Keep Jenkins and plugins updated.
- Restrict untrusted pull request execution.
- Protect the main branch using GitHub branch protection.
- Restrict access to privileged Docker agents.
- Avoid sharing production credentials with development pipelines.

## 12. Production Considerations

The following improvements are recommended for actual enterprise environments.

| Area | Improvement |
| :--- | :--- |
| Jenkins Infrastructure | Dedicated and isolated build infrastructure |
| Build Agents | Ephemeral agents with workload isolation |
| Authentication | Enterprise identity provider integration |
| Authorization | Granular role-based access |
| Credentials | External secrets management |
| Artifact Management | Nexus or JFrog Artifactory |
| Container Registry | Private enterprise registry |
| Image Integrity | Digest-based deployment and image signing |
| Deployment | Blue/Green or Canary deployment |
| Security | Automated security validation |
| Observability | Centralized metrics and logging |
| Backup | Automated encrypted offsite backups |
| Reliability | Tested recovery and continuity procedures |

Advanced security scanning, Kubernetes deployment, GitOps, observability, and progressive delivery are implemented in their respective dedicated projects.

## 13. Final Validation Checklist

- [ ] Jenkins controller installed and configured.
- [ ] Jenkins security configured.
- [ ] Dedicated build agent connected.
- [ ] Controller executors disabled.
- [ ] GitHub repository integrated.
- [ ] Java application compiled successfully.
- [ ] Automated unit tests executed.
- [ ] JUnit reports published.
- [ ] Maven artifacts archived.
- [ ] Docker image built successfully.
- [ ] Versioned Docker image published.
- [ ] Staging deployment completed.
- [ ] Staging health check passed.
- [ ] Production approval configured.
- [ ] Production deployment completed.
- [ ] Production health check passed.
- [ ] GitHub webhook or SCM polling configured.
- [ ] Multibranch CI pipeline implemented.
- [ ] Jenkins Shared Library implemented.
- [ ] Pipeline notifications configured.
- [ ] Deployment rollback validated.
- [ ] Jenkins backup created.
- [ ] Jenkins recovery tested.
- [ ] Project documentation completed.

## 14. Project Deliverables

- Distributed Jenkins infrastructure.
- Enterprise declarative Jenkins pipeline.
- Java Spring Boot application.
- Automated unit testing configuration.
- Versioned Maven build artifacts.
- Docker container image.
- Container registry integration.
- Staging and production environments.
- Deployment automation scripts.
- Manual production approval workflow.
- Automated rollback mechanism.
- Multibranch CI pipeline.
- Reusable Jenkins Shared Library.
- Pipeline notification configuration.
- Jenkins backup and recovery procedure.
- Architecture and implementation documentation.
- Troubleshooting and validation evidence.

## 15. Resource Cleanup

After completing the project, remove the application containers from the respective deployment servers.

```bash
docker rm -f enterprise-staging
```

```bash
docker rm -f enterprise-production
```

Review unused Docker resources.

```bash
docker system df
```

Remove unused images if no longer required.

```bash
docker image prune
```

Disable unused GitHub webhooks.

Revoke temporary access tokens and SSH credentials.

Remove cloud virtual machines, disks, public IP addresses, and other billable resources if the infrastructure was deployed on a cloud platform.

## 16. Learning Outcomes

After completing this project, you will have practical experience in:

- Enterprise Jenkins architecture.
- Distributed build execution.
- Continuous Integration and Continuous Delivery.
- Declarative pipeline development.
- Automated application compilation and testing.
- Artifact lifecycle management.
- Container image publication.
- Environment-based application deployment.
- Secure credential management.
- Production deployment approvals.
- Automated deployment rollback.
- Multibranch pipeline management.
- Jenkins Shared Libraries.
- Pipeline troubleshooting.
- Jenkins administration and recovery.

## 17. Official References

- [Jenkins Documentation](https://www.jenkins.io/doc/)
- [Jenkins Linux Installation](https://www.jenkins.io/doc/book/installing/linux/)
- [Jenkins Pipeline Syntax](https://www.jenkins.io/doc/book/pipeline/syntax/)
- [Jenkins Shared Libraries](https://www.jenkins.io/doc/book/pipeline/shared-libraries/)
- [Jenkins Credentials](https://www.jenkins.io/doc/book/using/using-credentials/)
- [Jenkins Distributed Builds](https://www.jenkins.io/doc/book/scaling/architecting-for-scale/)
- [Jenkins Backup](https://www.jenkins.io/doc/book/system-administration/backing-up/)
- [Apache Maven Documentation](https://maven.apache.org/guides/)
- [Spring Boot Documentation](https://docs.spring.io/spring-boot/)
- [Docker Documentation](https://docs.docker.com/)
- [GitHub Webhooks](https://docs.github.com/en/webhooks)

---

<div align="center">

**Enterprise CI/CD with Jenkins**

Part of the DevOps Advanced Projects Repository

[Back to Main Repository](../README.md)

</div>
