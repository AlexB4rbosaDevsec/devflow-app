# 🚀 DevFlow — End-to-End DevOps CI/CD Pipeline with Kubernetes, Jenkins & Kaniko

## 📌 Overview

**DevFlow** is a production-like DevOps pipeline designed to demonstrate a complete CI/CD workflow using modern cloud-native tools.

This project simulates a real-world deployment pipeline, where application code is automatically built, containerized, and deployed into a Kubernetes cluster using **Jenkins**, **Kaniko**, and **Kubernetes**.

> ⚡ Built with a focus on automation, scalability, and real DevOps practices.

---

## 🧠 Architecture

```text
Developer → GitHub → Jenkins → Kaniko → Container Image → Kubernetes → Application Running
```

### Flow:

1. Developer pushes code to GitHub
2. Jenkins pipeline is triggered
3. Jenkins clones the repository
4. Kaniko builds the Docker image (without Docker daemon)
5. Image is pushed to container registry
6. Kubernetes deploys/updates the application
7. Application becomes accessible via Service/Ingress

---

## 🛠️ Tech Stack

| Category          | Tool                          |
| ----------------- | ----------------------------- |
| CI/CD             | Jenkins                       |
| Container Build   | Kaniko                        |
| Container Runtime | Kubernetes (Minikube)         |
| Version Control   | Git + GitHub                  |
| Orchestration     | Kubernetes                    |
| Automation        | PowerShell                    |
| Networking        | Kubernetes Services & Ingress |

---

## 📁 Project Structure

```bash
devflow/
│
├── apps/
│   └── sample-app/          # Application source code
│
├── k8s/
│   ├── apps/
│   │   ├── deployment.yaml # App deployment
│   │   ├── service.yaml    # App service
│   │   └── kaniko-job.yaml # Image build job
│   │
│   ├── jenkins/
│   │   └── jenkins.yaml    # Jenkins deployment
│   │
│   └── ingress/
│       └── test-ingress.yaml
│
├── .github/workflows/
│   └── deploy.yml          # GitHub Actions (optional CI)
│
├── Jenkinsfile            # Jenkins pipeline definition
├── deploy.ps1             # Automation script
└── README.md
```

---

## ⚙️ Key Features

✅ End-to-End CI/CD pipeline
✅ Kubernetes-native deployment
✅ Dockerless image build with Kaniko
✅ Automated Jenkins pipeline
✅ Infrastructure as Code (YAML manifests)
✅ Local cluster with Minikube
✅ Scalable and production-inspired setup

---

## 🚀 Getting Started

### 1. Prerequisites

* Docker
* Minikube
* kubectl
* Git
* Jenkins (deployed in cluster)

---

### 2. Start Kubernetes Cluster

```bash
minikube start --cpus=4 --memory=8192 --driver=docker
```

---

### 3. Deploy Application

```bash
kubectl apply -f k8s/apps/
```

---

### 4. Deploy Jenkins

```bash
kubectl apply -f k8s/jenkins/
```

---

### 5. Access Jenkins

```bash
minikube service jenkins -n jenkins
```

---

### 6. Run Pipeline

* Create a Pipeline Job in Jenkins
* Point to repository:

```text
https://github.com/YOUR_USERNAME/devflow-app.git
```

* Use `Jenkinsfile`

---

## 🔄 CI/CD Pipeline (Jenkinsfile)

### Stages:

* **Clone** → Pull source code from GitHub
* **Build** → Build container image using Kaniko
* **Deploy** → Apply Kubernetes manifests

---

## 🧪 Observability

Check resources:

```bash
kubectl get pods -A
kubectl get services -A
kubectl logs -f <pod>
```

---

## ⚠️ Known Challenges & Solutions

| Issue                   | Solution                                           |
| ----------------------- | -------------------------------------------------- |
| Kaniko Dockerfile error | Ensure correct `--context` and `--dockerfile` path |
| Jenkins pod crash       | Recreate deployment                                |
| Git branch mismatch     | Use `main` instead of `master`                     |

---

## 📈 Improvements (Future Work)

* Add Helm charts
* Integrate ArgoCD (GitOps)
* Add monitoring (Prometheus + Grafana)
* Use external container registry (ECR/GCR/Docker Hub)
* Implement secrets management (Vault/K8s Secrets)

---

## 🧑‍💻 Author

**Alex Barbosa**
DevOps Engineer

* GitHub: https://github.com/AlexB4rbosaDevsec

---

## 💬 Final Thoughts

This project was built to demonstrate **real DevOps skills**, not just theory.

It covers:

* CI/CD automation
* Kubernetes deployments
* Container image building without Docker
* Troubleshooting real-world issues

> 💡 “DevOps is not about tools — it's about automation, reliability, and speed.”

---

## ⭐ If you found this useful

Give it a ⭐ on GitHub and connect with me!
