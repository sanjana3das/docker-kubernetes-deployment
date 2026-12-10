# Docker Build, Push & First Kubernetes Deployment

## Project Overview

This project demonstrates how to containerize a Python Flask application using Podman, push container images to Docker Hub, and deploy the application on a Kubernetes cluster.

It also demonstrates how to perform a rolling update by deploying a new application version without manually deleting the existing Deployment.

![architecture](images/doc-k8s-architecture.png)
## Technologies Used

- Podman – Container image build and management
- Docker Hub – Container image registry
- Python 3.11 – Application runtime
- Flask – Python web framework
- Kubernetes – Container orchestration
- kubectl – Kubernetes cluster management
- Git & GitHub – Source code management

## Project Structure

```text
docker-kubernetes-deployment/
│
├── app.py
├── requirements.txt
├── Dockerfile
├── deployment.yaml
└── README.md
```

## Application Details

The application is built using Flask and provides two endpoints:

| Endpoint | Purpose |
|---|---|
| `/` | Displays application name and version |
| `/health` | Returns application health status |

The application listens on port `5000`.

## Step 1: Build the Container Image

Build the first version of the application:

```bash
podman build -t sanjanadas/docker-k8s-app:v1 .
```

Verify the image:

```bash
podman images
```

## Step 2: Push Image to Docker Hub

Authenticate with Docker Hub:

```bash
podman login docker.io
```

Push version 1:

```bash
podman push <docker-hub-username>/docker-k8s-app:v1
podman push sanjanadas/docker-k8s-app:v1

![push-v1](images/doc-k8s-push-v1.png)

```

## Step 3: Deploy Application on Kubernetes

Apply the Kubernetes manifest:

```bash
kubectl apply -f deployment.yaml
```

The manifest creates:

- Deployment with 3 replicas
- NodePort Service
- Container port 5000
- Service port 80

Verify Deployment and Pods:

```bash
kubectl get deployments
kubectl get pods
kubectl get services
```

## Step 4: Understand Kubernetes Networking

The application uses the following traffic flow:

```text
Client / Browser
       |
       v
NodePort Service
       |
       | Port 31302
       v
Service Port 80
       |
       v
Target Port 5000
       |
       v
Flask Application
       |
       v
Kubernetes Pod
```

Access the application using the NodePort:

```bash
curl http://localhost:31302
```

Check application health:

```bash
curl http://localhost:31302/health
```

Note: Use the appropriate node IP with the NodePort when accessing the application from outside the cluster.

## Step 5: Create Application Version 2

Build a new image:

```bash
podman build -t sanjanadas/docker-k8s-app:v2 .
```

Push version 2 to Docker Hub:

```bash
podman push sanjanadas/docker-k8s-app:v2
```

## Step 6: Perform Kubernetes Rolling Update

Update the existing Deployment image:

```bash
kubectl set image deployment/demo-app demo-app=sanjanadas/docker-k8s-app:v2
```

Monitor the rollout:

```bash
kubectl rollout status deployment/demo-app
```

Check Pods:

```bash
kubectl get pods
```

Verify the deployed image:

```bash
kubectl describe deployment demo-app
```

## Step 7: Check Rollout History


View Deployment revision history:

```bash
kubectl rollout history deployment/demo-app
```
![Kubernetes Pods Running](images/doc-k8s-set-image.png)

The Deployment maintains revision history when its Pod template changes.

## Important Commands

| Command | Purpose |
|---|---|
| `podman build` | Build container image |
| `podman images` | List local images |
| `podman push` | Push image to registry |
| `kubectl apply` | Create or update resources |
| `kubectl get pods` | List Pods |
| `kubectl get svc` | List Services |
| `kubectl set image` | Update container image |
| `kubectl rollout status` | Monitor rollout |
| `kubectl rollout history` | View Deployment revisions |
| `kubectl describe pod` | Inspect Pod details |

## Key Learnings

1. Built and tagged container images using Podman.
2. Pushed application images to Docker Hub.
3. Created Kubernetes Deployment and Service resources.
4. Deployed multiple replicas of a Flask application.
5. Understood Kubernetes Service networking and NodePort.
6. Updated application versions using `kubectl set image`.
7. Monitored rolling updates and inspected Deployment history.
8. Troubleshot `ImagePullBackOff` caused by an incorrect image repository name.

## Troubleshooting

### ImagePullBackOff

**Cause:** Kubernetes cannot pull the specified container image.

**Example:** Using an incorrect Docker Hub username or image tag.

**Solution:** Verify the image name and tag:

```bash
podman images
```

Verify the Deployment image:

```bash
kubectl describe deployment demo-app
```

For private Docker Hub repositories, configure Kubernetes image pull credentials using an `imagePullSecret`.

### Application Not Accessible on Port 5000

**Cause:** The application runs inside Kubernetes Pods, not directly on the controlplane host.

**Solution:** Access the application through the NodePort Service:

```bash
kubectl get svc
curl http://localhost:31302
```
![aceess](images/curl.png)
Use the actual NodePort displayed by your cluster.

---

## Project Status

Docker image build, Docker Hub push, Kubernetes Deployment, NodePort Service, and v1-to-v2 rolling update workflow implemented.

**Repository:** `docker-kubernetes-deployment`

**GitHub:** https://github.com/sanjana3das/docker-kubernetes-deployment
