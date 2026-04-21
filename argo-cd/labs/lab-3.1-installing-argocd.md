# Lab 3.1 — Installing Argo CD

**Course:** LFS256 — DevOps and Workflow Management with Argo  
**Objective:** Install Argo CD and gain access to both the web UI and CLI.

---

## 1. Deploy Argo CD to Kubernetes

```bash
# Create the argocd namespace
kubectl create namespace argocd

# Deploy Argo CD using the quick start manifest
kubectl apply -n argocd -f \
  https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# Verify pods are running
kubectl get pods -n argocd
```

---

## 2. Access via UI

Run the port-forward in a **separate terminal** (it will block the session):

```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443 --address 0.0.0.0
```

Expected output:
```
Forwarding from 127.0.0.1:8080 -> 8080
Forwarding from [::1]:8080 -> 8080
```

Get the auto-generated admin password (run in a **new terminal**):

```bash
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d; echo
```

Open the UI at **https://localhost:8080** (accept the TLS warning — self-signed cert).

> Use **HTTPS**, not HTTP. Using http://localhost:8080 breaks the port-forward.

Login credentials:
- **Username:** `admin`
- **Password:** output from the command above

---

## 3. Install the Argo CD CLI

**Ubuntu 24.04:**
```bash
wget https://github.com/argoproj/argo-cd/releases/download/v3.1.8/argocd-linux-amd64 -O argocd
chmod +x argocd
sudo mv argocd /usr/local/bin/
```

**Mac / Linux / WSL (Homebrew):**
```bash
brew install argocd
```

---

## 4. Login via CLI

```bash
argocd login localhost:8080 --username admin --password <password-from-step-2>
```

When prompted about the self-signed certificate, type `y` to proceed insecurely.

Expected output:
```
WARNING: server certificate had error: tls: failed to verify certificate: x509: certificate signed by unknown authority.
Proceed insecurely (y/n)? y
Username: admin
Password:
'admin:login' logged in successfully
Context 'localhost:8080' updated
```

---

## Summary of All Commands

| Step | Command |
|------|---------|
| Create namespace | `kubectl create namespace argocd` |
| Install Argo CD | `kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml` |
| Check pods | `kubectl get pods -n argocd` |
| Port-forward UI | `kubectl port-forward svc/argocd-server -n argocd 8080:443 --address 0.0.0.0` |
| Get admin password | `kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" \| base64 -d; echo` |
| Install CLI (brew) | `brew install argocd` |
| CLI login | `argocd login localhost:8080 --username admin --password <password>` |
