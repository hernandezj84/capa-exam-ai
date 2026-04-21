# Final exam of course (not certification)
## Question
Which of the following is a valid use case for Argo Workflows?

a.
Managing Argo CD RBAC policies
b.
Orchestrating machine learning pipelines
c.
Replacing Docker networking
d.
Serving as a Kubernetes ingress controller
B

Question
Which statement best describes how Argo Rollouts uses Kubernetes Service resources during a Blue-Green deployment?

a.
Argo Rollouts deletes the Service when switching traffic
b.
Argo Rollouts modifies the serviceAccount to update pod labels
c.
Argo Rollouts replaces the pod template hash manually
d.
Argo Rollouts updates the selector of the Service to route traffic to the new ReplicaSet X

Question
Which of the following best describes the purpose of the Argo CD Application Controller?

a.
It provides the user interface for Argo CD
b.
It handles Git repository credentials
c.
It stores Kubernetes Secrets used for authentication
d.
It continuously compares the desired and live states and applies changes as needed

Question
What does Argo Rollouts use to determine whether a new version of an application should be promoted or rolled back automatically during a deployment?

a.
ReplicaSets
b.
Feature Flags
c.
AnalysisRuns and metrics
Your Answer: Correct 
d.
Helm Charts


Question
Which component is responsible for initiating the event-driven process by generating events in Argo Events?

a.
Event Source
Your Answer: Correct 
b.
Sensor
c.
EventBus
d.
Trigger

Question
What is the correct sequence of components that handle events in Argo Events, from generation to action?

a.
Trigger → EventBus → Sensor → Event Source
b.
EventBus → Sensor → Event Source → Trigger
c.
Event Source → EventBus → Sensor → Trigger
Your Answer: Correct 
d.
Event Source → Trigger → Sensor → EventBus

Question
In Argo Workflows, what allows you to encapsulate reusable logic that can be shared across multiple workflows?

a.
WorkflowTemplate
Your Answer: Correct 
b.
Workflow DAGs
c.
Output Parameters
d.
Argo Server

Question
True or False? The Argo CD API server is responsible for applying manifests directly to the Kubernetes cluster.

a.
True
b.
False

Question
Which of the following tools must be installed locally to create a Kubernetes cluster for Argo testing?

a.
Terraform and Ansible
b.
Docker, kubectl, and kind
Your Answer: Correct 
c.
Jenkins and Git
d.
Helm and Prometheus

Question
What is the primary function of Argo CD?

a.
Managing container runtime environments
b.
Executing ML pipelines using data-driven jobs
c.
Deploying applications to Kubernetes based on Git repositories
Your Answer: Correct 
d.
Monitoring network traffic within Kubernetes