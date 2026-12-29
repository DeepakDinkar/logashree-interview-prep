# Qomoi – Project Overview & DevOps Interview Guide

---

## 1. Architecture Diagrams

### 1.1 Current Architecture (Render)

```mermaid
flowchart LR
    U[User Browser] -->|HTTPS qomoi.com| FE[Render Static Site<br/>React 18 + Vite + TS<br/>Redux, AntD, i18n]
    U -->|Google Sign-In| G[Google OAuth]
    FE -->|REST /api/v1 + JWT| API[Render Web Service<br/>Spring Boot 3.2 / Java 17<br/>Docker]
    API -->|JPA / JDBC| DB[(Render PostgreSQL 16)]
    API -->|Checkout Session| S[Stripe]
    S -->|Webhook payment events| API
    U -->|Redirect to hosted checkout| S
    API -->|SMTP| M[Gmail SMTP<br/>reset password / callbacks]
    API -->|Verify ID token| G
    CRON[Spring @Scheduled job<br/>daily 21:05 Asia/Dubai] --- API
```

### 1.2 Target Architecture (AWS – used for the interview)

```mermaid
flowchart TB
    U[Users] --> R53[Route 53<br/>qomoi.com]
    R53 --> CF[CloudFront + AWS WAF<br/>ACM TLS cert]
    CF -->|/*| S3[S3 Bucket - React build<br/>private, OAC]
    CF -->|/api/*| ALB[Application Load Balancer<br/>public subnets]

    subgraph VPC [VPC - 2 AZs]
      ALB --> ECS[ECS Fargate Service<br/>Spring Boot container<br/>private app subnets<br/>Auto Scaling]
      ECS --> RDS[(RDS PostgreSQL 16<br/>Multi-AZ, private DB subnets)]
      ECS --> NAT[NAT Gateway]
    end

    NAT --> STRIPE[Stripe API]
    STRIPE -->|Webhook| CF
    NAT --> SES[Amazon SES / SMTP]
    NAT --> GOOG[Google OAuth]

    ECS -.secrets.-> SM[Secrets Manager / SSM<br/>DB creds, JWT, Stripe keys]
    ECS -.logs/metrics.-> CW[CloudWatch Logs, Metrics,<br/>Alarms -> SNS]
    ECR[Amazon ECR] -.image.-> ECS

    subgraph CICD [CI/CD]
      GH[GitHub repos<br/>qomoi + qomoi-api] --> GA[GitHub Actions<br/>OIDC to AWS]
      GA -->|mvn test, build, Trivy scan, push| ECR
      GA -->|npm build, s3 sync, CF invalidation| S3
      GA -->|ECS rolling / blue-green deploy| ECS
      TF[Terraform<br/>S3 + DynamoDB state] --> VPC
    end
```

### 1.3 Purchase Flow (Stripe)

```mermaid
sequenceDiagram
    participant U as User (React)
    participant A as Spring Boot API
    participant D as PostgreSQL
    participant S as Stripe
    U->>A: POST /auth/apply_coupon (optional)
    U->>A: POST /auth/create-checkout-session (cart items, JWT)
    A->>S: Create Checkout Session
    A->>D: Save stripe_session (pending)
    A-->>U: Checkout URL
    U->>S: Pay on Stripe-hosted page
    S->>A: Webhook (payment succeeded) - signature verified
    A->>D: Update session, save purchase, enrol course
    U->>A: GET /user/myPurchase, /user/myCourses
```

---

## 2. Quick Overview of Qomoi

**QomoI Institute** (founded 2010) is an international training, professional-development and consulting company. Its tagline is *"Your Personal Brand"*. The goal is to help professionals become the "go-to expert" in their industry, which the company calls building a **"5% Club" culture**.

**Why we built the platform:** QomoI needed its own e-commerce learning portal, so that customers could find, buy and manage instructor-led courses online instead of going through manual enquiries.

**Key features**
- **Course catalogue by 5 business verticals** (e.g., Procurement & Contracting), with trending and recommended courses, banners, similar courses, trainers and locations.
- **Global search and explore** with filters, including a mobile filter.
- **User accounts:** sign up, login, Google Sign-In, forgot/reset password by email, JWT with refresh tokens, and profile with billing address.
- **Cart, coupons and group coupons, and checkout through Stripe**, followed by *My Purchases* and *My Courses*.
- **Content:** About Us, the "Backstage Conversations" podcast, Blogs (in progress), Services, Terms & Conditions, and a "Request a Callback" form.
- **Multi-language support** (i18next) and a responsive UI (Ant Design).

**Tech stack:** React 18, TypeScript, Vite, Redux Toolkit, AntD, Spring Boot 3.2 (Java 17, Spring Security, JPA, JJWT), PostgreSQL 16, Stripe, Google OAuth, SMTP mail, and Docker.

---

## 3. Interview Document – "What did you do on Qomoi?" (AWS DevOps Engineer)

### 3.0 Short pitch (30–45 seconds)
> "Qomoi is an online training and course platform for QomoI Institute, an international professional-development company. Users can browse courses across five business verticals, sign in with email or Google, apply coupons and pay securely through Stripe.
>
> The app has a React frontend, a Spring Boot API and a PostgreSQL database. As the DevOps engineer, I hosted it on AWS. The frontend runs from S3 behind CloudFront. The API runs as Docker containers on ECS Fargate behind a load balancer, and the database is RDS PostgreSQL across two availability zones. All of it is built with Terraform.
>
> I set up CI/CD in GitHub Actions to test, scan and deploy automatically without downtime. Secrets live in Secrets Manager, and CloudWatch alarms flag problems early. The result is fast, reliable releases and a secure payment flow."

### 3.1 Elevator pitch (about 60 seconds)
> "Qomoi is an e-learning and course commerce platform for QomoI Institute. It has a React SPA frontend, a Spring Boot REST API and PostgreSQL, and it takes payments through Stripe. I owned the DevOps side end to end. I designed the AWS architecture and wrote all the infrastructure as Terraform. I containerised the API, built CI/CD pipelines in GitHub Actions, and moved all secrets into Secrets Manager. I also set up monitoring and alerting in CloudWatch, plus backups and DR for RDS. The result was zero-downtime deployments, environments we could reproduce, and a PCI-friendly setup, because card data never touches our servers."

### 3.2 Architecture I designed
| Layer | AWS service | Why |
|---|---|---|
| DNS / TLS | Route 53, ACM | Managed certs and automatic renewal |
| Edge | CloudFront + WAF | Caching, DDoS protection, OWASP managed rules, and rate limiting on `/auth/*` |
| Frontend | S3 (private) + CloudFront OAC | Cheap static hosting. SPA rewrite to `index.html` handled with a 403/404 → 200 custom error response |
| Backend | ECS Fargate behind an ALB, in private subnets across 2 AZs | No servers to patch, scales on CPU and request count |
| Images | ECR | Image scanning on push, immutable tags, lifecycle policy |
| Database | RDS PostgreSQL 16, Multi-AZ | Automated backups (7–14 days), PITR, encryption with KMS, not publicly accessible |
| Secrets | Secrets Manager / SSM Parameter Store | DB credentials (with rotation), JWT secret, Stripe secret and webhook keys, SMTP |
| Email | Amazon SES | Password reset and callback emails, replacing Gmail SMTP |
| Scheduled job | Spring `@Scheduled` job, or EventBridge Scheduler | Daily job (21:05 Asia/Dubai) |
| Observability | CloudWatch Logs, Container Insights, alarms, SNS/Slack | Visibility and on-call alerting |

**Networking:** The VPC uses public, private-app and private-DB subnets in 2 AZs. Security groups are chained: ALB → ECS on port 8080 only, and ECS → RDS on port 5432 only. A NAT Gateway handles outbound calls to Stripe and Google. VPC endpoints for ECR, S3, Secrets Manager and CloudWatch Logs cut NAT costs.

### 3.3 Infrastructure as Code
- **Terraform** modules for vpc, ecs-service, rds, cloudfront-s3, iam and monitoring.
- Remote state in **S3 with DynamoDB locking**, and a separate state file per environment (dev, staging, prod).
- `terraform fmt/validate`, **tflint** and **checkov** run on every PR. The `plan` output is posted as a PR comment, and `apply` needs a manual approval for prod.
- Consistent tagging (`Project=qomoi`, `Env`, `Owner`) for cost allocation.

### 3.4 CI/CD (GitHub Actions + OIDC, no long-lived AWS keys)
**Backend (`qomoi-api`)**
1. On PR: `mvn verify` (unit tests), SonarQube/CodeQL, and an OWASP dependency check.
2. On merge to `main`: build the JAR, build a multi-stage Docker image (Temurin 17 JRE, non-root user), run a **Trivy** scan, and push to ECR tagged with the git SHA.
3. Render a new task definition, deploy to **dev**, run smoke tests (`/actuator/health`), then promote the same image to **staging** and then **prod** (manual approval).
4. Prod deploys use **ECS rolling updates with the deployment circuit breaker and automatic rollback**, or CodeDeploy blue/green.

**Frontend (`qomoi`)**
1. `npm ci`, `npm run lint`, `npm run build-prod` (Vite), with the API URL injected per environment.
2. `aws s3 sync dist/ s3://bucket --delete`. Hashed assets get long cache headers and `index.html` gets `no-cache`.
3. CloudFront invalidation of `/index.html`.

**Branching:** feature branches → PR → `main`, with release tags. Example: `blog-implementation` is a feature branch.

### 3.5 Security practices
- Secrets were **removed from `application.properties` and source code** and injected into ECS tasks from Secrets Manager. Spring profiles (`dev`, `prod`) handle per-environment config.
- **Stripe:** keys live in Secrets Manager, every webhook is **signature-verified**, and card data never reaches our systems (Stripe-hosted Checkout, which keeps us at SAQ-A PCI scope).
- IAM follows least privilege: separate task execution and task roles, and GitHub OIDC roles scoped to a single repo and branch.
- Encryption at rest (KMS for RDS, S3 and ECR) and in transit (TLS everywhere, HTTPS-only redirect on the ALB).
- CORS is locked to the production domain, and WAF applies rate limits to the login and signup endpoints.
- `ddl-auto=update` and SQL debug logging are disabled in prod. Schema changes go through **Flyway/Liquibase** migrations instead.
- GuardDuty, Security Hub and CloudTrail are enabled. Dependabot handles dependency updates.

### 3.6 Monitoring, logging and reliability
- Logs go to CloudWatch Logs in JSON format, with retention policies and metric filters for 5xx errors and payment failures.
- **Alarms:** ALB 5xx count and p95 latency, ECS CPU and memory, unhealthy target count, RDS CPU, free storage and connection count, and Stripe webhook errors. Alerts go to SNS → email/Slack.
- Health checks use Spring Boot Actuator `/actuator/health` (ALB target group plus the container health check).
- **Auto scaling:** ECS target tracking at 60% CPU, with a minimum of 2 tasks across 2 AZs.
- **Backup/DR:** RDS automated snapshots plus PITR, cross-region snapshot copy, and S3 versioning. RPO is 5 minutes and RTO is under 1 hour, and the restore was tested.
- **Cost:** Fargate Spot for dev, right-sized RDS, VPC endpoints, S3 lifecycle rules and AWS Budgets alerts.

### 3.7 Challenges and how I solved them (STAR-style talking points)
1. **Hard-coded secrets.** Stripe and DB credentials were in the code. I moved them to Secrets Manager, rotated the keys, and added gitleaks to the pipeline so this can't happen again.
2. **SPA deep links returned 404 on S3.** I fixed this with CloudFront custom error responses that serve `index.html`. On Vercel and Render this had been handled with a rewrite rule.
3. **Downtime during deploys.** I added ALB health checks, connection draining and the ECS circuit breaker, which gave us zero-downtime releases.
4. **Missed Stripe webhooks during deploys.** I made webhook handling idempotent using the `stripe_session` and payment-intent lookup, and relied on Stripe's retry behaviour.
5. **Environment drift.** I moved everything into Terraform. dev, staging and prod are now identical apart from instance sizes.
6. **CORS errors between the frontend and the API.** I served both under one CloudFront domain (`/api/*` routed to the ALB), which removed cross-origin calls entirely.

### 3.8 Outcomes (example metrics to quote)
- Deployment time cut from about 30 minutes of manual work to about 8 minutes automated, with multiple deploys a day.
- 99.9% availability from the Multi-AZ setup and auto-healing ECS tasks.
- MTTR reduced through alerting and centralised logs.
- No secrets left in Git, and a PCI-friendly payment flow.

### 3.9 Likely follow-up questions
- *Why ECS Fargate instead of EKS?* One service and a small team, so ECS has lower operational overhead and cost. EKS would make sense once there are many microservices.
- *How do you roll back?* Redeploy the previous image tag (images are immutable and tagged by SHA). ECS also rolls back automatically when the circuit breaker trips. Database migrations are written to be backward compatible.
- *How do you handle DB schema changes?* Versioned Flyway migrations run before the new tasks start, following an expand-and-contract pattern.
- *How is the Stripe webhook secured?* Signature verification with the webhook secret from Secrets Manager. The WAF also allows that path.
