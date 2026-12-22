# Section 15: Terraform Input Variables – Complete Notes (Continuation)

## Lessons 71–80: List, Map, Functions, Validation and Sensitive Variables

---

# 71. Step-10: Terraform Input Variables – Review TF Configs for List Item

## 1. What is a List in Terraform?

A List is a collection data type that stores multiple values in a specific order.

Instead of defining multiple individual variables, we can store multiple related values inside one list variable.

For example, suppose we want to store multiple Azure regions:

```hcl
variable "locations" {
  type = list(string)

  default = [
    "Australia East",
    "Central India",
    "East US"
  ]
}
```

Here:

- `locations` is the variable name.
- `list(string)` defines a list containing string values.
- `default` provides the initial list values.

## 2. How to Access List Items

Terraform uses zero-based indexing to access list elements.

Example:

```hcl
var.locations[0]
```

Result:

```text
Australia East
```

Other examples:

```hcl
var.locations[1]
```

Result:

```text
Central India
```

```hcl
var.locations[2]
```

Result:

```text
East US
```

**Important:** List indexing starts from `0`, not `1`.

## 3. Different Ways to Define a List Variable

### A. List of Strings

```hcl
variable "environment_names" {
  type    = list(string)
  default = ["dev", "qa", "prod"]
}
```

### B. List of Numbers

```hcl
variable "ports" {
  type    = list(number)
  default = [80, 443, 8080]
}
```

### C. List of Booleans

```hcl
variable "monitoring_options" {
  type    = list(bool)
  default = [true, false, true]
}
```

## 4. Review Terraform Configuration Using a List

### variables.tf

```hcl
variable "locations" {
  description = "Azure deployment regions"
  type        = list(string)

  default = [
    "Australia East",
    "Central India",
    "East US"
  ]
}
```

### main.tf

```hcl
output "first_location" {
  value = var.locations[0]
}

output "second_location" {
  value = var.locations[1]
}

output "all_locations" {
  value = var.locations
}
```

### Execute Commands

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

Check the output:

```bash
terraform output
```

## 5. Why Do We Use Lists?

Real-world examples:

- Store multiple Azure regions.
- Store multiple VM names.
- Store allowed network ports.
- Store multiple application environments.
- Store multiple subnet CIDR ranges.

## 6. Important Points

- A list stores multiple values.
- List elements maintain their order.
- List indexing starts at zero.
- Elements normally follow the declared type constraint.
- We can access individual values using indexes.

---

# 72. Step-11: Terraform Input Variables – Create List Variable, Verify and CleanUp

## 1. Create a List Variable

Let's create a list variable containing multiple Azure virtual machine names.

### variables.tf

```hcl
variable "vm_names" {
  description = "List of Azure VM names"
  type        = list(string)

  default = [
    "dev-vm",
    "qa-vm",
    "prod-vm"
  ]
}
```

## 2. Reference the List Variable

### main.tf

```hcl
output "all_vm_names" {
  value = var.vm_names
}

output "first_vm_name" {
  value = var.vm_names[0]
}

output "second_vm_name" {
  value = var.vm_names[1]
}

output "total_vm_names" {
  value = length(var.vm_names)
}
```

## 3. Understand the length() Function

The `length()` function returns the number of elements in a collection.

Example:

```hcl
length(var.vm_names)
```

Output:

```text
3
```

Because the list contains three elements.

## 4. Override the List Using CLI

We can pass a list through the CLI using Terraform's expression syntax.

```bash
terraform plan -var='vm_names=["web-vm","app-vm","db-vm"]'
```

Terraform uses the supplied list instead of the default list.

## 5. Override the List Using terraform.tfvars

Create `terraform.tfvars`:

```hcl
vm_names = [
  "frontend-vm",
  "backend-vm",
  "database-vm"
]
```

Run:

```bash
terraform plan
```

Terraform automatically loads `terraform.tfvars`.

## 6. Practical Example: Create Multiple Azure Resource Groups

We can use `for_each` with a set of names to create multiple Resource Groups.

### variables.tf

```hcl
variable "resource_group_names" {
  type = set(string)

  default = [
    "rg-dev",
    "rg-qa",
    "rg-prod"
  ]
}

variable "location" {
  type    = string
  default = "Australia East"
}
```

### main.tf

```hcl
resource "azurerm_resource_group" "example" {
  for_each = var.resource_group_names

  name     = each.value
  location = var.location
}
```

**Important:** This example uses `set(string)` rather than `list(string)` because `for_each` accepts a set of strings directly.

If we use `list(string)`, we can convert it into a set:

```hcl
for_each = toset(var.resource_group_names)
```

## 7. Verify Resources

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

Check resources:

```bash
terraform state list
```

## 8. Clean Up

After completing the practical:

```bash
terraform destroy
```

Review the destruction plan before confirming.

## 9. Real-World Scenario

Suppose a company needs three Azure Resource Groups:

- Development
- QA
- Production

Instead of writing three separate resource blocks, we can use one resource block with `for_each`.

This makes the Terraform configuration reusable and easier to maintain.

---

# 73. Step-12: Terraform Input Variables – Review TF Configs for Maps Item

## 1. What is a Map in Terraform?

A Map is a collection of key-value pairs.

Each value is associated with a unique key.

For example:

```hcl
variable "resource_group_locations" {
  type = map(string)

  default = {
    dev  = "Australia East"
    qa   = "Central India"
    prod = "East US"
  }
}
```

Here:

| Key | Value |
|---|---|
| dev | Australia East |
| qa | Central India |
| prod | East US |

## 2. How to Access Map Values

We can access a map value using its key.

Example:

```hcl
var.resource_group_locations["dev"]
```

Output:

```text
Australia East
```

Another example:

```hcl
var.resource_group_locations["prod"]
```

Output:

```text
East US
```

We can also use dot notation for suitable simple keys:

```hcl
var.resource_group_locations.dev
```

Bracket notation is generally more flexible, particularly when keys contain special characters or are dynamically selected.

## 3. Map Variable Syntax

```hcl
variable "variable_name" {
  type = map(string)

  default = {
    key1 = "value1"
    key2 = "value2"
  }
}
```

## 4. Different Types of Maps

### A. Map of Strings

```hcl
variable "environment_locations" {
  type = map(string)

  default = {
    dev  = "Australia East"
    prod = "Central India"
  }
}
```

### B. Map of Numbers

```hcl
variable "vm_disk_sizes" {
  type = map(number)

  default = {
    dev  = 30
    prod = 128
  }
}
```

### C. Map of Booleans

```hcl
variable "environment_monitoring" {
  type = map(bool)

  default = {
    dev  = false
    prod = true
  }
}
```

## 5. Review Map Configuration

### variables.tf

```hcl
variable "environment_locations" {
  description = "Azure location for each environment"
  type        = map(string)

  default = {
    dev  = "Australia East"
    qa   = "Central India"
    prod = "East US"
  }
}
```

### main.tf

```hcl
output "development_location" {
  value = var.environment_locations["dev"]
}

output "production_location" {
  value = var.environment_locations["prod"]
}

output "all_environment_locations" {
  value = var.environment_locations
}
```

## 6. Map vs List

| Feature | List | Map |
|---|---|---|
| Structure | Ordered collection | Key-value collection |
| Access | Index | Key |
| Example | `["dev", "prod"]` | `{dev = "Australia", prod = "India"}` |
| Index starts at | 0 | Not applicable |
| Duplicate values | Allowed | Values can repeat; keys must be unique |
| Main use | Ordered values | Named configuration values |

## 7. Real-World Scenario

A DevOps engineer manages different VM sizes for different environments.

```hcl
variable "vm_sizes" {
  type = map(string)

  default = {
    dev  = "Standard_B2s"
    qa   = "Standard_B2s"
    prod = "Standard_D4s_v5"
  }
}
```

To access production VM size:

```hcl
var.vm_sizes["prod"]
```

Result:

```text
Standard_D4s_v5
```

This is useful when different environments require different configurations.

---

# 74. Step-13: Terraform Input Variables – lookup() Function

## 1. What is the lookup() Function?

The `lookup()` function retrieves a value from a map using a key.

It can also accept a default value to return when the requested key does not exist.

Syntax:

```hcl
lookup(map, key, default)
```

Parameters:

| Parameter | Meaning |
|---|---|
| map | Map from which we want a value |
| key | Key we want to search |
| default | Value returned if the key is missing |

## 2. Basic Example

```hcl
variable "vm_sizes" {
  type = map(string)

  default = {
    dev  = "Standard_B2s"
    prod = "Standard_D4s_v5"
  }
}
```

Use lookup:

```hcl
lookup(var.vm_sizes, "dev", "Standard_B1s")
```

Result:

```text
Standard_B2s
```

Because the `dev` key exists.

## 3. Example When the Key Does Not Exist

```hcl
lookup(var.vm_sizes, "qa", "Standard_B1s")
```

Result:

```text
Standard_B1s
```

Because the `qa` key does not exist, Terraform returns the default value.

## 4. Complete Configuration

### variables.tf

```hcl
variable "vm_sizes" {
  type = map(string)

  default = {
    dev  = "Standard_B2s"
    prod = "Standard_D4s_v5"
  }
}
```

### main.tf

```hcl
output "dev_vm_size" {
  value = lookup(var.vm_sizes, "dev", "Standard_B1s")
}

output "qa_vm_size" {
  value = lookup(var.vm_sizes, "qa", "Standard_B1s")
}
```

## 5. Output Explanation

| Environment | Map Key Exists? | Result |
|---|---|---|
| dev | Yes | Standard_B2s |
| prod | Yes | Standard_D4s_v5 |
| qa | No | Standard_B1s |

## 6. Why Do We Use lookup()?

Suppose we have different environments, but not every environment has a custom VM size.

Instead of writing separate conditions for every environment, we can use `lookup()` to provide a fallback value.

## 7. Important Difference: Direct Access vs lookup()

Direct access:

```hcl
var.vm_sizes["qa"]
```

If `qa` does not exist, Terraform produces an error.

Using lookup:

```hcl
lookup(var.vm_sizes, "qa", "Standard_B1s")
```

If `qa` does not exist, Terraform returns `Standard_B1s`.

**Interview point:** `lookup()` is useful when a map key may not exist and we want a default fallback value.

---

# 75. Step-14: Terraform Input Variables – Create Map Variables, Verify and CleanUp

## 1. Objective

Create a Terraform Map variable that stores Azure VM configuration for different environments.

We will define:

- Development VM configuration
- QA VM configuration
- Production VM configuration

## 2. Project Structure

```text
terraform-map-demo/
│
├── main.tf
├── variables.tf
└── outputs.tf
```

## 3. Define Map Variables

### variables.tf

```hcl
variable "vm_configuration" {
  description = "VM configuration for each environment"
  type        = map(string)

  default = {
    dev  = "Standard_B2s"
    qa   = "Standard_B2s"
    prod = "Standard_D4s_v5"
  }
}

variable "environment" {
  description = "Deployment environment"
  type        = string
  default     = "dev"
}
```

## 4. Reference the Map Variable

### main.tf

```hcl
output "selected_environment" {
  value = var.environment
}

output "selected_vm_size" {
  value = lookup(var.vm_configuration, var.environment, "Standard_B1s")
}
```

## 5. Execute Terraform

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

## 6. Override Environment

Run:

```bash
terraform plan -var="environment=prod"
```

Terraform retrieves the production VM size from the map.

Expected VM size:

```text
Standard_D4s_v5
```

## 7. Verify Output

```bash
terraform output
```

## 8. Clean Up

If the practical only contains outputs, there are no Azure resources to destroy.

If you add actual Azure resources, review and clean them up using:

```bash
terraform destroy
```

## 9. Real-World Scenario

A company uses different VM sizes for different environments.

Instead of creating multiple Terraform configurations, it defines a map of VM sizes.

The environment variable selects the correct size.

This approach makes infrastructure configuration easier to manage.

---

# 76. Step-15: Terraform Functions – length, substring, lower, upper and contains

Terraform provides built-in functions that help us manipulate strings, work with collections, and perform operations on values.

Let's understand the functions from the lesson.

## 1. length() Function

The `length()` function returns the number of elements in a collection or the number of characters in a string.

Syntax:

```hcl
length(value)
```

### Example A: String

```hcl
length("Terraform")
```

Result:

```text
9
```

### Example B: List

```hcl
length(["dev", "qa", "prod"])
```

Result:

```text
3
```

### Example C: Map

```hcl
length({
  dev  = "Australia East"
  prod = "Central India"
})
```

Result:

```text
2
```

## 2. substr() Function – Substring

Terraform uses the `substr()` function to extract part of a string.

Syntax:

```hcl
substr(string, offset, length)
```

Parameters:

- string: Original string.
- offset: Starting character position, beginning at zero.
- length: Number of characters to extract.

Example:

```hcl
substr("Terraform", 0, 4)
```

Result:

```text
Ter r
```

Without the space, the actual result is:

```text
Terr
```

Another example:

```hcl
substr("Terraform", 4, 5)
```

Result:

```text
form
```

The substring starts at index 4 and extracts five characters.

## 3. lower() Function

The `lower()` function converts all letters in a string into lowercase.

Syntax:

```hcl
lower(string)
```

Example:

```hcl
lower("TERRAFORM")
```

Result:

```text
terraform
```

Real-world example:

```hcl
output "environment_name" {
  value = lower("PRODUCTION")
}
```

Result:

```text
production
```

## 4. upper() Function

The `upper()` function converts all letters into uppercase.

Syntax:

```hcl
upper(string)
```

Example:

```hcl
upper("terraform")
```

Result:

```text
TERRAFORM
```

## 5. contains() Function

The `contains()` function checks whether a collection contains a particular value.

Syntax:

```hcl
contains(list, value)
```

It returns:

- `true` if the value exists.
- `false` if the value does not exist.

Example:

```hcl
contains(["dev", "qa", "prod"], "prod")
```

Result:

```text
true
```

Another example:

```hcl
contains(["dev", "qa", "prod"], "testing")
```

Result:

```text
false
```

**Important:** `contains()` is commonly used with lists, tuples, and sets. It is not a general-purpose map key lookup function.

## 6. Complete Terraform Functions Demo

### main.tf

```hcl
output "string_length" {
  value = length("Terraform")
}

output "substring_value" {
  value = substr("Terraform", 0, 4)
}

output "lowercase_value" {
  value = lower("PRODUCTION")
}

output "uppercase_value" {
  value = upper("terraform")
}

output "environment_exists" {
  value = contains(["dev", "qa", "prod"], "prod")
}
```

Execute:

```bash
terraform init
```

```bash
terraform plan
```

```bash
terraform apply
```

## 7. Function Summary

| Function | Purpose | Example |
|---|---|---|
| length() | Returns length | `length("Terraform")` |
| substr() | Extracts part of string | `substr("Terraform", 0, 4)` |
| lower() | Converts to lowercase | `lower("DEV")` |
| upper() | Converts to uppercase | `upper("dev")` |
| contains() | Checks collection membership | `contains(["dev","prod"], "dev")` |

## 8. Real-World Scenarios

- `length()`: Check the number of VM names or subnet entries.
- `substr()`: Extract part of a naming convention.
- `lower()`: Normalize resource names.
- `upper()`: Format labels or identifiers.
- `contains()`: Check whether an environment or permitted value exists.

---

# 77. Step-16: Terraform Input Variables – Validation Rules with OR and contains Function

## 1. What is Variable Validation?

Variable validation allows us to define rules that Terraform checks before using an input variable.

It helps prevent invalid values from being used in infrastructure configuration.

For example, suppose a company allows only these environments:

- dev
- qa
- prod

If someone enters `testing`, Terraform should reject the value.

## 2. Basic Validation Syntax

```hcl
variable "environment" {
  type = string

  validation {
    condition     = contains(["dev", "qa", "prod"], var.environment)
    error_message = "Environment must be dev, qa, or prod."
  }
}
```

## 3. Explanation

The condition:

```hcl
contains(["dev", "qa", "prod"], var.environment)
```

Checks whether the supplied value exists in the allowed list.

If the value exists, the condition returns true.

If it does not exist, Terraform reports the custom error message.

## 4. Using OR Operator

Terraform supports the logical OR operator:

```hcl
||
```

OR means that at least one condition must be true.

Example:

```hcl
variable "environment" {
  type = string

  validation {
    condition = (
      var.environment == "dev" ||
      var.environment == "qa" ||
      var.environment == "prod"
    )

    error_message = "Environment must be dev, qa, or prod."
  }
}
```

Here, Terraform accepts the value if any one of the three conditions is true.

## 5. Using contains() Instead of Multiple OR Conditions

We can simplify the same validation rule:

```hcl
variable "environment" {
  type = string

  validation {
    condition     = contains(["dev", "qa", "prod"], var.environment)
    error_message = "Environment must be dev, qa, or prod."
  }
}
```

Both approaches enforce the same allowed values.

## 6. Understanding OR vs AND

### OR Operator

```hcl
condition = (
  var.environment == "dev" ||
  var.environment == "prod"
)
```

At least one condition must be true.

### AND Operator

```hcl
condition = (
  length(var.environment) >= 3 &&
  length(var.environment) <= 10
)
```

Both conditions must be true.

## 7. Complete Practical Example

### variables.tf

```hcl
variable "environment" {
  description = "Allowed environment"
  type        = string

  validation {
    condition     = contains(["dev", "qa", "prod"], var.environment)
    error_message = "Only dev, qa, or prod environments are allowed."
  }
}
```

### main.tf

```hcl
output "selected_environment" {
  value = var.environment
}
```

### Test Valid Value

```bash
terraform plan -var="environment=prod"
```

Expected: Validation passes.

### Test Invalid Value

```bash
terraform plan -var="environment=testing"
```

Expected: Terraform reports a variable validation error.

## 8. Real-World Scenario

A company has a standard naming and deployment policy.

Only approved environments should be used.

By defining validation rules, the DevOps engineer prevents users from accidentally deploying resources with unsupported environment names.

---

# 78. Step-17: Terraform Input Variables – Validation Rules with regex and can Function

## 1. What is regex()?

The `regex()` function checks a string against a regular expression pattern.

Syntax:

```hcl
regex(pattern, string)
```

It returns the matching result when a match is found.

If there is no match, it produces an error.

Example:

```hcl
regex("^dev$", "dev")
```

This matches the complete string `dev`.

## 2. What is can()?

The `can()` function checks whether an expression can be evaluated without producing an error.

It returns:

- `true` if the expression can be evaluated successfully.
- `false` if the expression produces an error.

Syntax:

```hcl
can(expression)
```

Example:

```hcl
can(regex("^dev$", "dev"))
```

Result:

```text
true
```

Another example:

```hcl
can(regex("^dev$", "production"))
```

Result:

```text
false
```

## 3. Why Do We Use can() with regex()?

The `regex()` function produces an error if no match is found.

Inside a validation condition, we want an invalid string to result in a failed validation rather than an unexpected evaluation error.

We can use:

```hcl
can(regex(pattern, value))
```

This safely converts the match check into a Boolean result.

## 4. Practical Example: Validate Resource Group Name

Suppose we want to allow only lowercase letters, numbers, and hyphens.

Example variable:

```hcl
variable "resource_group_name" {
  description = "Resource Group name"
  type        = string

  validation {
    condition = can(
      regex("^[a-z0-9-]+$", var.resource_group_name)
    )

    error_message = "The name can contain only lowercase letters, numbers, and hyphens."
  }
}
```

Explanation:

| Pattern | Meaning |
|---|---|
| `^` | Beginning of the string |
| `[a-z]` | Lowercase letters |
| `0-9` | Numbers |
| `-` | Hyphen |
| `+` | One or more permitted characters |
| `$` | End of the string |

The pattern checks the entire string.

## 5. Test Valid Values

```bash
terraform plan -var="resource_group_name=rg-dev-123"
```

Expected: Validation passes.

## 6. Test Invalid Values

```bash
terraform plan -var="resource_group_name=RG-DEV-123"
```

Expected: Validation fails because uppercase letters are not permitted by the pattern.

Another invalid example:

```bash
terraform plan -var="resource_group_name=rg_dev"
```

Expected: Validation fails because underscore is not permitted.

## 7. Validate a Minimum and Maximum Length

We can combine regex with `length()`.

Example:

```hcl
variable "environment" {
  type = string

  validation {
    condition = (
      can(regex("^[a-z]+$", var.environment)) &&
      length(var.environment) >= 3 &&
      length(var.environment) <= 10
    )

    error_message = "Environment must contain 3 to 10 lowercase letters."
  }
}
```

This checks:

1. Only lowercase letters are allowed.
2. Minimum length is 3.
3. Maximum length is 10.

## 8. Real-World Scenario

A DevOps engineer wants to enforce a standard naming convention.

For example:

- `rg-dev`
- `rg-production`
- `rg-network-01`

Regex validation helps enforce naming rules before Terraform creates resources.

**Important Azure note:** This example illustrates Terraform input validation. Actual Azure Resource Group naming rules also apply, so the pattern must be adjusted to match Azure's service-specific naming requirements.

---

# 79. Step-18: Terraform Input Variables – Sensitive Introduction

## 1. What is a Sensitive Variable?

A sensitive variable contains information that should not normally be displayed in Terraform's CLI output.

Examples:

- Database passwords
- API tokens
- Application secrets
- Credentials
- Private keys

We can mark a variable as sensitive using:

```hcl
sensitive = true
```

## 2. Basic Syntax

```hcl
variable "database_password" {
  description = "Database administrator password"
  type        = string
  sensitive   = true
}
```

Terraform treats this variable as sensitive and redacts its value in normal output where supported.

## 3. Example: Database Password

### variables.tf

```hcl
variable "database_username" {
  description = "Database username"
  type        = string
}

variable "database_password" {
  description = "Database password"
  type        = string
  sensitive   = true
}
```

### main.tf

```hcl
output "database_username" {
  value = var.database_username
}

output "database_password" {
  value     = var.database_password
  sensitive = true
}
```

Notice that the output is also marked sensitive.

## 4. Pass a Sensitive Variable

For a demonstration, we can pass a test value using a CLI argument:

```bash
terraform plan -var="database_username=admin" -var="database_password=DemoPassword123!"
```

However, do not use this method for real credentials because command-line arguments may be exposed through shell history, logs, or process information.

Use a secure secret-management mechanism in real deployments.

## 5. Important: Sensitive Does Not Mean Encrypted

This is a very important interview concept.

When we define:

```hcl
sensitive = true
```

Terraform hides or redacts the value in normal CLI output where supported.

But it does not automatically encrypt the value in:

- Terraform state files
- Terraform plan files
- External logs
- Other systems that receive the value

Therefore, we must protect state and plan files.

## 6. How to Protect Sensitive Values

Recommended practices:

1. Use a secure secrets manager.
2. Restrict access to Terraform state.
3. Use encrypted remote state storage.
4. Avoid committing secrets to Git.
5. Protect pipeline logs and artifacts.
6. Use managed identities or workload identity where supported.

For Azure deployments, Azure Key Vault can be used to manage secrets.

## 7. Real-World Scenario

Suppose we deploy an Azure Database for PostgreSQL server.

The database requires an administrator password.

Instead of hardcoding it in `main.tf`, we define a sensitive input variable and securely provide its value during deployment.

This reduces accidental exposure in normal Terraform output, but state and plan protection are still required.

---

# 80. Step-19: Terraform Input Variables – Define Sensitive, Bool and Number Variables

## 1. Objective

In this lesson, we define three types of Terraform input variables:

1. Sensitive variable
2. Boolean variable
3. Number variable

These variable types help us manage different kinds of configuration values.

## 2. Sensitive Variable

A sensitive variable is used for confidential information.

Example:

```hcl
variable "database_password" {
  description = "Database administrator password"
  type        = string
  sensitive   = true
}
```

The `sensitive` argument marks the value as sensitive.

## 3. Boolean Variable

A Boolean variable stores either:

- true
- false

Example:

```hcl
variable "enable_monitoring" {
  description = "Enable monitoring"
  type        = bool
  default     = true
}
```

Use it in a configuration:

```hcl
output "monitoring_status" {
  value = var.enable_monitoring
}
```

Override it:

```bash
terraform plan -var="enable_monitoring=false"
```

**Important:** Boolean values should be supplied as Boolean expressions, not quoted strings.

Correct:

```hcl
enable_monitoring = true
```

Incorrect:

```hcl
enable_monitoring = "true"
```

## 4. Number Variable

A Number variable stores numeric values.

Example:

```hcl
variable "vm_count" {
  description = "Number of virtual machines"
  type        = number
  default     = 2
}
```

Reference the variable:

```hcl
output "vm_count" {
  value = var.vm_count
}
```

Override it:

```bash
terraform plan -var="vm_count=3"
```

## 5. Complete Example

### variables.tf

```hcl
variable "database_password" {
  description = "Database password"
  type        = string
  sensitive   = true
}

variable "enable_monitoring" {
  description = "Enable monitoring"
  type        = bool
  default     = true
}

variable "vm_count" {
  description = "Number of virtual machines"
  type        = number
  default     = 2
}
```

### main.tf

```hcl
output "monitoring_status" {
  value = var.enable_monitoring
}

output "virtual_machine_count" {
  value = var.vm_count
}

output "database_password" {
  value     = var.database_password
  sensitive = true
}
```

### Execute

```bash
terraform init
```

```bash
terraform validate
```

```bash
terraform plan -var="database_password=DemoPassword123!" -var="enable_monitoring=true" -var="vm_count=3"
```

The password above is only a demonstration value. Do not use real credentials in CLI arguments.

## 6. Variable Types Summary

| Variable Type | Example | Purpose |
|---|---|---|
| string | `"production"` | Text |
| number | `3` | Numeric value |
| bool | `true` | True or false |
| list(string) | `["dev", "prod"]` | Ordered collection |
| map(string) | `{dev = "Australia East"}` | Key-value collection |
| sensitive | `sensitive = true` | Marks a value as sensitive |

**Important:** Sensitive is not a data type. It is a variable argument that controls how Terraform handles the display of sensitive values.

## 7. Real-World Scenario

Suppose a company wants to deploy three VMs and enable monitoring.

It can define:

- `vm_count` as a number.
- `enable_monitoring` as a Boolean.
- `database_password` as a sensitive string.

The same Terraform configuration can then be reused with different values.

---

# Additional Revision: Important Terraform Functions

| Function | Purpose | Example |
|---|---|---|
| `length()` | Returns number of elements or characters | `length(var.vm_names)` |
| `substr()` | Extracts part of a string | `substr("Terraform", 0, 4)` |
| `lower()` | Converts text to lowercase | `lower("DEV")` |
| `upper()` | Converts text to uppercase | `upper("dev")` |
| `contains()` | Checks whether a collection contains a value | `contains(["dev","prod"], "dev")` |
| `lookup()` | Gets a map value with a fallback | `lookup(var.vm_sizes, "dev", "Standard_B1s")` |
| `regex()` | Finds a regular-expression match | `regex("^dev$", "dev")` |
| `can()` | Checks whether an expression evaluates without an error | `can(regex("^dev$", "dev"))` |

---

# Important Interview Questions – Lessons 71–80

## Q1. What is a List in Terraform?

A List is an ordered collection of values. We can access its elements using zero-based indexes.

Example:

```hcl
variable "names" {
  type    = list(string)
  default = ["dev", "qa", "prod"]
}
```

## Q2. What is a Map in Terraform?

A Map is a collection of key-value pairs.

Example:

```hcl
variable "locations" {
  type = map(string)

  default = {
    dev  = "Australia East"
    prod = "Central India"
  }
}
```

## Q3. What is the difference between a List and a Map?

A List uses numeric indexes, while a Map uses keys to access values.

## Q4. What is lookup()?

The `lookup()` function retrieves a value from a map using a key and returns a default value if the key does not exist.

## Q5. What does length() do?

It returns the number of elements in a collection or characters in a string.

## Q6. What does substr() do?

It extracts a portion of a string based on a starting position and length.

## Q7. What is the difference between lower() and upper()?

`lower()` converts a string to lowercase, while `upper()` converts a string to uppercase.

## Q8. What does contains() do?

It checks whether a collection contains a particular value and returns true or false.

## Q9. What is variable validation?

It allows us to define conditions that input values must satisfy before Terraform accepts them.

## Q10. What is the purpose of regex()?

It checks whether a string matches a regular-expression pattern.

## Q11. Why do we use can() with regex()?

`regex()` produces an error when no match exists. `can()` converts that evaluation result into true or false, which is useful in validation conditions.

## Q12. What is a sensitive variable?

A sensitive variable contains confidential information and is marked with `sensitive = true` to redact it in normal CLI output where supported.

## Q13. Does sensitive = true encrypt Terraform state?

No. Sensitive variables can still be stored in Terraform state and plan files. These files must be protected.

## Q14. What is a Boolean variable?

A Boolean variable stores either true or false.

## Q15. What is a Number variable?

A Number variable stores numeric values, such as VM counts, disk sizes, and capacity values.

---

# Practical Exercises

## Exercise 1: Create a List Variable

Create a variable named `server_names` with three values:

- web-server
- app-server
- db-server

Tasks:

1. Define the variable.
2. Display all values.
3. Display the first value.
4. Use `length()` to count the values.

## Exercise 2: Create a Map Variable

Create a map called `vm_sizes`:

| Environment | VM Size |
|---|---|
| dev | Standard_B2s |
| qa | Standard_B2s |
| prod | Standard_D4s_v5 |

Tasks:

1. Define the map.
2. Display the production VM size.
3. Use `lookup()` for the staging environment.
4. Set a default VM size if the key does not exist.

## Exercise 3: Use Terraform Functions

Write Terraform outputs using:

- length()
- substr()
- lower()
- upper()
- contains()

Verify the results with `terraform plan`.

## Exercise 4: Implement Validation

Create an environment variable that only accepts:

- dev
- qa
- prod

Test valid and invalid values.

## Exercise 5: Implement Regex Validation

Create a variable called `environment` that:

- Accepts lowercase letters only.
- Requires a minimum of 3 characters.
- Allows a maximum of 10 characters.

Use `regex()`, `can()`, and `length()`.

## Exercise 6: Sensitive, Boolean and Number Variables

Create:

- A sensitive database password.
- A Boolean monitoring variable.
- A number variable for VM count.

Test different values using CLI arguments.

---

# Final Revision Checklist

## List Variables

- [ ] Understand list(string).
- [ ] Understand list(number).
- [ ] Understand zero-based indexing.
- [ ] Create and access list values.
- [ ] Use length() with lists.

## Map Variables

- [ ] Understand key-value pairs.
- [ ] Create map(string).
- [ ] Access values using map keys.
- [ ] Understand lookup().
- [ ] Use default values with lookup().

## Terraform Functions

- [ ] length()
- [ ] substr()
- [ ] lower()
- [ ] upper()
- [ ] contains()
- [ ] lookup()
- [ ] regex()
- [ ] can()

## Variable Validation

- [ ] Understand validation blocks.
- [ ] Understand condition.
- [ ] Understand OR operator.
- [ ] Understand AND operator.
- [ ] Validate allowed environment names.
- [ ] Validate naming conventions using regex.

## Sensitive Variables

- [ ] Understand sensitive = true.
- [ ] Understand sensitive output.
- [ ] Understand state-file security.
- [ ] Understand secure secret handling.
- [ ] Define Boolean variables.
- [ ] Define Number variables.

---

# Final Summary

Lessons 71–80 introduce important Terraform variable capabilities.

1. **List:** Stores multiple ordered values.
2. **Map:** Stores key-value pairs.
3. **lookup():** Retrieves map values and supports fallback values.
4. **length():** Returns the length of strings or collections.
5. **substr():** Extracts part of a string.
6. **lower():** Converts text to lowercase.
7. **upper():** Converts text to uppercase.
8. **contains():** Checks whether a collection contains a value.
9. **Validation:** Prevents invalid input values.
10. **regex():** Checks string patterns.
11. **can():** Checks whether an expression can be evaluated without an error.
12. **Sensitive:** Redacts sensitive values in normal CLI output where supported.
13. **Bool:** Stores true or false.
14. **Number:** Stores numeric values.

**Most important interview concept:**

Terraform Input Variables allow us to create reusable infrastructure configurations. Lists and Maps organize configuration values, built-in functions manipulate those values, validation enforces input rules, and sensitive variables help prevent accidental exposure of confidential information in normal Terraform output.
