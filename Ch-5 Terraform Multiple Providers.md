# Terraform Multiple Providers – Step 05

## 21. Step-01: Terraform Multiple Providers Introduction

### 1. What are Multiple Providers in Terraform?

Terraform allows us to use multiple providers in a single project.

A provider is a plugin that helps Terraform communicate with an external platform or service.

For example:

- AzureRM provider – manages Azure infrastructure.
- AWS provider – manages AWS infrastructure.
- Google provider – manages Google Cloud infrastructure.
- Kubernetes provider – manages Kubernetes resources.
- Docker provider – manages Docker resources.
- Random provider – generates random values.

**Multiple providers** means using two or more providers in the same Terraform configuration.

### 2. Why do we need multiple providers?

Consider a real-world DevOps project.

You are deploying an application on Azure, but you also need:
- A random password or unique suffix.
- GitHub repository configuration.
- Kubernetes cluster resources.
- DNS records from another platform.

Instead of managing everything manually, Terraform can use different providers in one project.

Example architecture:

```text
              Terraform Project
                     |
          -----------------------
          |          |          |
       AzureRM    Random     GitHub
          |          |          |
          v          v          v
       Azure     Random      GitHub
     Resources   Values    Resources
```

### 3. Single Provider vs Multiple Providers

| Single Provider | Multiple Providers |
|---|---|
| Uses one provider | Uses two or more providers |
| Manages resources through one platform | Can manage resources across different platforms |
| Simpler configuration | More flexible configuration |
| Example: AzureRM only | Example: AzureRM + Random |

### 4. How do we declare multiple providers?

We declare all required providers inside the `required_providers` block.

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
```

Explanation:

| Configuration | Meaning |
|---|---|
| `azurerm` | Local name of Azure provider |
| `hashicorp/azurerm` | AzureRM provider source |
| `random` | Local name of Random provider |
| `hashicorp/random` | Random provider source |
| `version` | Defines acceptable provider versions |

### 5. Configure Multiple Providers

After declaring the providers, configure them using provider blocks.

Example:

```hcl
provider "azurerm" {
  features {}
}

provider "random" {}
```

Here:

- AzureRM communicates with Azure.
- Random generates random values.

Important: Not every provider requires configuration arguments. Some providers, like Random, can work with an empty provider block.

### 6. How does Terraform know which provider to use?

Terraform identifies the provider from the resource type.

Example:

```hcl
resource "azurerm_resource_group" "demo" {
  name     = "rg-multiple-provider"
  location = "Australia East"
}
```

This resource uses the AzureRM provider because its resource type begins with `azurerm_`.

Another example:

```hcl
resource "random_string" "suffix" {
  length  = 6
  special = false
}
```

This resource uses the Random provider because its resource type begins with `random_`.

### 7. Provider Aliases – Multiple Configurations of the Same Provider

Sometimes we need to use the same provider with different configurations.

For example:

- Azure subscription A for development.
- Azure subscription B for production.

We can configure provider aliases.

Example:

```hcl
provider "azurerm" {
  features {}
}

provider "azurerm" {
  alias           = "production"
  subscription_id = "00000000-0000-0000-0000-000000000000"
  features {}
}
```

Explanation:

- First provider: Default Azure provider.
- Second provider: Azure provider with alias `production`.

Use the default provider:

```hcl
resource "azurerm_resource_group" "development" {
  name     = "rg-development"
  location = "Australia East"
}
```

Use the production provider:

```hcl
resource "azurerm_resource_group" "production" {
  provider = azurerm.production

  name     = "rg-production"
  location = "Central India"
}
```

The production provider uses the specified subscription, assuming the authentication identity has access to it.

The subscription ID above is only a placeholder.

### 8. Difference Between Multiple Providers and Provider Aliases

| Multiple Providers | Provider Aliases |
|---|---|
| Uses different provider types | Uses multiple configurations of the same provider |
| Example: AzureRM + Random | Example: AzureRM default + AzureRM production |
| Manages different platforms or services | Manages different accounts, subscriptions, or configurations |
| Declared in `required_providers` | Configured using multiple provider blocks |

**Remember:**

- AzureRM + Random = Multiple provider types.
- AzureRM default + AzureRM production = Multiple configurations using aliases.

---

## 22. Step-02: Implement Terraform Multiple Providers & Clean-Up

Now let's implement multiple providers in a practical Azure project.

### Practical Lab 1: AzureRM + Random Provider

**Objective:**

Create an Azure Resource Group with a unique name generated by the Random provider.

### Step 1: Create a project directory

```bash
mkdir terraform-multiple-provider && cd terraform-multiple-provider
```

### Step 2: Create project files

```text
terraform-multiple-provider/
│
├── versions.tf
├── provider.tf
├── main.tf
└── outputs.tf
```

### Step 3: Configure versions.tf

Declare both providers:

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

- Terraform CLI must satisfy the specified version constraint.
- AzureRM provider manages Azure infrastructure.
- Random provider generates random values.

### Step 4: Configure provider.tf

```hcl
provider "azurerm" {
  features {}
}

provider "random" {}
```

### Step 5: Create main.tf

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
    Project     = "Multiple Provider Lab"
  }
}
```

Understand the configuration:

**Random provider:**

```hcl
resource "random_string" "suffix" {
  length  = 6
  special = false
  upper   = false
}
```

Generates a random lowercase string containing six characters.

**AzureRM provider:**

```hcl
resource "azurerm_resource_group" "demo" {
  name     = "rg-terraform-${random_string.suffix.result}"
  location = "Australia East"
}
```

Creates an Azure Resource Group using the generated suffix.

Example resulting name:

```text
rg-terraform-a7k2m9
```

The actual suffix will be different.

### Step 6: Create outputs.tf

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

These outputs display the generated suffix and Azure Resource Group information.

### Step 7: Login to Azure

```bash
az login
```

Check your subscription:

```bash
az account show --output table
```

Select your subscription if needed:

```bash
az account set --subscription "Azure subscription 1"
```

Configure the AzureRM subscription ID:

```bash
export ARM_SUBSCRIPTION_ID=$(az account show --query id --output tsv)
```

### Step 8: Initialize Terraform

```bash
terraform init
```

Terraform downloads both providers:

- `hashicorp/azurerm`
- `hashicorp/random`

### Step 9: Format configuration

```bash
terraform fmt -recursive
```

### Step 10: Validate configuration

```bash
terraform validate
```

Expected result:

```text
Success! The configuration is valid.
```

### Step 11: Review the execution plan

```bash
terraform plan
```

You should see Terraform planning to create:

- One Random string.
- One Azure Resource Group.

Expected plan summary:

```text
Plan: 2 to add, 0 to change, 0 to destroy.
```

### Step 12: Apply the configuration

```bash
terraform apply
```

Review the plan and enter `yes`.

For a disposable lab, you can also run:

```bash
terraform apply -auto-approve
```

### Step 13: Check Terraform outputs

```bash
terraform output
```

Example:

```text
random_suffix = "a7k2m9"
resource_group_name = "rg-terraform-a7k2m9"
```

Your values will differ.

### Step 14: Verify in Azure

```bash
az group list --query "[?starts_with(name, 'rg-terraform-')].[name,location]" --output table
```

This command lists Resource Groups whose names start with `rg-terraform-`.

---

## Practical Lab 2: Multiple Azure Providers Using Aliases

Now understand how to configure two Azure provider instances.

**Objective:** Create resources using two Azure provider configurations.

### Step 1: Create versions.tf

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

### Step 2: Create provider.tf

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

Replace the placeholder subscription ID with a real subscription ID.

### Step 3: Create main.tf

```hcl
resource "azurerm_resource_group" "primary" {
  name     = "rg-primary-provider"
  location = "Australia East"
}

resource "azurerm_resource_group" "secondary" {
  provider = azurerm.secondary

  name     = "rg-secondary-provider"
  location = "Central India"
}
```

### Step 4: Authenticate

```bash
az login
```

The authenticated identity must have permission to manage resources in both subscriptions.

Set the environment variable for the default subscription:

```bash
export ARM_SUBSCRIPTION_ID=$(az account show --query id --output tsv)
```

For the secondary provider, its `subscription_id` is specified in the provider block.

### Step 5: Initialize and validate

```bash
terraform init
```

```bash
terraform validate
```

### Step 6: Review and apply

```bash
terraform plan
```

```bash
terraform apply
```

Terraform will create one Resource Group through the default provider and another through the aliased provider.

### Step 7: Verify the resources

Check the default subscription:

```bash
az group show --name rg-primary-provider --output table
```

To verify the secondary subscription:

```bash
az group show --name rg-secondary-provider --subscription "SECONDARY-SUBSCRIPTION-ID" --output table
```

Replace `SECONDARY-SUBSCRIPTION-ID` with the actual subscription ID.

---

## 23. Terraform Clean-Up

Clean-up means removing the resources created during the practical lab.

It is important because cloud resources can continue generating charges even after you stop using them.

### 1. Clean up AzureRM + Random Lab

Run:

```bash
terraform plan -destroy
```

Review which resources will be removed.

Then run:

```bash
terraform destroy
```

Enter `yes` after reviewing the plan.

For a disposable lab:

```bash
terraform destroy -auto-approve
```

Terraform will destroy:

- Azure Resource Group.
- Random string resource from Terraform state.

Note: The Random resource does not create an Azure resource. It is a Terraform-managed value.

### 2. Clean up Multiple Azure Provider Lab

Run:

```bash
terraform plan -destroy
```

Review the resources from both subscriptions.

Then:

```bash
terraform destroy
```

Terraform destroys both Resource Groups if they are still managed by the current state and the authenticated identity has sufficient permissions.

### 3. Check Azure Resource Groups

For the default subscription:

```bash
az group list --output table
```

For the secondary subscription:

```bash
az group list --subscription "SECONDARY-SUBSCRIPTION-ID" --output table
```

### 4. Important clean-up rules

- Use the same Terraform working directory and state that created the resources.
- Check the selected Azure subscription before cleanup.
- Review the destruction plan before confirming.
- Ensure you do not delete resources that other applications depend on.
- Do not manually delete Terraform state files to clean up infrastructure.
- Do not use `terraform destroy` on a shared or production state without an approved change process.

---

## 24. Common Errors and Troubleshooting

### Error 1: Provider not initialized

Example:

```text
Error: Inconsistent dependency lock file
```

Reason:
Provider requirements have changed, or the lock file does not match the configuration.

Solution:

```bash
terraform init
```

### Error 2: Invalid provider source

Example:

```text
Error: Failed to query available provider packages
```

Check the source:

```hcl
source = "hashicorp/azurerm"
```

Also verify your internet connection and access to the Terraform Registry.

### Error 3: Subscription ID missing

Example:

```text
Error: subscription_id is a required provider property
```

Solution for local Azure CLI authentication:

```bash
export ARM_SUBSCRIPTION_ID=$(az account show --query id --output tsv)
```

Check:

```bash
az account show --output table
```

### Error 4: Permission denied

Example:

```text
AuthorizationFailed
```

Possible reasons:

- Your account lacks permissions.
- The wrong subscription is selected.
- The authenticated identity does not have access to the secondary subscription.

Solution:
Check your account and request an appropriate Azure RBAC role, such as Contributor, at the required scope.

### Error 5: Resource already exists

Example:

```text
ResourceGroupAlreadyExists
```

Possible reason:
The Resource Group name is already used in that subscription.

Solution:
Use a unique name or import the existing resource into Terraform state if you intend Terraform to manage it.

### Error 6: Alias provider configuration not found

Example:

```text
Error: Provider configuration not present
```

Possible reason:
The provider alias was removed or renamed while Terraform state still references resources associated with it.

Solution:
Restore the required provider configuration and carefully migrate or remove the resources from state using the appropriate Terraform workflow.

---

## 25. Real-World Scenarios

### Scenario 1: You manage Azure infrastructure and need random names.

Which providers can you use?

Answer: AzureRM and Random.

AzureRM creates the infrastructure, while Random generates unique values.

### Scenario 2: Your company has development and production Azure subscriptions.

How can Terraform manage both?

Answer: Configure two AzureRM provider blocks and use an alias for the second subscription.

### Scenario 3: You need to manage Azure infrastructure and GitHub repositories in one project.

What should you do?

Answer: Declare AzureRM and GitHub in `required_providers`, configure both provider blocks, and define their respective resources.

### Scenario 4: You have two AzureRM provider blocks. How does Terraform identify which one a resource should use?

Answer: Resources use the default provider configuration unless you specify the aliased provider through the `provider` meta-argument.

### Scenario 5: You have finished a Terraform lab and want to remove all created resources.

Which command should you use?

Answer:

```bash
terraform destroy
```

Review the destruction plan before confirming.

---

## 26. Interview Questions and Answers

### Q1. What are multiple providers in Terraform?

Multiple providers allow one Terraform configuration to manage resources across different platforms or services.

### Q2. Can we use AzureRM and Random providers in the same project?

Yes. Declare both providers inside `required_providers`, configure them, and use their resource types.

### Q3. What is a provider alias?

A provider alias creates an additional configuration of the same provider.

### Q4. Why do we use provider aliases?

They are useful when managing multiple subscriptions, accounts, regions, or configurations through the same provider.

### Q5. What is the difference between multiple providers and aliases?

Multiple providers use different provider types, such as AzureRM and Random. Aliases create multiple configurations of the same provider, such as two AzureRM configurations.

### Q6. How do we specify an aliased provider in a resource?

Use the `provider` meta-argument:

```hcl
provider = azurerm.secondary
```

### Q7. What happens when we run terraform init?

Terraform downloads and initializes all required provider plugins and configures the working directory.

### Q8. Can Terraform create resources in two Azure subscriptions?

Yes. Use multiple AzureRM provider configurations with different subscription IDs and appropriate permissions.

### Q9. What happens when we run terraform destroy?

Terraform plans and removes resources managed by the current configuration and state.

### Q10. Does the Random provider create cloud resources?

No. It generates values such as random strings, passwords, and identifiers within Terraform.

### Q11. Can we use the same provider for different regions?

Yes. A provider can manage resources in different regions. For different provider configurations, aliases can be used where needed.

### Q12. Why is clean-up important?

It prevents unused infrastructure from continuing to incur cloud costs and keeps the environment organized.

---

## 27. Quick Revision

| Topic | Key Point |
|---|---|
| Multiple providers | Use different provider types in one project |
| AzureRM | Manages Azure infrastructure |
| Random | Generates random values |
| `required_providers` | Declares provider dependencies |
| Provider block | Configures a provider |
| Provider alias | Creates another configuration of the same provider |
| `provider` meta-argument | Selects an aliased provider |
| `terraform init` | Downloads required providers |
| `terraform plan` | Reviews proposed changes |
| `terraform apply` | Creates or updates resources |
| `terraform destroy` | Removes managed resources |

## 28. Practice Checklist

- [ ] Understand multiple providers.
- [ ] Understand AzureRM and Random providers.
- [ ] Declare multiple providers in `required_providers`.
- [ ] Configure multiple provider blocks.
- [ ] Create an Azure Resource Group using a random suffix.
- [ ] Understand provider aliases.
- [ ] Configure two Azure subscriptions.
- [ ] Create resources using default and aliased providers.
- [ ] Verify resources in both subscriptions.
- [ ] Review the destruction plan.
- [ ] Clean up the practical resources using Terraform.

**Next recommended topic:** Terraform Input Variables – variable blocks, data types, defaults, validation, `.tfvars` files, environment variables, and variable precedence.