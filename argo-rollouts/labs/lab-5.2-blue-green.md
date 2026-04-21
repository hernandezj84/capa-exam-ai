# Lab 5.2 — Argo Rollouts Blue-Green

**Course:** LFS256 — DevOps and Workflow Management with Argo  
**Objective:** Deploy a blue-green rollout, perform an upgrade, and rollback using Argo Rollouts.

**Prerequisites:** Argo Rollouts installed (Lab 5.1 complete).

---

## How Blue-Green Works

```
                    ┌─────────────────┐
Traffic ──────────► │  Active Service  │──► blue pods (current)
                    └─────────────────┘
                    ┌─────────────────┐
Admin only ────────►│ Preview Service  │──► green pods (new)
                    └─────────────────┘
                            │
                      promote ▼
                    ┌─────────────────┐
Traffic ──────────► │  Active Service  │──► green pods (promoted)
                    └─────────────────┘
```

- `autoPromotionEnabled: false` → rollout pauses at preview, waits for manual promotion
- `autoPromotionEnabled: true` → promotes automatically without pausing

---

## 1. Install Resources

Check for existing rollouts:
```bash
kubectl get rollout
# No resources found in default namespace.
```

Create the Rollout (blue image):
```bash
cat <<EOF | kubectl apply -f -
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: rollout-bluegreen
spec:
  replicas: 2
  revisionHistoryLimit: 2
  selector:
    matchLabels:
      app: rollout-bluegreen
  template:
    metadata:
      labels:
        app: rollout-bluegreen
    spec:
      containers:
      - name: rollouts-demo
        image: argoproj/rollouts-demo:blue
        imagePullPolicy: Always
        ports:
        - containerPort: 8080
  strategy:
    blueGreen:
      activeService: rollout-bluegreen-active
      previewService: rollout-bluegreen-preview
      autoPromotionEnabled: false
EOF
```

Check status — will show **Degraded** because the services don't exist yet:
```bash
kubectl argo rollouts get ro rollout-bluegreen
# Status: ✖ Degraded
# InvalidSpec: service "rollout-bluegreen-active" not found
```

Create the **active** service:
```bash
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Service
metadata:
  name: rollout-bluegreen-active
  labels:
    app: rollout-bluegreen-active
spec:
  ports:
  - name: "80"
    port: 80
    protocol: TCP
    targetPort: 80
  selector:
    app: rollout-bluegreen
  type: ClusterIP
EOF
```

Create the **preview** service:
```bash
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Service
metadata:
  name: rollout-bluegreen-preview
  labels:
    app: rollout-bluegreen-preview
spec:
  ports:
  - name: "80"
    port: 80
    protocol: TCP
    targetPort: 80
  selector:
    app: rollout-bluegreen
  type: ClusterIP
EOF
```

Verify rollout is now **Healthy**:
```bash
kubectl argo rollouts get ro rollout-bluegreen
```

Expected output:
```
Name:       rollout-bluegreen
Status:     ✔ Healthy
Strategy:   BlueGreen
Images:     argoproj/rollouts-demo:blue (stable, active)
Replicas:
  Desired:  2  Current: 2  Updated: 2  Ready: 2  Available: 2
```

---

## 2. Perform an Upgrade (blue → green)

Apply the Rollout with the updated **green** image:
```bash
cat <<EOF | kubectl apply -f -
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: rollout-bluegreen
spec:
  replicas: 2
  revisionHistoryLimit: 2
  selector:
    matchLabels:
      app: rollout-bluegreen
  template:
    metadata:
      labels:
        app: rollout-bluegreen
    spec:
      containers:
      - name: rollouts-demo
        image: argoproj/rollouts-demo:green
        imagePullPolicy: Always
        ports:
        - containerPort: 8080
  strategy:
    blueGreen:
      activeService: rollout-bluegreen-active
      previewService: rollout-bluegreen-preview
      autoPromotionEnabled: false
EOF
```

Status changes to **Paused** — green pods are running in preview, blue still serves traffic:
```bash
kubectl argo rollouts get ro rollout-bluegreen
# Status: ॥ Paused (BlueGreenPause)
# Images: blue (stable, active) | green (preview)
# Current: 4 pods (2 blue + 2 green)

kubectl get replicaset
# Two ReplicaSets — one per version
```

Promote the green version to active:
```bash
kubectl argo rollouts promote rollout-bluegreen
# rollout 'rollout-bluegreen' promoted
```

Check status after promotion:
```bash
kubectl argo rollouts get ro rollout-bluegreen
# Status:  ✔ Healthy
# Images:  argoproj/rollouts-demo:green (stable, active)
# revision:2 → stable,active
# revision:1 → ScaledDown (blue pods terminating)

# Verify the active service selector points to the new ReplicaSet
kubectl describe svc rollout-bluegreen-active
# Selector: app=rollout-bluegreen,rollouts-pod-template-hash=75695867f
```

---

## 3. Perform a Rollback (green → blue)

```bash
kubectl argo rollouts undo rollout-bluegreen
# rollout 'rollout-bluegreen' undo
```

Status is **Paused** again — blue is now in preview, green still active:
```bash
kubectl argo rollouts get ro rollout-bluegreen
# Status: ॥ Paused
# Images: blue (preview) | green (stable, active)
```

> `undo` alone does NOT make blue active — it enters the pausing phase. You must promote.

Promote blue back to active:
```bash
kubectl argo rollouts promote rollout-bluegreen
# rollout 'rollout-bluegreen' promoted
```

Verify blue is active again:
```bash
kubectl argo rollouts get ro rollout-bluegreen
# Status:  ✔ Healthy
# Images:  argoproj/rollouts-demo:blue (stable, active)

kubectl describe svc rollout-bluegreen-active
# Selector: rollouts-pod-template-hash=5ffd47b8d4  ← back to blue ReplicaSet
```

---

## 4. Clean Up

```bash
kubectl delete rollout rollout-bluegreen
kubectl delete svc rollout-bluegreen-active rollout-bluegreen-preview
```

---

## Summary of All Commands

```bash
# Check rollouts
kubectl get rollout
kubectl argo rollouts get ro rollout-bluegreen

# Check ReplicaSets
kubectl get replicaset

# Inspect active service
kubectl describe svc rollout-bluegreen-active

# Promote
kubectl argo rollouts promote rollout-bluegreen

# Rollback
kubectl argo rollouts undo rollout-bluegreen

# Clean up
kubectl delete rollout rollout-bluegreen
kubectl delete svc rollout-bluegreen-active rollout-bluegreen-preview
```

---

## Key Exam Points

| Concept | Detail |
|---------|--------|
| `autoPromotionEnabled: false` | Rollout pauses at preview — requires manual `promote` |
| `autoPromotionEnabled: true` | Promotes automatically without pausing |
| During upgrade | 4 pods running (2 active + 2 preview) |
| After promotion | Old ReplicaSet scales down, new becomes `stable,active` |
| `undo` alone | Does NOT rollback immediately — still requires `promote` |
| Active service selector | Updated by Argo Rollouts to point to the current active ReplicaSet |
