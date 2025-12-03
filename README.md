# 🚀 Jenkins CI/CD Pipeline – SonarQube · Docker · GitHub Webhooks on AWS 🎉

[![Build Status](https://img.shields.io/badge/build-passing-brightgreen?style=for-the-badge&logo=jenkins&logoColor=white)](https://www.youtube.com/watch?v=361bfIvXMBI)  
[![Code Quality](https://img.shields.io/badge/sonarqube-quality_gate_passed-brightgreen?style=for-the-badge&logo=sonarqube&logoColor=white)]()  
[![Docker](https://img.shields.io/badge/docker-deployed-blue?style=for-the-badge&logo=docker&logoColor=white)]()  
[![AWS](https://img.shields.io/badge/aws-cloud-orange?style=for-the-badge&logo=amazon-aws&logoColor=white)]()

---

## 🎯 What this project does  
This is a complete "Commit-to-Deploy" pipeline that enforces strict code quality standards before deployment.

1. **Trigger:** Push code to GitHub → **automatically triggers** the Jenkins build.
2. **Quality Check:** Jenkins sends code to **SonarQube** for analysis.
   - 🛑 **Quality Gate:** The pipeline *pauses* and waits for SonarQube's Pass/Fail result.
   - If bugs/vulnerabilities are found, the build **fails immediately**.
3. **Build & Deploy:** Only if the Quality Gate passes, Jenkins builds the **Docker** container and deploys it to AWS.
4. **Live:** Website is accessible at `http://<MY-JENKINS‑EC2‑IP>:8085`

---

## 🧱 What’s in the repo  
- `index.html` → sample website  
- `Dockerfile` → builds the site into a Docker image  
- `README.md` → this file  

---

## 🔧 Quick Start  
1. Clone this repo.  
2. Set up a Jenkins server on AWS and connect the GitHub webhook.  
3. Install SonarQube and configure the **Webhook** (`/sonarqube-webhook/`) to communicate Quality Gate results back to Jenkins.
4. Set up a Docker host on AWS: allow port 8085.  
5. Push a change → check Jenkins for the Quality Gate status → see your update live.

---

## 🎓 Why this belongs on your resume  
- Shows you know CI/CD end‑to‑end (Source → Analysis → Build → Deploy)
- Demonstrates **Automated Quality Governance** (preventing bad code from reaching production)
- Shows you can use Docker + AWS in a real‑world scenario  

---

## 🔮 What you could do next  
- Add tests & automate them  
- Deploy to Kubernetes instead of single EC2  
- Set up full monitoring & rollback pipeline
