# Terraform Language Basics – Step 03

## 13. Step-01: Terraform Configuration Syntax

### 1. What is Terraform Configuration Language (HCL)?

Terraform uses **HashiCorp Configuration Language (HCL)** to define infrastructure.

HCL is a declarative language. We describe the infrastructure we want, and Terraform determines how to create or update it.

For example, if we want to create an Azure Resource Group, we define:

```hcl
resource "azurerm_resource_group" "demo" {
  name     = "rg-terraform-demo"
  location = "Australia East"
}
```

Terraform reads this configuration and creates the Resource Group through the Azure provider.

### 2. Terraform file extension

Terraform configuration files use the `.tf` extension.

Common files:

| File | Purpose |
|---|---|
| `main.tf` | Main infrastructure configuration |
| `provider.tf` | Provider configuration |
| `variables.tf` | Input variables |
| `outputs.tf` | Output values |
| `terraform.tfvars` | Variable values |
| `locals.tf` | Local values |
| `versions.tf` | Terraform and provider version requirements |

You can put all configurations in one `.tf` file, but separating them makes larger projects easier to manage.

### 3. Basic structure of HCL

Example:

```hcl
resource "azurerm_resource_group" "demo" {
  name     = "rg-terraform-demo"
  location = "Australia East"
}
```

Understand each part:

| Part | Meaning |
|---|---|
| `resource` | Defines an infrastructure resource |
| `azurerm_resource_group` | Resource type |
| `demo` | Local resource name |
| `{ }` | Contains resource configuration |
| `name` | Argument |
| `"rg-terraform-demo"` | Argument value |
| `location` | Argument |
| `"Australia East"` | Argument value |

**Important:** `demo` is a Terraform reference name. It is not the actual Azure Resource Group name.

### 4. Comments in Terraform

Comments help explain the configuration.

Single-line comment:

```hcl
# This is a comment
```

Another supported style:

```hcl
// This is also a comment
```

Multi-line comment:

```hcl
/*
This is a multi-line comment.
We are creating an Azure Resource Group.
*/
```

Terraform ignores comments when processing the configuration.

### 5. Terraform data types

Terraform supports several data types.

#### A. String

Stores text.

```hcl
variable "location" {
  type    = string
  default = "Australia East"
}
```

#### B. Number

Stores numeric values.

```hcl
variable "instance_count" {
  type    = number
  default = 2
}
```

#### C. Boolean

Stores `true` or `false`.

```hcl
variable "enable_monitoring" {
  type    = bool
  default = true
}
```

#### D. List

Stores multiple values in an ordered collection.

```hcl
variable "regions" {
  type    = list(string)
  default = ["Australia East", "Central India", "East US"]
}
```

Access an element:

```hcl
var.regions[0]
```

This returns `Australia East`.

#### E. Map

Stores key-value pairs.

```hcl
variable "environment_tags" {
  type = map(string)

  default = {
    Environment = "Development"
    Owner       = "DevOps"
  }
}
```

Access a value:

```hcl
var.environment_tags["Environment"]
```

#### F. Object

Stores multiple named attributes with specific types.

```hcl
variable "server" {
  type = object({
    name     = string
    location = string
    size     = number
  })

  default = {
    name     = "app-server"
    location = "Australia East"
    size     = 2
  }
}
```

#### G. Tuple

Stores multiple values that can have different types and fixed positions.

```hcl
variable "server_details" {
  type    = tuple([string, number, bool])
  default = ["app-server", 2, true]
}
```

### 6. Terraform expressions

An expression produces a value.

Example:

```hcl
variable "environment" {
  type    = string
  default = "dev"
}

resource "azurerm_resource_group" "demo" {
  name     = "rg-terraform-${var.environment}"
  location = "Australia East"
}
```

Terraform uses `${}` for string interpolation.

The resulting Resource Group name will be:

```text
rg-terraform-dev
```

You can also use expressions directly:

```hcl
variable "instance_count" {
  type    = number
  default = 2
}

output "total_servers" {
  value = var.instance_count * 2
}
```

Expected output:

```text
4
```

### 7. Terraform references

Terraform references allow one configuration block to use information from another.

Example:

```hcl
resource "azurerm_resource_group" "demo" {
  name     = "rg-terraform-demo"
  location = "Australia East"
}

resource "azurerm_storage_account" "demo" {
  name                     = "prinsstorage12345"
  resource_group_name      = azurerm_resource_group.demo.name
  location                 = azurerm_resource_group.demo.location
  account_tier             = "Standard"
  account_replication_type = "LRS"
}
```

Here:

```hcl
azurerm_resource_group.demo.name
```

References the Resource Group's name.

Terraform understands that the Storage Account depends on the Resource Group and creates them in the correct order.

Note: Azure Storage Account names must be globally unique, lowercase, and between 3 and 24 characters. Replace the example name if it is already taken.

---

## 14. Step-02: Terraform Arguments, Meta-Arguments and Attributes

These three concepts are important when writing Terraform configurations.

### 1. What are arguments?

Arguments are the configuration values that we provide inside a Terraform block.

Example:

```hcl
resource "azurerm_resource_group" "demo" {
  name     = "rg-terraform-demo"
  location = "Australia East"
}
```

Here:

- `name` is an argument.
- `location` is an argument.
- We provide their values.

**Simple definition:** Arguments are values that we provide to configure a resource or block.

### 2. What are attributes?

Attributes are values exposed by a resource or data source.

For example:

```hcl
resource "azurerm_resource_group" "demo" {
  name     = "rg-terraform-demo"
  location = "Australia East"
}

output "resource_group_id" {
  value = azurerm_resource_group.demo.id
}
```

Here:

```hcl
azurerm_resource_group.demo.id
```

is an exported resource attribute.

Terraform obtains the ID after creating or identifying the Resource Group.

Other commonly available Azure Resource Group attributes include:

- `id`
- `name`
- `location`
- `tags`

The exact attributes depend on the provider's resource schema.

**Simple definition:** Attributes are values that Terraform exposes from a resource or data source.

### 3. Arguments vs Attributes

| Arguments | Attributes |
|---|---|
| Values supplied in configuration | Values exposed by resources or data sources |
| Used to configure resources | Used to retrieve resource information |
| Example: `location` | Example: `id` |
| We generally provide them | Terraform/provider returns them |

Important: A resource argument can also be available as an attribute after the resource is created. The distinction is about how the value is used.

### 4. What are Meta-Arguments?

Meta-arguments are special Terraform arguments that control how Terraform manages resources.

They are not specific to only one Azure resource type. Terraform provides them for managing resource behavior.

Important meta-arguments:

1. `count`
2. `for_each`
3. `depends_on`
4. `provider`
5. `lifecycle`

### A. count

`count` creates multiple instances of the same resource.

Example:

```hcl
resource "azurerm_resource_group" "demo" {
  count    = 3
  name     = "rg-terraform-${count.index}"
  location = "Australia East"
}
```

This creates:

```text
rg-terraform-0
rg-terraform-1
rg-terraform-2
```

`count.index` starts from zero.

Use case:

You need to create three similar Resource Groups or VMs.

### B. for_each

`for_each` creates multiple resources using a map or set of strings.

Example:

```hcl
variable "resource_groups" {
  type = set(string)

  default = [
    "rg-dev",
    "rg-test",
    "rg-prod"
  ]
}

resource "azurerm_resource_group" "demo" {
  for_each = var.resource_groups

  name     = each.value
  location = "Australia East"
}
```

This creates three Resource Groups.

For a set of strings:

- `each.key` represents the set element.
- `each.value` represents the same set element.

For a map, `each.key` is the map key and `each.value` is its corresponding value.

### C. depends_on

`depends_on` defines an explicit dependency between resources.

Example:

```hcl
resource "azurerm_resource_group" "demo" {
  name     = "rg-terraform-demo"
  location = "Australia East"
}

resource "azurerm_storage_account" "demo" {
  name                     = "prinsstorage12345"
  resource_group_name      = azurerm_resource_group.demo.name
  location                 = azurerm_resource_group.demo.location
  account_tier             = "Standard"
  account_replication_type = "LRS"

  depends_on = [
    azurerm_resource_group.demo
  ]
}
```

Terraform already understands the dependency from the Resource Group references above. Therefore, this particular `depends_on` is redundant and is shown only to demonstrate the syntax.

Use explicit `depends_on` when a dependency exists but is not expressed through a direct resource reference.

### D. provider

The `provider` meta-argument selects which provider configuration manages a resource.

Example:

```hcl
provider "azurerm" {
  features {}
}

resource "azurerm_resource_group" "demo" {
  provider = azurerm

  name     = "rg-terraform-demo"
  location = "Australia East"
}
```

This is useful when working with multiple provider configurations, such as different Azure subscriptions.

### E. lifecycle

`lifecycle` controls how Terraform handles resource creation, updating, and destruction.

Important lifecycle settings:

#### create_before_destroy

Creates the replacement resource before destroying the existing one, when the provider and resource support that sequence.

```hcl
resource "azurerm_resource_group" "demo" {
  name     = "rg-terraform-demo"
  location = "Australia East"

  lifecycle {
    create_before_destroy = true
  }
}
```

#### prevent_destroy

Prevents Terraform from destroying a resource while this lifecycle rule remains in the configuration.

```hcl
resource "azurerm_resource_group" "demo" {
  name     = "rg-terraform-demo"
  location = "Australia East"

  lifecycle {
    prevent_destroy = true
  }
}
```

If you attempt to destroy this resource while the rule is active, Terraform will return an error.

Important: Removing the resource block or its lifecycle rule can remove this protection. It is not a replacement for backups or Azure resource locks.

#### ignore_changes

Tells Terraform to ignore changes to specified attributes when planning updates.

```hcl
resource "azurerm_resource_group" "demo" {
  name     = "rg-terraform-demo"
  location = "Australia East"

  tags = {
    Environment = "Dev"
  }

  lifecycle {
    ignore_changes = [
      tags
    ]
  }
}
```

Use case:

A separate team or process manages the tags, and you do not want Terraform to continually attempt to overwrite their changes.

### 5. Meta-Arguments quick comparison

| Meta-Argument | Purpose |
|---|---|
| `count` | Create multiple resource instances |
| `for_each` | Create instances from a map or set |
| `depends_on` | Define explicit dependencies |
| `provider` | Select provider configuration |
| `lifecycle` | Control resource lifecycle behavior |

---

## 15. Step-03: Understand Terraform Top-Level Blocks

Terraform configuration is built using blocks.

A block is a section of configuration that groups related settings.

### 1. What are top-level blocks?

Top-level blocks are the main configuration blocks that you write in Terraform files.

Important blocks:

1. `terraform`
2. `provider`
3. `resource`
4. `data`
5. `variable`
6. `output`
7. `locals`
8. `module`

Let's understand each one.

### A. terraform block

The `terraform` block defines Terraform settings and provider requirements.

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

Explanation:

- `required_version`: Defines compatible Terraform CLI versions.
- `required_providers`: Defines the providers required by the configuration.
- `source`: Identifies the provider's source.
- `version`: Defines the acceptable provider version range.

### B. provider block

A provider is a plugin that allows Terraform to communicate with a platform such as Azure, AWS, or Google Cloud.

Example:

```hcl
provider "azurerm" {
  features {}
}
```

This configures the Azure Resource Manager provider.

Terraform uses this provider to manage Azure infrastructure.

### C. resource block

The `resource` block defines infrastructure that Terraform should manage.

Example:

```hcl
resource "azurerm_resource_group" "demo" {
  name     = "rg-terraform-demo"
  location = "Australia East"
}
```

This creates an Azure Resource Group.

General syntax:

```hcl
resource "RESOURCE_TYPE" "LOCAL_NAME" {
  argument = value
}
```

### D. data block

The `data` block reads information about existing infrastructure without managing its creation.

Example:

```hcl
data "azurerm_resource_group" "existing" {
  name = "rg-dynamic-website"
}
```

This reads an existing Azure Resource Group.

You can use its attributes:

```hcl
output "existing_rg_location" {
  value = data.azurerm_resource_group.existing.location
}
```

**Resource vs Data Source:**

- `resource`: Creates and manages infrastructure.
- `data`: Reads information about existing infrastructure.

### E. variable block

The `variable` block defines input values.

Example:

```hcl
variable "resource_group_name" {
  description = "Name of the Azure Resource Group"
  type        = string
  default     = "rg-terraform-demo"
}

variable "location" {
  description = "Azure region"
  type        = string
  default     = "Australia East"
}
```

Use variables inside resources:

```hcl
resource "azurerm_resource_group" "demo" {
  name     = var.resource_group_name
  location = var.location
}
```

Benefits:

- Reuse configuration.
- Avoid hardcoding values.
- Easily change environments.
- Keep configuration manageable.

### F. output block

The `output` block displays useful values after Terraform runs.

Example:

```hcl
output "resource_group_name" {
  value = azurerm_resource_group.demo.name
}

output "resource_group_id" {
  value = azurerm_resource_group.demo.id
}
```

After applying, view outputs using:

```bash
terraform output
```

To display a specific output:

```bash
terraform output resource_group_id
```

### G. locals block

The `locals` block defines reusable expressions inside a Terraform configuration.

Example:

```hcl
locals {
  project_name = "trainee"
  environment  = "dev"
  common_name  = "${local.project_name}-${local.environment}"
}

resource "azurerm_resource_group" "demo" {
  name     = "rg-${local.common_name}"
  location = "Australia East"
}
```

Resulting Resource Group name:

```text
rg-trainee-dev
```

Difference:

- Variables are input values supplied from outside or through defaults.
- Locals are calculated or reusable values defined inside the configuration.

### H. module block

A module block allows you to reuse Terraform configurations.

Example:

```hcl
module "network" {
  source = "./modules/network"

  resource_group_name = "rg-network-demo"
  location            = "Australia East"
}
```

Here:

- `module`: Defines a module call.
- `network`: Local module name.
- `source`: Location of the module configuration.
- Remaining values: Inputs passed to the module.

A module is a collection of Terraform configuration files in a directory.

Typical structure:

```text
terraform-project/
│
├── main.tf
├── provider.tf
├── variables.tf
├── outputs.tf
│
└── modules/
    └── network/
        ├── main.tf
        ├── variables.tf
        └── outputs.tf
```

Modules help you reuse infrastructure configurations across development, testing, and production environments.

---

## 16. Practical Lab – Use Terraform Language Basics with Azure

Now let's combine the concepts in one practical example.

### Step 1: Create a project folder

```bash
mkdir terraform-language-lab && cd terraform-language-lab
```

### Step 2: Create provider.tf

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

provider "azurerm" {
  features {}
}
```

### Step 3: Create variables.tf

```hcl
variable "resource_group_name" {
  description = "Azure Resource Group name"
  type        = string
  default     = "rg-terraform-language-lab"
}

variable "location" {
  description = "Azure region"
  type        = string
  default     = "Australia East"
}

variable "environment" {
  description = "Deployment environment"
  type        = string
  default     = "Development"
}
```

### Step 4: Create locals.tf

```hcl
locals {
  common_tags = {
    Environment = var.environment
    ManagedBy   = "Terraform"
    Project     = "Language Lab"
  }
}
```

### Step 5: Create main.tf

```hcl
resource "azurerm_resource_group" "demo" {
  name     = var.resource_group_name
  location = var.location

  tags = local.common_tags
}
```

### Step 6: Create outputs.tf

```hcl
output "resource_group_name" {
  value = azurerm_resource_group.demo.name
}

output "resource_group_location" {
  value = azurerm_resource_group.demo.location
}

output "resource_group_id" {
  value = azurerm_resource_group.demo.id
}
```

### Step 7: Login to Azure

```bash
az login
```

Check the current subscription:

```bash
az account show --output table
```

If necessary, select your subscription:

```bash
az account set --subscription "Azure subscription 1"
```

### Step 8: Initialize Terraform

```bash
terraform init
```

This downloads the required Azure provider and initializes the working directory.

### Step 9: Format configuration

```bash
terraform fmt
```

### Step 10: Validate configuration

```bash
terraform validate
```

This checks whether the Terraform configuration is syntactically valid and internally consistent.

### Step 11: Review the execution plan

```bash
terraform plan
```

Terraform shows what it intends to create, change, or destroy.

### Step 12: Apply configuration

```bash
terraform apply
```

Review the plan and enter `yes` when prompted.

### Step 13: Check outputs

```bash
terraform output
```

### Step 14: Verify in Azure

```bash
az group show --name rg-terraform-language-lab --output table
```

### Step 15: Destroy lab resources

Only when you have finished the lab:

```bash
terraform destroy
```

Review the proposed changes and enter `yes` when prompted.

---

## 17. Real-World Scenarios

### Scenario 1: You need to create 5 virtual machines.

Which meta-argument can help?

Answer: `count` or `for_each`.

Use `count` when the resources are similar and can be identified by their numeric index. Use `for_each` when you want stable, meaningful keys for individual instances.

### Scenario 2: You already have an Azure Virtual Network and want to read its details.

Which block should you use?

Answer: `data`.

It reads existing infrastructure without creating a new Virtual Network.

### Scenario 3: You want to use the same Azure location in multiple resources.

What should you use?

Answer: A variable or local value.

### Scenario 4: You want to display the Resource Group ID after deployment.

Which block should you use?

Answer: `output`.

### Scenario 5: You want to stop Terraform from destroying an important resource.

Which lifecycle setting should you use?

Answer: `prevent_destroy`.

Remember: This protection is not a substitute for backups or Azure resource locks.

### Scenario 6: Your Storage Account must be created after a Resource Group.

What should you use?

Answer: Terraform's implicit dependency through resource references. Use `depends_on` only when a dependency cannot be expressed through those references.

---

## 18. Interview Questions and Answers

### Q1. What is HCL?

HCL stands for HashiCorp Configuration Language. Terraform uses it to define infrastructure configurations.

### Q2. What is the difference between a resource and a data source?

A resource creates and manages infrastructure. A data source reads information about existing infrastructure.

### Q3. What is the difference between arguments and attributes?

Arguments are values supplied in a configuration. Attributes are values exposed by resources or data sources.

### Q4. What are Terraform meta-arguments?

Meta-arguments control resource behavior. Examples include `count`, `for_each`, `depends_on`, `provider`, and `lifecycle`.

### Q5. What is the difference between count and for_each?

`count` creates resources using numeric indexes. `for_each` creates resources using map keys or set elements.

### Q6. What is the purpose of the locals block?

It defines reusable local values and expressions inside Terraform configuration.

### Q7. What is the purpose of the output block?

It displays important information from Terraform resources, such as resource IDs, names, and endpoints.

### Q8. What is the purpose of the provider block?

It configures the provider that communicates with cloud platforms or other services.

### Q9. What is a Terraform module?

A module is a reusable collection of Terraform configuration files. It helps organize and reuse infrastructure code.

### Q10. What is the difference between variables and locals?

Variables receive input values. Locals define reusable values or expressions inside the configuration.

---

## 19. Quick Revision

| Concept | Meaning |
|---|---|
| HCL | Terraform configuration language |
| `.tf` | Terraform configuration file extension |
| Argument | Value supplied in a block |
| Attribute | Value exposed by a resource or data source |
| Meta-argument | Controls resource behavior |
| `terraform` block | Terraform and provider requirements |
| `provider` block | Configures a provider |
| `resource` block | Creates and manages infrastructure |
| `data` block | Reads existing infrastructure |
| `variable` block | Defines input values |
| `output` block | Displays useful values |
| `locals` block | Defines reusable local values |
| `module` block | Reuses Terraform configurations |

---

## 20. Practice Checklist

- [ ] Understand Terraform HCL syntax.
- [ ] Understand strings, numbers, booleans, lists, maps, objects, and tuples.
- [ ] Understand Terraform references.
- [ ] Understand arguments and attributes.
- [ ] Practice `count` and `for_each`.
- [ ] Understand `depends_on`.
- [ ] Practice lifecycle settings.
- [ ] Understand all eight top-level block types.
- [ ] Create an Azure Resource Group using variables and locals.
- [ ] Display Resource Group details using outputs.
- [ ] Verify the deployment in Azure Portal or Azure CLI.
- [ ] Clean up the lab using `terraform destroy`.

**Next recommended topic:** Terraform Variables, Data Types, Input Validation, and Variable Precedence.