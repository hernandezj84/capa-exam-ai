# Lab 5.1 — Installing Argo Rollouts

**Course:** LFS256 — DevOps and Workflow Management with Argo  
**Objective:** Install Argo Rollouts, the kubectl plugin, and understand how to access Rollout resources.

---

## 1. Install Docker

Ensure Docker is installed and running.  
Instructions: https://docs.docker.com/get-docker/

---

## 2. Install Kind

Instructions: https://kind.sigs.k8s.io/docs/user/quick-start/

---

## 3. Create a Kubernetes Cluster with Kind

```bash
kind create cluster
```

Creates a single-node cluster inside a Docker container named `kind-kind`.

---

## 4. Install kubectl

Instructions: https://kubernetes.io/docs/tasks/tools/

---

## 5. Deploy Argo Rollouts

```bash
# Create the namespace
kubectl create namespace argo-rollouts

# Deploy Argo Rollouts v1.8.3
kubectl apply -n argo-rollouts -f \
  https://github.com/argoproj/argo-rollouts/releases/download/v1.8.3/install.yaml

# Verify pods are running
kubectl get pods -n argo-rollouts
```

> Installs the CRDs and the Argo Rollouts controller. Use v1.8.3 to match the course.

---

## 6. Install the kubectl Argo Rollouts Plugin

Unlike Argo CD and Argo Workflows, Argo Rollouts uses a **kubectl plugin** as its CLI.

**Ubuntu 24.04:**
```bash
wget https://github.com/argoproj/argo-rollouts/releases/download/v1.8.3/kubectl-argo-rollouts-linux-amd64 \
  -O kubectl-argo-rollouts
chmod +x kubectl-argo-rollouts
sudo mv kubectl-argo-rollouts /usr/local/bin/
```

**Mac / Linux / WSL (Homebrew):**
```bash
brew install argoproj/tap/kubectl-argo-rollouts
```

Verify the installation:
```bash
kubectl argo rollouts version
```

---

## 7. Access the UI Dashboard

```bash
kubectl argo rollouts dashboard
```

Expected output:
```
INFO[0000] Argo Rollouts Dashboard is now available at http://localhost:3100/rollouts
```

Open **http://localhost:3100** in your browser.

> Ignore any `connection refused` grpc errors in the output — the UI still works.  
> If no rollout resources exist, the dashboard will show "Loading…".

---

## 8. Shell Auto-Completion (Optional)

```bash
# Bash
source <(kubectl-argo-rollouts completion bash)

# Zsh
source <(kubectl-argo-rollouts completion zsh)
```

---

## 9. Common CLI Commands

```bash
kubectl get rollout                          # list rollouts (kubectl native)
kubectl argo rollouts get rollout <name>    # detailed rollout status
kubectl argo rollouts promote <name>        # manually promote a rollout
kubectl argo rollouts undo <name>           # rollback a rollout
kubectl argo rollouts dashboard             # open the UI dashboard
```

---

## Summary of All Commands

```bash
# Cluster setup
kind create cluster

# Install Argo Rollouts
kubectl create namespace argo-rollouts
kubectl apply -n argo-rollouts -f https://github.com/argoproj/argo-rollouts/releases/download/v1.8.3/install.yaml
kubectl get pods -n argo-rollouts

# Install plugin (Ubuntu)
wget https://github.com/argoproj/argo-rollouts/releases/download/v1.8.3/kubectl-argo-rollouts-linux-amd64 -O kubectl-argo-rollouts
chmod +x kubectl-argo-rollouts && sudo mv kubectl-argo-rollouts /usr/local/bin/

# Install plugin (Mac/Homebrew)
brew install argoproj/tap/kubectl-argo-rollouts

# Verify
kubectl argo rollouts version

# UI
kubectl argo rollouts dashboard
```
