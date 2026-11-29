# ☸️ Kubernetes: 100 Questions from Scratch to Advanced (with answers)

> Levels: 🟢 Basics (1–25) → 🟡 Intermediate (26–55) → 🟠 Advanced (56–80) → 🔴 Troubleshooting & scenarios (81–100). 🔥 = asked very often.
> Related files: [`../../Definitions/07-Kubernetes-definitions.md`](../../Definitions/07-Kubernetes-definitions.md) · [`docker-k8s.md`](./docker-k8s.md)

---

## 🟢 Level 1: Basics (1–25)

**1. 🔥 What is Kubernetes?**
An open-source container orchestration platform (originally from Google, now run by the CNCF). It automates deploying, scaling, self-healing, networking and rolling updates of containers across a cluster of machines. You declare the *desired state* in YAML and Kubernetes keeps reconciling the actual state to match it.

**2. Why do we need Kubernetes when we have Docker?**
Docker runs containers on one host. In production you need scheduling across many hosts, restarting crashed containers, scaling, service discovery, load balancing, zero-downtime updates and config/secret management. Kubernetes provides all of that.

**3. 🔥 Explain Kubernetes architecture.**
- **Control plane:**
  - `kube-apiserver`: the front door; every component talks through it.
  - `etcd`: a key-value store holding all cluster state.
  - `kube-scheduler`: assigns pods to nodes.
  - `kube-controller-manager`: runs the controllers (ReplicaSet, Node, Job and so on).
  - `cloud-controller-manager`: integrates with the cloud (load balancers, volumes).
- **Worker nodes:**
  - `kubelet`: the node agent that runs the pods it's assigned.
  - `kube-proxy`: implements Service networking (iptables/IPVS).
  - Container runtime: containerd or CRI-O.

**4. What is a Pod?**
The smallest deployable unit: one or more containers that share a network namespace (same IP, they talk over `localhost`) and storage volumes. Pods are ephemeral; don't create them directly in production, use controllers.

**5. Why can a pod have multiple containers? Example?**
For tightly coupled helpers (**sidecars**): e.g. an app container plus a log-shipper reading a shared volume, or an Envoy proxy in a service mesh.

**6. What is a Node?**
A worker machine (VM or physical) that runs pods. Each node has a kubelet, kube-proxy and a container runtime.

**7. What is a Namespace?**
A logical partition of the cluster for isolation (e.g. `dev`, `team-a`). It scopes names, RBAC and ResourceQuotas. Defaults: `default`, `kube-system`, `kube-public`, `kube-node-lease`.

**8. What is `kubectl`?**
The CLI that talks to the API server. Uses `~/.kube/config` (clusters, users, contexts).

**9. Basic kubectl commands you use daily?**
```bash
kubectl get pods -n app -o wide
kubectl describe pod <pod>
kubectl logs <pod> [-c container] [-f] [--previous]
kubectl exec -it <pod> -- sh
kubectl apply -f deploy.yaml
kubectl delete -f deploy.yaml
kubectl get all -A
```

**10. 🔥 Imperative vs declarative?**
Imperative: `kubectl run`, `kubectl create`, `kubectl scale` (you give commands). Declarative: `kubectl apply -f` of YAML stored in Git (you describe the end state). Production should be declarative (GitOps).

**11. What are the 4 required fields in a manifest?**
`apiVersion`, `kind`, `metadata`, `spec`.

**12. Write a minimal Pod YAML.**
```yaml
apiVersion: v1
kind: Pod
metadata: { name: web, labels: { app: web } }
spec:
  containers:
    - name: nginx
      image: nginx:1.27
      ports: [{ containerPort: 80 }]
```

**13. What is a ReplicaSet?**
It makes sure N identical pod replicas are always running, using a label selector. You rarely create one directly; Deployments manage them.

**14. 🔥 What is a Deployment?**
A higher-level controller for stateless apps. It manages ReplicaSets and gives you rolling updates, rollback, scaling and revision history.
```yaml
apiVersion: apps/v1
kind: Deployment
metadata: { name: api }
spec:
  replicas: 3
  selector: { matchLabels: { app: api } }
  template:
    metadata: { labels: { app: api } }
    spec:
      containers:
        - name: api
          image: 123.dkr.ecr.us-east-1.amazonaws.com/api:1.4.2
          ports: [{ containerPort: 8080 }]
```

**15. What are labels and selectors?**
Labels are key/value tags on objects (`app=api, env=prod`). Selectors query them. Services, Deployments and NetworkPolicies find their pods through selectors.

**16. Labels vs annotations?**
Labels are for identifying and selecting objects. Annotations hold non-identifying metadata that tools read (e.g. `eks.amazonaws.com/role-arn`, ingress settings, build info).

**17. 🔥 What is a Service and why is it needed?**
Pod IPs change whenever pods are recreated. A Service gives a stable virtual IP and DNS name (`api.app.svc.cluster.local`) and load-balances across the healthy pods that match its selector.

**18. 🔥 Service types?**
- **ClusterIP** (default): internal-only virtual IP.
- **NodePort**: opens a port (30000–32767) on every node.
- **LoadBalancer**: provisions a cloud load balancer (on EKS, an NLB/CLB, or an NLB through the AWS LB Controller).
- **ExternalName**: a DNS CNAME to an external name.
- **Headless** (`clusterIP: None`): no virtual IP; DNS returns the pod IPs directly (used by StatefulSets).

**19. port vs targetPort vs nodePort?**
`port` is the port the Service exposes. `targetPort` is the container port traffic goes to. `nodePort` is the port opened on each node (NodePort type only).

**20. How does DNS work in Kubernetes?**
CoreDNS gives each Service the name `<svc>.<ns>.svc.cluster.local`. Pods in the same namespace can just use `<svc>`.

**21. What is a ConfigMap?**
Non-sensitive configuration (key/values or files) injected into pods as env vars or mounted files, so config stays separate from the image.

**22. What is a Secret? Is it secure?**
Holds sensitive data. It's only **base64-encoded**, not encrypted by default. Secure it with etcd encryption at rest (KMS envelope encryption on EKS), RBAC, and an external store (AWS Secrets Manager via External Secrets Operator).

**23. How do you scale a deployment?**
`kubectl scale deploy/api --replicas=5`, or change `replicas` in Git, or automatically with HPA.

**24. What is self-healing in Kubernetes?**
If a container crashes, the kubelet restarts it. If a pod is deleted or its node dies, the ReplicaSet creates a replacement. If a probe fails, the container is restarted or removed from Service traffic.

**25. What are Minikube / kind / EKS / AKS / GKE?**
Minikube and kind run local single-machine clusters for learning. EKS, AKS and GKE are managed control planes on AWS, Azure and GCP.

---

## 🟡 Level 2: Intermediate (26–55)

**26. 🔥 Liveness vs readiness vs startup probes.**
- **Liveness**: "Is it alive?" If it fails, the container is restarted.
- **Readiness**: "Can it serve traffic?" If it fails, the pod is removed from Service endpoints (not restarted).
- **Startup**: "Has it finished starting?" It holds off the other probes until it passes, which suits slow-starting Java apps.
```yaml
readinessProbe: { httpGet: { path: /ready, port: 8080 }, periodSeconds: 5 }
livenessProbe:  { httpGet: { path: /health, port: 8080 }, initialDelaySeconds: 20 }
startupProbe:   { httpGet: { path: /health, port: 8080 }, failureThreshold: 30, periodSeconds: 10 }
```

**27. 🔥 Requests vs limits.**
Requests are what the scheduler reserves when it places the pod. Limits are the hard cap. Going over the CPU limit causes **throttling**. Going over the memory limit causes an **OOMKill** (exit code 137).
```yaml
resources:
  requests: { cpu: "250m", memory: "256Mi" }
  limits:   { cpu: "1",    memory: "512Mi" }
```

**28. QoS classes?**
- **Guaranteed**: requests equal limits for every container.
- **Burstable**: some requests are set.
- **BestEffort**: nothing is set; these are evicted first under node pressure.

**29. 🔥 How does a rolling update work?**
A new ReplicaSet scales up while the old one scales down, following `maxSurge` (extra pods allowed) and `maxUnavailable` (pods allowed to be down). New pods receive traffic only once they're Ready. For zero downtime, use `maxUnavailable: 0`.

**30. Deployment strategies available natively?**
`RollingUpdate` (default) and `Recreate` (kill everything, then start new; there's downtime, but it avoids running two versions at once). Blue/green and canary need extra tooling: Argo Rollouts, Flagger, or two Deployments plus Service or Ingress switching.

**31. How do you roll back?**
`kubectl rollout undo deploy/api`, or `--to-revision=N`. Check with `kubectl rollout history deploy/api`. `revisionHistoryLimit` controls how many old ReplicaSets are kept.

**32. 🔥 What is a StatefulSet?**
A controller for stateful apps (databases, Kafka, ZooKeeper). Each pod gets a stable identity (`db-0`, `db-1`), stable DNS through a headless Service, its own PVC (`volumeClaimTemplates`), and ordered startup, scaling and termination.

**33. 🔥 What is a DaemonSet?**
Runs one pod on every (or selected) node: log agents (Fluent Bit), monitoring agents (node-exporter, CloudWatch agent), CNI and kube-proxy.

**34. Job vs CronJob?**
A Job runs pods to completion (`completions`, `parallelism`, `backoffLimit`). A CronJob creates Jobs on a cron schedule (`schedule: "0 2 * * *"`, `concurrencyPolicy: Forbid`).

**35. What is an init container?**
A container that runs to completion **before** the app containers start, in order. Used for waiting on dependencies, running migrations, or fetching config.

**36. Sidecar containers: how are they handled natively now?**
Since K8s 1.29 (beta, on by default), you define an init container with `restartPolicy: Always`. It starts before the app, keeps running alongside it, and shuts down after it. That fixes the old problem of Jobs never completing because a sidecar was still running.

**37. 🔥 What is an Ingress?**
An L7 HTTP/HTTPS routing object (host- and path-based) that sends traffic to Services through **one** load balancer. It needs an **Ingress controller** (AWS Load Balancer Controller → ALB, ingress-nginx, Traefik).
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: web
  annotations: { alb.ingress.kubernetes.io/scheme: internet-facing }
spec:
  ingressClassName: alb
  rules:
    - host: app.example.com
      http:
        paths:
          - { path: /api, pathType: Prefix, backend: { service: { name: api, port: { number: 80 } } } }
          - { path: /,    pathType: Prefix, backend: { service: { name: web, port: { number: 80 } } } }
```

**38. Ingress vs Gateway API?**
The Gateway API is the newer, role-oriented successor (GatewayClass, Gateway, HTTPRoute). It's more expressive (header matching, traffic splitting, TCP/gRPC routes) and separates the infrastructure owner's resources from the app owner's routes.

**39. 🔥 PV, PVC, StorageClass.**
- **PersistentVolume (PV)**: a piece of storage (EBS, EFS).
- **PersistentVolumeClaim (PVC)**: a pod's request for storage (size and access mode).
- **StorageClass**: a template for **dynamic provisioning** (e.g. `gp3` through the EBS CSI driver). A PVC that references a StorageClass gets its PV created automatically.

**40. Access modes?**
- `ReadWriteOnce` (one node, e.g. EBS)
- `ReadOnlyMany`
- `ReadWriteMany` (many nodes, e.g. EFS)
- `ReadWriteOncePod` (exactly one pod)

**41. Reclaim policies?**
`Delete` (the PV and disk are deleted with the PVC, the default for dynamic provisioning) or `Retain` (the disk is kept for manual recovery; use it for important data).

**42. emptyDir vs hostPath vs PVC?**
`emptyDir` is scratch space that lives as long as the pod. `hostPath` mounts a node path (risky, used by system agents). A PVC is durable storage that's independent of the pod.

**43. How do you inject config as files vs env?**
```yaml
env:
  - name: DB_HOST
    valueFrom: { configMapKeyRef: { name: app-cfg, key: db_host } }
volumeMounts: [{ name: cfg, mountPath: /etc/app }]
volumes: [{ name: cfg, configMap: { name: app-cfg } }]
```
Mounted files update automatically when the ConfigMap changes (after a short delay). Env vars only change when the pod restarts.

**44. 🔥 What is HPA?**
The Horizontal Pod Autoscaler scales replicas based on metrics (CPU or memory % of **requests**, or custom/external metrics). It needs metrics-server.
```bash
kubectl autoscale deploy api --cpu-percent=70 --min=2 --max=10
```

**45. HPA vs VPA vs Cluster Autoscaler vs Karpenter?**
- HPA adds or removes pods.
- VPA changes pod requests (right-sizing).
- Cluster Autoscaler adds or removes nodes in node groups when pods are Pending.
- Karpenter provisions right-sized EC2 nodes directly, faster, and consolidates them to cut cost.

**46. What is metrics-server?**
A cluster add-on that collects CPU and memory from kubelets. It powers `kubectl top` and HPA. It isn't a long-term monitoring system (use Prometheus for that).

**47. Taints and tolerations?**
A taint on a node repels pods (`kubectl taint nodes n1 gpu=true:NoSchedule`). Only pods with a matching toleration can schedule there. Effects: `NoSchedule`, `PreferNoSchedule`, `NoExecute` (also evicts running pods).

**48. nodeSelector vs node affinity vs pod affinity/anti-affinity?**
- `nodeSelector`: simple label match.
- Node affinity: expressive rules, required or preferred.
- Pod anti-affinity: "don't put two replicas on the same node/AZ", for HA.

**49. Topology spread constraints?**
They spread pods evenly across zones or nodes:
```yaml
topologySpreadConstraints:
  - maxSkew: 1
    topologyKey: topology.kubernetes.io/zone
    whenUnsatisfiable: DoNotSchedule
    labelSelector: { matchLabels: { app: api } }
```

**50. 🔥 What is RBAC?**
Role-based access control. A **Role** (namespaced) or **ClusterRole** (cluster-wide) lists verbs on resources. A **RoleBinding** or **ClusterRoleBinding** grants it to users, groups or ServiceAccounts.
```yaml
kind: Role
rules: [{ apiGroups: [""], resources: ["pods"], verbs: ["get","list","watch"] }]
```
Check access with `kubectl auth can-i delete pods -n prod --as dev-user`.

**51. What is a ServiceAccount?**
The identity a pod uses to call the Kubernetes API (and, through IRSA or Pod Identity, AWS). Each namespace has a `default` SA. Create dedicated SAs with least privilege.

**52. ResourceQuota vs LimitRange?**
A ResourceQuota caps the namespace total (CPU, memory, pod count). A LimitRange sets per-pod or per-container defaults and min/max values.

**53. What is a PodDisruptionBudget?**
It limits *voluntary* disruptions (node drain, upgrades): `minAvailable: 2` or `maxUnavailable: 1`. Drains wait rather than break availability.

**54. What is Helm?**
The package manager for Kubernetes. A **chart** is templated YAML plus `values.yaml`, and a **release** is an installed instance of a chart.
`helm upgrade --install api ./chart -f values-prod.yaml --atomic`, `helm rollback api 2`, `helm template` (render locally).

**55. Helm vs Kustomize?**
Helm uses templating, packaging, versioned releases and dependency management. Kustomize is template-free: a base plus overlays that patch it, and it's built into `kubectl apply -k`. Many teams use Helm for third-party apps and Kustomize for their own manifests.

---

## 🟠 Level 3: Advanced (56–80)

**56. 🔥 Walk through what happens when you run `kubectl apply -f deploy.yaml`.**
1. kubectl sends the object to the **API server**, which runs authentication → authorization (RBAC) → admission controllers (mutating, then validating) and persists it to **etcd**.
2. The **Deployment controller** creates a ReplicaSet, and the **ReplicaSet controller** creates Pod objects (with no node yet).
3. The **scheduler** filters and scores nodes and binds each pod to a node.
4. The **kubelet** on that node calls the container runtime (CRI): it pulls the image, the CNI sets up networking, the CSI driver mounts volumes, and the containers start.
5. Probes pass, so the pod becomes Ready, and the **EndpointSlice controller** adds it to the Service. kube-proxy updates its rules, and traffic flows.

**57. How does the scheduler pick a node?**
**Filtering** (predicates: enough resources, taints/tolerations, affinity, volume zone, ports) → **scoring** (priorities: least-allocated, spreading, image locality) → bind to the highest-scoring node.

**58. What is the reconciliation loop / controller pattern?**
Each controller watches the desired state (spec) and the actual state (status) through the API server, and takes actions to close the gap, over and over. This makes the system self-healing and declarative.

**59. 🔥 Explain Kubernetes networking model.**
Every pod gets its own IP. All pods can reach all other pods without NAT, and nodes can reach pods. A **CNI plugin** implements this:
- **AWS VPC CNI** gives pods real VPC IPs from the node's ENIs.
- Calico and Cilium use an overlay or BGP and support NetworkPolicy.

**60. How does kube-proxy implement Services?**
It watches Services and EndpointSlices and programs **iptables** or **IPVS** rules on each node, so traffic to the ClusterIP is DNAT'd to a backend pod. Cilium (eBPF) can replace kube-proxy entirely.

**61. EKS VPC CNI IP exhaustion: what is it and how do you fix it?**
Each pod takes a VPC IP, and the number of ENIs/IPs per instance type caps pods per node. Small subnets run out of addresses. Fixes:
- **Prefix delegation** (a /28 per ENI slot, which gives much higher pod density)
- Larger or secondary CIDRs (e.g. `100.64.0.0/16`) with custom networking
- Right-sizing instance types

**62. 🔥 What is a NetworkPolicy?**
A pod-level firewall (L3/L4). By default all traffic is allowed. Once a pod is selected by any policy, only what the policies allow gets through. It needs an enforcing CNI (Calico, Cilium, or VPC CNI with network policy enabled).
```yaml
kind: NetworkPolicy
spec:
  podSelector: { matchLabels: { app: db } }
  policyTypes: [Ingress]
  ingress: [{ from: [{ podSelector: { matchLabels: { app: api } } }], ports: [{ port: 5432 }] }]
```

**63. What are admission controllers?**
Plugins that intercept API requests after authentication and authorization. **Mutating** ones modify the request (inject sidecars, add defaults). **Validating** ones reject it (policy). Custom ones are webhooks, e.g. **OPA Gatekeeper** and **Kyverno**, to enforce rules such as "no `latest` tag", "must have resource limits" or "images only from our ECR".

**64. Pod Security Standards / Admission?**
PodSecurityPolicy was removed in 1.25. **Pod Security Admission** applies the `privileged`, `baseline` or `restricted` profiles per namespace through labels:
`pod-security.kubernetes.io/enforce: restricted`.

**65. 🔥 How do you secure a Kubernetes cluster? (checklist)**
- Private API endpoint, or restrict it to known CIDRs.
- RBAC least privilege, and no `cluster-admin` for humans.
- IRSA / Pod Identity for AWS access.
- Pod Security `restricted` (non-root, read-only root filesystem, drop capabilities).
- NetworkPolicies with default-deny.
- Image scanning and signing, plus an admission policy that allows only trusted registries.
- Secrets encrypted with KMS, or taken from an external store.
- Audit logging enabled.
- Regular upgrades.
- Runtime detection (GuardDuty EKS Runtime Monitoring or Falco).

**66. securityContext example?**
```yaml
securityContext:
  runAsNonRoot: true
  runAsUser: 10001
  readOnlyRootFilesystem: true
  allowPrivilegeEscalation: false
  capabilities: { drop: ["ALL"] }
```

**67. 🔥 IRSA vs EKS Pod Identity.**
Both give pods their own AWS IAM credentials. IRSA uses an IAM OIDC provider, a role trust policy that names the ServiceAccount, and an SA annotation. **Pod Identity** (newer) uses the Pod Identity agent add-on and an association made through the EKS API. There's no OIDC trust policy to manage per cluster, and roles can be reused across clusters more easily.

**68. What are CRDs and Operators?**
A **CRD** extends the API with new kinds (e.g. `Certificate`, `Rollout`, `PostgresCluster`). An **Operator** is a controller that reconciles those kinds and encodes ops knowledge: installing, upgrading, backing up and failing over (e.g. the Prometheus Operator, CloudNativePG).

**69. 🔥 What is GitOps (ArgoCD/Flux)?**
Git is the single source of truth for cluster state. An in-cluster agent pulls from Git and syncs continuously, and it detects and corrects drift. Benefits: audit trail, rollback with `git revert`, and no cluster credentials in CI. ArgoCD adds a UI, ApplicationSets for many clusters, and sync waves/hooks.

**70. Canary and blue/green in Kubernetes?**
Use **Argo Rollouts** or **Flagger**. They shift traffic step by step (e.g. 10% → 30% → 100%) through the Ingress, Gateway API or a service mesh, run analysis (Prometheus or CloudWatch metrics), and abort and roll back automatically if error rates rise.

**71. What does a service mesh add?**
Sidecar proxies (Envoy) or ambient mode (Istio) provide mTLS between services, retries, timeouts, circuit breaking, traffic splitting and golden-signal telemetry, without changing app code. The costs are complexity and some latency and resource overhead.

**72. etcd: why is it critical and how do you back it up?**
It holds all cluster state: lose etcd and you lose the cluster. Self-managed clusters back it up with `ETCDCTL_API=3 etcdctl snapshot save snap.db --endpoints=... --cacert --cert --key` and restore with `etcdctl snapshot restore`. On EKS, AWS manages etcd. You back up *your* objects and volumes with **Velero** (manifests plus EBS snapshots).

**73. 🔥 How do you upgrade a cluster (EKS)?**
1. Read the release notes and find deprecated APIs (`kubent`, `pluto`), then fix your manifests and charts.
2. Upgrade the control plane (one minor version at a time).
3. Upgrade the add-ons: VPC CNI, CoreDNS, kube-proxy, EBS CSI.
4. Upgrade the nodes: rolling update of managed node groups, a Karpenter drift-triggered replacement, or a blue/green node group. PDBs protect availability.
5. Validate in non-prod first. Kubelets may lag the control plane by a few minor versions, but don't let them fall far behind.

**74. How do you drain a node safely?**
`kubectl cordon node` → `kubectl drain node --ignore-daemonsets --delete-emptydir-data`. Drain respects PDBs and the pods' terminationGracePeriod.

**75. 🔥 Graceful shutdown: what happens when a pod is terminated?**
The pod is marked Terminating and removed from endpoints (asynchronously). At the same time the `preStop` hook runs, then SIGTERM goes to PID 1. Kubernetes waits up to `terminationGracePeriodSeconds` (default 30), then sends SIGKILL.
Best practice: add `preStop: sleep 5–10` so load balancers stop sending traffic first, make the app handle SIGTERM (finish in-flight requests), and use an init system such as `tini` if your PID 1 is a shell.

**76. Priority and preemption?**
A `PriorityClass` gives pods a priority. When the cluster is full, the scheduler can evict (preempt) lower-priority pods so critical ones fit. System pods use `system-cluster-critical`.

**77. Multi-tenancy approaches?**
- Soft: namespace per team + RBAC + quotas + NetworkPolicies + Pod Security.
- Harder: dedicated node pools (taints), or vClusters.
- Hardest: a separate cluster per tenant or environment (common for prod vs non-prod).

**78. How do you autoscale on custom or event metrics?**
**KEDA**: scalers for SQS queue length, Kafka lag, Prometheus queries and cron. It can scale to zero. Alternatively, HPA with the Prometheus Adapter (custom metrics API) or CloudWatch metrics through an external metrics adapter.

**79. Observability stack for Kubernetes?**
- Metrics: Prometheus (or Amazon Managed Prometheus) with kube-state-metrics and node-exporter, viewed in Grafana; or CloudWatch Container Insights.
- Logs: Fluent Bit DaemonSet → CloudWatch, OpenSearch or Loki.
- Traces: OpenTelemetry Collector → X-Ray, Tempo or Jaeger.
- Alerts: Alertmanager.

**80. Cost optimisation on EKS?**
- Right-size requests (VPA recommendations, Kubecost).
- Use Karpenter with **Spot** plus consolidation, and Graviton (arm64) nodes.
- Scale dev environments to zero at night.
- Use fewer, bigger clusters instead of many small ones (the control plane costs about $73/month per cluster).
- Use gp3 for EBS, and clean up orphaned PVs and load balancers.

---

## 🔴 Level 4: Troubleshooting & real scenarios (81–100)

**81. 🔥 Pod in `CrashLoopBackOff`.**
`kubectl logs pod --previous` → `kubectl describe pod` (Last State, reason, exit code).
- Exit **1**: app error or bad config/env/secret.
- Exit **137**: OOMKilled or SIGKILL; raise the memory limit or fix the leak.
- Exit **139**: segfault.
- Exit **0** that keeps restarting: the process finished (not a long-running command).
- A liveness probe failing too early: add a startupProbe or raise the delay.

**82. 🔥 Pod stuck in `Pending`.**
Check `describe` events:
- `Insufficient cpu/memory`: requests are too high, or more nodes are needed (is Karpenter/CA working?).
- `node(s) had untolerated taint`: add a toleration.
- `didn't match node affinity/selector`: fix the labels.
- `pod has unbound immediate PersistentVolumeClaims`: StorageClass or CSI driver missing, or an AZ mismatch (EBS is AZ-bound; use `WaitForFirstConsumer`).
- On EKS, also check pod IP exhaustion.

**83. 🔥 `ImagePullBackOff` / `ErrImagePull`.**
Wrong repo, tag or architecture. A private registry without `imagePullSecrets`. The node role is missing ECR read permission. No route to ECR (private subnets without NAT or VPC endpoints for `ecr.api`, `ecr.dkr` and S3). Docker Hub rate limits. The exact reason is in `describe pod`.

**84. Pod is `Running` but the app isn't reachable through the Service.**
1. Check `kubectl get endpointslices -l kubernetes.io/service-name=api`. If it's empty, the **selector doesn't match** the pod labels, or the pods aren't Ready.
2. Check that `targetPort` matches the container port.
3. Test from inside the cluster: `kubectl run t --rm -it --image=curlimages/curl -- curl api.app:80`.
4. Check whether a NetworkPolicy is blocking it.
5. Check whether the app binds to `127.0.0.1` instead of `0.0.0.0`.

**85. Ingress returns 404 / 503.**
404 means no rule matched (host or path, `pathType`, or the wrong `ingressClassName`). 503 means the backend Service has no ready endpoints. Check the Ingress controller logs. For the ALB controller, check the target group health and that the SGs allow ALB → pod traffic (IP target mode).

**86. 🔥 Pod is `OOMKilled` even though node has free memory.**
The container exceeded its **own memory limit**, not the node's. Look at real usage (`kubectl top pod`, Container Insights), raise the limit, and for the JVM set `-XX:MaxRAMPercentage=75` so the heap fits inside the limit.

**87. App is slow; CPU usage looks low but latency is high.**
It's probably **CPU throttling** from a low CPU limit. Check the `container_cpu_cfs_throttled_periods_total` metric. Raise or remove the CPU limit (many teams set CPU requests only, with memory limits).

**88. Node is `NotReady`.**
`kubectl describe node` (conditions: MemoryPressure, DiskPressure, PIDPressure, NetworkUnavailable). On the node: `systemctl status kubelet`, `journalctl -u kubelet`, the containerd status, and disk usage (image GC). On EKS, check the EC2 status checks and the aws-node (CNI) pod. Remediation: cordon, drain and replace the node (nodes are cattle).

**89. Pods evicted with `The node was low on resource: ephemeral-storage`.**
Logs or temporary files filling the node disk. Set `ephemeral-storage` requests and limits, ship logs off the node, use bigger root volumes, and turn on log rotation in the container runtime.

**90. 🔥 Deployment rollout stuck (`Progressing` forever).**
`kubectl rollout status` shows it's waiting on new pods that never become Ready (bad image, failing readiness probe, insufficient resources). `progressDeadlineSeconds` marks it as failed. Fix the cause, or run `kubectl rollout undo`.

**91. Intermittent DNS failures / 5-second delays.**
Causes: CoreDNS overloaded, conntrack race conditions, or `ndots:5` triggering extra search-domain lookups. Fixes: scale CoreDNS (or use the cluster-proportional autoscaler), use **NodeLocal DNSCache**, use FQDNs ending in `.`, set `dnsConfig.options ndots: 2`.

**92. Namespace stuck in `Terminating`.**
Some resource still has **finalizers** that its controller can't remove (often because the controller or its CRD was deleted first). Find it with `kubectl api-resources --verbs=list --namespaced -o name | xargs -n1 kubectl get -n <ns>`, fix the controller, or (as a last resort) patch the finalizers out and understand the consequences.

**93. PVC stuck `Pending` on EKS.**
The EBS CSI driver isn't installed or lacks IAM permissions, no default StorageClass exists, or the volume would be in a different AZ from the pod. Use `volumeBindingMode: WaitForFirstConsumer`. For multi-AZ shared storage use EFS.

**94. 🔥 How do you achieve zero-downtime deployments end to end?**
- `replicas ≥ 2`, spread across AZs.
- Rolling update with `maxUnavailable: 0`.
- Correct readiness probe.
- `preStop` sleep plus graceful SIGTERM handling.
- PDB.
- Backward-compatible DB migrations.
- Optional canary with automated analysis.
- With the ALB, use IP mode plus pod readiness gates (`elbv2.k8s.aws/pod-readiness-gate-inject`) so pods are healthy in the ALB before old ones are removed.

**95. A team accidentally ran `kubectl delete deploy` in prod. Prevent and recover.**
Recover: re-sync from Git with ArgoCD (it may even self-heal automatically), or re-apply the manifests, or use a Velero restore.
Prevent:
- Humans get read-only RBAC in prod.
- Changes only through GitOps.
- Admission policies.
- Separate kubeconfig contexts, with a prompt indicator (kube-ps1) showing the current context.

**96. Secrets visible in plain text to developers. Fix it.**
Restrict `get/list secrets` with RBAC (`list` also exposes values). Turn on KMS envelope encryption. Use External Secrets Operator so the source of truth is in Secrets Manager. Never commit Secrets to Git; use Sealed Secrets or SOPS if they must live in Git.

**97. Cluster costs doubled last month. Investigate.**
Use Kubecost or split cost allocation data (AWS CUR for EKS) to break cost down by namespace and label. Look for over-requested pods (requests far above actual usage), forgotten environments, LoadBalancer Services each creating their own NLB/ALB (consolidate behind an Ingress), orphaned EBS volumes, cross-AZ data transfer, and on-demand capacity that could be Spot.

**98. Design: run a multi-tenant SaaS on EKS for 50 customers.**
Namespace per tenant with quotas, NetworkPolicies, Pod Security `restricted` and per-tenant IRSA roles. Shared ingress with host-based routing. Karpenter NodePools (dedicated nodes for premium tenants). GitOps with ApplicationSets that generate an app per tenant. Per-tenant cost tags. Prod and non-prod in separate clusters or accounts.

**99. Design: migrate 30 microservices from ECS/VMs to EKS.**
- Containerise and standardise with Helm charts or a shared Kustomize base.
- Platform add-ons: AWS LB Controller, External Secrets, Karpenter, observability, Kyverno.
- Migrate one low-risk service first.
- Use weighted Route 53 or ALB routing to shift traffic step by step from old to new.
- Keep rollback ready.
- Train the teams on the golden path.

**100. 🔥 Scenario: Black Friday, 10× traffic expected. How do you prepare the cluster?**
- Load-test ahead of time to find the bottlenecks.
- Pre-scale: raise HPA `minReplicas` and pre-provision nodes (Karpenter NodePool limits or overprovisioning pause pods), because node scale-up takes about 1–2 minutes.
- Check AWS service quotas (EC2 vCPU, IPs, ALB).
- Have enough CoreDNS replicas.
- Fix PDBs and resource requests.
- Freeze non-critical deploys.
- Get the dashboards and alerts ready, with the on-call rota staffed.
- Prepare feature flags to switch off heavy features, plus a rehearsed rollback plan.

---

### 🧠 Quick commands cheat-sheet
```bash
kubectl get pods -A --field-selector=status.phase!=Running
kubectl get events -A --sort-by=.lastTimestamp | tail -20
kubectl top pods -A --sort-by=memory | head
kubectl explain deployment.spec.strategy --recursive
kubectl get deploy api -o yaml | kubectl neat   # (krew plugin) clean view
kubectl debug -it pod/api --image=busybox --target=api   # ephemeral debug container
kubectl config get-contexts && kubectl config use-context prod
```
