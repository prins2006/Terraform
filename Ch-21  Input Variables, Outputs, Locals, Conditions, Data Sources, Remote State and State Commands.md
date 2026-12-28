# Terraform Complete Study Notes
## Sections 15–22: Input Variables, Outputs, Locals, Conditions, Data Sources, Remote State and State Commands

---

# Table of Contents

1. Section 15 – Terraform Input Variables
2. Section 16 – Terraform Output Values
3. Section 17 – Terraform Local Values
4. Section 18 – Terraform Conditional Expressions
5. Section 19 – Terraform Data Sources
6. Section 20 – Terraform Remote State Storage and Locking with Azure Storage
7. Section 21 – Remote State Data Source with Two Terraform Projects
8. Section 22 – Terraform State Commands
9. Important Terraform Functions
10. Common Errors and Troubleshooting
11. Interview Questions and Answers
12. Practical Revision Checklist

---

# Section 15: Terraform Input Variables

## 1. Introduction to Terraform Input Variables

### What are Input Variables?

Terraform input variables allow us to pass dynamic values into Terraform configurations.

Instead of hardcoding values directly inside resource blocks, we define variables and reuse them.

For example, without variables:

resource "azurerm_resource_group" "example" {
  name     = "rg-development"
  location = "Australia East"
}

Here, the resource group name and location are hardcoded.

If we want to deploy the same infrastructure in another environment, we need to modify the configuration.

Using variables:

variable "resource_group_name" {
  description = "Resource group name"
  type        = string
  default     = "rg-development"
}

variable "location" {
  description = "Azure region"
  type        = string
  default     = "Australia East"
}

resource "azurerm_resource_group" "example" {
  name     = var.resource_group_name
  location = var.location
}

Now we can provide different values without changing the resource configuration.

### Why do we use Input Variables?

- Make Terraform configurations reusable.
- Avoid hardcoding values.
- Support multiple environments.
- Make infrastructure easier to maintain.
- Allow users to provide values during deployment.
- Improve consistency across environments.

### Real-world example

Suppose your company maintains three environments:

| Environment | Resource Group | Location |
|---|---|---|
| Development | rg-dev | Australia East |
| Testing | rg-test | Central India |
| Production | rg-prod | East US |

You can reuse the same Terraform configuration by passing different variable values.

---

## 2. Define Terraform Input Variables

Input variables are declared using the `variable` block.

Syntax:

variable "variable_name" {
  description = "Description of the variable"
  type        = string
  default     = "value"
}

Important variable arguments:

| Argument | Description |
|---|---|
| description | Explains the variable |
| type | Defines the expected data type |
| default | Provides a default value |
| sensitive | Hides the value in normal CLI output |
| nullable | Controls whether the value can be null |
| validation | Adds custom validation rules |

Example:

variable "environment" {
  description = "Deployment environment"
  type        = string
  default     = "dev"
}

Reference a variable using:

var.environment

Example resource:

resource "azurerm_resource_group" "example" {
  name     = "rg-${var.environment}"
  location = "Australia East"
}

---

## 3. Terraform Input Variable Basics Demo

Create a project directory:

mkdir terraform-input-demo

cd terraform-input-demo

Create `main.tf`:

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
  subscription_id = "YOUR_SUBSCRIPTION_ID"
}

variable "resource_group_name" {
  type    = string
  default = "rg-variable-demo"
}

variable "location" {
  type    = string
  default = "Australia East"
}

resource "azurerm_resource_group" "example" {
  name     = var.resource_group_name
  location = var.location
}

Initialize Terraform:

terraform init

Validate the configuration:

terraform validate

Review the execution plan:

terraform plan

Deploy:

terraform apply

Verify:

az group show --name rg-variable-demo

Clean up:

terraform destroy

Note: Replace the subscription ID with your actual Azure subscription ID. You can also configure authentication through Azure CLI using `az login`.

---

## 4. Assign Variables When Prompted

If a variable has no default value, Terraform can ask for its value during planning or applying.

Example:

variable "resource_group_name" {
  description = "Enter resource group name"
  type        = string
}

variable "location" {
  description = "Enter Azure location"
  type        = string
  default     = "Australia East"
}

When you execute:

terraform plan

Terraform prompts for the required `resource_group_name`.

Example:

var.resource_group_name
  Enter resource group name:

  Enter a value: rg-prompt-demo

Terraform uses the supplied value.

Important:

- Variables with defaults do not normally require interactive input.
- Variables without defaults are required unless another value source provides them.
- You can provide values through CLI arguments or variable files.

---

## 5. Assign Variables Using the CLI -var Argument

The `-var` argument allows us to provide variable values directly through the Terraform CLI.

Example:

terraform plan -var="resource_group_name=rg-cli-demo"

Multiple variables:

terraform plan -var="resource_group_name=rg-cli-demo" -var="location=Australia East"

Apply with variables:

terraform apply -var="resource_group_name=rg-cli-demo" -var="location=Australia East"

Advantages:

- Quick testing.
- Useful in automation.
- No need to modify `main.tf`.

Disadvantages:

- Long commands can become difficult to maintain.
- Values may be stored in shell history or exposed through automation logs.
- Avoid passing passwords and secrets directly through command-line arguments.

---

## 6. Generate a Terraform Plan File with -var

Terraform supports saving a generated execution plan.

First, generate the plan:

terraform plan -var="resource_group_name=rg-plan-demo" -out=tfplan

This creates a binary plan file named `tfplan`.

Apply the saved plan:

terraform apply tfplan

Important:

- The plan file contains the decisions Terraform made during planning.
- Applying a saved plan uses the values and actions recorded in that plan.
- If the infrastructure changes after planning, the saved plan might no longer be applicable.
- Plan files can contain sensitive information. Protect them like secrets.

---

## 7. Override Variables Using Environment Variables

Terraform supports environment variables that begin with:

TF_VAR_

The variable name follows this prefix.

For example, if you have:

variable "resource_group_name" {
  type = string
}

You can assign it through the environment:

export TF_VAR_resource_group_name="rg-env-demo"

Now execute:

terraform plan

Terraform reads the environment variable automatically.

For location:

export TF_VAR_location="Australia East"

Remove an environment variable:

unset TF_VAR_resource_group_name

### When is this useful?

Environment variables are useful in:

- CI/CD pipelines.
- GitHub Actions.
- Azure DevOps pipelines.
- Automated deployment scripts.

Security note: Environment variables are not automatically secure. Protect pipeline variables and secret stores.

---

## 8. Override Variables Using terraform.tfvars

Terraform automatically loads a file named:

terraform.tfvars

Create the file:

terraform.tfvars

Add:

resource_group_name = "rg-tfvars-demo"
location             = "Australia East"

Now execute:

terraform plan

Terraform automatically reads the values.

Apply:

terraform apply

Important:

- `terraform.tfvars` is automatically loaded.
- It is commonly used to store environment-specific configuration values.
- Do not commit sensitive values to Git.
- You can add sensitive variable files to `.gitignore`.

Example `.gitignore`:

*.tfstate
*.tfstate.*
*.tfvars
*.tfplan
.terraform/

If you need to commit a non-sensitive example, use a file such as:

terraform.tfvars.example

---

## 9. Use Any Filename with the -var-file Argument

Terraform also supports custom variable filenames.

Example:

Create `dev.tfvars`:

resource_group_name = "rg-development"
location             = "Australia East"

Create `prod.tfvars`:

resource_group_name = "rg-production"
location             = "East US"

Run development plan:

terraform plan -var-file="dev.tfvars"

Run production plan:

terraform plan -var-file="prod.tfvars"

Apply using the development file:

terraform apply -var-file="dev.tfvars"

This is useful when maintaining multiple environments.

---

## 10. Understand .auto.tfvars

Terraform automatically loads variable files ending with:

.auto.tfvars

Example:

Create:

dev.auto.tfvars

Content:

resource_group_name = "rg-auto-demo"
location             = "Australia East"

Execute:

terraform plan

Terraform automatically loads the file.

Difference:

| Filename | Automatically Loaded? |
|---|---|
| terraform.tfvars | Yes |
| terraform.tfvars.json | Yes |
| dev.auto.tfvars | Yes |
| dev.auto.tfvars.json | Yes |
| dev.tfvars | No |
| production.tfvars | No |

For custom `.tfvars` files, use `-var-file`.

### Variable precedence

When the same variable is assigned multiple times, Terraform follows a precedence order.

From lower to higher priority:

1. Variable default values.
2. `TF_VAR_` environment variables.
3. `terraform.tfvars` and `terraform.tfvars.json`.
4. Automatically loaded `*.auto.tfvars` files, in lexical order.
5. Explicit `-var` and `-var-file` arguments, in command-line order.

If multiple values are supplied through the same category, the later applicable value takes precedence.

---

## 11. Review Terraform Configurations for List Variables

A list is an ordered collection of values of the same type.

Example:

variable "regions" {
  description = "Azure deployment regions"
  type        = list(string)
  default     = [
    "Australia East",
    "Central India",
    "East US"
  ]
}

Access an individual value:

var.regions[0]

Output:

Australia East

Access the second value:

var.regions[1]

Output:

Central India

### List characteristics

- Maintains order.
- Allows duplicate values.
- Uses index numbers.
- Indexing starts from zero.

Example:

regions = [
  "Australia East",
  "Central India",
  "East US"
]

---

## 12. Create a List Variable, Verify and Clean Up

Create:

variables.tf

variable "environment_names" {
  type = list(string)

  default = [
    "dev",
    "test",
    "prod"
  ]
}

Create:

main.tf

output "first_environment" {
  value = var.environment_names[0]
}

output "all_environments" {
  value = var.environment_names
}

Execute:

terraform init

terraform validate

terraform plan

terraform apply

View output:

terraform output

Expected values:

first_environment = "dev"

all_environments = [
  "dev",
  "test",
  "prod"
]

---

## 13. Review Terraform Configurations for Map Variables

A map stores key-value pairs.

Example:

variable "environment_locations" {
  type = map(string)

  default = {
    dev  = "Australia East"
    test = "Central India"
    prod = "East US"
  }
}

Access a value:

var.environment_locations["dev"]

Result:

Australia East

### List vs Map

| Feature | List | Map |
|---|---|---|
| Structure | Ordered values | Key-value pairs |
| Access | Index | Key |
| Example | `var.regions[0]` | `var.locations["dev"]` |
| Duplicate values | Allowed | Values can repeat |
| Main use | Ordered collections | Named configuration values |

---

## 14. Terraform lookup Function

The `lookup()` function retrieves a value from a map using a key.

Syntax:

lookup(map, key, default)

Example:

variable "environment_locations" {
  type = map(string)

  default = {
    dev  = "Australia East"
    prod = "East US"
  }
}

output "dev_location" {
  value = lookup(var.environment_locations, "dev", "Central India")
}

Result:

Australia East

If the key does not exist:

output "test_location" {
  value = lookup(var.environment_locations, "test", "Central India")
}

Result:

Central India

Why use lookup?

- Retrieve values using keys.
- Provide fallback values.
- Avoid errors when a key is missing.

---

## 15. Create Map Variables, Verify and Clean Up

Create:

variables.tf

variable "vm_sizes" {
  type = map(string)

  default = {
    dev  = "Standard_B2s"
    test = "Standard_D2s_v5"
    prod = "Standard_D4s_v5"
  }
}

Create:

main.tf

output "development_vm_size" {
  value = var.vm_sizes["dev"]
}

output "production_vm_size" {
  value = var.vm_sizes["prod"]
}

output "testing_vm_size" {
  value = lookup(var.vm_sizes, "test", "Standard_B1s")
}

Execute:

terraform init

terraform validate

terraform plan

terraform apply

terraform output

---

## 16. Terraform Functions: length, substring, lower, upper and contains

Terraform includes built-in functions for working with strings, collections and numbers.

### length()

Returns the number of characters in a string or the number of elements in a collection.

Example:

length("Terraform")

Result:

9

For a list:

length(["dev", "test", "prod"])

Result:

3

### substr()

Extracts part of a string.

Syntax:

substr(string, offset, length)

Example:

substr("Terraform", 0, 4)

Result:

Terra

Correction: The result is `Terr`, because four characters are selected.

### lower()

Converts text to lowercase.

lower("AZURE CLOUD")

Result:

azure cloud

### upper()

Converts text to uppercase.

upper("terraform")

Result:

TERRAFORM

### contains()

Checks whether a list or set contains a particular value.

contains(["dev", "test", "prod"], "dev")

Result:

true

contains(["dev", "test", "prod"], "stage")

Result:

false

### Practical example

variable "environment" {
  type    = string
  default = "PRODUCTION"
}

output "environment_lowercase" {
  value = lower(var.environment)
}

output "environment_length" {
  value = length(var.environment)
}

---

## 17. Variable Validation Using OR and contains()

Validation rules help ensure that users provide valid input.

Example:

variable "environment" {
  description = "Allowed deployment environment"
  type        = string

  validation {
    condition     = contains(["dev", "test", "prod"], var.environment)
    error_message = "Environment must be dev, test, or prod."
  }
}

Valid values:

dev
test
prod

Invalid value:

stage

Terraform returns a validation error.

### Using OR operator

The OR operator is:

||

Example:

variable "environment" {
  type = string

  validation {
    condition     = var.environment == "dev" || var.environment == "prod"
    error_message = "Environment must be dev or prod."
  }
}

The condition succeeds when at least one expression is true.

---

## 18. Variable Validation Using regex and can()

Regular expressions help validate text patterns.

Example:

variable "resource_group_name" {
  type = string

  validation {
    condition     = can(regex("^[a-zA-Z0-9_-]+$", var.resource_group_name))
    error_message = "Use only letters, numbers, hyphens and underscores."
  }
}

### regex()

Checks whether a string matches a regular expression.

Example:

regex("^[a-z]+$", "terraform")

Returns the matched text.

### can()

The `can()` function checks whether an expression can be evaluated without an error.

Example:

can(regex("^[a-z]+$", "terraform"))

Result:

true

Example:

can(regex("^[a-z]+$", "Terraform123"))

Result:

false

### Why use can()?

It is useful inside validation conditions because an expression that produces an error can be converted into a false result.

Note: Always design regular expressions around the actual naming rules of the Azure resource being created.

---

## 19. Sensitive Input Variables – Introduction

Terraform supports sensitive variables.

A sensitive variable is intended to prevent its value from being displayed in normal Terraform CLI output.

Example:

variable "database_password" {
  description = "Database administrator password"
  type        = string
  sensitive   = true
}

Reference:

var.database_password

Important:

- Sensitive variables are redacted in normal Terraform output.
- They are not automatically encrypted in Terraform state.
- They may still be stored in state and plan files.
- Use secure secret management and secure remote state storage.

Never assume that `sensitive = true` means the secret is not stored.

---

## 20. Define Sensitive, Boolean and Number Variables

### String variable

variable "environment" {
  type    = string
  default = "dev"
}

### Boolean variable

variable "enable_monitoring" {
  type    = bool
  default = true
}

Boolean values:

true
false

Do not write them as strings:

"true"
"false"

### Number variable

variable "vm_instance_count" {
  type    = number
  default = 2
}

### Sensitive variable

variable "admin_password" {
  type      = string
  sensitive = true
}

Example output:

output "monitoring_status" {
  value = var.enable_monitoring
}

output "vm_count" {
  value = var.vm_instance_count
}

---

## 21. Create Azure MySQL Server Resources

Terraform can create Azure Database for MySQL resources.

For new deployments, Azure Database for MySQL Flexible Server is the modern service to use.

Example:

resource "azurerm_mysql_flexible_server" "example" {
  name                = "mysql-flexible-demo-12345"
  resource_group_name = azurerm_resource_group.example.name
  location            = azurerm_resource_group.example.location

  administrator_login    = "mysqladmin"
  administrator_password = var.mysql_password

  sku_name = "B_Standard_B1ms"

  storage {
    size_gb = 20
  }

  version = "8.0.21"
}

Variable:

variable "mysql_password" {
  type      = string
  sensitive = true
}

Important considerations:

- Use a globally unique server name.
- Choose a supported MySQL version.
- Choose an appropriate SKU.
- Configure networking securely.
- Do not hardcode database passwords.
- Check current Azure region and SKU availability before deployment.

---

## 22. Create Azure MySQL Database, Test and Clean Up

Example:

resource "azurerm_mysql_flexible_database" "example" {
  name                = "appdb"
  resource_group_name = azurerm_resource_group.example.name
  server_name         = azurerm_mysql_flexible_server.example.name
  charset             = "utf8mb4"
  collation           = "utf8mb4_unicode_ci"
}

The database depends on the server.

Terraform understands the dependency because the database references the server resource.

Execute:

terraform init

terraform validate

terraform plan

terraform apply

Verify using Azure CLI:

az mysql flexible-server show --resource-group rg-mysql-demo --name mysql-flexible-demo-12345

Clean up:

terraform destroy

Important: Replace the example resource names and passwords with your own values. A production database requires proper networking, backups, access controls and secret management.

---

## 23. Structural Type Object Introduction

An object is a structured type containing named attributes.

Example:

variable "virtual_machine" {
  type = object({
    name      = string
    size      = string
    location  = string
    disk_size = number
  })
}

Assign values:

virtual_machine = {
  name      = "vm-dev-01"
  size      = "Standard_B2s"
  location  = "Australia East"
  disk_size = 64
}

Access object attributes:

var.virtual_machine.name

var.virtual_machine.size

var.virtual_machine.disk_size

### Why use object variables?

- Group related values.
- Keep configurations organized.
- Enforce expected attribute types.
- Pass multiple resource settings through one variable.

---

## 24. Create Terraform Configurations for Structural Type Object

Example:

variable "virtual_machine" {
  type = object({
    name      = string
    size      = string
    location  = string
    disk_size = number
  })

  default = {
    name      = "vm-dev-01"
    size      = "Standard_B2s"
    location  = "Australia East"
    disk_size = 64
  }
}

resource "azurerm_resource_group" "example" {
  name     = "rg-object-demo"
  location = var.virtual_machine.location
}

output "vm_name" {
  value = var.virtual_machine.name
}

output "vm_size" {
  value = var.virtual_machine.size
}

output "disk_size" {
  value = var.virtual_machine.disk_size
}

---

## 25. Execute Terraform Commands and Verify Object Variables

Run:

terraform init

terraform fmt

terraform validate

terraform plan

terraform apply

View output:

terraform output

Terraform evaluates the attributes from the object variable.

Clean up:

terraform destroy

---

## 26. Terraform Tuple Type

A tuple is an ordered collection where each position can have a different type.

Example:

variable "server_details" {
  type = tuple([string, number, bool])

  default = ["vm-demo", 2, true]
}

Access elements:

var.server_details[0]

Result:

vm-demo

var.server_details[1]

Result:

2

var.server_details[2]

Result:

true

### List vs Tuple

| List | Tuple |
|---|---|
| Elements have the same type | Positions can have different types |
| Example: list(string) | Example: tuple([string, number, bool]) |
| Useful for similar values | Useful for fixed structured sequences |

---

## 27. Run Terraform Plan and Verify Tuple Variable

Example:

variable "server_details" {
  type = tuple([string, number, bool])

  default = ["vm-demo", 2, true]
}

output "server_name" {
  value = var.server_details[0]
}

output "instance_count" {
  value = var.server_details[1]
}

output "monitoring_enabled" {
  value = var.server_details[2]
}

Run:

terraform init

terraform validate

terraform plan

terraform apply

View outputs:

terraform output

---

## 28. Introduction to Collection Type Set

A set is an unordered collection of unique values.

Example:

variable "allowed_regions" {
  type = set(string)

  default = [
    "Australia East",
    "Central India",
    "East US",
    "Australia East"
  ]
}

Terraform removes duplicate values.

Conceptual result:

[
  "Australia East",
  "Central India",
  "East US"
]

Important:

- Sets do not guarantee order.
- Duplicate elements are removed.
- Sets are useful when uniqueness matters.
- Do not access set elements using numeric indexes.

---

## 29. Review Terraform Configurations for CT Set

Example:

variable "allowed_environments" {
  type = set(string)

  default = [
    "dev",
    "test",
    "prod",
    "dev"
  ]
}

output "allowed_environments" {
  value = var.allowed_environments
}

output "environment_count" {
  value = length(var.allowed_environments)
}

The count is 3 because the duplicate value is removed.

---

## 30. Execute Terraform Commands, Verify and Clean Up CT Set

Run:

terraform init

terraform fmt

terraform validate

terraform plan

terraform apply

View output:

terraform output

Clean up:

terraform destroy

### Section 15 Summary

You learned:

- Input variable declaration.
- String, number and boolean types.
- Sensitive variables.
- List, map, object, tuple and set.
- Variable prompting.
- CLI `-var`.
- Plan files.
- Environment variables.
- `terraform.tfvars`.
- Custom `.tfvars` files.
- `.auto.tfvars`.
- Variable precedence.
- `lookup()`.
- `length()`, `substr()`, `lower()`, `upper()` and `contains()`.
- Variable validation using OR, regex and can().
- Azure MySQL Flexible Server configuration.

---

# Section 16: Terraform Output Values

## 1. Output Values Introduction

### What are Output Values?

Terraform output values allow us to display selected information after Terraform creates or manages infrastructure.

For example, after creating an Azure resource group, we may want to display:

- Resource group name.
- Resource group location.
- Resource ID.
- Virtual machine public IP.
- Storage account endpoint.

Without output values, we may need to manually inspect the resource or state.

### Syntax

output "output_name" {
  description = "Description"
  value       = expression
}

Example:

output "resource_group_name" {
  value = azurerm_resource_group.example.name
}

---

## 2. Create Basic Output Values and Review TF Configs

Example:

resource "azurerm_resource_group" "example" {
  name     = "rg-output-demo"
  location = "Australia East"
}

output "resource_group_name" {
  description = "Created resource group name"
  value       = azurerm_resource_group.example.name
}

output "resource_group_location" {
  description = "Created resource group location"
  value       = azurerm_resource_group.example.location
}

output "resource_group_id" {
  description = "Created resource group ID"
  value       = azurerm_resource_group.example.id
}

The output references attributes of the resource.

---

## 3. Execute Terraform Commands and Learn terraform output

Execute:

terraform init

terraform validate

terraform plan

terraform apply

Display all outputs:

terraform output

Display a specific output:

terraform output resource_group_name

Display raw output:

terraform output -raw resource_group_name

The `-raw` option is useful for primitive values such as strings.

---

## 4. Output Values with Sensitive Flag and terraform output -json

Sensitive output:

output "database_password" {
  value     = var.database_password
  sensitive = true
}

Terraform hides this value in normal output.

However, an authorized user can request the output explicitly:

terraform output database_password

Terraform may display the sensitive value when explicitly requested.

JSON output:

terraform output -json

Important security warning:

`terraform output -json` can reveal sensitive values.

Do not share its output publicly or save it in unsecured logs.

Sensitive outputs are still stored in Terraform state.

---

## 5. Output Values with count Meta-Argument and Splat Expression

The `count` meta-argument creates multiple instances of a resource.

Example:

resource "azurerm_resource_group" "example" {
  count = 3

  name     = "rg-demo-${count.index}"
  location = "Australia East"
}

Terraform creates:

rg-demo-0
rg-demo-1
rg-demo-2

Output all resource group names:

output "resource_group_names" {
  value = azurerm_resource_group.example[*].name
}

The `[*]` syntax is called a splat expression.

It retrieves the specified attribute from all instances.

Output one resource:

output "first_resource_group" {
  value = azurerm_resource_group.example[0].name
}

---

## 6. Output Values with for_each and For Expression

The `for_each` meta-argument creates multiple resource instances using a map or set.

Example:

variable "resource_groups" {
  type = map(string)

  default = {
    dev  = "Australia East"
    test = "Central India"
    prod = "East US"
  }
}

resource "azurerm_resource_group" "example" {
  for_each = var.resource_groups

  name     = "rg-${each.key}"
  location = each.value
}

Output all resource group names:

output "resource_group_names" {
  value = {
    for key, resource_group in azurerm_resource_group.example :
    key => resource_group.name
  }
}

Expected structure:

{
  dev  = "rg-dev"
  test = "rg-test"
  prod = "rg-prod"
}

### Difference between count and for_each

| count | for_each |
|---|---|
| Uses numeric indexes | Uses keys |
| Access with `[0]` | Access with `["dev"]` |
| Good for similar instances | Good for named instances |
| Index changes can affect identity | Stable keys help preserve identity |

---

## 7. Create List Outputs

Example:

output "environment_names" {
  description = "Available environments"
  value = [
    "dev",
    "test",
    "prod"
  ]
}

Output values can also be created from input variables:

variable "regions" {
  type = list(string)

  default = [
    "Australia East",
    "Central India"
  ]
}

output "regions" {
  value = var.regions
}

---

## 8. Create Map Outputs and Use keys and values Functions

Map output:

output "environment_regions" {
  value = {
    dev  = "Australia East"
    test = "Central India"
    prod = "East US"
  }
}

### keys()

Returns the keys of a map as a list.

keys({
  dev  = "Australia East"
  test = "Central India"
})

Result:

["dev", "test"]

### values()

Returns the values of a map as a list.

values({
  dev  = "Australia East"
  test = "Central India"
})

Result:

["Australia East", "Central India"]

Example:

output "environment_names" {
  value = keys({
    dev  = "Australia East"
    test = "Central India"
    prod = "East US"
  })
}

output "environment_locations" {
  value = values({
    dev  = "Australia East"
    test = "Central India"
    prod = "East US"
  })
}

### Section 16 Summary

You learned:

- Output block syntax.
- Resource attribute outputs.
- `terraform output`.
- `terraform output -raw`.
- `terraform output -json`.
- Sensitive output values.
- Outputs with `count`.
- Splat expressions.
- Outputs with `for_each`.
- For expressions.
- List outputs.
- Map outputs.
- `keys()` and `values()`.

---

# Section 17: Terraform Local Values

## 1. Terraform Local Values Introduction

### What are Local Values?

Local values allow us to assign a name to an expression and reuse it multiple times inside a Terraform configuration.

They are declared using:

locals {
  name = expression
}

Example:

locals {
  environment = "dev"
  location    = "Australia East"
}

Reference a local value using:

local.environment

Note the difference:

- Input variable: `var.environment`
- Local value: `local.environment`
- Output value: `output "environment" { ... }`

### Why use local values?

- Avoid repeated expressions.
- Improve readability.
- Centralize common configuration.
- Simplify resource definitions.
- Reduce duplication.

---

## 2. Create Local Values Terraform Configuration

Example:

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

locals {
  environment = "dev"
  location    = "Australia East"

  common_tags = {
    environment = local.environment
    managed_by  = "Terraform"
    project     = "demo"
  }

  resource_group_name = "rg-${local.environment}-demo"
}

resource "azurerm_resource_group" "example" {
  name     = local.resource_group_name
  location = local.location
  tags     = local.common_tags
}

output "resource_group_name" {
  value = azurerm_resource_group.example.name
}

### Important

Local values are not independently configurable through the CLI like input variables.

They are calculated from expressions inside the configuration.

### Input Variables vs Local Values

| Input Variables | Local Values |
|---|---|
| Accept external input | Calculate or organize internal values |
| Declared using `variable` | Declared using `locals` |
| Referenced using `var.name` | Referenced using `local.name` |
| Can have validation | Can contain expressions |
| Can be overridden through variable assignment | Cannot be overridden directly through `-var` |

---

# Section 18: Terraform Conditional Expressions

## 1. Conditional Expressions Introduction

Conditional expressions allow Terraform to choose a value based on a condition.

Syntax:

condition ? true_value : false_value

Example:

var.environment == "prod" ? "Standard_D4s_v5" : "Standard_B2s"

If the environment is `prod`, Terraform selects:

Standard_D4s_v5

Otherwise:

Standard_B2s

### Why use conditional expressions?

- Select VM sizes based on environment.
- Enable or disable features.
- Select deployment configurations.
- Create environment-specific settings.

---

## 2. Create Terraform Configurations for Conditional Expressions

Example:

variable "environment" {
  type    = string
  default = "dev"
}

locals {
  vm_size = var.environment == "prod" ? "Standard_D4s_v5" : "Standard_B2s"
}

output "selected_vm_size" {
  value = local.vm_size
}

For `dev`, the output is:

Standard_B2s

For `prod`, the output is:

Standard_D4s_v5

---

## 3. Conditional Expressions in an Azure Resource

Example:

variable "environment" {
  type    = string
  default = "dev"
}

locals {
  vm_size = var.environment == "prod" ? "Standard_D4s_v5" : "Standard_B2s"
}

resource "azurerm_resource_group" "example" {
  name     = "rg-${var.environment}-conditional"
  location = "Australia East"
}

The selected value can also be used in a virtual machine resource.

### More than one condition

Terraform supports nested conditional expressions:

var.environment == "prod" ? "large" : var.environment == "test" ? "medium" : "small"

Use nested conditions carefully. For complicated logic, locals and separate expressions can improve readability.

### Section 18 Summary

You learned:

- Conditional expression syntax.
- True and false results.
- Environment-specific values.
- Conditional VM sizes.
- Conditional infrastructure configuration.

---

# Section 19: Terraform Data Sources

## 1. Terraform Data Sources Introduction

### What is a Data Source?

A data source allows Terraform to read information about existing infrastructure.

A resource creates, updates or manages infrastructure.

A data source reads existing infrastructure.

Example:

Suppose an Azure Resource Group already exists.

Instead of creating another resource group, Terraform can read the existing one.

Syntax:

data "provider_type" "local_name" {
  arguments
}

Reference a data source:

data.provider_type.local_name.attribute

### Resource vs Data Source

| Resource | Data Source |
|---|---|
| Manages infrastructure | Reads existing information |
| Can create resources | Does not create the remote object |
| Uses `resource` block | Uses `data` block |
| Example: create a VNet | Example: read an existing VNet |

---

## 2. Create Data Source for Resource Group Resource

Suppose an Azure resource group already exists.

Read it:

data "azurerm_resource_group" "existing" {
  name = "rg-existing-demo"
}

Output its properties:

output "resource_group_name" {
  value = data.azurerm_resource_group.existing.name
}

output "resource_group_location" {
  value = data.azurerm_resource_group.existing.location
}

output "resource_group_id" {
  value = data.azurerm_resource_group.existing.id
}

Terraform reads the existing resource group.

It does not create another resource group.

---

## 3. Create Data Source for Virtual Network

Example:

data "azurerm_virtual_network" "existing" {
  name                = "vnet-existing"
  resource_group_name = "rg-network"
}

Output:

output "vnet_id" {
  value = data.azurerm_virtual_network.existing.id
}

output "vnet_address_space" {
  value = data.azurerm_virtual_network.existing.address_space
}

This can be useful when another resource needs to reference an existing VNet.

Example:

resource "azurerm_subnet" "example" {
  name                 = "snet-app"
  resource_group_name  = data.azurerm_virtual_network.existing.resource_group_name
  virtual_network_name = data.azurerm_virtual_network.existing.name
  address_prefixes     = ["10.10.1.0/24"]
}

---

## 4. Create Data Source for Azure Subscription

Example:

data "azurerm_subscription" "current" {}

Output subscription details:

output "subscription_id" {
  value = data.azurerm_subscription.current.subscription_id
}

output "subscription_name" {
  value = data.azurerm_subscription.current.display_name
}

This reads information about the subscription currently selected for the provider.

Verify the active Azure CLI subscription:

az account show

List subscriptions:

az account list --output table

### Important data source considerations

- The current identity must have permission to read the target resource.
- The resource must exist.
- Resource names and resource groups must be correct.
- Data sources are evaluated during planning when their dependencies are known.
- A data source does not automatically grant access to the remote resource.

### Section 19 Summary

You learned:

- Data source introduction.
- Resource vs data source.
- Reading an existing resource group.
- Reading an existing virtual network.
- Reading Azure subscription information.
- Referencing data source attributes.

---

# Section 20: Terraform Remote State Storage and Locking Using Azure Storage Account

## 1. Introduction to Remote State Storage and Locking

### What is Terraform State?

Terraform state stores information about infrastructure managed by Terraform.

The default state file is:

terraform.tfstate

It contains information such as:

- Resource IDs.
- Resource attributes.
- Resource relationships.
- Resource configuration mappings.
- Values needed for future Terraform operations.

### What is Remote State?

Remote state means storing the Terraform state file in a remote storage system instead of only on a developer's local machine.

Examples:

- Azure Storage Account.
- Amazon S3.
- Google Cloud Storage.
- HCP Terraform.

For Azure, Terraform commonly uses an Azure Storage Account Blob Container.

### Why use remote state?

- Share state between team members.
- Support CI/CD pipelines.
- Avoid relying on one developer's laptop.
- Improve state backup and recovery.
- Support state locking.

### What is State Locking?

State locking prevents multiple Terraform operations from modifying the same state simultaneously.

Example:

Developer A starts `terraform apply`.

Developer B also starts `terraform apply`.

Without locking, concurrent operations could create state consistency problems.

With Azure Blob-based locking, one operation obtains a lease on the state blob. Another operation cannot acquire the same lock until the lease is released or expires.

---

## 2. Create Azure Storage Account and Container

First, authenticate:

az login

Select subscription:

az account set --subscription "YOUR_SUBSCRIPTION_ID"

Create a resource group:

az group create --name rg-terraform-state --location australiaeast

Create a storage account:

az storage account create --name YOURUNIQUESTORAGEACCOUNT --resource-group rg-terraform-state --location australiaeast --sku Standard_LRS --kind StorageV2 --min-tls-version TLS1_2

Storage account names must be globally unique, lowercase and 3–24 characters long.

Create a blob container:

az storage container create --name tfstate --account-name YOURUNIQUESTORAGEACCOUNT --auth-mode login

Verify:

az storage account show --name YOURUNIQUESTORAGEACCOUNT --resource-group rg-terraform-state

List containers:

az storage container list --account-name YOURUNIQUESTORAGEACCOUNT --auth-mode login --output table

### Security recommendations

- Prefer Microsoft Entra ID authentication.
- Avoid embedding storage account keys in Terraform files.
- Restrict access using Azure RBAC.
- Enable appropriate storage protection.
- Enable blob versioning for state recovery.
- Protect the storage account from accidental deletion.

---

## 3. Create Terraform Backend Block with Azure Storage Account

The backend configuration tells Terraform where to store the state.

Example:

terraform {
  backend "azurerm" {
    resource_group_name  = "rg-terraform-state"
    storage_account_name = "YOURUNIQUESTORAGEACCOUNT"
    container_name       = "tfstate"
    key                  = "dev/terraform.tfstate"

    use_azuread_auth = true
  }
}

### Explain each argument

| Argument | Meaning |
|---|---|
| backend | Defines the state storage backend |
| azurerm | Uses Azure Storage for state |
| resource_group_name | Resource group containing the storage account |
| storage_account_name | Name of the storage account |
| container_name | Blob container |
| key | Blob name/path for the state file |
| use_azuread_auth | Uses Microsoft Entra ID authentication |

### Important backend concept

The backend block is not a normal Azure resource.

It configures Terraform's state storage.

The backend storage account and container must exist before Terraform initializes this backend.

---

## 4. Execute Terraform Commands, Verify Remote State and Locking

Initialize:

terraform init

If the backend configuration is new or changed, Terraform may ask whether to migrate existing state.

For an existing local state that you intentionally want to migrate:

terraform init -migrate-state

Review the plan:

terraform plan

Apply:

terraform apply

Check the container:

az storage blob list --account-name YOURUNIQUESTORAGEACCOUNT --container-name tfstate --auth-mode login --output table

The state blob should be present.

### Test state locking

During a long-running Terraform operation, try to start another operation from another terminal or authorized workstation using the same backend and key.

The second operation should fail to acquire the state lock while the first operation holds it.

Do not force-unlock a lock simply because another operation appears slow.

First verify whether the original operation is still running.

---

## 5. Understand Azure Storage Account State File Versioning and Clean Up

### Why enable blob versioning?

State files can change after every successful Terraform operation.

If a state file is accidentally overwritten or corrupted, blob versioning can help recover an earlier version.

Enable versioning:

az storage account blob-service-properties update --account-name YOURUNIQUESTORAGEACCOUNT --resource-group rg-terraform-state --enable-versioning true

Check the setting:

az storage account blob-service-properties show --account-name YOURUNIQUESTORAGEACCOUNT --resource-group rg-terraform-state

List blob versions:

az storage blob list --account-name YOURUNIQUESTORAGEACCOUNT --container-name tfstate --auth-mode login --include v --output table

### Important

- Versioning is a recovery feature.
- Versioning is not a replacement for access control.
- State files may contain sensitive values.
- Protect all historical state versions.
- Use appropriate retention and recovery policies.

### Clean up

First destroy the infrastructure managed by the Terraform project:

terraform destroy

Do not destroy the backend storage account while it is still required by another Terraform project.

The backend storage account should generally be managed separately from the project that uses it.

### Section 20 Summary

You learned:

- Terraform state.
- Local vs remote state.
- Azure Storage Account backend.
- Blob containers.
- AzureRM backend configuration.
- Remote state locking.
- Microsoft Entra ID authentication.
- State file versioning.
- State backup and recovery.

---

# Section 21: Terraform Remote State Data Source with Two Terraform Projects

## 1. Introduction to Terraform Remote State Data Source

### What is terraform_remote_state?

The `terraform_remote_state` data source allows one Terraform configuration to read output values from another Terraform configuration's state.

Example:

Project 1 creates:

- Resource Group.
- Virtual Network.
- Subnet.

Project 2 creates:

- Virtual Machine.
- Application resources.

Project 2 needs the VNet ID created by Project 1.

Instead of manually copying the VNet ID, Project 2 can read the output from Project 1's remote state.

### Architecture

Project 1:

Network Infrastructure
    |
    | Creates VNet and Subnet
    |
    v
Azure Storage Account
    |
    | Stores network Terraform state
    |
    v
Project 2:
Application Infrastructure
    |
    | Reads Project 1 outputs
    |
    v
Uses Existing Network Resources

---

## 2. Review and Create Project 1 Network Resources

Project structure:

project-1-network/
    main.tf
    outputs.tf
    backend.tf

Example `main.tf`:

resource "azurerm_resource_group" "network" {
  name     = "rg-network-project"
  location = "Australia East"
}

resource "azurerm_virtual_network" "network" {
  name                = "vnet-shared"
  resource_group_name = azurerm_resource_group.network.name
  location            = azurerm_resource_group.network.location
  address_space       = ["10.10.0.0/16"]
}

resource "azurerm_subnet" "app" {
  name                 = "snet-app"
  resource_group_name  = azurerm_resource_group.network.name
  virtual_network_name = azurerm_virtual_network.network.name
  address_prefixes     = ["10.10.1.0/24"]
}

Example `outputs.tf`:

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
  value = azurerm_subnet.app.id
}

Configure Project 1 to use its own remote state key:

key = "network/terraform.tfstate"

Initialize:

terraform init

Plan:

terraform plan

Apply:

terraform apply

Project 1 creates network resources and stores its state in the Azure Storage Account.

---

## 3. Review Project 2 Application Terraform Configurations

Project structure:

project-2-application/
    main.tf
    backend.tf

Project 2 uses a different state key:

key = "application/terraform.tfstate"

Example:

terraform {
  backend "azurerm" {
    resource_group_name  = "rg-terraform-state"
    storage_account_name = "YOURUNIQUESTORAGEACCOUNT"
    container_name       = "tfstate"
    key                  = "application/terraform.tfstate"
    use_azuread_auth     = true
  }
}

### Why use a different key?

Project 1 and Project 2 must maintain separate state files.

Example:

tfstate/
    network/terraform.tfstate
    application/terraform.tfstate

This separates the ownership and lifecycle of each project's infrastructure.

---

## 4. Execute Terraform Commands for Project 2, Verify and Clean Up Both Projects

In Project 2, configure a remote state data source.

data "terraform_remote_state" "network" {
  backend = "azurerm"

  config = {
    resource_group_name  = "rg-terraform-state"
    storage_account_name = "YOURUNIQUESTORAGEACCOUNT"
    container_name       = "tfstate"
    key                  = "network/terraform.tfstate"

    use_azuread_auth = true
  }
}

Now read Project 1 outputs:

data.terraform_remote_state.network.outputs.virtual_network_id

data.terraform_remote_state.network.outputs.subnet_id

Example output:

output "network_subnet_id" {
  value = data.terraform_remote_state.network.outputs.subnet_id
}

### Important security warning

A user who can read the remote state may potentially access more information than the outputs exposed through `terraform_remote_state`.

Do not use remote state as a general-purpose secret-sharing mechanism.

For sensitive cross-project information, consider a dedicated secure secret or configuration store.

### Project cleanup order

If Project 2 depends on Project 1:

1. Destroy Project 2 application resources.
2. Destroy Project 1 network resources.
3. Keep the shared backend storage account until both projects no longer need it.

Example:

cd project-2-application

terraform destroy

Then:

cd ../project-1-network

terraform destroy

### Section 21 Summary

You learned:

- Multiple Terraform projects.
- Separate state files.
- Shared remote backend.
- `terraform_remote_state`.
- Reading output values from another project.
- Network and application infrastructure separation.
- Project dependency and cleanup order.

---

# Section 22: Terraform State Commands

## 1. Terraform Show Command to Read Terraform Plan Files

### What is terraform show?

The `terraform show` command displays a human-readable representation of a Terraform plan or state file.

Syntax:

terraform show

For the current state:

terraform show

For a saved plan:

terraform show tfplan

For JSON output:

terraform show -json tfplan

### Why use terraform show?

- Review planned infrastructure changes.
- Inspect current state.
- Understand resource attributes.
- Troubleshoot infrastructure differences.

Example:

terraform plan -out=tfplan

terraform show tfplan

Important:

Plan and state files may contain sensitive values.

Protect them from unauthorized access.

---

## 2. Terraform Show Command to Read Terraform State Files

The Terraform state file contains the recorded information about managed resources.

Display the state:

terraform show

If you need the raw state file:

terraform state pull

This retrieves the current state and prints its JSON representation.

Important:

`terraform show` provides a readable representation.

`terraform state pull` returns the raw state representation.

Do not expose state contents publicly.

---

## 3. Terraform State List and Show Commands

### terraform state list

Lists resource addresses recorded in Terraform state.

Syntax:

terraform state list

Example output:

azurerm_resource_group.example

azurerm_virtual_network.example

azurerm_subnet.example

### terraform state show

Displays detailed information about a specific resource in state.

Syntax:

terraform state show RESOURCE_ADDRESS

Example:

terraform state show azurerm_resource_group.example

### Difference

| Command | Purpose |
|---|---|
| terraform state list | Lists resources in state |
| terraform state show | Displays one resource's state |
| terraform show | Displays the overall state in readable form |
| terraform state pull | Retrieves raw state JSON |

---

## 4. Terraform State mv Command

### What is terraform state mv?

The `terraform state mv` command changes the address of a resource in Terraform state.

It does not move the actual Azure resource.

Example:

Current resource address:

azurerm_resource_group.old

New resource address:

azurerm_resource_group.new

Command:

terraform state mv azurerm_resource_group.old azurerm_resource_group.new

### Why use state mv?

Suppose you rename a resource block in Terraform.

Before:

resource "azurerm_resource_group" "old" {
  name     = "rg-demo"
  location = "Australia East"
}

After:

resource "azurerm_resource_group" "new" {
  name     = "rg-demo"
  location = "Australia East"
}

If you only rename the block, Terraform may interpret it as removing the old address and creating a new resource.

Using `terraform state mv` updates the state address to match the new configuration.

### Important

- Back up state first.
- Confirm both addresses.
- Use the correct workspace.
- Coordinate state changes with your team.
- Do not run state manipulation commands casually in production.

---

## 5. Terraform State rm and replace-provider Commands

### terraform state rm

Removes a resource address from Terraform state.

Example:

terraform state rm azurerm_resource_group.example

Important:

This command does not destroy the actual Azure resource.

It only removes Terraform's tracking of that resource.

After removing it, Terraform may try to create another resource if the resource block remains in the configuration.

Use cases:

- Removing a resource from Terraform management.
- Preparing to import a resource elsewhere.
- Correcting state ownership.

### terraform state replace-provider

Changes the provider source address recorded in the state.

Syntax:

terraform state replace-provider OLD_PROVIDER NEW_PROVIDER

Example:

terraform state replace-provider hashicorp/oldprovider hashicorp/newprovider

Use this only when migrating provider addresses and after confirming that the replacement provider is compatible.

### Important difference

| Command | Purpose |
|---|---|
| state rm | Removes resource tracking |
| state mv | Changes resource address |
| state replace-provider | Changes provider source address in state |

---

## 6. Terraform State Push, Pull and Force-Unlock Commands

### terraform state pull

Downloads the current state from the configured backend and prints it.

Command:

terraform state pull

You can save a backup:

terraform state pull > terraform-state-backup.json

Protect the backup because it may contain sensitive information.

### terraform state push

Uploads a local state file to the configured backend.

Syntax:

terraform state push terraform.tfstate

Important:

- This is a sensitive operation.
- Terraform checks state lineage and serial numbers.
- Avoid `-force` unless you fully understand the consequences.
- Never overwrite a production state without a verified recovery plan.

### terraform force-unlock

Removes a state lock.

Syntax:

terraform force-unlock LOCK_ID

Use it only when:

- The original Terraform operation has stopped.
- The lock is stale.
- You have verified the lock belongs to the operation you intend to recover.

Do not use force-unlock while another Terraform operation is actively running.

### Why is force-unlock risky?

Removing a valid lock can allow multiple operations to modify the same state simultaneously.

---

## 7. Terraform Taint and Untaint Commands

### What is terraform taint?

Historically, `terraform taint` marked a resource as needing replacement during the next Terraform apply.

Example:

terraform taint azurerm_resource_group.example

Terraform marks the resource for replacement.

### Important modern recommendation

The `terraform taint` command is deprecated in modern Terraform versions.

Prefer the `-replace` option:

terraform plan -replace="azurerm_resource_group.example"

Apply the replacement plan:

terraform apply -replace="azurerm_resource_group.example"

### What is terraform untaint?

The historical `terraform untaint` command removed the tainted status from a resource.

Example:

terraform untaint azurerm_resource_group.example

Because taint/untaint are deprecated, use current plan and replacement workflows instead.

### Important

Replacing an Azure resource can cause downtime or data loss.

For production resources, check dependencies, backups and replacement behavior first.

---

## 8. Terraform Plan and Apply -target Option for Resource Targeting

### What is -target?

The `-target` option allows Terraform to focus a plan or apply operation on a specific resource or module address.

Example:

terraform plan -target="azurerm_resource_group.example"

Apply:

terraform apply -target="azurerm_resource_group.example"

### When can it be useful?

- Recovering from certain partial failures.
- Performing a carefully controlled operation.
- Troubleshooting a specific resource.
- Handling exceptional infrastructure situations.

### Important warning

`-target` is not recommended for normal everyday Terraform deployment workflows.

It can result in only part of the configuration being applied.

The resulting infrastructure may not represent the complete desired configuration.

After using `-target`, run a normal:

terraform plan

Review the complete plan and resolve any remaining changes.

### Section 22 Summary

You learned:

- `terraform show`.
- `terraform state list`.
- `terraform state show`.
- `terraform state mv`.
- `terraform state rm`.
- `terraform state replace-provider`.
- `terraform state pull`.
- `terraform state push`.
- `terraform force-unlock`.
- `terraform taint`.
- `terraform untaint`.
- Modern `-replace`.
- `-target` option.

---

# Important Terraform Functions – Quick Revision

| Function | Purpose | Example |
|---|---|---|
| length | Returns length | `length(["dev","prod"])` |
| lower | Converts to lowercase | `lower("AZURE")` |
| upper | Converts to uppercase | `upper("azure")` |
| substr | Extracts substring | `substr("Terraform", 0, 4)` |
| contains | Checks membership | `contains(["dev","prod"], "dev")` |
| lookup | Retrieves map value | `lookup(var.map, "dev", "default")` |
| keys | Returns map keys | `keys(var.map)` |
| values | Returns map values | `values(var.map)` |
| can | Checks whether expression succeeds | `can(regex("^[a-z]+$", "abc"))` |
| regex | Matches a regular expression | `regex("^[a-z]+$", "abc")` |

---

# Common Terraform Commands – Revision

## Basic commands

terraform init

terraform fmt

terraform validate

terraform plan

terraform apply

terraform destroy

## Variable commands

terraform plan -var="environment=dev"

terraform plan -var-file="dev.tfvars"

terraform plan -out=tfplan

terraform apply tfplan

## Output commands

terraform output

terraform output resource_group_name

terraform output -raw resource_group_name

terraform output -json

## State commands

terraform show

terraform state list

terraform state show azurerm_resource_group.example

terraform state pull

terraform state mv OLD_ADDRESS NEW_ADDRESS

terraform state rm RESOURCE_ADDRESS

terraform force-unlock LOCK_ID

## Replacement and targeting

terraform plan -replace="RESOURCE_ADDRESS"

terraform apply -replace="RESOURCE_ADDRESS"

terraform plan -target="RESOURCE_ADDRESS"

---

# Common Errors and Troubleshooting

## 1. Missing required variable

Error:

No value for required variable.

Reason:

The variable has no default and no value was supplied.

Solution:

terraform plan -var="resource_group_name=rg-demo"

Or use a variable file:

terraform plan -var-file="dev.tfvars"

## 2. Incorrect variable type

Error:

Invalid value for input variable.

Reason:

The provided value does not match the declared type.

Example:

variable "instance_count" {
  type = number
}

Correct:

instance_count = 2

Incorrect:

instance_count = "two"

## 3. Invalid map key

Error:

Invalid index.

Reason:

The requested key does not exist in the map.

Solution:

Use a valid key or the lookup function.

lookup(var.environment_locations, "dev", "Australia East")

## 4. Data source resource not found

Possible reasons:

- Incorrect resource name.
- Incorrect resource group.
- Wrong subscription.
- Insufficient permissions.
- Resource does not exist.

Verify:

az account show

az group list --output table

## 5. Backend initialization error

Possible reasons:

- Storage account does not exist.
- Container does not exist.
- Wrong resource group.
- Incorrect authentication.
- Insufficient Azure RBAC permissions.

Verify:

az storage account show --name YOURUNIQUESTORAGEACCOUNT --resource-group rg-terraform-state

## 6. Terraform state lock error

Possible reasons:

- Another Terraform operation is running.
- A previous operation failed and left a stale lock.
- A pipeline was interrupted.

Solution:

1. Check whether another operation is running.
2. Check the lock details.
3. Confirm the lock is stale.
4. Only then consider force-unlock.

## 7. Terraform wants to replace a resource unexpectedly

Possible reasons:

- A ForceNew attribute changed.
- Resource configuration was renamed.
- State and configuration do not match.
- A resource was modified outside Terraform.

Solution:

terraform plan

Review the proposed changes before applying.

Never approve an unexpected production replacement without understanding its impact.

---

# Interview Questions and Answers

## Q1. What are Terraform input variables?

Input variables allow users to provide dynamic values to Terraform configurations without hardcoding values.

## Q2. What is the difference between input variables and local values?

Input variables accept external values, whereas local values organize or calculate expressions inside the Terraform configuration.

## Q3. What is the difference between list and map?

A list is an ordered collection accessed by index. A map is a collection of key-value pairs accessed by key.

## Q4. What is a set?

A set is an unordered collection of unique values.

## Q5. What is a tuple?

A tuple is an ordered collection where different positions can have different data types.

## Q6. What is an object in Terraform?

An object is a structured type containing named attributes with specified types.

## Q7. What is terraform.tfvars?

It is a variable file that Terraform automatically loads to assign input variable values.

## Q8. What is the purpose of -var-file?

It allows users to load variable values from a specifically named variable file.

## Q9. What is the purpose of TF_VAR_?

It is the environment variable prefix used by Terraform to receive input variable values.

## Q10. What is a sensitive variable?

A variable marked `sensitive = true` is redacted in normal Terraform CLI output, but its value can still be stored in state and plan files.

## Q11. What is an output value?

An output value exposes selected information from Terraform configuration or managed resources.

## Q12. What is a splat expression?

A splat expression uses `[*]` to retrieve an attribute from multiple resource instances.

## Q13. What is a Terraform local value?

A local value assigns a name to an expression that can be reused within the configuration.

## Q14. What is a conditional expression?

It selects a value based on whether a condition is true or false.

Syntax:

condition ? true_value : false_value

## Q15. What is a data source?

A data source reads information about existing infrastructure without creating the remote object.

## Q16. What is Terraform remote state?

Remote state stores Terraform state in a remote backend, such as Azure Blob Storage.

## Q17. Why is state locking important?

State locking helps prevent simultaneous Terraform operations from modifying the same state.

## Q18. What is terraform_remote_state?

It allows one Terraform configuration to read output values from another Terraform configuration's state.

## Q19. What is terraform state list?

It lists the resource addresses tracked in the current Terraform state.

## Q20. What is terraform state show?

It displays detailed state information for a specified resource.

## Q21. Does terraform state rm delete the Azure resource?

No. It removes the resource from Terraform state tracking. It does not delete the actual Azure resource.

## Q22. What does terraform state mv do?

It changes a resource address in Terraform state without moving the actual cloud resource.

## Q23. What is terraform force-unlock?

It removes a Terraform state lock. It should only be used after confirming that the lock is stale.

## Q24. What is the modern alternative to terraform taint?

Use the `-replace` option with `terraform plan` or `terraform apply`.

## Q25. What is the purpose of -target?

It focuses a Terraform operation on a specific resource or module. It should be used only for exceptional cases, not normal deployments.

---

# Real-World Scenarios

## Scenario 1: Multiple Environments

Your company has development, testing and production environments.

Question:

How can you reuse the same Terraform configuration?

Answer:

Use input variables and separate variable files.

Example:

dev.tfvars
test.tfvars
prod.tfvars

Run:

terraform plan -var-file="dev.tfvars"

## Scenario 2: Store Database Password

You need to provide a database administrator password to Terraform.

Question:

Should you hardcode the password in main.tf?

Answer:

No. Use a sensitive input variable and a secure secret-management mechanism.

Remember that sensitive variables can still appear in state and plan files.

## Scenario 3: Create a Resource Group and Display Its ID

Question:

How can you display the ID of a resource group after deployment?

Answer:

Use an output block.

output "resource_group_id" {
  value = azurerm_resource_group.example.id
}

## Scenario 4: Reuse Existing Virtual Network

An Azure VNet already exists, and you want to create a subnet inside it.

Question:

Should you create the VNet again?

Answer:

No. Use the `azurerm_virtual_network` data source to read the existing VNet and reference its attributes.

## Scenario 5: Two Developers Working on One Project

Two developers need to work on the same Terraform infrastructure.

Question:

How can they avoid conflicting state changes?

Answer:

Use a shared remote backend with state locking and appropriate access control.

## Scenario 6: Two Separate Terraform Projects

Project 1 creates network infrastructure. Project 2 deploys application infrastructure.

Question:

How can Project 2 read the subnet ID from Project 1?

Answer:

Export the subnet ID as an output in Project 1 and read it using `terraform_remote_state` in Project 2.

## Scenario 7: Rename a Terraform Resource Block

You renamed a resource block, but Terraform plans to destroy and recreate the resource.

Question:

What can you do?

Answer:

Use `terraform state mv` to move the old state address to the new address, after verifying the configuration and resource identity.

## Scenario 8: Remove a Resource from Terraform Management

You want Terraform to stop managing a resource but keep it in Azure.

Question:

Which command can help?

Answer:

`terraform state rm`

Remember that this does not delete the actual Azure resource.

---

# Practical Revision Checklist

## Section 15 – Input Variables

- [ ] Define string variables.
- [ ] Define number variables.
- [ ] Define boolean variables.
- [ ] Define sensitive variables.
- [ ] Assign values through prompts.
- [ ] Use CLI `-var`.
- [ ] Generate a plan using `-out`.
- [ ] Override values using environment variables.
- [ ] Use terraform.tfvars.
- [ ] Use custom `.tfvars` files.
- [ ] Understand `.auto.tfvars`.
- [ ] Create list variables.
- [ ] Create map variables.
- [ ] Use lookup().
- [ ] Create object variables.
- [ ] Create tuple variables.
- [ ] Create set variables.
- [ ] Use variable validation.
- [ ] Practise Azure MySQL Flexible Server configuration.

## Section 16 – Output Values

- [ ] Create basic outputs.
- [ ] Display outputs using terraform output.
- [ ] Use the -raw option.
- [ ] Understand sensitive outputs.
- [ ] Use the -json option carefully.
- [ ] Create outputs with count.
- [ ] Understand splat expressions.
- [ ] Create outputs with for_each.
- [ ] Create list outputs.
- [ ] Create map outputs.
- [ ] Practise keys() and values().

## Section 17 – Local Values

- [ ] Define locals.
- [ ] Reference local values.
- [ ] Create common resource tags.
- [ ] Reuse local values in resources.
- [ ] Understand input variables vs local values.

## Section 18 – Conditional Expressions

- [ ] Understand condition ? true : false.
- [ ] Select VM sizes based on environment.
- [ ] Create development and production conditions.
- [ ] Use conditions in local values.

## Section 19 – Data Sources

- [ ] Read an existing resource group.
- [ ] Read an existing virtual network.
- [ ] Read the current Azure subscription.
- [ ] Reference data source attributes.
- [ ] Understand resource vs data source.

## Section 20 – Remote State

- [ ] Create an Azure Storage Account.
- [ ] Create a Blob Container.
- [ ] Configure the AzureRM backend.
- [ ] Initialize the backend.
- [ ] Understand state locking.
- [ ] Verify the remote state blob.
- [ ] Enable blob versioning.
- [ ] Understand state security.

## Section 21 – Remote State Data Source

- [ ] Create Project 1 network infrastructure.
- [ ] Configure Project 1 remote state.
- [ ] Export network outputs.
- [ ] Create Project 2.
- [ ] Configure a separate state key.
- [ ] Read Project 1 outputs using terraform_remote_state.
- [ ] Verify cross-project output values.
- [ ] Clean up projects in dependency order.

## Section 22 – State Commands

- [ ] Use terraform show.
- [ ] Use terraform state list.
- [ ] Use terraform state show.
- [ ] Use terraform state mv.
- [ ] Use terraform state rm.
- [ ] Understand replace-provider.
- [ ] Use terraform state pull.
- [ ] Understand terraform state push.
- [ ] Understand force-unlock.
- [ ] Understand taint and untaint deprecation.
- [ ] Use the modern -replace option.
- [ ] Understand the -target option.

---

# Final Revision: Important Concepts to Remember

1. `variable` defines input variables.
2. `var.name` references an input variable.
3. `locals` defines reusable local expressions.
4. `local.name` references a local value.
5. `output` exposes selected information.
6. `terraform output` displays output values.
7. `data` reads existing infrastructure.
8. `terraform.tfvars` is automatically loaded.
9. `-var-file` loads a specified variable file.
10. `TF_VAR_` provides variables through environment variables.
11. `count` creates instances using numeric indexes.
12. `for_each` creates instances using map keys or set values.
13. `[*]` is the splat expression.
14. `terraform_remote_state` reads outputs from another state.
15. Azure Blob Storage can store remote Terraform state.
16. State locking helps prevent concurrent state modifications.
17. `terraform state list` lists tracked resources.
18. `terraform state show` inspects one tracked resource.
19. `terraform state mv` changes a state address.
20. `terraform state rm` removes state tracking, not the actual resource.
21. `-replace` is preferred over deprecated taint workflows.
22. `-target` should be used carefully.
23. State and plan files must be protected because they can contain secrets.

# End of Sections 15–22