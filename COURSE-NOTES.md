# Learn Kubernetes

*Deploy real services on Kubernetes and learn the orchestrator without pretending the YAML is the interesting part.*

- **Author:** Boot.dev Team
- **Course URL:** https://www.boot.dev/courses/learn-kubernetes
- **Updated:** July 2026

> **Note on this document:** This is a cleaned-up, reformatted version of the raw course notes pasted from the Boot.dev website. A few things are known to be missing from the original copy/paste:
> - Some **images, diagrams, and embedded videos** couldn't be copied and are marked below with *`[missing media]`*.
> - Some **"Solution Files" snippets** lived on separate pages that weren't copied. Where a solution is missing here, this repo's actual applied YAML (e.g. [`web-deployment.yaml`](web-deployment.yaml)) is linked instead — it's the real, working equivalent.

---

## Table of Contents

1. [CH1: Install](#ch1-install)
2. [CH2: Pods](#ch2-pods)
3. [CH3: Deployments](#ch3-deployments)
4. [CH4: ConfigMaps](#ch4-configmaps)
5. [CH5: Services](#ch5-services)
6. [CH6: Gateway](#ch6-gateway)
7. [CH7: Storage](#ch7-storage)
8. [CH8: Namespaces](#ch8-namespaces)
9. [CH9: Scaling](#ch9-scaling)
10. [CH10: Nodes](#ch10-nodes)

---

## CH1: Install

### L1: Welcome to 'Learn Kubernetes'

This course is a bit different from other Boot.dev courses. There's very little coding in the browser — Kubernetes is a distributed system of servers that host software applications, and you interact with it primarily through your local command line. It's not a programming language.

You'll complete the majority of this course on your own machine, using a combination of HTTP-based tests and quizzes to confirm you're on the right track.

All videos are optional — they contain additional information and opinions that aren't necessary to complete the assignments.

> **For Windows users:** If you try to complete this course without WSL 2 installed, you're gonna have a bad time.

### L2: What Is Kubernetes?

> Kubernetes, also known as K8s, is an open-source system for automating deployment, scaling, and management of containerized applications.
> — The Kubernetes team

Kubernetes orchestrates and manages collections of containers (often using container runtimes like `containerd`). It takes care of scaling, distribution, and connectivity among these containers. Think of it as a system to manage many containers and the infrastructure they run on.

For example, you could install Docker on a single server and route traffic directly to it — fairly simple to set up. But what if you want 10 instances of that server? 1,000 instances? What if you want to deploy many different services, each scaling up independently depending on load? Those are the problems Kubernetes solves.

*`[missing media: Dilbert comic — source credited as "Dilbert comic"]`*
*`[missing media: optional video]`*

### L3: Kubectl

`kubectl` is the Kubernetes command-line tool. It allows you to run commands against Kubernetes clusters — it's a client that communicates with a Kubernetes API server.

**Install**
Follow the official installation instructions for `kubectl`.

**Verify Installation**
```bash
kubectl version --client
```

**Create a Repo for This Course**
You'll be creating a lot of configuration files in this course. Create a new Git repo on GitHub for this course and clone it to your machine. Work from that directory for the rest of the course.

### L4: Minikube

During this course, you'll use **Minikube** to practice with Kubernetes. In production you'd typically use a real cluster of servers (probably in the cloud) — that's expensive! Minikube lets you run a single-node Kubernetes cluster locally for free.

**Install**
Follow the official installation instructions for Minikube. Check the "what you'll need" section — if you don't meet the system requirements, you'll have a hard time getting things running.

**Verify Installation**
```bash
minikube version
```

**Run Minikube**

We'll use Kubernetes with Docker, the most common way to use Kubernetes. Make sure your Docker daemon is running first (take the Boot.dev Docker course first if you haven't).

```bash
minikube start --extra-config="apiserver.cors-allowed-origins=['http://boot.dev']"
```

This takes a few minutes the first time. The extra config lets us hit your cluster from Boot.dev. You should see a message like *"kubectl is now configured to use 'minikube' cluster and 'default' namespace by default"*.

Submit the CLI tests (no penalty on failure for this lesson). **Keep minikube running throughout the rest of the course.**

**Troubleshooting**

*WSL Virtualization* — you can have problems if virtualization isn't enabled: Docker Desktop → Settings → Resources → WSL integration → enable integration with your default WSL distro.

*Previous Minikube Installations* — if you've installed minikube before, you might have conflicts. If you don't care about old clusters:
```bash
minikube stop
minikube delete
```
Then restart minikube.

### L5: Deploying Synergychat

You've been hired by **SynergyChat**! SynergyChat is a metaverse-enabled chat app that provides data-driven insights through cutting-edge AI models running on Web3 infrastructure — truly the pinnacle of Silicon Valley innovation and culture. (In other words: it's like Discord, but with extra features for businesses.)

For the rest of the course, we'll deploy SynergyChat's web services to Kubernetes.

**Deploying an Image**

`kubectl create deployment` creates a "deployment" for us. We only need to provide two things:
- The name of the deployment (used to identify it)
- The ID of the Docker image to deploy (a full URL if not hosted on Docker Hub, the default)

```bash
kubectl create deployment synergychat-web --image=docker.io/bootdotdev/synergychat-web:latest
```

This deploys a container built from that Docker image to your local k8s cluster.

**Viewing Deployments**
```bash
kubectl get deployments
```

**Accessing the Web Page**

By default, resources inside Kubernetes run on a private, isolated network — visible to other resources in the cluster, but not to the outside world.

To access the app locally, use `kubectl` to port-forward. First:
```bash
kubectl get pods
```

A pod (more on these later) is an abstraction over a container — to oversimplify, a pod is a running application. You should see something like:

```
NAME                                   READY   STATUS    RESTARTS   AGE
synergychat-web-679cbcc6cd-cq6vx       1/1     Running   0          20m
```

Next:
```bash
kubectl port-forward PODNAME 8080:8080
```
(Replace `PODNAME` with your pod's name, e.g. `synergychat-web-679cbcc6cd-cq6vx`.)

Open `http://localhost:8080` — you should see a page titled "SynergyChat"! The forms won't work yet since we haven't configured all the resources the page needs.

Run and submit the CLI tests.

### L6: Minikube vs. Prod

Minikube is great for learning, but it's not a production-scale cluster. The primary difference: Minikube runs a **single-node** cluster, whereas production clusters are **multi-node distributed systems**.

**Distributed Systems Are Complex**

Any system involving multiple machines talking over a network is a distributed system — inherently complex, and Kubernetes is no exception. But that complexity is generally abstracted away from you as a K8s user. That's what makes Kubernetes so cool — it does a lot of the hard work for you.

**Resources and Nodes**

Kubernetes' job is to run applications, and applications require resources: CPU, memory, disk space. Kubernetes manages those resources and allocates them across the applications running on it. A simplified example:

**3 Nodes (Machines)**

| Node | RAM |
|---|---|
| Node 1 | 16GB |
| Node 2 | 8GB |
| Node 3 | 8GB |

**5 Pods (Applications)**

| App | Required RAM |
|---|---|
| App 1 | 12GB |
| App 2 | 2GB |
| App 3 | 5GB |
| App 4 | 4GB |
| App 5 | 4GB |

Kubernetes looks at the resources required by each app and decides which node to run it on. It might schedule things like this:

| Node | Apps | RAM Left Over |
|---|---|---|
| Node 1 | App 1 (12GB), App 2 (2GB) | 2GB |
| Node 2 | App 4 (4GB), App 5 (4GB) | 0GB |
| Node 3 | App 3 (5GB) | 3GB |

What happens if a new app needs 10GB of RAM? The cluster doesn't have enough resources! The fix: add another node and let Kubernetes figure out where to run it.

**This Won't Work With Minikube** — with Minikube you only get one node, so once your machine runs out of resources, you're out of luck. Great for learning, not for production.

Production clusters can have thousands of nodes. (See case studies — e.g. Bloomberg runs hundreds of clusters with thousands of nodes each.)

---

## CH2: Pods

### L1: Pods

> "Pods are the smallest deployable units of computing that you can create and manage in Kubernetes."
> — The Kubernetes team

A Pod is the smallest and simplest unit in the Kubernetes object model. It represents one (or sometimes more) running container(s) in a cluster. A simple web app might run as a single pod (the web server); as traffic grows, you might deploy that same code across multiple pods — several pods, one codebase. A more complex backend might have several pods for the web server and several for video processing — multiple pods, multiple codebases.

*`[missing media: pod/container diagram]`*

Pods are just wrappers around containers — think of a Pod as a Docker container with a little extra Kubernetes magic. The container is the actual application; the Pod is the Kubernetes abstraction that manages the container and the resources it needs.

**Assignment — deploy a second pod**

```bash
kubectl get pods
```
You should still only see one `synergychat-web` pod. Let's add a second instance:

```bash
kubectl edit deployment synergychat-web
```
This opens the deployment YAML in your default editor. Under `spec`, find `replicas: 1` and change it to `2`, then save and close.

```yaml
spec:
  ...
  replicas: 2
  ...
```

```bash
kubectl get pods
```
You should see two pods now!

**Tips** — to set your default editor for terminal commands, add one of these to your `.zshrc`/`.bashrc` and restart your terminal:

```bash
# Zed
export EDITOR="zed -w"

# VS Code
export EDITOR="code -w"
```
The `-w` flag tells the editor to wait until you're done editing before continuing.

### L2: Ephemeral

Pods die, they die often, and sometimes without warning.

The ephemeral ("temporary") nature of Pods is a defining feature of Kubernetes. Unlike traditional VMs or physical servers that run indefinitely (or until hardware failure), Pods are designed to be spun up, torn down, and restarted at a moment's notice.

- **Why are they temporary?** Flexibility and resilience. A problematic Pod can be terminated and replaced with a new, healthy instance. This enables high availability and promotes immutability — instead of patching existing environments, you spin up new versions of the whole environment.
- **How does it affect me?** As a developer, it's rarely a good idea to store persistent data on a Pod. Pods can be terminated and replaced, and any locally saved data is lost. Plan for your image restarting from scratch often!

**Assignment**

```bash
kubectl get pods
```
Print the logs (stdout) of your older pod:
```bash
kubectl logs PODNAME
```
Kill that older pod (may take several seconds):
```bash
kubectl delete pod PODNAME
```
List pods again:
```bash
kubectl get pods
```
Repeat as many times as needed to answer the questions.

### L3: Unique IP Addresses

Every Pod in a Kubernetes cluster has a unique internal-to-k8s IP address. This simplifies communication and service discovery — Pods within the same Node or across different Nodes can easily communicate.

All resources inside a k8s cluster are virtualized, so a Pod's IP address differs from its Node's IP address — it's a virtual IP only accessible from within the cluster.

**Assignment**

```bash
kubectl get pods -o wide
```
This gives extra columns, including each Pod's IP address — notice each is unique.

```bash
kubectl proxy
```
This starts a proxy server locally (probably `127.0.0.1:8001`). Navigate to `http://127.0.0.1:8001/api/v1/namespaces/default/pods` in your browser — you should see a big JSON blob describing your running pods.

Run and submit the CLI tests. The tests confirm the proxy server is accessible and returning info about your current Pods.

---

## CH3: Deployments

### L1: Deployments

A Deployment provides declarative updates for Pods and ReplicaSets.

*`[missing media: deployment/desired-state diagram]`*

You describe your desired state in a Deployment, and the Deployment Controller's job is to make the current state match the desired state. You declare your hopes and dreams, and it's Kubernetes' job to make them come true.

**Why Deleting a Pod Doesn't Feel Like a Deletion**

Remember deleting a pod, only to see a new one appear in its place? Kinda like chopping heads off a hydra. That's because the Deployment's desired state says "2 pods running at all times." When you delete one, the Deployment Controller notices the mismatch and creates a new pod to match again.

**Assignment**

```bash
kubectl get deployment synergychat-web -o yaml
```

Edit the deployment, changing replicas from 2 to 10:
```bash
kubectl edit deployment synergychat-web
```

Confirm 10 pods are running:
```bash
kubectl get pod
```
Keep checking until all 10 show `1/1` under READY, then:
```bash
kubectl proxy
```
Run and submit the CLI tests.

### L2: Replica Sets

A **ReplicaSet** maintains a stable set of replica Pods running at any given time — it ensures the number of Pods you want matches the number actually running.

You might think "isn't that what a Deployment does?" ...yes. A Deployment is a higher-level abstraction that manages ReplicaSets for you — think of a Deployment as a wrapper around a ReplicaSet.

> You will probably never use ReplicaSets directly — but you'll hear the term thrown around and may see it in logs.

**Look at Your Replica Sets**
```bash
kubectl get replicasets
```
Just like pods, you never directly created the replica set — the deployment created it.

### L3: YAML Config

Kubernetes resources are primarily configured using YAML files. We've used `kubectl edit` to edit resources on-demand — let's inspect a deployment's YAML more closely.

*`[missing media: optional video]`*

**Assignment**

Download a copy of your deployment's YAML and save it:
```bash
kubectl get deployment synergychat-web -o yaml > web-deployment.yaml
```

Open it. There are 5 top-level fields:

| Field | Meaning |
|---|---|
| `apiVersion: apps/v1` | The Kubernetes API version used to create the object (e.g. `apps/v1` for Deployments) |
| `kind: Deployment` | The type of object being configured |
| `metadata` | Metadata about the deployment — when it was created, its name, its ID |
| `spec` | The desired state of the deployment. Most impactful edits (like replica count) happen here |
| `status` | The current state — not edited directly, just for observation |

Change replicas to 3 and save. This only edits the local file — it has no effect on the cluster yet.

Apply it:
```bash
kubectl apply -f web-deployment.yaml
```

You'll get a warning about a missing `last-applied-configuration` annotation — expected, since the deployment was originally created the quick way (`kubectl create deployment`) rather than via `kubectl apply -f`. After this apply, the annotation exists and the warning won't repeat.

Download the YAML again to confirm the annotation is there, then apply a second time — no warning this time.

Save this YAML file in a git repo for the course — we'll make more config files, and Kubernetes is an "infra-as-code" tool, so keeping configs in git matters.

Finally:
```bash
kubectl proxy
```
Run and submit the CLI tests.

### L4: API Service

Time to deploy a second service — this one is a JSON API, the backend for the chat app. Deploying it and configuring the front-end to talk to it gives us a functional chat application.

**Create a Deployment Configuration**

Reference the [k8s docs](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) for structure examples.

1. Create `api-deployment.yaml`.
2. Add `apiVersion: apps/v1` and `kind: Deployment`.
3. Add `metadata.name: synergychat-api`.
4. Add `metadata.labels.app: synergychat-api` (used to select the pods this deployment manages).
5. Add `spec.replicas: 1` (can scale up later).
6. Add `spec.selector.matchLabels.app: synergychat-api` (must match step 4's label).
7. Add `spec.template.metadata.labels.app: synergychat-api` (must also match — labels are how Kubernetes knows which pods belong to which deployments).
8. Add `spec.template.spec.containers` — a list of containers to deploy (a hyphen denotes a list item in YAML):
   - `name: synergychat-api`
   - `image: bootdotdev/synergychat-api:latest`

*(The course deliberately withholds the YAML "so you type it out," but provides the equivalent JSON:)*

```json
{
  "apiVersion": "apps/v1",
  "kind": "Deployment",
  "metadata": {
    "name": "synergychat-api",
    "labels": {
      "app": "synergychat-api"
    }
  },
  "spec": {
    "replicas": 1,
    "selector": {
      "matchLabels": {
        "app": "synergychat-api"
      }
    },
    "template": {
      "metadata": {
        "labels": {
          "app": "synergychat-api"
        }
      },
      "spec": {
        "containers": [
          {
            "name": "synergychat-api",
            "image": "bootdotdev/synergychat-api:latest"
          }
        ]
      }
    }
  }
}
```

> This repo's actual solution: [`api-deployment.yaml`](api-deployment.yaml)

**Create the Deployment**
```bash
kubectl apply -f api-deployment.yaml
```

Check all running pods — you should see pods for both the web and api services. However, the api pod likely isn't "ready" — it should be stuck in `CrashLoopBackOff`. We've created a thrashing pod!

```bash
kubectl proxy
```
Run and submit the CLI tests.

### L5: Thrashing Pods

One of the most common Kubernetes problems: Pods that keep crashing and restarting ("thrashing"), usually caused by one of:

- A recently introduced bug in the latest image version
- The application is misconfigured and can't start properly
- A dependency is misconfigured and the application can't start properly
- The application is trying to use too much memory and is killed by Kubernetes

**What Is "CrashLoopBackoff"?**

A pod status of `CrashLoopBackOff` means the container is crashing (exiting with error code 1). Because Kubernetes builds self-healing systems, it automatically restarts the container — but each time it crashes again, it waits longer between restarts. Hence "backoff".

To fix a thrashing pod, you need to find out why it's crashing (covered in the next chapter).

---

## CH4: ConfigMaps

### L1: Config Maps

There are several ways to manage environment variables in Kubernetes. One of the most common is **ConfigMaps** — they decouple configuration from container images, so you don't have to rebuild images every time a config value changes.

In a Dockerfile you might set:
```dockerfile
ENV PORT=3000
```
The trouble: everyone using that image is stuck with port 3000, and changing it means rebuilding the image.

**Assignment**

First, look at the crashing pod's logs to find the cause:
```bash
kubectl get pods
kubectl logs <pod-name>
```
You should see a specific environment variable is missing. Let's fix that.

Create `api-configmap.yaml`:
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: synergychat-api-configmap
data:
  API_PORT: "8080"
```

Apply it:
```bash
kubectl apply -f api-configmap.yaml
```

The config map isn't connected to the pod yet, so it should still be crashing — but let's validate the ConfigMap was created:
```bash
kubectl get configmaps
kubectl proxy
```
Run and submit the CLI tests.

### L2: Applying the Config Map

Now let's connect the config map to the deployment.

**Assignment**

In `api-deployment.yaml`, under the `containers` section, add to the first (and only) entry:

```yaml
env:
  - name: API_PORT
    valueFrom:
      configMapKeyRef:
        name: synergychat-api-configmap
        key: API_PORT
```

This sets `API_PORT` to the value of the `API_PORT` key in `synergychat-api-configmap`. (Reference the official docs if confused about structure.)

Apply the deployment. You should now see a new API pod that isn't crashing!

Forward the API pod's port 8080 locally:
```bash
kubectl port-forward <pod-name> 8080:8080
```
Confirm a 404 at the root:
```bash
curl http://localhost:8080
```
Run and submit the CLI tests.

### L3: Config Maps Are Insecure

ConfigMaps are great for innocent environment variables, like:
- Ports
- URLs of other services
- Feature flags
- Settings that change between environments (e.g. `DEBUG` mode)

However, they are **not cryptographically secure** — ConfigMaps aren't encrypted and can be accessed by anyone with cluster access.

For sensitive information, use **Kubernetes Secrets** or a third-party solution.

### L4: Crawler

One last application to deploy: the **crawler**. It continuously crawls Project Gutenberg and exposes the data it finds via a JSON API.

**Assignment — Add a New Config Map**

Copy `api-configmap.yaml` → `crawler-configmap.yaml`, and:
- Rename it `synergychat-crawler-configmap`.
- Remove `API_PORT`.
- Add new env vars:
  - `CRAWLER_PORT: "8080"`
  - `CRAWLER_KEYWORDS: love,hate,joy,sadness,anger,disgust,fear,surprise`

(It's fine that `CRAWLER_PORT` matches `API_PORT`'s value — different pods, pod-internal ports.)

Reference: [SynergyChat microservices on GitHub](https://github.com/bootdotdev) for more info about the crawler.

Deploy:
```bash
kubectl apply -f crawler-configmap.yaml
```

**Add a New Deployment**

Copy `api-deployment.yaml` → `crawler-deployment.yaml`, and:
- Update all `synergychat-api` references to `synergychat-crawler`.
- Update the image to `bootdotdev/synergychat-crawler:latest`.
- Update the environment variable references to match the new config map (see below).

For the api service, we used this to connect the config map:
```yaml
spec:
  containers:
    - image: bootdotdev/synergychat-api:latest
      name: synergychat-api
      env:
        - name: API_PORT
          valueFrom:
            configMapKeyRef:
              name: synergychat-api-configmap
              key: API_PORT
```

That gets verbose fast when listing many env vars individually:
```yaml
spec:
  containers:
    - image: bootdotdev/synergychat-api:latest
      name: synergychat-api
      env:
        - name: THING_ONE
          valueFrom:
            configMapKeyRef:
              name: synergychat-api-configmap
              key: THING_ONE
        - name: THING_TWO
          valueFrom:
            configMapKeyRef:
              name: synergychat-api-configmap
              key: THING_TWO
        - name: THING_THREE
          ...
```

Instead, use `envFrom` to reference the entire config map at once:
```yaml
envFrom:
  - configMapRef:
      name: synergychat-crawler-configmap
```
This injects all keys from `synergychat-crawler-configmap` as environment variables.

> This repo's actual solution: [`crawler-configmap.yaml`](crawler-configmap.yaml), [`crawler-deployment.yaml`](crawler-deployment.yaml)

Apply:
```bash
kubectl apply -f crawler-deployment.yaml
```

If the pod isn't ready, check logs for env-var-related errors, fix the config map/deployment, and reapply.

Once ready, forward its port:
```bash
kubectl port-forward <pod-name> 8080:8080
```
Run and submit the CLI tests.

---

## CH5: Services

### L1: Services

We've spun up pods and connected to them individually, but that's not useful for distributing real traffic across pods. That's where **Services** come in.

Services provide a stable endpoint for pods — an abstraction that load-balances traffic across a group of Pods. "Stable endpoint" means the service is always available at a given URL, even if a backing pod is destroyed and recreated.

*`[missing media: optional video]`*

**Assignment**

Add a service for the 3 `synergychat-web` pods (edit the deployment to 3 replicas if needed).

Create `web-service.yaml`:
- `apiVersion: v1`, `kind: Service`
- `metadata.name: web-service`
- `spec.selector.app`: (figure out what should be here — this is how the service knows which pods to route to)
- `spec.ports`: an array with one entry:
  - `protocol: TCP`
  - `port: 80` (the port the service listens on)
  - `targetPort: 8080` (the port the pods listen on)

This creates `web-service`, which:
- Listens on port 80 for incoming traffic
- Forwards traffic to pods listening on port 8080
- Continuously scans for pods matching the `app: synergychat-web` label selector and adds them to its pool

> This repo's actual solution: [`web-service.yaml`](web-service.yaml)

Create it:
```bash
kubectl apply -f web-service.yaml
```

Forward the service's port locally:
```bash
kubectl port-forward service/web-service 8080:80
```

`http://localhost:8080` should now load-balance across all 3 pods.

Run and submit the CLI tests while forwarding.

### L2: Service Types

```bash
kubectl get svc web-service -o yaml
```
(`svc` is shorthand for `service`.)

You should see:
```yaml
spec:
  clusterIP: 10.96.213.234
  ...
  type: ClusterIP
```

We never specified a type — `ClusterIP` is the default. The `clusterIP` is the internal Kubernetes-network IP the service is bound to (like pods, services get their own virtual IP).

Other service types:

| Type | Description |
|---|---|
| `NodePort` | Exposes the Service on each Node's IP at a static port |
| `LoadBalancer` | Creates an external load balancer in the current cloud environment (if supported, e.g. AWS/GCP/Azure) with a fixed external IP |
| `ExternalName` | Maps the Service to the contents of `externalName` (e.g. `api.foo.bar.example`) — configures cluster DNS to return a CNAME record; no proxying is set up |

Service types typically build on each other: a `NodePort` service is a `ClusterIP` service plus exposure on each node's IP at a static port (still has an internal cluster IP). A `LoadBalancer` service is a `NodePort` service plus an external cloud load balancer (still has cluster IP and node port). `ExternalName` is different — it's purely a DNS-level redirect, used to redirect traffic from one service to another.

**Which Type Should I Use?**

For microservices only accessed within the cluster, `ClusterIP` is your go-to. `NodePort`/`LoadBalancer` expose services to the outside world. `ExternalName` is mainly for DNS redirects (rarely used). More on external exposure in a later chapter.

### L3: API Service

The web service serves front-end assets (HTML/CSS/JS); the api service handles requests from the front-end and returns data.

Let's add a **NodePort** service to expose the api service externally.

**Assignment**

Copy `web-service.yaml` → `api-service.yaml`, and:
- Name it `api-service`
- Select pods via `app: synergychat-api`
- Add `type: NodePort` to `spec`
- Add `nodePort: 30080` to the first entry in `ports`

Reference: [NodePort docs](https://kubernetes.io/docs/concepts/services-networking/service/#type-nodeport).

> This repo's actual solution: [`api-service.yaml`](api-service.yaml)

Apply, then check:
```bash
kubectl get svc
kubectl proxy
```
Run and submit the CLI tests.

### L4: Crawler Service

Just as the api service needs to be reachable by the front-end (external client), the crawler service needs to be reachable by the api service (internal to the cluster only).

**Assignment**

Create `crawler-service`, targeting the proper crawler pods. It should be a default `ClusterIP` type (internal only). Keep other configs consistent with the other services.

> This repo's actual solution: [`crawler-service.yaml`](crawler-service.yaml)

```bash
kubectl proxy
```
Run and submit the CLI tests.

### L5: Change API Service

`NodePort`/`LoadBalancer` expose services externally, but in most cloud-based Kubernetes environments you'd actually use a **Gateway** object instead. Gateway not only exposes services externally but also lets you:
- Host multiple services on the same IP address
- Host multiple services on the same port (path-based routing)
- Terminate SSL
- Integrate directly with external DNS and load balancers

Since we'll set up a Gateway in the next chapter, there's no reason to expose the API service via `NodePort`. Switch it back to `ClusterIP`.

**Assignment**

```bash
kubectl proxy
```
Run and submit the CLI tests.

---

## CH6: Gateway

### L1: Gateway

A Gateway resource exposes services to the outside world and is common in production. From the docs:

> A Gateway describes an instance of traffic handling infrastructure. It defines a network endpoint that can be used for processing traffic, i.e. filtering, balancing, splitting, etc. for backends such as a Service. For example, a Gateway may represent a cloud load balancer or an in-cluster proxy server that is configured to accept HTTP traffic.

*`[missing media: Gateway architecture diagram — client → Gateway-managed load balancer → Gateway → Service]`*

In the diagram, the "client" can be anything outside k8s — a browser, a mobile app. The "Gateway-managed load balancer" lives outside the cluster and routes traffic through the Gateway to a service.

Gateway is the newer alternative to **Ingress**, which you might still see in production systems.

**Assignment**

The Gateway API is a spec with different implementations — we'll use **Envoy Gateway**:
```bash
kubectl apply --server-side -f https://github.com/envoyproxy/gateway/releases/download/v1.5.1/install.yaml
```

Create `app-gatewayclass.yaml` (a Gateway for the whole app, not just one service):
```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: GatewayClass
metadata:
  name: app-gatewayclass
spec:
  controllerName: gateway.envoyproxy.io/gatewayclass-controller
```

We need this because any Gateway must be associated with a GatewayClass, and `controllerName` must match the one created when installing Envoy Gateway.

Create the actual Gateway, `app-gateway.yaml`:
```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: app-gateway
spec:
  gatewayClassName: app-gatewayclass
  listeners:
    - name: http
      protocol: HTTP
      port: 80
```

Define routing rules via `HTTPRoute` resources. For the web service, `web-httproute.yaml`:
```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: web-httproute
spec:
  parentRefs:
    - name: app-gateway
  hostnames:
    - "synchat.internal"
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /
      backendRefs:
        - name: web-service
          port: 80
```

...and for the API service, `api-httproute.yaml`:
```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: api-httproute
spec:
  parentRefs:
    - name: app-gateway
  hostnames:
    - "synchatapi.internal"
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /
      backendRefs:
        - name: api-service
          port: 80
```

This routes traffic to `synchat.internal` → `web-service`, and traffic to `synchatapi.internal` → `api-service`.

> This repo's actual solution: [`app-gatewayclass.yaml`](app-gatewayclass.yaml), [`app-gateway.yaml`](app-gateway.yaml), [`web-httproute.yaml`](web-httproute.yaml), [`api-httproute.yaml`](api-httproute.yaml)

Apply everything, then:
```bash
kubectl proxy
```
Run and submit the CLI tests.

### L2: DNS

Now that the Gateway routes `synchat.internal` → web-service and `synchatapi.internal` → api-service, we need our local machine to resolve those domains to the Gateway load balancer. (We won't set up global DNS — just local resolution.)

**Assignment**

`/etc/hosts` resolves domain names to IP addresses locally. Get the Gateway IP:
```bash
kubectl get gateway app-gateway -o custom-columns="IP:.status.addresses[0].value" --no-headers
```

If it prints `<none>`, open a second terminal:
```bash
minikube tunnel -c
```
Then re-run the `kubectl get gateway` command.

Open `/etc/hosts` and add:
```
<gateway-ip>        synchat.internal
<gateway-ip>        synchatapi.internal
```
(Replace `<gateway-ip>`; you'll likely need your password to save.)

Verify:
```bash
ping synchat.internal
```
Expect:
```
PING synchat.internal (<gateway-ip>): 56 data bytes
64 bytes from <gateway-ip>: icmp_seq=0 ttl=64 time=0.104 ms
64 bytes from <gateway-ip>: icmp_seq=1 ttl=64 time=0.105 ms
64 bytes from <gateway-ip>: icmp_seq=2 ttl=64 time=0.150 ms
...
```
Kill with `Ctrl+C`. If you get "cannot resolve host," something's wrong — also ping `synchatapi.internal`. If ping resolves the IP but gets no response, try `curl http://synchat.internal` instead (some environments block ICMP).

**WSL:** also add the same entries to the Windows hosts file, `C:\Windows\System32\drivers\etc\hosts` (WSL path: `/mnt/c/Windows/System32/drivers/etc/hosts`). Run your terminal as administrator.

**Linux:** if the Gateway IP changes later, update `/etc/hosts` to match.

### L3: Tunnel

In production, once a Gateway is configured and your domain points to it, you can access the app from anywhere. But we're on Minikube, running in an isolated local VM.

Minikube has a command to forward the Gateway to your local machine.

**Assignment**

If you started a tunnel in the previous lesson, keep it open. Otherwise (may need your password):
```bash
minikube tunnel -c
```
Keep this open in a separate terminal for the rest of the course.

The tunnel exposes the Gateway controller's load balancer at the Gateway IP mapped to `synchat.internal` / `synchatapi.internal`.

While the tunnel is open, visit `http://synchat.internal` — you should see the web app! The JSON API should be at `http://synchatapi.internal` (root returns 404, `/healthz` returns 200).

**Linux/Windows (WSL):** if the tunnel doesn't bind correctly, try:
```bash
minikube tunnel --bind-address="127.0.0.1" -c
```

### L4: Gateway Types

All our resources so far had:
```yaml
apiVersion: v1
```
That's the standard `v1` API group for core Kubernetes resources.

Gateway isn't core — it's an extension:
```yaml
apiVersion: gateway.networking.k8s.io/v1
```
Think of `networking.k8s.io` as a "core extension" — not third-party (it's on k8s.io), but not part of the core Kubernetes API either.

**Annotations**

The core Kubernetes API is intentionally small. Rather than adding fields for every possible use case, Kubernetes lets you add arbitrary **annotations**, which various extensions read and act on.

For example, the Boot.dev Kubernetes cluster uses a GCP-specific Gateway extension. This annotation tells the controller which SSL certificate to use:
```yaml
annotations:
  networking.gke.io/certmap: certmap-name-here
```

In most production deployments, you'll use annotations specific to your cloud provider — each has its own products, so you follow that provider's docs for Gateway setup.

### L5: Chat

Now that everything is accessible via Gateway (while the tunnel is open), let's connect the front-end to the API.

**Assignment**

Create a new ConfigMap for the web service with two new env vars:
- `WEB_PORT: 8080` (already the default, now explicit)
- `API_URL: http://synchatapi.internal`

Update the web deployment to use the new ConfigMap.

> This repo's actual solution: [`web-configmap.yaml`](web-configmap.yaml), [`web-deployment.yaml`](web-deployment.yaml)

Once applied, open `http://synchat.internal` — the chat interface should work (note: `synchat`, not `synchatapi`).

Enter a username and message, and send it! The webpage now sends messages via `fetch` to the api service, which saves them in memory.

To confirm:
1. Create a few messages as different users.
2. Refresh the page — messages persist (saved in server memory).
3. Delete the api pod.
4. Once k8s replaces it, refresh again.

Answer the question on the right when done.

---

## CH7: Storage

### L1: Storage in Kubernetes

By default, containers in pods have access to the filesystem, but there are big limitations, as we're about to find out.

**Assignment**

The api application can be configured to save its data (messages) to a file on the filesystem, so messages survive a restart.

Update the api service's ConfigMap:
```
API_DB_FILEPATH: /var/lib/synergychat/api/db.json
```
Update the api deployment to use the new value.

Check the new pod's logs (`kubectl logs <podname>`) — you should see a message saying the filesystem will be used for the database.

Test persistent storage:
1. Open `http://synchat.internal`.
2. Create a few messages as different users.
3. Refresh — messages persist (in server memory).
4. Delete the api pod.
5. Once k8s replaces it, refresh again.

Surprise — the messages are gone! Why? Because in Kubernetes **the filesystem is ephemeral**: when a pod is deleted, its filesystem is deleted with it.

This reflects the Kubernetes/container philosophy: a new instance should always be a blank slate, making reproduction and debugging much easier — no messy state to worry about.

So how do we get persistent storage? Covered next.

### L2: Ephemeral Volumes

On-disk files in a container are ephemeral, as we just saw — a problem for apps that need long-lived data across restarts (e.g. database user data).

The Kubernetes **volume** abstraction solves two problems:
- Data persistence
- Data sharing across containers

There are many types of volumes; some are also ephemeral (just like a container's default filesystem). The primary reason for an ephemeral volume is sharing data between containers **in the same pod**.

**Assignment**

Back to the crawler service, which crawls Project Gutenberg and exposes findings via a JSON API (used by chat's slash commands).

The crawler is slow by default — one book every 30 seconds per instance. Check:
```bash
kubectl logs <crawler-podname>
```
You should see timestamped progress logs.

We can speed it up with more concurrent crawlers, but each currently stores data in memory — we need all pods to share the same data.

**Update the crawler deployment to use a shared volume, and scale up containers in the pod:**

Add a `volumes` section to `spec.template.spec`:
```yaml
volumes:
  - name: cache-volume
    emptyDir: {}
```

Add a `volumeMounts` section to the container entry, mounted at `/cache`:
```yaml
volumeMounts:
  - name: cache-volume
    mountPath: /cache
```

Duplicate the first entry in `containers` twice (3 total), naming them:
- `synergychat-crawler-1`
- `synergychat-crawler-2`
- `synergychat-crawler-3`

Now all containers in the pod share the volume at `/cache` — an empty directory the crawler uses to store data.

Add `CRAWLER_DB_PATH` to the crawler's ConfigMap, set to `/cache/db` (the crawler stores data in a `db` directory inside the volume).

> When you apply this next step, your pods will crash — that's expected, we'll fix it.

Apply the new ConfigMap and Deployment, then check pod status:
```bash
kubectl get pod
```
Only 1/3 containers should be ready. Get logs for all 3:
```bash
kubectl logs <podname> --all-containers
```
You should see:
```
listen tcp :8080: bind: address already in use
```
Because pods share a network namespace, containers can't all bind to the same port. Band-aid fix: bind each container to a different port. Only 8080 will be exposed via the service (we can add redundancy later).

Add to the crawler's ConfigMap:
```
CRAWLER_PORT_2: 8081
CRAWLER_PORT_3: 8082
```

Update the crawler deployment: for the second and third containers, map `CRAWLER_PORT_2 → CRAWLER_PORT` and `CRAWLER_PORT_3 → CRAWLER_PORT` respectively (the Docker image expects a variable literally named `CRAWLER_PORT`). This means using `env:` instead of `envFrom:` for containers 2 and 3 — a bit tedious. Keep `CRAWLER_KEYWORDS` and `CRAWLER_DB_PATH` exposed for all containers.

> This repo's actual solution: [`crawler-deployment.yaml`](crawler-deployment.yaml), [`crawler-configmap.yaml`](crawler-configmap.yaml)

Apply, then check:
```bash
kubectl get pods
```
All three containers should be ready, each on a different port, only the first exposed via the service.

```bash
kubectl proxy
```
Run and submit the CLI tests.

### L3: Containers in Pods

```bash
kubectl get pods
```
Example output:
```
synergychat-api-6c7944b5c4-rp2k4      1/1     Running   0          160m
synergychat-crawler-cd4947995-ftqg4   3/3     Running   0          151m
synergychat-web-846d86c444-2m6x7      1/1     Running   0          21h
synergychat-web-846d86c444-gxztt      1/1     Running   0          21h
synergychat-web-846d86c444-s88rz      1/1     Running   0          21h
```

While most pods run a single container, multiple containers *can* run in a single pod — useful when containers need to share resources. In other words, you can scale up either at the **container level** or the **pod level**.

### L4: Persistence

All volumes we've used so far are **ephemeral** — deleted along with the pod. Fine for some use cases, but most CRUD apps need data to persist even after a pod is deleted.

Pods can be deleted for several reasons, not just an explicit `kubectl delete`:
- The node they're running on could fail
- A new image version was published
- A new node was added and the pod was rescheduled

In all these cases, we want our data to remain available — **persistent volumes** solve this.

**Persistent Volumes (PV)**

Rather than adding a volume directly to a deployment, a PV is a cluster-level resource created separately, then attached to a pod — similar to a ConfigMap in that way.

PVs can be created:
- **Statically** — manually by a cluster admin
- **Dynamically** — automatically when a pod requests a volume that doesn't exist yet

Generally (especially cloud-native), prefer dynamic PVs — less work, more flexible.

**Persistent Volume Claims (PVC)**

A PVC is a *request* for a persistent volume. With dynamic provisioning, a PVC automatically creates a matching PV if one doesn't already exist. The PVC then attaches to a pod, just like a volume would.

**Assignment**

Create `api-pvc.yaml`:
```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: xxx
spec:
  accessModes:
    - xxx
  resources:
    requests:
      storage: xxx
```

Fill in:
- `metadata.name: synergychat-api-pvc`
- `spec.accessModes`: array with one entry, `ReadWriteOnce`
- `spec.resources.requests.storage: 1Gi`

This creates `synergychat-api-pvc`, readable/writable by multiple pods concurrently, requesting 1GB of storage.

> This repo's actual solution: [`api-pvc.yaml`](api-pvc.yaml)

Apply it, then:
```bash
kubectl get pvc
kubectl get pv
```
A new PV should have been created automatically!

Delete the PVC:
```bash
kubectl delete pvc <pvc-name>
```
Confirm both are gone:
```bash
kubectl get pvc
kubectl get pv
```
Recreate the PVC — dynamic provisioning is awesome!

```bash
kubectl proxy
```
Run and submit the CLI tests.

### L5: Attach Persistence

So far we've only created an empty PV. Let's get the api application to use it.

**Assignment**

Using the crawler deployment and docs as reference, add a new volume in `api-deployment.yaml` referencing the PVC:
```yaml
volumes:
  - name: synergychat-api-volume
    persistentVolumeClaim:
      claimName: synergychat-api-pvc
```

Mount it under `/persist`:
```yaml
volumeMounts:
  - name: synergychat-api-volume
    mountPath: /persist
```

Update `API_DB_FILEPATH` to use the new mount path: `/persist/db.json`

> This repo's actual solution: [`api-deployment.yaml`](api-deployment.yaml), [`api-configmap.yaml`](api-configmap.yaml)

Apply, then confirm pods are healthy:
```bash
kubectl get pods
```

With your tunnel running (`minikube tunnel -c`), open `http://synchat.internal/`:
1. Send some messages.
2. Delete the api pod.
3. Once the new pod is running, refresh — messages should still be there. If so, persistent storage works!

### L6: Databases

Now that you know about volumes, you might think: "I'll host my CRUD app on Kubernetes and use a volume for my PostgreSQL data!"

Possible — but often not the best idea. For example, the Boot.dev system that powers this website has:
- A web application (currently served by Cloudflare — could be a k8s deployment)
- Several backend microservices on Kubernetes (Google Cloud): the main JSON CRUD API, a Discord bot, a service that compiles student Go code to WASM, etc.
- A **managed** PostgreSQL database, hosted by Cloud SQL (GCP)

Why? Kubernetes isn't always the simplest way to get a job done. Hosting Postgres on k8s would require a lot of extra work: create a persistent volume, handle Postgres version updates, set resource limits, set up automated backups. For that reason, a managed service like Cloud SQL or RDS is typically preferred for SQL databases — with exceptions.

**When Would You Use a Database on Kubernetes?**

Used in the past for non-mission-critical deployments — e.g. Grafana and Prometheus, which both have out-of-the-box support for in-cluster databases. Backups and automatic upgrades mattered less for that telemetry data, and the dataset was small and static — a good fit.

---

## CH8: Namespaces

### L1: Namespaces

To quote the Zen of Python:

> Namespaces are one honking great idea — let's do more of those!

Namespaces isolate cluster resources into groups — a bit like directories on your computer, but containing Kubernetes objects instead of files. Every resource in Kubernetes has a name, e.g.:
- `synergychat-api-configmap`
- `api-service`
- `api-deployment`
- `web-deployment`
- ...

A name can only be used once — it's a unique identifier, which is how `kubectl apply` knows whether to create or update a resource. Namespaces let you reuse the same name for different resources, as long as they're in different namespaces.

```bash
kubectl get namespaces
# or the shorter version:
kubectl get ns
```

### L2: Moving Namespaces

We've been working in the `default` namespace. With `kubectl`, specify a namespace via `--namespace` or `-n`; omit it and `default` is used.

```
wagslane@MacBook-Pro courses % kubectl get pod
NAME                                  READY   STATUS    RESTARTS   AGE
synergychat-api-646c6fd585-dk5db      1/1     Running   0          28m
synergychat-crawler-cd4947995-tcrkn   3/3     Running   0          39m
synergychat-web-846d86c444-d9c8q      1/1     Running   0          28m
synergychat-web-846d86c444-sk6n4      1/1     Running   0          28m
synergychat-web-846d86c444-w2pqg      1/1     Running   0          28m
```

vs.

```
wagslane@MacBook-Pro courses % kubectl -n kube-system get pod
NAME                               READY   STATUS    RESTARTS     AGE
coredns-5d78c9869d-jwcbr           1/1     Running   0            4d
etcd-minikube                      1/1     Running   0            4d
kube-apiserver-minikube            1/1     Running   0            4d
kube-controller-manager-minikube   1/1     Running   0            4d
kube-proxy-j2ssm                   1/1     Running   0            4d
kube-scheduler-minikube            1/1     Running   0            4d
storage-provisioner                1/1     Running   1 (4d ago)   4d
```

`kube-system` is where core Kubernetes components live — created automatically on install. Don't mess with it.

**Making a New Namespace**

Small clusters can get away with just `default`. Larger clusters, especially with many teams, benefit from namespaces for organization.

For learning purposes, assume a separate team owns the crawler service and wants its own namespace.

**Assignment**

```bash
kubectl create ns crawler
kubectl get ns
```

Add `namespace: crawler` to the `metadata` section of each crawler resource and apply. Interestingly, they'll show as "created," not "updated" — because they're now in a new namespace, and a resource's unique identifier is the combination of name **and** namespace.

Confirm they're redeployed in the `crawler` namespace:
```bash
kubectl -n crawler get pods
kubectl -n crawler get svc
kubectl -n crawler get configmaps
```

Delete the old resources in `default`:
```bash
kubectl delete deployment <deployment-name>
kubectl delete service <service-name>
kubectl delete configmap <configmap-name>
```

```bash
kubectl proxy
```
Run and submit the CLI tests.

### L3: Intra-Cluster DNS

The SynergyChat front-end talks to the api application via an external Gateway:

```
http://synchatapi.internal -> Gateway -> service -> pod
```

Now let's connect crawler and api. The api needs to make HTTP requests directly to the crawler to power the `/stats` slash command:

```
front-end -> api -> crawler
```

This api↔crawler traffic is strictly internal — no external domain or Gateway needed. Simpler, faster, more secure.

**Slash Command**

With the tunnel open (`minikube tunnel -c`), open `http://synchat.internal/` and post `/stats` as a message. You should see:
```
crawler-bot: Crawler worker not configured
```
Because the api doesn't know how to talk to the crawler yet.

**DNS**

Kubernetes automatically creates DNS entries for each service, in the format:
```
<service-name>.<namespace>.svc.cluster.local
```

**Assignment**

Update the api application's ConfigMap and Deployment to add `CRAWLER_BASE_URL`:
```
http://<service-name>.<namespace>.svc.cluster.local
```
If it doesn't connect, you may need the port:
```
http://<service-name>.<namespace>.svc.cluster.local:80
```
Replace `<service-name>` and `<namespace>` with the crawler service's values.

Apply, restart the pod, post `/stats` again, and answer the question on the right.

**Solution Files** *(as provided in the original course)*:

`api-configmap.yaml`:
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: synergychat-api-configmap
data:
  API_PORT: "8080"
  API_DB_FILEPATH: "/persist/db.json"
  CRAWLER_BASE_URL: "http://crawler-service.crawler.svc.cluster.local"
```

`api-deployment.yaml`:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: synergychat-api
  name: synergychat-api
spec:
  replicas: 1
  selector:
    matchLabels:
      app: synergychat-api
  template:
    metadata:
      labels:
        app: synergychat-api
    spec:
      volumes:
        - name: synergychat-api-volume
          persistentVolumeClaim:
            claimName: synergychat-api-pvc
      containers:
        - image: bootdotdev/synergychat-api:latest
          name: synergychat-api
          env:
            - name: API_PORT
              valueFrom:
                configMapKeyRef:
                  name: synergychat-api-configmap
                  key: API_PORT
            - name: API_DB_FILEPATH
              valueFrom:
                configMapKeyRef:
                  name: synergychat-api-configmap
                  key: API_DB_FILEPATH
            - name: CRAWLER_BASE_URL
              valueFrom:
                configMapKeyRef:
                  name: synergychat-api-configmap
                  key: CRAWLER_BASE_URL
          volumeMounts:
            - name: synergychat-api-volume
              mountPath: /persist
```

### L4: Namespace and Routing Review

Namespaces separate resources into logical groups, and they also affect internal DNS.

At Boot.dev, all production backend services live in a namespace (say, `backend`). Every `kubectl` command needs the namespace specified:
```bash
kubectl -n backend get pods
```

**Internal Routing**

Kubernetes automatically creates DNS entries for each service:
```
<service-name>.<namespace>.svc.cluster.local
```

In practice, `.svc.cluster.local` isn't needed in most scenarios — `http://<service-name>.<namespace>` works for api→crawler communication. Within the *same* namespace, you can even just use `http://<service-name>`. (That wouldn't work for us here since the crawler is in its own namespace.)

**Internal Is Better Than External**

Unless a service genuinely needs to be public, keep it internal:
- Faster (assuming nodes are physically close)
- No public DNS required
- More secure — runs on an internal network (often doesn't even need HTTPS)

SynergyChat's architecture is a good example: we expose a single JSON API externally, and if the pod handling those requests lacks the info it needs locally, it makes internal HTTP requests to other services.

---

## CH9: Scaling

### L1: Top

We've seen pod logs, but sometimes that's not enough for debugging — we also want to know the resources a pod is using.

Enable the metrics-server addon:
```bash
minikube addons enable metrics-server
```

Check `kube-system`:
```bash
kubectl -n kube-system get pod
```
You should see a new `metrics-server` pod — may take a couple minutes to start. Once ready:
```bash
kubectl top pod
```
Example:
```
NAME                               CPU(cores)   MEMORY(bytes)
synergychat-api-76b796b58d-x5wpk   1m           14Mi
synergychat-web-846d86c444-d9c8q   1m           15Mi
synergychat-web-846d86c444-sk6n4   1m           15Mi
synergychat-web-846d86c444-w2pqg   1m           15Mi
```
`kubectl top` (like unix `top`) shows resource usage per pod — here, about 1 milliCPU and 15MB memory each.

```bash
kubectl proxy
```
Run and submit the CLI tests.

### L2: Vertical and Horizontal Scaling

Two ways to scale an application:

**Vertical scaling** — increase resources for existing instances. E.g. a web server handling ~1000 req/s using 0.5 CPU core and 1GB RAM could scale to 2000 req/s by doubling to 1 CPU core and 2GB RAM. Works until it doesn't — you're capped by your node's max hardware.

**Horizontal scaling** — increase the *number* of instances (pods) instead. Pods can be distributed across nodes, so you scale until you run out of nodes. In a system like Kubernetes, horizontal scaling is generally preferred over vertical.

### L3: Resource Limits

None of our deployments have resource limits — fine with low traffic, but in production you'd want to prevent a pod from hogging all CPU/RAM on its node and suffocating other pods.

**Setting Limits**

```yaml
spec:
  containers:
    - name: <container-name>
      image: <image-name>
      resources:
        limits:
          memory: <max-memory>
          cpu: <max-cpu>
```

Memory uses `Ki`, `Mi`, `Gi` suffixes (kibibytes/mebibytes/gibibytes) — e.g. `512Mi`. CPU is measured in cores, with the `m` suffix for millicores — e.g. `500m` = 0.5 cores.

**Assignment**

`bootdotdev/synergychat-testcpu:latest` is a custom image that simply consumes as much CPU as it can.

Create `testcpu-deployment.yaml`:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: synergychat-testcpu
  name: synergychat-testcpu
spec:
  replicas: 1
  selector:
    matchLabels:
      app: synergychat-testcpu
  template:
    metadata:
      labels:
        app: synergychat-testcpu
    spec:
      containers:
        - image: bootdotdev/synergychat-testcpu:latest
          name: synergychat-testcpu
```

Add a CPU limit of `50m`.

Apply, then confirm:
```bash
kubectl get pod
kubectl top pod
```
The pod should use about 50 millicores — Kubernetes throttles it there.

```bash
kubectl proxy
```
Run and submit the CLI tests.

**Solution Files** *(as provided in the original course)*:

`testcpu-deployment.yaml`:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: synergychat-testcpu
  name: synergychat-testcpu
spec:
  replicas: 1
  selector:
    matchLabels:
      app: synergychat-testcpu
  template:
    metadata:
      labels:
        app: synergychat-testcpu
    spec:
      containers:
        - image: bootdotdev/synergychat-testcpu:latest
          name: synergychat-testcpu
          resources:
            limits:
              cpu: 50m
```

> This repo's actual solution: [`testcpu-deployment.yaml`](testcpu-deployment.yaml)

### L4: Limits - RAM

Now let's throttle RAM.

Create `testram-deployment.yaml`:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: synergychat-testram
  name: synergychat-testram
spec:
  replicas: 1
  selector:
    matchLabels:
      app: synergychat-testram
  template:
    metadata:
      labels:
        app: synergychat-testram
    spec:
      containers:
        - image: bootdotdev/synergychat-testram:latest
          name: synergychat-testram
```

Add a memory limit of `256Mi` using the same `resources.limits` syntax as before.

Also create `testram-configmap.yaml`, named `synergychat-testram-configmap`, with one env var:
```
MEGABYTES: "200"
```
This tells the app to allocate 200MB of memory. Update the deployment to use the config map, then apply both.

```bash
kubectl get pods
```
After a minute:
```bash
kubectl top pods
```
Memory usage should be a bit over 200MB, but under 256MB.

**Solution Files** *(as provided in the original course)*:

`testram-configmap.yaml`:
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: synergychat-testram-configmap
data:
  MEGABYTES: "200"
```

`testram-deployment.yaml`:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: synergychat-testram
  name: synergychat-testram
spec:
  replicas: 1
  selector:
    matchLabels:
      app: synergychat-testram
  template:
    metadata:
      labels:
        app: synergychat-testram
    spec:
      containers:
        - image: bootdotdev/synergychat-testram:latest
          name: synergychat-testram
          resources:
            limits:
              memory: 256Mi
          envFrom:
            - configMapRef:
                name: synergychat-testram-configmap
```

> This repo's actual solution: [`testram-configmap.yaml`](testram-configmap.yaml), [`testram-deployment.yaml`](testram-deployment.yaml)

### L5: Breaking the Limits

With `testcpu`, we never "told" the application how much CPU to use — apps generally don't know how much CPU they *should* use; they just go as fast as possible.

Memory is different — apps allocate memory based on various factors. While CPU can be throttled ("go slower"), if an app runs out of memory, it **crashes**.

Let's test it: update `MEGABYTES` for testram to `500` and apply.

Delete the testram pod so the new env var takes effect — the pod should crash. Check:
```bash
kubectl get pods
kubectl describe pod <pod-name>
```
Look for a section like:
```
Containers:
  synergychat-testram:
    Container ID:   docker://453facc1515e05ec553ad755c6a0edffd3e67b62c14b4ddb328cc0f8d5c67250
    Image:          bootdotdev/synergychat-testram:latest
    Image ID:       docker-pullable://bootdotdev/synergychat-testram@sha256:a127779899f29d7b2e1fc80ed75e001eaed8e7cec0985707a802319fcdd9bec1
    Port:           <none>
    Host Port:      <none>
    State:          Waiting
      Reason:       CrashLoopBackOff
    Last State:     Terminated
      Reason:       XXX
```
Answer the question about the crash reason.

### L6: Fix the Limits

To avoid hogging your machine's resources (or a permanently crashing pod), reduce testram's memory usage.

Set `MEGABYTES` to `10`, apply, and delete the pod so the change takes effect.

Use `get pods` and `top pods` to confirm the pod is healthy and using around 10MB of memory.

### L7: Horizontal Pod Autoscaling (HPA)

A **Horizontal Pod Autoscaler** automatically scales the number of Pods in a Deployment based on observed CPU utilization (or other custom metrics). Commonly: start with a low pod count, scale up automatically as CPU usage increases.

**Assignment**

First, delete the `replicas: 1` line from the `synergychat-testcpu` deployment — this lets the autoscaler have full control.

Create `testcpu-hpa.yaml`:
```yaml
apiVersion: autoscaling/v1
kind: HorizontalPodAutoscaler
metadata:
  name: testcpu-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: x
  minReplicas: x
  maxReplicas: x
  targetCPUUtilizationPercentage: x
```

Set:
- `name`: the `synergychat-testcpu` deployment name
- `minReplicas: 1`
- `maxReplicas: 4`
- `targetCPUUtilizationPercentage: 50`

This HPA monitors CPU usage of `synergychat-testcpu` pods, aiming for ~50% average CPU. As usage rises, it adds pods; as it falls, it removes them. (See the [algorithm docs](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/#algorithm-details) if interested.)

> This repo's actual solution: [`testcpu-hpa.yaml`](testcpu-hpa.yaml)

Apply, then watch scaling:
```bash
kubectl get pods
kubectl top pods
```
An HPA is just another resource — you can also run `kubectl get hpa`.

> If `kubectl get hpa` shows `<unknown>` for CPU after a reboot, make sure your local cluster and metrics server are running again before debugging the YAML.

### L8: HPA - Web

Now let's see what happens with an app that doesn't use much CPU.

**Assignment**

Delete the `replicas: 3` line from the web deployment — full control to the autoscaler.

Copy `testcpu-hpa.yaml` → `web-hpa.yaml`. Update:
- `name: web-hpa`
- Target the "web" deployment
- Keep the scaling values the same

> This repo's actual solution: [`web-hpa.yaml`](web-hpa.yaml)

Apply, then watch for scaling:
```bash
kubectl get pods
kubectl top pods
```

### L9: HPA Fix

Let's stop `testcpu` from eating a big chunk of your machine's resources.

Set its resource limit to `cpu: 10m`, and update the HPA's max replicas to `1`. Apply and watch the pod count scale down.

---

## CH10: Nodes

### L1: Nodes

In production, you'll have multiple nodes in your cluster — here we've used a single-node Minikube cluster. The nice thing about Kubernetes: almost everything is abstracted away from the underlying infrastructure via the `kubectl` CLI. All commands used locally work the same way on a production cluster.

**Ways to Deploy to Production**

- GKE (Google Kubernetes Engine) / Autopilot
- EKS (Amazon Elastic Kubernetes Service)
- AKS (Azure Kubernetes Service)
- Manual deployment

**GKE, EKS, AKS**

Managed Kubernetes services from the big 3 cloud providers — all fairly similar, though GKE is generally considered the most feature-rich, with a notable Autopilot mode that removes node management entirely.

The nice thing about managed offerings: they can handle node-level autoscaling, automatically adding/removing nodes based on cluster load.

**Manual**

You can set up a cluster manually — e.g. a cloud engineering team with custom scripts configuring a cluster on top of standard EC2 instances, plus custom autoscaling scripts (or on physical machines). More popular before managed services existed, but still viable if you want more control.

### L2: Node Types

Broadly, two types of machines in a production Kubernetes cluster:
- **Control Plane**
- **Worker Nodes**

*`[missing media: control plane / worker node diagram]`*

The control plane manages the cluster — home to the API server, scheduler, and controller manager. (Formerly called "master nodes," now deprecated terminology.)

"Node" used in isolation usually refers to worker nodes. On GKE:
```bash
kubectl get nodes
```
```
NAME                                       STATUS   ROLES    AGE     VERSION
gk3-kube-prod-nap-1cmjprlt-92e1dc91-jmi8   Ready    <none>   5d21h   v1.25.12-gke.500
gk3-kube-prod-nap-1cmjprlt-dfe4d6de-cq0k   Ready    <none>   5d21h   v1.25.12-gke.500
```
These are worker nodes — the machines actually running containers. The control plane is fully managed by GKE. That's usually fine — as cluster load increases, you're mostly concerned with scaling worker nodes and keeping them healthy. The control plane is fairly static.

### L3: Resource Requests

Beyond resource *limits*, there's another key concept: **resource requests**.

- A **resource request** is the amount of a resource a pod requests from its node.
- A **resource limit** is the maximum a pod is allowed to consume before being throttled or killed.

**Why Do We Need Requests?**

Say we have 2 nodes:

| Node | RAM |
|---|---|
| Node 1 | 8GB |
| Node 2 | 8GB |

And 4 pods:

| Pod | Node | RAM |
|---|---|---|
| Pod 1 | Node 1 | 3GB |
| Pod 2 | Node 1 | 3GB |
| Pod 3 | Node 2 | 3GB |
| Pod 4 | Node 2 | 3GB |

Valid — only 6/8GB used per node. But even though each node shows 2GB free, adding another pod that ends up needing more than 2GB (like a likely 3GB) will crash it.

Resource requests solve this: if we set a 3GB request, Kubernetes knows each pod needs 3GB to run. Scheduling a new pod with that request either fails gracefully (not enough resources) or lands on a node with at least 3GB available.

**Assignment**

Set an absurdly high resource request on `synergychat-testram` — the course used 40GB:
```yaml
resources:
  limits:
    memory: 40000Mi
  requests:
    memory: 40000Mi
```

Apply, then check:
```bash
kubectl get pods
```
The pod should be `Pending`. (If it actually schedules... you have more money to spend on hardware than the course author. Go even higher!)

Once `Pending`, inspect the Events section:
```bash
kubectl describe pod <pod-name>
```

```bash
kubectl proxy
```
Run and submit the CLI tests.

### L4: Requests

One of the most important things to get right with pod autoscalers: resource requests and limits. Get them wrong, and pods crash or the autoscaler over-scales.

**Rule of thumb:**

| Setting | Guideline |
|---|---|
| Memory requests | ~10% higher than average memory usage |
| CPU requests | ~50% of average CPU usage |
| Memory limits | ~100% higher than average memory usage |
| CPU limits | ~100% higher than average CPU usage |

**Why these numbers?**

- **Memory is scarier.** Run out of CPU, and pods just slow down. Run out of memory, and pods crash. So memory requests need a bigger buffer than CPU requests.
- **Limits are for protection.** They should only kick in when a pod is misbehaving — a safety net. Constantly-hit limits mean you should increase them or fix the app's resource usage. Limits should generally be set higher than requests.
- **Requests are for scheduling.** Since requests drive scheduling decisions, they need to be high enough that a scheduled pod actually has the resources it needs — but not so high that resources go to waste. Requests set too high can make k8s think it lacks capacity, even when it doesn't.

**It all depends!** These are just rules of thumb — at the end of the day, understand your specific applications and what resources they actually need. The right numbers for your app might differ drastically from these suggestions.
