# 📖 Security & Cost — Definitions & Examples

> Roadmap: [`../Roadmap/10-Security-Cost.md`](../Roadmap/10-Security-Cost.md)

### 📚 Reference docs
- [AWS Security best practices](https://docs.aws.amazon.com/security/) · [IAM best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
- [Secrets Manager](https://docs.aws.amazon.com/secretsmanager/) · [SSM Parameter Store](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html) · [KMS](https://docs.aws.amazon.com/kms/)
- [GuardDuty](https://docs.aws.amazon.com/guardduty/) · [AWS Config](https://docs.aws.amazon.com/config/) · [Security Hub](https://docs.aws.amazon.com/securityhub/) · [AWS WAF](https://docs.aws.amazon.com/waf/)
- [Cost Optimization pillar](https://docs.aws.amazon.com/wellarchitected/latest/cost-optimization-pillar/welcome.html) · [Cost Explorer](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html) · [Trusted Advisor](https://aws.amazon.com/premiumsupport/technology/trusted-advisor/)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/) · [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) · [Trivy](https://trivy.dev/) · [Checkov](https://www.checkov.io/)

---

## Security
**Least privilege** 🔥🔥 — grant only the permissions needed; start from deny. (Your resume: least-privilege across 10+ resources.)
**IAM Role vs User** 🔥 — role = temporary, assumable, no stored keys (for services/CI); user = long-lived human identity. Prefer roles.
**Permission boundary / SCP** — max permissions cap for a principal / whole account (Organizations).

**Secrets management** 🔥🔥
- **Secrets Manager** — stores secrets with **automatic rotation**; costs per secret.
- **SSM Parameter Store (SecureString)** — cheaper key/value config + secrets, KMS-encrypted.
- **KMS** — manages encryption keys.
- Rule: **never** commit secrets to code/Git/`.tfvars`; inject at deploy (GitHub Secrets + OIDC, or pull from Secrets Manager).

**Encryption** 🔥 — **at rest** (KMS, S3 SSE, EBS/RDS encryption) and **in transit** (TLS via ACM certs).
**Network security** — least-open Security Groups, private subnets for app/DB, **WAF** (filter web attacks), VPC endpoints.
**S3 security** — Block Public Access + bucket policy + SSE; serve via CloudFront OAC.

**Shift-left / scanning in CI** 🔥 — scan before deploy:

- **SAST** (CodeQL) — static code analysis.
    Ans: SAST = Static Application Security Testing, which involves analyzing the source code of an application to identify potential security vulnerabilities. It is typically performed during the development phase and helps developers catch security issues early in the software development lifecycle.
- **SCA / dependency** (Dependabot) — vulnerable libraries.
    Ans: SCA = Software Composition Analysis, which involves analyzing the dependencies of an application to identify potential security vulnerabilities. It is typically performed during the development phase and helps developers catch security issues early in the software development lifecycle.
- **Container scan** (Trivy / ECR) — image CVEs.
    Ans: Container scan = the process of analyzing container images for known security vulnerabilities (CVEs) in the software packages and libraries included in the image. Tools like Trivy or ECR image scanning can be used to perform this analysis, helping to ensure that containerized applications are secure before deployment.
- **IaC scan** (Checkov / tflint) — Terraform misconfig.
    Ans: IaC scan = the process of analyzing Infrastructure as Code (IaC) files for potential security vulnerabilities or misconfigurations. Tools like Checkov or tflint can be used to perform this analysis, helping to ensure that the infrastructure is secure before deployment.  
**GuardDuty** — threat detection. 
    Ans: GuardDuty = a managed threat detection service provided by AWS that continuously monitors for malicious or unauthorized behavior to help protect AWS accounts and workloads. It analyzes various data sources, such as VPC Flow Logs, CloudTrail event logs, and DNS logs, to identify potential security threats and generate actionable findings for further investigation and remediation.
**Config** — compliance rules.
    Ans: AWS Config = a service that enables you to assess, audit, and evaluate the configurations of your AWS resources. It continuously monitors and records resource configurations, allowing you to track changes, assess compliance with best practices and regulatory requirements, and troubleshoot operational issues. AWS Config provides a detailed view of the configuration history and relationships between resources, helping you maintain security and compliance in your AWS environment.
 **Security Hub** — aggregates findings. 
    Ans: Security Hub = a centralized security service provided by AWS that aggregates, organizes, and prioritizes security findings from multiple AWS services and third-party security tools. It provides a comprehensive view of the security posture of your AWS environment, allowing you to identify and remediate potential security issues more effectively. Security Hub also offers automated compliance checks against industry standards and best practices, helping you maintain a secure and compliant cloud environment.
 **CloudTrail** — audit.

## Cost optimization 🔥
- **Right-sizing** — match instance size to real usage.
    Ans: Right-sizing = the process of adjusting the size and capacity of cloud resources (such as EC2 instances, RDS databases, or EBS volumes) to match the actual usage and performance requirements of your applications. This helps to optimize costs by ensuring that you are not over-provisioning resources, which can lead to unnecessary expenses. Right-sizing involves monitoring resource utilization, analyzing performance metrics, and making informed decisions to scale resources up or down as needed.
- **Auto Scaling** — pay only for needed capacity.
- **Pricing models** — On-Demand (flexible), **Reserved/Savings Plans** (commit, cheaper), **Spot** (spare capacity, up to 90% off, interruptible).
- **S3 lifecycle** → Glacier for cold data.
    Ans: S3 lifecycle = a feature of Amazon S3 that allows you to automatically manage the lifecycle of your objects by defining rules for transitioning them between different storage classes (such as S3 Standard, S3 Standard-IA, S3 One Zone-IA, and S3 Glacier) or for expiring them after a certain period of time. This helps to optimize storage costs by moving infrequently accessed data to lower-cost storage classes or deleting objects that are no longer needed.
- **Kill waste** — unattached EBS, idle Elastic IPs, old snapshots.
    Ans: Kill waste = the practice of identifying and eliminating unused or underutilized cloud resources (such as unattached EBS volumes, idle Elastic IPs, or old snapshots) to reduce costs and improve resource efficiency. By regularly auditing your cloud environment and removing unnecessary resources, you can optimize your cloud spending and ensure that you are only paying for the resources that are actively being used.
- **Visibility** — Cost Explorer,
    Ans: Cost Explorer = a tool provided by AWS that allows you to visualize, analyze, and manage your AWS costs and usage. It provides detailed insights into your spending patterns, helping you identify cost drivers, track trends, and make informed decisions to optimize your cloud costs. Cost Explorer offers various filtering and grouping options, enabling you to drill down into specific services, accounts, or time periods to gain a better understanding of your AWS expenses.
 **Budgets** + alerts, **Trusted Advisor**, tagging for ownership.
(Your resume: cut infra cost 35% via Render→AWS migration + right-sizing.)

---

## 🎯 Likely interview Qs
- Explain least privilege; tell your IAM story.
- IAM role vs user vs policy.
- Where do you store secrets? Secrets Manager vs Parameter Store.
- How do you keep secrets out of source and inject at deploy?
- Encryption at rest vs in transit.
- How do you secure an S3 bucket?
- Shift-left security: what scans run in your pipeline?
- How did you reduce AWS cost? (right-size, autoscale, spot/reserved, lifecycle)
- Shared Responsibility Model.
