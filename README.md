# Deploying 10 Microservices on Amazon EKS Using Jenkins CI/CD

## Project Overview

This project demonstrates the deployment of a containerized microservices application on Amazon Elastic Kubernetes Service (EKS) using Jenkins for Continuous Integration and Continuous Deployment (CI/CD).

The project involves setting up an AWS EC2 instance as a Jenkins server, configuring the required DevOps tools, creating an Amazon EKS cluster, configuring worker nodes, integrating Jenkins with GitHub, and deploying the microservices application to Kubernetes.

The Jenkins pipeline automates the deployment process by fetching application code from GitHub and deploying Kubernetes resources to the EKS cluster.

### Project Objectives

- Set up an AWS EC2 instance for Jenkins.
- Install and configure essential DevOps tools.
- Create an Amazon EKS Kubernetes cluster.
- Configure a managed node group.
- Integrate Jenkins with GitHub.
- Configure a Jenkins Multibranch Pipeline.
- Deploy microservices to Kubernetes.
- Verify Kubernetes deployments and services.

- ## Technologies Used

| Technology | Purpose |
|---|---|
| AWS EC2 | Hosts the Jenkins server |
| Amazon EKS | Managed Kubernetes cluster |
| Kubernetes | Container orchestration and deployment |
| Jenkins | CI/CD automation |
| GitHub | Source code repository |
| Docker | Container technology |
| kubectl | Kubernetes cluster management |
| eksctl | EKS cluster provisioning |
| AWS CLI | AWS resource management |
| Linux | Server administration |
| YAML | Kubernetes configuration and manifests |
## Architecture

The project uses Jenkins hosted on an AWS EC2 instance to automate the deployment of a microservices application to an Amazon EKS cluster.

The Jenkins server retrieves the source code from GitHub, executes the pipeline, and deploys the Kubernetes manifests to the EKS cluster.

```mermaid
flowchart TD
    A[Developer] --> B[GitHub Repository]
    B --> C[GitHub Webhook]
    C --> D[Jenkins Server on EC2]
    D --> E[Jenkins Multibranch Pipeline]
    E --> F[Amazon EKS Cluster]
    F --> G[Kubernetes Deployments]
    G --> H[10 Microservices]
    H --> I[Kubernetes Services]
    I --> J[Application Access]
```
    |
    v
Kubernetes Deployments
    |
    v
Microservices Application
