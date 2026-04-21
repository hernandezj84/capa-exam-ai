# Lab 4.1 — Installing Argo Workflows

**Course:** LFS256 — DevOps and Workflow Management with Argo  
**Objective:** Install Argo Workflows, access the UI, install the CLI, and explore native Kubernetes resources.

---

## 1. Deploy Argo Workflows

```bash
# Create the argo namespace
kubectl create namespace argo

# Deploy Argo Workflows using the official install manifest
kubectl apply -n argo -f \
  https://github.com/argoproj/argo-workflows/releases/download/v3.7.3/install.yaml

# Verify pods are running
kubectl -n argo get pods
```

Expected output:
```
NAME                                   READY   STATUS    RESTARTS   AGE
argo-server-5fdfcf6fd6-tfx6m          1/1     Running   0          2m
workflow-controller-5df59665c9-zz92b   1/1     Running   0          2m
```

> Keep each Argo tool in its own namespace (argo, argocd, etc.) — they work together but are independent.

---

## 2. Access the UI Dashboard

### Patch auth mode to bypass login (dev only)

By default the UI requires a Kubernetes bearer token. Switch to server auth mode:

```bash
kubectl patch deployment argo-server -n argo \
  --type='json' \
  -p='[{"op": "replace", "path": "/spec/template/spec/containers/0/args", "value": [
    "server",
    "--auth-mode=server"
  ]}]'
```

### Fix RBAC for workflow task results

```bash
kubectl apply -f - <<EOF
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: workflow-role
  namespace: argo
rules:
- apiGroups: ["argoproj.io"]
  resources: ["workflowtaskresults"]
  verbs: ["create", "patch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: workflow-role-binding
  namespace: argo
subjects:
- kind: ServiceAccount
  name: default
  namespace: argo
roleRef:
  kind: Role
  name: workflow-role
  apiGroup: rbac.authorization.k8s.io
EOF
```

### Port-forward the UI (separate terminal)

```bash
kubectl -n argo port-forward deployment/argo-server 2746:2746 --address 0.0.0.0
```

Open **https://localhost:2746** (accept the TLS warning — self-signed cert).

> Use **HTTPS**, not HTTP. Using http://localhost:2746 breaks the port-forward.

---

## 3. Install the Argo Workflows CLI

**Ubuntu 24.04:**
```bash
wget https://github.com/argoproj/argo-workflows/releases/download/v3.7.3/argo-linux-amd64.gz -O argo.gz
gunzip argo.gz
chmod +x argo
sudo mv argo /usr/local/bin/
```

**Mac (Homebrew):**
```bash
brew install argo
```

Verify the installation:
```bash
argo version
```

Expected output:
```
argo: v3.7.3
BuildDate: 2025-10-14T11:39:00Z
GitCommit: bded09fe4abd37cb98d7fc81b4c14a6f5034e9ab
GitTag: v3.7.3
GoVersion: go1.24.7
Platform: linux/amd64
```

---

## 4. Shell Auto-completion (Optional)

```bash
# Bash
source <(argo completion bash)

# Zsh
source <(argo completion zsh)
```

---

## 5. Common CLI Commands

```bash
argo list                        # list all workflows
argo get <workflow-name>         # display details about a workflow
argo submit <workflow-file.yaml> # submit a workflow
argo watch <workflow-name>       # watch workflow progress in real time
argo logs <workflow-name>        # display logs for workflow pod(s)
argo template list               # list workflow templates
```

> The CLI defaults to Kubernetes API mode — no Argo Server needed. Large workflows and the workflow archive require server mode.

---

## Summary of All Commands

```bash
# Install
kubectl create namespace argo
kubectl apply -n argo -f https://github.com/argoproj/argo-workflows/releases/download/v3.7.3/install.yaml
kubectl -n argo get pods

# Patch auth mode
kubectl patch deployment argo-server -n argo \
  --type='json' \
  -p='[{"op": "replace", "path": "/spec/template/spec/containers/0/args", "value": ["server","--auth-mode=server"]}]'

# Port-forward UI
kubectl -n argo port-forward deployment/argo-server 2746:2746 --address 0.0.0.0

# Install CLI (Ubuntu)
wget https://github.com/argoproj/argo-workflows/releases/download/v3.7.3/argo-linux-amd64.gz -O argo.gz
gunzip argo.gz && chmod +x argo && sudo mv argo /usr/local/bin/

# Verify CLI
argo version
```
