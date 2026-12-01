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
## AWS Infrastructure Setup

AWS infrastructure was configured to support the Jenkins CI/CD pipeline and Kubernetes deployment.

An EC2 instance was used as the Jenkins server to manage the deployment pipeline and interact with the Amazon EKS cluster.

### Jenkins Server

An AWS EC2 instance was configured to host Jenkins and the required DevOps tools for the deployment process.

The Jenkins server served as the automation controller responsible for executing the pipeline and deploying the application to Kubernetes.

### Amazon EKS Cluster

Amazon EKS was used as the managed Kubernetes platform for running the microservices application.

The cluster was created in the Mumbai AWS Region (`ap-south-1`).

![Amazon EKS Cluster](eks-cluster.png)

*Amazon EKS cluster showing the cluster status as Active.*
    |
    v
Kubernetes Deployments
    |
    v
Microservices Application
## Node Group Configuration

A managed node group was created to provide worker nodes for the Amazon EKS cluster.

The worker nodes are responsible for running the Kubernetes workloads and hosting the deployed microservices.

The node group was configured using Amazon EC2 instances of type `t3.medium`.

### Node Group Configuration

- Instance type: `t3.medium`
- Desired capacity: 3 nodes
- Minimum capacity: 2 nodes
- Maximum capacity: 4 nodes
- Node volume: 20 GB

![EKS Node Group](node-group.png)

*Managed node group showing its Active status in Amazon EKS.*
## Jenkins Setup

Jenkins was configured on the AWS EC2 instance to automate the deployment process.

The Jenkins server acts as the CI/CD controller, connecting the GitHub repository with the Amazon EKS cluster.

### Jenkins Configuration

- Jenkins hosted on an AWS EC2 instance
- GitHub integration for source code management
- Multibranch Pipeline configuration
- Kubernetes integration using `kubectl`
- Pipeline execution for application deployment

### Jenkins Pipeline

The Jenkins pipeline consists of the following stages:

1. **Checkout SCM** – Retrieves the source code from the GitHub repository.
2. **Deploy to Kubernetes** – Applies the Kubernetes deployment manifests to the EKS cluster.
3. **Verify Deployment** – Checks the Kubernetes services deployed in the `webapps` namespace.

![Jenkins Pipeline](jenkins-pipeline.png)

*Jenkins pipeline showing the successful execution of the Checkout SCM, Deploy to Kubernetes, and Verify Deployment stages.*
## CI/CD Pipeline Workflow

The deployment process follows this workflow:

1. The source code is stored in GitHub.
2. Jenkins connects to the GitHub repository.
3. Jenkins executes the pipeline.
4. The pipeline deploys the Kubernetes manifests to Amazon EKS.
5. Jenkins verifies the deployment by checking Kubernetes services.

This automation makes the deployment process repeatable and reduces manual intervention.
## Kubernetes Deployment

The microservices application was deployed to the Amazon EKS cluster using Kubernetes deployment manifests.

Jenkins executed the deployment stage to apply the Kubernetes configuration files to the cluster.

The application resources were deployed in the `webapps` namespace.

### Deployment Process

- Kubernetes manifests were used to define the application deployment.
- Jenkins executed the deployment pipeline.
- The manifests were applied to the Amazon EKS cluster.
- Kubernetes services were checked to verify the deployment.

### Kubernetes Namespace

The application was deployed in the following namespace:

`webapps`

The namespace helps organize and manage the application resources within the Kubernetes cluster.
## What I Learned

## Project Overview Screenshot

![Project Overview](project-overview.png)
Through this project, I gained hands-on experience with:

- Deploying and managing applications using Amazon EKS.
- Understanding Kubernetes clusters, worker nodes, and namespaces.
- Configuring Jenkins for CI/CD automation.
- Integrating GitHub with Jenkins using webhooks.
- Working with Jenkins Multibranch Pipelines.
- Deploying Kubernetes manifests through Jenkins.
- Using AWS CLI, kubectl, and eksctl for infrastructure and cluster management.
- Understanding the workflow of automated application deployment.
