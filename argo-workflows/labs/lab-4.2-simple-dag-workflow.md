# Lab 4.2 — A Simple DAG Workflow

**Course:** LFS256 — DevOps and Workflow Management with Argo  
**Objective:** Create a WorkflowTemplate and a DAG Workflow that defines task dependencies (diamond pattern: A → B,C → D).

**Prerequisites:** Argo Workflows installed and running (Lab 4.1 complete).

---

## DAG Diamond Pattern

```
    A
   / \
  B   C
   \ /
    D
```

- **A** runs first (no dependencies)
- **B** and **C** run in parallel after A
- **D** runs after both B and C complete

---

## 1. Create the WorkflowTemplate

```bash
cat <<EOF > dag-workflow-template.yaml
apiVersion: argoproj.io/v1alpha1
kind: WorkflowTemplate
metadata:
  name: echo-template
  namespace: argo
spec:
  serviceAccountName: argo
  templates:
  - name: echo
    inputs:
      parameters:
      - name: message
    container:
      image: alpine:3.7
      command: [echo, "{{inputs.parameters.message}}"]
EOF
```

---

## 2. Create the DAG Workflow

```bash
cat <<EOF > dag-workflow.yaml
apiVersion: argoproj.io/v1alpha1
kind: Workflow
metadata:
  generateName: dag-diamond-
  namespace: argo
spec:
  entrypoint: diamond
  templates:
  - name: diamond
    dag:
      tasks:
      - name: A
        arguments:
          parameters: [{name: message, value: A}]
        templateRef:
          name: echo-template
          template: echo
      - name: B
        dependencies: [A]
        arguments:
          parameters: [{name: message, value: B}]
        templateRef:
          name: echo-template
          template: echo
      - name: C
        dependencies: [A]
        arguments:
          parameters: [{name: message, value: C}]
        templateRef:
          name: echo-template
          template: echo
      - name: D
        dependencies: [B, C]
        arguments:
          parameters: [{name: message, value: D}]
        templateRef:
          name: echo-template
          template: echo
EOF
```

---

## 3. Grant RBAC Permissions

> Required for the `argo` ServiceAccount to manage workflow resources. For production follow the [official RBAC docs](https://argo-workflows.readthedocs.io/en/latest/workflow-rbac/).

```bash
kubectl create rolebinding default-admin \
  --clusterrole=admin \
  --serviceaccount=argo:default \
  -n argo
```

---

## 4. Deploy the Resources

```bash
# Apply the WorkflowTemplate
kubectl apply -f dag-workflow-template.yaml

# Submit the DAG Workflow (generates a unique name)
kubectl create -f dag-workflow.yaml
```

---

## 5. Inspect the Resources

```bash
# Check WorkflowTemplate
kubectl -n argo get workflowtemplates.argoproj.io
# NAME            AGE
# echo-template   13m

# Check Workflow status (kubectl)
kubectl -n argo get workflow
# NAME                STATUS      AGE
# dag-diamond-fnct6   Running     13s

# Check Workflow status (argo CLI)
argo -n argo list

# Get detailed Workflow info (replace with your generated name)
argo -n argo get dag-diamond-fnct6

# View logs for the whole workflow
argo -n argo logs dag-diamond-fnct6
```

Expected log output (order of B and C may vary):
```
dag-diamond-fnct6-echo-...: A
dag-diamond-fnct6-echo-...: C
dag-diamond-fnct6-echo-...: B
dag-diamond-fnct6-echo-...: D
```

---

## 6. Clean Up

```bash
kubectl -n argo delete workflow dag-diamond-fnct6
kubectl -n argo delete workflowtemplates.argoproj.io echo-template
```

---

## Summary of All Commands

```bash
# RBAC
kubectl create rolebinding default-admin --clusterrole=admin --serviceaccount=argo:default -n argo

# Deploy
kubectl apply -f dag-workflow-template.yaml
kubectl create -f dag-workflow.yaml

# Inspect
kubectl -n argo get workflowtemplates.argoproj.io
kubectl -n argo get workflow
argo -n argo list
argo -n argo get <workflow-name>
argo -n argo logs <workflow-name>

# Clean up
kubectl -n argo delete workflow <workflow-name>
kubectl -n argo delete workflowtemplates.argoproj.io echo-template
```
