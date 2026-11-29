# Curiosity Report: From Terraform to OpenTofu — State Dependencies and CI/CD Migration

## 1. Topic and Motivation

My topic is Infrastructure as Code (IaC), especially the relationship between Terraform state, dependencies across configurations, and a later transition from Terraform to OpenTofu.

I first used Terraform at BYU's Office of Information Technology (OIT), while independently developing an AWS Lambda project with guidance from a full-time engineer. Initially, I understood AWS resources mainly through the AWS Console. Writing infrastructure configurations helped me connect those resources to code that teammates could review and maintain.

Later, our architecture team directed us to adopt OpenTofu. I wondered why we needed a different tool when its workflow looked so similar to Terraform's. At about the same time, I was helping migrate a Lambda application from Node.js to Go. That application migration turned out to be harder than the tool migration, because the new infrastructure still depended on information managed by the old configuration. I wanted to understand both why those dependencies mattered and why switching IaC tools could be comparatively straightforward.

## 2. Research and Investigation

I learned Terraform primarily by doing: watching introductory LinkedIn Learning material, reading existing infrastructure code, comparing it with AWS resources, and reviewing plans with a full-time engineer. For OpenTofu, I followed our architecture team's patterns and documentation, then changed our infrastructure workflows and inspected GitHub Actions results.

For this report I also examined the official documentation on OpenTofu migration, S3 backends, remote-state outputs, planning and applying changes, and GitHub Actions integration (references below). The documentation helps distinguish three separate activities that I originally thought of as one large “migration”:

1. Replacing an application implementation (Node.js with Go).
2. Changing which IaC configuration manages or references infrastructure resources.
3. Replacing Terraform tooling with OpenTofu in the automated workflow.

These are related, but they are not interchangeable operations.

## 3. Current State of the Art

Terraform and OpenTofu are declarative IaC tools using HCL-style configurations, providers, plans, and state to manage resources. OpenTofu was established following HashiCorp's change to Terraform's license and is a Linux Foundation project. OpenTofu maintains substantial compatibility with Terraform workflows, but migration compatibility depends on the versions, providers, and state features involved. It should be checked rather than assumed.

Remote state is especially important for team-operated infrastructure. An S3 backend can hold state remotely; older configurations may also use a DynamoDB table for state locking. OpenTofu's current documentation describes S3 lockfile support, and DynamoDB-based locking is deprecated in current OpenTofu S3 backend documentation. Therefore, the DynamoDB setting visible in our historical configuration should not be treated as the default recommendation for a new project.

OpenTofu also documents optional state and plan encryption. This is a feature that must be configured; I did not verify that our team enabled it, and I cannot claim that our migration automatically fixed vulnerabilities.

## 4. Experiments, Evidence, and Reproduction

### Experiment A — Parallel application migration and state separation

**Goal.** Replace a Node.js Lambda application with Go without immediately losing the ability to roll back.

**What I did.** The deployment pipeline originally targeted Node.js. During the transition, it deployed both Node.js and Go; afterward, it targeted only Go. I created a separate remote Terraform state for the Go infrastructure while the legacy stack remained available. We used distinct state configurations for development and production.

I reviewed the configuration in `iac/prd/app-go/main.tf`. A historical diff showed an S3 backend and a DynamoDB locking table. Another sanitized excerpt showed that the Go configuration consumed outputs from another configuration:

```hcl
shared_bucket_name = data.terraform_remote_state.app.outputs.shared_bucket_name
shared_bucket_arn  = data.terraform_remote_state.app.outputs.shared_bucket_arn
```

**Problem observed.** Although the Go infrastructure had its own state, it still depended on outputs and resources associated with the original application configuration. This complicated retiring Node.js. Separate state files did not mean the stacks were operationally independent.

**Resolution and result.** We eventually transferred responsibility for the resources needed by Go into the Go-side infrastructure configuration, removed the remaining legacy dependencies, stopped deploying Node.js, and later removed its infrastructure. I subsequently inspected the S3 state-storage locations and found the Go-related state files for `dev` and `prd`, not the former Node.js state files. This inspection confirms the files visible in those locations, not by itself the deletion mechanism for each AWS resource. I do not have evidence of the exact state-transfer commands and therefore do not claim we used `terraform state mv` or `terraform import`.

### Experiment B — Switching GitHub Actions from Terraform to OpenTofu

**Goal.** Preserve automated infrastructure checks and deployments after adopting OpenTofu.

**What I did.** I updated the CI/CD workflow to set up OpenTofu and use `tofu` commands. A sanitized excerpt of the setup and validation pattern is:

```yaml
# Illustrative excerpt, not the complete internal workflow
- name: OpenTofu Setup
  uses: opentofu/setup-opentofu@v1
  with:
    tofu_version: "1.12.3"
    tofu_wrapper: false

- name: OpenTofu Format
  run: tofu fmt -check -diff -recursive

- name: OpenTofu Plan
  run: tofu plan -input=false -out=plan
```

Our actual jobs also used environment-specific working directories and variable files. The deployment workflow used a saved plan with `tofu apply plan`. I inspected the workflow and confirmed that pushes to both development and production triggered deployment paths containing `tofu apply`; this does not by itself establish whether branch protections or human approvals were required before those pushes.

**Evidence and result.** The commit history included a July 17 change described as `updating ci-cd from tf to opentofu`. A screenshot of a later pull-request CI run showed a successful workflow with test, build, OpenTofu Format, and OpenTofu Plan jobs. That screenshot verifies CI validation and planning, not a production `apply`. In my experience, this tooling change was considerably simpler than resolving the earlier cross-stack dependencies.

### CI/CD Errors Observed During the Migration

During the infrastructure refactoring and tooling migration, I encountered several CI/CD failures:

- **Terraform Plan:** `Terraform exited with code 1.`
- **OpenTofu Format:** `OpenTofu exited with code 3.`

In both cases, the application testing and build stages completed successfully, while the infrastructure validation stages failed.

The OpenTofu formatting failure was consistent with configuration files not meeting the expected formatting standards. The exact cause of the Terraform planning failure could not be recovered because the original workflow logs had expired.

Subsequent workflow executions successfully completed the infrastructure formatting and planning stages. These failures demonstrated the importance of including infrastructure-specific validation in CI/CD pipelines, since successful application tests do not necessarily guarantee valid infrastructure configurations.

### Generic reproduction: demonstrate the dependency pattern without internal AWS resources

This is a **safe illustrative reproduction**, based on the same Terraform/OpenTofu concepts, not a record of commands executed against OIT infrastructure. It uses the `local` provider and separate local state files, so no AWS credentials or charges are required. It has **not been run for this report**; the outputs below are expectations to verify if executed.

**Prerequisites:** Terraform or a compatible OpenTofu release, a shell, and access to the public `hashicorp/local` provider. Use separate working directories. Do not use production state files.

**Step 1 — Create a producer stack.** In `legacy/main.tf`, write:

```hcl
terraform {
  required_providers {
    local = {
      source  = "hashicorp/local"
      version = "~> 2.5"
    }
  }
}

resource "local_file" "shared" {
  filename = "${path.module}/shared.txt"
  content  = "Shared resource from original stack"
}

output "shared_file_path" {
  value = local_file.shared.filename
}
```

From `legacy/`, run `tofu init`, `tofu plan`, and `tofu apply`. This should create `legacy/shared.txt` and a local state file with the `shared_file_path` output.

**Step 2 — Create a consumer stack.** In a sibling directory `go/`, create `main.tf`:

```hcl
data "terraform_remote_state" "legacy" {
  backend = "local"
  config = {
    path = "../legacy/terraform.tfstate"
  }
}

output "path_from_legacy" {
  value = data.terraform_remote_state.legacy.outputs.shared_file_path
}
```

Run `tofu init`, `tofu plan`, and `tofu apply` from `go/`. Inspect `tofu output path_from_legacy`. The expected result is the path exported by the producer stack. The two stacks have different state files, yet the consumer depends on an output in the producer's state.

**Step 3 — Explore the dependency safely.** Back up the files, then temporarily rename `legacy/terraform.tfstate` and run `tofu plan` in `go/`. The expected result is an error reading the remote state or its output, illustrating that the consumer depends on access to the producer's state. Restore the state filename immediately afterward. Do not perform this experiment on shared or production state.

**Step 4 — Remove the reference.** Replace the consumer's remote-state output with an explicitly supplied input variable, or move the shared resource into an independently managed configuration and expose its value through an appropriate interface. Run `tofu plan` to confirm the consumer no longer reads `data.terraform_remote_state.legacy`. In a real migration, changing references alone is not sufficient to transfer resource ownership; the state and resource lifecycle must be handled deliberately to avoid accidental deletion or duplication.

**Step 5 — Validate tooling separately.** On a copy of the example, use compatible Terraform and OpenTofu versions to run `init` and `plan`, and compare the proposed changes. Never have both tools concurrently modify the same state. Back up state before attempting a tool migration. A no-change plan is an expected outcome only when the versions, providers, configuration, and state are compatible.

**Expected observations, not claimed measurements:** separate state files can still be coupled through remote-state outputs; removing the referenced state breaks that coupling's data source; and a compatible IaC CLI transition may require far fewer configuration changes than an application and resource-ownership migration.

## 5. What I Learned

My first lesson was that IaC makes infrastructure reviewable. Rather than relying only on what someone changed in the AWS Console, teammates can examine configuration changes and plans in version control. This does not automatically guarantee correctness, but it makes changes easier to discuss and trace.

My second lesson was the difference between **state isolation** and **dependency isolation**. I initially created separate state for Go, but the `terraform_remote_state` references meant that Go still consumed information from the original stack. The challenge was not just creating new Lambda functions: it was ensuring the new configuration could continue working after the old infrastructure was retired.

Third, I learned why deployment transitions are often gradual. We moved from Node.js-only deployment to both implementations and finally to Go-only deployment, keeping a rollback option during the transition. Only afterward did we remove the old infrastructure. Stopping deployment and deleting resources are different steps.

Fourth, I became more deliberate about running and reviewing plans. I used `init` and `plan` frequently, sometimes through GitHub Actions, because I did not want to apply infrastructure changes I did not understand. A plan is a proposed set of actions, not proof that an apply succeeded.

Finally, the later switch from Terraform to OpenTofu showed me that the difficulty of a migration depends on *what* is being migrated. The application, resource ownership, and cross-stack references required substantial care; changing compatible IaC tooling and CI/CD commands was comparatively straightforward. I would consider OpenTofu for a new project based on my experience and its governance model, while still evaluating provider support, compatibility, security configuration, and team needs.

## References

1. OpenTofu, [Migration from Terraform](https://opentofu.org/docs/intro/migration/).
2. OpenTofu, [Migrating Interdependent Terraform Configurations](https://opentofu.org/docs/intro/migration/multiple-configurations/).
3. OpenTofu, [The `terraform_remote_state` Data Source](https://opentofu.org/docs/language/state/remote-state-data/).
4. OpenTofu, [S3 Backend](https://opentofu.org/docs/language/settings/backends/s3/).
5. OpenTofu, [State and Plan Encryption](https://opentofu.org/docs/language/state/encryption/).
6. OpenTofu, [CLI: Plan](https://opentofu.org/docs/cli/commands/plan/) and [CLI: Apply](https://opentofu.org/docs/cli/commands/apply/).
7. OpenTofu, [setup-opentofu GitHub Action](https://github.com/opentofu/setup-opentofu).
8. HashiCorp, [Terraform S3 Backend](https://developer.hashicorp.com/terraform/language/backend/s3).

## Evidence and Confidentiality Note

This report describes my actual work and observations but uses sanitized snippets and a separate illustrative reproduction. The original OIT configurations, internal bucket names, account identifiers, and CI/CD secrets are not included. Available evidence includes commit-history screenshots, a successful CI workflow screenshot, and limited sanitized excerpts showing an S3 backend and `terraform_remote_state` outputs. The generic reproduction is documented for readers to perform; it is not represented as an experiment already executed by me.
