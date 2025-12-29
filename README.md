# 🚀 Docker & Kubernetes: Production Use-Case Labs
**Mentor:** Arbind Kr. Mahato (Lead DevOps Engineer)

**Profile:** From IT Professional (SysAdmin/L1) → Industry-Ready Kubernetes Engineer

**Alignment:** CKAD ⮕ CKA ⮕ Production Operations

## 🧠 CHAPTER 0: The Production Mindset
**Goal:** Understand why companies move to K8s, not just how to use it.

- **Monolith Failure Analysis:** Identify single points of failure & scaling risks.
- **Docker vs. K8s:** Side-by-side comparison of recovery & rolling updates.
- **Request Flow Mapping:** Trace traffic: User ⮕ DNS ⮕ LB ⮕ Ingress ⮕ Pod.
- **SLA Design:** Architecting for 99.9% availability using replica strategies.
- **Incident Postmortem:** Simulating a deployment crash and executing a rollback.

## 📦 CHAPTER 1: Docker Deep Dive (Production Grade)
**Goal:** Build secure, optimized, small-footprint images.

- **Image Optimization:** Converting "Bad" Dockerfiles to Multi-stage Alpine builds.
- **Layer Caching:** Reordering instructions to slash build times.
- **Secret Management:** Fixing hardcoded credential leaks using ENV & Configs.
- **Custom Networking:** Designing bridge networks for Microservice discovery.
- **Registry Workflow:** Versioning and pushing to private enterprise registries.

## 🧩 CHAPTER 2: Cloud-Native App Design
**Goal:** Making apps "Kubernetes-ready."

- **Stateless Conversion:** Moving local data to external volumes/DBs.
- **Externalized Configs:** Injecting variables without code changes.
- **Logging Strategy:** Mastering stdout for centralized log visibility.
- **Health Checks:** Implementing Liveness & Readiness probes (/health).
- **Self-Healing:** Simulating app crashes to observe container restarts.

## ☸️ CHAPTER 3: Kubernetes Architecture (CKA Core)
**Goal:** Master the "Brain" of the cluster.

- **Control Plane Flow:** Tracing requests from kubectl to etcd.
- **Scheduler Lab:** Using nodeSelector and labels for smart placement.
- **Reconciliation Loop:** Deleting pods to watch ReplicaSets auto-heal.
- **Infrastructure Failure:** Simulating Node & kubelet outages.

## 🧪 CHAPTER 4: kubectl & YAML Mastery
**Goal:** Speed and accuracy for exams and production on-call.

- **Speed Drills:** Writing Deployment YAMLs from scratch in <10 mins.
- **Dry-Run Safety:** Validating changes before applying to production.
- **Live Editing:** Using kubectl edit for safe, real-time modifications.
- **Schema Debugging:** Identifying indentation and syntax errors instantly.

## 📦 CHAPTER 5: Workloads & Deployments
**Goal:** Deploying apps like the top 1% of tech companies.

- **Zero-Downtime:** Mastering maxSurge and maxUnavailable.
- **Instant Rollbacks:** Recovering from a "Bad Release" in seconds.
- **StatefulSets:** Deploying databases with stable hostnames.
- **Automation:** Running database migrations via K8s Jobs & CronJobs.

## 🌐 CHAPTER 6: Services & Ingress
**Goal:** Exposing apps to the world securely.

- **Microservice Comm:** Internal ClusterIP communication patterns.
- **Advanced Routing:** Path-based routing (/api vs /).
- **Service Debugging:** Fixing Endpoint & Selector mismatches.
- **Traffic Shifting:** Executing Blue-Green deployments via Ingress.

## 💾 CHAPTER 7: Storage & Configuration
**Goal:** Handling persistent data safely.

- **Dynamic Provisioning:** Auto-creating PVs via StorageClasses.
- **Data Persistence:** Proving data survives Pod restarts and moves.
- **Config Rotation:** Updating app settings without rebuilding images.
- **Secret Security:** Safe rotation of sensitive API keys.

## 🔐 CHAPTER 8: Security (High Weight)
**Goal:** Hardening the cluster against attacks.

- **Isolation:** Using Namespaces to separate Dev from Prod.
- **RBAC:** Implementing "Least Privilege" for users and apps.
- **SecurityContext:** Forcing containers to run as Non-Root users.
- **Unauthorized Access:** Testing and blocking forbidden API calls.

## 📊 CHAPTER 9: Scheduling & Resources
**Goal:** Control cost, performance, and reliability.

- **Resource Limits:** Handling CPU throttling and Memory OOM-Kills.
- **Taints & Tolerations:** Dedicating nodes for specific heavy workloads.
- **Affinity Rules:** Keeping related microservices physically close.
- **Multi-AZ Strategy:** Spreading pods across availability zones.

## 🔍 CHAPTER 10: Troubleshooting (CKA Gold)
**Goal:** The "War Room" – fixing real production bugs.

- **CrashLoopBackOff:** Rapid identification of root causes.
- **ImagePullBackOff:** Fixing registry auth and secret issues.
- **Node NotReady:** Debugging disk pressure and system bottlenecks.
- **Performance Tuning:** Fixing slow apps caused by resource misconfigs.

## ⚙️ CHAPTER 11: Scaling & Operations
**Goal:** Handling traffic spikes automatically.

- **Autoscaling:** Setting up HPA (Horizontal Pod Autoscaler).
- **Graceful Shutdown:** Handling SIGTERM to prevent dropped requests.
- **Safe Draining:** Using PodDisruptionBudgets for cluster maintenance.

## 📦 CHAPTER 12: Helm (Industry Standard)
**Goal:** Managing complex deployments via Templating.

- **Chart Conversion:** Turning static YAMLs into dynamic Helm Charts.
- **Environment Overrides:** One chart for Dev, Staging, and Prod.
- **Version Control:** Rolling back complex releases with one command.

## 🚀 FINAL CAPSTONE PROJECT
**The "Production-Ready" Resume Builder:** You will build a full-stack application environment including:

- Dockerizing Frontend/Backend.
- Setting up Ingress with Path-routing.
- Implementing HPA for Auto-scaling.
- Securing the entire stack with RBAC & Secrets.
- Performing a cluster-wide "Recovery Exercise."

---

## ✅ READY TO START?
Contact **Arbind Kr. Mahato** to begin your transformation.