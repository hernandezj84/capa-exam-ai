# Lab 5.3 — Migrating an Existing Deployment to Argo Rollouts

**Course:** LFS256 — DevOps and Workflow Management with Argo  
**Objective:** Migrate a vanilla Kubernetes Deployment to an Argo Rollout resource using `workloadRef`.

**Prerequisites:** Argo Rollouts installed (Lab 5.1 complete).

---

## Migration Flow

```
Deployment (3 replicas)
        │
        ▼
Rollout with workloadRef ──► both running (6 pods total)
        │
        ▼
Scale down Deployment to 0 ──► only Rollout manages workload
```

---

## 1. Create an Existing Deployment

```bash
kubectl create deploy nginx-deployment --image=nginx --replicas=3

# Verify
kubectl get po,deploy
```

Expected output:
```
NAME                                        READY   STATUS    RESTARTS   AGE
pod/nginx-deployment-7457467ffd-8r8jq       1/1     Running   0          9s
pod/nginx-deployment-7457467ffd-s79v2       1/1     Running   0          9s
pod/nginx-deployment-7457467ffd-s9b4h       1/1     Running   0          9s

NAME                               READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/nginx-deployment   3/3     3            3           9s
```

---

## 2. Convert Deployment to Rollout

Create a Rollout that references the existing Deployment via `workloadRef`:

```bash
cat <<EOF | kubectl apply -f -
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: nginx-rollout
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx-deployment
  workloadRef:
    apiVersion: apps/v1
    kind: Deployment
    name: nginx-deployment
  strategy:
    canary:
      steps:
      - setWeight: 20
      - pause: {duration: 10s}
EOF
```

> `workloadRef` tells Argo Rollouts to take over an existing Deployment. At this point **both** are running — 6 pods total.

```bash
kubectl get ro,deploy,po
# 3 pods managed by Deployment + 3 pods managed by Rollout = 6 pods
```

---

## 3. Scale Down the Deployment (Manual)

```bash
kubectl scale deployment/nginx-deployment --replicas=0
```

Now only the Rollout manages the workload:
```bash
kubectl get ro,deploy,po
# deployment: 0/0 pods
# rollout:    3/3 pods running
```

---

## 3b. Scale Down Automatically with `scaleDown`

Instead of manually scaling down, Argo Rollouts can handle it automatically.

First scale the Deployment back up:
```bash
kubectl scale deployment/nginx-deployment --replicas=3
```

Then apply the Rollout with the `scaleDown: onsuccess` parameter:

```bash
cat <<EOF | kubectl apply -f -
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: nginx-rollout
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx-deployment
  workloadRef:
    apiVersion: apps/v1
    kind: Deployment
    name: nginx-deployment
    scaleDown: onsuccess
  strategy:
    canary:
      steps:
      - setWeight: 20
      - pause: {duration: 10s}
EOF
```

`scaleDown` options:

| Value | Behavior |
|-------|----------|
| `never` | Deployment is never scaled down automatically |
| `onsuccess` | Scaled down after the Rollout succeeds |
| `progressively` | Scaled down gradually as the Rollout progresses |

Verify — Deployment is automatically scaled to 0, Rollout owns all 3 pods:
```bash
kubectl get ro,deploy,po
# deployment: 0/0
# rollout:    3/3 running
```

---

## 4. Clean Up

```bash
kubectl delete rollout nginx-rollout
kubectl delete deployment nginx-deployment
```

---

## Summary of All Commands

```bash
# Create existing deployment
kubectl create deploy nginx-deployment --image=nginx --replicas=3

# Create Rollout referencing the Deployment
cat <<EOF | kubectl apply -f -
... (workloadRef manifest above)
EOF

# Check all resources
kubectl get ro,deploy,po

# Manual scale down
kubectl scale deployment/nginx-deployment --replicas=0

# Auto scale down (apply Rollout with scaleDown: onsuccess)
kubectl scale deployment/nginx-deployment --replicas=3
cat <<EOF | kubectl apply -f -
... (scaleDown manifest above)
EOF

# Clean up
kubectl delete rollout nginx-rollout
kubectl delete deployment nginx-deployment
```

---

## Key Exam Points

| Concept | Detail |
|---------|--------|
| `workloadRef` | References an existing Deployment — Rollout takes over management |
| During migration | Both Deployment and Rollout run simultaneously (double the pods) |
| Manual scale down | `kubectl scale deployment/<name> --replicas=0` |
| `scaleDown: onsuccess` | Controller scales down the Deployment automatically after Rollout succeeds |
| After migration | Only the Rollout manages the pods; Deployment stays at 0 replicas |
