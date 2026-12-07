# 🏗️ Terraform: 200 Interview Questions (Basics → Scenarios)

> These follow commonly reported question patterns; they are **typical questions, not verified transcripts**. 🔥 = very frequently asked.
> 🟢 1–50 Basics · 🟡 51–110 Intermediate · 🟠 111–150 Advanced · 🔴 151–200 Scenarios & problem solving.

---

## 🟢 Basics (1–50)

1. 🔥 **What is Terraform?** An open-source Infrastructure as Code tool by HashiCorp. You write declarative HCL, and it provisions resources on any provider through their APIs.
2. **What is IaC and its benefits?** Infrastructure defined in code: version-controlled, repeatable, reviewable, automatable. It reduces drift and manual errors.
3. **Declarative vs imperative?** Declarative describes the end state (Terraform). Imperative describes the steps to take (scripts, AWS CLI).
4. 🔥 **Terraform vs CloudFormation?** Terraform is multi-cloud, uses HCL, keeps its own state file, and has a large provider ecosystem. CloudFormation is AWS-only, managed by AWS with no state file to manage, and supports new AWS features from day one.
5. **Terraform vs Ansible?** Terraform provisions infrastructure (declarative, stateful). Ansible configures servers (procedural, mostly stateless, agentless).
6. **What is HCL?** HashiCorp Configuration Language.
7. **What is a provider?** A plugin that talks to an API (aws, azurerm, google, kubernetes, github).
8. **What is a resource?** An infrastructure object Terraform manages, e.g. `resource "aws_instance" "web" {}`.
9. **What is a data source?** Reads existing information without managing it: `data "aws_ami" "al2023" {}`.
10. 🔥 **Core workflow?** `init` → `plan` → `apply` → `destroy`.
11. **What does `terraform init` do?** Downloads providers and modules, configures the backend, creates the lock file.
12. **What does `terraform plan` do?** Refreshes state and shows the proposed changes (+ create, ~ update, - destroy, -/+ replace).
13. **What does `terraform apply` do?** Executes the plan and updates state.
14. **What does `terraform destroy` do?** Deletes every managed resource.
15. 🔥 **What is the state file?** `terraform.tfstate`, a JSON map of your config to real resource IDs and attributes. Terraform uses it to compute diffs.
16. **Why not commit state to Git?** It contains secrets, it causes merge conflicts, and there's no locking.
17. **What is a backend?** Where state is stored: local, S3, GCS, azurerm, Terraform Cloud.
18. **What are variables?** Inputs, e.g. `variable "region" { type = string default = "us-east-1" }`.
19. **Ways to set variables?** `-var`, `-var-file`, `terraform.tfvars`, `*.auto.tfvars`, `TF_VAR_name` env vars, defaults.
20. **Variable precedence (low → high)?** Default → env `TF_VAR_` → `terraform.tfvars` → `*.auto.tfvars` → `-var`/`-var-file` (CLI wins).
21. **What are outputs?** Values exposed after apply, and used between modules: `output "vpc_id" { value = aws_vpc.main.id }`.
22. **What are locals?** Named expressions inside a module: `locals { name = "${var.env}-app" }`.
23. **What is a module?** A reusable package of `.tf` files. Every configuration is itself a root module.
24. **Module sources?** A local path, the Terraform Registry, Git, S3, HTTP.
25. **What is the Terraform Registry?** A public index of providers and modules.
26. **Version constraints?** `required_version = ">= 1.6"` and `version = "~> 5.0"` (allows 5.x but not 6.0).
27. **What is `.terraform.lock.hcl`?** Pins exact provider versions and hashes. Commit it.
28. **What is `.terraform/`?** The local cache of providers and modules. Don't commit it.
29. **`terraform fmt`?** Formats code to the canonical style. `-check` is for CI.
30. **`terraform validate`?** Checks syntax and internal consistency.
31. **`terraform show`?** Shows human-readable state or a saved plan.
32. **`terraform output`?** Prints outputs (`-json` for scripts).
33. **`terraform console`?** An interactive REPL for evaluating expressions.
34. **`terraform graph`?** Outputs the dependency graph (DOT format).
35. **Implicit vs explicit dependencies?** Implicit dependencies come from references (`aws_subnet.a.id`). Explicit ones are declared with `depends_on`.
36. **Resource address format?** `aws_instance.web`, `module.vpc.aws_subnet.private[0]`, `aws_iam_user.u["alice"]`.
37. **What is `count`?** Creates N instances of a resource, indexed `[0]`, `[1]`, …
38. **What is `for_each`?** Creates instances keyed by a map or set of strings.
39. **Conditional expression?** `count = var.create ? 1 : 0`.
40. **String interpolation?** `"${var.env}-bucket"`.
41. **Common functions?** `lookup`, `merge`, `concat`, `join`, `split`, `length`, `cidrsubnet`, `file`, `templatefile`, `jsonencode`, `try`, `coalesce`.
42. **Types?** string, number, bool, list, set, map, object, tuple, any.
43. **Sensitive variables?** `sensitive = true` hides the value in CLI output, but it's still stored in state.
44. **What is `terraform.tfvars`?** A file of variable values that's loaded automatically.
45. **Provider configuration?** `provider "aws" { region = var.region }`.
46. **Authentication to AWS?** Env vars, a shared credentials profile, SSO, an instance or role profile, or OIDC in CI. Never hard-code keys.
47. **What is HCP Terraform (Terraform Cloud)?** Managed remote state, runs, policy enforcement, a private registry and a VCS workflow.
48. **What is OpenTofu?** An open-source fork of Terraform (MPL licence) created after HashiCorp moved to the BSL licence. It's mostly compatible.
49. **Comments in HCL?** `#`, `//`, `/* */`.
50. **File layout convention?** `main.tf`, `variables.tf`, `outputs.tf`, `providers.tf`/`versions.tf`, `backend.tf`.

## 🟡 Intermediate (51–110)

51. 🔥 **Remote state on AWS with locking?**
```hcl
terraform {
  backend "s3" {
    bucket = "org-tf-state"
    key    = "prod/network/terraform.tfstate"
    region = "us-east-1"
    encrypt = true
    use_lockfile = true        # S3 native locking (TF ≥1.10); older: dynamodb_table = "tf-locks"
  }
}
```
52. **Why state locking?** It stops two concurrent applies from corrupting the state.
53. **`terraform force-unlock`?** Removes a stale lock. Only use it after confirming no run is active.
54. 🔥 **count vs for_each?** `count` keys by index, so removing a middle item shifts the indexes and recreates resources. `for_each` keys by string, so changes stay stable. Prefer `for_each` for collections.
55. **for_each with a map example?**
```hcl
resource "aws_iam_user" "u" {
  for_each = toset(["alice","bob"])
  name     = each.key
}
```
56. **Dynamic blocks?** Generate repeated nested blocks:
```hcl
dynamic "ingress" {
  for_each = var.ports
  content { from_port = ingress.value  to_port = ingress.value  protocol = "tcp"  cidr_blocks = ["10.0.0.0/8"] }
}
```
57. **`for` expressions?** `[for s in var.subnets : s.id]`, `{for k, v in var.m : k => upper(v)}`.
58. **Splat expression?** `aws_instance.web[*].id`.
59. 🔥 **Lifecycle meta-arguments?** `create_before_destroy`, `prevent_destroy`, `ignore_changes`, `replace_triggered_by`, plus `precondition`/`postcondition`.
60. **When to use `ignore_changes`?** For attributes changed outside Terraform, such as an ASG's `desired_capacity` changed by autoscaling, or tags added by other tools.
61. **`depends_on` best practice?** Use it only for hidden dependencies (e.g. an IAM policy that must exist before a Lambda runs).
62. **Variable validation?**
```hcl
variable "env" {
  type = string
  validation { condition = contains(["dev","stage","prod"], var.env)  error_message = "Invalid env." }
}
```
63. **Object types with optional attributes?** `type = object({ name = string, size = optional(number, 20) })`.
64. **Module inputs/outputs?** Pass in variables and read outputs as `module.vpc.private_subnet_ids`.
65. **Module versioning?** Git tags `?ref=v1.2.0`, or registry `version = "~> 5.0"`.
66. **Provider aliases (multi-region)?**
```hcl
provider "aws" { alias = "use1" region = "us-east-1" }
resource "aws_acm_certificate" "cf" { provider = aws.use1 ... }
```
67. **Passing providers into modules?** `providers = { aws = aws.use1 }`.
68. **Workspaces?** Several states for one config (`terraform workspace new dev`). Use `terraform.workspace` in the code.
69. **Workspaces vs separate directories for environments?** Directories (or separate state keys and accounts) give clearer isolation and different configs per environment. Workspaces suit near-identical, ephemeral copies.
70. 🔥 **`terraform import`?** Brings an existing resource under management. Since 1.5 there's a declarative `import {}` block, and `terraform plan -generate-config-out=gen.tf` writes the HCL for you.
71. **`terraform state` subcommands?** `list`, `show`, `mv`, `rm`, `pull`, `push`, `replace-provider`.
72. **`state rm` use case?** Stop managing a resource without destroying it. Since 1.7 there's also a `removed {}` block.
73. **`moved` block?** Refactor and rename resources or modules without destroying them.
74. **`-replace` flag?** `terraform apply -replace=aws_instance.web` forces recreation. It replaced `taint`.
75. **`-refresh-only`?** Updates state to match the real infrastructure without changing that infrastructure.
76. **`-target`?** Applies only part of the graph. Use it for emergencies only.
77. **Saved plans?** `terraform plan -out=tfplan` → `terraform apply tfplan` guarantees you apply exactly what was reviewed.
78. **`-detailed-exitcode`?** Exit 0 means no changes, 1 means error, 2 means changes present. Used for drift detection.
79. **`terraform_remote_state`?** Reads another stack's outputs. It couples the stacks, so consider SSM parameters or data sources instead.
80. **`templatefile`?** Renders user data or a policy from a template with variables.
81. **`jsonencode` for IAM policies?** Cleaner than heredoc JSON, or use the `aws_iam_policy_document` data source.
82. **`cidrsubnet` example?** `cidrsubnet("10.0.0.0/16", 8, 1)` = `10.0.1.0/24`.
83. **`try` / `can`?** Handle optional or invalid values gracefully.
84. **Null resources and `terraform_data`?** Run provisioners or triggers. `terraform_data` (1.4+) replaces `null_resource`.
85. **Provisioners?** `local-exec`/`remote-exec` are a last resort. Prefer user data, cloud-init, Ansible or Packer.
86. **Default tags in AWS?** `provider "aws" { default_tags { tags = { owner = "platform" } } }`.
87. **Secrets in Terraform?** Don't put them in code or tfvars in Git. Use Secrets Manager data sources, `manage_master_user_password` for RDS, `TF_VAR_` from CI secrets, an encrypted state backend, and `sensitive` outputs.
88. **Ephemeral values?** TF 1.10+ ephemeral variables and resources that are **not** stored in state, plus write-only arguments.
89. **`TF_LOG`?** Debug logging (`TRACE`, `DEBUG`) to diagnose provider issues.
90. **Parallelism?** `-parallelism=10` (default). Lower it if you hit API rate limits.
91. **Terraform Cloud workspaces vs CLI workspaces?** TFC workspaces are full separate configs with their own variables and permissions. CLI workspaces are just separate states.
92. **Sentinel / OPA?** Policy as code that blocks non-compliant plans (e.g. no public S3, mandatory tags).
93. **tflint?** A linter for provider-specific errors (invalid instance types) and best practices.
94. **Checkov / tfsec / Trivy config?** Static security scanning of HCL.
95. **Infracost?** Shows the cost diff of a plan in the PR.
96. **terraform-docs?** Generates module READMEs.
97. **pre-commit hooks?** fmt, validate, tflint, docs and checkov before each commit.
98. **Terratest?** Go-based integration tests that deploy, assert and destroy.
99. **`terraform test`?** Native testing framework (1.6+) with `.tftest.hcl` files, `run` blocks, assertions and mock providers.
100. **Check blocks?** Continuous assertions (1.5+), e.g. an HTTP endpoint returns 200, reported as warnings.
101. **Preconditions/postconditions?** Validate assumptions on resources and data sources.
102. **How to structure a repo?** `modules/` (reusable) plus `live/envs/<env>/<stack>` (root modules), with small stacks: network, data, compute.
103. **Why small stacks?** Smaller blast radius, faster plans, team ownership.
104. **Terragrunt?** A wrapper for DRY backends and inputs, stack dependencies, and `run-all`.
105. **Monorepo vs polyrepo for modules?** A monorepo is easy to change together. A polyrepo gives per-module versioning.
106. **Data source example: latest Amazon Linux AMI?**
```hcl
data "aws_ami" "al2023" {
  most_recent = true
  owners      = ["amazon"]
  filter { name = "name" values = ["al2023-ami-*-x86_64"] }
}
```
107. **Pinning the AMI vs latest?** Using "latest" causes unwanted replacement on each plan. Pin the AMI or use launch templates with controlled rollouts.
108. **How Terraform handles API eventual consistency?** Providers retry, and sometimes you need `depends_on` or a `time_sleep`.
109. **What is a "tainted" resource?** One whose creation partially failed. It's replaced on the next apply.
110. **What happens if apply fails midway?** Resources already created are saved in state. Fix the error and re-apply; it continues from there.

## 🟠 Advanced (111–150)

111. **How does Terraform build the graph?** It parses the config into a DAG of resources and dependencies, then walks it in parallel, respecting the edges.
112. **Refresh internals?** Plan calls the provider `Read` for each resource in state to detect drift.
113. **Provider plugin protocol?** gRPC between Terraform Core and the provider binaries.
114. **State file structure?** Version, serial, lineage, outputs, resources (mode, type, name, provider, instances with attributes).
115. **Serial and lineage?** Serial goes up on each write. Lineage identifies the state's origin and prevents pushing an unrelated state.
116. **State migration between backends?** Change the backend block, then `terraform init -migrate-state`.
117. **Splitting a big state into smaller ones?** `removed`/`import` blocks or `terraform state mv -state-out` (legacy), plus `moved` blocks for refactors.
118. **Cross-account deploys?** Provider `assume_role { role_arn = ... }` per account alias.
119. **Multi-region active-active with Terraform?** One module, instantiated per region with aliased providers; global resources (Route 53, IAM) in a separate stack.
120. **Handling provider upgrades?** Read the changelog, bump the version in a branch, run `init -upgrade`, review the plan for unexpected diffs.
121. **Major AWS provider upgrade issues (e.g. v4 S3 split)?** Resources were split into separate ones (`aws_s3_bucket_versioning` and so on), so you need imports or moved blocks.
122. **Zero-downtime replacement?** `create_before_destroy` plus name prefixes (`name_prefix`) to avoid name collisions.
123. **`replace_triggered_by`?** Replace a resource when another one changes (e.g. recreate an instance when its launch template changes).
124. **Large-scale performance?** Split stacks, raise parallelism carefully, cache providers (`TF_PLUGIN_CACHE_DIR`), use `-refresh=false` sparingly.
125. **Policy-as-code example (OPA/conftest)?** Convert the plan to JSON (`terraform show -json tfplan`), then use a rego rule to deny `aws_s3_bucket` without encryption.
126. **Drift remediation strategy?** Detect with scheduled plans, decide whether code or reality is correct, then re-apply or update the code. Prevent with SCPs or read-only console access.
127. **Managing many accounts (account vending)?** AFT (Account Factory for Terraform) or a custom pipeline with Organizations resources.
128. **Generating modules for 100 microservices?** One golden-path module, with `for_each` over a services map defined in YAML (`yamldecode(file(...))`).
129. **Writing a custom provider?** The Terraform Plugin Framework in Go, implementing CRUD for each resource.
130. **Module composition vs inheritance?** Compose small modules (vpc, sg, alb) into service modules. Avoid deeply nested modules.
131. **Count on modules?** Supported since 0.13, along with for_each and depends_on.
132. **State encryption at rest?** S3 SSE-KMS with a bucket policy restricting access. OpenTofu also supports client-side state encryption.
133. **Least privilege for the Terraform CI role?** A separate plan role (read-only) and apply role (write), scoped per stack and per account.
134. **Plan on PR, apply on merge pipeline?** fmt/validate/tflint/checkov → plan posted as a PR comment → approval → apply the saved plan on main with an environment gate.
135. **Atlantis?** A PR-driven Terraform automation server (`atlantis plan`/`apply` comments) with locking per project.
136. **Handling destroy in CI?** Require a separate, manual workflow with extra approval. Never auto-destroy prod.
137. **What is `moved` across modules?** `moved { from = aws_s3_bucket.b  to = module.storage.aws_s3_bucket.b }`.
138. **Import at scale?** Generate `import` blocks with a script plus `-generate-config-out`. Tools: Terraformer, former2.
139. **Handling Kubernetes with Terraform?** Use Terraform for the cluster and add-ons (Helm provider), and GitOps (ArgoCD) for the apps. Avoid managing app manifests in Terraform.
140. **Chicken-and-egg: backend bucket creation?** A bootstrap stack with local state that creates the bucket, then migrate its own state into it.
141. **Secrets leakage via plan output?** Mark values sensitive and restrict who can see CI logs and plan artifacts.
142. **Guarding against accidental `-target` misuse?** CI disallows it, and it's only allowed in break-glass runs.
143. **Testing modules with mocks?** `mock_provider "aws" {}` in `terraform test` (1.7+).
144. **Version upgrade 0.12 → 1.x path?** Upgrade step by step through 0.13 (provider sources), then to 1.x.
145. **Terraform vs Pulumi vs CDKTF?** Pulumi and CDKTF use general-purpose languages; Terraform uses HCL. CDKTF was deprecated by HashiCorp in late 2025.
146. **Stacks (HCP Terraform)?** Orchestrating multiple components and deployments as a unit.
147. **When NOT to use Terraform?** Fast-changing app deployments (use CI/CD or GitOps), and imperative operations tasks.
148. **Managing GitHub/Datadog/PagerDuty with Terraform?** Their providers turn org settings into code.
149. **Ordering deletes (e.g. SG in use)?** Terraform deletes in reverse dependency order. Hidden dependencies (ENIs left behind by Lambda) can block deletes, so add explicit `depends_on` or timeouts.
150. **Timeouts block?** `timeouts { create = "60m" }` for slow resources (RDS, EKS).

## 🔴 Scenarios & problem solving (151–200)

151. 🔥 **The state is locked and no one is running Terraform.** Confirm there's no active run (CI logs), then run `terraform force-unlock <ID>`.
152. 🔥 **Someone changed a resource in the console.** The plan shows drift. Decide whether to revert (apply) or keep the change (update the code, apply `-refresh-only`). Add scheduled drift detection.
153. 🔥 **State file deleted or corrupted.** Restore a previous version from S3 versioning. If there's none, re-import every resource.
154. **Plan wants to destroy and recreate a prod DB.** Find the attribute that forces replacement (engine version, identifier, subnet group). Use `ignore_changes`, a `moved` block, or an in-place-compatible change. Add `prevent_destroy` and `deletion_protection`.
155. 🔥 **Removed an item from a `count` list and Terraform wants to recreate everything.** Index shift. Migrate to `for_each` with `moved` blocks for each index → key.
156. **Rename a resource without downtime.** `moved {}` block.
157. **Move a resource into a module.** A `moved` block to `module.x.<type>.<name>`.
158. **Bring 200 manually created resources under Terraform.** Import blocks plus `-generate-config-out`, then clean up the generated code and run `plan` until there are no changes.
159. **Apply failed halfway with "resource already exists".** It exists in AWS but not in state, so import it.
160. **Apply fails with "Error acquiring the state lock" in CI regularly.** Concurrent jobs. Add CI concurrency groups per stack.
161. **Plan shows a perpetual diff every time.** The provider normalises the value differently (JSON policy whitespace, tag case). Use `jsonencode`, normalise the value, or `ignore_changes`.
162. **Terraform tries to change tags added by another tool.** `ignore_changes = [tags["x"]]` or provider `ignore_tags`.
163. **Different teams need to share VPC outputs.** Publish to SSM Parameter Store, or use a `data "aws_vpc"` lookup by tags, or remote state with read-only access.
164. **Need the same infra in dev/stage/prod with different sizes.** One module plus a tfvars file per environment, with state per environment (separate accounts).
165. **Need to deploy into 30 AWS accounts.** One pipeline matrix over the accounts, `assume_role` per account, Terragrunt or a for-each wrapper.
166. **AMI update causes all instances to be replaced.** Pin the AMI, or put it in the launch template and roll through the ASG instance refresh.
167. **Destroy fails: "DependencyViolation" on a VPC/SG.** Leftover ENIs (Lambda, ELB, EKS). Delete the dependents, wait, then retry.
168. **Destroy fails on a non-empty S3 bucket.** `force_destroy = true` (dev only) or empty it first.
169. **The provider version upgrade broke the plan.** Pin the previous version, read the upgrade guide, fix the resources, re-run in a branch.
170. **A secret appears in state. Security is concerned.** Encrypt and restrict the backend, use ephemeral or write-only arguments, generate secrets outside Terraform (Secrets Manager rotation).
171. **A developer ran apply from their laptop against prod.** Restrict the prod roles to CI only (the OIDC trust policy limits it to the main branch). Audit with CloudTrail.
172. **Need approval before prod apply.** GitHub environment protection, or a TFC run approval.
173. **Need cost visibility before merging.** Infracost comment on the PR.
174. **Need to block public S3 buckets in code.** A Checkov rule in CI plus an OPA policy on the plan JSON.
175. **Write a module for an S3 bucket with secure defaults.** Variables for name and tags. Resources: bucket, versioning, SSE-KMS encryption, public access block, ownership controls, a TLS-only bucket policy. Outputs: arn, name.
176. 🔥 **Write Terraform for a VPC with public/private subnets across 2 AZs.**
```hcl
resource "aws_vpc" "main" { cidr_block = "10.0.0.0/16"  enable_dns_hostnames = true }
data "aws_availability_zones" "az" {}
resource "aws_subnet" "public" {
  count = 2
  vpc_id = aws_vpc.main.id
  cidr_block = cidrsubnet(aws_vpc.main.cidr_block, 8, count.index)
  availability_zone = data.aws_availability_zones.az.names[count.index]
  map_public_ip_on_launch = true
}
resource "aws_subnet" "private" {
  count = 2
  vpc_id = aws_vpc.main.id
  cidr_block = cidrsubnet(aws_vpc.main.cidr_block, 8, count.index + 10)
  availability_zone = data.aws_availability_zones.az.names[count.index]
}
resource "aws_internet_gateway" "igw" { vpc_id = aws_vpc.main.id }
resource "aws_eip" "nat" { domain = "vpc" }
resource "aws_nat_gateway" "nat" { allocation_id = aws_eip.nat.id  subnet_id = aws_subnet.public[0].id }
# + route tables: public 0.0.0.0/0 -> igw ; private 0.0.0.0/0 -> nat ; associations
```
177. **Write Terraform for an EC2 instance with an IAM role to read S3.** An `aws_iam_role` with an EC2 trust policy, an `aws_iam_policy` with `s3:GetObject` on the bucket, the attachment, an `aws_iam_instance_profile`, then an `aws_instance` with `iam_instance_profile`.
178. **Create 5 IAM users from a list.** `for_each = toset(var.users)`.
179. **Create SG rules from a map of ports.** A dynamic block, or `aws_vpc_security_group_ingress_rule` with `for_each`.
180. **Need a resource only in prod.** `count = var.env == "prod" ? 1 : 0`.
181. **Pass a list of subnet IDs from the VPC module to the EKS module.** `subnet_ids = module.vpc.private_subnets`.
182. **Need to create resources in us-east-1 (ACM for CloudFront) from a eu-west-1 stack.** Provider alias.
183. **Applying takes 25 minutes.** Split the stack, look for slow resources (RDS, CloudFront), use `-refresh=false` for quick iterations in dev only.
184. **Hitting AWS API throttling during plan.** Lower `-parallelism` and raise the provider retry count (`max_retries`).
185. **Module consumers break on your module change.** Semantic versioning, changelogs, and pinned versions on the consumer side.
186. **Need to rotate an RDS password managed by Terraform.** Move to `manage_master_user_password = true` (Secrets Manager rotation).
187. **Two stacks manage the same resource by mistake.** `state rm` (or a `removed` block) from one of them, and document the ownership.
188. **Need to recreate a single broken EC2.** `terraform apply -replace=aws_instance.web`.
189. **Terraform says "Provider produced inconsistent final plan".** A provider bug or an unknown value at plan time. Upgrade the provider, or split the apply (`-target` once).
190. **"Cycle" error.** Circular references, e.g. SGs referencing each other. Use separate `aws_security_group_rule` resources.
191. **"Invalid count argument: value depends on resource attributes that cannot be determined until apply".** Count or for_each keys must be known at plan time. Use static keys or variables.
192. **Need to read a JSON/YAML config to drive resources.** `yamldecode(file("services.yaml"))` with for_each.
193. **Migrate from CloudFormation to Terraform.** Import the resources, verify plans show no changes, then delete the CFN stack with retain policies (`DeletionPolicy: Retain`).
explanation: This is a common scenario when organizations want to transition from AWS CloudFormation to Terraform for better multi-cloud support and more flexible infrastructure management. The process involves importing existing resources into Terraform's state, ensuring that the Terraform configuration accurately reflects the current state of the infrastructure, and then safely removing the CloudFormation stack without losing any resources.
194. **Migrate from Terraform to OpenTofu.** Swap the binary, run `tofu init`. The state is compatible for most versions. Test in non-prod.
195. **Developers want self-service environments.** Golden modules plus a TFC no-code module or Backstage templates, with policies and TTL-based auto-destroy.
196. **Ephemeral PR environments.** Workspace or state key per PR, apply on open, destroy on close.
197. **Bucket name collision on create.** Use `bucket_prefix` or a random suffix (`random_id`).
198. **Need to wait for a resource to become ready (e.g. DNS).** `time_sleep`, a check block, or a provider-native waiter.
199. **Show the plan in human-readable form for audit.** `terraform show -json tfplan > plan.json`, stored as a CI artifact.
200. 🔥 **Explain your Terraform setup at work.** Repo structure, S3 backend with locking, modules with versions, CI flow (plan on PR, approval, apply), security scans, drift detection, results (e.g. new environment in 30 minutes instead of 3 days).
eg: This question is often asked to assess your practical experience with Terraform in a real-world setting. You should describe how your team organizes Terraform code, manages state, enforces security and compliance, and automates the deployment process. Highlight any best practices you follow, such as using modules for reusability, implementing CI/CD pipelines for automated testing and deployment, and monitoring for drift or changes in the infrastructure.
explanation with demo project: You can illustrate your answer with a simple demo project. For example, describe a setup where you have a `modules/` directory containing reusable modules for VPC, EC2, and RDS. Each environment (dev, staging, prod) has its own directory under `live/`, with separate state files stored in an S3 bucket with DynamoDB for locking. Explain how your CI/CD pipeline runs `terraform plan` on pull requests, posts the plan as a comment for review, and requires approval before running `terraform apply`. Mention any security measures, such as using sensitive variables for secrets and implementing policy checks with tools like Checkov or Sentinel.
