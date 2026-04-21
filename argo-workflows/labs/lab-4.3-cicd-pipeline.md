# Lab 4.3 — CI/CD Using Argo Workflows

**Course:** LFS256 — DevOps and Workflow Management with Argo  
**Objective:** Implement a CI/CD pipeline using Argo Workflows with build, test, and deploy steps.

**Prerequisites:** Argo Workflows installed and running (Lab 4.1 complete).

---

## Pipeline Overview

```
build  →  test  →  deploy
```

| Step | Image | Action |
|------|-------|--------|
| build | `python:3.11` | Simulates building the app (`print('build')`) |
| test | `python:3.11` | Runs unit tests via `unittest discover` |
| deploy | `python:3.11` | Simulates deployment (`print('deploy')`) |

> In a real pipeline, the deploy step would push to a container registry (ECR, Harbor) and apply to production.

---

## 1. Create the Workflow Manifest

```bash
cat <<EOF > workflow-ci.yaml
apiVersion: argoproj.io/v1alpha1
kind: Workflow
metadata:
  name: python-app
  namespace: argo
spec:
  entrypoint: python-app
  templates:
  - name: python-app
    steps:
    - - name: build
        template: build
    - - name: test
        template: test
    - - name: deploy
        template: deploy

  - name: build
    container:
      image: python:3.11
      command: [python]
      args: ["-c", "print('build')"]

  - name: test
    container:
      image: python:3.11
      command: [python]
      args: ["-m", "unittest", "discover", "-s", "/app/tests"]
      volumeMounts:
      - name: test-volume
        mountPath: /app/tests
    volumes:
    - name: test-volume
      hostPath:
        path: /path/to/tests

  - name: deploy
    container:
      image: python:3.11
      command: [python]
      args: ["-c", "print('deploy')"]
EOF
```

---

## 2. Deploy the Workflow

```bash
kubectl -n argo apply -f workflow-ci.yaml
```

---

## 3. Inspect the Workflow

```bash
# Get workflow status
argo -n argo get python-app
```

Expected output:
```
Name:              python-app
Namespace:         argo
Status:            Succeeded
Duration:          48 seconds
Progress:          3/3

STEP                TEMPLATE    PODNAME                           DURATION
✔ python-app        python-app
├───✔ build         build       python-app-build-3831382643       19s
├───✔ test          test        python-app-test-461837862          4s
└───✔ deploy        deploy      python-app-deploy-988129288        5s
```

```bash
# Check pods (one per step)
kubectl get pods -n argo
```

Expected output:
```
NAME                              READY   STATUS      RESTARTS
argo-server-66c9577ddc-cf9zf      1/1     Running     0
python-app-build-3831382643       0/2     Completed   0
python-app-test-461837862         0/2     Completed   0
python-app-deploy-988129288       0/2     Completed   0
workflow-controller-5bb95ffc45    1/1     Running     0
```

```bash
# View logs for all steps
argo -n argo logs python-app
```

Expected output:
```
python-app-build-...: build
python-app-test-...:  Ran 0 tests in 0.000s
python-app-test-...:  OK
python-app-deploy-...: deploy
```

---

## Summary of All Commands

```bash
# Create manifest
cat <<EOF > workflow-ci.yaml
... (see above)
EOF

# Deploy
kubectl -n argo apply -f workflow-ci.yaml

# Inspect
argo -n argo get python-app
kubectl get pods -n argo
argo -n argo logs python-app

# Clean up
kubectl -n argo delete workflow python-app
```

---

## Key Takeaways

- **Steps pattern** runs tasks sequentially (`- -` double dash = sequential, single dash = parallel within a step)
- Each step runs in its own **pod** — visible in `kubectl get pods`
- The **test step** uses a `hostPath` volume to mount test files — replace `/path/to/tests` with your actual path
- For a real CI/CD pipeline, replace the `print()` commands with actual build/push/deploy logic
