# Terraform Section 17 & 18 – Complete Detailed Notes

# Section 17: Terraform Local Values

**Lessons 99–100 | 2 Demos**

## Learning Objectives

After completing this section, you will understand:

1. What Terraform Local Values are.
2. Why we use Local Values.
3. How to define a `locals` block.
4. How to reference local values.
5. Difference between Variables, Locals, and Outputs.
6. How to use locals with Terraform resources.
7. How to combine strings and expressions inside locals.
8. How to reduce code duplication using locals.

---

# 99. Step-01: Terraform Local Values Introduction

## 1. What are Terraform Local Values?

Terraform Local Values allow us to assign a name to an expression or value and reuse that value multiple times inside Terraform configuration.

In simple words:

**Local Values are used to store calculated or reusable values inside Terraform configuration.**

For example, suppose you are creating multiple Azure resources.

You repeatedly use the same information:

- Project name
- Environment name
- Azure region
- Common resource naming prefix
- Common tags

Instead of writing the same expression again and again, you can define it once inside a `locals` block.

## 2. Why Do We Use Local Values?

Consider this example:

```hcl
resource "azurerm_resource_group" "rg" {
  name     = "rg-website-dev"
  location = "Australia East"
}

resource "azurerm_storage_account" "storage" {
  name                     = "stwebsitedev001"
  resource_group_name      = "rg-website-dev"
  location                 = "Australia East"
  account_tier             = "Standard"
  account_replication_type = "LRS"
}
```

Here, we repeat:

- Resource Group name.
- Azure location.
- Project-related naming information.

If we need to change the project or environment, we may have to update multiple places.

We can simplify this by using Local Values.

## 3. Basic Local Values Syntax

```hcl
locals {
  local_name = "value"
}
```

Example:

```hcl
locals {
  project_name = "website"
  environment  = "dev"
  location     = "Australia East"
}
```

### Explanation

| Local Value | Stored Value |
|---|---|
| local.project_name | website |
| local.environment | dev |
| local.location | Australia East |

To reference a local value, use:

```hcl
local.local_name
```

For example:

```hcl
local.project_name
```

**Important:** The block is named `locals`, but individual values are referenced using `local`, not `locals`.

## 4. Difference Between variable and locals

This is an important interview question.

### Input Variable

An input variable allows users to provide values to Terraform.

```hcl
variable "environment" {
  description = "Deployment environment"
  type        = string
  default     = "dev"
}
```

You can override this value through the CLI:

```bash
terraform apply -var="environment=prod"
```

### Local Value

A local value is defined inside the Terraform configuration.

```hcl
locals {
  project_name = "website"
  resource_prefix = "rg-${var.environment}-${local.project_name}"
}
```

The local value is calculated using the input variable.

### Comparison

| Input Variables | Local Values |
|---|---|
| Accept input from users or automation | Define reusable expressions inside configuration |
| Defined using `variable` | Defined using `locals` |
| Can have default values | Do not use a `default` argument |
| Can be overridden through CLI or variable files | Normally changed by editing the configuration or changing the inputs they depend on |
| Referenced using `var.name` | Referenced using `local.name` |
| Example: environment | Example: resource naming prefix |

## 5. Local Values with Expressions

Local Values are not limited to simple strings.

They can contain:

- Strings
- Numbers
- Boolean values
- Lists
- Maps
- Function results
- Conditional expressions
- Resource attributes
- Expressions based on input variables

Example:

```hcl
locals {
  project_name = "website"
  environment  = "dev"

  resource_group_name = "rg-${local.project_name}-${local.environment}"

  storage_account_name = "st${local.project_name}${local.environment}001"

  common_tags = {
    Project     = local.project_name
    Environment = local.environment
    ManagedBy   = "Terraform"
  }
}
```

Here:

- `resource_group_name` combines two local values.
- `storage_account_name` combines project and environment.
- `common_tags` stores a map of reusable tags.

## 6. How to Reference Local Values

Use the following syntax:

```hcl
local.local_name
```

Examples:

```hcl
local.project_name
```

```hcl
local.environment
```

```hcl
local.resource_group_name
```

```hcl
local.common_tags
```

## 7. Important Rules of Local Values

1. Local values are defined inside a `locals` block.
2. You can define multiple local values inside one block.
3. You can define multiple `locals` blocks in a module.
4. Reference a local value using `local.name`.
5. Local values are scoped to the module where they are declared.
6. Local values cannot be overridden directly using `-var`.
7. Local values can reference input variables and other valid expressions.
8. Avoid circular references between local values.

Example of a circular reference that should not be used:

```hcl
locals {
  first_name  = local.second_name
  second_name = local.first_name
}
```

Terraform cannot calculate these values because each depends on the other.

## 8. Real-World Scenario

Suppose your organization has three environments:

- Development
- Testing
- Production

All resources should have common tags.

Instead of writing the tags separately for each resource, define them once:

```hcl
locals {
  common_tags = {
    Organization = "ExampleCompany"
    Project      = "WebApplication"
    ManagedBy    = "Terraform"
  }
}
```

Then reuse them:

```hcl
tags = local.common_tags
```

This improves consistency and reduces repeated code.

---

# 100. Step-02: Create Local Values Terraform Config

## 1. Objective

In this practical, we will create Local Values and use them to deploy Azure resources.

We will create:

1. Resource Group.
2. Storage Account.
3. Common naming convention.
4. Common resource tags.
5. Output values to verify the deployment.

## 2. Project Structure

```text
terraform-locals-demo/
│
├── main.tf
├── variables.tf
├── locals.tf
└── outputs.tf
```

## 3. Create variables.tf

```hcl
variable "project_name" {
  description = "Name of the project"
  type        = string
  default     = "website"
}

variable "environment" {
  description = "Deployment environment"
  type        = string
  default     = "dev"
}

variable "location" {
  description = "Azure deployment region"
  type        = string
  default     = "Australia East"
}
```

### Explanation

These are input variables.

Users can provide different values for project, environment, and Azure region.

For example:

```bash
terraform apply -var="environment=prod"
```

## 4. Create locals.tf

```hcl
locals {
  resource_group_name = "rg-${var.project_name}-${var.environment}"

  storage_account_name = "st${var.project_name}${var.environment}001"

  common_tags = {
    Project     = var.project_name
    Environment = var.environment
    ManagedBy   = "Terraform"
  }
}
```

### Explanation

**resource_group_name**

```hcl
resource_group_name = "rg-${var.project_name}-${var.environment}"
```

If:

- Project = website
- Environment = dev

The result is:

```text
rg-website-dev
```

**storage_account_name**

```hcl
storage_account_name = "st${var.project_name}${var.environment}001"
```

The result is:

```text
stwebsitedev001
```

Azure Storage Account names must be between 3 and 24 characters and contain only lowercase letters and numbers. They must also be globally unique.

**common_tags**

Stores common metadata that can be reused across Azure resources.

## 5. Create main.tf

```hcl
terraform {
  required_version = ">= 1.0.0"

  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = ">= 4.0"
    }
  }
}

provider "azurerm" {
  features {}
}

resource "azurerm_resource_group" "rg" {
  name     = local.resource_group_name
  location = var.location
  tags     = local.common_tags
}

resource "azurerm_storage_account" "storage" {
  name                     = local.storage_account_name
  resource_group_name      = azurerm_resource_group.rg.name
  location                 = azurerm_resource_group.rg.location
  account_tier             = "Standard"
  account_replication_type = "LRS"

  tags = local.common_tags
}
```

### Explanation

In the Resource Group:

```hcl
name = local.resource_group_name
```

Terraform retrieves the Resource Group name from the local value.

```hcl
tags = local.common_tags
```

Terraform applies the common tags.

In the Storage Account:

```hcl
name = local.storage_account_name
```

Terraform retrieves the Storage Account name from locals.

```hcl
resource_group_name = azurerm_resource_group.rg.name
```

The Storage Account uses the name of the Resource Group created by Terraform.

## 6. Create outputs.tf

```hcl
output "resource_group_name" {
  description = "Created Resource Group name"
  value       = azurerm_resource_group.rg.name
}

output "storage_account_name" {
  description = "Created Storage Account name"
  value       = azurerm_storage_account.storage.name
}

output "resource_tags" {
  description = "Common tags applied to resources"
  value       = local.common_tags
}
```

## 7. Execute Terraform Commands

Initialize Terraform:

```bash
terraform init
```

Format the configuration:

```bash
terraform fmt
```

Validate the configuration:

```bash
terraform validate
```

Generate the execution plan:

```bash
terraform plan
```

Apply the configuration:

```bash
terraform apply
```

Confirm the deployment.

## 8. Verify Output Values

Display all outputs:

```bash
terraform output
```

Display Resource Group name:

```bash
terraform output resource_group_name
```

Display Storage Account name:

```bash
terraform output storage_account_name
```

## 9. Override Input Variables

Suppose you want to deploy the same configuration into the production environment.

Run:

```bash
terraform plan -var="environment=prod"
```

Apply:

```bash
terraform apply -var="environment=prod"
```

Terraform calculates the local values again using the new environment input.

The Resource Group name becomes:

```text
rg-website-prod
```

The Storage Account name becomes:

```text
stwebsiteprod001
```

**Important:** If you change an input variable that affects an existing resource name, Terraform may propose replacing that resource. Always review the plan before applying.

## 10. Clean Up

Review the destroy plan:

```bash
terraform plan -destroy
```

Destroy the resources:

```bash
terraform destroy
```

Confirm the operation.

---

# Section 17 – Important Real-World Use Cases

## Use Case 1: Common Resource Tags

```hcl
locals {
  common_tags = {
    Environment = var.environment
    Project     = var.project_name
    Owner       = "DevOpsTeam"
    ManagedBy   = "Terraform"
  }
}
```

Use:

```hcl
tags = local.common_tags
```

## Use Case 2: Resource Naming Convention

```hcl
locals {
  resource_group_name = "rg-${var.project_name}-${var.environment}"
  virtual_network_name = "vnet-${var.project_name}-${var.environment}"
  subnet_name = "snet-${var.project_name}-${var.environment}"
}
```

## Use Case 3: Calculate Resource Configuration

```hcl
locals {
  vm_size = var.environment == "prod" ? "Standard_D2s_v5" : "Standard_B2s"
}
```

Here, the VM size depends on the environment.

This example also introduces conditional expressions, which are covered in Section 18.

## Use Case 4: Reuse a List of Names

```hcl
locals {
  resource_names = [
    "rg-dev",
    "rg-qa",
    "rg-prod"
  ]
}
```

Use:

```hcl
output "resource_names" {
  value = local.resource_names
}
```

---

# Section 17 – Interview Questions

## Q1. What are Local Values in Terraform?

Local Values allow us to assign names to expressions and reuse those expressions throughout a Terraform module.

## Q2. Why do we use Local Values?

To reduce code duplication, improve readability, simplify resource naming, and reuse common configurations.

## Q3. How do you define Local Values?

Using a `locals` block.

Example:

```hcl
locals {
  project_name = "website"
}
```

## Q4. How do you reference a Local Value?

Using:

```hcl
local.project_name
```

## Q5. What is the difference between variable and locals?

Variables accept input values from users or automation. Locals define reusable expressions inside the configuration.

## Q6. Can we define multiple Local Values?

Yes. Multiple values can be defined in one `locals` block.

## Q7. Can we define multiple locals blocks?

Yes. Terraform allows multiple `locals` blocks within the same module.

## Q8. Can Local Values reference variables?

Yes.

```hcl
locals {
  resource_name = "rg-${var.project_name}"
}
```

## Q9. Can Local Values be overridden using -var?

No. The `-var` argument assigns input variable values, not local values.

You can change the inputs that a local value depends on.

## Q10. Are Local Values available across all Terraform modules?

No. Local Values are scoped to their module. To expose a value from a child module, define an output and reference it from the parent module.

---

# Section 18: Terraform Conditional Expressions

**Lessons 101–103 | 3 Demos**

## Learning Objectives

After completing this section, you will understand:

1. What Conditional Expressions are.
2. How to write conditional expressions.
3. How to use the condition operator `? :`.
4. How to choose values dynamically.
5. How to use conditional expressions with input variables.
6. How to use conditional expressions inside Azure resources.
7. How to control resource configuration based on the environment.
8. How to validate and deploy conditional Terraform configurations.

---

# 101. Step-01: Terraform Conditional Expressions Introduction and Create TF Configs

## 1. What are Conditional Expressions?

Conditional Expressions allow Terraform to select a value based on whether a condition is true or false.

In simple words:

**Conditional Expressions help Terraform make decisions inside configuration.**

For example, suppose you have two environments:

- Development
- Production

You want to use:

- Small VM size for Development.
- Larger VM size for Production.

Instead of creating separate Terraform configurations, you can use a conditional expression.

## 2. Conditional Expression Syntax

```hcl
condition ? true_value : false_value
```

### Explanation

| Part | Meaning |
|---|---|
| condition | The expression Terraform evaluates |
| ? | Separates the condition from the true result |
| true_value | Returned when the condition is true |
| : | Separates true and false results |
| false_value | Returned when the condition is false |

## 3. Basic Example

```hcl
variable "environment" {
  type    = string
  default = "dev"
}

locals {
  vm_size = var.environment == "prod" ? "Standard_D2s_v5" : "Standard_B2s"
}
```

### Explanation

Terraform checks:

```hcl
var.environment == "prod"
```

If the environment is `prod`, Terraform selects:

```text
Standard_D2s_v5
```

Otherwise, Terraform selects:

```text
Standard_B2s
```

## 4. Conditional Expression with Boolean Values

```hcl
variable "enable_monitoring" {
  type    = bool
  default = true
}

locals {
  monitoring_status = var.enable_monitoring ? "Enabled" : "Disabled"
}
```

If `enable_monitoring` is true:

```text
Enabled
```

If false:

```text
Disabled
```

## 5. Conditional Expression with Numbers

```hcl
variable "environment" {
  type    = string
  default = "dev"
}

locals {
  vm_disk_size = var.environment == "prod" ? 128 : 64
}
```

Results:

| Environment | Disk Size |
|---|---:|
| dev | 64 GB |
| prod | 128 GB |

## 6. Conditional Expression with Strings

```hcl
variable "environment" {
  type    = string
  default = "dev"
}

locals {
  resource_group_name = var.environment == "prod" ? "rg-production" : "rg-development"
}
```

## 7. Conditional Expressions with Multiple Conditions

Terraform supports logical operators such as:

| Operator | Meaning |
|---|---|
| `&&` | Logical AND |
| `\|\|` | Logical OR |
| `!` | Logical NOT |
| `==` | Equal to |
| `!=` | Not equal to |
| `>` | Greater than |
| `<` | Less than |
| `>=` | Greater than or equal to |
| `<=` | Less than or equal to |

Example using AND:

```hcl
locals {
  is_production = var.environment == "prod" && var.enable_monitoring
}
```

Both conditions must be true.

Example using OR:

```hcl
locals {
  is_important_environment = var.environment == "prod" || var.environment == "qa"
}
```

Either condition can be true.

## 8. Complete Basic Configuration

### variables.tf

```hcl
variable "environment" {
  description = "Deployment environment"
  type        = string
  default     = "dev"
}

variable "enable_monitoring" {
  description = "Enable monitoring"
  type        = bool
  default     = true
}
```

### locals.tf

```hcl
locals {
  vm_size = var.environment == "prod" ? "Standard_D2s_v5" : "Standard_B2s"

  monitoring_status = var.enable_monitoring ? "Enabled" : "Disabled"

  environment_type = var.environment == "prod" ? "Production" : "Non-Production"
}
```

### outputs.tf

```hcl
output "vm_size" {
  value = local.vm_size
}

output "monitoring_status" {
  value = local.monitoring_status
}

output "environment_type" {
  value = local.environment_type
}
```

### Execute Commands

```bash
terraform init
```

```bash
terraform fmt
```

```bash
terraform validate
```

```bash
terraform plan
```

```bash
terraform apply
```

Verify:

```bash
terraform output
```

## 9. Change the Environment

Test production:

```bash
terraform plan -var="environment=prod"
```

Apply:

```bash
terraform apply -var="environment=prod"
```

The VM size output changes according to the condition.

---

# 102. Step-02: Conditional Expressions – Execute TF Commands, Verify and CleanUp

## 1. Objective

In this lesson, we will execute Terraform commands and verify conditional expression results.

We will create a practical configuration that selects different resource settings depending on the environment.

## 2. Project Structure

```text
terraform-conditional-demo/
│
├── main.tf
├── variables.tf
├── locals.tf
└── outputs.tf
```

## 3. Create variables.tf

```hcl
variable "environment" {
  description = "Deployment environment"
  type        = string
  default     = "dev"
}

variable "location" {
  description = "Azure location"
  type        = string
  default     = "Australia East"
}

variable "enable_monitoring" {
  description = "Whether monitoring is enabled"
  type        = bool
  default     = true
}
```

## 4. Create locals.tf

```hcl
locals {
  resource_group_name = var.environment == "prod" ? "rg-website-prod" : "rg-website-dev"

  storage_account_name = var.environment == "prod" ? "stwebsiteprod001" : "stwebsitedev001"

  replication_type = var.environment == "prod" ? "GRS" : "LRS"

  monitoring_status = var.enable_monitoring ? "Enabled" : "Disabled"

  common_tags = {
    Environment = var.environment
    ManagedBy   = "Terraform"
  }
}
```

### Explanation

For production:

- Resource Group = rg-website-prod
- Storage Account = stwebsiteprod001
- Replication = GRS

For development:

- Resource Group = rg-website-dev
- Storage Account = stwebsitedev001
- Replication = LRS

Monitoring depends on the Boolean input variable.

## 5. Create main.tf

```hcl
terraform {
  required_version = ">= 1.0.0"

  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = ">= 4.0"
    }
  }
}

provider "azurerm" {
  features {}
}

resource "azurerm_resource_group" "rg" {
  name     = local.resource_group_name
  location = var.location
  tags     = local.common_tags
}

resource "azurerm_storage_account" "storage" {
  name                     = local.storage_account_name
  resource_group_name      = azurerm_resource_group.rg.name
  location                 = azurerm_resource_group.rg.location
  account_tier             = "Standard"
  account_replication_type = local.replication_type

  tags = local.common_tags
}
```

### Important Explanation

The following line selects the Storage Account replication type:

```hcl
account_replication_type = local.replication_type
```

Terraform evaluates the local expression before assigning the selected value to the resource.

The Azure Storage Account replication type is therefore selected based on the environment.

Note: GRS has different availability, durability, and pricing characteristics from LRS. Choose the replication strategy based on actual recovery requirements and cost.

## 6. Create outputs.tf

```hcl
output "resource_group_name" {
  value = azurerm_resource_group.rg.name
}

output "storage_account_name" {
  value = azurerm_storage_account.storage.name
}

output "replication_type" {
  value = azurerm_storage_account.storage.account_replication_type
}

output "monitoring_status" {
  value = local.monitoring_status
}
```

## 7. Execute Terraform Commands

Initialize:

```bash
terraform init
```

Format:

```bash
terraform fmt
```

Validate:

```bash
terraform validate
```

Generate plan:

```bash
terraform plan
```

Apply:

```bash
terraform apply
```

## 8. Verify Development Environment

```bash
terraform output
```

Expected configuration:

| Setting | Development |
|---|---|
| Resource Group | rg-website-dev |
| Storage Account | stwebsitedev001 |
| Replication | LRS |
| Monitoring | Enabled |

## 9. Verify Production Environment

Plan production:

```bash
terraform plan -var="environment=prod"
```

Apply production:

```bash
terraform apply -var="environment=prod"
```

Expected configuration:

| Setting | Production |
|---|---|
| Resource Group | rg-website-prod |
| Storage Account | stwebsiteprod001 |
| Replication | GRS |
| Monitoring | Enabled |

**Important:** Changing the environment changes the Resource Group and Storage Account names. Terraform may propose destroying and recreating resources. Always inspect the plan before applying.

## 10. Test Monitoring Condition

Disable monitoring:

```bash
terraform plan -var="enable_monitoring=false"
```

Apply:

```bash
terraform apply -var="enable_monitoring=false"
```

The output becomes:

```text
monitoring_status = "Disabled"
```

Note that this demonstration changes a Terraform output value. It does not actually enable or disable an Azure Monitor service.

## 11. Clean Up

Review:

```bash
terraform plan -destroy
```

Destroy:

```bash
terraform destroy
```

Confirm the operation.

---

# 103. Step-03: Conditional Expressions in a Resource – Demo

## 1. Objective

In the previous lessons, we used conditional expressions inside Local Values.

Now we will understand how to use conditional expressions directly inside resource configuration.

This is useful when a resource's configuration depends on the environment or another input.

## 2. Real-World Scenario

Suppose you are deploying Azure infrastructure for two environments.

Development:
- Standard Storage Account.
- LRS replication.
- Development tags.

Production:
- Standard Storage Account.
- GRS replication.
- Production tags.

We want to use one Terraform resource configuration for both environments.

## 3. Create Project Structure

```text
terraform-conditional-resource/
│
├── main.tf
├── variables.tf
└── outputs.tf
```

## 4. Create variables.tf

```hcl
variable "environment" {
  description = "Deployment environment"
  type        = string
  default     = "dev"
}

variable "location" {
  description = "Azure location"
  type        = string
  default     = "Australia East"
}
```

## 5. Create main.tf

```hcl
terraform {
  required_version = ">= 1.0.0"

  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = ">= 4.0"
    }
  }
}

provider "azurerm" {
  features {}
}

resource "azurerm_resource_group" "rg" {
  name     = var.environment == "prod" ? "rg-prod-conditional" : "rg-dev-conditional"
  location = var.location

  tags = {
    Environment = var.environment == "prod" ? "Production" : "Development"
    ManagedBy   = "Terraform"
  }
}
```

### Explanation

Look at this expression:

```hcl
name = var.environment == "prod" ? "rg-prod-conditional" : "rg-dev-conditional"
```

Terraform checks the environment.

If the environment is `prod`, it creates:

```text
rg-prod-conditional
```

Otherwise, it creates:

```text
rg-dev-conditional
```

The same condition is used to select the Environment tag.

## 6. Create outputs.tf

```hcl
output "resource_group_name" {
  value = azurerm_resource_group.rg.name
}

output "resource_group_location" {
  value = azurerm_resource_group.rg.location
}

output "resource_group_tags" {
  value = azurerm_resource_group.rg.tags
}
```

## 7. Execute Terraform Commands

Initialize:

```bash
terraform init
```

Format:

```bash
terraform fmt
```

Validate:

```bash
terraform validate
```

Plan for Development:

```bash
terraform plan
```

Apply:

```bash
terraform apply
```

Verify:

```bash
terraform output
```

## 8. Deploy Production Environment

Generate production plan:

```bash
terraform plan -var="environment=prod"
```

Apply:

```bash
terraform apply -var="environment=prod"
```

Terraform will evaluate the condition and select the production Resource Group name.

**Important:** If you already deployed development using the same state, switching to production changes the Resource Group name. Terraform will normally plan a replacement, not create an independent production environment alongside development.

For separate development and production infrastructure, use separate root configurations, workspaces, or another state-management strategy appropriate for your project.

## 9. Conditional Expression with Resource Arguments

You can use conditions in many resource arguments.

Example:

```hcl
account_replication_type = var.environment == "prod" ? "GRS" : "LRS"
```

Example for VM size:

```hcl
size = var.environment == "prod" ? "Standard_D2s_v5" : "Standard_B2s"
```

Example for a Boolean setting:

```hcl
public_network_access_enabled = var.environment == "dev" ? true : false
```

Example for tags:

```hcl
tags = {
  Environment = var.environment
  Criticality = var.environment == "prod" ? "High" : "Low"
}
```

The selected values must be valid for the resource arguments in which they are used.

---

# Important Concept: Conditional Expression vs count

These concepts are different.

## Conditional Expression

Selects a value based on a condition.

Example:

```hcl
locals {
  vm_size = var.environment == "prod" ? "Standard_D2s_v5" : "Standard_B2s"
}
```

It selects the VM size.

## count

Controls how many instances of a resource Terraform creates.

Example:

```hcl
resource "azurerm_resource_group" "example" {
  count    = var.environment == "prod" ? 2 : 1
  name     = "rg-example-${count.index}"
  location = "Australia East"
}
```

Here:
- If environment is prod, Terraform creates two Resource Groups.
- Otherwise, Terraform creates one.

**Remember:** A conditional expression selects a value. `count` controls the number of resource instances.

---

# Section 17 and 18 – Important Differences

| Concept | Purpose | Example |
|---|---|---|
| Input Variable | Accepts external input | `var.environment` |
| Local Value | Stores reusable expression | `local.resource_name` |
| Output Value | Exposes Terraform information | `output "vm_id"` |
| Conditional Expression | Selects a value based on a condition | `condition ? A : B` |
| count | Creates multiple instances | `count = 3` |
| for_each | Creates instances from a map or set | `for_each = var.environments` |

---

# Common Errors and Troubleshooting

## 1. Error: Incorrect Local Reference

Incorrect:

```hcl
name = locals.resource_group_name
```

Correct:

```hcl
name = local.resource_group_name
```

The block is named `locals`, but references use the singular `local`.

## 2. Error: Undefined Local Value

Incorrect:

```hcl
locals {
  resource_name = local.project_name
}
```

If `project_name` is not declared in any valid local block or another available scope, Terraform will report an undeclared local value.

Correct:

```hcl
locals {
  project_name = "website"
  resource_name = "rg-${local.project_name}"
}
```

## 3. Error: Circular Local Reference

Incorrect:

```hcl
locals {
  name_a = local.name_b
  name_b = local.name_a
}
```

Both locals depend on each other.

Solution: Remove the circular dependency and define a value that can be calculated independently.

## 4. Error: Conditional Result Type Mismatch

Conditional expressions should return compatible types.

Incorrect:

```hcl
locals {
  result = var.environment == "prod" ? 100 : "development"
}
```

This mixes a number and a string.

Better:

```hcl
locals {
  result = var.environment == "prod" ? "100" : "development"
}
```

Both results are strings.

## 5. Error: Invalid Azure Storage Account Name

Incorrect:

```hcl
locals {
  storage_name = "st-website-dev"
}
```

Azure Storage Account names cannot contain hyphens.

Correct:

```hcl
locals {
  storage_name = "stwebsitedev001"
}
```

Remember to ensure the name is globally unique.

## 6. Error: Invalid Conditional Value for Azure Resource

Example:

```hcl
account_replication_type = var.environment == "prod" ? "XYZ" : "LRS"
```

`XYZ` is not a valid Storage Account replication type.

Use valid provider-supported values:

```hcl
account_replication_type = var.environment == "prod" ? "GRS" : "LRS"
```

## 7. Error: Unexpected Resource Replacement

Suppose the development Resource Group name is:

```text
rg-website-dev
```

You change the environment to production and Terraform calculates:

```text
rg-website-prod
```

Terraform may plan to replace the Resource Group because its name cannot be changed in place.

Always check:

```bash
terraform plan
```

before running:

```bash
terraform apply
```

---

# Terraform Section 17 & 18 – Interview Questions

## Section 17: Local Values

**Q1. What are Local Values in Terraform?**

Local Values are named expressions that can be reused throughout a Terraform module.

**Q2. Why do we use Local Values?**

To reduce duplication, improve readability, and reuse common expressions.

**Q3. How do you define Local Values?**

Using a `locals` block.

**Q4. How do you reference a local value?**

Using `local.local_name`.

**Q5. What is the difference between variable and locals?**

Variables receive input from users or automation. Locals define reusable expressions within the configuration.

**Q6. Can locals reference input variables?**

Yes. For example:

```hcl
locals {
  resource_name = "rg-${var.environment}"
}
```

**Q7. Can we override a local value using the CLI?**

No. You can override the input variables that the local expression depends on.

**Q8. Can we define multiple locals blocks?**

Yes. Terraform allows multiple `locals` blocks within a module.

**Q9. Are locals available across child and parent modules?**

No. Locals are module-scoped. Use outputs to expose values from a child module.

**Q10. Give a real-world example of locals.**

Defining common tags and resource naming conventions for multiple Azure resources.

## Section 18: Conditional Expressions

**Q11. What are Conditional Expressions?**

They select one of two values depending on whether a condition is true or false.

**Q12. What is the syntax of a Conditional Expression?**

```hcl
condition ? true_value : false_value
```

**Q13. Can we use Conditional Expressions with variables?**

Yes.

```hcl
var.environment == "prod" ? "GRS" : "LRS"
```

**Q14. Can we use conditional expressions inside resources?**

Yes. They can be used for resource arguments such as names, sizes, tags, and supported configuration settings.

**Q15. What is the difference between conditional expressions and count?**

Conditional expressions choose a value. `count` determines the number of resource instances.

**Q16. Can we use logical operators in conditions?**

Yes. Terraform supports `&&`, `||`, and `!`.

**Q17. What happens when a condition is true?**

Terraform selects the value before the colon.

**Q18. What happens when a condition is false?**

Terraform selects the value after the colon.

**Q19. Can we use conditional expressions inside locals?**

Yes. This is a common way to calculate environment-specific configuration.

**Q20. Can conditional expressions cause resource replacement?**

Yes. If the selected value changes an argument that requires replacement, Terraform can plan to destroy and recreate the resource.

---

# Real-World DevOps Scenarios

## Scenario 1: Development and Production Environments

Your company uses different VM sizes for development and production.

How would you implement this?

```hcl
locals {
  vm_size = var.environment == "prod" ? "Standard_D2s_v5" : "Standard_B2s"
}
```

Use:

```hcl
size = local.vm_size
```

## Scenario 2: Common Tags for All Resources

Your company wants every Azure resource to have the same tags.

How would you implement this?

```hcl
locals {
  common_tags = {
    Environment = var.environment
    Project     = "WebApplication"
    ManagedBy   = "Terraform"
  }
}
```

Use:

```hcl
tags = local.common_tags
```

## Scenario 3: Different Storage Replication

Production needs GRS, while Development needs LRS.

How would you implement this?

```hcl
locals {
  replication_type = var.environment == "prod" ? "GRS" : "LRS"
}
```

Use:

```hcl
account_replication_type = local.replication_type
```

## Scenario 4: Enable Public Access Only in Development

Your company wants to disable public network access for production Storage Accounts.

How would you implement this?

```hcl
public_network_access_enabled = var.environment == "dev" ? true : false
```

This is only an example of environment-dependent configuration. Actual network security should also use the appropriate firewall, private endpoint, and network access controls.

## Scenario 5: Common Resource Naming Convention

Your organization follows this naming format:

`resource-type-project-environment`

How would you implement it?

```hcl
locals {
  resource_group_name = "rg-${var.project_name}-${var.environment}"
  virtual_network_name = "vnet-${var.project_name}-${var.environment}"
}
```

---

# Hands-on Revision Checklist

## Section 17: Local Values

- [ ] Understand Local Values.
- [ ] Create a `locals` block.
- [ ] Define multiple Local Values.
- [ ] Reference locals using `local.name`.
- [ ] Use input variables inside locals.
- [ ] Create resource naming conventions.
- [ ] Define common tags.
- [ ] Use locals inside Azure Resource Group.
- [ ] Use locals inside Azure Storage Account.
- [ ] Verify outputs after deployment.

## Section 18: Conditional Expressions

- [ ] Understand conditional expression syntax.
- [ ] Use conditions with strings.
- [ ] Use conditions with numbers.
- [ ] Use conditions with Boolean values.
- [ ] Use `&&` and `||`.
- [ ] Use conditions inside locals.
- [ ] Use conditions directly inside resources.
- [ ] Select VM size based on environment.
- [ ] Select Storage Account replication based on environment.
- [ ] Review resource replacement in Terraform plans.
- [ ] Execute and clean up the Azure practical.

---

# Final Summary

| Lesson | Topic | Main Learning |
|---|---|---|
| 99 | Local Values Introduction | Understanding reusable expressions |
| 100 | Create Local Values Configuration | Using locals with Azure resources |
| 101 | Conditional Expressions Introduction | Understanding condition ? true : false |
| 102 | Execute and Verify Conditional Configs | Testing conditions with Terraform CLI |
| 103 | Conditional Expressions in a Resource | Selecting resource arguments dynamically |

## Most Important Commands

```bash
terraform init
```

```bash
terraform fmt
```

```bash
terraform validate
```

```bash
terraform plan
```

```bash
terraform apply
```

```bash
terraform output
```

```bash
terraform destroy
```

## Final Concepts to Remember

1. **Variables:** Accept input values.
2. **Locals:** Store reusable expressions.
3. **Outputs:** Display important Terraform values.
4. **Conditional Expressions:** Select values based on conditions.
5. **count:** Controls how many resource instances are created.
6. **for_each:** Creates resource instances using maps or sets.

**Section 17 and Section 18 completion target:** Create an Azure Resource Group and Storage Account using Local Values, then use Conditional Expressions to select different configurations for Development and Production environments.

Always review your Terraform plan before applying changes and clean up your lab resources after testing.