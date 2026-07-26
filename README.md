# Learn Kubernetes – Boot.dev

This repository contains my completed work for the **Boot.dev course: _Learn Kubernetes_**.

The goal of this course was to build a solid, practical understanding of Kubernetes by deploying a multi-service application (“SynergyChat”) and progressively adding real-world infrastructure features such as services, gateways, configuration, storage, scaling, and namespaces.

All assignments were completed locally using **Minikube**.

📚 For the full, lesson-by-lesson course notes (with explanations, commands, and YAML snippets), see [COURSE-NOTES.md](COURSE-NOTES.md).

---

## 🧠 What I Learned

By completing this course, I gained hands-on experience with:

- Kubernetes core concepts: **Pods, Deployments, ReplicaSets**
- Declarative infrastructure using **YAML**
- **ConfigMaps** for environment configuration
- **Services** (ClusterIP, NodePort) and internal DNS
- **Gateway API (Envoy Gateway)** for production-style ingress
- **Namespaces** for logical isolation
- **Ephemeral vs Persistent storage**
  - Volumes
  - PersistentVolumeClaims (PVCs)
- **Resource requests & limits**
- **Horizontal Pod Autoscaling (HPA)**
- Observability using `kubectl logs`, `kubectl describe`, and `kubectl top`
- The difference between **local dev workflows** (port-forward, proxy, tunnel) and **production Kubernetes architectures**

---

## 🏗️ Architecture Overview

The SynergyChat system consists of multiple services:

- **Web frontend**  
  Serves HTML/CSS/JS and communicates with the API
- **API service**  
  Handles chat messages and business logic
- **Crawler service**  
  Background workers that crawl data and expose it internally
- **Gateway (Envoy)**  
  Routes external HTTP traffic to services
- **Persistent storage**  
  Used by the API to survive pod restarts

All services communicate internally via Kubernetes DNS, and external access is handled via the Gateway API.

---

## 📁 Repository Structure

Each file in this repository represents a Kubernetes resource created during the course:

### Deployments
- `web-deployment.yaml`
- `api-deployment.yaml`
- `crawler-deployment.yaml`
- `testcpu-deployment.yaml`
- `testram-deployment.yaml`

### Services
- `web-service.yaml`
- `api-service.yaml`
- `crawler-service.yaml`

### ConfigMaps
- `web-configmap.yaml`
- `api-configmap.yaml`
- `crawler-configmap.yaml`
- `testram-configmap.yaml`

### Gateway & Routing
- `app-gatewayclass.yaml`
- `app-gateway.yaml`
- `web-httproute.yaml`
- `api-httproute.yaml`

### Storage
- `api-pvc.yaml`

### Autoscaling
- `testcpu-hpa.yaml`
- `web-hpa.yaml`

---

## 📋 Prerequisites

Before running this project locally, you need:

- **Minikube** (v1.30+)
- **kubectl** (v1.27+)
- **Docker** or another container runtime
- **Linux/macOS** with sudo access (for `/etc/hosts` modification and tunnel)

---

## 🚀 How to Run Locally (High Level)

> This repo assumes Minikube and kubectl are already installed.

1. Start Minikube:
   ```bash
   minikube start
   ```

2. Apply the Kubernetes resources:

   ```bash
   kubectl apply -f .
   ```

3. Start the Minikube tunnel (required for Gateway access):

   ```bash
   minikube tunnel -c
   ```

4. Get the Gateway IP and add it to `/etc/hosts` (or the Windows hosts file, for WSL):

   ```bash
   kubectl get gateway app-gateway -o custom-columns="IP:.status.addresses[0].value" --no-headers
   ```

   ```
   <gateway-ip> synchat.internal
   <gateway-ip> synchatapi.internal
   ```

   (This is typically `127.0.0.1` when using `minikube tunnel --bind-address="127.0.0.1"`, but check the actual value first.)

5. Access the application:

   * Web UI: [http://synchat.internal](http://synchat.internal)
   * API: [http://synchatapi.internal](http://synchatapi.internal)

---

## ⚠️ Notes & Caveats

* This repository is **for learning purposes**, not production hardening.
* Some resources (e.g. Gateway, PVCs) are Minikube-specific or simplified.
* In real production systems, managed databases (RDS / Cloud SQL) are usually preferred over in-cluster storage for critical data.

---

## 🎓 Course Information

* **Course**: Learn Kubernetes
* **Platform**: Boot.dev
* **Focus**: Practical Kubernetes fundamentals through hands-on infrastructure

---

## ✅ Status

✔ All assignments completed
✔ All resources applied and tested locally
✔ Repository saved for long-term reference

---

## 📌 Why This Repo Exists

This repository exists to:

* Serve as a **personal Kubernetes reference**
* Preserve working examples of real Kubernetes resources
* Act as a foundation for future Kubernetes and DevOps projects
