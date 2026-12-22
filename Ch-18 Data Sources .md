# Terraform Section 19 – Data Sources (Azure)

**Lessons 104–107 | 4 Demos | 33 Minutes**

## Learning Objectives

After completing this section, you will understand:

1. What Terraform Data Sources are.
2. Difference between Resources and Data Sources.
3. How Terraform reads existing Azure resources.
4. How to create a Data Source for an existing Resource Group.
5. How to create a Data Source for an existing Virtual Network.
6. How to create a Data Source for an Azure Subscription.
7. How to retrieve existing resource attributes.
8. How to use Data Sources with Terraform Resources.
9. How to reference Data Source values in outputs.
10. Real-world DevOps use cases and troubleshooting.

---

# 104. Step-01: Terraform Data Sources Introduction

## 1. What are Terraform Data Sources?

Terraform Data Sources allow Terraform to retrieve information about infrastructure that already exists.

In simple words:

**A Data Source reads existing infrastructure information without creating or managing that infrastructure as a new resource.**

For example, suppose your company already has an Azure Resource Group:

```text
Resource Group: rg-production
Location: Australia East
```

Your team wants to deploy a new Virtual Machine inside this existing Resource Group.

You do not need to create the Resource Group again.

Instead, Terraform can read the existing Resource Group using a Data Source and retrieve:

- Resource Group name.
- Azure location.
- Resource Group ID.
- Resource Group tags.

You can then use these values in other Terraform resources.

## 2. Why Do We Need Data Sources?

Consider a real-world organization.

The infrastructure team has already created:

- Resource Group.
- Virtual Network.
- Subnets.
- Azure Subscription.

Now the application team wants to deploy:

- Virtual Machines.
- Storage Accounts.
- Application Services.
- Network Interfaces.

The application team should reuse existing infrastructure instead of creating duplicate resources.

This is where Data Sources are useful.

### Without Data Sources

You may hardcode existing information:

```hcl
resource_group_name = "rg-production"
location            = "Australia East"
```

Problems:

- Hardcoded values.
- Difficult to maintain.
- More chances of mistakes.
- Difficult to reuse configurations.

### With Data Sources

```hcl
data "azurerm_resource_group" "existing" {
  name = "rg-production"
}
```

Now retrieve the location:

```hcl
data.azurerm_resource_group.existing.location
```

Retrieve the Resource Group ID:

```hcl
data.azurerm_resource_group.existing.id
```

Terraform reads the information directly from Azure.

## 3. Data Source Syntax

General syntax:

```hcl
data "PROVIDER_RESOURCE_TYPE" "LOCAL_NAME" {
  # Arguments used to identify existing infrastructure
}
```

Example:

```hcl
data "azurerm_resource_group" "existing" {
  name = "rg-production"
}
```

### Explanation

| Component | Meaning |
|---|---|
| `data` | Declares a Data Source |
| `azurerm_resource_group` | Azure Resource Group Data Source |
| `existing` | Local name used inside Terraform |
| `name` | Name used to identify the existing Resource Group |

To reference the Data Source:

```hcl
data.azurerm_resource_group.existing.name
```

To retrieve its location:

```hcl
data.azurerm_resource_group.existing.location
```

To retrieve its ID:

```hcl
data.azurerm_resource_group.existing.id
```

**Remember:** The Data Source local name (`existing`) is not necessarily the actual Azure Resource Group name.

## 4. Resource vs Data Source

This is one of the most important Terraform interview questions.

### Resource

A Resource Block is used to create and manage infrastructure.

Example:

```hcl
resource "azurerm_resource_group" "example" {
  name     = "rg-terraform-demo"
  location = "Australia East"
}
```

Terraform manages this Resource Group through its state.

### Data Source

A Data Source reads an existing infrastructure object.

Example:

```hcl
data "azurerm_resource_group" "existing" {
  name = "rg-production"
}
```

Terraform retrieves the existing Resource Group's information.

### Comparison

| Resource | Data Source |
|---|---|
| Creates and manages infrastructure | Reads existing infrastructure |
| Uses the `resource` block | Uses the `data` block |
| Can create, update, or destroy managed infrastructure | Does not create, update, or destroy the remote object |
| Example: Create Resource Group | Example: Read Resource Group |
| Reference: `azurerm_resource_group.example.name` | Reference: `data.azurerm_resource_group.existing.name` |

**Important:** A Data Source does not import an existing resource into Terraform management. It only reads its information.

## 5. How Data Sources Work

Example workflow:

```text
Terraform Configuration
         |
         v
Data Source Block
         |
         v
AzureRM Provider
         |
         v
Azure Resource Manager API
         |
         v
Existing Azure Resource
         |
         v
Terraform Reads Information
         |
         v
Use Retrieved Values
         |
         v
Create or Configure Other Resources
```

### Example

You have an existing Resource Group:

```text
rg-production
```

Terraform reads it:

```hcl
data "azurerm_resource_group" "existing" {
  name = "rg-production"
}
```

Then another resource uses its location:

```hcl
resource "azurerm_storage_account" "example" {
  name                     = "stexample001"
  resource_group_name      = data.azurerm_resource_group.existing.name
  location                 = data.azurerm_resource_group.existing.location
  account_tier             = "Standard"
  account_replication_type = "LRS"
}
```

Terraform creates the Storage Account using information retrieved from the existing Resource Group.

## 6. When Does Terraform Read Data Sources?

Terraform normally reads Data Sources during the planning process when their required arguments are already known.

Sometimes Terraform delays reading a Data Source until apply, for example, when its arguments depend on a resource that has not yet been created.

You can see this in Terraform plan output.

Example:

```text
data.azurerm_resource_group.existing: Reading...
data.azurerm_resource_group.existing: Read complete
```

The Data Source retrieves information from Azure.

## 7. Important Data Source Rules

1. Use `data` to declare a Data Source.
2. Use the correct provider-supported Data Source type.
3. Provide the required identifying arguments.
4. Reference it using `data.type.local_name.attribute`.
5. The referenced Azure resource must already exist.
6. The identity running Terraform must have permission to read the resource.
7. Data Sources do not create or delete the remote object.
8. A Data Source does not automatically import an object into Terraform state as a managed resource.
9. Data Sources can be used with Resources, Outputs, and Local Values.
10. The returned attributes depend on the selected Data Source.

---

# 105. Step-02: Create Data Source for Resource Group Resource

## 1. Objective

In this practical, we will:

1. Create an Azure Resource Group manually or through Azure CLI.
2. Read the existing Resource Group using a Terraform Data Source.
3. Retrieve its name.
4. Retrieve its location.
5. Retrieve its ID.
6. Display the values using Terraform Outputs.

## 2. Architecture

```text
Azure Subscription
       |
       v
Existing Resource Group
       |
       v
Terraform Data Source
       |
       v
Read Resource Group Details
       |
       +------ Resource Group Name
       |
       +------ Resource Group ID
       |
       +------ Azure Location
       |
       v
Terraform Output
```

## 3. Prerequisites

Make sure:

- Terraform is installed.
- Azure CLI is installed.
- You are logged in to Azure.
- You have permission to read the Resource Group.
- An existing Resource Group is available.

Login:

```bash
az login
```

Check the current subscription:

```bash
az account show --output table
```

List Resource Groups:

```bash
az group list --output table
```

## 4. Create an Existing Resource Group

For this practical, we will create a Resource Group using Azure CLI.

```bash
az group create --name rg-datasource-demo --location australiaeast
```

Verify:

```bash
az group show --name rg-datasource-demo --output table
```

**Important:** We are creating this Resource Group using Azure CLI, not Terraform. Terraform will only read it.

## 5. Create Project Structure

```text
terraform-datasource-rg/
│
├── main.tf
├── variables.tf
└── outputs.tf
```

## 6. Create main.tf

```hcl
terraform {
  required_version = ">= 1.0.0"

  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 4.0"
    }
  }
}

provider "azurerm" {
  features {}
  subscription_id = var.subscription_id
}

data "azurerm_resource_group" "existing" {
  name = "rg-datasource-demo"
}
```

### Explanation

Terraform Block:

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

This configures the AzureRM provider version.

Provider Block:

```hcl
provider "azurerm" {
  features {}
  subscription_id = var.subscription_id
}
```

This configures the Azure provider and its subscription.

Data Source:

```hcl
data "azurerm_resource_group" "existing" {
  name = "rg-datasource-demo"
}
```

This tells Terraform to find the existing Resource Group.

## 7. Create variables.tf

```hcl
variable "subscription_id" {
  description = "Azure Subscription ID"
  type        = string
}
```

Get your subscription ID:

```bash
az account show --query id --output tsv
```

Set it in your terminal:

```bash
export TF_VAR_subscription_id=$(az account show --query id --output tsv)
```

Terraform automatically reads environment variables that start with `TF_VAR_`.

## 8. Create outputs.tf

```hcl
output "resource_group_name" {
  description = "Existing Resource Group name"
  value       = data.azurerm_resource_group.existing.name
}

output "resource_group_location" {
  description = "Existing Resource Group location"
  value       = data.azurerm_resource_group.existing.location
}

output "resource_group_id" {
  description = "Existing Resource Group ID"
  value       = data.azurerm_resource_group.existing.id
}

output "resource_group_tags" {
  description = "Existing Resource Group tags"
  value       = data.azurerm_resource_group.existing.tags
}
```

## 9. Execute Terraform Commands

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

Generate a plan:

```bash
terraform plan
```

Apply:

```bash
terraform apply
```

**Note:** Since this practical contains only a Data Source and Outputs, Terraform reads the Resource Group but does not create another Azure resource.

## 10. Verify Outputs

Display all outputs:

```bash
terraform output
```

Display Resource Group name:

```bash
terraform output resource_group_name
```

Display Resource Group location:

```bash
terraform output resource_group_location
```

Display Resource Group ID:

```bash
terraform output resource_group_id
```

## 11. Verify Using Azure CLI

```bash
az group show --name rg-datasource-demo --query "{name:name,location:location,id:id}" --output json
```

Compare the result with Terraform outputs.

You should see the same Resource Group information.

## 12. Important Observation

If you run:

```bash
terraform state list
```

You will see the Data Source address:

```text
data.azurerm_resource_group.existing
```

It is recorded as a Data Source in Terraform state, not as a managed Resource.

---

# 106. Step-03: Create Data Source for Virtual Network

## 1. Objective

In this practical, we will read an existing Azure Virtual Network using a Terraform Data Source.

We will retrieve:

- Virtual Network name.
- Resource Group name.
- Virtual Network ID.
- Address space.
- Azure location.
- DNS server configuration.
- Subnet information.

## 2. What is a Virtual Network Data Source?

Suppose your company has already created a Virtual Network:

```text
Resource Group: rg-network-demo
Virtual Network: vnet-production
Address Space: 10.0.0.0/16
Location: Australia East
```

Your team wants to deploy a new resource inside this Virtual Network.

Instead of creating another Virtual Network, Terraform can read the existing one.

## 3. Architecture

```text
Azure Subscription
       |
       v
Existing Resource Group
       |
       v
Existing Virtual Network
       |
       v
Terraform Data Source
       |
       v
Read VNet Information
       |
       +------ VNet Name
       |
       +------ VNet ID
       |
       +------ Address Space
       |
       +------ Location
       |
       +------ Subnet Information
```

## 4. Create Existing Azure Resources

First, create a Resource Group:

```bash
az group create --name rg-network-demo --location australiaeast
```

Create a Virtual Network:

```bash
az network vnet create --resource-group rg-network-demo --name vnet-production --address-prefixes 10.0.0.0/16
```

Create a Subnet:

```bash
az network vnet subnet create --resource-group rg-network-demo --vnet-name vnet-production --name snet-web --address-prefixes 10.0.1.0/24
```

Create another Subnet:

```bash
az network vnet subnet create --resource-group rg-network-demo --vnet-name vnet-production --name snet-app --address-prefixes 10.0.2.0/24
```

Verify the Virtual Network:

```bash
az network vnet show --resource-group rg-network-demo --name vnet-production --output json
```

List its subnets:

```bash
az network vnet subnet list --resource-group rg-network-demo --vnet-name vnet-production --output table
```

## 5. Create Project Structure

```text
terraform-datasource-vnet/
│
├── main.tf
├── variables.tf
└── outputs.tf
```

## 6. Create main.tf

```hcl
terraform {
  required_version = ">= 1.0.0"

  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 4.0"
    }
  }
}

provider "azurerm" {
  features {}
  subscription_id = var.subscription_id
}

data "azurerm_virtual_network" "existing" {
  name                = "vnet-production"
  resource_group_name = "rg-network-demo"
}
```

### Explanation

```hcl
data "azurerm_virtual_network" "existing"
```

This declares a Virtual Network Data Source.

```hcl
name = "vnet-production"
```

This identifies the existing Virtual Network.

```hcl
resource_group_name = "rg-network-demo"
```

This identifies the Resource Group where the Virtual Network exists.

**Important:** Both the Virtual Network name and Resource Group name must match the existing Azure resource.

## 7. Create variables.tf

```hcl
variable "subscription_id" {
  description = "Azure Subscription ID"
  type        = string
}
```

Set the variable:

```bash
export TF_VAR_subscription_id=$(az account show --query id --output tsv)
```

## 8. Create outputs.tf

```hcl
output "virtual_network_name" {
  value = data.azurerm_virtual_network.existing.name
}

output "virtual_network_id" {
  value = data.azurerm_virtual_network.existing.id
}

output "virtual_network_location" {
  value = data.azurerm_virtual_network.existing.location
}

output "virtual_network_address_space" {
  value = data.azurerm_virtual_network.existing.address_space
}

output "virtual_network_resource_group" {
  value = data.azurerm_virtual_network.existing.resource_group_name
}

output "virtual_network_subnets" {
  value = data.azurerm_virtual_network.existing.subnets
}
```

## 9. Execute Terraform Commands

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

Plan:

```bash
terraform plan
```

Apply:

```bash
terraform apply
```

## 10. Verify Outputs

Display all outputs:

```bash
terraform output
```

Display VNet name:

```bash
terraform output virtual_network_name
```

Display address space:

```bash
terraform output virtual_network_address_space
```

Display subnet information:

```bash
terraform output virtual_network_subnets
```

## 11. How to Use a Data Source with Another Resource

This is a very important real-world example.

Suppose an existing Virtual Network is available, and you want to create a new subnet inside it.

You can retrieve the existing Virtual Network and reference its name and Resource Group.

Example:

```hcl
resource "azurerm_subnet" "new_subnet" {
  name                 = "snet-database"
  resource_group_name  = data.azurerm_virtual_network.existing.resource_group_name
  virtual_network_name = data.azurerm_virtual_network.existing.name
  address_prefixes     = ["10.0.3.0/24"]
}
```

### Explanation

```hcl
resource_group_name = data.azurerm_virtual_network.existing.resource_group_name
```

Terraform gets the Resource Group name from the existing Virtual Network Data Source.

```hcl
virtual_network_name = data.azurerm_virtual_network.existing.name
```

Terraform gets the existing Virtual Network name.

The new Subnet is managed as a Terraform Resource, while the existing Virtual Network remains a Data Source.

**Important:** Before creating the subnet, confirm that its CIDR range does not overlap with an existing subnet and is within the VNet address space.

Also, avoid managing the same subnet both inline inside a Virtual Network resource and through a standalone Subnet resource. Choose one consistent management approach.

## 12. Real-World DevOps Scenario

Your network team manages all Virtual Networks.

Your application team manages VMs and application infrastructure.

The network team creates:

```text
Resource Group: rg-network-prod
Virtual Network: vnet-prod
Subnet: snet-app
```

The application team uses Terraform Data Sources to retrieve the existing network information and deploy its application infrastructure.

Benefits:

- No duplicate Virtual Networks.
- Better separation of responsibilities.
- Easier collaboration between teams.
- Reusable infrastructure configurations.
- Less hardcoded configuration.

---

# 107. Step-04: Create Data Source for Azure Subscription

## 1. Objective

In this practical, we will retrieve information about an existing Azure Subscription using Terraform.

We will learn:

1. What an Azure Subscription is.
2. What the Subscription Data Source does.
3. How to retrieve Subscription ID.
4. How to retrieve Tenant ID.
5. How to retrieve Subscription display name.
6. How to display Subscription information using Terraform Outputs.

## 2. What is an Azure Subscription?

An Azure Subscription is a logical boundary used to organize and manage Azure resources.

It is associated with:

- Billing.
- Resource management.
- Access control.
- Resource quotas.
- Azure policies.

Example:

```text
Microsoft Entra Tenant
        |
        v
Azure Subscription
        |
        +------ Resource Group 1
        |          |
        |          +------ VM
        |          +------ Storage Account
        |
        +------ Resource Group 2
                   |
                   +------ Virtual Network
                   +------ App Service
```

## 3. What is the Subscription Data Source?

Terraform provides the `azurerm_subscription` Data Source to retrieve information about an Azure Subscription.

Example:

```hcl
data "azurerm_subscription" "current" {}
```

This reads information about the Subscription selected by the AzureRM provider.

You can retrieve attributes such as:

- Subscription ID.
- Tenant ID.
- Display name.
- Subscription state.
- Subscription quota and placement information where exposed by the provider.

## 4. Get Azure Subscription Information Using CLI

Login:

```bash
az login
```

Display current Subscription:

```bash
az account show --output table
```

Get Subscription ID:

```bash
az account show --query id --output tsv
```

Get Tenant ID:

```bash
az account show --query tenantId --output tsv
```

Get Subscription Name:

```bash
az account show --query name --output tsv
```

List all Subscriptions available to your account:

```bash
az account list --output table
```

## 5. Create Project Structure

```text
terraform-datasource-subscription/
│
├── main.tf
├── variables.tf
└── outputs.tf
```

## 6. Create main.tf

```hcl
terraform {
  required_version = ">= 1.0.0"

  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 4.0"
    }
  }
}

provider "azurerm" {
  features {}
  subscription_id = var.subscription_id
}

data "azurerm_subscription" "current" {}
```

### Explanation

```hcl
data "azurerm_subscription" "current" {}
```

This tells Terraform to retrieve information about the Subscription configured in the AzureRM provider.

There are no required lookup arguments in this basic example because the provider context determines the current Subscription.

## 7. Create variables.tf

```hcl
variable "subscription_id" {
  description = "Azure Subscription ID"
  type        = string
}
```

Set the variable:

```bash
export TF_VAR_subscription_id=$(az account show --query id --output tsv)
```

## 8. Create outputs.tf

```hcl
output "subscription_id" {
  description = "Current Azure Subscription ID"
  value       = data.azurerm_subscription.current.subscription_id
}

output "subscription_name" {
  description = "Current Azure Subscription Display Name"
  value       = data.azurerm_subscription.current.display_name
}

output "tenant_id" {
  description = "Azure Tenant ID"
  value       = data.azurerm_subscription.current.tenant_id
}

output "subscription_state" {
  description = "Current Subscription State"
  value       = data.azurerm_subscription.current.state
}
```

## 9. Execute Terraform Commands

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

## 10. Verify Outputs

Display all outputs:

```bash
terraform output
```

Display Subscription ID:

```bash
terraform output subscription_id
```

Display Subscription Name:

```bash
terraform output subscription_name
```

Display Tenant ID:

```bash
terraform output tenant_id
```

Display Subscription State:

```bash
terraform output subscription_state
```

## 11. Important Difference: Subscription ID and Tenant ID

These two values are not the same.

### Subscription ID

Identifies an Azure Subscription.

Example:

```text
11111111-2222-3333-4444-555555555555
```

### Tenant ID

Identifies a Microsoft Entra ID tenant.

Example:

```text
aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee
```

One tenant can have multiple Azure Subscriptions.

Example:

```text
Microsoft Entra Tenant
       |
       +------ Subscription A
       |
       +------ Subscription B
       |
       +------ Subscription C
```

## 12. Important Note About Permissions

The identity used by Terraform must have sufficient permissions to read the Subscription and its information.

For Azure CLI authentication, confirm that the correct Subscription is selected:

```bash
az account show --output table
```

If necessary, switch Subscription:

```bash
az account set --subscription "<SUBSCRIPTION_ID>"
```

If you explicitly set the Subscription ID in the Terraform provider, make sure it matches the intended Subscription.

---

# Complete Comparison: Three Azure Data Sources

| Data Source | Purpose | Important Lookup Information |
|---|---|---|
| `azurerm_resource_group` | Reads an existing Resource Group | Resource Group name |
| `azurerm_virtual_network` | Reads an existing Virtual Network | VNet name and Resource Group name |
| `azurerm_subscription` | Reads the current provider Subscription | Provider's Subscription context |

### Reference Syntax

Resource Group:

```hcl
data.azurerm_resource_group.existing.name
```

Virtual Network:

```hcl
data.azurerm_virtual_network.existing.id
```

Subscription:

```hcl
data.azurerm_subscription.current.subscription_id
```

---

# Important Real-World DevOps Scenarios

## Scenario 1: Reuse an Existing Resource Group

Your organization already has a Resource Group.

You need to deploy a Storage Account inside it.

Use:

```hcl
data "azurerm_resource_group" "existing" {
  name = "rg-production"
}
```

Then:

```hcl
resource "azurerm_storage_account" "example" {
  name                     = "stproduction001"
  resource_group_name      = data.azurerm_resource_group.existing.name
  location                 = data.azurerm_resource_group.existing.location
  account_tier             = "Standard"
  account_replication_type = "LRS"
}
```

## Scenario 2: Reuse an Existing Virtual Network

Your network team has already created a Virtual Network.

You need to deploy a new Subnet.

Use:

```hcl
data "azurerm_virtual_network" "existing" {
  name                = "vnet-production"
  resource_group_name = "rg-network-prod"
}
```

Then:

```hcl
resource "azurerm_subnet" "database" {
  name                 = "snet-database"
  resource_group_name  = data.azurerm_virtual_network.existing.resource_group_name
  virtual_network_name = data.azurerm_virtual_network.existing.name
  address_prefixes     = ["10.0.5.0/24"]
}
```

## Scenario 3: Use Existing Subscription Information

Your company has different Azure Subscriptions for different projects.

You want Terraform to retrieve the current Subscription ID and display name.

Use:

```hcl
data "azurerm_subscription" "current" {}
```

Then:

```hcl
output "current_subscription" {
  value = data.azurerm_subscription.current.display_name
}
```

## Scenario 4: Separate Network and Application Teams

The network team owns:

- Virtual Network.
- Subnets.
- Network Security Groups.
- Route Tables.

The application team owns:

- Virtual Machines.
- Application Services.
- Storage Accounts.

The application team uses Data Sources to read the existing network configuration and deploy application infrastructure into it.

This avoids duplicate network resources and improves team separation.

---

# Common Errors and Troubleshooting

## 1. Resource Group Not Found

Possible error:

```text
Error: retrieving Resource Group:
ResourceGroupNotFound
```

Possible reasons:

- Resource Group name is incorrect.
- Wrong Azure Subscription is selected.
- Resource Group does not exist.
- Terraform is using the wrong tenant or credentials.

Verify:

```bash
az group list --output table
```

Check the Resource Group:

```bash
az group show --name rg-datasource-demo
```

Check Subscription:

```bash
az account show --output table
```

## 2. Virtual Network Not Found

Possible reasons:

- Incorrect VNet name.
- Incorrect Resource Group name.
- Wrong Subscription.
- Insufficient permissions.

Verify:

```bash
az network vnet list --output table
```

Verify the specific VNet:

```bash
az network vnet show --resource-group rg-network-demo --name vnet-production
```

## 3. Subscription ID Error

Possible error:

```text
subscription_id is a required provider property
```

For AzureRM Provider 4.x, specify the Subscription ID in the provider or through the environment variable.

Option 1:

```hcl
provider "azurerm" {
  features {}
  subscription_id = var.subscription_id
}
```

Option 2:

```bash
export ARM_SUBSCRIPTION_ID=$(az account show --query id --output tsv)
```

## 4. Authentication Error

Possible error:

```text
AuthorizationFailed
```

Possible reasons:

- Azure login has expired.
- Wrong account is selected.
- The identity does not have the required RBAC permissions.
- The selected Subscription is incorrect.

Login again:

```bash
az login
```

Check the account:

```bash
az account show --output table
```

Check your effective permissions in the Azure Portal or ask your administrator to verify your role assignments.

## 5. Data Source Does Not Find the Resource

Incorrect:

```hcl
data "azurerm_virtual_network" "existing" {
  name = "vnet-production"
}
```

The Virtual Network Data Source also requires the Resource Group name.

Correct:

```hcl
data "azurerm_virtual_network" "existing" {
  name                = "vnet-production"
  resource_group_name = "rg-network-demo"
}
```

## 6. Terraform Does Not Detect External Changes Immediately

If someone changes a resource in the Azure Portal, Terraform may not reflect that change in an already-created plan.

Generate a fresh plan:

```bash
terraform plan
```

Terraform will refresh the relevant information as part of its planning process.

---

# Important Terraform Commands for Section 19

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

Display outputs:

```bash
terraform output
```

Show Terraform state:

```bash
terraform state list
```

Show a particular Data Source:

```bash
terraform state show data.azurerm_resource_group.existing
```

Refresh and generate a plan:

```bash
terraform plan -refresh-only
```

**Note:** `terraform plan -refresh-only` reviews state updates from remote infrastructure. It does not replace the normal plan for infrastructure changes.

---

# Section 19 – Interview Questions and Answers

## Basic Questions

### Q1. What is a Terraform Data Source?

A Data Source allows Terraform to read information about existing infrastructure without managing that infrastructure as a newly created resource.

### Q2. Why do we use Data Sources?

We use Data Sources to reuse existing infrastructure, reduce duplication, and retrieve resource attributes dynamically.

### Q3. What is the syntax for a Data Source?

```hcl
data "resource_type" "local_name" {
  # Arguments
}
```

### Q4. What is the difference between Resource and Data Source?

A Resource creates and manages infrastructure. A Data Source reads existing infrastructure.

### Q5. Can a Data Source create an Azure Resource Group?

No. A Resource Group Data Source only reads an existing Resource Group.

### Q6. Can a Data Source retrieve a Resource Group location?

Yes.

```hcl
data.azurerm_resource_group.existing.location
```

### Q7. Can we use a Data Source with another Resource?

Yes. A Resource can use values retrieved from a Data Source.

### Q8. How do we reference a Data Source?

Using:

```hcl
data.resource_type.local_name.attribute
```

### Q9. What happens if the requested Resource Group does not exist?

Terraform will report an error because the Data Source cannot find the requested object.

### Q10. Does a Data Source import an existing resource into Terraform management?

No. It only reads the existing resource. Use `terraform import` or an import block when you want Terraform to manage an existing resource.

## Intermediate Questions

### Q11. What is `data.azurerm_resource_group.existing.name`?

It retrieves the name of the existing Resource Group read by the Data Source named `existing`.

### Q12. How can we retrieve an existing Virtual Network?

```hcl
data "azurerm_virtual_network" "existing" {
  name                = "vnet-production"
  resource_group_name = "rg-network-prod"
}
```

### Q13. How do you retrieve an Azure Subscription ID?

```hcl
data "azurerm_subscription" "current" {}
```

Then:

```hcl
data.azurerm_subscription.current.subscription_id
```

### Q14. Can Data Sources be used with Local Values?

Yes.

```hcl
locals {
  resource_group_name = data.azurerm_resource_group.existing.name
}
```

### Q15. Can Data Sources be used with Outputs?

Yes.

```hcl
output "resource_group_location" {
  value = data.azurerm_resource_group.existing.location
}
```

### Q16. When does Terraform read a Data Source?

Usually during planning when its required arguments are known. Terraform can defer the read until apply when dependencies are not yet known.

### Q17. Can we read a resource from another Resource Group?

Yes. Provide the correct Resource Group name and resource name in the Data Source.

### Q18. Can we read resources from another Subscription?

Yes, if the appropriate provider configuration targets that Subscription and the identity has permission to read it.

### Q19. What permissions are required for Data Sources?

The identity needs sufficient read permissions for the relevant Azure resources and Subscription information.

### Q20. What is the difference between a Data Source and Terraform Import?

A Data Source reads existing information. Terraform Import brings an existing resource under Terraform management and associates it with a Resource Block in state.

---

# Practical Assignment

Complete these tasks yourself.

## Task 1: Resource Group Data Source

- [ ] Create an Azure Resource Group using Azure CLI.
- [ ] Create a Terraform Data Source for that Resource Group.
- [ ] Retrieve Resource Group name.
- [ ] Retrieve Resource Group ID.
- [ ] Retrieve Azure location.
- [ ] Display the values using Terraform Outputs.

## Task 2: Virtual Network Data Source

- [ ] Create an Azure Virtual Network using Azure CLI.
- [ ] Create two Subnets.
- [ ] Read the Virtual Network using Terraform.
- [ ] Retrieve the VNet ID.
- [ ] Retrieve the address space.
- [ ] Retrieve subnet information.
- [ ] Create one additional Subnet using a Terraform Resource and the Data Source values.

## Task 3: Subscription Data Source

- [ ] Retrieve the current Azure Subscription.
- [ ] Display Subscription ID.
- [ ] Display Subscription name.
- [ ] Display Tenant ID.
- [ ] Display Subscription state.

## Task 4: Combined Practical

- [ ] Read an existing Resource Group.
- [ ] Read an existing Virtual Network.
- [ ] Read the current Azure Subscription.
- [ ] Use Data Source values inside a Resource.
- [ ] Display all important information using Outputs.
- [ ] Run `terraform plan`.
- [ ] Verify the Azure resources.
- [ ] Clean up the resources created for the lab.

---

# Section 19 – Final Revision

| Lesson | Topic | What You Learned |
|---|---|---|
| 104 | Data Sources Introduction | Read existing infrastructure |
| 105 | Resource Group Data Source | Retrieve existing RG information |
| 106 | Virtual Network Data Source | Retrieve existing VNet information |
| 107 | Subscription Data Source | Retrieve current Azure Subscription information |

## Most Important Concepts

1. `resource` creates and manages infrastructure.
2. `data` reads existing infrastructure.
3. Data Sources help reuse existing Azure resources.
4. Data Source values can be referenced inside Resources.
5. Data Sources can be used with Outputs and Local Values.
6. A Data Source does not import or take ownership of an existing resource.
7. Azure permissions and the correct Subscription context are essential.

## Final Real-World Example

Suppose your company already has:

```text
Subscription: Azure subscription 1
Resource Group: rg-network-prod
Virtual Network: vnet-production
Subnet: snet-app
```

You want to deploy a new application resource into this infrastructure.

Terraform can:

1. Read the current Subscription using `azurerm_subscription`.
2. Read the existing Resource Group using `azurerm_resource_group`.
3. Read the existing Virtual Network using `azurerm_virtual_network`.
4. Reuse the retrieved information in new Terraform Resources.
5. Deploy application infrastructure without recreating the existing network.

**That is the main purpose of Terraform Data Sources.**