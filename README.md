# ☸️ Kubernetes-Based Voting Application Deployment and Monitoring Using Prometheus & Grafana

A hands-on Kubernetes project demonstrating the deployment of a microservices-based voting application on a Kind Kubernetes cluster, along with application monitoring and visualization using Prometheus and Grafana.

## 📌 Project Overview

This project demonstrates how to create and manage a Kubernetes cluster using **Kind (Kubernetes in Docker)** on an AWS EC2 Ubuntu instance and deploy a containerized voting application using Kubernetes resources.

The application consists of multiple microservices that communicate with each other to process votes and display voting results.

Prometheus and Grafana are used to understand Kubernetes monitoring and observability by collecting and visualizing metrics.

The project covers:

- Launching an AWS EC2 Ubuntu instance.
- Installing Docker, Kind, and kubectl.
- Creating a Kubernetes cluster using Kind.
- Deploying a multi-tier voting application.
- Managing application components using Kubernetes manifests.
- Configuring Prometheus for metrics collection.
- Using Grafana for monitoring and visualization.
- Understanding Kubernetes application management and observability.

## 🎯 Project Objectives

- Understand Kubernetes cluster creation and management.
- Deploy a microservices-based application on Kubernetes.
- Learn Kubernetes Deployments, Services, and other resources.
- Understand communication between application components.
- Configure Prometheus for metrics monitoring.
- Visualize monitoring metrics using Grafana.
- Practice container orchestration and troubleshooting.
- Gain practical experience with Kubernetes administration.

## 🏗️ Application Architecture

The voting application consists of five main components:

1. **Vote Application (Python):** Provides the frontend interface where users submit their votes.
2. **Redis:** Temporarily collects incoming votes.
3. **Worker Application (.NET):** Processes votes from Redis and stores them in PostgreSQL.
4. **PostgreSQL:** Stores voting information persistently.
5. **Result Application (Node.js):** Displays voting results through a web interface.

### Architecture Diagram

![Kubernetes Voting Application Architecture](https://github.com/PranayThombre/kubernet_prometheus_grafana/raw/main/k8s-kind-voting-app.png)

## 📊 Monitoring and Observability

Monitoring is an important part of managing applications running on Kubernetes.

This project uses Prometheus and Grafana to understand metrics collection and visualization.

### Prometheus

Prometheus is an open-source monitoring and alerting toolkit.

Its role in this project includes:

- Collecting monitoring metrics.
- Querying time-series data.
- Understanding Kubernetes monitoring.
- Providing metrics to Grafana for visualization.

![Prometheus Monitoring](https://github.com/PranayThombre/kubernet_prometheus_grafana/raw/main/prometheus.png)

### Grafana

Grafana is an open-source analytics and visualization platform.

Its role includes:

- Connecting to Prometheus as a data source.
- Visualizing collected metrics.
- Creating monitoring dashboards.
- Understanding application and infrastructure performance.

![Grafana Dashboard](https://github.com/PranayThombre/kubernet_prometheus_grafana/raw/main/grafana.png)

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| AWS EC2 | Hosting the Kubernetes lab environment |
| Ubuntu Linux | Operating system |
| Docker | Container runtime |
| Kind | Local Kubernetes cluster |
| Kubernetes | Container orchestration |
| kubectl | Kubernetes cluster management |
| Python | Voting frontend application |
| Redis | Temporary vote storage |
| .NET | Background worker |
| PostgreSQL | Persistent database |
| Node.js | Voting results application |
| Prometheus | Metrics collection |
| Grafana | Metrics visualization |
| YAML | Kubernetes resource configuration |

## 📂 Project Structure

```text
kubernet_prometheus_grafana/
│
├── kind-cluster/
│   └── Kind cluster configuration
│
├── k8s-specifications/
│   └── Kubernetes deployment and service manifests
│
├── vote/
│   └── Python voting application
│
├── worker/
│   └── .NET worker application
│
├── result/
│   └── Node.js results application
│
├── seed-data/
│   └── Database seed data
│
├── healthchecks/
│   └── Service health-check scripts
│
├── architecture.excalidraw.png
├── k8s-kind-voting-app.png
├── prometheus.png
├── grafana.png
├── docker-compose.yml
└── README.md
```

## ⚙️ Infrastructure Setup

### Step 1: Launch AWS EC2 Instance

Launch an Ubuntu EC2 instance.

Recommended lab configuration:

- Operating System: Ubuntu Server
- Instance type: Choose according to your available AWS resources
- Storage: Sufficient space for Docker images and Kubernetes workloads
- Security Group: Allow SSH and the application/monitoring ports you need

Avoid exposing Kubernetes administration and monitoring interfaces publicly without appropriate access controls.

### Step 2: Update the System

```bash
sudo apt update
sudo apt upgrade -y
```

### Step 3: Install Docker

```bash
sudo apt install docker.io -y

sudo systemctl enable docker

sudo systemctl start docker

sudo usermod -aG docker $USER
```

Log out and log in again, then verify:

```bash
docker --version

docker ps
```

### Step 4: Install kubectl

Install the Kubernetes command-line tool and verify:

```bash
kubectl version --client
```

### Step 5: Install Kind

Install Kind by following the official installation instructions:

https://kind.sigs.k8s.io/docs/user/quick-start/

Verify:

```bash
kind version
```

### Step 6: Create a Kubernetes Cluster

Use the cluster configuration available in the `kind-cluster/` directory.

Example:

```bash
kind create cluster --name voting-cluster
```

Verify the cluster:

```bash
kubectl cluster-info

kubectl get nodes

kubectl get pods -A
```

*Use the repository's Kind configuration if it specifies additional port mappings or cluster settings.*

## 🚀 Application Deployment

### Step 1: Clone the Repository

```bash
git clone https://github.com/PranayThombre/kubernet_prometheus_grafana.git

cd kubernet_prometheus_grafana
```

### Step 2: Review Kubernetes Manifests

Navigate to the Kubernetes specifications directory:

```bash
cd k8s-specifications

ls
```

Review the YAML files before applying them.

### Step 3: Deploy the Application

Apply the relevant Kubernetes manifests:

```bash
kubectl apply -f .
```

*Run this command from the directory containing the intended application manifests. If monitoring manifests are stored separately, apply those separately.*

### Step 4: Verify Kubernetes Resources

Check the deployed resources:

```bash
kubectl get pods -A

kubectl get deployments -A

kubectl get services -A
```

Check pod details:

```bash
kubectl describe pod <pod-name>
```

Check application logs:

```bash
kubectl logs <pod-name>
```

### Step 5: Access the Application

Check the services:

```bash
kubectl get svc -A
```

Use the service type, port mappings, and Kind configuration to access the voting and results interfaces.

## 📈 Monitoring Workflow

The monitoring workflow can be understood as follows:

```text
       Kubernetes Cluster
               |
       Running Workloads
               |
               v
        Metrics Collection
               |
               v
          Prometheus
               |
               v
            Grafana
               |
               v
       Monitoring Dashboards
```

Prometheus collects metrics from configured monitoring targets. Grafana queries Prometheus and displays the collected data through dashboards.

The exact metrics available depend on the exporters and scrape targets configured in the cluster.

## 🧪 Kubernetes Troubleshooting Commands

Check all pods:

```bash
kubectl get pods -A
```

Check services:

```bash
kubectl get svc -A
```

Check deployments:

```bash
kubectl get deployments -A
```

View events:

```bash
kubectl get events -A --sort-by=.metadata.creationTimestamp
```

Describe a pod:

```bash
kubectl describe pod <pod-name>
```

View container logs:

```bash
kubectl logs <pod-name>
```

Check resource usage, if Metrics Server is installed:

```bash
kubectl top nodes

kubectl top pods -A
```



⭐ If you find this project useful, feel free to explore the repository and learn more about Kubernetes, Prometheus, Grafana, and DevOps.
