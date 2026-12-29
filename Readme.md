# Kubernetes Nginx Deployment and Monitoring using Minikube

## Project Overview

This project demonstrates the deployment and management of an Nginx web application using Kubernetes locally with Minikube.

It covers essential Kubernetes workload management operations, including application deployment, service exposure, replica scaling, automatic Pod recovery, log monitoring, and cluster monitoring.

## Technologies Used

- Kubernetes
- Minikube
- kubectl
- Nginx
- Metrics Server
- Kubernetes Dashboard

## Project Architecture

Browser → Kubernetes Service → Nginx Deployment → Nginx Pods

Monitoring:
- Metrics Server – CPU and memory metrics
- Kubernetes Dashboard – Visual cluster management

## Implementation

### 1. Start Minikube
```bash
minikube start
```

### 2. Deploy Nginx
```bash
kubectl create deployment nginx-app --image=nginx
```

### 3. Expose the Application
```bash
kubectl expose deployment nginx-app --type=NodePort --port=80
```

### 4. Access the Application
```bash
minikube service nginx-app
```

### 5. Scale the Deployment
Scaled the application from 1 to 3 and then 5 replicas.

```bash
kubectl scale deployment nginx-app --replicas=5
kubectl get pods
```

### 6. Test Kubernetes Self-Healing
Deleted one running Pod and observed Kubernetes automatically create a replacement Pod.

```bash
kubectl delete pod <pod-name>
kubectl get pods -w
```

### 7. Monitor Application Logs
```bash
kubectl logs deployment/nginx-app
```

### 8. Enable Metrics Server
```bash
minikube addons enable metrics-server
kubectl top nodes
kubectl top pods
```

### 9. Install Kubernetes Dashboard
```bash
minikube addons enable dashboard
minikube dashboard
```

## Screenshots

Screenshots demonstrating deployment, scaling, self-healing, monitoring, and Dashboard operations are available in the `screenshots` directory.

## Key Learnings

- Understanding Kubernetes Deployments, Pods, and Services.
- Deploying containerized applications.
- Managing application replicas.
- Understanding Kubernetes self-healing.
- Monitoring CPU and memory utilization.
- Using Kubernetes Dashboard for cluster visualization.
- Performing basic workload management using kubectl.

## Future Improvements

- Integrate Prometheus and Grafana.
- Create custom monitoring dashboards.
- Configure resource requests and limits.
- Implement application health checks.
- Deploy a custom Nginx webpage using ConfigMaps.

## Environment

This project was implemented locally using Minikube without requiring an AWS account or paid cloud infrastructure.

