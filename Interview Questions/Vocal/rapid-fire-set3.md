# ⚡ Rapid Fire: Set 3 (100 Q&A: scenario-style one-liners)

> Format: "What would you do / use when…?" These train fast decision-making in an interview. They are new questions, not in Set 1 or Set 2.

## Decide fast: AWS (1–30)
1. Need a static IP for a partner allow-list in front of HTTP apps? → NLB with Elastic IPs in front of the ALB, or Global Accelerator.
2. Need to run a container for 5 minutes once a day? → ECS Fargate scheduled task (EventBridge Scheduler) or Lambda (container image) if under 15 minutes.
3. Private EC2 needs to reach S3 without NAT cost? → S3 gateway VPC endpoint.
4. Users must upload large files directly to S3 from the browser? → Presigned PUT URLs or multipart upload.
5. Need sub-millisecond reads for sessions? → ElastiCache Redis (or DynamoDB + DAX).
6. Need to decouple an order API from slow processing? → SQS queue + workers.
7. One event must reach 5 consumers? → SNS fan-out to SQS queues, or an EventBridge rule.
8. Need a cron job in AWS with no server? → EventBridge Scheduler → Lambda.
9. Need to run a command on 200 instances without SSH? → SSM Run Command.
10. Need to find who deleted a security group? → CloudTrail event history (`DeleteSecurityGroup`).
11. Need to detect public S3 buckets across the org? → AWS Config rule + Security Hub / IAM Access Analyzer.
12. RDS storage is filling up? → Turn on storage autoscaling and investigate growth (logs, bloat).
13. Need an encrypted copy of an unencrypted RDS? → Snapshot → copy with KMS → restore.
14. EBS volume needs more space? → Modify the volume online → `growpart` → `resize2fs` / `xfs_growfs`.
15. An instance type needs to change? → Stop → change type → start (EBS-backed only).
16. Lost an EC2 key pair? → SSM Session Manager or EC2 Instance Connect; or detach the root volume, edit `authorized_keys`, reattach.
17. Need cross-region DR for S3? → Cross-Region Replication (versioning required).
18. App needs a DB with unpredictable spiky traffic? → Aurora Serverless v2 or DynamoDB on-demand.
19. Need to block SQL injection at the edge? → AWS WAF managed rules on the ALB or CloudFront.
20. Need DDoS protection? → Shield Standard (free, automatic); Shield Advanced for critical apps.
21. Need a central place for multi-account logins? → IAM Identity Center (SSO).
22. Need to restrict all accounts to 2 regions? → An SCP with an `aws:RequestedRegion` deny.
23. Need to know your monthly spend trend by team? → Cost allocation tags + Cost Explorer.
24. Alert if spend exceeds $1000? → AWS Budgets alert.
25. Need a private DNS name inside the VPC? → Route 53 private hosted zone.
26. Two VPCs have overlapping CIDRs but need one service shared? → PrivateLink.
27. Need lowest-latency storage for a single DB instance? → io2 Block Express EBS (or instance store for scratch data).
28. Need shared storage for 10 Linux instances? → EFS.
29. Need shared storage for Windows? → FSx for Windows File Server.
30. Need to migrate 50TB offline? → Snowball Edge.

## Decide fast: Kubernetes / containers (31–50)
31. Need one pod per node for log shipping? → DaemonSet.
32. Need a run-once DB migration in K8s? → A Job (or a Helm pre-upgrade hook).
33. Need the pod to wait until the DB is up? → An init container, or app-level retry.
34. Need to keep at least 2 pods up during node drain? → PodDisruptionBudget `minAvailable: 2`.
35. Need GPU pods only on GPU nodes? → Taint the GPU nodes + toleration + nodeSelector.
36. Need to spread replicas across AZs? → `topologySpreadConstraints` on `topology.kubernetes.io/zone`.
37. Need to restrict a namespace to 10 CPUs? → ResourceQuota.
38. Need default limits for pods without them? → LimitRange.
39. Need to see why a pod restarted? → `kubectl describe pod` (Last State, reason, exit code).
40. Need pod logs from all replicas? → `kubectl logs -l app=api --all-containers --prefix`.
41. Need to quickly test a service from inside the cluster? → `kubectl run tmp --rm -it --image=busybox -- sh`.
42. Need to change an image without editing YAML (emergency)? → `kubectl set image deploy/api api=repo/api:1.2.3`, then commit the change to Git after.
43. Need to restart all pods of a deployment? → `kubectl rollout restart deploy/api`.
44. Need TLS certs automatically? → cert-manager (Let's Encrypt) or ACM on the ALB Ingress.
45. Need secrets from AWS Secrets Manager in pods? → External Secrets Operator or the Secrets Store CSI driver.
46. Need to block all traffic between namespaces? → A default-deny NetworkPolicy.
47. Need autoscaling on queue length? → KEDA (SQS scaler).
48. Node disk filling up with images? → Kubelet image garbage collection thresholds; prune; bigger root volume.
49. Container must not run as root? → `securityContext.runAsNonRoot: true` + Pod Security Admission `restricted`.
50. Image works locally but crashes on Graviton nodes? → Architecture mismatch; build multi-arch with `docker buildx --platform linux/amd64,linux/arm64`.

## Decide fast: Terraform / CI/CD (51–70)
51. Need the same infra in 3 regions? → One module + provider aliases, or a stack per region.
52. Need to stop accidental deletion of prod DB? → `prevent_destroy` + `deletion_protection = true`.
53. Need to see what a variable resolves to? → `terraform console`.
54. Plan shows changes you didn't make? → Drift or a provider upgrade; check with `-refresh-only`.
55. Two engineers applied at once? → State locking prevents it; make sure the backend has locking.
56. Need to block untagged resources? → `default_tags` in the provider + an OPA/Checkov policy in CI.
57. Need to run only infra changes on PRs touching `infra/`? → `on: pull_request: paths: ["infra/**"]`.
58. Need to reuse one workflow across 20 repos? → Reusable workflow (`workflow_call`).
59. Need to cancel older runs on the same branch? → `concurrency: { group: ${{ github.ref }}, cancel-in-progress: true }`.
60. Need a job to run only on tags? → `on: push: tags: ["v*"]`.
61. Need to pass an artifact between jobs? → `actions/upload-artifact` / `download-artifact`.
62. A secret is needed only in prod? → An environment-scoped secret on the `production` environment.
63. CI flaky test blocks everyone? → Quarantine it (skip + ticket), fix the root cause; don't just retry forever.
64. Need to sign images? → Cosign / AWS Signer, and verify at admission.
65. Need an SBOM? → Syft or `docker buildx --sbom`.
66. Need to deploy only after staging tests pass? → `needs:` + environment protection rules.
67. Need to roll back an ECS service quickly? → Update the service to the previous task definition revision (or the circuit breaker does it automatically).
68. Need to deploy Lambda safely? → Aliases + CodeDeploy traffic shifting (`Canary10Percent5Minutes`).
69. Need to keep Docker builds fast in GHA? → `docker/build-push-action` with `cache-from: type=gha`.
70. Need to release notes automatically? → Conventional commits + release-please / semantic-release.

## Decide fast: Linux / troubleshooting (71–85)
71. `Too many open files`? → Raise `ulimit -n` / `LimitNOFILE=` in the systemd unit; check for fd leaks (`ls /proc/<pid>/fd | wc -l`).
72. `Connection refused`? → Nothing is listening on that port (or a local firewall is rejecting) → `ss -lntp`.
73. `Connection timed out`? → Network path blocked: SG, NACL, route, or firewall silently dropping.
74. `Name or service not known`? → DNS problem → check `/etc/resolv.conf`, `dig`.
75. `Permission denied` running a script? → `chmod +x`, or the filesystem is mounted `noexec`.
76. `Read-only file system`? → Filesystem errors triggered a remount ro → check `dmesg`, fsck.
77. OOM killer killed the app? → `dmesg -T | grep -i oom` → add memory, fix the leak, set limits.
78. Time drift breaking auth tokens? → chrony/NTP (Amazon Time Sync `169.254.169.123`).
79. A server reboots randomly? → `last -x`, `journalctl -b -1`, check kernel panics and hardware status checks.
80. SSL error "certificate has expired"? → Renew (ACM auto-renews DNS-validated certs) and monitor expiry.
81. `x509: certificate signed by unknown authority`? → Missing CA bundle in the container (`ca-certificates` package).
82. High `%st` (steal) in top? → Noisy hypervisor neighbour / exhausted burstable credits → change the instance type.
83. Many TIME_WAIT connections? → Normal for short connections; use keep-alive / connection pooling.
84. App slow only on the first request? → Cold start / JIT / cache warm-up → add warm-up, readiness gating.
85. Need to know what changed on a server? → Check the CI/CD history, `rpm -qa --last`, CloudTrail, Config, and shell history.

## Decide fast: security, observability, behavioral (86–100)
86. Found an IAM user with `AdministratorAccess` and unused keys? → Disable the keys, review with Access Analyzer's last-accessed data, then remove.
87. Need to know which permissions a role actually uses? → IAM Access Analyzer policy generation from CloudTrail.
88. Need to rotate the DB password automatically? → Secrets Manager rotation Lambda.
89. Dependency with a critical CVE? → Assess exploitability → patch/upgrade → rebuild image → redeploy; track it.
90. Need audit evidence for SOC2? → AWS Audit Manager + Config + CloudTrail.
91. Dashboard shows average latency fine but users complain? → Look at p99 and per-endpoint/per-region breakdowns.
92. Logs too expensive? → Lower log levels, sample debug logs, shorter retention, archive to S3 (Infrequent Access log class).
93. Need to trace a request across 6 services? → OpenTelemetry + X-Ray, propagate the trace ID.
94. Alert fired but auto-resolved in 1 minute, many times a day? → Tune it (longer evaluation window, M-of-N datapoints) or delete it.
95. Need a status page during incidents? → Update a status page (Statuspage/Atlassian) on a schedule and communicate proactively.
96. You don't know an answer in the interview? → Say so honestly, explain how you'd find out, and reason from first principles.
97. Asked about a tool you haven't used? → Map it to one you have ("Haven't used Jenkins in prod; I've built the same with GitHub Actions…").
98. Asked about your weakness? → A real one + what you're doing about it.
99. Asked for salary expectations? → Give a researched range; mention flexibility for the role.
100. "Any questions for us?" → Ask about on-call load, deploy frequency, biggest reliability challenge, team structure.
