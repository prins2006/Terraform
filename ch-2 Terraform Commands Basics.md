# Step 02: Terraform Commands Basics

## 1. Introduction to Terraform Workflow

Terraform commands are used to initialize, validate, plan, create, update, inspect, and destroy infrastructure.

Terraform follows a standard workflow:

```text
Write Terraform Configuration
           |
           v
     terraform init
           |
           v
      terraform fmt
           |
           v
    terraform validate
           |
           v
      terraform plan
           |
           v
      terraform apply
           |
           v
    Verify Infrastructure
           |
           v
     terraform destroy
```

### Important Terraform Commands

| Command | Purpose |
|---|---|
| `terraform init` | Initializes Terraform project. |
| `terraform fmt` | Formats Terraform configuration files. |
| `terraform validate` | Validates Terraform configuration. |
| `terraform plan` | Shows planned infrastructure changes. |
| `terraform apply` | Creates or updates infrastructure. |
| `terraform destroy` | Deletes managed infrastructure. |
| `terraform show` | Displays current state or saved plan. |
| `terraform output` | Displays output values. |
| `terraform state list` | Lists resources tracked in state. |
| `terraform state show` | Displays details of a resource in state. |
| `terraform providers` | Displays required providers. |
| `terraform graph` | Generates dependency graph. |
| `terraform import` | Imports existing resources into state. |

---

# 2. Step-01: Introduction to Terraform Workflow Using Terraform Commands

## 2.1 What is Terraform Workflow?

Terraform workflow is the sequence of commands used to manage infrastructure.

Example:

Suppose you want to create an Azure Resource Group using Terraform.

You write the Terraform configuration and execute the required commands.

### Step 1: Create Project Directory

```bash
mkdir terraform-command-practical
```

```bash
cd terraform-command-practical
```

### Step 2: Create Terraform Manifest

A Terraform manifest is a configuration file that defines the infrastructure you want to create.

Create the file:

```bash
touch main.tf
```

### Step 3: Add Terraform Configuration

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
  name     = "rg-terraform-commands"
  location = "Australia East"
}

output "resource_group_name" {
  value = azurerm_resource_group.demo.name
}
```

### Step 4: Initialize Terraform

```bash
terraform init
```

**Purpose:**

- Initializes the Terraform working directory.
- Downloads provider plugins.
- Initializes the backend.
- Creates the `.terraform` directory.
- Creates or updates `terraform.lock.hcl`.

Expected output:

```text
Terraform has been successfully initialized!
```

### Step 5: Format Terraform Code

```bash
terraform fmt
```

Purpose:

- Automatically formats HCL code.
- Improves readability.
- Maintains consistent code formatting.

To format all Terraform files in subdirectories:

```bash
terraform fmt -recursive
```

### Step 6: Validate Terraform Configuration

```bash
terraform validate
```

Purpose:

- Checks Terraform configuration syntax.
- Checks configuration structure.
- Identifies invalid arguments and references where detectable.

Expected output:

```text
Success! The configuration is valid.
```

Note: Validation does not confirm that Azure will successfully create the resources.

### Step 7: Generate Terraform Plan

```bash
terraform plan
```

Purpose:

- Compares desired infrastructure with the current infrastructure.
- Identifies resources to create.
- Identifies resources to update.
- Identifies resources to destroy.

Example output:

```text
Plan: 1 to add, 0 to change, 0 to destroy.
```

### Step 8: Apply Terraform Configuration

```bash
terraform apply
```

Terraform displays the plan and asks for confirmation.

Type:

```text
yes
```

Expected output:

```text
Apply complete! Resources: 1 added, 0 changed, 0 destroyed.
```

Your Azure Resource Group is created.

### Step 9: Verify Infrastructure

```bash
az group show --name rg-terraform-commands --output table
```

You can also check Terraform state:

```bash
terraform state list
```

Expected output:

```text
azurerm_resource_group.demo
```

### Step 10: Destroy Infrastructure

```bash
terraform destroy
```

Type `yes` when prompted.

Expected output:

```text
Destroy complete! Resources: 1 destroyed.
```

Important: Verify that the Resource Group contains no important resources before destroying it.

---

# 3. Step-02: Review Terraform Manifests

## 3.1 What is a Terraform Manifest?

A Terraform manifest is a `.tf` configuration file that describes the desired infrastructure.

Terraform manifests use HCL (HashiCorp Configuration Language).

Common manifest files:

| File | Purpose |
|---|---|
| `main.tf` | Main infrastructure configuration. |
| `provider.tf` | Provider configuration. |
| `variables.tf` | Variable declarations. |
| `outputs.tf` | Output definitions. |
| `terraform.tfvars` | Variable values. |
| `versions.tf` | Terraform and provider version requirements. |

Terraform automatically loads `.tf` files in the current working directory.

These files are an organizational convention. You do not need to create every file for a small project.

## 3.2 Understanding Terraform Manifest Structure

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

provider "azurerm" {
  features {}
}

variable "resource_group_name" {
  type    = string
  default = "rg-manifest-demo"
}

resource "azurerm_resource_group" "demo" {
  name     = var.resource_group_name
  location = "Australia East"
}

output "resource_group_id" {
  value = azurerm_resource_group.demo.id
}
```

### Important Manifest Components

**1. Terraform Block**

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

Defines Terraform requirements and provider dependencies.

**2. Provider Block**

```hcl
provider "azurerm" {
  features {}
}
```

Configures the Azure provider.

**3. Variable Block**

```hcl
variable "resource_group_name" {
  type    = string
  default = "rg-manifest-demo"
}
```

Defines reusable input values.

**4. Resource Block**

```hcl
resource "azurerm_resource_group" "demo" {
  name     = var.resource_group_name
  location = "Australia East"
}
```

Defines the infrastructure resource.

**5. Output Block**

```hcl
output "resource_group_id" {
  value = azurerm_resource_group.demo.id
}
```

Displays useful information after infrastructure deployment.

## 3.3 Terraform Variable Files

Create a file named:

`terraform.tfvars`

Example:

```hcl
resource_group_name = "rg-dev-environment"
```

Reference the variable inside `main.tf`:

```hcl
variable "resource_group_name" {
  type = string
}

resource "azurerm_resource_group" "demo" {
  name     = var.resource_group_name
  location = "Australia East"
}
```

Terraform automatically loads the `terraform.tfvars` file.

You can also specify another variable file:

```bash
terraform plan -var-file="dev.tfvars"
```

Apply using:

```bash
terraform apply -var-file="dev.tfvars"
```

Never store real passwords, tokens, or secrets in unprotected variable files.

## 3.4 Review Terraform Manifest Changes

Suppose you initially have:

```hcl
resource "azurerm_resource_group" "demo" {
  name     = "rg-dev"
  location = "Australia East"
}
```

Now you change:

```hcl
resource "azurerm_resource_group" "demo" {
  name     = "rg-dev"
  location = "Central India"
}
```

Run:

```bash
terraform plan
```

Terraform identifies the required changes.

Some resource attributes require replacement rather than an in-place update. The plan will show the expected action.

Always review the plan before applying changes.

---

# 4. Step-03: Execute Terraform Core Commands

## 4.1 terraform init

```bash
terraform init
```

Initializes the working directory and installs the required providers.

Useful option:

```bash
terraform init -upgrade
```

Upgrades provider selections within the configured version constraints and updates the dependency lock file when appropriate.

## 4.2 terraform fmt

```bash
terraform fmt
```

Formats Terraform files.

```bash
terraform fmt -check
```

Checks formatting without modifying files.

```bash
terraform fmt -recursive
```

Formats Terraform files in subdirectories.

## 4.3 terraform validate

```bash
terraform validate
```

Checks whether the configuration is syntactically valid and internally consistent.

Run `terraform init` first.

## 4.4 terraform plan

```bash
terraform plan
```

Previews infrastructure changes.

Save a plan:

```bash
terraform plan -out=tfplan
```

Apply the saved plan:

```bash
terraform apply tfplan
```

A saved plan helps ensure that the reviewed plan is the one being applied. Protect saved plan files because they can contain sensitive information.

## 4.5 terraform apply

```bash
terraform apply
```

Creates or updates infrastructure.

Skip interactive approval:

```bash
terraform apply -auto-approve
```

Use automatic approval only in controlled automation workflows.

## 4.6 terraform destroy

```bash
terraform destroy
```

Destroys resources managed by the current Terraform configuration and state.

Automatic approval:

```bash
terraform destroy -auto-approve
```

Be extremely careful with this command, especially in production.

## 4.7 terraform show

```bash
terraform show
```

Displays the current state in a human-readable format.

To inspect a saved plan:

```bash
terraform show tfplan
```

## 4.8 terraform output

```bash
terraform output
```

Displays all declared outputs.

Retrieve a particular output:

```bash
terraform output resource_group_name
```

Display output as JSON:

```bash
terraform output -json
```

## 4.9 terraform state list

```bash
terraform state list
```

Lists all resources tracked in Terraform state.

Example:

```text
azurerm_resource_group.demo
azurerm_virtual_network.demo
```

## 4.10 terraform state show

```bash
terraform state show azurerm_resource_group.demo
```

Displays the attributes of a resource recorded in the state file.

## 4.11 terraform providers

```bash
terraform providers
```

Shows the providers required by the configuration and state.

## 4.12 terraform graph

```bash
terraform graph
```

Generates a dependency graph in DOT format.

You can save it:

```bash
terraform graph > dependency.dot
```

## 4.13 terraform import

Terraform import is used to bring an existing cloud resource under Terraform state management.

Example:

An Azure Resource Group already exists:

`rg-existing`

First, declare its resource configuration in `main.tf`:

```hcl
resource "azurerm_resource_group" "existing" {
  name     = "rg-existing"
  location = "Australia East"
}
```

Then import it:

```bash
terraform import azurerm_resource_group.existing /subscriptions/SUBSCRIPTION_ID/resourceGroups/rg-existing
```

Replace `SUBSCRIPTION_ID` with your actual subscription ID.

Important:

Terraform import associates the existing resource with Terraform state. It does not automatically generate the complete matching configuration. Review and maintain the configuration afterward.

---

# 5. Important Terraform Files Created During Execution

After running Terraform commands, you may see these files:

```text
terraform-command-practical/
│
├── main.tf
├── .terraform/
├── .terraform.lock.hcl
├── terraform.tfstate
└── terraform.tfstate.backup
```

| File/Directory | Purpose |
|---|---|
| `main.tf` | Infrastructure configuration. |
| `.terraform/` | Provider plugins and initialized working data. |
| `.terraform.lock.hcl` | Records selected provider versions and checksums. |
| `terraform.tfstate` | Tracks managed infrastructure. |
| `terraform.tfstate.backup` | Backup of a previous local state file in applicable operations. |

Important:

- Commit `.terraform.lock.hcl` to Git.
- Do not commit state files.
- Do not commit the `.terraform` directory.
- Protect state backups and saved plans.

---

# 6. Practical Scenarios

## Scenario 1: You changed the Terraform configuration. How do you check the impact before deployment?

**Answer:**

```bash
terraform plan
```

It previews the changes without applying them.

## Scenario 2: Terraform says the provider is missing.

**Answer:**

```bash
terraform init
```

This initializes the working directory and downloads the required provider.

## Scenario 3: Your Terraform file has incorrect formatting.

**Answer:**

```bash
terraform fmt
```

## Scenario 4: You want to check whether the configuration is valid.

**Answer:**

```bash
terraform validate
```

## Scenario 5: You want to see which resources Terraform manages.

**Answer:**

```bash
terraform state list
```

## Scenario 6: You want to delete the resources created by Terraform.

**Answer:**

```bash
terraform destroy
```

## Scenario 7: You want to create infrastructure without interactive confirmation.

**Answer:**

```bash
terraform apply -auto-approve
```

Use only in controlled environments.

## Scenario 8: An Azure resource already exists, and you want Terraform to manage it.

**Answer:**

Declare the resource configuration and use:

```bash
terraform import RESOURCE_ADDRESS RESOURCE_ID
```

---

# 7. Terraform Commands Quick Revision

| Command | Purpose |
|---|---|
| `terraform init` | Initialize project. |
| `terraform init -upgrade` | Upgrade provider selections. |
| `terraform fmt` | Format configuration. |
| `terraform fmt -check` | Check formatting. |
| `terraform validate` | Validate configuration. |
| `terraform plan` | Preview changes. |
| `terraform plan -out=tfplan` | Save execution plan. |
| `terraform apply` | Apply infrastructure changes. |
| `terraform apply tfplan` | Apply saved plan. |
| `terraform destroy` | Destroy managed resources. |
| `terraform show` | Display state or saved plan. |
| `terraform output` | Display outputs. |
| `terraform state list` | List managed resources. |
| `terraform state show` | Show resource state details. |
| `terraform providers` | Show provider dependencies. |
| `terraform graph` | Generate dependency graph. |
| `terraform import` | Import existing infrastructure. |

---

# 8. Practice Tasks

- [ ] Create a Terraform project directory.
- [ ] Create a `main.tf` file.
- [ ] Configure the AzureRM provider.
- [ ] Create an Azure Resource Group.
- [ ] Execute `terraform init`.
- [ ] Execute `terraform fmt`.
- [ ] Execute `terraform validate`.
- [ ] Execute `terraform plan`.
- [ ] Execute `terraform apply`.
- [ ] Verify resources using Azure CLI.
- [ ] Check resources using `terraform state list`.
- [ ] Check outputs using `terraform output`.
- [ ] Execute `terraform destroy` safely.

---

# 9. Interview Questions

1. What is the purpose of `terraform init`?
2. What happens internally during Terraform initialization?
3. What is the difference between `terraform plan` and `terraform apply`?
4. What is the purpose of `terraform fmt`?
5. What is the difference between `terraform validate` and `terraform plan`?
6. What happens when you execute `terraform apply` twice?
7. What is the purpose of `terraform destroy`?
8. What is the difference between `terraform state list` and `terraform state show`?
9. What is the purpose of `terraform.tfstate`?
10. What is the difference between a Terraform manifest and a Terraform state file?
11. How can you import an existing Azure resource into Terraform?
12. What happens if you modify a Terraform resource configuration?
13. How do you save and apply a Terraform execution plan?
14. Why should we use `.terraform.lock.hcl`?
15. Why should we not commit Terraform state files to GitHub?

---

# 10. Official Documentation

1. Terraform CLI Commands:
   https://developer.hashicorp.com/terraform/cli/commands

2. Terraform Init:
   https://developer.hashicorp.com/terraform/cli/commands/init

3. Terraform Plan:
   https://developer.hashicorp.com/terraform/cli/commands/plan

4. Terraform Apply:
   https://developer.hashicorp.com/terraform/cli/commands/apply

5. Terraform Destroy:
   https://developer.hashicorp.com/terraform/cli/commands/destroy

6. Terraform State:
   https://developer.hashicorp.com/terraform/cli/state

7. Terraform Import:
   https://developer.hashicorp.com/terraform/cli/commands/import

---

# Learning Outcome

After completing this topic, you should understand:

- Terraform workflow.
- Terraform manifest structure.
- Provider and resource configuration.
- Initialization and validation.
- Execution planning.
- Infrastructure deployment.
- State inspection.
- Terraform outputs.
- Importing existing resources.
- Terraform command-line operations.
- Safe infrastructure destruction.

**Next Topic:** Terraform HCL Basics – Blocks, Arguments, Attributes, Expressions, Variables and Data Types.
