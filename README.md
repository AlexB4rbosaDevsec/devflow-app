\# 🚀 DevFlow - DevOps Pipeline Project



A complete DevOps project demonstrating CI/CD, containerization, and Kubernetes deployment using modern tools.



\---



\## 📌 Overview



This project simulates a real-world DevOps pipeline, including:



\- Application deployment with Kubernetes

\- CI/CD pipeline using Jenkins

\- GitHub integration

\- Container build strategy (Kaniko concept)

\- Local cluster using Minikube



\---



\## 🧰 Tech Stack



\- Docker

\- Kubernetes (Minikube)

\- Jenkins

\- Git \& GitHub

\- Kaniko (build strategy)

\- PowerShell



\---



\## ⚙️ Architecture





Developer → GitHub → Jenkins → Kubernetes (Minikube)





\---



\## 🚀 Features



\- Automated pipeline execution

\- Git-based trigger system

\- Kubernetes deployment manifests

\- Scalable architecture simulation

\- CI/CD workflow demonstration



\---



\## 📁 Project Structure





devflow/

│

├── apps/

│ └── sample-app/

│

├── k8s/

│ ├── apps/

│ └── jenkins/

│

├── .github/

│ └── workflows/

│

└── README.md





\---



\## ▶️ How to Run



\### 1. Start Minikube

```bash

minikube start

2\. Deploy Application

kubectl apply -f k8s/apps/

3\. Access the App

minikube service devflow-app -n apps

🔧 Jenkins Pipeline



The pipeline includes:



Source code checkout

Build simulation

Kubernetes deployment

📈 Purpose



This project was built as a DevOps portfolio project, demonstrating:



CI/CD concepts

Kubernetes usage

Infrastructure automation

Real-world workflow simulation

👨‍💻 Author



Alex Barbosa

DevOps \& CyberSecurity

