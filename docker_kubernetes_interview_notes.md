# Docker & Kubernetes Interview Notes

### Beginner-friendly explanations • Real-time workflow • Interview-ready answers

> **Purpose:** Use these notes to explain how Docker images are built,
> how Kubernetes runs containers, and how an operations/DevOps team
> connects to and manages a cluster.

------------------------------------------------------------------------

## 1. Who writes the Dockerfile?

**Interview answer**

A Dockerfile is commonly created by the application developer, DevOps
engineer, or platform engineer. The exact ownership depends on the
team's workflow. Developers may provide the initial Dockerfile, while
DevOps engineers review and optimize it for security, maintainability,
build speed, and image size.

### Example: before and after optimization

**Before --- multiple RUN instructions**

``` dockerfile
FROM ubuntu:24.04

RUN apt-get update
RUN apt-get install -y nginx
RUN apt-get clean
RUN rm -rf /var/lib/apt/lists/*
```

**After --- combine related commands into one RUN layer**

``` dockerfile
FROM ubuntu:24.04

RUN apt-get update \
    && apt-get install -y --no-install-recommends nginx \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*
```

Combining commands can reduce the number of image layers and prevent
temporary package-cache files from remaining in an earlier layer. It is
not, by itself, a guarantee of a smaller image; the cleanup must happen
in the same layer.

### Other image-optimization practices

-   Choose a small, trusted base image that is suitable for the
    application.
-   Use multi-stage builds so compilers and build tools are not copied
    into the runtime image.
-   Copy dependency manifests first and install dependencies in a
    cache-friendly order.
-   Use `.dockerignore` to exclude items such as `.git`, local build
    output, logs, and unnecessary files.
-   Avoid installing unnecessary packages; clean package-manager caches.
-   Run the application as a non-root user where practical.
-   Pin base-image versions and scan images for vulnerabilities.

### Docker build and run flow

``` text
 Application source code
          |
          v
      Dockerfile
          |
          | docker build
          v
     Docker Image
          |
          | Push
          v
  Image Registry
  Docker Hub / Amazon ECR / Azure ACR
          |
          | Pull
          v
  Docker Engine / Container Runtime
          |
          | Create and start
          v
    Running Container
```

**Important distinction**

-   A **Dockerfile** contains instructions for building an image.
-   An **image** is the packaged, read-only template used to create
    containers.
-   A **container** is a running (or stopped) instance of an image.
-   **Docker Hub, Amazon ECR, and Azure ACR** are examples of image
    registries. They store and distribute images; they do not run the
    containers themselves.
-   In a Kubernetes environment, the kubelet asks the configured
    container runtime to pull the image and start containers in Pods.

**Who deploys it?**

In some organizations, developers own the application and Dockerfile
while DevOps/platform/operations teams own the deployment platform and
release process. In other organizations, teams share these
responsibilities. Avoid presenting this division as a universal rule.

------------------------------------------------------------------------

## 2. Are a Pod and a Container the same?

**Interview answer**

No. A container is an isolated process environment created from an
image. A Pod is the smallest deployable unit in Kubernetes and can
contain one or more containers that run together on the same node.

### Visual comparison

``` text
Kubernetes Cluster
|
+-- Worker Node
    |
    +-- Pod: web-pod
    |   |
    |   +-- Container: web application
    |   +-- Container: log/metrics sidecar (optional)
    |
    +-- Pod: api-pod
        |
        +-- Container: API application
```

Containers in the same Pod share the Pod's network identity and can
communicate through `localhost`. They can also share configured volumes.

**Remember:** Most Pods run a single application container. Multiple
containers are used when they need to work closely together, for example
an application container plus a logging or proxy sidecar.

### Quick comparison

  -----------------------------------------------------------------------
  Container                           Pod
  ----------------------------------- -----------------------------------
  Runs an application process in an   Kubernetes unit that manages one or
  isolated environment.               more containers.

  Created from a container image.     Created and managed by Kubernetes.

  Has its own container-level         Containers in one Pod share the Pod
  isolation.                          network namespace and may share
                                      volumes.

  Usually managed by a container      Scheduled to a node by Kubernetes.
  runtime.                            
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 3. What are the main parts of a Kubernetes cluster?

A Kubernetes cluster has a **control plane** and one or more **worker
nodes**.

``` text
                 Kubernetes Cluster
        +----------------------------------+
        |           CONTROL PLANE          |
        |                                  |
        |  API Server                      |
        |  Scheduler                       |
        |  Controller Manager              |
        |  etcd                            |
        +----------------+-----------------+
                         |
               Kubernetes API
                         |
          +--------------+--------------+
          |                             |
   +------v-------+              +------v-------+
   | Worker Node 1|              | Worker Node 2|
   |              |              |              |
   | kubelet      |              | kubelet      |
   | Runtime      |              | Runtime      |
   | Pods         |              | Pods         |
   +--------------+              +--------------+
```

### Control plane components

-   **kube-apiserver:** Entry point for Kubernetes API requests.
-   **etcd:** Distributed key-value store holding Kubernetes cluster
    state.
-   **kube-scheduler:** Selects a suitable worker node for newly created
    Pods.
-   **kube-controller-manager:** Runs controllers that work to move the
    actual state toward the desired state.

### Worker node components

-   **kubelet:** Agent on each node. It makes sure the containers
    described by assigned Pod specifications are running and healthy.
-   **Container runtime:** Runs containers, for example containerd or
    CRI-O.
-   **kube-proxy:** Implements Service networking rules on nodes in
    clusters that use kube-proxy. Some clusters use other networking
    implementations instead.

**Correction to a common interview statement:** A cluster needs a
control plane and worker capacity to run workloads. A single-node
cluster can run control-plane and workload components on the same
machine, depending on its configuration. Production clusters commonly
separate control-plane and worker roles.

------------------------------------------------------------------------

## 4. Can we add multiple Master nodes?

**Interview answer**

Yes. Kubernetes supports multiple control-plane nodes to provide high
availability. If one control-plane node fails, the remaining healthy
control-plane nodes can continue serving the cluster, provided the
cluster retains quorum and its API endpoint is configured appropriately.

The modern Kubernetes term is **control-plane node**; "master node" is
the older term.

### Typical high-availability layout

``` text
             Load Balancer / API Endpoint
                        |
             +----------+----------+
             |          |          |
          +--v--+    +--v--+    +--v--+
          | CP1 |    | CP2 |    | CP3 |
          +-----+    +-----+    +-----+
             \          |          /
              \         |         /
                Highly available
                  etcd quorum
```

Three control-plane nodes are a common design because etcd can tolerate
one member failure while retaining a majority. Five members can tolerate
two failures. The exact design depends on the environment and failure
domains.

**Experience-safe interview wording**

"I understand the high-availability architecture with multiple
control-plane nodes. My hands-on experience with managing multiple
control-plane nodes is limited, so I would not claim that I have
implemented it independently."

------------------------------------------------------------------------

## 5. How many worker nodes are required? Must the number be odd?

**Interview answer**

There is no Kubernetes rule that says worker-node counts must be odd. A
cluster can have 2, 3, 4, 5, or more worker nodes. The number depends on
workload demand, availability requirements, resource capacity, and
budget.

For example, a three-worker-node cluster may distribute application
replicas across three nodes.

``` text
             Kubernetes Cluster
             /        |        \
            /         |         \
       Worker 1   Worker 2   Worker 3
          |          |          |
        Pod A      Pod B      Pod C
```

**Important distinction**

-   Odd-number guidance commonly applies to **etcd/control-plane
    quorum** designs, not worker-node counts.
-   Three control-plane/etcd members can tolerate one member failure;
    five can tolerate two, assuming the remaining members are healthy
    and can communicate.
-   Worker-node count should be based on capacity and availability, not
    an odd-number rule.

**If asked about your environment:** Say "We have three worker nodes"
only if that is factually true for the cluster you worked on. Be ready
to explain node sizing, Pod distribution, and what happens when a node
becomes unavailable.

------------------------------------------------------------------------

## 6. What is kubectl?

`kubectl` is the command-line utility used to communicate with the
Kubernetes API server and manage Kubernetes resources.

### Common commands

``` bash
# Display cluster information
kubectl cluster-info

# List nodes
kubectl get nodes

# List Pods in the current namespace
kubectl get pods

# List Pods across all namespaces
kubectl get pods -A

# List Deployments
kubectl get deployments

# Describe a Pod to investigate events and configuration
kubectl describe pod <pod-name>

# View container logs
kubectl logs <pod-name>

# Follow logs continuously
kubectl logs -f <pod-name>

# Apply a Kubernetes manifest
kubectl apply -f deployment.yaml

# View Services
kubectl get services

# Check the current context
kubectl config current-context
```

**Simple explanation:** `kubectl` is the client tool; the Kubernetes API
server is the cluster's API entry point.

------------------------------------------------------------------------

## 7. What is kubelet?

**Interview answer**

Kubelet is an agent that runs on each worker node. It receives Pod
specifications assigned to that node through the Kubernetes control
plane and works with the container runtime to ensure the required
containers are running. It also reports node and Pod status.

``` text
Control Plane
     |
     | Pod specification
     v
  kubelet (Worker Node)
     |
     | CRI interface
     v
Container Runtime
     |
     v
Containers inside Pod
```

**Remember the difference**

  Tool/component      Responsibility
  ------------------- --------------------------------------------------------
  `kubectl`           User/admin command-line client for the Kubernetes API.
  `kube-apiserver`    Validates and serves Kubernetes API requests.
  `kubelet`           Node agent that manages Pods assigned to its node.
  Container runtime   Pulls images and creates/runs containers.

------------------------------------------------------------------------

## 8. Very important: How do you connect to a Kubernetes cluster?

**Interview answer**

We generally use `kubectl` with a kubeconfig file. The kubeconfig file
contains information such as the cluster API endpoint, user
authentication details, and context/namespace preferences. The exact
authentication method may use certificates, tokens, or an external
identity provider.

### Where is the kubeconfig file?

The default location on Linux/macOS is:

``` bash
~/.kube/config
```

On Windows, the default location is:

``` powershell
$HOME\.kube\config
```

The `KUBECONFIG` environment variable can point to a different file or
multiple files.

### Connection flow

``` text
Client / Engineer
       |
       | kubeconfig
       v
     kubectl
       |
       | HTTPS + authentication
       v
 Kubernetes API Server
       |
       v
 Kubernetes Cluster
```

### Step-by-step connection

**Step 1 --- Obtain access**

The platform/client team provides an approved kubeconfig file or
configures an approved authentication method. Treat this file as
sensitive because it may contain credentials.

**Step 2 --- Place the file**

Linux:

``` bash
mkdir -p ~/.kube
cp client-kubeconfig ~/.kube/config
chmod 600 ~/.kube/config
```

Windows PowerShell:

``` powershell
New-Item -ItemType Directory -Force "$HOME\.kube"
Copy-Item ".\client-kubeconfig" "$HOME\.kube\config"
```

**Step 3 --- Check the current context**

``` bash
kubectl config get-contexts
kubectl config current-context
```

**Step 4 --- Select the required context**

``` bash
kubectl config use-context <context-name>
```

**Step 5 --- Verify connectivity and access**

``` bash
kubectl cluster-info
kubectl get nodes
kubectl get pods -A
```

If the commands return cluster information and the permitted resources,
the connection and authorization are working.

### Real-time interview scenario

"If a client provides us with a kubeconfig file, I place it in the
appropriate kubeconfig location or set the `KUBECONFIG` environment
variable. Then I verify the context and use `kubectl cluster-info` and
`kubectl get nodes` to validate connectivity. Once access is confirmed,
I use kubectl to inspect and manage the Kubernetes resources permitted
by my role."

**Troubleshooting clues**

  --------------------------------------------------------------------------------
  Error / symptom                              What to check
  -------------------------------------------- -----------------------------------
  `The connection to the server was refused`   API endpoint, network path, VPN,
                                               firewall, and API-server
                                               availability.

  `Unauthorized`                               Authentication credentials, token
                                               expiry, certificate validity, or
                                               identity-provider login.

  `Forbidden`                                  Kubernetes RBAC permissions for the
                                               requested action and namespace.

  `no context exists`                          Kubeconfig path and available
                                               contexts.

  TLS certificate error                        Certificate authority data,
                                               certificate validity, and endpoint
                                               configuration.
  --------------------------------------------------------------------------------

**Security:** Never share kubeconfig files, tokens, private keys, or
certificate credentials in tickets, chat, or public repositories. Use
least-privilege access and approved secret-handling processes.

------------------------------------------------------------------------

## 9. What is the maximum number of Pods per worker node?

**Interview answer**

110 Pods per node is a commonly encountered default in some Kubernetes
setups, but it is not a universal Kubernetes maximum.

The actual limit depends on the cluster distribution, cloud provider,
network plugin, kubelet configuration, and available node resources.

For example, Amazon EKS uses configurable limits that depend on instance
type and networking configuration. Other platforms may use different
defaults or constraints.

### Check how many Pods are running on a node

``` bash
kubectl get pods -A -o wide
```

### Inspect node capacity and allocatable resources

``` bash
kubectl describe node <node-name>
```

Look for:

-   `Capacity`
-   `Allocatable`
-   `pods`

**Remember:** Even if a node permits a certain number of Pods, CPU,
memory, IP-address availability, and application resource requests can
limit how many Pods it can actually run efficiently.

------------------------------------------------------------------------

## 10. Kubernetes version --- keep this updated

As of **11 December 2026**, the latest stable Kubernetes minor release
listed by the official Kubernetes release page is **v1.37**, with patch
release **v1.37.4**. Kubernetes v1.35 is still supported, but it is not
the latest minor release.

Always verify the version before an interview or implementation because
Kubernetes releases change regularly.

Check the version of your local kubectl client:

``` bash
kubectl version --client
```

Check the server version of the connected cluster:

``` bash
kubectl version
```

Official version information: https://kubernetes.io/releases/

------------------------------------------------------------------------

## 11. Quick interview revision

  -----------------------------------------------------------------------
  Question                            Short answer
  ----------------------------------- -----------------------------------
  Who writes a Dockerfile?            Developers, DevOps engineers, or
                                      platform engineers, depending on
                                      team ownership.

  Why optimize a Dockerfile?          To reduce image size, improve build
                                      efficiency, security, and
                                      maintainability.

  What is a Docker image?             A packaged, read-only template used
                                      to create containers.

  What is a container?                An isolated running process created
                                      from an image.

  What is a Pod?                      The smallest deployable Kubernetes
                                      unit; it contains one or more
                                      containers.

  Can a cluster have multiple         Yes, for high availability.
  control-plane nodes?                

  Must worker nodes be odd in number? No.

  What is kubectl?                    CLI client used to communicate with
                                      the Kubernetes API.

  What is kubelet?                    Agent running on each node to
                                      manage assigned Pods.

  What is kubeconfig?                 Configuration used by kubectl to
                                      identify the cluster, user, and
                                      context.

  Where is kubeconfig stored by       `~/.kube/config` on Linux/macOS.
  default?                            

  Is 110 the universal Pod limit?     No. It is a common default in some
                                      setups; actual limits vary.
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 12. A simple end-to-end real-time workflow

``` text
Developer writes application code
             |
             v
       Dockerfile created
             |
             v
     DevOps reviews and optimizes
             |
             v
       docker build
             |
             v
        Docker image
             |
             v
    Push image to registry
    (ECR / ACR / Docker Hub)
             |
             v
 Kubernetes Deployment manifest
             |
             v
      kubectl apply
             |
             v
     Kubernetes API Server
             |
             v
         Scheduler
             |
             v
      Worker Node selected
             |
             v
          kubelet
             |
             v
     Container Runtime
             |
             v
       Container runs
          in Pod
             |
             v
 Monitoring, logs, health checks
```

### Interview tip: explain your actual experience honestly

You can confidently explain concepts you understand, but distinguish
between: - **Hands-on:** Tasks you personally performed. - **Worked
with:** Tasks you performed as part of a team. - **Theoretical
knowledge:** Architecture or tasks you understand but have not
implemented yourself.

For example, if you have not configured a multi-control-plane cluster,
explain its HA design and clearly state that you have not independently
implemented it. This is stronger than claiming experience you cannot
support with follow-up details.

------------------------------------------------------------------------

## Official references

1.  Kubernetes releases: https://kubernetes.io/releases/
2.  Kubernetes Pods: https://kubernetes.io/docs/concepts/workloads/pods/
3.  Kubernetes nodes:
    https://kubernetes.io/docs/concepts/architecture/nodes/
4.  kubectl and kubeconfig:
    https://kubernetes.io/docs/concepts/configuration/organize-cluster-access-kubeconfig/
5.  Docker build best practices:
    https://docs.docker.com/build/building/best-practices/
