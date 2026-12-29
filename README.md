# Kubernetes
# Kubernetes Nginx Deployment & Workload Management using Minikube

![Kubernetes](https://img.shields.io/badge/Kubernetes-Orchestration-blue)
![Minikube](https://img.shields.io/badge/Minikube-Local%20Cluster-326CE5)
![Nginx](https://img.shields.io/badge/Nginx-Web%20Server-green)
![Status](https://img.shields.io/badge/Project-Completed-success)

## Overview

This project demonstrates the deployment and management of an Nginx web application inside a local Kubernetes cluster using Minikube.

The project focuses on practical Kubernetes operations such as deploying applications, exposing services, scaling workloads, monitoring application logs, and understanding Kubernetes self-healing.

It was implemented locally without requiring AWS or paid cloud infrastructure.

## Technologies Used

- Kubernetes
- Minikube
- kubectl
- Nginx
- Metrics Server
- Kubernetes Dashboard
- Git and GitHub

## Architecture

```text
             Web Browser
                  |
                  |
          Kubernetes Service
               NodePort
                  |
                  |
          Nginx Deployment
                  |
       -----------------------
       |    |    |    |     |
      Pod  Pod  Pod  Pod   Pod
       1    2    3    4     5

        Monitoring Layer
       -----------------
       Metrics Server
       Kubernetes Dashboard
```

## Implementation Steps

### 1. Start Minikube Cluster

```bash
minikube start
```

Verify cluster status:

```bash
kubectl cluster-info
kubectl get nodes
```

### 2. Deploy Nginx Application

```bash
kubectl create deployment nginx-app --image=nginx
```

Verify deployment:

```bash
kubectl get deployments
kubectl get pods
```

### 3. Expose Nginx Application

Create a NodePort service:

```bash
kubectl expose deployment nginx-app --type=NodePort --port=80
```

Access the application:

```bash
minikube service nginx-app
```

The Nginx welcome page can be accessed through the generated local URL.

### 4. Scale Application Replicas

Initially deployed one Nginx replica and scaled the application to five replicas.

```bash
kubectl scale deployment nginx-app --replicas=5
```

Verify:

```bash
kubectl get deployments
kubectl get pods
```

### 5. Test Kubernetes Self-Healing

Deleted one running Pod to observe Kubernetes automatically create a replacement Pod.

```bash
kubectl delete pod <pod-name>
```

Monitor Pod changes:

```bash
kubectl get pods -w
```

Kubernetes maintains the desired replica count through the Deployment controller.

### 6. Monitor Application Logs

View Nginx application logs:

```bash
kubectl logs deployment/nginx-app
```

Follow logs continuously:

```bash
kubectl logs -f deployment/nginx-app
```

### 7. Enable Metrics Server

Enabled Metrics Server using the Minikube addon.

```bash
minikube addons enable metrics-server
```

Monitor node resources:

```bash
kubectl top nodes
```

Monitor Pod resources:

```bash
kubectl top pods
```

### 8. Install Kubernetes Dashboard

Enabled the Kubernetes Dashboard addon.

```bash
minikube addons enable dashboard
```

Launch the Dashboard:

```bash
minikube dashboard
```

The Dashboard provides a graphical interface to explore Kubernetes resources such as Pods, Deployments, Services, and cluster workloads.

## Screenshots

Add your actual project screenshots in the `screenshots/` folder.

| Screenshot | Description |
|---|---|
| Nginx Webpage | Successfully accessed Nginx |
| Pods | Running Kubernetes Pods |
| Scaling | Five running replicas |
| Self-Healing | Automatic Pod recreation |
| Logs | Nginx application logs |
| Metrics | CPU and memory monitoring |
| Dashboard | Kubernetes Dashboard interface |

## Key Learnings

- Understanding Kubernetes architecture and cluster management.
- Deploying containerized applications using Kubernetes.
- Working with Deployments, Pods, and Services.
- Scaling application workloads.
- Understanding Kubernetes self-healing mechanisms.
- Monitoring application logs.
- Monitoring CPU and memory utilization.
- Using Kubernetes Dashboard for visual cluster management.

## Future Enhancements

- Integrate Prometheus for advanced metrics collection.
- Integrate Grafana for monitoring dashboards.
- Configure CPU and memory requests and limits.
- Implement application health checks.
- Deploy a customized Nginx webpage using ConfigMaps.

## Project Environment

- Operating System: Windows 11
- Kubernetes Environment: Minikube
- Deployment Type: Local Kubernetes Cluster
- Infrastructure: Local machine (no AWS required)

## Conclusion

This project provided hands-on experience with Kubernetes workload management, application deployment, scaling, self-healing, and basic monitoring using Minikube.

It helped build practical knowledge of container orchestration and foundational DevOps concepts.

---

**Author:** Meghana

**Repository:** [Kubernetes Nginx Deployment](https://github.com/meghanachougani24-max/Kubernetes)
