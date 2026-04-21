# CAPA Practice Exam — 40 Questions

Source: https://gitlab.com/cncf-exams/certified-argo-project-associate-capa

**Distribution:**
- Argo Workflows: 36% — 14 questions (Q1–Q14)
- Argo CD: 34% — 14 questions (Q15–Q28)
- Argo Rollouts: 18% — 7 questions (Q29–Q35)
- Argo Events: 12% — 5 questions (Q36–Q40)

---

## Argo Workflows (Q1–Q14)

**Q1.** What is the primary purpose of Argo Workflows?
- A) Managing Kubernetes RBAC policies
- B) Orchestrating parallel jobs and complex workflows on Kubernetes
- C) Monitoring application health metrics
- D) Storing container images

**Q2.** Which workflow pattern enables explicit task dependencies with parallel execution?
- A) Steps
- B) DAG
- C) Template
- D) Script

**Q3.** What is the role of the Workflow Executor in Argo Workflows?
- A) Manages RBAC and authentication
- B) Schedules workflow jobs across nodes
- C) Runs inside each pod to handle artifacts and state management
- D) Provides the API and UI interface

**Q4.** Which template type is used to run an inline Python or Bash script?
- A) `container`
- B) `resource`
- C) `script`
- D) `dag`

**Q5.** Where are input artifacts typically retrieved from in Argo Workflows?
- A) Only from local disk
- B) Storage backends like S3, GCS, or Git
- C) Only from ConfigMaps
- D) From the Argo Server cache

**Q6.** Which field references a global workflow parameter inside a template?
- A) `{{inputs.parameters.name}}`
- B) `{{workflow.parameters.name}}`
- C) `{{global.parameters.name}}`
- D) `{{spec.parameters.name}}`

**Q7.** A workflow step must retry up to 3 times only when it fails due to a non-zero exit code. Which `retryPolicy` value is correct?
- A) `Always`
- B) `OnTransientError`
- C) `OnError`
- D) `OnFailure`

**Q8.** How do you set a per-template execution timeout in Argo Workflows?
- A) `spec.timeout`
- B) `activeDeadlineSeconds`
- C) `maxDuration`
- D) `timeoutSeconds`

**Q9.** In a DAG template, how does a task declare it depends on another task named `build`?
- A) `requires: [build]`
- B) `dependsOn: build`
- C) `dependencies: [build]`
- D) `after: build`

**Q10.** Which template type creates or deletes a Kubernetes resource as part of a workflow?
- A) `script`
- B) `container`
- C) `resource`
- D) `suspend`

**Q11.** What does a `suspend` template do in a workflow?
- A) Cancels the workflow permanently
- B) Pauses execution until manually resumed
- C) Waits for an artifact to become available
- D) Scales down the workflow executor

**Q12.** Output artifacts from a workflow step are stored in which configuration section?
- A) `spec.artifacts`
- B) `inputs.artifacts`
- C) `outputs.artifacts`
- D) `workflow.artifacts`

**Q13.** Which component is responsible for managing workflow lifecycle in Argo Workflows?
- A) Argo Server
- B) Workflow Executor
- C) Workflow Controller
- D) Argo Events Sensor

**Q14.** A Steps-based workflow defines three steps in sequence. Step 2 fails. What happens by default?
- A) Step 3 runs anyway
- B) The workflow retries from Step 1
- C) The workflow stops and is marked as failed
- D) Step 2 is skipped and Step 3 runs

---

## Argo CD (Q15–Q28)

**Q15.** Which Argo CD component handles Git caching and manifest generation?
- A) Application Controller
- B) API Server
- C) Repository Server
- D) Dex

**Q16.** What does Argo CD's `selfHeal: true` option do?
- A) Restarts failed pods automatically
- B) Reverts manual changes made directly in the cluster
- C) Upgrades Helm chart versions automatically
- D) Re-clones the Git repository on every sync

**Q17.** Which sync option removes resources from the cluster that no longer exist in Git?
- A) `selfHeal`
- B) `prune`
- C) `force`
- D) `replace`

**Q18.** What is the purpose of an AppProject in Argo CD?
- A) To store Helm values
- B) To define RBAC, source restrictions, and sync windows for a group of apps
- C) To manage cluster-level network policies
- D) To cache Git repositories locally

**Q19.** Sync waves are controlled by which annotation?
- A) `argocd.argoproj.io/sync-phase`
- B) `argocd.argoproj.io/sync-wave`
- C) `argocd.argoproj.io/wave-order`
- D) `argocd.argoproj.io/hook-weight`

**Q20.** Which hook runs before the sync operation begins?
- A) `PostSync`
- B) `SyncFail`
- C) `PreSync`
- D) `PreDeploy`

**Q21.** What health status does Argo CD show when resources are still being updated?
- A) Healthy
- B) Degraded
- C) Unknown
- D) Progressing

**Q22.** Which Argo CD component manages authentication and RBAC?
- A) Repository Server
- B) Application Controller
- C) API Server
- D) Redis

**Q23.** Where are RBAC policies for Argo CD stored?
- A) `argocd-repo-creds` Secret
- B) `argocd-rbac-cm` ConfigMap
- C) `argocd-cm` ConfigMap
- D) `argocd-tls-certs` Secret

**Q24.** Which tool does Argo CD natively support for image transformers and namespace modifications?
- A) Helm
- B) Jsonnet
- C) Kustomize
- D) Terraform

**Q25.** An Application's sync policy is set to `automated` with no other options. A developer manually deletes a Deployment in the cluster. What happens?
- A) Argo CD does nothing until the next manual sync
- B) Argo CD recreates the Deployment on the next reconciliation
- C) Argo CD marks the app as Degraded permanently
- D) Argo CD deletes the app

**Q26.** What is a sync window in an AppProject?
- A) A time range during which syncs are allowed or denied
- B) A preview of changes before applying them
- C) The interval between automated syncs
- D) A diff view of Git vs live state

**Q27.** In Argo CD, what does the `targetRevision` field in an Application spec define?
- A) The Kubernetes API version to use
- B) The Git branch, tag, or commit SHA to deploy from
- C) The Helm chart version
- D) The namespace in the destination cluster

**Q28.** Which SSO integration does Argo CD use by default?
- A) Keycloak
- B) Auth0
- C) Dex
- D) Okta

---

## Argo Rollouts (Q29–Q35)

**Q29.** What Kubernetes resource does a Rollout object replace?
- A) StatefulSet
- B) DaemonSet
- C) Deployment
- D) ReplicaSet

**Q30.** In a canary deployment, what does `setWeight: 20` mean?
- A) 20 pods run the new version
- B) 20% of traffic is routed to the new version
- C) The rollout pauses for 20 minutes
- D) 20% of nodes are upgraded

**Q31.** Which custom resource defines how metrics are queried for automated promotion decisions?
- A) `AnalysisRun`
- B) `Experiment`
- C) `AnalysisTemplate`
- D) `MetricsProvider`

**Q32.** In a blue-green deployment, what is the `previewService` used for?
- A) It receives all production traffic
- B) It points to the old (blue) version
- C) It routes traffic to the new version before promotion
- D) It is a health check endpoint

**Q33.** Which kubectl plugin command manually promotes a canary rollout?
- A) `kubectl argo rollouts advance`
- B) `kubectl argo rollouts promote`
- C) `kubectl argo rollouts approve`
- D) `kubectl argo rollouts continue`

**Q34.** What happens when an AnalysisRun fails during a canary rollout?
- A) The rollout pauses and waits for manual intervention
- B) The rollout continues to the next step
- C) The rollout automatically rolls back
- D) The new pods are restarted

**Q35.** Which metric provider is shown in AnalysisTemplate examples for querying HTTP success rates?
- A) Datadog
- B) Grafana
- C) Prometheus
- D) New Relic

---

## Argo Events (Q36–Q40)

**Q36.** What is the role of the Event Bus in Argo Events?
- A) Receives events from external sources
- B) Provides reliable message delivery between Event Sources and Sensors
- C) Executes triggers when events arrive
- D) Stores workflow artifacts

**Q37.** Which component in Argo Events listens for events and fires triggers?
- A) Event Source
- B) Event Bus
- C) Sensor
- D) Trigger Handler

**Q38.** Which Event Source type would you use to trigger workflows on a GitHub push event?
- A) Calendar
- B) Kafka
- C) Webhook
- D) Resource

**Q39.** What messaging system backs the Argo Events Event Bus by default?
- A) RabbitMQ
- B) Apache Kafka
- C) Redis Streams
- D) NATS Streaming

**Q40.** A Sensor has a dependency on an Event Source and a trigger that submits an Argo Workflow. What field in the Sensor spec defines which Event Source and event name to listen for?
- A) `triggers`
- B) `subscriptions`
- C) `dependencies`
- D) `listeners`

---

## Answer Key

| Q  | A | Q  | A | Q  | A | Q  | A |
|----|---|----|---|----|---|----|---|
| 1  | B | 11 | B | 21 | D | 31 | C |
| 2  | B | 12 | C | 22 | C | 32 | C |
| 3  | C | 13 | C | 23 | B | 33 | B |
| 4  | C | 14 | C | 24 | C | 34 | C |
| 5  | B | 15 | C | 25 | B | 35 | C |
| 6  | B | 16 | B | 26 | A | 36 | B |
| 7  | D | 17 | B | 27 | B | 37 | C |
| 8  | B | 18 | B | 28 | C | 38 | C |
| 9  | C | 19 | B | 29 | C | 39 | D |
| 10 | C | 20 | C | 30 | B | 40 | C |
