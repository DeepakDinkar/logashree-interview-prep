# Resume Metrics: Before vs After (Interview Answers)

> ⚠️ **Change the example numbers to your real numbers before the interview.** The times, costs and step counts below are realistic examples. Use only what you actually did and measured. If you're not sure of an exact number, say "roughly" and explain how you estimated it.
>
> **How to answer any "how did you get X%?" question:**
> 1. **Before:** how it was done and how long it took
> 2. **Change:** what you built
> 3. **After:** how long it takes now
> 4. **Math:** (before − after) ÷ before

---

## QOMOI (Independent Project)

### 1. Terraform: 70% less manual provisioning effort
| | Before | After |
|---|---|---|
| Process | Created VPC, subnets, security groups, ECS, IAM roles, S3 and CloudFront by hand in the AWS Console | `terraform plan` + `terraform apply` from code |
| Time per environment | ~5 hours, plus fixing mistakes | ~1.5 hours, including review and validation |
| Problems | Forgotten settings, environments that didn't match, no record of changes | Repeatable, version-controlled in Git, changes reviewed |

**Math:** (5 − 1.5) ÷ 5 = 70%

**Say:** "Before, I built everything in the console. One environment took about 5 hours, and I often had to fix missed settings. After I wrote it in Terraform, a full environment takes about 1.5 hours, mostly reviewing the plan and testing. That's about 70% less effort."

### 2. Render → AWS: 35% lower infrastructure cost
| | Before (Render) | After (AWS) |
|---|---|---|
| Hosting | Render web service + managed Postgres on paid plans | ECS (Fargate) + S3/CloudFront for static files + PostgreSQL |
| Monthly cost | ~$100/month | ~$65/month |
| Why it's cheaper | Fixed plan pricing, paying for capacity we didn't use | Tasks sized to real usage, static files served from S3/CloudFront, unused resources removed |

**Math:** (100 − 65) ÷ 100 = 35%

**Say:** "On Render we paid fixed plan prices of about $100 a month. After moving to AWS, I sized the ECS tasks to actual usage and served static files from S3 and CloudFront. The monthly bill came to about $65, so 35% lower. I compared similar billing months and left out one-time migration costs."

**Follow-up to expect:** "Isn't AWS usually more expensive?" → "It can be. The savings came from right-sizing and from moving static content to S3/CloudFront. I checked it in AWS Cost Explorer."

### 3. GitHub Actions: over 80% less release effort
| | Before | After |
|---|---|---|
| Steps | Pull code → build locally → build Docker image → push to ECR → update ECS service → check it worked | Push/merge to `main` → the workflow builds, pushes and deploys on its own |
| Hands-on time per release | ~45–60 minutes | ~5–10 minutes (merge and check) |

**Math:** (50 − 8) ÷ 50 ≈ 84% → "over 80%"

**Say:** "Before, a release took me about 50 minutes of manual commands. Now merging to main triggers a pipeline that builds the image, pushes it to ECR and updates ECS. My hands-on time is about 8 minutes to merge and confirm, so over 80% less."

### 4. Docker (2 workloads): no environment-specific issues
No percentage on the resume, so explain it this way:
- **Before:** "It works on my machine" problems. Different versions of Node, Python or libraries in dev and prod caused failed deployments.
- **After:** The same Docker image is used in dev and prod, so those version mismatches went away.

### 5. CloudWatch: 50% faster incident detection
| | Before | After |
|---|---|---|
| How issues were found | Users reported them, or I happened to check the logs | CloudWatch alarms (CPU, memory, 5xx errors, unhealthy tasks) → email/SNS alert |
| Average time to detect | ~30 minutes | ~15 minutes or less |

**Math:** (30 − 15) ÷ 30 = 50%

**Say:** "Before, we only found out about problems when a user noticed or when I checked logs, about 30 minutes on average. After I added CloudWatch alarms, the alert comes within minutes. Detection time dropped by about half."

### 6. IAM least privilege (10+ resources)
- **Before:** Wide permissions such as `AdministratorAccess` or `*` actions on roles/users
- **After:** A separate role for each service (ECS task role, execution role, CI/CD deploy role), each limited to the specific actions and resource ARNs it needs

---

## UNFI (Cognizant, Feb 2023 – Aug 2025)

### 1. GitHub Actions: 60% less manual deployment effort
| | Before | After |
|---|---|---|
| Process | Manual build, copy artifacts, deploy by hand following a checklist | Automated build → scan → deploy; people only approve and verify |
| Effort per deployment | ~2.5 hours | ~1 hour (approvals, checks after deployment) |

**Math:** (2.5 − 1) ÷ 2.5 = 60%

**Why only 60% and not 80%:** In an enterprise project, approvals, change tickets and validation steps stay manual.

### 2. Terraform modules: 50% less environment setup effort
| | Before | After |
|---|---|---|
| Process | Each environment written separately or copied and edited | Reusable modules (VPC, EC2, RDS, IAM, S3) with a different variables file per environment |
| Time per new environment | ~2 days | ~1 day |

**Math:** (2 − 1) ÷ 2 = 50%

### 3. CloudWatch dashboards: 40% faster issue identification
| | Before | After |
|---|---|---|
| Process | Searching logs on each server or service to find the problem | One dashboard (CPU, memory, errors, RDS metrics) + alarms |
| Time to find the affected component | ~25 minutes | ~15 minutes |

**Math:** (25 − 15) ÷ 25 = 40%

**Difference from QOMOI's 50%:** This number is time to *identify the problem area*, not time to *detect* that something is wrong.

### 4. SonarQube in CI/CD
- **Before:** Code quality was checked by hand in code review, if at all
- **After:** Every PR is scanned automatically, and the quality gate fails the pipeline on bugs, vulnerabilities or low coverage

---

## World Bank Group (Cognizant, Dec 2021 – Feb 2023)

### Shell scripting: 30% less manual effort
| | Before | After |
|---|---|---|
| Tasks | Log cleanup, disk usage checks, service health checks, backups run by hand | Shell scripts scheduled with cron |
| Time per day | ~2 hours | ~1.4 hours (only reviewing output and handling exceptions) |

**Math:** (2 − 1.4) ÷ 2 = 30%

---

## Quick Tips
- **Know how you measured it:** "I timed the manual process over several releases and compared the averages."
- **Don't overclaim:** If a team achieved it, say "we," and then describe your own part.
- **Keep your story consistent:** Don't change the numbers between rounds. Learn this sheet well.
- **If pushed:** "It's an approximate figure based on average time before and after, not a formal study."
