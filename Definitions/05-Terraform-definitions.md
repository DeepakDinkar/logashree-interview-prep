# 📖 Terraform — Definitions & Examples ⭐

> Roadmap: [`../Roadmap/05-Terraform.md`](../Roadmap/05-Terraform.md) · Your core IaC skill.

### 📚 Reference docs
- [Terraform documentation](https://developer.hashicorp.com/terraform/docs) · [Language reference](https://developer.hashicorp.com/terraform/language)
- [AWS Provider registry](https://registry.terraform.io/providers/hashicorp/aws/latest/docs) (every resource)
- [Terraform Registry (modules)](https://registry.terraform.io/) · [terraform-aws-modules](https://github.com/terraform-aws-modules)
- [HashiCorp Learn — Terraform tutorials](https://developer.hashicorp.com/terraform/tutorials)
- [S3 backend](https://developer.hashicorp.com/terraform/language/settings/backends/s3) · [Checkov](https://www.checkov.io/) · [tflint](https://github.com/terraform-linters/tflint) · [Style guide](https://developer.hashicorp.com/terraform/language/style)

---

## Core concepts
**Infrastructure as Code (IaC)** 🔥 — define infra in code; **declarative** (describe desired state) and **idempotent** (same result each run).

**Terraform vs CloudFormation/Ansible** — Terraform: multi-cloud, declarative, state-based provisioning. Ansible: config management (procedural). CloudFormation: AWS-only.

**Provider** — plugin for a platform: `provider "aws" { region = "us-east-1" }`.

**Resource** 🔥 — an infra object you manage:
```hcl
resource "aws_instance" "web" {
  ami           = data.aws_ami.al2.id
  instance_type = "t3.micro"
}
```
**Data source** — read existing infra you don't manage: `data "aws_ami" "al2" {...}`.

**Variable / Output / Locals** — inputs / exported values / computed internal values.

**count vs for_each** 🔥 — `count = 3` (indexed list) vs `for_each = toset([...])` (map/set with stable keys — no shifting when you remove one).

---

## State 🔥🔥 (most-asked Terraform topic)
**State file (`terraform.tfstate`)** — Terraform's record mapping config → real resources. Source of truth for what it manages.
- ⚠️ Never edit by hand or commit to Git (has secrets).
**Remote backend** 🔥 — store state centrally (S3) so teams share it; with **DynamoDB lock** to prevent concurrent corruption.
```hcl
terraform {
  backend "s3" {
    bucket = "tfstate"; key = "prod.tfstate"
    region = "us-east-1"; dynamodb_table = "tf-lock"
  }
}
```
**State locking** — stops two people running `apply` at once.
**terraform import** 🔥 — bring existing (manually-created) infra under management.
**Drift** — real infra changed outside Terraform; `plan` shows the diff.

---

## Modules 🔥
**Module** — reusable bundle of resources with inputs/outputs. DRY: one `vpc` module reused across envs.
```hcl
module "vpc" {
  source = "./modules/vpc"
  cidr   = "10.0.0.0/16"
}
```
Root module calls child modules. Version them (registry/git tags).

---

## Lifecycle & workflow
**Commands** — `init` (providers+backend), `plan` (preview), `apply` (execute), `destroy` (tear down), `fmt`, `validate`.
**Lifecycle block** — `create_before_destroy`, `prevent_destroy`, `ignore_changes`.
**taint / -replace** — force recreate a resource.
**Workspaces** — multiple state instances for envs (dev/stage/prod); many teams prefer directory-per-env instead.

**CI/CD pattern** 🔥 — `terraform plan` on PR (review), `apply` on merge to main.

**Secrets** 🔥 — never in committed `.tfvars`; use environment vars (`TF_VAR_`), AWS Secrets Manager, or Vault; mark outputs `sensitive = true`.

---

## 🎯 Likely interview Qs
- What is state? Why a remote backend + locking?
- count vs for_each — when each?
- How do you import existing infra?
- How do you structure reusable modules?
- How do you handle secrets in Terraform?
- What is drift and how do you detect it?
- Your CI/CD flow for Terraform (plan on PR, apply on merge).

---

## ✍️ Elaborated model answers

**Reusable module structure**
```
modules/vpc/
  main.tf  variables.tf  outputs.tf  versions.tf  README.md
envs/dev/main.tf   -> module "vpc" { source = "../../modules/vpc" cidr = "10.10.0.0/16" }
envs/prod/main.tf  -> module "vpc" { source = "git::https://github.com/org/tf-modules.git//vpc?ref=v1.3.0" }
```
Principles: one purpose per module, typed variables with `validation`, sensible defaults, no hard-coded providers or regions, outputs for anything consumers need, semantic version tags, and pinned versions in prod.

**Secrets in Terraform**
Don't put secrets in `.tf` or `.tfvars` in Git. Options:
- Let AWS generate and manage the secret: `manage_master_user_password = true` on RDS (stored in Secrets Manager).
- Read an existing secret with `data "aws_secretsmanager_secret_version"`.
- Pass secrets through `TF_VAR_db_password` from CI secrets.
- Mark the variables `sensitive = true`.
Remember that state can contain secrets, so encrypt the S3 backend (SSE-KMS), restrict access to it, and turn on versioning.

**Drift: what it is and how to detect it**
Drift is when the real infrastructure differs from code and state (someone edited it in the console). Detect it with a scheduled CI job running `terraform plan -detailed-exitcode` (exit 2 means changes) and alert Slack; AWS Config can also flag changes. Resolve it by either re-applying (code wins) or updating the code to match and running `apply -refresh-only`.

**CI/CD flow for Terraform**
1. PR opened → `fmt -check`, `validate`, `tflint`, `checkov` → `terraform plan -out=tfplan` → post the plan as a PR comment.
2. Review the plan (look for destroys!) → approve.
3. Merge to main → `terraform apply tfplan` for dev automatically → for prod, a GitHub environment approval, then apply.
4. Auth through OIDC roles per environment. Locking through the S3 backend (DynamoDB or `use_lockfile`).
Tools: GitHub Actions, Atlantis, Terraform Cloud/HCP, Spacelift.
