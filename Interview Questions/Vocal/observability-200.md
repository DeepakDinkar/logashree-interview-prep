# 📈 Observability & Monitoring: 200 Interview Questions (Basics → Scenarios)

> These follow commonly reported question patterns; they are **typical questions, not verified transcripts**. 🔥 = very frequently asked.
> Tools covered: CloudWatch, X-Ray, Prometheus, Grafana, OpenTelemetry, ELK/OpenSearch, Datadog, PagerDuty.
> 🟢 1–50 Basics · 🟡 51–110 Intermediate · 🟠 111–150 Advanced/SRE · 🔴 151–200 Scenarios & incidents.

---

## 🟢 Basics (1–50)

1. 🔥 **Monitoring vs observability?** Monitoring tracks known failure modes with predefined metrics and alerts. Observability lets you ask new questions about unknown failures, using rich telemetry (metrics, logs, traces).
2. 🔥 **Three pillars of observability?** Metrics, logs, traces (plus events and profiles).
3. **What is a metric?** A numeric measurement over time with dimensions or labels (CPU %, request count).
4. **What is a log?** A timestamped record of a discrete event.
5. **What is a trace?** The end-to-end path of a request across services, made of spans.
6. **What is a span?** One unit of work in a trace, with a start, duration and attributes.
7. **Why monitor?** Detect issues before users do, troubleshoot faster, plan capacity, meet SLAs.
8. **What is an alert?** A notification when a condition is met that needs human action.
9. **What is a dashboard?** A visual view of key metrics.
10. **What is CloudWatch?** AWS's metrics, logs, alarms, dashboards, events, synthetics and RUM.
11. **CloudWatch namespace/dimension?** A namespace groups metrics (`AWS/EC2`). Dimensions identify them (InstanceId).
12. **Default EC2 metrics?** CPUUtilization, NetworkIn/Out, DiskRead/Write ops (instance store), StatusCheckFailed. No memory or disk-space metrics.
13. **How to get memory/disk metrics on EC2?** Install the CloudWatch Agent.
14. **Basic vs detailed monitoring?** 5-minute vs 1-minute granularity.
15. **CloudWatch alarm states?** OK, ALARM, INSUFFICIENT_DATA.
16. **Alarm actions?** SNS notifications, Auto Scaling actions, EC2 actions (reboot/recover), Systems Manager actions.
17. **What is CloudWatch Logs?** Log groups → log streams → events, with retention settings.
18. **Log retention?** Default is never expire. Always set a retention period to control cost.
19. **What is CloudTrail vs CloudWatch?** CloudTrail is an audit trail of API calls. CloudWatch is performance telemetry.
20. **What is Prometheus?** An open-source, pull-based time-series monitoring system with PromQL.
21. **What is Grafana?** A visualisation and dashboard tool for many data sources.
22. **What is the ELK stack?** Elasticsearch (store/search), Logstash (process), Kibana (visualise). Often Beats or Fluent Bit are used for shipping.
23. **What is OpenSearch?** AWS's open-source fork of Elasticsearch and Kibana.
24. **What is Datadog / New Relic / Dynatrace?** SaaS observability platforms (APM, infrastructure, logs).
25. **What is APM?** Application performance monitoring: traces, latency breakdown, errors per endpoint.
26. **What is a log level?** DEBUG, INFO, WARN, ERROR, FATAL.
27. **Structured logging?** Logs as JSON with fields, making them easy to query and parse.
28. **What is a health check?** An endpoint that reports service health (`/health`, `/ready`).
29. **What is uptime monitoring?** External checks that the service is reachable.
30. **What is synthetic monitoring?** Scripted checks simulating user journeys (CloudWatch Synthetics canaries).
31. **What is RUM?** Real User Monitoring: telemetry from real browsers.
32. 🔥 **SLI vs SLO vs SLA?** SLI: the measured indicator. SLO: the internal target. SLA: the contract with penalties.
33. **What is an error budget?** 1 − SLO, e.g. 0.1% ≈ 43 minutes per month for 99.9%.
34. **Availability nines?** 99% ≈ 7.3h/month; 99.9% ≈ 43m; 99.95% ≈ 22m; 99.99% ≈ 4.3m.
35. **What is MTTD/MTTR/MTBF?** Mean time to detect / to recover (restore) / between failures.
36. **What is on-call?** A rotation of engineers who respond to alerts.
37. **What is PagerDuty / Opsgenie?** Incident alerting, escalation and on-call scheduling.
38. **What is a runbook?** Step-by-step response instructions for an alert.
39. **What is an incident?** An unplanned disruption or degradation of service.
40. **What is a postmortem?** A blameless analysis of an incident with action items.
41. **What is a percentile (p50, p95, p99)?** The value below which that percentage of observations fall. p99 shows the tail latency.
42. **Why not use averages for latency?** They hide outliers. A few very slow requests disappear in the mean.
43. **What is cardinality?** The number of unique label combinations. High cardinality (user_id as a label) explodes cost and memory.
44. **What is sampling?** Keeping only a fraction of traces or logs to reduce cost.
45. **What is log aggregation?** Centralising logs from many sources.
46. **What is a metric exporter?** It exposes metrics in Prometheus format (node_exporter, postgres_exporter).
47. **What is the CloudWatch Agent?** Collects system metrics, logs and StatsD/collectd data from EC2 or on-prem servers.
48. **What is Container Insights?** CloudWatch metrics and logs for ECS/EKS clusters, services and pods.
49. **What is X-Ray?** AWS distributed tracing with a service map.
50. **What is OpenTelemetry?** A CNCF vendor-neutral standard and SDKs for traces, metrics and logs.

## 🟡 Intermediate (51–110)

51. 🔥 **Four golden signals?** Latency, traffic, errors, saturation.
52. **RED method?** Rate, Errors, Duration, for request-driven services.
53. **USE method?** Utilization, Saturation, Errors, for resources (CPU, disk, network).
54. **Counter vs gauge vs histogram vs summary (Prometheus)?** A counter only increases (requests_total). A gauge goes up and down (memory). A histogram has buckets and can be aggregated for percentiles. A summary computes quantiles on the client and can't be aggregated.
55. **PromQL: request rate?** `sum(rate(http_requests_total[5m])) by (service)`.
56. **PromQL: error ratio?** `sum(rate(http_requests_total{code=~"5.."}[5m])) / sum(rate(http_requests_total[5m]))`.
57. **PromQL: p99 latency?** `histogram_quantile(0.99, sum(rate(http_request_duration_seconds_bucket[5m])) by (le))`.
58. **rate vs irate vs increase?** rate is the per-second average over a window. irate uses the last two points (spiky). increase is the total increase over a window.
59. **Prometheus architecture?** The server scrapes targets (service discovery), stores in a TSDB, evaluates rules, and sends alerts to Alertmanager. Grafana queries it.
60. **Prometheus pull vs push?** Pull by default. Pushgateway exists for short-lived batch jobs.
61. **Alertmanager features?** Grouping, inhibition, silencing, routing to receivers (Slack, PagerDuty).
62. **Recording rules?** Precompute expensive queries into new series.
63. **Prometheus long-term storage?** Thanos, Cortex/Mimir, Amazon Managed Prometheus.
64. **kube-prometheus-stack?** A Helm chart with Prometheus Operator, Alertmanager, Grafana, node-exporter and kube-state-metrics.
65. **kube-state-metrics vs metrics-server?** kube-state-metrics exposes object state (deployment replicas, pod status) for Prometheus. metrics-server gives CPU and memory for HPA and `kubectl top`.
66. **ServiceMonitor / PodMonitor?** Prometheus Operator CRDs that define scrape targets.
67. **CloudWatch metric math?** Compute expressions, e.g. error rate = `m1/m2*100`.
68. **CloudWatch composite alarms?** Combine alarms with AND/OR to reduce noise.
69. **CloudWatch anomaly detection?** ML bands on a metric; alert when it goes outside the band.
70. **M of N datapoints?** Alarm only if, say, 3 of 5 periods breach. Reduces flapping.
71. **Treat missing data?** Options: breaching, notBreaching, ignore, missing. Important for heartbeat alarms.
72. **CloudWatch Logs Insights query: top errors?**
```
fields @timestamp, @message | filter level = "ERROR" | stats count(*) by msg | sort count(*) desc | limit 10
```
73. **Logs Insights: p99 latency per path?** `stats pct(duration, 99) by path`.
74. **Metric filters?** Create metrics from log patterns (e.g. count "ERROR" lines) and alarm on them.
75. **Subscription filters?** Stream logs in real time to Lambda, Kinesis or Firehose (to OpenSearch or S3).
76. **Embedded Metric Format (EMF)?** Write structured logs that CloudWatch turns into metrics automatically.
77. **CloudWatch Contributor Insights?** Top-N contributors (e.g. top IPs causing 5xx).
78. **CloudWatch Synthetics canary?** Scheduled Puppeteer/Selenium scripts that check endpoints and UI flows.
79. **ServiceLens / Application Signals?** Correlated SLOs, traces and metrics per service in CloudWatch.
80. **Cross-account observability?** A monitoring account linked to source accounts through OAM.
81. **X-Ray concepts?** Segments, subsegments, annotations (indexed) vs metadata, sampling rules, service map.
82. **Instrument a Lambda with X-Ray?** Enable active tracing and use the SDK or ADOT layer to trace downstream calls.
83. **ADOT?** The AWS Distro for OpenTelemetry collector and SDKs.
84. **OpenTelemetry Collector pipeline?** receivers → processors (batch, filter, attributes) → exporters.
85. **Context propagation?** Passes trace IDs through headers (W3C `traceparent`) between services.
86. **Head vs tail sampling?** Head sampling decides at the start. Tail sampling decides after the trace completes, so it can keep the errors and slow traces.
87. **Correlating logs and traces?** Put `trace_id` in every log line and link it in the UI.
88. **Log shipping options?** Fluent Bit (lightweight), Fluentd, Logstash, Vector, the CloudWatch agent, Firelens for ECS.
89. **Fluent Bit on EKS?** A DaemonSet tailing `/var/log/containers`, enriched with Kubernetes metadata, output to CloudWatch, OpenSearch or Loki.
90. **Loki?** Grafana's log system: indexes labels only, so it's cheap. Queried with LogQL.
91. **Tempo/Jaeger?** Distributed tracing backends.
92. **Elasticsearch index lifecycle (ILM)?** Hot → warm → cold → delete, with rollover by size or age.
93. **Elasticsearch shards and replicas?** Shards split an index. Replicas provide HA and read scaling. Too many small shards hurt performance.
94. **Kibana visualisations?** Discover, dashboards, Lens, alerting.
95. **Grafana data sources?** Prometheus, CloudWatch, Loki, Elasticsearch, Tempo, PostgreSQL and more.
96. **Grafana alerting?** Unified alerting with contact points and notification policies.
97. **Grafana dashboards as code?** JSON provisioning, Grafonnet/Jsonnet, the Terraform grafana provider.
98. **Datadog tags?** Key:value on all telemetry for slicing (env, service, version: "unified service tagging").
99. **APM service map?** Visual dependency graph with latency and errors per edge.
100. **Profiling (continuous)?** CPU/memory flame graphs in production (Pyroscope, Datadog, CodeGuru Profiler).
101. **Health check design: liveness vs readiness?** Liveness asks "is the process alive?" (keep it cheap). Readiness asks "can it serve?" and may check dependencies carefully.
102. **Heartbeat / dead man's switch?** An alert when an expected signal stops arriving (a cron job didn't run).
103. **Black-box vs white-box monitoring?** Black-box checks from outside (synthetics). White-box uses internal metrics.
104. **Log levels in production?** INFO by default, change dynamically to DEBUG when needed, sample verbose logs.
105. **PII in logs?** Redact or mask it at the source. CloudWatch data protection policies can mask it.
106. **Log retention by type?** App logs 30 days hot then S3. Audit logs years (compliance) with Object Lock.
107. **Monitoring databases?** Connections, CPU, IOPS, latency, replication lag, slow queries, locks, storage.
108. **Monitoring queues?** Depth, age of oldest message, DLQ depth, consumer lag.
109. **Monitoring Kubernetes?** Node resources, pod restarts, pending pods, deployment replicas mismatch, API server latency, etcd, CoreDNS.
110. **Monitoring CI/CD?** Pipeline duration, failure rate, DORA metrics.

## 🟠 Advanced / SRE (111–150)

111. 🔥 **How to set SLOs?** Pick user-centric SLIs (successful request ratio, latency < X), set targets from user expectations and history, and agree on them with product.
112. **SLI formula example?** `good requests / valid requests` over 30 days, with good = non-5xx and latency < 300ms.
113. 🔥 **Burn rate alerting?** Burn rate = error rate / (1 − SLO). Page on fast burn (14.4× over 1h and 5m windows); open a ticket on slow burn (1× over 3 days). Multi-window, multi-burn-rate alerts.
114. **Error budget policy?** If the budget is exhausted, freeze features and prioritise reliability work.
115. **Toil?** Manual, repetitive operational work that scales linearly. Aim to keep it under 50% of SRE time.
116. **Alert design principles?** Alert on symptoms rather than causes, make 
every alert actionable, link a runbook, route by severity.
117. **Alert fatigue causes and fixes?** Noisy thresholds, duplicates, non-actionable alerts. Tune them, group them, delete them, use SLO-based alerts.
118. **Severity levels?** SEV1 (major outage) → SEV4 (minor), each with defined response times and communications.
119. **Incident command roles?** Incident commander, communications lead, operations/subject expert, scribe.
120. **Incident lifecycle?** Detect → triage → mitigate → resolve → postmortem → follow-up actions.
121. **Blameless postmortem template?** Summary, impact, timeline, root cause(s), contributing factors, what went well and badly, action items with owners and dates.
122. **5 Whys?** Root cause technique: keep asking "why" until you reach a systemic cause.
123. **Observability cost control?** Reduce cardinality, sample traces, filter debug logs, tier storage, set retention, use recording rules, use the Infrequent Access log class.
124. **High cardinality problems?** Prometheus memory blowup and slow queries. Drop labels (`metric_relabel_configs`).
125. **Logs vs metrics: when to use which?** Metrics for alerting and trends (cheap). Logs for detailed debugging. Traces for latency across services.
126. **Exemplars?** Link a metric data point to a trace ID.
127. **Monitoring as code?** Alarms and dashboards in Terraform/CDK, PromRules in Git, reviewed in PRs.
128. **Observability for serverless?** Lambda Insights, X-Ray, structured logs (Powertools), EMF metrics.
129. **Observability for microservices?** Consistent tags, trace propagation, service-level dashboards, dependency maps.
130. **Capacity planning with metrics?** Trend analysis, saturation forecasting, load tests linked to resource curves.
131. **Chaos engineering and observability?** Hypothesis-driven experiments (AWS FIS) that verify alerts fire and dashboards show the problem.
132. **Game days?** Planned incident simulations to train teams and test runbooks.
133. **DORA metrics and observability?** MTTR depends on detection and diagnosis speed.
134. **AIOps?** ML anomaly detection, alert correlation, root-cause hints (DevOps Guru, Datadog Watchdog).
135. **Distributed tracing overhead?** Small with sampling; set sampling rates per service.
136. **Golden dashboard layout?** Top: SLO status and error budget. Then golden signals. Then dependencies. Then infrastructure.
137. **Multi-region observability?** Per-region dashboards plus a global aggregate, cross-region alarms, synthetics from multiple regions.
138. **Observability in regulated environments?** Immutable audit logs, retention, PII masking, access control on logs.
139. **eBPF observability?** Kernel-level visibility with no code changes (Pixie, Cilium Hubble, Parca).
140. **Log sampling strategies?** Keep all errors, sample successful requests at 1–10%, dynamic sampling.
141. **Correlation IDs?** Generate at the edge, propagate in headers, log everywhere.
142. **Alert routing?** By service ownership (team labels) to the right on-call rotation.
143. **Escalation policies?** Primary → secondary → manager after N minutes unacknowledged.
144. **Status pages?** External communication during incidents, updated on a set schedule.
145. **SLO for batch jobs?** Freshness (data no older than X) and completion success rate.
146. **SLO for data pipelines?** Freshness, correctness, completeness.
147. **Measure user experience?** Core Web Vitals (RUM), Apdex, synthetic journeys.
148. **Apdex?** (satisfied + tolerating/2) / total, based on a threshold T.
149. **Why p99 matters at scale?** With fan-out to many services, most users hit someone's p99.
150. **Observability maturity model?** Reactive monitoring → proactive alerts → SLOs → full observability → automated remediation.

## 🔴 Scenarios & incidents (151–200)

151. 🔥 **You get paged at 3 AM: error rate 15%. Walk through.** Acknowledge → check recent changes (deploys, config) → dashboards (which endpoint, region, AZ) → roll back if it's deploy-related → logs and traces for the cause → communicate on schedule → resolve → postmortem.
152. 🔥 **Users complain the app is slow but dashboards look green.** Check p99 (not the average), per-region and per-endpoint views, client-side RUM, synthetic checks, and dependencies not being monitored. Then add the missing SLIs.
Ans: Check the p99 latency, as it represents the experience of the majority of users. Look at per-region and per-endpoint views to identify any anomalies. Use client-side RUM to understand the user experience. Run synthetic checks to simulate user behavior. Ensure all dependencies are being monitored.
153. **CPU alarm fires every night at 2 AM.** A scheduled batch or backup. Either a known pattern (adjust the alarm or schedule) or optimise the job. Avoid noisy pages.
154. **Alert didn't fire during an outage.** Check alarm config (dimension, statistic, period), missing data treatment, the SNS subscription not confirmed, PagerDuty integration. Test alerts regularly.
155. **Too many alerts; on-call is burnt out.** Audit the alerts over 30 days: delete non-actionable ones, merge duplicates, move to SLO burn alerts, auto-remediate common fixes.
156. **Memory slowly increases until OOM every week.** A leak. Trend dashboards, heap profiling, correlate with releases, add an alert on growth rate.
157. **Disk space alarm at 90% on many servers.** Log rotation missing. Fix logrotate and ship logs off-host. Alert at 80% with a forecast.
Ans: Check if log rotation is configured properly. If not, set up logrotate to manage log files and prevent disk space from filling up. Ensure logs are shipped off-host to a centralized logging system. Adjust the alert threshold to 80% and implement a forecast to predict when disk space will reach critical levels.
158. **Latency spikes every 10 minutes.** Correlate with GC pauses, cron jobs, cache expiry (thundering herd), autoscaling events.
Ans: Investigate the timing of the latency spikes and correlate them with potential causes such as garbage collection (GC) pauses, scheduled cron jobs, cache expiry events that may lead to a thundering herd problem, or autoscaling events. Analyze logs and metrics around those time intervals to identify the root cause and implement appropriate mitigations, such as optimizing GC settings, staggering cron jobs, or improving cache management.
159. **5xx errors only from one AZ.** A bad instance, AZ impairment, or an AZ-local dependency. Shift traffic away (zonal shift) and investigate.Ans: Check the health of instances in the affected Availability Zone (AZ) and identify any bad instances. Investigate if there is an AZ-local dependency that may be causing the 5xx errors. Consider shifting traffic away from the affected AZ to other healthy AZs (zonal shift) to mitigate the impact on users while you investigate and resolve the underlying issue.
160. **A trace shows 80% of time spent in the DB call.** Find the query, EXPLAIN it, add an index or cache, check the connection pool waits.
161. **Logs missing from CloudWatch for some pods.** Fluent Bit issues: memory limits, a backpressure buffer, IAM permissions, throttling (PutLogEvents), the log group not existing.
162. **CloudWatch Logs bill tripled.** A debug level left on, a chatty new service, a duplicate shipping path. Find the top log groups by IncomingBytes and set retention and sampling.
163. **Prometheus OOMs.** Cardinality explosion from a new label. Find the top series with `topk(10, count by (__name__)({__name__=~".+"}))`, drop the label, add limits.
164. **Grafana dashboard slow.** Heavy queries over long ranges. Use recording rules, shorter default ranges, caching.
165. **Need to alert if a cron job didn't run.** A heartbeat metric pushed on success plus an alarm with missing data treated as breaching.
166. **Need to alert on certificate expiry.** ACM's `DaysToExpiry` metric (or a blackbox exporter `probe_ssl_earliest_cert_expiry`) with an alarm at < 30 days.
167. **Need to detect a deployment that increased error rate.** Annotate deploys on dashboards, compare canary and baseline, automatic rollback on alarm.
168. **Distributed system: which service is the root cause?** Service map plus traces: find the first service with errors or latency in the critical path. Logs filtered by trace_id.
169. **Queue depth growing.** Consumers are slow or failing. Check consumer errors, scale consumers, check DLQ, the downstream dependency.
170. **Kafka consumer lag alert.** Scale consumers (up to the partition count), check processing time and rebalances.
171. **Pods restarting frequently but no alert.** Add an alert on `increase(kube_pod_container_status_restarts_total[15m]) > 3`.
172. **Deployment stuck with fewer replicas.** Alert on `kube_deployment_status_replicas_available < spec`.
173. **Node NotReady alert.** Drain and replace. Investigate kubelet and disk pressure.
174. **DB replica lag alert.** Long queries on the replica, heavy writes, undersized replica. Route reads to the primary temporarily.
175. **External API dependency slow.** Add timeouts, a circuit breaker, monitor the dependency's latency separately, show a status banner.
176. **Write a CloudWatch alarm in Terraform for ALB 5xx > 1%.**
```hcl
resource "aws_cloudwatch_metric_alarm" "alb_5xx" {
  alarm_name = "alb-5xx-rate"
  comparison_operator = "GreaterThanThreshold"
  threshold = 1
  evaluation_periods = 5
  datapoints_to_alarm = 3
  metric_query {
    id = "rate"
    expression = "100*m1/m2"
    label = "5xx %"
    return_data = true
  }
  metric_query {
    id = "m1"
    metric { namespace = "AWS/ApplicationELB"  metric_name = "HTTPCode_Target_5XX_Count"  period = 60  stat = "Sum"  dimensions = { LoadBalancer = var.alb_suffix } }
  }
  metric_query {
    id = "m2"
    metric { namespace = "AWS/ApplicationELB"  metric_name = "RequestCount"  period = 60  stat = "Sum"  dimensions = { LoadBalancer = var.alb_suffix } }
  }
  alarm_actions = [var.sns_topic_arn]
  treat_missing_data = "notBreaching"
}
```
177. **Write a Prometheus alert rule for high error rate.**
```yaml
- alert: HighErrorRate
  expr: sum(rate(http_requests_total{code=~"5.."}[5m])) / sum(rate(http_requests_total[5m])) > 0.05
  for: 10m
  labels: { severity: page }
  annotations: { summary: "5xx > 5% for 10m", runbook: "https://wiki/runbooks/high-error-rate" }
```
178. **Logs Insights: find the slowest requests in the last hour.** `fields @timestamp, path, duration | sort duration desc | limit 20`.
179. **Logs Insights: count errors per 5 minutes.** `filter level="ERROR" | stats count() by bin(5m)`.
180. **Find top IPs causing 4xx in ALB logs (Athena).** `SELECT client_ip, count(*) FROM alb_logs WHERE elb_status_code LIKE '4%' GROUP BY 1 ORDER BY 2 DESC LIMIT 10;`
181. **Design monitoring for a new microservice from scratch.** Define SLIs and SLOs → instrument (OTel) → RED metrics + structured logs + traces → dashboards → burn-rate alerts with runbooks → synthetics → review after launch.
Ans: Start by defining Service Level Indicators (SLIs) and Service Level Objectives (SLOs) that reflect user experience. Instrument the service using OpenTelemetry (OTel) to collect metrics, logs, and traces. Implement RED metrics (Rate, Errors, Duration) along with structured logging and distributed tracing. Create dashboards to visualize key metrics and set up burn-rate alerts with associated runbooks for incident response. Finally, implement synthetic monitoring to simulate user interactions and review the observability setup after launch to ensure it meets operational needs.
182. **Design centralised logging for 100 accounts.** Subscription filters → Kinesis/Firehose in a log account → S3 (Athena) + OpenSearch (hot data), retention tiers, access controls.
183. **Design observability for EKS.** Container Insights or AMP + Grafana, Fluent Bit → CloudWatch/Loki, ADOT for traces, kube-state-metrics alerts, cost via Kubecost.
184. **Migrating from Nagios to modern monitoring.** Inventory the checks → map them to Prometheus/CloudWatch → shift to SLO-based alerting → run both in parallel → decommission.
185. **Choosing between CloudWatch and Prometheus/Grafana.** CloudWatch: native AWS, low operations work. Prometheus: Kubernetes-native, PromQL, portable. Many teams use both (AMP/AMG).
186. **Choosing Datadog vs open source.** Datadog: fast, unified, expensive at scale. Open source: cheaper licences but more operations effort.
187. **Postmortem: alert came 20 minutes late.** Long evaluation windows or a metric delay (CloudWatch 1-5 minutes). Use high-resolution metrics or synthetics; tune M-of-N.
188. **Postmortem: on-call couldn't find the runbook.** Link runbooks in the alert annotations, centralise them, review them quarterly.
189. **Business wants a "system health" dashboard.** SLO status, error budget, key business KPIs (orders/min), with no infrastructure noise.
190. **Detect a sudden drop in traffic (silent failure).** An anomaly detection alarm on RequestCount, or alert on business KPIs dropping below the expected band.
191. **Monitor a third-party SaaS dependency.** Synthetics calling their API, a status page RSS feed, latency/error metrics on your client.
192. **How do you validate that monitoring works?** Chaos tests and game days, intentional failures in staging, alert unit tests (promtool test rules).
193. **Reduce MTTR by 50%.** Better alerts with context, runbooks, one-click rollback, trace/log correlation, incident drills.
194. **Developers don't look at dashboards.** Put dashboards in PRs and deploy notifications, give teams ownership of their SLOs, send weekly SLO reports.
195. **An alert fires with no clear owner.** Add ownership labels and routing, and an "unowned" queue that's reviewed weekly.
196. **Logs contain credit card numbers.** Purge and mask them, fix the app logging, add data protection policies and detection (Macie for S3 logs).
197. **The monitoring system itself is down.** Meta-monitoring: a watchdog alert (always firing → missing means monitoring is broken), external heartbeat (Dead Man's Snitch).
198. **Explain observability to a manager in one minute.** "We can see what users experience, get warned before they notice, and find the cause in minutes instead of hours."
ans: Observability is the ability to understand the internal state of a system based on the data it produces, such as metrics, logs, and traces. It allows us to monitor user experience, detect issues proactively, and quickly diagnose and resolve problems, ultimately improving reliability and performance.
199. **What metrics would you put on an API dashboard?** RPS, error %, p50/p95/p99 latency, saturation (CPU, memory, DB connections), dependency latency, deploy markers.
200. 🔥 **Tell me about an incident you handled end to end.** STAR: detection (alert), mitigation (rollback, scale), root cause (trace/log evidence), prevention (alerts, tests), metrics (MTTR, customer impact).
eg: "I was on call when our payment service started returning 5xx errors. I acknowledged the alert and immediately checked the dashboards, which showed a spike in error rates coinciding with a recent deployment. I rolled back the deployment to the previous stable version, which mitigated the issue. I then analyzed the logs and traces to identify that a new database query was causing timeouts due to missing indexes. After fixing the query and adding the necessary indexes, I redeployed the service. Finally, I documented the incident in a postmortem, including action items to prevent similar issues in the future, such as adding automated tests for database queries and improving our deployment review process."

eg: "During a routine check, I noticed an alert indicating that our API's error rate had spiked to 15%. I immediately acknowledged the alert and began investigating. I checked the recent deployment logs and found that a new feature had been rolled out just before the spike. I rolled back the deployment, which temporarily mitigated the issue. Next, I analyzed the logs and traces to pinpoint the root cause, which turned out to be a misconfigured database query that was causing timeouts. After fixing the query and redeploying the service, I monitored the system to ensure stability. Finally, I documented the incident in a postmortem, outlining the steps taken, root cause analysis, and preventive measures for future deployments."

eg: "While on call, I received an alert that our web application was experiencing increased latency. I quickly checked the dashboards and noticed that the p99 latency had spiked significantly. I correlated this with recent changes and found that a new caching layer had been introduced. I rolled back the caching changes, which immediately improved latency. Upon further investigation, I discovered that the caching layer was not properly configured for certain endpoints, leading to cache misses and increased load on the database. I fixed the configuration and redeployed the caching layer. After confirming that latency returned to normal levels, I documented the incident in a postmortem, including lessons learned and steps to prevent similar issues in future deployments."

eg with tools used: "During an on-call shift, I received a PagerDuty alert indicating that our payment processing service was returning 5xx errors. I immediately acknowledged the alert and checked the Grafana dashboards, which showed a spike in error rates and increased latency. Using CloudWatch Logs Insights, I filtered the logs for the affected service and identified that a recent deployment had introduced a new database query that was causing timeouts. I rolled back the deployment using AWS CodeDeploy, which mitigated the issue. I then used AWS X-Ray to trace the requests and confirmed that the database query was indeed the root cause. After fixing the query and adding necessary indexes, I redeployed the service. Finally, I documented the incident in a postmortem, including action items such as implementing automated tests for database queries and improving our deployment review process to prevent similar issues in the future."

eg with cloud watch: "While on call, I received a CloudWatch alarm indicating that our API's error rate had exceeded the threshold. I immediately acknowledged the alert and checked the CloudWatch dashboards, which showed a spike in 5xx errors coinciding with a recent deployment. I rolled back the deployment using AWS CodeDeploy, which mitigated the issue. I then used CloudWatch Logs Insights to analyze the logs and identified that a new database query was causing timeouts due to missing indexes. After fixing the query and adding the necessary indexes, I redeployed the service. Finally, I documented the incident in a postmortem, including action items such as implementing automated tests for database queries and improving our deployment review process to prevent similar issues in the future."
