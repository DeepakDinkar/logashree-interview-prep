# 🏢 Company Deep Dive: Comcast, Optum, DHL, QuestGlobal, Prodapt, GlobalLogic, IBM, L&T / LTIMindtree

> 15 questions per company, with model answers. Each set reflects that company's domain and the question patterns candidates commonly report. They are **typical questions, not verified transcripts**.
> Pairs with [`real-company-scenarios.md`](./real-company-scenarios.md). 🔥 = high priority.

---

## Comcast 🔥 (media/telecom at massive scale: streaming, Kubernetes, observability, on-call)

**C1. 🔥 Video streaming errors spike every evening at 8 PM. How do you investigate?**
Correlate the spike with traffic: it's likely saturation. Check CDN cache-hit ratio (a drop means the origin is overloaded), origin CPU and connections, ALB `TargetResponseTime`, and DB connection pool exhaustion. Fix: scale out ahead of the peak with scheduled scaling, increase cache TTLs, and add a request-count-based autoscaling policy.

**C2. How do you design alerting for a service used by millions?**
SLO-based burn-rate alerts. Page on a fast burn (e.g. 2% of the monthly budget in 1 hour). Open a ticket on a slow burn. Use per-region dashboards and synthetic canaries (CloudWatch Synthetics) that test real user journeys.

**C3. 🔥 What is a runbook and what does a good one contain?**
Step-by-step response for one alert: what the alert means, the impact, dashboards and log queries to check, mitigation commands (rollback, scale, failover), escalation contacts, and verification steps. Link it directly from the alert.

**C4. A Kubernetes node goes NotReady. What happens and what do you check?**
After about 5 minutes (the default eviction toleration), pods on it are evicted and rescheduled. Check `kubectl describe node` (MemoryPressure, DiskPressure, PIDPressure), kubelet logs (`journalctl -u kubelet`), the container runtime, and on EKS, the EC2 status checks. Cordon and drain it, then replace the node.

**C5. How do you do capacity planning?**
Use historical peak metrics and growth trends, load-test to find the breaking point per instance or pod, keep headroom (e.g. 30%), and review quarterly. Plan around known events (big sports finals, launches).

**C6. Explain an on-call rotation you were part of and how you reduced pages.**
Use STAR and give numbers: e.g. "We cut weekly pages from 40 to 8 by deleting non-actionable alerts, adding auto-remediation (restarting a stuck worker via an SSM document), and fixing the top 3 root causes."

**C7. How do you roll out a config change safely across 50 clusters?**
GitOps (ArgoCD ApplicationSets) with progressive waves: 1 canary cluster → 10% → 50% → 100%, with automated health checks between waves and an automatic halt on alarms.

**C8. What's the difference between Prometheus pull and CloudWatch push?**
Prometheus scrapes `/metrics` endpoints on an interval (pull). It's good for dynamic Kubernetes targets through service discovery. CloudWatch receives metrics that are pushed by agents or SDKs. Many teams use Amazon Managed Prometheus + Grafana for Kubernetes and CloudWatch for AWS services.

**C9. A Kafka consumer group is lagging. What do you do?**
Check the consumer lag metric, then whether consumers are slow (processing time, GC) or too few. You can add consumers up to the partition count. Beyond that, add partitions. Also check for rebalancing storms (a `session.timeout` that is too low).

**C10. 🔥 DNS resolution intermittently fails inside Kubernetes.**
Check CoreDNS pod health and CPU, scale CoreDNS or use NodeLocal DNSCache, and check the `ndots:5` setting causing extra lookups (use FQDNs ending in `.`). On EKS, check VPC DNS limits (1,024 packets/sec per ENI).

**C11. How do you test resilience?**
Chaos engineering: AWS Fault Injection Service or Litmus to kill pods, add latency, or simulate an AZ failure, run in staging first and then in prod during game days, with a clear hypothesis and abort conditions.

**C12. How do you handle a noisy neighbour in a shared cluster?**
ResourceQuotas and LimitRanges per namespace, requests and limits on every pod, PriorityClasses, and dedicated node pools (taints) for heavy workloads.

**C13. Explain the CDN cache invalidation trade-off.**
Invalidations cost money and take time to propagate. It's better to use versioned file names (`app.3f9a.js`) with long TTLs and invalidate only `index.html`.

**C14. A deployment is half-done when the pipeline crashes. What's the state and how do you recover?**
Kubernetes keeps reconciling whatever spec was last applied, so check `kubectl rollout status`. Either re-run the pipeline (deploys should be idempotent) or run `rollout undo`. Never patch prod by hand without recording it in Git.

**C15. Behavioral: tell me about a time you improved reliability.**
Give a metric: e.g. availability went from 99.5% to 99.95% after adding multi-AZ, readiness probes and circuit breakers.

---

## Optum / UnitedHealth 🔥 (healthcare: compliance, HIPAA, Azure + AWS, Jenkins/GHA, Terraform)

**O1. 🔥 What is HIPAA and how does it affect your infrastructure?**
HIPAA is the US law that protects health data (PHI). In infrastructure terms: use only HIPAA-eligible services under a BAA, encrypt PHI at rest and in transit, use least-privilege access with MFA, keep audit logs (CloudTrail, kept 6+ years under policy), keep backups, and have breach-notification processes.

**O2. How do you prove to auditors that encryption is enforced?**
AWS Config rules (`rds-storage-encrypted`, `s3-bucket-server-side-encryption-enabled`, `encrypted-volumes`), Security Hub compliance reports, and SCPs that deny creating unencrypted resources. Evidence can be exported through Audit Manager.

**O3. How do you log access to sensitive data?**
CloudTrail data events for S3, RDS database activity streams or pgaudit, VPC Flow Logs, and centralised logs in a separate log-archive account with S3 Object Lock so nobody can delete them.

**O4. 🔥 A developer needs temporary prod access to debug. How do you allow it safely?**
Just-in-time access: a break-glass role with approval (IAM Identity Center with time-limited permission sets), session recording through SSM Session Manager, read-only by default, and automatic expiry.

**O5. Jenkins pipeline: declarative vs scripted?**
Declarative (`pipeline { stages { ... } }`) is structured and easy to read and validate. Scripted is full Groovy and more flexible. Prefer declarative and put shared logic in shared libraries.

**O6. How do you secure Jenkins?**
Disable anonymous access, use RBAC or matrix authorisation, store secrets in the Credentials plugin or Vault, run builds on agents (never on the controller), keep plugins updated, and enable CSRF protection.

**O7. Azure vs AWS equivalents (Optum is hybrid).**
| AWS | Azure |
|---|---|
| EC2 | Virtual Machines |
| S3 | Blob Storage |
| VPC | VNet |
| IAM role | Managed Identity |
| EKS | AKS |
| CloudWatch | Azure Monitor |
| Secrets Manager | Key Vault |
| CloudFormation | ARM/Bicep |

**O8. How do you mask PHI in logs?**
Use structured logging with redaction filters in the app (e.g. a logback masking pattern), and avoid logging request bodies. CloudWatch Logs data protection policies can detect and mask sensitive data such as SSNs.

**O9. 🔥 Explain your backup and restore strategy for a patient database.**
Automated RDS backups (35-day retention) plus AWS Backup plans with cross-region and cross-account copies and vault lock. Restores are **tested** quarterly with a documented RTO/RPO.

**O10. What's the difference between a vulnerability scan and a penetration test?**
A vulnerability scan is automated and finds known CVEs (Inspector, Trivy). A pentest is a manual, simulated attack that exploits chains of weaknesses. Both are required in regulated environments.

**O11. How do you patch 500 EC2 instances?**
SSM Patch Manager with patch baselines and maintenance windows, rolled out in waves (dev → stage → prod), with compliance reports. Or use immutable infrastructure: build new AMIs with Packer and roll them through the ASG.

**O12. Write a SQL query to find duplicate patient records by email.**
```sql
SELECT email, COUNT(*) FROM patients GROUP BY email HAVING COUNT(*) > 1;
```

**O13. How do you manage Terraform for many teams?**
A private module registry, policy as code (Sentinel or OPA/conftest), and separate state per team or environment. CI enforces `checkov` and requires approvals.

**O14. What's data residency and how do you enforce it?**
Data must stay in specific regions. Enforce it with an SCP that uses the `aws:RequestedRegion` condition to deny other regions, and disable cross-region replication where it isn't allowed.

**O15. Behavioral: how do you handle a compliance finding that blocks a release?**
Assess the risk with security, fix it if it's quick, or get a documented, time-bound exception with compensating controls. Never bypass it silently.

---

## DHL (logistics: global, integration-heavy, event-driven, cost-focused)

**D1. 🔥 Design a shipment-tracking system that ingests millions of scan events per day.**
Scanners send events to API Gateway or IoT Core, which feeds Kinesis Data Streams. Lambda or a consumer on ECS validates and enriches each event, then writes it to DynamoDB (`shipmentId` as PK, timestamp as SK). Raw data is archived through Firehose to S3 for analytics (Athena). Customer notifications go out through EventBridge and SNS.

**D2. Kinesis vs SQS for these events.**
Kinesis gives ordered events per shard, replay, and multiple consumers, which suits streams. SQS is a simple work queue where each message is consumed once. For tracking events, Kinesis (or MSK) fits better.

**D3. How do you handle partner integrations that send files over SFTP?**
AWS Transfer Family stores the files in S3. An S3 event triggers Lambda or Step Functions to validate, transform and load the data. Bad files go to a quarantine prefix and trigger an alert.

**D4. 🔥 The API is slow for users in Asia but fine in Europe.**
Latency comes from distance. Use CloudFront in front of the API, Route 53 latency-based routing to a second region, and DynamoDB Global Tables for local reads.

**D5. How do you make a batch job reliable?**
Make it idempotent and checkpointed. Run it with AWS Batch or Step Functions with retries and a DLQ, send an alert on failure, and add a heartbeat alarm if it doesn't run at all (CloudWatch alarm on missing data).

**D6. How would you reduce data-transfer costs?**
Keep traffic within the same AZ where possible, use VPC endpoints instead of the NAT, use CloudFront (cheaper egress plus caching), compress payloads, and avoid cross-region chatty calls.

**D7. Explain idempotency with an example.**
A retry of "create shipment" must not create 2 shipments. The client sends an `Idempotency-Key`, and the server stores the key and the result in DynamoDB with a conditional write. Repeats return the stored result.

**D8. What's the saga pattern?**
Distributed transactions as a series of local steps with compensating actions on failure (e.g. book a slot → reserve a truck → if billing fails, release the truck and slot). Step Functions is a good fit.

**D9. How do you version APIs without breaking partners?**
URI or header versioning (`/v2/`), additive-only changes inside a version, deprecation notices with a sunset period, and contract tests.

**D10. How do you monitor a system made of many integrations?**
Correlation IDs across every hop, business KPIs as metrics (scans/minute, a drop to 0 means an alert), DLQ depth alarms, and end-to-end synthetic tests.

**D11. Shell: find all CSV files in incoming/ older than 1 day that have fewer than 2 lines (empty uploads).**
```bash
find incoming/ -name "*.csv" -mtime +1 -exec sh -c '[ $(wc -l < "$1") -lt 2 ] && echo "$1"' _ {} \;
```

**D12. How would you migrate an on-prem Oracle DB to AWS?**
Assess with the Schema Conversion Tool (to Aurora PostgreSQL) or keep Oracle on RDS. Use DMS for the full load plus CDC to keep it in sync, then cut over in a short window and plan the rollback.

**D13. What is a DLQ and how do you handle messages there?**
A dead-letter queue holds messages that failed after N retries. Alarm on its depth, inspect the messages, fix the bug, then redrive them (SQS has built-in DLQ redrive).

**D14. Blue/green for a stateful service?**
Separate the database from the app. Both colours share the DB, so schema changes must be backward-compatible. Switch traffic at the ALB or Route 53.

**D15. Behavioral: a cross-team integration is failing and nobody owns it.**
Take ownership of coordination: set up a call, share the logs and evidence, agree on a fix and an owner, and document it.

---

## QuestGlobal (engineering services: aerospace/auto, embedded + cloud, Jenkins, Linux, Python)

**Q1. 🔥 Write a Python script to check the HTTP status of a list of URLs.**
```python
import requests
for url in open("urls.txt").read().split():
    try:
        r = requests.get(url, timeout=5)
        print(url, r.status_code)
    except requests.RequestException as e:
        print(url, "DOWN", e)
```

**Q2. How do you build firmware/C++ projects in CI?**
A Docker image with the toolchain (gcc, cmake, cross-compilers) so builds are reproducible. Cache build outputs (ccache), store artifacts in Artifactory or S3, and run unit tests and static analysis (cppcheck).

**Q3. Jenkins master/agent architecture?**
The controller schedules work and holds config. Agents (static, Docker, or Kubernetes pods via the Kubernetes plugin) run the builds. Label agents by capability (`linux-arm`, `windows`).

**Q4. What is a Jenkinsfile shared library?**
Reusable Groovy steps in a separate repo (`vars/buildApp.groovy`), loaded with `@Library('ci-lib') _`. It keeps pipelines consistent across teams.

**Q5. 🔥 A Jenkins build is stuck "waiting for executor".**
All executors are busy or no agent has the matching label. Agents may be offline (check disk space and the JNLP connection). Add agents, fix the labels, or use ephemeral cloud agents.

**Q6. How do you manage large binary artifacts?**
An artifact repository (Artifactory or Nexus) with retention policies, Git LFS for assets in the repo, and S3 lifecycle rules for archives.

**Q7. Explain the Linux boot process.**
BIOS/UEFI → bootloader (GRUB) → kernel + initramfs → systemd (PID 1) → targets and units → login.

**Q8. How do you set environment variables permanently?**
Per user: `~/.bashrc` or `~/.profile`. System-wide: `/etc/environment` or a script in `/etc/profile.d/`. For a service: `Environment=` in its systemd unit.

**Q9. Write a systemd unit for a Python app.**
```ini
[Unit]
Description=My App
After=network.target
[Service]
User=app
WorkingDirectory=/opt/app
ExecStart=/usr/bin/python3 app.py
Restart=on-failure
[Install]
WantedBy=multi-user.target
```
Enable it with `systemctl daemon-reload && systemctl enable --now myapp`.

**Q10. Git: how do you manage a release branch with hotfixes?**
Branch `release/2.1` from main, apply fixes there, tag `v2.1.1`, then cherry-pick or merge the fixes back to main.

**Q11. How do you ensure a build is reproducible?**
Pin dependency versions and the base image digest, use lock files, build in containers, and avoid "latest".

**Q12. What is static code analysis and which tools have you used?**
Analysis of source code without running it: SonarQube, cppcheck, pylint, CodeQL. Set it as a quality gate in CI.

**Q13. How would you automate test reports?**
JUnit XML output → Jenkins junit plugin or a GitHub Actions test-report action, published per build, with trend graphs.

**Q14. Explain Ansible inventory, roles and idempotency.**
The inventory lists hosts and groups. Roles are reusable task bundles (tasks, handlers, templates, vars). Idempotency means running a playbook twice changes nothing the second time.

**Q15. Behavioral: explaining a technical issue to a non-technical stakeholder.**
Use an analogy, focus on the impact and the plan, and avoid jargon.

---

## Prodapt (telecom: network automation, K8s, CI/CD, Python, CNFs)

**P1. 🔥 What are CNF and VNF?**
A VNF (virtual network function) is a network function such as a firewall or router running in a VM. A CNF (cloud-native network function) is the same thing running in containers on Kubernetes. Telecom operators are moving to CNFs for scaling and CI/CD.

**P2. How would you automate configuration of 100 network devices?**
Ansible with network modules (e.g. `ios_config`) or Python with Netmiko/NAPALM. Back up the config first, apply in batches, and validate the result.

**P3. Explain Helm chart structure and how you'd template per-environment values.**
A chart has `Chart.yaml`, `values.yaml` and `templates/`. Pass a values file per environment: `helm upgrade --install app ./chart -f values-prod.yaml`. Keep secrets out of the values files.

**P4. 🔥 How do you upgrade a Helm release and roll back?**
`helm upgrade app ./chart --atomic --timeout 5m`. `--atomic` rolls back automatically on failure. Roll back manually with `helm rollback app 3`, and see versions with `helm history app`.

**P5. What is a Kubernetes Operator?**
A custom controller plus a CRD that encode operational knowledge (e.g. install, back up and fail over a database automatically).

**P6. Explain SNMP vs streaming telemetry.**
SNMP is polling-based and older. Streaming telemetry (gNMI) pushes metrics in near real time, so it scales better.

**P7. Python: parse JSON from an API and print the names of items with status "down".**
```python
import requests
data = requests.get("https://api/devices", timeout=10).json()
print([d["name"] for d in data if d.get("status") == "down"])
```

**P8. What's a NetworkPolicy and why use it?**
A pod-level firewall in Kubernetes. Start with default-deny and allow only the flows you need (e.g. frontend → api on 8080). It requires a CNI that supports it, such as Calico, or the VPC CNI with network policy enabled.

**P9. Multus or multiple network interfaces in K8s: why do telecoms need it?**
CNFs often need separate networks for control, data and management planes. Multus attaches multiple NICs to a pod.

**P10. How do you test infrastructure code?**
Lint (tflint, ansible-lint), unit tests (`terraform test`, molecule for Ansible), integration tests in an ephemeral environment, and policy checks (OPA).

**P11. Explain REST methods and idempotency.**
GET, PUT and DELETE are idempotent. POST isn't. PATCH is not necessarily idempotent.

**P12. How do you troubleshoot packet loss between two pods?**
Check that both pods are Ready, then NetworkPolicies, then the CNI pod logs (aws-node). Test from inside the pod with `kubectl exec` and `curl`/`nc`. Check MTU mismatches and node-level SGs (SGs for pods).

**P13. GitLab CI vs GitHub Actions basics.**
GitLab CI uses `.gitlab-ci.yml` with stages, jobs and runners. GitHub Actions uses workflows, jobs, steps and runners. The concepts are equivalent; the syntax differs.

**P14. What's the 12-factor app principle you rely on most?**
Config in the environment, stateless processes, and logs as event streams to stdout.

**P15. Behavioral: working with offshore and onsite teams.**
Overlap hours, a clear written handover, a shared runbook, and async updates in tickets.

---

## GlobalLogic (Hitachi: product engineering, microservices, AWS/GCP, strong design rounds)

**G1. 🔥 Design CI/CD for a monorepo with 30 services.**
Use path-based change detection (`dorny/paths-filter`, Nx, Bazel) so only affected services build. Use reusable workflows and a build matrix over the changed services, and version each image independently.

**G2. Monolith to microservices migration: how?**
Strangler fig pattern: put an API gateway or ALB in front and move one bounded context at a time behind new routes. Each service gets its own database eventually, and you keep data in sync with events during the transition.

**G3. Synchronous vs asynchronous communication between services.**
Synchronous (REST/gRPC) is simple, but the services are coupled: if one is down, the caller fails. Asynchronous (SQS, SNS, Kafka) decouples them and absorbs spikes, with eventual consistency. Use async for anything non-interactive.

**G4. 🔥 What is a circuit breaker?**
After N failures to a dependency, stop calling it for a cooldown period and return a fallback, which prevents cascading failures. Tools: Resilience4j, or a service mesh such as Istio or App Mesh.

**G5. Service mesh: what does it give you?**
mTLS between services, retries and timeouts, traffic splitting for canaries, and observability, all without changing app code (sidecars, or ambient mode in Istio).

**G6. How do you handle configuration across environments for microservices?**
Externalised config: SSM, AppConfig, or a ConfigMap per environment. Feature flags through AppConfig or LaunchDarkly. Never bake config into the image.

**G7. Explain the CAP theorem with an AWS example.**
During a network partition you choose either consistency or availability. DynamoDB uses eventually consistent reads by default (AP-leaning) but offers strongly consistent reads (CP-leaning, within a region).

**G8. Database per service: how do you run reports that need joins?**
Stream changes (CDC: DMS or Debezium) into a reporting store (Redshift, OpenSearch) or build read models (CQRS).

**G9. 🔥 How do you secure service-to-service calls?**
mTLS through a mesh, IAM auth (SigV4) for AWS APIs, JWTs with audience checks, and network segmentation (SGs, NetworkPolicies).

**G10. GCP equivalents to know.**
| AWS | GCP |
|---|---|
| EC2 | Compute Engine |
| EKS | GKE |
| S3 | Cloud Storage |
| Lambda | Cloud Functions/Run |
| IAM roles | Service accounts |
| CloudWatch | Cloud Monitoring/Logging |

**G11. Rate limiting design.**
Token bucket at the API Gateway (usage plans and throttling), plus WAF rate-based rules. For per-user limits in the app, use a Redis counter with a TTL.

**G12. How do you load test and what do you measure?**
k6, JMeter or Locust. Measure throughput, p95/p99 latency and error rate as load increases, and find the saturation point and which resource saturates first.

**G13. Explain eventual consistency to a product manager.**
"Your order shows up in the history a second or two later, but it's never lost."

**G14. Coding: reverse the words in a string (common warm-up).**
`" ".join(s.split()[::-1])`

**G15. Behavioral: tell me about a design decision you'd change in hindsight.**
Show reflection: what you knew then, what you learned, and what you'd do now.

---

## IBM 🔥 (consulting + hybrid cloud: OpenShift, Ansible, Terraform, multi-cloud, client-facing)

**I1. 🔥 What is OpenShift and how does it differ from Kubernetes?**
Red Hat's enterprise Kubernetes distribution. It adds built-in CI/CD (Tekton), image builds (S2I), Routes (in addition to Ingress), stricter security by default (no root containers, SCCs), an integrated registry and a web console. On AWS it's available as ROSA.

**I2. What's a Security Context Constraint (SCC)?**
OpenShift's control over what a pod may do (run as root, use host networking, and so on). By default, `restricted` forces a random non-root UID. That's why many Docker Hub images fail on OpenShift.

**I3. 🔥 Ansible: write a playbook that installs and starts nginx.**
```yaml
- hosts: web
  become: true
  tasks:
    - name: Install nginx
      ansible.builtin.package: { name: nginx, state: present }
    - name: Start nginx
      ansible.builtin.service: { name: nginx, state: started, enabled: true }
```

**I4. Ansible: handlers, vars precedence, vault?**
Handlers run only when a task notifies them (e.g. restart nginx after a config change). Extra vars (`-e`) have the highest precedence. Ansible Vault encrypts secrets in files: `ansible-vault encrypt vars.yml`.

**I5. What's hybrid cloud and what challenges come with it?**
On-prem and public cloud together. Challenges: networking (VPN or Direct Connect, overlapping CIDRs), identity federation, consistent tooling (Terraform, Ansible, OpenShift everywhere), data gravity and latency, and governance.

**I6. How do you connect on-prem to AWS?**
Site-to-Site VPN (quick, over the internet, up to about 1.25 Gbps per tunnel) or Direct Connect (dedicated, consistent latency, takes weeks to provision). Use both: DX as the primary link and VPN as backup. Terminate on a Transit Gateway.

**I7. Explain Tekton.**
A Kubernetes-native CI/CD framework where Tasks, Pipelines and PipelineRuns are CRDs, and each step runs in a container. It's used by OpenShift Pipelines.

**I8. 🔥 A client asks: "Why should we move to the cloud?"**
Agility (minutes instead of weeks to provision), elasticity (pay for what you use), managed services (less ops work), global reach, and resilience. Be honest about the costs: egress, skills and refactoring. Recommend a phased migration with a business case.

**I9. How do you estimate effort for a migration project?**
Discovery of the inventory, then classify apps with the 7Rs, then size by complexity (simple/medium/complex × hours), then add buffers for testing, cutover and hypercare.

**I10. What is Infrastructure as Code's biggest benefit to a client?**
Repeatable, reviewable, auditable environments: disaster recovery means re-applying the code, and changes go through PRs.

**I11. Terraform vs Ansible vs CloudFormation: what do you recommend for a multi-cloud client?**
Terraform for provisioning (multi-cloud), Ansible for configuration. CloudFormation is AWS-only.

**I12. How do you manage secrets across a hybrid estate?**
HashiCorp Vault as a central store, with dynamic database credentials, Kubernetes auth and audit logs. Or a cloud-native store per platform, synced with External Secrets.

**I13. Explain SLAs you have committed to a client.**
E.g. 99.9% availability, P1 response within 15 minutes and resolution in 4 hours, measured and reported monthly.

**I14. How do you handle a client escalation about downtime?**
Acknowledge it quickly, give status updates on a fixed schedule, restore service first, share the RCA within an agreed time (e.g. 48 hours) with preventive actions, and follow up.

**I15. Behavioral: handling scope creep in a project.**
Use change requests with an impact analysis on time and cost, prioritise with the client, and document the decisions.

---

## L&T Technology Services / LTIMindtree (service + engineering: AWS/Azure, DevOps fundamentals, scripting, client projects)

**L1. 🔥 Explain your current project's architecture end to end.**
Practise a 2-minute walkthrough: users → DNS/CDN → LB → compute → data → CI/CD → monitoring → security. Mention your exact ownership and numbers (see `project-walkthrough.md`).

**L2. What happens when you run `terraform apply`?**
Terraform refreshes state, builds the dependency graph, computes the diff, asks for confirmation, calls provider APIs in parallel (10 at a time by default), and writes the new state. The state lock is held throughout.

**L3. 🔥 Difference between ECS launch types EC2 and Fargate.**
EC2: you manage the instances (patching, scaling). It's cheaper at steady high utilisation and allows GPUs or daemons. Fargate: serverless, priced per task, no host access, and simpler.

**L4. How do you expose an app running on EC2 to the internet securely?**
Put an ALB in the public subnet and the instances in private subnets. Use HTTPS with an ACM certificate, WAF, and an instance SG that allows traffic only from the ALB SG.

**L5. Linux: difference between `/etc/hosts` and DNS?**
`/etc/hosts` is a local static mapping and is checked first (order set in `/etc/nsswitch.conf`). DNS is the network lookup.

**L6. What is a load balancer health check and what happens when it fails?**
The LB periodically calls a path such as `/health`. After N failures the target is marked unhealthy and receives no traffic. An ASG using ELB health checks replaces it.

**L7. Shell: print lines 10 to 20 of a file.**
`sed -n '10,20p' file` or `awk 'NR>=10 && NR<=20' file`.

**L8. How do you upgrade an EKS cluster?**
Upgrade one minor version at a time. Check deprecated APIs first (pluto or kubent), upgrade the control plane, then add-ons (CoreDNS, kube-proxy, VPC CNI), then node groups (rolling, or blue/green node groups). Test in non-prod first.

**L9. What's an AMI and how do you create a golden AMI?**
An AMI is a machine image template. To build a golden AMI, use Packer or EC2 Image Builder: start from a base image, install hardening and agents, test, and share or distribute it. Refresh it monthly with patches.

**L10. 🔥 How do you manage Azure DevOps pipelines? (common at LTIMindtree)**
`azure-pipelines.yml` with stages, jobs and steps, plus service connections to AWS or Azure, variable groups linked to Key Vault, and environments with approvals. It's similar to GitHub Actions.

**L11. Explain the difference between scaling up and scaling out.**
Up (vertical) means a bigger instance, has limits and needs downtime. Out (horizontal) means more instances, and the app must be stateless.

**L12. What is a bastion host and what's the modern alternative?**
A jump box in a public subnet used to SSH into private hosts. The modern alternative is SSM Session Manager: no open ports, IAM-controlled, and logged.

**L13. How do you check why a Lambda function failed?**
CloudWatch Logs for the function, the `Errors` and `Throttles` metrics, X-Ray traces, and the DLQ or on-failure destination for async invocations.

**L14. What is the difference between ELB, ALB, NLB and CLB?**
ELB is the family name. ALB is L7, NLB is L4, and CLB (Classic) is legacy.

**L15. Behavioral: why do you want to join us, and are you OK with client location or shifts?**
Be honest and positive. Mention interest in the client domain and learning, and clarify your flexibility up front.
