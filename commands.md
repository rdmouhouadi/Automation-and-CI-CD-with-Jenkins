# 📜 Jenkins CI/CD — Commands Reference

---

## 🧱 1. Install Jenkins

### Update system
```bash
sudo apt update
sudo apt upgrade -y
```

### Install dependencies
```bash
sudo apt install fontconfig openjdk-17-jre -y
```

### Add Jenkins repo
```bash
curl -fsSL https://pkg.jenkins.io/debian/jenkins.io.key | sudo tee \
  /usr/share/keyrings/jenkins-keyring.asc > /dev/null
```

```bash
echo deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] \
  https://pkg.jenkins.io/debian binary/ | sudo tee \
  /etc/apt/sources.list.d/jenkins.list > /dev/null
```

### Install Jenkins
```bash
sudo apt update
sudo apt install jenkins -y
```

### Start service
```bash
sudo systemctl start jenkins
sudo systemctl enable jenkins
```

### Check logs
```bash
sudo journalctl -u jenkins -f
```

---

## 🔑 2. Unlock Jenkins
```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

---

## 🐳 3. Enable Docker inside Jenkins

### Install Docker
```bash
sudo apt install docker.io -y
sudo usermod -aG docker jenkins
sudo systemctl restart docker
sudo systemctl restart jenkins
```

Test:
```bash
sudo su - jenkins
docker ps
```

---

## 📦 4. Clone repositories inside Jenkins
```bash
git clone https://github.com/<user>/<repo>.git
```

---

## 🧪 5. Jenkins build tools

### Maven build
```bash
mvn clean package
```

### Gradle build
```bash
./gradlew build
```

### Node app build
```bash
npm install
npm run build
```

---

## 🐳 6. Build Docker images inside Jenkins pipeline

```bash
docker build -t myapp:${BUILD_NUMBER} .
```

Tag:
```bash
docker tag myapp:${BUILD_NUMBER} username/myapp:${BUILD_NUMBER}
```

Push:
```bash
docker push username/myapp:${BUILD_NUMBER}
```

---

## 🔐 7. Jenkins Credential IDs

Add:
- dockerhub_credentials  
- github_credentials  
- nexus_credentials  

---

## 🌐 8. Webhook Setup

GitHub → Settings → Webhooks →  

```
http://<JENKINS_IP>:8080/github-webhook/
```

---

## 🧱 9. Shared Library Structure

```
(vars)
  buildApp.groovy
  versioning.groovy
src/
  org/company/utils.groovy
```

Usage:
```groovy
@Library('my-shared-library') _
buildApp()
```

---
