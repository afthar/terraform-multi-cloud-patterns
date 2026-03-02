# terraform-multi-cloud-patterns

Opinionated Terraform patterns for organisations running workloads across AWS and GCP. Focused on the problems that emerge at scale: state isolation, safe CI/CD pipelines, least-privilege IAM, and cross-cloud identity federation.

These patterns are drawn from operating multi-account AWS (Organizations + Control Tower) and multi-project GCP (resource hierarchy + VPC Service Controls) environments with Terraform.

## Patterns

### 1. State Isolation

One state file per environment per logical domain. Never share state across environments.

```
state/
├── aws/
│   ├── networking/
│   │   ├── prod.tfstate
│   │   ├── staging.tfstate
│   │   └── dev.tfstate
│   ├── iam/
│   │   └── global.tfstate          # IAM is global, one state
│   └── workloads/
│       ├── prod.tfstate
│       └── staging.tfstate
└── gcp/
    ├── org-policies/
    │   └── org.tfstate              # Org-level, one state
    ├── networking/
    │   ├── prod.tfstate
    │   └── staging.tfstate
    └── data-platform/
        ├── prod.tfstate
        └── staging.tfstate
```

**Why this matters:** A single state file across environments means a `terraform plan` for a dev change shows drift in prod. Engineers start ignoring plan output. Drift becomes invisible. Things break.

**Anti-pattern:** `terraform workspace` for environment separation. Workspaces share the same backend config and make it too easy to apply dev changes to prod.

### 2. CI/CD Safety Rails

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│  Pull Request │────►│  Plan Only   │────►│   Comment    │
│   (any branch)│     │  (no apply)  │     │   on PR      │
└──────────────┘     └──────────────┘     └──────────────┘

┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│ Merge to main │────►│ Plan + Apply │────►│   Staging    │
│               │     │  (staging)   │     │              │
└──────────────┘     └──────────────┘     └──────────────┘

┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│   Manual      │────►│ Plan + Apply │────►│ Production   │
│   Dispatch    │     │   (prod)     │     │              │
└──────────────┘     └──────────────┘     └──────────────┘
```

Rules:
- `terraform apply` never runs on a PR — only `plan`
- Plan output is posted as a PR comment for review
- Staging auto-applies on merge to main
- Production requires manual dispatch with approval
- Each environment uses a separate service account/role with least-privilege access
- State locking prevents concurrent applies

### 3. Least-Privilege CI/CD Roles

The CI/CD service account should only have permissions for the resources it manages. Never use admin or owner roles.

```hcl
# AWS — Permission boundary on the CI/CD role
resource "aws_iam_role" "cicd" {
  name                 = "terraform-cicd"
  permissions_boundary = aws_iam_policy.boundary.arn
  assume_role_policy   = data.aws_iam_policy_document.github_oidc.json
}

# The boundary prevents the CI/CD role from escalating its own privileges
resource "aws_iam_policy" "boundary" {
  name = "terraform-cicd-boundary"
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect   = "Allow"
        Action   = ["ec2:*", "rds:*", "s3:*", "lambda:*", "ecs:*"]
        Resource = "*"
      },
      {
        Effect   = "Deny"
        Action   = ["iam:CreateUser", "iam:CreateRole", "iam:AttachRolePolicy"]
        Resource = "*"
        Condition = {
          StringNotEquals = {
            "iam:PermissionsBoundary" = "arn:aws:iam::*:policy/terraform-cicd-boundary"
          }
        }
      }
    ]
  })
}
```

```hcl
# GCP — Custom role scoped to specific projects
resource "google_project_iam_custom_role" "cicd" {
  project     = var.project_id
  role_id     = "terraformCicd"
  title       = "Terraform CI/CD"
  permissions = [
    "compute.instances.create",
    "compute.instances.delete",
    "compute.networks.get",
    "storage.buckets.create",
    "storage.buckets.get",
    # Explicitly no: resourcemanager.projects.setIamPolicy
  ]
}
```

**Key principle:** The CI/CD role should never be able to grant itself more permissions. Use permission boundaries (AWS) or deny org policies (GCP) to enforce this.

### 4. Cross-Cloud Identity Federation

Use Workload Identity Federation instead of long-lived service account keys.

```
┌─────────────┐      OIDC Token      ┌──────────────────┐
│   GitHub     │─────────────────────►│  AWS IAM OIDC    │
│   Actions    │                      │  Provider        │
│              │                      └────────┬─────────┘
│              │                               │ AssumeRoleWithWebIdentity
│              │                               ▼
│              │                      ┌──────────────────┐
│              │                      │  IAM Role        │
│              │                      │  (scoped access) │
│              │                      └──────────────────┘
│              │
│              │      OIDC Token      ┌──────────────────┐
│              │─────────────────────►│  GCP Workload    │
│              │                      │  Identity Pool   │
└─────────────┘                      └────────┬─────────┘
                                              │ Token Exchange
                                              ▼
                                     ┌──────────────────┐
                                     │  Service Account  │
                                     │  (scoped access)  │
                                     └──────────────────┘
```

**No service account keys.** Ever. OIDC federation means:
- No secrets to rotate
- Tokens are short-lived (1 hour)
- Access is scoped to specific repos and branches
- Audit trail ties cloud actions to specific CI/CD runs

### 5. VPC Service Controls (GCP)

VPC-SC creates a security perimeter around GCP projects. Resources inside the perimeter can talk to each other. Anything outside is blocked — including the internet, other GCP projects, and even Cloud Shell.

Common mistakes:
- **Forgetting Cloud Shell needs an access level.** If you lock down a project with VPC-SC and don't add an access level for Cloud Shell, engineers can't debug anything.
- **Missing egress rules for managed services.** Cloud Composer pulling PyPI packages, Dataform syncing from GitHub, Cloud Run pulling from Artifact Registry in another project — all need explicit egress policies.
- **Adding a project to the perimeter before egress rules exist.** The project goes dark immediately. Add egress rules first, then add the project.

```hcl
# Ingress policy — allow Cloud Shell access
ingress_policies {
  ingress_from {
    identity_type = "ANY_IDENTITY"
    sources {
      access_level = google_access_context_manager_access_level.cloud_shell.name
    }
  }
  ingress_to {
    resources = ["projects/${var.project_number}"]
    operations {
      service_name = "*"
    }
  }
}

# Egress policy — allow Cloud Composer to pull PyPI packages
egress_policies {
  egress_from {
    identity_type = "ANY_IDENTITY"
  }
  egress_to {
    external_resources = ["pypi.org"]
    operations {
      service_name = "storage.googleapis.com"
      method_selectors {
        method = "google.storage.objects.get"
      }
    }
  }
}
```

### 6. Module Structure

```
modules/
├── aws/
│   ├── vpc/                    # VPC with public/private subnets
│   ├── ecs-fargate-service/    # ECS service with ALB, security group, task role
│   ├── lambda-function/        # Lambda with IAM role, log group, alarm
│   └── rds-instance/           # RDS with subnet group, security group, backup
├── gcp/
│   ├── project-factory/        # Project creation with APIs, IAM, VPC-SC
│   ├── cloud-run-service/      # Cloud Run with IAM invoker, domain mapping
│   ├── bigquery-dataset/       # Dataset with access controls, policy tags
│   └── composer-environment/   # Cloud Composer with network, service account
└── cross-cloud/
    └── github-oidc/            # OIDC federation for both AWS and GCP
```

Each module:
- Has a `variables.tf` with sensible defaults
- Has an `outputs.tf` that exposes what downstream modules need
- Has a `versions.tf` pinning provider versions
- Does ONE thing. If a module has more than ~100 lines, split it.

## What this repo is NOT

- Not a Terraform tutorial. Assumes you know HCL, providers, and state.
- Not a framework or wrapper. No terragrunt, no custom CLI tools.
- Not production-ready modules. These are patterns showing structure and reasoning, not copy-paste infrastructure.

## License

MIT
