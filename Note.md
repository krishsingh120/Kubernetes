# Minikube Basic Commands Guide

This guide covers the most important basic commands for working with [Minikube](https://minikube.sigs.k8s.io/), a tool for running Kubernetes clusters locally.

## Prerequisites

- Minikube installed on your system
- kubectl installed
- Docker installed (for Docker driver)

## Common Minikube Commands

### 1. Start Minikube

Start a local Kubernetes cluster:

```sh
minikube start
```

### 2. Start Minikube with Docker Driver

Start Minikube using Docker as the container runtime:

```sh
minikube start --driver=docker
```

### 3. Stop Minikube

Stop the running Minikube cluster:

```sh
minikube stop
```

### 4. Check Minikube Status

Check the status of your Minikube cluster:

```sh
minikube status
```

### 5. Check kubectl Context

Verify the current kubectl context (should point to minikube):

```sh
kubectl config current-context
```

View all available contexts:

```sh
kubectl config get-contexts
```

### 6. Check Nodes

List all nodes in your Minikube cluster:

```sh
kubectl get nodes
```

View detailed node information:

```sh
kubectl get nodes -o wide
```

### 7. Delete Minikube Cluster

(Optional) Delete the Minikube cluster and all its data:

```sh
minikube delete
```

## Additional Resources

- [Minikube Documentation](https://minikube.sigs.k8s.io/docs/)
- [Kubernetes Documentation](https://kubernetes.io/docs/)

---

**Note:** Run these commands in your terminal or command prompt.