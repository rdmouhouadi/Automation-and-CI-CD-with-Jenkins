# 📘 My Notes — Jenkins CI/CD Summary

A simplified explanation of all Jenkins concepts used in this project.

---

## 🧩 What is Jenkins?
Open-source automation server for CI/CD.  
Runs jobs that automate build, test, package, deploy.

---

## 🔐 Jenkins Installation Flow
1. Install Java  
2. Install Jenkins package  
3. Unlock Jenkins using admin password  
4. Install recommended plugins  
5. Configure global tools (Git, JDK, Maven, Node, Docker)

---

## 🧱 Jenkins Jobs
### Freestyle Job
Simple GUI-based job.  
Useful for:  
- running basic scripts  
- learning Jenkins  
- manual pipelines

### Pipeline Job
Uses **Jenkinsfile**.  
More powerful and automated.  
Supports version-controlled pipelines.

### Multibranch Pipeline
Auto-detects branches.  
Runs pipelines per branch.  
Used for PR workflows and GitOps.

---

## 📦 Jenkinsfile
A script defining CI/CD logic.  
Common stages:
- Checkout  
- Build  
- Test  
- Package  
- Docker Build  
- Deploy  

---

## 🐳 Docker and Jenkins
To build Docker images inside Jenkins:
- Jenkins must access Docker daemon  
- Jenkins user needs to be in `docker` group  
- Jenkinsfile runs docker build/push commands

---

## 🔐 Credentials
Jenkins stores secrets securely:
- GitHub tokens  
- DockerHub passwords  
- Nexus credentials  

Used inside pipelines with:
```groovy
withCredentials()
```

---

## 🌐 Webhooks
GitHub notifies Jenkins after new commits.  
Triggers automatic builds:
```
http://jenkins-server/github-webhook/
```

---

## 📚 Shared Libraries
Reusable pipeline code.  
Stores functions like:
- buildApp()  
- tagVersion()  
- sendSlack()  

Improves consistency across pipelines.

---

## 🗃️ Nexus + Jenkins
Nexus can store:
- Build artifacts  
- Docker images  
- Dependencies  
Jenkins pushes build outputs to Nexus.

---

## 🧪 Versioning
Common techniques:
- Semantic Versioning (1.4.2)  
- Timestamp versioning  
- Git commit based tags  

Jenkins can automate versioning inside pipelines.

---