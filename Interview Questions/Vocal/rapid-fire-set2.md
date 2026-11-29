# ⚡ Rapid Fire: Set 2 (150 new Q&A, one or two lines each)

> These are new questions that aren't in `rapid-fire-200.md`. Cover the answer, say it out loud in under 15 seconds, then check.

## Linux (1–25)
1. Command to show the kernel version? → `uname -r`
2. What is PID 1? → init/systemd, the first process; it adopts orphan processes.
3. What does load average 4.0 on a 4-core machine mean? → All cores are fully busy, with nothing queued.
4. How do you see the open files of a process? → `lsof -p <pid>`
5. What's a zombie process? → A process that has finished, but its parent hasn't read its exit status yet. Fix it by fixing or restarting the parent.
6. What does `chmod 640` mean? → Owner rw, group r, others none.
7. What are SUID and sticky bit examples? → SUID: `/usr/bin/passwd`. Sticky bit: `/tmp`.
8. How do you see the last reboot time? → `last reboot` / `uptime -s`
9. Difference between `su` and `sudo`? → `su` switches user and needs that user's password. `sudo` runs one command as root using your own password, and it's logged.
10. Where are users stored? → `/etc/passwd`; password hashes are in `/etc/shadow`.
11. How do you check listening ports? → `ss -tulnp`
12. How do you follow a log live? → `tail -f` or `journalctl -fu svc`
13. Hard link limitation? → It can't cross filesystems and can't link to directories.
14. What does `nohup` do? → Keeps a process running after you log out.
15. How do you see which package owns a file? → `rpm -qf` / `dpkg -S`
16. What does `/proc` contain? → A virtual filesystem with kernel and process info.
17. How do you see memory per process? → `ps aux --sort=-%mem | head`
18. Difference between SIGTERM and SIGKILL? → SIGTERM (15) can be caught for a graceful shutdown. SIGKILL (9) can't be caught.
19. What's swap? → Disk used as overflow memory; it's slow.
20. How do you mount a new EBS volume? → `lsblk` → `mkfs -t xfs` → `mount` → add to `/etc/fstab` with `nofail`.
21. Which tool shows disk I/O? → `iostat -x` / `iotop`
22. How do you see DNS resolution? → `dig example.com` / `nslookup`
23. How do you test a TCP port? → `nc -zv host 443` / `curl -v telnet://host:443`
24. What is umask 022? → New files are created 644 and directories 755.
25. How do you check failed services? → `systemctl --failed`

## Shell (26–40)
26. What is `$?`? → The exit code of the last command.
27. What are `$#` and `$@`? → The argument count and all arguments.
28. What does `set -euo pipefail` do? → Exit on error, error on unset variables, and fail a pipeline if any part fails.
29. How do you read a file line by line? → `while IFS= read -r line; do ...; done < file`
30. Difference between `[ ]` and `[[ ]]`? → `[[ ]]` is a bash keyword with regex and safer quoting.
31. How do you get the 3rd column with a `:` separator? → `cut -d: -f3` or `awk -F: '{print $3}'`
32. How do you count unique lines? → `sort | uniq -c`
33. What does `xargs` do? → Builds command arguments from stdin.
34. How do you run something in the background? → `&`; see jobs with `jobs`; bring one back with `fg`.
35. What does `/dev/null` do? → Discards output.
36. Cron for every Monday at 2 AM? → `0 2 * * 1`
37. How do you debug a script? → `bash -x script.sh`
38. How do you set a default value for a variable? → `${VAR:-default}`
39. How do you make a script executable? → `chmod +x`, with a shebang `#!/bin/bash`.
40. What's a here-doc? → `cat <<EOF ... EOF` for multi-line input.

## Git (41–55)
41. Command to see who changed a line? → `git blame`
42. What does `git bisect` do? → Binary search to find the commit that introduced a bug.
43. Difference between `reset --soft`, `--mixed`, `--hard`? → `--soft` keeps changes staged, `--mixed` keeps them unstaged, `--hard` discards them.
44. Difference between `revert` and `reset`? → `revert` adds an undo commit (safe on shared branches). `reset` rewrites history.
45. What's a detached HEAD? → HEAD points to a commit, not a branch.
46. How do you delete a remote branch? → `git push origin --delete br`
47. What are `.gitignore` and `.gitattributes` for? → Files to ignore, and per-file settings such as line endings or LFS.
48. What's Git LFS? → Stores large binaries outside the repo history.
49. Lightweight vs annotated tag? → An annotated tag stores the author, date and message; use it for releases.
50. What's a protected branch? → A branch that requires PR reviews and passing checks, and blocks force pushes.
51. What's CODEOWNERS? → Automatically requests reviewers per path.
52. What is a fast-forward merge? → The branch pointer just moves forward; no merge commit is created.
53. How do you see a one-line graph log? → `git log --oneline --graph --all`
54. Difference between `git clean -fd` and `git checkout .`? → `clean -fd` removes untracked files. `checkout .` discards changes to tracked files.
55. What are submodules? → A repo nested inside another, pinned to a commit.

## AWS (56–90)
56. Max S3 object size? → 5TB; use multipart upload above 100MB.
57. S3 consistency model? → Strong read-after-write consistency.
58. S3 storage classes? → Standard, Intelligent-Tiering, Standard-IA, One Zone-IA, Glacier Instant/Flexible/Deep Archive.
59. What is a presigned URL? → A temporary URL that gives access to a private object.
60. What's in EC2 user data? → A script that runs on first boot.
61. Instance metadata endpoint? → `169.254.169.254`; use IMDSv2 (token-based).
62. Spot interruption notice? → 2 minutes.
63. What's an EBS snapshot? → An incremental backup stored in S3.
64. gp3 vs io2? → gp3 is general-purpose with configurable IOPS. io2 has high, durable IOPS for databases.
65. What's an ENI? → An elastic network interface: a virtual NIC.
66. What's an Elastic IP? → A static public IPv4 address. You're charged for it.
67. How many AZs per region (typical)? → 3 or more.
68. Reserved IPs per subnet? → 5.
69. What's a Gateway endpoint? → A free endpoint for S3 and DynamoDB, added through the route table.
70. What's an Interface endpoint? → A PrivateLink ENI for other services. It's charged.
71. ALB vs NLB vs GWLB? → ALB is L7 HTTP. NLB is L4 TCP/UDP with static IPs. GWLB is for inline security appliances.
72. Sticky sessions? → An ALB cookie that pins a user to one target.
73. Route 53 routing policies? → Simple, Weighted, Latency, Failover, Geolocation, Geoproximity, Multivalue, IP-based.
74. Alias vs CNAME? → An alias works at the zone apex and is free for AWS targets.
75. CloudFront OAC? → Lets only CloudFront read a private S3 bucket.
76. RDS Multi-AZ vs Read Replica? → Multi-AZ is a synchronous standby for HA. A read replica is asynchronous, for scaling reads.
77. Aurora vs RDS? → Aurora has 6 copies across 3 AZs, faster failover, up to 15 replicas, and storage that grows automatically.
78. DynamoDB capacity modes? → On-demand vs provisioned (with auto scaling).
79. DynamoDB partition key choice? → High cardinality, to avoid hot partitions.
80. What's ElastiCache for? → Redis/Memcached caching and sessions.
81. SQS vs SNS vs EventBridge? → SQS is a queue (pull). SNS is pub/sub fan-out (push). EventBridge is an event bus with rules and filtering.
82. Lambda max timeout? → 15 minutes.
83. Lambda cold start fix? → Provisioned concurrency, SnapStart (Java), or a smaller package.
84. Step Functions? → Serverless workflow orchestration.
85. KMS CMK vs AWS-managed key? → A CMK gives you control of the key policy, rotation and cross-account use.
86. Secrets Manager vs Parameter Store? → Secrets Manager has automatic rotation and costs money. Parameter Store is free for standard parameters, with no built-in rotation.
87. What's an SCP? → An Organizations guardrail that limits the maximum permissions, even for admins.
88. What's a permissions boundary? → The maximum permissions an IAM entity can have.
89. CloudTrail vs Config? → CloudTrail records who called which API. Config records resource configuration history and compliance.
90. What's the Trusted Advisor for? → Best-practice checks for cost, security, limits and more.

## Terraform (91–105)
91. `terraform init` does? → Downloads providers and modules and configures the backend.
92. What's the lock file? → `.terraform.lock.hcl`, which pins provider versions; commit it.
93. `depends_on` when? → For hidden dependencies that Terraform can't infer.
94. What are locals? → Named expressions that you reuse inside a module.
95. Data source? → Reads existing infrastructure (e.g. the latest AMI).
96. `sensitive = true`? → Hides the value in the CLI output, but it's still stored in state.
97. Provisioners? → Last resort; prefer user data or Ansible.
98. `terraform fmt` / `validate`? → Format the code / check the syntax.
99. `-target` usage? → Only for emergencies; it bypasses the full graph.
100. Dynamic block? → Generates repeated nested blocks (e.g. SG rules).
101. Workspace? → Multiple states from the same config.
102. `create_before_destroy`? → Creates the new resource before deleting the old one, to avoid downtime.
103. Provider alias? → Lets you use multiple regions or accounts in one config.
104. How do you import existing infra? → An `import` block or `terraform import`.
105. Terragrunt? → A wrapper that keeps backend and module config DRY across environments.

## Docker (106–117)
106. Image vs container? → The template vs a running instance.
107. COPY vs ADD? → ADD can also unpack tar files and fetch URLs; prefer COPY.
108. What's a dangling image? → An untagged layer; remove with `docker image prune`.
109. EXPOSE publishes a port? → No, it's documentation only; `-p` publishes it.
110. Volume vs bind mount? → A volume is managed by Docker. A bind mount maps a host path.
111. How do you limit container memory? → `--memory=512m`
112. HEALTHCHECK? → A command Docker runs to mark the container healthy or unhealthy.
113. Why not run as root? → If an attacker breaks out of the container, they get root on the host. Use `USER 1000`.
114. Layer caching tip? → Copy the dependency manifest first, then the source code.
115. `docker exec` vs `attach`? → `exec` starts a new process. `attach` connects to PID 1.
116. Distroless? → An image with no shell or package manager, so a minimal attack surface.
117. How do you scan an image? → `trivy image app:1.0`, or ECR scan-on-push.

## Kubernetes (118–135)
118. Control plane components? → API server, etcd, scheduler, controller-manager.
119. Node components? → kubelet, kube-proxy, container runtime.
120. Smallest deployable unit? → A pod.
121. Liveness vs readiness vs startup probe? → Liveness restarts the container. Readiness removes it from Service endpoints. Startup delays the other probes.
122. Namespace use? → Logical isolation plus quotas and RBAC.
123. What's an Ingress controller? → It implements Ingress rules (e.g. the AWS Load Balancer Controller or nginx).
124. PV vs PVC? → A PV is the storage resource. A PVC is a request for storage.
125. What's a taint/toleration? → A taint repels pods; a toleration lets a pod schedule there anyway.
126. Node affinity? → Prefers or requires certain nodes.
127. What's a PDB? → A PodDisruptionBudget: the minimum number of pods available during voluntary disruptions.
128. RBAC objects? → Role/ClusterRole + RoleBinding/ClusterRoleBinding.
129. How do you get a shell in a pod? → `kubectl exec -it pod -- sh`
130. Port-forward? → `kubectl port-forward svc/app 8080:80`
131. Helm? → A package manager for K8s that uses templated charts.
132. What's a Job/CronJob? → Run-to-completion tasks, either once or on a schedule.
133. What's an init container? → Runs before the app containers (e.g. waits for the DB).
134. Karpenter vs Cluster Autoscaler? → Karpenter provisions right-sized nodes directly and faster.
135. GitOps? → Git is the source of truth, and ArgoCD/Flux sync the cluster to it.

## CI/CD, Observability, Security, Networking (136–150)
136. DORA metrics? → Deployment frequency, lead time for changes, change failure rate, MTTR.
137. Artifact repository? → A store for build outputs: ECR, Nexus, Artifactory, CodeArtifact.
138. What's a self-hosted runner? → Your own machine or EC2 that runs CI jobs.
139. Feature flag? → Turns code on or off at runtime without a deploy.
140. Four golden signals? → Latency, traffic, errors, saturation.
141. RED vs USE? → RED is Rate/Errors/Duration for services. USE is Utilization/Saturation/Errors for resources.
142. MTTD vs MTTR? → Mean time to detect vs mean time to recover.
143. What's a blameless postmortem? → Focuses on systems and process, not on people.
144. OWASP Top 1? → Broken access control.
145. What's least privilege? → Only the minimum permissions needed.
146. Port numbers: SSH, HTTP, HTTPS, Postgres, MySQL, Redis? → 22, 80, 443, 5432, 3306, 6379.
147. TCP vs UDP? → TCP is reliable and ordered. UDP is fast with no guarantees (DNS, streaming).
148. What happens when you type a URL? → DNS → TCP handshake → TLS handshake → HTTP request → LB → app → response → render.
149. How many usable IPs in a /28 in AWS? → 16 − 5 = 11.
150. 301 vs 302 vs 401 vs 403 vs 502? → Permanent redirect, temporary redirect, unauthenticated, forbidden, bad gateway.
