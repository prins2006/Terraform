# Terraform Settings and Provider Blocks – Step 04

## 16. Step-01: Terraform Settings Block Introduction

### 1. What is the Terraform Settings Block?

The `terraform` block is used to configure Terraform's own behavior.

It tells Terraform:
- Which Terraform CLI versions are allowed.
- Which providers are required.
- Which provider versions are acceptable.
- Where the Terraform state should be stored (backend configuration).
- Whether HCP Terraform should be used.

Example:

```hcl
terraform {
  required_version = ">= 1.5.0"

  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 4.0"
    }
  }
}
```

Here, the `terraform` block specifies the Terraform CLI version requirement and Azure provider dependency.

### 2. Important settings inside the Terraform block

| Setting | Purpose |
|---|---|
| `required_version` | Controls compatible Terraform CLI versions |
| `required_providers` | Declares required provider plugins |
| `backend` | Configures remote state storage |
| `cloud` | Configures HCP Terraform integration |

Note: `backend` and `cloud` configurations are mutually exclusive.

### 3. Why do we use the Terraform block?

Imagine you are working in a DevOps team with five developers.

- Developer A uses Terraform 1.5.
- Developer B uses Terraform 1.8.
- Developer C uses Terraform 1.10.
- Developer D uses a different Azure provider version.

Different versions can sometimes cause inconsistent behavior or compatibility problems.

The Terraform settings block helps establish compatible version requirements for everyone.

### 4. Example project structure

```text
terraform-project/
│
├── main.tf
├── provider.tf
├── versions.tf
├── variables.tf
├── outputs.tf
│
└── terraform.tfvars
```

You can put the `terraform` block in `versions.tf`, `provider.tf`, or another `.tf` file. Terraform loads all `.tf` files in the working directory as one configuration.

---

## 17. Step-02: Understand required_version in Terraform Block

### 1. What is required_version?

`required_version` specifies which Terraform CLI versions are allowed to execute the configuration.

Example:

```hcl
terraform {
  required_version = ">= 1.5.0"
}
```

Meaning:

Terraform CLI version 1.5.0 or later is allowed, subject to any other version constraints in the configuration or modules.

If your installed Terraform version does not satisfy the constraint, Terraform returns an error and stops.

### 2. Check your installed Terraform version

Command:

```bash
terraform version
```

Example output:

```text
Terraform v1.10.5
on linux_amd64
```

Your actual output depends on the version installed on your machine.

### 3. Common version constraints

| Constraint | Meaning |
|---|---|
| `= 1.5.0` | Exactly version 1.5.0 |
| `>= 1.5.0` | Version 1.5.0 or newer |
| `> 1.5.0` | Newer than 1.5.0 |
| `< 2.0.0` | Older than 2.0.0 |
| `<= 1.8.0` | Version 1.8.0 or older |
| `~> 1.5.0` | Version 1.5.x, but not 1.6.0 or later |
| `~> 1.5` | Version 1.x, but not 2.0 or later |

### 4. Understand the ~> operator

The `~>` operator is called the pessimistic version constraint operator.

Example 1:

```hcl
terraform {
  required_version = "~> 1.5.0"
}
```

Allowed versions include:

- 1.5.0
- 1.5.1
- 1.5.5

Not allowed:

- 1.6.0
- 2.0.0

Example 2:

```hcl
terraform {
  required_version = "~> 1.5"
}
```

Allowed versions include:

- 1.5.0
- 1.6.0
- 1.9.0
- 1.99.0

Not allowed:

- 2.0.0

**Important difference:** `~> 1.5.0` restricts the minor version, whereas `~> 1.5` allows minor-version upgrades within major version 1.

### 5. Combine multiple version conditions

You can combine constraints using commas.

Example:

```hcl
terraform {
  required_version = ">= 1.5.0, < 2.0.0"
}
```

Meaning:

- Terraform must be at least 1.5.0.
- Terraform must be lower than 2.0.0.

Both conditions must be satisfied.

### 6. Practical example

Create a file named `versions.tf`:

```hcl
terraform {
  required_version = ">= 1.5.0, < 2.0.0"
}
```

Run:

```bash
terraform init
```

Terraform checks whether your installed CLI version satisfies the constraint.

If it does not, Terraform reports a version compatibility error.

### 7. Real-world scenario

Your company has a Terraform project that has been tested with Terraform 1.x.

You do not want a developer to accidentally execute it using a future incompatible major version.

You can define:

```hcl
terraform {
  required_version = ">= 1.5.0, < 2.0.0"
}
```

This helps prevent unsupported Terraform versions from running the project.

---

## 18. Step-03: Terraform Provider Introduction

### 1. What is a Terraform Provider?

A provider is a plugin that allows Terraform to communicate with external platforms and services.

Terraform itself does not directly create Azure, AWS, or Google Cloud resources.

It uses providers to interact with those platforms.

Examples:

| Provider | Purpose |
|---|---|
| AzureRM | Manage Azure resources |
| AWS | Manage AWS resources |
| Google | Manage Google Cloud resources |
| Kubernetes | Manage Kubernetes resources |
| Docker | Manage Docker resources |
| GitHub | Manage GitHub resources |

### 2. How does a provider work?

Suppose you want to create an Azure Virtual Machine using Terraform.

The workflow is:

1. You write Terraform configuration.
2. Terraform identifies the required Azure provider.
3. `terraform init` downloads the provider plugin.
4. Terraform uses the provider to communicate with Azure APIs.
5. Azure creates the requested resource.
6. Terraform records the resource information in its state file.

Simple workflow:

```text
Terraform Configuration
          |
          v
     Terraform CLI
          |
          v
    Azure Provider
          |
          v
      Azure API
          |
          v
  Azure Infrastructure
```

### 3. What is the AzureRM provider?

AzureRM stands for Azure Resource Manager.

It is the Terraform provider used to manage Azure infrastructure through Azure Resource Manager APIs.

Examples of resources it can manage:

- Resource Groups
- Virtual Networks
- Subnets
- Virtual Machines
- Storage Accounts
- Network Security Groups
- App Services
- Azure Database resources

### 4. Where do we find providers?

Terraform providers are available through the Terraform Registry.

Website:

https://registry.terraform.io/

Search for a provider, such as AzureRM, and review:

- Provider documentation
- Available versions
- Resource types
- Data sources
- Configuration arguments
- Authentication methods

### 5. Provider installation

You do not normally download the provider manually.

Terraform installs it using:

```bash
terraform init
```

Terraform downloads the provider version that satisfies your configuration and records the selected version and checksums in the dependency lock file.

The actual lock file name is:

```text
.terraform.lock.hcl
```

Keep this file in Git so team members can use consistent provider selections.

---

## 19. Step-04: Understand required_providers in Terraform Block and Provider Block

This is one of the most important topics in Terraform.

There are two different configurations:

1. `required_providers`
2. `provider`

They are related, but they do different jobs.

### 1. What is required_providers?

The `required_providers` block declares which provider plugins Terraform needs.

It tells Terraform:

- Which provider to download.
- Where to download it from.
- Which provider versions are acceptable.

Example:

```hcl
terraform {
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 4.0"
    }
  }
}
```

Understand each field:

| Field | Meaning |
|---|---|
| `azurerm` | Local provider name |
| `source` | Provider source address |
| `hashicorp` | Provider publisher/namespace |
| `azurerm` | Provider type |
| `version` | Acceptable provider version constraint |

### 2. Understand the source address

Example:

```hcl
source = "hashicorp/azurerm"
```

This tells Terraform where to find the AzureRM provider.

The general format is:

```text
hostname/namespace/type
```

For example:

```text
registry.terraform.io/hashicorp/azurerm
```

When the hostname is omitted, Terraform assumes the public Terraform Registry.

### 3. Understand provider version constraints

Example:

```hcl
version = "~> 4.0"
```

This allows compatible AzureRM 4.x versions but excludes AzureRM 5.x.

Other examples:

```hcl
version = ">= 4.0"
```

Allows version 4.0 or later, including later major versions.

```hcl
version = "= 4.10.0"
```

Requires exactly version 4.10.0.

```hcl
version = ">= 4.0, < 5.0"
```

Allows versions from 4.0 onward, but excludes 5.0 and later.

### 4. What is the Provider Block?

The `provider` block configures how Terraform uses a provider.

It can contain settings such as:

- Azure subscription.
- Azure tenant.
- Authentication details.
- Other provider-specific options.

Example:

```hcl
provider "azurerm" {
  features {}
}
```

Here, `azurerm` is the provider name and `features {}` is part of the AzureRM provider configuration.

### 5. Difference between required_providers and provider

| required_providers | provider |
|---|---|
| Declares the required plugin | Configures the plugin |
| Defines provider source | Defines provider settings |
| Defines acceptable version | Can configure subscription, tenant, and other settings |
| Located inside `terraform` block | Top-level block |
| Used during provider dependency resolution | Used when Terraform interacts with the platform |

**Remember this:**

- `required_providers` = Which provider do I need?
- `provider` = How should I configure that provider?

### 6. Complete Azure provider configuration

Create `provider.tf`:

```hcl
terraform {
  required_version = ">= 1.5.0, < 2.0.0"

  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 4.0"
    }
  }
}

provider "azurerm" {
  features {}
}
```

This configuration:

1. Defines the acceptable Terraform CLI version.
2. Declares the AzureRM provider.
3. Defines the provider source.
4. Restricts the provider to compatible 4.x releases.
5. Configures the AzureRM provider.

### 7. Azure authentication using Azure CLI

For a local learning environment, you can authenticate through Azure CLI.

Login:

```bash
az login
```

Check the selected subscription:

```bash
az account show --output table
```

Select your subscription if needed:

```bash
az account set --subscription "Azure subscription 1"
```

For AzureRM provider v4, make the subscription ID explicit using an environment variable:

```bash
export ARM_SUBSCRIPTION_ID=$(az account show --query id --output tsv)
```

Then initialize Terraform:

```bash
terraform init
```

The AzureRM provider can use Azure CLI authentication for local development. Keep credentials out of Terraform configuration and Git repositories.

### 8. What happens when you run terraform init?

Command:

```bash
terraform init
```

Terraform performs important initialization tasks:

1. Reads the Terraform configuration.
2. Identifies required providers.
3. Finds compatible provider versions.
4. Downloads the provider plugins.
5. Creates the `.terraform` working directory.
6. Creates or updates `.terraform.lock.hcl`.

Example output:

```text
Initializing the backend...
Initializing provider plugins...
- Finding hashicorp/azurerm versions matching "~> 4.0"...
- Installing hashicorp/azurerm...
- Installed hashicorp/azurerm...
Terraform has been successfully initialized!
```

Exact output depends on your selected version and environment.

### 9. Multiple providers in one Terraform project

You can use multiple providers in one project.

Example:

```hcl
terraform {
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 4.0"
    }

    random = {
      source  = "hashicorp/random"
      version = "~> 3.0"
    }
  }
}

provider "azurerm" {
  features {}
}

provider "random" {}
```

Here:

- AzureRM manages Azure infrastructure.
- Random generates random values.

Example resource:

```hcl
resource "random_string" "suffix" {
  length  = 6
  special = false
  upper   = false
}
```

You can use its output in another resource:

```hcl
resource "azurerm_resource_group" "demo" {
  name     = "rg-demo-${random_string.suffix.result}"
  location = "Australia East"
}
```

Terraform automatically understands that the generated string is needed before creating the Resource Group.

### 10. Multiple configurations of the same provider using alias

Sometimes you need to manage resources in two Azure subscriptions or different configurations.

You can use provider aliases.

Example:

```hcl
provider "azurerm" {
  features {}
}

provider "azurerm" {
  alias           = "secondary"
  subscription_id = "00000000-0000-0000-0000-000000000000"
  features {}
}
```

Use the default provider:

```hcl
resource "azurerm_resource_group" "primary" {
  name     = "rg-primary"
  location = "Australia East"
}
```

Use the secondary provider:

```hcl
resource "azurerm_resource_group" "secondary" {
  provider = azurerm.secondary

  name     = "rg-secondary"
  location = "Central India"
}
```

For the secondary provider, configure valid authentication and access to the second subscription. The example subscription ID is a placeholder.

### 11. Provider version vs Terraform version

This is a common interview question.

| Terraform CLI version | Provider version |
|---|---|
| Version of Terraform executable | Version of provider plugin |
| Controlled by `required_version` | Controlled by `required_providers.version` |
| Example: `1.10.5` | Example: AzureRM `4.x` |
| Installed on your system or runner | Downloaded by `terraform init` |

Example:

```hcl
terraform {
  required_version = ">= 1.5.0"

  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 4.0"
    }
  }
}
```

Here:

- `required_version` controls Terraform CLI compatibility.
- `required_providers.version` controls AzureRM provider compatibility.

---

## 20. Step-05: Terraform Apply and Destroy Commands – Auto Approve Option

### 1. What is terraform apply?

The `terraform apply` command applies the changes proposed by Terraform.

Command:

```bash
terraform apply
```

Normal workflow:

1. Terraform reads your configuration.
2. Terraform creates an execution plan.
3. Terraform displays the proposed changes.
4. Terraform asks for confirmation.
5. You enter `yes`.
6. Terraform applies the changes.

Example:

```text
Plan: 1 to add, 0 to change, 0 to destroy.

Do you want to perform these actions?
  Only 'yes' will be accepted to approve.

Enter a value:
```

You enter:

```text
yes
```

Terraform then creates the resource.

### 2. What is -auto-approve?

The `-auto-approve` option skips the interactive confirmation prompt.

Example:

```bash
terraform apply -auto-approve
```

Terraform still creates and evaluates an execution plan, but it does not wait for you to type `yes`.

### 3. Difference between apply and apply -auto-approve

| Command | Behavior |
|---|---|
| `terraform apply` | Shows plan and asks for confirmation |
| `terraform apply -auto-approve` | Shows plan and applies without interactive confirmation |

### 4. Practical example – Create Azure Resource Group

Create `main.tf`:

```hcl
terraform {
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 4.0"
    }
  }
}

provider "azurerm" {
  features {}
}

resource "azurerm_resource_group" "demo" {
  name     = "rg-auto-approve-lab"
  location = "Australia East"
}
```

Initialize:

```bash
terraform init
```

Review the plan:

```bash
terraform plan
```

Apply without confirmation:

```bash
terraform apply -auto-approve
```

Verify the Resource Group:

```bash
az group show --name rg-auto-approve-lab --output table
```

### 5. What is terraform destroy?

`terraform destroy` removes infrastructure managed by the current Terraform configuration and state.

Command:

```bash
terraform destroy
```

Normal workflow:

1. Terraform identifies resources it manages.
2. Terraform creates a destruction plan.
3. Terraform displays which resources will be deleted.
4. Terraform asks for confirmation.
5. You enter `yes`.
6. Terraform destroys the resources.

### 6. What is destroy -auto-approve?

It skips the interactive confirmation prompt.

Example:

```bash
terraform destroy -auto-approve
```

Terraform will proceed with the destruction without asking you to type `yes`.

**Warning:** This can delete important infrastructure. Never run this command casually in a production environment.

### 7. Difference between destroy and destroy -auto-approve

| Command | Behavior |
|---|---|
| `terraform destroy` | Displays the destruction plan and asks for confirmation |
| `terraform destroy -auto-approve` | Destroys managed resources without interactive confirmation |

### 8. Real-world use cases for auto-approve

Auto-approve is useful in automation environments where interactive input is not possible.

Examples:

- CI/CD pipelines.
- Temporary testing environments.
- Automated development infrastructure.
- Scheduled cleanup of disposable lab resources.

However, automation should include appropriate safeguards.

### 9. Example CI/CD workflow

A safer general workflow is:

```bash
terraform init
```

```bash
terraform validate
```

```bash
terraform plan -out=tfplan
```

After reviewing the plan:

```bash
terraform apply tfplan
```

When you pass a saved plan file, Terraform treats that plan as the approval. The `-auto-approve` option is unnecessary and ignored for a saved plan file.

For a production pipeline, require an appropriate review or approval before applying changes.

### 10. Important difference: auto-approve does not mean no plan

Many beginners misunderstand this.

When you run:

```bash
terraform apply -auto-approve
```

Terraform still calculates the changes.

It simply skips the manual approval prompt.

The plan is still generated and evaluated.

### 11. Important safety practices

- Always run `terraform plan` before applying important changes.
- Review resources marked for deletion or replacement.
- Do not use auto-approve blindly in production.
- Use approval stages in CI/CD pipelines.
- Protect the Terraform state file.
- Keep backups of important data.
- Use separate environments for development, testing, and production.

---

## 21. Complete Practical Lab – Terraform Settings and Provider

Let's combine all concepts in one project.

### Step 1: Create a project directory

```bash
mkdir terraform-provider-lab && cd terraform-provider-lab
```

### Step 2: Create versions.tf

```hcl
terraform {
  required_version = ">= 1.5.0, < 2.0.0"

  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 4.0"
    }
  }
}
```

### Step 3: Create provider.tf

```hcl
provider "azurerm" {
  features {}
}
```

### Step 4: Create variables.tf

```hcl
variable "resource_group_name" {
  type    = string
  default = "rg-provider-practical"
}

variable "location" {
  type    = string
  default = "Australia East"
}
```

### Step 5: Create main.tf

```hcl
resource "azurerm_resource_group" "demo" {
  name     = var.resource_group_name
  location = var.location

  tags = {
    Environment = "Development"
    ManagedBy   = "Terraform"
  }
}
```

### Step 6: Create outputs.tf

```hcl
output "resource_group_name" {
  value = azurerm_resource_group.demo.name
}

output "resource_group_id" {
  value = azurerm_resource_group.demo.id
}
```

### Step 7: Authenticate with Azure

```bash
az login
```

```bash
az account set --subscription "Azure subscription 1"
```

```bash
export ARM_SUBSCRIPTION_ID=$(az account show --query id --output tsv)
```

### Step 8: Initialize Terraform

```bash
terraform init
```

### Step 9: Format the files

```bash
terraform fmt -recursive
```

### Step 10: Validate the configuration

```bash
terraform validate
```

### Step 11: Check the execution plan

```bash
terraform plan
```

### Step 12: Apply using auto-approve

```bash
terraform apply -auto-approve
```

### Step 13: Check the output

```bash
terraform output
```

### Step 14: Verify in Azure

```bash
az group show --name rg-provider-practical --output table
```

### Step 15: Destroy the lab

First review the destruction plan:

```bash
terraform plan -destroy
```

Then remove the lab resource:

```bash
terraform destroy
```

For a disposable lab only, you can alternatively use:

```bash
terraform destroy -auto-approve
```

---

## 22. Troubleshooting Common Errors

### Error 1: Terraform version does not match

Example:

```text
Error: Unsupported Terraform Core version
```

Reason:
Your installed Terraform CLI version does not satisfy `required_version`.

Check:

```bash
terraform version
```

Solution:
Install a compatible Terraform CLI version or update the constraint after checking compatibility.

### Error 2: Provider not found

Example:

```text
Error: Failed to query available provider packages
```

Possible reasons:
- Incorrect provider source.
- Network or registry connectivity issue.
- Invalid provider name.

Check:

```bash
terraform init
```

Verify the source:

```hcl
source = "hashicorp/azurerm"
```

### Error 3: Provider version conflict

Example:

```text
Error: Failed to select a version for the provider
```

Reason:
The provider version constraints cannot be satisfied together.

Solution:
Check `required_providers` in the root module and child modules. Review the lock file and compatible version requirements.

### Error 4: Azure authentication failure

Possible reasons:
- Azure CLI session expired.
- Wrong subscription selected.
- Missing permissions.
- Incorrect tenant.
- Subscription ID not configured for AzureRM v4.

Check:

```bash
az account show --output table
```

Login again if needed:

```bash
az login
```

Set the subscription:

```bash
az account set --subscription "Azure subscription 1"
```

Set the subscription ID environment variable:

```bash
export ARM_SUBSCRIPTION_ID=$(az account show --query id --output tsv)
```

### Error 5: Auto-approve deletes the wrong resource

Reason:
You applied a destructive plan without reviewing it.

Solution:
Always review the plan first, use separate environments, and implement approvals for production.

---

## 23. Interview Questions and Answers

### Q1. What is the Terraform block?

The Terraform block configures Terraform itself, including CLI version requirements, provider requirements, and backend settings.

### Q2. What is required_version?

It defines which Terraform CLI versions are allowed to execute a configuration.

### Q3. What is required_providers?

It declares the provider plugins required by a Terraform configuration, including their source addresses and acceptable versions.

### Q4. What is a provider?

A provider is a plugin that allows Terraform to communicate with external platforms such as Azure, AWS, and Kubernetes.

### Q5. What is the difference between required_providers and provider?

`required_providers` declares the provider source and version requirement. The `provider` block configures how Terraform uses that provider.

### Q6. What happens when you run terraform init?

Terraform initializes the working directory, downloads required providers, configures the backend, and creates or updates the dependency lock file.

### Q7. What is the Terraform dependency lock file?

`.terraform.lock.hcl` records the selected provider versions and checksums so that future initializations can use consistent provider versions.

### Q8. What is the difference between Terraform version and provider version?

Terraform version is the version of the Terraform CLI. Provider version is the version of the plugin used to communicate with an external platform.

### Q9. What is terraform apply -auto-approve?

It applies the proposed Terraform changes without asking for interactive confirmation.

### Q10. What is terraform destroy -auto-approve?

It destroys resources managed by the current configuration and state without asking for interactive confirmation.

### Q11. Does auto-approve skip the Terraform plan?

No. Terraform still creates and evaluates the plan. It only skips the interactive approval prompt.

### Q12. Why should we avoid auto-approve in production?

Because Terraform may make unexpected or destructive infrastructure changes without waiting for a person to review and approve them.

### Q13. Can we use multiple providers in one project?

Yes. For example, one project can use AzureRM and Random providers, or multiple configurations of the same provider using aliases.

---

## 24. Quick Revision

| Topic | Remember |
|---|---|
| `terraform` block | Configures Terraform behavior |
| `required_version` | Terraform CLI version requirement |
| `required_providers` | Declares provider dependencies |
| `source` | Provider location |
| `version` | Provider version constraint |
| `provider` block | Configures provider behavior |
| `terraform init` | Initializes and installs providers |
| `.terraform.lock.hcl` | Records selected provider versions |
| `terraform apply` | Applies infrastructure changes |
| `terraform apply -auto-approve` | Applies without interactive confirmation |
| `terraform destroy` | Destroys managed infrastructure |
| `terraform destroy -auto-approve` | Destroys without interactive confirmation |

## 25. Practice Checklist

- [ ] Understand the Terraform settings block.
- [ ] Understand `required_version`.
- [ ] Practice version constraints: `>=`, `<=`, `=`, and `~>`.
- [ ] Understand what a Terraform provider is.
- [ ] Understand AzureRM provider.
- [ ] Understand `required_providers`.
- [ ] Understand the `source` and `version` arguments.
- [ ] Understand the difference between provider requirements and provider configuration.
- [ ] Practice Azure CLI authentication.
- [ ] Run `terraform init`.
- [ ] Inspect `.terraform.lock.hcl`.
- [ ] Create an Azure Resource Group.
- [ ] Practice `terraform apply -auto-approve`.
- [ ] Practice `terraform destroy`.
- [ ] Understand the risks of auto-approve.

**Next recommended topic:** Terraform Input Variables – variable declaration, types, defaults, validation, `terraform.tfvars`, environment variables, and variable precedence.