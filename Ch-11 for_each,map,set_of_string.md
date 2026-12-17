# Section 13: Terraform Meta-Argument for_each with Maps, Set of Strings and Chaining

## Course Topics

1. Step-01: Introduction to Meta-Argument for_each
2. Step-02: Meta-Argument for_each with Maps Demo
3. Step-03: for_each – Set of Strings Introduction and Terraform Console Command
4. Step-04: Implement for_each with Set of Strings
5. Step-05: for_each Chaining Introduction and Review Terraform Configurations
6. Step-06: Implement for_each Chaining

---

# 76. Step-01: Introduction to Meta-Argument for_each

## 1. What is for_each in Terraform?

`for_each` is a Terraform meta-argument used to create multiple instances of the same resource or module.

It works with:
- Maps
- Sets of strings

Suppose you want to create three Azure Resource Groups:

- Development
- Testing
- Production

Instead of creating three separate resource blocks, you can use one resource block with `for_each`.

## 2. Example Without for_each

```hcl
resource "azurerm_resource_group" "dev" {
  name     = "rg-dev"
  location = "Australia East"
}

resource "azurerm_resource_group" "test" {
  name     = "rg-test"
  location = "Australia East"
}

resource "azurerm_resource_group" "prod" {
  name     = "rg-prod"
  location = "Australia East"
}
```

Problem: We repeat the same resource configuration three times.

## 3. Example With for_each

```hcl
variable "resource_groups" {
  type = map(string)

  default = {
    dev  = "rg-dev"
    test = "rg-test"
    prod = "rg-prod"
  }
}

resource "azurerm_resource_group" "demo" {
  for_each = var.resource_groups

  name     = each.value
  location = "Australia East"
}
```

Terraform creates three Resource Groups.

## 4. Understand each.key and each.value

When using `for_each` with a map, Terraform provides two special values:

- `each.key`: The current map key.
- `each.value`: The value associated with the current key.

Example:

```hcl
resource_groups = {
  dev  = "rg-dev"
  test = "rg-test"
  prod = "rg-prod"
}
```

| each.key | each.value |
|---|---|
| dev | rg-dev |
| test | rg-test |
| prod | rg-prod |

You can use them in resource configuration:

```hcl
resource "azurerm_resource_group" "demo" {
  for_each = var.resource_groups

  name     = each.value
  location = "Australia East"

  tags = {
    Environment = each.key
  }
}
```

## 5. Resource Addresses with for_each

Terraform identifies resources using their map keys.

```text
azurerm_resource_group.demo["dev"]
azurerm_resource_group.demo["test"]
azurerm_resource_group.demo["prod"]
```

Compare with count:

```text
azurerm_resource_group.demo[0]
azurerm_resource_group.demo[1]
azurerm_resource_group.demo[2]
```

## 6. Difference Between count and for_each

| count | for_each |
|---|---|
| Uses numeric indexes | Uses map keys or set values |
| Uses `count.index` | Uses `each.key` and `each.value` |
| Resource address uses `[0]`, `[1]` | Resource address uses `["dev"]`, `["test"]` |
| List ordering can affect resource identity | Stable keys help preserve resource identity |
| Suitable for similar instances identified by position | Suitable for resources with individual identities |

## 7. When Should We Use for_each?

Use `for_each` when:

- You need to create multiple resources.
- Each resource has a meaningful name or key.
- You want to maintain stable resource identities.
- You are working with different environments.
- You want to create resources from a map or set of strings.

---

# 77. Step-02: Meta-Argument for_each with Maps Demo

In this practical, we will create Azure Resource Groups using a map.

## 1. Create Project Folder

```bash
mkdir terraform-foreach-maps && cd terraform-foreach-maps
```

Create:

```text
terraform-foreach-maps/
│
├── versions.tf
├── provider.tf
├── variables.tf
├── main.tf
└── outputs.tf
```

## 2. Create versions.tf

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

## 3. Create provider.tf

```hcl
provider "azurerm" {
  features {}
}
```

## 4. Create variables.tf

```hcl
variable "resource_groups" {
  description = "Azure Resource Groups with environment names"
  type        = map(string)

  default = {
    dev  = "rg-dev-foreach"
    test = "rg-test-foreach"
    prod = "rg-prod-foreach"
  }
}

variable "location" {
  type    = string
  default = "Australia East"
}
```

Understand the map:

```hcl
{
  dev  = "rg-dev-foreach"
  test = "rg-test-foreach"
  prod = "rg-prod-foreach"
}
```

- `dev`, `test`, and `prod` are keys.
- `rg-dev-foreach`, `rg-test-foreach`, and `rg-prod-foreach` are values.

## 5. Create main.tf

```hcl
resource "azurerm_resource_group" "demo" {
  for_each = var.resource_groups

  name     = each.value
  location = var.location

  tags = {
    Environment = each.key
    ManagedBy   = "Terraform"
  }
}
```

### Understand the Configuration

**A. for_each**

```hcl
for_each = var.resource_groups
```

Terraform iterates through all map entries.

**B. each.key**

```hcl
Environment = each.key
```

Gets the environment name: `dev`, `test`, or `prod`.

**C. each.value**

```hcl
name = each.value
```

Gets the actual Azure Resource Group name.

## 6. Create outputs.tf

```hcl
output "resource_group_names" {
  value = {
    for key, rg in azurerm_resource_group.demo :
    key => rg.name
  }
}

output "resource_group_ids" {
  value = {
    for key, rg in azurerm_resource_group.demo :
    key => rg.id
  }
}
```

## 7. Execute Terraform Commands

Login:

```bash
az login
```

Select subscription:

```bash
az account set --subscription "Azure subscription 1"
```

Set Azure subscription ID for the AzureRM provider:

```bash
export ARM_SUBSCRIPTION_ID=$(az account show --query id --output tsv)
```

Initialize:

```bash
terraform init
```

Format:

```bash
terraform fmt -recursive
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

Enter `yes` after reviewing the plan.

## 8. Verify Azure Resource Groups

```bash
az group list --output table
```

Expected Resource Groups:

```text
rg-dev-foreach
rg-test-foreach
rg-prod-foreach
```

Check Terraform state:

```bash
terraform state list
```

Expected addresses:

```text
azurerm_resource_group.demo["dev"]
azurerm_resource_group.demo["test"]
azurerm_resource_group.demo["prod"]
```

Inspect the development Resource Group:

```bash
terraform state show 'azurerm_resource_group.demo["dev"]'
```

## 9. Clean Up

```bash
terraform destroy
```

Review and confirm the destruction plan.

---

# 78. Step-03: for_each – Set of Strings Introduction and Terraform Console Command

## 1. What is a Set of Strings?

A set is a collection of unique values.

Example:

```hcl
toset(["dev", "test", "prod"])
```

It contains three unique strings.

Important characteristics:

- Duplicate values are removed.
- Values are unique.
- Set ordering is not guaranteed.
- A set can be used with `for_each`.

## 2. Difference Between List, Map and Set

### List

```hcl
["dev", "test", "prod"]
```

A list is an ordered collection and can contain duplicate values.

### Map

```hcl
{
  dev  = "rg-dev"
  test = "rg-test"
}
```

A map contains key-value pairs.

### Set

```hcl
toset(["dev", "test", "prod"])
```

A set contains unique values and does not guarantee ordering.

| Type | Example | Important Feature |
|---|---|---|
| List | `["dev", "test"]` | Ordered |
| Map | `{dev = "rg-dev"}` | Key-value pairs |
| Set | `toset(["dev", "test"])` | Unique values |

## 3. What is Terraform Console?

Terraform Console is an interactive command-line tool used to evaluate Terraform expressions.

You can test functions and expressions without applying infrastructure.

Command:

```bash
terraform console
```

### Example 1: Test length()

```hcl
length(["dev", "test", "prod"])
```

Output:

```text
3
```

### Example 2: Test toset()

```hcl
toset(["dev", "test", "prod"])
```

Output represents a set containing:

```text
dev
test
prod
```

### Example 3: Remove Duplicate Values

```hcl
toset(["dev", "test", "dev"])
```

Output represents:

```text
dev
test
```

The duplicate `dev` is removed.

### Example 4: Test element()

```hcl
element(["dev", "test", "prod"], 1)
```

Output:

```text
test
```

### Example 5: Test keys()

```hcl
keys({dev = "rg-dev", test = "rg-test"})
```

Output:

```text
[
  "dev",
  "test",
]
```

### Example 6: Test values()

```hcl
values({dev = "rg-dev", test = "rg-test"})
```

Output:

```text
[
  "rg-dev",
  "rg-test",
]
```

Exit Terraform Console:

```text
exit
```

## 4. Important Rule for for_each

Terraform requires the keys of a map or all values of a set used by `for_each` to be known before Terraform performs remote resource operations.

You cannot use a list directly with `for_each`.

Incorrect:

```hcl
for_each = ["dev", "test", "prod"]
```

Correct:

```hcl
for_each = toset(["dev", "test", "prod"])
```

---

# 79. Step-04: Implement for_each with Set of Strings

In this practical, we will create multiple Azure Resource Groups using a set of strings.

## 1. Create Project Folder

```bash
mkdir terraform-foreach-set && cd terraform-foreach-set
```

Create:

```text
terraform-foreach-set/
│
├── versions.tf
├── provider.tf
├── variables.tf
├── main.tf
└── outputs.tf
```

## 2. Create versions.tf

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

## 3. Create provider.tf

```hcl
provider "azurerm" {
  features {}
}
```

## 4. Create variables.tf

```hcl
variable "environments" {
  description = "Environment names"
  type        = set(string)

  default = ["dev", "test", "prod"]
}

variable "location" {
  type    = string
  default = "Australia East"
}
```

## 5. Create main.tf

```hcl
resource "azurerm_resource_group" "demo" {
  for_each = var.environments

  name     = "rg-${each.key}-set"
  location = var.location

  tags = {
    Environment = each.key
    ManagedBy   = "Terraform"
  }
}
```

### Understand each.key and each.value with a Set

When `for_each` uses a set of strings, both `each.key` and `each.value` represent the current string.

Example:

```hcl
for_each = toset(["dev", "test", "prod"])
```

For the `dev` instance:

```text
each.key   = dev
each.value = dev
```

For the `test` instance:

```text
each.key   = test
each.value = test
```

## 6. Create outputs.tf

```hcl
output "resource_group_names" {
  value = {
    for key, rg in azurerm_resource_group.demo :
    key => rg.name
  }
}
```

## 7. Execute Commands

```bash
terraform init
```

```bash
terraform fmt -recursive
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

## 8. Verify Resources

```bash
az group list --output table
```

Check state:

```bash
terraform state list
```

Expected addresses:

```text
azurerm_resource_group.demo["dev"]
azurerm_resource_group.demo["test"]
azurerm_resource_group.demo["prod"]
```

## 9. Clean Up

```bash
terraform destroy
```

---

# 80. Step-05: for_each Chaining Introduction and Review Terraform Configurations

## 1. What is for_each Chaining?

for_each chaining means using the instances created by one resource as the input for another resource's `for_each`.

This is useful when multiple resources have a one-to-one relationship.

Example:

Suppose we want to create:

- Three Azure Resource Groups.
- Three Storage Accounts.
- Each Storage Account should be created inside its matching Resource Group.

Instead of defining another independent map, we can use the Resource Group resource itself as the input for the Storage Account resource.

## 2. Understand the Architecture

```text
              Terraform
                  |
                  v
          Resource Groups
             for_each
                  |
          -----------------
          |       |       |
          v       v       v
        RG-dev  RG-test  RG-prod
          |       |       |
          v       v       v
         SA-dev SA-test SA-prod
```

Each Storage Account belongs to its matching Resource Group.

## 3. First Resource: Resource Groups

```hcl
variable "environments" {
  type = set(string)

  default = ["dev", "test", "prod"]
}

resource "azurerm_resource_group" "demo" {
  for_each = var.environments

  name     = "rg-${each.key}-chain"
  location = "Australia East"
}
```

This creates three Resource Groups.

## 4. Second Resource: Storage Accounts

```hcl
resource "azurerm_storage_account" "demo" {
  for_each = azurerm_resource_group.demo

  name                     = "st${each.key}chain123"
  resource_group_name      = each.value.name
  location                 = each.value.location
  account_tier             = "Standard"
  account_replication_type = "LRS"
}
```

### Understand the Important Lines

**A. for_each**

```hcl
for_each = azurerm_resource_group.demo
```

Terraform uses the Resource Group instances as the input collection.

**B. each.key**

```hcl
name = "st${each.key}chain123"
```

Gets the key of the corresponding Resource Group.

**C. each.value.name**

```hcl
resource_group_name = each.value.name
```

Gets the Resource Group name.

**D. each.value.location**

```hcl
location = each.value.location
```

Gets the Resource Group location.

## 5. Why Is Chaining Useful?

Without chaining, you might define separate maps for Resource Groups and Storage Accounts.

With chaining, the second resource automatically uses the instances from the first resource.

Benefits:

- Less repeated configuration.
- Clear resource relationships.
- Easier maintenance.
- Consistent resource keys.
- Terraform understands the dependency between resources.

## 6. Resource Addresses

Resource Groups:

```text
azurerm_resource_group.demo["dev"]
azurerm_resource_group.demo["test"]
azurerm_resource_group.demo["prod"]
```

Storage Accounts:

```text
azurerm_storage_account.demo["dev"]
azurerm_storage_account.demo["test"]
azurerm_storage_account.demo["prod"]
```

Notice that both resources use the same keys.

---

# 81. Step-06: Implement for_each Chaining

Now we will implement the complete Azure practical.

## 1. Project Folder

```bash
mkdir terraform-foreach-chaining && cd terraform-foreach-chaining
```

Project structure:

```text
terraform-foreach-chaining/
│
├── versions.tf
├── provider.tf
├── variables.tf
├── main.tf
└── outputs.tf
```

## 2. Create versions.tf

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

## 3. Create provider.tf

```hcl
provider "azurerm" {
  features {}
}
```

## 4. Create variables.tf

```hcl
variable "environments" {
  description = "Environment names"
  type        = set(string)

  default = ["dev", "test", "prod"]
}

variable "location" {
  type    = string
  default = "Australia East"
}
```

## 5. Create main.tf

### A. Create Resource Groups

```hcl
resource "azurerm_resource_group" "demo" {
  for_each = var.environments

  name     = "rg-${each.key}-chain"
  location = var.location

  tags = {
    Environment = each.key
    ManagedBy   = "Terraform"
  }
}
```

### B. Create Storage Accounts Using for_each Chaining

```hcl
resource "azurerm_storage_account" "demo" {
  for_each = azurerm_resource_group.demo

  name                     = "st${each.key}chain123"
  resource_group_name      = each.value.name
  location                 = each.value.location
  account_tier             = "Standard"
  account_replication_type = "LRS"

  tags = {
    Environment = each.key
    ManagedBy   = "Terraform"
  }
}
```

**Important:** Azure Storage Account names must be globally unique, between 3 and 24 characters, and contain only lowercase letters and numbers. The example names are illustrative; choose unique names for your Azure deployment.

For example, use a unique suffix:

```hcl
variable "name_suffix" {
  type    = string
  default = "p123"
}
```

Then update the Storage Account name:

```hcl
name = "st${each.key}${var.name_suffix}"
```

Make sure the resulting names satisfy Azure's naming rules and are globally unique.

## 6. Create outputs.tf

### A. Resource Group Names

```hcl
output "resource_group_names" {
  value = {
    for key, rg in azurerm_resource_group.demo :
    key => rg.name
  }
}
```

### B. Storage Account Names

```hcl
output "storage_account_names" {
  value = {
    for key, sa in azurerm_storage_account.demo :
    key => sa.name
  }
}
```

### C. Storage Account IDs

```hcl
output "storage_account_ids" {
  value = {
    for key, sa in azurerm_storage_account.demo :
    key => sa.id
  }
}
```

## 7. Login to Azure

```bash
az login
```

Select your subscription:

```bash
az account set --subscription "Azure subscription 1"
```

Set subscription ID:

```bash
export ARM_SUBSCRIPTION_ID=$(az account show --query id --output tsv)
```

## 8. Initialize Terraform

```bash
terraform init
```

## 9. Format Configuration

```bash
terraform fmt -recursive
```

## 10. Validate Configuration

```bash
terraform validate
```

## 11. Generate Plan

```bash
terraform plan
```

Expected resources:

| Resource | Number |
|---|---:|
| Resource Groups | 3 |
| Storage Accounts | 3 |
| **Total** | **6** |

Expected plan summary for a new deployment:

```text
Plan: 6 to add, 0 to change, 0 to destroy.
```

## 12. Apply Configuration

```bash
terraform apply
```

Review and enter `yes`.

## 13. Verify Resource Groups

```bash
az group list --output table
```

## 14. Verify Storage Accounts

```bash
az storage account list --output table
```

## 15. Verify Terraform Outputs

```bash
terraform output resource_group_names
```

```bash
terraform output storage_account_names
```

```bash
terraform output storage_account_ids
```

## 16. Verify Terraform State

```bash
terraform state list
```

Expected:

```text
azurerm_resource_group.demo["dev"]
azurerm_resource_group.demo["test"]
azurerm_resource_group.demo["prod"]

azurerm_storage_account.demo["dev"]
azurerm_storage_account.demo["test"]
azurerm_storage_account.demo["prod"]
```

## 17. Understand the Final Architecture

```text
                   Terraform
                       |
                       v
              for_each = environments
                       |
          ---------------------------
          |            |            |
          v            v            v
       RG-dev       RG-test       RG-prod
          |            |            |
          v            v            v
        SA-dev       SA-test       SA-prod
```

Each Storage Account is created in its matching Resource Group.

## 18. Clean Up

First review:

```bash
terraform plan -destroy
```

Destroy:

```bash
terraform destroy
```

Review the plan and enter `yes`.

Verify:

```bash
az group list --output table
```

---

# 82. Common Mistakes and Troubleshooting

## Mistake 1: Using a list directly with for_each

Incorrect:

```hcl
for_each = ["dev", "test", "prod"]
```

Correct:

```hcl
for_each = toset(["dev", "test", "prod"])
```

## Mistake 2: Confusing each.key and each.value

For a map:

```hcl
{
  dev = "rg-dev"
}
```

- `each.key` = `dev`
- `each.value` = `rg-dev`

For a set:

```hcl
toset(["dev", "test"])
```

- `each.key` = current string.
- `each.value` = current string.

## Mistake 3: Duplicate Set Values

Example:

```hcl
toset(["dev", "test", "dev"])
```

The duplicate `dev` is removed.

Only two resource instances are created.

## Mistake 4: Storage Account Name Already Exists

Azure Storage Account names must be globally unique.

Use a unique suffix in your names.

## Mistake 5: for_each Keys Must Be Known

Terraform must know the keys or set values before performing remote resource operations.

If your keys depend on information that is not known until apply time, Terraform may report an error.

## Mistake 6: Incorrect Resource Chaining

Incorrect:

```hcl
for_each = azurerm_resource_group.demo.name
```

Correct:

```hcl
for_each = azurerm_resource_group.demo
```

The complete resource collection is used for chaining.

---

# 83. Real-World Scenarios

## Scenario 1: Multiple Environments

Your company has dev, test, staging, and production environments.

You need to create separate Resource Groups for each environment.

Recommended: `for_each` with a set of strings or map.

## Scenario 2: Different Resource Group Names

You need to create Resource Groups with different names and locations.

Recommended: `for_each` with a map of objects.

Example:

```hcl
variable "resource_groups" {
  type = map(object({
    name     = string
    location = string
  }))

  default = {
    dev = {
      name     = "rg-dev"
      location = "Australia East"
    }

    test = {
      name     = "rg-test"
      location = "East US"
    }
  }
}
```

Use it:

```hcl
resource "azurerm_resource_group" "demo" {
  for_each = var.resource_groups

  name     = each.value.name
  location = each.value.location
}
```

## Scenario 3: One Storage Account for Each Resource Group

Your application needs one Storage Account in every environment.

Recommended: `for_each` chaining.

```hcl
resource "azurerm_storage_account" "demo" {
  for_each = azurerm_resource_group.demo

  name                     = "st${each.key}p123"
  resource_group_name      = each.value.name
  location                 = each.value.location
  account_tier             = "Standard"
  account_replication_type = "LRS"
}
```

## Scenario 4: Create Multiple Virtual Machines with Different Names

You have a map containing VM names and sizes.

Recommended: `for_each` with a map of objects.

## Scenario 5: Add a New Environment

Initially:

```hcl
environments = ["dev", "test"]
```

Later:

```hcl
environments = ["dev", "test", "prod"]
```

Terraform creates the additional production resource instances without changing the existing keys.

---

# 84. Interview Questions and Answers

### Q1. What is for_each in Terraform?

`for_each` is a meta-argument used to create multiple resource or module instances using a map or set of strings.

### Q2. Which data types are supported by for_each?

Maps and sets of strings.

### Q3. What is each.key?

It represents the current map key or current string in a set.

### Q4. What is each.value?

For a map, it represents the value associated with the current key. For a set of strings, it represents the current string.

### Q5. What is the difference between count and for_each?

`count` uses numeric indexes, whereas `for_each` uses map keys or set values.

### Q6. Can we use a list directly with for_each?

No. Convert a list of strings to a set using `toset()` if the values are suitable.

### Q7. What is a set of strings?

It is a collection of unique string values without guaranteed ordering.

### Q8. What happens when duplicate values are provided to toset()?

Duplicate values are removed.

### Q9. What is Terraform Console?

Terraform Console is an interactive command-line tool used to test Terraform expressions and functions.

### Q10. Which command opens Terraform Console?

```bash
terraform console
```

### Q11. What is for_each chaining?

It means using one resource's `for_each` instances as the input for another resource's `for_each`.

### Q12. Why do we use for_each chaining?

It helps create related resources using the same keys and establishes clear resource dependencies.

### Q13. Can we use for_each with modules?

Yes. Terraform supports `for_each` on module blocks.

### Q14. What is the resource address when using for_each?

Example:

```text
azurerm_resource_group.demo["dev"]
```

### Q15. What is the difference between a map and a set?

A map stores key-value pairs, while a set stores unique values.

### Q16. Can for_each keys be unknown until apply?

No. Terraform needs to know the instance keys before performing remote resource operations.

### Q17. How can we create one Storage Account for each Resource Group?

Use `for_each = azurerm_resource_group.demo` in the Storage Account resource.

### Q18. What is the difference between element() and each.value?

`element()` retrieves an item from a list by index, while `each.value` retrieves the current value in a map or set iteration.

### Q19. How can we verify resources created using for_each?

```bash
terraform state list
```

### Q20. Which is better for environments with stable names: count or for_each?

Generally, `for_each` is better because resource instances are identified by meaningful keys.

---

# 85. Quick Revision

| Concept | Meaning |
|---|---|
| `for_each` | Creates multiple resource instances |
| `each.key` | Current map key or set value |
| `each.value` | Current map value or set value |
| Map | Collection of key-value pairs |
| Set | Collection of unique values |
| `toset()` | Converts a suitable collection to a set |
| `terraform console` | Tests Terraform expressions |
| Chaining | Uses one resource collection as another resource's for_each input |
| `terraform state list` | Lists resources in Terraform state |

# 86. Practice Checklist

## for_each Basics
- [ ] Understand for_each.
- [ ] Understand each.key.
- [ ] Understand each.value.
- [ ] Compare count and for_each.
- [ ] Understand resource addresses.

## Maps
- [ ] Create a map variable.
- [ ] Create three Resource Groups using a map.
- [ ] Use each.key for tags.
- [ ] Use each.value for Resource Group names.

## Sets of Strings
- [ ] Understand set(string).
- [ ] Understand toset().
- [ ] Remove duplicate values.
- [ ] Test expressions using Terraform Console.
- [ ] Create three Resource Groups using a set.

## Chaining
- [ ] Create Resource Groups using for_each.
- [ ] Create Storage Accounts using for_each chaining.
- [ ] Understand each.value.name.
- [ ] Verify all resource addresses.
- [ ] Clean up all resources.

---

# 87. Most Important Interview Points

**1. for_each**

Creates multiple resource instances using maps or sets of strings.

**2. each.key**

Returns the current map key or set value.

**3. each.value**

Returns the current map value or set value.

**4. Map**

Stores key-value pairs.

**5. Set**

Stores unique values.

**6. Terraform Console**

Tests Terraform expressions interactively.

**7. for_each Chaining**

Uses the instances of one resource as the input for another resource.

## Important Example to Remember

```hcl
resource "azurerm_resource_group" "demo" {
  for_each = toset(["dev", "test", "prod"])

  name     = "rg-${each.key}"
  location = "Australia East"
}

resource "azurerm_storage_account" "demo" {
  for_each = azurerm_resource_group.demo

  name                     = "st${each.key}p123"
  resource_group_name      = each.value.name
  location                 = each.value.location
  account_tier             = "Standard"
  account_replication_type = "LRS"
}
```

This creates three Resource Groups and three matching Storage Accounts using for_each chaining.