# Kubernetes Notes

## 1. Node Scaling

-   **Scale up:** Increase the number of nodes in a cluster.
-   **Scale down:** Decrease the number of nodes in a cluster.
-   Node scaling helps the cluster handle changes in workload demand.

### Cluster Autoscaler

-   The **Cluster Autoscaler** automatically adjusts the number of
    worker nodes.
-   It can add nodes when pods cannot be scheduled because the existing
    nodes do not have enough resources.
-   It can remove underutilized nodes when workloads can safely run on
    fewer nodes.
-   It works with a supported node group or node pool configuration.

> Note: Cluster Autoscaler scales nodes. It does not directly increase
> or decrease the number of application pods. A workload controller such
> as a Deployment manages pod replicas.

### Example: Nodes across zones

If you configure **3 nodes in each of 3 zones**, the cluster has **9
nodes in total**.

------------------------------------------------------------------------

## 2. RPO (Recovery Point Objective)

**RPO** stands for **Recovery Point Objective**. It describes the
maximum amount of data, measured in time, that an organization can
afford to lose after a failure.

-   **15-minute RPO:** If a system crashes at 2:00 PM, recovery should
    use data that is no older than 1:45 PM. At most 15 minutes of recent
    activity may be lost.
-   **24-hour RPO:** If backups run once every night and a failure
    occurs at noon, as much as 24 hours of changes may be lost,
    depending on the backup schedule.

**Remember:** RPO answers the question, *"How much data can we afford to
lose?"*

------------------------------------------------------------------------

## 3. Creating a Kubernetes Cluster from a Local or Remote Machine

Yes. A Kubernetes cluster can be created and managed from a local or
remote machine using command-line tools, provided the required tools,
permissions, and network access are available.

For **Google Kubernetes Engine (GKE)**, a typical setup is:

1.  Install the Google Cloud CLI (`gcloud`) on the machine.

2.  Authenticate:

    ``` bash
    gcloud auth login
    ```

3.  Select the required Google Cloud project:

    ``` bash
    gcloud config set project PROJECT_ID
    ```

4.  Enable the required APIs and create the GKE cluster using `gcloud`
    commands.

5.  Configure `kubectl` credentials to connect to the cluster.

> Note: Google Cloud CLI is installed on the local or remote machine;
> Google Cloud Shell is a browser-based terminal and does not need to be
> installed on that machine. `kubectl` is used to manage Kubernetes
> resources after cluster access is configured.

------------------------------------------------------------------------

## 4. Sample Kubernetes Pod Manifest

A Pod is the smallest deployable unit in Kubernetes. It can contain one
or more containers.

Example `pod.yaml`:

``` yaml
apiVersion: v1
kind: Pod
metadata:
  name: netflix
  namespace: dev
  labels:
    app: netflix
spec:
  containers:
    - name: netflix-container
      image: nginx:latest
      resources:
        requests:
          cpu: "200m"
          memory: "200Mi"
        limits:
          cpu: "500m"
          memory: "500Mi"
```

Create the Pod:

``` bash
kubectl apply -f pod.yaml
```

Check the Pod:

``` bash
kubectl get pods -n dev
```

> Notes: - Kubernetes resource names and kinds are case-sensitive. Use
> `apiVersion`, `kind`, `metadata`, and `spec` exactly as shown. -
> `requests` specify the resources Kubernetes uses when scheduling a
> container. - `limits` define the maximum CPU and memory resources the
> container can use. - `200m` CPU means 0.2 of a CPU core. Memory units
> are case-sensitive; use `Mi`, not `mi`. - The example uses
> `nginx:latest` as a readily available container image.

------------------------------------------------------------------------

## 5. Sample Kubernetes Deployment Manifest

A Deployment manages a set of interchangeable Pod replicas and helps
keep the desired number of Pods running.

Example `deployment.yaml`:

``` yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: webapp
  namespace: dev
  labels:
    app: webapp
spec:
  replicas: 3
  selector:
    matchLabels:
      app: webapp
  template:
    metadata:
      labels:
        app: webapp
    spec:
      containers:
        - name: nginx
          image: nginx:latest
          ports:
            - containerPort: 80
```

Create or update the Deployment:

``` bash
kubectl apply -f deployment.yaml
```

Check Deployments and Pods:

``` bash
kubectl get deployments -n dev
kubectl get pods -n dev
```

------------------------------------------------------------------------

## 6. Namespace

A **Namespace** provides logical isolation for Kubernetes resources
within the same cluster.

For example, an organization may use separate namespaces for:

-   `dev` --- Development environment
-   `qa` --- Quality Assurance environment
-   `prod` --- Production environment

Instead of maintaining a separate cluster for every environment, teams
may use namespaces in one cluster where appropriate. Namespaces help
organize resources and apply access controls and quotas, but they are
not a complete security boundary by themselves.

### Namespace commands

Create a namespace:

``` bash
kubectl create namespace dev
```

List namespaces:

``` bash
kubectl get namespaces
```

### Create a namespace using YAML

Example `qa.yaml`:

``` yaml
apiVersion: v1
kind: Namespace
metadata:
  name: qa
```

Create the namespace for the first time:

``` bash
kubectl create -f qa.yaml
```

Apply the YAML declaratively (recommended for repeatable configuration):

``` bash
kubectl apply -f qa.yaml
```

**Difference:**

-   `kubectl create -f` creates the resource and returns an error if it
    already exists.
-   `kubectl apply -f` creates the resource if it does not exist, or
    updates it based on the configuration.

------------------------------------------------------------------------

## 7. Pod-to-Pod Communication and Services

Pods can communicate over the cluster network using Pod IP addresses.
However, relying directly on Pod IP addresses is not a good practice for
application-to-application communication.

Why?

-   Pod IP addresses are not permanent.
-   If a Pod is deleted or recreated, its replacement may receive a
    different IP address.
-   Applications that use the old IP address may lose connectivity.

### Solution: Kubernetes Service

A **Service** provides a stable network endpoint for accessing a group
of Pods.

-   The Service selects Pods using labels.
-   It forwards traffic to healthy, matching endpoints.
-   Applications connect to the Service name or address rather than
    tracking individual Pod IPs.
-   The Service configuration remains available even when matching Pods
    are replaced.

> Important: A Service is not a permanent connection and does not itself
> run or host the application. It provides a stable way to discover and
> reach the current Pod endpoints.

------------------------------------------------------------------------

## 8. Deployment

A **Deployment** manages a set of identical, interchangeable Pods. It is
commonly used for stateless applications such as web servers.

### Create a Deployment using a command

``` bash
kubectl create deployment nginxdeploy --image=nginx
```

List Deployments:

``` bash
kubectl get deployments
```

List Pods:

``` bash
kubectl get pods
```

### What happens if a Pod is deleted?

If a Pod managed by a Deployment is deleted or crashes, the Deployment's
ReplicaSet works to create a replacement Pod and maintain the desired
replica count.

### Scale a Deployment

For example, to run 3 replicas:

``` bash
kubectl scale deployment nginxdeploy --replicas=3
```

Verify the replica count:

``` bash
kubectl get deployment nginxdeploy
kubectl get pods
```

You can also change the replica count in the Google Cloud Console under
**Kubernetes Engine → Workloads**, by selecting the workload and editing
its scaling or replica settings. The exact console labels may vary.

### Key point

If an Nginx Pod fails, the Deployment creates another Pod using the same
Pod template. The replacement is another interchangeable Nginx replica.

------------------------------------------------------------------------

## 9. StatefulSet

A **StatefulSet** manages applications that need stable identities and,
commonly, persistent storage.

StatefulSets are similar to Deployments, but they provide features such
as:

-   A stable, unique identity for each Pod.
-   Predictable Pod names, such as `web-0`, `web-1`, and `web-2`.
-   Ordered creation and deletion behavior.
-   Stable storage associations when used with PersistentVolumeClaims.

### Deployment vs. StatefulSet

  -----------------------------------------------------------------------
  Feature                 Deployment              StatefulSet
  ----------------------- ----------------------- -----------------------
  Typical use             Stateless applications  Stateful applications

  Pod identity            Interchangeable Pods    Stable, unique Pod
                                                  identities

  Pod names               Generated names         Predictable ordinal
                                                  names

  Storage                 Can use volumes, but    Commonly uses a
                          replicas are generally  separate persistent
                          interchangeable         volume claim for each
                                                  Pod

  Example                 Nginx web-server        Databases or clustered
                          replicas                systems that need
                                                  stable identity
  -----------------------------------------------------------------------

### Examples

-   **Deployment:** Multiple identical Nginx web-server Pods. Any
    replica can handle a request.
-   **StatefulSet:** Database members that need stable identities and
    persistent storage.

> Important: Different Netflix subscription plans (such as 4K, 1080p,
> and 720p) do not automatically require separate StatefulSet Pods.
> StatefulSets are selected because an application needs stable Pod
> identity and/or persistent storage, not simply because users have
> different subscription types.

------------------------------------------------------------------------

## 10. Quick Revision

-   **Node scaling:** Increase or decrease the number of worker nodes.
-   **Cluster Autoscaler:** Automatically adjusts the number of nodes
    based on scheduling and utilization needs.
-   **RPO:** Maximum acceptable amount of data loss, expressed as time.
-   **Namespace:** Logically separates and organizes resources in a
    cluster.
-   **Pod:** Smallest deployable Kubernetes unit.
-   **Service:** Provides a stable network endpoint to access Pods.
-   **Deployment:** Maintains the desired number of interchangeable Pod
    replicas.
-   **StatefulSet:** Manages Pods that need stable identities and
    commonly persistent storage.
-   **kubectl:** Command-line tool used to interact with a Kubernetes
    cluster.
