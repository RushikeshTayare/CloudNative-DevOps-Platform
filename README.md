# CloudNative DevOps Platform

A hands-on cloud-native project that deploys a containerized Flask application on Kubernetes and monitors the environment with Prometheus and Grafana. The infrastructure is provisioned on AWS using Terraform, while GitHub Actions automates Docker image builds and pushes.

## Project Overview

This project brings together infrastructure provisioning, containerization, CI/CD, Kubernetes deployment, ingress-based access, and monitoring in one workflow.

### Architecture

```mermaid
flowchart TB
    developer[Developer] -->|Push to main| github[GitHub repository]
    github --> actions[GitHub Actions]
    actions -->|Build and publish image| dockerhub[Docker Hub]

    terraform[Terraform] -->|Provision EC2 and security group| ec2

    subgraph AWS[AWS us-east-1]
        ec2[Ubuntu 24.04 EC2 instance]
        subgraph K3S[Single-node K3s cluster]
            traefik[Traefik Ingress]
            ingress[Ingress resource]
            service[ClusterIP Service]
            deployment[Deployment · 2 replicas]
            app1[Flask app · Pod 1]
            app2[Flask app · Pod 2]
            prometheus[Prometheus]
            grafana[Grafana]
            targets[Configured node and cluster metrics targets]

            traefik --> ingress --> service --> deployment
            deployment --> app1
            deployment --> app2
            targets --> prometheus --> grafana
        end
        ec2 --> K3S
    end

    dockerhub -->|Image pulled by K3s| deployment
    internet[HTTP traffic] --> traefik
    developer -->|Apply Kubernetes manifests| ingress
```

## Project Goals and Deliverables

This project demonstrates a complete path from cloud infrastructure to a running, observable application:

- Provision an Ubuntu EC2 host and its network access rules with Terraform.
- Run a single-node K3s Kubernetes cluster on that host.
- Package a Python Flask application in Docker and publish versioned images to Docker Hub through GitHub Actions.
- Deploy the application with two replicas, health probes, a ClusterIP Service, and Traefik Ingress.
- Configure Prometheus and Grafana to observe the node and Kubernetes workload metrics.
- Document the deployment and its results with screenshots in the [screenshot gallery](screenshots/README.md).

K3s setup and applying the Kubernetes manifests are performed on the EC2 host separately from Terraform. Terraform provisions the host and security group; it does not create an EKS cluster.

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
| Orchestration | K3s (single-node Kubernetes) |
| Cluster components | Traefik, CoreDNS, metrics-server, local-path provisioner |
| Traffic routing | Traefik Ingress |
| CI/CD | GitHub Actions |
| Monitoring | Prometheus, Grafana |

## Key Features

- **Infrastructure provisioning:** Terraform provisions an Ubuntu 24.04 EC2 instance in the AWS default VPC, with a 20 GB gp3 root volume and a dedicated security group.
- **Kubernetes environment:** A single-node K3s cluster runs on the EC2 instance. The node is registered as the control-plane node and provides the Kubernetes environment for the workloads.
- **Cluster services:** K3s includes Traefik for ingress, CoreDNS for service discovery, metrics-server, and the local-path storage provisioner.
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
│   ├── aws-instance.png
│   ├── EKS-deployment.png
│   ├── EKS-pod-memory-usage.png
│   ├── EKS-pod-usage.png
│   ├── EKS-running-pod.png
│   ├── github-actions-success.png
│   ├── graph-1.png
│   ├── graph-2.png
│   ├── kubernetes_view_global.png
│   ├── kubernetes-pod-restart.png
│   ├── prometheus-targets.png
│   ├── terraform-state.png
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

## Issues I Faced and How I Resolved Them

While building the project, I had to troubleshoot the GitHub Actions to Docker Hub image pipeline. These fixes are reflected in the workflow and project history.

| Issue | Cause | Resolution |
|---|---|---|
| GitHub Actions could not parse the workflow | Markdown code fences (```yaml and ```) had been copied into the workflow file, but GitHub Actions expects plain YAML. | Removed the fences and kept the workflow as valid YAML with the correct indentation. |
| Docker Hub login or image push failed | The workflow used inconsistent secret names. The login step and image tags must use the same Docker Hub username, and the password value must be a valid Docker Hub credential. | Standardized the workflow on `DOCKER_USERNAME` and `DOCKER_PASSWORD`, configured those repository secrets, and used the username consistently in the image tags. A Docker Hub access token can be stored as `DOCKER_PASSWORD`. |
| The workflow still failed after the YAML and login fixes | The required Docker Hub secrets had not yet been available to the run. A run started before the secrets were configured could not authenticate. | Added a credential check that reports missing values without printing them, configured the secrets in **Settings → Secrets and variables → Actions**, then triggered a new run. The successful pipeline is shown in the [GitHub Actions screenshot](screenshots/github-actions-success.png). |

To troubleshoot a future run, open **Actions**, select the failed run, and inspect the first failing step. Check the workflow syntax for YAML errors, confirm both secret names match the workflow, and rerun after updating repository secrets. Never print or commit the secret values.

## Deployment

### 1. Provision AWS Infrastructure

Prerequisites: AWS CLI configured with appropriate permissions, Terraform installed, and an existing EC2 key pair named `cloudnative-key` in the selected AWS region.

The Terraform configuration uses the AWS region `us-east-1`, the default VPC, the latest matching Ubuntu 24.04 LTS AMI, and an EC2 `t3.medium` instance with a 20 GB gp3 root disk. It attaches the existing key pair `cloudnative-key`.

The security group restricts SSH (TCP/22) to the IP supplied through `my_ip`, allows HTTP (TCP/80) and HTTPS (TCP/443) from the internet, and allows outbound traffic. Terraform manages the EC2 instance and security group. K3s is installed and configured on the EC2 host separately; Terraform does not create an EKS cluster.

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

### 3. Kubernetes on EC2 with K3s

The project uses a single-node K3s cluster installed on the Ubuntu EC2 instance, not Amazon EKS. The K3s node runs the control-plane role and the application pods.

K3s stores its admin kubeconfig at:

```text
/etc/rancher/k3s/k3s.yaml
```

Run Kubernetes commands on the EC2 host with appropriate permissions to access this kubeconfig. Confirm the node is ready before deploying:

```bash
sudo k3s kubectl get nodes -o wide
sudo k3s kubectl get pods -A
```

### 4. Deploy the Application

Make sure the Kubernetes cluster can pull the image from Docker Hub.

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
sudo k3s kubectl get ingress
```

### 5. Verify the Application

```bash
kubectl get pods -l app=cloudnative-app
kubectl describe deployment cloudnative-app
```

Use the configured ingress address to open the application and check the `/health` endpoint.

## Monitoring with Prometheus and Grafana

Prometheus is used to collect metrics from the configured Kubernetes and application targets. Grafana is used to query and visualize those metrics in a monitoring dashboard. The monitoring stack and dashboard were configured as part of the project.

### Dashboard Overview

The configured dashboard and monitoring screenshots show the available views for:

- Kubernetes Node CPU Usage
- Kubernetes Node Memory Usage
- Kubernetes Pod CPU Usage
- Kubernetes Pod Memory Usage
- Kubernetes Pod Restart Count
- Prometheus scrape targets and the configured node and Kubernetes workload metrics
- Node Exporter metrics scraped from the Kubernetes node (port 9100)

### Dashboard Screenshots

**Grafana Dashboard: Kubernetes and Node Monitoring**

![Grafana monitoring dashboard overview](screenshots/graph-1.png)

**Grafana Dashboard: Additional Monitoring Panels**

![Grafana monitoring dashboard additional panels](screenshots/graph-2.png)

For more deployment evidence, see the [full screenshot gallery](screenshots/README.md).

## Terraform Resources and Outputs

The Terraform configuration in `terraform/` defines:

| Resource / Setting | Configuration |
|---|---|
| AWS region | `us-east-1` |
| VPC | Default VPC |
| AMI | Latest matching Ubuntu 24.04 LTS |
| EC2 instance | `t3.medium` |
| Root volume | 20 GB gp3 |
| SSH | TCP/22 restricted to `my_ip/32` |
| Web access | TCP/80 and TCP/443 from `0.0.0.0/0` |
| Egress | All outbound traffic |
| EC2 key pair | `cloudnative-key` |

Terraform outputs the EC2 instance ID, public IPv4 address, and public DNS name.

## Useful Kubernetes Commands

```bash
# Run these on the EC2 host using the K3s kubeconfig
sudo k3s kubectl get nodes -o wide

# View pods
sudo k3s kubectl get pods -A -o wide

# View deployments and services
sudo k3s kubectl get deployments,services

# View ingress
kubectl get ingress

# Check application logs
sudo k3s kubectl logs deployment/cloudnative-app

# Check pod details
sudo k3s kubectl describe pods -l app=cloudnative-app

# Check application health from a running pod
sudo k3s kubectl exec deployment/cloudnative-app -- python -c "import urllib.request; print(urllib.request.urlopen('http://localhost:5000/health').read().decode())"
```

## Cleanup

Remove the Kubernetes application resources from the cluster before destroying the EC2 host:

```bash
sudo k3s kubectl delete -f kubernetes/ingress.yaml
sudo k3s kubectl delete -f kubernetes/service.yaml
sudo k3s kubectl delete -f kubernetes/deployment.yaml
```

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
