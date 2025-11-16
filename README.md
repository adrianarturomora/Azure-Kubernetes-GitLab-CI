# Azure Kubernetes GitLab CI/CD Pipeline Project

## Table of Contents
- [Project Overview](#project-overview)
- [Technologies Used](#technologies-used)
- [Architecture](#architecture)
- [Setup Instructions](#setup-instructions)
  - [Prerequisites](#prerequisites)
  - [Clone the Repository](#clone-the-repository)
  - [Azure Setup](#azure-setup)
  - [GitLab CI/CD Variables](#gitlab-cicd-variables)
- [Pipeline Workflow](#pipeline-workflow)
- [Kubernetes Deployment](#kubernetes-deployment)
- [Validation & Access](#validation--access)
- [Project Outcome](#project-outcome)
- [Future Improvements](#future-improvements)
- [Authors and Acknowledgment](#authors-and-acknowledgment)
- [License](#license)
- [Project Status](#project-status)

---

## Project Overview
This project demonstrates a complete end-to-end CI/CD pipeline for a Node.js application using GitLab CI/CD, deploying into Azure Kubernetes Service (AKS) with Azure Container Registry (ACR). The pipeline automatically:  

- Builds a Docker image of the Node.js app.  
- Pushes the image to Azure Container Registry.  
- Deploys or updates the application in AKS using Kubernetes manifests.  

This project is a practical example of modern DevOps practices with cloud-native deployment.

---

## Technologies Used
- **GitLab CI/CD** – Pipeline orchestration and automation  
- **Docker** – Containerization of the Node.js application  
- **Azure CLI** – Managing Azure resources programmatically  
- **Azure Container Registry (ACR)** – Private container image registry  
- **Azure Kubernetes Service (AKS)** – Managed Kubernetes cluster for deployment  
- **Kubernetes** – Container orchestration platform  
- **Node.js** – Sample application runtime  

---

## Architecture

GitLab CI/CD
|
|-- Build Stage --> Docker Image
| pushed to ACR
|
|-- Deploy Stage --> Kubernetes
Deployment to AKS


Pipeline flow:  
1. GitLab Pipeline triggers on push to `main` branch.  
2. Docker image is built and tagged using the commit SHA.  
3. Image is pushed to Azure Container Registry.  
4. AKS Cluster applies Kubernetes manifests from the repository (`k8s/`) to deploy or update the app.  

---

## Setup Instructions

### Prerequisites
- GitLab account with a project created  
- Azure subscription with permission to create ACR and AKS resources  
- Docker installed locally (optional, for local testing)  
- Node.js application (`nodes-aks-app`)  

### Clone the Repository
```bash
git clone <YOUR_REPO_URL>
cd azure-kubernetes-gitlab-ci
'''

### Azure Setup
Create Resource Group
```bash
az group create --name myResourceGroup --location eastus

Create Azure Container Registry
```bash
az acr create --resource-group myResourceGroup --name aksgitlabregistry --sku Basic

Create AKS Cluster
```bash
az aks create \
  --resource-group myResourceGroup \
  --name gitlabAksCluster \
  --node-count 1 \
  --generate-ssh-keys

Get AKS Credentials
```bash
az aks get-credentials --resource-group myResourceGroup --name gitlabAksCluster
kubectl get nodes

### GitLab CI/CD Variables
Set the following CI/CD variables in GitLab:
```bash
| Variable              | Description                                           | Masked? | Hidden? |
| --------------------- | ----------------------------------------------------- | ------- | ------- |
| AZURE_CLIENT_ID       | Azure Service Principal App ID                        | ✅       | ❌       |
| AZURE_CLIENT_SECRET   | Azure Service Principal Password                      | ✅       | ✅       |
| AZURE_TENANT_ID       | Azure Tenant ID                                       | ✅       | ❌       |
| AZURE_SUBSCRIPTION_ID | Azure Subscription ID                                 | ✅       | ❌       |
| ACR_LOGIN_SERVER      | ACR login server (e.g., aksgitlabregistry.azurecr.io) | ❌       | ❌       |
| IMAGE_NAME            | Name of Docker image (e.g., nodes-aks-app)            | ❌       | ❌       |
| K8S_CLUSTER_NAME      | Name of AKS cluster (e.g., gitlabAksCluster)          | ❌       | ❌       |
| K8S_RESOURCE_GROUP    | AKS resource group (e.g., myResourceGroup)            | ❌       | ❌       |

Note: Mask secrets like AZURE_CLIENT_SECRET to prevent exposure in CI/CD logs.

Pipeline Workflow
The GitLab CI/CD pipeline includes three stages:

Build
Builds the Node.js Docker image.
Tags the image with commit SHA.
Pushes the image to ACR.

Deploy
Logs into Azure using Service Principal.
Configures Kubernetes credentials for AKS.
Applies Kubernetes manifests from the k8s/ folder.

Validation
Verifies deployment and service using:

kubectl get pods
kubectl get service

Kubernetes Deployment
The k8s/ folder contains:
deployment.yaml – Defines the Node.js deployment with replicas, container image, and ports
service.yaml – Exposes the deployment as a LoadBalancer service
Example deployment.yaml snippet:

apiVersion: apps/v1
kind: Deployment
metadata:
  name: nodes-aks-app
spec:
  replicas: 1
  selector:
    matchLabels:
      app: nodes-aks-app
  template:
    metadata:
      labels:
        app: nodes-aks-app
    spec:
      containers:
      - name: nodes-aks-app
        image: aksgitlabregistry.azurecr.io/nodes-aks-app:latest
        ports:
        - containerPort: 3000

Validation & Access
Check Pods

kubectl get pods

Check Service

kubectl get service nodes-aks-app-service

Access Application
Use the external IP provided by:

kubectl get service

Example: http://<EXTERNAL-IP>:80

Project Outcome
Fully automated CI/CD pipeline for a Node.js application
Containerized application deployed in Azure Kubernetes Service
Demonstrates ability to integrate GitLab, Docker, Azure, and Kubernetes
Resume-ready example of cloud-native DevOps workflow

Future Improvements
Add Helm charts for more flexible deployments
Implement rolling updates and canary deployments
Add unit tests and linting in the pipeline
Add auto-scaling for AKS deployment
Integrate monitoring and logging with Prometheus & Grafana



Show your appreciation to those who have contributed to the proj## License
For open source projects, say how it is 

## Project status
If you have run out of energy or time for your project, put a note at the top of the README saying that development has slowed down or stopped completely. Someone may choose to fork your project or volunteer to step in as a maintainer or owner, allowing your project to keep going. You can also make an explicit request for maintainers.
