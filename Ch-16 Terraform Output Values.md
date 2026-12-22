# Section 16: Terraform Output Values – Complete Detailed Notes

**Lessons 91–98 | Output Values | 3 Demos**

## Learning Objectives

After completing this section, you will understand:

1. What Terraform Output Values are.
2. How to define basic output values.
3. How to execute and verify Terraform outputs.
4. How to work with sensitive output values.
5. How to use `terraform output -json`.
6. How to use `count` with output values.
7. What a Splat Expression is.
8. How to use `for_each` with output values.
9. How to create list and map outputs.
10. How to use Terraform `keys()` and `values()` functions.

---

# 91. Step-00: Output Values Introduction

## 1. What are Terraform Output Values?

Terraform Output Values allow us to display important information about resources after Terraform creates or manages them.

For example, suppose we create an Azure Virtual Machine using Terraform.

After deployment, we may want to know:

- VM name
- VM ID
- Public IP address
- Private IP address
- Resource Group name
- Virtual Network name
- Subnet ID

Instead of manually searching for these values in the Azure Portal, we can define Terraform output blocks.

**Output values help us retrieve and display resource information after deployment.**

## 2. Why Do We Use Output Values?

Consider this scenario:

You create an Azure Virtual Machine using Terraform.

Terraform successfully creates the VM, but you need its public IP address to connect through SSH.

You can define an output:

```hcl
output "vm_public_ip" {
  description = "Public IP address of the VM"
  value       = azurerm_public_ip.vm_public_ip.ip_address
}
```

After applying Terraform, the public IP address is displayed.

This makes it easier to:
- Retrieve resource information.
- Share information between Terraform modules.
- Automate infrastructure deployments.
- Use resource attributes in scripts and CI/CD pipelines.
- Verify deployed infrastructure.

## 3. Output Block Syntax

General syntax:

```hcl
output "output_name" {
  description = "Description of the output"
  value       = expression
}
```

### Explanation

| Argument | Description |
|---|---|
| output | Defines an output block |
| output_name | Name of the output |
| description | Explains the output |
| value | Value or expression to display |
| sensitive | Prevents normal CLI display of sensitive output |
| depends_on | Specifies an explicit dependency when required |

The `value` argument is required.

## 4. Difference Between Input Variables and Output Values

This is an important interview question.

| Input Variables | Output Values |
|---|---|
| Pass values into Terraform | Expose values from Terraform |
| Defined using `variable` | Defined using `output` |
| Used to customize configurations | Used to retrieve important information |
| Example: VM size | Example: VM ID |
| Input to Terraform | Result from Terraform |

### Example

Input variable:

```hcl
variable "vm_name" {
  type    = string
  default = "dev-vm"
}
```

Output value:

```hcl
output "vm_name" {
  value = var.vm_name
}
```

Here:
- `variable` accepts a value.
- `output` displays that value.

## 5. Real-World Scenario

Suppose one Terraform configuration creates:

- Resource Group
- Virtual Network
- Subnet
- Public IP
- Virtual Machine

We can expose the important values:

```hcl
output "resource_group_name" {
  value = azurerm_resource_group.rg.name
}

output "virtual_network_name" {
  value = azurerm_virtual_network.vnet.name
}

output "subnet_id" {
  value = azurerm_subnet.subnet.id
}

output "vm_name" {
  value = azurerm_linux_virtual_machine.vm.name
}
```

These outputs help us verify the deployment and use the resulting information elsewhere.

---

# 92. Step-01: Create Basic Output Values and Review TF Configs

## 1. Objective

Create basic Terraform output values using simple input variables.

For this demonstration, we will create outputs without deploying Azure infrastructure.

## 2. Project Structure

```text
terraform-output-demo/
│
├── main.tf
├── variables.tf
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
  description = "Azure deployment region"
  type        = string
  default     = "Australia East"
}

variable "vm_name" {
  description = "Virtual machine name"
  type        = string
  default     = "dev-vm"
}
```

### Explanation

We have defined three input variables:

- `environment`: Stores the environment name.
- `location`: Stores the Azure region.
- `vm_name`: Stores the VM name.

## 4. Create outputs.tf

```hcl
output "environment_name" {
  description = "Current deployment environment"
  value       = var.environment
}

output "azure_location" {
  description = "Azure deployment location"
  value       = var.location
}

output "virtual_machine_name" {
  description = "Virtual machine name"
  value       = var.vm_name
}
```

### Explanation

`output "environment_name"` defines the output name.

`value = var.environment` retrieves the value from the input variable.

Similarly, the other outputs retrieve the location and VM name.

## 5. Create main.tf

For this example, `main.tf` can contain the Terraform settings:

```hcl
terraform {
  required_version = ">= 1.0.0"
}
```

## 6. Initialize Terraform

```bash
terraform init
```

Terraform initializes the working directory.

## 7. Format Configuration

```bash
terraform fmt
```

This formats the Terraform configuration files.

## 8. Validate Configuration

```bash
terraform validate
```

Expected result:

```text
Success! The configuration is valid.
```

## 9. Generate Terraform Plan

```bash
terraform plan
```

Terraform evaluates the output values.

Because this configuration does not create any resources, the plan should not propose cloud infrastructure changes.

## 10. Apply Configuration

```bash
terraform apply
```

Confirm the operation if prompted.

Expected output:

```text
environment_name = "dev"
azure_location = "Australia East"
virtual_machine_name = "dev-vm"
```

## 11. Important Concept

Output values can expose:

1. Input variable values.
2. Resource attributes.
3. Function results.
4. Lists and maps.
5. Calculated expressions.

Output values are not limited to Azure resources.

---

# 93. Step-02: Execute TF Commands, Verify and Learn About terraform output Command

## 1. Objective

Learn how to retrieve output values using Terraform CLI commands.

In the previous lesson, we defined output blocks.

Now we will learn how to access them after applying the configuration.

## 2. What is terraform output?

The `terraform output` command displays the root module's output values from Terraform state.

Syntax:

```bash
terraform output
```

It displays all root module outputs.

## 3. Display All Output Values

```bash
terraform output
```

Example:

```text
environment_name = "dev"
azure_location = "Australia East"
virtual_machine_name = "dev-vm"
```

## 4. Display a Specific Output

Suppose you only want the VM name.

Run:

```bash
terraform output virtual_machine_name
```

Expected result:

```text
"dev-vm"
```

Similarly:

```bash
terraform output environment_name
```

```bash
terraform output azure_location
```

## 5. Use terraform output -raw

The `-raw` option displays a primitive output value without JSON-style string formatting.

Example:

```bash
terraform output -raw virtual_machine_name
```

Expected result:

```text
dev-vm
```

It is useful when passing a single string output into shell scripts.

Example:

```bash
VM_NAME=$(terraform output -raw virtual_machine_name)
```

Display it:

```bash
echo "$VM_NAME"
```

Note: `-raw` is suitable for primitive values such as strings, numbers and Boolean values. It is not suitable for complex list or object outputs.

## 6. Understand Terraform State

Terraform stores output values in its state.

You can inspect the state using:

```bash
terraform show
```

You can also inspect the raw state file:

```bash
terraform state pull
```

Be careful: state may contain sensitive values, even when they are marked as sensitive.

Do not share or commit state files containing secrets.

## 7. What Happens When We Change an Input Variable?

Suppose we change:

```hcl
variable "environment" {
  type    = string
  default = "production"
}
```

Run:

```bash
terraform apply
```

Then:

```bash
terraform output environment_name
```

The output now reflects the updated value.

## 8. Important Commands Revision

| Command | Purpose |
|---|---|
| terraform init | Initialize working directory |
| terraform fmt | Format Terraform files |
| terraform validate | Validate configuration |
| terraform plan | Review planned changes |
| terraform apply | Apply configuration |
| terraform output | Display all outputs |
| terraform output NAME | Display one output |
| terraform output -raw NAME | Display a primitive value |
| terraform output -json | Display outputs as JSON |

---

# 94. Step-03: Output Values with Sensitive Flag and terraform output -json

## 1. What is a Sensitive Output?

Sometimes Terraform outputs contain confidential information.

Examples:

- Database password
- Administrator password
- API token
- Access key
- Connection string
- Private credentials

We do not want these values displayed normally in terminal output.

Terraform provides the `sensitive` argument.

## 2. Sensitive Output Syntax

```hcl
output "database_password" {
  description = "Database administrator password"
  value       = var.database_password
  sensitive   = true
}
```

### Explanation

`sensitive = true` tells Terraform to redact the output in normal CLI display.

Example:

```text
database_password = <sensitive>
```

The actual value is not shown in the normal output.

## 3. Complete Example

### variables.tf

```hcl
variable "database_username" {
  type    = string
  default = "dbadmin"
}

variable "database_password" {
  type      = string
  sensitive = true
}
```

### outputs.tf

```hcl
output "database_username" {
  value = var.database_username
}

output "database_password" {
  value     = var.database_password
  sensitive = true
}
```

## 4. Provide Password Through Environment Variable

On Linux:

```bash
export TF_VAR_database_password='Example-Strong-Password!'
```

Terraform automatically recognizes the environment variable:

`TF_VAR_database_password`

The variable name after `TF_VAR_` must match the Terraform variable name.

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

Expected output:

```text
database_username = "dbadmin"
database_password = <sensitive>
```

## 6. What is terraform output -json?

Terraform can return all root module outputs in JSON format.

Command:

```bash
terraform output -json
```

Example:

```json
{
  "database_username": {
    "sensitive": false,
    "type": "string",
    "value": "dbadmin"
  },
  "database_password": {
    "sensitive": true,
    "type": "string",
    "value": "Example-Strong-Password!"
  }
}
```

**Important:** JSON output includes the actual value of sensitive outputs. Do not assume that `sensitive = true` protects the value when using `terraform output -json`.

The JSON output is intended for automation and programmatic processing, but it must be handled securely.

## 7. Difference Between terraform output and terraform output -json

| Command | Result |
|---|---|
| terraform output | Human-readable output |
| terraform output NAME | One specific output |
| terraform output -raw NAME | Raw primitive value |
| terraform output -json | Machine-readable JSON containing output metadata and values |

## 8. Important Security Concept

A sensitive output does not encrypt the value or remove it from Terraform state.

Sensitive marking mainly controls how Terraform displays values.

The value may still be present in:
- Terraform state.
- State backups.
- Saved plan files.
- JSON output.
- Other systems receiving the value.

### Security Best Practices

- Never commit passwords to GitHub.
- Protect Terraform state files.
- Use a secure remote backend.
- Restrict state access through permissions.
- Use Azure Key Vault or an appropriate secrets-management solution.
- Avoid printing secrets in CI/CD logs.
- Use environment variables or secure pipeline secret variables to provide credentials.

Remove the temporary password from your current shell after the practical:

```bash
unset TF_VAR_database_password
```

---

# 95. Step-04: Output Values with Meta-Argument count and Splat Expression

## 1. What is count?

`count` is a Terraform meta-argument used to create multiple instances of the same resource.

For example, suppose you want to create three Azure Resource Groups.

Instead of writing three separate resource blocks, you can use one resource block with `count`.

## 2. count Syntax

```hcl
resource "resource_type" "resource_name" {
  count = 3

  # Resource configuration
}
```

Terraform creates three resource instances.

Their indexes are:

- 0
- 1
- 2

## 3. Practical Example: Multiple Azure Resource Groups

### main.tf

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

variable "resource_group_names" {
  type = list(string)

  default = [
    "rg-count-dev",
    "rg-count-qa",
    "rg-count-prod"
  ]
}

resource "azurerm_resource_group" "example" {
  count    = length(var.resource_group_names)
  name     = var.resource_group_names[count.index]
  location = "Australia East"
}
```

### Explanation

`count = length(var.resource_group_names)`

The list contains three names, so Terraform creates three Resource Groups.

`count.index`

Returns the current instance index.

For example:

| count.index | Resource Group |
|---|---|
| 0 | rg-count-dev |
| 1 | rg-count-qa |
| 2 | rg-count-prod |

## 4. Output a Resource Using count

Add:

```hcl
output "first_resource_group" {
  value = azurerm_resource_group.example[0].name
}
```

This retrieves the first Resource Group name.

## 5. What is a Splat Expression?

A Splat Expression helps us retrieve the same attribute from multiple resource instances.

Instead of accessing resources individually, we can retrieve their attributes together.

Syntax:

```hcl
resource_type.resource_name[*].attribute
```

Example:

```hcl
output "resource_group_names" {
  value = azurerm_resource_group.example[*].name
}
```

Expected output:

```text
resource_group_names = [
  "rg-count-dev",
  "rg-count-qa",
  "rg-count-prod"
]
```

The `[*]` expression collects the `name` attribute from all instances.

## 6. Difference Between count.index and Splat Expression

| count.index | Splat Expression |
|---|---|
| Represents the current resource index | Retrieves an attribute from multiple instances |
| Used inside resource configuration | Commonly used in output expressions |
| Returns one index | Returns a collection of values |
| Example: count.index | Example: resource.example[*].name |

## 7. Another Example: Public IP Addresses

```hcl
output "public_ip_addresses" {
  value = azurerm_public_ip.example[*].ip_address
}
```

This retrieves the IP addresses from all instances of the Public IP resource.

## 8. Important Notes

- `count` creates multiple instances using numeric indexes.
- `count.index` starts at zero.
- `length()` can determine the number of instances.
- Splat expressions collect attributes from multiple instances.
- When using `count`, Terraform treats the resource instances as a list.

---

# 96. Step-05: Output Values with Meta-Argument for_each and For Expression – Introduction

## 1. What is for_each?

`for_each` is a Terraform meta-argument used to create multiple instances of a resource using a map or a set of strings.

Example:

```hcl
resource "azurerm_resource_group" "example" {
  for_each = var.resource_group_names

  name     = each.key
  location = "Australia East"
}
```

## 2. Difference Between count and for_each

| count | for_each |
|---|---|
| Uses a number | Uses a map or set of strings |
| Identifies instances using numeric indexes | Identifies instances using keys |
| Uses count.index | Uses each.key and each.value |
| Can be sensitive to list position changes | Uses stable instance keys |
| Example: count = 3 | Example: for_each = var.environments |

## 3. Understanding each.key and each.value

Suppose we define:

```hcl
variable "environment_locations" {
  type = map(string)

  default = {
    dev  = "Australia East"
    qa   = "Central India"
    prod = "East US"
  }
}
```

When using `for_each`:

| each.key | each.value |
|---|---|
| dev | Australia East |
| qa | Central India |
| prod | East US |

- `each.key` returns the current map key.
- `each.value` returns the associated map value.

## 4. Create Azure Resource Groups Using for_each

```hcl
resource "azurerm_resource_group" "environment" {
  for_each = var.environment_locations

  name     = "rg-${each.key}"
  location = each.value
}
```

Terraform creates:

- rg-dev in Australia East
- rg-qa in Central India
- rg-prod in East US

## 5. What is a For Expression?

A For Expression allows us to iterate over a collection and construct a new collection.

General syntax:

```hcl
[for item in collection : expression]
```

Example:

```hcl
[for name in ["dev", "qa", "prod"] : upper(name)]
```

Result:

```hcl
[
  "DEV",
  "QA",
  "PROD"
]
```

## 6. For Expression with Maps

Example:

```hcl
{
  for key, value in var.environment_locations :
  key => upper(value)
}
```

Result:

```hcl
{
  dev  = "AUSTRALIA EAST"
  qa   = "CENTRAL INDIA"
  prod = "EAST US"
}
```

## 7. For Expression vs Splat Expression

| Splat Expression | For Expression |
|---|---|
| Short way to collect attributes from collections of similar objects | Flexible way to transform or filter collections |
| Commonly used with resources created using count | Can work with lists, sets, maps and other collections |
| Example: resource.example[*].name | Example: [for item in var.items : upper(item)] |

### Important

For `count` resources, splat expressions are especially convenient.

For `for_each` resources, the resource instances are represented as a map, so use a For Expression to transform their attributes into a list or another map.

---

# 97. Step-06: Create List Outputs

## 1. What is a List Output?

A List Output returns multiple values in an ordered collection.

For example, we may want to retrieve:

- All Resource Group names.
- All VM names.
- All Public IP addresses.
- All subnet IDs.

Instead of defining a separate output for each resource, we can return a list.

## 2. Basic List Output

```hcl
variable "environment_names" {
  type = list(string)

  default = [
    "dev",
    "qa",
    "prod"
  ]
}

output "environment_list" {
  value = var.environment_names
}
```

Expected output:

```text
environment_list = [
  "dev",
  "qa",
  "prod"
]
```

## 3. List Output with count

Using the Azure Resource Group example from Lesson 95:

```hcl
output "resource_group_names" {
  description = "All created Resource Group names"
  value       = azurerm_resource_group.example[*].name
}
```

The output contains all Resource Group names.

## 4. List Output with for_each

For resources created with `for_each`, use a For Expression:

```hcl
output "resource_group_names" {
  value = [for rg in azurerm_resource_group.environment : rg.name]
}
```

This returns a list of Resource Group names.

## 5. List Output with a Condition

We can filter values using an `if` condition.

Example:

```hcl
variable "environment_names" {
  type = list(string)

  default = [
    "dev",
    "qa",
    "prod"
  ]
}

output "non_production_environments" {
  value = [for env in var.environment_names : env if env != "prod"]
}
```

Expected result:

```text
[
  "dev",
  "qa"
]
```

The `if` condition filters out `prod`.

## 6. Transform List Values

Example:

```hcl
output "uppercase_environments" {
  value = [for env in var.environment_names : upper(env)]
}
```

Result:

```text
[
  "DEV",
  "QA",
  "PROD"
]
```

## 7. Verify List Outputs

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

Display outputs:

```bash
terraform output
```

Get the list in JSON format:

```bash
terraform output -json
```

---

# 98. Step-07: Create Map Outputs and Use keys() and values() Functions

## 1. What is a Map Output?

A Map Output returns key-value pairs.

For example, suppose we have three environments:

- dev
- qa
- prod

Each environment has a different Azure location.

We can represent this information using a map.

## 2. Create a Map Variable

### variables.tf

```hcl
variable "environment_locations" {
  description = "Azure regions for each environment"
  type        = map(string)

  default = {
    dev  = "Australia East"
    qa   = "Central India"
    prod = "East US"
  }
}
```

## 3. Create Map Output

### outputs.tf

```hcl
output "environment_locations" {
  description = "Environment and Azure region mapping"
  value       = var.environment_locations
}
```

Expected output:

```text
environment_locations = {
  "dev"  = "Australia East"
  "prod" = "East US"
  "qa"   = "Central India"
}
```

## 4. What is keys() Function?

The `keys()` function returns all keys from a map.

Syntax:

```hcl
keys(map)
```

Example:

```hcl
output "environment_names" {
  value = keys(var.environment_locations)
}
```

Expected result:

```text
[
  "dev",
  "prod",
  "qa"
]
```

Terraform returns map keys in lexicographical order.

## 5. What is values() Function?

The `values()` function returns all values from a map.

Syntax:

```hcl
values(map)
```

Example:

```hcl
output "azure_regions" {
  value = values(var.environment_locations)
}
```

Expected result:

```text
[
  "Australia East",
  "East US",
  "Central India"
]
```

The values correspond to the map keys in the same sorted-key order.

## 6. Difference Between keys() and values()

| Function | Purpose | Example result |
|---|---|---|
| keys() | Returns map keys | dev, prod, qa |
| values() | Returns map values | Australia East, East US, Central India |

## 7. Access One Map Value

We can retrieve one value using its key.

Example:

```hcl
output "dev_location" {
  value = var.environment_locations["dev"]
}
```

Expected output:

```text
Australia East
```

We can also access it using:

```hcl
var.environment_locations.dev
```

Bracket notation is particularly useful when keys contain characters that are not suitable for attribute notation.

## 8. Use keys() and values() with Resource Outputs

Suppose we create Resource Groups using `for_each`:

```hcl
resource "azurerm_resource_group" "environment" {
  for_each = var.environment_locations

  name     = "rg-${each.key}"
  location = each.value
}
```

Now create the following outputs:

```hcl
output "resource_group_names" {
  value = keys(azurerm_resource_group.environment)
}
```

```hcl
output "resource_group_locations" {
  value = values(azurerm_resource_group.environment)[*].location
}
```

The first output returns the instance keys.

The second returns the locations from the resource instances.

An alternative using a For Expression is:

```hcl
output "resource_group_details" {
  value = {
    for key, rg in azurerm_resource_group.environment :
    key => {
      name     = rg.name
      location = rg.location
      id       = rg.id
    }
  }
}
```

This returns a map containing detailed information about each Resource Group.

## 9. Complete Example

### variables.tf

```hcl
variable "environment_locations" {
  type = map(string)

  default = {
    dev  = "Australia East"
    qa   = "Central India"
    prod = "East US"
  }
}
```

### main.tf

```hcl
terraform {
  required_version = ">= 1.0.0"
}
```

### outputs.tf

```hcl
output "complete_map" {
  value = var.environment_locations
}

output "environment_keys" {
  value = keys(var.environment_locations)
}

output "environment_values" {
  value = values(var.environment_locations)
}

output "dev_region" {
  value = var.environment_locations["dev"]
}

output "environment_count" {
  value = length(var.environment_locations)
}
```

## 10. Execute Terraform Commands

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

Verify all outputs:

```bash
terraform output
```

Verify only the keys:

```bash
terraform output environment_keys
```

Verify only the values:

```bash
terraform output environment_values
```

Get JSON output:

```bash
terraform output -json
```

---

# Complete Practical Demo: Azure Resource Groups with count and for_each

This practical combines the important concepts from Lessons 95–98.

## Objective

Create multiple Azure Resource Groups and expose their details through Terraform outputs.

## Project Structure

```text
terraform-output-practical/
│
├── main.tf
├── variables.tf
└── outputs.tf
```

## Step 1: Create variables.tf

```hcl
variable "location" {
  description = "Default Azure location"
  type        = string
  default     = "Australia East"
}

variable "environment_locations" {
  description = "Environment and region mapping"
  type        = map(string)

  default = {
    dev  = "Australia East"
    qa   = "Central India"
    prod = "East US"
  }
}

variable "test_resource_groups" {
  description = "Resource Groups created using count"
  type        = list(string)

  default = [
    "rg-count-dev",
    "rg-count-qa"
  ]
}
```

## Step 2: Create main.tf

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

resource "azurerm_resource_group" "count_example" {
  count    = length(var.test_resource_groups)
  name     = var.test_resource_groups[count.index]
  location = var.location
}

resource "azurerm_resource_group" "foreach_example" {
  for_each = var.environment_locations

  name     = "rg-foreach-${each.key}"
  location = each.value
}
```

## Step 3: Create outputs.tf

```hcl
output "count_resource_group_names" {
  value = azurerm_resource_group.count_example[*].name
}

output "foreach_resource_group_names" {
  value = [for rg in azurerm_resource_group.foreach_example : rg.name]
}

output "foreach_resource_group_ids" {
  value = {
    for key, rg in azurerm_resource_group.foreach_example :
    key => rg.id
  }
}

output "environment_keys" {
  value = keys(var.environment_locations)
}

output "environment_locations" {
  value = values(var.environment_locations)
}

output "resource_group_details" {
  value = {
    for key, rg in azurerm_resource_group.foreach_example :
    key => {
      name     = rg.name
      location = rg.location
      id       = rg.id
    }
  }
}
```

## Step 4: Initialize

```bash
terraform init
```

## Step 5: Format

```bash
terraform fmt
```

## Step 6: Validate

```bash
terraform validate
```

## Step 7: Generate Plan

```bash
terraform plan
```

Review the resources before deployment.

## Step 8: Apply

```bash
terraform apply
```

Confirm the operation.

## Step 9: Verify Outputs

```bash
terraform output
```

Get the Resource Group names created using count:

```bash
terraform output count_resource_group_names
```

Get the Resource Group names created using for_each:

```bash
terraform output foreach_resource_group_names
```

Get the map of Resource Group details:

```bash
terraform output resource_group_details
```

## Step 10: Verify Terraform State

```bash
terraform state list
```

You should see resource addresses similar to:

```text
azurerm_resource_group.count_example[0]
azurerm_resource_group.count_example[1]
azurerm_resource_group.foreach_example["dev"]
azurerm_resource_group.foreach_example["prod"]
azurerm_resource_group.foreach_example["qa"]
```

## Step 11: Clean Up

Review the destroy plan:

```bash
terraform plan -destroy
```

Destroy the lab resources:

```bash
terraform destroy
```

Confirm the deletion.

---

# Important Terraform Functions and Expressions Revision

| Function / Expression | Purpose | Example |
|---|---|---|
| length() | Returns number of elements | length(var.names) |
| keys() | Returns map keys | keys(var.my_map) |
| values() | Returns map values | values(var.my_map) |
| upper() | Converts text to uppercase | upper("dev") |
| lower() | Converts text to lowercase | lower("DEV") |
| contains() | Checks whether a collection contains a value | contains(var.names, "dev") |
| [*] | Splat expression | resource.example[*].name |
| for | Iterates over a collection | [for x in var.names : upper(x)] |
| each.key | Current for_each key | each.key |
| each.value | Current for_each value | each.value |
| count.index | Current count index | count.index |

---

# Common Errors and Troubleshooting

## 1. Error: Unsupported Attribute

Incorrect:

```hcl
output "vm_ip" {
  value = azurerm_linux_virtual_machine.vm.ip_address
}
```

The VM resource does not expose a `ip_address` attribute in this form.

Correct approach: Retrieve the address from the Public IP resource:

```hcl
output "vm_ip" {
  value = azurerm_public_ip.vm_public_ip.ip_address
}
```

## 2. Error: Output Refers to an Undeclared Resource

Example:

```hcl
output "vm_name" {
  value = azurerm_linux_virtual_machine.my_vm.name
}
```

But the resource is declared as:

```hcl
resource "azurerm_linux_virtual_machine" "vm" {
  # Configuration
}
```

Correct:

```hcl
output "vm_name" {
  value = azurerm_linux_virtual_machine.vm.name
}
```

The resource reference must match the declared resource type and local name.

## 3. Error: No Output Values Found

Possible reasons:

- Output block is missing.
- Terraform has not applied the latest configuration.
- You are running the command in the wrong directory.
- You are using a different Terraform workspace or state.

Check:

```bash
terraform workspace show
```

Then verify:

```bash
terraform output
```

## 4. Error: Sensitive Output Display

If an output is marked:

```hcl
sensitive = true
```

Terraform hides it in normal CLI output.

This is expected behavior.

Do not try to make secrets non-sensitive just to display them.

## 5. Error: count and for_each Conflict

A single Terraform resource block cannot use both `count` and `for_each` simultaneously.

Use one of them depending on the requirement.

## 6. Error: Invalid for_each Argument

`for_each` requires a map or set of strings.

Example:

```hcl
for_each = toset(["dev", "qa", "prod"])
```

For a map:

```hcl
for_each = {
  dev  = "Australia East"
  prod = "East US"
}
```

Also, Terraform must know the collection's instance keys before remote resource creation. Do not depend on values that are unknown until apply to determine those keys.

---

# Interview Questions and Answers – Section 16

## Q1. What are Terraform Output Values?

Output values expose important information from Terraform configurations, such as resource IDs, names, IP addresses and calculated values.

## Q2. Why do we use output values?

To retrieve resource information, verify infrastructure deployments, support automation and share values between modules.

## Q3. What is the difference between Input Variables and Output Values?

Input variables pass information into Terraform, while output values expose information from Terraform.

## Q4. What is the purpose of terraform output?

It displays the root module's output values stored in Terraform state.

## Q5. What is terraform output -json?

It returns root module outputs in machine-readable JSON format, including their type, sensitivity metadata and value.

## Q6. What is the purpose of sensitive = true?

It tells Terraform to redact an output in normal CLI display.

It does not encrypt the value or remove it from Terraform state.

## Q7. Does terraform output -json show sensitive values?

Yes. The JSON output includes the actual sensitive value. Protect the command output and avoid exposing it in logs.

## Q8. What is count in Terraform?

`count` is a meta-argument used to create multiple instances of the same resource using a numeric count.

## Q9. What is count.index?

It returns the current resource instance index, starting from zero.

## Q10. What is a Splat Expression?

A Splat Expression retrieves the same attribute from multiple resource instances.

Example:

```hcl
azurerm_resource_group.example[*].name
```

## Q11. What is the difference between count and for_each?

`count` uses numeric indexes, while `for_each` uses map keys or unique set elements to identify instances.

## Q12. What are each.key and each.value?

`each.key` represents the current key, and `each.value` represents its associated value.

## Q13. What is a For Expression?

A For Expression iterates over a collection and produces a new list, set or map.

## Q14. Can we use Splat Expressions with for_each?

Splat expressions are not directly supported for resources represented as maps by `for_each`. Use a For Expression to collect their attributes.

## Q15. What is a List Output?

A List Output returns multiple values in an ordered collection.

## Q16. What is a Map Output?

A Map Output returns key-value pairs.

## Q17. What is the purpose of keys()?

It returns the keys from a map in lexicographical order.

## Q18. What is the purpose of values()?

It returns the values from a map in the corresponding key order.

## Q19. Can we use output values between Terraform modules?

Yes. A child module can expose values through output blocks, and a parent module can reference them using the module output reference.

Example:

```hcl
module.network.vnet_id
```

## Q20. Are output values stored in Terraform state?

Yes. Root module outputs are stored in Terraform state.

---

# Practical Interview Scenarios

## Scenario 1: You created five Azure VMs using Terraform. How will you display all five VM names?

If you used `count`:

```hcl
output "vm_names" {
  value = azurerm_linux_virtual_machine.vm[*].name
}
```

If you used `for_each`:

```hcl
output "vm_names" {
  value = [for vm in azurerm_linux_virtual_machine.vm : vm.name]
}
```

## Scenario 2: You created an Azure VM and need its Public IP address after deployment. What will you do?

Create an output that references the Public IP resource:

```hcl
output "vm_public_ip" {
  value = azurerm_public_ip.vm_public_ip.ip_address
}
```

## Scenario 3: Your Terraform configuration creates a database password. How will you protect it?

Mark the input variable and output as sensitive, use secure secret management, protect Terraform state and avoid printing the value in CI/CD logs.

```hcl
output "database_password" {
  value     = var.database_password
  sensitive = true
}
```

## Scenario 4: You created three Resource Groups using for_each. How will you retrieve all their names?

```hcl
output "resource_group_names" {
  value = [for rg in azurerm_resource_group.example : rg.name]
}
```

## Scenario 5: You want only the keys from a map variable. Which function will you use?

Use:

```hcl
keys(var.environment_locations)
```

## Scenario 6: You want only the values from a map variable. Which function will you use?

Use:

```hcl
values(var.environment_locations)
```

---

# Hands-on Revision Checklist

## Basic Output Values

- [ ] Understand output blocks.
- [ ] Define output values.
- [ ] Reference input variables in outputs.
- [ ] Reference resource attributes in outputs.
- [ ] Understand output descriptions.

## Terraform Output Commands

- [ ] Run terraform output.
- [ ] Retrieve one specific output.
- [ ] Use terraform output -raw.
- [ ] Use terraform output -json.
- [ ] Understand Terraform state outputs.

## Sensitive Output Values

- [ ] Understand sensitive = true.
- [ ] Define sensitive variables.
- [ ] Define sensitive outputs.
- [ ] Understand sensitive values in JSON output.
- [ ] Understand why Terraform state needs protection.

## count and Splat Expression

- [ ] Understand count.
- [ ] Understand count.index.
- [ ] Create multiple resources using count.
- [ ] Retrieve attributes using [*].
- [ ] Create list outputs from count resources.

## for_each and For Expressions

- [ ] Understand for_each.
- [ ] Understand each.key.
- [ ] Understand each.value.
- [ ] Create resources using maps and sets.
- [ ] Understand For Expressions.
- [ ] Convert resource maps into lists.

## List and Map Outputs

- [ ] Create list outputs.
- [ ] Create map outputs.
- [ ] Understand keys().
- [ ] Understand values().
- [ ] Access a map value using its key.
- [ ] Use For Expressions to create detailed maps.

---

# Final Summary – Section 16

| Lesson | Topic | Main Concept |
|---|---|---|
| 91 | Output Values Introduction | Understanding output blocks |
| 92 | Basic Output Values | Defining and referencing outputs |
| 93 | Terraform Output Command | Retrieving output values |
| 94 | Sensitive and JSON Outputs | Sensitive flag and JSON output |
| 95 | count and Splat Expression | Collecting attributes from multiple instances |
| 96 | for_each and For Expression | Working with resource maps |
| 97 | List Outputs | Returning multiple values |
| 98 | Map Outputs | Using keys() and values() |

## Most Important Concepts for Interviews

1. **Output:** Exposes information from Terraform.
2. **terraform output:** Retrieves root module outputs.
3. **sensitive = true:** Redacts normal CLI display but does not encrypt state.
4. **terraform output -json:** Returns machine-readable output, including sensitive values.
5. **count:** Creates multiple resource instances using numeric indexes.
6. **Splat Expression:** Retrieves an attribute from multiple instances.
7. **for_each:** Creates resources using map keys or set elements.
8. **For Expression:** Transforms and filters collections.
9. **List Output:** Returns an ordered collection of values.
10. **Map Output:** Returns key-value pairs.
11. **keys():** Returns map keys.
12. **values():** Returns map values.

**Section 16 completion target:** Understand all eight lessons and complete the practical Azure Resource Group deployment using both `count` and `for_each`. Always destroy lab resources after verification.