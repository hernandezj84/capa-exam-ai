# Argo rollouts
## Chapter Overview and Objectives
In this chapter, we delve into Argo Rollouts, a pivotal tool within the Argo suite, designed specifically for Continuous Delivery (CD) and GitOps practices. Argo Rollouts can be used as a stand-alone tool and therefore does not require any prior knowledge of ArgoCD (or other Argo-related tools). Through thematic discussions and hands-on labs, we aim to equip you with a comprehensive understanding of Argo Rollouts’ architecture, installation, and usage.

By the end of this chapter, you should be able to:

Understand and differentiate various Progressive Delivery patterns and decide when to use which.
Have a thorough understanding of what Argo Rollouts is and in what scenarios it might help.
Have an overview of Argo Rollouts architecture and functionality.

## Essentials of CI/CD and Progressive Delivery in Software Development
Continuous Integration (CI), Continuous Delivery (CD), and Progressive Delivery are key concepts in modern software development, particularly in the context of DevOps and agile practices. They represent different stages or approaches in the software release process. We will discuss them more in this chapter.

## Continuous Integration
Continuous Integration is a development practice where developers frequently integrate their code into a shared repository, preferably several times daily. Each integration is then verified by an automated build and automated tests.

### Frequent code commits
Encourage developers to often integrate their code into the main branch, reducing integration challenges.

### Automated tests
Cover frequent code commits. Automatically running tests on the new code to ensure it integrates well with the existing codebase. This does not only include unit tests, but also any other higher-order testing method, such as integration- or end-to-end tests.

### Immediate problem detection
Allows for quick detection and fixing of integration issues.

### Reduced integration problems
Help to minimize the problems associated with integrating new code.

## Continuous Delivery
Continuous Delivery is an extension of CI, ensuring the software can be reliably released anytime. It involves the automation of the entire software release process.

### Automated release process
Every change that passes the automated tests can be released to production through an automated process.

### Reliable deployments
Ensure that the software is always in a deployable state.

### Rapid release cycles
Facilitate frequent and faster release cycles.

### Close collaboration between teams
A close alignment between development, QA, and operations teams is required.

## Progressive Delivery
Progressive delivery is often described as an evolution of continuous delivery. It focuses on releasing updates of a product in a controlled and gradual manner, thereby reducing the risk of the release, typically coupling automation and metric analysis to drive the automated promotion or rollback of the update.

### Canary releases
Gradually roll out the change to a small subset of users before rolling it out to the entire user base.

### Feature flags
Control who gets to see what feature in the application, allowing for selective and targeted deployment.

### Experiments & A/B testing
Test different versions of a feature with different segments of the user base.

### Phased rollouts
Slowly roll out features to incrementally larger segments of the user base, monitoring and adjusting based on feedback.

## Deployment Strategies
Every software system is different, and deploying complex systems oftentimes requires additional steps and checks. This is why different deployment strategies emerged over time to manage the process of deploying new software versions in a production environment.

These strategies are an integral part of DevOps practices, especially in the context of CI/CD workflows. The choice of a deployment strategy can significantly impact the availability, reliability, and user experience of a software application or software service.

On the following pages, we will present the four most important deployment strategies and discuss their impact on user experience during deployment:

- Recreate/fixed deployment
- Rolling update
- Blue-green deployment
- Canary deployment

## Recreate/Fixed Deployment
A Recreate deployment deletes the old version of the application before bringing up the new version. As a result, this ensures that two versions of the application never run at the same time, but there is downtime during the deployment. This strategy is an option for the Kubernetes Deployment object.

## Rolling Update
A Rolling Update slowly replaces the old version with the new version. As the new version comes up, the old version is scaled down in order to maintain the overall count of the application. This reduces downtime and risk as the new version is gradually deployed. This is the default strategy of the Kubernetes Deployment object.

## Blue-Green Deployment
A blue-green deployment (sometimes referred to as a red/black) has both the new and old versions of the application deployed at the same time. During this time, only the old version of the application will receive production traffic. This allows the developers to run tests against the new version before switching the live traffic to the new version. Once the new version is ready and tested, the traffic is switched (often at the load balancer level) from the old environment to the new one. The advantage here is a quick rollback in case of issues and minimal downtime during deployment.

An important drawback of a blue-green deployment is, that twice the amount of instances is created during the time of the deployment. This is a common show-stopper for this pattern.

To learn more about the blue-green deployment, see the article by Martin Fowler. https://martinfowler.com/bliki/BlueGreenDeployment.html

## Canary Deployment
A small subset of users are directed to the new version of the application while the majority still use the old version. Based on the feedback and performance of the new version, the deployment is gradually rolled out to more users. This reduces risk by affecting a small user base initially, allows for A/B testing and real-world feedback. While this is technically possible in native Kubernetes by manually adjusting Service Selectors between the “old” and “new” versions of a deployment, having an automated solution is more ideal.

Some more detailed information can be found in the Canary Release article by Danilo Sato. https://martinfowler.com/bliki/CanaryRelease.html



## Strategies for Smooth and Reliable Releases
In summary, deployment strategies are fundamental in modern software development and operations for ensuring smooth, safe, and efficient software releases. They cater to the need for balancing rapid deployment with the stability and reliability of production environments.

 

**Table 5.1: Benefits of Introducing Deployment Strategies**

| Benefit | Description |
|---------|-------------|
| **Risk mitigation** | Allows for safer deployments by reducing the risk of introducing bugs or performance issues into production. Strategies like canary deployments enable gradual exposure to new changes. |
| **User experience** | Maintaining a consistent and high-quality user experience is essential. Strategies like blue-green deployments minimize downtime and potential disruptions to the user experience. |
| **Feedback and testing** | Provides a framework for gathering real-world user feedback. Canary deployments in particular are valuable for understanding how changes perform in a live environment. |
| **Rollback capabilities** | In case new versions have critical issues, strategies like blue-green deployments allow for quick rollbacks to the previous stable version. |

---

**Table 5.2: Common Use Cases for Each Strategy**

| Strategy | Supported By | Common Use Cases |
|----------|-------------|-----------------|
| **Fixed deployment** | Kubernetes Native | Most basic deployment method for when downtime is acceptable. Often used for stateful workloads (e.g., databases) that require a "recreation" to avoid data corruption. |
| **Rolling update** | Kubernetes Native | Commonly used for stateless, low-maintenance workloads like proxies and RESTful APIs. |
| **Blue-green deployment** | Argo Rollouts | Use when you can afford running twice the resources and need a quick rollback option. Helpful for experimentation and advantageous for services with stateful connections (e.g., WebSockets). |
| **Canary deployment** | Argo Rollouts | Use when a partial rollout is desirable — experimentation with a subset of users, gradual rollout over hours or days, or rollout dependent on certain conditions. Good alternative when infra cost of a full blue-green is too high. |


## Building Blocks of Argo Rollouts
In this section, we will discuss the building blocks of Argo Rollouts. To give you an overview of what to expect, we’ll briefly describe the relevant components of an Argo Rollouts setup before we discover them in more detail.

## Argo Rollouts Components
### Argo Rollouts Controller
An operator that manages Argo Rollout Resources. It reads all the details of a rollout (and other resources) and ensures the desired cluster state.

### Argo Rollout Resource
A custom Kubernetes resource managed by the Argo Rollouts Controller. It is largely compatible with the native Kubernetes Deployment resource, adding additional fields that manage the stages, thresholds, and techniques of sophisticated deployment strategies, including canary and blue-green deployments.

### Ingress and the Gateway API
The Kubernetes Ingress resource is used to enable traffic management for various traffic providers such as service meshes (e.g., Istio or Linkerd) or Ingress Controllers (e.g., Nginx Ingress Controller).

The Kubernetes Gateway API is also supported with a separate plugin and provides similar functionality.

### Service
Argo Rollouts utilizes the Kubernetes Service resource to redirect ingress traffic to the respective workload version by adding specific metadata to a Service.

### ReplicaSet
Standard Kubernetes ReplicaSet resource used by Argo Rollouts to keep track of different versions of an application deployment.

### AnalysisTemplate and AnalysisRun
Analysis is an optional feature of Argo Rollouts and enables the connection of Rollouts to a monitoring system. This allows automation of promotions and rollbacks. To perform an analysis an AnalysisTemplate defines a metric query and their expected result. If the query matches the expectation, a Rollout will progress or rollback automatically, if it doesn’t. An AnalysisRuns is an instantiation of an AnalysisTemplate (similar to Kubernetes Jobs).

### Metric Providers
Metric providers can be used to automate promotions or rollbacks of a rollout. Argo Rollouts provides native integration for popular metric providers such as Prometheus and other monitoring systems.

Please note, that not all of the mentioned components are mandatory to every Argo Rollouts setup. The usage of Analysis resources or metric providers is entirely optional and relevant for more advanced use cases. Also note that the Argo Rollouts components are independent of other Argo projects (like Argo CD or Argo Workflows) and do not require them to function properly.


## A Refresher: The Kubernetes Replica Set
To grasp the workings of Argo Rollouts in handling workloads, it's essential to understand some basics of Kubernetes. Essentially, Argo Rollouts functions in a manner quite similar to Kubernetes Deployment resources. What is less commonly known is that Deployments provide another layer of abstraction for workload management. The Deployment resource was a relatively later addition to Kubernetes, debuting in version 1.5 as part of the apps/v1beta1 API and achieving stability in version 1.9 with the apps/v1 API. Before the introduction of Deployments, workload management was accomplished using ReplicaSets. And under the hood, they are used until today!

A Kubernetes ReplicaSet is a resource used to ensure that a specified number of pod replicas are running at any given time. Essentially, it's a way to manage the lifecycle of pods. The main function of a ReplicaSet is to maintain a stable set of pod replicas running at any given time. It does so by scheduling pods as needed to reach the desired number.

If a pod fails, the ReplicaSet will replace it; if there are more pods than needed, it will terminate the extra pods. ReplicaSets are used to achieve redundancy and high availability within Kubernetes applications.

For more sophisticated orchestration like rolling updates, rollbacks or scaling a ReplicaSet is not enough. Kubernetes introduced a higher-level (and usually better known) concept called Deployment resource that manages both the deployment and updating of applications.

A deployment is managed by the Kubernetes deployment controller and is responsible for updating ReplicaSets by providing declarative updates for them.

Lets create a Deployment of nginx proxies to demonstrate the ownership between Deployment and ReplicaSet.

Command:

$ kubectl create deploy nginx-deployment --image=nginx --replicas=3

Output:

deployment.apps/nginx-deployment created

Now make sure it properly scaled up.

Command:

$ kubectl get deployment

Output:

NAME               READY   UP-TO-DATE   AVAILABLE   AGE
nginx-deployment   3/3     3            3           47s

Command:

$ kubectl get replicaset

Output:

NAME                          DESIRED   CURRENT   READY   AGE
nginx-deployment-66fb7f764c   3         3         3       47s

The ReplicaSet nginx-deployment-66fb7f764c is managed by nginx-deployment. You can tell this by inspecting the ReplicaSet with the following command:

kubectl get replicaset nginx-deployment-66fb7f764c -ojsonpath='{.metadata.ownerReferences}' | jq
[
  {
    "apiVersion": "apps/v1",
    "blockOwnerDeletion": true,
    "controller": true,
    "kind": "Deployment",
    "name": "nginx-deployment",
    "uid": "1dd44efd-aab5-4475-aff2-32670201e2ef"
  }
]

As we see, the ownerReferences of the ReplicaSet state, that this resource is “owned” by a Deployment resource with the uid “1dd44efd-aab5-4475-aff2-32670201e2ef”. And indeed, this uid matches with the other Deployment we just created.

Command:

$ kubectl get deployment nginx-deployment -ojsonpath='{.metadata.uid}'

Output:

1dd44efd-aab5-4475-aff2-32670201e2ef

Deployments are a great invention of vanilla Kubernetes and are a successful abstraction. Rarely do people manage their pods manually through ReplicaSets. Deployments are the standard.

But despite all the praise, Deployment resources are still limited in their capabilities. They still do not support all deployment strategies we described in the previous section, “A Primer on Progressive Delivery”.

Let's talk about Argo Rollouts!


## Argo Rollouts
Here, we will explore the Argo Rollouts resource, which is the central element in Argo Rollouts, enabling advanced deployment strategies. A Rollout, in essence, is a Kubernetes resource that closely mirrors the functionality of a Kubernetes Deployment object. However, it steps in as a more advanced substitute for Deployment objects, particularly in scenarios demanding intricate deployment of progressive delivery techniques.

## Key Features of Argo Rollouts
Argo Rollouts outshine regular Kubernetes Deployments with several enhanced features.

### Blue-green deployments
This approach minimizes downtime and risk by switching traffic between two versions of the application.

### Canary deployments
Gradually roll out changes to a subset of users to ensure stability before full deployment.

### Advanced traffic routing
Integrates seamlessly with ingress controllers and service meshes, facilitating sophisticated traffic management.

### Integration with metric providers
Offers analytical insights for blue-green and canary deployments, enabling informed decisions.

### Automated decision making
Automatically promote or roll back deployments based on the success or failure of defined metrics.

The Rollout resource is a custom Kubernetes resource introduced and managed by the Argo Rollouts Controller. This Kubernetes controller monitors resources of type Rollout and ensures that the described state will be reflected in the cluster.

The Rollout resource maintains high compatibility with the conventional Kubernetes Deployment resource but is augmented with additional fields. These fields are instrumental in governing the phases, thresholds, and methodologies of advanced deployment approaches, such as canary and blue-green strategies.

It’s crucial to understand that the Argo Rollouts controller is attuned exclusively to changes in Rollout resources. It remains inactive for standard deployment resources. Consequently, to use the Argo Rollouts for existing Deployments, a migration from traditional Deployments to Rollouts is required.

Overall, Deployment and Rollout resources look pretty similar. Refer to the following table to understand the minimal differences between both.

**Table 5.3: Deployment and Argo Rollout Resource in Comparison**

| Field | Deployment Resource | Argo Rollout Resource | Comment |
|-------|--------------------|-----------------------|---------|
| **Basic metadata** | `apiVersion: apps/v1`<br>`kind: Deployment`<br>`metadata:`<br>`  name: nginx-deployment`<br>`spec:` | `apiVersion: argoproj.io/v1alpha1`<br>`kind: Rollout`<br>`metadata:`<br>`  name: nginx-rollout`<br>`spec:` | Basic resource metadata |
| **Replicas** | `replicas: 3` | `replicas: 3` | Number of desired pods. Defaults to 1 |
| **Selector** | `selector:`<br>`  matchLabels:`<br>`    app: nginx` | `selector:`<br>`  matchLabels:`<br>`    app: nginx` | Label selector for pods |
| **Template** | `template:`<br>`  metadata:`<br>`    labels:`<br>`      app: nginx`<br>`  spec:`<br>`    containers:`<br>`    - name: nginx`<br>`      image: nginx` | `template:`<br>`  metadata:`<br>`    labels:`<br>`      app: nginx`<br>`  spec:`<br>`    containers:`<br>`    - name: nginx`<br>`      image: nginx` | Describes the pod template used to instantiate pods. The template does not differ |
| **Strategy** | `strategy:`<br>`  type: RollingUpdate` | `strategy:`<br>`  blueGreen: {}` | Deployment strategy can be `RollingUpdate` (default) or `Recreate`. Rollout strategy can be `blueGreen` or `canary` |

 

Of course, there are way more configuration options to control the behavior of a Rollout. Please refer to the official Argo Rollouts specification for more options.

The following describes all the available fields of a rollout:
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: example-rollout-canary
spec:
  # Number of desired pods.
  # Defaults to 1.
  replicas: 5
  analysis:
    # limits the number of successful analysis runs and experiments to be stored in a history
    # Defaults to 5.
    successfulRunHistoryLimit: 10
    # limits the number of unsuccessful analysis runs and experiments to be stored in a history.
    # Stages for unsuccessful: "Error", "Failed", "Inconclusive"
    # Defaults to 5.
    unsuccessfulRunHistoryLimit: 10

  # Label selector for pods. Existing ReplicaSets whose pods are selected by
  # this will be the ones affected by this rollout. It must match the pod
  # template's labels.
  selector:
    matchLabels:
      app: guestbook

  # WorkloadRef holds a reference to a workload that provides Pod template
  # (e.g. Deployment). If used, then do not use Rollout template property.
  workloadRef:
    apiVersion: apps/v1
    kind: Deployment
    name: rollout-ref-deployment
    # Specifies if the workload (Deployment) is scaled down after migrating to Rollout.
    # The possible options are:
    # "never": the Deployment is not scaled down
    # "onsuccess": the Deployment is scaled down after the Rollout becomes healthy
    # "progressively": as the Rollout is scaled up the Deployment is scaled down
    # If the Rollout fails the Deployment will be scaled back up.
    scaleDown: never|onsuccess|progressively

  # Template describes the pods that will be created. Same as deployment.
  # If used, then do not use Rollout workloadRef property.
  template:
    spec:
      containers:
        - name: guestbook
          image: argoproj/rollouts-demo:blue

  # Minimum number of seconds for which a newly created pod should be ready
  # without any of its container crashing, for it to be considered available.
  # Defaults to 0 (pod will be considered available as soon as it is ready)
  minReadySeconds: 30

  # The number of old ReplicaSets to retain.
  # Defaults to 10
  revisionHistoryLimit: 3

  # Pause allows a user to manually pause a rollout at any time. A rollout
  # will not advance through its steps while it is manually paused, but HPA
  # auto-scaling will still occur. Typically not explicitly set in the manifest,
  # but controlled via tools (e.g. kubectl argo rollouts pause). If true at
  # initial creation of Rollout, replicas are not scaled up automatically
  # from zero unless manually promoted.
  paused: true

  # The maximum time in seconds in which a rollout must make progress during
  # an update, before it is considered to be failed. Argo Rollouts will
  # continue to process failed rollouts and a condition with a
  # ProgressDeadlineExceeded reason will be surfaced in the rollout status.
  # Note that progress will not be estimated during the time a rollout is
  # paused.
  # Defaults to 600s
  progressDeadlineSeconds: 600

  # Whether to abort the update when ProgressDeadlineSeconds is exceeded.
  # Optional and default is false.
  progressDeadlineAbort: false

  # UTC timestamp in which a Rollout should sequentially restart all of
  # its pods. Used by the `kubectl argo rollouts restart ROLLOUT` command.
  # The controller will ensure all pods have a creationTimestamp greater
  # than or equal to this value.
  restartAt: '2020-03-30T21:19:35Z'

  # The rollback window provides a way to fast track deployments to
  # previously deployed versions.
  # Optional, and by default is not set.
  rollbackWindow:
    revisions: 3

  strategy:
    # Blue-green update strategy
    blueGreen:
      # Reference to service that the rollout modifies as the active service.
      # Required.
      activeService: active-service

      # Pre-promotion analysis run which performs analysis before the service
      # cutover. +optional
      prePromotionAnalysis:
        templates:
          - templateName: success-rate
        args:
          - name: service-name
            value: guestbook-svc.default.svc.cluster.local

      # Post-promotion analysis run which performs analysis after the service
      # cutover. +optional
      postPromotionAnalysis:
        templates:
          - templateName: success-rate
        args:
          - name: service-name
            value: guestbook-svc.default.svc.cluster.local

      # Name of the service that the rollout modifies as the preview service.
      # +optional
      previewService: preview-service

      # The number of replicas to run under the preview service before the
      # switchover. Once the rollout is resumed the new ReplicaSet will be fully
      # scaled up before the switch occurs +optional
      previewReplicaCount: 1

      # Indicates if the rollout should automatically promote the new ReplicaSet
      # to the active service or enter a paused state. If not specified, the
      # default value is true. +optional
      autoPromotionEnabled: false

      # Automatically promotes the current ReplicaSet to active after the
      # specified pause delay in seconds after the ReplicaSet becomes ready.
      # If omitted, the Rollout enters and remains in a paused state until
      # manually resumed by resetting spec.Paused to false. +optional
      autoPromotionSeconds: 30

      # Adds a delay before scaling down the previous ReplicaSet. If omitted,
      # the Rollout waits 30 seconds before scaling down the previous ReplicaSet.
      # A minimum of 30 seconds is recommended to ensure IP table propagation
      # across the nodes in a cluster.
      scaleDownDelaySeconds: 30

      # Limits the number of old RS that can run at once before getting scaled
      # down. Defaults to nil
      scaleDownDelayRevisionLimit: 2

      # Add a delay in second before scaling down the preview replicaset
      # if update is aborted. 0 means not to scale down. Default is 30 second
      abortScaleDownDelaySeconds: 30

      # Anti Affinity configuration between desired and previous ReplicaSet.
      # Only one must be specified
      antiAffinity:
        requiredDuringSchedulingIgnoredDuringExecution: {}
        preferredDuringSchedulingIgnoredDuringExecution:
          weight: 1 # Between 1 - 100

      # activeMetadata will be merged and updated in-place into the ReplicaSet's spec.template.metadata
      # of the active pods. +optional
      activeMetadata:
        labels:
          role: active

      # Metadata which will be attached to the preview pods only during their preview phase.
      # +optional
      previewMetadata:
        labels:
          role: preview

    # Canary update strategy
    canary:
      # Reference to a service which the controller will update to select
      # canary pods. Required for traffic routing.
      canaryService: canary-service

      # Reference to a service which the controller will update to select
      # stable pods. Required for traffic routing.
      stableService: stable-service

      # Metadata which will be attached to the canary pods. This metadata will
      # only exist during an update, since there are no canary pods in a fully
      # promoted rollout.
      canaryMetadata:
        annotations:
          role: canary
        labels:
          role: canary

      # metadata which will be attached to the stable pods
      stableMetadata:
        annotations:
          role: stable
        labels:
          role: stable

      # The maximum number of pods that can be unavailable during the update.
      # Value can be an absolute number (ex: 5) or a percentage of total pods
      # at the start of update (ex: 10%). Absolute number is calculated from
      # percentage by rounding down. This can not be 0 if  MaxSurge is 0. By
      # default, a fixed value of 1 is used. Example: when this is set to 30%,
      # the old RC can be scaled down by 30% immediately when the rolling
      # update starts. Once new pods are ready, old RC can be scaled down
      # further, followed by scaling up the new RC, ensuring that at least 70%
      # of original number of pods are available at all times during the
      # update. +optional
      maxUnavailable: 1

      # The maximum number of pods that can be scheduled above the original
      # number of pods. Value can be an absolute number (ex: 5) or a
      # percentage of total pods at the start of the update (ex: 10%). This
      # can not be 0 if MaxUnavailable is 0. Absolute number is calculated
      # from percentage by rounding up. By default, a value of 1 is used.
      # Example: when this is set to 30%, the new RC can be scaled up by 30%
      # immediately when the rolling update starts. Once old pods have been
      # killed, new RC can be scaled up further, ensuring that total number
      # of pods running at any time during the update is at most 130% of
      # original pods. +optional
      maxSurge: '20%'

      # Adds a delay before scaling down the previous ReplicaSet when the
      # canary strategy is used with traffic routing (default 30 seconds).
      # A delay in scaling down the previous ReplicaSet is needed after
      # switching the stable service selector to point to the new ReplicaSet,
      # in order to give time for traffic providers to re-target the new pods.
      # This value is ignored with basic, replica-weighted canary without
      # traffic routing.
      scaleDownDelaySeconds: 30

      # The minimum number of pods that will be requested for each ReplicaSet
      # when using traffic routed canary. This is to ensure high availability
      # of each ReplicaSet. Defaults to 1. +optional
      minPodsPerReplicaSet: 2

      # Limits the number of old RS that can run at one time before getting
      # scaled down. Defaults to nil
      scaleDownDelayRevisionLimit: 2

      # Background analysis to run during a rollout update. Skipped upon
      # initial deploy of a rollout. +optional
      analysis:
        templates:
          - templateName: success-rate
        args:
          - name: service-name
            value: guestbook-svc.default.svc.cluster.local

          # valueFrom.podTemplateHashValue is a convenience to supply the
          # rollouts-pod-template-hash value of either the Stable ReplicaSet
          # or the Latest ReplicaSet
          - name: stable-hash
            valueFrom:
              podTemplateHashValue: Stable
          - name: latest-hash
            valueFrom:
              podTemplateHashValue: Latest

          # valueFrom.fieldRef allows metadata about the rollout to be
          # supplied as arguments to analysis.
          - name: region
            valueFrom:
              fieldRef:
                fieldPath: metadata.labels['region']

      # Steps define sequence of steps to take during an update of the
      # canary. Skipped upon initial deploy of a rollout. +optional
      steps:
        # Sets the ratio of canary ReplicaSet to 20%
        - setWeight: 20

        # Pauses the rollout for an hour. Supported units: s, m, h
        - pause:
            duration: 1h

        # Pauses indefinitely until manually resumed
        - pause: {}

        # set canary scale to an explicit count without changing traffic weight
        # (supported only with trafficRouting)
        - setCanaryScale:
            replicas: 3

        # set canary scale to spec.Replica * (setweight / maxTrafficWeight) without changing traffic weight
        # if maxTrafficWeight unspecified, it defaults to 100
        # (supported only with trafficRouting)
        - setCanaryScale:
            weight: 25

        # set canary scale to match the canary traffic weight (default behavior)
        - setCanaryScale:
            matchTrafficWeight: true

        # The percentage or number of replica pods within the applications ReplicaSet
        # that are available and ready when a rollout is ready to be promoted. Useful if your application
        # configured an HPA to help handle different loads of traffic, but you still want quick promotions.
        # Defaults to 100% if replicaProgressThreshold is not specified.
        # The 'type' field should be either "Percent" | "Pod"
        # Current percentage that is checked against the input percent value is calculated by the following:
        # CURRENT PERCENTAGE = available replicas / desired replicas for the current step
        # +optional
        - replicaProgressThreshold:
            type: Percent
            value: 90


        # executes the configured plugin by name with the provided configuration
        - plugin:
            name: example
            config:
              key: value

        # Sets header based route with specified header values
        # Setting header based route will send all traffic to the canary for the requests
        # with a specified header, in this case request header "version":"2"
        # (supported only with trafficRouting, for Istio only at the moment)
        - setHeaderRoute:
            # Name of the route that will be created by argo rollouts this must also be configured
            # in spec.strategy.canary.trafficRouting.managedRoutes
            name: 'header-route-1'
            # The matching rules for the header route, if this is missing it acts as a removal of the route.
            match:
              # headerName The name of the header to apply the match rules to.
              - headerName: 'version'
                # headerValue must contain exactly one field of exact, regex, or prefix. Not all traffic routers support
                # all types
                headerValue:
                  # Exact will only match if the header value is exactly the same
                  exact: '2'
                  # Will match the rule if the regular expression matches
                  regex: '2.0.(.*)'
                  # prefix will be a prefix match of the header value
                  prefix: '2.0'

          # Sets up a mirror/shadow based route with the specified match rules
          # The traffic will be mirrored at the configured percentage to the canary service
          # during the rollout
          # (supported only with trafficRouting, for Istio only at the moment)
        - setMirrorRoute:
            # Name of the route that will be created by argo rollouts this must also be configured
            # in spec.strategy.canary.trafficRouting.managedRoutes
            name: 'header-route-1'
            # The percentage of the matched traffic to mirror to the canary
            percentage: 100
            # The matching rules for the header route, if this is missing it acts as a removal of the route.
            # All conditions inside a single match block have AND semantics, while the list of match blocks have OR semantics.
            # Each type within a match (method, path, headers) must have one and only one match type (exact, regex, prefix)
            # Not all match types (exact, regex, prefix) will be supported by all traffic routers.
            match:
              - method: # What HTTP method to match
                  exact: 'GET'
                  regex: 'P.*'
                  prefix: 'POST'
                path: # What HTTP url paths to match.
                  exact: '/test'
                  regex: '/test/.*'
                  prefix: '/'
                headers:
                  agent-1b: # What HTTP header name to use in the match.
                    exact: 'firefox'
                    regex: 'firefox2(.*)'
                    prefix: 'firefox'

        # an inline analysis step
        - analysis:
            templates:
              - templateName: success-rate

        # an inline experiment step
        - experiment:
            duration: 1h
            templates:
              - name: baseline
                specRef: stable
                # optional, creates a service for the experiment if set
                service:
                  # optional, service: {} is also acceptable if name is not included
                  name: test-service
              - name: canary
                specRef: canary
                # optional, set the weight of traffic routed to this version
                weight: 10
            analyses:
              - name: mann-whitney
                templateName: mann-whitney
                # Metadata which will be attached to the AnalysisRun.
                analysisRunMetadata:
                  labels:
                    app.service.io/analysisType: smoke-test
                  annotations:
                    link.argocd.argoproj.io/external-link: http://my-loggin-platform.com/pre-generated-link

      # Anti-affinity configuration between desired and previous ReplicaSet.
      # Only one must be specified.
      antiAffinity:
        requiredDuringSchedulingIgnoredDuringExecution: {}
        preferredDuringSchedulingIgnoredDuringExecution:
          weight: 1 # Between 1 - 100

      # Traffic routing specifies the ingress controller or service mesh
      # configuration to achieve advanced traffic splitting. If omitted,
      # will achieve traffic split via a weighted replica counts between
      # the canary and stable ReplicaSet.
      trafficRouting:
        # Supports nginx and plugins only: This lets you control the denominator or total weight of traffic.
        # The total weight of traffic. If unspecified, it defaults to 100
        maxTrafficWeight: 1000
        # This is a list of routes that Argo Rollouts has the rights to manage it is currently only required for
        # setMirrorRoute and setHeaderRoute. The order of managedRoutes array also sets the precedence of the route
        # in the traffic router. Argo Rollouts will place these routes in the order specified above any routes already
        # defined in the used traffic router if something exists. The names here must match the names from the
        # setHeaderRoute and setMirrorRoute steps.
        managedRoutes:
          - name: set-header
          - name: mirror-route
        # Istio traffic routing configuration
        istio:
          # Either virtualService or virtualServices can be configured.
          virtualService:
            name: rollout-vsvc # required
            routes:
              - primary # optional if there is a single route in VirtualService, required otherwise
          virtualServices:
            # One or more virtualServices can be configured
            - name: rollouts-vsvc1 # required
              routes:
                - primary # optional if there is a single route in VirtualService, required otherwise
            - name: rollouts-vsvc2 # required
              routes:
                - secondary # optional if there is a single route in VirtualService, required otherwise

        # NGINX Ingress Controller routing configuration
        nginx:
          # Either stableIngress or stableIngresses must be configured, but not both.
          stableIngress: primary-ingress
          stableIngresses:
            - primary-ingress
            - secondary-ingress
            - tertiary-ingress
          annotationPrefix: customingress.nginx.ingress.kubernetes.io # optional
          additionalIngressAnnotations: # optional
            canary-by-header: X-Canary
            canary-by-header-value: iwantsit
          canaryIngressAnnotations: # optional
            my-custom-annotation.mygroup.com/key: value

        # ALB Ingress Controller routing configuration
        alb:
          ingress: ingress # required
          servicePort: 443 # required
          annotationPrefix: custom.alb.ingress.kubernetes.io # optional

        # Service Mesh Interface routing configuration
        smi:
          rootService: root-svc # optional
          trafficSplitName: rollout-example-traffic-split # optional

      # Add a delay in second before scaling down the canary pods when update
      # is aborted for canary strategy with traffic routing (not applicable for basic canary).
      # 0 means canary pods are not scaled down. Default is 30 seconds.
      abortScaleDownDelaySeconds: 30

      # Automatically reduce the number of stable pods as the number of canary pods increases
      # Only available when traffic routing is used. Default value is false meaning that as more canary pods
      # are created the number of stable pods stays the same. 
      dynamicStableScale: false

status:
  pauseConditions:
    - reason: StepPause
      startTime: 2019-10-00T1234
    - reason: BlueGreenPause
      startTime: 2019-10-00T1234
    - reason: AnalysisRunInconclusive
      startTime: 2019-10-00T1234
```

## Migrating Existing Deployments to Rollouts
The similarity of Deployments and Rollouts spec makes it easier to convert from one to the other resource type. Argo Rollouts supports a great way to migrate existing Deployment resources to Rollouts.

By providing a spec.workloadRef instead of spec.template a Rollout can refer to a Deployments template:

apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: nginx-rollout
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  workloadRef:
    apiVersion: apps/v1
    kind: Deployment
    name: nginx-deployment
[...]

The Rollout will fetch the template information from the Deployment (in our example named nginx-deployment) and start the in the Rollout specified number of pods.

Please note, that lifecycles of Deployment and Rollouts are distinct and managed by their respective controllers. This means that the Kubernetes Deployment controller will not start to manage Pods created by the Rollout. Also, the Rollout will not start to manage pods that are controlled by the Deployment.

This enables a zero-downtime introduction of Argo Rollouts to your existing cluster. It furthermore makes experimentation with multiple deployment scenarios possible.

## Discussion: Create Rollouts or Reference Deployments from Rollouts?
As Rollout resources can exist and operate without vanilla Deployments, the following question might arise: Should I always reference Deployments or is it better to start over with an independent Rollout resource, without the dependency of a reference?

And the simple answer to it is… it depends.

Generally, workloadRef has been invented to enable a simple and seamless way of migrating from Deployments to Rollouts. We even consider it useful as Administrators who are unfamiliar with Argo Rollouts might be confused if they see an array of Pods running but neither a running Deployment nor StatefulSet. To lower the barrier, referencing existing Deployments from a Rollout can be a good option.

If you use Deployment referencing, the Argo controller will copy the generation number of the referenced Deployment and stores it in a status field called workloadObservedGeneration. Therefore the rollouts own rollout.argoproj.io/workload-generation annotation should always match the generation of the deployment. This helps to identify deviation due to manipulation of either of the resources.

However, referencing comes at the cost of another resource dependency. Yet another resource to check in case of failure!

So, if you are sure you want to work with Argo Rollouts, use the native Rollout Resource.

Hint: It is also possible to migrate a Rollout resource to a native Deployment. Please refer to the official documentation for further information. https://argoproj.github.io/argo-rollouts/migrating/#convert-rollout-to-deployment

Additional learning resources:

To explore the detailed specification of a Rollout, visit Argo Rollouts Specification. https://argoproj.github.io/argo-rollouts/features/specification/
For guidance on transitioning from a Deployment to a Rollout, consult Migrating a Deployment to Rollout.https://argoproj.github.io/argo-rollouts/migrating/

## Ingress and Service Resources
### Kubernetes Ingress
A Kubernetes Ingress is a Kubernetes native resource that manages external access to services in a cluster (typically via HTTP). An Ingress allows defining rules for inbound connections to reach cluster-internal Kubernetes Services. As such, they are an important abstraction to programmatically control the flow of incoming network traffic. They can even be used for SSL/TLS termination.

This approach is expanded by the Kubernetes Gateway API. The Gateway API splits the Ingress approach into the Kubernetes Gateway and Kubernetes HTTPRoute - the latter of which is managed by Argo Rollouts as it did Ingress. The advantage is that the Gateway API provides additional modes of access beyond HTTP/HTTPS and does not require controller-specific code like Ingress did.

### Kubernetes Service
A Kubernetes Service is a resource that abstracts how to expose an application running on a set of Pods. Services can load-balance traffic and provide service discovery within the cluster. The primary role of a Service is to provide a consistent IP address and port number for accessing the running application, irrespective of the changes in the pods.

In the context of Argo Rollouts, these resources play a pivotal role when it comes to, for example, canary deployments. The general behavior of Service and Ingress resources is no different when used with Argo. Argo Rollouts uses Kubernetes Services to manage traffic flow to different versions of an application during a rollout process and they do so by augmenting the service with additional metadata.

### Pod Template Hash
Argo Rollouts utilizes the Pod Template Hash, which uniquely identifies Pods of a common ReplicaSet. So to switch incoming traffic from the “old” ReplicaSet to our new ReplicaSet, the Argo Rollouts controller mutates the Service spec.selector to match the new Pod Template Hash.

Kubernetes Services have selectors that find matching pods according to their label set; the pod-template-hash label is added to every ReplicaSet and used to make routing decisions

Kubernetes Services have selectors that find matching pods according to their label set; the pod-template-hash label is added to every ReplicaSet and used to make routing decisions

### Stable/Canary ReplicaSets
By introducing a “stable service” and “canary services” in the Rollouts Spec, Argo can not only switch the traffic to Stable/Canary ReplicaSets, but also decide about the distribution of which ReplicaSet should receive how much traffic.


### Rollout Analysis & Experiments
The ability to split traffic between stable and canary workloads is good. But how do we decide if the canary workload is performing well and is therefore considered "stable"? That's right, metrics! An operator would closely observe the monitoring system (e.g., Prometheus, VMWare Wavefront or others) for certain metrics that indicate the application is working well. If you're thinking that this "observing metrics and making a decision" could be automated, you're right!

Argo Rollouts allows the user to run “Analysis” during the progressive delivery process. It primarily focuses on evaluating and ensuring the success of deployment based on defined criteria. These criteria can include custom metrics of your specific metric monitoring provider (see the official documentation for a conclusive list of supported metric providers https://argo-rollouts.readthedocs.io/en/stable/features/analysis/).

The analysis process in Argo Rollouts involves following custom resources that work hand in hand with the already discussed resources.

 

| Template | Description/Use Case |
|----------|---------------------|
| **AnalysisTemplate** | Defines the metrics to be queried and the conditions for success or failure. Specifies what metrics should be monitored and the thresholds for determining success or failure of a deployment. Can be parameterized with input values to make it more dynamic and adaptable to different situations. |
| **AnalysisRun** | An instantiation of an AnalysisTemplate. A Kubernetes resource that behaves similarly to a job in that it runs to completion. The outcome can be successful, failed, or inconclusive — directly impacting the progression of the Rollout's update. If successful, the update continues; if failed, the update is aborted; if inconclusive, the update is paused. |
 

Analysis resources allow Argo Rollouts to make informed decisions during the deployment process, like promoting a new version, rolling back to a previous version, or pausing the rollout for further investigation based on real-time data and predefined success criteria.

AnalysisRuns support various providers like Prometheus or multiple other monitoring solutions to obtain measurements for analysis. Those measurements can then be used to automate promotion decisions.

Besides just looking at metrics, there are other ways to decide if your rollout is doing well. The most basic (but commonly used) one might be the Kubernetes “Job” provider: if a job is successful, the metric is considered “successful". If the job returns with anything else than return code zero, the metric is considered “failed”.

The Web provider helps with seamless integration to custom services to help make promotion decisions.

Remember, it's not mandatory to use analysis and metrics when you're rolling out updates in Argo Rollouts.

If you want, you can control the rollout yourself. This means you can stop or advance the rollout whenever you choose. You can do this through the API or the command line. Also, you don't have to rely on automatic metrics for using Argo Rollouts. It's totally fine to combine automatic steps, like those based on analysis, with your own manual steps.

| CRD | Description |
|-----|-------------|
| **Rollout** | Acts as a drop-in replacement for a Deployment resource. Provides additional blueGreen and canary update strategies. These strategies can create AnalysisRuns and Experiments during the update, which will progress or abort it. |
| **AnalysisTemplate** | A template spec that defines how to perform a canary analysis — the metrics to perform, their frequency, and the values considered successful or failed. Can be parameterized with input values. |
| **ClusterAnalysisTemplate** | Like an `AnalysisTemplate` but not limited to its namespace. Can be used by any `Rollout` throughout the entire cluster. |
| **AnalysisRun** | An instantiation of an `AnalysisTemplate`. Runs like a Job — eventually completes as Successful, Failed, or Inconclusive. The result directly affects whether the Rollout's update continues, aborts, or pauses respectively. |
| **Experiment** | A limited run of one or more ReplicaSets for analysis purposes. Typically runs for a pre-determined duration but can run indefinitely until stopped. May reference an `AnalysisTemplate` to run during or after the experiment. The canonical use case is running baseline and canary deployments in parallel to compare metrics for an equal comparison. |



## Experiments
Experiments are an extended feature of Argo Rollouts designed to test and evaluate changes in two or more versions of an application in a controlled, temporary environment. The Experiment custom resource can launch AnalysisRuns alongside ReplicaSets. This is useful to confirm that new ReplicaSets are running as expected.

You can use experiments in Argo Rollouts to test different versions of your app at the same time. This is like doing A/B/C testing. You can set up each experiment with its own version of the app to see which one works best. Each experiment uses a template to define its specific version of the app.

The great thing about these experiments is that you can run several of them simultaneously, and each one is separate from the others. This means they don't interfere with each other.

To learn more about Analysis or Experiments, please consult the official documentation.
https://argoproj.github.io/argo-rollouts/features/experiment/


### Knowledge Check 5.1
Select all answers that apply. What type of deployment strategies are not possible with vanilla Kubernetes?

a. Recreate/fixed deployment
b. Rolling update
c. Blue-green deployment
d. Canary deployment

### Knowledge Check 5.2
True or False? By migrating an existing Deployment to an Argo Rollout resource the Argo Rollout controller takes ownership of the Deployments ReplicaSet.

a.
True
b.
False

### Knowledge Check 5.3
Which of the following resources are no Argo Rollout resources?

a.
ExperimentTemplate
b.
AnalysisRuns
c.
Rollouts
d.
Experiments

### Knowledge Check 5.4
The cluster administrator accidentally deleted the deployment resource of the Argo Rollout controller. What happens to my existing rollouts?

a.
Nothing; they keep running as normal and only updates will not be propagated to the ReplicaSet.
Correct 
b.
All rollout resources and respective ReplicaSets in the cluster will terminate and pods will stop gracefully
c.
The Argo Rollout dashboard will stop to work

### Knowledge Check 5.5
True or False? While Argo Rollouts enables advanced traffic routing, it is only compatible with Ingress Controllers.

a.
True
b.
False