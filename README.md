<div align="center">

<img src="./assets/devops-banner.jpeg" alt="DevOps Advanced Projects" width="100%">

# DevOps — Advanced Projects

**Production-oriented engineering labs for modern infrastructure and software delivery.**

![Projects](https://img.shields.io/badge/Projects-36-0F172A?style=flat-square)
![Level](https://img.shields.io/badge/Level-Advanced-0F172A?style=flat-square)
![Approach](https://img.shields.io/badge/Approach-Hands--on-0F172A?style=flat-square)
![Contributions](https://img.shields.io/badge/Contributions-Welcome-15803D?style=flat-square)

![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square)
![GCP](https://img.shields.io/badge/Google_Cloud-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white)
![Argo CD](https://img.shields.io/badge/Argo_CD-EF7B4D?style=flat-square&logo=argo&logoColor=white)

[Overview](#overview) · [Project Index](#project-index) · [Technology Stack](#technology-stack) · [Prerequisites](#prerequisites) · [Getting Started](#getting-started) · [Contributing](#contributing)

</div>

---

## Overview

**DevOps Advanced Projects** is a structured, hands-on repository focused on building and implementing **real-world DevOps and cloud-native engineering projects**.

The repository goes beyond basic tool demonstrations and focuses on production-oriented architectures, automation, security, scalability, reliability, observability, and operational practices.

Projects cover the complete DevOps lifecycle — from source code management and CI/CD to infrastructure automation, Kubernetes, DevSecOps, GitOps, cloud networking, observability, platform engineering, SRE, disaster recovery, and cost optimization.

Each project is organized into its own folder with a dedicated `README.md` containing architecture diagrams, implementation steps, configuration files, automation scripts, security practices, troubleshooting guidance, and real-world engineering considerations.

<details>
<summary><strong>Engineering competencies covered</strong></summary>

- Designing production-oriented CI/CD pipelines using Jenkins, GitHub Actions, and Azure DevOps
- Automating cloud infrastructure using Terraform, Terragrunt, and Ansible
- Building and managing production Kubernetes platforms across AWS, Azure, and GCP
- Implementing GitOps workflows using Argo CD and Helm
- Building secure DevSecOps pipelines with SAST, SCA, IaC, container, and supply-chain security
- Implementing Kubernetes security, RBAC, policy enforcement, secrets management, and runtime protection
- Building complete observability platforms using Prometheus, Grafana, Loki, and OpenTelemetry
- Designing secure cloud networking and microservices architectures
- Implementing service mesh and event-driven architectures
- Building internal developer platforms using Backstage and Crossplane
- Applying SRE principles including SLI, SLO, incident management, and reliability engineering
- Implementing disaster recovery, chaos engineering, and high-availability architectures
- Applying FinOps practices for cloud cost optimization and resource management

</details>

## Engineering Lifecycle

```mermaid
flowchart LR
    A[Source Control] --> B[CI/CD]
    B --> C[Security Validation]
    C --> D[Artifact Registry]
    D --> E[GitOps and Delivery]
    E --> F[Cloud and Kubernetes]
    F --> G[Observability]
    G --> H[SRE and Optimization]
    H --> A
    I[Infrastructure as Code] --> F
```

## Project Index

The 36 projects are organized into nine engineering domains. Select a project title to open its dedicated lab.

### Systems, Version Control & CI/CD

| No. | Project |
| :---: | :--- |
| 01 | [Linux System Administration and Automation](./Linux%20System%20Administration%20and%20Automation/) |
| 02 | [Git, GitHub and Advanced Version Control](./Git%20GitHub%20and%20Advanced%20Version20%Control/) |
| 03 | [Enterprise CI/CD with Jenkins](./Enterprise%20CI%20CD%20with%20Jenkins/) |
| 04 | [Cloud CI/CD with GitHub Actions](./Cloud%20CI%20CD%20with%20GitHub%20Actions/) |
| 05 | [Enterprise CI/CD with Azure DevOps](./Enterprise%20CI%20CDwith%20Azure%20DevOps/) |

### Containers & Infrastructure Automation

| No. | Project |
| :---: | :--- |
| 06 | [Docker Containerization and Registry Management](./06-Docker-Containerization-and-Registry-Management/) |
| 07 | [Infrastructure as Code with Terraform](./07-Infrastructure-as-Code-with-Terraform/) |
| 08 | [Advanced Terraform with Terragrunt and Modules](./08-Advanced-Terraform-with-Terragrunt-and-Modules/) |
| 09 | [Configuration Management with Ansible](./09-Configuration-Management-with-Ansible/) |
| 10 | [Multi-Cloud Infrastructure Automation](./10-Multi-Cloud-Infrastructure-Automation/) |

### Kubernetes & Cloud-Native Platforms

| No. | Project |
| :---: | :--- |
| 11 | [Production Kubernetes Platform](./11-Production-Kubernetes-Platform/) |
| 12 | [AWS EKS Production Platform](./12-AWS-EKS-Production-Platform/) |
| 13 | [Azure AKS Production Platform](./13-Azure-AKS-Production-Platform/) |
| 14 | [GCP GKE Production Platform](./14-GCP-GKE-Production-Platform/) |
| 15 | [Kubernetes Networking and Storage](./15-Kubernetes-Networking-and-Storage/) |
| 16 | [Kubernetes Autoscaling and Resource Optimization](./16-Kubernetes-Autoscaling-and-Resource-Optimization/) |
| 17 | [Kubernetes Security, RBAC and Policy Governance](./17-Kubernetes-Security-RBAC-and-Policy-Governance/) |
| 18 | [Kubernetes Operators and Custom Resources](./18-Kubernetes-Operators-and-Custom-Resources/) |

### GitOps & Progressive Delivery

| No. | Project |
| :---: | :--- |
| 19 | [GitOps with Argo CD and Helm](./19-GitOps-with-Argo-CD-and-Helm/) |
| 20 | [Progressive Delivery and Automated Rollbacks](./20-Progressive-Delivery-and-Automated-Rollbacks/) |

### DevSecOps & Security Engineering

| No. | Project |
| :---: | :--- |
| 21 | [End-to-End DevSecOps Pipeline](./21-End-to-End-DevSecOps-Pipeline/) |
| 22 | [Application and Dependency Security](./22-Application-and-Dependency-Security/) |
| 23 | [Container and Kubernetes Security](./23-Container-and-Kubernetes-Security/) |
| 24 | [Infrastructure and Cloud Security](./24-Infrastructure-and-Cloud-Security/) |
| 25 | [Software Supply Chain Security](./25-Software-Supply-Chain-Security/) |
| 26 | [Enterprise Secrets Management with Vault](./26-Enterprise-Secrets-Management-with-Vault/) |

### Observability & Diagnostics

| No. | Project |
| :---: | :--- |
| 27 | [Complete Observability with Prometheus, Grafana and OpenTelemetry](./27-Complete-Observability-with-Prometheus-Grafana-and-OpenTelemetry/) |
| 28 | [Centralized Logging and Distributed Tracing](./28-Centralized-Logging-and-Distributed-Tracing/) |

### Networking, Microservices & Platform Engineering

| No. | Project |
| :---: | :--- |
| 29 | [Advanced Cloud Networking and Security](./29-Advanced-Cloud-Networking-and-Security/) |
| 30 | [Microservices, API Gateway and Service Mesh](./30-Microservices-API-Gateway-and-Service-Mesh/) |
| 31 | [Event-Driven Microservices with Kafka](./31-Event-Driven-Microservices-with-Kafka/) |
| 32 | [Platform Engineering with Backstage and Crossplane](./32-Platform-Engineering-with-Backstage-and-Crossplane/) |

### Data, FinOps & Reliability Engineering

| No. | Project |
| :---: | :--- |
| 33 | [Cloud Database, Caching and High Availability](./33-Cloud-Database-Caching-and-High-Availability/) |
| 34 | [FinOps, Cloud Cost Optimization and Resource Management](./34-FinOps-Cloud-Cost-Optimization-and-Resource-Management/) |
| 35 | [Disaster Recovery, Chaos Engineering and SRE](./35-Disaster-Recovery-Chaos-Engineering-and-SRE/) |

### Integrated Capstone

| No. | Project |
| :---: | :--- |
| 36 | [End-to-End Production DevOps Capstone](./36-End-to-End-Production-DevOps-Capstone/) |

## Project Scope

Expand a domain to review the individual project descriptions.

<details>
<summary><strong>Systems, Version Control & CI/CD — Projects 01–05</strong></summary>

**01. [Linux System Administration and Automation](./Linux%20System%20Administration%20and%20Automation/)**

This section focuses on advanced Linux administration and automation — system management, users and permissions, processes, services, networking, storage, troubleshooting, and Bash scripting required for modern DevOps environments.

**02. [Git, GitHub and Advanced Version Control](./02-Git-GitHub-and-Advanced-Version-Control/)**

This section covers advanced Git and GitHub workflows used in professional software development and DevOps environments, including branching strategies, pull requests, repository management, release and hotfix workflows, collaboration, and repository security.

**03. [Enterprise CI/CD with Jenkins](./03-Enterprise-CI-CD-with-Jenkins/)**

This section focuses on building enterprise-grade CI/CD pipelines using Jenkins. It covers automated builds, testing, artifact management, Docker integration, pipeline automation, distributed builds, credentials, and secure deployment workflows.

**04. [Cloud CI/CD with GitHub Actions](./04-Cloud-CI-CD-with-GitHub-Actions/)**

This section explores modern CI/CD automation using GitHub Actions, including workflows, reusable pipelines, secrets, environments, container builds, security scanning, cloud deployments, and Kubernetes integration.

**05. [Enterprise CI/CD with Azure DevOps](./05-Enterprise-CI-CD-with-Azure-DevOps/)**

This section covers enterprise software delivery using Azure DevOps — Azure Repos, Azure Boards, Azure Pipelines, Azure Artifacts, environments, approvals, Azure Container Registry, AKS, Key Vault, and automated deployment strategies.

</details>

<details>
<summary><strong>Containers & Infrastructure Automation — Projects 06–10</strong></summary>

**06. [Docker Containerization and Registry Management](./06-Docker-Containerization-and-Registry-Management/)**

This section focuses on production containerization using Docker. It covers image creation, multi-stage builds, networking, volumes, Docker Compose, image optimization, registries, and container lifecycle management.

**07. [Infrastructure as Code with Terraform](./07-Infrastructure-as-Code-with-Terraform/)**

This section introduces production-oriented Infrastructure as Code using Terraform. It covers providers, resources, variables, modules, state management, remote backends, workspaces, infrastructure automation, and CI/CD integration.

**08. [Advanced Terraform with Terragrunt and Modules](./08-Advanced-Terraform-with-Terragrunt-and-Modules/)**

This section focuses on enterprise Terraform architecture using Terragrunt and reusable modules. It covers environment separation, dependency management, DRY infrastructure, remote state, module design, and scalable infrastructure organization.

**09. [Configuration Management with Ansible](./09-Configuration-Management-with-Ansible/)**

This section covers infrastructure and configuration automation using Ansible, including inventories, playbooks, roles, server provisioning, application deployment, configuration management, automation, and secure secret handling.

**10. [Multi-Cloud Infrastructure Automation](./10-Multi-Cloud-Infrastructure-Automation/)**

This section focuses on designing and automating infrastructure across AWS, Microsoft Azure, and Google Cloud Platform using Infrastructure as Code and reusable cloud architecture patterns.

</details>

<details>
<summary><strong>Kubernetes & Cloud-Native Platforms — Projects 11–18</strong></summary>

**11. [Production Kubernetes Platform](./11-Production-Kubernetes-Platform/)**

This section focuses on designing and operating production-grade Kubernetes environments. It covers cluster architecture, workloads, Services, ConfigMaps, Secrets, scheduling, Helm, networking, storage, security, and application deployment.

**12. [AWS EKS Production Platform](./12-AWS-EKS-Production-Platform/)**

This section focuses on building production Kubernetes infrastructure on Amazon EKS. It covers AWS networking, IAM, managed node groups, load balancing, autoscaling, storage, security, monitoring, and cloud-native Kubernetes operations.

**13. [Azure AKS Production Platform](./13-Azure-AKS-Production-Platform/)**

This section focuses on building production Kubernetes infrastructure using Azure Kubernetes Service. It covers Azure networking, managed identities, Azure Container Registry, ingress, autoscaling, monitoring, security, and Kubernetes operations.

**14. [GCP GKE Production Platform](./14-GCP-GKE-Production-Platform/)**

This section focuses on deploying and operating production Kubernetes workloads on Google Kubernetes Engine. It covers GCP networking, IAM, load balancing, autoscaling, storage, monitoring, and security.

**15. [Kubernetes Networking and Storage](./15-Kubernetes-Networking-and-Storage/)**

This section explores advanced Kubernetes networking and storage concepts, including Services, DNS, Ingress, CNI, Network Policies, persistent volumes, PVCs, StorageClasses, CSI drivers, and stateful workloads.

**16. [Kubernetes Autoscaling and Resource Optimization](./16-Kubernetes-Autoscaling-and-Resource-Optimization/)**

This section focuses on optimizing Kubernetes workloads using resource requests and limits, QoS classes, Horizontal Pod Autoscaler, Vertical Pod Autoscaler, KEDA, Karpenter, and cluster-level scaling strategies.

**17. [Kubernetes Security, RBAC and Policy Governance](./17-Kubernetes-Security-RBAC-and-Policy-Governance/)**

This section covers securing Kubernetes environments using RBAC, Service Accounts, Network Policies, Pod Security, admission control, Kyverno, OPA, policy enforcement, and least-privilege security practices.

**18. [Kubernetes Operators and Custom Resources](./18-Kubernetes-Operators-and-Custom-Resources/)**

This section explores advanced Kubernetes extensibility using Custom Resource Definitions and Operators. It covers controller patterns, reconciliation loops, custom resources, and automated application lifecycle management.

</details>

<details>
<summary><strong>GitOps & Progressive Delivery — Projects 19–20</strong></summary>

**19. [GitOps with Argo CD and Helm](./19-GitOps-with-Argo-CD-and-Helm/)**

This section focuses on implementing GitOps-based Kubernetes deployments using Argo CD and Helm. It covers declarative deployments, repository structures, application synchronization, drift detection, environment management, and automated delivery.

**20. [Progressive Delivery and Automated Rollbacks](./20-Progressive-Delivery-and-Automated-Rollbacks/)**

This section explores advanced deployment strategies including Canary and Blue/Green deployments, traffic shifting, automated analysis, progressive delivery, deployment verification, and automated rollback mechanisms.

</details>

<details>
<summary><strong>DevSecOps & Security Engineering — Projects 21–26</strong></summary>

**21. [End-to-End DevSecOps Pipeline](./21-End-to-End-DevSecOps-Pipeline/)**

This section focuses on integrating security throughout the software delivery lifecycle. It combines CI/CD, SAST, SCA, secret scanning, IaC security, container scanning, SBOM generation, image security, and policy enforcement.

**22. [Application and Dependency Security](./22-Application-and-Dependency-Security/)**

This section focuses on application security within DevOps pipelines, including SAST, software composition analysis, dependency scanning, OWASP security practices, vulnerability management, and secure development workflows.

**23. [Container and Kubernetes Security](./23-Container-and-Kubernetes-Security/)**

This section covers securing containerized workloads and Kubernetes environments using image scanning, runtime security, least privilege, admission policies, workload hardening, vulnerability management, and security best practices.

**24. [Infrastructure and Cloud Security](./24-Infrastructure-and-Cloud-Security/)**

This section focuses on securing cloud infrastructure using IAM, network security, WAF, security groups, cloud policies, Terraform security scanning, least-privilege architecture, and secure infrastructure design.

**25. [Software Supply Chain Security](./25-Software-Supply-Chain-Security/)**

This section focuses on securing the software supply chain using SBOMs, dependency provenance, artifact integrity, container image signing, Cosign, Syft, Grype, and modern software supply chain security practices.

**26. [Enterprise Secrets Management with Vault](./26-Enterprise-Secrets-Management-with-Vault/)**

This section focuses on centralized secrets management using HashiCorp Vault. It covers authentication methods, dynamic secrets, secret rotation, Kubernetes integration, policies, access control, and External Secrets.

</details>

<details>
<summary><strong>Observability & Diagnostics — Projects 27–28</strong></summary>

**27. [Complete Observability with Prometheus, Grafana and OpenTelemetry](./27-Complete-Observability-with-Prometheus-Grafana-and-OpenTelemetry/)**

This section focuses on building a complete observability platform using metrics, dashboards, alerts, application telemetry, infrastructure monitoring, Prometheus, Grafana, and OpenTelemetry.

**28. [Centralized Logging and Distributed Tracing](./28-Centralized-Logging-and-Distributed-Tracing/)**

This section focuses on centralized application and infrastructure logging and distributed tracing using Loki, ELK, OpenTelemetry, and Tempo to improve troubleshooting and visibility across distributed systems.

</details>

<details>
<summary><strong>Networking, Microservices & Platform Engineering — Projects 29–32</strong></summary>

**29. [Advanced Cloud Networking and Security](./29-Advanced-Cloud-Networking-and-Security/)**

This section covers advanced cloud networking across AWS, Azure, and GCP, including VPC/VNet architecture, routing, NAT, VPN, Transit Gateway, PrivateLink, Private Endpoints, DNS, load balancing, WAF, and network security.

**30. [Microservices, API Gateway and Service Mesh](./30-Microservices-API-Gateway-and-Service-Mesh/)**

This section focuses on production microservices architectures using API gateways, service discovery, traffic management, Istio, mTLS, retries, circuit breaking, load balancing, and secure service-to-service communication.

**31. [Event-Driven Microservices with Kafka](./31-Event-Driven-Microservices-with-Kafka/)**

This section explores event-driven architectures using Apache Kafka. It covers producers, consumers, topics, partitions, consumer groups, event processing, reliability, monitoring, and Kubernetes-based Kafka deployments.

**32. [Platform Engineering with Backstage and Crossplane](./32-Platform-Engineering-with-Backstage-and-Crossplane/)**

This section focuses on building Internal Developer Platforms using Backstage and Crossplane. It covers developer portals, self-service infrastructure, golden paths, templates, GitOps integration, and platform automation.

</details>

<details>
<summary><strong>Data, FinOps & Reliability Engineering — Projects 33–35</strong></summary>

**33. [Cloud Database, Caching and High Availability](./33-Cloud-Database-Caching-and-High-Availability/)**

This section focuses on highly available application data architectures using PostgreSQL, Redis, managed cloud databases, replication, backups, failover, caching, performance optimization, and disaster-resilient designs.

**34. [FinOps, Cloud Cost Optimization and Resource Management](./34-FinOps-Cloud-Cost-Optimization-and-Resource-Management/)**

This section focuses on managing and optimizing cloud costs through resource rightsizing, utilization analysis, autoscaling, Kubernetes cost optimization, budgets, resource governance, and FinOps practices.

**35. [Disaster Recovery, Chaos Engineering and SRE](./35-Disaster-Recovery-Chaos-Engineering-and-SRE/)**

This section focuses on building reliable and resilient production systems using backup and recovery, RTO/RPO, high availability, chaos engineering, SLI, SLO, error budgets, incident management, and reliability practices.

</details>

<details>
<summary><strong>Integrated Capstone — Projects 36–36</strong></summary>

**36. [End-to-End Production DevOps Capstone](./36-End-to-End-Production-DevOps-Capstone/)**

This final project combines the major concepts covered throughout the repository into a production-style DevOps platform — cloud infrastructure, CI/CD, DevSecOps, Kubernetes, GitOps, microservices, observability, security, autoscaling, databases, disaster recovery, and SRE.

</details>

## Technology Stack

| Engineering Domain | Technologies |
| :--- | :--- |
| Systems and Version Control | Linux, Bash, Git, GitHub |
| CI/CD | Jenkins, GitHub Actions, Azure DevOps |
| Containers and Registries | Docker, Docker Compose, Docker Hub, ECR, ACR, Artifact Registry |
| Infrastructure Automation | Terraform, Terragrunt, Ansible |
| Cloud Platforms | AWS, Microsoft Azure, Google Cloud |
| Kubernetes | EKS, AKS, GKE, Helm, KEDA, Karpenter |
| GitOps | Argo CD, Helm |
| Security and Governance | Vault, Kyverno, OPA, Cosign, Syft, Grype |
| Observability | Prometheus, Grafana, Loki, ELK, OpenTelemetry, Tempo |
| Distributed Systems | Istio, Apache Kafka |
| Platform Engineering | Backstage, Crossplane |
| Data Platforms | PostgreSQL, Redis |

## Project Documentation

Each project is organized in a dedicated directory with its own `README.md`. The intended documentation includes architecture, implementation steps, configuration files, automation scripts, security practices, and troubleshooting guidance.

## Prerequisites

- Basic understanding of DevOps and software development concepts
- Basic understanding of networking concepts such as IP addressing, DNS, routing, load balancing, and firewalls
- Familiarity with Linux commands and terminal usage
- Basic understanding of Git and GitHub workflows
- Familiarity with containers and Docker fundamentals
- Basic understanding of cloud computing concepts and at least one major cloud platform
- Basic understanding of YAML, JSON, and configuration files
- Familiarity with command-line tools and package managers
- Basic understanding of CI/CD concepts is recommended
- An active cloud account may be required for projects involving AWS, Azure, or GCP resources

Before diving in, make sure you have:

| **Requirement** | **Details** |
| ---------------- | ----------- |
| Cloud Account | AWS, Azure, and/or GCP account depending on the project |
| Linux Environment | Linux VM, WSL, or a Linux-based cloud instance |
| Git | Installed for cloning and managing the repository |
| GitHub Account | Required for cloning, CI/CD, GitOps, and contributing |
| Docker | Installed and configured for container-based projects |
| Kubernetes | Local Kubernetes environment such as Kind, Minikube, or Docker Desktop |
| kubectl | Installed and configured for Kubernetes projects |
| Terraform | Installed for Infrastructure as Code projects |
| Ansible | Installed for configuration management projects |
| Helm | Installed for Kubernetes package management |
| Cloud CLI | AWS CLI, Azure CLI, and/or Google Cloud CLI as required |
| Code Editor | VS Code or similar editor for YAML, Terraform, Dockerfiles, scripts, and configuration |
| Container Registry | Docker Hub, Amazon ECR, Azure ACR, or Google Artifact Registry where required |
| CI/CD Platform | Jenkins, GitHub Actions, or Azure DevOps depending on the project |

## Getting Started

```bash
# Clone this repository
git clone https://github.com/Irfaanpk/devops-engineering-portfolio.git

# Navigate into the project
cd devops-engineering-portfolio

# Explore the project structure
ls
```

Open the relevant project directory and follow its README. Install only the tools required for that lab.

> **Cloud cost and security:** Review resource pricing before deployment, remove unused lab resources, and never commit credentials or private keys.

## Contributing

Contributions are welcome!

If you have suggestions for improvements, new project ideas, better implementations, or find any issues, feel free to:

* Open an issue
* Submit a pull request
* Improve existing documentation
* Add new DevOps or DevSecOps projects
* Add architecture diagrams
* Improve automation scripts
* Add troubleshooting guides
* Improve security practices
* Add real-world implementation examples

Please keep contributions **production-oriented, technically accurate, well-documented, and consistent with the structure of this repository**.

---

<div align="center">

**Build. Automate. Secure. Observe. Scale.**

[Back to top](#devops--advanced-projects)

</div>
