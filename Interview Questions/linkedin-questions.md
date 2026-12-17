# 💼 LinkedIn Interview Questions — with Answers

> Real questions shared on LinkedIn, grouped by company. Answers are pitched at a **~4 years DevOps Engineer** level. Read the `→` line first (the one-line answer), then the `Ans:` paragraph (what to say out loud), then the example.
> Many questions repeat across companies. Repeats point back to the first full answer (e.g. *"Same as WALMART Q17"*).

🟡 mid · 🔴 advanced · 🔥 common

---

## WALMART

### 🔹 1. Linux + Shell Scripting
1. 🟡🔥 How do you troubleshoot a node under heavy load during peak traffic? → Check load vs cores, then CPU / memory / disk / network one by one. **Mitigate first, root-cause later.**

    Ans: First I compare the load average with the number of cores (`uptime`, `nproc`). Then I check each resource in turn. `top` tells me whether CPU time goes to the app (`us`), the kernel (`sy`) or I/O wait (`wa`). `vmstat` shows the run queue, `iostat` shows disk saturation, `free -m` and `dmesg` show memory pressure and OOM kills, and `ss -s` shows connection counts. I also check whether a deploy or cron job lines up with the spike. During peak traffic I protect users first: scale out, cordon the node or kill a runaway job. I dig into the root cause after things are stable.

    ```bash
    uptime; nproc
    ps -eo pid,cmd,%cpu,%mem --sort=-%cpu | head
    vmstat 1 5; iostat -xz 1 3
    ```

    Example: During a sale, a node with 8 cores showed a load of 60, with 45% I/O wait. `iotop` showed a log-shipping agent re-reading rotated files. Restarting it and fixing the logrotate config brought the load back to about 6.

2. 🟡🔥 Write a Bash script to clean temp files and alert when disk crosses 80%. → Loop over `df`, clean old temp files when usage ≥ 80%, then send an alert.

    Ans: The script reads disk usage per mount point from `df`. When a mount crosses the threshold, it deletes temp files older than 2 days, re-checks usage and posts the before/after numbers to Slack. I run it from cron every 10 minutes.

    ```bash
    #!/usr/bin/env bash
    set -euo pipefail
    THRESHOLD=80
    df -hP -x tmpfs -x devtmpfs | awk 'NR>1 {gsub("%","",$5); print $5, $6}' |
    while read -r usage mount; do
      if (( usage >= THRESHOLD )); then
        find /tmp /var/tmp -type f -mtime +2 -delete 2>/dev/null || true
        new=$(df -P "$mount" | awk 'NR==2{gsub("%","",$5);print $5}')
        curl -s -X POST -d "{\"text\":\"$(hostname) $mount was ${usage}%, now ${new}%\"}" "$SLACK_WEBHOOK"
      fi
    done
    ```

### 🔹 2. Docker + Containers
3. 🟡🔥 How do you debug ImagePullBackOff and CrashLoopBackOff at scale? → ImagePull = can't *get* the image. CrashLoop = image runs but the process keeps *dying*. At scale, look for the **shared** cause.

    Ans: ImagePullBackOff means the kubelet can't pull the image. The usual causes are a wrong tag, a missing image, missing registry credentials, or no network path to the registry. CrashLoopBackOff means the container starts and then exits again and again. That is usually an app error, a bad config or secret, a failing liveness probe, or an OOM kill. I start with `kubectl describe pod` for the events and `kubectl logs --previous` for the crashed container's output. When many pods fail at the same time, the cause is usually shared: a registry outage, an expired pull secret, a bad base image or a broken common ConfigMap.

    ```bash
    kubectl get pods -A | grep -E 'ImagePull|CrashLoop'
    kubectl describe pod <pod> -n <ns>          # Events section
    kubectl logs <pod> -n <ns> --previous       # why it crashed
    ```

4. 🟡 How do you handle a traffic spike during a sale event? → **Prepare before** (load test, pre-scale, warm caches). **Protect during** (autoscale, rate limit, turn off extras).

    Ans: For a known event, most of the work happens before the day. We load test at 2–3x the expected peak, raise HPA `minReplicas` and node capacity in advance, warm caches and the CDN, add DB read replicas, and freeze code changes. During the event, HPA and the cluster autoscaler handle the remaining growth. Rate limiting protects the backend, and feature flags let us switch off non-critical features such as recommendations.

    Example: For Black Friday we raised `minReplicas` from 4 to 20 a day early and added 2 read replicas.

### 🔹 3. Kubernetes
5. 🟡🔥 Explain HPA and scaling on queue depth vs CPU. → HPA adds or removes pods based on a metric. CPU suits web APIs. **Queue depth** suits workers, using KEDA.

    Ans: HPA checks metrics about every 15 seconds and works out the replica count with `desired = current × (currentMetric / target)`. CPU works well for request-driven APIs. A queue worker, though, can sit at low CPU while thousands of messages pile up, because it is waiting on I/O. For workers I scale on queue length (SQS messages or Kafka lag) using KEDA, so the pod count follows the backlog.

    ```yaml
    apiVersion: keda.sh/v1alpha1
    kind: ScaledObject
    metadata: { name: order-worker }
    spec:
      scaleTargetRef: { name: order-worker }
      minReplicaCount: 2
      maxReplicaCount: 50
      triggers:
      - type: aws-sqs-queue
        metadata: { queueURL: https://sqs.us-east-1.amazonaws.com/123/orders, queueLength: "100", awsRegion: us-east-1 }
    ```

6. 🔴 How do you run zero-downtime deployments for 100+ services? → Bake it into a **shared Helm chart**: rolling update, readiness probes, graceful shutdown, PDBs.

    Ans: With 100+ services, you can't rely on every team getting this right, so we put it in a shared Helm chart that all services use. The chart sets a rolling update with `maxUnavailable: 0`, so old pods stay until new ones are ready. It adds readiness probes so traffic only goes to healthy pods, and a `preStop` sleep so pods drain in-flight requests before shutting down. It also adds PodDisruptionBudgets for node maintenance. DB migrations must be backward compatible. Critical services also go through a canary with Argo Rollouts.

    ```yaml
    strategy: { type: RollingUpdate, rollingUpdate: { maxUnavailable: 0, maxSurge: 25% } }
    lifecycle: { preStop: { exec: { command: ["sh","-c","sleep 10"] } } }
    ```

### 🔹 4. GitOps + Delivery
7. 🟡🔥 How does ArgoCD or Flux keep clusters in sync with Git? → A controller in the cluster **pulls** Git, compares it with the live state and applies the difference.

    Ans: ArgoCD runs inside the cluster and checks the Git repo every few minutes (or immediately on a webhook). It renders the manifests from Helm or Kustomize, compares them with what is running and applies any difference. With `selfHeal` turned on, it reverts manual `kubectl` changes. With `prune` turned on, it deletes resources that were removed from Git. CI never touches the cluster. It only updates the image tag in Git.

    ```yaml
    syncPolicy: { automated: { prune: true, selfHeal: true } }
    ```

8. 🟡 How do you roll back when live state drifts from Git? → Git is the truth: **`git revert`** the change, and self-heal fixes manual drift.

    Ans: The normal rollback is a `git revert` on the GitOps repo, and ArgoCD then syncs the cluster back to the previous version. If someone changed the cluster by hand, self-heal puts it back to what Git says. In an emergency I can use `argocd app rollback`, but I pause auto-sync first, otherwise ArgoCD re-applies the bad version. Afterwards I update Git to match.

### 🔹 5. Cloud + Infrastructure
9. 🔴 How do you design multi-region HA for a retail platform? → Two regions, each multi-AZ, with Route 53 failover and data replicated across regions (Aurora Global / DynamoDB Global Tables).

    Ans: Each region runs the full stack across multiple AZs (EKS behind an ALB). Route 53 health checks, or Global Accelerator, send users to a healthy region, and CloudFront serves static content. The app tier is stateless, so the data layer is the hard part. Aurora Global Database replicates with about 1 second of lag and can fail over in under a minute. DynamoDB Global Tables hold carts and sessions, and S3 replication covers files. Both regions are built from the same Terraform, and we run failover drills regularly.

    Example: Checkout targets RTO 5 min and RPO about 1 second.

10. 🟡 How do you plan capacity for predictable peak events? → Last year's peak + growth, load test to find RPS per pod, add 30% headroom.

    Ans: I start from last year's peak traffic plus the business growth forecast. A load test tells me how many requests per second one pod can handle. From those two numbers I calculate the pods needed and add about 30% headroom. Then I pre-scale nodes, raise AWS service quotas, and size the DB and cache to match.

    Example: Last year peaked at 12k RPS. With 25% growth that is 15k RPS. One pod handles 300 RPS, so we need 50 pods, or 65 with headroom.

### 🔹 6. Terraform + IaC
11. 🟡 How do you structure modules for many teams? → Platform team publishes **versioned modules**. App teams use them with **pinned versions**.

    Ans: The platform team owns reusable modules such as `vpc`, `eks` and `rds` in a separate repo or private registry, with semantic version tags. Each app team calls those modules from its own environment folders and pins a specific version, so a module change never surprises anyone. The modules have secure defaults and required tags built in.

    ```hcl
    module "rds" {
      source = "git::https://github.com/org/tf-modules.git//rds?ref=v2.3.1"
      env    = "prod"
      team   = "checkout"
    }
    ```

12. 🟡🔥 How do you manage state and drift across environments? → Separate **remote, locked, encrypted** state per env. Run a **scheduled `plan`** to detect drift.

    Ans: Each environment and component has its own state file in S3, with locking, encryption and versioning turned on. Splitting state keeps the blast radius small and plans fast. For drift, a scheduled CI job runs `terraform plan -detailed-exitcode` every night. Exit code 2 means something changed outside Terraform, and the job alerts us. We then either update the code or re-apply to put things back, and we limit console write access so it doesn't happen again.

### 🔹 7. Monitoring + Observability
13. 🔴 How do you design alerting for a large microservice fleet? → **Page on symptoms** (errors, latency, SLO burn), not causes like CPU. Route by team, group alerts, add a runbook link.

    Ans: A page should mean users are affected and a human must act. So we page on error rate, latency and SLO burn rate. Things like high CPU go to a ticket or dashboard. Every service gets the same standard alerts from a shared template. Alertmanager routes them by `team` label and groups related alerts, so one outage doesn't send 100 pages. Every alert links to a runbook.

    ```yaml
    - alert: HighErrorRate
      expr: sum(rate(http_requests_total{code=~"5.."}[5m])) by (service) / sum(rate(http_requests_total[5m])) by (service) > 0.02
      for: 5m
      labels: { severity: page }
    ```

14. 🟡 How do you use traces to find a bottleneck across services? → Open a slow trace and look at the waterfall for the **longest span** or calls that run **one after another**.

    Ans: With OpenTelemetry, each request carries a trace ID through every service. In Jaeger, Tempo or X-Ray, I filter for the slowest traces and open the waterfall view. That shows which service or DB call takes the time, and whether calls run one after another when they could run in parallel.

    Example: Checkout took 2.5 seconds. The trace showed 40 separate calls to the inventory service, one per item. Switching to a single batch call brought it down to 300 ms.

### 🔹 8. Scenario
15. 🔴🔥 Checkout latency spikes during peak. Walk me through your response. → Open an incident, check **what changed**, find the slow hop, **mitigate**, then postmortem.

    Ans: First I acknowledge the alert, open an incident channel and check how many users are affected. Next I check what changed: if there was a recent deploy or config change, rolling it back is the fastest fix. If nothing changed, I use per-service metrics and traces to find which hop is slow. Then I check for saturation: pods at their limits, HPA at max, DB connections, cache hit rate, the payment gateway. To mitigate, I scale out, switch off non-critical features or fail over. I keep stakeholders updated and write a blameless postmortem afterwards.

16. 🔴 A region goes unhealthy. How do you fail over with minimal impact? → Route 53 health checks shift traffic, promote the DB in the healthy region, and **fail back only when stable**.

    Ans: Route 53 health checks or Global Accelerator move traffic to the healthy region automatically. I make sure that region has the capacity to take the load, then promote its database (Aurora Global failover). I stop background jobs in the bad region so both regions don't write the same data. I watch error rates and keep stakeholders informed. I fail back only after the root cause is fixed and the data is back in sync. This only goes smoothly if failover has been practised in drills.

17. 🟡🔥 Write a script to health-check a service and restart if unhealthy. → `curl` the health endpoint with retries. If it fails, restart, check again and alert. *(Many companies below reuse this answer.)*

    Ans: The script calls the health endpoint up to 3 times with a timeout. If every attempt fails, it restarts the service, waits, and checks again. If the service recovers, it sends an info message. If it is still down, it sends a critical alert and exits with an error. I run it from cron every 2 minutes. In Kubernetes I wouldn't need this script, because a liveness probe restarts the container and Alertmanager handles the alerting.

    ```bash
    #!/usr/bin/env bash
    set -euo pipefail
    SERVICE="myapp"; URL="http://localhost:8080/health"; RETRIES=3
    log()   { echo "$(date '+%F %T') $*" | tee -a /var/log/healthcheck.log; }
    alert() { curl -s -X POST -H 'Content-type: application/json' \
                --data "{\"text\":\"[$(hostname)] $*\"}" "$SLACK_WEBHOOK" >/dev/null || true; }

    for i in $(seq 1 $RETRIES); do
      curl -fsS --max-time 5 "$URL" >/dev/null && { log "healthy"; exit 0; }
      log "check failed ($i/$RETRIES)"; sleep 5
    done

    log "restarting $SERVICE"; systemctl restart "$SERVICE"; sleep 10
    if curl -fsS --max-time 5 "$URL" >/dev/null; then alert "$SERVICE auto-restarted OK"
    else alert "CRITICAL: $SERVICE still down after restart"; exit 2; fi
    ```

---

## PAYPAL

### 🔹 1. Linux + Shell Scripting
1. 🔴🔥 How do you investigate a p99 latency spike on a payment API? → Only a **few** requests are slow. Find what they have in common: one pod, GC pauses, a slow dependency, throttling.

    Ans: When p99 jumps but p50 stays flat, most requests are fine and a small group is slow. So I break the latency down by pod, node and endpoint to see whether one instance is the problem. Then I look at the usual tail-latency causes: garbage-collection pauses, waiting for a DB connection, lock contention, retries to a slow payment gateway, and CPU throttling from tight limits. Slow traces (Prometheus exemplars) show exactly which call got slower.

    ```promql
    histogram_quantile(0.99, sum(rate(http_request_duration_seconds_bucket{service="payments"}[5m])) by (le, pod))
    ```

2. 🟡 Write a Bash script to tail logs and alert on an error pattern. → `tail -F` the log, count matches in a time window, alert when the count crosses a limit.

    Ans: I follow the log with `tail -F` so it keeps working after log rotation. Every line that matches the pattern increments a counter, and the counter resets each minute. If the pattern appears 5 or more times within that minute, the script posts to Slack. Alerting on a count rather than a single match avoids noise from one-off errors.

    ```bash
    #!/usr/bin/env bash
    LOG=/var/log/payment/app.log; PATTERN="GatewayTimeout"; LIMIT=5; WINDOW=60
    count=0; start=$(date +%s)
    tail -Fn0 "$LOG" | while read -r line; do
      [[ "$line" == *"$PATTERN"* ]] || continue
      now=$(date +%s); (( now-start > WINDOW )) && { count=0; start=$now; }
      if (( ++count >= LIMIT )); then
        curl -s -X POST -d "{\"text\":\"$PATTERN x$count in ${WINDOW}s on $(hostname)\"}" "$SLACK_WEBHOOK"
        count=0; start=$now
      fi
    done
    ```

### 🔹 2. Containers + Kubernetes
3. 🔴 How do you debug a pod that passes readiness but drops requests? → Readiness only proves `/health` works. Check **shutdown timing, connection pools, timeouts and throttling**.

    Ans: A readiness probe only tells you the health endpoint answers, not that real requests succeed. Common causes: the health check is too shallow and doesn't test the DB; pods get killed during rollouts before they are removed from the load balancer (a `preStop` sleep fixes that); the connection or thread pool is exhausted; the load balancer's idle timeout doesn't match the app's keep-alive; or the pod is CPU-throttled. I compare 5xx errors per pod in the ingress logs to see whether one pod or all pods are affected.

4. 🟡🔥 Explain requests, limits and OOMKills. → Requests = **reserved** (used for scheduling). Limits = **ceiling**. Over the CPU limit → throttled. Over the memory limit → **OOMKilled (exit 137)**.

    Ans: Requests are what the scheduler reserves for the pod and uses to pick a node. Limits are the maximum the pod may use. CPU over the limit is throttled, so the app gets slower. Memory can't be throttled, so going over the memory limit makes the kernel kill the container, which shows as `OOMKilled` with exit code 137. For critical apps I set the memory request equal to the limit. For Java I set `-XX:MaxRAMPercentage=75` so the heap stays inside the limit.

    ```yaml
    resources: { requests: { cpu: 250m, memory: 512Mi }, limits: { memory: 512Mi } }
    ```

### 🔹 3. Reliability + SRE
5. 🟡🔥 Define SLI, SLO and error budget for payments. → SLI = what you **measure**. SLO = the **target**. Error budget = how much **failure is allowed**.

    Ans: The SLI could be the percentage of payment requests that succeed in under 500 ms. The SLO is the target for that number, for example 99.95% over 30 days. The error budget is what's left over: 0.05%, or about 21.6 minutes per month. While we have budget left, teams ship features freely. When it runs out, risky releases pause and the team works on reliability.

6. 🟡 How do you design for graceful degradation? → Keep the **core flow** working and **turn off or queue the extras** when dependencies fail.

    Ans: The idea is that when something non-critical breaks, the main flow still works. I put timeouts and circuit breakers on optional dependencies, use cached or default values as fallbacks, push non-urgent work such as emails and receipts onto a queue, and use feature flags to switch off extras under load.

    Example: If the loyalty-points service is down, the payment still completes and the points are credited later from a queue.

7. 🔴🔥 How do you prevent a cascading failure? → Timeouts, **retries with backoff + jitter**, circuit breakers, bulkheads, load shedding.

    Ans: A cascading failure starts when one slow service makes its callers wait, so their threads fill up and they fail too. To stop that: every call has a timeout; retries use exponential backoff with jitter and a retry limit, so we don't create a retry storm; circuit breakers stop calling a failing service; bulkheads give each dependency its own connection pool; and load shedding rejects extra traffic early instead of letting everything slow down.

    ```yaml
    # Istio DestinationRule
    trafficPolicy:
      outlierDetection: { consecutive5xxErrors: 5, interval: 10s, baseEjectionTime: 30s }
      connectionPool: { http: { http1MaxPendingRequests: 100 } }
    ```

### 🔹 4. CI/CD
8. 🔴🔥 How do you design a safe canary and automated rollback? → Shift traffic gradually (5 → 25 → 100%), **check metrics at each step**, abort automatically if they get worse.

    Ans: I use Argo Rollouts (or Flagger). The new version first gets 5% of traffic. At each step an analysis queries Prometheus for error rate and latency. If the numbers stay healthy, the weight goes up. If they cross the threshold, the rollout aborts and all traffic goes back to the stable version, with nobody needing to act.

    ```yaml
    strategy:
      canary:
        steps: [ {setWeight: 5}, {pause: {duration: 5m}}, {setWeight: 25}, {pause: {duration: 10m}}, {setWeight: 100} ]
        analysis: { templates: [ { templateName: error-rate } ] }
    ```

9. 🔴 How do you ensure only signed, scanned artifacts reach prod? → Scan + **sign** in CI (Trivy + Cosign), deploy by digest, **admission policy blocks unsigned images**.

    Ans: CI builds the image once, scans it with Trivy (critical CVEs fail the build), generates an SBOM and signs the image with Cosign. Deployments reference the image by digest, not a tag that can change. In the cluster, an admission controller (Kyverno or Gatekeeper) checks the signature and rejects any image that isn't signed or doesn't come from our registry. Nothing reaches prod without passing those checks.

    ```bash
    trivy image --exit-code 1 --severity CRITICAL $IMG
    cosign sign --key awskms:///alias/cosign $IMG@$DIGEST
    ```

### 🔹 5. Cloud + Infrastructure
10. 🔴 How do you design multi-region active-active for a stateful service? → The app tier is easy. **The data is the hard part.** Choose multi-writer replication or region-pinned users, plus idempotency.

    Ans: Stateless services run in both regions behind Route 53 or Global Accelerator. For the data there are three main choices. DynamoDB Global Tables allow writes in both regions (last writer wins). Aurora Global has a single writer, so it is really active-passive for writes. Or users can be pinned to a home region. For payments, consistency matters more than availability, so I'd pin writes and use idempotency keys so a retry in the other region never charges twice.

11. 🟡 How do you do capacity planning for peak events? → Same as **WALMART Q10**, plus payment-gateway TPS limits, DB connection limits and AWS quotas.

### 🔹 6. Security + DevSecOps
12. 🔴🔥 How do you manage secrets rotation for payment services? → Secrets Manager / Vault with **automatic rotation** or **dynamic short-lived credentials**. Pods get secrets at runtime.

    Ans: Secrets never go in Git or images. They live in AWS Secrets Manager or Vault. Secrets Manager can rotate RDS passwords automatically with a rotation Lambda, and Vault can issue a fresh DB user per app that expires within hours. Pods receive secrets through External Secrets Operator or the CSI driver. Rotation is done in two steps: create the new secret, roll it out, then revoke the old one. CloudTrail records every secret access.

13. 🔴 How do you enforce least privilege and PCI-aligned controls? → Isolate the card-data environment, one IAM role per service, encryption everywhere, logs and access reviews as evidence.

    Ans: The card-data environment lives in its own account and network segment. Every service has its own IAM role (IRSA) with only the permissions it needs, and SCPs plus permissions boundaries stop anyone from granting more. People log in through SSO with MFA, and production access is break-glass only. Data is encrypted with KMS and TLS, card numbers are tokenized, and logs are kept centrally for a year. Quarterly access reviews and recorded change approvals give auditors their evidence.

### 🔹 7. Monitoring + Observability
14. 🔴🔥 How do you alert only on real user impact? → Alert on **SLO burn rate** over multiple time windows, not on CPU.

    Ans: Instead of paging on CPU or memory, I page when the error budget is being used up too fast. The rule checks two windows: page if the error rate over the last hour *and* the last 5 minutes are both burning the budget 14.4 times faster than allowed. Checking both windows avoids paging on a brief blip that has already ended. A slower burn opens a ticket instead of paging. Synthetic checks cover the critical user journeys.

    ```promql
    (sum(rate(http_requests_total{code=~"5.."}[1h])) / sum(rate(http_requests_total[1h]))) > (14.4 * 0.0005)
    ```

15. 🟡🔥 How do you combine metrics, logs and traces in an incident? → Metrics show **that** and **where**. Traces show **which hop**. Logs show **why**.

    Ans: Metrics tell me something is wrong and in which service or region. From a metric I jump to an example trace, which shows which call in the chain is slow or failing. Then I take that trace ID into the logs and find the actual exception or timeout. In Grafana this is linked: Prometheus → Tempo → Loki, all connected by the shared trace ID.

### 🔹 8. Scenario
16. 🔴🔥 Transactions fail intermittently after a deploy. How do you investigate? → **Roll back first** if the impact is high, then compare old vs new pods, config, migrations and dependencies.

    Ans: Because it started right after a deploy, the safest first step is usually to roll back and stop the damage. Then I investigate. I compare error rates by version label to see whether only new pods fail. I diff the config and secret changes, check whether a DB migration broke compatibility, look for new timeouts to dependencies, and check whether only certain nodes or AZs are affected. Traces of failed transactions point to the exact step. I also confirm that retried payments were not charged twice.

17. 🟡🔥 Walk me through a postmortem: root cause and action items. → Blameless: impact, timeline, root cause (**5 Whys**), action items with **owners and dates**.

    Ans: A postmortem covers what happened, how many users were affected and for how long, a timeline from detection to resolution, and the root cause found by asking "why" repeatedly. It covers what went well and what didn't, and ends with concrete action items, each with an owner and a due date. It is blameless: it asks why the system allowed the mistake, not who made it.

    Example: A connection-pool setting was changed from 50 to 5 without a load test, which caused payment errors for 22 minutes. Actions: validate config in CI, alert on pool saturation, make canary analysis mandatory.

18. 🟡🔥 Write a script to check a health endpoint and restart on failure. → Same as **WALMART Q17**.

---

## TECH MAHINDRA

### 🔹 1. Linux + Shell Scripting
1. 🟡🔥 How do you troubleshoot a service that fails to start on boot? → Is it **enabled**? Read `journalctl -u svc -b`. Usually ordering (network not ready), a wrong path, or permissions.

    Ans: First I check whether the service is enabled to start at boot (`systemctl is-enabled`). Then `systemctl status` and `journalctl -u <svc> -b` show the error from the current boot. Common causes: the service starts before the network or a disk mount is ready, the `ExecStart` path or user is wrong, an environment file is missing, the port is already taken, or SELinux blocks it (`ausearch -m avc`). For ordering problems I add `After=network-online.target` to the unit file.

    ```ini
    [Unit]
    After=network-online.target
    Wants=network-online.target
    [Service]
    ExecStart=/opt/app/start.sh
    Restart=on-failure
    [Install]
    WantedBy=multi-user.target
    ```

2. 🟡 Write a Bash script to parse a log and count errors per hour. → `grep` ERROR lines, cut the timestamp down to the hour, then `sort | uniq -c`.

    Ans: I filter the ERROR lines, use `awk` to keep only the date and hour from each timestamp, and count identical values with `sort | uniq -c`. The output is one line per hour with its error count, which makes it easy to see when errors started.

    ```bash
    # log line: 2026-11-12 14:03:22 ERROR Payment failed
    grep " ERROR " app.log | awk '{print $1, substr($2,1,2)":00"}' | sort | uniq -c
    #   12 2026-11-12 13:00
    #   57 2026-11-12 14:00
    ```

### 🔹 2. Docker + Containers
3. 🟡🔥 How does a multi-stage build help in production? → Build tools stay in the **builder** stage. Only the app goes into a **small final image**: smaller, faster, fewer CVEs.

    Ans: The first stage has everything needed to compile: JDK, Maven, all dependencies. The final stage starts from a small runtime image and copies in only the built jar. Compilers, source code and build caches never reach production. The image typically shrinks from about 800 MB to about 150 MB, so it pulls and scales faster and has far fewer vulnerabilities to patch.

    ```dockerfile
    FROM maven:3.9-eclipse-temurin-21 AS build
    WORKDIR /app
    COPY pom.xml .
    RUN mvn dependency:go-offline
    COPY src ./src
    RUN mvn package -DskipTests

    FROM eclipse-temurin:21-jre-alpine
    RUN adduser -D app
    USER app
    COPY --from=build /app/target/app.jar /app.jar
    ENTRYPOINT ["java","-jar","/app.jar"]
    ```

4. 🟡🔥 How do you troubleshoot ImagePullBackOff? → `kubectl describe pod` and read the event: **wrong tag**, **no auth**, or **no network path** to the registry.

    Ans: The Events section of `kubectl describe pod` gives the exact reason. `manifest unknown` means the tag doesn't exist. `unauthorized` means a missing pull secret or a node IAM role without ECR permission. `i/o timeout` means the node can't reach the registry, usually because there is no NAT gateway or VPC endpoint. `toomanyrequests` is the Docker Hub rate limit. To confirm, I try `crictl pull` directly from the node. See also **WALMART Q3**.

### 🔹 3. Kubernetes
5. 🟡🔥 Explain Services, and when you use ClusterIP vs NodePort vs LoadBalancer. → A Service gives pods a **stable address**. ClusterIP = internal, NodePort = port on every node, LoadBalancer = cloud LB.

    Ans: Pods come and go with new IPs, so a Service gives them one stable IP and DNS name, chosen by label selector. ClusterIP is the default and is reachable only inside the cluster, which suits service-to-service calls. NodePort opens a port (30000–32767) on every node and is mostly used for testing or behind an external LB. LoadBalancer creates a cloud load balancer for that one service. For many HTTP apps, a single Ingress in front of ClusterIP services is cheaper than one LB per service.

    ```yaml
    apiVersion: v1
    kind: Service
    metadata: { name: orders }
    spec: { type: ClusterIP, selector: { app: orders }, ports: [ { port: 80, targetPort: 8080 } ] }
    ```

6. 🟡 How do you troubleshoot a pod stuck in Terminating? → Usually a **finalizer**, a **dead node**, or a **volume that won't detach**. Force delete only as a last resort.

    Ans: A pod hangs in Terminating when something blocks the cleanup. It may have a finalizer whose controller isn't removing it. Its node may be down, so the kubelet can't confirm the pod stopped. Or its volume may be stuck detaching. I check the pod's YAML for finalizers and the node status. If the cause can't be fixed, I remove the finalizer or force delete. I'm careful with StatefulSets, where a force delete can leave two pods running with the same identity.

    ```bash
    kubectl patch pod x -p '{"metadata":{"finalizers":null}}'
    kubectl delete pod x --grace-period=0 --force
    ```

7. 🟡🔥 How do you scale an app based on load? → **HPA** for pods, **Cluster Autoscaler / Karpenter** for nodes, **KEDA** for event-driven workloads.

    Ans: HPA adds pods when CPU, memory or a custom metric goes over the target. When there isn't room for new pods, Cluster Autoscaler or Karpenter adds nodes. For workers driven by queues or events, KEDA scales on the backlog. HPA needs metrics-server installed and CPU requests set on the pods, otherwise it has nothing to compare against.

    ```bash
    kubectl autoscale deployment web --cpu-percent=70 --min=3 --max=20
    ```

### 🔹 4. CI/CD
8. 🟡🔥 How do you structure a Jenkins pipeline with stages and shared libraries? → A declarative `Jenkinsfile` per repo, with common steps moved into a **versioned shared library**.

    Ans: Every repo has a short declarative Jenkinsfile with clear stages: build, test, code scan, image build and push, deploy. Logic that every team repeats, such as building and pushing an image or deploying with Helm, lives in a shared library repo. Each Jenkinsfile loads a pinned version with `@Library`. A fix in the library then reaches all pipelines in one place, and the Jenkinsfiles stay short.

    ```groovy
    @Library('devops-lib@v1.4') _
    pipeline {
      agent { label 'docker' }
      stages {
        stage('Build')  { steps { sh 'mvn -B clean package' } }
        stage('Sonar')  { steps { withSonarQubeEnv('sonar') { sh 'mvn sonar:sonar' } } }
        stage('Image')  { steps { dockerBuildPush(image: "orders", tag: env.GIT_COMMIT.take(7)) } }  // shared lib
        stage('Deploy') { steps { helmDeploy(env: 'dev') } }                                          // shared lib
      }
      post { failure { slackSend channel: '#ci', message: "Failed: ${env.JOB_NAME}" } }
    }
    ```

9. 🟡 How do you add automated tests and quality gates? → Unit tests + coverage on every PR, a **SonarQube gate that blocks the pipeline**, image scan, smoke tests after deploy.

    Ans: Every pull request runs unit tests with coverage. SonarQube then checks the code against a quality gate, for example at least 80% coverage on new code and no new critical bugs or vulnerabilities, and `waitForQualityGate` stops the pipeline if it fails. Trivy fails the build on critical image CVEs. After deploying to dev, smoke and integration tests run. Branch protection makes these checks mandatory before merge.

### 🔹 5. Cloud + Infrastructure
10. 🟡🔥 How do you design HA and backup for a critical workload? → **HA:** spread across 3 AZs, Multi-AZ DB. **Backup:** automated, cross-region copies, and **regular restore tests**.

    Ans: For availability, the app runs behind an ALB on instances or pods spread across three AZs, the database is RDS Multi-AZ, and the app itself keeps no state. For backup, RDS has automated backups with point-in-time recovery, AWS Backup copies EBS, EFS and DynamoDB to another region or account, and S3 has versioning and replication. A backup only counts once a restore has been tested, so we test restores regularly against the RTO and RPO agreed with the business.

11. 🟡🔥 Explain security groups vs network ACLs. → SG = **instance-level, stateful, allow only**. NACL = **subnet-level, stateless, allow + deny**, rules checked in order.

    Ans: A security group is attached to an instance or network interface. It is stateful, so if inbound traffic is allowed the reply goes out automatically, and it only has allow rules. A NACL applies to the whole subnet. It is stateless, so return traffic (ephemeral ports 1024–65535) must be allowed explicitly. It supports deny rules and checks them in number order, with the first match winning. In practice SGs do most of the work, and NACLs are used for broad blocks such as denying a malicious IP range.

    | | Security Group | NACL |
    |---|---|---|
    | Applies to | Instance / ENI | Subnet |
    | State | Stateful | Stateless |
    | Rules | Allow only | Allow + Deny |
    | Order | All rules evaluated | Lowest number first |

### 🔹 6. Terraform + IaC
12. 🟡🔥 How do you handle state locking and workspaces? → S3 backend + **lock** so only one apply runs at a time. `force-unlock` only for stale locks. Workspaces = several state files from the same code.

    Ans: State lives in S3 with locking, either a DynamoDB table or S3's native lock file in Terraform 1.10+. While someone runs `apply`, nobody else can, which prevents corrupted state. If a crashed run leaves a stale lock, I confirm nobody is running and then use `terraform force-unlock <ID>`. Workspaces keep separate state files for the same code, which is fine for identical environments. For prod, I prefer separate folders or accounts for stronger isolation.

    ```hcl
    terraform {
      backend "s3" {
        bucket         = "org-tf-state"
        key            = "app/terraform.tfstate"
        region         = "us-east-1"
        dynamodb_table = "tf-locks"
        encrypt        = true
      }
    }
    ```

13. 🟡 How do you reuse modules across projects? → Central module repo, **semantic version tags**, consumers **pin versions**, plus docs and tests.

    Ans: Modules live in one repo or a private registry and are released with version tags. Each project pins the version it uses with `?ref=v1.2.0`, so upgrades happen on purpose. Each module has clear inputs and outputs, an example, auto-generated docs (`terraform-docs`) and tests (`terraform test` or Terratest). See also **WALMART Q11**.

### 🔹 7. Monitoring + Observability
14. 🟡🔥 How do you set up dashboards and alerts for a service? → Dashboard: **RED** (rate, errors, duration) + resources. Alerts on errors, latency and restarts, each with a **runbook**.

    Ans: The service exposes metrics, through a Prometheus `/metrics` endpoint or the CloudWatch agent. The dashboard shows request rate, error rate and latency (p50, p95, p99) at the top, then resource usage and pod restarts, then dependencies such as DB latency. Alerts fire on error rate above 2% for 5 minutes, latency above the SLO, and repeated pod restarts. They go to Slack or PagerDuty with a runbook link. Dashboards are stored as code in Git.

15. 🟡🔥 How do you investigate a latency spike? → Scope it (which endpoint, pod, since when), check **what changed**, then saturation and dependencies through traces.

    Ans: First I scope the problem: all endpoints or one, all pods or one, and when it started. I check whether it lines up with a deploy or a traffic change. Then I look at saturation, such as CPU throttling, GC pauses and full connection pools, and at dependencies, such as slow DB queries, cache misses and external APIs, using traces to see where the time goes. See **PAYPAL Q1** and **WALMART Q14** for more detail.

### 🔹 8. Scenario
16. 🟡🔥 A pipeline deploys a bad build. How do you roll back fast? → Redeploy the **last good immutable version**: `rollout undo`, `helm rollback`, or `git revert` in GitOps.

    Ans: The fastest fix is to redeploy the previous version without rebuilding anything, because the old image is still in the registry with its unique tag. Depending on the setup that is `kubectl rollout undo`, `helm rollback`, or a `git revert` in the GitOps repo. Once users are safe, I block the bad version, fix forward, and add the test or gate that would have caught it.

    ```bash
    kubectl rollout undo deployment/app
    helm rollback app 41
    ```

17. 🟡 Write a script to monitor CPU and alert when it crosses a threshold. → Read CPU usage (100 − idle). If it's over the threshold, capture the top processes and send an alert.

    Ans: The script calculates CPU usage from `top` as 100 minus the idle percentage. If it crosses the threshold, it saves the top processes so we know what caused it and emails or Slacks that snapshot. To avoid flapping alerts, I alert only after 3 high readings in a row.

    ```bash
    #!/usr/bin/env bash
    THRESHOLD=85
    cpu=$(top -bn1 | awk '/Cpu\(s\)/{print int(100-$8)}')
    if (( cpu > THRESHOLD )); then
      top -bn1 -o %CPU | head -15 > /tmp/top_cpu.txt
      mail -s "High CPU ${cpu}% on $(hostname)" ops@company.com < /tmp/top_cpu.txt
    fi
    ```

---

## HCL TECH

### 🔹 1. Linux + Shell Scripting
1. 🟡🔥 How do you find what is filling up a disk and recover space safely? → `df -h` to find the filesystem, `du` to find the folder, `lsof +L1` for **deleted files still held open**.

    Ans: `df -h` shows which filesystem is full, and `df -i` shows whether inodes ran out instead of space. Then I walk down with `du` to find the biggest directories. If `df` says full but `du` doesn't add up, a process is still holding a deleted file, which `lsof +L1` shows; restarting that process frees the space. To recover safely I compress or move old logs, clear package and Docker caches, and vacuum the journal. I never delete files a running database is using. Long term: logrotate, an alert at 80%, and shipping logs off the box.

    ```bash
    df -h; df -i
    du -xh / --max-depth=1 2>/dev/null | sort -h | tail
    find / -xdev -type f -size +500M -exec ls -lh {} \; 2>/dev/null
    lsof +L1
    journalctl --vacuum-size=500M
    ```

2. 🟡 Write a Bash script to monitor a process and restart it if it dies. → `pgrep` the process; if it's missing, restart it and log. **Better answer: systemd `Restart=always`.**

    Ans: The script checks with `pgrep` whether the process is running. If it isn't, it logs the event and starts the service again, and cron runs it every minute. In an interview I'd add that systemd does this better: with `Restart=always` in the unit file, systemd restarts the process the moment it dies, with no cron gap.

    ```bash
    #!/usr/bin/env bash
    PROC="nginx"
    if ! pgrep -x "$PROC" >/dev/null; then
      echo "$(date) $PROC down, restarting" >> /var/log/proc-watch.log
      systemctl start "$PROC"
    fi
    ```

### 🔹 2. Docker + Containers
3. 🟡🔥 Explain the difference between CMD and ENTRYPOINT. → ENTRYPOINT = **the program that always runs**. CMD = **default arguments** that can be overridden.

    Ans: ENTRYPOINT sets the executable the container always runs. CMD supplies default arguments, or a default command if there's no ENTRYPOINT. Arguments passed to `docker run` replace CMD but not ENTRYPOINT. I use the exec (JSON array) form so the app runs as PID 1 and receives SIGTERM for a clean shutdown.

    ```dockerfile
    ENTRYPOINT ["java", "-jar", "/app.jar"]
    CMD ["--spring.profiles.active=prod"]
    # docker run img --spring.profiles.active=dev   → replaces only the CMD part
    ```

4. 🟡 How do you manage persistent data for containers? → Container filesystems are **temporary**. Use **named volumes** (or bind mounts), and in Kubernetes **PVC → PV**.

    Ans: Anything written inside a container is lost when the container is removed. For data that must survive, I use a named volume managed by Docker, or a bind mount to a host folder for things like config. In Kubernetes, a pod requests storage through a PersistentVolumeClaim, which is bound to a PersistentVolume, usually EBS or EFS created through a StorageClass. Databases usually run as StatefulSets so each replica keeps its own volume.

    ```bash
    docker volume create pgdata
    docker run -d -v pgdata:/var/lib/postgresql/data postgres:16
    ```

### 🔹 3. Kubernetes
5. 🟡🔥 How do you debug a service that is not reachable inside the cluster? → Check **endpoints** first (selector/labels), then ports, DNS and NetworkPolicy.

    Ans: The most common cause is that the Service selector doesn't match the pod labels, so the Service has no endpoints. `kubectl get endpoints` shows that immediately. If endpoints exist, I check that `targetPort` matches the port the container listens on, that pods are Ready, that DNS resolves from a test pod, and that no NetworkPolicy blocks the traffic.

    ```bash
    kubectl get svc orders -o wide; kubectl get endpoints orders
    kubectl get pods -l app=orders --show-labels
    kubectl run tmp --rm -it --image=busybox -- sh -c "nslookup orders; wget -qO- orders:80/health"
    ```

6. 🟡🔥 Explain ConfigMaps, Secrets and how pods consume them. → ConfigMap = plain config. Secret = sensitive data (base64, **not encrypted by default**). Use them as **env vars or mounted files**.

    Ans: A ConfigMap holds non-sensitive settings such as URLs and feature flags. A Secret holds passwords and tokens. Secrets are only base64-encoded, so I enable etcd encryption with KMS and limit access with RBAC, or better, sync them from AWS Secrets Manager with External Secrets Operator. Pods use them as environment variables or as mounted files. Mounted files update in place when the object changes; environment variables need a pod restart.

    ```yaml
    envFrom:
      - configMapRef: { name: app-config }
      - secretRef:    { name: app-secrets }
    ```

7. 🟡 How do probes affect rollout and traffic? → **Readiness** controls traffic and rollout speed. **Liveness** restarts the container. **Startup** protects slow-starting apps.

    Ans: A pod only receives traffic, and a rolling update only moves on, once the new pod passes its readiness probe. A bad build whose pods never become ready therefore stalls the rollout instead of breaking users. A liveness probe restarts a container that is stuck. If it is too strict it causes restart loops, so it should never check external dependencies. A startup probe pauses the liveness check until a slow app (for example a big Java app) has finished starting.

    ```yaml
    readinessProbe: { httpGet: { path: /ready, port: 8080 }, periodSeconds: 5 }
    livenessProbe:  { httpGet: { path: /live,  port: 8080 }, periodSeconds: 10, failureThreshold: 3 }
    startupProbe:   { httpGet: { path: /live,  port: 8080 }, failureThreshold: 30, periodSeconds: 10 }
    ```

### 🔹 4. CI/CD
8. 🟡 How do you build a pipeline for a multi-module application? → Build with the **parent POM**, build only **changed modules**, run modules **in parallel**, produce one artifact per deployable service.

    Ans: For a multi-module Maven project, I build from the parent POM so shared modules are built first. To save time, I detect which modules changed and build only those plus the modules that depend on them (`mvn -pl <module> -am`). Independent modules build in parallel stages. Each deployable module produces its own versioned image, so it can be released on its own.

    ```bash
    mvn -B -pl order-service -am clean package      # build one module + what it depends on
    mvn -B -T 4 clean install                         # parallel build with 4 threads
    ```

9. 🟡🔥 How do you promote a build across dev, QA and prod? → **Build once**, then promote the **same artifact**. Only the config changes per environment, with approvals before prod.

    Ans: The image is built once, tagged with the commit SHA and stored in the registry. The same image then moves through dev, QA and prod, and only the environment config (Helm values, secrets) differs. Each step is gated: tests must pass in dev, QA signs off, and prod needs a manual approval. Because the artifact never changes, what was tested is exactly what runs in production.

### 🔹 5. Cloud + Infrastructure
10. 🟡🔥 How do you design a VPC with public and private subnets? → Public subnets hold **ALB + NAT**. Private subnets hold **app and DB**. One of each per AZ.

    Ans: I create a VPC (for example `10.0.0.0/16`) with subnets in at least two AZs. Public subnets route to an Internet Gateway and hold only the load balancer and NAT gateways. Private app subnets reach the internet only outbound, through NAT, and private DB subnets have no internet route at all. Security groups allow ALB → app → DB only. VPC endpoints for S3 and ECR keep that traffic off NAT and lower the cost.

11. 🟡🔥 How do you reduce cloud cost without hurting reliability? → **Right-size**, autoscale, use **Savings Plans + Spot**, clean up waste, add storage lifecycle rules.

    Ans: First I find where the money goes with Cost Explorer and cost-allocation tags. Then: right-size over-provisioned instances using Compute Optimizer, autoscale and shut down non-prod at night, buy Savings Plans for steady load and use Spot for stateless or batch work, move gp2 volumes to gp3, delete unattached volumes and old snapshots, add S3 lifecycle rules, and use VPC endpoints to cut NAT data charges. Reliability stays the same because production keeps its baseline capacity.

### 🔹 6. Terraform + IaC
12. 🟡🔥 How do you manage state across a large team? → Remote S3 state with **locking**, **split state** per component, changes go through **PR + CI** only.

    Ans: State lives in an encrypted, versioned S3 bucket with locking. It is split per environment and per component (network, EKS, apps), so plans stay fast and one mistake can't affect everything. Nobody runs `apply` from a laptop: changes go through a pull request, CI posts the plan for review, and an apply runs after approval. Access to the state bucket is restricted because state can contain secrets.

13. 🟡🔥 How do you handle drift in production infra? → **Detect** with a scheduled `plan`, **decide** (update the code or re-apply), **prevent** by removing console write access.

    Ans: A nightly CI job runs `terraform plan -detailed-exitcode` and alerts if it finds changes. For each drift I decide whether the manual change was right; if so I add it to the code, otherwise I re-apply to put the resource back. To prevent drift, engineers get read-only console access in prod and all changes go through the pipeline.

### 🔹 7. Configuration Management
14. 🟡 How do you use Ansible for configuration and patching? → Inventory of servers + **roles** for config. Patch with `serial` **rolling batches** and health checks.

    Ans: Ansible connects over SSH with no agent. An inventory (often dynamic, from AWS tags) lists the servers, and roles define their configuration: packages, users, config files, services. For patching, the playbook updates packages in batches of 20% using `serial`, takes each node out of the load balancer, reboots if needed, runs a health check, and only then moves to the next batch.

    ```yaml
    - hosts: web
      serial: "20%"
      become: true
      tasks:
        - dnf: { name: "*", state: latest, security: true }
        - reboot:
        - uri: { url: "http://localhost:8080/health", status_code: 200 }
    ```

15. 🟡🔥 How do you make a playbook idempotent? → Use modules that **describe the end state**, not raw shell commands. Use `creates` / `changed_when` when shell is unavoidable.

    Ans: Idempotent means running the playbook twice gives the same result, and the second run reports no changes. Ansible modules like `dnf`, `copy`, `template`, `user` and `service` check the current state and only act if needed. Raw `shell` or `command` tasks run every time, so when I must use them I add `creates:` or `changed_when:` so they don't repeat work. I verify with `--check --diff` and a second run that shows `changed=0`.

    ```yaml
    - name: Extract app
      command: tar xzf /tmp/app.tgz -C /opt
      args: { creates: /opt/app/bin/start.sh }
    ```

### 🔹 8. Monitoring + Scenario
16. 🟡 How do you set up monitoring for a new service? → Metrics endpoint + **RED dashboard** + alerts with runbooks, logs centralised, health checks. Same as **TECH MAHINDRA Q14**.

17. 🟡🔥 A node goes NotReady. How do you investigate and recover? → `describe node` for conditions, then check the **kubelet**, container runtime, disk/memory pressure and network.

    Ans: `kubectl describe node` shows the conditions: MemoryPressure, DiskPressure, PIDPressure, or the kubelet simply stopped reporting. On the node (SSM or SSH) I check `systemctl status kubelet` and `journalctl -u kubelet`, the container runtime (`containerd`), disk space, and whether the node can reach the API server. Pods on a NotReady node are evicted after about 5 minutes and rescheduled elsewhere. To recover: fix the kubelet, free disk, or cordon and drain the node and let the autoscaler replace it.

    ```bash
    kubectl describe node <node> | sed -n '/Conditions/,/Addresses/p'
    systemctl status kubelet containerd; journalctl -u kubelet --since "15 min ago"
    kubectl cordon <node>; kubectl drain <node> --ignore-daemonsets --delete-emptydir-data
    ```

18. 🟡🔥 Write a script to check endpoint health and alert on failure. → Same as **WALMART Q17**.

---

## COGNIZANT

### 🔹 1. Linux + Shell Scripting
1. 🟡🔥 How do you troubleshoot a server with high load average and slow response? → Same as **WALMART Q1**. Remember: high load with low CPU means processes are **waiting on I/O**.

    Ans: I follow the same steps as for a node under heavy load: compare load with core count, then check CPU, memory, disk and network. A tip worth mentioning: Linux load includes processes waiting on disk, so a high load with low CPU usage usually means slow storage, a hung NFS mount or heavy swapping, and `iostat` and `vmstat` confirm it.

2. 🟡 Write a Bash script to archive logs older than 7 days and alert on disk usage. → `find -mtime +7` → `tar` → remove the originals, then check `df` and alert.

    Ans: The script finds log files older than 7 days, packs them into a dated archive, removes the originals, and deletes archives older than 30 days. It then checks disk usage and alerts if it is still above 80%.

    ```bash
    #!/usr/bin/env bash
    set -euo pipefail
    LOG_DIR=/var/log/myapp; ARCHIVE=/backup/logs; mkdir -p "$ARCHIVE"
    find "$LOG_DIR" -name "*.log" -mtime +7 -print0 |
      tar --null -czf "$ARCHIVE/logs-$(date +%F).tar.gz" --files-from - --remove-files
    find "$ARCHIVE" -name "*.tar.gz" -mtime +30 -delete
    usage=$(df -P "$LOG_DIR" | awk 'NR==2{gsub("%","",$5);print $5}')
    (( usage > 80 )) && echo "ALERT: $(hostname) disk at ${usage}%" | mail -s "Disk alert" ops@company.com
    ```

### 🔹 2. Docker + Containers
3. 🟡🔥 How do you reduce image size and speed up builds? → Small base image, **multi-stage**, order layers for **cache**, `.dockerignore`, fewer layers.

    Ans: For size: start from a slim, Alpine or distroless base, use a multi-stage build so build tools stay out, and clean package caches in the same `RUN` step. For speed: copy dependency files first and install them before copying the source code, so the dependency layer is reused when only code changes; add a `.dockerignore` so `.git` and `node_modules` aren't sent to the build; and use BuildKit cache mounts and registry cache in CI.

    ```dockerfile
    FROM node:20-alpine AS build
    WORKDIR /app
    COPY package*.json ./
    RUN npm ci
    COPY . .
    RUN npm run build

    FROM gcr.io/distroless/nodejs20
    COPY --from=build /app/dist /app
    CMD ["/app/server.js"]
    ```

4. 🟡🔥 How do you debug a container that exits immediately on start? → The main process **ended**. Check `docker logs`, the **exit code**, and CMD/ENTRYPOINT.

    Ans: A container lives only as long as its main process. `docker logs <id>` usually shows the error, and `docker inspect` shows the exit code: 1 = app error, 127 = command not found, 137 = killed or OOM, 0 = the process finished normally (for example a script ran and ended, or a service started in the background). I can override the entrypoint to get a shell inside the same image and try the start command by hand.

    ```bash
    docker ps -a; docker logs <id>
    docker inspect <id> --format '{{.State.ExitCode}} {{.State.OOMKilled}}'
    docker run -it --entrypoint sh myimage
    ```

### 🔹 3. Kubernetes
5. 🟡🔥 How do you troubleshoot CrashLoopBackOff and Pending pods? → CrashLoop: **logs --previous** + exit code. Pending: **describe** events: resources, taints/selectors, unbound PVC.

    Ans: For CrashLoopBackOff I read `kubectl logs --previous` to see why the last container died and check the exit code (137 means OOMKilled). Usual causes are a config or secret error, a dependency the app can't reach, or a liveness probe that is too strict. For Pending, `kubectl describe pod` tells me why it can't be scheduled: not enough CPU or memory on any node, a node selector or taint that no node matches, or a PVC that isn't bound. The fix is to adjust requests, add nodes, or fix the selectors or storage.

6. 🟡🔥 Explain Deployments, ReplicaSets and rolling updates. → Deployment **manages** ReplicaSets. Each new version = a new ReplicaSet. A rolling update **scales up the new one while scaling down the old one**.

    Ans: A ReplicaSet keeps a fixed number of identical pods running. A Deployment sits on top of it and handles versions. When I change the image, the Deployment creates a new ReplicaSet and gradually moves pods from the old one to the new one, controlled by `maxSurge` and `maxUnavailable`. The old ReplicaSet is kept at zero pods, which is what makes `kubectl rollout undo` instant.

    ```bash
    kubectl set image deploy/web web=web:v2
    kubectl rollout status deploy/web
    kubectl rollout history deploy/web; kubectl rollout undo deploy/web
    ```

7. 🟡🔥 How do you do a zero-downtime deployment? → Rolling update with `maxUnavailable: 0`, readiness probe, graceful shutdown, PDB, backward-compatible DB changes. Same as **WALMART Q6**.

### 🔹 4. CI/CD
8. 🟡🔥 How do you design a multi-stage pipeline with quality gates? → Build → test → **Sonar gate** → image scan → deploy dev → tests → **approval** → prod. Any failed gate stops the pipeline.

    Ans: The pipeline runs in order: build, unit tests with coverage, SonarQube analysis with a quality gate that aborts on failure, image build, Trivy scan that fails on critical CVEs, push to the registry, deploy to dev, then integration tests. Promotion to QA and prod uses the same image and needs approvals. Each gate stops the pipeline, so a bad change never gets further than the first check it fails. See **TECH MAHINDRA Q8–Q9**.

9. 🟡 How do you manage artifacts and enforce rollback? → Immutable, **versioned** artifacts in a registry (ECR/Artifactory) with a **retention policy**. Rollback = redeploy the previous version.

    Ans: Every build produces a versioned artifact, tagged with the commit SHA or a semantic version, and stored in ECR or Artifactory with immutable tags so a version can never be overwritten. Lifecycle rules keep the last N releases. Because old versions stay available, a rollback is simply redeploying the previous tag, with no rebuild. See **TECH MAHINDRA Q16**.

### 🔹 5. Cloud + Infrastructure
10. 🟡🔥 How do you design HA across availability zones? → ALB across AZs, ASG/EKS nodes **spread over 3 AZs**, Multi-AZ database, stateless app.

    Ans: The load balancer spans at least two, ideally three, AZs. The Auto Scaling group or EKS node groups place instances in every AZ, and in Kubernetes I use topology spread constraints so replicas of one app don't all land in the same zone. The database runs Multi-AZ with automatic failover, and the app keeps sessions in Redis or DynamoDB, not in memory. If one AZ fails, the others keep serving and autoscaling replaces the lost capacity.

    ```yaml
    topologySpreadConstraints:
    - { maxSkew: 1, topologyKey: topology.kubernetes.io/zone, whenUnsatisfiable: DoNotSchedule, labelSelector: { matchLabels: { app: web } } }
    ```

11. 🟡🔥 Explain least-privilege IAM with a real example. → Grant **only the actions** needed, on **only the resources** needed. Use roles, not keys.

    Ans: Each workload gets its own role with only the permissions it actually uses. For example, our report service only needs to read one S3 prefix and decrypt with one KMS key, so its role allows exactly that and nothing else: no `s3:*`, no `*` resources. In EKS the pod gets the role through IRSA, so there are no access keys. IAM Access Analyzer and Access Advisor help remove permissions that were never used.

    ```json
    {
      "Effect": "Allow",
      "Action": ["s3:GetObject"],
      "Resource": "arn:aws:s3:::reports-bucket/daily/*"
    }
    ```

### 🔹 6. Terraform + IaC
12. 🟡🔥 How do you handle remote state and locking? → Same as **TECH MAHINDRA Q12**.

13. 🟡🔥 How do you structure modules for multiple environments? → **Shared modules** + one small folder per environment with its own **tfvars and state**.

    Ans: Reusable modules live under `modules/`. Each environment has its own folder that calls those modules with environment-specific values (instance sizes, counts) and has its own backend and state file. Dev, stage and prod run the same code with different inputs, and a mistake in dev can't touch prod state. Prod often also lives in a separate AWS account.

    ```text
    modules/   vpc/  eks/  rds/
    envs/
      dev/   main.tf  backend.tf  dev.tfvars
      prod/  main.tf  backend.tf  prod.tfvars
    ```

### 🔹 7. Monitoring + Observability
14. 🟡🔥 How do you design alerting that avoids noise? → Alert on **symptoms**, add `for:` durations, **group and inhibit**, delete alerts nobody acts on.

    Ans: Every alert must be something a person needs to act on. I page on user-facing symptoms such as error rate, latency and SLO burn, and send things like high CPU to dashboards or tickets. Each rule has a `for:` duration so brief spikes don't fire. Alertmanager groups related alerts into one notification and inhibits child alerts when a parent alert (like "node down") is already firing. We review alerts regularly and delete or tune any that nobody acted on. See **WALMART Q13**.

15. 🟡🔥 How do you investigate an incident using logs, metrics and traces? → Same as **PAYPAL Q15**: metrics show **where**, traces show **which hop**, logs show **why**.

### 🔹 8. Scenario
16. 🟡🔥 A deploy broke production. Walk me through rollback and root cause. → **Roll back first**, confirm recovery, then compare the two versions and write a postmortem.

    Ans: As soon as I link the breakage to the deploy, I roll back with `kubectl rollout undo`, `helm rollback` or a Git revert, and confirm that error rates return to normal. Once users are safe, I compare the two versions: code diff, config and secret changes, DB migrations, dependency versions. I reproduce the problem in staging, fix forward, and write a blameless postmortem whose action items include the test or gate that would have caught it.

17. 🟡🔥 Write a script to check service health and restart on failure. → Same as **WALMART Q17**.

---

## VISA

### 🔹 1. Linux + Shell Scripting
1. 🔴🔥 How do you harden SSH and audit a production server? → Key-only SSH, **no root login**, limited users, ideally **no port 22 at all** (SSM). Use `auditd` + central logs + CIS scans.

    Ans: In `sshd_config` I disable root login and password authentication, allow only specific groups, and limit auth attempts. Better still, port 22 is closed and engineers connect through SSM Session Manager, which logs every session. For auditing, `auditd` records changes to sensitive files and privileged commands, logs go to a central system the server can't edit, and a CIS benchmark scan (Lynis or OpenSCAP) checks the server against the standard. Regular patching and removing unused packages complete it.

    ```bash
    # /etc/ssh/sshd_config
    PermitRootLogin no
    PasswordAuthentication no
    AllowGroups ssh-users
    MaxAuthTries 3
    # then:
    sshd -t && systemctl reload sshd
    auditctl -w /etc/passwd -p wa -k passwd_changes
    ```

2. 🟡 Write a Bash script to flag world-writable files and expiring certs. → `find -perm -0002` for writable files, `openssl x509 -checkend` for certificates.

    Ans: The first part lists every file anyone on the system can modify, which is a security risk. The second part loops through certificate files and uses `openssl -checkend` to flag any that expire within 30 days. The output goes to a report or an alert.

    ```bash
    #!/usr/bin/env bash
    find / -xdev -type f -perm -0002 ! -path "/proc/*" 2>/dev/null > /tmp/world_writable.txt
    echo "World-writable files: $(wc -l < /tmp/world_writable.txt)"
    for c in /etc/pki/tls/certs/*.crt; do
      openssl x509 -checkend $((30*86400)) -noout -in "$c" >/dev/null || echo "EXPIRING SOON: $c"
    done
    ```

### 🔹 2. Containers + Kubernetes
3. 🟡🔥 How do you debug CrashLoopBackOff and a failing probe? → `logs --previous` for the crash. `describe` events show `Liveness probe failed` / `Readiness probe failed` with the reason.

    Ans: For the crash I read the previous container's logs and the exit code, see **COGNIZANT Q5**. For probes, the events in `kubectl describe pod` show which probe failed and why, for example a timeout or a 500. Common probe mistakes: the wrong port or path, a timeout that is too short, or a liveness probe that fires before a slow app has started (add a startup probe). Another mistake is a liveness probe that checks the database, so a DB blip restarts every pod.

4. 🔴🔥 How do you enforce pod security and resource limits? → **Pod Security Admission** (restricted), `securityContext`, policy engine (Kyverno/Gatekeeper), **LimitRange + ResourceQuota**.

    Ans: I label namespaces with Pod Security Admission at the `restricted` level, which blocks privileged pods, host access and running as root. Each pod's `securityContext` runs as non-root, with a read-only root filesystem and all Linux capabilities dropped. Kyverno or Gatekeeper add rules such as "images only from our registry" and "limits are required". For resources, a LimitRange gives default requests and limits to pods that don't set them, and a ResourceQuota caps the total each namespace can use.

    ```yaml
    securityContext:
      runAsNonRoot: true
      readOnlyRootFilesystem: true
      allowPrivilegeEscalation: false
      capabilities: { drop: ["ALL"] }
    ```

### 🔹 3. CI/CD + Governance
5. 🔴🔥 How do you add approvals, audit trails and segregation of duties? → Protected branches + **required reviewers**, **environment approvals** by a different person, everything logged.

    Ans: Code can only reach main through a pull request reviewed by someone other than the author (CODEOWNERS, branch protection). Production deploys need approval from a separate group, such as release managers, through GitHub Environments or Jenkins `input` with an allowed-approvers list. The developer who wrote the change can't approve it into prod, which is segregation of duties. Every step is linked to a change ticket, and pipeline logs, approvals and CloudTrail events are kept as the audit trail.

6. 🔴🔥 How do you ensure only signed, scanned artifacts reach production? → Same as **PAYPAL Q9**.

7. 🔴 How do you roll back safely in a regulated environment? → **Pre-approved rollback** in the change plan, redeploy the **previous signed version**, record everything.

    Ans: In a regulated company, every change request already includes a rollback plan that was approved with it. So rolling back to the previous signed and scanned version doesn't need a new approval in the middle of an incident. The rollback runs through the same audited pipeline, not by hand, so it is logged. DB changes are designed to be backward compatible so the old version still works. Afterwards the incident and its evidence are attached to the change record.

### 🔹 4. Cloud + Infrastructure
8. 🟡🔥 How do you design HA across availability zones? → Same as **COGNIZANT Q10**.

9. 🟡🔥 Explain IAM least privilege with a real example. → Same as **COGNIZANT Q11**.

### 🔹 5. Terraform + IaC
10. 🟡🔥 How do you handle state locking and concurrent deployments? → State lock + **one pipeline per state**, with CI concurrency limits so applies queue instead of colliding.

    Ans: The backend lock stops two applies from writing state at the same time; the second one waits or fails. On top of that, CI uses a concurrency group per state file, so runs for the same environment are queued. Applies only happen from CI after an approved plan, and the saved plan file is what gets applied, so nothing changes between review and apply. See also **TECH MAHINDRA Q12**.

    ```yaml
    # GitHub Actions
    concurrency: { group: terraform-prod, cancel-in-progress: false }
    ```

11. 🔴🔥 How do you enforce guardrails with policy as code? → Check the **plan** in CI with **OPA/Conftest, Sentinel or Checkov**, and use **SCPs** in AWS as the final backstop.

    Ans: Before any apply, CI converts the plan to JSON and checks it against policies written as code, for example: no public S3 buckets, encryption required, mandatory tags, only approved instance types. If a policy fails, the pipeline stops. Checkov or tfsec also scan the code itself. Because someone could bypass Terraform, AWS Service Control Policies enforce the most important rules at the account level.

    ```bash
    terraform plan -out tf.plan && terraform show -json tf.plan > plan.json
    conftest test plan.json --policy policy/
    checkov -d .
    ```

### 🔹 6. Security + DevSecOps
12. 🔴🔥 Where do you place SAST, DAST and container scanning? → **SAST + dependency scan** on every PR, **image scan** after build, **DAST** against a deployed test environment, **runtime scans** in prod.

    Ans: SAST (SonarQube, Semgrep) and dependency scanning (Snyk, Dependabot) run on each pull request, because they only need the source code and feedback is fastest there. After the image is built, Trivy scans it and fails on critical CVEs. DAST (OWASP ZAP) needs a running app, so it runs against the deployed QA or staging environment. In production, the registry re-scans images regularly and runtime tools like Falco watch for suspicious behaviour.

13. 🔴🔥 How do you manage secrets rotation for payment services? → Same as **PAYPAL Q12**.

14. 🔴 How do you meet PCI-aligned controls and prove compliance? → The controls from **PAYPAL Q13**, plus **automated evidence**: AWS Config, Security Hub, audit logs, access reviews.

    Ans: The controls themselves are network segmentation, least privilege, encryption, logging, vulnerability management and change control. To prove them, I rely on automated evidence instead of screenshots: AWS Config rules and Security Hub PCI standards report compliance continuously, CloudTrail logs are kept and protected, pipeline approvals are recorded, and access reviews and vulnerability scans run on a schedule. When the auditor asks, we export reports rather than gather proof by hand.

### 🔹 7. Monitoring + Observability
15. 🔴 How do you design alerting and on-call for critical payment systems? → **SLO-based paging**, clear severity levels, primary + secondary on-call with escalation, **runbooks**, review after each incident.

    Ans: Alerts that page are based on SLO burn rate and synthetic transaction checks, so they reflect real payment failures. Each alert has a severity: Sev1 pages immediately, Sev3 becomes a ticket. PagerDuty has a primary and a secondary on-call with automatic escalation if nobody acknowledges within a few minutes. Every page has a runbook, and after each incident we review whether the alert was useful and tune it.

16. 🟡🔥 How do you investigate an incident using logs, metrics and traces? → Same as **PAYPAL Q15**.

### 🔹 8. Scenario
17. 🔴🔥 Transactions fail intermittently after a deploy. How do you investigate and restore? → Same as **PAYPAL Q16**.

18. 🔴🔥 A Terraform change altered a critical resource. How do you recover safely? → **Stop further applies**, assess the damage, restore from backup/snapshot or old state, then fix the code and add guardrails.

    Ans: First I stop any further pipeline runs so the problem doesn't grow. Then I compare the current state with the previous version of the state file (S3 versioning keeps it) to see exactly what changed. If data was lost, I restore from the latest snapshot or point-in-time backup. If only settings changed, I revert the code commit and apply again. Sometimes I first need `terraform import` or `state rm` to make the state match reality. Afterwards I add `prevent_destroy` to critical resources, a policy check that blocks plans that destroy or replace them, and mandatory plan review.

    ```hcl
    resource "aws_db_instance" "main" {
      # ...
      deletion_protection = true
      lifecycle { prevent_destroy = true }
    }
    ```

19. 🟡🔥 Write a script to check service health and alert the on-call engineer. → Same as **WALMART Q17**. Send the alert to the **PagerDuty Events API** instead of Slack.

---

## DELL

### 🔹 1. Linux + Shell Scripting
1. 🟡 How do you debug a node where workloads fail to schedule? → `describe pod` shows the scheduler's reason: **taints, cordon, not enough resources, pressure conditions, pod limit**.

    Ans: The pod's events explain why the scheduler skipped each node. On the node side, I check whether it is cordoned (`SchedulingDisabled`), has a taint the pods don't tolerate, reports disk or memory pressure, or has no CPU or memory left once existing requests are counted. On EKS, the maximum pod count can also be reached because each pod needs an IP from the subnet.

    ```bash
    kubectl describe node <node> | grep -A5 -E "Taints|Conditions|Allocated"
    kubectl get node <node> -o jsonpath='{.spec.unschedulable}'
    ```

2. 🟡 Write a Bash script to collect host metrics every minute. → Read load, memory and disk, append them to a CSV, run from cron every minute. In prod, use **node_exporter**.

    Ans: The script records the time, load average, memory used and root disk usage as one CSV line, and cron runs it every minute. That's fine for a quick investigation. For real monitoring I'd use node_exporter or the CloudWatch agent instead.

    ```bash
    #!/usr/bin/env bash
    # cron: * * * * * /opt/scripts/metrics.sh
    echo "$(date +%FT%T),$(cut -d' ' -f1 /proc/loadavg),$(free -m | awk '/Mem/{print $3}'),$(df -P / | awk 'NR==2{print $5}')" \
      >> /var/log/host-metrics.csv
    ```

### 🔹 2. Containers
3. 🟡 Difference between Docker, containerd and CRI-O? → Docker = **full developer toolkit**. containerd = **the runtime underneath Docker**. CRI-O = **a runtime built only for Kubernetes**.

    Ans: Docker is the full developer tool: CLI, image builds, networking, Compose. Underneath, it uses containerd to actually run containers, and containerd calls runc. Kubernetes talks to runtimes through the CRI interface, and since version 1.24 it no longer supports Docker directly (dockershim was removed), so clusters use containerd (EKS, GKE) or CRI-O (OpenShift). Images built with Docker still run everywhere because they follow the same OCI format.

4. 🟡🔥 How do you troubleshoot a container restart loop? → Read the **exit code** and **previous logs**, then check OOM, probes, config and the start command.

    Ans: The exit code tells me the category: 137 means OOMKilled or killed, 1 is an app error, 127 is a wrong command. The previous container's logs give the actual error. Then I check whether the memory limit is too low, whether a liveness probe is killing a healthy but slow app, whether a config or secret is missing, and whether a dependency is unreachable at startup. See **COGNIZANT Q4–Q5**.

### 🔹 3. Kubernetes
5. 🔴🔥 How does the scheduler decide pod placement? → **Filter** out nodes that can't run the pod, **score** the rest, **bind** the pod to the best one.

    Ans: The scheduler watches for pods with no node assigned. First it filters: it removes nodes without enough free requested CPU or memory, with taints the pod doesn't tolerate, that don't match node selectors or affinity, or where the pod's volume can't attach. Then it scores the remaining nodes, preferring balanced resource use, spread across zones and affinity preferences. It binds the pod to the highest-scoring node, and the kubelet on that node starts it. I influence placement with nodeSelector, affinity and anti-affinity, taints and tolerations, topology spread, and priority classes.

6. 🔴 How do you debug Pending pods and CNI issues? → Pending → **scheduler events**. If the pod is stuck at `ContainerCreating` with network errors → **CNI**: aws-node logs, **subnet IP exhaustion**.

    Ans: Pending pods are covered in **COGNIZANT Q5**. If a pod is scheduled but stuck in ContainerCreating with errors like "failed to set up sandbox" or "failed to assign an IP address", it's a CNI problem. On EKS I check the `aws-node` DaemonSet pods and their logs, whether the subnets have free IPs left, and the per-instance pod limit. Fixes: add subnets or a secondary CIDR, turn on prefix delegation, or restart a failed CNI pod.

    ```bash
    kubectl -n kube-system get pods -l k8s-app=aws-node
    kubectl -n kube-system logs -l k8s-app=aws-node --tail=50
    aws ec2 describe-subnets --query 'Subnets[].[SubnetId,AvailableIpAddressCount]'
    ```

7. 🟡🔥 How do you do zero-downtime deployments and rollbacks? → Same as **WALMART Q6** and **TECH MAHINDRA Q16**.

### 🔹 4. CI/CD
8. 🔴 How do you build a pipeline with automated rollback? → After deploy, **watch health and metrics**. If they fail, **roll back automatically** (`helm --atomic` or a canary analysis).

    Ans: The simplest version is `helm upgrade --atomic --timeout 5m`: if the new pods don't become ready in time, Helm rolls back by itself. Next level: after the rollout, the pipeline runs smoke tests and checks error rate for a few minutes, and calls `rollout undo` if anything fails. The most advanced option is Argo Rollouts with canary analysis, see **PAYPAL Q8**.

    ```bash
    helm upgrade --install app ./chart --atomic --timeout 5m --set image.tag=$TAG
    ```

9. 🟡🔥 How do you troubleshoot a flaky pipeline? → Find the **pattern** (same test? same agent? same time of day?), then remove the shared state, timing or network dependency behind it.

    Ans: I first collect data: which step fails, how often, and on which agents. Common causes are tests that depend on each other or on a fixed sleep, tests sharing a database, network downloads from external repos that sometimes time out, agents with leftover files or a full disk, and dependency versions that aren't pinned. Fixes: isolate and quarantine flaky tests, cache or mirror dependencies, use fresh ephemeral agents, pin versions, and add retries only for real network steps, never to hide a broken test.

### 🔹 5. Cloud + Infrastructure
10. 🔴 How do you design a multi-cluster or hybrid-cloud platform? → Same blueprint for every cluster through **IaC + GitOps**, a central identity and observability layer, connected networks.

    Ans: Every cluster, whether EKS, on-prem or another cloud, is built from the same Terraform modules and gets the same platform add-ons (ingress, monitoring, policies) through ArgoCD ApplicationSets. Identity is central (SSO plus Kubernetes RBAC), metrics and logs from all clusters go to one place, and networks are connected through Transit Gateway, VPN or Direct Connect with no overlapping CIDRs. Traffic between clusters goes through DNS-based routing or a service mesh. This lets teams deploy the same way to any cluster.

11. 🔴 How do you plan capacity and failover for stateful workloads? → Size for **storage, IOPS and replicas**, not only CPU. Use **replicas across AZs**, tested backups and **PDBs**.

    Ans: Stateful systems need storage capacity, IOPS and network throughput planned with headroom, and I watch growth trends so disks don't fill up. For failover, I run replicas in different AZs (Multi-AZ RDS, or a StatefulSet with anti-affinity and a database that replicates), keep a PDB so maintenance never takes down a majority, and take regular snapshots whose restores I actually test. Note that EBS volumes are tied to one AZ, so failover depends on the database's replication, not on moving the disk.

### 🔹 6. Terraform + IaC
12. 🟡🔥 How do you manage state, modules and workspaces? → See **TECH MAHINDRA Q12** (state and workspaces) and **WALMART Q11** (modules).

13. 🟡🔥 How do you handle infrastructure drift? → Same as **HCL TECH Q13**.

### 🔹 7. Monitoring + Observability
14. 🔴🔥 How do you design alerting that pages only on real impact? → Same as **PAYPAL Q14**.

15. 🟡🔥 How do you use metrics and traces during an incident? → Same as **PAYPAL Q15**.

### 🔹 8. Security + DevSecOps
16. 🟡🔥 How do you implement least privilege and secrets management? → IAM roles per workload (**IRSA**), RBAC per team, secrets in **Secrets Manager/Vault** synced at runtime. See **COGNIZANT Q11** and **PAYPAL Q12**.

17. 🔴 How do you secure east-west traffic with network policies or a mesh? → **Default-deny NetworkPolicies** + explicit allows. A mesh adds **mTLS** and identity-based authorization.

    Ans: By default every pod can reach every other pod. I start each namespace with a default-deny policy and then allow only the flows that are needed, such as frontend → orders on port 8080. That controls *who can connect*. A service mesh like Istio adds mutual TLS, so traffic is encrypted and each service proves its identity with a certificate, plus authorization rules like "only the orders service may call payments". The CNI must support NetworkPolicies (Calico, Cilium, or the VPC CNI with policy enabled).

    ```yaml
    apiVersion: networking.k8s.io/v1
    kind: NetworkPolicy
    metadata: { name: default-deny, namespace: payments }
    spec: { podSelector: {}, policyTypes: [Ingress, Egress] }
    ```

### 🔹 9. Scenario
18. 🔴🔥 A node goes NotReady under load. What happens and what do you do? → Kubernetes marks it NotReady and **evicts its pods after about 5 minutes**. Find the cause (usually memory/PID pressure or a kubelet that is out of resources).

    Ans: When the kubelet stops reporting, the node turns NotReady. After the default toleration of about 5 minutes, its pods are evicted and recreated on other nodes, which can overload those nodes if there's no spare capacity. Under heavy load, the usual cause is the node running out of memory, so the kernel's OOM killer or the kubelet itself struggles, often because pods have no limits or system resources weren't reserved. I cordon the node, check kubelet logs and pressure conditions, and let the autoscaler replace it. Long term: set requests and limits, reserve resources for the system (`kubeReserved`/`systemReserved`), and keep spare capacity. See **HCL TECH Q17**.

19. 🟡🔥 Write a script to monitor a service and auto-restart on failure. → Same as **WALMART Q17**.

20. 🔴 A rollout is stuck halfway. How do you diagnose and recover? → `rollout status` + look at the **new pods**: they're failing readiness, Pending, or can't pull the image. **Undo** or fix and continue.

    Ans: A rolling update waits until new pods are Ready. If they never become Ready, it stops partway with some old and some new pods. `kubectl rollout status` shows it's stuck, and the new ReplicaSet's pods show why: failing readiness probes, CrashLoop, ImagePull errors, or Pending because there's no capacity for the extra surge pods. A `progressDeadlineSeconds` marks the rollout as failed. I recover with `kubectl rollout undo`, or fix the cause and let it continue. If it's an Argo Rollout, I check the analysis run.

    ```bash
    kubectl rollout status deploy/web --timeout=60s
    kubectl get rs -l app=web; kubectl describe pod <new-pod>
    kubectl rollout undo deploy/web
    ```

---

## JUNIPER NETWORKS

### 🔹 1. Linux + Networking
1. 🟡🔥 How do you debug a connectivity issue between two services? (ports, DNS, routes) → Go **layer by layer**: DNS → route → port open? → firewall/SG → app listening?

    Ans: I start from the client side and test each layer. Does the name resolve (`dig`)? Is there a route to the IP (`ip route get`, `traceroute`)? Can I open the TCP port (`nc -zv` or `curl -v`)? If the connection times out, something is dropping packets, usually a security group, NACL or firewall. If it's refused, the host is reachable but nothing listens on that port, so I check on the server with `ss -lntp` whether the app is bound to the right port and to `0.0.0.0` rather than `127.0.0.1`. `tcpdump` on both ends confirms where the packets stop.

    ```bash
    dig +short orders.internal
    ip route get 10.0.2.15
    nc -zv 10.0.2.15 8080          # timeout = filtered, refused = nothing listening
    ss -lntp | grep 8080            # on the server
    ```

2. 🟡🔥 Explain what ss, netstat, tcpdump and dig each tell you. → `ss`/`netstat` = **sockets and ports**. `tcpdump` = **actual packets**. `dig` = **DNS answers**.

    Ans: `ss` (the modern, faster replacement for `netstat`) shows which ports are listening, which process owns them, and current connections with their state, such as many `TIME_WAIT` or `SYN_SENT`. `tcpdump` captures the real packets, so I can see whether a SYN goes out and whether a reply comes back, or whether there are resets and retransmits. `dig` asks DNS directly and shows the answer, the TTL and which server answered, which is useful to tell a DNS problem from a network problem.

    ```bash
    ss -lntp                      # listening TCP ports + process
    ss -tan state established | wc -l
    tcpdump -i any -nn port 443 and host 10.0.2.15
    dig api.example.com +short; dig @8.8.8.8 api.example.com
    ```

### 🔹 2. Containers + Kubernetes
3. 🔴🔥 How do you troubleshoot pod-to-pod communication failures? → Test **pod IP directly**, then the **Service name**. Check NetworkPolicy, CNI health and CoreDNS.

    Ans: I run a debug pod and first call the target pod's IP directly. If that fails, the problem is below Kubernetes Services: a NetworkPolicy blocking it, the CNI on one of the nodes, or security groups between nodes. If the IP works but the Service name doesn't, I check DNS (CoreDNS pods, `nslookup`) and the Service's endpoints and ports. Checking whether only pods on certain nodes fail helps to point at one broken node.

    ```bash
    kubectl run dbg --rm -it --image=nicolaka/netshoot -- bash
    # inside: curl -v 10.0.3.21:8080 ; nslookup orders.default.svc.cluster.local ; curl orders:80
    kubectl get networkpolicy -A
    kubectl -n kube-system get pods -l k8s-app=kube-dns
    ```

4. 🟡🔥 Explain ClusterIP, NodePort, LoadBalancer and Ingress. → Services (ClusterIP / NodePort / LB) work at **L4**. Ingress is an **L7 HTTP router** that sends many apps through one LB.

    Ans: ClusterIP, NodePort and LoadBalancer are covered in **TECH MAHINDRA Q5**. Ingress is different: it isn't a Service type but a set of HTTP routing rules, carried out by an Ingress controller such as NGINX or the AWS Load Balancer Controller. One load balancer can route `/api` to one service and `shop.example.com` to another, and handle TLS. That is far cheaper than one cloud LB per service.

    ```yaml
    apiVersion: networking.k8s.io/v1
    kind: Ingress
    metadata: { name: web }
    spec:
      ingressClassName: nginx
      rules:
      - host: shop.example.com
        http:
          paths:
          - { path: /api, pathType: Prefix, backend: { service: { name: api, port: { number: 80 } } } }
          - { path: /,    pathType: Prefix, backend: { service: { name: web, port: { number: 80 } } } }
    ```

### 🔹 3. Kubernetes Networking
5. 🔴 How does a CNI plugin work and how do you debug a CNI issue? → The kubelet calls the CNI when a pod starts. It **gives the pod an IP and connects it** to the network.

    Ans: When a pod is created, the kubelet asks the container runtime to create the network namespace and then calls the CNI plugin. The plugin assigns an IP to the pod, creates the virtual interface and sets up the routes so the pod can reach others. The AWS VPC CNI gives pods real VPC IPs from the subnet. Calico and Cilium use their own IP ranges and routing. Typical problems: pods stuck in ContainerCreating with "failed to assign IP", which usually means the subnet ran out of IPs, or the CNI DaemonSet pod is unhealthy on a node. See **DELL Q6** for the commands.

6. 🟡🔥 How do network policies control traffic between pods? → They are **pod-level firewalls** chosen by labels. Once a pod is selected, **only allowed traffic passes**.

    Ans: Without any policy, all pods can talk to all pods. A NetworkPolicy selects pods by label and lists which sources (pods, namespaces, IP ranges) and ports may reach them, and optionally where they may connect out. Once a pod is selected by any policy for a direction, everything not explicitly allowed in that direction is blocked. The CNI enforces it, so the CNI must support policies. A common setup is default-deny per namespace plus specific allows.

    ```yaml
    apiVersion: networking.k8s.io/v1
    kind: NetworkPolicy
    metadata: { name: allow-frontend-to-orders, namespace: shop }
    spec:
      podSelector: { matchLabels: { app: orders } }
      policyTypes: [Ingress]
      ingress:
      - from: [ { podSelector: { matchLabels: { app: frontend } } } ]
        ports: [ { port: 8080, protocol: TCP } ]
    ```

7. 🔴 What does a service mesh add on top of basic networking? → **mTLS, traffic control (retries, canaries), and per-request telemetry**, without changing app code.

    Ans: A mesh like Istio or Linkerd puts a proxy next to each pod (or uses a per-node proxy in ambient mode). All traffic passes through these proxies, which adds: automatic mutual TLS and identity-based access rules between services; traffic control such as retries, timeouts, circuit breaking and percentage-based canary splits; and consistent metrics and traces for every call. The cost is extra latency, resource use and operational complexity, so it's worth it mainly when you have many services and need these features.

### 🔹 4. CI/CD
8. 🟡🔥 Walk me through a pipeline from commit to deploy. → PR → build + tests + scans → image to registry → deploy dev → tests → **approval** → prod → monitor.

    Ans: A developer opens a pull request, which triggers the build, unit tests, SonarQube and dependency scanning; it merges only if they pass and a reviewer approves. On merge, CI builds the Docker image, tags it with the commit SHA, scans it with Trivy and pushes it to ECR. The deploy step updates the image tag, either through `helm upgrade` or by committing to the GitOps repo for ArgoCD. It goes to dev first with smoke tests, then staging, then prod after an approval. After the prod deploy, we watch error rate and latency and roll back if they get worse.

9. 🟡🔥 How do you roll back a failed release? → Same as **TECH MAHINDRA Q16**.

### 🔹 5. Cloud + Infrastructure
10. 🟡🔥 How do you design a secure VPC with public and private subnets? → Same layout as **HCL TECH Q10**, plus **flow logs, VPC endpoints, tight SGs/NACLs and no public IPs** on app servers.

    Ans: The layout is as in HCL Tech Q10. For security, I add: no public IPs on anything in private subnets; security groups that reference each other (only the ALB's SG may reach the app, only the app's SG may reach the DB); VPC endpoints so traffic to S3, ECR and Secrets Manager stays inside AWS; VPC Flow Logs for auditing; access through SSM instead of bastion hosts; and AWS WAF in front of the ALB.

11. 🟡🔥 Explain load balancing and health checks across AZs. → The LB has a node in **each AZ**. Health checks **remove bad targets**. **Cross-zone** balancing spreads load evenly.

    Ans: An ALB or NLB runs in every AZ you enable and sends traffic only to targets that pass health checks, for example HTTP 200 from `/health` every 10 seconds. A target that fails a few checks in a row is taken out until it recovers. Cross-zone load balancing spreads traffic evenly across all targets in all AZs, and is always on for ALB. The ASG can use the LB health check too, so unhealthy instances get replaced. If an entire AZ fails, its targets fail their health checks and traffic shifts to the other AZs.

### 🔹 6. Terraform + IaC
12. 🟡🔥 How do you manage state and drift? → Same as **WALMART Q12** and **HCL TECH Q13**.

13. 🟡 How do you provision network infrastructure as code? → A **VPC module** that creates subnets, routes, NAT and endpoints from variables, with CIDRs planned so they **don't overlap**.

    Ans: I use a well-tested VPC module, either the community `terraform-aws-modules/vpc` or our own. It takes a CIDR and the AZ list and creates public and private subnets, route tables, the IGW, NAT gateways and endpoints. CIDRs are planned centrally so VPCs never overlap, which matters for peering and Transit Gateway later. Security groups, Transit Gateway attachments and Route 53 zones are also in code. Network state is kept separate from app state because it changes rarely and is high-risk.

    ```hcl
    module "vpc" {
      source  = "terraform-aws-modules/vpc/aws"
      version = "~> 5.0"
      name            = "prod"
      cidr            = "10.10.0.0/16"
      azs             = ["us-east-1a", "us-east-1b", "us-east-1c"]
      public_subnets  = ["10.10.0.0/24", "10.10.1.0/24", "10.10.2.0/24"]
      private_subnets = ["10.10.16.0/20", "10.10.32.0/20", "10.10.48.0/20"]
      enable_nat_gateway = true
      one_nat_gateway_per_az = true
    }
    ```

### 🔹 7. Monitoring + Observability
14. 🟡 How do you monitor network latency and packet loss? → **Active probes** (blackbox exporter, ping/mtr) + **passive metrics** (retransmits, drops, LB latency, flow logs).

    Ans: Active checks send test traffic: Prometheus blackbox exporter or CloudWatch Synthetics probe endpoints and record response time and failures, and `mtr` shows loss hop by hop. Passive metrics come from the hosts and network: TCP retransmits and interface drops from node_exporter, LB latency and target connection errors in CloudWatch, and rejected flows in VPC Flow Logs. I alert on sustained latency increase or loss above about 1%.

    ```bash
    mtr -rwc 100 10.0.2.15
    netstat -s | grep -i retrans
    ```

15. 🟡🔥 How do you use metrics and traces to find a bottleneck? → Same as **WALMART Q14** and **PAYPAL Q15**.

### 🔹 8. Security + DevSecOps
16. 🟡🔥 How do you implement least privilege and secrets management? → Same as **DELL Q16**.

17. 🔴 How do you secure east-west traffic in a cluster? → Same as **DELL Q17**.

### 🔹 9. Scenario
18. 🔴🔥 A service intermittently times out talking to another. How do you investigate? → "Intermittent" = **some** pods, nodes, IPs or times. Find the pattern, then check DNS, conntrack, pool limits and the target's saturation.

    Ans: I first look for what the failing calls have in common: one source pod or node, one target pod, one AZ, or certain times of day. Then the usual suspects: DNS lookups timing out (CoreDNS overloaded, the `ndots` setting causing extra lookups), the node's conntrack table filling up, connection pools exhausted, a target pod that is overloaded or in GC pauses, an idle-timeout mismatch where the LB closes connections the client still reuses, or packet drops between AZs. Traces show whether the time goes to connecting or to waiting for the response, and `tcpdump` confirms retransmits.

    ```bash
    kubectl -n kube-system logs -l k8s-app=kube-dns | grep -i timeout
    conntrack -S; sysctl net.netfilter.nf_conntrack_count net.netfilter.nf_conntrack_max
    ```

19. 🟡🔥 Write a script to test connectivity to a list of endpoints and report failures. → Loop over `host:port` lines, try a TCP connect with a **timeout**, print OK/FAIL, exit non-zero if anything failed.

    Ans: The script reads endpoints from a file, tries to open a TCP connection to each with a 3-second timeout using Bash's built-in `/dev/tcp`, and prints the result. It exits with a non-zero code if any endpoint failed, so it can be used in CI or cron to trigger an alert.

    ```bash
    #!/usr/bin/env bash
    # endpoints.txt:  db.internal:5432   api.example.com:443
    fail=0
    while IFS=: read -r host port; do
      if timeout 3 bash -c "</dev/tcp/$host/$port" 2>/dev/null; then
        echo "OK    $host:$port"
      else
        echo "FAIL  $host:$port"; fail=1
      fi
    done < endpoints.txt
    exit $fail
    ```

20. 🔴 A rollout breaks cross-service routing. How do you diagnose and recover? → **Roll back first**, then diff what changed in **labels, ports, Service/Ingress rules or mesh config**.

    Ans: If routing broke during a rollout, I roll back immediately to restore traffic. Then I compare the old and new manifests. Typical causes: pod labels changed so the Service selector no longer matches (endpoints become empty), a renamed or changed container port, an Ingress path or host rule changed, a new NetworkPolicy blocking traffic, or an Istio VirtualService pointing to a subset that doesn't exist. `kubectl get endpoints` and the Ingress or mesh config usually show the cause quickly.

---

## ERICSSON

### 🔹 1. Linux + Shell Scripting
1. 🟡🔥 How do you troubleshoot a service that fails to start under systemd? → Same as **TECH MAHINDRA Q1**: `systemctl status`, `journalctl -u svc`, then path, user, env file, port, dependencies, SELinux.

2. 🟡 Write a Bash script to check service status across a list of hosts. → Loop over hosts, **SSH with a timeout** in batch mode, print the status. At scale, use **Ansible**.

    Ans: The script reads hosts from a file and runs `systemctl is-active` over SSH on each one. `ConnectTimeout` stops it hanging on a dead host and `BatchMode` stops it waiting for a password. Each host gets one line of output. For more than a handful of servers I'd use an Ansible ad-hoc command instead, which runs in parallel.

    ```bash
    #!/usr/bin/env bash
    SERVICE="nginx"
    while read -r host; do
      status=$(ssh -n -o ConnectTimeout=5 -o BatchMode=yes "$host" "systemctl is-active $SERVICE" 2>/dev/null || echo "unreachable")
      printf "%-25s %s\n" "$host" "$status"
    done < hosts.txt
    # Ansible: ansible all -i hosts.txt -m shell -a "systemctl is-active nginx"
    ```

### 🔹 2. Docker + Containers
3. 🟡🔥 How do you troubleshoot a container restart loop? → Same as **DELL Q4**.

4. 🟡🔥 Explain multi-stage builds and image optimization. → See **TECH MAHINDRA Q3** (multi-stage) and **COGNIZANT Q3** (size and build speed).

### 🔹 3. Kubernetes
5. 🟡🔥 How do you troubleshoot CrashLoopBackOff and Pending pods? → Same as **COGNIZANT Q5**.

6. 🟡🔥 Explain readiness, liveness and startup probes. → Same as **HCL TECH Q7**.

7. 🟡🔥 How do you do zero-downtime deployments and rollbacks? → Same as **WALMART Q6** and **TECH MAHINDRA Q16**.

### 🔹 4. CI/CD
8. 🔴 How do you design a pipeline for a large, multi-team product? → **Reusable pipeline templates**, each team owns its service pipeline, **build only what changed**, shared gates, independent deploys.

    Ans: The platform team provides reusable building blocks (Jenkins shared libraries or GitHub Actions reusable workflows) with the standard stages and security gates already built in. Each team plugs in their own service and owns its pipeline. In a monorepo, the pipeline detects which services changed and builds only those, in parallel. Each service is versioned and deployed independently, so one team's broken build doesn't block others. An integration environment and contract tests catch problems between services.

    ```yaml
    # GitHub Actions — team pipeline calls the shared template
    jobs:
      ci:
        uses: org/platform-workflows/.github/workflows/java-service.yml@v3
        with: { service: orders, java-version: "21" }
        secrets: inherit
    ```

9. 🟡🔥 How do you troubleshoot a pipeline that suddenly fails? → "Suddenly" means **something changed**: the code, a dependency, a plugin, credentials, the agent or an external service.

    Ans: I read the failing step's log and compare it with the last green run. Since the pipeline used to work, something changed: a new commit, a dependency version that wasn't pinned, a Jenkins plugin or tool update, an expired token or certificate, a full disk on the agent, an external registry being down or rate-limiting, or a changed base image. Re-running the last good commit tells me quickly whether the code or the environment is the cause.

### 🔹 5. Cloud + Infrastructure
10. 🟡🔥 How do you design HA across availability zones? → Same as **COGNIZANT Q10**.

11. 🟡🔥 Explain disaster recovery with RTO and RPO. → **RTO** = how long you can be **down**. **RPO** = how much **data** you can lose. They decide the DR strategy and its cost.

    Ans: RTO (Recovery Time Objective) is the maximum acceptable downtime, for example 1 hour. RPO (Recovery Point Objective) is the maximum acceptable data loss measured in time, for example 5 minutes of transactions. Tighter targets cost more. AWS describes four strategies, from cheapest to most expensive: backup and restore (hours), pilot light (core data replicated, servers off), warm standby (a small copy running) and multi-site active-active (near zero). The business agrees the targets per system, and we prove them with regular DR drills.

    | Strategy | RTO | RPO | Cost |
    |---|---|---|---|
    | Backup & restore | hours | hours | $ |
    | Pilot light | 10s of min | minutes | $$ |
    | Warm standby | minutes | seconds | $$$ |
    | Active-active | ~0 | ~0 | $$$$ |

### 🔹 6. Terraform + IaC
12. 🟡🔥 How do you manage state, modules and workspaces? → See **TECH MAHINDRA Q12** and **WALMART Q11**.

13. 🟡🔥 How do you handle infrastructure drift? → Same as **HCL TECH Q13**.

### 🔹 7. Monitoring + Observability
14. 🟡🔥 How do you design monitoring and alerting with Prometheus and Grafana? → Prometheus **scrapes** metrics. Alertmanager **routes alerts**. Grafana **shows dashboards**. On Kubernetes, use **kube-prometheus-stack**.

    Ans: On Kubernetes I install kube-prometheus-stack with Helm. It brings Prometheus, Alertmanager, Grafana, node_exporter and kube-state-metrics. Applications expose `/metrics`, and a ServiceMonitor tells Prometheus to scrape them. Alert rules are stored as code (PrometheusRule), Alertmanager routes them by team and severity to Slack or PagerDuty, and Grafana dashboards are also kept in Git. For long-term storage across clusters, I add Thanos or Grafana Mimir.

    ```yaml
    apiVersion: monitoring.coreos.com/v1
    kind: ServiceMonitor
    metadata: { name: orders, labels: { release: prometheus } }
    spec:
      selector: { matchLabels: { app: orders } }
      endpoints: [ { port: http, path: /metrics, interval: 30s } ]
    ```

15. 🟡🔥 How do you use logs and traces to debug a production incident? → Same as **PAYPAL Q15**.

### 🔹 8. Security + DevSecOps
16. 🟡🔥 How do you implement secrets management and least privilege? → Same as **DELL Q16**.

17. 🔴🔥 How do you integrate SAST, DAST and container scanning? → Same as **VISA Q12**.

### 🔹 9. Scenario
18. 🟡🔥 A service is down after a deploy. How do you investigate and restore it? → Same as **COGNIZANT Q16**.

19. 🟡🔥 Write a script to monitor a service and restart it on failure. → Same as **WALMART Q17**.

20. 🔴🔥 A Terraform change altered a critical resource. How do you recover safely? → Same as **VISA Q18**.

---

## VIRTUSA
*Role: Cloud / DevOps Engineer · Experience: 3–6 Years · Virtual · 7 November 2026*

### 🔹 1. Linux + Shell Scripting
1. 🟡🔥 How do you investigate a slow server with high load average? → Same as **WALMART Q1** and **COGNIZANT Q1**.

2. 🟡 Write a Bash script to clean old logs and report freed space. → Measure the folder size **before**, delete or compress old logs, measure **after**, print the difference.

    Ans: The script records the directory size in bytes, compresses logs older than 3 days, deletes compressed logs older than 14 days, measures again and prints how many MB were freed. The report gives a clear result in the cron output or an alert message.

    ```bash
    #!/usr/bin/env bash
    set -euo pipefail
    DIR=/var/log/myapp
    before=$(du -sb "$DIR" | cut -f1)
    find "$DIR" -name "*.log" -mtime +3 -exec gzip {} \;
    find "$DIR" -name "*.gz"  -mtime +14 -delete
    after=$(du -sb "$DIR" | cut -f1)
    echo "Freed $(( (before - after) / 1024 / 1024 )) MB in $DIR"
    ```

### 🔹 2. Docker + Containers
3. 🟡🔥 How do you troubleshoot a container that exits immediately? → Same as **COGNIZANT Q4**.

4. 🟡🔥 How do you reduce image size and speed up builds? → Same as **COGNIZANT Q3**.

### 🔹 3. Kubernetes
5. 🟡🔥 How do you debug a Pending pod and a failing probe? → Pending: **COGNIZANT Q5**. Failing probe: **VISA Q3**.

6. 🟡🔥 ClusterIP vs NodePort vs LoadBalancer vs Ingress? → See **TECH MAHINDRA Q5** and **JUNIPER Q4**.

7. 🟡🔥 How do you roll back a bad release? → Same as **TECH MAHINDRA Q16**.

### 🔹 4. CI/CD
8. 🟡🔥 Walk me through a pipeline from commit to deploy. → Same as **JUNIPER Q8**.

9. 🟡 How do you manage artifacts and versioning? → **Semantic versions for releases**, **commit SHA for every build**, immutable tags, retention rules. See **COGNIZANT Q9**.

    Ans: Every build is tagged with the short commit SHA, so any running image can be traced back to its exact code. Releases also get a semantic version tag like `v2.4.1`. I never deploy `latest`. Registries use immutable tags so a version can't be overwritten, and lifecycle rules delete old untagged images. Maven or npm artifacts go to Artifactory or Nexus with snapshot and release repositories kept separate.

### 🔹 5. Cloud + Infrastructure
10. 🟡🔥 How do you design HA infrastructure across AZs? → Same as **COGNIZANT Q10**.

11. 🟡🔥 Explain IAM roles vs users and least privilege. → **User** = a person or app with **permanent credentials**. **Role** = **temporary credentials** that someone assumes. Prefer roles.
## ZOHO (DevOps / SRE)
*Experience: 3–6 Years · Offline · 12 November 2026*

### 🔹 1. Linux + Shell Scripting
1. 🔴🔥 Explain the Linux boot process and how you'd recover a server via GRUB. → BIOS/UEFI → **GRUB** → kernel + initramfs → **systemd** → targets. To recover, **edit the kernel line in GRUB** to boot into rescue mode.

    Ans: The firmware (BIOS or UEFI) runs hardware checks and starts the bootloader, GRUB2. GRUB loads the kernel and the initramfs, a small temporary filesystem with the drivers needed to mount the real root disk. The kernel mounts root and starts systemd as process 1, which brings up services until it reaches the default target, usually `multi-user.target`. To recover a broken server, for example a bad fstab entry or a lost root password, I press `e` in the GRUB menu and add `rd.break` (RHEL) or `systemd.unit=rescue.target` to the kernel line. That gives me a shell where I remount root as writable, fix the problem and reboot. On AWS there's no console GRUB, so I attach the root volume to a rescue instance instead, or use the EC2 serial console.

    ```bash
    # after booting with rd.break (RHEL):
    mount -o remount,rw /sysroot
    chroot /sysroot
    passwd root            # or fix /etc/fstab
    touch /.autorelabel    # needed when SELinux is enabled
    exit; reboot
    ```

2. 🟡🔥 Write a Bash script to monitor CPU, memory and disk and alert on breach. → Read the three values, compare each with its threshold, send **one alert listing everything that breached**.

    Ans: The script calculates CPU usage from `top`, memory usage from `free` and root disk usage from `df`. Each one is compared with its own threshold, and any that are over are added to one message, so a bad moment sends one alert instead of three. Cron runs it every 5 minutes.

    ```bash
    #!/usr/bin/env bash
    CPU_T=85; MEM_T=90; DISK_T=80
    cpu=$(top -bn1 | awk '/Cpu\(s\)/{print int(100-$8)}')
    mem=$(free | awk '/Mem/{printf "%d", ($3/$2)*100}')
    disk=$(df -P / | awk 'NR==2{gsub("%","",$5);print $5}')
    msg=""
    (( cpu  > CPU_T  )) && msg+="CPU ${cpu}% "
    (( mem  > MEM_T  )) && msg+="MEM ${mem}% "
    (( disk > DISK_T )) && msg+="DISK ${disk}% "
    [[ -n "$msg" ]] && curl -s -X POST -d "{\"text\":\"ALERT $(hostname): $msg\"}" "$SLACK_WEBHOOK"
    ```

### 🔹 2. Docker + Containers
3. 🟡🔥 How do you troubleshoot a container restart loop? → Same as **DELL Q4**.

4. 🟡🔥 Explain volumes, networking and image layers. → **Volumes** keep data. **Networks** connect containers (bridge, host, user-defined with DNS). **Layers** are cached, read-only steps of the image.

    Ans: Volumes are covered in **HCL TECH Q4**. For networking, the default bridge network gives containers private IPs with NAT to the outside. A user-defined bridge network adds DNS, so containers can reach each other by name, which is what Docker Compose uses. Host networking shares the host's network directly, and `-p 8080:80` publishes a port. For layers, each Dockerfile instruction creates a read-only layer stacked on the previous ones, and a running container adds one thin writable layer on top. Layers are shared between images and cached during builds, which is why instruction order matters (see **COGNIZANT Q3**).

    ```bash
    docker network create app-net
    docker run -d --name db  --network app-net postgres:16
    docker run -d --name api --network app-net -e DB_HOST=db -p 8080:8080 myapi   # reaches "db" by name
    docker history myapi    # show the layers
    ```

### 🔹 3. Kubernetes
5. 🟡🔥 How do you debug CrashLoopBackOff and ImagePullBackOff? → Same as **WALMART Q3**.

6. 🟡🔥 Explain requests vs limits and what triggers an OOMKill. → Same as **PAYPAL Q4**.

7. 🟡🔥 How do you handle service discovery and DNS inside a cluster? → **CoreDNS** gives every Service a name: `svc.namespace.svc.cluster.local`. kube-proxy sends that **Service IP** to a ready pod.

    Ans: Every Service gets a DNS record from CoreDNS. Inside the same namespace a pod can just call `orders`; from another namespace it uses `orders.shop` or the full name `orders.shop.svc.cluster.local`. The name resolves to the Service's ClusterIP, and kube-proxy (iptables or IPVS rules on each node) forwards that IP to one of the ready pods behind it. A headless Service (`clusterIP: None`) returns the pod IPs directly, which StatefulSets use for stable names like `db-0.db`. For DNS problems I check the CoreDNS pods and logs and the pod's `/etc/resolv.conf`.

    ```bash
    kubectl run dbg --rm -it --image=busybox -- nslookup orders.shop.svc.cluster.local
    kubectl -n kube-system get pods -l k8s-app=kube-dns
    ```

### 🔹 4. CI/CD
8. 🟡🔥 How do you design a reliable pipeline with rollback? → **Build once**, gates at every stage, deploy immutable versions, **automatic rollback on failed health checks**. See **DELL Q8**.

    Ans: Reliability comes from a few habits: build the artifact once and promote that same version; pin tool and dependency versions; run on clean, ephemeral agents; and stop at the first failed gate. For rollback, every deploy is a versioned, immutable image, so rolling back means redeploying the previous one. I make it automatic with `helm --atomic`, post-deploy smoke tests, or canary analysis (see **DELL Q8** and **PAYPAL Q8**).

9. 🟡🔥 How do you troubleshoot a flaky build? → Same as **DELL Q9**.

### 🔹 5. Cloud / On-Prem + Infrastructure
10. 🔴 How do you design HA for a self-hosted application? → **Two or more app servers** behind **redundant load balancers** (keepalived floating IP), **replicated database**, shared or replicated storage, no single point of failure.

    Ans: Without a cloud provider, I build the redundancy myself. Two HAProxy or NGINX load balancers share a floating virtual IP using keepalived (VRRP), so if one dies, the other takes the IP within seconds. Behind them run at least two app servers, ideally in different racks or data centres. The database runs as a primary with a replica and automatic failover (Patroni for PostgreSQL, or MySQL Group Replication). Files go to replicated storage. Health checks remove failed nodes, and backups are kept off-site.

    ```conf
    # keepalived.conf (on LB1; LB2 uses state BACKUP, priority 100)
    vrrp_instance VI_1 {
      state MASTER
      interface eth0
      virtual_router_id 51
      priority 150
      virtual_ipaddress { 10.0.0.100 }
    }
    ```

11. 🟡🔥 Explain load balancing and failover strategies. → Algorithms: **round robin, least connections, IP hash**. Failover: **active-passive** or **active-active**, decided by **health checks**.

    Ans: A load balancer spreads requests using an algorithm. Round robin takes turns. Least connections sends to the least-busy server, which is good for long requests. IP hash keeps a client on the same server for sticky sessions. Health checks remove failed servers automatically. For failover, active-passive keeps a standby that takes over when the primary fails: simpler, but the standby sits idle. Active-active runs all nodes serving traffic: better use of capacity, but harder for stateful data. Across regions the same ideas apply at the DNS level with Route 53 failover or latency routing (see **WALMART Q16**).

### 🔹 6. Terraform + IaC
12. 🟡🔥 How do you manage state, modules and workspaces? → See **TECH MAHINDRA Q12** and **WALMART Q11**.

13. 🟡🔥 How do you handle infrastructure drift? → Same as **HCL TECH Q13**.

### 🔹 7. Monitoring + Observability
14. 🟡🔥 How do you design monitoring and alerting with Prometheus and Grafana? → Same as **ERICSSON Q14**.

15. 🟡🔥 How do you use traces to debug a slow service? → Same as **WALMART Q14**.

### 🔹 8. Security + DevSecOps
16. 🟡🔥 How do you implement secrets management and least privilege? → Same as **DELL Q16**.

17. 🟡🔥 How do you harden SSH and integrate vulnerability scanning? → SSH hardening as in **VISA Q1**. Scanning: **OS scans** (Inspector, OpenSCAP, Lynis) + **image scans** (Trivy) on a schedule and in CI.

    Ans: SSH hardening is covered in **VISA Q1**. For vulnerability scanning, servers are scanned continuously by AWS Inspector or an agent like Qualys or Wazuh, plus CIS benchmark checks with OpenSCAP or Lynis. Container images are scanned with Trivy in CI and re-scanned in the registry, because new CVEs appear after build. Findings go into tickets with a deadline based on severity (for example critical within 7 days), and patching is automated with Ansible or SSM Patch Manager.

### 🔹 9. Scenario
18. 🔴🔥 A service degrades under load. Walk me through your investigation. → Find the **first resource to saturate**: CPU, memory/GC, connection pools, DB, or a downstream service. Then **scale or remove the bottleneck**.

    Ans: I compare the service's metrics with the traffic graph to see at what load it starts to slow down. Then I look for the first thing that hits its limit: CPU or throttling, memory and GC pauses, thread or DB connection pools, DB CPU or lock waits, cache hit rate, or a downstream service that is slowing it down. Traces show where the extra time goes. In the moment, I scale out or rate-limit. Afterwards, I fix the bottleneck (a query, a pool size, caching) and load test to confirm the new limit.

19. 🟡🔥 Write a Bash script to health-check a service and restart it on failure. → Same as **WALMART Q17**.

20. 🔴 A critical job failed silently overnight. How do you detect and prevent it? → Alert on **missing success**, not only on errors: **heartbeat / dead-man's-switch** monitoring, correct exit codes, job-level alerts.

    Ans: A silent failure means nothing alerted, so watching for errors isn't enough. You need to notice when the success signal *doesn't* arrive. At the end of a successful run, the job pings a heartbeat service such as Healthchecks.io or Cronitor, or pushes a "last success" timestamp metric to Prometheus. An alert fires if that ping or metric is older than expected. I also make sure the script uses `set -euo pipefail` so errors produce a non-zero exit code, that cron output is logged rather than discarded, and, if it runs in Kubernetes, I alert on failed CronJobs. Finally, the job checks its own output, for example that the backup file exists and isn't empty.

    ```bash
    #!/usr/bin/env bash
    set -euo pipefail
    /opt/jobs/nightly_backup.sh
    test -s /backup/db-$(date +%F).sql.gz            # verify the output is not empty
    curl -fsS -m 10 https://hc-ping.com/<uuid>         # heartbeat only on success
    ```

    ```promql
    time() - backup_last_success_timestamp_seconds > 26*3600   # alert: no success in 26h
    ```

---
Experience Required: 3–6 Years
Interview Mode: Offline
Interview Date: 12 November 2026

🔹 1. Linux + Shell Scripting
• 1. Explain the Linux boot process and how you'd recover a server via GRUB.
• 2. Write a Bash script to monitor CPU, memory and disk and alert on breach.

🔹 2. Docker + Containers
• 3. How do you troubleshoot a container restart loop?
• 4. Explain volumes, networking and image layers.

🔹 3. Kubernetes
• 5. How do you debug CrashLoopBackOff and ImagePullBackOff?
• 6. Explain requests vs limits and what triggers an OOMKill.
• 7. How do you handle service discovery and DNS inside a cluster?

🔹 4. CI/CD
• 8. How do you design a reliable pipeline with rollback?
• 9. How do you troubleshoot a flaky build?

🔹 5. Cloud / On-Prem + Infrastructure
• 10. How do you design HA for a self-hosted application?
• 11. Explain load balancing and failover strategies.

🔹 6. Terraform + IaC
• 12. How do you manage state, modules and workspaces?
• 13. How do you handle infrastructure drift?

🔹 7. Monitoring + Observability
• 14. How do you design monitoring and alerting with Prometheus and Grafana?
• 15. How do you use traces to debug a slow service?

🔹 8. Security + DevSecOps
• 16. How do you implement secrets management and least privilege?
• 17. How do you harden SSH and integrate vulnerability scanning?

🔹 9. Scenario
• 18. A service degrades under load. Walk me through your investigation.
• 19. Write a Bash script to health-check a service and restart it on failure.
• 20. A critical job failed silently overnight. How do you detect and prevent it?


## QUALCOMM

### 🔹 1. Linux + Shell Scripting
1. 🟡🔥 How do you troubleshoot a build server with high load and slow I/O? → Builds are **disk-heavy**. Check `iostat`/`iotop` for I/O wait, then too many parallel jobs, a full or slow disk, and shared network storage.

    Ans: Builds read and write thousands of small files, so the disk is often the bottleneck before the CPU. I check `top` for high I/O wait, `iostat -xz` for a disk at 100% utilisation or long wait times, and `iotop` to see which build or process is doing the I/O. Common causes: too many parallel jobs for the disk, workspaces on slow or shared NFS storage, an EBS volume that ran out of burst credits, a nearly full disk, or antivirus scanning build folders. Fixes: move workspaces to local NVMe or faster gp3/io2 volumes, limit the number of executors, clean old workspaces, and put caches on a separate disk.

    ```bash
    iostat -xz 1 3
    iotop -oPa
    df -h /var/lib/jenkins; du -sh /var/lib/jenkins/workspace/* | sort -h | tail
    ```

2. 🟡 Write a Bash script to archive build artifacts and clean old ones. → Pack builds older than N days, upload them to **S3 (cheap storage class)**, delete them locally, keep the latest few.

    Ans: The script finds build folders older than 14 days, compresses each one, uploads it to S3 with a cheaper storage class, and removes the local copy only after the upload succeeds. An S3 lifecycle rule then deletes very old archives. That keeps the build server's disk free while the artifacts stay retrievable.

    ```bash
    #!/usr/bin/env bash
    set -euo pipefail
    SRC=/var/lib/builds; BUCKET=s3://build-archive; DAYS=14
    find "$SRC" -mindepth 1 -maxdepth 1 -type d -mtime +"$DAYS" | while read -r dir; do
      name=$(basename "$dir")
      tar -czf "/tmp/$name.tgz" -C "$SRC" "$name"
      aws s3 cp "/tmp/$name.tgz" "$BUCKET/$name.tgz" --storage-class GLACIER_IR \
        && rm -rf "$dir" "/tmp/$name.tgz" \
        && echo "archived $name"
    done
    ```

### 🔹 2. Docker + Containers
3. 🟡🔥 How do you troubleshoot a container restart loop? → Same as **DELL Q4**.

4. 🔴 Explain layers, caching and reproducible builds. → Layers are **cached per instruction**. Reproducible = **same inputs give the same image**: pin base image digests and dependency versions, and avoid build timestamps.

    Ans: Layers and caching are covered in **ZOHO Q4** and **COGNIZANT Q3**. A reproducible build means building the same commit twice gives the same result. That requires pinning everything that can change: the base image by digest instead of a moving tag like `latest`, dependency versions through lock files, and tool versions. It also means not downloading "latest" anything during the build, and setting `SOURCE_DATE_EPOCH` so timestamps don't differ between builds. This makes builds trustworthy and lets the cache work.

    ```dockerfile
    FROM python:3.12-slim@sha256:<digest>
    COPY requirements.lock .
    RUN pip install --no-cache-dir -r requirements.lock
    ```

### 🔹 3. Kubernetes
5. 🟡🔥 How do you debug Pending pods and failing probes? → Pending: **COGNIZANT Q5**. Failing probes: **VISA Q3**.

6. 🔴 How do you handle large parallel CI workloads on a cluster? → **Ephemeral build pods** per job, a **dedicated autoscaled node pool** (often Spot), resource requests, quotas and shared caches.

    Ans: Each CI job runs in its own short-lived pod (Jenkins Kubernetes plugin, GitHub Actions Runner Controller or GitLab runners) and is deleted when the job finishes, so jobs don't share leftover files. Build pods go to a separate node pool with a taint, so they can't disturb production workloads. Karpenter or Cluster Autoscaler adds nodes when the queue grows, and Spot instances keep it cheap because a failed build can simply retry. Every build pod has requests and limits, a namespace quota caps the total, and dependency and Docker layer caches sit on shared storage or in the registry so parallel jobs don't download everything again.

7. 🟡🔥 How do you do rolling updates and rollbacks? → Same as **COGNIZANT Q6** and **TECH MAHINDRA Q16**.

### 🔹 4. CI/CD
8. 🔴 How do you design pipelines for large, long-running builds? → **Split** the build, run parts **in parallel**, **cache** heavily, build **only what changed**, save checkpoints so a failure doesn't restart from zero.

    Ans: For builds that take an hour or more, I split the work into independent stages that run in parallel across several agents, for example compiling each component separately and sharding tests. Caches for dependencies, compiler output (ccache, Gradle or Bazel remote cache) and Docker layers mean unchanged parts aren't rebuilt. Change detection skips components that weren't touched. Intermediate results are saved as artifacts so a failure late in the pipeline can resume from the last good stage. Pull requests get a fast subset of checks, and the full build runs nightly or before release.

9. 🟡🔥 How do you troubleshoot a pipeline that suddenly fails? → Same as **ERICSSON Q9**.

### 🔹 5. Cloud / On-Prem + Infrastructure
10. 🔴 How do you design HA for self-hosted CI infrastructure? → Controller with **backed-up configuration** (as code), restorable fast, **disposable agents** that autoscale, artifacts stored outside the server.

    Ans: The CI controller (for example Jenkins) is the single point of failure, so its configuration lives in code (Configuration as Code plugin, Job DSL, Jenkinsfiles in Git), and its home directory is on a volume with regular snapshots. If it dies, a new one is up in minutes from the same image and config. On Kubernetes it runs as a StatefulSet with a persistent volume, so it is rescheduled automatically. Agents are disposable and autoscaled, so losing one only fails the jobs running on it. Artifacts and logs go to S3 or Artifactory, not the controller's disk.

11. 🔴 Explain capacity planning for heavy compute workloads. → Measure **jobs per hour × duration × resources per job**, plan for the peak (e.g. before release), use **autoscaling + Spot** for bursts.

    Ans: I look at history: how many jobs run per hour at peak, how long each takes, and how much CPU and memory each uses. From that I calculate how many build slots are needed to keep queue time under a target, for example under 5 minutes. Steady daytime load runs on reserved or Savings Plan capacity, and peaks such as before a release burst onto Spot instances through autoscaling. I track queue time and agent utilisation every week and adjust.

    Example: 300 builds per hour at peak × 20 minutes each = 100 builds running at once. At 4 vCPU per build, that's about 400 vCPU at peak.

### 🔹 6. Terraform + IaC
12. 🟡🔥 How do you manage state, modules and workspaces? → See **TECH MAHINDRA Q12** and **WALMART Q11**.

13. 🟡🔥 How do you handle infrastructure drift? → Same as **HCL TECH Q13**.

### 🔹 7. Monitoring + Observability
14. 🟡 How do you monitor build infrastructure and queue times? → Track **queue time, build duration, success rate, agent utilisation**, and alert when the **queue grows**.

    Ans: The key metrics are how long jobs wait for an agent, how long builds take (and whether that is trending up), the failure rate per pipeline, and how busy agents are. For Jenkins, the Prometheus plugin exposes these; for GitHub Actions, webhooks or the API do. I alert when queue time stays above the target, when agents can't start, or when the controller's disk or memory is high. Grafana dashboards show trends so we can add capacity before developers complain.

15. 🟡 How do you use metrics and logs to debug a slowdown? → Metrics show **when and which part** got slower. Logs show **which step** and **why**.

    Ans: First I use metrics to find when builds started getting slower and whether it's all pipelines or one, all agents or one. Then I compare the stage timings and logs of a fast run and a slow run to find the step that grew, for example dependency downloads, tests or image push. I then check what changed at that time: a new dependency, a slow external repository, a full cache, or agents with slower disks. See also **QUALCOMM Q1**.

### 🔹 8. Security + DevSecOps
16. 🔴 How do you manage secrets and least privilege for build agents? → **No long-lived keys on agents**. Use **OIDC / IAM roles per pipeline**, ephemeral agents, scoped credentials, no prod access from PR builds.

    Ans: Build agents run untrusted code from every branch, so they should hold as little as possible. Agents are ephemeral, so nothing persists between jobs. Cloud access uses OIDC or IAM roles with separate roles for each pipeline and environment: PR builds can read caches, but only the protected main-branch pipeline can push images or deploy to prod. Secrets come from the CI credential store or Vault with the narrowest scope, are masked in logs, and are never available to builds from forks.

17. 🟡 How do you integrate artifact and dependency scanning? → Scan **dependencies** on every PR (SCA), scan **built artifacts and images** before publishing, block on critical issues, produce an **SBOM**.

    Ans: Software composition analysis (Snyk, Dependabot, OWASP Dependency-Check) runs on each pull request and flags vulnerable or badly licensed libraries. After the build, Trivy or Xray scans the image or artifact, and critical findings block publishing. An SBOM (Syft) is generated and stored with each artifact, so when a new CVE is announced we can find every affected build quickly. Builds only pull dependencies through a proxy repository (Artifactory or Nexus), which blocks known-bad packages.

### 🔹 9. Scenario
18. 🔴 Builds are queuing and failing intermittently. How do you investigate? → **Queuing** = not enough agents or agents that can't start. **Intermittent failures** = resource exhaustion or flaky dependencies. Often the **same cause**.

    Ans: I check whether agents are coming up: autoscaling limits, cloud quotas, Spot capacity, or a broken agent image. Then I check whether the failures cluster on particular agents (full disk, out of memory, leftover files) or at peak times (resources exhausted, external repositories rate-limiting). Often both symptoms have one cause, for example agents running out of disk, failing jobs and then being marked offline, which shrinks capacity and grows the queue. Fixes: clean or replace bad agents, raise limits, add caching or mirrors, and alert on queue time and agent health.

19. 🟡🔥 Write a script to monitor a service and restart it on failure. → Same as **WALMART Q17**.

20. 🔴🔥 A Terraform change altered critical infra. How do you recover? → Same as **VISA Q18**.

---

## EPAM SYSTEMS
*Role: DevOps Engineer · Experience: 5–9 Years · Virtual · 14 November 2026*

### 🔹 1. Linux + Shell Scripting
1. 🟡🔥 How do you trace a sudden spike in load average to its root cause? → Same as **WALMART Q1**. "Sudden" → check **what started at that moment** (deploy, cron, backup, traffic).

2. 🟡 Write a Bash script that parses a log and reports the top 10 errors. → `grep` ERROR, strip the timestamp, `sort | uniq -c | sort -rn | head`.

    Ans: The script keeps only ERROR lines, removes the timestamp and other parts that differ on every line, so identical errors group together, counts them and shows the 10 most frequent. Replacing numbers and IDs with a placeholder makes the grouping work even better.

    ```bash
    #!/usr/bin/env bash
    LOG=${1:-/var/log/app/app.log}
    grep " ERROR " "$LOG" \
      | cut -d' ' -f4- \
      | sed -E 's/[0-9a-f-]{8,}/<id>/g; s/[0-9]+/<n>/g' \
      | sort | uniq -c | sort -rn | head -10
    ```

### 🔹 2. Docker + Containers
3. 🟡🔥 How do you debug a container that exits immediately on start? → Same as **COGNIZANT Q4**.

4. 🟡🔥 Explain multi-stage builds and image optimization. → See **TECH MAHINDRA Q3** and **COGNIZANT Q3**.

### 🔹 3. Kubernetes
5. 🟡🔥 How do you troubleshoot CrashLoopBackOff, ImagePullBackOff and Pending pods? → See **WALMART Q3** and **COGNIZANT Q5**.

6. 🟡🔥 Explain requests vs limits and what triggers an OOMKill. → Same as **PAYPAL Q4**.

7. 🔴🔥 How do you debug pod-to-pod connectivity and DNS? → See **JUNIPER Q3** (connectivity) and **ZOHO Q7** (DNS).

### 🔹 4. CI/CD
8. 🟡🔥 How do you design a reliable pipeline with rollback strategy? → Same as **ZOHO Q8**.

9. 🔴🔥 How do you push to a cloud from CI without long-lived keys? (OIDC) → CI gets a **signed identity token**, AWS **trusts that token** and returns **temporary credentials** for a role.

    Ans: The CI platform (GitHub Actions, GitLab, Jenkins with a plugin) issues a signed OIDC token for each job, which says which repo, branch and environment the job is running for. In AWS I create an OIDC identity provider for that platform and an IAM role whose trust policy only accepts tokens from a specific repo and branch. The job exchanges the token for temporary credentials that last about an hour. No access keys are stored anywhere, so there is nothing to leak or rotate.

    ```yaml
    # GitHub Actions
    permissions: { id-token: write, contents: read }
    steps:
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::123456789012:role/gha-deploy-prod
          aws-region: us-east-1
    ```
    ```json
    "Condition": {
      "StringEquals": { "token.actions.githubusercontent.com:aud": "sts.amazonaws.com" },
      "StringLike":   { "token.actions.githubusercontent.com:sub": "repo:org/orders:ref:refs/heads/main" }
    }
    ```

### 🔹 5. Cloud + Infrastructure
10. 🔴🔥 How do you design HA and failover across regions? → See **WALMART Q9** (design) and **WALMART Q16** (failover).

11. 🟡🔥 Explain least-privilege IAM with a real example. → Same as **COGNIZANT Q11**.

### 🔹 6. Terraform + IaC
12. 🟡🔥 How do you manage state, modules and workspaces? → See **TECH MAHINDRA Q12** and **WALMART Q11**.

13. 🔴🔥 How do you enforce guardrails with policy as code? → Same as **VISA Q11**.

### 🔹 7. Monitoring + Observability
14. 🟡🔥 How do you design monitoring and alerting with Prometheus and Grafana? → Same as **ERICSSON Q14**.

15. 🟡🔥 How do you use traces to debug a slow request path? → Same as **WALMART Q14**.

### 🔹 8. Security + DevSecOps
16. 🔴🔥 How do you implement secrets management and rotation? → Same as **PAYPAL Q12**.

17. 🔴🔥 How do you integrate SAST, DAST and container scanning? → Same as **VISA Q12**.

### 🔹 9. Scenario
18. 🟡🔥 A service becomes unavailable after a deploy. How do you investigate and restore it? → See **VIRTUSA Q18** and **COGNIZANT Q16**.

19. 🟡🔥 Write a script to health-check a service and restart on failure. → Same as **WALMART Q17**.

20. 🔴🔥 A Terraform run altered a critical resource. How do you recover safely? → Same as **VISA Q18**.

---

## NETFLIX

### 🔹 1. Linux + Shell Scripting
1. 🔴🔥 How do you investigate a latency spike that only shows up at p99? → Same as **PAYPAL Q1**.

2. 🟡 Write a Bash script to tail logs and alert when an error pattern repeats. → Same as **PAYPAL Q2**.

### 🔹 2. Containers + Kubernetes
3. 🔴 How do you debug a pod that passes readiness but drops requests? → Same as **PAYPAL Q3**.

4. 🟡🔥 Explain requests, limits and what triggers an OOMKill. → Same as **PAYPAL Q4**.

### 🔹 3. Reliability + SRE
5. 🟡🔥 Define SLI, SLO and error budget with a streaming example. → SLI = **% of playback starts that succeed quickly**, or **rebuffering ratio**. SLO = target over 30 days. Budget = allowed failures.

    Ans: For streaming, users care about two things: does the video start, and does it keep playing smoothly. So one SLI is the percentage of play attempts that start within 2 seconds, and another is the rebuffering ratio, the share of watch time spent buffering. The SLO could be 99.9% of play starts succeed within 2 seconds over 30 days. The error budget is the remaining 0.1%. If a bad release uses most of it, we slow down releases and fix reliability first.

6. 🔴 How do you run chaos experiments safely in production? → Start with a **hypothesis**, **small blast radius**, **abort conditions**, during working hours, then **expand gradually**.

    Ans: A chaos experiment tests whether the system really survives a failure we expect it to handle. I write a hypothesis, for example "if one AZ's instances of the recommendation service die, playback is unaffected". I start in staging, then in production on a small slice of traffic or one instance, during working hours with the team watching. Stop conditions are defined in advance: if the SLO metric drops past a threshold, the experiment aborts automatically. Tools: AWS Fault Injection Service, Chaos Mesh, Litmus, or Netflix's Chaos Monkey. Every finding becomes a fix, and the experiment is re-run to confirm it.

7. 🔴🔥 Explain a cascading failure and how you'd prevent one. → Same as **PAYPAL Q7**.

### 🔹 4. CI/CD
8. 🔴🔥 How do you design a safe canary and automated rollback? → Same as **PAYPAL Q8**. Netflix's own tool for canary analysis is **Kayenta** in **Spinnaker**.

9. 🔴 How do you roll back a deploy already serving traffic? → **Shift traffic back** to the old version (keep it running during rollout), rather than redeploying. Mind DB compatibility.

    Ans: The safest setup keeps the previous version running while the new one takes traffic, as in blue-green or canary, so rollback is a traffic switch that takes seconds: flip the load balancer or Argo Rollouts weight back to stable. With a plain rolling update, `kubectl rollout undo` brings the old ReplicaSet back. Either way, in-flight requests drain gracefully thanks to `preStop` hooks. The catch is data: if the new version already wrote data in a new format or ran a destructive migration, the old version must still be able to read it. That's why migrations are expand-then-contract.

### 🔹 5. Cloud + Infrastructure
10. 🔴 How do you design multi-region active-active for a stateful service? → Same as **PAYPAL Q10**.

11. 🔴 How do you do capacity planning for peak streaming hours? → Use the **daily evening peak** + growth + launches, **pre-scale before the peak** (predictive scaling), keep enough headroom to **absorb a full region failover**.

    Ans: Streaming traffic follows a predictable daily curve that peaks in the evening, plus spikes for big releases. I size for the peak plus growth, and use predictive scaling so instances are ready before the evening ramp rather than reacting late. Because we must survive losing a region, each remaining region needs spare capacity to absorb its share of the failed region's traffic. Video itself is served from CDN caches close to users, so the origin only needs capacity for cache misses.

### 🔹 6. Terraform + IaC
12. 🟡🔥 How do you manage state and prevent concurrent apply conflicts? → Same as **VISA Q10**.

13. 🟡🔥 How do you handle drift in production infra? → Same as **HCL TECH Q13**.

### 🔹 7. Monitoring + Observability
14. 🔴🔥 How do you design alerting that pages only on real user impact? → Same as **PAYPAL Q14**.

15. 🟡🔥 How do you use metrics, logs and traces during an incident? → Same as **PAYPAL Q15**.

### 🔹 8. Security + DevSecOps
16. 🔴 How do you manage secrets rotation and least privilege at scale? → Same as **PAYPAL Q12** and **COGNIZANT Q11**, plus **automation**: rotation on a schedule, IAM Access Analyzer to remove unused permissions, policies applied by default.

17. 🔴🔥 How do you enforce guardrails with policy as code? → Same as **VISA Q11**.

### 🔹 9. Scenario
18. 🟡🔥 Walk me through a postmortem you wrote: root cause and action items. → Same as **PAYPAL Q17**. Use **your own real incident** if you have one.

19. 🟡🔥 Write a script that checks a service health endpoint and restarts on failure. → Same as **WALMART Q17**.

20. 🔴🔥 A region fails during peak. How do you shed load and recover? → **Fail over** traffic, **shed non-critical load** so the surviving regions don't collapse, **scale up**, then **fail back carefully**.

    Ans: Traffic moves to the healthy regions through DNS or Global Accelerator (see **WALMART Q16**). The danger is that the surviving regions suddenly get much more traffic than planned. So we shed load: turn off non-essential features (recommendations, previews, analytics), serve cached or degraded responses, rate-limit or queue lower-priority requests, and protect the core path, which is playback. At the same time, autoscaling adds capacity. When the failed region is healthy again, I move traffic back gradually, so its cold caches don't cause a second spike.

---

## HASHICORP

### 🔹 1. Linux + Shell Scripting
1. 🟡🔥 How do you debug a service that fails to start under systemd? → Same as **TECH MAHINDRA Q1**.

2. 🟡 Write a Bash script to check service status across a list of hosts. → Same as **ERICSSON Q2**.

### 🔹 2. Containers + Kubernetes
3. 🟡🔥 How do you troubleshoot Pending pods and failing probes? → Pending: **COGNIZANT Q5**. Probes: **VISA Q3**.

4. 🟡🔥 How do you do zero-downtime deployments and rollbacks? → Same as **WALMART Q6** and **TECH MAHINDRA Q16**.

### 🔹 3. Terraform (deep)
5. 🔴🔥 How do you handle state locking, corruption and concurrent applies? → **Locking** stops two writers. **Versioned S3** lets you restore an old state. **CI concurrency** queues applies. Never edit state by hand; use `terraform state` commands.

    Ans: Locking (covered in **TECH MAHINDRA Q12**) stops two applies from writing state at the same time. For corruption, the S3 bucket has versioning enabled, so I can download the previous good version of the state file and push it back with `terraform state push`, after checking that it matches what really exists. Before any risky state operation I take a backup with `terraform state pull`. Small mismatches are fixed with `terraform state rm`, `terraform import` or `moved` blocks, never by editing the JSON. Concurrent applies are prevented by having only CI apply, with one concurrency group per state (see **VISA Q10**).

    ```bash
    terraform state pull > backup-$(date +%F-%H%M).tfstate
    aws s3api list-object-versions --bucket org-tf-state --prefix prod/app.tfstate
    aws s3api get-object --bucket org-tf-state --key prod/app.tfstate --version-id <id> good.tfstate
    terraform state push good.tfstate
    terraform plan     # confirm it matches reality
    ```

6. 🔴 How do you structure modules and manage drift at scale? → Modules: **WALMART Q11**. Drift: **HCL TECH Q13**. At scale: **many small states**, a **drift-detection job for each**, and a dashboard showing which ones drifted.

    Ans: The module approach is in Walmart Q11 and the drift process in HCL Tech Q13. At scale, the difference is volume: hundreds of state files across accounts. I keep states small (one per component and environment) and run drift detection on all of them nightly in parallel, using Terraform Cloud/HCP drift detection or a CI matrix job. Results go to one dashboard or Slack channel, and each drifted workspace opens a ticket for the owning team.

7. 🔴🔥 How do you import existing infrastructure and refactor safely? → **`import` blocks** to bring resources in, **`moved` blocks** to rename or move them without recreating, and always check the **plan shows no destroy**.

    Ans: To adopt resources created by hand, I write the resource code and an `import` block (Terraform 1.5+), or let Terraform generate the code with `-generate-config-out`. I then adjust the code until `plan` shows no changes. For refactoring, such as renaming a resource or moving it into a module, a `moved` block tells Terraform the object just has a new address, so it isn't destroyed and recreated. The golden rule: a refactor plan must show zero destroys. I also take a state backup first and do it in a low-risk environment before prod.

    ```hcl
    import {
      to = aws_s3_bucket.logs
      id = "company-prod-logs"
    }

    moved {
      from = aws_instance.web
      to   = module.web.aws_instance.this
    }
    ```
    ```bash
    terraform plan -generate-config-out=generated.tf
    ```

### 🔹 4. Secrets + Identity
8. 🔴🔥 How does a secrets manager like Vault handle dynamic secrets? → Vault **creates credentials on request**, with a **TTL (lease)**, and **deletes them when they expire**. Every app or instance gets its own.

    Ans: With static secrets, one database password is shared and lives forever. With dynamic secrets, Vault holds an admin connection to the database. When an app asks, Vault creates a brand-new DB user with only the permissions for that app's role, and returns it with a lease, for example 1 hour. The app renews the lease while it runs. When the lease expires or is revoked, Vault deletes the user. If a credential leaks, it's short-lived and traceable to one app, and revoking all leases for a role cuts off access instantly. The same works for AWS IAM credentials, PKI certificates and more. Apps authenticate to Vault with their platform identity, such as a Kubernetes service account or an AWS IAM role, so there's no secret needed to get the secret.

    ```bash
    vault secrets enable database
    vault write database/roles/orders-ro db_name=pg \
      creation_statements="CREATE ROLE \"{{name}}\" LOGIN PASSWORD '{{password}}' VALID UNTIL '{{expiration}}'; GRANT SELECT ON ALL TABLES IN SCHEMA public TO \"{{name}}\";" \
      default_ttl=1h max_ttl=24h
    vault read database/creds/orders-ro      # returns a new username/password + lease_id
    ```

9. 🔴 How do you implement least privilege and short-lived credentials? → **Identity-based access** (SSO, IRSA, OIDC, Vault) issues **temporary credentials**. No static keys. Permissions scoped to the task.

    Ans: People log in through SSO and assume roles that expire after a few hours. Production access is just-in-time: requested, approved and time-limited. Workloads use their platform identity (IAM roles for EC2 and Lambda, IRSA for pods, OIDC for CI), so they get temporary AWS credentials automatically. Database and other credentials come from Vault as dynamic secrets (see Q8). Each role allows only what the task needs (see **COGNIZANT Q11**), and unused permissions are found with IAM Access Analyzer and removed. A scheduled check alerts on any IAM user with access keys.

### 🔹 5. CI/CD
10. 🔴🔥 How do you run IaC safely in CI with plan/apply approvals? → PR runs **plan** and posts it, a reviewer **approves**, merge **applies that exact saved plan**, with policy checks and locked concurrency.

    Ans: On every pull request, CI runs `fmt`, `validate`, security scans (Checkov), `plan`, and the policy checks, and posts the plan as a comment so reviewers see exactly what will change. A reviewer approves, especially if the plan destroys or replaces anything. On merge, CI applies the saved plan file from that review, so nothing different can sneak in. Prod applies need a second approval through a protected environment. The CI role is the only identity allowed to change infrastructure, using OIDC. Tools like Atlantis or Terraform Cloud provide this workflow out of the box.

    ```yaml
    - run: terraform plan -out=tfplan -input=false
    - run: terraform show -no-color tfplan > plan.txt   # posted to the PR
    # after approval, on main:
    - run: terraform apply -input=false tfplan
    ```

11. 🔴🔥 How do you push to a cloud from CI without long-lived keys? (OIDC) → Same as **EPAM Q9**.

### 🔹 6. Cloud + Infrastructure
12. 🔴🔥 How do you design HA and failover across regions? → See **WALMART Q9** and **WALMART Q16**.

13. 🔴🔥 How do you enforce guardrails with policy as code? → Same as **VISA Q11**. At HashiCorp, mention **Sentinel** (policy checks built into Terraform Cloud/Enterprise).

### 🔹 7. Monitoring + Observability
14. 🔴🔥 How do you design alerting that pages only on real impact? → Same as **PAYPAL Q14**.

15. 🟡🔥 How do you use metrics and traces during an incident? → Same as **PAYPAL Q15**.

### 🔹 8. Service Networking
16. 🔴 What does a service mesh add, and how do you secure east-west traffic? → See **JUNIPER Q7** (mesh) and **DELL Q17** (east-west). HashiCorp's mesh is **Consul**, with "intentions" that allow or deny service-to-service traffic.

17. 🔴🔥 How do you debug service-to-service connectivity failures? → See **JUNIPER Q1** and **JUNIPER Q3**. With a mesh, also check the **sidecar proxy logs and mTLS/authorization policies**.

### 🔹 9. Scenario
18. 🔴🔥 A Terraform apply altered a critical resource. How do you recover safely? → Same as **VISA Q18**.

19. 🟡🔥 Write a script to monitor a service and restart it on failure. → Same as **WALMART Q17**.

20. 🔴 A rollout is stuck halfway. How do you diagnose and recover? → Same as **DELL Q20**.

---

## WELLS FARGO

### 🔹 1. Linux + Shell Scripting
1. 🔴🔥 How do you harden SSH and audit a production server? → Same as **VISA Q1**.

2. 🟡🔥 Write a Bash script to check certificate expiry across servers. → Connect with `openssl s_client`, read the **end date**, calculate **days left**, warn below 30.

    Ans: For each host in the list, the script opens a TLS connection with `openssl s_client`, extracts the certificate's expiry date, converts it to days remaining and warns if it's under 30 days. It prints one line per host, so the output is easy to read or to feed into an alert.

    ```bash
    #!/usr/bin/env bash
    DAYS=30
    while read -r host; do
      end=$(echo | openssl s_client -servername "$host" -connect "$host:443" 2>/dev/null \
            | openssl x509 -noout -enddate | cut -d= -f2)
      [[ -z "$end" ]] && { echo "ERROR  $host: could not read certificate"; continue; }
      left=$(( ( $(date -d "$end" +%s) - $(date +%s) ) / 86400 ))
      if (( left < DAYS )); then echo "WARN   $host expires in $left days ($end)"
      else                       echo "OK     $host ($left days left)"; fi
    done < hosts.txt
    ```

### 🔹 2. Containers + Kubernetes
3. 🟡🔥 How do you debug CrashLoopBackOff and a failing probe? → Same as **VISA Q3**.

4. 🔴🔥 How do you enforce pod security and resource limits? → Same as **VISA Q4**.

### 🔹 3. CI/CD + Governance
5. 🔴🔥 How do you add approvals, audit trails and segregation of duties? → Same as **VISA Q5**.

6. 🔴🔥 How do you ensure only signed, scanned artifacts reach production? → Same as **PAYPAL Q9**.

7. 🔴 How do you roll back safely in a regulated environment? → Same as **VISA Q7**.

### 🔹 4. Cloud + Infrastructure
8. 🟡🔥 How do you design HA across availability zones? → Same as **COGNIZANT Q10**.

9. 🟡🔥 Explain IAM least privilege with a real example. → Same as **COGNIZANT Q11**.

### 🔹 5. Terraform + IaC
10. 🟡🔥 How do you handle state locking and concurrent deployments? → Same as **VISA Q10**.

11. 🔴🔥 How do you enforce guardrails with policy as code? → Same as **VISA Q11**.

### 🔹 6. Security + DevSecOps
12. 🔴🔥 Where do you place SAST, DAST and container scanning? → Same as **VISA Q12**.

13. 🔴🔥 How do you manage secrets and rotation across services? → Same as **PAYPAL Q12** and **HASHICORP Q8**.

14. 🔴 How do you meet audit and compliance requirements in a bank? → Same as **VISA Q14**. For banks, mention **SOX** (change control and segregation of duties) and **long log retention**.

### 🔹 7. Monitoring + Observability
15. 🔴 How do you design alerting and on-call for critical banking services? → Same as **VISA Q15**.

16. 🟡🔥 How do you investigate an incident using logs, metrics and traces? → Same as **PAYPAL Q15**.

### 🔹 8. Scenario
17. 🟡🔥 A core service is down after a deploy. How do you investigate and restore it? → Same as **COGNIZANT Q16**. In a bank, also **open a formal incident and record each step** for the audit trail.

18. 🔴🔥 A Terraform change altered a critical resource. How do you recover safely? → Same as **VISA Q18**.

19. 🟡🔥 Write a script to check service health and alert the on-call engineer. → Same as **WALMART Q17**.

---

## MORGAN STANLEY

### 🔹 1. Linux + Shell Scripting
1. 🟡🔥 How do you troubleshoot high CPU and disk I/O on a production host? → `top` → split **user CPU vs I/O wait**, `pidstat`/`iotop` for the **process**, then a thread dump or the query that causes it.

    Ans: I first see whether the problem is CPU work (high `us`/`sy` in `top`) or waiting for disk (high `wa`). `pidstat -u -d 1` shows CPU and disk usage per process, so one tool reveals the culprit for both. For CPU, I look at the busiest threads (`top -H -p <pid>`) and take a thread dump to see the code running. For disk, `iotop` and `iostat -xz` show which process is reading or writing and whether the disk is saturated. Typical causes: a heavy batch or report job, log files growing too fast, a DB query doing a full table scan, or swapping because memory is low.

    ```bash
    top; pidstat -u -d 1 5
    top -H -p <PID>                       # busiest threads
    iostat -xz 1 3; iotop -oP
    ```

2. 🟡 Write a Bash script to flag world-writable files and expiring certs. → Same as **VISA Q2**.

### 🔹 2. Containers + Kubernetes
3. 🟡🔥 How do you debug a Pending pod and an ImagePullBackOff? → Pending: **COGNIZANT Q5**. ImagePullBackOff: **TECH MAHINDRA Q4**.

4. 🔴🔥 How do you enforce pod security and resource limits? → Same as **VISA Q4**.

### 🔹 3. CI/CD + Governance
5. 🔴🔥 How do you add approvals, audit trails and segregation of duties? → Same as **VISA Q5**.

6. 🟡 How do you manage artifacts and enforce rollback? → Same as **COGNIZANT Q9**.

7. 🔴 How do you roll back safely in a regulated environment? → Same as **VISA Q7**.

### 🔹 4. Cloud + Infrastructure
8. 🟡🔥 How do you design HA across availability zones? → Same as **COGNIZANT Q10**.

9. 🟡🔥 Explain disaster recovery with RTO and RPO. → Same as **ERICSSON Q11**.

### 🔹 5. Terraform + IaC
10. 🟡🔥 How do you handle state locking and drift securely? → Locking: **TECH MAHINDRA Q12**. Drift: **HCL TECH Q13**. "Securely" = **encrypted state with KMS, restricted access to the bucket, access logging**, because state can contain secrets.

11. 🔴🔥 How do you enforce guardrails with policy as code? → Same as **VISA Q11**.

### 🔹 6. Security + DevSecOps
12. 🟡🔥 How do you implement secrets management and least privilege? → Same as **DELL Q16**.

13. 🔴🔥 How do you integrate SAST, DAST and container scanning? → Same as **VISA Q12**.

14. 🔴 How do you prove compliance to an auditor? → Same as **VISA Q14**: show **automated, timestamped evidence**, not screenshots.

### 🔹 7. Monitoring + Observability
15. 🔴 How do you design alerting and on-call for critical trading systems? → Same as **VISA Q15**, but trading needs **very fast detection**: latency in milliseconds, order-flow health, market-hours priority.

    Ans: The on-call model is as in VISA Q15. Trading adds a few things. Latency is measured in milliseconds or microseconds, so I alert on small increases in order latency, not only on errors. I also watch business signals: the rate of orders flowing, rejected orders, and connectivity to exchanges and market-data feeds. Alerts during market hours are top priority with very short escalation times, and risky changes are only allowed outside market hours.

16. 🟡🔥 How do you investigate an incident using logs, metrics and traces? → Same as **PAYPAL Q15**.

### 🔹 8. Scenario
17. 🟡🔥 A trading service is down after a deploy. How do you investigate and restore it? → Same as **COGNIZANT Q16**. During market hours, **restore first** (rollback or failover), investigate after the close.

18. 🔴🔥 A Terraform change altered a critical resource. How do you recover safely? → Same as **VISA Q18**.

19. 🟡🔥 Write a script to monitor a service and restart it on failure. → Same as **WALMART Q17**.

---

## PAYTM

### 🔹 1. Linux + Shell Scripting
1. 🔴🔥 How do you investigate a p99 latency spike on a payment API? → Same as **PAYPAL Q1**.

2. 🟡 Write a Bash script to tail logs and alert when an error pattern repeats. → Same as **PAYPAL Q2**.

### 🔹 2. Containers + Kubernetes
3. 🔴 How do you debug a pod that passes readiness but drops requests? → Same as **PAYPAL Q3**.

4. 🟡🔥 Explain requests, limits and what triggers an OOMKill. → Same as **PAYPAL Q4**.

### 🔹 3. Kubernetes + Scale
5. 🟡🔥 How do you troubleshoot CrashLoopBackOff and Pending pods at scale? → See **WALMART Q3** and **COGNIZANT Q5**. At scale, **group failures by reason** to find the shared cause.

6. 🔴 How do you handle a massive transaction surge safely? → **Pre-scale**, **queue non-urgent work**, **rate-limit** at the edge, protect the DB, use **idempotency** so retries don't double-charge.

    Ans: For a known surge (a sale, a festival, salary day), I pre-scale pods, nodes and DB capacity as in **WALMART Q10**. During the surge, the API gateway rate-limits per user and per merchant so no single caller can overload us. Work that doesn't have to be instant, such as notifications, cashback and reports, goes onto queues. The database is protected by connection pooling, read replicas and caching. Every payment request carries an idempotency key, so when clients retry under load the same payment is never processed twice. If it's still too much, we shed non-critical features first (see **PAYPAL Q6**).

7. 🟡🔥 How do you do zero-downtime deployments and rollbacks? → Same as **WALMART Q6** and **TECH MAHINDRA Q16**.

### 🔹 4. Reliability + SRE
8. 🟡🔥 Define SLI, SLO and error budget with a payments example. → Same as **PAYPAL Q5**.

9. 🔴🔥 How do you prevent and recover from a cascading failure? → Prevention: **PAYPAL Q7**. Recovery: **shed load**, open circuit breakers, **scale the failing tier**, bring traffic back gradually.

    Ans: Prevention is covered in PAYPAL Q7. To recover once a cascade has started, the key is to take pressure off. Shed or rate-limit incoming traffic, stop retries (open circuit breakers, or temporarily disable client retries), and restart or scale the tier that failed first. Then let traffic back in gradually, because a sudden flood of queued requests and retries can knock everything over again.

### 🔹 5. Cloud + Infrastructure
10. 🔴 How do you design multi-region failover for a stateful service? → See **PAYPAL Q10** (data choices) and **WALMART Q16** (failover steps).

11. 🟡 How do you do capacity planning for peak events? → Same as **WALMART Q10**.

### 🔹 6. Terraform + IaC
12. 🟡🔥 How do you prevent concurrent apply conflicts on shared state? → Same as **VISA Q10**.

13. 🟡🔥 How do you handle drift in production infra? → Same as **HCL TECH Q13**.

### 🔹 7. Monitoring + Observability
14. 🔴🔥 How do you design alerting that pages only on real user impact? → Same as **PAYPAL Q14**.

15. 🟡🔥 How do you combine metrics, logs and traces during an incident? → Same as **PAYPAL Q15**.

### 🔹 8. Security + DevSecOps
16. 🔴🔥 How do you handle secrets rotation for payment services? → Same as **PAYPAL Q12**.

17. 🔴 How do you enforce least privilege and PCI-aligned controls? → Same as **PAYPAL Q13**.

### 🔹 9. Scenario
18. 🔴🔥 Transactions fail intermittently after a deploy. How do you investigate? → Same as **PAYPAL Q16**.

19. 🟡🔥 Write a script that checks a service health endpoint and restarts on failure. → Same as **WALMART Q17**.

20. 🟡🔥 Walk me through a postmortem: root cause and action items. → Same as **PAYPAL Q17**.

---

## ZOMATO

### 🔹 1. Linux + Shell Scripting
1. 🟡🔥 How do you troubleshoot a node under heavy load during peak hours? → Same as **WALMART Q1**.

2. 🟡🔥 Write a Bash script to clean temp files and alert when disk crosses 80%. → Same as **WALMART Q2**.

### 🔹 2. Docker + Containers
3. 🟡🔥 How do you debug ImagePullBackOff and CrashLoopBackOff at scale? → Same as **WALMART Q3**.

4. 🟡 How do you handle a traffic spike during a dinner rush? → Same as **WALMART Q4**. The dinner rush happens **every day at the same time**, so use **scheduled or predictive scaling** before it starts.

    Ans: The approach is the same as for a sale event, but the dinner rush is a daily, predictable peak. So instead of reacting, I scale ahead of it: scheduled scaling (raise HPA minimums and node counts around 7 PM, for example with KEDA's cron scaler), or AWS predictive scaling, which learns the daily pattern. Autoscaling still handles anything above the forecast, and non-critical work is queued during the peak.

    ```yaml
    triggers:
    - type: cron
      metadata: { timezone: Asia/Kolkata, start: "0 19 * * *", end: "0 23 * * *", desiredReplicas: "40" }
    ```

### 🔹 3. Kubernetes
5. 🔴🔥 How does the scheduler place pods and how do you influence it? → Placement: **DELL Q5**. Influence it with **nodeSelector, affinity/anti-affinity, taints/tolerations, topology spread, priority**.

    Ans: How the scheduler filters and scores nodes is in DELL Q5. To influence it: `nodeSelector` or node affinity puts pods on certain nodes, such as GPU or Spot nodes. Pod anti-affinity keeps replicas of the same app on different nodes or zones. Taints on nodes keep other pods off, and only pods with a matching toleration can land there, which is useful for dedicated nodes. Topology spread constraints balance pods across zones. PriorityClass decides which pods get evicted first when resources run short.

    ```yaml
    affinity:
      podAntiAffinity:
        preferredDuringSchedulingIgnoredDuringExecution:
        - weight: 100
          podAffinityTerm: { topologyKey: kubernetes.io/hostname, labelSelector: { matchLabels: { app: orders } } }
    tolerations:
    - { key: dedicated, operator: Equal, value: orders, effect: NoSchedule }
    ```

6. 🟡🔥 Explain HPA and scaling on queue depth vs CPU. → Same as **WALMART Q5**.

7. 🔴 How do you run zero-downtime deployments for 100+ services? → Same as **WALMART Q6**.

### 🔹 4. GitOps + Delivery
8. 🟡🔥 How does ArgoCD or Flux keep clusters in sync with Git? → Same as **WALMART Q7**.

9. 🟡 How do you roll back when live state drifts from Git? → Same as **WALMART Q8**.

### 🔹 5. Cloud + Infrastructure
10. 🔴 How do you design multi-region HA for a consumer app? → Same as **WALMART Q9**.

11. 🟡 How do you plan capacity for predictable peak events? → Same as **WALMART Q10**.

### 🔹 6. Terraform + IaC
12. 🟡 How do you structure modules for many teams? → Same as **WALMART Q11**.

13. 🟡🔥 How do you manage state and drift across environments? → Same as **WALMART Q12**.

### 🔹 7. Monitoring + Observability
14. 🔴 How do you design alerting for a large microservice fleet? → Same as **WALMART Q13**.

15. 🟡 How do you use traces to find a bottleneck across services? → Same as **WALMART Q14**.

### 🔹 8. Security + DevSecOps
16. 🔴 How do you manage secrets at scale across teams? → Central store (Secrets Manager or Vault), **one path per team and service**, access through **IRSA/Vault policies**, synced by **External Secrets Operator**.

    Ans: All secrets live in one central store, organised by team, service and environment, for example `prod/orders/db-password`. Each service can only read its own path, enforced by IAM policies (through IRSA) or Vault policies. Teams manage their own secrets themselves, without tickets, within those limits. In Kubernetes, External Secrets Operator syncs them into the namespace, so apps just read a normal Secret. Rotation is automated (see **PAYPAL Q12**), access is logged, and a scanner on every PR catches secrets committed to Git.

    ```yaml
    apiVersion: external-secrets.io/v1beta1
    kind: ExternalSecret
    metadata: { name: orders-db, namespace: orders }
    spec:
      refreshInterval: 1h
      secretStoreRef: { name: aws-secrets, kind: ClusterSecretStore }
      target: { name: orders-db }
      data:
      - { secretKey: password, remoteRef: { key: prod/orders/db, property: password } }
    ```

17. 🔴🔥 How do you enforce policy and compliance as code? → Kubernetes: **Kyverno/Gatekeeper**. Terraform: **OPA/Checkov** (**VISA Q11**). AWS: **SCPs + Config rules**. All stored in Git and tested.

    Ans: Policies are written as code and checked automatically at every layer. In CI, Checkov and OPA check Terraform plans (see VISA Q11). In the cluster, Kyverno or Gatekeeper reject manifests that break the rules: no privileged pods, images only from our registry, limits and team labels required. In AWS, Service Control Policies block forbidden actions across accounts, and AWS Config rules continuously report non-compliant resources. The policies live in Git, are reviewed like code, and are rolled out in audit mode first before blocking.

    ```yaml
    apiVersion: kyverno.io/v1
    kind: ClusterPolicy
    metadata: { name: require-team-label }
    spec:
      validationFailureAction: Enforce
      rules:
      - name: check-team
        match: { any: [ { resources: { kinds: [Deployment] } } ] }
        validate:
          message: "label 'team' is required"
          pattern: { metadata: { labels: { team: "?*" } } }
    ```

### 🔹 9. Scenario
18. 🔴🔥 Order latency spikes during peak. Walk me through your response. → Same as **WALMART Q15**.

19. 🟡🔥 Write a script to health-check a service and restart it if unhealthy. → Same as **WALMART Q17**.

20. 🔴 A region goes unhealthy. How do you fail over with minimal impact? → Same as **WALMART Q16**.

---

## CLOUDFLARE

### 🔹 1. Linux + Networking
1. 🟡🔥 How do you debug a connectivity or latency issue between services? (ports, DNS, routes) → Same as **JUNIPER Q1**. For latency, add `curl -w` timings to see **which phase is slow**: DNS, connect, TLS or the response.

    Ans: The connectivity steps are in JUNIPER Q1. For latency, `curl -w` breaks one request into phases. Slow DNS points to the resolver, slow connect points to the network path or packet loss, slow TLS points to the handshake or certificate checks, and slow time-to-first-byte points to the server itself. `mtr` then shows whether latency or loss starts at a specific hop.

    ```bash
    curl -o /dev/null -s -w 'dns=%{time_namelookup} connect=%{time_connect} tls=%{time_appconnect} ttfb=%{time_starttransfer} total=%{time_total}\n' https://api.example.com
    mtr -rwc 50 api.example.com
    ```

2. 🔴🔥 Explain what ss, tcpdump and dig each tell you, and a TLS handshake. → Tools: **JUNIPER Q2**. TLS 1.3: **ClientHello → ServerHello + certificate → keys agreed → encrypted data**, in **one round trip**.

    Ans: The tools are explained in JUNIPER Q2. In a TLS 1.3 handshake, after the TCP connection is open, the client sends a ClientHello with the TLS versions and ciphers it supports, the server name (SNI) and its key-exchange share. The server answers with its choice, its own key share, its certificate and a proof that it owns the certificate's private key. Both sides now calculate the same session keys, and the client checks the certificate against trusted authorities and the hostname. From then on everything is encrypted. TLS 1.3 needs only one round trip (TLS 1.2 needed two), and resumed sessions can send data immediately (0-RTT).

    ```bash
    openssl s_client -connect example.com:443 -servername example.com -tls1_3 </dev/null | head -20
    ```

### 🔹 2. Containers + Kubernetes
3. 🔴🔥 How do you troubleshoot pod-to-pod communication failures? → Same as **JUNIPER Q3**.

4. 🟡🔥 How do network policies control traffic between pods? → Same as **JUNIPER Q6**.

### 🔹 3. Reliability + SRE
5. 🟡🔥 Define SLI, SLO and error budget with an edge/CDN example. → SLI = **% of requests served successfully under X ms at the edge**, or cache hit ratio. SLO = e.g. **99.99%**. Budget = ~4.3 minutes/month.

    Ans: For an edge network, the SLI could be the share of requests the edge answers successfully (not a 5xx caused by us) and within, for example, 100 ms. Because it's critical infrastructure for many customers, the SLO is very high, like 99.99% per month, which leaves an error budget of about 4.3 minutes of full outage or the equivalent in partial errors. Origin errors caused by the customer's own server are excluded, since we don't control them. Using up the budget triggers a release slowdown.

6. 🔴🔥 How do you design a rate limiter for a high-traffic API? → **Token bucket** per key (user, IP or API key), counters kept **in memory at the edge or in Redis**, return **HTTP 429** with `Retry-After`.

    Ans: The usual algorithm is a token bucket. Each client has a bucket that refills at a steady rate, for example 100 tokens per second up to 200, and each request takes one token. When the bucket is empty, the request gets a 429 response with a `Retry-After` header. This allows short bursts while enforcing an average rate. The sliding-window counter is a common alternative. Counters live in Redis (atomic `INCR` with expiry, or a Lua script) so all API servers share them; at very high traffic, each edge node keeps local counters and syncs approximately. Limits are keyed by API key, user or IP, and set per plan.

    ```lua
    -- Redis fixed-window limiter (simple version)
    local current = redis.call("INCR", KEYS[1])
    if current == 1 then redis.call("EXPIRE", KEYS[1], ARGV[1]) end
    if current > tonumber(ARGV[2]) then return 0 else return 1 end
    ```

7. 🔴🔥 Explain a cascading failure and how you'd prevent one. → Same as **PAYPAL Q7**.

### 🔹 4. CI/CD
8. 🔴🔥 How do you design a safe canary and automated rollback? → Same as **PAYPAL Q8**. At the edge, canary **by data centre or region**, then expand.

9. 🔴 How do you roll back a deploy already serving traffic? → Same as **NETFLIX Q9**.

### 🔹 5. Cloud + Infrastructure
10. 🔴 How do you design multi-region, anycast-style failover? → **Anycast**: the **same IP is announced from every location**. Routing sends users to the nearest one. When a site **withdraws its route**, traffic moves to the next nearest automatically.

    Ans: With anycast, every data centre announces the same IP prefix over BGP, so internet routing naturally sends each user to the nearest healthy location. If a site fails or is being maintained, it stops announcing the route (withdraws it), and within seconds traffic goes to the next closest site, with no DNS change and no TTL to wait for. That's why it's used for DNS resolvers and CDNs. In AWS, Global Accelerator gives you anycast IPs that front regional endpoints with health checks. Each site must have spare capacity to absorb its neighbours' traffic.

11. 🔴 How do you do capacity planning for traffic surges and DDoS? → Plan for **normal peak + headroom**, but defend against DDoS by **absorbing at the edge** (scrubbing, anycast spread, rate limits), not by scaling the origin.

    Ans: For legitimate surges, the method is the same as **WALMART Q10**. A DDoS can be many times larger than any real peak, so scaling the origin to match isn't realistic. Instead, the attack is absorbed at the edge: anycast spreads it across all locations, the network filters and scrubs malicious packets (AWS Shield, Cloudflare), the WAF and rate limits block bad requests, and caching means even flood traffic hits the cache, not the origin. The origin only accepts traffic from the edge, so attackers can't bypass it.

### 🔹 6. Terraform + IaC
12. 🟡🔥 How do you manage state and prevent concurrent apply conflicts? → Same as **VISA Q10**.

13. 🔴 How do you provision network/edge config as code? → Use the **Cloudflare (or AWS) Terraform provider** for DNS, WAF rules, rate limits and certificates, with the **same PR + plan review** as other infra.

    Ans: Edge settings like DNS records, WAF rules, rate limits, page rules and certificates are all managed with the Cloudflare Terraform provider (or the AWS provider for Route 53, CloudFront and WAF). They go through the same workflow as any infrastructure: a pull request, a plan posted for review, approval, then apply from CI. This matters because a wrong DNS or WAF rule can take down a whole site in seconds, so changes are reviewed and easy to revert. See also **JUNIPER Q13**.

    ```hcl
    resource "cloudflare_record" "api" {
      zone_id = var.zone_id
      name    = "api"
      type    = "CNAME"
      content = "api-lb.example.net"
      proxied = true
    }
    ```

### 🔹 7. Monitoring + Observability
14. 🔴 How do you monitor latency, error rate and packet loss at the edge? → **Per location**: request latency and errors from edge logs, **synthetic probes from many regions**, network loss metrics, and alerts when **one location** looks worse than the rest.

    Ans: At the edge, a global average hides local problems, so every metric is broken down by location and region. Edge request logs give latency and error rate per location. Synthetic probes from many cities measure what users actually see. Network metrics from routers and hosts give packet loss and retransmits (see **JUNIPER Q14**). The useful alert is relative: one location's latency or errors jumping well above its normal level or its neighbours', which usually means a local network or hardware problem.

15. 🟡🔥 How do you use metrics, logs and traces during an incident? → Same as **PAYPAL Q15**.

### 🔹 8. Security + DevSecOps
16. 🔴 How do you manage secrets rotation and least privilege at scale? → Same as **NETFLIX Q16**.

17. 🔴 How do you secure east-west traffic with mTLS or a mesh? → Same as **DELL Q17** and **JUNIPER Q7**.

### 🔹 9. Scenario
18. 🔴 Edge latency spikes in one region. Walk me through your response. → **Scope** it (one location or the whole region?), check **recent changes**, network path and capacity, then **move traffic** away from the bad location.

    Ans: First I confirm how big it is: one data centre, several in a region, all customers or a few. Then I check what changed: a config or software rollout to that region, a new routing change, a capacity change. I look at network health (packet loss, a transit provider problem, a congested link) and whether servers there are saturated. To mitigate quickly, I withdraw the bad location from anycast or shift traffic to neighbouring ones, and roll back any recent change there. Then I find the root cause and write the postmortem.

19. 🟡🔥 Write a script to test connectivity to a list of endpoints and report failures. → Same as **JUNIPER Q19**.

20. 🔴🔥 A region fails during peak. How do you shed load and recover? → Same as **NETFLIX Q20**.

---

## MYNTRA

### 🔹 1. Linux + Shell Scripting
1. 🟡🔥 How do you investigate a sudden traffic-driven CPU spike? → Confirm it **follows traffic** (requests per second vs CPU). If CPU rises **faster than traffic**, something got less efficient: a slow code path, cache misses, GC.

    Ans: I compare the request-rate graph with the CPU graph. If CPU rises in proportion to traffic, the service simply needs more capacity, so I scale out and check the HPA. If CPU grew much more than traffic, each request got more expensive: the cache hit rate dropped, a new code path or a bot is hitting an expensive endpoint, GC is working harder, or retries are multiplying the requests. A profiler or thread dump of the busiest process shows the hot code. See **WALMART Q1** for the commands.

2. 🟡 Write a Bash script to watch error rate in logs and alert. → Every minute, count **5xx vs total** in the access log, alert if the **rate** crosses a threshold.

    Ans: Counting errors alone is misleading, because more traffic naturally means more errors. So the script calculates a rate: of the last 1,000 lines in the access log, how many are 5xx. If that percentage goes over the threshold, it alerts. Cron runs it every minute.

    ```bash
    #!/usr/bin/env bash
    LOG=/var/log/nginx/access.log; THRESHOLD=2
    rate=$(tail -n 1000 "$LOG" | awk '{t++} $9>=500{e++} END{ if(t) printf "%.1f", e*100/t; else print 0 }')
    if (( $(echo "$rate > $THRESHOLD" | bc -l) )); then
      curl -s -X POST -d "{\"text\":\"5xx rate ${rate}% on $(hostname)\"}" "$SLACK_WEBHOOK"
    fi
    ```

### 🔹 2. Docker + Containers
3. 🟡 How do you optimize images for fast scaling? → **Small images** pull faster, **pre-pull or cache** them on nodes, **fast app startup**, readiness that turns green quickly.

    Ans: When traffic jumps, new pods must start in seconds. Small images help most: multi-stage builds and slim bases (see **COGNIZANT Q3**). Then I make sure images are already on the nodes: pre-pull with a DaemonSet, bake them into the node AMI, or use a registry close to the nodes, and keep `imagePullPolicy: IfNotPresent`. Startup time matters too: a fast-starting runtime, lazy initialisation, and right-sized readiness probes. A warm pool of nodes means we don't also wait for new machines.

4. 🟡🔥 How do you troubleshoot CrashLoopBackOff? → Same as **COGNIZANT Q5**.

### 🔹 3. Kubernetes
5. 🟡🔥 Explain HPA and how you scale for a flash sale. → HPA basics: **WALMART Q5**. Flash sale: traffic jumps **in seconds**, faster than HPA reacts, so **pre-scale before it starts**.

    Ans: HPA reacts to metrics, but it needs time: metrics are collected every 15–30 seconds, pods take time to start, and new nodes take minutes. A flash sale goes from normal to peak in seconds, so reacting is too slow. I raise HPA `minReplicas` and node capacity before the sale (scheduled with KEDA cron or a pipeline step), warm the caches, and keep HPA on top for anything above the forecast. I also tune HPA to scale up fast and down slowly, so it doesn't remove pods between waves.

    ```yaml
    behavior:
      scaleUp:   { stabilizationWindowSeconds: 0,   policies: [ { type: Percent, value: 100, periodSeconds: 15 } ] }
      scaleDown: { stabilizationWindowSeconds: 600 }
    ```

6. 🟡🔥 How do you run zero-downtime deployments? → Same as **WALMART Q6**.

7. 🔴 How do you protect a shared cluster from a noisy workload? → **Requests and limits** (LimitRange), **ResourceQuota per namespace**, **PriorityClasses**, and **dedicated nodes** for heavy workloads.

    Ans: A noisy workload is one that takes more CPU, memory, disk or network than its share and slows everyone else. I make sure every pod has requests and limits, with a LimitRange setting defaults, and each team's namespace has a ResourceQuota. PriorityClasses ensure critical services keep running and batch jobs are evicted first under pressure. Heavy or unpredictable workloads go onto their own tainted node pool. I also watch for CPU throttling, high disk I/O and network use per pod to spot the noisy one.

    ```yaml
    apiVersion: v1
    kind: ResourceQuota
    metadata: { name: team-quota, namespace: search }
    spec:
      hard: { requests.cpu: "40", requests.memory: 80Gi, limits.memory: 120Gi, pods: "200" }
    ```

### 🔹 4. CI/CD
8. 🟡 How do you design a fast pipeline for frequent releases? → **Small changes**, **parallel** stages, heavy **caching**, build **only what changed**, fast tests on PRs, deploy with canaries.

    Ans: Frequent releases need a pipeline that finishes in minutes. Changes are small, so each one is easy to review and test. Tests run in parallel and are split into a fast PR suite and a fuller suite after merge. Dependency and Docker layer caches avoid redoing work, and in a monorepo only changed services build. Deployment is automated with canaries and automatic rollback (see **PAYPAL Q8**), so shipping often isn't risky. Feature flags let us deploy code before turning it on.

9. 🟡🔥 How do you roll back a bad release quickly? → Same as **TECH MAHINDRA Q16**. Faster still: **turn off the feature flag**.

### 🔹 5. Cloud + Infrastructure
10. 🟡 How do you plan capacity for a big sale event? → Same as **WALMART Q10**.

11. 🟡🔥 How do you use caching and CDNs to protect the origin? → **CDN** serves static files and cacheable pages near users. **Redis** caches hot data. **Cache-Control headers** decide what gets cached.

    Ans: The CDN (CloudFront) serves images, JavaScript, CSS and cacheable API responses from locations near users, so most requests never reach our servers. Correct `Cache-Control` headers, versioned file names (so a new release changes the URL) and Origin Shield keep the hit rate high. Behind it, Redis caches hot data such as product details and prices, so the database isn't hit for every page view. During a sale I warm the caches beforehand and use `stale-while-revalidate` so users still get a fast response if the origin is slow.

    ```text
    Cache-Control: public, max-age=300, stale-while-revalidate=60   # product listing API
    Cache-Control: public, max-age=31536000, immutable              # /static/app.3f9a2c.js
    ```

### 🔹 6. Terraform + IaC
12. 🟡 How do you manage state and environments? → See **WALMART Q12** and **COGNIZANT Q13**.

13. 🟡🔥 How do you handle drift safely? → Same as **HCL TECH Q13**.

### 🔹 7. Monitoring + Observability
14. 🟡 How do you design alerting for a high-traffic app? → Same as **WALMART Q13**. Add **business metrics** (orders per minute, checkout success), because a drop there is often the first sign of trouble.

15. 🟡 How do you trace a slow checkout flow? → Same as **WALMART Q14**.

### 🔹 8. Scenario
16. 🔴🔥 During a sale, latency climbs and errors rise. Walk me through triage. → Same as **WALMART Q15**. During a sale, **protect checkout first**: shed non-critical features and scale out before deep debugging.

17. 🟡🔥 Write a script to health-check a service and restart on failure. → Same as **WALMART Q17**.

---

## CITI

### 🔹 1. Linux + Shell Scripting
1. 🟡🔥 How do you troubleshoot high CPU and disk I/O on a production host? → Same as **MORGAN STANLEY Q1**.

2. 🟡 Write a Bash script to flag world-writable files and expiring certs. → Same as **VISA Q2**.

### 🔹 2. Containers + Kubernetes
3. 🟡🔥 How do you debug a Pending pod and an ImagePullBackOff? → Pending: **COGNIZANT Q5**. ImagePullBackOff: **TECH MAHINDRA Q4**.

4. 🔴🔥 How do you enforce pod security and resource limits? → Same as **VISA Q4**.

### 🔹 3. CI/CD + Governance
5. 🔴🔥 How do you add approvals, audit trails and segregation of duties? → Same as **VISA Q5**.

6. 🟡 How do you manage artifacts and enforce rollback? → Same as **COGNIZANT Q9**.

7. 🔴 How do you roll back safely in a regulated environment? → Same as **VISA Q7**.

### 🔹 4. Cloud + Infrastructure
8. 🟡🔥 How do you design HA across availability zones? → Same as **COGNIZANT Q10**.

9. 🟡🔥 Explain disaster recovery with RTO and RPO. → Same as **ERICSSON Q11**.

### 🔹 5. Terraform + IaC
10. 🟡🔥 How do you handle state locking and drift securely? → Same as **MORGAN STANLEY Q10**.

11. 🔴🔥 How do you enforce guardrails with policy as code? → Same as **VISA Q11**.

### 🔹 6. Security + DevSecOps
12. 🟡🔥 How do you implement secrets management and least privilege? → Same as **DELL Q16**.

13. 🔴🔥 How do you integrate SAST, DAST and container scanning? → Same as **VISA Q12**.

14. 🔴 How do you prove compliance to an auditor? → Same as **VISA Q14**.

### 🔹 7. Monitoring + Observability
15. 🔴 How do you design alerting and on-call for critical systems? → Same as **VISA Q15**.

16. 🟡🔥 How do you investigate an incident using logs, metrics and traces? → Same as **PAYPAL Q15**.

### 🔹 8. Scenario
17. 🟡🔥 A payment service is down after a deploy. How do you investigate and restore it? → Same as **COGNIZANT Q16**. For payments, also check that **no transaction was charged twice or lost** during the outage (see **PAYPAL Q16**).

18. 🟡🔥 Write a script to monitor a service and restart it on failure. → Same as **WALMART Q17**.

---

## JPMORGAN CHASE

### 🔹 1. Linux + Shell Scripting
1. 🔴🔥 How do you harden and audit a production server? → Same as **VISA Q1**. For the full checklist (patching, firewall, SELinux, auditd, CIS scan), see also **ZOHO Q17**.

2. 🟡🔥 Write a Bash script to check certificate expiry across hosts. → Same as **WELLS FARGO Q2**.

### 🔹 2. Containers + Kubernetes
3. 🔴🔥 How do you enforce pod security and resource limits? → Same as **VISA Q4**.

4. 🟡🔥 How do you debug CrashLoopBackOff and a failing probe? → Same as **VISA Q3**.

### 🔹 3. CI/CD + Governance
5. 🔴🔥 How do you add approvals, audit trails and segregation of duties? → Same as **VISA Q5**.

6. 🔴🔥 How do you ensure only signed, scanned artifacts reach production? → Same as **PAYPAL Q9**.

7. 🔴 How do you roll back safely in a regulated environment? → Same as **VISA Q7**.

### 🔹 4. Cloud + Infrastructure
8. 🟡🔥 How do you design HA across availability zones? → Same as **COGNIZANT Q10**.

9. 🟡🔥 Explain least-privilege IAM with a real example. → Same as **COGNIZANT Q11**.

### 🔹 5. Terraform + IaC
10. 🟡🔥 How do you handle state locking and concurrent deployments? → Same as **VISA Q10**.

11. 🔴🔥 How do you enforce guardrails with policy as code? → Same as **VISA Q11**.

### 🔹 6. Security + DevSecOps
12. 🔴🔥 Where do you place SAST, DAST and container scanning? → Same as **VISA Q12**.

13. 🔴🔥 How do you manage secrets and rotation across services? → Same as **PAYPAL Q12** and **HASHICORP Q8**.

14. 🔴 How do you meet audit and compliance requirements in a bank? → Same as **WELLS FARGO Q14**.

### 🔹 7. Monitoring + Observability
15. 🔴 How do you design alerting and on-call for critical services? → Same as **VISA Q15**.

16. 🟡🔥 How do you investigate an incident using logs, metrics and traces? → Same as **PAYPAL Q15**.

### 🔹 8. Scenario
17. 🟡🔥 A core service is down after a deploy. How do you investigate and restore it? → Same as **WELLS FARGO Q17**.

18. 🔴🔥 A Terraform change altered a critical resource. How do you recover safely? → Same as **VISA Q18**.

---



## BIRLASOFT

### 🔹 1. Linux + Shell Scripting
1. 🟡🔥 How do you find which process is using a port and holding a deleted file open? → Port: `ss -lntp` or `lsof -i :PORT`. Deleted file: `lsof +L1`. **Restart the process** to free the space.

    Ans: To find who uses a port, `ss -lntp | grep :8080` shows the process name and PID, and `lsof -i :8080` gives the same. For deleted files: when a file is deleted while a process still has it open (often a log file someone removed with `rm`), the disk space isn't freed until the process closes it. `lsof +L1` lists those files with their size and the process holding them. Restarting or reloading that process frees the space. If I can't restart it right now, I can empty the file through `/proc/<pid>/fd/<fd>`. The lesson is to use logrotate with `copytruncate` or a reload, not `rm`, on active logs.

    ```bash
    ss -lntp | grep :8080
    lsof -i :8080
    lsof +L1                              # deleted but still open
    : > /proc/<PID>/fd/<FD>               # truncate without restart (emergency)
    ```

2. 🟡🔥 Write a Bash script to rotate logs and keep only the last 7 days. → In production use **logrotate** (`daily`, `rotate 7`, `compress`). As a script: compress yesterday's log and delete files older than 7 days.

    Ans: The proper tool is logrotate, which is already installed and runs daily. A config file with `rotate 7` keeps exactly seven days. If the interviewer wants a script, it renames the current log with a date, signals the app to reopen its log file (or uses copy-and-truncate), compresses the old one and deletes anything older than 7 days.

    ```conf
    # /etc/logrotate.d/myapp
    /var/log/myapp/*.log {
      daily
      rotate 7
      compress
      delaycompress
      missingok
      notifempty
      copytruncate
    }
    ```
    ```bash
    #!/usr/bin/env bash
    set -euo pipefail
    LOG=/var/log/myapp/app.log
    cp "$LOG" "$LOG.$(date +%F)" && : > "$LOG"       # copy + truncate
    gzip "$LOG.$(date +%F)"
    find /var/log/myapp -name "app.log.*.gz" -mtime +7 -delete
    ```

### 🔹 2. Docker + Containers
3. 🟡🔥 How do you troubleshoot a container restart loop? → Same as **DELL Q4**.

4. 🟡🔥 Explain layers, caching and how you'd cut build time. → See **ZOHO Q4** (layers) and **COGNIZANT Q3** (build speed).

### 🔹 3. Kubernetes
5. 🟡🔥 How do you debug CrashLoopBackOff and ImagePullBackOff? → Same as **WALMART Q3**.

6. 🟡🔥 Explain readiness vs liveness probes. → Same as **HCL TECH Q7**.

7. 🟡🔥 How do you expose a service outside the cluster? → **LoadBalancer** Service for one app, **Ingress** for many HTTP apps behind one LB, **NodePort** only for testing. See **JUNIPER Q4**.

### 🔹 4. CI/CD
8. 🟡🔥 Walk me through your CI/CD pipeline stage by stage. → Same as **JUNIPER Q8**.

9. 🟡🔥 How do you promote a build across environments with approvals? → Same as **HCL TECH Q9**.

### 🔹 5. Cloud + Infrastructure
10. 🟡🔥 How do you design HA across availability zones? → Same as **COGNIZANT Q10**.

11. 🟡🔥 Explain Auto Scaling and load balancer health checks. → ASG keeps **min ≤ desired ≤ max** instances across AZs and scales on **policies**. LB health checks **remove bad targets**, and the ASG **replaces** them.

    Ans: An Auto Scaling group keeps a number of instances between a minimum and maximum, spread across AZs, from a launch template. Scaling policies change the desired count: target tracking (for example keep average CPU at 60%), step scaling on alarm thresholds, scheduled scaling for known peaks, and predictive scaling. The load balancer health check calls an endpoint such as `/health` on each target and stops sending traffic to ones that fail. If the ASG health-check type is set to `ELB`, the ASG also terminates and replaces those instances. A grace period gives new instances time to start before they're checked. See also **JUNIPER Q11**.

    ```hcl
    resource "aws_autoscaling_policy" "cpu" {
      name                   = "cpu-60"
      autoscaling_group_name = aws_autoscaling_group.web.name
      policy_type            = "TargetTrackingScaling"
      target_tracking_configuration {
        predefined_metric_specification { predefined_metric_type = "ASGAverageCPUUtilization" }
        target_value = 60
      }
    }
    ```

### 🔹 6. Terraform + IaC
12. 🟡🔥 How do you manage remote state and locking? → Same as **TECH MAHINDRA Q12**.

13. 🟡🔥 How do you handle infrastructure drift? → Same as **HCL TECH Q13**.

### 🔹 7. Monitoring + Observability
14. 🟡🔥 How do you set up monitoring and alerting for a new service? → Same as **TECH MAHINDRA Q14**.

15. 🟡🔥 Difference between logs, metrics and traces? → Same as **VIRTUSA Q15**.

### 🔹 8. Security + DevSecOps
16. 🟡🔥 How do you manage secrets and least privilege? → Same as **DELL Q16**.

17. 🟡 How do you add container and dependency scanning to CI/CD? → Same as **QUALCOMM Q17**.

### 🔹 9. Scenario
18. 🟡🔥 An app is unavailable after a deployment. How do you investigate? → Same as **VIRTUSA Q18**.

19. 🟡🔥 Write a Bash script to health-check a service and restart it on failure. → Same as **WALMART Q17**.

20. 🔴🔥 A Terraform apply changed critical prod resources. How do you recover? → Same as **VISA Q18**.

---

## NAGARRO

### 🔹 1. Linux + Shell Scripting
1. 🟡🔥 How do you troubleshoot high CPU, memory and disk I/O on a production server? → CPU and I/O: **MORGAN STANLEY Q1**. Memory: `free -m` (look at **available**), top memory processes, **OOM kills in `dmesg`**, swap activity.

    Ans: CPU and disk are covered in Morgan Stanley Q1. For memory, I check `free -m` and look at the "available" column, not "free", because Linux uses spare memory for cache that it can give back. `ps aux --sort=-%mem` shows the biggest processes, `vmstat 1` shows whether the system is swapping (`si`/`so` columns), and `dmesg -T | grep -i oom` shows whether the kernel killed something. If one process keeps growing over hours, it's likely a memory leak: a restart buys time, and a heap dump finds the cause.

    ```bash
    free -m
    ps aux --sort=-%mem | head
    vmstat 1 5
    dmesg -T | grep -i -E "oom|killed process"
    ```

2. 🟡🔥 Write a Bash script to monitor disk usage and alert on a threshold breach. → Same as **WALMART Q2** (without the cleanup part).

### 🔹 2. Docker + Containers
3. 🟡🔥 How do you debug a container stuck in a restart loop? → Same as **DELL Q4**.

4. 🟡🔥 Explain multi-stage builds and image optimization. → See **TECH MAHINDRA Q3** and **COGNIZANT Q3**.

### 🔹 3. Kubernetes
5. 🟡🔥 How do you troubleshoot CrashLoopBackOff, ImagePullBackOff and Pending pods? → See **WALMART Q3** and **COGNIZANT Q5**.

6. 🟡🔥 Explain readiness, liveness and startup probes. → Same as **HCL TECH Q7**.

7. 🟡🔥 How do you do zero-downtime deployments and rollbacks? → Same as **WALMART Q6** and **TECH MAHINDRA Q16**.

### 🔹 4. CI/CD
8. 🟡🔥 How do you troubleshoot a Jenkins/GitHub Actions pipeline that suddenly fails? → Same as **ERICSSON Q9**.

9. 🟡🔥 How do you build a secure pipeline with approvals and artifact management? → Security: **VISA Q12** (scans) and **VIRTUSA Q16** (secrets). Approvals: **VISA Q5**. Artifacts: **VIRTUSA Q9**.

### 🔹 5. Cloud + Infrastructure
10. 🟡🔥 How do you design HA across multiple availability zones? → Same as **COGNIZANT Q10**.

11. 🟡🔥 Explain IAM roles, Auto Scaling and load balancers. → IAM roles: **VIRTUSA Q11**. Auto Scaling and LB health checks: **BIRLASOFT Q11**. LB types: **ALB = HTTP (L7) routing**, **NLB = TCP/UDP (L4), very fast, static IP**.

### 🔹 6. Terraform + IaC
12. 🔴🔥 How do you handle state locking and corruption? → Same as **HASHICORP Q5**.

13. 🟡🔥 How do you manage remote state, modules and drift? → State: **TECH MAHINDRA Q12**. Modules: **WALMART Q11**. Drift: **HCL TECH Q13**.

### 🔹 7. Monitoring + Observability
14. 🟡🔥 How do you design monitoring and alerting with Prometheus and Grafana? → Same as **ERICSSON Q14**.

15. 🟡🔥 How do you use logs, metrics and traces to debug an incident? → Same as **PAYPAL Q15**.

### 🔹 8. Security + DevSecOps
16. 🟡🔥 How do you implement secrets management and least privilege? → Same as **DELL Q16**.

17. 🔴🔥 How do you integrate SAST, DAST and image scanning? → Same as **VISA Q12**.

### 🔹 9. Scenario
18. 🟡🔥 A production app is down after a deploy. How do you investigate and restore it? → Same as **COGNIZANT Q16**.

19. 🟡🔥 Write a Bash script to check app health and auto-restart a failed service. → Same as **WALMART Q17**.

20. 🔴🔥 A Terraform apply modified critical prod resources. How do you recover safely? → Same as **VISA Q18**.

---

## NUTANIX

### 🔹 1. Linux + Shell Scripting
1. 🟡🔥 How do you debug a host with high I/O wait? → `iostat -xz` for the **saturated disk**, `iotop`/`pidstat -d` for the **process**, then check for swapping, a failing disk or slow storage.

    Ans: High I/O wait means CPUs are idle because processes are waiting for the disk. `iostat -xz 1` shows which device is busy: `%util` near 100 and a high `await` (milliseconds per request) mean it's saturated. `iotop -o` or `pidstat -d 1` show which process is doing the reading or writing. Then I look at causes: heavy swapping (memory pressure turning into disk I/O), a backup or compaction job, a failing disk (errors in `dmesg`, SMART data), or slow network storage. On AWS, I check whether the EBS volume hit its IOPS or throughput limit or ran out of burst credits.

    ```bash
    iostat -xz 1 3
    pidstat -d 1 5
    vmstat 1 5            # si/so = swapping
    dmesg -T | grep -i -E "i/o error|ata|nvme"
    ```

2. 🟡 Write a Bash script to monitor disk latency and alert. → Run `iostat -x`, read the **await** column per device, alert when it's above a threshold.

    Ans: The script samples `iostat -dx` for a few seconds and reads the average wait time per request for each disk. If any device's latency goes above the threshold, for example 50 ms, it alerts with the device name and value. I take the second sample, because the first one shows averages since boot.

    ```bash
    #!/usr/bin/env bash
    THRESHOLD=50   # ms
    iostat -dx 5 2 | awk -v t="$THRESHOLD" '
      /^Device/ {n++; for (i=1;i<=NF;i++) if ($i=="r_await"||$i=="w_await") col[$i]=i; next}
      n==2 && NF>0 { r=$col["r_await"]; w=$col["w_await"]; if (r>t || w>t) printf "HIGH LATENCY %s read=%sms write=%sms\n", $1, r, w }'
    ```

### 🔹 2. Containers + Kubernetes
3. 🟡🔥 How do you troubleshoot a node that goes NotReady? → Same as **HCL TECH Q17**.

4. 🔴🔥 Explain how the scheduler places pods and how you influence it. → Same as **DELL Q5** and **ZOMATO Q5**.

### 🔹 3. Reliability + SRE
5. 🟡🔥 Define SLI, SLO and error budget with an example. → Same as **PAYPAL Q5**. For storage, a good SLI is **% of I/O requests completed under X ms**.

6. 🔴🔥 How do you prevent and recover from a cascading failure? → Same as **PAYTM Q9**.

7. 🟡🔥 How do you run blameless postmortems? → Focus on **why the system allowed it**, not who did it. A **timeline**, **contributing factors**, **action items with owners**, shared openly.

    Ans: Blameless means we assume people acted reasonably with the information they had, and ask why the system made the mistake possible or hard to spot. That keeps people honest about what happened, which is the only way to find real causes. The meeting happens within a few days. We build the timeline together, look at contributing factors (missing alerts, unclear runbooks, risky tooling), and agree on a small number of concrete action items, each with an owner and a due date. The write-up is shared widely so other teams learn too, and the action items are tracked to completion. The format is in **PAYPAL Q17**.

### 🔹 4. CI/CD
8. 🔴 How do you design a safe rollout for infrastructure software? → **Staged rollout**: internal/test clusters → a small percentage of customers → the rest, with **health gates and an easy rollback** at each step.

    Ans: Infrastructure software such as a storage or hypervisor upgrade affects everything running on it, so it rolls out in rings. First our own test and internal clusters, then a small group of low-risk or opted-in customers, then gradually wider. At each ring, automated health checks (error rates, latency, data integrity) must pass for a soak period before the next ring starts. Within a cluster, nodes upgrade one at a time, waiting until data is fully replicated and healthy before moving on, so a cluster never loses redundancy. Every step has a tested rollback or downgrade path.

9. 🔴 How do you test an upgrade before production? → Test in an **environment that mirrors prod**, with **real-like data and load**, including **failure cases and rollback**.

    Ans: I run the upgrade first in a staging environment that matches production: same versions, configuration and topology, with production-like data volume. I check compatibility first (release notes, deprecated APIs, supported version paths), then perform the upgrade exactly as it will run in prod, using the same automation. During and after, I run functional and performance tests and inject failures, for example killing a node mid-upgrade. I also practise the rollback, because a rollback that has never been tested may not work.

### 🔹 5. Cloud + Infrastructure
10. 🔴 How do you design HA for a storage-heavy platform? → **Replicate data across nodes and failure domains** (replication factor 2–3, or erasure coding), spread across racks or AZs, automatic rebuild, regular snapshots.

    Ans: Every piece of data is stored on several nodes, usually 2 or 3 copies, or with erasure coding to save space, and the copies are placed in different failure domains: different disks, nodes, racks or AZs. If a disk or node fails, the data is still readable, and the system automatically rebuilds the missing copies on healthy nodes. The cluster keeps enough free capacity for that rebuild. Metadata services run as a quorum (for example 3 or 5 nodes). Snapshots and replication to another site protect against bigger failures and human error.

11. 🔴 How do you plan capacity and headroom? → Track **growth trends**, keep **headroom for failure** (one node's worth for rebuilds), alert **before** limits, lead time for buying hardware.

    Ans: I track usage growth (storage, CPU, memory, IOPS) over weeks and project when we'll hit limits. Headroom must cover a failure: a cluster has to absorb the data and load of its largest node failing, so for storage I'd plan to stay below about 70–80% full. Alerts fire well before thresholds, and the forecast takes ordering lead time into account. For on-prem hardware that can be weeks or months, for cloud it's quotas and reservations.

### 🔹 6. Terraform + IaC
12. 🟡🔥 How do you manage state and drift across clusters? → Same as **HASHICORP Q6**.

13. 🔴🔥 How do you enforce guardrails with policy as code? → Same as **VISA Q11**.

### 🔹 7. Monitoring + Observability
14. 🔴🔥 How do you design alerting that pages only on real impact? → Same as **PAYPAL Q14**.

15. 🟡🔥 How do you use metrics, logs and traces during an incident? → Same as **PAYPAL Q15**.

### 🔹 8. Scenario
16. 🔴 Storage latency spikes and apps slow down. Walk me through triage. → **Confirm it's storage** (I/O wait, latency metrics), find **which volumes or nodes**, check **rebuilds, noisy neighbours, failing disks, capacity**, then throttle or move load.

    Ans: First I confirm the slowdown is caused by storage: apps show high I/O wait and storage latency metrics jumped at the same time. Then I scope it: all volumes or some, one node or the whole cluster. Common causes: a disk or node failure triggering a rebuild that uses bandwidth, one workload doing heavy I/O (a backup, a batch job), a disk that is slowly failing, or the cluster running too full. To mitigate, I throttle or reschedule the heavy job, limit rebuild speed if it's crowding out normal traffic, or move hot volumes. Then I fix the root cause and add an alert for it.

17. 🟡 Write a script to health-check nodes and report failures. → Loop over nodes, check **reachability, key service and disk**, print a summary. In Kubernetes, use `kubectl get nodes`.

    Ans: For servers, the script pings each node, checks the main service over SSH and checks disk usage, then prints a one-line status per node and exits with an error if any failed. For Kubernetes nodes it's simpler: list nodes and report any that aren't Ready.

    ```bash
    #!/usr/bin/env bash
    fail=0
    while read -r node; do
      if ! ping -c1 -W2 "$node" >/dev/null; then echo "DOWN      $node"; fail=1; continue; fi
      svc=$(ssh -n -o ConnectTimeout=5 -o BatchMode=yes "$node" "systemctl is-active myagent" 2>/dev/null || echo unknown)
      disk=$(ssh -n -o ConnectTimeout=5 -o BatchMode=yes "$node" "df -P / | awk 'NR==2{print \$5}'" 2>/dev/null)
      [[ "$svc" != "active" ]] && fail=1
      echo "UP        $node service=$svc disk=$disk"
    done < nodes.txt
    exit $fail
    # Kubernetes: kubectl get nodes --no-headers | awk '$2!="Ready"{print "NOT READY:", $1}'
    ```

---

## CISCO

### 🔹 1. Linux + Networking
1. 🔴 How do you debug packet loss between two hosts? → `mtr` to find **where loss starts**, interface counters for **drops and errors**, `tcpdump` on both ends to confirm.

    Ans: `mtr` sends packets continuously and shows loss per hop. Loss that starts at one hop and continues to the end shows where the problem is; loss on a single middle hop only is often just that router de-prioritising ping replies. On each host, `ip -s link` and `ethtool -S` show dropped packets and errors on the interface, and `netstat -s` shows TCP retransmits. Capturing with `tcpdump` on both sides shows whether packets leave one side and never arrive. Common causes: a bad cable or NIC, duplex mismatch, a congested link, an MTU mismatch, or a full buffer or conntrack table.

    ```bash
    mtr -rwc 200 10.0.5.20
    ip -s link show eth0; ethtool -S eth0 | grep -i -E "drop|err"
    netstat -s | grep -i retrans
    ping -M do -s 1472 10.0.5.20      # check MTU (1472 + 28 header bytes = 1500)
    ```

2. 🟡🔥 Explain what netstat/ss, traceroute and tcpdump each tell you. → `ss`/`netstat` and `tcpdump`: **JUNIPER Q2**. `traceroute` = the **path (each router hop)** and its delay.

    Ans: `ss` and `tcpdump` are covered in Juniper Q2. `traceroute` shows the path packets take to a destination, hop by hop, with the round-trip time to each router. It works by sending packets with an increasing TTL, and each router that drops a packet because its TTL ran out replies, revealing itself. It helps to find where latency jumps or where traffic stops. Firewalls often block it, so `traceroute -T -p 443` (TCP) works better than the default.

### 🔹 2. Containers + Kubernetes
3. 🔴🔥 How do you troubleshoot pod-to-pod and pod-to-service traffic? → Same as **JUNIPER Q3**.

4. 🟡🔥 How do network policies control traffic? → Same as **JUNIPER Q6**.

### 🔹 3. Service Mesh
5. 🔴 What problems does a service mesh solve? → Same as **JUNIPER Q7**.

6. 🔴🔥 How does mTLS work between services? → **Both sides show certificates** and verify each other. The mesh **issues and rotates** the certificates and the **sidecars** do the TLS, so apps don't change.

    Ans: In normal TLS, only the server proves who it is. In mutual TLS, the client also presents a certificate, so each side knows exactly which service it's talking to. In a mesh like Istio, a control plane acts as a certificate authority and gives each workload a short-lived certificate tied to its service account identity, rotated automatically every few hours. The sidecar proxies handle the handshake and encryption, so the application still talks plain HTTP to its local proxy. Authorization policies can then say "only the orders service may call payments". Setting the mesh to STRICT mode rejects any traffic that isn't mTLS.

    ```yaml
    apiVersion: security.istio.io/v1beta1
    kind: PeerAuthentication
    metadata: { name: default, namespace: payments }
    spec: { mtls: { mode: STRICT } }
    ```

### 🔹 4. CI/CD
7. 🔴🔥 How do you design a canary with automated rollback? → Same as **PAYPAL Q8**.

8. 🟡🔥 How do you gate a release on test and security checks? → Same as **COGNIZANT Q8**.

### 🔹 5. Cloud + Infrastructure
9. 🔴🔥 How do you design multi-region failover? → Same as **WALMART Q9** and **WALMART Q16**.

10. 🟡 How do you plan capacity for traffic growth? → Same as **WALMART Q10**, using **growth trends** instead of one event.

### 🔹 6. Terraform + IaC
11. 🟡 How do you provision network infra as code? → Same as **JUNIPER Q13**.

12. 🟡🔥 How do you manage state and drift? → Same as **WALMART Q12**.

### 🔹 7. Monitoring + Observability
13. 🟡🔥 How do you monitor latency, errors and saturation? → **Golden signals**: latency (percentiles), errors (rate), traffic, saturation (how full: CPU, queues, pools).

    Ans: These are three of Google's four "golden signals" (the fourth is traffic). Latency is measured as percentiles (p50, p95, p99) from histograms, and I separate the latency of successful and failed requests. Errors are a rate: failed requests divided by total. Saturation shows how close a resource is to its limit: CPU, memory, connection pool usage, queue length, disk. It's often the earliest warning because it rises before latency does. Dashboards show all four per service, and alerts use latency and errors against the SLO (see **TECH MAHINDRA Q14**).

14. 🟡🔥 How do you trace a slow request across services? → Same as **WALMART Q14**.

### 🔹 8. Scenario
15. 🔴 A service intermittently drops connections. Walk me through diagnosis. → Same as **JUNIPER Q18**. Also check **idle timeouts**, **conntrack limits**, **MTU** and **resets** (`tcpdump` for RST packets).

16. 🟡🔥 Write a script to test connectivity to a list of endpoints and report failures. → Same as **JUNIPER Q19**.

17. 🔴🔥 A region fails during peak. How do you shed load and recover? → Same as **NETFLIX Q20**.

---

## SAP

### 🔹 1. Linux + Shell Scripting
1. 🟡🔥 How do you investigate a service with intermittent timeouts? → Same as **JUNIPER Q18**.

2. 🟡 Write a Bash script to check free memory and alert on low thresholds. → Read **available memory** from `free -m`, alert when it's below the limit.

    Ans: The script reads the "available" column from `free -m`, which is the memory that can really be used, including cache the kernel can free. If it drops below the threshold, the script alerts and includes the top memory-consuming processes so the alert already shows the likely cause.

    ```bash
    #!/usr/bin/env bash
    MIN_MB=500
    avail=$(free -m | awk '/^Mem:/{print $7}')
    if (( avail < MIN_MB )); then
      top_procs=$(ps -eo pid,comm,%mem --sort=-%mem | head -6)
      echo -e "LOW MEMORY on $(hostname): ${avail}MB available\n$top_procs" | mail -s "Low memory alert" ops@company.com
    fi
    ```

### 🔹 2. Containers + Kubernetes
3. 🟡🔥 How do you troubleshoot CrashLoopBackOff? → Same as **COGNIZANT Q5**.

4. 🟡🔥 How do you manage config and secrets across environments? → **Same image everywhere**. Config differs per environment through **Helm values or Kustomize overlays**. Secrets come from a **secret manager per environment**.

    Ans: The container image never changes between environments; only configuration does. Non-secret settings live in ConfigMaps generated from per-environment Helm values files (`values-dev.yaml`, `values-prod.yaml`) or Kustomize overlays, stored in Git. Secrets are never in Git: each environment has its own path in Secrets Manager or Vault, synced into the cluster by External Secrets Operator (see **ZOMATO Q16**). Prod secrets are only readable by prod workloads.

    ```text
    chart/
      values.yaml          # defaults
      values-dev.yaml      # replicas: 1, logLevel: debug
      values-prod.yaml     # replicas: 6, logLevel: info
    helm upgrade --install orders ./chart -f values-prod.yaml
    ```

### 🔹 3. Helm + Packaging
5. 🟡🔥 How do you template and version a Helm chart? → Templates use **`{{ .Values }}`** and helpers. Chart **`version`** (the chart itself) is separate from **`appVersion`** (the app). Both use **SemVer**, published to a **chart repo (OCI)**.

    Ans: A chart has `Chart.yaml`, a `values.yaml` with defaults, and a `templates/` folder where manifests use Go templating to insert values, plus `_helpers.tpl` for shared snippets like labels. `Chart.yaml` has two versions: `version` is the chart's own version, bumped whenever the templates change, and `appVersion` is the version of the application it deploys. Both follow semantic versioning. In CI I run `helm lint` and `helm template` to catch errors, then package and push the chart to an OCI registry such as ECR or Harbor. Environments pin a chart version.

    ```yaml
    # Chart.yaml
    apiVersion: v2
    name: orders
    version: 1.4.2        # chart version
    appVersion: "3.8.0"   # application version
    ```
    ```yaml
    # templates/deployment.yaml (fragment)
    replicas: {{ .Values.replicaCount }}
    image: "{{ .Values.image.repository }}:{{ .Values.image.tag | default .Chart.AppVersion }}"
    ```
    ```bash
    helm lint ./orders && helm package ./orders
    helm push orders-1.4.2.tgz oci://123456789012.dkr.ecr.us-east-1.amazonaws.com/charts
    ```

6. 🟡🔥 How do you roll back a bad Helm release? → `helm history` to find the **last good revision**, `helm rollback <release> <revision>`. Use `--atomic` so failed upgrades **roll back automatically**.

    Ans: Helm keeps a history of every release revision. `helm history orders` shows them with their status, and `helm rollback orders 7` redeploys revision 7's manifests and values as a new revision. With `helm upgrade --atomic`, a failed upgrade rolls back by itself. Rollback doesn't undo database migrations or changes made by hooks, so those must be backward compatible. If ArgoCD manages the release, I roll back through Git instead (see **WALMART Q8**), otherwise ArgoCD will re-apply the bad version.

    ```bash
    helm history orders -n shop
    helm rollback orders 7 -n shop --wait
    ```

### 🔹 4. CI/CD
7. 🔴 How do you design a pipeline for a microservices platform? → **One pipeline per service from a shared template**, independent versioning and deploys, **contract tests** between services, GitOps for deploys. See **ERICSSON Q8**.

8. 🟡🔥 How do you manage environment promotion and approvals? → Same as **HCL TECH Q9**.

### 🔹 5. Cloud + Infrastructure
9. 🔴 How do you design multi-cloud or hybrid deployments? → **Kubernetes as the common layer**, Terraform with **one provider per cloud**, **central identity, monitoring and GitOps**, private network links. See **DELL Q10**.

    Ans: The trick is a common layer so teams don't have to learn every cloud. Kubernetes (EKS, AKS, GKE or on-prem) runs the apps, with the same add-ons and policies everywhere, deployed by ArgoCD. Terraform provisions each cloud with its own provider and modules. Identity is federated through one SSO, monitoring and logs flow into one place, and secrets come from a central Vault. Clouds connect through VPN or dedicated links with planned, non-overlapping IP ranges. I avoid cloud-specific managed services only where portability really matters, because staying on the lowest common denominator everywhere is expensive.

10. 🟡🔥 How do you handle secrets and least privilege? → Same as **DELL Q16**.

### 🔹 6. Terraform + IaC
11. 🟡 How do you manage modules and state across teams? → Same as **WALMART Q11** and **HCL TECH Q12**.

12. 🔴🔥 How do you enforce standards with policy as code? → Same as **VISA Q11** and **ZOMATO Q17**.

### 🔹 7. Monitoring + Observability
13. 🔴🔥 How do you set SLOs and alert on error budget burn? → Pick SLIs users care about, set a target **slightly below** current performance, alert on **burn rate**. See **PAYPAL Q5** and **PAYPAL Q14**.

    Ans: I choose SLIs that reflect what users experience, such as successful requests and requests faster than a threshold, measured where users see them (at the load balancer). The SLO target should be something we can meet today and the business accepts, for example 99.9%, not 100%. Then alerts fire on how fast the error budget is being used: a fast burn pages someone, a slow burn opens a ticket. Tools like Sloth or Pyrra generate the Prometheus rules from a short SLO definition.

    ```yaml
    # Sloth SLO spec
    slos:
    - name: requests-availability
      objective: 99.9
      sli:
        events:
          error_query: sum(rate(http_requests_total{service="orders",code=~"5.."}[{{.window}}]))
          total_query: sum(rate(http_requests_total{service="orders"}[{{.window}}]))
      alerting: { page_alert: { labels: { severity: page } }, ticket_alert: { labels: { severity: ticket } } }
    ```

14. 🟡🔥 How do you trace a request across services? → Same as **WALMART Q14**.

### 🔹 8. Scenario
15. 🔴🔥 A memory leak slowly degrades a service. How do you detect and mitigate? → **Detect**: memory grows steadily and never drops, so alert on the **trend**. **Mitigate**: rolling restarts. **Fix**: heap dump and profiling.

    Ans: A leak shows as memory usage climbing steadily over hours or days, even when traffic is flat, often ending in OOMKills. I alert on the trend, for example with Prometheus `predict_linear` estimating that memory will hit the limit within 4 hours, rather than waiting for the crash. To protect users in the meantime, I do rolling restarts on a schedule or let the OOM restart happen gracefully, with enough replicas so it's invisible. To find the cause, I take heap dumps at two points in time and compare which objects grow (Java: `jmap` and Eclipse MAT; Go: `pprof`; Python: `tracemalloc`), and check what changed in the release where it started.

    ```promql
    predict_linear(container_memory_working_set_bytes{container="orders"}[1h], 4*3600)
      > on(pod) kube_pod_container_resource_limits{resource="memory", container="orders"}
    ```
    ```bash
    jmap -dump:live,format=b,file=/tmp/heap.hprof <PID>
    ```

16. 🟡🔥 Write a script to health-check endpoints and restart on failure. → Same as **WALMART Q17**.

---

## STRIPE

### 🔹 1. Linux + Shell Scripting
1. 🔴🔥 How do you investigate a sudden rise in API error rate? → Scope it by **status code, endpoint, version, region and customer**, check **what changed**, then look at dependencies and logs.

    Ans: First I break the errors down. Are they 5xx (our fault) or 4xx (perhaps a client sending bad requests, or a change we made to validation)? Which endpoints, which app version, which region, and is it one big customer or everyone? The time it started usually lines up with a deploy, config change, feature flag or dependency incident. Then I check downstream services and the database for errors or slowness and read the logs of failing requests. If a recent change lines up, I roll it back first. See **PAYPAL Q16**.

2. 🟡 Write a Bash script to summarize status codes from an access log. → `awk` the status-code column, then `sort | uniq -c | sort -rn`.

    Ans: In the standard nginx or Apache log format, the status code is the 9th field. The script counts each code and sorts by frequency, and can also print the error percentage.

    ```bash
    #!/usr/bin/env bash
    LOG=${1:-/var/log/nginx/access.log}
    awk '{print $9}' "$LOG" | sort | uniq -c | sort -rn
    awk '{t++} $9>=500{e++} END{printf "total=%d 5xx=%d (%.2f%%)\n", t, e, e*100/t}' "$LOG"
    #  9821 200
    #   112 404
    #    37 502
    ```

### 🔹 2. Containers + Kubernetes
3. 🔴 How do you troubleshoot intermittent 5xx from one pod? → Confirm it's **only that pod**, compare it with healthy pods (**node, config, version, resources**), **remove it from traffic** and debug it.

    Ans: If error metrics broken down by pod show one pod failing, the cause is specific to it. I compare it with the healthy pods: is it on a different node (bad node, noisy neighbour, network problem), does it have different config or a different image version, is it being CPU-throttled or close to its memory limit, are its connection pools exhausted? To stop user impact while I debug, I remove the pod's app label so the Service stops sending it traffic but the pod keeps running, or I simply delete it and let a new one start. If the new one is fine and it doesn't come back, the old node or the pod's state was the cause.

    ```bash
    kubectl label pod orders-7c9f-xk2 app-   # remove the Service label (stops traffic, pod keeps running)
    kubectl top pod orders-7c9f-xk2; kubectl describe pod orders-7c9f-xk2 | grep Node:
    ```

4. 🟡🔥 How do you do zero-downtime deployments and rollbacks? → Same as **WALMART Q6** and **TECH MAHINDRA Q16**.

### 🔹 3. Reliability + SRE
5. 🟡🔥 Define SLI, SLO and error budget for a payments API. → Same as **PAYPAL Q5**.

6. 🔴🔥 How do you design idempotency and retries safely? → The client sends an **idempotency key**. The server **stores the result per key** and returns it for repeats. Retries use **backoff + jitter** and only for **safe failures**.

    Ans: Networks fail, so clients retry, and without protection a retried payment could be charged twice. The client generates a unique idempotency key for each logical operation and sends it with every attempt. The server stores the key with the request's result in a database with a unique constraint. If the same key arrives again, it returns the stored result instead of processing again; if the first attempt is still in progress, the repeat waits or gets a conflict error. Keys expire after, for example, 24 hours. Retries themselves use exponential backoff with jitter, a maximum number of attempts, and only for errors that are safe to retry: timeouts, 429 and 5xx, not 400.

    ```http
    POST /v1/charges
    Idempotency-Key: 6f1c2b7e-1a2d-4c1e-9b9e-0d8c5e3b2a11
    ```
    ```sql
    CREATE TABLE idempotency_keys (
      key        TEXT PRIMARY KEY,
      request_hash TEXT NOT NULL,
      response   JSONB,
      created_at TIMESTAMPTZ DEFAULT now()
    );
    ```

7. 🔴🔥 How do you prevent and recover from a cascading failure? → Same as **PAYTM Q9**.

### 🔹 4. CI/CD
8. 🔴🔥 How do you design a canary with automatic rollback on SLO breach? → Same as **PAYPAL Q8**, with the analysis checking **SLO metrics** (success rate, p99 latency) of the canary against the stable version.

9. 🔴🔥 How do you manage database migrations without downtime? → **Expand → migrate → contract**: add new things first (backward compatible), deploy code that uses both, backfill, then remove the old later.

    Ans: During a rolling deploy, old and new code run at the same time, so every schema change must work with both. I use the expand-and-contract pattern. Step 1, expand: add the new column or table, nullable or with a default, without touching the old one. Step 2: deploy code that writes to both old and new and reads the old. Step 3: backfill existing rows in small batches. Step 4: switch reads to the new column. Step 5, contract: in a later release, after rollback is no longer needed, drop the old column. I avoid operations that lock big tables: in PostgreSQL I create indexes `CONCURRENTLY` and add constraints as `NOT VALID` then validate. Migrations run as a separate pipeline step with tools like Flyway or Liquibase.

    ```sql
    -- expand
    ALTER TABLE users ADD COLUMN email_normalized TEXT;
    CREATE INDEX CONCURRENTLY idx_users_email_norm ON users (email_normalized);
    -- backfill in batches (app or job)
    UPDATE users SET email_normalized = lower(email) WHERE id BETWEEN 1 AND 10000;
    -- contract (later release)
    ALTER TABLE users DROP COLUMN email;
    ```

### 🔹 5. Cloud + Infrastructure
10. 🔴 How do you design multi-region for a stateful, consistent system? → For **strong consistency**, use a **single writer per piece of data** or a **consensus database across regions**, and accept the **extra write latency**. See **PAYPAL Q10**.

    Ans: Strong consistency across regions has a cost: a write must be confirmed by more than one region, which adds round-trip latency. One option is a database built for this, such as Spanner, CockroachDB or Aurora DSQL, which uses consensus across regions so any region can write consistently, with higher write latency. The other option, often simpler, is to partition the data so each customer or account has one home region that owns its writes, replicating to other regions for reads and disaster recovery. Either way, idempotency keys protect against duplicates during failover. See PAYPAL Q10 for the trade-offs.

11. 🟡 How do you plan capacity for sustained growth? → Same as **CISCO Q10**.

### 🔹 6. Security + DevSecOps
12. 🔴🔥 How do you manage secrets rotation and least privilege? → Same as **PAYPAL Q12** and **HASHICORP Q9**.

13. 🔴 How do you enforce PCI-aligned controls in a pipeline? → Pipeline as the **only path to prod**, **reviewed changes**, scans, signed artifacts, **separate approvers**, and **every step logged** for evidence.

    Ans: In a PCI scope, the pipeline itself is a control. All changes reach production only through it, never by hand. Every change needs a reviewed pull request and a linked ticket. Security scans (SAST, dependencies, images, IaC) block on critical findings, artifacts are signed and verified at deploy (see **PAYPAL Q9**), and prod deploys need approval from someone other than the author (see **VISA Q5**). The pipeline runs with least-privilege, short-lived credentials (OIDC), and its logs, approvals and scan results are kept as audit evidence.

### 🔹 7. Monitoring + Observability
14. 🔴🔥 How do you design alerting that reflects real user impact? → Same as **PAYPAL Q14**.

15. 🟡🔥 How do you use traces to find a cross-service bottleneck? → Same as **WALMART Q14**.

### 🔹 8. Scenario
16. 🔴🔥 A dependency slows down and your API latency climbs. How do you respond? → **Protect yourself**: tighter timeouts, **circuit breaker**, fallbacks or degrade, then **escalate to the dependency owner**.

    Ans: When a dependency slows down, our threads wait on it, so our own latency rises and we may run out of threads or connections. That's the start of a cascade (see **PAYPAL Q7**). I first confirm with traces that the dependency is the slow part. Then I limit the damage: lower its timeout so we fail fast, let the circuit breaker open, serve cached or default results if the feature allows it, or disable the feature with a flag. I also make sure our retries aren't making their problem worse. Meanwhile I contact the dependency's owner or check the vendor's status page, and update our own status page if customers are affected.

17. 🟡🔥 Write a script to probe an endpoint and page on repeated failures. → Same as **WALMART Q17**, but **count consecutive failures** in a state file and page only after **3 in a row**, to avoid paging on one blip.

    Ans: The script keeps a counter in a small file between cron runs. Each failed probe adds one, and a successful probe resets it to zero. It pages only when the counter reaches 3, so one network blip doesn't wake anyone up.

    ```bash
    #!/usr/bin/env bash
    URL="https://api.example.com/health"; STATE=/tmp/probe_failures; LIMIT=3
    count=$(cat "$STATE" 2>/dev/null || echo 0)
    if curl -fsS --max-time 5 "$URL" >/dev/null; then
      echo 0 > "$STATE"
    else
      count=$((count + 1)); echo "$count" > "$STATE"
      if (( count == LIMIT )); then
        curl -s -X POST https://events.pagerduty.com/v2/enqueue -H 'Content-Type: application/json' \
          -d "{\"routing_key\":\"$PD_KEY\",\"event_action\":\"trigger\",\"payload\":{\"summary\":\"$URL failed $count times in a row\",\"severity\":\"critical\",\"source\":\"$(hostname)\"}}"
      fi
    fi
    ```

---

## STANDARD CHARTERED

### 🔹 1. Linux + Shell Scripting
1. 🔴🔥 How do you harden and audit a production server? → Same as **JPMORGAN CHASE Q1**.

2. 🟡🔥 Write a Bash script to check certificate expiry across hosts. → Same as **WELLS FARGO Q2**.

### 🔹 2. Containers + Kubernetes
3. 🔴🔥 How do you enforce pod security and resource limits? → Same as **VISA Q4**.

4. 🟡🔥 How do you debug CrashLoopBackOff and a failing probe? → Same as **VISA Q3**.

### 🔹 3. CI/CD + Governance
5. 🔴🔥 How do you add approvals, audit trails and segregation of duties? → Same as **VISA Q5**.

6. 🔴🔥 How do you ensure only signed, scanned artifacts reach production? → Same as **PAYPAL Q9**.

7. 🔴 How do you roll back safely in a regulated environment? → Same as **VISA Q7**.

### 🔹 4. Cloud + Infrastructure
8. 🟡🔥 How do you design HA across availability zones? → Same as **COGNIZANT Q10**.

9. 🟡🔥 Explain least-privilege IAM with a real example. → Same as **COGNIZANT Q11**.

### 🔹 5. Terraform + IaC
10. 🟡🔥 How do you handle state locking and concurrent deployments? → Same as **VISA Q10**.

11. 🔴🔥 How do you enforce guardrails with policy as code? → Same as **VISA Q11**.

### 🔹 6. Security + DevSecOps
12. 🔴🔥 Where do you place SAST, DAST and container scanning? → Same as **VISA Q12**.

13. 🔴🔥 How do you manage secrets and rotation across services? → Same as **PAYPAL Q12** and **HASHICORP Q8**.

14. 🔴 How do you meet audit and compliance requirements in a bank? → Same as **WELLS FARGO Q14**.

### 🔹 7. Monitoring + Observability
15. 🔴 How do you design alerting and on-call for critical banking services? → Same as **VISA Q15**.

16. 🟡🔥 How do you investigate an incident using logs, metrics and traces? → Same as **PAYPAL Q15**.

### 🔹 8. Scenario
17. 🟡🔥 A core service is down after a deploy. How do you investigate and restore it? → Same as **WELLS FARGO Q17**.

18. 🔴🔥 A Terraform change altered a critical resource. How do you recover safely? → Same as **VISA Q18**.

---

## AWS / EKS DEEP-DIVE SET (94 Qs)

### 🔹 1. AWS — IAM, Accounts, Networking, Storage
1. 🟡🔥 Difference between IAM Role and IAM Policy? → A **policy** is a **JSON document of permissions**. A **role** is an **identity** that someone or something **assumes** to get the permissions of its attached policies, with **temporary credentials**.

    Ans: A policy only describes what is allowed or denied: actions, resources and conditions. On its own it does nothing until it's attached to an identity. A role is an identity with no long-term password or keys. EC2, Lambda, a pod through IRSA, a CI job through OIDC, or a user from another account assumes it and receives short-lived credentials from STS. The role's trust policy says who may assume it, and its permission policies say what it can do.

    ```json
    { "Effect": "Allow", "Action": ["s3:GetObject"], "Resource": "arn:aws:s3:::app-config/*" }
    ```

2. 🟡🔥 What are the different types of IAM Policies? → **Identity-based** (AWS-managed, customer-managed, inline), **resource-based** (S3 bucket policy, KMS key policy), **permissions boundaries**, **SCPs**, **session policies**, **ACLs**.

    Ans: Identity-based policies attach to users, groups or roles. They can be AWS-managed, customer-managed (reusable, versioned) or inline (embedded in one identity). Resource-based policies attach to the resource itself and name who can access it, for example an S3 bucket policy or an SQS queue policy, which also allows cross-account access. Permissions boundaries and SCPs don't grant anything; they set the maximum allowed. Session policies limit a single assumed-role session. When AWS evaluates a request, an explicit Deny anywhere always wins.

3. 🟡🔥 What is Service Control Policy (SCP)? → An **AWS Organizations** policy that sets the **maximum permissions for every account in an OU**. It **never grants** anything, and it even restricts the account's root user.

    Ans: SCPs attach to the organization root, to OUs or to accounts. Even an admin in a member account can't do anything the SCP denies. Typical uses: deny all regions except approved ones, prevent anyone from disabling CloudTrail or GuardDuty, prevent leaving the organization, and block creating IAM users with access keys. They don't apply to the management account, which is one reason no workloads should run there.

    ```json
    { "Effect": "Deny", "Action": "*", "Resource": "*",
      "Condition": { "StringNotEquals": { "aws:RequestedRegion": ["us-east-1","eu-west-1"] } } }
    ```

4. 🔴 What is Permissions Boundary? → A managed policy attached to a **user or role** that sets the **maximum permissions it can ever have**. Effective permissions = **identity policy ∩ boundary**.

    Ans: Even if a role's own policy says `s3:*`, if the boundary only allows `s3:GetObject`, then only GetObject works. It's like an SCP, but for one identity instead of a whole account.

5. 🔴 What are the use cases of Permissions Boundary? → **Safe delegation**: let developers **create their own roles** without letting them **escalate privileges**.

    Ans: The classic case: developers need to create IAM roles for their Lambdas or pods, but we don't want them creating an admin role. We let them create roles only if they attach our boundary, by adding a condition on `iam:PermissionsBoundary` to their `iam:CreateRole` permission, and we deny them changing or removing the boundary. Every role they make is then capped. Other uses: limiting what CI pipelines can create, and capping contractors' access.

    ```json
    { "Effect": "Allow", "Action": ["iam:CreateRole","iam:AttachRolePolicy"], "Resource": "*",
      "Condition": { "StringEquals": { "iam:PermissionsBoundary": "arn:aws:iam::111122223333:policy/DevBoundary" } } }
    ```

6. 🟡🔥 Have you worked in a Multi-Account AWS environment? → Yes. Describe the **account layout** (management, security/log archive, shared services/network, dev/stage/prod per workload), **SSO access** and **cross-account roles**.

    Ans: Sample answer: "Yes. We had about 15 accounts under AWS Organizations. The management account only handled billing and Organizations. A security account ran GuardDuty and Security Hub as the delegated admin, and a log-archive account received CloudTrail and Config logs from every account. A network account owned the Transit Gateway and shared subnets through RAM. Each product had separate dev, stage and prod accounts. People logged in through IAM Identity Center with permission sets tied to their Azure AD groups. CI deployed into each account by assuming a deploy role through OIDC, and Terraform ran with a separate provider alias for each account."

7. 🟡🔥 What is AWS Organizations? → A service to **centrally manage many AWS accounts**: **OUs**, **consolidated billing**, **SCPs**, and **organization-wide services** (CloudTrail, GuardDuty, backup policies).

    Ans: Accounts are grouped into a tree of organizational units, for example Security, Infrastructure, Workloads/Prod and Workloads/Dev. Billing is combined, so volume discounts and Savings Plans are shared. Policies apply by OU: SCPs, tag policies, backup policies. Many security services can be turned on for every account at once with a delegated admin account. New accounts can be created by API, which makes an "account vending" process possible.

8. 🟡 What is AWS Control Tower? → A service built **on top of Organizations** that sets up a **landing zone**: log-archive and audit accounts, **guardrails (controls)**, **Account Factory** and **SSO**, all following best practice.

    Ans: Control Tower automates the multi-account setup. It creates the management, log-archive and audit accounts, enables CloudTrail and Config everywhere, sets up IAM Identity Center, and applies controls. Preventive controls are SCPs, detective controls are Config rules, and proactive controls are CloudFormation hooks. Account Factory (or AFT, Account Factory for Terraform) creates new accounts that already follow the baseline, and a dashboard shows compliance. It's the quickest way to start a well-governed organization.

9. 🟡 How do you create Private DNS in AWS? → Create a **Route 53 private hosted zone**, **associate it with the VPC(s)**, enable **DNS hostnames and DNS support** on the VPC, then add records.

    Ans: Steps: make sure the VPC has `enableDnsSupport` and `enableDnsHostnames` on, create a private hosted zone such as `internal.company.com` associated with the VPC, and add records like `db.internal.company.com` as a CNAME to the RDS endpoint. For other VPCs or accounts, associate the zone with them too (cross-account needs an authorization step). For on-prem names, use Route 53 Resolver inbound and outbound endpoints with forwarding rules.

    ```hcl
    resource "aws_route53_zone" "internal" {
      name = "internal.company.com"
      vpc { vpc_id = aws_vpc.main.id }
    }
    resource "aws_route53_record" "db" {
      zone_id = aws_route53_zone.internal.zone_id
      name    = "db.internal.company.com"
      type    = "CNAME"
      ttl     = 60
      records = [aws_db_instance.main.address]
    }
    ```

10. 🟡 What is Route53 Private Hosted Zone? → A DNS zone that **only resolves inside the VPCs associated with it**. It's **not visible on the internet**.

    Ans: It's used for internal service names. If a public zone and a private zone have the same name, a query from inside the VPC gets the private answer ("split-horizon DNS"). Resolution happens through the VPC's built-in resolver at the VPC CIDR base address plus two.

11. 🟡🔥 Steps to create a fresh EKS cluster? → **VPC** (private subnets across 3 AZs, subnet tags for load balancers) → **IAM roles** → **control plane** → **node groups or Karpenter** → **add-ons** (VPC CNI, CoreDNS, kube-proxy, EBS CSI) → **access entries** → **platform tools**.

    Ans: (1) A VPC with public and private subnets in 3 AZs, NAT gateways, and the subnet tags `kubernetes.io/role/elb` and `kubernetes.io/role/internal-elb` so load balancers find the right subnets. (2) An IAM role for the cluster and one for the nodes. (3) Create the cluster with a version, the private subnets, endpoint access settings, KMS secrets encryption and control-plane logging. (4) Managed node groups or Karpenter for nodes. (5) Managed add-ons: VPC CNI, CoreDNS, kube-proxy, EBS CSI driver, Pod Identity agent. (6) Grant admin and team access through access entries. (7) Install platform tools (see Q40). All of this is done in Terraform.

12. 🟡🔥 Have you created EKS using Terraform? → Yes, with the **`terraform-aws-modules/eks`** module. Mention **node groups, add-ons, access entries, IRSA/Pod Identity** and **separate state** for cluster and add-ons.

    ```hcl
    module "eks" {
      source          = "terraform-aws-modules/eks/aws"
      version         = "~> 20.0"
      cluster_name    = "prod-eks"
      cluster_version = "1.31"
      vpc_id          = module.vpc.vpc_id
      subnet_ids      = module.vpc.private_subnets
      cluster_endpoint_public_access = false
      enable_cluster_creator_admin_permissions = true
      cluster_addons = {
        coredns = {}, kube-proxy = {}, vpc-cni = {}, aws-ebs-csi-driver = {}, eks-pod-identity-agent = {}
      }
      eks_managed_node_groups = {
        general = { instance_types = ["m6i.large"], min_size = 3, max_size = 10, desired_size = 3 }
      }
    }
    ```

    Ans: I keep the cluster and the in-cluster add-ons (Helm releases) in separate Terraform states, because the Kubernetes and Helm providers need the cluster to exist first, and mixing both in one apply causes ordering problems.

13. 🟡🔥 What issues have you faced while creating an EKS cluster? → Common ones: **nodes not joining** (IAM/aws-auth, no route to the endpoint), **IP exhaustion**, **LB not created** (subnet tags, controller IAM), **kubectl Unauthorized**, **CoreDNS Pending** (no nodes yet).

    Ans: Real examples worth mentioning: (1) Nodes stayed NotReady because private subnets had no NAT or VPC endpoints for ECR, STS and EC2, so they couldn't pull images or register. (2) `kubectl` returned "Unauthorized" because my role wasn't mapped; I fixed it with access entries. (3) Pods got stuck because the VPC CNI used up the subnet's IPs; I fixed it with larger subnets, prefix delegation, or a secondary CIDR (100.64.0.0/16) with custom networking. (4) The AWS Load Balancer Controller didn't create an ALB because subnets were missing the `elb` tags. (5) A Terraform destroy hung on ENIs and security groups left behind by load balancers, so Ingresses must be deleted before the cluster.

14. 🟡 What EKS version are you using? → Give a **currently supported version** (for example **1.30–1.32**) and explain your **upgrade rhythm**. Each version gets about **14 months of standard support**, then paid extended support.

    Ans: Say something like "We run 1.31 and upgrade about twice a year, staying no more than one version behind the latest, to avoid extended-support charges." Be ready to mention what changed in a recent version you upgraded to, for example removed APIs or the move from aws-auth to access entries.

15. 🟡🔥 Difference between Public and Private EKS Cluster? → It's about **API server endpoint access**. **Public** = reachable from the internet (limit it with CIDRs). **Private** = only from inside the VPC or connected networks. **Both** = nodes use private, admins use restricted public.

    Ans: With a public endpoint, kubectl works from anywhere, so restrict `publicAccessCidrs` to the office or VPN IPs. With a private endpoint, the API resolves to private IPs inside the VPC, so kubectl and CI must run inside the VPC, through a VPN, a bastion host or a self-hosted runner. Production usually uses private only, or both with tight CIDRs. Worker nodes in private subnets are a separate question from endpoint access.

16. 🟡🔥 Difference between Gateway Endpoint and Interface Endpoint? → **Gateway** = **S3 and DynamoDB only**, a **route-table entry**, **free**. **Interface** = an **ENI with a private IP** in your subnet (PrivateLink), **most services**, **paid per hour and per GB**, uses **security groups**.

    Ans: A gateway endpoint adds a route in the route table that sends S3 or DynamoDB traffic directly to the service. There's no ENI and no charge, but it only works from inside that VPC, not from on-prem or a peered VPC. An interface endpoint creates network interfaces in the subnets you choose, with private DNS that makes the normal service name resolve to those private IPs. It's reachable over VPN or Direct Connect, is controlled by security groups, and costs money. Always use the gateway type for S3 inside a VPC to avoid NAT costs.

17. 🟡 Types of VPC Endpoints? → **Gateway** (S3, DynamoDB), **Interface** (PrivateLink to AWS or partner services), **Gateway Load Balancer** endpoints (send traffic through firewall appliances). Also **resource and service-network endpoints** (VPC Lattice).

18. 🟡 Which subnet is required for VPC Endpoint? → **Interface** endpoints go in **private subnets**, **one per AZ** for HA. **Gateway** endpoints need no subnet: they attach to **route tables**.

19. 🟡🔥 How can a private EC2 access S3 without internet? → An **S3 gateway endpoint** on the private subnet's route table, plus an **IAM role** on the instance. Optionally a **bucket policy** that only allows that endpoint.

    Ans: The instance has no internet route and no NAT. I add an S3 gateway endpoint and associate it with the private route table, which adds a route to the S3 prefix list. The instance profile role grants the S3 actions it needs. For extra security, the bucket policy denies any access that doesn't come through our endpoint, using `aws:SourceVpce`, and the endpoint policy can allow only our buckets, to stop data being copied out.

    ```hcl
    resource "aws_vpc_endpoint" "s3" {
      vpc_id            = aws_vpc.main.id
      service_name      = "com.amazonaws.us-east-1.s3"
      vpc_endpoint_type = "Gateway"
      route_table_ids   = aws_route_table.private[*].id
    }
    ```

20. 🟡🔥 Difference between Multi-AZ and Read Replica? → **Multi-AZ** = **HA**: a **synchronous** standby, **automatic failover**, **no reads** (classic setup). **Read Replica** = **read scaling**: **asynchronous**, **readable**, can be **cross-region**, **promoted by hand**.

    Ans: A Multi-AZ instance keeps a standby in another AZ, kept up to date synchronously, and fails over automatically in about 60–120 seconds by switching the DNS endpoint. The standby doesn't serve traffic. (Multi-AZ DB clusters, the newer option, have two readable standbys.) Read replicas copy data asynchronously, so they can lag behind. They handle read-heavy queries and reports, can live in another region for disaster recovery, and must be promoted manually. Aurora is different: its replicas share the storage layer, act as both, and fail over automatically.

21. 🟡🔥 How do you enforce mandatory tags in AWS? → **Prevent**: SCPs denying creation without tags (`aws:RequestTag`), **tag policies**, Terraform **`default_tags`** plus policy-as-code. **Detect**: the Config rule **`required-tags`**.

    Ans: Several layers. In Terraform, the provider's `default_tags` puts the standard tags on everything, and Checkov or OPA fails the plan if one is missing. At the organization level, tag policies standardise tag keys and allowed values, and an SCP can deny actions such as `ec2:RunInstances` if the request doesn't include the `CostCenter` tag. AWS Config's `required-tags` rule reports resources without them, and I activate the tags as cost allocation tags so they appear in billing.

    ```hcl
    provider "aws" {
      default_tags { tags = { Owner = "platform", CostCenter = "1234", Environment = "prod" } }
    }
    ```

22. 🟡 How do you identify unused IAM permissions? → **IAM Access Advisor** (last-accessed per service and action), **IAM Access Analyzer unused-access findings**, the **credential report** (unused keys and passwords), and **CloudTrail**-based policy generation.

    Ans: Access Advisor shows when each service, and for some services each action, was last used by a role. Access Analyzer's unused-access analyzer lists unused roles, access keys and permissions across the organization. It can also generate a least-privilege policy from 90 days of CloudTrail activity. I review those findings regularly and remove whatever hasn't been used.

23. 🟡 What is IAM Access Advisor? → A tab on each user, role, group or policy showing **which services were accessed and when**, so you can **remove permissions that are never used**.

24. 🟡🔥 How do you use CloudTrail for auditing? → An **organization trail** to a locked **S3 bucket in the log-archive account** (with **log file validation**), sent to CloudWatch or a SIEM for **alerts**, queried with **Athena / CloudTrail Lake**.

    Ans: CloudTrail records every API call: who made it, from which IP, when, and what was changed. I enable an organization-wide trail covering all regions, writing to a bucket in a separate log-archive account with Object Lock and KMS encryption, plus log file validation so tampering can be detected. Logs go to CloudWatch Logs or the SIEM, with alerts for root login, IAM policy changes, security group changes or CloudTrail being stopped. For investigations I query them with Athena or CloudTrail Lake.

    ```sql
    SELECT eventtime, useridentity.arn, eventname, sourceipaddress
    FROM cloudtrail_logs
    WHERE eventname IN ('AuthorizeSecurityGroupIngress','DeleteBucket')
      AND eventtime > '2026-12-01'
    ORDER BY eventtime DESC;
    ```

25. 🟡🔥 What are S3 Storage Classes? → **Standard**, **Intelligent-Tiering**, **Standard-IA**, **One Zone-IA**, **Glacier Instant Retrieval**, **Glacier Flexible Retrieval**, **Glacier Deep Archive**, **Express One Zone**.

    Ans: Standard is for frequently accessed data. Intelligent-Tiering moves objects between tiers automatically based on access, which is a good default when access patterns are unknown. Standard-IA costs less to store but charges per GB retrieved, with a 30-day minimum. One Zone-IA is cheaper still but lives in one AZ only. Glacier Instant Retrieval is archive pricing with millisecond access. Flexible Retrieval takes minutes to hours to restore. Deep Archive is the cheapest, with restores in about 12 hours, for compliance data kept for years. Express One Zone is very low latency for high-performance workloads.

26. 🟡🔥 What is the purpose of S3 Lifecycle Policy? → **Automatically move objects to cheaper classes** and **delete them** after a set time, including **old versions** and **incomplete multipart uploads**.

    ```json
    { "Rules": [{ "ID": "logs", "Status": "Enabled", "Filter": { "Prefix": "logs/" },
      "Transitions": [{ "Days": 30, "StorageClass": "STANDARD_IA" }, { "Days": 90, "StorageClass": "GLACIER" }],
      "Expiration": { "Days": 365 },
      "NoncurrentVersionExpiration": { "NoncurrentDays": 30 },
      "AbortIncompleteMultipartUpload": { "DaysAfterInitiation": 7 } }] }
    ```

    Example: logs stay in Standard for 30 days, IA until day 90, Glacier until one year, then they're deleted. In a versioned bucket, deleting old versions is what really saves money.

27. 🟡🔥 How do you enforce HTTPS for S3? → A **bucket policy that denies any request where `aws:SecureTransport` is false**.

    ```json
    { "Sid": "DenyInsecure", "Effect": "Deny", "Principal": "*", "Action": "s3:*",
      "Resource": ["arn:aws:s3:::my-bucket", "arn:aws:s3:::my-bucket/*"],
      "Condition": { "Bool": { "aws:SecureTransport": "false" } } }
    ```

    Ans: You can also require a minimum TLS version with the `s3:TlsVersion` condition. For public websites, put CloudFront in front with "redirect HTTP to HTTPS", and keep the bucket private using Origin Access Control.

28. 🟡 What routing actions are available in ALB? → Actions: **forward** (to one or **weighted** target groups), **redirect**, **fixed-response**, **authenticate-oidc / authenticate-cognito**. Conditions: **host, path, header, method, query string, source IP**.

    Ans: Listener rules are checked in priority order. For example, `/api/*` forwards to the API target group, `admin.example.com` first authenticates through OIDC and then forwards, HTTP redirects to HTTPS, and `/health` returns a fixed 200 response. Weighted forwarding (90/10 between two target groups) is useful for canary or blue/green releases.

29. 🟡 What is Sticky Session? → The load balancer **sends a client to the same target every time**, using a **cookie** (an LB-generated or application cookie) for a set duration.

    Ans: It's needed when an app keeps session data in memory on one server. The downside is uneven load, and sessions are lost when that target dies. A better design is stateless apps with sessions stored in Redis or DynamoDB, so stickiness isn't needed. NLB can also be sticky, based on the client's source IP.

30. 🟡🔥 What are Route53 Routing Policies? → **Simple**, **Weighted**, **Latency**, **Failover**, **Geolocation**, **Geoproximity**, **Multivalue answer**, **IP-based**.

    Ans: Simple returns one record. Weighted splits traffic by percentage (canary releases, migrations). Latency sends users to the region with the lowest latency for them. Failover goes to the primary while its health check passes, otherwise to the secondary (active-passive DR). Geolocation answers by the user's country or continent (compliance, localisation). Geoproximity routes by distance and can shift traffic using a bias. Multivalue returns up to 8 healthy IPs. IP-based routes by the client's IP range. Health checks can be attached to most of them.

### 🔹 2. Kubernetes / EKS

### 🔹 2. Kubernetes / EKS

31. 🟡🔥 Difference between Job and Deployment? → A **Job** runs pods **until they finish successfully**, then stops. A **Deployment** keeps pods **running forever** and replaces them if they die.

    Ans: A Deployment is for long-running services such as an API: it keeps N replicas alive and supports rolling updates. A Job is for work that ends: it runs a pod, retries up to `backoffLimit` times if it fails, and is done when `completions` pods succeed. It can run pods in parallel. A CronJob creates Jobs on a schedule.

    ```yaml
    apiVersion: batch/v1
    kind: Job
    metadata: { name: db-migrate }
    spec:
      backoffLimit: 3
      ttlSecondsAfterFinished: 3600
      template:
        spec:
          restartPolicy: Never
          containers: [{ name: migrate, image: myapp:1.4.0, command: ["./migrate", "up"] }]
    ```

32. 🟡 When would you use a Job instead of Deployment? → For **finite tasks**: **DB migrations**, **batch/ETL**, **backups**, **report generation**, **one-time data fixes**. Use a **CronJob** when it repeats on a schedule.

33. 🟡🔥 Difference between StatefulSet and Deployment? → A StatefulSet gives each pod a **stable name** (`db-0`, `db-1`), its **own persistent volume**, and **ordered start, stop and updates**. A Deployment's pods are **interchangeable** with random names.

    Ans: Databases, Kafka, ZooKeeper and Elasticsearch need each member to keep its identity and data. In a StatefulSet, pod `db-0` always comes back as `db-0` with the same PVC (from `volumeClaimTemplates`) and a stable DNS name through a headless Service (`db-0.db.ns.svc`). Pods start in order and stop in reverse order. A Deployment is for stateless apps where any pod can serve any request.

34. 🟡 Difference between StatefulSet and ApplicationSet? → Completely different things. A **StatefulSet** is a **Kubernetes workload** for stateful pods. An **ApplicationSet** is an **ArgoCD resource** that **generates many ArgoCD Applications** from a template (per cluster, per environment, per folder).

    Ans: This is a trick question that checks whether you know both tools. An ApplicationSet uses generators (list, cluster, Git directory, matrix) to create, for example, one Application for every cluster registered in ArgoCD, so a new cluster automatically gets all the platform add-ons.

    ```yaml
    apiVersion: argoproj.io/v1alpha1
    kind: ApplicationSet
    metadata: { name: platform-addons }
    spec:
      generators: [{ clusters: {} }]
      template:
        metadata: { name: '{{name}}-addons' }
        spec:
          project: default
          source: { repoURL: https://github.com/org/platform, path: addons, targetRevision: main }
          destination: { server: '{{server}}', namespace: kube-system }
    ```

35. 🟡🔥 Difference between ReplicaSet and Deployment? → A **ReplicaSet** keeps **N identical pods running**. A **Deployment manages ReplicaSets**: it adds **rolling updates, rollback and revision history**. You create Deployments, not ReplicaSets. See **COGNIZANT Q6**.

36. 🟡🔥 What is kube-proxy? → A component on **every node** that implements **Services**: it watches Services and EndpointSlices and programs **iptables or IPVS rules** that send ClusterIP traffic to pod IPs.

    Ans: When a pod calls a Service's ClusterIP, nothing actually listens on that IP. kube-proxy's rules on the node rewrite the destination to one of the backing pods, chosen at random (iptables) or by an algorithm (IPVS). If kube-proxy is broken on a node, Services stop working from that node. Some CNIs, such as Cilium with eBPF, can replace kube-proxy entirely.

37. 🔴🔥 How do you upgrade an EKS cluster? → **Check** (removed APIs, add-on compatibility, upgrade insights) → **upgrade the control plane one minor version at a time** → **managed add-ons** → **nodes** (rolling, respecting PDBs) → **verify**. Rehearse in a **lower environment** first.

    Ans: Before: read the release notes, run EKS Upgrade Insights and a tool like `pluto` or `kubent` to find manifests using removed APIs, and check that the controllers I run (ALB controller, Karpenter, cert-manager and so on) support the new version. Then upgrade the control plane by one minor version; EKS does this without downtime for the API. Next, update the managed add-ons (VPC CNI, CoreDNS, kube-proxy, EBS CSI) to versions matching the new cluster version. Then the nodes: managed node groups do a rolling replacement that respects PodDisruptionBudgets, and Karpenter replaces nodes as the AMI changes. Afterwards I check that all nodes are Ready, pods are healthy and the smoke tests pass. Everything happens in dev and stage first, all through Terraform.

    ```bash
    kubent                                   # find deprecated or removed APIs
    aws eks update-cluster-version --name prod-eks --kubernetes-version 1.32
    aws eks update-addon --cluster-name prod-eks --addon-name vpc-cni --addon-version <compatible>
    ```

38. 🟡🔥 How do you troubleshoot unhealthy Kubernetes nodes? → Same as **HCL TECH Q17**.

39. 🔴🔥 What critical production issues have you faced in EKS? → Have **2–3 STAR stories** ready: **IP exhaustion**, **CoreDNS overload / ndots latency**, **nodes evicting pods under disk pressure**, **an ALB losing targets during deploys**, **expired certs or a mistake in aws-auth**.

    Ans: Example: "During a traffic peak, new pods stayed in ContainerCreating with 'failed to assign an IP address'. The VPC CNI had used up the /24 subnets, because each node reserves extra IPs (warm pool). As an immediate fix, I set `WARM_IP_TARGET` to free reserved IPs. The permanent fix was adding a secondary CIDR from 100.64.0.0/16 with custom networking and enabling prefix delegation. I added an alert on available subnet IPs." Other strong stories: a 502 spike during every rollout, fixed with a preStop sleep and deregistration delay; DNS timeouts, fixed with NodeLocal DNSCache and lowering `ndots`.

40. 🟡🔥 What additional components do you install after EKS provisioning? → **AWS Load Balancer Controller**, **Karpenter/Cluster Autoscaler**, **EBS/EFS CSI**, **metrics-server**, **ExternalDNS**, **cert-manager**, **External Secrets**, **Prometheus/Grafana or ADOT**, **Fluent Bit**, **ArgoCD**, **Kyverno**.

    Ans: Grouped by purpose: traffic (ALB controller, ExternalDNS, cert-manager, maybe an ingress controller), scaling (Karpenter, metrics-server for HPA, KEDA), storage (EBS CSI with gp3 as the default StorageClass), secrets (External Secrets Operator), observability (kube-prometheus-stack, Fluent Bit to CloudWatch or Loki, OpenTelemetry), delivery (ArgoCD), policy and security (Kyverno or Gatekeeper, plus Falco or GuardDuty runtime monitoring). Each gets IAM access through IRSA or Pod Identity, and ArgoCD installs them all through an ApplicationSet (Q34).

41. 🟡🔥 Explain CrashLoopBackOff. → The container **starts and keeps exiting**, and kubelet **restarts it with increasing delays** (up to 5 minutes). See **WALMART Q3** and **COGNIZANT Q5**.

42. 🟡🔥 Explain ImagePullBackOff. → kubelet **can't pull the image** (wrong name or tag, no registry access, no pull secret or IAM permission, rate limit), so it **retries with backoff**. See **TECH MAHINDRA Q4**.

43. 🟡🔥 Explain Pod Pending. → The pod is accepted but **not scheduled** yet: **not enough CPU or memory**, **taints or affinity rules don't match**, **PVC not bound**, or the **node limit on pods/IPs** is reached. `kubectl describe pod` shows the reason in **Events**. See **COGNIZANT Q5**.

### 🔹 3. Jenkins / CI-CD

44. 🔴🔥 Jenkins Master is slow. How do you troubleshoot? → Check **host resources** and **JVM heap/GC**, **builds running on the controller**, **too many jobs or too much build history**, **plugins**, the **disk**, and **thread dumps**.

    Ans: First the host: CPU, memory and disk I/O, and whether `JENKINS_HOME` is nearly full. Then the JVM: is the heap close to its maximum, with long garbage-collection pauses? I check GC logs and the `/monitoring` page from the Monitoring plugin. A common cause is builds running on the controller itself, so I set its executors to 0 and run everything on agents. Others: thousands of old builds (add "discard old builds" rules), heavy or outdated plugins, and large archived artifacts (move them to S3 or Nexus). Thread dumps from `/threadDump` show what's stuck. Long-term: right-size the heap (`-Xmx`, G1GC), use ephemeral Kubernetes agents, and split into several controllers if one serves too many teams.

45. 🟡🔥 How do you execute stages in parallel? → Put a **`parallel`** block inside a stage in a declarative pipeline, and use **`failFast true`** to stop the others when one fails. For many combinations, use a **`matrix`**.

    ```groovy
    stage('Tests') {
      failFast true
      parallel {
        stage('Unit')        { steps { sh 'make unit' } }
        stage('Integration') { agent { label 'docker' }; steps { sh 'make integration' } }
        stage('Lint')        { steps { sh 'make lint' } }
      }
    }
    ```

46. 🟡🔥 How do you integrate GitHub with Jenkins? → Install the **GitHub Branch Source plugin**, authenticate with a **GitHub App** (preferred) or a token, create a **multibranch or organization job**, and add a **webhook** to `https://jenkins/github-webhook/`. Builds **report status back** on PRs.

    Ans: The GitHub App approach gives higher API limits and finer permissions than a personal token. Jenkins scans the repo, creates a job for each branch and PR that contains a Jenkinsfile, and the webhook triggers builds immediately on push or PR, so there's no polling. Commit statuses appear on the PR, and branch protection can require them to pass before merging.

47. 🟡 How do you manually trigger a Jenkins build? → **Build Now** in the UI, the **REST API** (`POST /job/<name>/build` with a user API token), the **CLI** (`jenkins-cli.jar build`), or another job with the **`build`** step.

    ```bash
    curl -X POST -u admin:$API_TOKEN "https://jenkins.example.com/job/myapp/buildWithParameters?ENV=staging"
    ```

48. 🟡 Difference between Build Now and Build with Parameters? → **Build Now** runs with **default values**. If a job **defines parameters**, the button becomes **Build with Parameters** and shows a **form** to enter values (environment, version, flags).

    ```groovy
    parameters {
      choice(name: 'ENV', choices: ['dev','staging','prod'])
      string(name: 'VERSION', defaultValue: 'latest')
      booleanParam(name: 'RUN_TESTS', defaultValue: true)
    }
    ```

    Ans: Note: the first run of a declarative pipeline only registers its parameters. The button changes to "Build with Parameters" from the second run.

49. 🟡 What plugin is used for Multi-Branch Pipeline? → The **Pipeline: Multibranch** plugin (`workflow-multibranch`), plus a **branch source** plugin: **GitHub Branch Source**, Bitbucket Branch Source or Git.

50. 🟡🔥 Explain your complete CI/CD pipeline. → Same as **JUNIPER Q8**. Use a **GitOps** example: CI builds and pushes the image and updates the manifest repo, then ArgoCD deploys.

51. 🟡🔥 How do you ensure the correct Docker image tag gets deployed? → **Immutable tags** (git SHA or SemVer, **never `latest`**), **ECR tag immutability**, ideally **deploy by digest**, and the **same artifact promoted** through every environment.

    Ans: CI tags each image with the commit SHA, for example `myapp:3f9c2ab`, and the ECR repository has tag immutability on, so a tag can never be overwritten. The pipeline writes that exact tag, or better the `sha256` digest, into the manifests. The same image moves from dev to prod; we never rebuild it per environment. Signature verification at admission (see **PAYPAL Q9**) guarantees the running image is the one CI built.

52. 🟡🔥 How do you dynamically update deployment.yaml from Jenkins? → **GitOps**: Jenkins runs **`kustomize edit set image`** or **`yq`** (or updates a **Helm values** file) in the **manifest repo**, commits and pushes, then ArgoCD syncs. **Not** `sed` plus `kubectl apply` in production.

    ```groovy
    stage('Update manifest') {
      steps {
        withCredentials([string(credentialsId: 'gh-token', variable: 'GH')]) {
          sh '''
            git clone https://x-access-token:$GH@github.com/org/k8s-manifests.git && cd k8s-manifests/apps/orders/overlays/prod
            kustomize edit set image orders=123456789012.dkr.ecr.us-east-1.amazonaws.com/orders:${GIT_COMMIT}
            git commit -am "orders: deploy ${GIT_COMMIT}" && git push
          '''
        }
      }
    }
    ```

    Ans: Another option is ArgoCD Image Updater, which watches the registry and updates Git automatically. For a simple non-GitOps setup, `kubectl set image deployment/orders orders=...:${TAG}` works, but then Git doesn't show what's actually running.

53. 🟡 What AWS services do you use in CI/CD? → **ECR** (images), **S3** (artifacts, state), **IAM/STS with OIDC** (credentials), **Secrets Manager/SSM**, **EKS/ECS**, **CodeBuild/CodePipeline/CodeDeploy** (if AWS-native), **CloudWatch**, **SNS** (notifications).

### 🔹 4. SonarQube & Security

54. 🟡🔥 What metrics do you monitor in SonarQube? → **Bugs (reliability)**, **vulnerabilities and security hotspots**, **code smells (maintainability)**, **coverage**, **duplications**, and above all **new-code** metrics.

    Ans: SonarQube rates reliability, security and maintainability from A to E. I focus on new code: is coverage on changed lines above 80%, and were any new bugs or vulnerabilities added? Old technical debt is tracked but doesn't block releases, otherwise teams can never pass. Hotspots must be reviewed by a person.

55. 🟡🔥 Difference between Quality Gate and Quality Profile? → A **Quality Profile** = **which rules** are used to analyse the code (per language). A **Quality Gate** = **pass/fail conditions** on the results (for example coverage ≥ 80% on new code).

    Ans: The profile decides what counts as an issue. The gate decides whether the build passes based on the metrics. You can change one without the other.

56. 🟡 How do you design a Quality Gate? → Conditions **on new code**: **0 new bugs and vulnerabilities**, **hotspots reviewed**, **coverage ≥ 80%**, **duplication ≤ 3%**, maintainability rating A. Start **lenient** and tighten over time.

    Ans: SonarQube's built-in "Sonar way" gate is a good start because it only looks at new code ("clean as you code"). Gating on overall code would block every legacy project. Agree on the thresholds with the teams, enable the gate as a warning first, then make it blocking.

57. 🟡 How do you publish code coverage to SonarQube? → Run tests with a **coverage tool** (JaCoCo, coverage.py, Jest/lcov) that **writes a report**, then **point the scanner at it** with a property.

    ```bash
    mvn clean verify sonar:sonar -Dsonar.coverage.jacoco.xmlReportPaths=target/site/jacoco/jacoco.xml
    # Python: pytest --cov --cov-report=xml && sonar-scanner -Dsonar.python.coverage.reportPaths=coverage.xml
    # JS:     jest --coverage && sonar-scanner -Dsonar.javascript.lcov.reportPaths=coverage/lcov.info
    ```

    Ans: If coverage shows 0%, the report path is usually wrong or the report was generated after the scan.

58. 🟡🔥 What happens when Quality Gate fails? → With **`waitForQualityGate abortPipeline: true`**, the **pipeline fails** and the **PR can't be merged**. The developer fixes the issues, or a **documented exception** is approved.

    ```groovy
    stage('SonarQube') { steps { withSonarQubeEnv('sonar') { sh 'mvn sonar:sonar' } } }
    stage('Quality Gate') { steps { timeout(time: 10, unit: 'MINUTES') { waitForQualityGate abortPipeline: true } } }
    ```

    Ans: The SonarQube server notifies Jenkins through a webhook when analysis finishes. Without that webhook, `waitForQualityGate` waits until the timeout.

59. 🟡 Have you worked with image scanning tools? → Yes: **Trivy** in CI, **ECR scanning (Inspector)** in the registry, and optionally **Snyk or Grype**. Scan **in CI to block** and **continuously in the registry** for newly published CVEs.

60. 🟡🔥 Have you used Trivy? → Yes. It scans **images, filesystems, IaC, Kubernetes clusters and SBOMs**. In CI, use **`--exit-code 1 --severity CRITICAL,HIGH --ignore-unfixed`**.

    ```bash
    trivy image --severity CRITICAL,HIGH --ignore-unfixed --exit-code 1 myapp:1.4.0
    trivy config ./terraform        # IaC misconfigurations
    trivy fs --scanners vuln,secret .
    ```

    Ans: `--ignore-unfixed` skips CVEs that have no fix available, so builds don't fail on things nobody can act on. Accepted risks go in `.trivyignore` with a reason and an expiry date.

61. 🟡 What vulnerabilities have you found in Docker images? → Give real examples: **outdated OS packages** (openssl, glibc, zlib), **vulnerable libraries** (log4j, old Jackson, Spring), **secrets left in layers**, **running as root**, **unneeded tools** (curl, a shell, a package manager).

    Example: "Trivy flagged a critical CVE in openssl from an old Debian base image and a high one in jackson-databind. We moved to a newer slim base image, upgraded the library, and the next scan was clean."

62. 🟡🔥 How do you fix Docker image vulnerabilities? → **Update the base image**, **upgrade the vulnerable libraries**, **use multi-stage builds** so build tools aren't in the final image, use **minimal/distroless** bases, **rebuild regularly**, **run as non-root**.

    Ans: Most OS CVEs disappear by rebuilding on the latest patched base image, so I schedule weekly rebuilds and use Renovate or Dependabot for base images and libraries. Library CVEs are fixed by bumping the dependency version. Multi-stage builds mean compilers and package managers never reach the final image, and distroless or Alpine bases have far fewer packages to be vulnerable. Then I rescan to confirm.

63. 🟡🔥 How do you select a secure Docker base image? → An **official or verified publisher**, **minimal** (distroless, alpine, slim, Chainguard), **actively maintained**, **pinned version (or digest)**, **few CVEs** when scanned, and a **non-root user**.

    Ans: I prefer distroless or Chainguard images for production: no shell and no package manager, so a small attack surface. I pin a specific version tag or digest, not `latest`, so builds are reproducible, and let Renovate bump it. Alpine is small but uses musl, which sometimes causes compatibility issues, so `-slim` Debian images are a safe middle ground. I scan candidate images and compare CVE counts before choosing.

    ```dockerfile
    FROM gcr.io/distroless/java21-debian12:nonroot
    ```

### 🔹 5. Terraform

64. 🟡🔥 How does Terraform work? → **Write HCL** → **`init`** (download providers, set up the backend) → **`plan`** (compare the **config with the state and the real resources**, build a **dependency graph**, show the diff) → **`apply`** (call the provider **APIs** and **update the state**).

    Ans: Terraform is declarative: you describe the end result and it works out the steps. Providers are plugins that translate resources into API calls (AWS, Kubernetes, GitHub and so on). The state file maps each resource in the code to a real object ID. During plan, Terraform refreshes the real objects, compares them with the code, and shows what it will create, change or destroy. Apply performs those changes, in parallel where the dependency graph allows, and saves the new state.

65. 🟡🔥 Difference between Local State and Remote State? → **Local** = a `terraform.tfstate` file **on one machine**: no sharing, no locking, easily lost. **Remote** = stored in **S3, Terraform Cloud and similar**: **shared, locked, versioned, encrypted**. Use remote for any team.

    Ans: State often contains secrets in plain text and is the only link between the code and the real infrastructure, so it shouldn't live on a laptop. Remote state lets CI and teammates use the same state, prevents two applies at the same time, and keeps versions so a bad state can be recovered. It also allows `terraform_remote_state` reads from other stacks.

66. 🟡🔥 Why use S3 + DynamoDB backend? → **S3** stores the state (**versioned, encrypted, durable**), **DynamoDB** provides the **lock**. Since **Terraform 1.10**, S3 has **native locking (`use_lockfile = true`)**, so **DynamoDB is no longer needed**.

    ```hcl
    terraform {
      backend "s3" {
        bucket       = "acme-tf-state"
        key          = "prod/network/terraform.tfstate"
        region       = "us-east-1"
        encrypt      = true
        use_lockfile = true          # S3 native locking (TF >= 1.10)
        # dynamodb_table = "tf-locks"  # older approach (deprecated)
      }
    }
    ```

    Ans: Mentioning the newer S3 native locking shows you're up to date. Bucket versioning is what lets you recover a corrupted state.

67. 🟡🔥 What is Terraform State Locking? → A **lock taken on the state** during operations that write to it (plan/apply), so **only one run changes it at a time**. This **prevents corruption** from two simultaneous applies.

68. 🟡 Have you faced state lock conflicts? → Yes. Typically a **CI job was cancelled or crashed** mid-apply, or **two pipelines ran at once**. Terraform shows **"Error acquiring the state lock"** with the **lock ID, who holds it and when**.

69. 🟡🔥 How did you resolve Terraform lock issues? → **Confirm nobody is still running** (check the lock info and CI), then **`terraform force-unlock <LOCK_ID>`**. Prevent it with **CI concurrency limits** and **not killing applies**.

    ```bash
    terraform force-unlock 9d1c6b2e-8a4f-4b0e-9f0e-2c7a1d3b4e5f
    ```

    Ans: Never force-unlock while another apply is really running, or both will write to the state. After a crashed apply, run `plan` to see what was partly created. In CI, set `concurrency` per stack so runs queue instead of colliding. See **VISA Q10**.

70. 🟡 What modules have you used? → **Registry modules**: `terraform-aws-modules/vpc`, `eks`, `rds`, `iam`, `s3-bucket`, `security-group`. **In-house wrapper modules** that apply company standards. See **WALMART Q11**.

71. 🟡🔥 Difference between count and for_each? → **count** = **N copies indexed by number** (`[0]`, `[1]`); removing a middle item **shifts the indexes and recreates resources**. **for_each** = **keyed by a map or set** (`["web"]`), which stays stable when items are added or removed.

    ```hcl
    resource "aws_iam_user" "c" { count = length(var.names); name = var.names[count.index] }   # fragile
    resource "aws_iam_user" "f" { for_each = toset(var.names); name = each.value }               # stable
    ```

    Ans: Use `count` for "0 or 1" switches (`count = var.enabled ? 1 : 0`) and identical copies. Use `for_each` for any named collection. Removing "bob" from a list of three with `count` makes Terraform rename "carol" to index 1, destroying and recreating her. With `for_each`, only "bob" is removed.

72. 🟡 What is for_each? → A meta-argument that creates **one instance per element of a map or set**, available as **`each.key` / `each.value`**. It works on resources, modules and **dynamic blocks**.

73. 🟡 What arguments are passed to for_each? → A **map** or a **set of strings**. **Lists aren't accepted directly**, so wrap them with **`toset()`** or turn them into a map. Keys must be **known at plan time**.

    ```hcl
    variable "buckets" { default = { logs = "STANDARD_IA", media = "STANDARD" } }
    resource "aws_s3_bucket" "b" {
      for_each = var.buckets
      bucket   = "acme-${each.key}"
      tags     = { class = each.value }
    }
    ```

    Ans: If a key depends on a value only known after apply (for example a generated ID), Terraform errors with "Invalid for_each argument", so build keys from static input.

74. 🟡 What is Terraform branching strategy? → **Trunk-based**: short-lived feature branches → a **PR that runs `plan`** and posts it → review → **merge to main triggers `apply`** (dev automatically, prod after approval). **Avoid long-lived branches per environment**.

    Ans: Branch-per-environment (a dev branch and a prod branch) drifts apart and makes merges painful. Instead, main is the single source of truth, environments are separate folders with their own state and variables, and the pipeline promotes the change. Tools like Atlantis or Terraform Cloud post the plan as a PR comment.

75. 🟡🔥 How do you isolate Dev and Prod environments? → **Separate AWS accounts**, **separate state files** (a folder per environment with its own backend key), **separate CI roles**, **approval gates for prod**, and the **same modules** with different variables. See **COGNIZANT Q13**.

76. 🟡🔥 What are Terraform Workspaces? → **Multiple state files for one configuration**, switched with `terraform workspace select`, with **`terraform.workspace`** available in the code. Good for **short-lived copies** of the same stack. **Not ideal for dev and prod isolation**.

    ```bash
    terraform workspace new feature-x
    terraform workspace select feature-x && terraform apply
    ```

    Ans: All workspaces share the same backend, credentials and code, so it's easy to apply to prod by accident while thinking you're in dev, and you can't give prod different permissions. They work well for temporary per-branch environments. For real environment isolation, use separate directories or stacks and separate accounts. See **TECH MAHINDRA Q12**.

### 🔹 6. Linux & Monitoring

77. 🟡 Difference between $ and # prompt? → **`$`** = a **normal user**, **`#`** = **root**. Seen in documentation as a hint of which commands need sudo.

78. 🟡🔥 What are SELinux modes? → **Enforcing** (policy enforced, denials blocked and logged), **Permissive** (only logged, nothing blocked, useful for debugging), **Disabled**.

    ```bash
    getenforce; sestatus
    setenforce 0                         # permissive until reboot
    # persistent: SELINUX=enforcing in /etc/selinux/config
    ausearch -m avc -ts recent           # see denials
    ```

    Ans: Don't solve SELinux problems by disabling it. Switch to permissive to confirm SELinux is the cause, then fix the file labels (`restorecon`, `semanage fcontext`) or enable the right boolean (`setsebool -P httpd_can_network_connect on`), and switch back to enforcing.

79. 🟡 Which Linux version are you using? → Give a real answer: **Amazon Linux 2023** / **Ubuntu 22.04 or 24.04 LTS** / **RHEL 8 or 9**, and **why** (LTS support, AWS optimisation, company standard). Note that **Amazon Linux 2 support ends in 2026**.

80. 🟡🔥 How do you manage application logs? → Apps **log to stdout** in **JSON** → an agent (**Fluent Bit / CloudWatch agent**) → **central store** (CloudWatch, Loki, OpenSearch) with **retention** and **search**. On VMs, also **logrotate** the local files.

    Ans: In containers, logs go to stdout and the node agent ships them, so nothing is written inside the container. On VMs, apps write files, the agent ships them, and logrotate keeps local disk usage in check. Logs are structured (JSON with a trace ID), sensitive data is masked, retention is set per log group (for example 30 days hot, then archived to S3), and alerts are based on log metrics.

81. 🟡🔥 What is logrotate? → A Linux tool that **rotates, compresses and deletes log files** on a **schedule or size**, so logs **don't fill the disk**. It usually runs **daily** through cron or a systemd timer. Config example in **BIRLASOFT Q2**.

82. 🟡 What is the default logrotate configuration path? → The main file is **`/etc/logrotate.conf`**, and per-app files go in **`/etc/logrotate.d/`**. Rotation state is kept in **`/var/lib/logrotate/status`** (path varies by distro).

83. 🟡 How do you manually rotate logs? → **`logrotate -f /etc/logrotate.d/myapp`** forces a rotation. Use **`-d`** first for a **dry run**.

    ```bash
    logrotate -d /etc/logrotate.d/myapp     # debug: shows what would happen
    logrotate -vf /etc/logrotate.d/myapp    # force rotation now, verbose
    ```

84. 🟡 Which monitoring tools have you used? → For example: **Prometheus + Grafana + Alertmanager**, **CloudWatch** (metrics, logs, alarms, Container Insights), **Zabbix** or **Datadog**, **Loki/ELK** for logs, **PagerDuty** for on-call. Say **what you used each for**.

85. 🟡 What cloud templates are available in Zabbix? → Zabbix includes **cloud templates** that pull data through APIs, for example **AWS EC2, RDS, S3, ELB and ECS by HTTP** (using CloudWatch), **Azure** and **GCP** templates, plus **Kubernetes** templates.

    Ans: These templates use HTTP agent items with IAM credentials or a role to query CloudWatch metrics and discover resources automatically. Without them, you'd install an agent on each instance for OS metrics and use the cloud templates for managed services such as RDS, which have no OS you can reach.

86. 🟡 Difference between Active and Passive Agent? → **Passive**: the **server/proxy polls the agent** (port **10050**). **Active**: the **agent asks the server for its item list and pushes data** to port **10051**. Active works better **behind NAT or firewalls** and **at scale**.

    Ans: With passive checks, the server opens a connection to each agent for each item, so it needs inbound access to every host. With active checks, the agent connects out, collects the data itself and sends it in batches. That's less work for the server and works when hosts can't be reached from outside, so active is preferred for large or cloud fleets. Log monitoring only works with active checks.

### 🔹 7. Production Troubleshooting

87. 🟡🔥 Tell me about a critical issue you resolved. → Tell it as **STAR** with **numbers**: what broke, the **impact**, **how you found the cause**, the **fix**, and **what you changed so it can't happen again**.

    Example: "**Situation**: checkout errors went up to 30% on a Friday evening. **Task**: I was on call. **Action**: dashboards showed 5xx only from pods on newly launched nodes. Logs showed DB connection timeouts. Those nodes were in a new subnet that wasn't allowed in the RDS security group. I added the subnet CIDR, which brought errors back to 0.1% within 5 minutes, then cordoned and drained the affected nodes. **Result**: 25 minutes of impact. Follow-ups: the RDS security group now references the node security group instead of CIDRs, and we added a synthetic check that runs on every new node pool."

88. 🟡🔥 Production application is down. What will you do? → **Acknowledge and communicate** → **check what changed** → **mitigate first** (roll back, fail over, scale) → **find the cause** → **postmortem**. See **COGNIZANT Q16**.

89. 🟡🔥 How do you troubleshoot 404 errors? → A 404 means the **server is reachable but the path isn't found**. Check **URL/path**, **ingress or ALB rules**, **path rewrites**, **app routes and context path**, **host header**, and whether the **right version is deployed**.

    Ans: Find which layer returned the 404 by looking at the response headers and logs: the ALB (no rule matched, default action), the ingress controller (no host or path match, so the default backend answers), or the app itself (route missing). Common causes: an ingress `pathType: Exact` where `Prefix` was needed, a missing rewrite so the app receives `/api/users` instead of `/users`, a wrong Host header, an app with a context path such as `/app`, or an old version without the new endpoint. For S3 or CloudFront, a missing object, or a missing SPA fallback to index.html.

    ```bash
    curl -sv -H "Host: api.example.com" https://<lb-dns>/api/users 2>&1 | grep -E "< HTTP|server:"
    kubectl get ingress -A; kubectl describe ingress api -n prod
    ```

90. 🟡🔥 How do you troubleshoot 502 errors? → A **502** = the **proxy or LB got a bad or no response from the backend**. Check **target health**, whether **the app is listening on the expected port**, **crashes/OOM**, **keep-alive timeout mismatch**, and **pods terminating during a deploy**.

    Ans: First, are any targets healthy? Check ALB target group health and the pods behind the Service (`kubectl get endpoints`). If there are no healthy targets, check the app: is it running, listening on 0.0.0.0 and the correct port, or crashing? If 502s are intermittent: the app's keep-alive timeout is shorter than the ALB's idle timeout (60s), so the app closes connections the ALB still uses; set the app's timeout higher. If 502s happen only during deploys, pods are killed before the LB stops sending them traffic; add a preStop sleep and graceful shutdown. Also check for a TLS or protocol mismatch (ALB talking HTTPS to an HTTP backend). 504 is different: the backend was too slow and the request timed out.

    ```bash
    aws elbv2 describe-target-health --target-group-arn $TG
    kubectl get endpoints orders -n prod
    ```

91. 🟡🔥 How do you troubleshoot high CPU utilization? → Same as **MORGAN STANLEY Q1** (host). For containers, also check **CPU throttling** against the **limits**.

92. 🟡🔥 How do you troubleshoot memory issues? → Same as **NAGARRO Q1** (host) and **PAYPAL Q4** (container OOMKilled). For slow leaks, see **SAP Q15**.

93. 🟡🔥 How do you troubleshoot node failures in EKS? → Same as **HCL TECH Q17**. EKS-specific checks: **EC2 status checks**, the **node group or Karpenter events**, **IP availability**, and the **node IAM role or access entry**.

94. 🟡🔥 How do you troubleshoot failed deployments? → Same as **DELL Q20** (stuck rollout) and **VIRTUSA Q18** (app down after release).

---

## MIXED DEVOPS SET (147 Qs)

### 🔹 1. Linux

1. 🟡🔥 What will you do if CPU and memory utilization are very high on a Linux server? → CPU: **MORGAN STANLEY Q1**. Memory: **NAGARRO Q1**.

2. 🟡🔥 How do you troubleshoot an application that is intermittently crashing? → Find the **exit reason** (exit code, signal, **OOM in `dmesg`**, core dump), **match crash times** with load, cron jobs or deploys, and **add logging or monitoring** until the pattern shows.

    Ans: `journalctl -u app --since "-1d"` and the app logs show what happened just before each crash. The exit code tells a lot: 137 means it was killed (often by the OOM killer, confirmed in `dmesg`), 139 is a segfault, and other codes mean the app exited with an error. Then I compare crash times with traffic peaks, scheduled jobs, log rotation, or a dependency going down. If logs aren't enough, I enable core dumps (`coredumpctl`), increase log verbosity, and set up systemd `Restart=on-failure` so users are protected while I investigate.

    ```bash
    systemctl status app; journalctl -u app -p err --since "-24h"
    dmesg -T | grep -i -E "oom|segfault"
    coredumpctl list
    ```

3. 🟡🔥 What OS-level troubleshooting steps do you perform? → Work top-down: **`uptime`** (load) → **`dmesg`** (kernel errors) → **`vmstat`/`top`** (CPU, memory) → **`iostat`/`df`** (disk) → **`ss`/`ip`** (network) → **`journalctl`** (services).

    Ans: This is the "first 60 seconds" checklist: load average, kernel messages for OOM or hardware errors, CPU and memory pressure and swapping, disk saturation and free space (including inodes with `df -i`), network connections and errors, then failed services. Each step either clears a resource or points to it.

    ```bash
    uptime; dmesg -T | tail; vmstat 1 5; free -m
    iostat -xz 1 3; df -h; df -i
    ss -s; ip -s link
    systemctl --failed; journalctl -p err -b
    ```

4. 🟡🔥 What is LVM? → **Logical Volume Manager**: groups disks into **physical volumes (PV) → volume groups (VG) → logical volumes (LV)**, so you can **resize volumes online**, **span disks** and **take snapshots**.

    Ans: Without LVM, a filesystem is tied to one partition and growing it is painful. With LVM, you add a new disk to the volume group and extend the logical volume and filesystem while the system is running.

    ```bash
    pvcreate /dev/xvdf
    vgextend vg_data /dev/xvdf
    lvextend -r -L +50G /dev/vg_data/lv_app     # -r also resizes the filesystem
    pvs; vgs; lvs
    ```

5. 🔴🔥 How do you convert a vanilla Linux server into a production-ready server? → **Patch**, **users and SSH hardening**, **firewall**, **time sync**, **separate disks/LVM**, **logging and log rotation**, **monitoring agent**, **backups**, **kernel and limits tuning**, **security baseline (CIS)**, all done with **automation** (Ansible or a golden AMI).

    Ans: My checklist: update all packages and enable automatic security updates; create named admin users with sudo, key-only SSH, no root login (see **VISA Q1**); a host firewall allowing only needed ports; chrony for time sync; data and logs on separate volumes (LVM); logrotate and shipping logs centrally; a monitoring agent (node_exporter or CloudWatch agent); backups or snapshots; `ulimit` and sysctl tuning for the app (open files, somaxconn); SELinux enforcing; auditd; and a CIS benchmark scan. I do it all with Ansible or bake it into an AMI with Packer so every server is identical.

6. 🟡 What firewall configurations do you perform? → **Default deny inbound**, allow only **SSH from bastion/VPN** and the **app ports**, allow outbound as needed. Use **`firewalld`/`ufw`/`iptables`** on hosts plus **security groups** in the cloud.

    ```bash
    firewall-cmd --permanent --add-service=https
    firewall-cmd --permanent --add-rich-rule='rule family=ipv4 source address=10.0.0.0/16 service name=ssh accept'
    firewall-cmd --reload
    # Ubuntu: ufw default deny incoming; ufw allow from 10.0.0.0/16 to any port 22; ufw allow 443; ufw enable
    ```

7. 🟡 What Linux commands do you use most frequently? → Group them: **processes** (`ps`, `top`, `kill`), **files** (`find`, `du`, `df`, `grep`, `awk`, `sed`, `tail -f`), **network** (`ss`, `curl`, `dig`, `ip`), **services** (`systemctl`, `journalctl`), **permissions** (`chmod`, `chown`).

8. 🟡🔥 What is the difference between SIGTERM and SIGKILL? → **SIGTERM (15)** asks the process to **stop gracefully**; it can **catch** the signal and clean up. **SIGKILL (9)** **kills it immediately** and **can't be caught**, so there's no cleanup.

    Ans: `kill PID` sends SIGTERM, which lets the app finish requests, close connections and flush data. Use `kill -9` only if it doesn't stop. Kubernetes does the same: SIGTERM, then SIGKILL after `terminationGracePeriodSeconds` (30s by default).

9. 🟡🔥 How do you find the largest file in a directory? → **`du -ah DIR | sort -rh | head`** or **`find DIR -type f -size +500M`**.

    ```bash
    du -ah /var/log | sort -rh | head -10
    find / -xdev -type f -size +500M -exec ls -lh {} \; 2>/dev/null
    ```

10. 🟡🔥 How do you check whether a server is reachable using Python? → Try a **TCP connection with `socket`** (works when ping is blocked) or run **`ping` with `subprocess`**. Full script in Q128.

    ```python
    import socket
    def is_reachable(host, port=22, timeout=3):
        try:
            with socket.create_connection((host, port), timeout=timeout):
                return True
        except OSError:
            return False
    print(is_reachable("10.0.1.15", 22))
    ```

11. 🟡🔥 How do you schedule a backup job every day at 6 PM? → A **cron** entry **`0 18 * * *`** (minute, hour, day, month, weekday), or a **systemd timer**. Log the output and **alert if it fails**.

    ```bash
    crontab -e
    0 18 * * * /opt/scripts/backup.sh >> /var/log/backup.log 2>&1
    ```

    Ans: Check the server's time zone (`timedatectl`), because cron uses local time. A systemd timer with `OnCalendar=*-*-* 18:00:00` and `Persistent=true` also runs a missed job after a reboot. In Kubernetes, use a CronJob with `schedule: "0 18 * * *"` and `timeZone`.

### 🔹 2. Networking

12. 🟡🔥 What is TCP/IP? → The **protocol suite of the internet**, in 4 layers: **link → internet (IP: addressing and routing) → transport (TCP reliable / UDP fast) → application (HTTP, DNS, SSH)**.

    Ans: IP delivers packets between addresses with no guarantees. TCP adds a connection (three-way handshake SYN, SYN-ACK, ACK), ordering, retransmission and flow control. UDP skips all that for speed (DNS, video). It's the practical version of the 7-layer OSI model.

13. 🟡🔥 What is the DNS port number? → **53**: **UDP** for normal queries, **TCP** for large responses and zone transfers. DNS over HTTPS uses 443, DNS over TLS uses 853.

14. 🟡🔥 What is Load Balancing? → **Spreading traffic across several servers** so no single one is overloaded, with **health checks** to **skip failed ones**. It gives **scalability and high availability**.

    Ans: Common algorithms: round robin, least connections, and IP hash for stickiness. See **JUNIPER Q11**.

15. 🟡🔥 Difference between Layer 4 and Layer 7 Load Balancer? → **L4** routes by **IP and port** (TCP/UDP), doesn't read the content, very **fast**. **L7** reads **HTTP**: routes by **host, path, headers**, does **TLS termination**, can rewrite and authenticate.

16. 🟡🔥 Difference between ALB and NLB? → **ALB** = **L7 HTTP/HTTPS**: path and host routing, WAF, OIDC auth. **NLB** = **L4 TCP/UDP/TLS**: **millions of requests per second**, **static/Elastic IPs**, keeps the **client IP**, very low latency.

    Ans: Use ALB for web apps and microservices that need routing rules. Use NLB for non-HTTP protocols, extreme throughput, when clients need a fixed IP to allow-list, or for PrivateLink services. See **BIRLASOFT Q11** and **AWS/EKS Q28**.

17. 🟡🔥 Difference between Ingress and Load Balancer? → A **LoadBalancer Service** = **one cloud LB per service** (L4). An **Ingress** = **one entry point with L7 rules** that routes to **many services** by host or path; it needs an **ingress controller**.

    Ans: Ten services as LoadBalancer type means ten load balancers and ten bills. An Ingress lets one ALB or nginx controller serve all ten, with TLS in one place. See **JUNIPER Q4**.

18. 🟡 How does traffic flow in AWS and Azure? → **AWS**: user → **Route 53** → **CloudFront/WAF** → **ALB** (public subnet) → **targets in private subnets** → DB; outbound through **NAT**. **Azure**: **Azure DNS/Front Door** → **Application Gateway/Load Balancer** → **VNet subnets** (NSGs) → DB; outbound through **NAT Gateway**.

    Ans: Both follow the same idea: public entry points in front, workloads in private subnets, filtered by security groups (AWS) or network security groups (Azure), with managed NAT for outbound. Inside an EKS or AKS cluster, the load balancer forwards to pods through the ingress controller.

19. 🟡🔥 How do nodes communicate in EKS? → With the **VPC CNI**, **pods get real VPC IPs**, so pod-to-pod traffic across nodes is **normal VPC routing**, controlled by **security groups**. Nodes reach the **control plane through cross-account ENIs** in your subnets.

    Ans: There's no overlay network: each pod's IP comes from the subnet, so traffic between nodes just uses the VPC route table. The node security group must allow node-to-node traffic and traffic with the cluster security group. Kubelets talk to the API server through the private endpoint ENIs EKS places in your subnets.

20. 🟡🔥 What is DNS? → The **internet's phone book**: turns **names into IP addresses**. Resolver → **root → TLD (.com) → authoritative server**, with **caching by TTL**. Record types: **A, AAAA, CNAME, MX, TXT, NS**.

    ```bash
    dig +trace example.com
    dig example.com A +short
    ```

21. 🟡 What is Firewall? → A system that **allows or blocks traffic based on rules** (source, destination, port, protocol). **Stateful** firewalls remember connections, so replies are allowed automatically. Examples: **iptables/firewalld, security groups, NACLs, WAF, network firewalls**. See **TECH MAHINDRA Q11** (SG vs NACL).

22. 🟡🔥 What is Network Policy in Kubernetes? → Same as **JUNIPER Q6**.

### 🔹 3. AWS & Azure

23. 🟡🔥 How would you design a highly available application in AWS? → Same as **COGNIZANT Q10**.

24. 🟡🔥 What is RPO and RTO? → Same as **ERICSSON Q11**.

25. 🟡🔥 How would you configure Auto Scaling and Load Balancer? → Same as **BIRLASOFT Q11**.

26. 🟡🔥 What is Multi-AZ deployment? → Running copies **in two or more AZs** so losing one data centre doesn't cause downtime. For RDS, a **synchronous standby with automatic failover**. See **AWS/EKS Q20**.

27. 🟡🔥 What is CloudFront? → AWS's **CDN**: caches content at **edge locations** near users, giving **lower latency**, **less load on the origin**, **TLS**, plus **WAF and Shield** protection. See **MYNTRA Q11**.

28. 🟡🔥 What is AWS WAF? → A **web application firewall** for **CloudFront, ALB, API Gateway**: rules block **SQL injection, XSS, bad bots, IPs and countries**, and **rate-limit** requests. Use **AWS managed rule groups** as a base.

    Ans: You attach a web ACL with rules. AWS managed rule sets cover common attacks (OWASP top 10, known bad inputs, IP reputation). Add rate-based rules (for example 2,000 requests per 5 minutes per IP) and custom rules. New rules start in count mode, to check for false positives before blocking.

29. 🟡🔥 What is IAM Role? → An **identity with permissions** that is **assumed** to get **temporary credentials**: for **EC2, Lambda, pods (IRSA), CI (OIDC) and cross-account access**. See **AWS/EKS Q1**.

30. 🟡🔥 Difference between IAM User and IAM Role? → Same as **VIRTUSA Q11**.

31. 🔴 How do you meet compliance requirements like SOC2, HIPAA, GDPR? → **Map each requirement to controls**, then **automate the controls and the evidence**: encryption, access control, logging, retention, data location, change management. See **VISA Q14**.

    Ans: Each standard has its own focus. SOC 2 is about security, availability and change-management controls being followed consistently. HIPAA requires protecting health data: encryption, access logs, a BAA with AWS and using only HIPAA-eligible services. GDPR is about personal data: storing it in the EU, minimising and deleting it on request, and reporting breaches. In practice: KMS encryption everywhere, SSO with MFA and least privilege, CloudTrail and Config, AWS Config conformance packs, Security Hub standards, approved changes through pipelines, and Audit Manager to collect evidence.

32. 🟡 What AWS services have you worked on? → Group them: **compute** (EC2, EKS, Lambda), **network** (VPC, ALB, Route 53, CloudFront), **storage/DB** (S3, EBS, RDS, DynamoDB), **security** (IAM, KMS, Secrets Manager, WAF), **observability** (CloudWatch, CloudTrail), **CI/CD** (ECR, CodeBuild). Only list what you can **answer follow-up questions** about.

33. 🟡 Difference between AWS and Azure? → The **same concepts with different names**: EC2 ↔ **VM**, VPC ↔ **VNet**, S3 ↔ **Blob Storage**, IAM ↔ **Entra ID + RBAC**, EKS ↔ **AKS**, CloudWatch ↔ **Azure Monitor**, CloudFormation ↔ **ARM/Bicep**. Azure organises resources in **resource groups** and is strong with **Microsoft/AD integration**.

34. 🟡 Difference between EKS and AKS? → **AKS**: **free control-plane tier**, integrated with **Entra ID** and Azure Monitor. **EKS**: **paid control plane per hour**, **VPC CNI with real VPC IPs**, **Karpenter**, IAM through **IRSA/Pod Identity**. Both are **upstream Kubernetes**.

35. 🟡 What is Azure Traffic Manager? → **DNS-based global traffic routing** for Azure (like **Route 53 routing policies**): priority (failover), weighted, performance, geographic. It **doesn't proxy traffic**. **Azure Front Door** is the L7 proxy option.

36. 🟡 What are Azure Data Services? → **Azure SQL Database/Managed Instance**, **Cosmos DB** (multi-model NoSQL), **Azure Database for PostgreSQL/MySQL**, **Synapse** (analytics), **Data Factory** (ETL), **Data Lake Storage**, **Azure Cache for Redis**.

37. 🟡 Azure SQL vs AWS RDS? → **Azure SQL** is **SQL Server only**, more **PaaS** (serverless and Hyperscale tiers, auto-tuning). **RDS** supports **many engines** (PostgreSQL, MySQL, MariaDB, Oracle, SQL Server) plus **Aurora**. Both handle backups, patching and HA.

### 🔹 4. Kubernetes

38. 🔴🔥 Explain Kubernetes Cluster Upgrade process. → Same as **AWS/EKS Q37**.

39. 🟡🔥 What are Kubernetes Services? → A **stable name and virtual IP** in front of a **changing set of pods** (chosen by **label selector**), with **load balancing** across them. See **TECH MAHINDRA Q5**.

40. 🟡🔥 Difference between ClusterIP, NodePort, LoadBalancer, ExternalName? → Same as **TECH MAHINDRA Q5**. **ExternalName** = a **DNS CNAME** to an **external name** (for example an RDS endpoint), with no proxying.

41. 🟡🔥 What is Ingress? → An **L7 routing resource**: **host and path rules + TLS** that route outside traffic to Services, **implemented by an ingress controller**. See Q17 and **JUNIPER Q4**.

42. 🟡 What Ingress Controllers have you used? → **AWS Load Balancer Controller** (provisions ALBs), **ingress-nginx**, **Traefik**, **Istio gateway**. Note: **ingress-nginx is being retired** (end of maintenance March 2026), and **Gateway API** is the successor.

43. 🟡🔥 What is DaemonSet? → Runs **one pod on every (or every selected) node**. Used for **node agents**: log shippers (Fluent Bit), monitoring (node-exporter), CNI, kube-proxy, security agents.

44. 🟡🔥 Difference between Deployment and StatefulSet? → Same as **AWS/EKS Q33**.

45. 🟡 Difference between StatefulSet and DaemonSet? → **StatefulSet** = **N pods with stable identity and storage** (databases). **DaemonSet** = **one pod per node**, wherever nodes are (agents). Different purposes.

46. 🟡🔥 What happens when a Pod crashes? → kubelet **restarts the container** following the **`restartPolicy`** (Always for Deployments), with **increasing delays** (CrashLoopBackOff). If the **node** dies, the **ReplicaSet creates a new pod** on another node.

47. 🟡🔥 How do you troubleshoot a continuously crashing Pod? → Same as **COGNIZANT Q5**.

48. 🟡🔥 What is CrashLoopBackOff? → Same as **AWS/EKS Q41**.

49. 🟡🔥 What is OOMKilled? → The container **went over its memory limit** and the kernel **killed it** (exit code **137**). Fix: **raise the limit** after measuring real usage, or **fix the leak or heap size**. See **PAYPAL Q4**.

50. 🟡🔥 What is HPA? → The **Horizontal Pod Autoscaler**: **changes the replica count** based on **CPU, memory or custom metrics**. It needs **metrics-server** and **resource requests**. See **WALMART Q5** and **MYNTRA Q5**.

51. 🟡 What is VPA? → The **Vertical Pod Autoscaler**: **recommends or sets requests and limits** from real usage. Don't use it on the **same metric as HPA**. Its **recommendation mode** is safest for right-sizing.

52. 🟡🔥 What is Cluster Autoscaler? → **Adds nodes when pods are Pending** for lack of resources, and **removes underused nodes**, by **changing ASG sizes**. **Karpenter** is the faster, more flexible alternative on EKS: it **launches the right instance type directly**.

53. 🟡 What is Priority Class? → It gives pods a **priority number**. When the cluster is full, the scheduler **evicts lower-priority pods** to fit higher ones. Use it so **critical services and system pods** win over batch jobs.

    ```yaml
    apiVersion: scheduling.k8s.io/v1
    kind: PriorityClass
    metadata: { name: critical-api }
    value: 100000
    description: "Customer-facing APIs"
    ```

54. 🟡🔥 What is RBAC? → **Role-Based Access Control**: **Role/ClusterRole** (allowed verbs on resources) + **RoleBinding/ClusterRoleBinding** (who gets them). **Namespace-scoped** vs **cluster-wide**.

    ```yaml
    kind: Role
    apiVersion: rbac.authorization.k8s.io/v1
    metadata: { name: pod-reader, namespace: dev }
    rules: [{ apiGroups: [""], resources: ["pods","pods/log"], verbs: ["get","list","watch"] }]
    ---
    kind: RoleBinding
    apiVersion: rbac.authorization.k8s.io/v1
    metadata: { name: devs-read, namespace: dev }
    subjects: [{ kind: Group, name: developers, apiGroup: rbac.authorization.k8s.io }]
    roleRef: { kind: Role, name: pod-reader, apiGroup: rbac.authorization.k8s.io }
    ```

    Ans: Check access with `kubectl auth can-i delete pods -n dev --as jane`.

55. 🟡🔥 What is Network Policy? → Same as **JUNIPER Q6**.

56. 🔴 What is Service Mesh? → Same as **JUNIPER Q7**.

57. 🔴 Why were you using Istio? → Give **concrete reasons**: **mTLS between services** (compliance), **canary traffic splitting**, **retries and timeouts without code changes**, and **per-service metrics and tracing**. See **CISCO Q6**.

    Example: "Our auditors required encryption between all services. Istio gave us mTLS in STRICT mode without changing 40 services, and we also used its traffic splitting for canary releases."

58. 🟡🔥 How do you deploy a new Kubernetes Cluster? → Same as **AWS/EKS Q11** and **AWS/EKS Q12**.

59. 🟡 What are the prerequisites for setting up a cluster? → **Network** (VPC, subnets across AZs, **enough IPs**, NAT/endpoints), **IAM roles**, **version and add-on choices**, **node sizing**, **access model**, **DNS/certificates**, **IaC and state**, a **monitoring/logging plan**. For kubeadm: **container runtime, swap off, kernel modules, open ports**.

60. 🟡🔥 What is EKS? → AWS's **managed Kubernetes**: AWS runs the **control plane** (API server, etcd) **across 3 AZs**. You manage the **worker nodes** (or use **Fargate / Auto Mode**). Integrated with IAM, VPC and ELB.

61. 🟡 What is ECS? → AWS's **own container orchestrator** (not Kubernetes): **task definitions**, **services**, on **EC2 or Fargate**. Simpler, with a **free control plane** and deep AWS integration.

62. 🟡🔥 Difference between EKS and ECS? → **ECS** = **simpler**, AWS-only, less to learn. **EKS** = **standard Kubernetes**: **portable**, a huge **ecosystem** (Helm, ArgoCD, operators), **more to manage**, paid control plane.

    Ans: Choose ECS for a small team that's all-in on AWS. Choose EKS if you need the Kubernetes ecosystem, multi-cloud portability, or already have Kubernetes skills.

63. 🔴 How do you manage telecom deployments on Kubernetes? → Telecom network functions (CNFs) need **Multus** (several network interfaces), **SR-IOV/DPDK** (fast packet I/O), **CPU pinning and hugepages**, **real-time kernels**, and are deployed with **Helm and operators** following the vendor's specs.

    Ans: Telecom 5G core functions run as containers but have strict performance needs. Pods get extra network interfaces through Multus and SR-IOV for data-plane traffic, guaranteed QoS with the CPU manager's static policy for dedicated cores, hugepages, and NUMA-aware placement through the Topology Manager. Nodes are tuned (often with the Node Tuning or Performance Addon operators on OpenShift). Upgrades use canary rollouts with strict SLA monitoring. Only claim this if you've done it; otherwise explain the concepts honestly.

### 🔹 5. Helm

64. 🟡🔥 How are you using Helm? → To **package apps as charts**, with **values files per environment**, **installing add-ons** (ingress, Prometheus, cert-manager), and **releases deployed by ArgoCD**. See **SAP Q4** and **SAP Q5**.

65. 🟡🔥 What is Helm? → The **package manager for Kubernetes**: a **chart** = templates + default values; a **release** = an installed instance of a chart, with **revision history**, **upgrade and rollback**.

66. 🟡 Difference between Library Chart and Application Chart? → An **application chart** **deploys resources**. A **library chart** (`type: library`) only contains **reusable template helpers**, **can't be installed** on its own, and is used as a **dependency** by many app charts so they stay consistent.

    ```yaml
    # Chart.yaml of an app chart
    dependencies:
      - name: common-lib
        version: 2.x.x
        repository: oci://registry.example.com/charts
    ```

67. 🟡 How do you manage Helm releases? → **Pinned chart versions**, **values in Git per environment**, **`helm diff`** before upgrades, **`--atomic --wait`**, all **run by CI or ArgoCD**, never by hand. Check with `helm list` and `helm history`.

    ```bash
    helm diff upgrade orders ./chart -f values-prod.yaml
    helm upgrade --install orders ./chart -f values-prod.yaml --atomic --wait --timeout 5m
    ```

68. 🟡🔥 How do you rollback Helm deployments? → Same as **SAP Q6**.

### 🔹 6. Jenkins / CI-CD

69. 🟡🔥 What is Jenkins Pipeline? → A **CI/CD workflow defined as code** in a **Jenkinsfile** stored with the app: **stages and steps** that run on agents, **versioned and reviewed** like any code.

70. 🟡🔥 Difference between Declarative and Scripted Pipeline? → **Declarative** = a **fixed structure** (`pipeline { stages {} }`), easier to read, built-in `post`, `when` and `options`. **Scripted** = **plain Groovy** (`node {}`), fully flexible but harder to maintain. Use **declarative**, with `script {}` blocks only where needed.

71. 🟡🔥 What is Jenkins Master-Agent Architecture? → The **controller** schedules jobs, serves the UI and stores config. **Agents** **run the builds** (static VMs or **ephemeral Kubernetes/EC2** agents). Run **0 executors on the controller**. See **AWS/EKS Q44**.

72. 🟡🔥 How do you pass secrets in Jenkins Pipeline? → The **Credentials store** + **`withCredentials`** (masked in logs), or better, fetch them at runtime from **Vault / Secrets Manager**. **Never hard-code or `echo`** secrets. See **VIRTUSA Q16**.

    ```groovy
    withCredentials([usernamePassword(credentialsId: 'nexus', usernameVariable: 'U', passwordVariable: 'P')]) {
      sh 'docker login -u "$U" -p "$P" nexus.example.com'
    }
    ```

73. 🟡🔥 What are Jenkins Shared Libraries? → Same as **TECH MAHINDRA Q8**.

74. 🟡🔥 How do you integrate SonarQube in Jenkins? → Install the **SonarQube Scanner plugin**, configure the **server and token**, use **`withSonarQubeEnv`** to scan, and **`waitForQualityGate`** with a **webhook** from SonarQube back to Jenkins. See **AWS/EKS Q58**.

75. 🟡🔥 How do you implement deployment approvals? → An **`input`** step (with **`submitter`** limited to a group), **GitHub Environments** with required reviewers, or a **PR merge to the GitOps repo**. See **VISA Q5**.

    ```groovy
    stage('Approve prod') {
      steps { timeout(time: 2, unit: 'HOURS') { input message: 'Deploy to prod?', submitter: 'release-managers' } }
    }
    ```

    Ans: Don't hold an agent while waiting: put the `input` outside an agent block (`agent none`) so no executor sits idle.

76. 🟡🔥 How do you design a multi-environment pipeline? → **Build once** → deploy **dev (auto)** → **staging (auto + tests)** → **prod (approval)**, the **same artifact** with **per-environment config**. See **HCL TECH Q9**.

77. 🟡🔥 How do you implement security scans in a pipeline? → Same as **VISA Q12**.

78. 🟡🔥 Explain a complex CI/CD pipeline you designed. → Same as **ERICSSON Q8**. Tell it as a story: **the problem**, **what you designed**, **numbers** (build time 40 → 12 minutes, deploys per day).

79. 🟡🔥 How do you ensure security without slowing delivery? → **Fast checks on every PR** (secrets, SAST on the diff, dependencies), **heavy scans in parallel or nightly**, **block only on critical issues**, **secure defaults in templates**, and **results shown to developers in their PR**.

    Ans: Security becomes slow when everything is serial and blocking. I run quick scanners in parallel with the tests, cache scan databases, only fail builds on critical or high findings that have a fix, and send everything else to a backlog. Golden pipeline templates and base images mean teams get security without effort, and DAST runs against staging without blocking the merge.

### 🔹 7. Terraform

80. 🟡🔥 What is Terraform State File? → A JSON file that **maps your code to real resource IDs** and stores **attributes and dependencies**, so Terraform knows **what exists** and **what to change**. It can **contain secrets**, so keep it **encrypted and remote**.

81. 🟡🔥 How do you manage Terraform State? → Same as **TECH MAHINDRA Q12**.

82. 🔴🔥 What happens if Terraform State File is deleted? → Terraform **forgets the resources** (they **still exist** in AWS). The next plan wants to **create everything again**, causing **duplicates or name conflicts**. Recover from **S3 versioning**, or **`terraform import`** everything back.

    ```bash
    aws s3api list-object-versions --bucket acme-tf-state --prefix prod/terraform.tfstate
    aws s3api get-object --bucket acme-tf-state --key prod/terraform.tfstate --version-id <ID> terraform.tfstate
    terraform state push terraform.tfstate
    ```

    Ans: This is why S3 versioning and deletion protection matter. If there's no backup, write `import` blocks for each resource, then run plan until it shows no changes. See **HASHICORP Q5** and **HASHICORP Q7**.

83. 🟡🔥 Difference between CloudFormation and Terraform? → **CloudFormation** = **AWS only**, **state managed by AWS**, automatic rollback on failure, new AWS features supported on day one. **Terraform** = **multi-cloud and SaaS**, **you manage state**, HCL with modules, **`plan`** shows changes before applying.

84. 🟡🔥 Difference between Resource and Data Source? → A **resource** **creates and manages** infrastructure. A **data source** only **reads** existing information (the latest AMI, an existing VPC) for use in your code.

    ```hcl
    data "aws_ami" "al2023" {
      most_recent = true
      owners      = ["amazon"]
      filter { name = "name", values = ["al2023-ami-*-x86_64"] }
    }
    resource "aws_instance" "web" { ami = data.aws_ami.al2023.id, instance_type = "t3.micro" }
    ```

85. 🟡🔥 What are Terraform Modules? → **Reusable packages** of Terraform code with **inputs (variables) and outputs**: write a VPC once, call it for every environment. See **WALMART Q11**.

86. 🟡 How do you version Terraform Modules? → **Git tags with SemVer** (`v1.4.0`) or a **private registry**, **pinned in the caller** (`?ref=v1.4.0` / `version = "~> 1.4"`), a **CHANGELOG**, and a **major version** for breaking changes.

    ```hcl
    module "vpc" {
      source = "git::https://github.com/org/tf-modules.git//vpc?ref=v1.4.0"
    }
    ```

87. 🟡🔥 What are Terraform best practices? → **Remote state with locking**, **small separate stacks**, **pinned provider and module versions**, **modules for reuse**, **plan in PR, apply from CI**, **fmt/validate/tflint/checkov**, **no secrets in code**, **default tags**, **separate accounts per environment**.

### 🔹 8. Docker

88. 🟡 How do you manage Docker Images? → **Private registry (ECR)** with **immutable tags**, **scan on push**, **lifecycle policies** to remove old images, **SemVer or git SHA tags**, **signing**, and **regular rebuilds** for patches.

    ```json
    { "rules": [{ "rulePriority": 1, "description": "keep last 30",
      "selection": { "tagStatus": "any", "countType": "imageCountMoreThan", "countNumber": 30 },
      "action": { "type": "expire" } }] }
    ```

89. 🟡 Docker Image Lifecycle? → **Dockerfile → build → tag → scan → push to registry → pull → run as a container → patch and rebuild → expire old versions**.

90. 🟡🔥 How do you secure Docker Images? → **Minimal base**, **non-root user**, **no secrets in layers**, **scanning**, **signing**, **pinned versions**, **read-only filesystem and dropped capabilities** at runtime. See **AWS/EKS Q62** and **AWS/EKS Q63**.

91. 🟡🔥 How do you optimize Docker Images? → Same as **COGNIZANT Q3**.

### 🔹 9. Monitoring & Observability

92. 🟡 Have you created dashboards from scratch? → Yes: describe the **layout** (**golden signals at the top**, then **resources**, then **dependencies**), **variables** for environment and service, and **dashboards stored as code** (JSON in Git or Grafana provisioning).

93. 🟡🔥 How do you monitor APIs proactively? → **Synthetic checks** (CloudWatch Synthetics, Blackbox exporter) from **several regions**, **SLO alerts** on real traffic, **certificate expiry** checks, and **contract tests**, so problems show up **before users complain**.

    ```yaml
    # Prometheus blackbox probe target
    - job_name: api-probe
      metrics_path: /probe
      params: { module: [http_2xx] }
      static_configs: [{ targets: ["https://api.example.com/health"] }]
    ```

94. 🟡🔥 What alerts do you configure? → **Symptom-based pages** (SLO burn, error rate, latency), **saturation warnings** (disk 80%, memory, connection pools), **certificate expiry**, **node and pod health**, **backup failures**. Each one has a **runbook**. See **PAYPAL Q14**.

95. 🟡🔥 How do you monitor Kubernetes? → **kube-prometheus-stack** (Prometheus, Alertmanager, Grafana, **kube-state-metrics**, **node-exporter**), **Fluent Bit** for logs, **Container Insights** on EKS. Watch **node pressure, pod restarts, pending pods, HPA limits, API server latency**.

96. 🟡 What observability tools have you used? → List them **by signal**: metrics (Prometheus, CloudWatch), logs (Loki, ELK, CloudWatch Logs), traces (Jaeger, Tempo, X-Ray), APM (New Relic, Datadog), alerting (Alertmanager, PagerDuty).

97. 🟡 Experience with Grafana? → **Dashboards** with variables, **multiple data sources** (Prometheus, Loki, CloudWatch), **Grafana alerting**, and **provisioning dashboards as code**.

98. 🟡🔥 Experience with Prometheus? → **Pull-based** scraping, **ServiceMonitors**, **PromQL**, **recording and alert rules**, **Alertmanager** routing, plus **Thanos or Mimir** for long-term storage. See **ERICSSON Q14**.

    ```promql
    sum(rate(http_requests_total{code=~"5.."}[5m])) / sum(rate(http_requests_total[5m]))
    histogram_quantile(0.99, sum by (le) (rate(http_request_duration_seconds_bucket[5m])))
    ```

99. 🟡 Experience with Zabbix? → **Agents** (active/passive, see **AWS/EKS Q86**), **templates**, **triggers**, **low-level discovery**, **proxies** for remote sites. Mostly used for **VMs and network devices**.

100. 🟡 Experience with Loki? → **Log storage that indexes only labels**, not the full text, so it's **cheap**. Logs are collected by **Alloy/Promtail/Fluent Bit** and queried with **LogQL** in Grafana.

    ```logql
    sum by (app) (rate({namespace="prod"} |= "ERROR" [5m]))
    ```

### 🔹 10. Monitoring & Incident Management

101. 🟡 Experience with Grafana Alloy? → Grafana's **OpenTelemetry-based collector** (it **replaces Grafana Agent and Promtail**): **one agent** for **metrics, logs, traces and profiles**, configured with a **pipeline language**.

102. 🟡 How have you used New Relic/AppDynamics? → **APM agents** in apps for **transaction traces**, **slow DB queries**, **error analytics**, **service maps**, and **alert policies** on Apdex or error rate. Describe one **bottleneck you found** with it.

103. 🟡🔥 What metrics do you monitor? → **Golden signals** per service (see **CISCO Q13**), **USE** (utilisation, saturation, errors) per resource, plus **business metrics** (orders per minute).

104. 🟡🔥 How do you perform Root Cause Analysis? → Build a **timeline**, **correlate** metrics, logs, traces and changes, use **5 Whys**, and separate the **trigger** from the **root cause** and **contributing factors**.

    Example: 5 Whys: "Checkout failed → DB connections were exhausted → a new query held connections longer → it was missing an index → the migration review didn't check query plans." So the root cause is the process gap, and the fix is adding query plan checks to reviews.

105. 🟡 How do you create RCA documents? → Same as **PAYPAL Q17**.

106. 🟡🔥 How do you handle production outages? → Same as **COGNIZANT Q16**.

107. 🟡 What security monitoring do you implement? → **GuardDuty** (threats), **Security Hub** (posture), **CloudTrail alerts** (root login, IAM changes), **Falco/GuardDuty runtime** for containers, **WAF logs**, **Inspector** (CVEs), all sent to a **SIEM**.

108. 🟡🔥 How do you manage incidents? → **Detect → declare and assign roles** (incident commander, communications) → **mitigate** → **communicate** on a schedule → **resolve** → **postmortem**. Use a **severity matrix** and a dedicated **incident channel**.

109. 🟡 What is your Sev-2 and Sev-3 handling approach? → **Sev-1**: full outage, page everyone now. **Sev-2**: **major degradation or a key feature down**: page on-call, respond in **about 15 minutes**, updates **every 30 minutes**, postmortem required. **Sev-3**: **minor or partial impact with a workaround**: a **ticket**, handled **in business hours**, fixed within days.

### 🔹 11. DevSecOps

110. 🟡🔥 What security scans do you implement? → **Secrets** (Gitleaks), **SAST** (Sonar/Semgrep), **SCA** (dependencies), **IaC** (Checkov/tfsec), **container image** (Trivy), **DAST** (ZAP). See **VISA Q12**.

111. 🟡🔥 What is Shift Left Security? → **Moving security earlier in development**: in the **IDE, pre-commit hooks and PR checks**, not just before release, because **finding issues earlier is cheaper and faster** to fix.

112. 🟡 How do you implement SAST? → Run **SonarQube or Semgrep** on every PR, **block on critical findings**, show **comments in the PR**, and **tune rules** to cut false positives.

    ```yaml
    - name: Semgrep
      run: semgrep scan --config p/owasp-top-ten --error
    ```

113. 🟡 How do you implement DAST? → Run **OWASP ZAP** against a **deployed staging app** (baseline scan on each deploy, full scan nightly), **authenticated** where needed, and **report** findings.

    ```bash
    docker run -t ghcr.io/zaproxy/zaproxy:stable zap-baseline.py -t https://staging.example.com -r zap.html
    ```

114. 🟡🔥 How do you scan container images? → Same as **AWS/EKS Q60**.

115. 🟡🔥 How do you manage secrets? → Same as **DELL Q16** and **ZOMATO Q16**.

116. 🟡🔥 Explain Least Privilege Principle. → Give **only the permissions needed**, **only for as long as needed**. See **COGNIZANT Q11**.

117. 🔴🔥 How do you embed security into Kubernetes? → **RBAC**, **Pod Security Standards (restricted)**, **NetworkPolicies**, **admission policies** (Kyverno: signed images, no root, no `latest`), **secrets from a secret manager**, **runtime detection** (Falco), **private API endpoint**, **image scanning**. See **VISA Q4**.

### 🔹 12. AI / DevOps

118. 🟡 Have you used GitHub Copilot? → Yes: say **what for** (writing Terraform, Bash, YAML and tests, explaining unfamiliar code) and that you **review everything** (wrong resource arguments, made-up flags).

119. 🟡🔥 How do you use AI in DevOps? → **Generating IaC and scripts**, **summarising logs and incidents**, **explaining errors**, **reviewing PRs**, **writing runbooks**, always with **human review** and **no secrets in prompts**.

120. 🔴 How would you integrate AI/ML into DevSecOps? → **AI-assisted code review and fix suggestions** for SAST findings, **prioritising vulnerabilities** by exploitability, **anomaly detection** in logs and CloudTrail, and **securing AI tools themselves** (approved tools, data rules).

121. 🔴 How would you automate monitoring using AI? → **Anomaly detection** (CloudWatch anomaly detection, Datadog Watchdog) instead of fixed thresholds, **alert grouping and noise reduction**, **LLM summaries of incidents**, and **suggested runbook steps**, while **people decide what action to take**.

### 🔹 13. Git

122. 🟡 What is Git Pull? → **`git pull` = `git fetch` + merge (or rebase)**: downloads remote changes **and merges them** into your current branch.

123. 🟡 What is Git Push? → **Uploads your local commits** to the remote branch. It's **rejected if the remote has commits you don't have**, so pull or rebase first. Never `--force` on shared branches; use `--force-with-lease` if you must.

124. 🟡 What is GitHub? → A **hosting platform for Git repositories** that adds **PRs, code review, Actions (CI/CD), Issues, branch protection and security scanning**. **Git** is the version-control tool; **GitHub** is the service.

125. 🟡🔥 How do you revert a Git Commit? → On a **shared branch**: **`git revert <sha>`** (creates a new commit that undoes it; history is kept). On a **local, unpushed** branch: **`git reset`**.

    ```bash
    git revert 3f9c2ab                 # safe on main
    git revert -m 1 <merge-sha>        # revert a merge commit
    git reset --hard HEAD~1            # local only: discards the last commit
    ```

126. 🟡🔥 Difference between Git Fetch and Git Pull? → **Fetch** = **download only**, updates `origin/*`, **your branch is unchanged**. **Pull** = **fetch + merge** into your branch. Fetch first if you want to **review** before merging.

### 🔹 14. Python / Scripting

127. 🟡🔥 Write a disk utilization script. → Use **`shutil.disk_usage`** and alert above a threshold. Bash version in **WALMART Q2**.

    ```python
    #!/usr/bin/env python3
    import shutil, sys
    THRESHOLD = 80
    alerts = []
    for mount in ["/", "/var", "/data"]:
        try:
            total, used, free = shutil.disk_usage(mount)
        except FileNotFoundError:
            continue
        pct = used / total * 100
        print(f"{mount}: {pct:.1f}% used")
        if pct > THRESHOLD:
            alerts.append(f"{mount} at {pct:.1f}%")
    if alerts:
        print("ALERT:", ", ".join(alerts)); sys.exit(1)
    ```

128. 🟡🔥 Write a server reachability script. → Loop over hosts, **TCP-connect** to a port, run them **in parallel**, print a summary.

    ```python
    #!/usr/bin/env python3
    import socket
    from concurrent.futures import ThreadPoolExecutor
    HOSTS = [("10.0.1.10", 22), ("10.0.1.11", 22), ("api.example.com", 443)]
    def check(target):
        host, port = target
        try:
            with socket.create_connection((host, port), timeout=3):
                return host, port, "UP"
        except OSError as e:
            return host, port, f"DOWN ({e.__class__.__name__})"
    with ThreadPoolExecutor(max_workers=20) as pool:
        for host, port, status in pool.map(check, HOSTS):
            print(f"{host}:{port:<5} {status}")
    ```

129. 🟡🔥 Read a CSV file in Python. → **`csv.DictReader`** (built in, rows as dicts), or **pandas** for analysis.

    ```python
    import csv
    with open("servers.csv", newline="") as f:
        for row in csv.DictReader(f):           # header: hostname,env,ip
            if row["env"] == "prod":
                print(row["hostname"], row["ip"])
    # pandas: import pandas as pd; df = pd.read_csv("servers.csv"); print(df[df.env == "prod"])
    ```

130. 🟡 Write a Jenkins stage to copy and execute a shell script. → **`sshagent`** + **`scp`** + **`ssh`** to a remote host (or simply `sh` on the agent).

    ```groovy
    stage('Run remote script') {
      steps {
        sshagent(credentials: ['deploy-ssh-key']) {
          sh '''
            scp -o StrictHostKeyChecking=accept-new scripts/deploy.sh ec2-user@10.0.1.20:/tmp/deploy.sh
            ssh ec2-user@10.0.1.20 "chmod +x /tmp/deploy.sh && /tmp/deploy.sh ${BUILD_NUMBER}"
          '''
        }
      }
    }
    ```

### 🔹 15. Deployment Strategies

131. 🟡🔥 What is Blue-Green Deployment? → **Two identical environments**: **blue (live)** and **green (new)**. Deploy and test green, then **switch all traffic at once**, and **switch back** instantly if there's a problem. Costs **double the resources** during the switch.

132. 🟡🔥 What is Canary Deployment? → Send a **small percentage** of traffic (1–5–25–100%) to the new version, **watch metrics**, and **promote or abort automatically**. See **PAYPAL Q8**.

133. 🟡🔥 Difference between Blue-Green and Canary? → **Blue-green** = **all at once**, **instant rollback**, double cost, every user exposed together. **Canary** = **gradual**, **small blast radius**, needs **good metrics and traffic splitting**, takes longer.

134. 🟡🔥 How do you rollback a deployment? → Same as **TECH MAHINDRA Q16**.

135. 🟡🔥 How do you achieve zero downtime deployment? → Same as **WALMART Q6**.

### 🔹 16. Airflow

136. 🟡 How do you troubleshoot failed DAGs? → In the UI, find the **failed task** and read its **log**. Check: **import errors** (DAG not appearing), **dependencies or credentials**, **upstream data missing**, **timeouts or resource limits**, **scheduler/worker health**. Then **clear the task to re-run**.

    Ans: If the DAG doesn't appear at all, it's a parse error: `airflow dags list-import-errors`. If a task fails, its log usually shows the cause: a connection or credential error, missing upstream data, a library missing on the worker, or a pod OOM with the KubernetesPodOperator. If tasks are stuck in "queued", check the scheduler, the worker count, and pool or concurrency limits. After fixing, clear the failed task (and downstream tasks) to re-run it. Add retries with delays, SLAs and failure callbacks to Slack for next time.

    ```bash
    airflow dags list-import-errors
    airflow tasks test my_dag extract 2026-12-16
    airflow tasks clear my_dag -t extract -s 2026-12-16 -e 2026-12-16
    ```

### 🔹 17. Behavioral / Project

137. 🟡🔥 Tell me about a recent project. → **2 minutes, STAR**: **the business problem**, **your architecture**, **your part**, **results with numbers**. See **project-walkthrough.md**.

    Example: "We moved 30 services from EC2 to EKS. I built the cluster with Terraform, set up ArgoCD, and wrote the shared Helm chart. Deploy time went from 45 minutes to 8, and costs fell 25% thanks to Karpenter and Spot instances."

138. 🟡🔥 What were your roles and responsibilities? → Use **action verbs** and **ownership**: "**Owned** EKS platform and IaC, **built** CI/CD templates, **on-call** for production, **mentored** 2 juniors, **drove** the cost-optimisation project."

139. 🟡 How large was your team? → **Be specific**: "A platform team of 6 (4 DevOps, 1 SRE, 1 lead), supporting about 40 developers in 5 product teams." Mention **who you worked with**.

140. 🟡🔥 How do you collaborate with Development and Security teams? → **Self-service tools** (templates, golden paths), **shared ownership** (devs on-call for their services), **security as partners** (agreed policies, exceptions process), **regular syncs and documentation**.

141. 🔴 Describe a challenging DevSecOps implementation. → STAR: **resistance or noise** → **your approach** (start in warning mode, tune rules, fix the top issues) → **result** (for example, critical CVEs in prod down 80%).

    Example: "We added Trivy and Checkov to 50 pipelines. At first it failed half the builds and teams pushed back. I switched to warning mode for a month, added `--ignore-unfixed`, fixed the base images centrally, then enforced only CRITICAL. Within a quarter, critical CVEs in production fell from 120 to 9."

142. 🔴 Describe a challenging CI/CD implementation. → STAR: e.g. **moving Jenkins to GitHub Actions/ArgoCD**, **cutting build time**, or **adding canary releases**, covering the **technical challenge**, **migration plan** and **numbers**.

143. 🟡🔥 Why are you looking for a change? → **Positive and forward-looking**: **growth** (scale, new technology, ownership), **match with this role**. **Never criticise** your current employer.

    Example: "I've learned a lot building our EKS platform, and I'm ready for larger-scale problems. Your work on multi-region systems and SRE practices is exactly what I want to grow into."

144. 🟡 Current CTC? → State it **honestly and precisely** (fixed + variable), because it's **verified** with payslips. "My current CTC is X LPA: Y fixed plus Z variable."

145. 🟡 Expected CTC? → Give a **researched range** (market data for 4 years of DevOps experience in your city), aim for the upper half, and mention **flexibility for the right role**. "I'm looking for X–Y LPA, based on the role and market. I'm open to discussing the total package."

146. 🟡 Notice Period? → State it **exactly** and mention **buyout or early-release options** if they exist. "My notice period is 60 days, and I can try for an early release if needed."

147. 🟡 Any offers in hand? → **Be honest**. If yes, it helps you negotiate: "I have one offer, but this role is my first preference because of…". If no: "Not yet; I'm in final rounds with a couple of companies."

---

## SCENARIO QUICK-FIRE SET

### 🔹 1. Linux & System Administration
1. 🟡🔥 How do you troubleshoot high CPU or memory usage? → CPU: **MORGAN STANLEY Q1**. Memory: **NAGARRO Q1**.

2. 🟡🔥 Server is reachable but the application isn't. What do you check? → Work layer by layer: **is the process running** → **listening on the right port and IP** (`0.0.0.0`, not `127.0.0.1`) → **host firewall** → **security group / NACL** → **LB target health** → **app logs**.

    Ans: Ping working only proves the network path to the host. On the server I check `systemctl status app`, then `ss -lntp` to see if it listens on the expected port and on all interfaces; an app bound to 127.0.0.1 only accepts local connections. `curl localhost:8080/health` on the box tells me whether the app itself works. If it does, the block is between the client and the box: firewalld/iptables, the security group or NACL, or the load balancer marking the target unhealthy. If it doesn't, the app logs show why (failed startup, DB connection, config).

    ```bash
    systemctl status app; ss -lntp | grep 8080
    curl -sv localhost:8080/health
    sudo iptables -L -n | head; firewall-cmd --list-all
    ```

3. 🟡🔥 How do you troubleshoot disk and network issues? → Disk: **HCL TECH Q1** (full) and **NUTANIX Q1** (slow). Network: **JUNIPER Q1** and **CISCO Q1**.

### 🔹 2. CI/CD
4. 🟡🔥 Pipeline succeeds but deployment fails. Why? → The pipeline only **submitted** the change. Common causes: **image pull fails**, **pods crash** on new config or secrets, **probes fail**, **quota or resource limits**, **ArgoCD sync error**. Make the pipeline **wait for rollout status** so it fails too.

    Ans: Many pipelines end at `kubectl apply` or a Git push, which succeed even if the pods never become healthy. I check `kubectl rollout status`, the pod events and logs, or the ArgoCD app status. Typical causes: the image tag doesn't exist or the node can't pull it, a new environment variable or secret is missing, the readiness probe fails, or a namespace quota blocks new pods. The fix for the process is making the pipeline wait for health (`kubectl rollout status --timeout`, `helm --atomic --wait`, or an ArgoCD sync with health checks), so a failed deploy turns the pipeline red.

    ```bash
    kubectl rollout status deploy/orders -n prod --timeout=5m || kubectl rollout undo deploy/orders -n prod
    ```

5. 🟡🔥 How do you implement zero-downtime deployment? → Same as **WALMART Q6**.

6. 🟡🔥 Blue-Green vs Canary deployment? → Same as **MIXED Q133**.

7. 🟡🔥 How do you safely roll back a failed release? → Same as **TECH MAHINDRA Q16**.

### 🔹 3. Docker & Kubernetes
8. 🟡🔥 Container works locally but fails in production. Why? → **Different environment**: **missing env vars or secrets**, **different CPU architecture** (arm64 Mac vs amd64 nodes), **non-root or read-only filesystem**, **resource limits**, **network access to dependencies**, **a different image tag**.

    Ans: Locally, you often run as root with a `.env` file, unlimited memory, and access to everything. In production the same image may lack configuration, run as a non-root user that can't write where the app expects, get OOMKilled by a memory limit, or be unable to reach the database because of NetworkPolicies or security groups. A classic case is building on an Apple Silicon Mac: the image is arm64 and fails with "exec format error" on amd64 nodes, so build with `--platform linux/amd64` or multi-arch in CI. Always deploy images built by CI, never from a laptop.

9. 🟡🔥 How do you troubleshoot CrashLoopBackOff? → Same as **COGNIZANT Q5**.

10. 🔴🔥 Pods are Running but users get 5xx errors. What do you check? → **Running ≠ ready or healthy**. Check **readiness and endpoints**, **app logs for errors**, **dependencies** (DB, downstream), the **ingress/LB layer** (which component returns the 5xx), and **recent changes**.

    Ans: First, who returns the 5xx: the load balancer (502/503/504 with its own headers, meaning no healthy backend or a timeout) or the app (500 with app logs)? If it's the LB or ingress, check `kubectl get endpoints` (empty means readiness failing or a selector mismatch) and target health. If it's the app, the logs show the exception, often a failing dependency. A readiness probe that only checks "process alive" hides this; it should check what the app needs to serve. See **MIXED Q90** for 502s and **PAYPAL Q3**.

11. 🟡🔥 How do you handle a NotReady Kubernetes node? → Same as **HCL TECH Q17**.

### 🔹 4. Terraform & Cloud
12. 🔴 Terraform shows no drift but infrastructure was changed manually. What now? → Terraform only sees **attributes it manages**. Changes to **unmanaged settings, other resources, or ignored attributes** (`ignore_changes`) are invisible. Find the change with **CloudTrail**, then **import or codify** it.

    Ans: Possible reasons: the changed setting isn't in our config (for example someone added an extra rule through a separate resource or a tag not managed), the attribute is in `lifecycle { ignore_changes }`, the resource was never in Terraform, or the plan ran with `-refresh=false`. I use CloudTrail to find exactly what was changed and by whom, then decide: bring it into code (add the attribute, or `import` the new resource) or revert it. To catch it in future: AWS Config rules, SCPs limiting console changes in prod, and read-only console access.

13. 🟡🔥 How do you manage Terraform state safely? → Same as **TECH MAHINDRA Q12**.

14. 🟡🔥 EC2 is healthy but the application is unreachable. How do you troubleshoot? → Same as Q2, plus AWS layers: **security group inbound**, **NACL (both directions, ephemeral ports)**, **route table / IGW / public IP**, **LB target group health and port**.

15. 🟡🔥 How do you design highly available infrastructure? → Same as **COGNIZANT Q10**.

### 🔹 5. Monitoring & Production
16. 🔴🔥 CPU and memory are normal, but latency increased 10x. What do you check? → Something is **waiting**, not computing: **slow dependency** (DB, external API), **lock contention**, **connection or thread pool exhaustion**, **DNS delays**, **network/packet loss**, **GC pauses**, **CPU throttling** (limits, not usage). **Traces** show where the time goes.

    Ans: Low resource usage with high latency means requests are queued or blocked. Traces show which span grew. Common findings: a database query got slower (missing index, locks, a big table scan), a pool of DB connections or threads is exhausted so requests wait their turn, a downstream service is slow, DNS lookups time out (the 5-second pattern), or CPU throttling from container limits, which doesn't show as high average usage. I check the pool-wait metrics, DB slow query log, and `container_cpu_cfs_throttled_periods_total`. See **PAYPAL Q1**.

17. 🔴🔥 Thousands of alerts fire at once. How do you find the real problem? → Look for the **earliest alert** and the **shared dependency** (network, DNS, DB, a node or AZ). Use **grouping and inhibition** in Alertmanager so **one root cause pages once**.

    Ans: An alert storm usually has one cause that broke many things. I sort alerts by start time and look at what's common: same AZ, same cluster, same dependency. A DNS, network or database failure makes every service alert at once. I check the shared infrastructure dashboards and recent changes. For the future, Alertmanager `group_by` merges related alerts, inhibition rules mute downstream alerts when an upstream one fires (if the DB is down, don't page for every app), and alerts are on user-facing symptoms. See **PAYPAL Q14**.

    ```yaml
    inhibit_rules:
    - source_matchers: [alertname="DatabaseDown"]
      target_matchers: [severity="warning"]
      equal: [cluster]
    ```

18. 🔴 Logs look normal but users are reporting failures. What next? → **Reproduce as a user**, check **layers before your logs** (DNS, CDN, WAF, LB), **client-side errors**, **specific regions or users**, and whether **errors are logged at all**.

    Ans: If the request never reaches the app, the app logs stay clean. I reproduce with a user's exact URL and region, then look at what's in front of the app: DNS resolution (wrong record, cached old IP), CDN or WAF blocking (403s logged in WAF, not the app), LB logs showing 5xx, expired certificates, or a client-side JavaScript error after a frontend release. I ask for user details (region, time, request ID, browser) and check RUM or synthetic monitoring. Sometimes the app catches errors and logs them at debug level, so the logs look normal while the response is wrong.

19. 🟡🔥 How do you perform Root Cause Analysis? → Same as **MIXED Q104**.

### 🔹 6. DevOps Architecture
20. 🔴 How would you design a highly available CI/CD platform? → Same as **ZOHO Q10** and **QUALCOMM Q10**.

21. 🔴🔥 How would you handle disaster recovery? → Same as **ERICSSON Q11**.

22. 🔴 How would you design centralized monitoring and logging? → Collect with **agents per node** (Fluent Bit / Alloy / OTel), send to **central stores** (Prometheus remote write → **Thanos/Mimir**, logs → **Loki/OpenSearch**, traces → **Tempo**), one **Grafana**, **Alertmanager → PagerDuty**, with **multi-tenancy, retention tiers** and **HA**. See **ERICSSON Q14**.

    Ans: Each cluster or account runs collectors that add labels (cluster, environment, team) and ship data to a central observability account or cluster. Metrics go through Prometheus remote write into Mimir or Thanos for long-term, multi-cluster queries. Logs go to Loki or OpenSearch with retention by importance (30 days hot, then S3). Traces go to Tempo or X-Ray. Grafana connects to all of them, with dashboards and alerts as code. Each team sees its own data through tenants. The stack itself runs HA across AZs, and is monitored from outside so we know if monitoring breaks.

---

## OPTUM

### 🔹 Round 1: Cloud Core
1. 🟡🔥 Core AWS services you use day to day, and why. → Same as **MIXED Q32**. Explain **why** each one is used.

2. 🟡🔥 VPC basics: subnets, route tables, and security groups. → **Subnets** = IP ranges **inside one AZ** (public has a **route to IGW**, private goes through **NAT**). **Route tables** = where traffic goes. **Security groups** = **stateful firewalls on ENIs**. See **HCL TECH Q10** and **TECH MAHINDRA Q11**.

3. 🟡🔥 How do you give an app access to AWS resources without keys? → **IAM roles**: **instance profile** (EC2), **IRSA / EKS Pod Identity** (pods), **task role** (ECS), **execution role** (Lambda), **OIDC** for CI. The SDK picks up **temporary credentials** automatically.

    ```yaml
    apiVersion: v1
    kind: ServiceAccount
    metadata:
      name: orders
      annotations:
        eks.amazonaws.com/role-arn: arn:aws:iam::123456789012:role/orders-s3-read
    ```

4. 🟡🔥 Difference between an ALB and an NLB. → Same as **MIXED Q16**.

5. 🟡🔥 How do you back up and restore a production database? → **Automated backups + PITR** (RDS, 7–35 days), **manual snapshots** before risky changes, **copy to another region/account**, and **regular restore tests**. Restores create a **new instance**, then you **switch the endpoint**.

    Ans: RDS takes daily snapshots plus transaction logs, which allow restoring to any second within the retention window. I also use AWS Backup to copy snapshots to a separate, locked backup account and another region, so a compromised account or region doesn't lose backups. A restore always creates a new instance; the app is then pointed at it (DNS CNAME or config change). Backups are only proven by restoring, so we test a restore monthly and measure how long it takes against the RTO.

    ```bash
    aws rds restore-db-instance-to-point-in-time --source-db-instance-identifier prod-db \
      --target-db-instance-identifier prod-db-restore --restore-time 2026-12-17T09:55:00Z
    ```

### 🔹 Round 2: Containers and Pipelines
6. 🟡🔥 How do you run containers on AWS, and what are the tradeoffs? → **ECS on Fargate** (simplest, no servers), **ECS on EC2** (cheaper at scale), **EKS** (Kubernetes ecosystem, most flexible, most work), **App Runner / Lambda containers** (simplest for small apps). See **MIXED Q62**.

7. 🟡🔥 Walk me through a pipeline from commit to production. → Same as **JUNIPER Q8**.

8. 🔴 How do you test infrastructure changes before applying them? → **fmt/validate/tflint**, **policy scans** (Checkov/OPA), **`plan` reviewed in PR**, **`terraform test`** or **Terratest**, apply to **dev/stage first**, and **cost estimate** (Infracost).

    Ans: Static checks catch syntax and bad practices. Plan output in the PR shows exactly what will change, and reviewers look for destroys or replacements. Module tests run with `terraform test` (built in since 1.6) or Terratest, which creates real resources in a sandbox account and checks them. Changes go through dev and staging before prod, using the same modules. Infracost shows the cost impact in the PR.

    ```hcl
    # tests/vpc.tftest.hcl
    run "creates_three_private_subnets" {
      command = plan
      assert {
        condition     = length(aws_subnet.private) == 3
        error_message = "Expected 3 private subnets"
      }
    }
    ```

9. 🔴🔥 How do you do a safe schema change on a live system? → Same as **STRIPE Q9**.

10. 🟡🔥 How do you roll back a bad release quickly? → Same as **TECH MAHINDRA Q16**.

### 🔹 Round 3: Reliability and Security
11. 🟡🔥 How do you design for high availability across zones? → Same as **COGNIZANT Q10**.

12. 🔴🔥 How do you handle sensitive data in logs? → **Don't log it** (structured logging with **allow-lists**), **mask/redact** in the app or the log pipeline, **restrict access** to logs, **encrypt**, **set retention**, and **scan for leaks**.

    Ans: For a healthcare company like Optum this matters a lot (HIPAA). The best fix is in the app: log only specific fields, never whole request bodies, and mask fields like SSNs, card numbers and tokens with a logging filter. As a second layer, the log pipeline (Fluent Bit, CloudWatch data protection policies) detects and masks patterns. Log access is restricted by role, logs are encrypted with KMS, retention is limited, and we alert if sensitive patterns are found.

    ```json
    {
      "Name": "mask-pii",
      "Version": "2021-06-01",
      "Statement": [
        { "Sid": "audit", "DataIdentifier": ["arn:aws:dataprotection::aws:data-identifier/CreditCardNumber", "arn:aws:dataprotection::aws:data-identifier/Ssn-US"],
          "Operation": { "Audit": { "FindingsDestination": {} } } },
        { "Sid": "redact", "DataIdentifier": ["arn:aws:dataprotection::aws:data-identifier/CreditCardNumber", "arn:aws:dataprotection::aws:data-identifier/Ssn-US"],
          "Operation": { "Deidentify": { "MaskConfig": {} } } }
      ]
    }
    ```
    (A CloudWatch Logs data protection policy that masks card numbers and SSNs.)

13. 🟡🔥 What is your monitoring and alerting setup? → Same as **TECH MAHINDRA Q14**.

14. 🔴🔥 How do you reduce alert noise without missing real issues? → Same as **COGNIZANT Q14**.

### 🔹 Round 4: Behavioral
15. 🟡🔥 Tell me about a major incident and your role in it. → Same as **AWS/EKS Q87**: **STAR**, your **specific role**, **numbers**, and **what changed afterwards**.

16. 🟡🔥 How do you prioritize reliability work against feature requests? → Use **data and error budgets**: when the budget is healthy, features win; when it's burned, **reliability work comes first**. Show **business impact** (incident cost, customer tickets).

    Ans: I avoid arguing from opinion. SLOs and error budgets give an agreed rule: if we've used most of the budget, the team spends time on reliability. I also show the cost of incidents in terms the product owner cares about: lost orders, support tickets, engineering hours spent firefighting. Then I agree on a fixed share of each sprint (for example 20%) for reliability and tech debt, and pick the work with the highest impact per effort.

17. 🟡 How do you mentor juniors on good operational habits? → **Pair on real tasks**, **shadow on-call** before going solo, **runbooks and checklists**, **review their PRs with explanations**, include them in **postmortems**, and **give ownership** of small services.

    Example: "I had a junior shadow me for two on-call weeks, then reverse-shadow where they led and I watched. We wrote runbooks together from each incident. After a month they handled on-call alone, and their PRs started including alerts and dashboards by default."

---

## SCENARIO SET — CULTURE & PRACTICE

### 🔹 CI/CD and Pipelines
1. 🔴🔥 Your deployment pipeline frequently fails at random stages. How do you make it more reliable? → Same as **DELL Q9**.

2. 🔴🔥 The product team wants faster releases, but your builds are slow. How do you speed up without breaking things? → Same as **MYNTRA Q8**.

### 🔹 Infrastructure as Code
3. 🔴🔥 Your Terraform script works in dev but crashes in prod. What's your next step? → **Read the exact error**, then compare: **different provider/module versions**, **different variables**, **prod-only resources or limits** (quotas, existing names), **permissions of the prod role**, **drift** in prod.

    Ans: "Works in dev" usually means the environments differ. I check: the error itself (a quota limit, a name already taken, an access denied for the prod role), whether prod pins different provider or module versions, variable values that only exist in prod (larger sizes, more AZs, extra resources hidden behind a count), and drift from manual changes in prod. I reproduce with `plan` in prod, fix the cause in code, and add a staging environment that mirrors prod more closely so the next one is caught earlier.

4. 🔴🔥 A junior accidentally deleted critical infra using IaC. How do you prevent this next time? → **Recover first**, then **blameless** fixes: **`prevent_destroy`** and **deletion protection**, **plan review that highlights destroys**, **apply only from CI with approvals**, **least-privilege roles**, **policy checks blocking deletes** of critical resources.

    Ans: I wouldn't blame the junior; the system allowed it. Fixes: `lifecycle { prevent_destroy = true }` on critical resources, cloud-side protection (RDS `deletion_protection`, S3 versioning and Object Lock, EC2 termination protection), CI that fails or needs extra approval when a plan contains destroys, no direct apply permissions for humans in prod, and an SCP denying deletes of tagged critical resources. Plus backups to restore from.

    ```hcl
    resource "aws_db_instance" "main" {
      deletion_protection = true
      lifecycle { prevent_destroy = true }
    }
    ```
    ```bash
    terraform show -json tfplan | jq -e '[.resource_changes[] | select(.change.actions | index("delete"))] | length == 0'
    ```

### 🔹 Monitoring and Observability
5. 🔴🔥 A service went down at 2 AM. You weren't alerted. What would you fix in your monitoring setup? → Add **external synthetic checks** and **symptom-based alerts**, verify **alert routing to on-call** (PagerDuty schedules), alert on **absent data** (`absent()`), and **monitor the monitoring**.

    Ans: First find why: was there no alert for this, did the alert fire but go to an email no one reads, or was the monitoring system down too? Fixes: synthetic probes from outside that check the real user path, SLO alerts on errors and latency, routing critical alerts to a paging tool with an on-call schedule, an `absent()` alert for when a service stops sending metrics entirely (a dead service sends no errors), and a "dead man's switch" alert proving the alerting pipeline works.

    ```promql
    absent(up{job="orders"} == 1)
    ```

6. 🔴 You have logs, metrics, traces — but you're still blind during outages. What's missing? → **Correlation and context**: **trace IDs in logs**, **SLO-based dashboards per user journey**, **change events** (deploys, flags) on graphs, **dependency maps**, **runbooks** and **high-cardinality** fields (customer, region).

    Ans: Having data isn't the same as understanding. Usually missing: a way to jump from an alert to the right dashboard, from a slow trace to its logs (shared trace IDs), deploy and config-change markers on graphs (most incidents follow a change), dashboards built around user journeys rather than servers, and the ability to filter by customer, region or version to see who is affected. Also runbooks that say what to look at first.

### 🔹 Containerisation and Kubernetes
7. 🔴🔥 Your Kubernetes cluster runs out of resources often. How would you manage and optimise it? → **Right-size requests** (VPA recommendations, actual usage), **autoscale nodes** (Karpenter), **quotas and LimitRanges per namespace**, **priority classes**, **remove idle workloads**, **bin-packing**.

    Ans: Usually the cluster isn't truly full; requests are inflated. I compare requests with real usage (Kubecost, VPA in recommendation mode, Goldilocks) and lower them. Karpenter adds nodes when needed and consolidates underused ones. Namespace ResourceQuotas stop one team using everything, LimitRanges set sensible defaults, and PriorityClasses make sure critical pods win when space runs out. I also clean up forgotten dev workloads and scale non-prod to zero at night.

8. 🟡🔥 One pod works, the other fails with the same image. How would you debug it? → Same as **STRIPE Q3**. Compare **node, config/secrets mounted, environment, volume, zone**.

### 🔹 Security and Access Control
9. 🔴🔥 Developers have too many permissions in production. How would you enforce least privilege? → **Read-only by default**, changes **only through pipelines**, **break-glass access** that is **time-limited, approved and logged**, and **remove unused permissions** using Access Analyzer.

    Ans: I'd first analyse what they actually use (CloudTrail, Access Advisor). Then: everyone gets read-only access to prod (logs, metrics, describe), all changes go through Git and CI, and for emergencies there's a just-in-time elevated role that needs approval, expires after an hour or two, and is fully logged. In Kubernetes, the same with RBAC: view role by default. I'd roll it out with the teams, not against them, making sure they still have what they need to debug.

10. 🔴🔥 A secret got exposed in a Git commit. What steps would you take now and for future protection? → **Rotate/revoke immediately** (assume it's compromised), **check for misuse** in logs, **remove from history** (git filter-repo) and **force push**, then **prevent**: pre-commit **secret scanning**, **GitHub push protection**, secrets from a **vault**.

    Ans: Order matters. Removing the commit doesn't help if someone has already copied it, so step one is to revoke and replace the secret. Then check CloudTrail or the provider's logs for any use of it since it was exposed. Then clean history with `git filter-repo` or BFG, force push, and ask everyone to re-clone (GitHub may also need to clear cached views). For prevention: gitleaks as a pre-commit hook and in CI, GitHub secret scanning with push protection, and apps fetching secrets at runtime so there's nothing to commit.

    ```bash
    git filter-repo --replace-text <(echo 'AKIAXXXXXXXXXXXXXXXX==>REMOVED')
    git push --force --all
    ```

### 🔹 Collaboration and Culture
11. 🔴 Developers blame Ops. Ops blame Dev. The release is stuck. How would you bring ownership and alignment? → Bring both into **one room with shared data**, focus on **unblocking the release**, then fix the cause: **shared ownership** ("you build it, you run it"), **shared SLOs and dashboards**, **blameless postmortems**.

    Ans: In the moment, I'd stop the debate about fault and get both sides looking at the same evidence (logs, metrics, the diff) to fix the release. Afterwards, the structural fix: the team that builds a service also owns its health and is part of on-call, platform teams provide self-service tools, everyone works toward the same SLOs, and postmortems ask "what in the process failed", never "who".

12. 🔴 Your team is stuck firefighting. How would you build a culture of automation and stability? → **Measure toil**, **fix the top recurring issues first**, protect **time for engineering** (for example 30%), **automate runbooks**, **postmortem action items tracked**, and **celebrate removing work**.

    Ans: I'd track where time goes for two weeks, which usually shows that a few recurring problems cause most of the pages. We fix those for good, one by one, with tracked action items. The team protects a fixed share of each sprint for automation and reliability. Any manual task done more than twice becomes a script or a self-service tool. Each removed alert or automated task is shared with the team, so progress is visible.

---

## 20-QUESTION CORE SET

1. 🟡🔥 Explain how CI/CD works end-to-end in a production environment. → Same as **JUNIPER Q8**.

2. 🟡🔥 Difference between Blue-Green and Canary deployments - when do you use each? → Same as **MIXED Q133**. **Blue-green** for **simple instant switches** (and quick rollback), **canary** for **high-traffic services** where you want to **limit blast radius**.

3. 🔴🔥 How does Kubernetes schedule a Pod? Walk me through the control-plane process. → `kubectl apply` → **API server** (auth, admission, saved to **etcd**) → **controller** creates pods → **scheduler** filters and scores nodes, **binds** the pod → **kubelet** on that node pulls the image and starts containers through the **runtime** → **CNI** gives it an IP. See **DELL Q5**.

4. 🟡🔥 How do you debug a CrashLoopBackOff or pending pod in Kubernetes? → Same as **COGNIZANT Q5**.

5. 🔴🔥 What happens when a Terraform apply fails halfway? → Resources created **before the error stay**, and **state records them**. Nothing is rolled back. **Fix the cause and run apply again**; Terraform continues from where it stopped. See **HASHICORP Q5**.

6. 🔴🔥 How do you handle secrets securely in Kubernetes or Terraform? → Kubernetes: **External Secrets/Vault**, **KMS encryption of etcd**, **RBAC on secrets** (see **ZOMATO Q16**). Terraform: **no secrets in code**, mark variables **`sensitive`**, read from **Secrets Manager**, use **`ephemeral`/write-only** values (TF 1.10+/1.11+) so they **stay out of state**, and **encrypt state**.

7. 🟡🔥 Explain state locking in Terraform - why is it important? → Same as **AWS/EKS Q67**.

8. 🔴🔥 How would you design logging and monitoring for a microservices architecture? → Same as **SCENARIO QUICK-FIRE Q22**, plus **distributed tracing** with **trace IDs in every log**.

9. 🔴🔥 How do you reduce AWS costs without compromising performance? → **Visibility first** (Cost Explorer, tags), then **right-size**, **Savings Plans/RIs**, **Spot** for stateless/batch, **Graviton**, **gp3**, **S3 lifecycle**, **remove idle resources**, **cut NAT and data-transfer costs** (VPC endpoints), **scale non-prod down at night**.

    Ans: I start by finding where money goes: Cost Explorer by service and tag, Compute Optimizer recommendations, and Trusted Advisor for idle resources. The big wins are usually: Savings Plans for steady compute (up to about 70% off), Spot instances through Karpenter for stateless workloads, moving to Graviton (about 20% cheaper), right-sizing over-provisioned instances and pods, gp2 to gp3 volumes, S3 lifecycle rules, deleting unattached EBS volumes and old snapshots, and VPC endpoints to cut NAT data charges. Non-prod environments shut down at night and weekends. Performance is checked after each change.

10. 🔴🔥 How do you secure a CI/CD pipeline? → **OIDC short-lived credentials**, **least-privilege runner roles**, **secrets from a vault, masked**, **pinned actions/plugins by SHA**, **protected branches and reviews**, **signed artifacts**, **isolated ephemeral runners**, **scans** in the pipeline. See **EPAM Q9** and **PAYPAL Q9**.

11. 🟡🔥 What is GitOps and how is it different from traditional CI/CD? → **Git is the source of truth** for what runs; an **agent in the cluster pulls** and **syncs** it (ArgoCD/Flux) and **fixes drift**. Traditional CI/CD **pushes** with `kubectl`/scripts from the pipeline, needing **cluster credentials in CI**.

    Ans: In GitOps, CI builds the image and updates a manifest in Git. ArgoCD notices and applies it. Benefits: every change is a reviewed commit, rollback is a git revert, the cluster is continuously compared with Git so manual changes are reverted, and CI never needs admin access to the cluster. See **WALMART Q7** and **WALMART Q8**.

12. 🟡🔥 How would you recover from a failed deployment in production? → Same as **TECH MAHINDRA Q16** and **COGNIZANT Q16**.

13. 🔴 Explain the difference between service mesh (Istio/Linkerd) and an ingress controller. → **Ingress controller** = **north-south** traffic (**into** the cluster), L7 routing and TLS at the edge. **Service mesh** = **east-west** traffic (**between services**): mTLS, retries, traffic splitting, telemetry through **sidecars**. They work together.

14. 🟡🔥 How do containers communicate inside Kubernetes? → **Same pod**: through **localhost** (shared network namespace). **Different pods**: **pod IPs directly** (flat network, CNI). **Through Services**: **DNS name** → ClusterIP → kube-proxy → pod. See **JUNIPER Q3**.

15. 🟡🔥 What's the difference between ReplicaSet, Deployment and StatefulSet? → **AWS/EKS Q35** (RS vs Deployment) and **AWS/EKS Q33** (StatefulSet).

16. 🔴 When would you use SQS over Kafka or vice-versa? → **SQS** = a **simple managed queue**: each message **processed once and deleted**, no servers, scales by itself. **Kafka** = a **distributed log**: **many consumers read the same stream**, **replay**, **ordering per partition**, **very high throughput**, streaming.

    Ans: Use SQS for task queues and decoupling services: an order goes into a queue and one worker processes it, with retries and a dead-letter queue built in. Use Kafka (MSK) when several systems need the same events (analytics, search, notifications all reading orders), when you need to replay history, or for event streaming at large scale. Kafka needs more operational effort and planning around partitions. SNS + SQS fan-out covers simple publish-subscribe without Kafka.

17. 🟡🔥 Explain horizontal vs vertical scaling in real infra scenarios. → **Horizontal** = **more instances** (pods, EC2 in an ASG): **no downtime, no ceiling, needs stateless apps**. **Vertical** = **a bigger machine** (larger RDS class): **simple**, but **has a limit** and often **needs a restart**.

    Example: web APIs scale horizontally with HPA at peak. A PostgreSQL primary scales vertically (larger instance during a maintenance window) and horizontally only for reads (read replicas).

18. 🟡🔥 Describe how you'd set up observability (logs, metrics, traces). → Same as **PAYPAL Q15** and **SCENARIO QUICK-FIRE Q22**.

19. 🟡🔥 What's the difference between mutable and immutable infrastructure? → **Mutable** = servers are **updated in place** (patch, change config), so they **drift** over time. **Immutable** = **never changed after creation**: build a **new image** (AMI/container) and **replace** the old one, so environments are **identical and rollback is easy**.

20. 🟡🔥 Your service goes down at 2 AM. How do you approach troubleshooting? → Same as **COGNIZANT Q16**: **acknowledge**, **check recent changes**, **mitigate first**, then **investigate**, **communicate**, **postmortem**.

---

## ROUND-BASED SCENARIOS

### 🔹 Round 1 — Technical 1
1. 🔴🔥 Linux load is high, but CPU usage is low. Why? → Load counts processes **running and waiting in uninterruptible sleep (D state)**, usually **waiting for disk or NFS I/O**. Check **`%wa`**, **`iostat`**, and **processes in D state**.

    Ans: Load average on Linux includes processes waiting for I/O, not only those using CPU. So high load with idle CPU usually means many processes are stuck waiting: a slow or overloaded disk, a hung NFS or EFS mount, or heavy swapping. I check `top` for high `wa`, list D-state processes, and use `iostat` to find the slow device. See **NUTANIX Q1**.

    ```bash
    ps -eo state,pid,cmd | awk '$1=="D"'
    iostat -xz 1 3
    mount | grep nfs
    ```

2. 🔴🔥 Pipeline succeeds, but production serves the old build. Debug it. → Check **what's actually running** (image digest in the pod), then each layer: **same tag reused** (`latest`, IfNotPresent cache), **manifest not updated / ArgoCD not synced**, **rollout stuck**, **wrong cluster or namespace**, **CDN/browser cache**.

    Ans: First compare the image digest the pipeline built with what the running pods use (`kubectl get pod -o jsonpath` for imageID). Common causes: a mutable tag like `latest` with `imagePullPolicy: IfNotPresent`, so nodes reuse the cached old image; the pipeline updated a different environment or the ArgoCD app is out of sync; the rollout is stuck so old pods still serve; or the backend is new but the CDN still serves cached old frontend files. The fixes: immutable tags, deploy by digest, wait for rollout in the pipeline, and invalidate CDN cache on release. See **AWS/EKS Q51**.

    ```bash
    kubectl get pods -n prod -l app=web -o jsonpath='{range .items[*]}{.status.containerStatuses[0].imageID}{"\n"}{end}'
    argocd app get web-prod
    ```

3. 🔴 How do you troubleshoot intermittent DNS and network failures? → Same as **JUNIPER Q18**. For Kubernetes DNS, check **CoreDNS load**, **ndots:5 extra lookups**, **conntrack race on UDP** (the 5-second timeout), and use **NodeLocal DNSCache**.

4. 🔴🔥 Design a secure CI/CD pipeline with automated rollback. → Security: **20-QUESTION CORE SET Q10**. Rollback: **canary with automated analysis** (see **PAYPAL Q8**).

5. 🔴 How do you eliminate configuration drift across environments? → **Everything as code** (IaC + GitOps), **same modules with per-env variables**, **ArgoCD self-heal**, **scheduled drift detection** (`terraform plan` nightly), **block manual changes** (read-only console, SCPs), and **immutable images**. See **HCL TECH Q13**.

### 🔹 Round 2 — Technical 2
1. 🔴🔥 How do you recover Terraform state after a failed apply? → Same as **HASHICORP Q5**.

2. 🔴🔥 How do you handle manual production changes without losing Terraform state? → **Bring the change into code** (update config to match, or `import` new resources) or **revert it with apply**, after checking with `plan -refresh-only`. See **HCL TECH Q13** and **HASHICORP Q7**.

3. 🔴🔥 Kubernetes Pods are healthy, but p99 latency spikes. Why? → **CPU throttling** from limits, **GC pauses**, **noisy neighbours**, **slow dependencies for some requests**, **cold pods** after scaling, **DNS lookups**, **uneven load balancing** (long-lived connections). See **PAYPAL Q1**.

4. 🔴 How do you debug recurring Kubernetes node failures? → Find the **pattern** (same instance type, AZ, AMI, workload?) then check **kubelet/containerd logs**, **memory/disk pressure**, **kernel or hardware errors**, **reserved resources too low**. See **HCL TECH Q17**.

    Ans: A recurring failure has a common cause. Typical findings: pods without memory limits eating all node memory and killing the kubelet (fix: limits and `kube-reserved`/`system-reserved`), disk filling up with images and logs (fix: bigger root volume, image GC thresholds), a specific AMI or kernel bug, or Spot interruptions (expected; handled with the node termination handler or Karpenter). Node problem detector and node metrics help catch it early.

5. 🔴🔥 Design multi-AZ AWS infrastructure with disaster recovery. → HA: **COGNIZANT Q10**. DR: **ERICSSON Q11** (backups to another region, pilot light or warm standby, tested failover).

6. 🔴🔥 AWS costs rise 40% without traffic growth. Find the cause. → **Cost Explorer by service, then by usage type and tag**, compare with the last month. Usual suspects: **NAT/data transfer**, **forgotten resources**, **logs volume** (CloudWatch ingestion), **snapshots**, **autoscaling not scaling down**, **new resources** from a recent change.

    Ans: I group the cost by service and usage type to see exactly which line grew, then by tag or account to find the owner. Common causes: a service started sending lots of debug logs to CloudWatch, traffic to S3 or ECR going through NAT instead of VPC endpoints, cross-AZ data transfer from a chatty service, a load test environment never deleted, a node group that stopped scaling down, or snapshots piling up. Then I fix it and set AWS Budgets and Cost Anomaly Detection alerts so it's caught in days next time, not at month end.

### 🔹 Round 3 — Senior-Level Scenarios
1. 🔴🔥 Production is down with thousands of alerts. What do you do first? → Same as **SCENARIO QUICK-FIRE Q17**, and **declare an incident**: incident commander, communication channel, status page.

2. 🔴🔥 How do you reduce deployment failures without slowing releases? → **Smaller, more frequent releases**, **better tests in CI**, **canary with automatic rollback**, **feature flags** to separate deploy from release, and **postmortems on each failure**.

3. 🔴🔥 Plan a zero-downtime database migration with rollback. → Same as **STRIPE Q9**. Rollback works because **old code still works** at each step until the contract phase.

4. 🔴🔥 A critical vulnerability is found in a running container. What next? → **Assess exposure** (is it reachable, exploitable, already exploited?), **mitigate** (WAF rule, NetworkPolicy, disable feature), **patch and rebuild**, **roll out through the normal pipeline quickly**, **scan everything else** for the same CVE.

    Ans: First, how bad is it here: is the vulnerable component actually used, reachable from the internet, and is there a public exploit? I check logs and runtime alerts for signs it was already used. To reduce risk immediately: a WAF rule, a tighter NetworkPolicy, or disabling the affected feature. Then fix: update the base image or library, rebuild, scan, and deploy through the pipeline (fast-tracked but not skipped). Finally, find every other image with the same CVE via registry scanning and patch those too.

5. 🔴🔥 How do you prevent cascading failures from a failing downstream API? → Same as **PAYPAL Q7**.

6. 🔴 How do you stop recurring incidents through SRE practices? → **Postmortems with tracked action items**, **SLOs and error budgets**, **trend analysis of incidents** (same cause again?), **automation of fixes**, **chaos testing**, and **production readiness reviews** before launches.

---

## ZOHO (Rounds 1–4)

### 🔹 Round 1: Linux & Scripting
1. 🟡🔥 How do you find the top memory-consuming processes? → **`ps aux --sort=-%mem | head`** or **`top` then Shift+M**.

2. 🟡🔥 What does chmod 755 mean? → **Owner: rwx (7)**, **group: r-x (5)**, **others: r-x (5)**. r=4, w=2, x=1. Typical for **scripts and directories**.

3. 🟡🔥 Write a script to rotate and clean up old logs. → Same as **BIRLASOFT Q2**.

### 🔹 Round 2: Networking & OS
4. 🟡🔥 What happens when you type a URL and hit enter? → **DNS lookup** → **TCP handshake** → **TLS handshake** → **HTTP request** → (CDN/LB/server) → **response** → **browser renders** and fetches more resources.

    Ans: The browser checks its cache, then the OS resolver, then a DNS server, to turn the hostname into an IP. It opens a TCP connection (SYN, SYN-ACK, ACK) to port 443, then does a TLS handshake to agree on encryption and verify the certificate. It sends an HTTP GET. The request may pass through a CDN, a load balancer and a reverse proxy before reaching the app, which returns HTML. The browser parses it, loads CSS, JavaScript and images (more requests), and renders the page.

5. 🟡🔥 How does DNS resolution work? → Same as **MIXED Q20**.

6. 🟡 What's the difference between a process and a thread? → A **process** has **its own memory space**; processes are **isolated**. **Threads** live **inside a process** and **share its memory**: lighter to create, but a crash or bug can affect the whole process.

7. 🟡🔥 How do you troubleshoot a service that won't start? → **`systemctl status`** and **`journalctl -u`** for the error, then common causes: **config syntax**, **port already in use**, **permissions**, **missing dependency or file**, **SELinux**.

    ```bash
    systemctl status nginx; journalctl -u nginx -n 50 --no-pager
    nginx -t                       # config test
    ss -lntp | grep :80            # port in use?
    ausearch -m avc -ts recent     # SELinux denials
    ```

### 🔹 Round 3: Containers & CI/CD
8. 🟡🔥 What problem do containers solve over plain VMs? → **"Works on my machine"**: the app and its dependencies are **packaged together**. Containers **share the host kernel**, so they're **lighter, start in seconds**, and pack **many more per host** than VMs.

9. 🟡🔥 Walk me through a basic CI/CD pipeline. → Same as **JUNIPER Q8**.

10. 🟡🔥 What's the difference between a Deployment and a Pod? → A **Pod** is **one running instance** (one or more containers); if it dies, it's gone. A **Deployment** **manages pods**: keeps the desired number running, **replaces failed ones**, and does **rolling updates and rollbacks**.

### 🔹 Round 4: Basics & Scenario
11. 🟡🔥 A server is slow but CPU looks fine. What else could it be? → **Disk I/O wait**, **memory pressure / swapping**, **network latency**, **a slow dependency**, **too many open files or connections**. Same idea as **ROUND 1 Q1** above.

12. 🟡🔥 An app is up but users report errors. Where do you look? → Same as **SCENARIO QUICK-FIRE Q10** and **Q18**.

13. 🟡🔥 Tell me about something you automated. → **STAR with numbers**: what was manual, how long it took, what you built, and the time saved.

    Example: "Creating a new environment took a day of manual console work. I wrote Terraform modules and a GitHub Actions workflow so a developer opens a PR with a small config file and gets a full environment in 20 minutes. We create about 10 environments a month, so it saved roughly 70 hours a month and removed configuration mistakes."

14. 🟡 How do you keep learning in a field that moves this fast? → Be specific: **hands-on labs** (a home lab or free tier), **certifications** you've done, **following release notes** (Kubernetes, AWS), **blogs/newsletters**, **community** (meetups, CNCF), and **trying new tools on real problems**.

---

## THE "HARD 10" SCENARIOS

1. 🔴🔥 A deployment succeeded, but traffic is still going to the old version. Explain exactly where you start debugging. → Same as **ROUND 1 Q2**. Also check **Service selector labels** (pointing at old pods?), **ingress/LB weights** (canary stuck at 0%), and **DNS still pointing at the old environment** (blue-green switch not done or cached).

2. 🔴🔥 A Kubernetes application is healthy according to kubectl get pods, but users report 504 errors. Walk me through your troubleshooting flow. → A **504** = **the LB/ingress timed out waiting** for the backend. Check **slow requests** (traces), **timeouts that don't match** between layers, **slow dependencies**, **network policies dropping traffic**, and **target health at the LB**.

    Ans: 504 means a proxy got no response in time. I find which layer returned it (ALB, ingress controller), then check why the backend is slow: traces for the slow span, a dependency or database that got slower, or requests that genuinely take longer than the proxy timeout (fix: raise the timeout or make the work async). If the backend never receives the request, it could be a NetworkPolicy or security group silently dropping traffic from the ingress, which shows as a timeout, not a refusal. Timeouts should decrease from outer to inner layers (ALB 60s > ingress 55s > app 50s).

3. 🔴🔥 Your AWS bill spiked 3x overnight. No deployments happened. What's your step-by-step response? → Same as **ROUND 2 Q6**, plus **check for compromise**: **unknown EC2 instances (crypto-mining) in other regions**, **leaked access keys**, **unexpected API usage** in CloudTrail.

    Ans: A sudden 3x jump without deploys can be an attack. I check Cost Explorer by service and region: GPU instances in a region we never use is a classic sign of stolen credentials. If so, I treat it as a security incident: disable the keys, terminate the resources, check CloudTrail for what else was done, and contact AWS support. Other non-malicious causes: a runaway autoscaling loop, a retry storm, a misconfigured job writing endless logs, or data transfer from a public bucket being downloaded heavily.

4. 🔴🔥 CI/CD pipeline is taking 40+ minutes. Your CTO wants it under 10 without adding hardware. What will you optimize? → Same as **MYNTRA Q8**: **profile stages first**, **cache** dependencies and Docker layers, **parallelise** tests, **only build/test what changed**, **move slow checks off the critical path**.

5. 🔴 An SRE says infra is stable, dev team says the system is slow, and monitoring shows everything is GREEN. Who do you believe — and what do you check first? → **Believe the users** (the dev team's report). Green dashboards mean **you're measuring the wrong thing**: check **p99 not averages**, **user-side metrics** (RUM, synthetic checks), **specific endpoints or regions**, and **traces of slow requests**.

    Ans: Averages hide pain: if 5% of requests take 8 seconds, the average still looks fine. I look at p95 and p99 latency by endpoint, at real user monitoring from browsers, and at specific customers or regions. Often the slowness is in a layer nobody monitors (the frontend, a third-party script, DNS) or in a single slow endpoint. After finding it, I add an SLO on the user experience so the dashboard turns red next time.

6. 🔴🔥 Terraform apply is failing due to drift, but the infra is currently live and critical. How do you fix it without causing downtime? → **Don't force apply**. Run **`plan -refresh-only`** to see the drift, **update the code to match reality** (or `import`), use **`moved`/`ignore_changes`** where needed, until **plan shows no destructive changes**; then apply.

    Ans: The risk is that Terraform tries to "fix" a live resource by replacing it. I first see exactly what differs, then decide for each difference: if the manual change is correct, I put it in the code; if a resource exists but isn't in state, I import it. I check the plan has no `destroy` or `-/+` (replace) on critical resources before applying. If a replacement can't be avoided, I use `create_before_destroy` or plan a maintenance window. See **HCL TECH Q13**.

7. 🔴🔥 Your rollback script fails during a production outage. You have 5 minutes before SLA breach. Walk me through your decision. → **Don't debug the script**; use the **fastest other path**: **manual rollback** (`kubectl rollout undo`, ArgoCD to the previous revision, switch LB/DNS back to blue), **feature flag off**, or **scale/fail over**. **Communicate** early.

    Ans: With 5 minutes, the goal is restoring service, not fixing tools. I'd tell the incident channel and stakeholders straight away that we may breach. Then pick the quickest known-safe action: undo the rollout manually, point ArgoCD to the previous commit, flip traffic back to the old environment, or turn off the feature flag. After recovery, the postmortem covers why the rollback script failed, and rollback gets tested regularly (in game days) so it works when needed.

8. 🔴🔥 A secret was accidentally committed to GitHub. It has already been cloned. What are your next exact steps? → Same as **CULTURE Q10**: **rotate first**, check **logs for misuse**, then clean history and add prevention.

9. 🔴 A Kubernetes cluster upgrade works in staging but corrupts core DNS in production. How do you approach patching and restoring service? → **Restore DNS first**: roll back the **CoreDNS add-on version or ConfigMap** to the last known good, **scale it up**, then compare **prod vs staging config** (custom Corefile entries, stub domains) to find why.

    Ans: The control plane can't be downgraded, but CoreDNS can. I'd apply the previous CoreDNS version and the saved ConfigMap (prod often has custom forwarding to on-prem DNS that staging doesn't have, which the upgrade may have overwritten), and check that pods resolve names again. As a temporary measure, scaling CoreDNS up or enabling NodeLocal DNSCache can help. Then find the difference between staging and prod, back up add-on configs before every upgrade, and make staging match prod's DNS setup.

    ```bash
    kubectl -n kube-system get cm coredns -o yaml > coredns-backup.yaml   # before upgrades
    kubectl -n kube-system rollout undo deploy/coredns
    kubectl run dnstest --rm -it --image=busybox:1.36 -- nslookup kubernetes.default
    ```

10. 🔴🔥 Tell me a real scenario where YOU introduced a failure in infrastructure. What happened, what did you learn, and what changed after? → **Own it honestly**: **what you did**, **impact**, **how you fixed it quickly**, **what you changed** in the process. Interviewers look for **accountability and maturity**, not perfection.

    Example: "I applied a security group change in Terraform that removed an ingress rule I thought was unused. It was used by a batch job, which failed overnight. I noticed in the morning from the job alerts, restored the rule within 15 minutes, and reran the job. I wrote the postmortem myself. Changes: we now check VPC Flow Logs before removing rules, security groups reference other security groups instead of CIDRs, and plans that remove rules need a second reviewer."

---

## INFOSYS (Set 1)

1. 🟡🔥 Tell me about yourself. → **60–90 seconds**: **current role and years**, **core stack**, **1–2 achievements with numbers**, **why this role**. Not your life story.

    Example: "I'm a DevOps engineer with 4 years of experience, currently at X, where I look after our AWS and EKS platform. I work daily with Terraform, Jenkins and GitHub Actions, ArgoCD, and Prometheus/Grafana. Recently I moved 25 services to EKS with GitOps, which cut deploy time from 40 minutes to under 10, and I reduced our AWS bill by about 20% with Spot and right-sizing. I'm looking for a role with larger-scale platform work, which is why this position interests me."

2. 🟡🔥 Explain your day-to-day activities in your current project. → **Standup** → **tickets/requests** (pipelines, infra changes via Terraform PRs) → **reviewing PRs** → **monitoring and on-call** issues → **improvement work** (automation, cost, security). Give **real examples**.

3. 🟡🔥 Explain your CI/CD pipeline. → Same as **JUNIPER Q8**.

4. 🟡🔥 What is the difference between a private subnet and a public subnet? → **Public** = route table has **0.0.0.0/0 → Internet Gateway**; resources with public IPs are reachable from the internet. **Private** = **no IGW route**; outbound goes through a **NAT gateway**, not reachable from the internet.

5. 🟡🔥 Where are they used? → **Public**: **load balancers, NAT gateways, bastion hosts**. **Private**: **app servers, EKS nodes, databases, caches**, everything that shouldn't be reached directly.

6. 🟡🔥 What is Prometheus and Grafana? Why are they used? → **Prometheus** = **collects and stores metrics** (pull-based, PromQL) and **evaluates alert rules**. **Grafana** = **dashboards and visualisation** over Prometheus and other sources. Used together for **monitoring and alerting**. See **ERICSSON Q14**.

7. 🟡🔥 Explain Auto Scaling and its policies. → Same as **BIRLASOFT Q11**. Policies: **target tracking**, **step**, **simple**, **scheduled**, **predictive**.

8. 🟡 What is Infrastructure? → All the **resources an application runs on**: **compute** (servers, containers), **network** (VPC, LB, DNS), **storage and databases**, **security** (IAM, firewalls) and **tooling** (CI/CD, monitoring). **IaC** manages it as code.

9. 🟡🔥 How do you use Terraform to deploy infrastructure in your project? → **Modules** in a repo, **per-environment folders** with remote state, **PR → plan → review → apply from CI**. See **COGNIZANT Q13** and **AWS/EKS Q74**.

10. 🟡🔥 Explain CloudWatch, Route 53, and Load Balancer. → **CloudWatch** = AWS **metrics, logs, alarms, dashboards**. **Route 53** = **DNS** + health checks + routing policies. **Load Balancer** (ALB/NLB) = **spreads traffic** across healthy targets in several AZs.

11. 🟡 What tools are you using in your project? → Group them: **cloud** (AWS), **IaC** (Terraform), **CI/CD** (Jenkins/GitHub Actions, ArgoCD), **containers** (Docker, EKS, Helm), **monitoring** (Prometheus, Grafana, CloudWatch), **security** (Trivy, SonarQube), **others** (Git, Jira).

12. 🟡🔥 What is the difference between a Security Group and NACL? → Same as **TECH MAHINDRA Q11**.

13. 🟡🔥 Explain Terraform state file and why it is important. → Same as **MIXED Q80**.

14. 🟡🔥 What is a Terraform backend? Why do we use it? → The **place where state is stored** (and locked): **local** by default, or **remote** (S3, Terraform Cloud, Azure Blob, GCS) for **teams, locking, versioning, security**. See **AWS/EKS Q65–66**.

15. 🟡🔥 Explain the basic Jenkins CI/CD workflow. → **Push → webhook → Jenkins checks out** the code → runs the **Jenkinsfile** stages on an agent: **build → test → scan → build image → push → deploy** → **notify**.

16. 🟡🔥 What is Docker and why is it used in a DevOps environment? → A tool to **package an app with its dependencies** into an **image** and run it as an isolated **container**, so it runs **the same everywhere**. It gives **consistency, fast deploys, density**, and is the base for Kubernetes.

17. 🟡🔥 How do you troubleshoot a failed Jenkins pipeline? → Same as **ERICSSON Q9**.

18. 🟡🔥 How do you monitor AWS resources in your project? → **CloudWatch metrics and alarms** (EC2, RDS, ALB), **CloudWatch agent** for memory/disk, **Container Insights** for EKS, **logs** in CloudWatch Logs, **Prometheus/Grafana** for apps, alarms → **SNS → Slack/PagerDuty**.

---

## INFOSYS (Set 2)

1. 🟡🔥 Tell me about yourself and your technical skills? → Same as **INFOSYS Set 1 Q1**.

2. 🟡🔥 Explain the project you worked on? → Same as **MIXED Q137**.

3. 🟡 Do you have cloud experience? Which cloud platform have you worked with? → Be specific: "**AWS for 4 years**: EC2, VPC, EKS, RDS, S3, IAM, CloudWatch; **basic Azure**." Mention a **certification** if you have one.

4. 🟡 What is the size of your team? → Same as **MIXED Q139**.

5. 🟡 How many servers are there in your environment? → Give **realistic numbers with structure**: "About **150 EC2 instances** across dev/stage/prod, plus **3 EKS clusters** with **40–60 nodes** at peak."

6. 🟡 How many Windows and Linux servers are you handling? → Be honest: "Mostly **Linux (about 130: Amazon Linux and Ubuntu)**, plus **about 20 Windows** servers for a .NET app and AD."

7. 🟡 How many DevOps-related requests do you receive on a daily basis? → "About **5–10 per day**: access requests, new pipelines, infra changes, deploy issues. **Many are now self-service** through templates." Show you **reduce repeated requests**.

8. 🟡 Which ticketing or IT service management tool do you use? → **Jira** (sprints, tickets), **ServiceNow** (incidents, change requests, approvals), **PagerDuty/Opsgenie** for on-call.

9. 🟡 Is the application for an internal team or an external client? → Answer honestly and add **what it means** for your work: e.g. "**External customers**, so we have **SLAs**, **change windows**, and **customer-facing incident communication**."

10. 🟡🔥 How do you perform Windows/Linux server patching? → **Patch groups** (dev → stage → prod), **maintenance windows**, **snapshots/AMIs before patching**, **rolling** through instances behind an LB, **reboot and verify**, **compliance reports**. Automated with **SSM Patch Manager** (or Ansible / WSUS).

    Ans: Every month after the vendors release patches, we patch dev first, wait a few days, then staging, then prod in a maintenance window. Before patching, we take snapshots so we can roll back. Servers behind a load balancer are patched a few at a time so the service stays up. After reboot, health checks and smoke tests confirm everything works. A compliance report shows which servers are missing patches. For immutable setups, we instead build a new patched AMI and replace the instances.

11. 🟡🔥 Have you used AWS Systems Manager for patching? → Yes: **Patch Manager** with **patch baselines** (which patches, auto-approve after N days), **patch groups** (by tag), **maintenance windows** running **`AWS-RunPatchBaseline`**, and **compliance** in the SSM console. Needs the **SSM agent** and an **instance role**.

    ```bash
    aws ssm send-command --document-name "AWS-RunPatchBaseline" \
      --targets "Key=tag:PatchGroup,Values=prod-linux" \
      --parameters "Operation=Install,RebootOption=RebootIfNeeded" \
      --max-concurrency "20%" --max-errors "1"
    ```

---

## TERRAFORM SET (10 Qs)

1. 🟡🔥 What is the difference between terraform import and terraform taint? → **import** = **bring an existing resource into state** (Terraform starts managing it). **taint** = **mark a managed resource for replacement** on the next apply. `taint` is **deprecated**: use **`terraform apply -replace=ADDR`**.

    ```bash
    terraform import aws_s3_bucket.logs my-existing-logs-bucket
    terraform apply -replace="aws_instance.web"
    ```

    Ans: Since Terraform 1.5, `import` blocks in code are preferred over the CLI command because they're reviewed in a PR and can generate config. See **HASHICORP Q7**.

2. 🟡🔥 How do you manage secrets in Terraform without hardcoding them? → Read them from **Secrets Manager/SSM/Vault** with data sources, pass via **`TF_VAR_` env vars** in CI, mark variables **`sensitive`**, let AWS **generate them** (`manage_master_user_password`), and use **ephemeral/write-only** values to keep them **out of state**.

    ```hcl
    resource "aws_db_instance" "main" {
      manage_master_user_password = true   # RDS stores it in Secrets Manager, never in Terraform
    }
    variable "api_key" { type = string, sensitive = true }
    ```

3. 🟡🔥 What's the difference between count and for_each? Give a real-world use case. → Same as **AWS/EKS Q71**. Use case: **`count` to toggle** a NAT gateway per environment, **`for_each` for a map** of S3 buckets or IAM users.

4. 🟡🔥 How do you handle drift detection in Terraform? → Same as **HCL TECH Q13**.

5. 🟡🔥 What is a Terraform remote backend, and why is it important? → Same as **INFOSYS Set 1 Q14**.

6. 🟡🔥 How do you manage multiple environments (dev, staging, prod) in Terraform? → Same as **AWS/EKS Q75**.

7. 🟡 Difference between local-exec and remote-exec provisioners. → **local-exec** runs a command **on the machine running Terraform**. **remote-exec** runs commands **on the created resource** over SSH/WinRM. Both are a **last resort**; prefer **user_data, cloud-init, AMIs (Packer) or Ansible**.

    ```hcl
    provisioner "local-exec" { command = "echo ${self.private_ip} >> inventory.txt" }
    provisioner "remote-exec" { inline = ["sudo systemctl restart app"] }
    ```

8. 🔴🔥 How do you safely roll back infrastructure changes after a failed deployment? → Terraform has **no automatic rollback**. **Revert the commit** in Git and **apply the previous code** through the pipeline, after checking the **plan**. For data resources, restore from **backups/snapshots**. See **VISA Q18**.

9. 🟡 Explain terraform refresh vs terraform plan. → **refresh** = **updates state** from real infrastructure (deprecated as a command; use **`apply -refresh-only`**). **plan** = refreshes **in memory** and **shows the changes** needed to match the code, **without changing state**.

10. 🟡🔥 How do you write reusable Terraform modules? → **Single purpose**, **clear inputs with types, defaults and validation**, **useful outputs**, **no hard-coded values or providers inside**, **README and examples**, **versioned with tags**, **tested**. See **WALMART Q11** and **MIXED Q86**.

    ```hcl
    variable "environment" {
      type = string
      validation {
        condition     = contains(["dev","stage","prod"], var.environment)
        error_message = "environment must be dev, stage or prod."
      }
    }
    ```

---

## INTERNALS SET (20 Qs)

1. 🔴🔥 How does Kubernetes decide which node to schedule a pod on? → **Filter** (nodes with enough **requests**, matching **taints/tolerations, node selectors, affinity**, free ports, volume zone) → **score** (spread, resource balance, preferred affinity) → **bind** to the best. See **DELL Q5**.

2. 🔴🔥 What happens internally when you run kubectl apply? → kubectl computes a **patch** (client- or **server-side apply**) → **API server**: **authn → authz (RBAC) → mutating admission → schema validation → validating admission** → saved in **etcd** → **controllers** notice the change through **watches** and act.

    Ans: For a Deployment, the deployment controller creates or updates a ReplicaSet, the ReplicaSet controller creates pods, the scheduler assigns nodes, and the kubelet on each node starts the containers. Everything works by controllers watching the API and reconciling actual state toward the desired state.

3. 🟡🔥 How does Kubernetes service discovery work? → **CoreDNS** gives each Service a name (`svc.ns.svc.cluster.local`) resolving to its **ClusterIP**. **EndpointSlices** track ready pod IPs, and **kube-proxy** routes ClusterIP traffic to them. Env variables are the older method.

4. 🟡🔥 What is the difference between readiness and liveness probes internally? → Both run by the **kubelet**. **Readiness failing** → the pod is **removed from EndpointSlices** (no traffic), **not restarted**. **Liveness failing** → kubelet **kills and restarts the container**. See **HCL TECH Q7**.

5. 🟡🔥 How does Horizontal Pod Autoscaler (HPA) make scaling decisions? → Every **15s**, reads metrics from the **metrics API**, computes **`desired = ceil(current × currentMetric / target)`**, applies **tolerance (10%)** and **stabilisation windows** (scale-down waits **5 min** by default).

    Example: 4 pods at 90% CPU with a 60% target → `ceil(4 × 90 / 60) = 6` pods.

6. 🔴 What happens internally when you run docker run? → CLI → **dockerd** → pulls the image if missing → **containerd** → **runc** creates **namespaces** (pid, net, mnt, uts, ipc, user) and **cgroups** (limits), mounts the **overlay filesystem** of image layers + a writable layer, sets up **networking** (veth on the bridge), then **runs the process** as PID 1.

7. 🟡🔥 How does Docker layer caching work? → Each instruction creates a **layer** with a **cache key** (the instruction + parent layer + for `COPY`/`ADD` the **file checksums**). If unchanged, the layer is **reused**; **once one changes, all layers after it rebuild**. So put **rarely changing steps first** (dependencies before source code).

    ```dockerfile
    COPY package*.json ./
    RUN npm ci              # cached unless dependencies change
    COPY . .                # source changes only rebuild from here
    ```

8. 🔴 How does Terraform dependency graph (DAG) work internally? → Terraform builds a **directed acyclic graph** from **references** (and `depends_on`). Resources with **no dependency between them run in parallel** (10 at a time by default, `-parallelism`); **destroys run in reverse** order. `terraform graph` shows it.

9. 🔴 How does Terraform handle state locking and consistency? → **Takes a lock** in the backend before writing (S3 lockfile / DynamoDB item), **serial number and lineage** in state detect **stale or mismatched** copies, the state is **written after apply** (and partially on errors). See **AWS/EKS Q66–67**.

10. 🟡🔥 What happens internally in a CI/CD pipeline from commit → deploy? → **Push → webhook** to the CI server → **job queued** → **runner/agent picked** → **checkout** → **stages run** (build, test, scan) → **artifact pushed** → **deploy** (GitOps commit or direct) → **status reported** back to the commit/PR.

11. 🟡 How does a pipeline handle parallel jobs and dependencies? → Jobs form a **DAG**: **`needs:`** (GitHub Actions/GitLab) or **stages/`parallel`** (Jenkins). Independent jobs run **in parallel on separate runners**; dependent jobs **wait**, sharing results through **artifacts or caches**.

    ```yaml
    jobs:
      unit:   { runs-on: ubuntu-latest, steps: [{ run: make unit }] }
      lint:   { runs-on: ubuntu-latest, steps: [{ run: make lint }] }
      build:  { needs: [unit, lint], runs-on: ubuntu-latest, steps: [{ run: make image }] }
    ```

12. 🟡🔥 How does AWS Load Balancer route traffic? → **DNS** returns LB node IPs (one per AZ) → client connects to a node → **ALB** evaluates **listener rules** (host, path…) → picks a **healthy target** in the target group (**round robin** or **least outstanding requests**) → forwards. **Cross-zone** balancing spreads across AZs.

13. 🟡 What happens internally when you hit a CloudFront URL? → **DNS** routes you to the **nearest edge location** → TLS ends there → **cache hit** returns content immediately; **miss** goes to the **regional edge cache**, then the **origin** (S3/ALB) → the response is **cached by TTL** and returned.

14. 🟡🔥 How does DNS resolution work step by step? → Same as **MIXED Q20**: **browser/OS cache** → **recursive resolver** → **root** → **TLD** → **authoritative** server → answer cached for the **TTL**.

15. 🟡🔥 How does Git merge and rebase differ internally? → **Merge** creates a **new merge commit with two parents**; history kept as it happened. **Rebase** **re-applies your commits** on top of the target as **new commits (new SHAs)**, giving **linear history**. **Never rebase shared branches**.

16. 🟡🔥 How does Kubernetes handle pod failures and self-healing? → **Container crash** → kubelet restarts it. **Liveness fails** → restart. **Pod deleted or node lost** → the **ReplicaSet controller** sees fewer replicas and **creates new pods**; the **node controller** marks lost nodes and evicts their pods after a timeout (about 5 minutes).

17. 🟡🔥 What happens during a rolling deployment in Kubernetes? → The Deployment creates a **new ReplicaSet**, **scales it up** and **the old one down** step by step within **`maxSurge`/`maxUnavailable`**, waiting for **new pods to be Ready** at each step. **Old ReplicaSets are kept** for rollback.

18. 🟡🔥 How do logs, metrics, and traces work together in observability? → Same as **PAYPAL Q15**.

19. 🟡🔥 What happens when your system goes down - how do you approach it? → Same as **COGNIZANT Q16**.

20. 🔴🔥 What are the most common production mistakes in DevOps setups? → **No resource limits/requests**, **`latest` tags**, **secrets in code**, **no backups or untested restores**, **single AZ**, **manual changes (drift)**, **alerts on causes not symptoms**, **no rollback plan**, **over-broad IAM**, **missing readiness probes**.

---

## MISC INTERVIEW SET (10 Qs)

1. 🟡🔥 Tell me about yourself. → Same as **INFOSYS Set 1 Q1**.

2. 🟡🔥 What is AWS Lambda? What are its use cases? → **Serverless functions**: code runs **on events**, **no servers**, **pay per request and duration** (max **15 min**). Use cases: **S3 file processing**, **API backends** (API Gateway), **scheduled jobs**, **event processing** (SQS, EventBridge), **automation** (e.g. stopping idle instances).

3. 🟡🔥 Can you explain Kubernetes architecture? → **Control plane**: **API server**, **etcd**, **scheduler**, **controller manager**, (cloud controller manager). **Nodes**: **kubelet**, **container runtime** (containerd), **kube-proxy**, plus **CNI** for networking.

4. 🟡🔥 What is the difference between Kubernetes Deployment and service. → A **Deployment** **runs and manages the pods** (replicas, updates). A **Service** gives those pods a **stable network address** and **load balances** to them. You usually need both.

5. 🟡 Scenario: All virtual machines are in a stopped state. How would you start them automatically without manual intervention? → **EventBridge Scheduler** (or a Lambda on a schedule) calling **`StartInstances`** for tagged instances, or **SSM Automation / Instance Scheduler on AWS**. Use **ASGs** if instances should always be running.

    ```bash
    aws ec2 start-instances --instance-ids $(aws ec2 describe-instances \
      --filters "Name=instance-state-name,Values=stopped" "Name=tag:AutoStart,Values=true" \
      --query "Reservations[].Instances[].InstanceId" --output text)
    ```

    Ans: Put this in a Lambda triggered by EventBridge Scheduler (e.g. every weekday 8 AM). If the question is about recovering crashed VMs, use EC2 auto-recovery with a CloudWatch alarm or an ASG health check, which replaces failed instances automatically.

6. 🟡🔥 Do you know Nginx? Explain its configuration. → **`nginx.conf`** with **`http` → `server` (listen, server_name, TLS) → `location`** blocks; used as a **web server, reverse proxy, load balancer** (`upstream`). Test with **`nginx -t`**, apply with **`nginx -s reload`**.

    ```nginx
    upstream app { server 10.0.1.10:8080; server 10.0.1.11:8080; }
    server {
      listen 443 ssl;
      server_name app.example.com;
      ssl_certificate     /etc/ssl/app.crt;
      ssl_certificate_key /etc/ssl/app.key;
      location /static/ { root /var/www; }
      location / {
        proxy_pass http://app;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
      }
    }
    ```

7. 🟡🔥 How would you troubleshoot "CrashLoopBackOff" and "ImagePullBackOff" in Kubernetes? → Same as **WALMART Q3**.

8. 🟡 Docker-related questions → See **COGNIZANT Q3–Q4**, **TECH MAHINDRA Q3**, **ZOHO Q4**, **INTERNALS Q6–Q7**.

9. 🟡🔥 difference between persistentVolume(pv) and PersistentVolumeClaim (pvc) in kubernetes. → **PV** = the **actual storage** (an EBS volume), created by an admin or **dynamically by a StorageClass**. **PVC** = a pod's **request** for storage (size, access mode); Kubernetes **binds** it to a matching PV.

    ```yaml
    apiVersion: v1
    kind: PersistentVolumeClaim
    metadata: { name: data }
    spec:
      accessModes: [ReadWriteOnce]
      storageClassName: gp3
      resources: { requests: { storage: 20Gi } }
    ```

10. 🟡🔥 Terraform throws a state lock error or detects configuration drift. How do you handle it. → Lock: **AWS/EKS Q69**. Drift: **HCL TECH Q13**.

---

## 25-QUESTION SET

1. 🔴🔥 In a production environment, Terraform drift happens frequently. How do you detect and resolve Terraform drift? → Detect and resolve: **HCL TECH Q13**. "Frequently" means fix the **cause**: **block console changes** in prod (read-only roles, SCPs), **all changes through PRs**, **nightly drift plans** that alert.

2. 🟡🔥 Explain the Terraform state file. How do you protect and secure the state file? → What it is: **MIXED Q80**. Protect: **S3 with encryption (KMS)**, **versioning**, **block public access**, **locking**, **bucket policy limited to CI roles**, **access logging**, **no state in Git**.

3. 🟡🔥 How do you integrate Terraform with your CI/CD pipeline? → **PR**: `fmt` → `validate` → `tflint`/Checkov → **`plan` posted as a comment** → review. **Merge**: `apply` the **saved plan** with **OIDC credentials**, prod behind **approval**. See **HASHICORP Q10**.

4. 🟡🔥 How do you secure a Docker image? → Same as **MIXED Q90**.

5. 🟡🔥 What techniques do you use to reduce Docker image size? → Same as **COGNIZANT Q3**.

6. 🟡🔥 What is Docker layer caching? How does it work? → Same as **INTERNALS Q7**.

7. 🟡🔥 Explain your end-to-end CI/CD pipeline. → Same as **JUNIPER Q8**.

8. 🟡 Explain the pre-build, build, and post-build stages in your CI/CD pipeline. → **Pre-build**: checkout, **install dependencies**, lint, **secret scan**, set version. **Build**: **compile, unit tests, SAST, package**, build image. **Post-build**: **scan image**, **publish artifacts** (registry/Artifactory), **reports and notifications**, trigger deploy.

9. 🟡 At which stage do you publish Maven artifacts (JAR/WAR) to Artifactory? → In **post-build**, **after tests and quality gates pass**, using **`mvn deploy`** with `distributionManagement`: **SNAPSHOTs** from feature branches, **release versions** only from main/tags.

    ```xml
    <distributionManagement>
      <repository><id>releases</id><url>https://artifactory.example.com/libs-release-local</url></repository>
      <snapshotRepository><id>snapshots</id><url>https://artifactory.example.com/libs-snapshot-local</url></snapshotRepository>
    </distributionManagement>
    ```

10. � Apart from Jenkins and GitHub Actions, which other CI/CD tools have you worked with? → Be honest. Know the basics: **GitLab CI** (`.gitlab-ci.yml`, stages, runners), **Azure DevOps** pipelines, **CircleCI**, **AWS CodePipeline/CodeBuild**, **Harness/Spinnaker** (CD with verification), **ArgoCD/Flux** (GitOps).

11. 🟡🔥 Explain Kubernetes Ingress and its architecture. → An **Ingress resource** (rules: host/path → service) + an **Ingress controller** (nginx/ALB controller) that **watches** them and **configures a proxy or LB**. Traffic: **LB → controller → Service → pods**.

12. 🟡🔥 What is an Ingress Controller, and why is it required? → The **component that actually implements Ingress rules**. Kubernetes **doesn't include one**; without it, Ingress objects **do nothing**. See **MIXED Q42**.

13. 🟡🔥 How would you configure a single Ingress to route traffic to multiple applications? → **Path-based** or **host-based** rules pointing to different Services.

    ```yaml
    apiVersion: networking.k8s.io/v1
    kind: Ingress
    metadata:
      name: shop
      annotations:
        alb.ingress.kubernetes.io/scheme: internet-facing
        alb.ingress.kubernetes.io/target-type: ip
    spec:
      ingressClassName: alb
      rules:
      - host: shop.example.com
        http:
          paths:
          - { path: /api,    pathType: Prefix, backend: { service: { name: api,    port: { number: 80 } } } }
          - { path: /,       pathType: Prefix, backend: { service: { name: web,    port: { number: 80 } } } }
      - host: admin.example.com
        http:
          paths:
          - { path: /,       pathType: Prefix, backend: { service: { name: admin,  port: { number: 80 } } } }
    ```

14. 🔴🔥 Auto-scaling increased the number of Pods, but the application is still experiencing latency. How would you troubleshoot it? → The **bottleneck isn't the pods**: check the **database** (connections, slow queries), **downstream services**, **connection pool limits**, **cold-start/warm-up**, **CPU throttling**, **uneven load (long-lived connections)**. More pods can even **make the DB worse**.

    Ans: If adding pods didn't help, something shared is limiting throughput. Traces show where time goes. Often it's the database: each new pod opens more connections, the DB hits its connection limit or CPU, and everything slows down (fix: connection pooling with RDS Proxy or PgBouncer, query optimisation, read replicas). Other causes: a rate-limited third-party API, new pods receiving traffic before warming up (JVM, caches), or gRPC/HTTP2 connections staying pinned to old pods so new ones get no traffic.

15. 🟡🔥 Explain Readiness Probe and Liveness Probe with practical use cases. → Same as **HCL TECH Q7**. Readiness: **app warming its cache** or **DB temporarily down** → stop traffic, don't restart. Liveness: **deadlocked app** that's running but stuck → restart.

16. 🟡🔥 Explain Canary Deployment with a real-world example. → Same as **PAYPAL Q8**.

17. 🟡🔥 What is Blue-Green Deployment, and when would you choose it? → Same as **MIXED Q131**. Choose it for **instant cut-over and rollback**, **big changes that can't run side by side gradually**, or when **you lack good canary metrics**.

18. 🟡🔥 Your EC2 instance is running, but you cannot access it. How would you troubleshoot the issue? → Same as **SCENARIO QUICK-FIRE Q14**. For SSH: **key and user**, **port 22 in SG from your IP**, **public IP/route**, **status checks**, **use SSM Session Manager** or **EC2 serial console** if SSH is broken.

19. 🔴🔥 Explain how Argo CD continuously reconciles Git changes with the Kubernetes cluster. → **Repo server** renders manifests (Helm/Kustomize) from Git; **application controller** compares them with **live state** (every **3 min** or on **webhook**), marks **OutOfSync**, and **syncs** (automatically if enabled), with **self-heal** reverting manual changes and **prune** removing deleted resources.

20. 🔴🔥 If a developer modifies the GitOps repository, how does Argo CD handle the change? How would you secure the repository from unauthorized modifications? → ArgoCD **syncs whatever is merged**. So secure Git: **branch protection**, **required reviews (CODEOWNERS)**, **no direct pushes**, **signed commits**, **CI checks on manifests**, limited write access; and in ArgoCD **AppProjects** restrict which repos, namespaces and resources each team can deploy.

    ```yaml
    apiVersion: argoproj.io/v1alpha1
    kind: AppProject
    metadata: { name: team-orders, namespace: argocd }
    spec:
      sourceRepos: ["https://github.com/org/orders-manifests"]
      destinations: [{ server: https://kubernetes.default.svc, namespace: orders-* }]
      clusterResourceWhitelist: []          # no cluster-wide resources
    ```

21. 🟡🔥 Git Merge vs Git Rebase. How do you resolve merge conflicts? → Merge vs rebase: **INTERNALS Q15**. Conflicts: **`git status`** shows files → **edit the conflict markers**, keeping the right code → **`git add`** → **`git commit`** (or `git rebase --continue`) → **run tests**. Talk to the other author if unsure.

22. 🔴🔥 If someone manually changes infrastructure in the cloud that is managed by Terraform, how would you prevent such changes from happening again? → **Read-only console roles** in prod, **SCPs/permission boundaries**, **changes only through CI**, **break-glass access logged**, **drift detection alerts**, **AWS Config rules**, and a **blameless talk** about why they needed to do it.

23. 🟡🔥 What is SAST? How do you integrate SAST into your CI/CD pipeline? → **Static Application Security Testing**: analyses **source code** without running it (SQL injection, hard-coded secrets, unsafe functions). Integration: **MIXED Q112**.

24. 🟡🔥 How do you integrate DAST into your deployment process? → Same as **MIXED Q113**.

25. 🟡 Have you used AI developer tools such as OpenAI Codex, GitHub Copilot, or similar tools? How do they improve your DevOps workflow? → Same as **MIXED Q118–119**.

---

## AWS / CI-CD / TERRAFORM / DOCKER BASICS (20 Qs)

### 🔹 AWS
1. 🟡🔥 Explain the architecture of a production-ready AWS VPC. → **3 AZs**, **public subnets** (ALB, NAT), **private app subnets**, **isolated DB subnets**, **NAT per AZ**, **VPC endpoints**, **flow logs**, **non-overlapping CIDR** (e.g. /16), **Transit Gateway** for other VPCs. See **HCL TECH Q10**.

2. 🟡🔥 What is the difference between a Public Subnet and Private Subnet? → Same as **INFOSYS Set 1 Q4**.

3. 🟡🔥 How does a NAT Gateway work? → Sits in a **public subnet** with an **Elastic IP**. Private subnets route **0.0.0.0/0 → NAT**; it **replaces the source IP** with its own and sends traffic out through the IGW, tracking connections so **replies come back**. **Inbound connections from the internet are not possible**. One **per AZ** for HA.

4. 🟡🔥 What is the difference between Security Groups and NACLs? → Same as **TECH MAHINDRA Q11**.

5. 🟡🔥 How would you troubleshoot an EC2 instance that is not reachable? → Same as **25-QUESTION SET Q18**.

6. 🟡🔥 What is the difference between ALB and NLB? → Same as **MIXED Q16**.

7. 🟡🔥 How do you secure sensitive information such as passwords and API keys in AWS? → **Secrets Manager** (with **rotation**) or **SSM Parameter Store SecureString**, encrypted with **KMS**, accessed through **IAM roles**, never in code, AMIs or env files. See **DELL Q16**.

### � CI/CD & Jenkins
8. 🟡🔥 Explain a CI/CD pipeline from Git commit to production deployment. → Same as **JUNIPER Q8**.

9. 🟡🔥 How do you handle pipeline failures in Jenkins? → Diagnose: **ERICSSON Q9**. Handle: **`post { failure {} }`** notifications, **`retry`** for flaky network steps, **`timeout`**, **clean workspaces**, and **fix flaky tests** instead of rerunning.

    ```groovy
    options { timeout(time: 30, unit: 'MINUTES') }
    stage('Push') { steps { retry(3) { sh 'docker push $IMAGE' } } }
    post { failure { slackSend channel: '#ci', message: "FAILED: ${env.JOB_NAME} #${env.BUILD_NUMBER} ${env.BUILD_URL}" } }
    ```

10. 🟡🔥 What is the difference between Jenkins Pipeline and Freestyle Project? → **Freestyle** = **configured in the UI**, simple, **not versioned**, hard to reuse. **Pipeline** = **Jenkinsfile in Git**: **versioned, reviewed**, stages, parallelism, **survives restarts**, shared libraries.

11. 🟡🔥 How would you implement zero-downtime deployment? → Same as **WALMART Q6**.

12. 🟡🔥 How do you securely manage credentials in Jenkins? → Same as **MIXED Q72**. Also **folder-scoped credentials**, **RBAC on who can use them**, and **OIDC/IAM roles** for AWS so there are **no stored keys**.

### 🔹 Terraform
13. 🟡🔥 What is Terraform State, and why is it important? → Same as **MIXED Q80**.

14. 🟡🔥 What is the difference between terraform plan and terraform apply? → **plan** = **preview** the changes (nothing changes). **apply** = **makes the changes** and updates state. In CI, **save the plan** (`-out`) and **apply that exact file**.

    ```bash
    terraform plan -out=tfplan
    terraform apply tfplan
    ```

15. 🟡🔥 How do you manage Terraform state in a team/production environment? → Same as **TECH MAHINDRA Q12**.

16. 🟡🔥 What are Terraform modules, and why do we use them? → Same as **MIXED Q85**.

### � Docker & Kubernetes
17. 🟡🔥 What is the difference between a Docker image and container? → **Image** = a **read-only template** (layers: OS, libraries, app). **Container** = a **running instance** of an image with a **writable layer** on top. One image → many containers.

18. 🟡🔥 How do you reduce Docker image size? → Same as **COGNIZANT Q3**.

19. 🟡🔥 A Kubernetes Pod is running, but the application is not accessible. How would you troubleshoot it? → Check **inside → out**: **app responds in the pod** (`kubectl exec curl localhost`) → **listening on 0.0.0.0 and the right port** → **Service selector matches labels** and **targetPort is correct** (`kubectl get endpoints`) → **Ingress rules** → **NetworkPolicy** → **LB/DNS**.

    ```bash
    kubectl exec -it pod/web-abc -- curl -s localhost:8080/health
    kubectl get endpoints web          # empty = selector or readiness issue
    kubectl port-forward svc/web 8080:80
    ```

20. 🟡🔥 How would you perform a zero-downtime deployment in Kubernetes/EKS? → Same as **WALMART Q6**.

---

---

## INFOSYS (Set 3) — AWS, Kubernetes & Terraform

1. 🟡🔥 Introduce yourself. → Same as **INFOSYS Set 1 Q1**.

2. 🟡🔥 What projects have you worked on? → Same as **MIXED Q137**. Have **2 projects** ready: one **platform/migration** project, one **automation/cost/security** project.

3. 🟡 What AWS services have you worked with? → Same as **MIXED Q32**.

4. 🟡🔥 Describe the recent project/work you were involved in. → Same as **MIXED Q137**.

5. 🟡🔥 What challenges did you encounter in your recent project, and how did you resolve them? → Pick **one technical challenge**, tell it as **STAR**: e.g. **IP exhaustion in EKS** (see **AWS/EKS Q39**), **slow pipelines**, **a risky migration**. End with the **result in numbers**.

6. 🔴🔥 What challenges do you typically encounter during a Kubernetes upgrade? → **Removed APIs** in manifests/Helm charts, **add-ons and controllers not compatible**, **PDBs blocking node drains**, **pods without enough replicas** causing downtime, **CoreDNS/CNI config changes**, **custom AMIs**, **long node rollouts**. See **AWS/EKS Q37**.

    Example: "Going from 1.24 to 1.25, PodSecurityPolicy was removed, so we first moved to Pod Security Admission labels. A PDB with `minAvailable: 1` on a single-replica deployment blocked the node drain; we scaled it to 2 first."

7. 🟡🔥 What checks do you perform after a Kubernetes upgrade? → **All nodes Ready and on the new version**, **system pods healthy** (CoreDNS, CNI, kube-proxy), **add-ons updated**, **no pods Pending/CrashLooping**, **apps' smoke tests pass**, **DNS and Ingress work**, **HPA metrics available**, **error rates and latency normal**, **monitoring/logging still flowing**.

    ```bash
    kubectl get nodes -o wide
    kubectl get pods -A | grep -v -E "Running|Completed"
    kubectl -n kube-system get ds,deploy
    kubectl top nodes
    ```

8. 🟡 What was the Kubernetes version before the upgrade, and which version did you upgrade to? → Give a **real, plausible answer**, one minor version at a time: e.g. "**1.29 → 1.30**, then **1.30 → 1.31** a few weeks later." Know **one change** in that version.

9. 🟡🔥 What checks do you perform after the upgrade to ensure everything is working correctly? → Same as Q7.

10. 🟡🔥 What is the difference between managed and self-managed nodes? → **Managed node groups**: AWS **provisions the ASG**, handles **AMI updates and graceful draining** during upgrades. **Self-managed**: **you** create the ASG and launch template, and **you** handle updates; more control (custom AMIs, OS). **Fargate**/**Auto Mode**: no nodes to manage at all.

11. 🟡 What is the CIDR range of your subnet? → Give a **real design**: e.g. "VPC **10.20.0.0/16**; private subnets **/19 per AZ** (about 8,000 IPs) for EKS pods; public **/24**; DB **/24**." Explain **why EKS needs large subnets** (pods take VPC IPs).

12. 🟡🔥 How many route tables can a subnet be associated with? → **Only one** at a time. One route table can be associated with **many subnets**. If you don't set one, the subnet uses the VPC's **main route table**.

13. 🟡 If you need to make changes to a route table, would you modify the existing one or create a new one? Why? → **Depends on the impact**: modifying a **shared** route table affects **every subnet using it**. For a change that should apply to only some subnets, **create a new route table** and associate them. Always through **Terraform**, after checking the plan.

14. 🟡 What would you do if the existing route table does not allow the required modification? → For example a **route already exists** for that CIDR or a **limit is reached**: use a **more specific route** (longest prefix wins), **a new route table** for the subnets that need it, **request a quota increase**, or use **Transit Gateway** to simplify many routes.

15. 🟡🔥 Have you ever created a Kubernetes cluster? What steps would you consider when creating one? → Same as **AWS/EKS Q11** and **MIXED Q59**.

16. 🟡🔥 How would you configure autoscaling policies for a Kubernetes cluster? → **Pods**: **HPA** on CPU or custom metrics (**KEDA** for queues), with **min replicas and scale-down stabilisation**. **Nodes**: **Karpenter** NodePools (instance families, Spot/On-Demand, limits, consolidation) or Cluster Autoscaler. Requests must be set. See **WALMART Q5**.

17. 🟡 What are the different ways you can create a Kubernetes cluster? → **Managed**: EKS/AKS/GKE (console, **eksctl**, **Terraform**, CloudFormation). **Self-managed**: **kubeadm**, **kOps**, **Rancher/RKE2**, **k3s**. **Local**: **kind**, **minikube**, **k3d**.

18. 🟡 How many Kubernetes clusters are you currently managing? → **Real numbers and layout**: e.g. "**4 EKS clusters**: dev, staging, prod, plus a tooling cluster for CI and monitoring."

19. 🟡🔥 How do you handle conflicts when multiple people are trying to modify infrastructure using Terraform? → **State locking**, **apply only from CI** with **concurrency control**, **smaller separate states per team/component**, **PR reviews** and **CODEOWNERS**, **rebase and re-plan** before apply. See **VISA Q10**.

20. 🟡🔥 How do you secure a Terraform state file? → Same as **25-QUESTION SET Q2**.

---

## SENIOR SCENARIOS (with hints)

1. 🔴🔥 How do you design zero-downtime deployments for stateful apps on Kubernetes? → **StatefulSet with partitioned or OnDelete updates**, **PDBs**, **readiness probes** that check **replication/membership**, **preStop hooks** for **graceful leader handover**, and **backward-compatible schema changes** (expand/contract).

    Ans: Stateful apps (databases, Kafka, Elasticsearch) can't just be replaced at random. A StatefulSet updates pods one by one in reverse order; with `partition` I can update a single pod first as a canary. A PDB makes sure only one member is down at a time. Readiness only passes when the member has rejoined and caught up on replication. A preStop hook moves leadership away before the pod stops. Schema changes follow expand/contract (see **STRIPE Q9**). For real databases, I'd rather use an operator (CloudNativePG, Strimzi) or a managed service, which handle these steps.

2. 🔴🔥 Terraform state is huge (200MB) and plan takes 12 mins. How do you fix it? → **Split the state** into smaller stacks (network, cluster, apps per team) with `terraform state mv`/`removed`+`import` or **`moved` blocks**, use **`-target` only for emergencies**, **`-refresh=false`** for quick checks, **raise `-parallelism`**, and **remove unneeded data sources**.

    Ans: One huge state means every plan refreshes thousands of resources and everyone queues behind one lock. I'd split it by lifecycle and ownership: things that rarely change (VPC, IAM) separate from things that change often (apps), and per team. Outputs or SSM parameters pass values between stacks. Migration is done carefully with `terraform state mv` between states or `removed` + `import` blocks, checking that plans show no changes after each move.

3. 🔴🔥 Pods are Running but users see 503 errors. Where do you debug? → **503 = no ready backends**: **`kubectl get endpoints`** (empty?), **readiness probe failing**, **Service selector/labels mismatch**, **wrong targetPort**, **ingress pointing at the wrong service**, or the **upstream app returning 503**. See **SCENARIO QUICK-FIRE Q10**.

4. 🔴🔥 How do you manage secrets across 50+ services without exposing Vault access? → **Kubernetes auth in Vault** (pods log in with their **service account**, each role **limited to its own paths**), **External Secrets Operator** or the **Vault Agent injector**, **dynamic DB credentials**, **no Vault tokens in apps**. See **HASHICORP Q8** and **ZOMATO Q16**.

5. 🔴🔥 How do you design GitOps for multiple teams with independent releases? → **ArgoCD App-of-Apps / ApplicationSets**, **a repo (or folder) per team**, **AppProjects** limiting each team's namespaces and resources, a **separate platform repo** for cluster add-ons, and **each team promoting its own versions**. See **25-QUESTION SET Q20** and **AWS/EKS Q34**.

6. 🔴🔥 Image passed scans but got exploited. What did you miss? → Scans only find **known CVEs**. Missed: **runtime protection** (Falco/GuardDuty), **least-privilege RBAC and IAM**, **non-root + read-only filesystem + dropped capabilities + seccomp**, **NetworkPolicies** limiting movement, **secrets exposed in env**, **app-level bugs** (scanners don't catch logic flaws), **zero-days**.

7. 🔴🔥 How do you implement SLO-based alerting without alert fatigue? → Same as **PAYPAL Q14**.

8. 🔴🔥 CI builds 40 Docker images and takes 18 mins. How do you optimize? → **Build only changed images** (path filters / monorepo tools), **BuildKit with remote cache** (`--cache-from/--cache-to` registry), **matrix builds in parallel**, **shared base images**, **multi-stage with cache mounts**.

    ```bash
    docker buildx build --cache-from type=registry,ref=$REG/app:cache \
      --cache-to type=registry,ref=$REG/app:cache,mode=max -t $REG/app:$SHA --push .
    ```

9. 🔴🔥 How do you upgrade a Kubernetes cluster with zero downtime? → Same as **AWS/EKS Q37**, plus app readiness: **≥2 replicas**, **PDBs**, **readiness probes**, **graceful shutdown**, so **cordon/drain** moves pods without downtime.

10. 🔴🔥 Reduce cloud cost by 40% without impacting performance. Where do you start? → Same as **20-QUESTION CORE SET Q9**.

---

## INFOTECH

1. 🟡🔥 What is the importance of DevOps in the Software Development Life Cycle (SDLC)? → DevOps **joins development and operations** through **automation, shared ownership and fast feedback**: **faster, smaller, safer releases**, **fewer failures**, **faster recovery**. Measured with **DORA metrics** (deploy frequency, lead time, change failure rate, time to restore).

2. 🟡🔥 How is CI achieved? → **Developers merge small changes often** to the main branch; **every push triggers an automated build and tests**; **broken builds are fixed first**. Tools: Jenkins/GitHub Actions + tests + quality checks.

3. 🟡🔥 How do you ensure security and compliance in CI/CD? → Same as **20-QUESTION CORE SET Q10** and **STRIPE Q13**.

4. 🟡🔥 How does containerization work in deployments? → App **packaged as an image** → **pushed to a registry** → the orchestrator (Kubernetes/ECS) **pulls and runs** it; updates = **a new image tag**, rolled out gradually; **same image** in every environment.

5. 🟡🔥 Explain Blue-Green deployment. → Same as **MIXED Q131**.

6. 🟡🔥 What is self-healing in Kubernetes? → Same as **INTERNALS Q16**.

7. 🟡🔥 How would you troubleshoot an unreachable pod? → Same as **AWS/DOCKER BASICS Q19**.

8. 🟡 What are the use cases of Ansible? → **Configuration management** (packages, files, services on servers), **app deployment to VMs**, **patching**, **OS hardening**, **provisioning steps after Terraform**, **ad-hoc tasks across many hosts**. Agentless, over SSH. See **HCL TECH Q14–15**.

9. 🟡🔥 Explain Infrastructure as Code (IaC). → **Defining infrastructure in code files** (Terraform, CloudFormation) that are **versioned, reviewed and applied automatically**: **repeatable environments, no manual drift, history and rollback**.

10. 🟡🔥 What happens when you run "terraform init"? → **Sets up the backend** (connects to remote state), **downloads providers** (matching version constraints, writes **`.terraform.lock.hcl`**), **downloads modules**, creates the **`.terraform`** folder. Safe to run again; `-upgrade` gets newer allowed versions.

11. 🟡 What are the different Linux distributions? → **RHEL family**: RHEL, Rocky, AlmaLinux, CentOS Stream, **Amazon Linux**, Fedora (`dnf/yum`, `rpm`). **Debian family**: Debian, **Ubuntu** (`apt`, `deb`). Others: **SUSE**, **Alpine** (small, used in containers), Arch.

12. 🟡🔥 How do you check the performance of a Linux server? → Same as **MIXED Q3**.

13. 🟡🔥 What commands do you use to troubleshoot network issues in Linux? → **`ping`**, **`traceroute`/`mtr`**, **`dig`/`nslookup`**, **`curl -v`**, **`ss -tulpn`**, **`ip a` / `ip route`**, **`telnet`/`nc -zv`**, **`tcpdump`**. See **JUNIPER Q2**.

14. 🟡🔥 What kind of Bash scripts have you used in your project? → Real examples: **disk cleanup and alerts** (**WALMART Q2**), **service health check and restart** (**WALMART Q17**), **log rotation** (**BIRLASOFT Q2**), **backups to S3**, **certificate expiry checks** (**WELLS FARGO Q2**), **deployment helpers**.

15. 🟡 What AWS services have you worked with? → Same as **MIXED Q32**.

16. 🟡 Have you used both CloudFormation and Terraform? → Answer honestly: e.g. "**Mainly Terraform**; I've maintained **some CloudFormation stacks** (and CDK) for legacy services and Control Tower."

17. 🟡🔥 What is the difference between CloudFormation and Terraform? Which is better? → Differences: **MIXED Q83**. **Neither is better in general**: Terraform for **multi-cloud/SaaS** and modules; CloudFormation for **AWS-only teams wanting no state management**.

18. 🟡 If you are working specifically with AWS, which would you choose: CloudFormation or Terraform? → Usually **Terraform** (team skills, modules, also manages GitHub/Datadog/Kubernetes, clear `plan`). **CloudFormation/CDK** if the company is **AWS-only** and wants **AWS-managed state and support**. Show you understand the trade-off.

19. 🟡🔥 Write a simple Dockerfile for a Node.js application. →

    ```dockerfile
    FROM node:22-alpine
    WORKDIR /app
    COPY package*.json ./
    RUN npm ci --omit=dev
    COPY . .
    USER node
    EXPOSE 3000
    CMD ["node", "server.js"]
    ```

    Ans: Copying `package*.json` first means dependency installation is cached until dependencies change. `npm ci` installs exactly what's in the lock file. Running as the `node` user avoids root.

20. 🟡🔥 How would you write the same Dockerfile using a multi-stage build? → **Stage 1** installs all deps and **builds**; **stage 2** copies **only production deps and build output** into a slim image.

    ```dockerfile
    FROM node:22-alpine AS build
    WORKDIR /app
    COPY package*.json ./
    RUN npm ci
    COPY . .
    RUN npm run build && npm prune --omit=dev

    FROM node:22-alpine
    WORKDIR /app
    ENV NODE_ENV=production
    COPY --from=build --chown=node:node /app/node_modules ./node_modules
    COPY --from=build --chown=node:node /app/dist ./dist
    COPY --from=build --chown=node:node /app/package.json ./
    USER node
    EXPOSE 3000
    CMD ["node", "dist/server.js"]
    ```

21. 🟡🔥 Can you create a Jenkins pipeline for building and deploying the Docker image? →

    ```groovy
    pipeline {
      agent { label 'docker' }
      environment {
        REGISTRY = '123456789012.dkr.ecr.us-east-1.amazonaws.com'
        IMAGE    = "${REGISTRY}/web:${env.GIT_COMMIT.take(7)}"
      }
      stages {
        stage('Test')  { steps { sh 'npm ci && npm test' } }
        stage('Build') { steps { sh 'docker build -t $IMAGE .' } }
        stage('Scan')  { steps { sh 'trivy image --severity CRITICAL --exit-code 1 $IMAGE' } }
        stage('Push') {
          steps {
            sh 'aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin $REGISTRY'
            sh 'docker push $IMAGE'
          }
        }
        stage('Deploy to EKS') {
          when { branch 'main' }
          steps {
            sh 'aws eks update-kubeconfig --name prod-eks --region us-east-1'
            sh 'kubectl set image deployment/web web=$IMAGE -n prod'
            sh 'kubectl rollout status deployment/web -n prod --timeout=5m'
          }
        }
      }
      post { failure { echo "Build failed: ${env.BUILD_URL}" } }
    }
    ```

    Ans: The agent uses an IAM role (no stored keys). In a GitOps setup the last stage instead updates the manifest repo (see **AWS/EKS Q52**).

22. 🟡🔥 If an application is deployed to EKS and a pod fails, how would you investigate it? → **`kubectl get pods`** (status) → **`describe`** (events: scheduling, image pull, probes, OOM) → **`logs --previous`** → check **config/secrets, resources, node, dependencies**. See **COGNIZANT Q5**.

---

## TERRAFORM QUICK 5

1. 🔴🔥 How do you manage Terraform state securely in a multi-team environment? → **Separate state per team/component** (own S3 key or bucket), **IAM limiting each team to its own state**, **encryption + versioning + locking**, **apply only from CI**, share values through **outputs/SSM**, not by reading others' full state.

2. 🟡🔥 When would you use for_each instead of count in Terraform? → Same as **AWS/EKS Q71**.

3. 🔴🔥 How do you move existing resources into a module without recreating them? → Add **`moved` blocks** (TF 1.1+) from the old address to the new module address, run **`plan`** (should show **"moved", no destroy/create**), then apply. Older way: **`terraform state mv`**.

    ```hcl
    moved {
      from = aws_s3_bucket.logs
      to   = module.logging.aws_s3_bucket.this
    }
    ```

4. 🟡🔥 How do you detect and manage infrastructure drift in Terraform? → Same as **HCL TECH Q13**.

5. 🔴🔥 How do you enforce security and compliance checks before running terraform apply? → **Checkov/tfsec/Trivy** on code, **OPA/Conftest or Sentinel** on the **plan JSON**, **required PR review**, run in CI as **blocking gates** before apply. See **VISA Q11**.

---

## CAPGEMINI

1. 🟡🔥 Can you explain the CI/CD pipeline process from code commit to production deployment? → Same as **JUNIPER Q8**.

2. 🟡🔥 What are the common failure points in a CI/CD pipeline, and how do you address them? → **Flaky tests**, **dependency downloads** (cache/mirror), **runner disk/resources**, **expired credentials**, **environment differences**, **deploy health failures**. Fix: **retries for network steps**, **caching**, **ephemeral runners**, **OIDC**, **rollout checks**. See **DELL Q9**.

3. 🔴 How do you manage multi-cloud infrastructure using Terraform? → **One provider per cloud**, **cloud-specific modules behind a common interface**, **separate states per cloud/environment**, **same pipeline and policies**. See **SAP Q9**.

4. 🔴 How do you handle Terraform state management in multi-cloud projects? → **One backend** for all (e.g. **Terraform Cloud** or S3) or each cloud's own (S3 / Azure Blob / GCS), but **separate states per cloud and environment**, all **locked and encrypted**.

5. 🔴 What does "large-scale Kubernetes" mean in your experience, and how do you manage it? → Give **numbers** (clusters, nodes, services, teams). Manage with **GitOps (ApplicationSets)**, **standard add-ons per cluster**, **policies (Kyverno)**, **central monitoring**, **Karpenter**, **multi-tenancy (namespaces, quotas)**, **automated upgrades**.

6. 🟡🔥 How do you troubleshoot a failing Pod in Kubernetes? → Same as **COGNIZANT Q5**.

7. 🟡🔥 Can you explain Blue-Green deployment in Kubernetes? → **Two Deployments** (`app-blue`, `app-green`); the **Service selector** points at one (`version: blue`). Deploy green, test it, then **switch the selector** to green; switch back to roll back. Or use **Argo Rollouts `blueGreen`**.

    ```bash
    kubectl patch svc app -p '{"spec":{"selector":{"app":"web","version":"green"}}}'
    ```

8. 🟡🔥 How do you ensure Docker image consistency across environments? → **Build once**, **immutable tags/digests**, **promote the same image**, **pinned base images and lock files**, config via **env/ConfigMaps**, not rebuilt per env. See **AWS/EKS Q51**.

9. 🟡 Why did you integrate SonarQube into your CI/CD pipeline, and at what stage? → To **catch bugs, vulnerabilities and low coverage early** with a **quality gate**. Stage: **after unit tests** (needs coverage reports), **before building/publishing** the artifact. See **AWS/EKS Q54–58**.

10. 🟡🔥 How do you handle Terraform state drift caused by manual changes? → Same as **HCL TECH Q13**.

11. 🟡🔥 How do you make Terraform code reusable? → Same as **TERRAFORM SET Q10**.

12. 🟡 What monitoring and observability tools have you worked with? → Same as **MIXED Q96**.

13. 🟡🔥 How does Kubernetes handle traffic spikes? → **HPA adds pods** → if no room, **Cluster Autoscaler/Karpenter adds nodes** → Services spread traffic. Keep **headroom** (min replicas, overprovisioning pods) because new nodes take **1–2 min**. See **WALMART Q4**.

14. 🟡🔥 How do you perform rollbacks in Kubernetes deployments? → Same as **TECH MAHINDRA Q16**.

15. 🟡🔥 How does AWS handle traffic spikes? → **ALB scales automatically**, **ASG adds instances** (target tracking), **CloudFront caches** at the edge, **serverless** (Lambda, DynamoDB on-demand) scales itself, **SQS buffers** load. Pre-warm/schedule for **known events**.

16. 🟡🔥 What could cause errors when EC2 instances are running? → **Failed status checks**, **disk full**, **memory/OOM**, **app crash**, **SG/NACL rules**, **IAM role missing permissions**, **burstable CPU credits exhausted** (t3), **EBS throughput limits**, **dependency down**.

17. 🟡🔥 What is a real-time production issue you identified and how you troubleshooted it? → Same as **AWS/EKS Q87**.

---

## AWS MONITORING & VPC SET

1. 🟡🔥 Tell me something about yourself → Same as **INFOSYS Set 1 Q1**.

2. 🟡 What is the function in AWS Lambda → The **handler**: the function Lambda **calls for each event**, with `event` (input) and `context` (runtime info).

    ```python
    def lambda_handler(event, context):
        name = event.get("name", "world")
        return {"statusCode": 200, "body": f"Hello {name}"}
    ```

3. 🟡🔥 Tell me types of routing policies in Route 53 → Same as **AWS/EKS Q30**.

4. 🟡 What is the difference between Terraform and CloudFront → **Different things**: **Terraform** is an **IaC tool**; **CloudFront** is AWS's **CDN service**. (Likely meant **CloudFormation** → see **MIXED Q83**.)

5. 🟡🔥 Why we use terraform import command → To **bring existing (manually created) resources under Terraform** without recreating them. See **TERRAFORM SET Q1**.

6. 🔴 Explain how CNI works in Kubernetes → kubelet calls the **CNI plugin** when a pod starts: it **creates the network interface** in the pod's namespace, **assigns an IP** (IPAM) and **sets up routes**. **VPC CNI** gives **real VPC IPs** from ENIs; **Calico/Cilium** use overlays or BGP/eBPF. See **DELL Q6**.

7. 🟡 Can I know how much experience you have in monitoring and logging → Give **years and specifics**: "**3 years**: Prometheus/Grafana for EKS, CloudWatch for AWS services, Loki/Fluent Bit for logs, PagerDuty for on-call; I built our SLO dashboards."

8. 🟡🔥 You are experiencing high CPU utilization on your EC2 instances; how would you use CloudWatch to troubleshoot? → **CPUUtilization** graph (when did it start, all instances or one?), compare with **request count/ALB metrics**, **CPUCreditBalance** (t-type), **CloudWatch agent** for **per-process** data (procstat), **Logs Insights** for errors at that time, then **SSM Session Manager** to `top` on the host.

9. 🟡🔥 How would you set up Prometheus to monitor a custom application that you've developed → **Instrument** the app with a **client library** (expose **`/metrics`**: counters, histograms), **deploy a ServiceMonitor** (or scrape config), add **alert rules** and **Grafana dashboards**.

    ```python
    from prometheus_client import Counter, Histogram, start_http_server
    REQUESTS = Counter("app_requests_total", "Requests", ["endpoint", "status"])
    LATENCY  = Histogram("app_request_seconds", "Latency", ["endpoint"])
    start_http_server(8000)   # exposes /metrics
    ```
    ```yaml
    apiVersion: monitoring.coreos.com/v1
    kind: ServiceMonitor
    metadata: { name: myapp, labels: { release: kube-prometheus-stack } }
    spec:
      selector: { matchLabels: { app: myapp } }
      endpoints: [{ port: metrics, interval: 30s }]
    ```

10. 🟡 You need a Grafana alert when CPU of a specific EC2 instance exceeds 90%; how would you configure it? → **Data source**: CloudWatch (or node-exporter). **Query**: `CPUUtilization` with `InstanceId` = the instance, **Average 5m**. **Condition**: `> 90` **for 5m**. **Contact point**: Slack/email/PagerDuty via **notification policy**.

    ```promql
    100 - avg by (instance) (rate(node_cpu_seconds_total{mode="idle", instance="10.0.1.15:9100"}[5m])) * 100 > 90
    ```

11. 🔴 How do you approach troubleshooting a VPC-related issue? → **Define the path** (source → destination, port) → check each hop: **route tables**, **SG**, **NACL**, **IGW/NAT/endpoint**, **DNS** → use **VPC Reachability Analyzer** and **Flow Logs** (ACCEPT/REJECT) → test with `nc`/`curl`.

    ```bash
    aws ec2 create-network-insights-path --source i-0abc --destination i-0def --protocol tcp --destination-port 5432
    ```

12. 🔴 How do you troubleshoot subnet issues such as insufficient IP addresses or overlapping CIDR blocks? → **IPs**: check **available IPs**, find **who uses them** (ENIs, EKS pods), **add subnets / secondary CIDR**, **prefix delegation**. **Overlap**: blocks peering/TGW; **re-IP** the smaller VPC, or use **PrivateLink / private NAT** to bridge. Prevent with an **IPAM plan**.

    ```bash
    aws ec2 describe-subnets --query "Subnets[].{id:SubnetId,cidr:CidrBlock,free:AvailableIpAddressCount}" --output table
    ```

13. 🔴 Your company has multiple VPCs for different teams or environments; how would you manage and optimize them? → **Transit Gateway hub**, **AWS IPAM** for non-overlapping CIDRs, **shared VPC (RAM)** for central networking, **centralised egress and VPC endpoints** to cut NAT costs, **all in Terraform**.

14. 🔴🔥 What is RDS; your RDS database is under heavy load. What are your options to scale? → **RDS** = **managed relational DB** (backups, patching, Multi-AZ). Scale: **find slow queries** first (Performance Insights), **read replicas** for reads, **caching** (ElastiCache), **RDS Proxy** for connections, **vertical scaling** (bigger class), **storage IOPS (gp3/io2)**, **Aurora** (auto-scaling replicas, Serverless v2).

15. 🔴 Implement a complete CI/CD pipeline on AWS using AWS services → **CodeCommit/GitHub → CodePipeline** orchestrates → **CodeBuild** (test, build, push to **ECR**) → **CodeDeploy** (EC2/ECS blue-green) or EKS deploy → **CloudWatch/SNS** notifications; **IAM roles**, **Secrets Manager**. Choose them for **AWS-native integration, no servers**.

16. 🟡🔥 What is the recent problem you had to resolve with respect to EKS → Same as **AWS/EKS Q39**.

17. 🔴 How do you ensure the quality and reliability of a CI/CD pipeline, and what metrics do you use? → **Automated tests at every stage**, **rollback mechanism**, **everything automated**, **monitoring**, **safe deploy strategies**. Metrics: **DORA** (deploy frequency, lead time, change failure rate, MTTR) + **pipeline success rate**, **duration**, **flaky test rate**.

---

## SCENARIO SET — GIT, AWS, K8s, ANSIBLE

1. 🟡🔥 Can you brief yourself, your project and responsibilities? → Same as **INFOSYS Set 1 Q1** and **MIXED Q138**.

2. 🟡🔥 How do you migrate a Git repo (e.g. GitHub to GitLab) along with its commit history? → **`git clone --mirror`** (all branches, tags, history) → **create the empty target repo** → **`git push --mirror`** → update CI, webhooks, protections, and **switch remotes**. (GitLab also has a built-in **import from GitHub** that brings issues/PRs.)

    ```bash
    git clone --mirror https://github.com/org/app.git
    cd app.git
    git push --mirror https://gitlab.com/org/app.git
    ```

3. 🟡🔥 Application on AWS EC2 behind the load balancer suddenly unavailable; how do you troubleshoot? → **Target group health** first → if unhealthy: **instance status, app process, port, health check path**, **SG from ALB** → if healthy: **listener rules, ALB SG, DNS, certificate**. See **MIXED Q90**.

4. 🟡🔥 AWS billing increased suddenly; how do you identify the costs? → Same as **HARD 10 Q3**.

5. 🟡 A developer asks for an EC2 instance for local deployment; how will you provide it and what type? → **Self-service via Terraform/Service Catalog template**: **small burstable (t3/t4g.medium)**, **private subnet**, **SSM access (no SSH keys)**, **tags (owner, expiry)**, **auto-stop at night**, **budget alert**. Or suggest **a dev namespace/Codespaces** instead.

6. 🟡🔥 In Kubernetes a pod is going into CrashLoopBackOff; how do you troubleshoot? → Same as **COGNIZANT Q5**.

7. 🟡🔥 Kubernetes deployment done successfully but unable to access the application externally? → Same as **AWS/DOCKER BASICS Q19**, plus **Service type/LB created** (`kubectl get svc` EXTERNAL-IP), **ingress controller**, **LB security groups**, **DNS record**.

8. 🟡🔥 When a Kubernetes node fails, what will happen? → The **node controller** marks it **NotReady**; after about **5 minutes** pods get **evicted** (taint `unreachable`) and **ReplicaSets recreate them** on healthy nodes; **StatefulSet pods wait** (to avoid two copies); the **autoscaler may replace** the node.

9. 🟡🔥 In pod configuration, what should we do from a production perspective? → **Requests and limits**, **readiness/liveness/startup probes**, **≥2 replicas + PDB**, **anti-affinity/topology spread**, **non-root securityContext**, **resource-appropriate image tags (no `latest`)**, **graceful shutdown (preStop)**, **config/secrets externalised**, **labels**, **service account with least privilege**.

    ```yaml
    securityContext: { runAsNonRoot: true, readOnlyRootFilesystem: true, allowPrivilegeEscalation: false }
    resources: { requests: { cpu: 250m, memory: 256Mi }, limits: { memory: 512Mi } }
    readinessProbe: { httpGet: { path: /ready, port: 8080 }, periodSeconds: 5 }
    livenessProbe:  { httpGet: { path: /live,  port: 8080 }, initialDelaySeconds: 20 }
    lifecycle: { preStop: { exec: { command: ["sleep", "10"] } } }
    ```

10. 🟡🔥 What is Git, why are we using it, and what is a branching strategy? → **Git** = **distributed version control**: history, collaboration, branches, rollback. **Strategies**: **trunk-based** (short branches, merge to main often; best for CI/CD), **GitFlow** (develop/release/hotfix; for scheduled releases), **GitHub flow** (feature branch + PR to main).

11. 🟡🔥 How do you write YAML to create a CI/CD pipeline from scratch to test and deploy from Dev to UAT? →

    ```yaml
    name: ci-cd
    on: { push: { branches: [main] } }
    permissions: { id-token: write, contents: read }
    jobs:
      test:
        runs-on: ubuntu-latest
        steps:
          - uses: actions/checkout@v4
          - run: npm ci && npm test
      build:
        needs: test
        runs-on: ubuntu-latest
        outputs: { image: "${{ steps.img.outputs.image }}" }
        steps:
          - uses: actions/checkout@v4
          - uses: aws-actions/configure-aws-credentials@v4
            with: { role-to-assume: arn:aws:iam::123456789012:role/gha-build, aws-region: us-east-1 }
          - uses: aws-actions/amazon-ecr-login@v2
          - id: img
            run: |
              IMAGE=123456789012.dkr.ecr.us-east-1.amazonaws.com/web:${GITHUB_SHA::7}
              docker build -t $IMAGE . && docker push $IMAGE
              echo "image=$IMAGE" >> $GITHUB_OUTPUT
      deploy-dev:
        needs: build
        runs-on: ubuntu-latest
        environment: dev
        steps: [{ run: "echo deploy ${{ needs.build.outputs.image }} to dev" }]
      deploy-uat:
        needs: deploy-dev
        runs-on: ubuntu-latest
        environment: uat          # required reviewers configured on this environment
        steps: [{ run: "echo deploy ${{ needs.build.outputs.image }} to uat" }]
    ```

12. 🟡 What is Maven and explain about repositories → **Java build tool**: `pom.xml` defines **dependencies, build lifecycle** (validate → compile → test → package → verify → install → deploy). Repositories: **local** (`~/.m2`), **central** (public), **remote/private** (Nexus/Artifactory: release + snapshot).

13. 🟡🔥 Deploy an application on 100 servers using Ansible; how? → **Inventory** with groups, **playbook/role** for the app, **`serial`** for **rolling batches**, **`max_fail_percentage`**, **health check** after each batch, **remove from LB during update**, run with **`--check`** first, **forks** for speed.

    ```yaml
    - hosts: web
      serial: "20%"
      max_fail_percentage: 10
      become: true
      tasks:
        - name: Deploy new version
          unarchive: { src: "app-{{ version }}.tar.gz", dest: /opt/app }
          notify: restart app
        - name: Wait for health
          uri: { url: "http://localhost:8080/health", status_code: 200 }
          retries: 10
          delay: 5
      handlers:
        - name: restart app
          systemd: { name: app, state: restarted }
    ```

14. 🟡🔥 Docker containers stopped suddenly after starting; how do you troubleshoot? → Same as **COGNIZANT Q4**.

15. 🟡🔥 Jenkins pipeline deployment failed in production but works in Dev; how do you troubleshoot and fix it? → Same as **CULTURE Q3** (env differences): **credentials/permissions for prod**, **config values**, **network access**, **versions**, **resource limits**.

16. 🟡🔥 What is ArgoCD and why are we using it? → A **GitOps continuous delivery tool for Kubernetes**: **syncs the cluster with Git**, shows **sync/health status**, **self-heals drift**, **easy rollback**, **no cluster creds in CI**. See **25-QUESTION SET Q19**.

17. 🟡🔥 What is GitOps → Same as **20-QUESTION CORE SET Q11**.

---

## AWS SERVICES SET (Lambda, S3, ELB)

1. 🟡🔥 What is the role of IAM roles and policies? → Same as **AWS/EKS Q1**.

2. 🟡🔥 Can you explain the Terraform plan and its purpose? → Same as **AWS/DOCKER BASICS Q14**.

3. 🟡🔥 What is AWS Lambda, and how does it work? → Same as **MISC Q2**. Works by: **event → Lambda service starts (or reuses) an execution environment** (cold vs warm start) → runs the **handler** → returns.

4. 🟡 How do you invoke a Lambda function, and where do you configure it? → **Sync** (API Gateway, ALB, SDK `Invoke`), **async** (S3, SNS, EventBridge), **event source mappings** (SQS, Kinesis, DynamoDB streams), **function URLs**. Configured as **triggers** in the console / Terraform (`aws_lambda_permission`, `aws_lambda_event_source_mapping`).

5. 🟡 Can you describe how Lambda handles scaling and event-based invocations? → **One environment per concurrent request**; scales **automatically** up to the **account concurrency limit** (1,000 default); **reserved concurrency** caps a function, **provisioned concurrency** avoids cold starts. Async events have **retries + DLQ/destinations**; SQS polling scales with queue depth.

6. 🟡 What is Amazon CloudWatch, and have you configured any custom metrics? → **Monitoring service** (metrics, logs, alarms, dashboards). Custom metrics: **`PutMetricData`**, the **CloudWatch agent** (memory, disk), **EMF** in logs, **metric filters** on logs.

    ```bash
    aws cloudwatch put-metric-data --namespace MyApp --metric-name QueueBacklog --value 42 --dimensions Env=prod
    ```

7. 🟡 What metrics are available on your CloudWatch dashboard? → **EC2** (CPU, network, status checks; memory/disk via agent), **ALB** (requests, 5xx, target response time, healthy hosts), **RDS** (CPU, connections, free storage, read/write latency), **Lambda** (invocations, errors, duration, throttles), **custom app metrics**.

8. 🟡 How do you configure CPU utilization on your CloudWatch dashboard? → Dashboard → **Add widget** → **Line** → **EC2 › Per-Instance Metrics › CPUUtilization** → pick instances, **statistic Average, period 1–5 min**. Or as code with Terraform `aws_cloudwatch_dashboard`.

9. 🟡 How do you attach an SSL certificate to an S3 bucket? → **You can't directly**. S3 endpoints use AWS's certificate. For a **custom domain with HTTPS**, put **CloudFront** in front with an **ACM certificate (us-east-1)** and use **Origin Access Control** to the bucket.

10. 🟡🔥 What type of encryption have you implemented in your project? → **At rest**: **SSE-S3/SSE-KMS** (S3), **KMS** for EBS, RDS, Secrets Manager, EKS secrets. **In transit**: **TLS** (ACM on ALB/CloudFront, HTTPS-only bucket policies), **mTLS** in the mesh. **Customer-managed KMS keys** with rotation for sensitive data.

11. 🟡 If an S3 bucket has a read-only policy, can you modify objects in the bucket? → **Not through that policy**. But effective access = **all policies combined**: if your **IAM policy allows `s3:PutObject`** and nothing **explicitly denies** it, you **can**. Only an **explicit Deny** guarantees read-only.

12. 🟡 Why did you choose Terraform over Boto3 for infrastructure provisioning? → **Boto3 is imperative** (you code every step, handle existing resources, ordering, errors). **Terraform is declarative**: **state, plan/diff, dependency graph, idempotent**, modules. Boto3 is for **automation scripts**, not managing infrastructure.

13. 🟡🔥 What is a Content Delivery Network (CDN), and how does it work? → A network of **edge servers** that **cache content close to users**; requests go to the **nearest edge**; **hit** = served from cache, **miss** = fetched from the **origin** and cached. See **INTERNALS Q13**.

14. 🟡 Have you created a Jenkins pipeline for your project? → Yes: see **INFOTECH Q21** for an example and explain **your stages**.

15. 🟡 How do you attach policies to IAM users, either individually or by group? → **Best practice: groups** (attach policy to a group, add users to it); individually via **attach-user-policy**; **better still: SSO + permission sets** and **roles**, no IAM users.

    ```bash
    aws iam attach-group-policy --group-name devs --policy-arn arn:aws:iam::aws:policy/ReadOnlyAccess
    aws iam add-user-to-group --group-name devs --user-name jane
    ```

16. 🟡🔥 What type of deployment strategies are you using in your project? → Name **which and where**: e.g. "**Rolling updates** for most services, **canary with Argo Rollouts** for the payments API, **blue-green** (CodeDeploy) for legacy EC2 apps."

17. 🟡 Have you used any tools to create customized Amazon Machine Images (AMIs)? → **Packer** (HCL templates + Ansible/shell provisioners) or **EC2 Image Builder** (managed pipelines, scheduled, with tests). Golden AMIs with **hardening, agents, patches**.

    ```hcl
    source "amazon-ebs" "base" {
      region        = "us-east-1"
      instance_type = "t3.small"
      source_ami_filter { filters = { name = "al2023-ami-*-x86_64" }, owners = ["amazon"], most_recent = true }
      ssh_username  = "ec2-user"
      ami_name      = "golden-al2023-{{timestamp}}"
    }
    build {
      sources = ["source.amazon-ebs.base"]
      provisioner "shell" { inline = ["sudo dnf -y update", "sudo dnf -y install amazon-cloudwatch-agent"] }
    }
    ```

18. 🟡🔥 What is connection draining, and how does it work? → (**Deregistration delay** on ALB/NLB.) When a target is **deregistered or unhealthy**, the LB **stops sending new requests** but **lets in-flight requests finish** for up to the delay (default **300s**), then closes them. Set it to match your **longest request**.

19. 🟡🔥 How does an Elastic Load Balancer (ELB) distribute traffic? → Same as **INTERNALS Q12**.

20. 🟡🔥 What is auto-scaling, and how does it work? → Same as **BIRLASOFT Q11**.

---

## LINUX / NETWORK / K8s MIXED SET (20 Qs)

1. 🟡🔥 Can you introduce yourself and your day-to-day activities? → **INFOSYS Set 1 Q1** and **Q2**.

2. 🟡🔥 Give me 5 Linux commands you use day to day → **`ss -tulpn`**, **`journalctl -u`**, **`df -h` / `du -sh`**, **`grep`/`awk`**, **`top`/`htop`**, plus **`systemctl`** and **`curl`**. Say **what you use each for**.

3. 🟡🔥 A Java app runs on port 8089 and you want to deploy on the same port; how do you check which app is using it? → **`ss -lntp | grep :8089`**, **`lsof -i :8089`**, or **`fuser 8089/tcp`**; then stop it or choose a different port. See **BIRLASOFT Q1**.

4. 🟡🔥 What are inodes in Linux? → A data structure storing a file's **metadata** (owner, permissions, size, timestamps, **pointers to data blocks**), everything **except the name**. Each filesystem has a **fixed number**; **many small files** can exhaust inodes while space remains (`df -i`).

5. 🟡 What are iptables? → The **Linux kernel firewall** tool (netfilter): **tables** (filter, nat, mangle) → **chains** (INPUT, OUTPUT, FORWARD, PREROUTING, POSTROUTING) → **rules** (match + ACCEPT/DROP/DNAT). Used by **Docker and kube-proxy** too. Modern replacement: **nftables**.

    ```bash
    iptables -A INPUT -p tcp --dport 22 -s 10.0.0.0/16 -j ACCEPT
    iptables -A INPUT -p tcp --dport 22 -j DROP
    iptables -L -n -v
    ```

6. 🟡🔥 Explain cron jobs and why they're used; explain grep and sed with examples. → **cron** = **scheduled tasks** (backups, cleanup, reports); format **`min hour day month weekday command`**. **grep** = **search text**; **sed** = **stream edit** (replace, delete lines).

    ```bash
    0 2 * * * /opt/scripts/cleanup.sh           # daily 2 AM
    grep -i "error" /var/log/app.log | grep -v "health"
    grep -rn "db_host" /etc/app/
    sed -i 's/8080/9090/g' /etc/app/config.ini   # replace in place
    sed -n '10,20p' file.txt                     # print lines 10-20
    ```

7. 🔴🔥 Explain the flow of execution when you run a kubectl command. Which components are involved? → Same as **INTERNALS Q2**: **kubectl → kubeconfig → API server (authn, authz, admission) → etcd → controllers/scheduler → kubelet → container runtime**.

8. 🟡🔥 How many types of Services are there in K8s, and when to use which? → Same as **MIXED Q40**.

9. 🟡🔥 And what does Ingress do? → Same as **MIXED Q41**.

10. 🟡🔥 How to stop pod-to-pod communication within the namespace? → A **default-deny NetworkPolicy** (needs a CNI that enforces it), then allow only what's needed.

    ```yaml
    apiVersion: networking.k8s.io/v1
    kind: NetworkPolicy
    metadata: { name: default-deny, namespace: prod }
    spec:
      podSelector: {}
      policyTypes: [Ingress, Egress]
    ```

11. 🔴 If you were given a task to deploy a CockroachDB database in K8s, how will you do it? → Use the **official operator or Helm chart**: **StatefulSet**, **PVCs** (gp3 StorageClass), **3+ replicas spread across AZs**, **TLS certificates**, **PDB**, **headless service**, **resource requests**, **backups to S3**, **monitoring** (Prometheus endpoint).

12. 🟡🔥 Do you know VPC peering and Transit Gateway? If A↔B and B↔C are peered, can traffic flow A to C? → **No**: **peering is not transitive**. You'd need **A↔C peering** or a **Transit Gateway**, which **is** a hub where attached VPCs can route to each other (controlled by TGW route tables).

13. 🟡🔥 Difference between NACLs and Security Groups? → Same as **TECH MAHINDRA Q11**.

14. 🔴 You denied an ex-employee's IP with priority 101 and an allow rule exists at priority 95; which wins? → (NACL / NSG logic) **Lowest number is evaluated first and the first match wins**: rule **95 (allow) matches first**, so **traffic is allowed**. Fix: give the **deny a lower number** (e.g. 90) than the allow.

15. 🟡🔥 Explain the types of load balancers in the cloud → **ALB** (L7 HTTP), **NLB** (L4 TCP/UDP), **GWLB** (inline firewalls/appliances), **CLB** (legacy). Azure: **Application Gateway, Load Balancer, Front Door**. See **MIXED Q16**.

16. 🟡 On a Zoom call, which load balancer is being used? → Real-time audio/video uses **UDP**, so an **L4 load balancer (NLB-type)** is likely for media; **L7 (ALB)** for web/API signalling. Point: **protocol decides the LB type**.

17. 🟡 Which of these load balancers acknowledges that the packets were received? → None "acknowledge" themselves; **TCP** does (ACKs). An **NLB with TCP listeners** carries TCP traffic with acknowledgements, **UDP listeners don't**. **ALB** terminates TCP/HTTP and responds. Explain the **TCP vs UDP** difference.

18. 🟡🔥 How do you create and deploy a CI/CD pipeline across environments? How many stages, with security in mind? → Same as **JUNIPER Q8** with **security stages**: **secret scan → SAST → SCA → build → image scan → sign → deploy dev → DAST → approval → prod**.

19. 🟡🔥 How do you monitor memory in EC2 instances? → Memory **isn't a default EC2 metric**; install the **CloudWatch agent** (`mem_used_percent`) or **node-exporter**, then alarm on it.

    ```json
    { "metrics": { "metrics_collected": { "mem": { "measurement": ["mem_used_percent"] }, "disk": { "measurement": ["used_percent"], "resources": ["/"] } } } }
    ```

20. 🟡 Do you have experience in Python? Where have you used it? → Examples: **Boto3 automation** (stop idle instances, clean snapshots, tag reports), **Lambda functions**, **health-check scripts**, **log parsing**, **API integrations** (Slack, Jira).

    ```python
    import boto3
    ec2 = boto3.client("ec2")
    for s in ec2.describe_snapshots(OwnerIds=["self"])["Snapshots"]:
        if (datetime.now(timezone.utc) - s["StartTime"]).days > 90:
            ec2.delete_snapshot(SnapshotId=s["SnapshotId"])
    ```

---

## EKS / CI-CD DEEP SET (17 Qs)

1. 🟡🔥 Can you introduce yourself? → Same as **INFOSYS Set 1 Q1**.

2. 🔴🔥 You've optimised CI/CD for microservices; explain the high-level pipeline → Same as **ERICSSON Q8** and **MYNTRA Q8**: **shared templates**, **path-based triggers per service**, **parallel builds with cache**, **GitOps deploy**.

3. 🟡 What is the trigger point of the pipeline? → **Webhook on push/PR** (PR → CI checks; merge to main → build and deploy), plus **tags** for releases, **schedules** for nightly scans, **manual dispatch** for hotfixes.

4. 🟡🔥 How do you deploy the application onto EKS? → **CI pushes image to ECR → updates the manifest/Helm values in the GitOps repo → ArgoCD syncs to EKS**. See **AWS/EKS Q52**.

5. 🔴🔥 Every test passed but the pod is crash-looping; is there an alert for that? → Yes: **pipeline waits for rollout/health** (fails and rolls back), plus **Prometheus alerts** on **`kube_pod_container_status_waiting_reason{reason="CrashLoopBackOff"}`** and **restart rate**, and **ArgoCD notifications** on Degraded health.

    ```promql
    increase(kube_pod_container_status_restarts_total[10m]) > 3
    ```

6. 🟡 What versions of EKS are you using currently? → Same as **AWS/EKS Q14**.

7. 🔴🔥 How can you upgrade production EKS from 1.33 to 1.34? Steps? → Same as **AWS/EKS Q37**: **check deprecated APIs and add-on compatibility** → **upgrade non-prod first** → **control plane** → **add-ons** → **node groups/Karpenter AMIs** → **verify** (see **INFOSYS Set 3 Q7**).

8. 🔴 How do you update cloud native tools (e.g. the nginx ingress controller) that aren't compatible? → **Check the compatibility matrix**, **upgrade the tool first** (before the cluster) to a version supporting both, **test in staging**, **Helm upgrade with pinned version**; if no compatible version exists (ingress-nginx is retired), **migrate** to an alternative (ALB controller, Gateway API) by running both in parallel and moving hosts gradually.

9. 🟡🔥 Difference between terraform taint and terraform destroy? → **taint** (now `apply -replace`) = **recreate one resource** on the next apply. **destroy** = **delete all resources** in the configuration (or `-target` ones).

10. 🟡🔥 How do you handle sensitive information in Terraform? → Same as **TERRAFORM SET Q2**.

11. 🔴🔥 User hits abc.com (public), backend on EKS. What happens until it reaches the pod? → **DNS** (Route 53 alias → ALB) → **TLS at ALB** (ACM) → **listener rule** → **target group** (pod IPs with `target-type: ip`, or NodePort) → **pod**. With ingress-nginx: **NLB → nginx pods → Service → pod**. CoreDNS and kube-proxy are involved for internal calls.

12. 🔴 What alert rules/metrics do you use to monitor the cluster, apart from CPU, memory and disk? → **Pod restarts / CrashLoop**, **pods Pending**, **node NotReady**, **deployment replicas unavailable**, **HPA at max**, **PVC almost full**, **API server latency/errors**, **etcd health**, **CoreDNS errors/latency**, **certificate expiry**, **job failures**, **ingress 5xx rate**.

13. 🔴🔥 How do you make an already-deployed cluster secure? → Same as **MIXED Q117**, applied gradually: **audit first** (kube-bench, Kubescape), **private endpoint**, **RBAC cleanup**, **PSS in warn → enforce**, **NetworkPolicies**, **secrets encryption**, **image policies**, **runtime detection**.

14. 🟡 What do you call the security constraints in YAML? → **`securityContext`** (pod/container level: runAsNonRoot, capabilities, readOnlyRootFilesystem), enforced cluster-wide by **Pod Security Standards / Pod Security Admission** (older: **PodSecurityPolicy**, removed in 1.25).

15. 🔴🔥 What measures did you use to optimise cost? → Same as **20-QUESTION CORE SET Q9**.

16. 🔴🔥 You're alone on a Saturday night; the client says servers go down in 20–25 min and asks you to deploy v1.6 now. What do you do? → **Clarify the impact** quickly, **check v1.6 is tested/approved** (staging, release notes), **inform the manager/on-call lead** even if on leave (escalation path), **deploy with the normal pipeline using a safe strategy** (canary/rolling with **rollback ready**), **monitor closely**, **document everything**. If v1.6 isn't tested, propose a **safer mitigation** (scale, rollback, hotfix).

    Ans: Show judgement: urgency doesn't mean skipping safety. I'd confirm the client's issue and whether v1.6 really fixes it, follow the emergency change process (log it, inform the manager via the escalation number), deploy through the pipeline rather than by hand, keep v1.5 ready to roll back, watch metrics during and after, and write up the incident afterwards.

17. 🟡 How are you using GitHub (GitOps) principles in your organization? → **Declarative** configs, **versioned in Git**, **pulled automatically** by ArgoCD, **continuously reconciled**; **PRs for every change**, **branch protection**, **CODEOWNERS**, **rollback by revert**.

---

## LAMBDA / JENKINS / ACCOUNTS SET (22 Qs)

1. 🟡🔥 Describe the different types of Load Balancers with examples. → Same as **LINUX/NETWORK/K8s Q15**: ALB (websites, microservices), NLB (gaming, IoT, TCP), GWLB (firewalls).

2. 🟡🔥 What is the maximum runtime for a Lambda function? → **15 minutes** (900 seconds).

3. 🟡 What is the maximum memory size for a Lambda function? → **10,240 MB (10 GB)**; CPU scales with memory. Ephemeral `/tmp` up to **10 GB**.

4. 🟡 How can you increase the runtime for a Lambda function? → Raise the **timeout up to 15 min**. Beyond that: **split the work** (Step Functions, SQS fan-out), or use **ECS Fargate / AWS Batch** for long jobs. **More memory** also gives more CPU, so it may finish faster.

5. 🟡 What automations have you performed using Lambda? → Examples: **stop/start dev instances on schedule**, **delete old snapshots/AMIs**, **S3 upload processing**, **Slack alerts from SNS/CloudWatch**, **auto-tagging resources** (from CloudTrail events), **rotating secrets**.

6. 🟡 Why did you choose Terraform over CloudFormation? → Same as **INFOTECH Q18**.

7. 🟡 What modules have you used in your Lambda function? → Python: **boto3**, **json**, **os**, **datetime**, **logging**, **requests** (packaged in a **layer** or zip), **aws-lambda-powertools** (logging, tracing, metrics).

8. 🟡 Have you created an SNS topic for your project? → Yes: e.g. **alarm notifications** (CloudWatch → SNS → email/Slack via Lambda/Chatbot), **fan-out to SQS queues**; with **encryption (KMS)** and **access policies**.

9. 🔴🔥 You've exhausted IP addresses in your VPC; how would you provision new resources? → **Add a secondary CIDR** to the VPC and create new subnets, **use larger subnets** for new workloads, for EKS **prefix delegation / custom networking (100.64.0.0/10)**, **clean up unused ENIs/IPs**, or a **new VPC connected via TGW**.

10. 🟡 What is Groovy, and how is it used in Jenkins? → A **JVM scripting language**; **Jenkinsfiles and shared libraries are written in Groovy** (declarative DSL or scripted).

11. 🟡 Why do you use Groovy in Jenkins, and where do you save Jenkinsfiles? → Because **Jenkins Pipeline is a Groovy DSL** (logic, loops, functions in `script {}` and shared libraries). Jenkinsfiles live **in the root of the application repo** (versioned with the code); shared libraries in their **own repo**.

12. 🟡🔥 What is Ansible, and what is its purpose? → **Agentless automation tool** (SSH/WinRM) for **configuration management, app deployment and orchestration**, idempotent. See **INFOTECH Q8**.

13. 🟡 What language do you use in Ansible? → **YAML** for playbooks, **Jinja2** for templates and expressions; modules are written in **Python**.

14. 🟡🔥 Where do you run Terraform code, remotely or locally? → **Remotely**: in **CI/CD** (GitHub Actions/Jenkins/Atlantis/Terraform Cloud) with **remote state** and **OIDC roles**. **Locally only `plan` in dev/sandbox**, never apply to prod from a laptop.

15. 🟡🔥 What is the purpose of access keys and secret keys in AWS? → **Long-term credentials for programmatic access** (CLI/SDK) as an IAM user. **Avoid them**: use **roles, SSO (`aws sso login`), OIDC** for temporary credentials; if used, **rotate** and **never commit**.

16. 🟡🔥 What are Terraform modules, and have you used any? → Same as **AWS/EKS Q70** and **MIXED Q85**.

17. 🟡 What environments have you set up for your project? → e.g. **dev, QA/test, staging/UAT, prod** (+ **DR** region), each with **its own account, state and pipeline stage**.

18. 🟡🔥 Do you use the same AWS account for all environments? → **No**: **separate accounts per environment** (blast radius, IAM separation, billing clarity), managed with **Organizations/Control Tower**. See **AWS/EKS Q6**.

19. 🟡 Do you have separate Jenkins servers for each environment? → Usually **one controller** with **agents per environment/account** (prod agents in the prod network with limited roles), **folder-based permissions**. Separate controllers only for **strict compliance**.

20. 🟡 Where do you write and save your Lambda function code? → **In Git** (its own repo or a folder in the service repo), **deployed by CI** with **Terraform / SAM / Serverless Framework** (zip in S3 or container image in ECR), never edited in the console.

21. 🔴🔥 How do you manage cost optimization in cloud services? → Same as **20-QUESTION CORE SET Q9**, plus **ongoing practice**: **tags and showback per team**, **budgets and anomaly alerts**, **monthly reviews**.

22. 🟡 Do you have any questions for me? → **Always ask 2–3**: "What does the **first 90 days** look like?", "What are the **biggest challenges** for the platform team now?", "How are **on-call and incidents** handled?", "What's the **tech roadmap** for the next year?"

---

## DOCKER / K8s / AWS FUNDAMENTALS (25 Qs)

1. 🟡🔥 What is multi-stage build in Docker? → Same as **TECH MAHINDRA Q3**.

2. 🟡🔥 How will you handle secrets in a Docker image? → **Never bake them in** (ENV/COPY/ARG all end up in layers or history). **Build-time**: **BuildKit secret mounts**. **Run-time**: inject via **env from a secret manager**, **mounted files** (K8s Secrets/ESO).

    ```dockerfile
    # syntax=docker/dockerfile:1
    RUN --mount=type=secret,id=npmrc,target=/root/.npmrc npm ci
    ```
    ```bash
    docker build --secret id=npmrc,src=$HOME/.npmrc -t app .
    ```

3. 🟡 What happens to the application if the Docker container is stopped? → The **process gets SIGTERM** (then SIGKILL after 10s) and **stops serving**; the container's **writable layer data stays** until it's **removed** (`docker rm`), but data **not in a volume is lost** on removal. Restart policies (`--restart unless-stopped`) can bring it back.

4. 🟡 How to see the running containers in Docker? → **`docker ps`** (running), **`docker ps -a`** (all, including stopped).

5. 🟡 How to run a stopped container? → **`docker start <name|id>`** (add `-a` to attach). `docker run` creates a **new** container.

6. 🟡🔥 How can you troubleshoot a failed container? → Same as **COGNIZANT Q4**.

7. 🟡🔥 What is the difference between ConfigMap and Secrets in K8s? → **ConfigMap** = **non-sensitive config** (plain text). **Secret** = **sensitive data**, **base64-encoded (not encrypted by default)**; needs **etcd encryption (KMS)**, **RBAC**, ideally **external secret managers**. Both mount as **env or files**.

8. 🟡🔥 What is the use of etcd in K8s? → A **distributed key-value store** holding **the entire cluster state** (all objects). Only the **API server** talks to it. **Back it up** (self-managed); **odd number of members** (3/5) for quorum. On EKS, AWS manages it.

9. 🟡🔥 Explain the different types of K8s services and use cases. → Same as **MIXED Q40**.

10. 🟡🔥 If a K8s node is in NotReady state, what steps do you take? → Same as **HCL TECH Q17**.

11. 🟡🔥 If you commit changes in Git, the Jenkins job should trigger automatically; how? → **Webhook** from GitHub/GitLab to Jenkins (`/github-webhook/`) + **`githubPush()` trigger** or a **multibranch pipeline**. Fallback: **`pollSCM`**. See **AWS/EKS Q46**.

    ```groovy
    triggers { githubPush() }        // or pollSCM('H/5 * * * *')
    ```

12. 🟡🔥 Difference between declarative and scripted pipeline? → Same as **MIXED Q70**.

13. 🟡🔥 Explain VPC and its components in AWS. → **VPC** (isolated network, CIDR) with **subnets**, **route tables**, **IGW**, **NAT gateway**, **security groups**, **NACLs**, **VPC endpoints**, **peering/TGW**, **flow logs**, **DHCP options**, **Elastic IPs**.

14. 🟡🔥 How will you establish communication between 2 VPCs? → **VPC peering** (simple, 1:1, non-transitive, no overlapping CIDRs) + **route table entries** + **SG rules**; **Transit Gateway** for many VPCs; **PrivateLink** to expose **just one service**. See **LINUX/NETWORK/K8s Q12**.

15. 🟡🔥 Different types of load balancers, when to use them? → Same as **LINUX/NETWORK/K8s Q15**.

16. 🟡🔥 How is load distributed in load balancers? → **ALB**: **round robin** (default) or **least outstanding requests**, per target group, optional **weights** and **stickiness**. **NLB**: **flow hash** (same connection → same target). **Cross-zone** setting spreads across AZs.

17. 🟡🔥 Difference between git rebase and git merge? → Same as **INTERNALS Q15**.

18. 🟡🔥 In Linux, how do you kill the process on a specific port? → **`fuser -k 8080/tcp`**, or **`kill $(lsof -t -i:8080)`**.

19. 🟡🔥 How can you give execute permission for a file? → **`chmod +x script.sh`** (all), **`chmod u+x`** (owner only), or **`chmod 755`**.

20. 🟡🔥 What is the use of the SonarQube quality gate? → Same as **AWS/EKS Q55** and **Q58**.

21. 🟡 With 1 master and 1 worker node, how do you make the deployment only run on a particular worker node? → **`nodeSelector`** (or **node affinity**) on a node **label**; to keep other pods off that node, add a **taint** + matching **toleration**.

    ```bash
    kubectl label node worker-1 role=app
    ```
    ```yaml
    spec:
      nodeSelector: { role: app }
    ```

22. 🟡🔥 What is Ingress in Kubernetes? → Same as **MIXED Q41**.

23. 🔴 How do you handle outgoing (egress) traffic in K8s? → **Egress NetworkPolicies** (allow only needed destinations; Cilium supports **FQDN rules**), **NAT gateway** for a **fixed outbound IP**, **egress gateway** (Istio) for control and logging, **VPC endpoints** for AWS services.

24. 🟡 Which pod type is used to deploy metrics-related tools in K8s? → **DaemonSet** (one per node) for node-level agents: **node-exporter, Fluent Bit, CloudWatch agent**. Central tools (Prometheus, Grafana) run as **Deployments/StatefulSets**.

25. 🟡🔥 What is the deployment strategy you were using? → Same as **AWS SERVICES SET Q16**.

---

## HYBRID / JENKINS / K8s SCENARIOS (13 Qs)

1. 🔴 Some apps are in AWS and some in Azure; how do you make them communicate? → **Site-to-site VPN** (AWS VGW/TGW ↔ Azure VPN Gateway) or **dedicated links** (Direct Connect ↔ ExpressRoute via a partner), **non-overlapping CIDRs**, **DNS forwarding** between clouds; or over the internet with **TLS + auth** (API Gateway) for simple cases.

2. 🟡🔥 My jobs should run on particular nodes; how do you do that in Jenkins? → Give agents **labels** and use **`agent { label 'docker && linux' }`** in the pipeline (or "Restrict where this project can be run" in Freestyle).

3. 🟡 What is the default port number of Jenkins; is it changeable, and how? → **8080** (agents: **50000**). Change it with **`--httpPort=9090`** / `JENKINS_PORT` in the service config, or via **systemd override**: `Environment="JENKINS_PORT=9090"`.

4. 🟡 Can S3 be used to install an application? → **Not to run** most apps (no compute). It can **host static websites** (HTML/JS/CSS) and **store artifacts/installers** that servers download and install.

5. 🟡🔥 How can you back up data on EC2 at intervals? → **AWS Backup plan** or **Data Lifecycle Manager** for **scheduled EBS snapshots** with retention; for specific files, **cron + `aws s3 sync`**.

    ```bash
    0 */6 * * * aws s3 sync /data s3://acme-backups/$(hostname)/ --storage-class STANDARD_IA
    ```

6. 🟡🔥 Write a Terraform script to create an EC2 instance and run Tomcat only ONCE when it launches → **`user_data`** runs **only on first boot** by default (cloud-init).

    ```hcl
    resource "aws_instance" "tomcat" {
      ami                    = data.aws_ami.al2023.id
      instance_type          = "t3.small"
      subnet_id              = aws_subnet.public.id
      vpc_security_group_ids = [aws_security_group.web.id]
      user_data = <<-EOF
        #!/bin/bash
        dnf install -y java-17-amazon-corretto
        cd /opt && curl -sLO https://archive.apache.org/dist/tomcat/tomcat-10/v10.1.30/bin/apache-tomcat-10.1.30.tar.gz
        tar xzf apache-tomcat-10.1.30.tar.gz && /opt/apache-tomcat-10.1.30/bin/startup.sh
      EOF
      tags = { Name = "tomcat" }
    }
    ```

    Ans: cloud-init runs user data once per instance. For Tomcat to survive reboots, you'd create a systemd unit instead; the question asks for "once", so `user_data` fits.

7. 🟡🔥 Explain the K8s deployment strategy used by your project. → **RollingUpdate** with `maxSurge: 25%`, `maxUnavailable: 0`, readiness probes, PDBs; **canary** via Argo Rollouts for critical services. See **WALMART Q6**.

8. 🟡🔥 Code works in one environment but fails in others; why and how to fix? → **Config/secret differences**, **dependency versions**, **data differences**, **network/permissions**, **OS/architecture**. Fix: **build once & promote**, **config as code**, **pinned versions**, **parity between environments**. See **SCENARIO QUICK-FIRE Q8**.

9. 🟡 Explain some of the security vulnerabilities you faced in automation. → Examples: **secrets in pipeline logs**, **hard-coded keys in scripts**, **over-privileged CI roles**, **unpinned third-party actions/plugins**, **vulnerable base images**, **public S3 buckets from IaC**. Say **how you fixed each**.

10. 🟡🔥 Long build times slow down delivery; why and how to fix? → Same as **MYNTRA Q8**.

11. 🟡 Difference between Docker Service, Docker Stack and Docker Swarm → **Swarm** = Docker's **built-in orchestrator** (cluster mode). **Service** = **one app running as replicated containers** in Swarm. **Stack** = **a group of services** defined in a compose file (`docker stack deploy`). Kubernetes has largely replaced Swarm.

12. 🟡 What is the best way to connect to a portal (server)? → **AWS SSM Session Manager** (no open ports, no SSH keys, IAM-controlled, logged), or **SSH through a bastion/VPN** with key-based auth. Avoid opening **port 22 to the internet**.

13. 🟡🔥 Explain pod affinity and node affinity in Kubernetes. → **Node affinity** = schedule pods on **nodes with certain labels** (instance type, zone). **Pod affinity** = place pods **near other pods** (same node/zone); **anti-affinity** = **keep them apart** (spread replicas for HA). `required…` (hard) vs `preferred…` (soft).

    ```yaml
    affinity:
      podAntiAffinity:
        preferredDuringSchedulingIgnoredDuringExecution:
        - weight: 100
          podAffinityTerm:
            labelSelector: { matchLabels: { app: web } }
            topologyKey: topology.kubernetes.io/zone
    ```

---

## SECURITY / IaC HANDS-ON SET (21 Qs)

1. 🟡🔥 What AWS services have you used, explained in terms of security? → **IAM/SSO** (access), **KMS** (encryption), **Secrets Manager**, **Security Groups/NACLs**, **WAF/Shield**, **GuardDuty** (threats), **Security Hub**, **CloudTrail/Config** (audit), **Inspector** (CVEs), **Macie** (S3 sensitive data).

2. 🟡🔥 You lost the key to access an EC2 server; how will you regain access? → **SSM Session Manager** (if the agent and role are present) and add a new key, or **EC2 Instance Connect**, or **EC2 serial console**. Old way: **stop instance → detach root volume → attach to another instance → edit `authorized_keys` → reattach and start**.

3. 🟡 How will you restrict access for a user who has the private key of an EC2 server? → **Remove their public key from `~/.ssh/authorized_keys`** (and rotate the key pair), **restrict SG to VPN/bastion**, better: **move to SSM / Instance Connect** with **IAM-based access** that can be revoked centrally.

4. 🟡🔥 How will you provide access to an S3 bucket? Write the bucket policy. → **IAM role policy** for same-account access; **bucket policy** for cross-account or service access.

    ```json
    {
      "Version": "2012-10-17",
      "Statement": [{
        "Sid": "AppRead",
        "Effect": "Allow",
        "Principal": { "AWS": "arn:aws:iam::123456789012:role/app-role" },
        "Action": ["s3:GetObject", "s3:ListBucket"],
        "Resource": ["arn:aws:s3:::app-data", "arn:aws:s3:::app-data/*"]
      }]
    }
    ```

5. 🟡🔥 Write a Terraform script creating a VPC, subnets and route tables →

    ```hcl
    resource "aws_vpc" "main" { cidr_block = "10.0.0.0/16", enable_dns_hostnames = true }
    resource "aws_internet_gateway" "igw" { vpc_id = aws_vpc.main.id }

    resource "aws_subnet" "public" {
      count                   = 2
      vpc_id                  = aws_vpc.main.id
      cidr_block              = cidrsubnet("10.0.0.0/16", 8, count.index)
      availability_zone       = data.aws_availability_zones.az.names[count.index]
      map_public_ip_on_launch = true
    }
    resource "aws_subnet" "private" {
      count             = 2
      vpc_id            = aws_vpc.main.id
      cidr_block        = cidrsubnet("10.0.0.0/16", 8, count.index + 10)
      availability_zone = data.aws_availability_zones.az.names[count.index]
    }

    resource "aws_eip" "nat" { domain = "vpc" }
    resource "aws_nat_gateway" "nat" { allocation_id = aws_eip.nat.id, subnet_id = aws_subnet.public[0].id }

    resource "aws_route_table" "public" {
      vpc_id = aws_vpc.main.id
      route { cidr_block = "0.0.0.0/0", gateway_id = aws_internet_gateway.igw.id }
    }
    resource "aws_route_table" "private" {
      vpc_id = aws_vpc.main.id
      route { cidr_block = "0.0.0.0/0", nat_gateway_id = aws_nat_gateway.nat.id }
    }
    resource "aws_route_table_association" "public" {
      count = 2, subnet_id = aws_subnet.public[count.index].id, route_table_id = aws_route_table.public.id
    }
    resource "aws_route_table_association" "private" {
      count = 2, subnet_id = aws_subnet.private[count.index].id, route_table_id = aws_route_table.private.id
    }
    data "aws_availability_zones" "az" { state = "available" }
    ```

6. 🟡🔥 Why are VPC, subnets and route tables used? → **VPC** = your **isolated network**. **Subnets** = split it **by AZ and exposure** (public/private). **Route tables** = decide **where traffic goes** (IGW, NAT, peering, endpoints).

7. 🔴🔥 How will you get back the .tfstate file if it gets corrupted in S3? → Same as **MIXED Q82**: **restore a previous version** from **S3 versioning**, `terraform state push`, then `plan` to verify.

8. 🟡🔥 What is Terraform drift? → **Real infrastructure differs from the state/code**, usually from **manual changes** or external automation. See **HCL TECH Q13**.

9. 🟡🔥 If the same person works on Terraform code, how will you ensure state locking? → Locking protects **any two runs**, even by the same person (two terminals, CI + laptop): **S3 backend with `use_lockfile` (or DynamoDB)**. See **AWS/EKS Q66**.

10. 🟡🔥 Write a Dockerfile for a Node.js application, explaining best practices. → Same as **INFOTECH Q19–20**: **slim/alpine pinned base**, **copy package files first (cache)**, **`npm ci --omit=dev`**, **multi-stage**, **non-root user**, **`.dockerignore`**, **one process**, **exec-form CMD**, **HEALTHCHECK** optional.

11. 🟡 What is a staging build? → A build **deployed to the staging environment** (prod-like) for **final testing** (integration, performance, UAT) **before production**; ideally the **same artifact** later promoted to prod.

12. 🟡🔥 How will you ensure communication between containers in Docker? → Put them on the **same user-defined network**: they reach each other **by container name** (built-in DNS). **Docker Compose** does this automatically.

    ```bash
    docker network create appnet
    docker run -d --name db --network appnet postgres:16
    docker run -d --name api --network appnet -e DB_HOST=db myapi:1.0
    ```

13. 🟡🔥 Write a Kubernetes manifest for a database server and mount a PVC to it. →

    ```yaml
    apiVersion: apps/v1
    kind: StatefulSet
    metadata: { name: postgres }
    spec:
      serviceName: postgres
      replicas: 1
      selector: { matchLabels: { app: postgres } }
      template:
        metadata: { labels: { app: postgres } }
        spec:
          containers:
          - name: postgres
            image: postgres:16
            ports: [{ containerPort: 5432 }]
            env:
            - name: POSTGRES_PASSWORD
              valueFrom: { secretKeyRef: { name: pg-secret, key: password } }
            - name: PGDATA
              value: /var/lib/postgresql/data/pgdata
            volumeMounts: [{ name: data, mountPath: /var/lib/postgresql/data }]
      volumeClaimTemplates:
      - metadata: { name: data }
        spec:
          accessModes: [ReadWriteOnce]
          storageClassName: gp3
          resources: { requests: { storage: 20Gi } }
    ---
    apiVersion: v1
    kind: Service
    metadata: { name: postgres }
    spec:
      clusterIP: None
      selector: { app: postgres }
      ports: [{ port: 5432 }]
    ```

14. 🟡🔥 Explain the architecture of Kubernetes. → Same as **MISC Q3**.

15. 🟡🔥 Any idea about Helm charts; where have you used them? → Same as **MIXED Q64–65**.

16. 🔴🔥 If the application is deployed in one AZ, how will you ensure fast restoration? Explain DR. → **Move to multi-AZ** first (that's HA). DR: **backups/snapshots copied to another region**, **IaC to rebuild quickly**, **pilot light/warm standby**, **Route 53 failover**, **tested runbooks**. See **ERICSSON Q11**.

17. 🔴 Any idea about service mesh? → Same as **JUNIPER Q7**.

18. 🟡🔥 What is your strategy to deploy in production with no downtime? → Same as **WALMART Q6**.

19. 🟡🔥 Do you know about logging and monitoring; how have you configured it? → Same as **TECH MAHINDRA Q14** and **SCENARIO QUICK-FIRE Q22**.

20. 🟡 What way did you use to write pipeline scripts? → **Declarative Jenkinsfiles** (with **shared libraries** for common steps) and **GitHub Actions YAML** (with **reusable workflows**), stored in Git with the app.

21. 🟡🔥 Are you using SonarQube; do you know how to configure it? → **Server** (Docker/Helm + PostgreSQL), **project + token**, **quality profile & gate**, **webhook to Jenkins**; in CI: **scanner with `withSonarQubeEnv`**, **coverage report path**, **`waitForQualityGate`**. See **MIXED Q74**.

---

## TERRAFORM Q&A BANK

### 🔹 Basics
1. 🟡🔥 What is Terraform and why is it used? → An **open-source IaC tool** (HashiCorp) to **define, provision and manage infrastructure declaratively** across **many providers**, with **plan before apply** and **state tracking**.

2. 🟡🔥 What are the advantages of Infrastructure as Code (IaC)? → **Repeatability**, **version control and review**, **speed**, **consistency across environments**, **documentation as code**, **easy rollback**, **disaster recovery** (rebuild from code), **less human error**.

3. 🟡🔥 Explain the Terraform workflow. → **Write → `init` → `plan` → `apply`** (→ `destroy` when done). See **AWS/EKS Q64**.

4. 🟡🔥 What are Providers in Terraform? → **Plugins that talk to an API** (AWS, Azure, Kubernetes, GitHub…). Declared in **`required_providers`** with **version constraints**, configured in a `provider` block.

    ```hcl
    terraform {
      required_providers { aws = { source = "hashicorp/aws", version = "~> 5.0" } }
    }
    provider "aws" { region = "us-east-1" }
    ```

5. 🟡🔥 What are Resources? → **Infrastructure objects Terraform creates and manages** (`aws_instance`, `aws_s3_bucket`), each with a **type and local name**.

6. 🟡🔥 What are Data Sources? → **Read-only lookups** of existing information. See **MIXED Q84**.

7. 🟡🔥 Difference between Resource and Data Source? → Same as **MIXED Q84**.

8. 🟡🔥 What are Variables and Outputs? → **Variables** = **inputs** (parameterise code: `var.region`). **Outputs** = **values exported** after apply (IDs, endpoints) for users, other modules, or `terraform_remote_state`.

9. 🟡 What are Local Values? → **Named expressions inside a module** (`locals {}`) to **avoid repetition**; not settable from outside.

    ```hcl
    locals {
      name_prefix = "${var.project}-${var.environment}"
      common_tags = { Project = var.project, Env = var.environment }
    }
    ```

### 🔹 State & CLI
10. 🟡🔥 What is the Terraform State file? → Same as **MIXED Q80**.

11. 🟡🔥 Why is the State file important? → It's **the map between code and reality**; without it Terraform **can't update or destroy** existing resources and **would recreate them**. Also stores **dependencies and metadata** and enables **performance** (caching).

12. 🟡 What is Terraform Refresh? → Same as **TERRAFORM SET Q9**.

13. 🟡🔥 Difference between terraform plan and terraform apply? → Same as **AWS/DOCKER BASICS Q14**.

14. 🟡🔥 What is terraform init? → Same as **INFOTECH Q10**.

15. 🟡 What is terraform validate? → **Checks syntax and internal consistency** (types, references, required arguments) **without contacting APIs or state**. Run in CI after `init`.

16. 🟡 What is terraform fmt? → **Formats code** to the standard style. In CI: **`terraform fmt -check -recursive`** fails on unformatted files.

17. 🟡🔥 What is terraform destroy? → **Deletes all resources** managed by the configuration (shows a plan first). **`-target`** for specific ones. Protect prod with **`prevent_destroy`** and **CI-only permissions**.

### 🔹 Backend & Locking
18. 🟡🔥 What is a Backend in Terraform? → Same as **INFOSYS Set 1 Q14**.

19. 🟡🔥 What is Remote State? → Same as **AWS/EKS Q65**.

20. 🟡🔥 Why do we use S3 as a backend? → **Durable, cheap, versioned, encrypted**, **IAM-controlled**, **native locking** (TF 1.10+). See **AWS/EKS Q66**.

21. 🟡🔥 Why is DynamoDB used with Terraform? → **For state locking** (a lock item per state) with the S3 backend. **Now optional/deprecated** in favour of **S3 native locking** (`use_lockfile`).

22. 🟡🔥 What is State Locking? → Same as **AWS/EKS Q67**.

23. 🟡🔥 What is State Drift? → Same as **SECURITY/IaC Q8**.

24. 🟡🔥 How do you detect and resolve state drift? → Same as **HCL TECH Q13**.

25. 🟡🔥 What is terraform import? → Same as **TERRAFORM SET Q1**.

### 🔹 Modules & Language
26. 🟡🔥 What are Modules in Terraform? → Same as **MIXED Q85**.

27. 🟡 Difference between Root Module and Child Module? → **Root module** = the **directory where you run Terraform** (has the backend and providers). **Child modules** = modules **called from the root** (or other modules) via `module` blocks.

28. 🟡 What are Input Variables? → `variable` blocks with **type, default, description, validation, sensitive**; set via **`.tfvars`, `-var`, `TF_VAR_` env vars**.

29. 🟡 What are Output Variables? → `output` blocks exporting values; a child module's outputs are used as **`module.name.output`**; mark **`sensitive = true`** for secrets.

30. 🟡🔥 What is count in Terraform? → A meta-argument creating **N instances** indexed **`count.index`**; common for **on/off toggles**.

31. 🟡🔥 What is for_each and how is it different from count? → Same as **AWS/EKS Q71**.

32. 🟡🔥 What are Dynamic Blocks? → Generate **repeated nested blocks** (e.g. SG rules) from a collection.

    ```hcl
    dynamic "ingress" {
      for_each = var.ingress_ports
      content {
        from_port   = ingress.value
        to_port     = ingress.value
        protocol    = "tcp"
        cidr_blocks = ["10.0.0.0/16"]
      }
    }
    ```

33. 🟡 What is depends_on? → **Explicit dependency** when Terraform **can't infer it** from references (e.g. an IAM policy must exist before an app uses it indirectly). Use sparingly.

### 🔹 Lifecycle & Provisioners
34. 🟡🔥 What are Lifecycle Rules? → A `lifecycle` block changing default behaviour: **`create_before_destroy`**, **`prevent_destroy`**, **`ignore_changes`**, **`replace_triggered_by`**, plus **pre/postconditions**.

35. 🟡🔥 What is create_before_destroy? → For replacements, **create the new resource first, then destroy the old one**, avoiding downtime (needs unique names, e.g. `name_prefix`).

36. 🟡🔥 What is prevent_destroy? → **Errors any plan that would destroy the resource**; protects critical resources (DBs, state buckets). See **CULTURE Q4**.

37. 🟡🔥 What is ignore_changes? → **Ignore differences in listed attributes**, e.g. `desired_count` changed by autoscaling or tags added by another tool.

    ```hcl
    lifecycle { ignore_changes = [desired_count, tags["LastScanned"]] }
    ```

38. 🟡 What are Provisioners? → Run **scripts on create/destroy** (`local-exec`, `remote-exec`, `file`); **last resort**. See **TERRAFORM SET Q7**.

39. 🟡 Difference between local-exec and remote-exec? → Same as **TERRAFORM SET Q7**.

### 🔹 Workspaces & Tooling
40. 🟡🔥 What are Workspaces? → Same as **AWS/EKS Q76**.

41. 🟡 What is Terraform Cloud? → HashiCorp's **managed service (HCP Terraform)**: **remote state and runs**, **VCS-driven workflows**, **private module registry**, **Sentinel/OPA policies**, **team access**, **cost estimation**.

42. 🟡 What is Terragrunt? → A **thin wrapper** around Terraform that keeps configs **DRY**: **generates backend/provider blocks**, **per-environment inputs**, **dependencies between stacks**, **`run-all`** across many modules.

43. 🟡🔥 How do you manage secrets in Terraform? → Same as **TERRAFORM SET Q2**.

44. 🟡🔥 How do you secure the Terraform State file? → Same as **25-QUESTION SET Q2**.

45. 🟡🔥 How do you manage multiple environments using Terraform? → Same as **AWS/EKS Q75**.

46. 🟡 What is a Rolling Update in Terraform? → Terraform doesn't roll pods itself, but you can do rolling **instance** updates: **ASG `instance_refresh`** (replace instances gradually after a launch template change) and **`create_before_destroy`**.

    ```hcl
    resource "aws_autoscaling_group" "web" {
      instance_refresh {
        strategy    = "Rolling"
        preferences { min_healthy_percentage = 90 }
      }
    }
    ```

### 🔹 Scenarios
47. 🔴🔥 Terraform apply failed midway. How will you recover? → Same as **20-QUESTION CORE SET Q5**.

48. 🔴🔥 State file got corrupted. How will you recover it? → Same as **MIXED Q82**.

49. 🟡🔥 How do you troubleshoot state lock issues? → Same as **AWS/EKS Q69**.

50. 🔴🔥 Infrastructure has changed manually outside Terraform. How will you bring it back to the desired state? → **`plan`** shows the difference → **`apply`** reverts to the code (desired state), or **update the code** if the change should stay. See **HCL TECH Q13**.

51. 🟡🔥 Terraform state file is locked. How do you resolve it? → Same as **AWS/EKS Q69**.

52. 🟡🔥 Someone manually deleted an AWS resource. How will you fix it? → **`plan`** (refresh detects it's gone) → **`apply` recreates it**. For **stateful resources**, restore **data from backups/snapshots** first. Then **prevent**: permissions, deletion protection.

53. 🔴🔥 terraform apply failed after creating some resources. What will you do? → Same as **20-QUESTION CORE SET Q5**.

54. 🟡🔥 How do you manage dev, test, and prod environments? → Same as **AWS/EKS Q75**.

55. 🔴🔥 How do you avoid accidental deletion of production resources? → Same as **CULTURE Q4**.

56. 🟡🔥 How do you share outputs between modules? → In the **same root**: pass **`module.a.output_name`** as an input to module b. **Across states**: **`terraform_remote_state`** data source or **SSM parameters**.

    ```hcl
    module "eks" {
      source     = "./modules/eks"
      subnet_ids = module.vpc.private_subnet_ids
    }
    ```

57. 🟡 How do you migrate local state to a remote backend? → **Add the `backend` block** → **`terraform init -migrate-state`** → confirm copy → verify with **`terraform plan`** (no changes) → delete the local state file securely.

58. 🔴🔥 How do you recover from state file corruption? → Same as **MIXED Q82**.

59. 🟡🔥 How do you handle secrets securely in Terraform? → Same as **TERRAFORM SET Q2**.

60. 🔴 How do you design reusable Terraform modules for large-scale infrastructure? → **Layered modules** (small building blocks → composed "service" modules), **opinionated defaults with escape hatches**, **strict input validation**, **semantic versioning + private registry**, **automated tests**, **docs (terraform-docs)**, **ownership and deprecation process**. See **WALMART Q11**.

---

## LINUX BANK

### 🔹 Basics & Filesystem
1. 🟡🔥 What is Linux and why is it used in DevOps? → An **open-source Unix-like OS**; it runs **most servers, containers and cloud**, is **scriptable, stable, free**, and **containers rely on its kernel features** (namespaces, cgroups).

2. 🟡🔥 Explain the Linux file system hierarchy. → **`/`** root → **`/bin, /sbin, /usr`** (programs), **`/etc`** (config), **`/var`** (logs, variable data), **`/home`**, **`/root`**, **`/tmp`**, **`/opt`** (add-on software), **`/proc`, `/sys`** (kernel info), **`/dev`** (devices), **`/boot`**, **`/mnt`, `/media`**.

3. 🟡🔥 What is the difference between Hard Link and Soft Link? → **Hard link** = **another name for the same inode** (same data; survives deleting the original; same filesystem only; no directories). **Soft (symbolic) link** = **a pointer to a path** (breaks if the target is deleted; can cross filesystems and point to directories).

    ```bash
    ln file.txt hard.txt; ln -s /opt/app/current app
    ls -li                 # hard links share the inode number
    ```

4. 🟡🔥 What are inode numbers? → Same as **LINUX/NETWORK/K8s Q4**.

5. 🟡 What is the difference between cp, mv, and rsync? → **cp** = copy. **mv** = move/rename (same filesystem = instant). **rsync** = **copy only differences**, **resumable**, **over SSH**, **preserves permissions** (`-a`), **delete sync** (`--delete`); best for **large or remote** copies.

6. 🟡🔥 What is the difference between df and du? → **df** = **filesystem-level** free/used space. **du** = **space used by files/directories**. If **df shows full but du doesn't add up**, look for **deleted-but-open files** (`lsof +L1`).

7. 🟡🔥 How do you find large files on a Linux server? → Same as **MIXED Q9**.

8. 🟡🔥 What are the purposes of /etc, /var, /tmp, and /proc directories? → **/etc** = **system and app configuration**. **/var** = **changing data** (logs, caches, spool, DB files). **/tmp** = **temporary files** (cleared on reboot). **/proc** = **virtual filesystem** with **process and kernel info** (`/proc/cpuinfo`, `/proc/<pid>`).

### 🔹 Users & Permissions
9. 🟡🔥 How do you create, modify, and delete users? → **`useradd -m -s /bin/bash jane`**, **`passwd jane`**, **`usermod -aG docker jane`**, **`userdel -r jane`** (with home).

10. 🟡🔥 Explain Linux file permissions (rwx). → **r=4 (read), w=2 (write), x=1 (execute)** for **owner, group, others**. On directories: **r** list, **w** create/delete files, **x** enter. See **ZOHO (Rounds) Q2**.

11. 🟡🔥 What is the difference between chmod and chown? → **chmod** = **change permissions**. **chown** = **change owner (and group)**: `chown app:app file`.

12. 🔴 What are SUID, SGID, and Sticky Bit? → **SUID (4xxx)** on a file: runs **as the file's owner** (e.g. `passwd`). **SGID (2xxx)**: runs as the group; on a directory, **new files inherit the group**. **Sticky bit (1xxx)** on a directory: **only the owner can delete their files** (`/tmp`).

    ```bash
    chmod u+s /usr/local/bin/tool; chmod g+s /shared; chmod +t /shared
    find / -perm -4000 -type f 2>/dev/null     # audit SUID files
    ```

13. 🟡 What is umask? → A **mask removing permissions** from newly created files/dirs. Default **022** → files **644**, dirs **755**. `umask 027` → files 640, dirs 750.

14. 🟡🔥 What is the difference between /etc/passwd and /etc/shadow? → **/etc/passwd** = **user account info** (name, UID, GID, home, shell), **world-readable**. **/etc/shadow** = **password hashes** and expiry, **root-only**.

15. 🟡🔥 How do you grant sudo access to a user? → Add to the **`wheel`** (RHEL) or **`sudo`** (Ubuntu) group, or a file in **`/etc/sudoers.d/`** edited with **`visudo`**, ideally **limited to specific commands**.

    ```bash
    usermod -aG wheel jane
    echo 'deploy ALL=(ALL) NOPASSWD: /bin/systemctl restart app' | sudo tee /etc/sudoers.d/deploy && sudo visudo -c
    ```

### 🔹 Processes
16. 🟡🔥 What is a process in Linux? → A **running instance of a program** with a **PID**, its own **memory, file descriptors, environment**, a **parent (PPID)**, and a **state** (running, sleeping, stopped, zombie).

17. 🟡 What is the difference between a process and a thread? → Same as **ZOHO (Rounds) Q6**.

18. 🟡🔥 Explain ps, top, and htop commands. → **ps** = **snapshot** of processes (`ps aux`, `ps -ef`). **top** = **live view**, sortable (P CPU, M memory). **htop** = **friendlier top** (colours, tree view, scrolling, kill with keys).

19. 🟡🔥 What is the difference between kill, killall, and pkill? → **kill** = by **PID**. **killall** = by **exact process name**. **pkill** = by **pattern** (name, user, full command `-f`).

20. 🟡🔥 How do you identify a high CPU-consuming process? → **`top`** (sorted by CPU), **`ps aux --sort=-%cpu | head`**, then **`top -H -p PID`** for threads. See **MORGAN STANLEY Q1**.

21. 🟡 What is process priority? → The **scheduler's preference**: **nice value -20 (highest) to 19 (lowest)**, default 0. Real-time priorities exist separately.

22. 🟡 What are nice and renice commands? → **nice** = **start** a process with a priority (`nice -n 10 backup.sh`). **renice** = **change** a running process (`renice -n 5 -p 1234`). Only root can raise priority (negative values).

23. 🔴 What are Zombie and Orphan processes? → **Zombie** = **finished**, but the **parent hasn't read its exit status** (shows `Z`, uses no resources except a PID); fix the parent or kill it. **Orphan** = **parent died while it's still running**; it's **adopted by init/systemd** (PID 1). Many zombies can exhaust PIDs.

    ```bash
    ps -eo pid,ppid,stat,cmd | awk '$3 ~ /Z/'
    ```

### 🔹 Memory & Storage
24. 🟡🔥 How do you check memory utilization? → **`free -m`** (look at **available**), **`vmstat 1`**, **`top`**, **`/proc/meminfo`**, **`ps aux --sort=-%mem`**.

25. 🟡🔥 What is swap memory? → **Disk space used as extra memory** when RAM is full; much **slower**, so heavy swapping = performance problem. Kubernetes nodes traditionally **disable swap**.

26. 🟡🔥 What is OOMKilled? → Same as **MIXED Q49**. On plain Linux, the **OOM killer** picks a process (highest `oom_score`) when memory runs out; see **`dmesg | grep -i oom`**.

27. 🔴 How do you identify memory leaks? → Same as **SAP Q15**.

28. 🟡🔥 What is LVM and why is it used? → Same as **MIXED Q4**.

29. 🟡 What is the difference between ext4 and xfs? → **ext4**: general purpose, **can shrink**, good for small/medium filesystems. **xfs**: **default on RHEL**, **better for large files and parallel I/O**, **can grow but not shrink**.

30. 🟡🔥 How do you mount and unmount a filesystem? → **`mount /dev/xvdf1 /data`**, **`umount /data`** (`lsof +D /data` if busy). Persistent: **`/etc/fstab`** with **UUID** and **`nofail`**, test with **`mount -a`**.

    ```bash
    mkfs.xfs /dev/xvdf && mkdir -p /data
    echo "UUID=$(blkid -s UUID -o value /dev/xvdf) /data xfs defaults,nofail 0 2" >> /etc/fstab
    mount -a && df -h /data
    ```

31. 🟡🔥 How do you check inode utilization? → **`df -i`**; find directories with many files: **`find /var -xdev -type f | cut -d/ -f2-3 | sort | uniq -c | sort -rn | head`**.

32. 🟡🔥 How do you troubleshoot disk space issues? → Same as **HCL TECH Q1**.

### 🔹 Networking
33. 🟡🔥 How do you check IP addresses in Linux? → **`ip a`** (or `ip -br a`), **`hostname -I`**; old: `ifconfig`. Public IP: `curl ifconfig.me`.

34. 🟡 What is the difference between netstat and ss? → **ss** is the **modern, faster replacement** (reads kernel info directly); **netstat** (net-tools) is **deprecated**. Same purpose: **sockets and connections**.

35. 🟡🔥 How do you check whether a port is listening? → **`ss -lntp | grep :8080`**; from another host **`nc -zv host 8080`** or `curl`.

36. 🟡🔥 What is the difference between ping, traceroute, and nslookup? → **ping** = **is the host reachable** (ICMP) and latency. **traceroute** = **the path** (hops). **nslookup/dig** = **DNS lookup** (name → IP).

37. 🟡🔥 How do you troubleshoot DNS issues? → **`dig name`** (vs **`dig @8.8.8.8 name`** to compare resolvers), check **`/etc/resolv.conf`**, **`/etc/hosts`**, **systemd-resolved** (`resolvectl status`), **TTL/caching**, **security groups for port 53**. In K8s: **CoreDNS logs**, **`ndots`**.

38. 🟡 How do you check established TCP connections? → **`ss -tn state established`**; count per remote IP: **`ss -tn | awk 'NR>1{print $5}' | cut -d: -f1 | sort | uniq -c | sort -rn`**.

39. 🟡 What is the difference between SCP and RSYNC? → **scp** = **simple full copy** over SSH. **rsync** = **only differences**, **resume**, **compression**, **preserve attributes**, **mirror with --delete**; better for **large or repeated** transfers.

40. 🟡🔥 How do you capture packets using tcpdump? → **`tcpdump -i eth0 -nn port 443 -w capture.pcap`**; filters: `host`, `port`, `src/dst`; read with **`-r`** or **Wireshark**. See **JUNIPER Q2**.

41. 🟡🔥 How do you troubleshoot SSH connection failures? → **`ssh -vvv`** (where does it fail?), **timeout** → network/SG/firewall/sshd not running; **refused** → nothing listening on 22; **permission denied** → **key, user, permissions on `~/.ssh` (700) and `authorized_keys` (600)**, `sshd_config` rules; server side **`journalctl -u sshd`** / `/var/log/secure`.

### 🔹 Production Scenarios
42. 🟡🔥 Server CPU is 100%. How will you troubleshoot? → Same as **MORGAN STANLEY Q1**.

43. 🟡🔥 Disk utilization is 100%. What steps will you follow? → Same as **HCL TECH Q1**.

44. 🟡🔥 Application is down, but the process is running. How will you investigate? → **Is it listening** (`ss`)? **Responding** (`curl localhost`)? **Logs** (errors, stuck)? **Thread dump** (deadlock)? **Dependencies** (DB)? **Resources** (FDs `ulimit`, memory)? See **SCENARIO QUICK-FIRE Q2**.

45. 🟡🔥 Port 8080 is inaccessible. How will you troubleshoot? → Same as **SCENARIO QUICK-FIRE Q2**.

46. 🟡🔥 How do you analyze logs in Linux? → **`journalctl -u app --since "1 hour ago"`**, **`tail -f`**, **`grep -i error | sort | uniq -c`**, **`awk`** for fields, **`less +F`**; centralised in **CloudWatch/Loki** for search. See **EPAM Q2**.

47. 🟡🔥 How do you identify a memory issue in production? → **`free -m`**, **`vmstat` swapping**, **OOM in `dmesg`**, **top memory processes**, **growth trend** (leak) in monitoring. See **NAGARRO Q1**.

48. 🔴 A filesystem becomes read-only. How will you recover it? → The kernel **remounted it read-only due to errors**: check **`dmesg`** (I/O errors), **back up what you can**, **unmount and run `fsck`** (ext4) / **`xfs_repair`** (xfs), **remount rw**; if the **disk is failing**, replace it (on AWS: restore from snapshot to a new volume).

    ```bash
    dmesg -T | grep -i -E "error|remount"
    umount /data && fsck -y /dev/xvdf1     # ext4; xfs: xfs_repair /dev/xvdf1
    mount -o remount,rw /data
    ```

49. 🔴🔥 A server becomes slow after deployment. How will you find the root cause? → **Compare before/after**: metrics around the **deploy time**, **diff the release** (code, config, dependencies), check **resource usage of the new version**, **errors in logs**, **slow queries**; **roll back** if impact is high, then profile.

50. 🟡🔥 How do you perform Linux troubleshooting in production environments? → Same as **MIXED Q3**: **methodical top-down checks**, **read-only commands first**, **don't change things blindly**, **communicate**, **document**, **fix root cause**.

---

✅ **All questions in this file now have answers.**
