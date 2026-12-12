# Kubernetes Architecture and End-to-End Flow

A practical learning guide covering the main Kubernetes components, how
they communicate, and what happens when an application is deployed.

## 1. Kubernetes in simple terms

**Kubernetes (K8s)** is a container-orchestration platform. It helps
deploy, scale, recover, and manage containerized applications across a
group of machines.

-   **Cluster:** The complete Kubernetes environment.
-   **Node:** A machine (virtual or physical) that participates in the
    cluster.
-   **Pod:** The smallest deployable Kubernetes unit. A pod contains one
    or more closely related containers.
-   **Deployment:** Declares the desired number and version of
    application pod replicas.
-   **Service:** Provides a stable network endpoint for a set of pods.
-   **kubectl:** The command-line tool used to communicate with the
    Kubernetes API.

> Important: A Kubernetes cluster can have one or more control-plane
> nodes and one or more worker nodes. Production environments commonly
> use multiple control-plane instances for high availability. Managed
> services such as Amazon EKS manage much of the control plane for you.

## 2. Kubernetes architecture picture

The diagram below shows the major components and the typical path from a
user command to a running application.

``` mermaid
flowchart TB
    U["Administrator / Developer"] -->|kubectl apply -f app.yaml| KCFG["Kubeconfig + kubectl"]
    KCFG -->|HTTPS API request| API["kube-apiserver"]
    subgraph CP["CONTROL PLANE"]
      API --> AUTH["Authentication / Authorization / Admission"]
      API <--> ETCD[("etcd\nCluster state")]
      API <--> SCHED["kube-scheduler"]
      API <--> CM["kube-controller-manager"]
      API <--> CCM["cloud-controller-manager\n(if used)"]
    end
    subgraph W1["WORKER NODE 1"]
      K1["kubelet"] --> CR1["Container runtime\n(containerd / CRI-O)"]
      CR1 --> P1["Pod: web-1"]
      KPROXY1["kube-proxy or replacement\n(network rules)"]
    end
    subgraph W2["WORKER NODE 2"]
      K2["kubelet"] --> CR2["Container runtime"]
      CR2 --> P2["Pod: web-2"]
      KPROXY2["kube-proxy or replacement"]
    end
    API -->|desired state / assignments| K1
    API -->|desired state / assignments| K2
    SCHED -->|binds pending pod to a node via API| API
    CM -->|reconciles desired state| API
    SVC["Service: stable virtual IP / DNS"] --> P1
    SVC --> P2
    CLIENT["User / External client"] --> ING["Ingress / Gateway + controller"]
    ING --> SVC
    P1 <-->|Pod network via CNI| P2
```

### Read the picture from left to right

1.  An administrator runs `kubectl apply`.
2.  `kubectl` sends the requested configuration to the API server.
3.  The API server validates the request and persists cluster state in
    etcd.
4.  Controllers notice that the actual state does not match the desired
    state and create or update resources.
5.  The scheduler chooses a suitable worker node for each unscheduled
    pod.
6.  The kubelet on that worker asks the container runtime to pull the
    image and start the containers.
7.  The networking components give pods network connectivity. A Service
    provides a stable way to reach matching pods.
8.  An Ingress or Gateway controller can route external HTTP/HTTPS
    traffic to a Service.

## 3. Control plane components

The **control plane** makes cluster-wide decisions and maintains the
desired state.

  --------------------------------------------------------------------------
  Component                  What it does            Easy way to remember
  -------------------------- ----------------------- -----------------------
  kube-apiserver             Front door for          API entry point
                             Kubernetes API          
                             requests; validates and 
                             serves API operations   

  etcd                       Distributed key-value   Cluster database
                             store holding           
                             Kubernetes cluster      
                             state and configuration 

  kube-scheduler             Selects a suitable node Chooses the node
                             for pods that do not    
                             yet have one            

  kube-controller-manager    Runs controllers that   Keeps things as
                             continuously reconcile  requested
                             actual state with       
                             desired state           

  cloud-controller-manager   Connects Kubernetes to  Cloud integration
                             cloud-provider          
                             capabilities, when      
                             applicable              
  --------------------------------------------------------------------------

**API server:** All normal Kubernetes API operations go through the API
server. Components generally watch or update resources through this API
rather than directly changing etcd.

**etcd:** Stores cluster data such as objects and configuration. Protect
it with backups, access control, and secure networking.

**Scheduler:** Considers resource requests, node availability,
constraints, taints/tolerations, affinity rules, and other scheduling
policies. It assigns a pod to a node; it does not itself start the
container.

**Controller manager:** Controllers repeatedly compare the desired state
with the observed state. For example, a Deployment controller helps
ensure the requested number of replicas exists.

## 4. Worker node components

A **worker node** runs application pods.

  -----------------------------------------------------------------------
  Component                           What it does
  ----------------------------------- -----------------------------------
  kubelet                             Node agent. Watches pod
                                      specifications assigned to its node
                                      and ensures the requested
                                      containers are running and healthy.

  Container runtime                   Downloads images and creates/runs
                                      containers. Common runtimes include
                                      containerd and CRI-O.

  kube-proxy                          Implements Service network
                                      forwarding rules on many clusters.
                                      Some clusters use an alternative
                                      data plane instead.

  CNI plugin                          Provides pod networking, such as
                                      pod IP allocation and connectivity
                                      between pods/nodes.
  -----------------------------------------------------------------------

### Pod and container relationship

-   A pod is the smallest unit Kubernetes schedules.
-   A pod normally contains one application container, but it can
    contain multiple tightly coupled containers.
-   Containers in the same pod share the pod network namespace and can
    communicate over `localhost`.
-   Containers in a pod can share storage through configured volumes.
-   Pods are replaceable; do not rely on a pod IP remaining the same
    after a pod is recreated.

## 5. Networking: how traffic reaches the application

``` mermaid
flowchart LR
    USER["Browser / API client"] --> LB["Cloud Load Balancer"]
    LB --> IC["Ingress / Gateway controller"]
    IC --> SVC["Kubernetes Service"]
    SVC --> P1["Pod A"]
    SVC --> P2["Pod B"]
    P1 <-->|Pod network / CNI| P2
```

-   **Pod IP:** Address assigned to an individual pod. It can change
    when the pod is replaced.
-   **Service:** Stable virtual IP and DNS name that selects pods using
    labels.
-   **ClusterIP:** Internal-only Service, commonly used for
    service-to-service communication.
-   **NodePort:** Exposes a Service on a port on each node.
-   **LoadBalancer:** Requests an external load balancer where the
    environment supports it.
-   **Ingress / Gateway:** HTTP(S) routing configuration. An Ingress
    resource needs an Ingress controller; creating the resource alone
    does not implement routing.

A Service typically selects pods using labels and sends traffic to ready
endpoints. Readiness probes help prevent traffic from being sent to pods
that are not ready.

## 6. Deployment flow: from code to a running pod

``` mermaid
flowchart TD
    A["Developer writes application code"] --> B["Commit and push to Git"]
    B --> C["CI pipeline: build and test"]
    C --> D["Build container image"]
    D --> E["Push image to registry\n(ECR / Docker Hub / other registry)"]
    E --> F["Update Kubernetes manifest or Helm values"]
    F --> G["kubectl apply / CI-CD deploy"]
    G --> H["API server validates request"]
    H --> I["Desired state stored in etcd"]
    I --> J["Deployment controller creates / updates ReplicaSet"]
    J --> K["ReplicaSet creates required Pods"]
    K --> L["Scheduler selects worker node"]
    L --> M["kubelet asks runtime to pull image and start container"]
    M --> N["Probes determine readiness and health"]
    N --> O["Service routes traffic to ready Pods"]
    O --> P["Monitor logs, metrics, events and alerts"]
```

### What happens when you run `kubectl apply -f deployment.yaml`?

1.  `kubectl` reads the YAML and sends an API request to the API server.
2.  The API server authenticates and authorizes the request, runs
    applicable admission checks, validates it, and stores the updated
    object.
3.  The Deployment controller observes the Deployment and creates or
    updates a ReplicaSet.
4.  The ReplicaSet controller creates pods until the desired replica
    count is reached.
5.  The scheduler assigns each unscheduled pod to a suitable node.
6.  The kubelet on that node observes the pod assignment.
7.  The kubelet instructs the container runtime through the Container
    Runtime Interface (CRI) to pull the image (if needed) and start the
    containers.
8.  The CNI plugin configures pod networking. Volumes are mounted as
    configured.
9.  Startup, liveness, and readiness probes run according to the pod
    specification.
10. Once a pod is Ready, it can become an endpoint behind the Service.
11. Monitoring and logging systems collect operational data.

## 7. Example application YAML

This example creates two web application replicas and an internal
Service. Replace the image with an image you own or can access.

``` yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: web-app
  template:
    metadata:
      labels:
        app: web-app
    spec:
      containers:
        - name: web
          image: nginx:1.27
          ports:
            - containerPort: 80
          readinessProbe:
            httpGet:
              path: /
              port: 80
            initialDelaySeconds: 5
            periodSeconds: 5
          resources:
            requests:
              cpu: 100m
              memory: 64Mi
            limits:
              cpu: 500m
              memory: 256Mi
---
apiVersion: v1
kind: Service
metadata:
  name: web-app
spec:
  type: ClusterIP
  selector:
    app: web-app
  ports:
    - port: 80
      targetPort: 80
```

Save it as `web-app.yaml`.

``` bash
# Apply the configuration
kubectl apply -f web-app.yaml

# Check the Deployment and ReplicaSet
kubectl get deployments
kubectl get replicasets

# Check pods and the nodes on which they run
kubectl get pods -o wide

# Check the Service and its endpoints
kubectl get services
kubectl get endpoints web-app

# Inspect details when something is not working
kubectl describe deployment web-app
kubectl describe pod <pod-name>
kubectl get events --sort-by=.metadata.creationTimestamp

# View application logs
kubectl logs <pod-name>

# Test the internal Service using a temporary curl pod
kubectl run curl-test --rm -it --restart=Never --image=curlimages/curl -- \
  curl http://web-app
```

Clean up the example:

``` bash
kubectl delete -f web-app.yaml
```

## 8. Important Kubernetes objects

  -----------------------------------------------------------------------
  Object                              Purpose
  ----------------------------------- -----------------------------------
  Pod                                 Runs one or more containers

  ReplicaSet                          Maintains a requested number of pod
                                      replicas

  Deployment                          Manages stateless application
                                      rollouts and rollbacks through
                                      ReplicaSets

  StatefulSet                         Manages applications needing stable
                                      pod identity and/or ordered
                                      deployment

  DaemonSet                           Runs a pod on each eligible node
                                      (often logging or monitoring
                                      agents)

  Job                                 Runs a task to completion

  CronJob                             Runs Jobs on a schedule

  Service                             Stable network endpoint for
                                      selected pods

  ConfigMap                           Stores non-confidential
                                      configuration

  Secret                              Stores sensitive configuration
                                      data; enable encryption at rest and
                                      restrict access

  PersistentVolume (PV)               Represents storage available to the
                                      cluster

  PersistentVolumeClaim (PVC)         A workload's request for storage

  Ingress / Gateway                   Defines application traffic routing
  -----------------------------------------------------------------------

## 9. Health checks: probes

-   **Startup probe:** Gives a slow-starting application time to
    initialize. Until it succeeds, liveness and readiness checks are
    held back.
-   **Liveness probe:** Detects a container that should be restarted.
-   **Readiness probe:** Determines whether a pod should receive Service
    traffic.

A container can be running but not Ready. Running status alone does not
guarantee that the application is able to serve requests.

## 10. Scaling and self-healing

**Manual scaling:**

``` bash
kubectl scale deployment web-app --replicas=4
kubectl get pods -o wide
```

**Rolling update:** Update the image in the Deployment and Kubernetes
gradually replaces old pods, subject to rollout settings and readiness.

``` bash
kubectl set image deployment/web-app web=nginx:1.28
kubectl rollout status deployment/web-app
kubectl rollout history deployment/web-app
```

**Rollback:**

``` bash
kubectl rollout undo deployment/web-app
```

**Self-healing example:** If a pod managed by a Deployment is deleted or
fails, the ReplicaSet controller works to create a replacement so the
desired replica count is restored.

## 11. Useful troubleshooting commands

``` bash
kubectl get nodes
kubectl get namespaces
kubectl get all -n default
kubectl get pods -A -o wide
kubectl describe pod <pod-name>
kubectl logs <pod-name>
kubectl logs <pod-name> --previous
kubectl get events -A --sort-by=.metadata.creationTimestamp
kubectl describe node <node-name>
kubectl top nodes
kubectl top pods
kubectl get svc
kubectl get ingress
```

Common pod statuses and clues:

  -----------------------------------------------------------------------
  Status / symptom                    What to check
  ----------------------------------- -----------------------------------
  Pending                             Scheduling events, CPU/memory
                                      requests, node capacity, PVCs,
                                      taints and tolerations

  ImagePullBackOff                    Image name/tag, registry access,
                                      image pull secrets, network access

  CrashLoopBackOff                    Application logs, startup command,
                                      configuration, probes, dependencies

  Running but not Ready               Readiness probe, application port,
                                      dependencies, startup time

  Service has no endpoints            Service selector versus pod labels;
                                      pod readiness

  Node NotReady                       kubelet, node resources,
                                      networking, instance/VM health
  -----------------------------------------------------------------------

## 12. AWS EKS: how it maps to Kubernetes

Amazon Elastic Kubernetes Service (EKS) is AWS's managed Kubernetes
service.

-   AWS manages the Kubernetes control plane for an EKS cluster.
-   Worker compute can be provided by managed node groups, self-managed
    nodes, or Fargate profiles, depending on the design.
-   ECR can store container images.
-   VPC networking and the Amazon VPC CNI provide pod networking in
    common EKS configurations.
-   AWS Load Balancer Controller can provision and manage supported
    Elastic Load Balancing resources for Kubernetes workloads.
-   IAM and Kubernetes RBAC work together to control access.

Typical EKS delivery path:

1.  Developer pushes code to Git.
2.  CI builds and tests the application.
3.  CI builds a container image and pushes it to Amazon ECR.
4.  A deployment pipeline updates Kubernetes manifests or Helm values.
5.  The pipeline uses an authorized identity and `kubectl` or Helm to
    update the EKS cluster.
6.  Kubernetes schedules pods onto available worker compute.
7.  A Service and, where configured, an Ingress/Gateway expose the
    application.
8.  Logs, metrics, and alerts support operations.

## 13. Interview-ready explanation

"Kubernetes is a container orchestration platform used to deploy, scale,
and manage containerized applications. A Kubernetes cluster has a
control plane and worker nodes. The API server is the entry point for
cluster operations, etcd stores cluster state, the scheduler selects
nodes for pending pods, and controllers continuously reconcile the
desired state. On worker nodes, kubelet works with the container runtime
to run containers inside pods. CNI provides pod networking, while
Services provide stable access to pods. For example, when I deploy an
application using a Deployment YAML, Kubernetes creates the required
replicas, schedules them on worker nodes, starts the containers, checks
their health, and routes traffic to ready pods through a Service."

## 14. Quick memory map

-   **kubectl** --- sends commands / API requests.
-   **API server** --- receives and validates API operations.
-   **etcd** --- stores cluster state.
-   **Scheduler** --- chooses a node for a pod.
-   **Controller manager** --- reconciles desired and actual state.
-   **kubelet** --- makes sure assigned pods are running on its node.
-   **Container runtime** --- runs containers.
-   **CNI** --- pod networking.
-   **Service** --- stable access to a group of pods.
-   **Ingress / Gateway** --- HTTP(S) traffic routing.
-   **Deployment** --- manages stateless application replicas and
    rollouts.

------------------------------------------------------------------------

*Learning tip: Practice the example YAML in a test cluster. Run
`kubectl get`, `describe`, `logs`, and `events` after each deployment so
you can connect the architecture diagram to real cluster behavior.*
