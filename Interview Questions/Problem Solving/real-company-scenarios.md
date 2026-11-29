# 🏢 Company Scenario Questions with Full Answers (110 Qs, AWS DevOps / SRE, 4+ yrs)

> These questions follow patterns that candidates often report on Glassdoor, AmbitionBox, Indeed and InterviewBit for each company. They are **typical questions for each company, not verified transcripts**. Use them for practice, and check each answer against [`../../Definitions/`](../../Definitions/).
> Answer format: **Situation → Approach → Commands/Config → Outcome**. 🔥 = commonly reported.

---

## TCS 🔥

**1. 🔥 A production EC2 instance is at 100% CPU and the app is slow. What do you do?**
- Use `top`/`htop` to find the process that's using the CPU. Then run `ps -eo pid,ppid,cmd,%cpu --sort=-%cpu | head`.
- If it's a Java app, take a thread dump with `jstack <pid>` and look for hot threads. Check `/var/log/` and the app logs for errors or loops.
- Check the CloudWatch `CPUUtilization` history to tell a spike from steady growth. For T-series instances, check `CPUCreditBalance` because the instance may be throttled.
- Short-term fix: restart the bad process, or scale out the ASG. Long-term fix: fix the code, right-size the instance, and add a CloudWatch alarm at 80%.

**2. 🔥 Write a shell script that alerts when disk usage is above 80%.**
```bash
#!/bin/bash
THRESHOLD=80
df -hP | awk 'NR>1 {gsub("%","",$5); print $5, $6}' | while read use mount; do
  if [ "$use" -gt "$THRESHOLD" ]; then
    echo "ALERT: $mount at ${use}% on $(hostname)" | mail -s "Disk alert" ops@example.com
  fi
done
```
Schedule it with cron: `*/15 * * * * /opt/scripts/disk.sh`. In AWS, the better option is the CloudWatch Agent `disk_used_percent` metric with an alarm.

**3. Your Jenkins/GitHub Actions build passes locally but fails in CI. Why?**
Common causes: a different tool version (Node/Java), missing env vars or secrets, OS case-sensitive paths (macOS vs Linux), a dependency cache, or tests that depend on order or time. To fix it, pin versions (`.nvmrc`, `setup-java` with a version), run the same Docker image locally, and print `env` (masked) in the job.

**4. Explain the difference between a Security Group and a NACL with an example.**
- An SG is **stateful** and works at the instance/ENI level, with allow rules only. If inbound 443 is allowed, the return traffic is allowed automatically.
- A NACL is **stateless** and works at the subnet level. It has allow and deny rules that are evaluated in number order, so you must open ephemeral ports 1024-65535 for return traffic.
- Example: to block a malicious IP `203.0.113.5`, add a NACL deny rule 90. You can't do this with an SG because SGs have no deny rules.

---

## Cognizant 🔥

**5. 🔥 Terraform apply failed halfway. The state is locked and some resources were created. What now?**
1. Make sure no other apply is running, then run `terraform force-unlock <LOCK_ID>`. Only do this when you're sure.
2. Run `terraform plan` to see the drift. Resources that were created are already in state, and Terraform will continue from there.
3. If a resource exists in AWS but not in state, run `terraform import aws_s3_bucket.b my-bucket`. On TF 1.5+ you can use an `import {}` block instead.
4. Prevention: use an S3 backend with DynamoDB locking (or S3 native locking with `use_lockfile = true` on TF 1.10+), run applies only from CI, and keep small blast-radius stacks.

**6. How do you manage dev/stage/prod in Terraform?**
Use separate state per environment, either with directories (`envs/dev`, `envs/prod`) that call shared modules, or with workspaces. Directories plus separate AWS accounts are preferred for prod isolation. Put variables in `dev.tfvars`/`prod.tfvars` and promote the same module version from one environment to the next.

**7. A pod is in CrashLoopBackOff. Walk through it.**
`kubectl describe pod` → check events (OOMKilled? image pull? probe failure?) → `kubectl logs <pod> --previous` → check the exit code. Exit 137 means OOM, so raise the memory limit. Exit 1 means an app error, so check config, secrets and env. A failing liveness probe means you should increase `initialDelaySeconds`.

---

## Accenture 🔥

**8. 🔥 Design a CI/CD pipeline for a microservice that deploys to ECS.**
PR → lint + unit tests + SAST (e.g. CodeQL/Sonar) → build the Docker image → Trivy scan → push to ECR with tag `git-sha` → deploy to dev automatically → integration tests → manual approval → deploy to prod with ECS rolling or CodeDeploy blue/green → automatic rollback on a CloudWatch alarm. Use GitHub OIDC for AWS auth, so no long-lived keys are stored.

**9. A client wants to cut AWS cost by 30%. Where do you start?**
Use Cost Explorer to find the top services. Then: right-size using Compute Optimizer, use Savings Plans for the steady baseline, run Spot for stateless/batch work, schedule dev environments to shut down at night (saves about 65%), use S3 lifecycle rules to move data to IA/Glacier, delete unattached EBS volumes and old snapshots, replace NAT Gateway traffic with VPC endpoints, and move to gp3 instead of gp2 (about 20% cheaper).

**10. Explain blue/green vs canary vs rolling.**
- **Rolling** replaces instances in batches. It's cheap, but old and new versions run together for a while.
- **Blue/green** runs two full environments and switches traffic all at once. Rollback is instant, but it costs double for a short time.
- **Canary** sends 5–10% of traffic to the new version, watches the metrics, then increases. It has the smallest blast radius.

---

## Tech Mahindra

**11. Users can't reach an app behind an ALB (502/503/504). Debug it.**
- **502** means the target sent a bad response or closed the connection. Check the app logs and whether the keep-alive timeout is shorter than the ALB idle timeout.
- **503** means there are no healthy targets. Check the target group health and the health check path/port, and make sure the SG allows traffic from the ALB SG.
- **504** means the target timed out. Look for slow queries and compare the idle timeout.
- Turn on ALB access logs and check `HTTPCode_Target_5XX` vs `HTTPCode_ELB_5XX` to see whether the error comes from the target or the load balancer.

**12. Find the top 10 IPs hitting nginx.**
`awk '{print $1}' /var/log/nginx/access.log | sort | uniq -c | sort -rn | head -10`

---

## Deloitte

**13. 🔥 How do you secure secrets in a pipeline and in apps?**
- Store secrets in AWS Secrets Manager or SSM Parameter Store (SecureString, KMS-encrypted).
- ECS task definitions can reference them with `secrets: valueFrom: arn...`.
- GitHub Actions should use OIDC + `aws-actions/configure-aws-credentials`.
- Never put secrets in images or Git. Scan with gitleaks, and rotate secrets automatically.

**14. How do you ensure compliance across 50 AWS accounts?**
Use AWS Organizations with SCPs (for example, deny actions outside approved regions and deny disabling CloudTrail). Add an org-wide CloudTrail, AWS Config conformance packs, Security Hub, GuardDuty delegated admin, and Control Tower guardrails.

---

## Ford 🔥 (automotive and enterprise; GCP/AWS hybrid, Tekton/Jenkins, Terraform)

**15. 🔥 Walk through how your pipeline promotes an artifact from dev to prod without rebuilding.**
Build once, tag the image with its immutable digest, and promote the **same digest** by retagging it or updating the deploy manifest per environment. Each environment's config comes from parameters or secrets, not from the image. This guarantees that what was tested is exactly what runs in prod.

**16. A Terraform module change would recreate a prod RDS instance. How do you prevent it?**
- Read the plan for `-/+ destroy and then create`.
- Add `lifecycle { prevent_destroy = true }` to the resource.
- Use `moved {}` blocks for renames.
- Use `ignore_changes` for attributes that are managed outside Terraform.
- Require plan review in the PR (Atlantis or a plan comment).

---

## Infosys 🔥

**17. Explain Docker multi-stage build with an example and why it matters.**
```dockerfile
FROM maven:3.9-eclipse-temurin-17 AS build
WORKDIR /app
COPY pom.xml .
RUN mvn -q dependency:go-offline
COPY src ./src
RUN mvn -q package -DskipTests
FROM eclipse-temurin:17-jre-alpine
COPY --from=build /app/target/app.jar /app.jar
USER 1000
ENTRYPOINT ["java","-jar","/app.jar"]
```
The final image contains only the JRE and the jar, about 180MB instead of about 800MB. That means a smaller attack surface and faster pulls.

**18. Difference between CMD and ENTRYPOINT.**
ENTRYPOINT is the fixed executable. CMD sets default arguments that can be overridden. For example, with `ENTRYPOINT ["ping"]` and `CMD ["localhost"]`, `docker run img google.com` pings google.com.

---

## HCLTech / Wipro / Capgemini

**19. 🔥 A Linux server says "No space left on device" but `df` shows free space.**
The server has run out of inodes. Check with `df -i`, which usually shows millions of small files (session or cache files). Find them with `find / -xdev -type f | cut -d/ -f2-3 | sort | uniq -c | sort -rn | head`.
A second case: a deleted file is still held open by a process. Find it with `lsof +L1` and restart that process.

**20. Explain the Git branching strategy you used.**
Trunk-based: short-lived feature branches, PRs with required reviews and checks, squash merges, release tags `v1.4.0`, and hotfixes from a tag. GitFlow is for slower release cycles.

**21. How do you recover a deleted branch?**
Run `git reflog`, find the SHA, then `git checkout -b feature <sha>`.

---

## PayPal / Walmart / Amazon 🔥 (product-based: deeper design + coding)

**22. 🔥 Design a highly available, multi-region web app on AWS.**
- Route 53 latency or failover routing → CloudFront → ALB in 2 regions × 3 AZs → ECS/EKS with auto scaling.
- Aurora Global Database (cross-region replica with about 1s lag) and DynamoDB Global Tables for session data.
- S3 CRR for assets. Secrets replicated across regions.
- Health checks drive failover.
- Talk about RTO/RPO: with warm standby, RTO is minutes and RPO is seconds.

**23. Amazon Leadership Principles: "Tell me about a time you dove deep."**
Use STAR with metrics. Example: "Intermittent 504s only at 2 AM. I correlated ALB logs with RDS Performance Insights and found a backup window that was locking tables. I moved the backup window and added a read replica. 504s dropped to zero."

**24. Write a function to parse a log file and return the error count per hour (Python).**
```python
from collections import Counter
c = Counter()
with open("app.log") as f:
    for line in f:
        if " ERROR " in line:
            c[line[:13]] += 1   # '2026-11-29 14'
for hour, n in sorted(c.items()): print(hour, n)
```

**25. Your service's p99 latency doubled after a deploy and p50 is unchanged. What do you do?**
A tail-only slowdown points to GC pauses, a slow dependency, lock contention or cold caches. Compare traces (X-Ray) between the old and new versions and roll back if the SLO is burning. Then check the diff for new sync calls or N+1 queries.

---

## Comcast / Optum / DHL

**26. How do you set up monitoring and alerting from scratch?**
- Start from SLIs (latency, error rate, saturation) → set an SLO (e.g. 99.9%) → alert on error-budget burn rate, not on raw CPU.
- Use CloudWatch metrics + Logs Insights, plus dashboards per service.
- Send alerts through SNS to PagerDuty/Slack, and attach runbooks to each alert.

**27. (Optum, healthcare) How do you handle PHI data in AWS?**
Use HIPAA-eligible services and sign a BAA. Encrypt at rest with KMS CMKs and in transit with TLS 1.2+. Enable CloudTrail data events, use least-privilege IAM, use VPC endpoints to keep traffic private, and turn on Macie for S3 discovery.

---

## QuestGlobal / Prodapt / GlobalLogic / IBM / L&T / LTIMindtree

**28. Kubernetes Service types?**
- ClusterIP: internal only.
- NodePort: a port on every node.
- LoadBalancer: a cloud LB.
- Ingress: L7 routing for many services behind one LB.

**29. How do you do zero-downtime deployments in K8s?**
Use a rolling update with `maxUnavailable: 0, maxSurge: 1`, readiness probes, and a `preStop` sleep so the endpoints drain. Add a PodDisruptionBudget, and have the app shut down gracefully on SIGTERM.

**30. Explain an Ansible playbook vs a Terraform config.**
Terraform is declarative provisioning of infrastructure and keeps state. Ansible is configuration management (packages, files, services), agentless over SSH, and idempotent by design. Common split: Terraform creates the EC2, Ansible configures it. Or use golden AMIs built with Packer.

---

## Common to all: behavioral scenarios

**31. Tell me about a production outage you handled.** Use STAR: detection → mitigation first (rollback) → root cause → blameless postmortem → action items with owners.
**32. You disagree with your lead's design.** Bring data, propose a small PoC, and commit once a decision is made.
**33. Why are you leaving / why this company?** Keep it positive: growth, scale, and the company's tech.

---

# Part 2: Scenario questions 34–110

## Linux & shell scenarios (TCS, Infosys, Wipro, HCLTech, Capgemini) 🔥

**34. 🔥 A server is slow but CPU is low. What else do you check?**
Load average (`uptime`): if load is high and CPU is low, processes are waiting on I/O. Run `iostat -x 1` and look at `%iowait` and `await`. Check memory with `free -m` and `vmstat 1` (`si/so` > 0 means swapping). Then check network with `ss -s` and `sar -n DEV`. On AWS, check EBS `VolumeQueueLength` and BurstBalance on gp2 volumes.

**35. How do you find which process is using port 8080 and kill it?**
`sudo ss -lntp | grep 8080` or `sudo lsof -i :8080`, then `kill <pid>`. Use `kill -9` only if SIGTERM is ignored.

**36. 🔥 The /var partition is full. Clean it up safely.**
`du -xh /var --max-depth=2 | sort -rh | head`. Usually the cause is logs: run `journalctl --vacuum-size=500M`, then truncate the big log with `: > /var/log/app.log` instead of `rm`, because `rm` leaves the file open by the process. Fix it permanently with logrotate (`daily`, `rotate 7`, `compress`).

**37. Write a script that checks whether a service is running and restarts it if not.**
```bash
#!/bin/bash
SVC=nginx
if ! systemctl is-active --quiet "$SVC"; then
  systemctl restart "$SVC" && logger "$SVC restarted by watchdog"
fi
```

**38. Find files larger than 100MB modified in the last 7 days.**
`find / -xdev -type f -size +100M -mtime -7 -exec ls -lh {} \;`

**39. 🔥 Explain how you'd harden a new Linux server.**
Disable root SSH and password login (`PermitRootLogin no`, `PasswordAuthentication no`) and use keys or SSM Session Manager. Apply patches with `dnf update` or `unattended-upgrades`. Keep a minimal package set, firewall only the required ports, add fail2ban, and set up auditd. Use CIS benchmark AMIs.

**40. A cron job isn't running. Debug it.**
Check that the cron service is running (`systemctl status crond`), check the syntax at crontab.guru, and check `/var/log/cron`. Cron has a minimal PATH, so use absolute paths. Check script permissions (`chmod +x`), and redirect output (`>> /tmp/job.log 2>&1`) to see errors.

**41. Extract the 5xx count from an nginx log, grouped by URL.**
`awk '$9 ~ /^5/ {print $7}' access.log | sort | uniq -c | sort -rn | head`

**42. Replace "dev" with "prod" in every .conf file in a directory.**
`sed -i 's/\bdev\b/prod/g' /etc/app/*.conf`. Test it first without `-i`.

**43. Difference between a process and a thread, and how do you see threads?**
A process has its own memory space. Threads share the memory of their process. To see threads, use `ps -eLf` or `top -H -p <pid>`.

**44. 🔥 SSH to a server suddenly fails with "Permission denied (publickey)". Why?**
Common causes: the wrong user (`ec2-user` vs `ubuntu`), the wrong key, `~/.ssh` permissions not set to 700/600, `authorized_keys` overwritten, or the disk is full. Recover by using EC2 Instance Connect or SSM to fix the keys, or detach the volume, mount it on another instance and fix it there.

**45. Write a script that backs up a directory to S3 daily and keeps 7 days.**
```bash
#!/bin/bash
set -euo pipefail
TS=$(date +%F)
tar czf /tmp/app-$TS.tgz /opt/app/data
aws s3 cp /tmp/app-$TS.tgz s3://my-backups/app/
rm -f /tmp/app-$TS.tgz
```
For retention, add an S3 lifecycle rule that expires objects after 7 days instead of writing deletion logic in the script.

---

## Git scenarios (Cognizant, Accenture, Capgemini, LTIMindtree)

**46. 🔥 You committed a secret and pushed it. What now?**
1. **Rotate the secret immediately.** This is the most important step.
2. Remove it from history with `git filter-repo --path secrets.env --invert-paths` or BFG, then force-push and tell the team to re-clone.
3. Add pre-commit gitleaks and turn on GitHub push protection so it doesn't happen again.

**47. You committed to main instead of a feature branch (not pushed).**
`git branch feature` → `git reset --hard HEAD~1` → `git checkout feature`.

**48. Squash the last 3 commits.**
`git rebase -i HEAD~3`, then mark the commits as `squash`. Or `git reset --soft HEAD~3 && git commit`.

**49. cherry-pick: when would you use it?**
To move a hotfix commit from main to a release branch: `git cherry-pick <sha>`.

**50. git stash scenario.**
You're mid-work and need an urgent fix: `git stash` → switch branch and fix → come back → `git stash pop`.

**51. What happens in `git pull --rebase` and why do teams prefer it?**
It replays your local commits on top of the remote ones, so the history is linear and there are no merge commits.

---

## AWS scenarios (Amazon, Deloitte, Accenture, Optum, Ford, DHL) 🔥

**52. 🔥 An EC2 instance in a private subnet can't reach the internet for `yum update`.**
Check that the route table has `0.0.0.0/0 → NAT Gateway`, the NAT is in a *public* subnet with an IGW route, the SG allows outbound traffic, and the NACL allows outbound plus the ephemeral return ports. For S3 or DynamoDB traffic, use a gateway endpoint instead.

**53. 🔥 You can't SSH to a new EC2 instance in a public subnet.**
Check the public IP, the IGW route, an SG that allows 22 from *your* IP, the NACL, the right key and user, and that instance status checks pass. Better: use SSM Session Manager, so no port 22 is needed.

**54. An S3 bucket returns 403 Access Denied for a role that has s3:GetObject.**
Look for an explicit deny in the bucket policy, an SCP or a permissions boundary. Check that the resource ARN includes `/*`, that the KMS key policy allows `kms:Decrypt`, and whether the object is owned by another account. Use IAM Policy Simulator and the CloudTrail error details.

**55. 🔥 RDS CPU is at 100%.**
Use Performance Insights to find the top SQL. Add missing indexes (check with `EXPLAIN ANALYZE`), kill runaway queries, add read replicas for read traffic, and use RDS Proxy for connection storms. Scale up the instance class only as a short-term fix.

**56. The app can't connect to RDS from ECS.**
The RDS SG should allow 5432/3306 *from the ECS task SG*. Also check: same VPC or routing, the correct endpoint, credentials from Secrets Manager, a DB parameter that forces SSL, and that the DB is in "available" status.

**57. 🔥 Design a DR strategy with RTO 1 hour and RPO 15 minutes.**
Use pilot light: replicate data continuously to the second region (Aurora Global DB or cross-region snapshots every 15 minutes, S3 CRR) and keep the infrastructure in Terraform, ready to scale up. Failover with Route 53. Test it with game days.
The four DR tiers, from cheapest to most expensive: Backup/Restore (hours) → Pilot light (10s of minutes) → Warm standby (minutes) → Active-active (near 0).

**58. Lambda times out when calling an external API.**
A Lambda in a VPC needs a NAT for internet access. Raise the timeout, add retries with backoff, check concurrency throttling, and move the client creation outside the handler so connections are reused.

**59. Users across the globe complain of a slow static site.**
Put S3 + CloudFront with OAC in front of it, set caching headers, turn on compression, and use Route 53 alias records.

**60. 🔥 How do you allow a Lambda in account A to read S3 in account B?**
Create a role in B that trusts A's role and grants `s3:GetObject`. The Lambda in A calls `sts:AssumeRole`. Alternatively, give the bucket a policy that allows A's role ARN, and if KMS is used, update the key policy too.

**61. An Auto Scaling Group keeps terminating and launching instances (flapping).**
The health check is failing. Check whether the ELB health check runs before the app is ready (raise the health check grace period), whether the user-data script failed, and whether the target group path is wrong. To debug, look at the activity history, then suspend `ReplaceUnhealthy` so you can inspect an instance.

**62. SQS messages are processed twice.**
Standard queues deliver at least once. If the visibility timeout is shorter than the processing time, the message reappears. Fix it by making the visibility timeout at least 6× the processing time, making consumers idempotent (a dedup key in DynamoDB), or using a FIFO queue with deduplication. Add a DLQ for poison messages.

**63. How would you migrate an on-prem app to AWS?**
Use the 7Rs (Rehost, Replatform, Refactor, Repurchase, Retire, Retain, Relocate). Run discovery, plan migration waves, use MGN for lift-and-shift, DMS for databases, and DataSync for files. Cut over with DNS and keep a rollback plan.

**64. 🔥 Someone deleted a production S3 object. How do you prevent it and recover?**
If versioning is on, restore the previous version (delete the delete marker). For prevention: versioning, MFA delete, Object Lock (compliance mode), least-privilege IAM, and replication to a backup account.

**65. VPC peering vs Transit Gateway vs PrivateLink.**
- Peering: 1:1, non-transitive, good for a few VPCs.
- TGW: a hub-and-spoke for many VPCs plus VPN/Direct Connect.
- PrivateLink: exposes a single service privately without sharing the whole network, and works with overlapping CIDRs.

**66. Explain EBS vs EFS vs S3 with use cases.**
- EBS is block storage for one instance in one AZ (DB disk).
- EFS is shared NFS across AZs (shared content for many instances).
- S3 is object storage (backups, static assets, data lake).

---

## Terraform scenarios (Cognizant, Ford, Deloitte, GlobalLogic, Optum) 🔥

**67. 🔥 Someone changed an SG manually in the console. What happens on the next apply?**
`terraform plan` shows the drift and the apply reverts it to the code. To detect drift, run a scheduled `terraform plan -detailed-exitcode` in CI (exit code 2 means drift) and alert on it. Prevent it with SCPs or read-only console access for prod.

**68. How do you rename a resource without destroying it?**
`moved { from = aws_instance.old  to = aws_instance.new }` (TF 1.1+), or `terraform state mv`.

**69. count vs for_each: which is safer and why?**
With `count`, items are keyed by index, so removing a middle item shifts every index and recreates resources. `for_each` keys by a stable string, so only the removed item is destroyed.

**70. How do you pass outputs between stacks?**
`data "terraform_remote_state"`, or better, SSM parameters or data sources (`data "aws_vpc"` with tag filters) so the stacks stay loosely coupled.

**71. 🔥 A state file got corrupted or deleted.**
S3 versioning on the state bucket lets you restore the previous version. Without it, re-import the resources. This is why versioning and encryption on the backend bucket are mandatory.

**72. How do you write a reusable module?**
Inputs in `variables.tf` with types, validation and descriptions; outputs in `outputs.tf`; no provider block in the module; pinned versions; examples and README; tagged releases (`?ref=v1.2.0`); and tests with `terraform test` or Terratest.

**73. Difference between `terraform refresh`, `plan -refresh-only`, and `apply -replace`.**
`plan -refresh-only` shows changes made outside Terraform and lets you accept them into state; it replaces `refresh`, which is deprecated. `apply -replace=aws_instance.web` forces a resource to be recreated; it replaces `taint`.

**74. Terraform plan wants to replace an EC2 instance because the AMI data source updated. Fix it.**
Pin the AMI ID, or add `lifecycle { ignore_changes = [ami] }` and roll AMIs through the ASG launch template instead.

---

## Docker & Kubernetes scenarios (Infosys, Walmart, PayPal, Comcast, Prodapt, IBM) 🔥

**75. 🔥 A container exits immediately after `docker run`.**
`docker ps -a` shows the exit code, and `docker logs <id>` shows the output. Usually the main process ended or failed: a shell script that finishes, a missing env var, or the wrong CMD. A container lives only as long as PID 1. Debug with `docker run -it --entrypoint sh img`.

**76. The image is 1.2GB. Reduce it.**
Use a multi-stage build, a slim/alpine/distroless base, `.dockerignore`, and combine RUN layers while cleaning caches (`rm -rf /var/lib/apt/lists/*`). Install production dependencies only.

**77. Containers on the same host can't talk to each other by name.**
On the default bridge network there's no DNS. Create a user-defined network (`docker network create app`) or use docker compose, which creates one automatically.

**78. 🔥 A pod is stuck in Pending.**
`kubectl describe pod` shows the scheduling events. Common causes: insufficient CPU or memory (scale nodes, or Cluster Autoscaler/Karpenter), node selector or taint mismatch, or a PVC that's unbound (wrong StorageClass or AZ).

**79. ImagePullBackOff.**
Check for a wrong image name or tag, a private registry with no `imagePullSecret`, the EKS node role missing ECR permissions, or no NAT or VPC endpoint to reach ECR.

**80. 🔥 A pod gets OOMKilled repeatedly.**
Exit code 137. Raise the memory limit based on real usage (`kubectl top pod`, metrics), fix leaks, and for Java set `-XX:MaxRAMPercentage=75`. Set requests equal to limits for critical pods to get the Guaranteed QoS class.

**81. A service is not reaching pods.**
`kubectl get endpoints svc`. If it's empty, the selector labels don't match the pod labels, or the pods aren't Ready. Also check targetPort vs containerPort, and NetworkPolicies.

**82. How do pods on EKS get AWS permissions?**
Use IRSA: an OIDC provider plus a ServiceAccount annotated with a role ARN. Or use EKS Pod Identity (the newer option). Never use node-role-wide permissions.

**83. Explain requests vs limits and what happens when they're exceeded.**
The scheduler places pods by requests. Going over the CPU limit throttles the container; going over the memory limit gets it OOMKilled.

**84. HPA isn't scaling.**
Check that metrics-server is installed, that the pods have CPU requests (HPA computes % of request), and `kubectl describe hpa` for `<unknown>` metrics.

**85. 🔥 Deployment vs StatefulSet vs DaemonSet.**
- Deployment: stateless replicas.
- StatefulSet: stable names and per-pod PVCs (DBs, Kafka).
- DaemonSet: one pod per node (log or monitoring agents).

**86. How do you roll back a bad deployment in K8s?**
`kubectl rollout undo deployment/app` (or `--to-revision=N`), and check `kubectl rollout history`. In GitOps (ArgoCD), revert the Git commit instead.

**87. ECS vs EKS: when would you choose each?**
ECS is simpler, AWS-native and has lower ops overhead. EKS gives portability, the K8s ecosystem (Helm, operators) and multi-cloud skill reuse, but costs more to operate.

**88. An ECS service's tasks keep stopping.**
Check the "Stopped reason" in the console: essential container exit, health check failure, OOM, or no permission to pull from ECR or read secrets (task *execution* role).

---

## CI/CD scenarios (Accenture, Ford, Walmart, Tech Mahindra, Wipro)

**89. 🔥 The pipeline takes 40 minutes. Speed it up.**
Cache dependencies (`actions/cache`, Docker layer cache with BuildKit), run tests in parallel (matrix or sharding), run only the affected modules (path filters), use bigger or self-hosted runners, and skip redundant stages on docs-only changes.

**90. A deployment succeeded but the app is broken in prod. How do you stop this?**
Add smoke tests after deploy, canary analysis, automatic rollback on alarms, contract and integration tests in staging, and feature flags.

**91. How do you handle database migrations in CI/CD?**
Use versioned migrations (Flyway/Liquibase) that run as a separate step before the deploy, and keep them backward-compatible (expand/contract): add the column → deploy code → backfill → remove the old column later.

**92. Jenkins vs GitHub Actions.**
Jenkins is self-hosted with a plugin-heavy setup and more maintenance, and is flexible. GitHub Actions is SaaS, YAML-based, integrated with PRs, and has a marketplace of actions. Teams often migrate to GHA to cut ops overhead.

**93. How do you version artifacts?**
Use SemVer tags for releases and the git SHA for every build. Images are immutable: never reuse `latest` in prod.

---

## Observability & incident scenarios (Optum, Comcast, Amazon, PayPal, DHL)

**94. 🔥 It's 3 AM and you're paged: error rate is 20%. Walk through it.**
Acknowledge the page → check what changed (recent deploy? config? dependency status page?) → roll back if a deploy caused it → check dashboards (which endpoint, which AZ) → logs and traces → communicate on the incident channel every 15 minutes → resolve → write a postmortem.

**95. How would you find the slowest endpoint from logs?**
Logs Insights: `stats avg(duration), pct(duration,99) by path | sort pct(duration,99) desc`.

**96. How do you monitor memory on EC2?**
EC2 doesn't publish memory by default. Install the CloudWatch Agent to get `mem_used_percent`.

**97. What's distributed tracing and why does it matter?**
A trace ID is propagated across services, so you can see the time spent in each hop (X-Ray, OpenTelemetry). This makes it fast to find which microservice is slow.

---

## Security scenarios (Deloitte, PayPal, Optum, IBM)

**98. 🔥 GuardDuty alerts that an EC2 instance is communicating with a crypto-mining IP.**
Isolate the instance by swapping its SG to a deny-all forensic SG, snapshot the EBS volume for forensics, revoke its role sessions, and find the entry point (an open port? leaked keys?). Rebuild from a clean AMI, and don't fix it in place.

**99. AWS access keys leaked on GitHub.**
Deactivate the keys immediately, check CloudTrail for activity by that key, delete any resources the attacker created, then rotate. Long-term, move to roles and OIDC so there are no static keys.

**100. How do you enforce that all S3 buckets are encrypted and not public?**
Account-level Block Public Access, an SCP, AWS Config rules (`s3-bucket-public-read-prohibited`) with auto-remediation, and Checkov in Terraform CI.

**101. IAM role vs resource-based policy.**
An identity policy is attached to who acts. A resource policy is attached to what is accessed (S3, KMS, SQS) and can grant cross-account access without assuming a role.

---

## Design & system thinking (Amazon, Walmart, PayPal, Ford, GlobalLogic)

**102. 🔥 Design a CI/CD platform for 200 microservices.**
Use reusable workflow templates (GitHub reusable workflows), central security scanning, ECR repos per service, GitOps with ArgoCD per cluster, environment promotion with PRs, golden-path templates (Backstage), and a central dashboard for DORA metrics.

**103. Design log aggregation for 500 servers.**
Agents (Fluent Bit / CloudWatch Agent) → Kinesis Firehose → S3 (cheap, long-term) + OpenSearch (search for 7–30 days). Add index lifecycle rules, structured JSON logs, and correlation IDs.

**104. An e-commerce site must handle 10× traffic on sale day.**
Load test in advance. Pre-warm by scaling the ASG/ECS minimum capacity ahead of time, use CloudFront caching, read replicas and ElastiCache, queue the writes (SQS), set rate limits with WAF, and use feature flags to switch off non-critical features.

**105. Design a URL shortener on AWS (Amazon/Walmart favourite).**
API Gateway → Lambda → DynamoDB (`shortId` as the PK). Generate IDs with base62 of a counter or a hash. CloudFront caches redirects (301/302), and TTL deletes expired links.

---

## More behavioral (all companies, Amazon LPs especially)

**106. Tell me about automation you built that saved time.** Give numbers, e.g. "Terraform modules cut environment creation from 3 days to 40 minutes."
**107. A time you made a mistake in production.** Own it, explain how you fixed it fast, and what guardrail you added so it can't happen again.
**108. How do you handle a tight deadline with competing priorities?** Prioritise by impact, communicate the trade-offs early, and cut scope rather than quality.
**109. How do you keep up with technology?** AWS re:Invent sessions, certifications, home labs, and blogs. Give one specific example.
**110. Where do you see yourself in 3 years?** Senior SRE or platform engineer owning reliability for critical systems.
