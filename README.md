# 📌 CI/CD with Jenkins — End-to-End Automation Project

A complete DevOps project focused on building CI/CD pipelines using **Jenkins**, integrating Docker, GitHub, Nexus, versioning automation, shared libraries, and webhook-based builds.  
This project demonstrates real-world CI/CD pipeline design exactly as used in modern software delivery teams.

The code used in this project can be found in my dedicated (Gitlab repo)[https://gitlab.com/rdmouhouadi/java-maven-app]

---

## 🔍 Problem Statement / Background (Situation)

Modern software development requires **continuous testing, delivery, and deployment**. Manual builds and deployments are slow, error-prone, and inconsistent.  
Jenkins is one of the most widely used CI/CD engines, enabling teams to:

- Automate builds  
- Automate testing and packaging  
- Integrate with Docker, Git, Nexus, and cloud environments  
- Trigger builds automatically using webhooks  
- Reuse pipeline logic with shared libraries  
- Manage versioning consistently

This project is composed of **multiple real-world mini-projects**, each building on the previous one:

### **1️⃣ Jenkins Installation & Setup**
- Install Jenkins on a DigitalOcean Droplet  
- Secure Jenkins and install required plugins  
- Configure Jenkins global tools (JDK, Git, Docker, Node, Maven)

### **2️⃣ Make Docker Available Inside Jenkins**
- Allow Jenkins user to run Docker commands  
- Run Jenkins pipelines that build Docker images  
- Push images to DockerHub or Nexus Registry

### **3️⃣ Build Tools Integration**
- Configure Jenkins for Node.js  
- Configure Maven  
- Configure Gradle  
- Use Jenkins to build sample Java and Node applications

### **4️⃣ Freestyle Job → Automated Build**
- Create a Freestyle job triggered by Git updates  
- Package Java/Node app using Jenkins  
- Archive artifacts automatically

### **5️⃣ Scripted Pipeline**
- Convert Freestyle logic into a Pipeline (Jenkinsfile)  
- Add stages: checkout → build → test → package → deliver

### **6️⃣ Docker Build & Push Pipeline**
- Build a Docker image inside Jenkins  
- Tag it with version, commit hash, or timestamp  
- Push it to DockerHub or Nexus private registry

### **7️⃣ Shared Libraries**
- Create reusable pipeline functions  
- Cleanup functions, versioning functions, slack notifications  
- Call shared library methods inside Jenkinsfile

### **8️⃣ Multi-branch Pipeline + Webhooks**
- Configure GitHub webhooks  
- Auto-create pipelines for each branch  
- Run PR builds, branching workflows, automated versioning

Together, these mini-projects form one complete **CI/CD automation ecosystem**.

---

## 🎯 Objective / Goal (Task)

- Install and configure Jenkins on a cloud server  
- Automate build, test, package, and deploy steps  
- Build and push Docker images from Jenkins  
- Configure versioning automation  
- Implement shared libraries for reusable pipeline logic  
- Use webhooks to trigger pipelines automatically  
- Understand Freestyle, Pipeline, and Multibranch jobs  
- Store and retrieve build artifacts using Nexus

### ✔ Success Criteria
- Jenkins accessible through public IP  
- Freestyle job created and working  
- Jenkinsfile pipeline running end-to-end  
- Docker available inside Jenkins  
- Docker images built and pushed successfully  
- Shared library configured and used  
- Webhooks triggering builds from GitHub  
- Multibranch pipeline detecting all branches

---

## ⚙️ Implementation / Roadmap (Action)

### **Tech Stack**
- Jenkins  
- Docker & DockerHub  
- Nexus Repository Manager  
- GitHub  
- Java, Maven, Gradle  
- Node.js  
- DigitalOcean Droplet (Ubuntu)  

---

### **Features**
- Jenkins installation & plugin setup  
- Jenkins global tools configuration  
- Freestyle + Pipeline + Multibranch jobs  
- Dockerized CI pipelines  
- Build & push Docker images  
- Using Nexus as an artifact registry  
- Shared library for pipeline reusability  
- GitHub webhook automation  
- Versioning: semantic + timestamp-based  

---

### **Challenges**
- Allowing Jenkins to access Docker socket securely  
- Avoiding permission errors with Jenkins user  
- Correctly writing Jenkinsfile syntax  
- Configuring credentials for GitHub, DockerHub, Nexus  
- Ensuring pipeline portability  
- Triggering builds reliably via GitHub webhooks  
- Designing reusable shared library functions  

---

### **Roadmap**
1. ✅ Install & configure Jenkins  
2. ✅ Add Docker support to Jenkins  
3. ✅ Build Java & Node apps with Jenkins  
4. ✅ Create first Freestyle job  
5. ✅ Write Jenkinsfile (scripted pipeline)  
6. ✅ Build & push Docker images to registries  
7. ✅ Implement shared libraries  
8. ✅ Switch pipelines from Scripted → Declarative  
9. ✅ Add automated deployment stage    

---

## 📊 Results (Results)

### **Output / Deliverables**
- Jenkins running in production  
- Multiple working build pipelines  
- Fully configured toolchain for CI/CD  
- Docker integration + image publishing  
- Shared library repository  
- Automated builds triggered via GitHub  
- Real-world Jenkinsfile samples  

### **Demo / Screenshots**
See the **Screenshot** folder

---

## 👤 Author
**Richie MOUHOUADI** 

---

## 🙏 Acknowledgements
- Jenkins documentation  
- CloudBees best practices  
- Docker official docs  
- TWN DevOps Bootcamp  
