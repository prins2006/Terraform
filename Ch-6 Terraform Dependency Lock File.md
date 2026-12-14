# Section 8: Terraform Dependency Lock File

## Course Topics

1. Step-01: Terraform Dependency Lock File Introduction
2. Step-02: Review `c1-versions.tf`, Create RG and Random String Resource
3. Step-03: Create Terraform Storage Account Resource

---

# 23. Step-01: Terraform Dependency Lock File Introduction

## 1. What is a Terraform Dependency Lock File?

Terraform uses a dependency lock file to record the exact provider versions selected for a Terraform project.

The file name is:

```text
.terraform.lock.hcl
```

It helps ensure that different developers and CI/CD pipelines use consistent provider versions.

For example, suppose you are working on a Terraform project using the AzureRM provider.

Your configuration specifies:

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

The `~> 4.0` constraint allows compatible AzureRM 4.x versions.

When you run:

```bash
terraform init
```

Terraform selects a suitable version and records that selection in `.terraform.lock.hcl`.

## 2. Why do we need a dependency lock file?

Imagine you are working in a team of five developers.

- Developer A initializes the project today.
- Developer B initializes it tomorrow.
- Developer C runs the project in a CI/CD pipeline.

Without a committed lock file, Terraform may select different provider versions at different times, provided those versions satisfy the constraints.

This can lead to differences in behavior.

The dependency lock file helps maintain consistency.

## 3. What information does the lock file contain?

It records information such as:

- Provider source address.
- Selected provider version.
- Provider package checksums.

Example:

```hcl
provider "registry.terraform.io/hashicorp/azurerm" {
  version     = "4.x.x"
  constraints = "~> 4.0"
  hashes = [
    "h1:EXAMPLE_CHECKSUM"
  ]
}
```

This is an illustrative example. Your actual lock file contains the real selected version and checksums.

## 4. When is the lock file created?

Run:

```bash
terraform init
```

Terraform:
1. Reads the provider requirements.
2. Finds compatible provider versions.
3. Downloads the selected provider.
4. Creates or updates `.terraform.lock.hcl`.

## 5. Important Terraform commands

Initialize the project:

```bash
terraform init
```

Upgrade provider selections within the configured constraints:

```bash
terraform init -upgrade
```

Review provider selections:

```bash
terraform providers
```

## 6. Difference between required_providers and lock file

| required_providers | Dependency lock file |
|---|---|
| Defines acceptable provider versions | Records selected provider versions |
| Written by the developer | Generated and maintained by Terraform |
| Located inside the `terraform` block | `.terraform.lock.hcl` file |
| Example: `~> 4.0` | Example: selected AzureRM version |

## 7. Should we commit the lock file to Git?

Yes. Commit `.terraform.lock.hcl` to your Git repository.

Typical `.gitignore`:

```gitignore
.terraform/
*.tfstate
*.tfstate.*
*.tfplan
*.tfvars
```

Do not ignore `.terraform.lock.hcl` if you want consistent provider selections across your team.

Note: Protect state files and sensitive variable files. Use an appropriate secure remote backend for team projects.

---

# 24. Step-02: Review c1-versions.tf, Create RG and Random String Resource

## 1. What is c1-versions.tf?

`c1-versions.tf` is a Terraform configuration filename.

The `c1-` prefix is a naming convention used in the course. Terraform does not assign special behavior to this prefix.

Terraform loads all `.tf` files in the same working directory as one configuration.

This file can contain:
- Terraform CLI version requirements.
- Provider source information.
- Provider version constraints.

## 2. Example c1-versions.tf

```hcl
terraform {
  required_version = ">= 1.5.0, < 2.0.0"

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
```

Explanation:

| Configuration | Purpose |
|---|---|
| `required_version` | Terraform CLI version requirement |
| `required_providers` | Declares provider dependencies |
| `azurerm` | Azure provider |
| `random` | Random provider |
| `source` | Provider source address |
| `version` | Provider version constraint |

## 3. Configure provider.tf

```hcl
provider "azurerm" {
  features {}
}

provider "random" {}
```

AzureRM manages Azure resources.

Random generates random values.

## 4. What is a Random String Resource?

The Random provider provides resources that generate random values.

For example:

```hcl
resource "random_string" "suffix" {
  length  = 6
  special = false
  upper   = false
}
```

Explanation:

- `random_string`: Resource type.
- `suffix`: Terraform local resource name.
- `length = 6`: Generates six characters.
- `special = false`: Excludes special characters.
- `upper = false`: Excludes uppercase letters.

Example generated value:

```text
a7k2m9
```

The actual value is generated by Terraform.

## 5. Create an Azure Resource Group using Random String

Create `main.tf`:

```hcl
resource "random_string" "suffix" {
  length  = 6
  special = false
  upper   = false
}

resource "azurerm_resource_group" "demo" {
  name     = "rg-terraform-${random_string.suffix.result}"
  location = "Australia East"

  tags = {
    Environment = "Development"
    ManagedBy   = "Terraform"
  }
}
```

Explanation:

Terraform first generates a random string.

It then uses the generated value in the Resource Group name.

Example:

```text
rg-terraform-a7k2m9
```

This is useful when you need unique names for cloud resources.

## 6. Understand the Resource Dependency

In this example:

```hcl
random_string.suffix.result
```

The Resource Group references the Random String resource.

Therefore, Terraform understands that the Random String must be generated before it can create the Resource Group.

This is called an implicit dependency.

## 7. Complete project structure

```text
terraform-lock-lab/
│
├── c1-versions.tf
├── provider.tf
├── main.tf
└── outputs.tf
```

## 8. Add outputs.tf

```hcl
output "random_suffix" {
  value = random_string.suffix.result
}

output "resource_group_name" {
  value = azurerm_resource_group.demo.name
}

output "resource_group_id" {
  value = azurerm_resource_group.demo.id
}
```

## 9. Initialize and deploy

Login to Azure:

```bash
az login
```

Select your subscription:

```bash
az account set --subscription "Azure subscription 1"
```

Set the AzureRM subscription ID:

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

Review the plan:

```bash
terraform plan
```

Apply:

```bash
terraform apply
```

Review the plan and enter `yes`.

Check outputs:

```bash
terraform output
```

Verify the Resource Group:

```bash
az group list --query "[?starts_with(name, 'rg-terraform-')].[name,location]" --output table
```

## 10. Review the dependency lock file

After initialization, list the project files:

```bash
ls -la
```

You should see:

```text
.terraform/
.terraform.lock.hcl
c1-versions.tf
provider.tf
main.tf
outputs.tf
```

Inspect the lock file:

```bash
cat .terraform.lock.hcl
```

Remember: Do not manually change provider checksums or selected versions in the lock file.

---

# 25. Step-03: Create Terraform Storage Account Resource

## 1. What is an Azure Storage Account?

An Azure Storage Account is a cloud service that provides storage for different types of data.

It supports:

- Blob Storage
- File Shares
- Queue Storage
- Table Storage

Examples of real-world usage:

- Store application files.
- Store images and videos.
- Store backups.
- Store logs.
- Store static website files.

## 2. Which Terraform resource creates an Azure Storage Account?

Use:

```hcl
azurerm_storage_account
```

This resource is provided by the AzureRM provider.

## 3. Important Storage Account arguments

| Argument | Meaning |
|---|---|
| `name` | Globally unique Storage Account name |
| `resource_group_name` | Resource Group where it will be created |
| `location` | Azure region |
| `account_tier` | Storage performance tier |
| `account_replication_type` | Data replication option |
| `account_kind` | Type of Storage Account |
| `min_tls_version` | Minimum TLS version |

## 4. Create a Storage Account resource

Add this to `main.tf`:

```hcl
resource "azurerm_storage_account" "demo" {
  name                     = "prinstorage12345"
  resource_group_name      = azurerm_resource_group.demo.name
  location                 = azurerm_resource_group.demo.location
  account_tier             = "Standard"
  account_replication_type = "LRS"

  min_tls_version = "TLS1_2"

  tags = {
    Environment = "Development"
    ManagedBy   = "Terraform"
  }
}
```

Important:

The Storage Account name must:
- Be globally unique across Azure.
- Contain only lowercase letters and numbers.
- Be between 3 and 24 characters.

Replace `prinstorage12345` with a unique name before deployment.

## 5. Understand account_tier

Azure Storage Account performance tiers include:

| Tier | Meaning |
|---|---|
| Standard | Standard storage performance |
| Premium | Premium storage performance for supported account types |

For this practical, we use:

```hcl
account_tier = "Standard"
```

## 6. Understand account_replication_type

Replication controls how Azure maintains copies of your data.

| Type | Meaning |
|---|---|
| LRS | Locally Redundant Storage |
| ZRS | Zone-Redundant Storage |
| GRS | Geo-Redundant Storage |
| GZRS | Geo-Zone-Redundant Storage |

For this practical:

```hcl
account_replication_type = "LRS"
```

LRS maintains multiple copies of data within a single physical location in the primary region.

The available options depend on the Storage Account type and Azure region.

## 7. Configure the complete main.tf

```hcl
resource "random_string" "suffix" {
  length  = 6
  special = false
  upper   = false
}

resource "azurerm_resource_group" "demo" {
  name     = "rg-terraform-${random_string.suffix.result}"
  location = "Australia East"

  tags = {
    Environment = "Development"
    ManagedBy   = "Terraform"
  }
}

resource "azurerm_storage_account" "demo" {
  name                     = "prinstorage12345"
  resource_group_name      = azurerm_resource_group.demo.name
  location                 = azurerm_resource_group.demo.location
  account_tier             = "Standard"
  account_replication_type = "LRS"

  min_tls_version = "TLS1_2"

  tags = {
    Environment = "Development"
    ManagedBy   = "Terraform"
  }
}
```

Replace the Storage Account name with a globally unique name.

## 8. Understand Terraform dependencies

The Storage Account references:

```hcl
resource_group_name = azurerm_resource_group.demo.name
location            = azurerm_resource_group.demo.location
```

Terraform automatically understands that the Resource Group must exist before the Storage Account is created.

The dependency flow is:

```text
Random String
      |
      v
Resource Group
      |
      v
Storage Account
```

No explicit `depends_on` is required here because the resource references already establish the dependencies.

## 9. Add Storage Account outputs

Add to `outputs.tf`:

```hcl
output "storage_account_name" {
  value = azurerm_storage_account.demo.name
}

output "storage_account_id" {
  value = azurerm_storage_account.demo.id
}

output "storage_account_primary_endpoint" {
  value = azurerm_storage_account.demo.primary_blob_endpoint
}
```

## 10. Execute Terraform commands

Initialize:

```bash
terraform init
```

Validate:

```bash
terraform validate
```

Review:

```bash
terraform plan
```

Apply:

```bash
terraform apply
```

Check outputs:

```bash
terraform output
```

## 11. Verify the Storage Account in Azure

List Storage Accounts:

```bash
az storage account list --output table
```

Show the specific Storage Account:

```bash
az storage account show --name YOUR_STORAGE_ACCOUNT_NAME --resource-group YOUR_RESOURCE_GROUP_NAME --output table
```

Replace the placeholders with the actual names.

## 12. Terraform Clean-Up

First review the destruction plan:

```bash
terraform plan -destroy
```

Then destroy the resources:

```bash
terraform destroy
```

After confirmation, Terraform removes the Storage Account and Resource Group.

The Random String resource is also removed from Terraform state.

Note: The Random provider does not create an Azure resource.

---

# 26. Real-World Scenarios

### Scenario 1: Your team needs consistent provider versions.

Which Terraform file helps?

Answer: `.terraform.lock.hcl`.

It records the selected provider versions and checksums.

### Scenario 2: You need a unique Resource Group name.

Which provider can help?

Answer: Random provider.

Use `random_string` to generate a suffix.

### Scenario 3: You need to create a Storage Account inside a Resource Group.

Which Terraform resource should you use?

Answer: `azurerm_storage_account`.

### Scenario 4: You reference a Resource Group name inside a Storage Account resource.

Does Terraform need an explicit `depends_on`?

Answer: No. Terraform automatically detects the dependency through the resource reference.

### Scenario 5: Your team wants the same provider selection on developer machines and CI/CD agents.

What should you do?

Answer: Commit `.terraform.lock.hcl` to Git and use consistent Terraform configuration.

---

# 27. Interview Questions and Answers

### Q1. What is a Terraform dependency lock file?

It records the selected provider versions and checksums to help maintain consistent provider installations.

### Q2. What is the name of the Terraform dependency lock file?

`.terraform.lock.hcl`.

### Q3. Which command creates or updates the dependency lock file?

`terraform init`.

### Q4. Should we commit the dependency lock file to Git?

Yes. It helps team members and CI/CD pipelines use consistent provider selections.

### Q5. What is the purpose of terraform init -upgrade?

It allows Terraform to select newer provider versions that satisfy the configured version constraints and updates the lock file.

### Q6. What is the Random provider?

It is a Terraform provider used to generate random values such as strings, passwords, and identifiers.

### Q7. What is random_string?

It is a resource from the Random provider that generates a random string.

### Q8. What is azurerm_storage_account?

It is a Terraform resource used to create and manage Azure Storage Accounts.

### Q9. What is LRS?

LRS stands for Locally Redundant Storage. It maintains multiple copies of data within a single physical location in the primary region.

### Q10. How does Terraform understand resource dependencies?

Terraform builds a dependency graph using references between resources and explicit `depends_on` declarations.

---

# 28. Quick Revision

| Topic | Remember |
|---|---|
| `.terraform.lock.hcl` | Provider dependency lock file |
| `terraform init` | Initializes providers and lock file |
| `terraform init -upgrade` | Updates compatible provider selections |
| `c1-versions.tf` | Course-specific Terraform filename |
| Random provider | Generates random values |
| `random_string` | Generates a random string |
| `azurerm_resource_group` | Creates an Azure Resource Group |
| `azurerm_storage_account` | Creates an Azure Storage Account |
| LRS | Locally Redundant Storage |
| Implicit dependency | Dependency created through resource references |

# 29. Practice Checklist

- [ ] Understand the Terraform dependency lock file.
- [ ] Understand `.terraform.lock.hcl`.
- [ ] Understand why the lock file should be committed to Git.
- [ ] Review `c1-versions.tf`.
- [ ] Configure AzureRM and Random providers.
- [ ] Create a Random String resource.
- [ ] Create an Azure Resource Group using the random suffix.
- [ ] Create an Azure Storage Account.
- [ ] Understand Storage Account arguments.
- [ ] Understand LRS replication.
- [ ] Review Terraform resource dependencies.
- [ ] Verify resources in Azure.
- [ ] Clean up resources using `terraform destroy`.