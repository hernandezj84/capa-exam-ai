# Lab 3.2 — Managing Applications with Argo CD

**Course:** LFS256 — DevOps and Workflow Management with Argo  
**Objective:** Deploy, update, rollback, and delete an application using Argo CD and GitOps principles.

**Prerequisites:** Argo CD installed and running (Lab 3.1 complete).

---

## 1. Fork the Repository

Fork: https://github.com/lftraining/LFS256-code

Before continuing, edit `argocd/example-app/service.yaml` in your fork and change `targetPort` to `80`.

---

## 2. Create the Application in Argo CD

Open the UI at **https://localhost:8080** → click **"+ New App"** and fill in:

| Field | Value |
|-------|-------|
| Application Name | `example-app` (or your choice) |
| Project Name | `default` |
| Sync Options | tick **Auto-Create Namespace** |
| Repository URL | URL of your forked repo |
| Path | `argocd/example-app` |
| Cluster URL | `https://kubernetes.default.svc` |
| Namespace | `default` (or your choice) |

Click **"Create"**. The app will show status **OutOfSync** — it hasn't been deployed yet.

---

## 3. Deploy the Application (First Sync)

In the UI click **"Sync"** → **"Synchronize"**.

Status should change to **Synced** and then **Healthy**.

---

## 4. Access the Deployed Application

Port-forward the app service (run in a separate terminal):

```bash
kubectl port-forward svc/argocd-example-app-service 9090:3000 --address 0.0.0.0
```

Expected output:
```
Forwarding from 127.0.0.1:9090 -> 3000
Forwarding from [::1]:9090 -> 3000
```

Open **http://localhost:9090** in your browser — you should see `Application Version: 1.0.0`.

Verify with curl:
```bash
curl localhost:9090
```

Expected output:
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>ArgoCD is great!</title>
</head>
<body>
  <p>Application Version: 1.0.0</p>
</body>
</html>
```

> The deployment has `replicas: 2` — you'll see two pods in the UI.

---

## 5. Update the Application Image

In your forked repo, edit `argocd/example-app/deployment.yaml`:

```yaml
# Change:
image: liquidreply/argocd-example-app:1
# To:
image: liquidreply/argocd-example-app:2
```

Commit and push the change.

In the UI click **"Refresh"** — status will show **OutOfSync**.

### Option A — Manual Sync
Click **"Sync"** → **"Synchronize"**.

### Option B — Enable Auto-Sync
Click the app → **"App Details"** → **"Enable Auto-Sync"** → confirm.  
From this point on, any Git change triggers an automatic sync.

After sync, restart the port-forward and verify:

```bash
kubectl port-forward svc/argocd-example-app-service 9090:3000 --address 0.0.0.0

# In another terminal:
curl localhost:9090
# Expected: <p>Application Version: 2.0.0</p>
```

---

## 6. Rollback

In the UI, inside the application view, click **"History and Rollback"**.

A window shows all deployment history. Click the **kebab menu (⋮)** on the previous deployment and choose **"Rollback"**.

> If Auto-Sync is enabled, you will be prompted to disable it before the rollback can proceed.

After rollback, the app will show **OutOfSync** (live state no longer matches Git). Restart port-forward and verify:

```bash
kubectl port-forward svc/argocd-example-app-service 9090:3000 --address 0.0.0.0

# In another terminal:
curl localhost:9090
# Expected: <p>Application Version: 1.0.0</p>
```

---

## 7. Delete the Application

In the UI click **"Delete"** in the application toolbar. You will be prompted to choose a deletion policy:

| Policy | Behavior |
|--------|----------|
| **Foreground propagation** | Argo CD terminates all child resources before the parent |
| **Background propagation** | Parent deleted first; Kubernetes removes children asynchronously |
| **Do not touch resources** | Removes from Argo CD management but keeps resources in cluster |

Type your app name and click **OK** (foreground policy recommended).

---

## Summary of All Commands

```bash
# Port-forward Argo CD UI (terminal 1)
kubectl port-forward svc/argocd-server -n argocd 8080:443 --address 0.0.0.0

# Port-forward the example app (terminal 1)
kubectl port-forward svc/argocd-example-app-service 9090:3000 --address 0.0.0.0

# Test the app (terminal 2)
curl localhost:9090
```
