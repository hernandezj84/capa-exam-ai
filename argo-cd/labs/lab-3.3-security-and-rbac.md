# Lab 3.3 — Argo CD Security and RBAC

**Course:** LFS256 — DevOps and Workflow Management with Argo  
**Objective:** Configure authentication and authorization in Argo CD using RBAC to finely manage user permissions.

**Prerequisites:** Argo CD installed and running (Lab 3.1 complete).

---

## 1. Create a New User

Open the `argocd-cm` ConfigMap for editing:

```bash
kubectl edit cm argocd-cm -n argocd
```

Add the new user in the `data` section:

```yaml
data:
  accounts.developer: login
```

### Install the Argo CD CLI (if not already done)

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

### Log in as admin

Get the admin password:
```bash
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d; echo
```

Login (requires active port-forward on 8080):
```bash
argocd login localhost:8080
```

### Set the developer password

```bash
argocd account update-password --account developer --new-password Developer123
```

> You will be prompted to enter the **admin** password to authorize the change.

---

## 2. Define RBAC Rules

Open the `argocd-rbac-cm` ConfigMap for editing:

```bash
kubectl edit cm argocd-rbac-cm -n argocd
```

Add the following `data` section:

```yaml
data:
  policy.csv: |
    p, role:synconly, applications, sync, */*, allow
    g, developer, role:synconly
  policy.default: role:readonly
```

### What each rule means

| Rule | Meaning |
|------|---------|
| `p, role:synconly, applications, sync, */*, allow` | Creates a role that can **only sync** applications (no delete, no create) |
| `g, developer, role:synconly` | Assigns the `developer` user to the `synconly` role |
| `policy.default: role:readonly` | Any user without an explicit role gets **read-only** access |

---

## 3. Test the RBAC Rules

If you deleted `example-app` in Lab 3.2, recreate it as admin with these settings:

| Field | Value |
|-------|-------|
| Application Name | `example-app` |
| Project Name | `default` |
| Sync Options | tick **Auto-Create Namespace** |
| Repository URL | URL of your forked repo |
| Path | `argocd/example-app` |
| Cluster URL | `https://kubernetes.default.svc` |
| Namespace | `default` |

### Test as the developer user

Log out as admin and log in as `developer` via the UI at **https://localhost:8080**:
- **Username:** `developer`
- **Password:** `Developer123`

Verify the following:

| Action | Expected Result |
|--------|-----------------|
| View applications | Allowed (read-only default) |
| **Sync** an application | **Allowed** (synconly role) |
| Delete an application | **Denied** (not in policy) |
| Create an application | **Denied** (not in policy) |

> Attempting a denied action (e.g., delete) will show a permission error in the UI.

---

## Summary of All Commands

```bash
# Edit argocd-cm to add the developer account
kubectl edit cm argocd-cm -n argocd

# Get admin password
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d; echo

# Login to Argo CD CLI
argocd login localhost:8080

# Set developer password
argocd account update-password --account developer --new-password Developer123

# Edit RBAC ConfigMap
kubectl edit cm argocd-rbac-cm -n argocd
```
