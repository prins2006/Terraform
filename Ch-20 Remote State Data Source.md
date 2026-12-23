# Terraform Section 21 – Remote State Data Source with Two Terraform Projects

**Lessons 113–116 | 4 Demos | 32 Minutes**

## Learning Objectives

After completing this section, you will understand:

1. What a Terraform Remote State Data Source is.
2. Why multiple Terraform projects need to share infrastructure information.
3. How to create two independent Terraform projects.
4. How Project 1 can create network infrastructure.
5. How Project 2 can read Project 1's remote state.
6. How to use `terraform_remote_state`.
7. How to access remote state outputs.
8. How to reference a VNet ID and Subnet ID from another project.
9. How to deploy an application Virtual Machine using a shared network.
10. How to execute Terraform commands for both projects.
11. How to verify that both projects use separate state files.
12. How to clean up both projects safely.

---

# 1. Introduction: What is Terraform Remote State Data Source?

In the previous section, we learned how to store Terraform State remotely in Azure Blob Storage.

Now we will learn how to use that remote state from another Terraform project.

### First, understand the requirement.

Suppose you are working in a company where two teams manage Azure infrastructure.

**Team 1 – Network Team**

Responsible for:

- Resource Group.
- Virtual Network.
- Subnets.
- Network Security Groups.
- Network infrastructure.

**Team 2 – Application Team**

Responsible for:

- Application Virtual Machines.
- Application services.
- Network Interfaces.
- Application infrastructure.

The application team needs to deploy a Virtual Machine inside a subnet created by the network team.

But the network team and application team use separate Terraform projects.

How can Project 2 get the Subnet ID created by Project 1?

We can use the Terraform Remote State Data Source.

## 1.1 What is `terraform_remote_state`?

`terraform_remote_state` is a built-in Terraform data source that reads the latest state snapshot from another Terraform configuration's backend.

It allows one Terraform project to access the root-level output values of another Terraform project.

Example:

Project 1 creates a Virtual Network and Subnet.

Project 1 exports:

```hcl
output "vnet_id" {
  value = azurerm_virtual_network.vnet.id
}

output "subnet_id" {
  value = azurerm_subnet.subnet.id
}
```

Project 2 reads those values:

```hcl
data "terraform_remote_state" "network" {
  backend = "azurerm"

  config = {
    storage_account_name = "sttfstateprins001"
    container_name       = "tfstate"
    key                  = "network/terraform.tfstate"
    use_cli              = true
    use_azuread_auth     = true
  }
}
```

Now Project 2 can access:

```hcl
data.terraform_remote_state.network.outputs.vnet_id
```

And:

```hcl
data.terraform_remote_state.network.outputs.subnet_id
```

This allows Project 2 to reuse existing network infrastructure.

## 1.2 Why Do We Need Remote State Data Sources?

Imagine creating everything inside one Terraform project.

```text
Terraform Project
       |
       +------ Resource Group
       |
       +------ Virtual Network
       |
       +------ Subnet
       |
       +------ Virtual Machine
       |
       +------ Network Interface
```

This can become difficult to manage when the infrastructure grows.

Instead, divide the infrastructure into smaller projects.

```text
Project 1: Network
       |
       +------ Resource Group
       |
       +------ Virtual Network
       |
       +------ Subnet
                    |
                    |
                    v
              Remote State
                    |
                    |
                    v
Project 2: Application
       |
       +------ Resource Group
       |
       +------ Network Interface
       |
       +------ Virtual Machine
```

Project 1 manages network infrastructure.

Project 2 reads network information and creates application infrastructure.

## 1.3 Important Terraform Concepts

| Concept | Meaning |
|---|---|
| Remote State | State stored outside the local project |
| Backend | Defines where Terraform stores its state |
| Data Source | Reads information from an external or existing source |
| Remote State Data Source | Reads root outputs from another Terraform state |
| Output | Exposes selected values from a Terraform configuration |
| State Key | Identifies a particular state Blob in Azure Storage |

## 1.4 Difference Between Remote Backend and Remote State Data Source

These two concepts are related but different.

### Remote Backend

A remote backend stores the current project's state.

Example:

```hcl
terraform {
  backend "azurerm" {
    storage_account_name = "sttfstateprins001"
    container_name       = "tfstate"
    key                  = "network/terraform.tfstate"
  }
}
```

### Remote State Data Source

A remote state data source reads another project's state.

Example:

```hcl
data "terraform_remote_state" "network" {
  backend = "azurerm"

  config = {
    storage_account_name = "sttfstateprins001"
    container_name       = "tfstate"
    key                  = "network/terraform.tfstate"
  }
}
```

| Remote Backend | Remote State Data Source |
|---|---|
| Stores the current project's state | Reads another project's state |
| Configured in `terraform` block | Configured in `data` block |
| Used for state storage | Used for sharing outputs |
| One backend per configuration | Multiple remote state data sources can be declared |

## 1.5 Real-World Use Cases

### Use Case 1: Network and Application Projects

Network team creates a VNet and Subnet.

Application team reads the Subnet ID and deploys a VM inside it.

### Use Case 2: Security and Application Projects

Security team creates an NSG.

Application team reads the NSG ID and uses it when configuring its network infrastructure.

### Use Case 3: Shared Infrastructure

A platform team creates common infrastructure such as:

- Resource Groups.
- VNets.
- Subnets.
- Private DNS Zones.

Other Terraform projects consume the information.

### Use Case 4: Multiple Environments

Different Terraform configurations manage:

- Development infrastructure.
- Testing infrastructure.
- Production infrastructure.

Each configuration can have a separate state key.

---

# 2. Architecture of This Practical

We will implement a two-project architecture using Azure.

## 2.1 Project 1 – Network Infrastructure

Project 1 creates:

1. Network Resource Group.
2. Virtual Network.
3. Application Subnet.
4. Terraform Outputs.

The state is stored in:

```text
network/terraform.tfstate
```

## 2.2 Project 2 – Application Infrastructure

Project 2 creates:

1. Application Resource Group.
2. Network Interface.
3. Linux Virtual Machine.

Project 2 reads the Subnet ID from Project 1.

Its own state is stored in:

```text
app1/terraform.tfstate
```

## 2.3 Complete Architecture

```text
                  Azure Subscription
                         |
                         |
                 Azure Storage Account
                         |
                         v
                  Blob Container
                      tfstate
                         |
              +----------+----------+
              |                     |
              v                     v
        Project 1 State        Project 2 State
              |                     |
              v                     v
       network/terraform      app1/terraform
          .tfstate               .tfstate
              |                     |
              v                     v
       Network Project        Application Project
              |                     |
              v                     |
        Resource Group              |
              |                     |
              v                     |
        Virtual Network             |
              |                     |
              v                     |
          Subnet                    |
              |                     |
              +------ Subnet ID ----+
                         |
                         v
                 Remote State Data
                         |
                         v
                  Project 2 Reads
                    subnet_id
                         |
                         v
                  Network Interface
                         |
                         v
                    Linux VM
```

## 2.4 Project Directory Structure

Create two separate directories.

```text
terraform-remote-state-demo/
│
├── project-1-network/
│   │
│   ├── main.tf
│   ├── variables.tf
│   ├── outputs.tf
│   └── terraform.tf
│
└── project-2-app1/
    │
    ├── main.tf
    ├── variables.tf
    ├── terraform.tf
    └── outputs.tf
```

Each project has its own Terraform configuration and its own state key.

**Important:** Both projects use the same Azure Storage Account and Blob Container, but they must not use the same state key.

---

# 113. Step-01: Introduction to Terraform Remote State Data Source

## 3. What Will We Learn?

In this lesson:

1. Understand Remote State Data Source.
2. Understand two Terraform projects.
3. Understand the relationship between both projects.
4. Understand outputs.
5. Understand the `terraform_remote_state` data block.

## 3.1 How Does Project 1 Share Information?

Project 1 creates a Virtual Network.

Example:

```hcl
resource "azurerm_virtual_network" "vnet" {
  name                = "vnet-network-project"
  location            = azurerm_resource_group.network.location
  resource_group_name = azurerm_resource_group.network.name
  address_space       = ["10.0.0.0/16"]
}
```

Project 1 also creates a Subnet:

```hcl
resource "azurerm_subnet" "subnet" {
  name                 = "snet-app1"
  resource_group_name  = azurerm_resource_group.network.name
  virtual_network_name = azurerm_virtual_network.vnet.name
  address_prefixes     = ["10.0.1.0/24"]
}
```

Now Project 1 has created the network infrastructure.

But Project 2 does not automatically know the Subnet ID.

We need to expose the required information through outputs.

## 3.2 What is an Output?

An Output is a Terraform block used to expose information from a configuration.

Example:

```hcl
output "subnet_id" {
  description = "Subnet ID created by Network Project"
  value       = azurerm_subnet.subnet.id
}
```

This exposes the Subnet ID.

Run:

```bash
terraform output
```

Terraform displays the output values.

To display only the Subnet ID:

```bash
terraform output subnet_id
```

## 3.3 Why Are Outputs Required?

The remote state data source exposes root-level output values.

It does not allow another project to directly access arbitrary resources from the source project's state.

For example, this is not the correct approach:

```hcl
data.terraform_remote_state.network.azurerm_subnet.subnet.id
```

Instead, define an output in Project 1:

```hcl
output "subnet_id" {
  value = azurerm_subnet.subnet.id
}
```

Then read it in Project 2:

```hcl
data.terraform_remote_state.network.outputs.subnet_id
```

## 3.4 How Does Terraform Remote State Work?

Step-by-step workflow:

```text
Project 1
   |
   v
Create VNet and Subnet
   |
   v
Define Output Values
   |
   v
terraform apply
   |
   v
Store State in Azure Blob
   |
   v
Project 2
   |
   v
Read Remote State
   |
   v
Access Output Values
   |
   v
Create Application Infrastructure
```

## 3.5 Important Syntax

```hcl
data "terraform_remote_state" "network" {
  backend = "azurerm"

  config = {
    storage_account_name = "sttfstateprins001"
    container_name       = "tfstate"
    key                  = "network/terraform.tfstate"
  }
}
```

### Explanation

| Argument | Explanation |
|---|---|
| `data` | Declares a data source |
| `terraform_remote_state` | Built-in Terraform data source type |
| `network` | Local name assigned to this data source |
| `backend` | Backend type used by Project 1 |
| `config` | Backend configuration |
| `storage_account_name` | Azure Storage Account |
| `container_name` | Azure Blob Container |
| `key` | Exact state Blob used by Project 1 |

Access output:

```hcl
data.terraform_remote_state.network.outputs.subnet_id
```

Breakdown:

- `data`: Terraform data source.
- `terraform_remote_state`: Remote State data source.
- `network`: Data source's local name.
- `outputs`: Root-level outputs from Project 1.
- `subnet_id`: Output name defined in Project 1.

## 3.6 Important Authentication Requirement

The identity executing Project 2 needs permission to read the source state Blob.

For the practical, we will use Azure CLI authentication:

```hcl
use_cli          = true
use_azuread_auth = true
```

The signed-in Azure identity must have the appropriate Blob data permissions.

For example, the Storage Blob Data Reader role is sufficient for reading Project 1's state.

If the same identity also needs to write Project 2's state in the same Storage Account, it needs the appropriate write permissions for that state as well.

---

# 114. Step-02: Review and Create Project-1 Network Resources

## 4. Objective

In this lesson, we will create the complete Network Project.

Project 1 will create:

- Resource Group.
- Virtual Network.
- Subnet.
- Terraform Outputs.
- Remote State Backend.

## 4.1 Prerequisites

Make sure you have:

- Azure CLI installed.
- Terraform installed.
- Azure Subscription.
- Existing Storage Account.
- Existing Blob Container.
- Required Blob data permissions.
- Azure CLI authenticated.

Login:

```bash
az login
```

Verify the subscription:

```bash
az account show --output table
```

Get Subscription ID:

```bash
az account show --query id --output tsv
```

If required, select the correct subscription:

```bash
az account set --subscription "<YOUR_SUBSCRIPTION_ID>"
```

## 4.2 Verify Existing Backend Storage

This practical assumes that you completed Section 20 and already created:

```text
Resource Group: rg-terraform-state
Storage Account: <YOUR_STORAGE_ACCOUNT>
Container: tfstate
```

Verify the container:

```bash
az storage container show --name tfstate --account-name <YOUR_STORAGE_ACCOUNT> --auth-mode login
```

Do not create a second Storage Account unnecessarily.

## 4.3 Create Project Directory

```bash
mkdir -p terraform-remote-state-demo/project-1-network
```

Move into the directory:

```bash
cd terraform-remote-state-demo/project-1-network
```

## 4.4 Project-1 Directory Structure

```text
project-1-network/
│
├── main.tf
├── variables.tf
├── outputs.tf
└── terraform.tf
```

## 4.5 Create `terraform.tf`

This file contains Terraform requirements and backend configuration.

```hcl
terraform {
  required_version = ">= 1.0.0"

  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 4.0"
    }
  }

  backend "azurerm" {
    storage_account_name = "sttfstateprins001"
    container_name       = "tfstate"
    key                  = "network/terraform.tfstate"
    use_cli              = true
    use_azuread_auth     = true
  }
}
```

Replace the Storage Account name with the one you created in Section 20.

### Important: State Key

```hcl
key = "network/terraform.tfstate"
```

This is Project 1's unique state file.

It is different from Project 2's state key.

## 4.6 Create `variables.tf`

```hcl
variable "subscription_id" {
  description = "Azure Subscription ID"
  type        = string
}

variable "location" {
  description = "Azure Region"
  type        = string
  default     = "Australia East"
}

variable "network_resource_group_name" {
  description = "Network Resource Group Name"
  type        = string
  default     = "rg-network-project"
}

variable "vnet_name" {
  description = "Virtual Network Name"
  type        = string
  default     = "vnet-network-project"
}

variable "vnet_address_space" {
  description = "Virtual Network Address Space"
  type        = list(string)
  default     = ["10.0.0.0/16"]
}

variable "subnet_name" {
  description = "Application Subnet Name"
  type        = string
  default     = "snet-app1"
}

variable "subnet_address_prefixes" {
  description = "Subnet Address Prefixes"
  type        = list(string)
  default     = ["10.0.1.0/24"]
}
```

### Explanation

| Variable | Purpose |
|---|---|
| `subscription_id` | Azure Subscription ID |
| `location` | Azure deployment region |
| `network_resource_group_name` | Network Resource Group |
| `vnet_name` | Virtual Network name |
| `vnet_address_space` | VNet address range |
| `subnet_name` | Subnet name |
| `subnet_address_prefixes` | Subnet address range |

## 4.7 Create `main.tf`

This file contains the AzureRM Provider and network resources.

```hcl
provider "azurerm" {
  features {}
  subscription_id = var.subscription_id
}

resource "azurerm_resource_group" "network" {
  name     = var.network_resource_group_name
  location = var.location

  tags = {
    environment = "learning"
    project     = "network"
    managed_by  = "terraform"
  }
}

resource "azurerm_virtual_network" "vnet" {
  name                = var.vnet_name
  location            = azurerm_resource_group.network.location
  resource_group_name = azurerm_resource_group.network.name
  address_space       = var.vnet_address_space

  tags = {
    environment = "learning"
    project     = "network"
  }
}

resource "azurerm_subnet" "subnet" {
  name                 = var.subnet_name
  resource_group_name  = azurerm_resource_group.network.name
  virtual_network_name = azurerm_virtual_network.vnet.name
  address_prefixes     = var.subnet_address_prefixes
}
```

### Explanation of Resource Group

```hcl
resource "azurerm_resource_group" "network"
```

Creates an Azure Resource Group.

### Explanation of Virtual Network

```hcl
resource "azurerm_virtual_network" "vnet"
```

Creates a Virtual Network inside the Resource Group.

Address range:

```hcl
address_space = ["10.0.0.0/16"]
```

### Explanation of Subnet

```hcl
resource "azurerm_subnet" "subnet"
```

Creates a subnet inside the Virtual Network.

Address range:

```hcl
address_prefixes = ["10.0.1.0/24"]
```

The Subnet address range must be within the VNet address space.

## 4.8 Create `outputs.tf`

This is the most important file for Section 21.

We need to expose the information that Project 2 requires.

```hcl
output "network_resource_group_name" {
  description = "Network Resource Group Name"
  value       = azurerm_resource_group.network.name
}

output "network_resource_group_id" {
  description = "Network Resource Group ID"
  value       = azurerm_resource_group.network.id
}

output "vnet_name" {
  description = "Virtual Network Name"
  value       = azurerm_virtual_network.vnet.name
}

output "vnet_id" {
  description = "Virtual Network ID"
  value       = azurerm_virtual_network.vnet.id
}

output "subnet_name" {
  description = "Application Subnet Name"
  value       = azurerm_subnet.subnet.name
}

output "subnet_id" {
  description = "Application Subnet ID"
  value       = azurerm_subnet.subnet.id
}

output "vnet_address_space" {
  description = "Virtual Network Address Space"
  value       = azurerm_virtual_network.vnet.address_space
}
```

### Why Are These Outputs Important?

Project 2 needs the Subnet ID to create its Network Interface.

It may also need:

- VNet ID.
- VNet name.
- Subnet name.
- Resource Group name.

These values are made available through Project 1 outputs.

## 4.9 Configure Azure CLI Variable

Set the Subscription ID:

```bash
export TF_VAR_subscription_id=$(az account show --query id --output tsv)
```

Verify:

```bash
echo $TF_VAR_subscription_id
```

Terraform automatically reads environment variables with the `TF_VAR_` prefix.

## 4.10 Initialize Project 1

```bash
terraform init
```

Expected:

```text
Terraform has been successfully initialized!
```

Terraform initializes:

- AzureRM Provider.
- AzureRM Backend.
- Remote State Storage.

## 4.11 Format Configuration

```bash
terraform fmt
```

## 4.12 Validate Configuration

```bash
terraform validate
```

Expected:

```text
Success! The configuration is valid.
```

## 4.13 Generate Execution Plan

```bash
terraform plan
```

Terraform should show the following resources to create:

```text
azurerm_resource_group.network
azurerm_virtual_network.vnet
azurerm_subnet.subnet
```

## 4.14 Apply Configuration

```bash
terraform apply
```

Review the plan and enter:

```text
yes
```

Terraform creates the network infrastructure in Azure.

## 4.15 Verify Project 1 Outputs

Display all outputs:

```bash
terraform output
```

Display only the Subnet ID:

```bash
terraform output subnet_id
```

Display VNet ID:

```bash
terraform output vnet_id
```

Display VNet name:

```bash
terraform output vnet_name
```

## 4.16 Verify Azure Resources

Check Resource Group:

```bash
az group show --name rg-network-project --output table
```

Check Virtual Network:

```bash
az network vnet show --resource-group rg-network-project --name vnet-network-project --output table
```

Check Subnet:

```bash
az network vnet subnet show --resource-group rg-network-project --vnet-name vnet-network-project --name snet-app1 --output table
```

## 4.17 Verify Project 1 Remote State Blob

```bash
az storage blob list --account-name sttfstateprins001 --container-name tfstate --auth-mode login --output table
```

Expected Blob:

```text
network/terraform.tfstate
```

Your Storage Container now contains Project 1's state.

```text
Storage Account
      |
      v
Container: tfstate
      |
      v
network/terraform.tfstate
```

**Lesson 114 completed:** Project 1 has created the network infrastructure and published its outputs.

---

# 115. Step-03: Review Project-2-app1 Terraform Configurations

## 5. Objective

Now we will create Project 2.

Project 2 will:

1. Connect to Azure.
2. Read Project 1's remote state.
3. Access the Subnet ID.
4. Create an application Resource Group.
5. Create a Network Interface.
6. Create a Linux Virtual Machine inside Project 1's Subnet.

This is the main demonstration of the `terraform_remote_state` data source.

## 5.1 Create Project 2 Directory

From the main project directory:

```bash
mkdir -p project-2-app1
```

Move into Project 2:

```bash
cd project-2-app1
```

## 5.2 Project 2 Structure

```text
project-2-app1/
│
├── main.tf
├── variables.tf
├── outputs.tf
└── terraform.tf
```

## 5.3 Create `terraform.tf`

Project 2 uses the same Azure Storage Account and Blob Container.

But it uses a different state key.

```hcl
terraform {
  required_version = ">= 1.0.0"

  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 4.0"
    }
  }

  backend "azurerm" {
    storage_account_name = "sttfstateprins001"
    container_name       = "tfstate"
    key                  = "app1/terraform.tfstate"
    use_cli              = true
    use_azuread_auth     = true
  }
}
```

### Important Difference

Project 1:

```hcl
key = "network/terraform.tfstate"
```

Project 2:

```hcl
key = "app1/terraform.tfstate"
```

Both projects share the same Storage Account and Container, but they have separate state files.

## 5.4 Create `variables.tf`

```hcl
variable "subscription_id" {
  description = "Azure Subscription ID"
  type        = string
}

variable "location" {
  description = "Azure Region"
  type        = string
  default     = "Australia East"
}

variable "app_resource_group_name" {
  description = "Application Resource Group Name"
  type        = string
  default     = "rg-app1-project"
}

variable "vm_name" {
  description = "Application Virtual Machine Name"
  type        = string
  default     = "vm-app1"
}

variable "vm_size" {
  description = "Virtual Machine Size"
  type        = string
  default     = "Standard_B1s"
}

variable "admin_username" {
  description = "Linux VM Administrator Username"
  type        = string
  default     = "azureuser"
}

variable "ssh_public_key" {
  description = "SSH Public Key for Linux VM"
  type        = string
}
```

### Explanation

| Variable | Purpose |
|---|---|
| `subscription_id` | Azure Subscription ID |
| `location` | Azure region |
| `app_resource_group_name` | Application Resource Group |
| `vm_name` | Virtual Machine name |
| `vm_size` | VM size |
| `admin_username` | Linux administrator username |
| `ssh_public_key` | Public SSH key used for authentication |

## 5.5 Create SSH Key

If you do not already have an SSH key, create one on Ubuntu:

```bash
ssh-keygen -t ed25519 -f ~/.ssh/terraform_azure -C "terraform-azure-lab"
```

This creates:

```text
~/.ssh/terraform_azure
~/.ssh/terraform_azure.pub
```

The `.pub` file contains the public key.

Read the public key:

```bash
cat ~/.ssh/terraform_azure.pub
```

Set the public key as an environment variable:

```bash
export TF_VAR_ssh_public_key="$(cat ~/.ssh/terraform_azure.pub)"
```

**Security:** Never share or commit the private key file `terraform_azure` to GitHub.

## 5.6 Configure Subscription ID

```bash
export TF_VAR_subscription_id=$(az account show --query id --output tsv)
```

Verify:

```bash
echo $TF_VAR_subscription_id
```

## 5.7 Create `main.tf`

This file contains:

1. AzureRM Provider.
2. Remote State Data Source.
3. Application Resource Group.
4. Network Interface.
5. Linux Virtual Machine.

```hcl
provider "azurerm" {
  features {}
  subscription_id = var.subscription_id
}

# Read Project 1 Remote State
data "terraform_remote_state" "network" {
  backend = "azurerm"

  config = {
    storage_account_name = "sttfstateprins001"
    container_name       = "tfstate"
    key                  = "network/terraform.tfstate"
    use_cli              = true
    use_azuread_auth     = true
  }
}

# Application Resource Group
resource "azurerm_resource_group" "app" {
  name     = var.app_resource_group_name
  location = var.location

  tags = {
    environment = "learning"
    project     = "app1"
    managed_by  = "terraform"
  }
}

# Application Network Interface
resource "azurerm_network_interface" "app" {
  name                = "nic-app1"
  location            = azurerm_resource_group.app.location
  resource_group_name = azurerm_resource_group.app.name

  ip_configuration {
    name                          = "internal"
    subnet_id                     = data.terraform_remote_state.network.outputs.subnet_id
    private_ip_address_allocation = "Dynamic"
  }
}

# Application Linux Virtual Machine
resource "azurerm_linux_virtual_machine" "app" {
  name                = var.vm_name
  resource_group_name = azurerm_resource_group.app.name
  location            = azurerm_resource_group.app.location
  size                = var.vm_size
  admin_username      = var.admin_username

  network_interface_ids = [
    azurerm_network_interface.app.id
  ]

  disable_password_authentication = true

  admin_ssh_key {
    username   = var.admin_username
    public_key = var.ssh_public_key
  }

  os_disk {
    caching              = "ReadWrite"
    storage_account_type = "Standard_LRS"
  }

  source_image_reference {
    publisher = "Canonical"
    offer     = "0001-com-ubuntu-server-jammy"
    sku       = "22_04-lts"
    version   = "latest"
  }

  tags = {
    environment = "learning"
    project     = "app1"
    managed_by  = "terraform"
  }
}
```

Replace the Storage Account name with your actual Storage Account.

## 5.8 Understand the Remote State Data Source

This is the most important part:

```hcl
data "terraform_remote_state" "network" {
  backend = "azurerm"

  config = {
    storage_account_name = "sttfstateprins001"
    container_name       = "tfstate"
    key                  = "network/terraform.tfstate"
    use_cli              = true
    use_azuread_auth     = true
  }
}
```

### Explanation

```hcl
data "terraform_remote_state" "network"
```

This declares a remote state data source.

`network` is the local name used in Project 2.

```hcl
backend = "azurerm"
```

Project 1 stores its state using the AzureRM backend.

```hcl
storage_account_name = "sttfstateprins001"
```

Specifies the Azure Storage Account.

```hcl
container_name = "tfstate"
```

Specifies the Blob Container.

```hcl
key = "network/terraform.tfstate"
```

Specifies Project 1's exact state file.

### Very Important

The key must match Project 1's backend key.

If Project 1 uses:

```hcl
key = "network/terraform.tfstate"
```

Project 2 must read:

```hcl
key = "network/terraform.tfstate"
```

If the key is incorrect, Terraform will not read the intended state.

## 5.9 Understand How Project 2 Uses the Subnet ID

Inside the Network Interface:

```hcl
subnet_id = data.terraform_remote_state.network.outputs.subnet_id
```

This is the connection between Project 1 and Project 2.

Breakdown:

```text
data
 |
 +--- terraform_remote_state
          |
          +--- network
                  |
                  +--- outputs
                          |
                          +--- subnet_id
```

Project 1 creates the Subnet.

Project 1 exports its Subnet ID.

Project 2 reads that ID.

Project 2 attaches its Network Interface to the existing Subnet.

## 5.10 Create `outputs.tf`

```hcl
output "app_resource_group_name" {
  description = "Application Resource Group Name"
  value       = azurerm_resource_group.app.name
}

output "vm_name" {
  description = "Application Virtual Machine Name"
  value       = azurerm_linux_virtual_machine.app.name
}

output "vm_id" {
  description = "Application Virtual Machine ID"
  value       = azurerm_linux_virtual_machine.app.id
}

output "network_interface_id" {
  description = "Application Network Interface ID"
  value       = azurerm_network_interface.app.id
}

output "network_subnet_id" {
  description = "Subnet ID read from Project 1"
  value       = data.terraform_remote_state.network.outputs.subnet_id
}

output "vm_private_ip" {
  description = "Application VM Private IP Address"
  value       = azurerm_network_interface.app.private_ip_address
}
```

## 5.11 Initialize Project 2

```bash
terraform init
```

Terraform initializes:

- AzureRM Provider.
- Project 2 AzureRM Backend.
- Built-in Terraform Remote State Data Source.

## 5.12 Format and Validate

```bash
terraform fmt
```

```bash
terraform validate
```

Expected:

```text
Success! The configuration is valid.
```

## 5.13 Generate Plan

```bash
terraform plan
```

Terraform reads Project 1's state.

It accesses:

```hcl
data.terraform_remote_state.network.outputs.subnet_id
```

Then it plans the application infrastructure.

Expected resources:

```text
azurerm_resource_group.app
azurerm_network_interface.app
azurerm_linux_virtual_machine.app
```

## 5.14 Apply Project 2

```bash
terraform apply
```

Review the plan and enter:

```text
yes
```

Terraform creates:

- Application Resource Group.
- Network Interface.
- Linux Virtual Machine.

The VM's Network Interface uses the Subnet created by Project 1.

## 5.15 Verify Project 2 Outputs

```bash
terraform output
```

Display the VM private IP:

```bash
terraform output vm_private_ip
```

Display the network Subnet ID:

```bash
terraform output network_subnet_id
```

Compare it with Project 1:

```bash
cd ../project-1-network
```

```bash
terraform output subnet_id
```

Both values should match.

## 5.16 Important Architecture Observation

The two projects have separate state files.

```text
Azure Storage Account
       |
       v
Container: tfstate
       |
       +------ network/terraform.tfstate
       |
       +------ app1/terraform.tfstate
```

Project 1 owns the VNet and Subnet.

Project 2 owns the application VM and NIC.

Project 2 only reads Project 1's output.

It does not become the owner of Project 1's network resources.

---

# 116. Step-04: Execute Terraform Commands for Project-2, Verify and CleanUp Both Projects

## 6. Objective

In this lesson, we will:

1. Execute Terraform commands for Project 1.
2. Execute Terraform commands for Project 2.
3. Verify remote state.
4. Verify remote state outputs.
5. Verify Azure resources.
6. Understand the relationship between both projects.
7. Clean up resources in the correct order.

## 6.1 Verify Both State Files

List all Blobs:

```bash
az storage blob list --account-name sttfstateprins001 --container-name tfstate --auth-mode login --output table
```

Expected:

```text
network/terraform.tfstate
app1/terraform.tfstate
```

Both projects have independent remote state.

## 6.2 Verify Project 1

Move to Project 1:

```bash
cd ../project-1-network
```

Initialize:

```bash
terraform init
```

Verify:

```bash
terraform state list
```

Expected:

```text
azurerm_resource_group.network
azurerm_subnet.subnet
azurerm_virtual_network.vnet
```

Check outputs:

```bash
terraform output
```

Check Subnet ID:

```bash
terraform output subnet_id
```

## 6.3 Verify Project 2

Move to Project 2:

```bash
cd ../project-2-app1
```

Initialize:

```bash
terraform init
```

Check resources:

```bash
terraform state list
```

Expected:

```text
azurerm_linux_virtual_machine.app
azurerm_network_interface.app
azurerm_resource_group.app
```

Check output:

```bash
terraform output
```

## 6.4 Verify Azure Resource Groups

Check Network Resource Group:

```bash
az group show --name rg-network-project --output table
```

Check Application Resource Group:

```bash
az group show --name rg-app1-project --output table
```

## 6.5 Verify Virtual Network

```bash
az network vnet show --resource-group rg-network-project --name vnet-network-project --output table
```

## 6.6 Verify Subnet

```bash
az network vnet subnet show --resource-group rg-network-project --vnet-name vnet-network-project --name snet-app1 --output table
```

## 6.7 Verify Virtual Machine

```bash
az vm show --resource-group rg-app1-project --name vm-app1 --show-details --output table
```

## 6.8 Verify Network Interface

```bash
az network nic show --resource-group rg-app1-project --name nic-app1 --output json
```

Look for:

```text
ipConfigurations
    |
    +--- subnet
            |
            +--- id
```

The Subnet ID should match Project 1's Subnet ID.

## 6.9 Understand Project Execution Order

The correct execution order is:

```text
Step 1
  |
  v
Create Project 1 Network Infrastructure
  |
  v
Run terraform apply
  |
  v
Publish Project 1 Outputs
  |
  v
Store Network State in Azure
  |
  v
Step 2
  |
  v
Initialize Project 2
  |
  v
Read Project 1 Remote State
  |
  v
Access Subnet ID
  |
  v
Create Project 2 Application Infrastructure
  |
  v
Store Project 2 State in Azure
```

**Important:** Terraform does not automatically execute Project 1 before Project 2. You must apply Project 1 first, because Project 2 needs its state file and outputs to exist.

## 6.10 What Happens If Project 1 Changes?

Suppose the network team changes the Subnet address range.

Project 1 is updated and applied.

The remote state is updated.

Project 2 reads the latest state when it refreshes the remote state data source during planning or another appropriate evaluation.

However, Project 2 does not automatically run just because Project 1 changed.

You must run:

```bash
terraform plan
```

in Project 2 to review whether the changed network information affects its resources.

## 6.11 What Happens If Project 1 Is Destroyed?

Suppose Project 1 is destroyed while Project 2's VM is still attached to its Subnet.

Azure may prevent deletion of the Subnet or VNet while dependent resources still use it.

Even if the network is removed by some other means, Project 2's configuration will no longer have a valid Subnet ID to read.

Therefore, the recommended destruction order is:

```text
First: Project 2 Application
             |
             v
     Delete VM and NIC
             |
             v
Second: Project 1 Network
             |
             v
     Delete Subnet and VNet
             |
             v
     Delete Network RG
```

## 6.12 Cleanup Project 2

Move into Project 2:

```bash
cd project-2-app1
```

Review the destroy plan:

```bash
terraform plan -destroy
```

Destroy the application infrastructure:

```bash
terraform destroy
```

Confirm:

```text
yes
```

Verify:

```bash
az group show --name rg-app1-project
```

The application Resource Group should no longer exist.

## 6.13 Cleanup Project 1

Move into Project 1:

```bash
cd ../project-1-network
```

Run:

```bash
terraform plan -destroy
```

Destroy:

```bash
terraform destroy
```

Confirm:

```text
yes
```

Verify:

```bash
az group show --name rg-network-project
```

The network Resource Group should no longer exist.

## 6.14 What About the Remote State Storage Account?

Do not delete the Storage Account while the remote state is still needed.

The Storage Account contains:

```text
network/terraform.tfstate
app1/terraform.tfstate
```

If this is only a learning lab and you have finished the work, you can remove the backend resources after preserving any state files or other information you need.

For future practicals, it is better to keep the shared backend Storage Account and reuse it.

---

# 7. Important Terraform Concepts – Detailed Revision

## 7.1 What is a Data Source?

A Data Source reads information from an existing resource or external system.

Example:

```hcl
data "azurerm_resource_group" "existing" {
  name = "rg-existing"
}
```

It reads an existing Azure Resource Group.

A data source generally does not create the resource it reads.

## 7.2 What is a Terraform Remote State Data Source?

It reads root-level outputs from another Terraform configuration's state.

Example:

```hcl
data "terraform_remote_state" "network" {
  backend = "azurerm"

  config = {
    storage_account_name = "sttfstateprins001"
    container_name       = "tfstate"
    key                  = "network/terraform.tfstate"
    use_cli              = true
    use_azuread_auth     = true
  }
}
```

## 7.3 What is the Purpose of `outputs`?

Outputs expose values from a Terraform configuration.

Example:

```hcl
output "subnet_id" {
  value = azurerm_subnet.subnet.id
}
```

Project 2 reads it using:

```hcl
data.terraform_remote_state.network.outputs.subnet_id
```

## 7.4 Can We Access Resources Directly?

No. The remote state data source exposes root-level outputs, not arbitrary resource attributes.

Incorrect:

```hcl
data.terraform_remote_state.network.azurerm_subnet.subnet.id
```

Correct:

```hcl
data.terraform_remote_state.network.outputs.subnet_id
```

## 7.5 Can We Use Multiple Remote State Data Sources?

Yes.

For example, an application project could read Network and Security projects.

```hcl
data "terraform_remote_state" "network" {
  backend = "azurerm"

  config = {
    storage_account_name = "sttfstateprins001"
    container_name       = "tfstate"
    key                  = "network/terraform.tfstate"
    use_cli              = true
    use_azuread_auth     = true
  }
}

data "terraform_remote_state" "security" {
  backend = "azurerm"

  config = {
    storage_account_name = "sttfstateprins001"
    container_name       = "tfstate"
    key                  = "security/terraform.tfstate"
    use_cli              = true
    use_azuread_auth     = true
  }
}
```

Now the application project can read outputs from both configurations.

## 7.6 Can We Use Different Storage Accounts?

Yes.

The data source configuration must point to the correct Storage Account, Container, State Key, and authentication settings.

The identity must have permission to read the source state.

## 7.7 Does Project 2 Modify Project 1?

No.

Project 2 reads the outputs from Project 1.

It does not take ownership of Project 1's resources.

For example:

- Project 1 manages the Subnet.
- Project 2 reads the Subnet ID.
- Project 2 creates a NIC attached to that Subnet.

## 7.8 Does Project 2 Automatically Update When Project 1 Changes?

No.

Project 2 is not automatically executed when Project 1 changes.

Run Project 2's plan and apply workflow when a change in Project 1 needs to be reflected in Project 2.

---

# 8. Important Security Considerations

## 8.1 Remote State Can Contain Sensitive Information

Terraform State may contain:

- Passwords.
- Connection strings.
- Resource IDs.
- Infrastructure configuration.
- Sensitive attributes.

Even if a Terraform output is marked `sensitive`, the underlying state can still contain its value.

## 8.2 Important Security Limitation

The `terraform_remote_state` data source exposes only root-level outputs through its Terraform expression interface.

However, the identity reading those outputs must be able to access the complete state snapshot.

Therefore, do not assume that remote state outputs are a secure way to share only selected non-sensitive information.

For sensitive environments, consider publishing required values through a more narrowly scoped mechanism, such as Azure App Configuration, Key Vault, or another approved configuration store.

## 8.3 Recommended Security Practices

1. Use Microsoft Entra ID authentication.
2. Avoid Storage Account keys in configuration.
3. Use least-privilege RBAC permissions.
4. Restrict access to the state container.
5. Enable Blob Versioning.
6. Enable appropriate soft-delete protection.
7. Never commit state files to Git.
8. Never commit SSH private keys.
9. Protect CI/CD credentials.
10. Use separate state keys for different projects and environments.

---

# 9. Troubleshooting Common Errors

## Issue 1: Failed to Retrieve Remote State

Possible error:

```text
Error: Failed to get existing workspaces
```

Possible reasons:

- Incorrect Storage Account name.
- Incorrect Container name.
- Incorrect state key.
- Azure CLI login expired.
- Missing Blob data permissions.

Solutions:

```bash
az login
```

```bash
az account show --output table
```

Verify the Blob:

```bash
az storage blob list --account-name sttfstateprins001 --container-name tfstate --auth-mode login --output table
```

Check the exact state key in Project 2.

## Issue 2: Authorization Permission Error

Possible error:

```text
AuthorizationPermissionMismatch
```

Reason:

The authenticated user does not have sufficient Blob data permissions.

Solution:

Check the role assignments and assign an appropriate Blob data role at the Storage Account or Container scope.

For example, the identity reading Project 1's state needs Storage Blob Data Reader.

## Issue 3: Project 1 State Does Not Exist

Possible error:

```text
Failed to read state
```

Reason:

Project 1 has not been applied, or Project 2 references the wrong key.

Solution:

First execute Project 1:

```bash
terraform init
```

```bash
terraform apply
```

Then verify:

```bash
az storage blob list --account-name sttfstateprins001 --container-name tfstate --auth-mode login --output table
```

## Issue 4: Unsupported Attribute `subnet_id`

Possible error:

```text
This object does not have an attribute named "subnet_id"
```

Reason:

Project 1 does not define the required output, or the output name is different.

Solution:

In Project 1, define:

```hcl
output "subnet_id" {
  value = azurerm_subnet.subnet.id
}
```

Apply Project 1 again:

```bash
terraform apply
```

Then run Project 2:

```bash
terraform plan
```

## Issue 5: Incorrect State Key

Project 1:

```hcl
key = "network/terraform.tfstate"
```

Project 2 must read the same key:

```hcl
key = "network/terraform.tfstate"
```

Do not accidentally use:

```hcl
key = "app1/terraform.tfstate"
```

inside the remote state data source, because that is Project 2's own state key.

## Issue 6: Virtual Machine Size Not Available

Possible error:

```text
SkuNotAvailable
```

Reason:

The selected VM size is not available in the region or subscription.

Solution:

Choose another VM size available in your Azure region and subscription.

Check available VM sizes:

```bash
az vm list-skus --location australiaeast --resource-type virtualMachines --output table
```

Also check subscription quota and regional availability.

## Issue 7: SSH Public Key Error

Possible error:

```text
Invalid SSH public key
```

Check the key:

```bash
cat ~/.ssh/terraform_azure.pub
```

Set it again:

```bash
export TF_VAR_ssh_public_key="$(cat ~/.ssh/terraform_azure.pub)"
```

Do not use the private key as the VM's public key.

---

# 10. Interview Questions and Answers

## Basic Questions

### Q1. What is Terraform Remote State Data Source?

It is a built-in Terraform data source that reads root-level output values from another Terraform configuration's remote state.

### Q2. Why do we use `terraform_remote_state`?

We use it to share infrastructure information between independent Terraform projects.

### Q3. What is the difference between Remote State and Remote State Data Source?

Remote State stores the current project's state remotely. Remote State Data Source reads outputs from another project's remote state.

### Q4. What is an Output in Terraform?

An Output exposes information from a Terraform configuration.

### Q5. Why do we need outputs in Project 1?

Project 2 needs specific values such as VNet ID or Subnet ID. Outputs make these values available to another Terraform configuration.

### Q6. Can we access a resource directly from another project's remote state?

No. We need to expose the required resource attributes through root-level outputs.

### Q7. What is a Terraform Data Source?

A data source reads information from an existing resource or external system.

### Q8. Is `terraform_remote_state` a built-in data source?

Yes. Terraform includes it and does not require a separate third-party provider declaration.

### Q9. Can two Terraform projects use the same Storage Account?

Yes. They can use the same Storage Account and Container with separate state keys.

### Q10. Why should we use separate state keys?

Separate keys ensure that each Terraform project manages its own state independently.

## Intermediate Questions

### Q11. What is the purpose of the `backend` argument in `terraform_remote_state`?

It specifies the backend type used by the source Terraform configuration.

### Q12. What is the purpose of `config`?

It provides the backend configuration needed to locate and access the source state.

### Q13. What does `outputs` represent?

It contains the root-level output values exposed by the source Terraform configuration.

### Q14. Can we use multiple remote state data sources?

Yes. A project can read outputs from multiple remote Terraform configurations.

### Q15. Does Project 2 own Project 1's resources?

No. Project 2 only reads Project 1's outputs. Project 1 remains responsible for managing its own resources.

### Q16. What happens if Project 1 is destroyed?

Project 2 may lose access to the infrastructure it depends on. Dependent resources should be destroyed or migrated before the network is removed.

### Q17. Does Project 2 automatically update after Project 1 changes?

No. Project 2 must run its own plan and apply workflow.

### Q18. What is the difference between `terraform output` and `terraform_remote_state`?

`terraform output` displays outputs from the current configuration. `terraform_remote_state` reads root outputs from another configuration.

### Q19. Can we read a state file from another Azure Storage Account?

Yes, if the correct backend configuration and permissions are provided.

### Q20. Does remote state data source require the source project's provider?

No. It is built into Terraform. However, it still needs valid backend access and authentication.

## Scenario-Based Questions

### Q21. The network team creates a Subnet, and the application team needs to deploy a VM inside it. How do you implement this?

The network project creates the Subnet and exports its ID through an output. The application project uses `terraform_remote_state` to read that output and passes it to the VM's Network Interface.

### Q22. Project 2 cannot find the Subnet ID. What will you check?

I will verify:

1. Project 1 has been applied.
2. The `subnet_id` output exists.
3. Project 2 uses the correct Storage Account.
4. Project 2 uses the correct Container.
5. Project 2 references the correct state key.
6. The identity has permission to read the state.

### Q23. Can two projects manage the same Azure Virtual Network independently?

They should not both manage the same resource in separate state files. That can cause conflicting ownership and state problems. One project should own the resource, while the other reads its outputs or consumes a published identifier.

### Q24. What happens if Project 1 changes its Subnet ID?

Project 2 reads the latest output when it refreshes the remote state data source. You should run Project 2's plan to determine whether the change affects its resources.

### Q25. How would you organize a large enterprise Terraform project?

I would divide infrastructure into logical projects, for example:

- Network project.
- Security project.
- Shared platform project.
- Database project.
- Application project.

Each project would have separate state storage keys, controlled access, and clearly defined outputs.

### Q26. Is `terraform_remote_state` always the best way to share information?

No. It is convenient, but users who can read remote outputs also need access to the full state snapshot. For sensitive data, a dedicated configuration store or service is often more appropriate.

### Q27. Why should we destroy Project 2 before Project 1?

Project 2 depends on Project 1's Subnet. Removing the application VM and NIC first avoids dependency problems when deleting the VNet and Subnet.

### Q28. What is the difference between `data.azurerm_subnet` and `data.terraform_remote_state`?

`data.azurerm_subnet` queries an existing Subnet directly from Azure using the AzureRM Provider. `data.terraform_remote_state` reads an output previously published by another Terraform configuration.

---

# 11. Practical Exercises

Try these exercises after completing the main demo.

## Exercise 1 – Add Another Subnet

Modify Project 1 to create a second subnet.

Example:

```hcl
resource "azurerm_subnet" "database" {
  name                 = "snet-database"
  resource_group_name  = azurerm_resource_group.network.name
  virtual_network_name = azurerm_virtual_network.vnet.name
  address_prefixes     = ["10.0.2.0/24"]
}
```

Create an output:

```hcl
output "database_subnet_id" {
  value = azurerm_subnet.database.id
}
```

Apply Project 1.

## Exercise 2 – Read the Second Subnet in Project 2

Add another output in Project 2:

```hcl
output "database_subnet_id_from_network_project" {
  value = data.terraform_remote_state.network.outputs.database_subnet_id
}
```

Run:

```bash
terraform plan
```

Verify the output.

## Exercise 3 – Create a Second Application

Create another Network Interface and attach it to the second Subnet.

This helps you understand how multiple Terraform projects can reuse network infrastructure.

## Exercise 4 – Add a Security Project

Create a third Terraform project.

Its responsibilities:

- Create a Network Security Group.
- Export the NSG ID.
- Let Project 2 read the NSG output.

## Exercise 5 – Verify State Separation

Run:

```bash
az storage blob list --account-name sttfstateprins001 --container-name tfstate --auth-mode login --output table
```

Verify that the following state files exist:

```text
network/terraform.tfstate
app1/terraform.tfstate
security/terraform.tfstate
```

---

# 12. Section 21 – Practical Checklist

## Project 1 – Network

- [ ] Create Project 1 directory.
- [ ] Configure AzureRM Provider.
- [ ] Configure AzureRM Backend.
- [ ] Use `network/terraform.tfstate` as the state key.
- [ ] Create Network Resource Group.
- [ ] Create Virtual Network.
- [ ] Create Subnet.
- [ ] Define output for VNet ID.
- [ ] Define output for Subnet ID.
- [ ] Run `terraform init`.
- [ ] Run `terraform fmt`.
- [ ] Run `terraform validate`.
- [ ] Run `terraform plan`.
- [ ] Run `terraform apply`.
- [ ] Verify outputs.
- [ ] Verify remote state Blob.

## Project 2 – Application

- [ ] Create Project 2 directory.
- [ ] Configure AzureRM Provider.
- [ ] Configure a separate backend state key.
- [ ] Use `app1/terraform.tfstate`.
- [ ] Define `terraform_remote_state`.
- [ ] Read Project 1's Subnet ID.
- [ ] Create Application Resource Group.
- [ ] Create Network Interface.
- [ ] Create SSH key.
- [ ] Create Linux Virtual Machine.
- [ ] Run `terraform init`.
- [ ] Run `terraform fmt`.
- [ ] Run `terraform validate`.
- [ ] Run `terraform plan`.
- [ ] Run `terraform apply`.
- [ ] Verify VM and NIC.
- [ ] Verify Subnet ID matches Project 1.

## Cleanup

- [ ] Destroy Project 2 first.
- [ ] Verify Application Resource Group deletion.
- [ ] Destroy Project 1 second.
- [ ] Verify Network Resource Group deletion.
- [ ] Preserve the remote backend Storage Account if it will be reused.

---

# 13. Section 21 – Final Revision

| Lesson | Topic | Main Learning |
|---|---|---|
| 113 | Remote State Data Source Introduction | Understand sharing state outputs |
| 114 | Create Project-1 Network Resources | Create VNet, Subnet, and outputs |
| 115 | Review Project-2 App1 Configurations | Read Subnet ID using `terraform_remote_state` |
| 116 | Execute, Verify and Clean Up | Verify both projects and clean up safely |

## Most Important Terraform Syntax

### Project 1 – Output

```hcl
output "subnet_id" {
  value = azurerm_subnet.subnet.id
}
```

### Project 2 – Remote State Data Source

```hcl
data "terraform_remote_state" "network" {
  backend = "azurerm"

  config = {
    storage_account_name = "sttfstateprins001"
    container_name       = "tfstate"
    key                  = "network/terraform.tfstate"
    use_cli              = true
    use_azuread_auth     = true
  }
}
```

### Project 2 – Access Remote Output

```hcl
subnet_id = data.terraform_remote_state.network.outputs.subnet_id
```

## Final Concept to Remember

**Project 1 creates the network infrastructure and exports its information through Terraform Outputs.**

**Project 2 reads those outputs using `terraform_remote_state` and uses the existing network infrastructure to deploy application resources.**

The two projects share information but maintain separate Terraform state files.

This is an important pattern in real-world DevOps environments where Network, Security, Platform, and Application teams manage infrastructure independently.