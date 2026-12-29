# Production CI/CD Pipeline: Order Service (E-Commerce Platform)

> **Scenario (for interviews):** A customer-facing **Order Service**, a Java 17 / Spring Boot microservice built with **Gradle**, used in a retail e-commerce platform. It handles order placement, payment callbacks and order status. It runs on **AWS EKS** (or ECS Fargate) behind an **ALB** with an **ACM** TLS certificate, uses **RDS PostgreSQL**, and is deployed to **dev → staging → prod**.
>
> **Tooling:** GitHub, GitHub Actions, Gradle, SonarQube, Gitleaks, FOSSA, OWASP Dependency-Check, CodeQL, Checkov, Hadolint, Docker, Trivy, Syft, Cosign, Amazon ECR, Terraform, Helm, Argo Rollouts, OWASP ZAP, k6, CloudWatch, Slack.

---

## 1. Pipeline at a Glance

```
PR / Push
   │
   ▼
┌──────────────────────────── CI (every PR + merge to main) ────────────────────────────┐
│ 1 Checkout → 2 Secret Scan → 3 Lint/Format → 4 Build+Unit Tests → 5 Coverage           │
│ → 6 SonarQube Quality Gate → 7 SAST (CodeQL) → 8 SCA (OWASP DC) → 9 FOSSA License      │
│ → 10 IaC Scan (Checkov) → 11 Dockerfile Lint → 12 Docker Build → 13 Trivy Image Scan   │
│ → 14 SBOM → 15 Push to ECR → 16 Sign Image (Cosign) → 17 ECR Enhanced Scan check       │
└────────────────────────────────────────────────────────────────────────────────────────┘
   │ (artifact = signed, scanned image tagged with Git SHA)
   ▼
┌──────────────────────────── CD (promote the same image) ──────────────────────────────┐
│ DEV:     Pre-deploy checks → Terraform plan/apply → DB migration → Helm deploy         │
│          → Smoke tests → DAST (ZAP)                                                    │
│ STAGING: Pre-deploy checks → Deploy → Integration tests → Performance test (k6)        │
│ PROD:    Change ticket + Manual approval → Pre-deploy checks (ACM, signature, image,   │
│          DB backup, alarms) → Canary 10%→50%→100% with auto-rollback → Post-deploy     │
│          verification → Notify + Release tag                                           │
└────────────────────────────────────────────────────────────────────────────────────────┘
```

**Core principle:** *Build once, deploy many.* The same image digest that passed CI is the one promoted to every environment. Nothing is rebuilt per environment.

---

## 2. Branching & Triggers

| Event | What runs |
|---|---|
| Pull request → `main` | Full CI (stages 1–13). No push to ECR. |
| Merge to `main` | Full CI + push/sign image → auto deploy to **dev** |
| Dev passes | Auto promote to **staging** |
| Release tag `v*.*.*` / manual dispatch | **Prod** with approval |

**Branch protection on `main`:** PR required, at least 1 reviewer plus CODEOWNERS, all CI checks green, signed commits, no force push.

---

## 3. CI Stages: What and Why

| # | Stage | Tool | What it does | **Why we use it** | Fails the build when |
|---|---|---|---|---|---|
| 1 | Checkout & setup | `actions/checkout`, `setup-java`, Gradle cache | Gets code, sets JDK 17, restores Gradle cache | Reproducible builds; the cache cuts build time | — |
| 2 | **Secret scan** | **Gitleaks** | Scans the diff and history for AWS keys, tokens, passwords | A leaked key in Git is a security incident. Catch it *before* merge. | Any secret found |
| 3 | Lint / format | Checkstyle, Spotless | Checks code style and formatting | Consistent code, fewer review arguments | Style violations |
| 4 | Build + unit tests | `./gradlew build test` | Compiles and runs JUnit tests | Catches broken logic early, which is cheapest to fix | Any test fails |
| 5 | **Code coverage** | **JaCoCo** | Measures how much code tests cover | Gives SonarQube data; prevents untested code reaching prod | Coverage < 80% on new code |
| 6 | **Code quality** | **SonarQube + Quality Gate** | Bugs, code smells, duplication, security hotspots | One enforced quality standard across teams | Quality Gate = FAILED |
| 7 | **SAST** | **CodeQL** (or Semgrep) | Finds SQL injection, XSS, insecure deserialization in source | Finds vulnerabilities in *our* code | High/Critical finding |
| 8 | **SCA (dependency CVEs)** | **OWASP Dependency-Check** / Snyk | Checks third-party libraries for known CVEs | About 80% of app code is libraries (for example Log4Shell) | CVSS ≥ 7 |
| 9 | **License compliance** | **FOSSA** | Checks open-source licenses of all dependencies | Legal risk: GPL/AGPL in a commercial product can force code disclosure | License policy violation |
| 10 | **IaC scan** | **Checkov** / tfsec | Scans Terraform and Helm for misconfigurations | Stops public S3 buckets, open SGs (0.0.0.0/0) and unencrypted RDS *before* they exist | High misconfiguration |
| 11 | **Dockerfile lint** | **Hadolint** | Checks Dockerfile best practices | Pinned base image, non-root user, no `latest`, smaller layers | Errors |
| 12 | Docker build | Docker Buildx (multi-stage) | Builds a minimal image (distroless/JRE) | Smaller image means a smaller attack surface and faster pulls | Build fails |
| 13 | **Container image scan** | **Trivy** | Scans OS packages and libraries in the image | The base image can have CVEs even when our code is clean | Critical/High with a fix available |
| 14 | **SBOM** | **Syft** (CycloneDX) | Creates a list of everything in the image | Lets us answer "are we affected by CVE-X?" in minutes; often required by audits | — |
| 15 | Push to registry | **Amazon ECR** (immutable tags) | Pushes the image tagged `:<git-sha>` | Immutable tags mean a tag can't be overwritten, so every deploy is traceable to a commit | Push fails |
| 16 | **Image signing** | **Cosign** (AWS KMS key) | Signs the image digest and attaches the SBOM | Supply-chain security: proves the image came from *our* pipeline | Signing fails |
| 17 | **Registry check** | **ECR Enhanced Scanning** (Inspector) | Second scan inside the registry, with continuous re-scans | New CVEs appear after build; ECR keeps scanning stored images | Critical finding |

**PR feedback:** SonarQube, CodeQL and Trivy results are posted as PR comments and in the GitHub Security tab, so developers fix issues without leaving the PR.

---

## 4. CD Stages: What and Why

### 4.1 Pre-deployment checks (run before every environment)

| Check | How | **Why** |
|---|---|---|
| **Image exists in ECR** | `aws ecr describe-images --image-ids imageDigest=...` | Fail fast if the artifact is missing |
| **Image signature verify** | `cosign verify --key awskms://...` + Kyverno admission policy in EKS | Only images signed by our pipeline can run. Blocks tampered or untrusted images. |
| **Scan status gate** | Query ECR scan findings for the digest | Don't deploy an image that has gained a new Critical CVE since build time |
| **ACM certificate check** | `aws acm describe-certificate` → status `ISSUED`, `NotAfter` > 30 days, domain matches | An expired or wrong cert means the site is down for every customer (browser TLS errors) |
| **Route 53 / DNS check** | Record points to the correct ALB | Prevents traffic going to the wrong or old load balancer |
| **Secrets present** | Check required keys exist in **AWS Secrets Manager** | The app crashes on start if DB credentials or API keys are missing |
| **Terraform plan + drift check** | `terraform plan -detailed-exitcode` | Detects manual console changes (drift). Reviewers see exactly what will change. |
| **Alarm state check** | No CloudWatch alarms in `ALARM` state | Don't deploy into an environment that is already unhealthy |
| **Change freeze check** | Calendar / change-ticket API | Respect freeze windows (for example Black Friday) |

### 4.2 DEV
| Step | Tool | Why |
|---|---|---|
| Infra apply | Terraform (remote state in S3 + DynamoDB lock) | Infra changes go through code with locking, so there are no conflicting applies |
| **DB migration** | **Flyway** | Versioned, repeatable schema changes. Backward-compatible migrations allow rollback. |
| Deploy | Helm (`helm upgrade --install --atomic`) | `--atomic` rolls back automatically if pods don't become ready |
| **Smoke tests** | curl `/actuator/health`, key API calls | Confirms the service is up and its main endpoints respond |
| **DAST** | **OWASP ZAP** baseline scan | Tests the *running* app (headers, cookies, injection). SAST can't see runtime issues. |

### 4.3 STAGING (production-like)
| Step | Tool | Why |
|---|---|---|
| Deploy same image digest | Helm | Proves the exact prod artifact works |
| **Integration / contract tests** | REST Assured, Pact | Checks the service works with Payment, Inventory and Notification services |
| **Performance test** | **k6** (e.g., 500 RPS, p95 < 300 ms) | Catches performance regressions before customers see them |
| **Resilience check** | Kill a pod, confirm recovery | Confirms HPA, readiness probes and PodDisruptionBudget work |

### 4.4 PROD
| Step | Tool | Why |
|---|---|---|
| **Change management** | ServiceNow/Jira change ticket linked | Audit trail and compliance (SOC 2 / PCI-DSS for payments) |
| **Manual approval** | GitHub Environments: required reviewers | A human go/no-go for prod. Separation of duties. |
| **DB backup** | RDS snapshot before migration | A safe restore point if a migration goes wrong |
| **Canary deployment** | **Argo Rollouts**: 10% → 50% → 100% | Only a small share of users sees a bad release |
| **Automated analysis** | CloudWatch / Prometheus metrics: 5xx rate < 1%, p95 latency, CPU | Promotion is based on data, not opinion |
| **Auto-rollback** | Rollout aborts if analysis fails | Brings mean time to recovery down to minutes with no human needed |
| **Post-deploy verification** | Synthetic checks (CloudWatch Synthetics), health, error logs | Confirms real user journeys work after 100% |
| Notify & tag | Slack + GitHub Release + Git tag | Everyone knows what is running in prod |

---

## 5. Security & Access Model

- **No long-lived AWS keys:** GitHub Actions uses **OIDC → IAM role** (`AssumeRoleWithWebIdentity`) with a separate role per environment.
- **Least privilege:** the CI role can only push to ECR. The CD role can only deploy to its own environment.
- **Secrets:** stored in AWS Secrets Manager and mounted with the External Secrets Operator. They are never stored in repos or in plain env files.
- **Admission control:** Kyverno blocks unsigned images, `:latest` tags, privileged pods and containers running as root.
- **Audit:** CloudTrail, GitHub audit log, and change tickets.

---

## 6. Reference Workflow (GitHub Actions, condensed)

```yaml
name: order-service-ci-cd
on:
  pull_request: { branches: [main] }
  push:         { branches: [main] }
  workflow_dispatch:

permissions:
  id-token: write        # OIDC to AWS
  contents: read
  security-events: write # upload SARIF results

env:
  AWS_REGION: us-east-1
  ECR_REPO: order-service
  IMAGE_TAG: ${{ github.sha }}

jobs:
  ci:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with: { fetch-depth: 0 }                     # full history for Gitleaks/Sonar

      - name: Secret scan
        uses: gitleaks/gitleaks-action@v2

      - uses: actions/setup-java@v4
        with: { distribution: temurin, java-version: '17', cache: gradle }

      - name: Lint, build, test, coverage
        run: ./gradlew spotlessCheck checkstyleMain build test jacocoTestReport

      - name: SonarQube scan + Quality Gate
        run: ./gradlew sonar -Dsonar.qualitygate.wait=true
        env: { SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}, SONAR_HOST_URL: ${{ secrets.SONAR_HOST_URL }} }

      - name: CodeQL (SAST)
        uses: github/codeql-action/init@v3
        with: { languages: java }
      - run: ./gradlew compileJava
      - uses: github/codeql-action/analyze@v3

      - name: OWASP Dependency-Check (SCA)
        run: ./gradlew dependencyCheckAnalyze -DfailBuildOnCVSS=7

      - name: FOSSA license scan
        uses: fossas/fossa-action@v1
        with: { api-key: ${{ secrets.FOSSA_API_KEY }}, run-tests: true }

      - name: IaC scan
        uses: bridgecrewio/checkov-action@v12
        with: { directory: infra/, soft_fail: false }

      - name: Dockerfile lint
        uses: hadolint/hadolint-action@v3.1.0

      - name: Build image
        run: docker build -t $ECR_REPO:$IMAGE_TAG .

      - name: Trivy image scan
        uses: aquasecurity/trivy-action@0.24.0
        with: { image-ref: '${{ env.ECR_REPO }}:${{ env.IMAGE_TAG }}', severity: 'CRITICAL,HIGH', ignore-unfixed: true, exit-code: '1' }

      - name: SBOM
        uses: anchore/sbom-action@v0
        with: { image: '${{ env.ECR_REPO }}:${{ env.IMAGE_TAG }}', format: cyclonedx-json }

      - name: AWS auth (OIDC)
        if: github.ref == 'refs/heads/main'
        uses: aws-actions/configure-aws-credentials@v4
        with: { role-to-assume: ${{ secrets.AWS_CI_ROLE }}, aws-region: ${{ env.AWS_REGION }} }

      - name: Push to ECR + sign
        if: github.ref == 'refs/heads/main'
        run: |
          # login, tag, push, then: cosign sign --key awskms:///alias/cosign <digest>
          ./scripts/push-and-sign.sh

  deploy-dev:
    needs: ci
    if: github.ref == 'refs/heads/main'
    environment: dev
    runs-on: ubuntu-latest
    steps:
      - run: ./scripts/predeploy-checks.sh dev      # image, signature, ACM, secrets, alarms
      - run: ./scripts/deploy.sh dev                # terraform, flyway, helm --atomic
      - run: ./scripts/smoke-test.sh dev
      - run: ./scripts/zap-baseline.sh dev

  deploy-staging:
    needs: deploy-dev
    environment: staging
    runs-on: ubuntu-latest
    steps:
      - run: ./scripts/predeploy-checks.sh staging
      - run: ./scripts/deploy.sh staging
      - run: ./scripts/integration-tests.sh staging
      - run: k6 run perf/load-test.js

  deploy-prod:
    needs: deploy-staging
    environment: production                          # required reviewers = manual approval
    runs-on: ubuntu-latest
    steps:
      - run: ./scripts/predeploy-checks.sh prod
      - run: ./scripts/rds-snapshot.sh prod
      - run: ./scripts/canary-deploy.sh prod         # Argo Rollouts 10→50→100 + auto-rollback
      - run: ./scripts/post-deploy-verify.sh prod
```

**Example ACM check (`predeploy-checks.sh` snippet):**
```bash
CERT_ARN=$(aws ssm get-parameter --name /order-service/$ENV/cert-arn --query Parameter.Value --output text)
STATUS=$(aws acm describe-certificate --certificate-arn "$CERT_ARN" --query Certificate.Status --output text)
EXPIRY=$(aws acm describe-certificate --certificate-arn "$CERT_ARN" --query Certificate.NotAfter --output text)
DAYS_LEFT=$(( ( $(date -d "$EXPIRY" +%s) - $(date +%s) ) / 86400 ))
[[ "$STATUS" == "ISSUED" && $DAYS_LEFT -gt 30 ]] || { echo "ACM cert invalid or expiring in $DAYS_LEFT days"; exit 1; }
```

---

## 7. Quality Gates Summary (what blocks a release)

| Gate | Threshold |
|---|---|
| Gitleaks | 0 secrets |
| Unit tests | 100% passing |
| Coverage (new code) | ≥ 80% |
| SonarQube | Quality Gate passed (0 new bugs/vulns, A rating) |
| CodeQL / Dependency-Check | No High/Critical (CVSS ≥ 7) |
| FOSSA | No denied licenses (GPL/AGPL) |
| Checkov | No High misconfigurations |
| Trivy / ECR scan | No fixable Critical/High |
| Cosign | Signature valid |
| ACM | `ISSUED`, > 30 days to expiry |
| Canary | 5xx < 1%, p95 < 300 ms |

**Exceptions:** A CVE with no fix available can be suppressed in `.trivyignore` with an expiry date, a reason and a ticket link, after security team approval. Silent bypasses are not allowed.

---

## 8. Rollback Strategy

1. **Automatic:** canary analysis fails → Argo Rollouts aborts and traffic returns to the stable version.
2. **Manual:** redeploy the previous image digest (`helm rollback order-service <rev>`), which takes about 2 minutes.
3. **Database:** migrations are backward-compatible (expand/contract pattern), so the old app version still works with the new schema. The RDS snapshot is the last resort.

---

## 9. Interview Pitch (60-second version)

> "Our Order Service is a Spring Boot microservice built with Gradle and deployed on EKS. On every PR, CI runs a **Gitleaks** secret scan first, then build and unit tests with **JaCoCo** coverage, a **SonarQube** quality gate, **CodeQL** for SAST, **OWASP Dependency-Check** for vulnerable libraries and **FOSSA** for license compliance. We scan Terraform with **Checkov** and the Dockerfile with **Hadolint**. Then we build a multi-stage image, scan it with **Trivy**, generate an **SBOM**, push it to **ECR** with immutable tags and sign it with **Cosign**.
>
> For CD we follow *build once, deploy many*. Before each environment we run pre-deployment checks: the image exists, the signature is valid, there are no new Critical CVEs, the **ACM certificate** is issued and not expiring, secrets are present, there is no Terraform drift and no active alarms. Dev gets smoke tests and a **ZAP** DAST scan. Staging gets integration and **k6** performance tests. Prod requires a change ticket and manual approval, takes an RDS snapshot, and rolls out as a **canary** with Argo Rollouts, 10, 50 then 100 percent, with automatic rollback on error rate or latency. Authentication uses **OIDC**, so there are no stored AWS keys."

## 10. Likely Follow-up Questions

| Question | Short answer |
|---|---|
| SAST vs DAST vs SCA? | SAST checks *our source code*. SCA checks *third-party libraries*. DAST attacks the *running app*. |
| Why both Trivy and ECR scanning? | Trivy blocks at build time. ECR keeps re-scanning stored images as new CVEs are published. |
| Why sign images? | To prove the image came from our pipeline. Kyverno blocks unsigned images, which protects the supply chain. |
| Why FOSSA if we have Dependency-Check? | Dependency-Check finds *vulnerabilities*. FOSSA finds *license* risk. These are different risks. |
| Why check ACM in the pipeline? | An expired certificate takes the whole site down. Catching it early avoids an outage. |
| Canary vs blue-green? | Canary shifts traffic gradually and is judged by metrics. Blue-green switches all traffic at once with an instant switch back. We use canary for customer-facing APIs. |
| How do you keep the pipeline fast? | Gradle/Docker layer caching, parallel jobs for the scans, and running heavy DAST/perf only after merge. |
| How do you handle a false positive? | Time-limited suppression with a reason and ticket, approved by security. Never just disabling the check. |
