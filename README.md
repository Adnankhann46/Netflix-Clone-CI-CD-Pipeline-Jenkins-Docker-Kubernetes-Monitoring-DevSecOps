# Netflix-Clone-CI-CD-Pipeline-Jenkins-Docker-Kubernetes-Monitoring-DevSecOps
Design, built, and deployed a Netflix-clone application using a complete DevOps CI/CD pipeline, integrating automation, containerization, security scanning, and monitoring.
Netflix Clone – End-to-End DevSecOps Deployment
- Project Overview
This project demonstrates an end-to-end DevSecOps implementation for deploying a Netflix-like web application using modern cloud-native and automation tools.
The goal of this project is to showcase CI/CD automation, containerization, Kubernetes orchestration, cloud infrastructure, and security-first practices following real-world DevOps workflows.
- Architecture Overview
High-Level Flow:
Developer pushes code to GitHub
Jenkins CI/CD pipeline is triggered automatically
Code quality and security checks are executed
Docker image is built and pushed to Docker Hub
Application is deployed to Kubernetes (AWS EKS)
Monitoring and observability are enabled using Prometheus & Grafana

- Tools & Technologies Used
Cloud Platform
AWS (EC2, EKS, S3, IAM, VPC, Route 53)
CI/CD & Automation
Jenkins (Pipeline as Code)
GitHub
Containerization & Orchestration
Docker
Kubernetes (Deployments, Services, Ingress, ConfigMaps)
Infrastructure as Code
Terraform
Ansible
Security & Quality
SonarQube – Static Code Analysis
Trivy – Container Image Vulnerability Scanning
Monitoring & Observability
Prometheus
Grafana
Operating System & Scripting
Linux (Ubuntu/CentOS)
Bash
Python (Basics)
- CI/CD Pipeline Workflow
The Jenkins pipeline is implemented using Pipeline-as-Code and includes the following stages:
Source Code Checkout
Pulls latest code from GitHub repository
Code Quality Analysis
SonarQube scans source code for bugs, vulnerabilities, and code smells
Build & Package
Docker image is built using optimized Dockerfiles
Security Scanning
Trivy scans Docker images for known vulnerabilities
Image Push
Securely pushes Docker images to Docker Hub
Kubernetes Deployment
Deploys the application to AWS EKS using Kubernetes manifests
Post-Deployment Validation
Ensures pods and services are running correctly
- DevSecOps Implementation
Security is integrated early in the pipeline:
Static code analysis using SonarQube
Container image vulnerability scanning using Trivy
Follows shift-left security principles
Prevents deployment if critical vulnerabilities are detected
- Monitoring & Observability
To ensure reliability and performance:
Prometheus collects cluster and application metrics
Grafana visualizes:
Pod health
CPU & memory usage
Application performance metrics
Enables proactive monitoring and troubleshootin

REPOSITORY STRUCTURE 
├── Jenkinsfile
├── Dockerfile
├── kubernetes/
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── ingress.yaml
│   └── configmap.yaml
├── terraform/
│   └── eks-setup/
├── ansible/
│   └── configuration-playbooks/
├── monitoring/
│   ├── prometheus/
│   └── grafana/
└── README.md

┌──────────────────────┐
│     Developer        │
│  (Git Push / PR)     │
└─────────┬────────────┘
          │
          ▼
┌──────────────────────┐
│      GitHub Repo     │
│ (Source Code)        │
└─────────┬────────────┘
          │  Webhook Trigger
          ▼
┌──────────────────────┐
│      Jenkins CI      │
│ (Pipeline as Code)   │
└─────────┬────────────┘
          │
          │ 1. Code Checkout
          │ 2. Build
          ▼
┌──────────────────────┐
│    SonarQube         │
│ Code Quality Scan    │
└─────────┬────────────┘
          │
          ▼
┌──────────────────────┐
│      Trivy           │
│ Image Vulnerability  │
│       Scan           │
└─────────┬────────────┘
          │
          ▼
┌──────────────────────┐
│     Docker Build     │
│  & Push to Registry │
│    (Docker Hub)     │
└─────────┬────────────┘
          │
          ▼
┌─────────────────────────────┐
│     Kubernetes Cluster      │
│        (AWS EKS)            │
│ ┌────────────────────────┐ │
│ │ Netflix Clone App Pods │ │
│ │ Deployment + Service   │ │
│ └────────────────────────┘ │
└─────────┬───────────────────┘
          │
          ▼
┌──────────────────────┐
│   Ingress / Load     │
│      Balancer        │
└─────────┬────────────┘
          │
          ▼
┌──────────────────────┐
│   End Users          │
│ (Browser / Client)  │
└──────────────────────┘

Monitoring & Observability:
┌──────────────────────┐
│ Prometheus           │
│ (Metrics Collection) │
└─────────┬────────────┘
          ▼
┌──────────────────────┐
│ Grafana              │
│ (Dashboards & Alerts)│
└──────────────────────┘


Deployment Highlights
Fully automated CI/CD pipeline
Scalable Kubernetes deployment on AWS EKS
Secure container images with vulnerability scanning
Real-time monitoring using Prometheus & Grafana
Industry-aligned DevOps best practices
