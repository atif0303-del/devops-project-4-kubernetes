
# DevOps Project 4 - Kubernetes Deployment

## Project Overview
This project demonstrates deploying a
containerized web application using
Docker and Kubernetes.

## Technologies
- Docker
- Kubernetes
- Minikube
- kubectl
- YAML
- Nginx
- Git & GitHub

## Project Features
- Docker image creation
- Kubernetes namespace
- ConfigMap configuration
- Deployment with 2 replicas
- NodePort service
- Application deployment and verification

## Project Structure
- Dockerfile
- index.html
- k8s/namespace.yaml
- k8s/configmap.yaml
- k8s/deployment.yaml
- k8s/service.yaml

## Deployment Commands

```bash
minikube start --driver=docker

docker build -t devops-project4:v1 .

minikube image load devops-project4:v1

kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/configmap.yaml
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml

kubectl get pods -n devops-project4
kubectl get services -n devops-project4
```

## Author
DevOps Portfolio Project

## Status
Completed - Kubernetes Deployment
