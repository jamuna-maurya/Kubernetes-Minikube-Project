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

<img width="1818" height="86" alt="Screenshot 2026-07-27 200447" src="https://github.com/user-attachments/assets/5d4fe7ec-a8d2-41c0-a4a0-605262daa0b4" />


---

## kubectl Version

<img width="1760" height="162" alt="Screenshot 2026-07-27 200506" src="https://github.com/user-attachments/assets/35dd78f3-fddd-4c38-9ccb-b96525fe31ae" />


---

## Minikube Version

<img width="1750" height="156" alt="Screenshot 2026-07-27 200518" src="https://github.com/user-attachments/assets/2c9985e4-8e2d-46cb-9630-975f5c5c5249" />


---

## Minikube Cluster Started

<img width="2308" height="850" alt="Screenshot 2026-07-27 200731" src="https://github.com/user-attachments/assets/5e872fc5-3feb-4a64-8f3b-5c45aa05bb63" />


---

## Cluster Information

<img width="2208" height="246" alt="Screenshot 2026-07-27 200832" src="https://github.com/user-attachments/assets/62846987-b2ca-452e-a592-aa0c1391d5f0" />


---

## Kubernetes Nodes

<img width="2100" height="176" alt="Screenshot 2026-07-27 200919" src="https://github.com/user-attachments/assets/c407be76-0994-4e7b-bd3a-06aafc4a9243" />


---

## Running Pods

<img width="1672" height="158" alt="Screenshot 2026-07-27 201015" src="https://github.com/user-attachments/assets/dfc75e42-f6c7-4d39-9da1-a6944fdf259b" />


---

## Deployment Created

<img width="1796" height="166" alt="Screenshot 2026-07-27 201147" src="https://github.com/user-attachments/assets/dd536547-1992-4279-b701-8b36123a61db" />


---

## Service Created

<img width="2148" height="124" alt="Screenshot 2026-07-27 201232" src="https://github.com/user-attachments/assets/4924651a-8ff9-4fd5-bb27-edf3a90534b0" />

<img width="2172" height="274" alt="Screenshot 2026-07-27 202153" src="https://github.com/user-attachments/assets/560ec325-2a69-472e-940a-f4a31ad00a18" />

---

## NGINX Application

<img width="2534" height="1122" alt="Screenshot 2026-07-27 202258" src="https://github.com/user-attachments/assets/866cbca1-5e8a-40cb-ad91-9b4e92a96a60" />


---

## Kubernetes namespace

<img width="1982" height="240" alt="Screenshot 2026-07-27 201304" src="https://github.com/user-attachments/assets/12375303-fae1-461f-b719-bef810c1d178" />


---

## Minikube Dashboard

<img width="2862" height="498" alt="Screenshot 2026-07-27 201405" src="https://github.com/user-attachments/assets/04cec9d1-0731-44cb-b2e9-657f2ac2aae4" />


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

