# 📖 Observability & CloudWatch — Definitions & Examples ⭐

> Roadmap: [`../Roadmap/09-Observability-CloudWatch.md`](../Roadmap/09-Observability-CloudWatch.md)

### 📚 Reference docs
- [Amazon CloudWatch docs](https://docs.aws.amazon.com/cloudwatch/) · [Logs Insights query syntax](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/CWL_QuerySyntax.html)
- [CloudWatch Alarms](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html) · [CloudTrail](https://docs.aws.amazon.com/cloudtrail/) · [AWS X-Ray](https://docs.aws.amazon.com/xray/)
- [Google SRE Book (free)](https://sre.google/books/) · [SRE Workbook](https://sre.google/workbook/table-of-contents/)
- [Golden Signals](https://sre.google/sre-book/monitoring-distributed-systems/) · [RED method](https://grafana.com/blog/2018/08/02/the-red-method-how-to-instrument-your-services/) · [USE method](https://www.brendangregg.com/usemethod.html)
- [OpenTelemetry](https://opentelemetry.io/docs/) · [Prometheus](https://prometheus.io/docs/) · [Grafana](https://grafana.com/docs/)

---

## Three pillars 🔥
- **Logs** — discrete events (what happened, with detail).
- **Metrics** — numeric time-series (CPU %, request count, latency).
- **Traces** — a request's path across services (find the slow hop).
**Monitoring vs Observability** — monitoring = watch known dashboards/alarms; observability = ability to ask *new* questions about unknown problems from your telemetry.

## CloudWatch 🔥🔥
**CloudWatch Logs** — Log **Groups** (per app) → Log **Streams** (per source). Collected via CloudWatch Agent (EC2) or `awslogs`/FireLens (ECS/EKS). Query with **Logs Insights**.
```
fields @timestamp, @message | filter @message like /ERROR/ | sort @timestamp desc | limit 20
```
**CloudWatch Metrics** — namespaces + dimensions; built-in (CPU, NetworkIn, RequestCount, Latency) + custom (`put-metric-data`). Statistics: avg, sum, p99.
**CloudWatch Alarm** 🔥 — watches a metric vs threshold over periods; states **OK / ALARM / INSUFFICIENT_DATA**; action → **SNS** (email/Slack/PagerDuty) or Auto Scaling.
**Dashboard** — widgets = single pane of glass per service/env.
**Composite alarm** — combine alarms to cut noise.

**CloudWatch vs CloudTrail** 🔥 — CloudWatch = performance/logs/metrics; **CloudTrail** = API audit (who called what, when). **X-Ray** = distributed tracing. **VPC Flow Logs** = network traffic.

## Alarm → SNS flow (your resume story) 🔥
`CPU > 80% for 5 min → CloudWatch Alarm → SNS topic → email/Slack → on-call` (and Auto Scaling adds capacity). This is how you cut detection time ~50%.

## SRE concepts 🔥
- **SLI** — a measured indicator (e.g. % successful requests).
    Ans: SLI = Service Level Indicator, SLO = Service Level Objective, SLA = Service Level Agreement. SLI is a metric that indicates the level of service provided, such as the percentage of successful requests or the latency experienced by users. It is used to measure the performance and reliability of a service.
- **SLO** — your internal target (e.g. 99.9% success).
    Ans: SLO = Service Level Objective, which is a specific target or goal set for a service based on the SLI. For example, if your SLI is the percentage of successful requests, your SLO might be to maintain 99.9% success over a given time period. It represents the level of service you aim to provide to your users.
- **SLA** — contractual promise to customers (with penalties); looser than SLO.
- **Error budget** — allowed failure = `1 − SLO`; spend it on releases, freeze when exhausted.
    Ans: Error budget = the amount of allowable failure or downtime for a service, calculated as `1 - SLO`. It represents the tolerance for errors or failures within a given time period. If the error budget is exhausted, it may trigger actions such as freezing new releases or implementing additional safeguards to maintain service reliability.
- **MTTR** — mean time to recover.
    Ans: MTTR = Mean Time to Recovery, which is the average time it takes to restore a service after a failure or incident. It measures the efficiency of the incident response and recovery process, and a lower MTTR indicates a faster recovery time.
- **MTBF** — mean time between failures.
    Ans: MTBF = Mean Time Between Failures, which is the average time between successive failures of a service. It measures the reliability of the service, and a higher MTBF indicates a more reliable service.    
- **RED** (Rate, Errors, Duration) for services; 
    Ans: RED = a monitoring methodology that focuses on three key metrics for services: Rate (the number of requests per second), Errors (the number of failed requests), and Duration (the latency or response time of requests). It helps in identifying performance issues and ensuring the service meets its SLOs.
 **USE** (Utilization, Saturation, Errors) for resources.
    Ans: USE = a monitoring methodology that focuses on three key metrics for resources: Utilization (the percentage of resource capacity being used), Saturation (the degree to which the resource is overloaded or constrained), and Errors (the number of errors or failures related to the resource). It helps in identifying resource bottlenecks and ensuring optimal performance.
- **p50 vs p99** — median vs tail latency (p99 = what your unhappiest users feel).
    Ans: p50 = 50th percentile latency, which represents the median response time experienced by users. p99 = 99th percentile latency, which represents the response time experienced by the slowest 1% of users. Monitoring both p50 and p99 helps in understanding the overall performance of a service and identifying potential issues that may affect user experience.
- **Alert fatigue** — too many noisy alerts; alert on **symptoms/SLO burn**, not every blip.
    Ans: Alert fatigue = a phenomenon where users become desensitized to alerts due to receiving too many notifications, often leading to missed critical alerts. To mitigate alert fatigue, it is important to focus on alerting based on symptoms or SLO breaches rather than every minor issue, and to prioritize alerts based on their impact on the service and users.

## Golden signals (Google SRE) — Latency, Traffic, Errors, Saturation.

---

## 🎯 Likely interview Qs
- Logs vs metrics vs traces. Monitoring vs observability.
- Explain your CloudWatch setup (logs→metrics→alarms→SNS→dashboard).
- CloudWatch vs CloudTrail.
- SLI vs SLO vs SLA; what is an error budget?
- How did you reduce MTTR / detection time?
- Which metrics matter for an API? (latency p99, error rate, throughput, saturation)
- How do you avoid alert fatigue?
