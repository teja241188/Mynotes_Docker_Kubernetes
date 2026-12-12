# Kubernetes Project Notes: Architecture, Node Sizing, Services and Command Flow

These notes organize the project details and practical commands
discussed during Kubernetes learning. Technical corrections are included
to make the explanations accurate for real-world use.

## 1. Default operating system used by Kubernetes

**Kubernetes does not mandate one default operating system for every
cluster.** The operating system depends on the Kubernetes distribution,
cloud provider, and node configuration.

  -----------------------------------------------------------------------
  Environment                         Common node operating-system
                                      choices
  ----------------------------------- -----------------------------------
  Google Kubernetes Engine (GKE)      Container-Optimized OS (COS) is
                                      common/default for many node-pool
                                      configurations; Ubuntu is also
                                      available for supported
                                      configurations

  Amazon EKS                          Amazon Linux, Bottlerocket, and
                                      other supported choices depending
                                      on node type and configuration

  Self-managed Kubernetes             Ubuntu Server, RHEL, Rocky Linux,
                                      Debian and other supported Linux
                                      distributions
  -----------------------------------------------------------------------

### Container-Optimized OS (COS)

COS is a Google-maintained operating system designed for running
container workloads. It is optimized for security, reliability, and
efficient operation in Google Cloud environments. GKE commonly uses COS
node images.

-   It is purpose-built for container workloads.
-   It has a relatively small host footprint and a managed update model.
-   Modern GKE nodes commonly use containerd.
-   Ubuntu and other supported Linux distributions can also run
    Kubernetes worker nodes.

**Interview wording:**\
"Kubernetes does not have one universal default operating system. In our
GKE environment, we use Container-Optimized OS for worker nodes. COS is
optimized for container workloads and integrates well with GKE.
Kubernetes can also run on supported distributions such as Ubuntu or
RHEL."

## 2. Project infrastructure sizing

The project details provided are:

  Resource                                      Project specification
  ---------------------------------- --------------------------------
  CPU                                                         8 cores
  Memory                                                    32 GB RAM
  Storage                                                  512 GB SSD
  Log cleanup / retention activity     Logs are purged every 3 months
  DEV cluster                                                 3 nodes
  PROD cluster                                                5 nodes

### How to explain this accurately

The 8-core CPU, 32 GB RAM, and 512 GB SSD figures should be described as
the specification **per server/node only if that is how the
infrastructure is actually provisioned**. If these are shared totals or
specifications for a different server role, state that distinction.

"3 nodes for DEV and 5 nodes for PROD" describes your project's cluster
design. It is not a Kubernetes requirement. Node count depends on
workload demand, resource requests, availability objectives,
autoscaling, and maintenance capacity.

For production, consider: - Distribution across multiple availability
zones, if configured. - Spare capacity to tolerate a node failure or
upgrade. - CPU and memory requests/limits for workloads. - Pod
disruption budgets and replicas for critical services. - Monitoring
node, pod, disk, and network utilization.

### Log retention

Your stated practice is to purge logs every three months. Clarify
whether this means logs are retained for 90 days, or whether a cleanup
job runs once every three months; those are not necessarily the same
policy.

Recommended practices: - Prefer centralized log storage and a defined
retention/lifecycle policy. - Avoid manually deleting active container
log files on worker nodes. - Align application, audit, and security log
retention with company requirements. - Export important logs before
node-local rotation or cleanup.

**Interview wording:**\
"Our project infrastructure is provisioned with 8 vCPUs, 32 GB RAM, and
512 GB SSD per server \[say 'per node' only if confirmed\]. We use a
three-node Kubernetes cluster for DEV and a five-node cluster for PROD.
Our log-retention process follows a three-month cleanup cycle."

## 3. Kubernetes architecture

A Kubernetes cluster consists of a **control plane** and **worker
nodes**.

-   The **control plane** manages the cluster and makes scheduling and
    reconciliation decisions.
-   **Worker nodes** run application pods.
-   `kubectl` is the command-line client used by an administrator or
    automation pipeline to communicate with the Kubernetes API.

### Architecture diagram

``` mermaid
flowchart TB
    USER["Administrator / CI-CD pipeline"] --> KUBECTL["kubectl"]
    KUBECTL --> API["kube-apiserver"]

    subgraph CP["CONTROL PLANE"]
      API <--> ETCD[("etcd\nKey-value cluster state")]
      API <--> SCHED["kube-scheduler"]
      API <--> CM["kube-controller-manager"]
    end

    subgraph NODE1["WORKER NODE 1"]
      KL1["kubelet"] --> CR1["Container runtime\ncontainerd"]
      CR1 --> POD1["Pod / application container"]
      KP1["kube-proxy or alternative\nService networking"]
    end

    subgraph NODE2["WORKER NODE 2"]
      KL2["kubelet"] --> CR2["Container runtime"]
      CR2 --> POD2["Pod / application container"]
      KP2["kube-proxy or alternative"]
    end

    API --> KL1
    API --> KL2
    POD1 <-->|Pod networking through CNI| POD2
    CLIENT["Client / user traffic"] --> SVC["Service"]
    SVC --> POD1
    SVC --> POD2
```

## 4. Main Kubernetes components

### 1. kubectl

-   Command-line utility used to communicate with a Kubernetes cluster.
-   Sends API requests to the API server using credentials and context
    from kubeconfig.
-   Used to create, inspect, update, and delete Kubernetes resources.

``` bash
kubectl get nodes
kubectl get pods
kubectl apply -f deployment.yaml
```

### 2. API server (kube-apiserver)

-   The front door and central communication point for the Kubernetes
    API.
-   Receives requests from `kubectl`, automation tools, and Kubernetes
    components.
-   Handles authentication, authorization, admission checks, and API
    validation.
-   Reads and writes cluster objects through etcd.

**Remember:** API server = entry point for Kubernetes API requests.

### 3. Controller manager (kube-controller-manager)

-   Runs Kubernetes controllers.
-   Controllers continuously compare desired state with actual state.
-   They take action to bring the cluster toward the desired state.

Example: If a Deployment requests three replicas but only two exist, the
relevant controllers work to create another pod.

**Remember:** Controller manager = keeps actual state aligned with
desired state.

### 4. Scheduler (kube-scheduler)

-   Finds a suitable worker node for a pod that has not yet been
    scheduled.
-   Considers available resources, scheduling constraints, taints and
    tolerations, affinity rules, and other policies.
-   Records the selected node through the API server.

**Correction:** The scheduler does not ask kubelet to choose a node. The
scheduler selects the node; the kubelet on that node then acts on the
pod assignment.

### 5. kubelet

-   An agent that runs on each worker node.
-   Watches for pod specifications assigned to its node.
-   Works with the container runtime to make sure requested containers
    are running.
-   Reports node and pod-related status and health information to the
    API server.

**Remember:** kubelet = node agent responsible for making assigned pods
run.

### 6. etcd

-   A distributed key-value data store used by Kubernetes.
-   Stores the cluster's persistent state, including Kubernetes objects
    and configuration.
-   The API server accesses etcd; other components normally communicate
    with the API server rather than directly updating etcd.

**Correction:** etcd does not independently check whether an nginx pod
already exists when you run `kubectl run`. The API server processes the
request and stores the resulting object state in etcd.

**Remember:** etcd = persistent key-value store for Kubernetes cluster
state.

### 7. kube-proxy

-   Commonly runs on worker nodes.
-   Implements Service networking rules so traffic destined for a
    Kubernetes Service can be forwarded to appropriate pod endpoints.
-   Some clusters use an alternative networking data plane instead.
-   kube-proxy does not, by itself, make an application publicly
    accessible over the internet.

To expose an application, create a Service and choose an appropriate
exposure pattern. For HTTP/HTTPS routing, an Ingress or Gateway
controller may also be used.

**Remember:** kube-proxy = implements Service traffic forwarding on
clusters that use it.

### 8. Pod

-   The smallest deployable unit in Kubernetes.
-   Contains one or more containers.
-   Containers in the same pod share the pod network namespace and can
    communicate through `localhost`.
-   Pods are replaceable; a recreated pod can receive a different IP
    address.

**Remember:** Pod = Kubernetes unit in which application containers run.

### 9. Container runtime

-   Downloads images and starts/stops containers.
-   Common Kubernetes runtimes include containerd and CRI-O.
-   kubelet communicates with the runtime through the Container Runtime
    Interface (CRI).

**Remember:** Container runtime = executes containers inside pods.

## 5. Kubernetes Service types

A Service gives a stable network endpoint for a changing set of pods. It
selects pods using labels and forwards traffic to eligible endpoints.

  ----------------------------------------------------------------------------
  Service type            Purpose                 Typical use
  ----------------------- ----------------------- ----------------------------
  ClusterIP               Exposes the Service     Internal
                          inside the cluster      application-to-application
                                                  communication

  NodePort                Exposes the Service on  Access from outside the
                          a port on each node     cluster, often for labs or
                                                  specific network designs

  LoadBalancer            Requests an external    External access to an
                          load balancer from a    application
                          supported provider      
                          integration             
  ----------------------------------------------------------------------------

### ClusterIP

-   Default Service type.
-   Reachable from within the cluster using the Service IP or DNS name.
-   Commonly used for internal APIs and backend services.

### NodePort

-   Opens a port on each eligible node.
-   Traffic reaching a node's NodePort can be forwarded to the Service's
    pod endpoints.
-   The correct name is **NodePort**, not "Nodepod".
-   External reachability still depends on routing, firewall rules, and
    network configuration.

### LoadBalancer

-   Requests an external load balancer through a cloud provider or
    another supported integration.
-   Common way to expose an application externally in a cloud
    environment.

### Service versus Ingress

-   A **Service** provides a stable endpoint to a group of pods.
-   An **Ingress** is a Kubernetes API resource for HTTP/HTTPS routing.
    It needs an Ingress controller to implement the routing.
-   **Gateway API** is another approach to traffic routing.
-   A cloud load balancer may be provisioned by a `LoadBalancer` Service
    or by a controller handling Ingress/Gateway resources.

## 6. Docker versus Kubernetes image deployment

### Docker command

``` bash
docker run nginx
```

At a high level: 1. Docker checks whether the image is available
locally. 2. If it is not available, the configured registry is used to
pull the image. Docker Hub is the default registry in many Docker
setups. 3. Docker creates and starts a container from the image.

### Kubernetes command

``` bash
kubectl run nginx --image=nginx:1.16
```

At a high level: 1. `kubectl` sends a request to the Kubernetes API
server to create a pod named `nginx`. 2. The API server validates and
stores the pod object. 3. The scheduler assigns the pending pod to a
suitable worker node. 4. The kubelet on that node sees the pod
assignment. 5. The kubelet asks the container runtime to pull the image
if needed and start the container. 6. Kubernetes reports the pod's
status through the API.

### Image tag best practice

Specify an image tag so the intended version is clear:

``` bash
kubectl run nginx --image=nginx:1.16
```

A tag is not technically mandatory: if no tag is specified, image
conventions generally use `latest`. For reliable deployments, specify a
deliberate version. For stronger reproducibility, production teams may
pin an image by digest.

`nginx:1.16` is an old example, not a recommendation for a new
production deployment. Choose a supported, security-maintained version.

## 7. Exact flow of `kubectl run nginx --image=nginx:1.16`

``` mermaid
sequenceDiagram
    participant U as User / kubectl
    participant API as API Server
    participant E as etcd
    participant S as Scheduler
    participant K as Worker kubelet
    participant R as Container runtime
    participant P as nginx Pod

    U->>API: Create Pod request
    API->>API: Authenticate, authorize, validate/admission
    API->>E: Persist Pod object
    E-->>API: Stored successfully
    API-->>U: Request accepted
    S->>API: Watch for unscheduled Pods
    API-->>S: Pending Pod observed
    S->>API: Assign suitable worker node
    K->>API: Watch Pods assigned to this node
    API-->>K: Pod specification
    K->>R: Pull image if needed and start container
    R->>P: Start nginx container
    K->>API: Report Pod and container status
```

### Flow explanation

1.  You run `kubectl run nginx --image=nginx:1.16`.
2.  `kubectl` sends a Pod creation request to the API server.
3.  The API server authenticates and authorizes the request, applies
    relevant admission checks, validates it, and stores the Pod object
    in etcd.
4.  The API server acknowledges that the request was accepted. This does
    not necessarily mean the container is already running.
5.  The scheduler observes the unscheduled pod and chooses a suitable
    worker node.
6.  The scheduler records the node assignment through the API server.
7.  The kubelet on that worker node observes the assigned pod.
8.  kubelet asks the container runtime to pull the image if needed and
    start the container.
9.  kubelet reports pod status to the API server.
10. You inspect the result using `kubectl get pods`.

**Where does the controller manager fit?** A direct `kubectl run`
command creates a Pod directly in the common imperative usage shown
here. It does not create a Deployment or ReplicaSet. The controller
manager is running in the cluster, but the Deployment/ReplicaSet
reconciliation path is not part of this simple direct-Pod creation flow.
For a managed application with replicas and rolling updates, use a
Deployment.

## 8. Practical commands and their meanings

### Create a pod

``` bash
kubectl run nginx --image=nginx:1.16
```

Creates a pod named `nginx` using the specified image.

### List pods

``` bash
kubectl get po
# or
kubectl get pods
```

Example:

``` text
NAME    READY   STATUS    RESTARTS   AGE
nginx   1/1     Running   0          34m
```

  Column     Meaning
  ---------- -----------------------------------------------
  NAME       Pod name
  READY      Number of ready containers / total containers
  STATUS     Current pod phase or displayed status
  RESTARTS   Number of container restarts
  AGE        How long the pod has existed

### List pods with node and IP information

``` bash
kubectl get po -o wide
```

Example:

``` text
NAME    READY   STATUS    RESTARTS   AGE   IP           NODE
nginx   1/1     Running   0          34m   10.1.129.4   gke-k8scluster-default-pool-aa9a93eb-776r
```

This adds details such as the pod IP and the worker node on which the
pod is running.

### Get detailed pod information and events

``` bash
kubectl describe po nginx
```

Useful for pod configuration, conditions, container state, restart
details, image and volume information, scheduling details, and
troubleshooting events.

### List Services

``` bash
kubectl get svc
# or
kubectl get services
```

Example:

``` text
NAME         TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)   AGE
kubernetes   ClusterIP   34.118.224.1    <none>        443/TCP   89m
```

The `kubernetes` Service is built in and provides access to the
Kubernetes API from inside the cluster. It is normal to see it in the
default namespace.

### Additional commands

``` bash
kubectl get nodes -o wide
kubectl get pods -A
kubectl get svc
kubectl get all
kubectl logs nginx
kubectl get events --sort-by=.metadata.creationTimestamp
```

## 9. Expose a pod/application through Google Kubernetes Engine (GKE)

The console workflow described in the project is:

1.  Open Google Cloud Console.
2.  Navigate to Kubernetes Engine and open the relevant cluster/workload
    view.
3.  Select the workload or application that you want to expose.
4.  Choose the expose option where available.
5.  Select a LoadBalancer-type Service if you need an external load
    balancer.
6.  Configure the Service port and target port.
7.  Create the Service and wait for the external endpoint to be
    provisioned.
8.  Check the Service status and external IP/address.

**Important:** A pod is normally exposed through a Kubernetes Service.
In production, prefer exposing a Deployment or another workload with
multiple healthy replicas rather than relying on a single standalone
pod. Console labels and navigation can change between GKE versions.

Equivalent example YAML:

``` yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-public
spec:
  type: LoadBalancer
  selector:
    app: nginx
  ports:
    - name: http
      port: 80
      targetPort: 80
      protocol: TCP
```

The selector must match labels on the target pods. For example, the pods
must have `app: nginx`.

``` bash
kubectl get svc nginx-public
kubectl describe svc nginx-public
```

Provisioning an external load balancer can take a few minutes and
depends on cloud-provider configuration, permissions, and networking.

## 10. Connect to a running pod using kubectl exec

The command from the project notes:

``` bash
kubectl exec -it jenkins -- /bin/bash
```

Meaning: - `kubectl exec` runs a command inside a container in a pod. -
`-i` keeps standard input open. - `-t` allocates a terminal. - `jenkins`
is the pod name. - `--` separates kubectl options from the command to
execute. - `/bin/bash` starts a Bash shell inside the container.

If Bash is not installed, try:

``` bash
kubectl exec -it jenkins -- /bin/sh
```

If the pod contains multiple containers, specify the target container:

``` bash
kubectl exec -it jenkins -c <container-name> -- /bin/sh
```

Leave the shell with:

``` bash
exit
```

## 11. Recommended production deployment pattern

For a real application, prefer a Deployment instead of creating a single
standalone pod. A Deployment provides replica management and controlled
rollouts.

``` yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          ports:
            - containerPort: 80
```

Apply and inspect:

``` bash
kubectl apply -f nginx-deployment.yaml
kubectl get deployments
kubectl get replicasets
kubectl get pods -o wide
```

Expose internally:

``` bash
kubectl expose deployment nginx \
  --name=nginx-service \
  --type=ClusterIP \
  --port=80 \
  --target-port=80
```

Check:

``` bash
kubectl get svc nginx-service
kubectl describe svc nginx-service
```

For external access in a supported cloud environment, use a
`LoadBalancer` Service or an Ingress/Gateway design according to your
architecture.

## 12. Interview-ready answers

### Q1. What operating system do you use in your Kubernetes cluster?

"In our GKE environment, we use Container-Optimized OS for the worker
nodes. It is optimized for running container workloads and is integrated
with Google Kubernetes Engine. Kubernetes itself is not tied to one
operating system; supported distributions such as Ubuntu can also be
used."

### Q2. How many nodes do you use in DEV and PROD?

"In our project, we use three nodes for the DEV cluster and five nodes
for the PROD cluster. Production has additional capacity to support
higher workload demand and availability requirements. The actual sizing
is based on workload resource requirements and our availability design."

Only mention high availability or multiple zones if your actual cluster
is configured that way.

### Q3. Explain Kubernetes architecture.

"A Kubernetes cluster has a control plane and worker nodes. kubectl is
the command-line utility used to communicate with the API server. The
API server is the entry point for cluster requests, and etcd stores the
cluster state. The scheduler selects a suitable worker node for pending
pods. The controller manager runs controllers that maintain the desired
state. On worker nodes, kubelet manages assigned pods and communicates
with the container runtime to run containers. Services provide stable
access to pods, while kube-proxy or an alternative networking data plane
implements Service traffic forwarding."

### Q4. What happens when you execute `kubectl run nginx --image=nginx:1.16`?

"kubectl sends a Pod creation request to the API server. The API server
validates the request and stores the Pod object in etcd. The scheduler
selects a suitable worker node and records the assignment. The kubelet
on that node sees the pod specification and asks the container runtime
to pull the image if required and start the container. kubelet then
reports the pod status to the API server. I verify the result using
`kubectl get pods` and `kubectl describe pod nginx`."

### Q5. Difference between ClusterIP, NodePort and LoadBalancer?

"ClusterIP is used for internal cluster communication. NodePort exposes
a Service on a port on each node. LoadBalancer requests an external load
balancer through a supported provider integration. For HTTP/HTTPS host-
or path-based routing, we can use Ingress or Gateway with the
appropriate controller."

## 13. Quick revision sheet

  -----------------------------------------------------------------------
  Term                                Remember it as
  ----------------------------------- -----------------------------------
  kubectl                             Command-line client

  API server                          Kubernetes API entry point

  etcd                                Key-value store for cluster state

  Scheduler                           Selects a worker node for a pending
                                      pod

  Controller manager                  Reconciles desired and actual state

  kubelet                             Agent on each worker node

  Container runtime                   Pulls images and runs containers

  Pod                                 Smallest deployable Kubernetes unit

  kube-proxy                          Implements Service network
                                      forwarding on clusters that use it

  CNI                                 Provides pod networking

  ClusterIP                           Internal Service access

  NodePort                            Service exposed on a port on each
                                      node

  LoadBalancer                        Service integrated with an external
                                      load balancer

  Ingress                             HTTP/HTTPS routing resource;
                                      requires a controller

  `kubectl get pods`                  Lists pods

  `kubectl get pods -o wide`          Lists pods with node and IP details

  `kubectl describe pod`              Shows detailed pod information and
                                      events

  `kubectl get svc`                   Lists Services

  `kubectl exec`                      Executes a command inside a
                                      container
  -----------------------------------------------------------------------

## 14. Practice checklist

-   [ ] Identify the control plane and worker nodes in your cluster.
-   [ ] Run `kubectl get nodes -o wide`.
-   [ ] Create an nginx pod with an explicit image tag.
-   [ ] Run `kubectl get pods` and `kubectl get pods -o wide`.
-   [ ] Run `kubectl describe pod nginx` and review the Events section.
-   [ ] Inspect Services using `kubectl get svc`.
-   [ ] Create a ClusterIP Service and test it from another pod.
-   [ ] Expose a test application using a LoadBalancer Service in GKE.
-   [ ] Connect to a pod using `kubectl exec`.
-   [ ] Deploy nginx using a Deployment with two replicas.
-   [ ] Delete one pod and observe how the Deployment restores the
    replica count.
-   [ ] Review logs, events, and resource usage.

------------------------------------------------------------------------

*End of project notes.*
