

# Terraform Complete Notes – Sections 15 to 23

## Table of Contents

1. Section 15 – Terraform Input Variables
2. Section 16 – Terraform Output Values
3. Section 17 – Terraform Local Values
4. Section 18 – Terraform Conditional Expressions
5. Section 19 – Terraform Data Sources
6. Section 20 – Remote State Storage and State Locking with Azure Storage
7. Section 21 – Remote State Data Source with Two Terraform Projects
8. Section 22 – Terraform State Commands
9. Section 23 – Terraform Apply Refresh-Only Command
10. Important Terraform Commands
11. Interview Questions and Answers
12. Practical Revision Checklist

---

# Section 15: Terraform Input Variables

## 1. Introduction to Terraform Input Variables

### What are input variables?

Terraform input variables allow us to pass dynamic values into Terraform configurations instead of hardcoding values directly inside `.tf` files.

They help make Terraform configurations:

- Reusable
- Flexible
- Maintainable
- Easy to configure for different environments
- Easier to manage across development, staging, and production

### Without input variables

```hcl
resource "azurerm_resource_group" "example" {
  name     = "rg-development"
  location = "Australia East"
}
```

Here, the resource group name and location are hardcoded.

If we want to create another resource group for production, we need to modify the configuration.

### With input variables

**variables.tf**

```hcl
variable "resource_group_name" {
  description = "Name of the Azure Resource Group"
  type        = string
  default     = "rg-development"
}

variable "location" {
  description = "Azure region"
  type        = string
  default     = "Australia East"
}
```

**main.tf**

```hcl
resource "azurerm_resource_group" "example" {
  name     = var.resource_group_name
  location = var.location
}
```

**Explanation:**

- `variable` defines an input variable.
- `resource_group_name` is the variable name.
- `description` explains the variable.
- `type` defines the expected data type.
- `default` defines the value used when no other value is provided.
- `var.resource_group_name` accesses the variable value.

### Important syntax

```hcl
var.variable_name
```

For example:

```hcl
name = var.resource_group_name
```

## 2. Define Terraform Input Variables

Input variables are generally defined in a separate file named `variables.tf`.

Example:

```hcl
variable "environment" {
  description = "Deployment environment"
  type        = string
  default     = "dev"
}

variable "instance_count" {
  description = "Number of virtual machines"
  type        = number
  default     = 2
}

variable "enable_monitoring" {
  description = "Enable monitoring"
  type        = bool
  default     = true
}
```

Use these variables in `main.tf`:

```hcl
resource "azurerm_resource_group" "example" {
  name     = "rg-${var.environment}"
  location = "Australia East"
}
```

### Common variable data types

| Type | Description | Example |
|---|---|---|
| string | Text value | `"Australia East"` |
| number | Numeric value | `2` |
| bool | Boolean value | `true` |
| list | Ordered collection | `["dev", "prod"]` |
| map | Key-value collection | `{ env = "dev" }` |
| set | Unique collection | `toset(["dev", "prod"])` |
| object | Structured attributes | `{ name = "app", size = 2 }` |
| tuple | Ordered values with potentially different types | `["app", 2, true]` |

## 3. Terraform Input Variable Basics Demo

Create this directory:

```text
terraform-input-variables/
├── main.tf
├── variables.tf
└── outputs.tf
```

**variables.tf**

```hcl
variable "resource_group_name" {
  type    = string
  default = "rg-variable-demo"
}

variable "location" {
  type    = string
  default = "Australia East"
}
```

**main.tf**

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

resource "azurerm_resource_group" "example" {
  name     = var.resource_group_name
  location = var.location
}
```

**outputs.tf**

```hcl
output "resource_group_name" {
  value = azurerm_resource_group.example.name
}
```

Execute:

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

To remove the resource:

```bash
terraform destroy
```

## 4. Assign Variables When Prompted

If a variable does not have a default value, Terraform asks for it interactively.

**variables.tf**

```hcl
variable "resource_group_name" {
  description = "Enter the resource group name"
  type        = string
}
```

When executing:

```bash
terraform plan
```

Terraform prompts:

```text
var.resource_group_name
  Enter the resource group name:
```

Enter:

```text
rg-prompt-demo
```

Terraform uses that value during planning.

**Important:** If a variable has no default and no value is supplied, Terraform may prompt for it in an interactive terminal. In automated pipelines, provide the value explicitly.

## 5. CLI Argument – `-var`

We can pass variable values directly through the Terraform command line.

Example:

```bash
terraform plan -var="resource_group_name=rg-cli-demo"
```

For multiple variables:

```bash
terraform plan -var="resource_group_name=rg-cli-demo" -var="location=Australia East"
```

Apply:

```bash
terraform apply -var="resource_group_name=rg-cli-demo" -var="location=Australia East"
```

### Advantages

- Useful for temporary values.
- Useful for testing.
- Avoids modifying `.tf` files.

### Disadvantages

- Long commands when many variables exist.
- Values can be visible in shell history or process information.
- Not ideal for managing large configurations.

Do not pass passwords or secrets directly through command-line arguments when a safer secret-management method is available.

## 6. Generate a Terraform Plan File with `-var`

Terraform supports saving a planned execution into a file.

Example:

```bash
terraform plan -var="resource_group_name=rg-plan-demo" -out=tfplan
```

This creates a saved plan named `tfplan`.

Apply the saved plan:

```bash
terraform apply tfplan
```

### Why use a plan file?

A plan file allows us to review the proposed changes before applying them.

Typical workflow:

```text
Terraform Configuration
        |
        v
terraform plan -out=tfplan
        |
        v
Review Plan
        |
        v
terraform apply tfplan
        |
        v
Azure Resources Created or Updated
```

**Security:** Saved plan files can contain sensitive values. Do not commit them to Git.

## 7. Override Variables with Environment Variables

Terraform supports environment variables using the prefix `TF_VAR_`.

For example, a Terraform variable named `resource_group_name` can be assigned through:

```bash
export TF_VAR_resource_group_name="rg-environment-demo"
```

Now execute:

```bash
terraform plan
```

Terraform reads the environment variable automatically.

Another example:

```bash
export TF_VAR_location="Australia East"
```

For a Boolean variable:

```bash
export TF_VAR_enable_monitoring=true
```

Remove an environment variable:

```bash
unset TF_VAR_resource_group_name
```

### Use cases

- CI/CD pipelines
- GitHub Actions
- Azure DevOps pipelines
- Temporary environment-specific configuration

Environment variables are convenient, but they are not automatically a secure secret store. Protect pipeline variables and execution environments.

## 8. Override Variables with `terraform.tfvars`

Terraform automatically loads a file named:

- `terraform.tfvars`
- `terraform.tfvars.json`

Example project:

```text
terraform-project/
├── main.tf
├── variables.tf
└── terraform.tfvars
```

**variables.tf**

```hcl
variable "resource_group_name" {
  type = string
}

variable "location" {
  type = string
}
```

**terraform.tfvars**

```hcl
resource_group_name = "rg-tfvars-demo"
location             = "Australia East"
```

Execute:

```bash
terraform plan
```

Terraform automatically reads `terraform.tfvars`.

No need to pass `-var` for these values.

## 9. Use Any Filename with the `-var-file` Argument

We can create separate variable files for different environments.

```text
terraform-project/
├── main.tf
├── variables.tf
├── dev.tfvars
├── staging.tfvars
└── prod.tfvars
```

**dev.tfvars**

```hcl
resource_group_name = "rg-dev"
location             = "Australia East"
```

**prod.tfvars**

```hcl
resource_group_name = "rg-prod"
location             = "Australia East"
```

Execute development:

```bash
terraform plan -var-file="dev.tfvars"
```

Execute production:

```bash
terraform plan -var-file="prod.tfvars"
```

Apply production:

```bash
terraform apply -var-file="prod.tfvars"
```

### Why use separate files?

One Terraform configuration can be reused for multiple environments.

| Environment | Variable file |
|---|---|
| Development | `dev.tfvars` |
| Staging | `staging.tfvars` |
| Production | `prod.tfvars` |

## 10. Understand `.auto.tfvars`

Terraform automatically loads variable files ending with:

```text
.auto.tfvars
```

Example:

```text
dev.auto.tfvars
production.auto.tfvars
```

Terraform automatically loads these files without requiring `-var-file`.

Example:

**dev.auto.tfvars**

```hcl
resource_group_name = "rg-dev-auto"
location             = "Australia East"
```

Execute:

```bash
terraform plan
```

Terraform automatically reads the file.

### Difference between variable file types

| File | Automatically loaded? |
|---|---|
| `terraform.tfvars` | Yes |
| `terraform.tfvars.json` | Yes |
| `dev.tfvars` | No |
| `prod.tfvars` | No |
| `dev.auto.tfvars` | Yes |
| `production.auto.tfvars` | Yes |

## 11. Variable Precedence

What happens when the same variable has multiple values?

Terraform follows a precedence order.

From lower to higher priority:

1. Variable default value.
2. Environment variable (`TF_VAR_name`).
3. `terraform.tfvars` and `terraform.tfvars.json`.
4. Automatically loaded `*.auto.tfvars` files, in lexical order.
5. CLI `-var` and `-var-file` arguments, with later command-line assignments taking precedence.

Example:

```hcl
variable "environment" {
  type    = string
  default = "dev"
}
```

`terraform.tfvars`:

```hcl
environment = "staging"
```

Command:

```bash
terraform plan -var="environment=production"
```

The final value is:

```text
production
```

## 12. List Variables

A list is an ordered collection of values.

Example:

```hcl
variable "allowed_locations" {
  description = "Allowed Azure regions"
  type        = list(string)
  default     = ["Australia East", "Central India", "East US"]
}
```

Access individual values:

```hcl
var.allowed_locations[0]
```

Result:

```text
Australia East
```

Access another item:

```hcl
var.allowed_locations[1]
```

Result:

```text
Central India
```

### Create a list variable

**variables.tf**

```hcl
variable "environment_names" {
  type    = list(string)
  default = ["dev", "staging", "prod"]
}
```

**main.tf**

```hcl
output "first_environment" {
  value = var.environment_names[0]
}

output "all_environments" {
  value = var.environment_names
}
```

Run:

```bash
terraform plan
```

### List with a resource using `count`

```hcl
variable "resource_group_names" {
  type    = list(string)
  default = ["rg-dev", "rg-stage", "rg-prod"]
}

resource "azurerm_resource_group" "example" {
  count    = length(var.resource_group_names)
  name     = var.resource_group_names[count.index]
  location = "Australia East"
}
```

Here:

- `length()` returns the number of list items.
- `count` creates multiple resource instances.
- `count.index` represents the current index.

## 13. Create and Verify a List Variable

Example:

```hcl
variable "vm_names" {
  description = "Virtual machine names"
  type        = list(string)
  default     = ["vm-dev", "vm-test", "vm-prod"]
}
```

Output:

```hcl
output "vm_names" {
  value = var.vm_names
}
```

Execute:

```bash
terraform plan
```

After applying the configuration, check:

```bash
terraform output vm_names
```

Remove resources when finished:

```bash
terraform destroy
```

## 14. Map Variables

A map stores values using key-value pairs.

Example:

```hcl
variable "resource_group_locations" {
  type = map(string)

  default = {
    dev  = "Australia East"
    test = "Central India"
    prod = "East US"
  }
}
```

Access values:

```hcl
var.resource_group_locations["dev"]
```

Result:

```text
Australia East
```

Another example:

```hcl
output "production_location" {
  value = var.resource_group_locations["prod"]
}
```

### Difference between list and map

| List | Map |
|---|---|
| Uses numeric indexes | Uses named keys |
| Ordered collection | Key-value collection |
| `list[0]` | `map["dev"]` |
| Useful for sequences | Useful for named configurations |

## 15. Terraform `lookup()` Function

The `lookup()` function retrieves a value from a map using a key.

Syntax:

```hcl
lookup(map, key, default)
```

Example:

```hcl
variable "environment_locations" {
  type = map(string)

  default = {
    dev  = "Australia East"
    prod = "Central India"
  }
}
```

Use:

```hcl
output "dev_location" {
  value = lookup(var.environment_locations, "dev", "East US")
}
```

Result:

```text
Australia East
```

If the key does not exist, Terraform returns the default value:

```hcl
output "test_location" {
  value = lookup(var.environment_locations, "test", "East US")
}
```

Result:

```text
East US
```

**Important:** The third argument is optional in some Terraform versions and expressions, but providing a fallback is useful when a missing key is acceptable.

## 16. Create Map Variables, Verify and Clean Up

**variables.tf**

```hcl
variable "environment_config" {
  type = map(string)

  default = {
    dev  = "rg-development"
    test = "rg-testing"
    prod = "rg-production"
  }
}
```

**main.tf**

```hcl
output "development_resource_group" {
  value = var.environment_config["dev"]
}

output "production_resource_group" {
  value = lookup(var.environment_config, "prod", "rg-default")
}
```

Commands:

```bash
terraform init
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

## 17. Terraform Functions – `length`, `substring`, `lower`, `upper`, `contains`

Terraform provides built-in functions for manipulating values.

### A. `length()`

Returns the number of characters or elements.

```hcl
length("Terraform")
```

Result:

```text
9
```

For a list:

```hcl
length(["dev", "test", "prod"])
```

Result:

```text
3
```

### B. `substring()`

Extracts a portion of a string.

Syntax:

```hcl
substring(string, offset, length)
```

Example:

```hcl
substring("Terraform", 0, 4)
```

Result:

```text
Terr
```

Another example:

```hcl
substring("Australia", 0, 4)
```

Result:

```text
Aust
```

### C. `lower()`

Converts text into lowercase.

```hcl
lower("TERRAFORM")
```

Result:

```text
terraform
```

### D. `upper()`

Converts text into uppercase.

```hcl
upper("terraform")
```

Result:

```text
TERRAFORM
```

### E. `contains()`

Checks whether a list or set contains a specific value.

```hcl
contains(["dev", "test", "prod"], "prod")
```

Result:

```text
true
```

Example:

```hcl
contains(["dev", "test", "prod"], "uat")
```

Result:

```text
false
```

### Practical example

```hcl
variable "environment" {
  type    = string
  default = "PRODUCTION"
}

locals {
  environment_lower = lower(var.environment)
}

output "environment_name" {
  value = local.environment_lower
}
```

## 18. Variable Validation Rules with OR and `contains()`

Variable validation allows us to check whether an input value meets defined conditions.

Example:

```hcl
variable "environment" {
  description = "Deployment environment"
  type        = string

  validation {
    condition     = contains(["dev", "test", "prod"], var.environment)
    error_message = "Environment must be dev, test, or prod."
  }
}
```

Now only these values are accepted:

```text
dev
test
prod
```

Invalid example:

```bash
terraform plan -var="environment=uat"
```

Terraform displays a validation error.

### Using OR condition

The logical OR operator is:

```text
||
```

Example:

```hcl
variable "location" {
  type = string

  validation {
    condition     = var.location == "Australia East" || var.location == "Central India"
    error_message = "Only Australia East or Central India is allowed."
  }
}
```

The value is valid if either condition is true.

### OR versus AND

| Operator | Meaning |
|---|---|
| `||` | OR – at least one condition must be true |
| `&&` | AND – all conditions must be true |
| `!` | NOT – reverses Boolean result |

## 19. Variable Validation with `regex()` and `can()`

### What is a regular expression?

A regular expression (regex) is a pattern used to validate text.

For example, we can validate:

- Resource naming patterns
- Environment names
- Usernames
- Identifiers

### Example using `can()`

```hcl
variable "resource_name" {
  type = string

  validation {
    condition     = can(regex("^[a-z][a-z0-9-]{2,20}$", var.resource_name))
    error_message = "Name must start with a lowercase letter and contain only lowercase letters, numbers, and hyphens."
  }
}
```

### Explanation

Pattern:

```text
^[a-z][a-z0-9-]{2,20}$
```

| Regex | Meaning |
|---|---|
| `^` | Start of string |
| `[a-z]` | First character must be lowercase |
| `[a-z0-9-]` | Lowercase letters, digits, or hyphen |
| `{2,20}` | Between 2 and 20 additional characters |
| `$` | End of string |

`regex()` evaluates the pattern.

`can()` returns `true` if the expression can be evaluated without an error.

This makes it useful for validation.

## 20. Sensitive Variables – Introduction

Some variables contain confidential information.

Examples:

- Passwords
- API keys
- Database credentials
- Access tokens

Terraform supports:

```hcl
sensitive = true
```

Example:

```hcl
variable "admin_password" {
  description = "Administrator password"
  type        = string
  sensitive   = true
}
```

Terraform hides the value in many normal CLI displays.

**Important:** Sensitive does not mean encrypted everywhere. The value may still be stored in Terraform state and plan files.

Never commit state files or secret-containing plan files to Git.

## 21. Define Sensitive, Boolean and Number Variables

Example:

```hcl
variable "admin_password" {
  type      = string
  sensitive = true
}

variable "enable_backup" {
  type    = bool
  default = true
}

variable "storage_size" {
  type    = number
  default = 32
}
```

Use them:

```hcl
resource "example_resource" "demo" {
  # Example placeholder: use a real provider resource in practice.
}
```

A practical Azure resource example:

```hcl
resource "azurerm_mysql_flexible_server" "example" {
  name                = "mysql-demo-server-12345"
  resource_group_name = "rg-mysql-demo"
  location            = "Australia East"

  administrator_login    = "mysqladmin"
  administrator_password = var.admin_password

  sku_name = "B_Standard_B1ms"
  version  = "8.0.21"

  storage {
    size_gb = var.storage_size
  }

  backup_retention_days = var.enable_backup ? 7 : 1
}
```

The server name must be globally unique and the resource group must exist or be created by the configuration.

The `enable_backup` example controls the backup retention setting. Confirm supported minimums and SKU requirements for the Azure provider version and service configuration you use.

## 22. Create Azure MySQL Server Resources

Azure Database for MySQL Flexible Server is a managed database service.

Terraform can provision the server.

Example:

```hcl
resource "azurerm_resource_group" "mysql" {
  name     = "rg-mysql-demo"
  location = "Australia East"
}
```

MySQL server:

```hcl
resource "azurerm_mysql_flexible_server" "mysql" {
  name                = "mysql-demo-unique-12345"
  resource_group_name = azurerm_resource_group.mysql.name
  location            = azurerm_resource_group.mysql.location

  administrator_login    = "mysqladmin"
  administrator_password = var.admin_password

  sku_name = "B_Standard_B1ms"
  version  = "8.0.21"

  storage {
    size_gb = 20
  }

  backup_retention_days = 7
}
```

**variables.tf**

```hcl
variable "admin_password" {
  type      = string
  sensitive = true
}
```

Supply the password using a secure environment variable:

```bash
export TF_VAR_admin_password="ReplaceWithYourSecurePassword"
```

Initialize:

```bash
terraform init
```

Validate:

```bash
terraform validate
```

Plan:

```bash
terraform plan
```

Apply:

```bash
terraform apply
```

**Production note:** Use private networking, private DNS, restricted access, secure secret storage, and an appropriate SKU. The simplified example above does not configure private networking.

## 23. Create Azure MySQL Database, Test and Clean Up

Create a database inside the MySQL server:

```hcl
resource "azurerm_mysql_flexible_database" "database" {
  name                = "trainee_db"
  resource_group_name = azurerm_resource_group.mysql.name
  server_name         = azurerm_mysql_flexible_server.mysql.name
  charset             = "utf8mb4"
  collation           = "utf8mb4_unicode_ci"
}
```

Output:

```hcl
output "mysql_server_name" {
  value = azurerm_mysql_flexible_server.mysql.name
}

output "mysql_database_name" {
  value = azurerm_mysql_flexible_database.database.name
}
```

Run:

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

Check output:

```bash
terraform output
```

Clean up:

```bash
terraform destroy
```

**Important:** Destroying the server can remove its database and data. Back up important data before cleanup.

## 24. Structural Type – Object Introduction

An object is a structured value containing named attributes.

Example:

```hcl
variable "vm_configuration" {
  type = object({
    name          = string
    size          = string
    disk_size     = number
    enable_backup = bool
  })

  default = {
    name          = "vm-demo"
    size          = "Standard_B2s"
    disk_size     = 64
    enable_backup = true
  }
}
```

Access values:

```hcl
var.vm_configuration.name
```

```hcl
var.vm_configuration.size
```

```hcl
var.vm_configuration.disk_size
```

### Why use object variables?

Instead of creating many separate variables, we can group related configuration values into one structured variable.

## 25. Create Terraform Configurations for an Object

Example:

```hcl
variable "vm_configuration" {
  type = object({
    name      = string
    location  = string
    vm_size   = string
    disk_size = number
  })
}
```

**terraform.tfvars**

```hcl
vm_configuration = {
  name      = "vm-dev-01"
  location  = "Australia East"
  vm_size   = "Standard_B2s"
  disk_size = 64
}
```

Output:

```hcl
output "vm_name" {
  value = var.vm_configuration.name
}

output "vm_size" {
  value = var.vm_configuration.vm_size
}
```

Execute:

```bash
terraform plan
```

## 26. Execute Terraform Commands, Verify and Clean Up Object

Check formatting:

```bash
terraform fmt
```

Validate configuration:

```bash
terraform validate
```

Review plan:

```bash
terraform plan
```

Apply:

```bash
terraform apply
```

View outputs:

```bash
terraform output
```

Clean up:

```bash
terraform destroy
```

## 27. Tuple Variables

A tuple is an ordered collection that can contain different data types.

Example:

```hcl
variable "server_details" {
  type = tuple([string, number, bool])

  default = ["server01", 64, true]
}
```

Access tuple elements:

```hcl
var.server_details[0]
```

Result:

```text
server01
```

```hcl
var.server_details[1]
```

Result:

```text
64
```

```hcl
var.server_details[2]
```

Result:

```text
true
```

### Difference between list and tuple

| List | Tuple |
|---|---|
| Usually contains elements of one common type | Can contain different types |
| `list(string)` | `tuple([string, number, bool])` |
| Flexible collection size | Type constraint defines element positions and types |

## 28. Run Terraform Plan and Verify Tuple Values

**variables.tf**

```hcl
variable "server_details" {
  type = tuple([string, number, bool])
}
```

**terraform.tfvars**

```hcl
server_details = ["server01", 64, true]
```

**outputs.tf**

```hcl
output "server_name" {
  value = var.server_details[0]
}

output "disk_size" {
  value = var.server_details[1]
}

output "enable_backup" {
  value = var.server_details[2]
}
```

Execute:

```bash
terraform plan
```

After apply:

```bash
terraform apply
```

Check:

```bash
terraform output
```

## 29. Set Variables – Introduction

A set is a collection of unique values.

Example:

```hcl
variable "allowed_environments" {
  type = set(string)

  default = ["dev", "test", "prod", "dev"]
}
```

Terraform removes duplicates when converting to a set.

Conceptual result:

```text
dev
test
prod
```

### Important properties

- Duplicate values are removed.
- Set ordering is not guaranteed.
- Set values must be unique.
- Sets are useful when order is not important.

## 30. Review Terraform Configurations for Set

Example:

```hcl
variable "allowed_regions" {
  type = set(string)

  default = [
    "Australia East",
    "Central India",
    "East US"
  ]
}
```

Use:

```hcl
output "allowed_regions" {
  value = var.allowed_regions
}
```

Convert a list to a set:

```hcl
toset(["dev", "test", "prod", "dev"])
```

## 31. Execute Terraform Commands, Verify and Clean Up Set

Execute:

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

Check:

```bash
terraform output
```

Clean up:

```bash
terraform destroy
```

---

# Section 16: Terraform Output Values

## 1. Introduction to Output Values

Terraform output values display useful information after Terraform creates or manages resources.

Examples:

- Resource group name
- Virtual machine public IP
- Virtual network ID
- Storage account name
- Database server hostname
- Application URL

Output values are useful for:

- Displaying deployment results
- Passing information between Terraform configurations
- Integrating Terraform with scripts and automation
- Exposing selected resource attributes to users

## 2. Basic Output Syntax

```hcl
output "output_name" {
  description = "Description of output"
  value       = expression
}
```

Example:

```hcl
resource "azurerm_resource_group" "example" {
  name     = "rg-output-demo"
  location = "Australia East"
}

output "resource_group_name" {
  description = "Created resource group name"
  value       = azurerm_resource_group.example.name
}
```

Here:

- `output` declares an output block.
- `resource_group_name` is the output name.
- `value` defines the value to display.

## 3. Create Basic Output Values

Example:

```hcl
resource "azurerm_resource_group" "example" {
  name     = "rg-output-demo"
  location = "Australia East"
}

output "rg_name" {
  value = azurerm_resource_group.example.name
}

output "rg_location" {
  value = azurerm_resource_group.example.location
}

output "rg_id" {
  value = azurerm_resource_group.example.id
}
```

## 4. Execute Commands and Learn `terraform output`

Initialize:

```bash
terraform init
```

Plan:

```bash
terraform plan
```

Apply:

```bash
terraform apply
```

View all outputs:

```bash
terraform output
```

View one output:

```bash
terraform output rg_name
```

Display JSON:

```bash
terraform output -json
```

Display raw output:

```bash
terraform output -raw rg_name
```

**Important:** Output values are available after they have been recorded in state. A sensitive output is not automatically safe to print with `-json` or `-raw`.

## 5. Sensitive Output Values and `terraform output -json`

Sensitive outputs hide their value in normal Terraform output displays.

Example:

```hcl
output "database_password" {
  value     = var.admin_password
  sensitive = true
}
```

Normal output:

```bash
terraform output
```

Terraform masks sensitive values in its normal display.

However:

```bash
terraform output -json
```

can reveal sensitive output values.

**Security rule:** Treat Terraform state and JSON output as confidential data.

## 6. Output Values with `count` and Splat Expression

The `count` meta-argument creates multiple resource instances.

Example:

```hcl
variable "resource_group_names" {
  type    = list(string)
  default = ["rg-dev", "rg-test", "rg-prod"]
}

resource "azurerm_resource_group" "example" {
  count    = length(var.resource_group_names)
  name     = var.resource_group_names[count.index]
  location = "Australia East"
}
```

Output all names:

```hcl
output "resource_group_names" {
  value = azurerm_resource_group.example[*].name
}
```

The `[*]` syntax is called a splat expression.

It collects an attribute from all resource instances.

Output:

```text
[
  "rg-dev",
  "rg-test",
  "rg-prod"
]
```

Access one instance:

```hcl
output "first_resource_group" {
  value = azurerm_resource_group.example[0].name
}
```

## 7. Output Values with `for_each` and `for` Expression

Example:

```hcl
variable "resource_groups" {
  type = map(string)

  default = {
    dev  = "rg-dev"
    test = "rg-test"
    prod = "rg-prod"
  }
}

resource "azurerm_resource_group" "example" {
  for_each = var.resource_groups

  name     = each.value
  location = "Australia East"
}
```

Output:

```hcl
output "resource_group_names" {
  value = {
    for key, resource in azurerm_resource_group.example :
    key => resource.name
  }
}
```

Explanation:

- `for_each` creates one resource instance per map entry.
- `each.key` accesses the key.
- `each.value` accesses the value.
- The `for` expression creates a new map.

Example result:

```text
{
  dev  = "rg-dev"
  test = "rg-test"
  prod = "rg-prod"
}
```

## 8. Create List Outputs

Example:

```hcl
output "environment_list" {
  value = ["dev", "test", "prod"]
}
```

A list output can also be generated from resources:

```hcl
output "resource_group_ids" {
  value = [
    for resource in azurerm_resource_group.example :
    resource.id
  ]
}
```

The output returns the IDs of the resource instances.

## 9. Create Map Outputs and Use `keys()` and `values()`

Example:

```hcl
variable "environment_config" {
  type = map(string)

  default = {
    dev  = "Australia East"
    prod = "Central India"
  }
}
```

Output map:

```hcl
output "environment_config" {
  value = var.environment_config
}
```

Get keys:

```hcl
output "environment_names" {
  value = keys(var.environment_config)
}
```

Get values:

```hcl
output "environment_locations" {
  value = values(var.environment_config)
}
```

### Functions

| Function | Purpose |
|---|---|
| `keys(map)` | Returns map keys |
| `values(map)` | Returns map values |
| `length(value)` | Returns number of elements |
| `lookup(map, key, default)` | Retrieves a map value |

---

# Section 17: Terraform Local Values

## 1. Introduction to Local Values

Local values allow us to assign a name to an expression or calculated value inside Terraform.

They are useful when:

- The same expression is used multiple times.
- We want to simplify complex expressions.
- We need to combine strings.
- We want to centralize naming conventions.
- We need calculated values from input variables.

### Input variables versus local values

| Input variable | Local value |
|---|---|
| Receives input from outside | Calculated inside configuration |
| Declared using `variable` | Declared using `locals` |
| Accessed with `var.name` | Accessed with `local.name` |
| Can be supplied by user or pipeline | Defined by Terraform configuration author |

## 2. Create Local Values Terraform Configuration

Syntax:

```hcl
locals {
  local_name = expression
}
```

Example:

```hcl
variable "environment" {
  type    = string
  default = "dev"
}

variable "project_name" {
  type    = string
  default = "trainee"
}

locals {
  resource_group_name = "rg-${var.project_name}-${var.environment}"
  common_tags = {
    Environment = var.environment
    Project     = var.project_name
    ManagedBy   = "Terraform"
  }
}
```

Use locals:

```hcl
resource "azurerm_resource_group" "example" {
  name     = local.resource_group_name
  location = "Australia East"
  tags     = local.common_tags
}
```

Output:

```hcl
output "resource_group_name" {
  value = local.resource_group_name
}
```

### Important

Local values are not independently created Azure resources.

They are expressions evaluated by Terraform.

---

# Section 18: Terraform Conditional Expressions

## 1. Introduction to Conditional Expressions

Conditional expressions allow Terraform to choose a value based on a condition.

Syntax:

```hcl
condition ? true_value : false_value
```

Example:

```hcl
var.environment == "prod" ? "Production" : "Development"
```

If the condition is true, Terraform returns the first value.

Otherwise, it returns the second value.

## 2. Create Terraform Configuration with Conditional Expressions

**variables.tf**

```hcl
variable "environment" {
  type    = string
  default = "dev"
}
```

**main.tf**

```hcl
locals {
  vm_size = var.environment == "prod" ? "Standard_D4s_v5" : "Standard_B2s"
}
```

Output:

```hcl
output "selected_vm_size" {
  value = local.vm_size
}
```

If environment is `prod`:

```text
Standard_D4s_v5
```

If environment is `dev`:

```text
Standard_B2s
```

### Multiple conditions

```hcl
locals {
  vm_size = var.environment == "prod" ? "Standard_D4s_v5" : var.environment == "test" ? "Standard_D2s_v5" : "Standard_B2s"
}
```

For readability, complex conditions should be simplified with locals or separate validation rules.

## 3. Conditional Expression in an Azure Resource

```hcl
variable "enable_public_ip" {
  type    = bool
  default = false
}

locals {
  public_ip_allocation = var.enable_public_ip ? "Static" : "Dynamic"
}
```

The exact allowed allocation method depends on the Azure resource and API version. Use a supported value for the resource being configured.

### Conditional resource creation

A common pattern uses `count`:

```hcl
variable "create_public_ip" {
  type    = bool
  default = true
}

resource "azurerm_public_ip" "example" {
  count = var.create_public_ip ? 1 : 0

  name                = "pip-conditional-demo"
  location            = "Australia East"
  resource_group_name = "rg-conditional-demo"
  allocation_method   = "Static"
  sku                 = "Standard"
}
```

When `create_public_ip` is true, Terraform creates one instance.

When false, Terraform plans to remove the instance if it previously existed.

**Caution:** Changing a condition from true to false can destroy an existing resource. Review the plan before applying.

---

# Section 19: Terraform Data Sources

## 1. Introduction to Data Sources

A Terraform data source reads information about an existing resource.

A resource block generally manages the lifecycle of infrastructure.

A data block reads existing infrastructure without creating it.

### Resource versus data source

| Resource | Data source |
|---|---|
| Creates, updates, or deletes managed infrastructure | Reads existing information |
| Declared using `resource` | Declared using `data` |
| Managed in Terraform state | Read during planning or applying |
| Example: create resource group | Example: read existing resource group |

## 2. Data Source Syntax

```hcl
data "provider_resource_type" "local_name" {
  argument = value
}
```

Example:

```hcl
data "azurerm_resource_group" "existing" {
  name = "rg-existing"
}
```

Access its attributes:

```hcl
data.azurerm_resource_group.existing.location
```

## 3. Create Data Source for Resource Group

Suppose an Azure Resource Group already exists:

```text
Name: rg-existing
Location: Australia East
```

Terraform configuration:

```hcl
data "azurerm_resource_group" "existing" {
  name = "rg-existing"
}
```

Output:

```hcl
output "resource_group_location" {
  value = data.azurerm_resource_group.existing.location
}

output "resource_group_id" {
  value = data.azurerm_resource_group.existing.id
}
```

Terraform reads the existing resource group.

It does not create another resource group.

## 4. Create Data Source for Virtual Network

Suppose an existing virtual network has:

```text
Name: vnet-existing
Resource Group: rg-existing
```

Configuration:

```hcl
data "azurerm_virtual_network" "existing" {
  name                = "vnet-existing"
  resource_group_name = "rg-existing"
}
```

Output:

```hcl
output "virtual_network_id" {
  value = data.azurerm_virtual_network.existing.id
}

output "virtual_network_address_space" {
  value = data.azurerm_virtual_network.existing.address_space
}
```

### Practical use case

You can use an existing VNet while creating a new subnet or other resources.

For example:

```hcl
resource "azurerm_subnet" "example" {
  name                 = "snet-application"
  resource_group_name  = "rg-existing"
  virtual_network_name = data.azurerm_virtual_network.existing.name
  address_prefixes     = ["10.10.1.0/24"]
}
```

## 5. Create Data Source for Azure Subscription

Terraform can read information about the current Azure subscription.

```hcl
data "azurerm_subscription" "current" {}
```

Output:

```hcl
output "subscription_id" {
  value = data.azurerm_subscription.current.subscription_id
}

output "subscription_display_name" {
  value = data.azurerm_subscription.current.display_name
}

output "subscription_tenant_id" {
  value = data.azurerm_subscription.current.tenant_id
}
```

### Practical use case

Use subscription data to:

- Confirm which subscription is selected.
- Read the current subscription ID.
- Build subscription-level resource IDs.
- Create reusable configurations.

**Important:** The authenticated identity must have permission to read the required subscription information.

---

# Section 20: Terraform Remote State Storage and Locking Using Azure Storage Account

## 1. Introduction to Terraform State

Terraform state records the relationship between Terraform configuration and real infrastructure.

Default state filename:

```text
terraform.tfstate
```

Terraform uses state to:

- Track managed resources.
- Store resource IDs and attributes.
- Compare configuration with actual infrastructure.
- Determine what needs to be created, updated, or deleted.
- Track dependencies between resources.

### Local state problem

If a team stores state only on one developer's laptop:

- Other developers may not have the latest state.
- Team members may create conflicting changes.
- State can be lost if the laptop is damaged.
- Collaboration becomes difficult.

### Solution: Remote State

Store Terraform state in a centralized backend.

For Azure, we can use an Azure Storage Account with a Blob Container.

## 2. What is Remote State?

Remote state means Terraform state is stored outside the local working directory.

Example architecture:

```text
Developer 1 ─────┐
                 |
Developer 2 ─────┼──── Terraform Backend
                 |          |
CI/CD Pipeline ──┘          |
                            v
                    Azure Storage Account
                            |
                            v
                       Blob Container
                            |
                            v
                   terraform.tfstate
```

### Advantages

- Centralized state.
- Team collaboration.
- Better state durability.
- State locking.
- Versioning and recovery options.
- Easier CI/CD integration.

## 3. Create Azure Storage Account and Container

Before configuring an Azure Storage backend, create the storage account and container.

Example variables:

```text
Resource Group: rg-terraform-state
Storage Account: prinsstate12345
Container: tfstate
Location: Australia East
```

Storage account names must be globally unique and use valid lowercase characters and numbers.

Create resource group:

```bash
az group create --name rg-terraform-state --location australiaeast
```

Create storage account:

```bash
az storage account create --name prinsstate12345 --resource-group rg-terraform-state --location australiaeast --sku Standard_LRS --kind StorageV2 --min-tls-version TLS1_2
```

Create container using the authenticated Azure identity:

```bash
az storage container create --name tfstate --account-name prinsstate12345 --auth-mode login
```

### Important

The identity running Terraform needs appropriate permissions to access the storage account and blob container.

For Microsoft Entra authentication, grant an appropriate data-plane role such as Storage Blob Data Contributor, scoped as narrowly as possible.

## 4. Configure Terraform Azure Backend

The backend block tells Terraform where to store state.

Example:

```hcl
terraform {
  backend "azurerm" {
    resource_group_name  = "rg-terraform-state"
    storage_account_name = "prinsstate12345"
    container_name       = "tfstate"
    key                  = "project1/terraform.tfstate"
    use_azuread_auth     = true
  }
}
```

### Explanation

| Argument | Purpose |
|---|---|
| `backend "azurerm"` | Selects Azure Storage backend |
| `resource_group_name` | Storage account resource group |
| `storage_account_name` | Storage account name |
| `container_name` | Blob container name |
| `key` | State blob path/name |
| `use_azuread_auth` | Uses Microsoft Entra authentication |

### Why is the `key` important?

Different Terraform projects should use different state keys.

Example:

```text
project1/terraform.tfstate
project2/terraform.tfstate
network/terraform.tfstate
application/terraform.tfstate
```

This prevents projects from accidentally sharing the same state file.

## 5. Execute Terraform Commands and Verify Remote State and Locking

After adding the backend block:

```bash
terraform init
```

If Terraform already has local state and the backend is new, Terraform may ask whether to migrate the existing state.

Review the migration carefully.

You can also explicitly request migration:

```bash
terraform init -migrate-state
```

Check the configuration:

```bash
terraform validate
```

Create a plan:

```bash
terraform plan
```

Apply:

```bash
terraform apply
```

The state is stored in Azure Storage.

### What is state locking?

State locking prevents multiple Terraform operations from modifying the same state simultaneously.

Azure Blob Storage backend uses blob lease-based locking.

Example:

```text
Developer A starts terraform apply
             |
             v
       State is locked
             |
             v
Developer B starts terraform apply
             |
             v
     Lock conflict occurs
             |
             v
Developer A completes operation
             |
             v
         Lock released
```

**Important:** Do not manually delete lock information or force-unlock a state while another operation may still be running.

## 6. Understand Azure Storage State File Versioning

Azure Storage supports Blob versioning.

When enabled, previous versions of a blob can be retained according to storage lifecycle and retention policies.

Enable blob versioning:

```bash
az storage account blob-service-properties update --account-name prinsstate12345 --resource-group rg-terraform-state --enable-versioning true
```

Check storage account properties:

```bash
az storage account blob-service-properties show --account-name prinsstate12345 --resource-group rg-terraform-state
```

### Why is versioning useful?

If a state file is accidentally modified or overwritten, previous blob versions may help with recovery.

### Important difference

| Feature | Purpose |
|---|---|
| Remote state | Centralized storage |
| State locking | Prevents concurrent state modifications |
| Blob versioning | Retains previous blob versions |
| Backup | Provides a recovery copy |
| Encryption | Protects stored data |

Versioning is not a replacement for backups or access controls.

### Security recommendations

- Use Microsoft Entra authentication.
- Avoid hardcoding storage account keys.
- Restrict access to the state container.
- Enable storage encryption.
- Enable blob versioning.
- Consider soft delete and lifecycle policies.
- Never commit state files to Git.

---

# Section 21: Terraform Remote State Data Source with Two Terraform Projects

## 1. Introduction

A Terraform remote state data source allows one Terraform configuration to read output values from another Terraform configuration's state.

This is useful when infrastructure is separated into projects.

Example:

```text
Project 1: Network Infrastructure
    |
    | Creates
    v
Azure Resource Group
Azure Virtual Network
Azure Subnet
    |
    | Stores outputs in remote state
    v
Azure Storage Account
    |
    | Project 2 reads remote state
    v
Project 2: Application Infrastructure
    |
    | Uses
    v
Existing Virtual Network and Subnet
```

### Why use separate projects?

In a real organization, network and application infrastructure may be managed by different teams.

- Network team manages VNet and subnet.
- Application team manages application resources.
- Both projects share selected infrastructure information through remote state outputs.

## 2. Create Project 1 – Network Resources

Directory structure:

```text
terraform-projects/
├── project-1-network/
│   ├── main.tf
│   ├── outputs.tf
│   └── backend.tf
└── project-2-application/
    ├── main.tf
    ├── outputs.tf
    └── backend.tf
```

Project 1 creates network infrastructure.

**project-1-network/main.tf**

```hcl
terraform {
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = ">= 4.0"
    }
  }

  backend "azurerm" {
    resource_group_name  = "rg-terraform-state"
    storage_account_name = "prinsstate12345"
    container_name       = "tfstate"
    key                  = "network/terraform.tfstate"
    use_azuread_auth     = true
  }
}

provider "azurerm" {
  features {}
}

resource "azurerm_resource_group" "network" {
  name     = "rg-network-project"
  location = "Australia East"
}

resource "azurerm_virtual_network" "network" {
  name                = "vnet-project1"
  location            = azurerm_resource_group.network.location
  resource_group_name = azurerm_resource_group.network.name
  address_space       = ["10.10.0.0/16"]
}

resource "azurerm_subnet" "application" {
  name                 = "snet-application"
  resource_group_name  = azurerm_resource_group.network.name
  virtual_network_name = azurerm_virtual_network.network.name
  address_prefixes     = ["10.10.1.0/24"]
}
```

**project-1-network/outputs.tf**

```hcl
output "resource_group_name" {
  value = azurerm_resource_group.network.name
}

output "virtual_network_name" {
  value = azurerm_virtual_network.network.name
}

output "virtual_network_id" {
  value = azurerm_virtual_network.network.id
}

output "subnet_id" {
  value = azurerm_subnet.application.id
}
```

Execute inside Project 1:

```bash
terraform init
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

## 3. Review Project 2 – Application Configuration

Project 2 should read Project 1's state.

**project-2-application/main.tf**

```hcl
terraform {
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = ">= 4.0"
    }
  }

  backend "azurerm" {
    resource_group_name  = "rg-terraform-state"
    storage_account_name = "prinsstate12345"
    container_name       = "tfstate"
    key                  = "application/terraform.tfstate"
    use_azuread_auth     = true
  }
}

provider "azurerm" {
  features {}
}

data "terraform_remote_state" "network" {
  backend = "azurerm"

  config = {
    resource_group_name  = "rg-terraform-state"
    storage_account_name = "prinsstate12345"
    container_name       = "tfstate"
    key                  = "network/terraform.tfstate"
    use_azuread_auth     = true
  }
}
```

### Explanation

- `data` declares a data source.
- `terraform_remote_state` is the built-in remote state data source.
- `backend` specifies the backend type.
- `config` specifies how to access the remote state.
- `key` points to Project 1's state file.

## 4. Use Project 1 Outputs in Project 2

Access the network outputs:

```hcl
output "network_resource_group" {
  value = data.terraform_remote_state.network.outputs.resource_group_name
}

output "network_vnet_name" {
  value = data.terraform_remote_state.network.outputs.virtual_network_name
}

output "network_subnet_id" {
  value = data.terraform_remote_state.network.outputs.subnet_id
}
```

Use the subnet ID in a resource that requires a subnet reference.

Example concept:

```hcl
output "application_subnet_id" {
  value = data.terraform_remote_state.network.outputs.subnet_id
}
```

Initialize Project 2:

```bash
terraform init
```

Validate:

```bash
terraform validate
```

Plan:

```bash
terraform plan
```

### Important security consideration

The remote state data source requires access to the underlying state. State may contain sensitive values beyond the outputs you intend to use.

Do not treat remote state outputs as a security boundary.

For production environments, consider whether a dedicated service or configuration store is a better interface between projects.

## 5. Execute Commands for Project 2, Verify and Clean Up Both Projects

Project 1:

```bash
cd project-1-network
```

```bash
terraform output
```

Project 2:

```bash
cd ../project-2-application
```

```bash
terraform init
```

```bash
terraform plan
```

```bash
terraform apply
```

Clean up in the correct dependency order:

1. Destroy Project 2 resources first.
2. Destroy Project 1 network resources after dependent resources are removed.

Project 2:

```bash
terraform destroy
```

Project 1:

```bash
cd ../project-1-network
```

```bash
terraform destroy
```

**Important:** The remote state data source only reads another project's state. It does not automatically manage dependencies between the two Terraform projects.

---

# Section 22: Terraform State Commands

## 1. Introduction to Terraform State Commands

Terraform state commands allow us to inspect and manage Terraform state.

These commands are useful for:

- Troubleshooting state problems.
- Checking managed resources.
- Renaming state addresses.
- Removing resource tracking.
- Moving resources between state files.
- Handling state locks.
- Replacing provider references.

**Warning:** State commands can have serious consequences. Always back up state and understand the effect before making changes.

## 2. `terraform show` – Read Terraform Plan Files

The `terraform show` command displays a human-readable representation of a saved plan or current state.

Syntax:

```bash
terraform show
```

Display a saved plan:

```bash
terraform show tfplan
```

Display JSON:

```bash
terraform show -json
```

Display JSON from a saved plan:

```bash
terraform show -json tfplan
```

### Use case

Before applying a saved plan, inspect the planned changes.

```bash
terraform plan -out=tfplan
```

```bash
terraform show tfplan
```

```bash
terraform apply tfplan
```

## 3. `terraform show` – Read Terraform State Files

The command can also inspect the current state.

```bash
terraform show
```

To display a local state file explicitly:

```bash
terraform show terraform.tfstate
```

For a remote backend, Terraform retrieves the current state through the configured backend.

### Why is it useful?

You can inspect:

- Resource names
- Resource IDs
- Attributes
- Current tracked infrastructure
- Resource configuration details

Avoid sharing state output publicly because it may contain sensitive information.

## 4. `terraform state list` and `terraform state show`

### A. `terraform state list`

Lists resources tracked in the current Terraform state.

```bash
terraform state list
```

Example output:

```text
azurerm_resource_group.example
azurerm_virtual_network.example
azurerm_subnet.example
```

### B. `terraform state show`

Displays details about one resource in state.

```bash
terraform state show azurerm_resource_group.example
```

Useful for checking:

- Resource ID
- Name
- Location
- Tags
- Attributes

### Difference

| Command | Purpose |
|---|---|
| `terraform state list` | Lists resource addresses |
| `terraform state show` | Displays details of one resource |

## 5. Terraform State `mv` Command

The `terraform state mv` command changes a resource's address in Terraform state.

It is commonly used when refactoring configurations.

Example:

Old resource:

```hcl
resource "azurerm_resource_group" "old" {
  name     = "rg-demo"
  location = "Australia East"
}
```

New resource:

```hcl
resource "azurerm_resource_group" "new" {
  name     = "rg-demo"
  location = "Australia East"
}
```

Move the state address:

```bash
terraform state mv azurerm_resource_group.old azurerm_resource_group.new
```

Now Terraform tracks the resource using the new address.

### Why use `state mv`?

Without the state move, Terraform may think the old resource should be destroyed and a new resource should be created.

The command helps preserve the existing infrastructure during configuration refactoring.

**Important:** Update the Terraform configuration to match the new address. Review the next plan carefully.

## 6. Terraform State `rm` and `replace-provider` Commands

### A. `terraform state rm`

Removes a resource from Terraform state without deleting the real infrastructure.

Example:

```bash
terraform state rm azurerm_resource_group.example
```

What happens?

- Resource tracking is removed from state.
- The actual Azure resource remains.
- Terraform no longer manages that resource through the removed state address.

**Important:** If the configuration still declares the resource, a later plan may attempt to create another resource or report a conflict.

### B. `terraform state replace-provider`

Replaces the provider source address recorded in state.

Example:

```bash
terraform state replace-provider registry.terraform.io/-/azurerm registry.terraform.io/hashicorp/azurerm
```

This can be useful when migrating from a legacy provider source address to the official provider address.

Always inspect the state and provider configuration before executing this command.

## 7. Terraform State Push, Pull and Force-Unlock Commands

### A. `terraform state pull`

Downloads the current state from the configured backend and prints it.

```bash
terraform state pull
```

Save a backup:

```bash
terraform state pull > terraform-state-backup.json
```

Protect the backup because it may contain sensitive data.

### B. `terraform state push`

Uploads a local state file to the configured backend.

```bash
terraform state push terraform-state-backup.json
```

**Danger:** This command can overwrite remote state and is intended for advanced recovery or migration situations.

Do not use it casually.

### C. `terraform force-unlock`

Removes a lock associated with the current state.

Syntax:

```bash
terraform force-unlock LOCK_ID
```

Example:

```bash
terraform force-unlock 12345678-1234-1234-1234-123456789abc
```

Only force-unlock when you have confirmed that the lock is stale and no Terraform operation is still running.

### Why can a lock remain?

- Terminal closed unexpectedly.
- CI/CD job was interrupted.
- Network failure occurred.
- Terraform process crashed.

## 8. Terraform Taint and Untaint Commands

### A. `terraform taint`

Historically, `terraform taint` marked a resource as requiring replacement during the next plan.

Example:

```bash
terraform taint azurerm_virtual_machine.example
```

Terraform would plan to replace that resource.

### B. `terraform untaint`

Removes the tainted status.

```bash
terraform untaint azurerm_virtual_machine.example
```

### Modern recommendation

The `terraform taint` command is deprecated in modern Terraform workflows.

Prefer:

```bash
terraform plan -replace="azurerm_virtual_machine.example"
```

To apply the replacement:

```bash
terraform apply -replace="azurerm_virtual_machine.example"
```

Use replacement carefully because it can cause downtime or data loss.

## 9. Terraform Plan and Apply `-target` Option

The `-target` option tells Terraform to focus on a specific resource or module and its dependencies.

Example:

```bash
terraform plan -target="azurerm_resource_group.example"
```

Apply:

```bash
terraform apply -target="azurerm_resource_group.example"
```

### Use cases

- Recovery from certain failed operations.
- Carefully controlled troubleshooting.
- Working around exceptional situations.

### Important warning

`-target` is not intended for normal day-to-day deployment.

It may leave other configuration changes unapplied.

After a targeted operation, run a normal plan:

```bash
terraform plan
```

Review the full configuration and reconcile any remaining changes.

---

# Section 23: Terraform Apply Refresh-Only Command

## 1. Introduction to `terraform apply -refresh-only`

Terraform maintains a state file representing the resources it manages.

However, someone may change infrastructure outside Terraform.

For example:

- A developer changes a VM size through Azure Portal.
- Someone modifies resource tags manually.
- A resource is deleted manually.
- A configuration setting changes through Azure CLI.

Terraform state may then become different from the real infrastructure.

The refresh-only operation allows Terraform to refresh state to reflect observed remote infrastructure without applying normal configuration changes.

### Syntax

```bash
terraform apply -refresh-only
```

## 2. Understand Refresh-Only Behavior

Example:

Terraform configuration:

```hcl
resource "azurerm_resource_group" "example" {
  name     = "rg-refresh-demo"
  location = "Australia East"

  tags = {
    Environment = "dev"
  }
}
```

Suppose someone manually adds a tag in Azure Portal:

```text
Owner = DevOps
```

The real Azure resource now contains an additional tag.

Terraform state may not yet reflect that external change.

Run:

```bash
terraform plan -refresh-only
```

Review the proposed state changes.

Then:

```bash
terraform apply -refresh-only
```

Terraform updates the state to reflect the observed infrastructure.

### Important distinction

`terraform apply -refresh-only` does not apply the normal desired configuration changes to the infrastructure.

It updates Terraform's state representation based on what Terraform observes remotely.

## 3. Execute Commands and Clean Up

Initialize:

```bash
terraform init
```

Check normal plan:

```bash
terraform plan
```

Check refresh-only plan:

```bash
terraform plan -refresh-only
```

Apply refresh-only changes:

```bash
terraform apply -refresh-only
```

Review state:

```bash
terraform show
```

List resources:

```bash
terraform state list
```

### Difference between normal apply and refresh-only apply

| Command | Behavior |
|---|---|
| `terraform apply` | Applies planned configuration changes |
| `terraform plan -refresh-only` | Previews state updates based on observed infrastructure |
| `terraform apply -refresh-only` | Updates state to reflect observed infrastructure |
| `terraform plan` | Compares configuration, state, and observed infrastructure |

### Important note

The old `terraform refresh` command is deprecated. Use refresh-only planning and applying instead.

---

# Important Terraform Commands – Revision

## Basic Commands

| Command | Purpose |
|---|---|
| `terraform init` | Initializes working directory and providers |
| `terraform fmt` | Formats Terraform files |
| `terraform validate` | Validates configuration syntax and structure |
| `terraform plan` | Shows proposed changes |
| `terraform apply` | Applies infrastructure changes |
| `terraform destroy` | Destroys managed infrastructure |
| `terraform output` | Displays output values |
| `terraform console` | Interactive Terraform expression console |
| `terraform show` | Displays plan or state details |

## Input Variable Commands

```bash
terraform plan -var="environment=dev"
```

```bash
terraform plan -var-file="dev.tfvars"
```

```bash
export TF_VAR_environment="dev"
```

## State Commands

```bash
terraform state list
```

```bash
terraform state show azurerm_resource_group.example
```

```bash
terraform state mv OLD_ADDRESS NEW_ADDRESS
```

```bash
terraform state rm RESOURCE_ADDRESS
```

```bash
terraform state pull
```

```bash
terraform state push terraform-state-backup.json
```

```bash
terraform force-unlock LOCK_ID
```

## Plan and Refresh Commands

```bash
terraform plan -out=tfplan
```

```bash
terraform show tfplan
```

```bash
terraform apply tfplan
```

```bash
terraform plan -refresh-only
```

```bash
terraform apply -refresh-only
```

---

# Important Differences for Interviews

## 1. Input Variables vs Local Values vs Output Values

| Feature | Input Variables | Local Values | Output Values |
|---|---|---|---|
| Block | `variable` | `locals` | `output` |
| Purpose | Accept input | Calculate/reuse values | Expose values |
| Reference | `var.name` | `local.name` | Output name |
| Example | Environment name | Combined resource name | Resource ID |

## 2. Resource vs Data Source

| Resource | Data Source |
|---|---|
| Creates/manages infrastructure | Reads existing infrastructure |
| `resource` block | `data` block |
| Tracks managed resource lifecycle | Reads attributes |
| Example: create VNet | Example: read existing VNet |

## 3. List vs Map vs Set vs Tuple

| Type | Main property | Example |
|---|---|---|
| List | Ordered collection | `["dev", "prod"]` |
| Map | Key-value collection | `{ dev = "Australia East" }` |
| Set | Unique values | `toset(["dev", "prod"])` |
| Tuple | Ordered, possibly mixed types | `["vm01", 64, true]` |

## 4. Local State vs Remote State

| Local State | Remote State |
|---|---|
| Stored locally | Stored in remote backend |
| Harder for team collaboration | Centralized collaboration |
| Local backup responsibility | Backend durability features |
| Limited shared locking | Backend locking support |
| Example: `terraform.tfstate` | Example: Azure Blob backend |

## 5. `count` vs `for_each`

| `count` | `for_each` |
|---|---|
| Uses numeric indexes | Uses keys |
| Access with `[0]` | Access with `["dev"]` |
| Useful for similar instances | Useful for named instances |
| May be sensitive to list reordering | Stable keys help preserve identity |

## 6. `terraform state mv` vs `terraform state rm`

| Command | Purpose |
|---|---|
| `state mv` | Moves or renames a resource address in state |
| `state rm` | Removes resource tracking from state |
| Real infrastructure remains | Real infrastructure remains |

## 7. `terraform apply` vs `terraform apply -refresh-only`

| Normal apply | Refresh-only apply |
|---|---|
| Applies desired configuration changes | Updates state to observed infrastructure |
| Can create resources | Does not create resources as a normal configuration action |
| Can update resources | Does not apply normal configuration changes |
| Can delete resources | Does not perform normal planned deletions |

---

# Interview Questions and Answers

## Q1. What are Terraform input variables?

**Answer:** Input variables allow us to pass dynamic values into Terraform configurations. They make configurations reusable and flexible.

## Q2. How do you define a variable?

**Answer:**

```hcl
variable "location" {
  type    = string
  default = "Australia East"
}
```

## Q3. How do you access an input variable?

**Answer:**

```hcl
var.location
```

## Q4. What is the purpose of `terraform.tfvars`?

**Answer:** It stores variable values and is automatically loaded by Terraform.

## Q5. What is the difference between `.tfvars` and `.auto.tfvars`?

**Answer:** A normal `.tfvars` file must generally be specified using `-var-file`, while `.auto.tfvars` files are automatically loaded.

## Q6. What is `TF_VAR_`?

**Answer:** It is an environment variable prefix used to provide Terraform input variables.

Example:

```bash
export TF_VAR_location="Australia East"
```

## Q7. What is a sensitive variable?

**Answer:** A sensitive variable is marked using `sensitive = true`, causing Terraform to mask it in many normal CLI displays.

## Q8. Does `sensitive = true` encrypt the value in Terraform state?

**Answer:** No. It mainly controls display redaction. Sensitive values may still be stored in state and plan files.

## Q9. What is a list variable?

**Answer:** A list is an ordered collection of values.

## Q10. What is a map variable?

**Answer:** A map stores values as key-value pairs.

## Q11. What is the `lookup()` function?

**Answer:** It retrieves a value from a map using a key and can provide a fallback value.

## Q12. What is the `contains()` function?

**Answer:** It checks whether a list or set contains a specified value.

## Q13. What is the purpose of `can()`?

**Answer:** It returns a Boolean indicating whether an expression can be evaluated without an error.

## Q14. What is an object variable?

**Answer:** An object is a structured value with named attributes and defined types.

## Q15. What is a tuple?

**Answer:** A tuple is an ordered collection that can contain values of different types.

## Q16. What is a set?

**Answer:** A set is a collection of unique values without guaranteed ordering.

## Q17. What are Terraform output values?

**Answer:** Outputs expose useful values such as resource IDs, names, IP addresses, and URLs.

## Q18. What is a splat expression?

**Answer:** A splat expression collects attributes from multiple instances.

Example:

```hcl
azurerm_resource_group.example[*].name
```

## Q19. What is a local value?

**Answer:** A local value assigns a name to an expression or calculated value inside a Terraform configuration.

## Q20. What is a conditional expression?

**Answer:** It selects a value based on a condition.

```hcl
condition ? true_value : false_value
```

## Q21. What is a Terraform data source?

**Answer:** A data source reads information about an existing infrastructure resource without creating it.

## Q22. What is remote state?

**Answer:** Remote state stores Terraform state in a shared backend such as Azure Blob Storage.

## Q23. What is state locking?

**Answer:** State locking prevents concurrent Terraform operations from modifying the same state at the same time.

## Q24. Why is Azure Blob versioning useful?

**Answer:** It can retain previous versions of a state blob and help recover from accidental changes.

## Q25. What is `terraform_remote_state`?

**Answer:** It allows one Terraform configuration to read output values from another Terraform configuration's state.

## Q26. What is the purpose of `terraform state list`?

**Answer:** It lists resource addresses tracked in the current state.

## Q27. What is the purpose of `terraform state show`?

**Answer:** It displays the details of a specific resource tracked in state.

## Q28. What does `terraform state rm` do?

**Answer:** It removes a resource from state without deleting the actual infrastructure.

## Q29. What does `terraform state mv` do?

**Answer:** It moves a resource from one state address to another, commonly during configuration refactoring.

## Q30. What does `terraform force-unlock` do?

**Answer:** It removes a stale state lock. It must only be used after confirming that no active Terraform operation is using the state.

## Q31. What is `terraform apply -refresh-only`?

**Answer:** It updates Terraform state to reflect observed infrastructure without applying normal desired configuration changes.

## Q32. Is `terraform taint` still recommended?

**Answer:** It is deprecated in modern workflows. Use the `-replace` option with `terraform plan` or `terraform apply`.

## Q33. Why should we avoid using `-target` regularly?

**Answer:** It can cause Terraform to apply only part of the configuration and leave other changes unapplied. It is intended for exceptional situations.

## Q34. Can two Terraform projects use the same state file?

**Answer:** They should not normally share the same state file. Each independent project should have its own state key.

## Q35. Can output values expose sensitive information?

**Answer:** Yes. Sensitive outputs may be revealed through JSON or raw output commands and can also exist in state. Protect them accordingly.

---

# Real-World Scenarios

## Scenario 1: Deploy the Same Infrastructure in Development and Production

**Requirement:** Create similar Azure resources for development and production.

**Solution:** Use input variables and separate variable files.

```text
dev.tfvars
prod.tfvars
```

```bash
terraform apply -var-file="dev.tfvars"
```

```bash
terraform apply -var-file="prod.tfvars"
```

## Scenario 2: Use an Existing Azure Virtual Network

**Requirement:** The network team already created a VNet. The application team needs to use it.

**Solution:** Use a data source.

```hcl
data "azurerm_virtual_network" "existing" {
  name                = "vnet-existing"
  resource_group_name = "rg-network"
}
```

## Scenario 3: Share Network Information Between Projects

**Requirement:** Project 1 creates a VNet. Project 2 needs its subnet ID.

**Solution:** Use remote state outputs.

```hcl
data "terraform_remote_state" "network" {
  backend = "azurerm"

  config = {
    resource_group_name  = "rg-terraform-state"
    storage_account_name = "prinsstate12345"
    container_name       = "tfstate"
    key                  = "network/terraform.tfstate"
    use_azuread_auth     = true
  }
}
```

Access:

```hcl
data.terraform_remote_state.network.outputs.subnet_id
```

## Scenario 4: Multiple Developers Work on One Terraform Project

**Requirement:** Developers must use the same state and avoid simultaneous state changes.

**Solution:**

- Configure Azure Storage as a remote backend.
- Enable state locking through the backend.
- Use appropriate storage permissions.
- Use separate state keys for separate projects.
- Review plans before applying.

## Scenario 5: Someone Changes Azure Resources Manually

**Requirement:** A resource is modified through Azure Portal and Terraform state needs to reflect the actual infrastructure.

**Solution:**

```bash
terraform plan -refresh-only
```

Review the result and then:

```bash
terraform apply -refresh-only
```

## Scenario 6: Rename a Terraform Resource Without Recreating Azure Infrastructure

**Requirement:** A resource address must be changed in Terraform code, but the actual resource should remain.

**Solution:** Update the configuration and use:

```bash
terraform state mv OLD_ADDRESS NEW_ADDRESS
```

Then verify:

```bash
terraform plan
```

---

# Practical Revision Checklist

## Section 15 – Input Variables

- [ ] Understand input variables.
- [ ] Define variables in `variables.tf`.
- [ ] Use `var.variable_name`.
- [ ] Assign values interactively.
- [ ] Pass values using `-var`.
- [ ] Generate a plan using `-out`.
- [ ] Use `TF_VAR_` environment variables.
- [ ] Understand `terraform.tfvars`.
- [ ] Use `-var-file`.
- [ ] Understand `.auto.tfvars`.
- [ ] Understand variable precedence.
- [ ] Create list variables.
- [ ] Create map variables.
- [ ] Use `lookup()`.
- [ ] Practise `length()`, `substring()`, `lower()`, `upper()`, and `contains()`.
- [ ] Configure variable validation.
- [ ] Understand `regex()` and `can()`.
- [ ] Configure sensitive variables.
- [ ] Create Boolean and number variables.
- [ ] Create an Azure MySQL server and database.
- [ ] Practise object, tuple, and set variables.

## Section 16 – Output Values

- [ ] Define basic outputs.
- [ ] Use resource attributes in outputs.
- [ ] Run `terraform output`.
- [ ] Understand `terraform output -json`.
- [ ] Configure sensitive outputs.
- [ ] Use outputs with `count`.
- [ ] Understand splat expressions.
- [ ] Use outputs with `for_each`.
- [ ] Create list outputs.
- [ ] Create map outputs.
- [ ] Use `keys()` and `values()`.

## Section 17 – Local Values

- [ ] Understand local values.
- [ ] Define `locals` blocks.
- [ ] Reference values with `local.name`.
- [ ] Combine input variables.
- [ ] Create reusable naming conventions.
- [ ] Use locals for common tags.

## Section 18 – Conditional Expressions

- [ ] Understand conditional syntax.
- [ ] Use the ternary operator.
- [ ] Create environment-specific values.
- [ ] Use conditions with Boolean variables.
- [ ] Understand conditional resource creation using `count`.
- [ ] Review plans before applying conditional changes.

## Section 19 – Data Sources

- [ ] Understand data sources.
- [ ] Differentiate resources and data sources.
- [ ] Read an existing resource group.
- [ ] Read an existing virtual network.
- [ ] Read the current Azure subscription.
- [ ] Use data source attributes in resources and outputs.

## Section 20 – Remote State and Locking

- [ ] Understand local and remote state.
- [ ] Create Azure Storage Account.
- [ ] Create Blob Container.
- [ ] Configure the AzureRM backend.
- [ ] Initialize backend.
- [ ] Migrate local state when required.
- [ ] Understand state locking.
- [ ] Enable blob versioning.
- [ ] Understand state security.
- [ ] Avoid committing state files to Git.

## Section 21 – Remote State Data Source

- [ ] Create Project 1 for network resources.
- [ ] Configure remote backend.
- [ ] Create network outputs.
- [ ] Create Project 2 for application resources.
- [ ] Configure `terraform_remote_state`.
- [ ] Read Project 1 outputs in Project 2.
- [ ] Use remote output values.
- [ ] Clean up dependent resources in the correct order.

## Section 22 – State Commands

- [ ] Use `terraform show`.
- [ ] Use `terraform state list`.
- [ ] Use `terraform state show`.
- [ ] Understand `terraform state mv`.
- [ ] Understand `terraform state rm`.
- [ ] Understand `terraform state replace-provider`.
- [ ] Use `terraform state pull`.
- [ ] Understand the risks of `terraform state push`.
- [ ] Understand `terraform force-unlock`.
- [ ] Understand `taint` and `untaint`.
- [ ] Prefer `-replace` in modern workflows.
- [ ] Understand the `-target` option.

## Section 23 – Refresh-Only

- [ ] Understand Terraform state refresh.
- [ ] Identify manual infrastructure changes.
- [ ] Run `terraform plan -refresh-only`.
- [ ] Review refresh-only changes.
- [ ] Run `terraform apply -refresh-only`.
- [ ] Understand the difference between normal apply and refresh-only apply.

---

# Final Learning Summary

After completing Sections 15–23, you should understand how to:

1. Build reusable Terraform configurations using input variables.
2. Manage different environments using `.tfvars` files.
3. Validate variable values and protect sensitive information.
4. Work with lists, maps, sets, objects, and tuples.
5. Expose infrastructure information using output values.
6. Simplify configurations using local values.
7. Implement conditional expressions.
8. Read existing Azure infrastructure using data sources.
9. Store Terraform state centrally in Azure Storage.
10. Use remote state and state locking for team collaboration.
11. Share infrastructure information between Terraform projects.
12. Troubleshoot and manage Terraform state.
13. Synchronize Terraform state with manually changed infrastructure using refresh-only operations.

**Recommended practical order:** First complete the Input Variables and Output Values exercises, then Local Values and Conditional Expressions, then Data Sources. After understanding these, practise Azure remote state and state commands using a separate test resource group and storage account.

