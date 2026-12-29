# Resume Numbers: Memorization Script

> Written the way an experienced DevOps engineer would explain it in an interview: first person, calm, specific.
> ⚠️ The baseline numbers (hours, $, minutes) are **illustrative**. Replace them with your real figures and keep them the same in every interview.

---

## 🧠 Memory Hook (learn this first)

**QOMOI → "5 to 1.5, 100 to 65, 50 to 8, 30 to 15"**
**UNFI → "2.5 to 1, 2 days to 1, 25 to 15"**
**World Bank → "2 hours to 1.4"**

| # | Claim | Before → After | One-word reason |
|---|---|---|---|
| Q1 | Terraform 70% | 5 hrs → 1.5 hrs | **Code** |
| Q2 | Cost 35% | $100 → $65 /month | **Right-size** |
| Q3 | Release 80%+ | 50 min → 8 min | **Pipeline** |
| Q4 | Detection 50% | 30 min → 15 min | **Alarms** |
| U1 | Deploy 60% | 2.5 hrs → 1 hr | **Automate** |
| U2 | Env setup 50% | 2 days → 1 day | **Modules** |
| U3 | Identify 40% | 25 min → 15 min | **Dashboard** |
| W1 | Ops tasks 30% | 2 hrs → 1.4 hrs/day | **Scripts** |

---

## 🔷 QOMOI: Independent DevOps Project

### Q1. Terraform: 70% less provisioning effort
> "When I started QOMOI, I was building everything by hand in the AWS console: the VPC, subnets, security groups, ECS cluster, IAM roles, S3 and CloudFront. One full environment took me around **five hours**, and I would usually miss something, like a security group rule or a missing IAM permission, and lose more time debugging.
>
> So I moved all of it into Terraform. Now I run `terraform plan`, review the changes, and apply. A full environment takes about **an hour and a half**, and most of that is reviewing the plan and testing, not clicking. **Five hours down to one and a half is roughly 70%.** The bigger benefit is that every environment is now identical and every change is tracked in Git."

### Q2. Render → AWS: 35% lower cost
> "QOMOI was originally hosted on Render. It was easy to start with, but we were on fixed plan pricing for the web service and the managed Postgres, about **$100 a month**, and paying for capacity we weren't using.
>
> I moved it to AWS. The app runs on ECS with the tasks sized to actual usage, and static assets are served from S3 behind CloudFront, so the containers aren't handling that traffic. I also removed resources we didn't need. The bill settled at around **$65 a month**, about **35% lower**. I compared similar billing months in Cost Explorer and didn't count the one-time migration cost."

**If asked "Isn't AWS usually more expensive?"**
> "It can be if you just lift and shift. The savings came from right-sizing and from offloading static content to CloudFront, not from AWS being cheaper by default."

### Q3. GitHub Actions: over 80% less release effort
> "Before automation, a release meant pulling the latest code, building locally, building the Docker image, tagging and pushing it to ECR, updating the ECS service, and then watching it to make sure it came up healthy. That was about **50 minutes** of hands-on work each time.
>
> I built a GitHub Actions workflow so a merge to main does the build, push and ECS deployment automatically. Now my part is merging the PR and checking the deployment: about **8 minutes**. **50 minutes down to 8 is over 80%.** It also removed mistakes like pushing the wrong image tag."

### Q4. Docker: 2 workloads, consistent environments
> "We had the classic 'works on my machine' problem. Different runtime and library versions between local and production caused deployments to fail. I containerized both workloads, so the same image that's tested is the one that runs in production. Those environment-mismatch failures stopped."

### Q5. CloudWatch: 50% faster incident detection
> "Initially we found out about problems when a user reported them or when I happened to check the logs, on average about **30 minutes** after the issue started.
>
> I set up CloudWatch alarms on CPU, memory, 5xx errors and unhealthy ECS tasks, with notifications through SNS. Now we get alerted within a few minutes. On average detection dropped to about **15 minutes**, so **half the time**. Users are no longer the ones telling us something is wrong."

### Q6. IAM least privilege: 10+ resources
> "Early on, some roles had very broad permissions, close to admin, just to get things working. I went back and created a separate role for each purpose: the ECS task role, the task execution role, and the CI/CD deployment role. Each one is limited to the specific actions and resource ARNs it needs. Across more than ten resources, if one credential leaks, the damage is limited."

---

## 🔶 UNFI: Cognizant (Feb 2023 – Aug 2025)

### U1. GitHub Actions: 60% less manual effort
> "At UNFI, deployments followed a manual checklist: build, copy the artifacts, deploy, verify. One deployment took about **two and a half hours** of someone's time.
>
> I automated the build, scan and deploy steps in GitHub Actions. People still approve the release and verify it afterwards, because that's required in an enterprise setup, but the effort dropped to about **one hour**. That's **60%**."

**If asked "Why 60% here but 80% on QOMOI?"**
> "At UNFI, approvals, change tickets and validation stay manual for compliance reasons. On my own project I don't have those steps, so more of the process could be automated."

### U2. Terraform modules: 50% less environment setup
> "Each environment used to be written separately, or copied from another one and edited by hand. A new environment took about **two days**, including fixing drift and inconsistencies.
>
> I built reusable modules for VPC, EC2, RDS, IAM and S3. Each environment just uses the modules with its own variables file. A new environment now takes about **one day**, half the effort, and the environments stay consistent."

### U3. CloudWatch dashboards: 40% faster issue identification
> "When something broke, the team spent time checking each server and service separately to find the problem, about **25 minutes** to narrow it down.
>
> I built CloudWatch dashboards that show CPU, memory, error rates and RDS metrics for the critical workloads together, plus alarms. Now we can see the affected component in about **15 minutes**. That's **40% faster**.
>
> To be clear, this measures time to *identify* where the problem is, not time to *detect* that something is wrong."

### U4. SonarQube in CI/CD
> "Code quality was checked only in manual reviews, which wasn't consistent. I added SonarQube scanning to the GitHub Actions workflow with a quality gate, so if a PR introduces bugs, vulnerabilities or fails coverage thresholds, the pipeline stops before deployment."

### U5. Lambda automation
> "I used Lambda for small operational jobs, like scheduled cleanup and start/stop tasks, so nobody had to do them by hand."

---

## 🟢 World Bank Group: Cognizant (Dec 2021 – Feb 2023)

### W1. Shell scripting: 30% less manual effort
> "As part of support, we had daily routine checks: disk usage, log cleanup, service health and backups. They took about **two hours a day** by hand.
>
> I wrote shell scripts and scheduled them with cron. The checks now run on their own, and we only review the output and handle exceptions, about **1.4 hours a day**. That's **30% less**. It's a smaller number because reviewing and following up on issues still needs a person."

---

## 🎯 Universal Answer Template (for any number)

> "**Before**, it was [manual process], taking about [X].
> **I** [what you built].
> **Now** it takes about [Y], so roughly [Z]% less.
> I measured it by [comparing average time / billing months / several releases]."

## ✅ Golden Rules
1. **Say "roughly" or "about".** These are averages, not lab measurements.
2. **Separate "I" from "we".** Be clear about your own part.
3. **Know how you measured it.** Average time across several runs, or monthly bills.
4. **Same numbers every time.** Consistency builds credibility.
5. **Be honest about what's still manual.** It makes the claim more believable.
