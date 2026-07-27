# Kubernetes Cluster Setup Using Minikube

## Project Overview

This project demonstrates how to set up a local Kubernetes cluster using **Minikube** and **kubectl** on Ubuntu. After creating the cluster, a sample **NGINX** application is deployed and exposed using a Kubernetes Service.

---

## Objective

- Install Docker
- Install kubectl
- Install Minikube
- Create a Kubernetes cluster
- Verify cluster and nodes
- Deploy a sample NGINX application
- Expose the application using a NodePort Service

---

## Technologies Used

- Ubuntu 24.04 LTS
- Docker
- Kubernetes
- Minikube
- kubectl
- NGINX

---

## Project Architecture

```
               +------------------+
               |     Developer    |
               +---------+--------+
                         |
                         |
                         v
                +----------------+
                |   kubectl CLI  |
                +--------+-------+
                         |
                         |
                         v
              +----------------------+
              | Kubernetes Cluster   |
              |      (Minikube)      |
              +-----+-----------+----+
                    |           |
                    |           |
              +-----v----+ +----v-----+
              | NGINX Pod| | Service  |
              +----------+ +----------+
                    |
                    |
                    v
               Web Browser
```

---

# Prerequisites

- Ubuntu 24.04
- Docker Installed
- Internet Connection
- Minimum 2 CPU
- Minimum 4 GB RAM

---

# Installation

## Update System

```bash
sudo apt update
sudo apt upgrade -y
```

---

## Install Docker

```bash
sudo apt install docker.io -y

sudo systemctl enable docker

sudo systemctl start docker
```

Verify

```bash
docker --version
```

---

## Install kubectl

```bash
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"

chmod +x kubectl

sudo mv kubectl /usr/local/bin/
```

Verify

```bash
kubectl version --client
```

---

## Install Minikube

```bash
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64

sudo install minikube-linux-amd64 /usr/local/bin/minikube
```

Verify

```bash
minikube version
```

---

# Start Kubernetes Cluster

```bash
minikube start --driver=docker
```

---

# Verify Cluster

```bash
kubectl cluster-info

kubectl get nodes
```

Expected Output

```
NAME        STATUS   ROLES           AGE
minikube    Ready    control-plane
```

---

# Deploy Sample Application

Create Deployment

```bash
kubectl create deployment nginx --image=nginx
```

Check Deployment

```bash
kubectl get deployments
```

Check Pods

```bash
kubectl get pods
```

Expose Deployment

```bash
kubectl expose deployment nginx --type=NodePort --port=80
```

Check Service

```bash
kubectl get svc
```

Open Application

```bash
minikube service nginx
```

---

# Useful Commands

```bash
kubectl get nodes

kubectl get pods

kubectl get deployments

kubectl get svc

kubectl describe pod <pod-name>

kubectl logs <pod-name>

kubectl delete deployment nginx

kubectl delete svc nginx

minikube stop

minikube delete
```

---

# Project Structure

```
Kubernetes-Minikube-Project
│
├── README.md
├── screenshots
│   ├── 01-docker-version.png
│   ├── 02-kubectl-version.png
│   ├── 03-minikube-version.png
│   ├── 04-minikube-start.png
│   ├── 05-cluster-info.png
│   ├── 06-get-nodes.png
│   ├── 07-get-pods.png
│   ├── 08-deployment.png
│   ├── 09-service.png
│   ├── 10-nginx-homepage.png
│   └── 11-dashboard.png
│
└── commands.txt
```

---

# Screenshots

## Docker Version

![Docker Version](screenshots/01-docker-version.png)

---

## kubectl Version

![kubectl Version](screenshots/02-kubectl-version.png)

---

## Minikube Version

![Minikube Version](screenshots/03-minikube-version.png)

---

## Minikube Cluster Started

![Minikube Start](screenshots/04-minikube-start.png)

---

## Cluster Information

![Cluster Info](screenshots/05-cluster-info.png)

---

## Kubernetes Nodes

![Nodes](screenshots/06-get-nodes.png)

---

## Running Pods

![pods](screenshots/07-get-pods.png)

---

## Deployment Created

![Deployment](screenshots/08-deployment.png)

---

## Service Created

![Service](screenshots/09-service.png)

---

## NGINX Application

![NGINX](screenshots/10-nginx-homepage.png)

---

## Minikube Dashboard

![Dashboard](screenshots/11-dashboard.png)

---

# Expected Output

- Docker installed successfully
- kubectl installed successfully
- Minikube installed successfully
- Kubernetes cluster created
- Node status is Ready
- NGINX deployment created
- Kubernetes Service created
- Application accessible through browser
- Cluster verified successfully

---

# Learning Outcomes

After completing this project, you will be able to:

- Understand Kubernetes architecture
- Create a local Kubernetes cluster
- Manage Pods and Deployments
- Create Kubernetes Services
- Deploy containerized applications
- Verify Kubernetes resources
- Use Minikube for local development

---

# Author

**Jeny**

DevOps Engineer

GitHub: https://github.com/your-username

LinkedIn: https://linkedin.com/in/your-profile

---

