# Kubernetes NGINX Production Lab

A compact, production-style Kubernetes lab that deploys NGINX with ConfigMap-driven configuration, a NodePort service, and horizontal scaling examples. Use this repository to reproduce the lab locally with Minikube.

## Table of Contents

- Overview
- Prerequisites
- Quick start
- Verification
- Manifests
- Screenshots
- Author

## Overview

This repository demonstrates a minimal production workflow: create a namespace, apply configuration via a ConfigMap, deploy NGINX, expose it with a NodePort `Service`, and validate scaling and availability.

## Prerequisites

- Docker
- Minikube
- kubectl (configured to talk to the Minikube cluster)

## Quick start

Start Minikube and apply resources in order:

```bash
minikube start
kubectl apply -f manifests/namespace.yaml
kubectl apply -f manifests/configmap.yaml
kubectl apply -f manifests/deployment.yaml
kubectl apply -f manifests/service.yaml
```

Open the service in your browser:

```bash
minikube service nginx-service -n devops-lab
```

## Verification

Common checks:

```bash
kubectl get all -n devops-lab
kubectl get pods -n devops-lab
kubectl get deployments -n devops-lab
kubectl get services -n devops-lab
kubectl describe deployment nginx-deployment -n devops-lab
kubectl logs <pod-name> -n devops-lab
```

Scale the deployment to test replica behavior:

```bash
kubectl scale deployment nginx-deployment --replicas=5 -n devops-lab
kubectl get pods -n devops-lab
```

## Manifests

Files in `manifests/`:

- `namespace.yaml` — creates the `devops-lab` namespace
- `configmap.yaml` — externalized configuration used by the pods
- `deployment.yaml` — NGINX deployment (`nginx-deployment`)
- `service.yaml` — NodePort `nginx-service` (nodePort: 30080)

## Screenshots

The `screenshots/` directory contains images captured during the lab. Captions below explain each image.

- Project structure: ![Project structure](screenshots/project_structure.png)
- Namespace manifest: ![Namespace manifest](screenshots/namespace-file.png)
- Namespace created (kubectl output): ![Namespace created](screenshots/namespace-output.png)
- ConfigMap manifest: ![ConfigMap manifest](screenshots/configmap-file.png)
- Service manifest: ![Service manifest](screenshots/service-file.png)
- Deployment created: ![Deployment created](screenshots/deployment-created.png)
- Deployments running: ![Deployments running](screenshots/deployments-running.png)
- Pods running: ![Pods running](screenshots/pods-running.png)
- Scaled pods (replicas): ![Scaled pods](screenshots/scaled-pods.png)
- Browser validation: ![Browser validation](screenshots/browser-validation.png)

If you'd like different captions, more detail for any screenshot, or a shorter quickstart, tell me which parts to adjust.
