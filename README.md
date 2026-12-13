# CloudNative DevOps Platform

A hands-on cloud-native project that deploys a containerized Flask application on Kubernetes and monitors the environment with Prometheus and Grafana. The infrastructure is provisioned on AWS using Terraform, while GitHub Actions automates Docker image builds and pushes.

## Project Overview

This project brings together infrastructure provisioning, containerization, CI/CD, Kubernetes deployment, ingress-based access, and monitoring in one workflow.

### Architecture

```text
Developer
   |
   | Push code to GitHub
   v
GitHub Repository
   |
   v
GitHub Actions
   | Build Docker image
   | Push image to Docker Hub
   v
Docker Hub
   |
   | Kubernetes pulls image
   v
Kubernetes Cluster
   |
   +--> Deployment (2 application replicas)
   |
   +--> ClusterIP Service
   |
   +--> Traefik Ingress
   |
   +--> Flask Application (:5000)
   |
   +--> Prometheus --> Grafana Dashboard
           
AWS EC2 Infrastructure
   ^
   |
Terraform
```

## Technology Stack

| Category | Tools |
|---|---|
| Cloud infrastructure | AWS EC2 |
| Infrastructure as Code | Terraform |
| Operating system | Ubuntu 24.04 |
| Application | Python, Flask |
| Web server | Gunicorn |
| Containerization | Docker |
| Container registry | Docker Hub |
| Orchestration | Kubernetes |
| Traffic routing | Traefik Ingress |
| CI/CD | GitHub Actions |
| Monitoring | Prometheus, Grafana |

## Key Features

- **Infrastructure provisioning:** Terraform provisions an AWS EC2 instance and configures its security group.
- **Containerized application:** Flask application is packaged into a Docker image using Python 3.12.
- **Automated image pipeline:** GitHub Actions builds the Docker image and pushes the `latest` and commit-SHA tags to Docker Hub on pushes to `main`.
- **Kubernetes deployment:** The application runs with two replicas.
- **Health checks:** Kubernetes readiness and liveness probes use the application's `/health` endpoint.
- **Service discovery:** A Kubernetes ClusterIP Service exposes the application internally on port 80 and forwards traffic to port 5000.
- **Ingress routing:** Traefik Ingress routes HTTP traffic to the application service.
- **Monitoring dashboards:** Prometheus metrics are visualized in Grafana, including node CPU and memory, pod CPU and memory, pod restart count, and application-related metrics available in the configured monitoring setup.

## Application Endpoints

| Endpoint | Description |
|---|---|
| `/` | Flask application home page |
| `/health` | Health check endpoint |
| `/info` | Project and environment information |

Example health check response:

```json
{
  "status": "healthy",
  "application": "CloudNative DevOps Platform"
}
```

## Repository Structure

```text
CloudNative-DevOps-Platform/
├── .github/
│   └── workflows/
│       └── docker-build.yml
├── app/
│   ├── templates/
│   │   └── index.html
│   ├── .dockerignore
│   ├── Dockerfile
│   ├── app.py
│   └── requirements.txt
├── kubernetes/
│   ├── deployment.yaml
│   ├── service.yaml
│   └── ingress.yaml
├── screenshots/
│   ├── graph-1.png
│   ├── graph-2.png
│   └── README.md
├── terraform/
│   ├── main.tf
│   ├── outputs.tf
│   ├── variables.tf
│   └── .terraform.lock.hcl
├── .gitignore
└── README.md
```

## CI/CD Pipeline

The GitHub Actions workflow is located at `.github/workflows/docker-build.yml`.

1. A push or pull request targeting `main` triggers the workflow.
2. GitHub Actions checks that Docker Hub credentials are configured.
3. On pushes to `main`, the workflow logs in to Docker Hub.
4. Docker Buildx builds the image from the `app/` directory.
5. The image is pushed with two tags:
   - `latest`
   - The Git commit SHA

### Required GitHub Actions Secrets

Configure these repository secrets under **Settings → Secrets and variables → Actions**:

| Secret | Purpose |
|---|---|
| `DOCKER_USERNAME` | Docker Hub username |
| `DOCKER_PASSWORD` | Docker Hub access token or password |

Do not store credentials directly in workflow files or commit them to the repository.

## Deployment

### 1. Provision AWS Infrastructure

Prerequisites: AWS CLI configured with appropriate permissions, Terraform installed, and an existing EC2 key pair named `cloudnative-key` in the selected AWS region.

The Terraform configuration defaults to `us-east-1` and instance type `t3.medium`. Set your public IP address for restricted SSH access.

```bash
cd terraform
terraform init
terraform validate
terraform plan -var="my_ip=YOUR_PUBLIC_IP"
terraform apply -var="my_ip=YOUR_PUBLIC_IP"
```

Replace `YOUR_PUBLIC_IP` with your public IPv4 address without the `/32` suffix. Terraform outputs the EC2 instance ID, public IP, and public DNS.

### 2. Build and Push the Application Image

The GitHub Actions workflow handles image building and pushing when code is pushed to `main`. Ensure the required Docker Hub secrets are configured and the image name in the Kubernetes deployment matches the published image.

### 3. Deploy to Kubernetes

Make sure your `kubectl` context points to the target Kubernetes cluster and that the cluster can pull the image from Docker Hub.

```bash
kubectl apply -f kubernetes/deployment.yaml
kubectl apply -f kubernetes/service.yaml
kubectl apply -f kubernetes/ingress.yaml
```

Verify the deployment:

```bash
kubectl get deployments
kubectl get pods
kubectl get services
kubectl get ingress
```

### 4. Verify the Application

```bash
kubectl get pods -l app=cloudnative-app
kubectl describe deployment cloudnative-app
```

Use the configured ingress address to open the application and check the `/health` endpoint.

## Monitoring with Prometheus and Grafana

Prometheus collects metrics from the configured monitoring targets, and Grafana presents them as dashboards. The dashboard screenshots below show the monitoring work completed for this project.

### Dashboard Overview

The configured dashboard includes visualizations for:

- Kubernetes Node CPU Usage
- Kubernetes Node Memory Usage
- Kubernetes Pod CPU Usage
- Kubernetes Pod Memory Usage
- Kubernetes Pod Restart Count
- Application metrics available from the configured scrape targets

### Dashboard Screenshots

**Grafana Dashboard: Kubernetes and Node Monitoring**

![Grafana monitoring dashboard overview](screenshots/graph-1.png)

**Grafana Dashboard: Additional Monitoring Panels**

![Grafana monitoring dashboard additional panels](screenshots/graph-2.png)

## Useful Kubernetes Commands

```bash
# View pods
kubectl get pods -o wide

# View deployments and services
kubectl get deployments,services

# View ingress
kubectl get ingress

# Check application logs
kubectl logs deployment/cloudnative-app

# Check pod details
kubectl describe pods -l app=cloudnative-app

# Check application health from a running pod
kubectl exec deployment/cloudnative-app -- python -c "import urllib.request; print(urllib.request.urlopen('http://localhost:5000/health').read().decode())"
```

## Cleanup

To remove the AWS resources managed by this Terraform configuration:

```bash
cd terraform
terraform destroy -var="my_ip=YOUR_PUBLIC_IP"
```

Review the Terraform plan carefully before confirming destruction. This removes the Terraform-managed EC2 instance and security group. Kubernetes resources should be removed separately from the cluster if they are no longer required.

## What I Practiced

- Provisioning AWS infrastructure with Terraform
- Building and running Dockerized Python applications
- Automating Docker builds and image publishing with GitHub Actions
- Deploying and managing Kubernetes workloads
- Configuring Kubernetes Services, health probes, and Ingress
- Observing Kubernetes and application metrics with Prometheus and Grafana

## Author

**Rushikesh Tayare**

- GitHub: [RushikeshTayare](https://github.com/RushikeshTayare)
- Portfolio: [rushikeshtayare.in](https://rushikeshtayare.in)
