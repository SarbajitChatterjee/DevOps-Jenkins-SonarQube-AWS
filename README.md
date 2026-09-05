# 🚀 Jenkins CI/CD Pipeline – SonarQube Quality Gate · Docker · AWS

[![Build Status](https://img.shields.io/badge/build-passing-brightgreen?style=for-the-badge&logo=jenkins&logoColor=white)](https://www.youtube.com/watch?v=361bfIvXMBI)  
[![Quality Gate](https://img.shields.io/badge/quality_gate-enabled-success?style=for-the-badge&logo=sonarqube&logoColor=white)]()  
[![Docker](https://img.shields.io/badge/container-deployed-blue?style=for-the-badge&logo=docker&logoColor=white)]()  
[![AWS](https://img.shields.io/badge/infrastructure-ec2-orange?style=for-the-badge&logo=amazon-aws&logoColor=white)]()

---

## 🎯 Project Overview
This repository demonstrates a robust **Commit-to-Deploy** pipeline designed to enforce code quality standards automatically. It integrates **Static Application Security Testing (SAST)** directly into the build process, ensuring that no vulnerable or "dirty" code is ever deployed to production containers.

### ⚙️ The Workflow
1.  **Event-Driven Trigger:** Code pushed to GitHub automatically triggers Jenkins via Webhooks.
2.  **Quality Governance:** The pipeline submits code to a **SonarQube Server** for deep analysis.
    * 🛑 **The Quality Gate:** The build utilizes a synchronous `waitForQualityGate()` step. It pauses execution until SonarQube returns a passing status via webhook.
    * **Fail-Fast Logic:** If the code fails the gate (e.g., Bugs > 0), the pipeline **aborts immediately**, preventing the creation of a bad Docker image.
3.  **Immutable Deployment:** Upon passing the gate, Jenkins builds a **Docker** container and deploys it to the AWS environment.

```mermaid
flowchart LR
  Dev[Developer Push] --> GH[GitHub]
  GH --> J[Jenkins Pipeline]
  J --> B[Build & Test]
  B --> S[SonarQube Scan]
  S --> Q{Quality Gate}
  Q -- pass --> D[Docker Image]
  D --> A[AWS Deploy]
  Q -- fail --> F[Fail Pipeline]
```

---

## 🧱 Repository Contents
* `Dockerfile` → Multi-stage build definition for the web application.
* `index.html` → Source code for the sample web application.
* `README.md` → Project documentation.

---

## 🔧 Implementation details
To replicate this architecture, the following infrastructure components are required:

1.  **CI Orchestrator:** Jenkins Server (hosted on AWS EC2).
2.  **Quality Server:** SonarQube instance with a configured **Webhook** (`/sonarqube-webhook/`) to communicate gate results back to the CI pipeline.
3.  **Deployment Target:** Docker host (AWS EC2) exposing port `8080`.

*The pipeline is designed to be "hands-off"—once code is committed, the system handles validation and deployment autonomously.*

---

## 💡 Technical Highlights
* **Automated Quality Control:** Demonstrates the use of Quality Gates to stop technical debt from leaking into production.
* **Containerization:** Implementation of Docker for consistent runtime environments.
* **Hybrid Cloud Ops:** Orchestrating workflows across GitHub, Jenkins, and AWS infrastructure.

---

## 🔮 Future Roadmap
* Migration from Freestyle Project to **Declarative Pipeline as Code (Jenkinsfile)**.
* Implementation of Kubernetes (EKS) for container orchestration and scaling.
* Integration of Prometheus/Grafana for pipeline monitoring.
