# 📖 Kubernetes — Definitions & Examples

> Roadmap: [`../Roadmap/07-Kubernetes.md`](../Roadmap/07-Kubernetes.md) · On AWS = **EKS**.

### 📚 Reference docs
- [Kubernetes documentation](https://kubernetes.io/docs/home/) · [Concepts](https://kubernetes.io/docs/concepts/)
- [kubectl cheat sheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/) · [kubectl reference](https://kubernetes.io/docs/reference/kubectl/)
- [Amazon EKS docs](https://docs.aws.amazon.com/eks/) · [EKS Best Practices Guide](https://aws.github.io/aws-eks-best-practices/) · [IRSA](https://docs.aws.amazon.com/eks/latest/userguide/iam-roles-for-service-accounts.html)
- [Helm docs](https://helm.sh/docs/) · [Kustomize](https://kustomize.io/)
- [Probes guide](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/) · [HPA](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/)

---

## Architecture
**Control plane** — API server (front door), **etcd** (cluster state store), scheduler (places pods), controller-manager (reconciles state).
**Node** — worker: **kubelet** (runs pods), **kube-proxy** (networking), container runtime.
**Desired state / reconciliation** 🔥 — you declare desired state; controllers continuously make reality match → self-healing.

## Workloads
**Pod** 🔥 — smallest deployable unit; 1+ containers sharing network/storage. Ephemeral.
**ReplicaSet** — keeps N pod replicas.
**Deployment** 🔥🔥 — manages ReplicaSets → rolling updates + rollback (`kubectl rollout undo`).
**StatefulSet** 🔥 — stable network id + persistent storage per pod (databases).
**DaemonSet** — one pod per node (log/monitoring agents).
**Job / CronJob** — run-to-completion / scheduled.

## Networking
**Service** 🔥 — stable endpoint + load balancing for pods:
- **ClusterIP** (internal), **NodePort** (node port), **LoadBalancer** (cloud LB / ALB on EKS).
**Ingress** — HTTP(S) routing + TLS into services (path/host rules).
**Request path** 🔥 — Ingress → Service → Endpoints → Pod. DNS via CoreDNS.

## Config & health
**ConfigMap vs Secret** 🔥 — plain config vs sensitive data (base64, encryptable at rest).
**Liveness vs Readiness probe** 🔥🔥
- **Liveness** — if it fails, kubelet **restarts** the container.
- **Readiness** — if it fails, pod is **removed from the Service** (no traffic) but not restarted.
- **Startup** — gives slow apps time before liveness kicks in.
**requests / limits** — guaranteed vs max CPU/memory.
**HPA** 🔥 — Horizontal Pod Autoscaler scales replica count on CPU/custom metrics.

## Storage
**Volume / PV / PVC** — storage abstraction; PVC requests a PersistentVolume via a **StorageClass** (EBS CSI on EKS).

## Security & org
**Namespace** — virtual cluster partition.
**RBAC** — Role + RoleBinding grant least-privilege in-cluster.
**IRSA** 🔥 (EKS) — IAM Roles for Service Accounts; gives pods AWS permissions without keys.
**NetworkPolicy** — firewall between pods.

## Packaging
**Helm** — K8s package manager (charts + values). **Kustomize** — overlay config per env.

## Common failures 🔥
| Status | Meaning | Fix |
|--------|---------|-----|
| CrashLoopBackOff | app keeps crashing | `kubectl logs`, `describe` |
| ImagePullBackOff | can't pull image | check tag/registry/ECR auth |
| Pending | can't schedule | no resources / node selector / PVC |
| OOMKilled | exceeded memory limit | raise limit / fix leak |

---

## 🎯 Likely interview Qs
- Pod vs Deployment vs StatefulSet.
- Service types; how a request reaches a pod.
- Liveness vs readiness probe.
- ConfigMap vs Secret.
- How rolling update + rollback work; how HPA/self-healing work.
- Debug CrashLoopBackOff / ImagePullBackOff / Pending.
- EKS: how do pods get AWS access? (IRSA)

---

## ✍️ Elaborated model answers

**ConfigMap vs Secret**
Both inject config as env vars or mounted files. A ConfigMap holds non-sensitive data (feature flags, URLs). A Secret holds sensitive data. It's only base64-*encoded*, not encrypted, so turn on etcd encryption with KMS on EKS, restrict it with RBAC, and ideally sync from AWS Secrets Manager using External Secrets Operator or the Secrets Store CSI driver.
```yaml
envFrom:
  - configMapRef: { name: app-config }
  - secretRef:    { name: app-secrets }
```

**Rolling update and rollback**
A Deployment creates a new ReplicaSet and scales it up while scaling the old one down, following `maxSurge` and `maxUnavailable`. New pods get traffic only after the readiness probe passes. Rollback:
```bash
kubectl rollout status deploy/api
kubectl rollout history deploy/api
kubectl rollout undo deploy/api --to-revision=3
```
**Self-healing:** controllers keep reconciling the desired state. A crashed pod is restarted (by the kubelet) or recreated (by the ReplicaSet), and pods on dead nodes are rescheduled.
**HPA:** every 15s it compares current metrics to the target (e.g. 70% CPU of requests) and computes `desired = current × (currentMetric / target)`, within min and max replicas. It needs metrics-server and CPU requests set.

**Debugging pod states**
| State | Typical cause | Command / fix |
|---|---|---|
| CrashLoopBackOff | App error, bad config, OOM (137), failing liveness probe | `kubectl logs pod --previous`, `describe` → fix config, raise limits or probe delay |
| ImagePullBackOff | Wrong tag, private registry auth, no ECR permission or network | `describe` events → fix image, `imagePullSecrets`, node role, NAT/endpoint |
| Pending | Not enough CPU or memory, taints, nodeSelector, unbound PVC | `describe` → "0/3 nodes available" → scale nodes, fix affinity or StorageClass |

**IRSA on EKS**
1. The cluster has an IAM OIDC provider.
2. Create an IAM role whose trust policy allows `system:serviceaccount:<ns>:<sa>`.
3. Annotate the ServiceAccount: `eks.amazonaws.com/role-arn: arn:aws:iam::123:role/s3-reader`.
4. The pod uses that SA, so the AWS SDK swaps the projected token for temporary credentials.
This gives per-pod least privilege instead of every pod sharing the node role. **EKS Pod Identity** is the newer, simpler option (an association created via the API with no OIDC setup).
