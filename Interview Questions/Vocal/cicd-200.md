
# 🔁 CI/CD (GitHub Actions, Jenkins, GitOps): 200 Interview Questions (Basics → Scenarios)

> These follow commonly reported question patterns; they are **typical questions, not verified transcripts**. 🔥 = very frequently asked.
> 🟢 1–50 Basics · 🟡 51–110 Intermediate · 🟠 111–150 Advanced · 🔴 151–200 Scenarios & problem solving.

---

## 🟢 Basics (1–50)

1. 🔥 **What is CI/CD?** CI is continuous integration: merge often, build and test automatically. CD is continuous delivery (always releasable, with a manual approval to prod) or continuous deployment (every passing change goes to prod automatically).
2. 🔥 **CI vs continuous delivery vs continuous deployment?** Covered above. The difference is whether the production step is manual or automatic.
3. **Benefits of CI/CD?** Faster feedback, smaller and safer releases, fewer integration problems, repeatability.
4. **What is a pipeline?** An automated sequence of stages: build → test → scan → package → deploy.
5. **Typical pipeline stages?** Checkout, install, lint, unit tests, build, SAST/SCA, package (image), push, deploy dev, integration tests, approval, deploy prod, smoke tests.
6. **What is a build artifact?** The output of a build (jar, zip, Docker image) that gets deployed.
7. **Artifact repositories?** Nexus, Artifactory, ECR, CodeArtifact, GitHub Packages, S3.
8. **What is a build agent / runner?** The machine that runs pipeline jobs.
9. **Popular CI/CD tools?** GitHub Actions, Jenkins, GitLab CI, Azure DevOps, CircleCI, AWS CodePipeline/CodeBuild, ArgoCD (CD).
10. **What is GitHub Actions?** CI/CD built into GitHub. Workflows are YAML files in `.github/workflows/`.
11. **GitHub Actions hierarchy?** Workflow → jobs → steps (each step either runs a command or uses an action).
12. **What triggers a workflow?** `on:` events: push, pull_request, schedule, workflow_dispatch, release, workflow_call, repository_dispatch.
13. **What is an action?** A reusable unit (JS, Docker or composite), e.g. `actions/checkout@v4`.
14. **What is `runs-on`?** The runner label: `ubuntu-latest`, `windows-latest` or self-hosted labels.
15. **GitHub-hosted vs self-hosted runners?** GitHub-hosted runners are fresh VMs per job, managed for you. Self-hosted runners are your machines: custom hardware, private network access, but you maintain them.
16. **Secrets in GitHub Actions?** Repo, environment or org secrets, used as `${{ secrets.NAME }}` and masked in logs.
17. **Variables vs secrets?** `vars.` are non-sensitive config; `secrets.` are encrypted.
18. **What is `needs`?** A job dependency. Without it, jobs run in parallel.
19. **What is a matrix?** Runs one job across combinations (OS × versions).
20. **What is an environment in GHA?** A deployment target with protection rules (reviewers, wait timer, branch restrictions) and scoped secrets.
21. **What is Jenkins?** An open-source automation server with a huge plugin ecosystem.
22. **Jenkins architecture?** A controller (UI, scheduling, config) plus agents that execute builds.
23. **What is a Jenkinsfile?** Pipeline as code stored in the repo.
24. **Declarative vs scripted pipelines?** Declarative has a structured `pipeline {}` syntax and is easier. Scripted is full Groovy (`node {}`) and more flexible.
25. **Basic declarative Jenkinsfile?**
```groovy
pipeline {
  agent any
  stages {
    stage('Build') { steps { sh 'mvn -B package' } }
    stage('Test')  { steps { sh 'mvn test' } }
  }
  post { always { junit 'target/surefire-reports/*.xml' } }
}
```
26. **Jenkins triggers?** SCM polling, webhooks, cron (`H/15 * * * *`), upstream jobs, manual.
27. **What is a webhook?** An HTTP callback from Git to CI on push or PR events. Better than polling.
28. **Jenkins credentials?** The Credentials plugin, used with `withCredentials([...])`.
29. **Freestyle vs pipeline jobs?** Freestyle jobs are configured in the UI (legacy). Pipeline jobs are code, versioned and reviewable.
30. **Multibranch pipeline?** Automatically creates a job per branch or PR that contains a Jenkinsfile.
31. **What is GitLab CI?** `.gitlab-ci.yml` with stages, jobs and runners.
32. **What is AWS CodePipeline/CodeBuild/CodeDeploy?** Orchestration, build (`buildspec.yml`) and deployment (EC2/ECS/Lambda strategies).
33. **What is a unit test vs integration test vs e2e test?** A unit test checks one function in isolation. An integration test checks components together. An e2e test checks a full user flow.
34. **What is code coverage?** The percentage of code run by tests (JaCoCo, coverage.py). Use it as a quality gate, but don't treat it as a target in itself.
35. **What is linting?** Static style and error checks (eslint, pylint, hadolint, tflint).
36. **What is SAST?** Static application security testing: CodeQL, Semgrep, SonarQube.
37. **What is SCA?** Software composition analysis, i.e. dependency vulnerabilities: Dependabot, Snyk, OWASP Dependency-Check.
38. **What is DAST?** Dynamic testing against a running app: OWASP ZAP.
39. **What is SonarQube?** A code quality and security platform with quality gates.
40. **What is a quality gate?** Pass/fail criteria that block the pipeline (coverage, bugs, vulnerabilities).
41. **What is semantic versioning?** MAJOR.MINOR.PATCH. Breaking changes bump MAJOR, features bump MINOR, fixes bump PATCH.
42. **What is a release tag?** An annotated git tag `v1.4.0` that marks a release.
43. **What is trunk-based development?** Short-lived branches, merged to main frequently, with feature flags for unfinished work.
44. **What is GitFlow?** develop, feature, release and hotfix branches. Suits slower, scheduled releases.
45. **What is a pull request check?** A required status check before merge (build and tests passing).
46. **What is branch protection?** Required reviews and checks, no force push, linear history.
47. **What is a deployment strategy?** How new versions replace old ones: recreate, rolling, blue/green, canary.
48. **What is rollback?** Returning to the previous known-good version.
49. **What is a smoke test?** A quick post-deploy check that critical paths work.
50. **What is a build cache?** Reusing dependencies or layers between runs to speed up builds.

## 🟡 Intermediate (51–110)

51. 🔥 **Sample GitHub Actions CI workflow?**
```yaml
name: ci
on: { pull_request: {}, push: { branches: [main] } }
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 20, cache: npm }
      - run: npm ci
      - run: npm test -- --coverage
```
52. 🔥 **OIDC from GitHub Actions to AWS?** `permissions: id-token: write` + `aws-actions/configure-aws-credentials` with `role-to-assume`. The IAM role trust policy is restricted to the repo/branch through the `sub` claim. No static keys.
53. **Caching in GHA?** `actions/cache` with a key built from the lockfile hash, or the built-in cache in the `setup-*` actions.
54. **Artifacts between jobs?** `actions/upload-artifact` → `actions/download-artifact`.
55. **Job outputs?** `outputs:` on the job plus `echo "tag=$SHA" >> $GITHUB_OUTPUT`, read as `needs.build.outputs.tag`.
56. **Conditional steps?** `if: github.ref == 'refs/heads/main'`, `if: failure()`, `if: always()`.
57. **Concurrency control?** `concurrency: { group: deploy-prod, cancel-in-progress: false }`.
58. **Reusable workflows vs composite actions?** A reusable workflow (`workflow_call`) is a whole workflow with jobs. A composite action is a bundle of steps used inside a job.
59. **Path filters?** `on: push: paths: ["services/api/**"]`.
60. **Manual trigger with inputs?** `workflow_dispatch: inputs: env: {type: choice, options: [dev, prod]}`.
61. **Scheduled workflow?** `on: schedule: - cron: "0 2 * * *"` (UTC).
62. **GITHUB_TOKEN permissions?** Set least privilege at the top: `permissions: contents: read`.
63. **Pin actions by SHA?** `uses: actions/checkout@<full-sha>` prevents supply-chain tag hijacking.
64. **`pull_request` vs `pull_request_target`?** `pull_request_target` runs in the base repo context with secrets. It's dangerous with untrusted fork code.
65. **Running services (DB) in a job?** `services: postgres: image: postgres:16` with health options.
66. **Containers as the job environment?** `container: image: node:20`.
67. **Environment protection rules?** Required reviewers, a wait timer, deployment branch rules.
68. **Deployment status and URL in GHA?** `environment: { name: prod, url: https://app }`.
69. **Self-hosted runner security?** Never use them for public repos. Make them ephemeral (one job each), isolate the network, use least-privilege IAM.
70. **Actions Runner Controller (ARC)?** Autoscaling self-hosted runners on Kubernetes.
71. **Jenkins shared libraries?** Reusable Groovy in `vars/` and `src/`, loaded with `@Library('lib') _`.
72. **Jenkins agents on Kubernetes?** The Kubernetes plugin creates a pod per build from a pod template.
73. **Jenkins `post` conditions?** `always`, `success`, `failure`, `unstable`, `changed`, `cleanup`.
74. **Parallel stages in Jenkins?** A `parallel { stage('a'){...} stage('b'){...} }` block.
75. **Jenkins input/approval?** `input message: 'Deploy to prod?', submitter: 'release-managers'`.
76. **`when` in declarative pipelines?** `when { branch 'main' }`, `when { changeset "api/**" }`.
77. **Jenkins Configuration as Code (JCasC)?** The controller configuration as YAML.
78. **Securing Jenkins?** RBAC, no builds on the controller, credential scoping, plugin updates, CSRF, audit logging.
79. **Jenkins backup?** Back up `JENKINS_HOME` (jobs, config, credentials), or rebuild from JCasC plus job DSL.
80. **GitLab CI key concepts?** stages, `rules:`, `needs:` (a DAG), artifacts, cache, environments, `include:` templates.
81. **Azure DevOps pipelines?** `azure-pipelines.yml`: stages, jobs, steps, templates, service connections, variable groups, environments with approvals.
82. 🔥 **Blue/green deployment?** Two identical environments; switch traffic at once. Rollback is instant; the cost is double capacity during the switch.
83. 🔥 **Canary deployment?** Shift a small percentage of traffic, watch the metrics, increase step by step. Smallest blast radius.
84. **Rolling deployment?** Replace instances in batches. Cheap, but two versions run at the same time.
85. **Recreate deployment?** Stop the old version, start the new one. There's downtime. Use it when two versions can't coexist.
86. **Shadow / dark launch?** Mirror production traffic to the new version without returning its responses to users.
87. **Feature flags?** Separate deploy from release. Gradual rollout and a kill switch (LaunchDarkly, AppConfig, Unleash).
88. **A/B testing vs canary?** A/B tests business metrics across user segments. Canary checks release safety.
89. **ECS deployment from GHA?** `aws-actions/amazon-ecs-render-task-definition` + `amazon-ecs-deploy-task-definition` with `wait-for-service-stability`.
90. **Lambda deployment?** SAM/CDK/Terraform, aliases plus CodeDeploy traffic shifting.
91. **Kubernetes deployment from CI?** Push-based: `kubectl`/`helm` from CI. Pull-based: GitOps.
92. 🔥 **GitOps?** Git is the source of truth. ArgoCD/Flux pull and reconcile the cluster, giving drift correction and an audit trail. CI never needs cluster credentials.
93. **ArgoCD Application?** A CRD pointing to a repo path or chart, a target cluster and namespace, and a sync policy (auto, prune, selfHeal).
94. **Image updates in GitOps?** CI updates the image tag in the config repo (a commit or PR), or ArgoCD Image Updater does it.
95. **App repo vs config repo?** Keeping them separate avoids CI loops and separates access control.
96. **Helm in CD?** `helm upgrade --install --atomic --wait -f values-<env>.yaml`.
97. **Database migrations in CD?** Flyway/Liquibase in a separate step or job, with backward-compatible (expand/contract) changes.
98. **Promotion between environments?** The same artifact (by digest) promoted dev → stage → prod, with per-environment config.
99. **Build once, deploy many: why?** It guarantees the tested artifact is the one released.
100. **Versioning images?** The git SHA for every build plus semver tags for releases. Avoid `latest`.
101. **Changelog generation?** Conventional commits + release-please/semantic-release.
102. **Monorepo CI strategies?** Path filters, affected-only builds (Nx, Turborepo, Bazel), matrix over the changed services.
103. **Test parallelization?** Sharding across a matrix (e.g. jest `--shard=1/4`).
104. **Flaky tests handling?** Quarantine them, track the flake rate, fix the root cause. Avoid blanket retries.
105. **Pipeline as code benefits?** Versioning, review, reuse, reproducibility.
106. **Secrets scanning?** gitleaks/trufflehog in CI, plus GitHub secret scanning and push protection.
107. **Container scanning in CI?** Trivy/Grype; fail on CRITICAL.
108. **IaC scanning?** Checkov/tfsec/KICS.
109. **SBOM and signing in CI?** Syft for the SBOM, Cosign to sign, attest provenance.
110. **DORA metrics?** Deployment frequency, lead time for changes, change failure rate, time to restore.

## 🟠 Advanced (111–150)

111. **Designing CI/CD for 200 microservices?** Shared reusable workflows (golden path), central security scanning, per-service ECR repos, GitOps per cluster, DORA dashboards, self-service templates (Backstage).
112. **Progressive delivery tools?** Argo Rollouts, Flagger, CodeDeploy, Spinnaker. Automated analysis against Prometheus/CloudWatch metrics.
113. **Automated rollback triggers?** CloudWatch alarm on 5xx or latency, analysis-template failure, ECS deployment circuit breaker.
114. **Deployment safety for stateful services?** Backward-compatible schema, feature flags, drain connections, canary on read paths first.
115. **Expand/contract migration example?** Add a nullable column → deploy code that writes both → backfill → read from the new column → drop the old one in a later release.
116. **Ephemeral preview environments?** A namespace or stack per PR, created on open and destroyed on close, with a URL posted to the PR.
117. **Supply chain security (SLSA)?** Hermetic builds, provenance attestations, signed artifacts, verification at deploy (admission policy).
118. **Securing pipelines against poisoned PRs?** No secrets for fork PRs, `pull_request_target` used carefully, required approval for first-time contributors, pinned actions.
119. **Least privilege for deploy roles?** A separate OIDC role per environment, restricted by branch or environment claims, with scoped permissions.
120. **Multi-account deployment pipeline?** A central tooling account assumes deploy roles in the target accounts. Approvals between stages.
121. **Pipeline observability?** Track duration, failure rate and queue time. Export to Datadog/CloudWatch and alert on main branch failures.
122. **Speeding up Docker builds in CI?** BuildKit, `cache-from/to` (gha or registry), multi-stage builds, smaller contexts, a remote builder.
123. **Dependency caching pitfalls?** Wrong cache keys give stale dependencies; caches that are too big are slow to restore. Key on the lockfile hash.
124. **Hermetic/reproducible builds?** Pinned toolchains, lockfiles, containerised builds, no network during the build where possible.
125. **Build matrix explosion?** Use `include`/`exclude`, and run the full matrix only nightly.
126. **Release trains vs continuous deployment?** Release trains ship on a schedule (mobile, regulated). Continuous deployment ships per merge.
127. **Change management in regulated environments?** Automated evidence (linked PR, tests, approvals) attached to change tickets (ServiceNow integration).
128. **Separation of duties in CI/CD?** The author can't approve their own prod deploy (required reviewers, CODEOWNERS).
129. **Handling secrets at deploy time?** Fetch from Secrets Manager/Vault at runtime; don't bake them into artifacts.
130. **Jenkins → GitHub Actions migration?** Inventory the jobs, map plugins to actions, use GitHub Actions Importer, migrate repo by repo, run both in parallel for a while.
131. **Pipeline templates governance?** A central repo of reusable workflows with versions; required workflows/rulesets at org level.
132. **Testing pipelines themselves?** `act` for local GHA runs, linting with actionlint, test the templates in sandbox repos.
133. **Mono vs multi-pipeline for microservices?** One pipeline per service gives autonomy. Shared templates give consistency.
134. **Canary analysis metrics?** Error rate, p99 latency, saturation, business KPIs compared to the baseline.
135. **Dark-launch database changes?** Dual writes behind a flag, compare the results, then switch reads.
136. **Rollback vs roll-forward?** Roll back if quick and safe. Roll forward when a migration can't be reversed. Decide ahead of time.
137. **Deployment freeze windows?** Enforce them with a branch ruleset or an environment wait timer. Allow emergency overrides with approval.
138. **Hotfix process?** Branch from the release tag → fix → fast-track pipeline → deploy → merge back to main.
139. **Artifact retention?** Lifecycle policies (keep the last N, keep all release tags).
140. **Pipeline secrets rotation?** Use OIDC to remove static credentials entirely; rotate any remaining ones automatically.
141. **Self-hosted runner autoscaling on AWS?** ARC on EKS, or the terraform-aws-github-runner module (Lambda plus spot EC2).
142. **Cost control for CI?** Spot runners, caching, cancel superseded runs, path filters, right-size runners.
143. **Infrastructure pipelines vs application pipelines?** Infra: plan review, manual approval, slower cadence. Apps: fully automated with canaries.
144. **Deploying to Kubernetes securely from CI (push model)?** A short-lived token via OIDC → EKS access entry with namespace-scoped RBAC.
145. **ArgoCD sync waves and hooks?** Order resources (CRDs before apps) and run PreSync migrations.
146. **ArgoCD ApplicationSets?** Generate apps per cluster, env or tenant from generators (git, list, cluster).
147. **Multi-region deployments?** Deploy region by region with health gates between them, starting with the lowest traffic region.
148. **Mobile CI/CD specifics?** Code signing, Fastlane, staged store rollouts.
149. **Measuring pipeline success?** DORA metrics plus pipeline MTTR and flaky-test rate.
150. **AI in CI/CD?** AI PR review, test generation, failure summarisation, always with human approval.

## 🔴 Scenarios & problem solving (151–200)

151. 🔥 **Build passes locally, fails in CI.** Check environment differences: tool versions, env vars, OS case sensitivity, missing secrets, test order, timezone. Pin versions and run the same container locally.
152. 🔥 **Pipeline takes 45 minutes. Make it faster.** Profile the stages, cache dependencies and layers, parallelise tests, use affected-only builds, bigger runners, and skip work for docs-only changes.
153. 🔥 **A bad release reached prod. How do you prevent it next time?** Better tests (contract/integration), canary plus automated analysis, smoke tests, automatic rollback on alarms, feature flags.
154. **Deploy succeeded but users see errors. Immediate action?** Roll back first, investigate second. Communicate and write a postmortem.
155. **Tests are flaky and block merges.** Quarantine them, open a ticket, add retry only for known-flaky infrastructure, fix the root causes (timing, shared state).
156. **Secret printed in CI logs.** Rotate it, purge the logs, find how masking was bypassed (e.g. base64-transformed values), add `::add-mask::`.
157. **AWS keys hard-coded in a workflow.** Rotate them, switch to OIDC, add gitleaks and push protection.
158. **Self-hosted runner compromised.** Isolate it, rotate all credentials it could access, rebuild from an image, switch to ephemeral runners.
159. **Two deploys raced and prod has a mixed state.** Add concurrency groups or locks, and make deploys idempotent.
160. **Need prod approval but auto-deploy for dev.** GHA environments: dev with no rules, prod with required reviewers.
161. **Deploy only when files in `services/api/` change.** Path filters or `dorny/paths-filter`.
162. **Need the same workflow in 50 repos.** Reusable workflow in a central repo + org required workflow.
163. **Pipeline fails with "rate limit exceeded" pulling Docker Hub images.** Authenticate, or mirror to ECR (pull-through cache).
164. **npm install randomly fails in CI.** Registry flakiness. Use `npm ci` with the lockfile, cache, a private mirror (CodeArtifact), retries.
165. **Docker build in CI has no cache.** Use `cache-from: type=gha` / `cache-to: type=gha,mode=max`, or a registry cache.
166. **Database migration failed mid-deploy.** Stop the rollout, assess the migration state, fix forward or restore. Make future migrations transactional and backward-compatible.
167. **Rollback failed because the DB schema changed.** Expand/contract migrations so the old code still works with the new schema.
168. **Jenkins controller is slow and builds queue up.** Move builds to agents, add ephemeral Kubernetes agents, prune old builds, increase heap, audit plugins.
169. **Jenkins disk full.** Build discarders (`buildDiscarder(logRotator(numToKeepStr: '20'))`), clean workspaces, move artifacts to S3.
170. **Jenkins plugin upgrade broke pipelines.** Restore from backup, test plugin updates on a staging controller, pin versions (plugins.txt).
171. **Need to deploy to 3 regions sequentially with health checks.** Matrix with `max-parallel: 1`, or chained jobs with smoke tests and alarm checks between them.
172. **Canary shows higher latency at 10%.** Abort automatically, roll back, compare traces between canary and baseline.
173. **Need zero-downtime deploys for a monolith on EC2.** ASG instance refresh or blue/green with CodeDeploy plus ALB health checks and connection draining.
174. **Hotfix needed while main has unreleased features.** Branch from the prod tag, fix, release a patch version, cherry-pick to main. Or use feature flags so main is always releasable.
175. **Prod config differs from staging and caused an outage.** Config as code per environment, diffs reviewed in PRs, the same deploy mechanism everywhere.
176. **Developers bypass CI by pushing directly to main.** Branch protection: require PRs and status checks, include admins.
177. **Need an audit trail of who deployed what.** GHA environment deployments history, GitOps commit history, CloudTrail, release notes.
178. **Need to build for amd64 and arm64.** `docker/setup-qemu-action` + `buildx --platform linux/amd64,linux/arm64`.
179. **GHA workflow not triggering on a PR from a fork.** Secrets aren't available and some events behave differently. Use `pull_request` for untrusted code and gate deploys separately.
180. **Workflow triggered by another workflow's push doesn't run.** Events from `GITHUB_TOKEN` don't trigger new workflows. Use a GitHub App token or `workflow_run`.
181. **Need to share a built image between jobs without pushing.** `docker save` to an artifact, or push to a temporary tag.
182. **Write a GHA workflow: build, push to ECR, deploy to ECS on main.**
```yaml
on: { push: { branches: [main] } }
permissions: { id-token: write, contents: read }
jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: prod
    steps:
      - uses: actions/checkout@v4
      - uses: aws-actions/configure-aws-credentials@v4
        with: { role-to-assume: "${{ vars.DEPLOY_ROLE }}", aws-region: us-east-1 }
      - id: ecr
        uses: aws-actions/amazon-ecr-login@v2
      - run: |
          IMG=${{ steps.ecr.outputs.registry }}/api:${{ github.sha }}
          docker build -t $IMG . && docker push $IMG
          echo "img=$IMG" >> $GITHUB_ENV
      - id: td
        uses: aws-actions/amazon-ecs-render-task-definition@v1
        with: { task-definition: taskdef.json, container-name: api, image: "${{ env.img }}" }
      - uses: aws-actions/amazon-ecs-deploy-task-definition@v2
        with: { task-definition: "${{ steps.td.outputs.task-definition }}", service: api, cluster: prod, wait-for-service-stability: true }
```
183. **Write a Jenkins pipeline with parallel tests and a prod approval.** Declarative: stages Build → `parallel { Unit, Lint }` → Docker → `input` → Deploy, with `post { failure { slackSend ... } }`.
184. **Terraform pipeline design.** PR: fmt/validate/tflint/checkov/plan with a plan comment. Merge: apply the saved plan with an environment approval. OIDC roles per environment.
185. **Notify Slack on failure.** `slackapi/slack-github-action` with `if: failure()`.
186. **Need to run e2e tests against a temporary environment.** Spin it up per PR (Kubernetes namespace or docker compose), run Playwright/Cypress, tear it down.
187. **Release notes and version bumps automatically.** Conventional commits + release-please PRs.
188. **Need nightly security scans of all images.** A scheduled workflow over the registry with Trivy, raising issues or alerts.
189. **Long-running deploy times out the runner.** Increase `timeout-minutes`, or use async deploys with status polling (ECS wait, ArgoCD sync waits).
190. **ArgoCD shows OutOfSync but the diff is just defaults.** `ignoreDifferences` config, or server-side diff.
191. **ArgoCD app is stuck Progressing.** A health check is waiting: pods not Ready, Ingress without an address. Check the resource events.
192. **Someone kubectl-edited prod; ArgoCD reverted it.** That's selfHeal working. Make the change through Git.
193. **Need approvals for GitOps prod changes.** PR reviews on the config repo with CODEOWNERS for the prod path.
194. **Change failure rate is 30%.** Analyse the failures by category (tests, config, infra) and invest in what's missing: contract tests, canaries, config validation.
195. **Lead time is 2 weeks.** Remove manual gates, use smaller PRs and trunk-based development, automate testing and approvals with evidence.
196. **Pipeline secrets differ per environment.** Environment-scoped secrets, or Secrets Manager paths per environment.
197. **Need to rerun only the failed jobs.** GHA "Re-run failed jobs". Jenkins "Restart from stage".
198. **How to roll back with GitOps?** `git revert` the commit, and ArgoCD syncs the previous state.
199. **Need to block deploys during an incident.** An environment protection custom rule, or a freeze-flag check step.
200. 🔥 **Walk me through the CI/CD you built.** Triggers, stages, security scans, artifact strategy, deploy strategy, approvals, rollback, metrics before and after (e.g. deploys went from weekly to 15/day; lead time from 3 days to 2 hours).
