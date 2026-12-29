 

# Terraform Section 28: Terraform Modules – Use Public Registry Module

## Course topics covered

1. Step 00 – Terraform Modules Overall Introduction.
2. Step 01 – Understand Terraform Modules and Their Features.
3. Step 02 – Create VNet Module and Reference It in VM NIC Resource.
4. Step 03 – Execute Terraform Commands, Verify VNet, Subnet and Access Sample App.
5. Step 04 – Taint Child Module Resources and Clean-Up.

---

# 1. Step 00 – Terraform Modules Overall Introduction

## 1.1 What is a Terraform Module?

A Terraform module is a collection of Terraform configuration files that work together to create and manage infrastructure.

In simple words, a module is a reusable group of Terraform configurations.

For example, suppose you want to create the same network infrastructure for multiple environments:

- Development
- Testing
- Staging
- Production

Instead of writing the same VNet, subnet and networking configurations repeatedly, you can create one reusable Terraform module.

You can call that module from different Terraform projects.

### Without Terraform Modules

Suppose you have three environments.

```text
Development
    |
    ├── VNet Configuration
    ├── Subnet Configuration
    └── Network Configuration

Testing
    |
    ├── VNet Configuration
    ├── Subnet Configuration
    └── Network Configuration

Production
    |
    ├── VNet Configuration
    ├── Subnet Configuration
    └── Network Configuration
```

You need to maintain similar configuration in multiple places.

This creates code duplication.

### With Terraform Modules

```text
                 Root Module
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
        Dev         Test         Prod
          |           |           |
          +-----------+-----------+
                      |
                      v
               Reusable VNet
                  Module
                      |
             +--------+--------+
             |                 |
             v                 v
          Virtual           Subnet
          Network
```

You write the networking logic once and reuse it by passing different input values.

## 1.2 Why Do We Need Terraform Modules?

Terraform modules help us:

1. Reuse Terraform code.
2. Avoid duplicate configuration.
3. Organize large Terraform projects.
4. Maintain consistent infrastructure.
5. Separate infrastructure into logical components.
6. Share infrastructure templates between teams.
7. Standardize Dev, QA and Production environments.
8. Simplify testing and maintenance.

## 1.3 Real-World DevOps Scenario

Imagine you are working as a DevOps Engineer.

Your company has three applications:

- Application A
- Application B
- Application C

Each application needs:

- Azure Virtual Network
- Subnets
- Network Security Groups
- Virtual Machines
- Network Interfaces

Instead of writing the complete network configuration separately for every application, you can create a reusable network module.

Each application passes its own configuration.

Example:

```hcl
module "app_a_network" {
  source = "./modules/vnet"

  vnet_name           = "vnet-app-a"
  resource_group_name = "rg-app-a"
  location            = "Australia East"
  address_space       = ["10.0.0.0/16"]
  subnet_prefix       = "10.0.1.0/24"
}
```

Another application can use the same module:

```hcl
module "app_b_network" {
  source = "./modules/vnet"

  vnet_name           = "vnet-app-b"
  resource_group_name = "rg-app-b"
  location            = "Australia East"
  address_space       = ["10.1.0.0/16"]
  subnet_prefix       = "10.1.1.0/24"
}
```

The module code is reused, but the input values are different.

## 1.4 Types of Terraform Modules

Terraform modules can be classified by where their configurations are stored.

| Module type | Description | Example |
|---|---|---|
| Root module | Main Terraform working directory | `main.tf` in project root |
| Local child module | Module stored in a local folder | `./modules/vnet` |
| Public Registry module | Module published in Terraform Registry | `Azure/avm-res-network-virtualnetwork/azurerm` |
| Git module | Module stored in a Git repository | GitHub repository source |
| Private Registry module | Module shared through an organization's private registry | Company Terraform Registry |

## 1.5 Root Module vs Child Module

### Root Module

The root module is the directory where you run Terraform commands.

Example:

```text
terraform-project/
│
├── main.tf
├── variables.tf
├── outputs.tf
└── terraform.tfvars
```

When you run:

```bash
terraform init
```

Terraform initializes the root module and its required child modules and providers.

### Child Module

A child module is a module called from another module.

Example:

```text
terraform-project/
│
├── main.tf
│
└── modules/
    └── vnet/
        ├── main.tf
        ├── variables.tf
        └── outputs.tf
```

The root module calls the child module using a `module` block.

```hcl
module "vnet" {
  source = "./modules/vnet"
}
```

Here:

- `module` is the Terraform block type.
- `vnet` is the module label.
- `source` identifies where the module configuration is located.

---

# 2. Step 01 – Understand Terraform Modules and Their Features

## 2.1 Main Components of a Terraform Module

A Terraform module commonly contains three main configuration files.

| File | Purpose |
|---|---|
| `main.tf` | Defines infrastructure resources |
| `variables.tf` | Defines input variables |
| `outputs.tf` | Exposes values to the calling module |

You can also use:

- `versions.tf` – Terraform and provider requirements.
- `terraform.tfvars` – Supplies variable values.
- `locals.tf` – Defines local expressions.
- `README.md` – Documents the module.

These are naming conventions, not mandatory Terraform filenames.

## 2.2 Understand Input Variables in Modules

Input variables allow the root module to pass values into a child module.

Example child module:

```hcl
variable "vnet_name" {
  description = "Name of the Azure Virtual Network"
  type        = string
}

variable "location" {
  description = "Azure region"
  type        = string
}
```

The root module passes values:

```hcl
module "vnet" {
  source = "./modules/vnet"

  vnet_name = "vnet-demo"
  location  = "Australia East"
}
```

The child module can use these values to create infrastructure.

## 2.3 Understand Outputs in Modules

Outputs allow a child module to expose values to the root module.

Example:

```hcl
output "vnet_id" {
  description = "Azure Virtual Network ID"
  value       = azurerm_virtual_network.vnet.id
}
```

The root module can reference this value:

```hcl
module.vnet.vnet_id
```

This is called module output referencing.

## 2.4 Understand the Module Source Argument

The `source` argument tells Terraform where to find the module.

### Local Module

```hcl
module "vnet" {
  source = "./modules/vnet"
}
```

### GitHub Module

```hcl
module "vnet" {
  source = "git::https://github.com/example/terraform-azure-vnet.git"
}
```

For production, use a version or Git commit reference to make the source reproducible.

### Public Registry Module

```hcl
module "vnet" {
  source  = "Azure/avm-res-network-virtualnetwork/azurerm"
  version = "0.23.0"
}
```

This is a public Terraform Registry module address.

Terraform downloads the module when you execute:

```bash
terraform init
```

**Important:** A module and a provider are different things.

- A provider is responsible for interacting with a platform such as Azure.
- A module is reusable Terraform configuration that can use one or more providers.

## 2.5 What is the Terraform Public Registry?

The Terraform Registry is a platform where developers and organizations publish reusable Terraform modules and providers.

You can find modules for:

- Azure
- AWS
- Google Cloud
- Kubernetes
- Networking
- Databases
- Virtual Machines
- Security
- Monitoring

Official website:

https://registry.terraform.io/

### Example: Azure Virtual Network Module

The Azure Verified Module for Virtual Networks is available in the public registry:

https://registry.terraform.io/modules/Azure/avm-res-network-virtualnetwork/azurerm/latest

It supports managing Azure Virtual Networks, subnets and peerings. The registry currently lists version `0.23.0`. <Cite refs={["turn916962search5"]}/>

### Important note about older Azure VNet modules

The older `Azure/vnet/azurerm` module version `5.0.1` is marked deprecated on the Registry page. For new projects, prefer the Azure Verified Module or another actively maintained module. <Cite refs={["turn916962search0","turn916962search5"]}/>

## 2.6 Benefits of Public Registry Modules

1. Reuse community or organization-maintained code.
2. Reduce development time.
3. Follow standard infrastructure patterns.
4. Access module documentation.
5. Review module inputs and outputs.
6. Pin module versions.
7. Share modules across multiple projects.

### Important security considerations

Before using a public module:

- Check the publisher.
- Review the source code.
- Review the required provider versions.
- Check the module version.
- Review its resources and permissions.
- Avoid using unverified modules in production.
- Pin a specific version instead of relying on a moving latest version.

---

# 3. Step 02 – Create VNet Module and Reference It in VM NIC Resource

In this practical, we will create a reusable local VNet module.

The root module will call the child module and use its subnet ID to create an Azure Network Interface.

## 3.1 Understand the Architecture

```text
Root Terraform Module
        |
        |
        v
    Child VNet Module
        |
        +--------------------+
        |                    |
        v                    v
   Azure VNet             Subnet
                             |
                             |
                             v
                       Subnet ID Output
                             |
                             v
                      Root Module
                             |
                             v
                     Azure Network
                        Interface
                             |
                             v
                        Azure VM
```

The important concept is that the child module creates the VNet and subnet, while the root module consumes the subnet ID to create the NIC.

## 3.2 Create Project Structure

Create the project directory:

```bash
mkdir terraform-module-demo
```

Move into the directory:

```bash
cd terraform-module-demo
```

Create the child module directory:

```bash
mkdir -p modules/vnet
```

Final project structure:

```text
terraform-module-demo/
│
├── main.tf
├── variables.tf
├── outputs.tf
├── terraform.tfvars
│
└── modules/
    └── vnet/
        ├── main.tf
        ├── variables.tf
        └── outputs.tf
```

## 3.3 Configure the Root Module Provider

Create the root `main.tf`:

```bash
nano main.tf
```

Add:

```hcl
terraform {
  required_version = ">= 1.3.0"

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

resource "azurerm_resource_group" "rg" {
  name     = var.resource_group_name
  location = var.location

  tags = {
    Environment = var.environment
    ManagedBy   = "Terraform"
  }
}

module "vnet" {
  source = "./modules/vnet"

  vnet_name           = var.vnet_name
  resource_group_name = azurerm_resource_group.rg.name
  location            = azurerm_resource_group.rg.location
  address_space       = var.address_space
  subnet_name         = var.subnet_name
  subnet_prefix       = var.subnet_prefix
}

resource "azurerm_network_interface" "nic" {
  name                = var.nic_name
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name

  ip_configuration {
    name                          = "internal"
    subnet_id                     = module.vnet.subnet_id
    private_ip_address_allocation = "Dynamic"
  }
}
```

### Explanation

**Resource Group**

```hcl
resource "azurerm_resource_group" "rg"
```

Creates the Azure Resource Group.

**Child module**

```hcl
module "vnet"
```

Calls the VNet child module.

**Module source**

```hcl
source = "./modules/vnet"
```

Tells Terraform to load the module from the local folder.

**NIC resource**

```hcl
resource "azurerm_network_interface" "nic"
```

Creates an Azure Network Interface.

**Important module output reference**

```hcl
subnet_id = module.vnet.subnet_id
```

This is the key concept in this lesson.

The subnet ID is generated inside the child module and passed to the root module through an output.

The NIC uses that subnet ID.

## 3.4 Create Root Variables

Create:

```bash
nano variables.tf
```

Add:

```hcl
variable "subscription_id" {
  description = "Azure subscription ID"
  type        = string
}

variable "resource_group_name" {
  description = "Azure Resource Group name"
  type        = string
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

variable "vnet_name" {
  description = "Virtual Network name"
  type        = string
}

variable "address_space" {
  description = "VNet address space"
  type        = list(string)
}

variable "subnet_name" {
  description = "Subnet name"
  type        = string
}

variable "subnet_prefix" {
  description = "Subnet CIDR prefix"
  type        = string
}

variable "nic_name" {
  description = "Network Interface name"
  type        = string
}
```

## 3.5 Create the Child Module main.tf

Create:

```bash
nano modules/vnet/main.tf
```

Add:

```hcl
resource "azurerm_virtual_network" "vnet" {
  name                = var.vnet_name
  resource_group_name = var.resource_group_name
  location            = var.location
  address_space       = var.address_space

  tags = {
    Environment = "Development"
    ManagedBy   = "Terraform Module"
  }
}

resource "azurerm_subnet" "subnet" {
  name                 = var.subnet_name
  resource_group_name  = var.resource_group_name
  virtual_network_name = azurerm_virtual_network.vnet.name
  address_prefixes     = [var.subnet_prefix]
}
```

### Explanation

The child module creates two resources:

1. Azure Virtual Network.
2. Azure Subnet.

The subnet references the VNet created in the same child module.

```hcl
virtual_network_name = azurerm_virtual_network.vnet.name
```

This establishes a dependency between the VNet and subnet.

## 3.6 Create Child Module Variables

Create:

```bash
nano modules/vnet/variables.tf
```

Add:

```hcl
variable "vnet_name" {
  description = "Virtual Network name"
  type        = string
}

variable "resource_group_name" {
  description = "Resource Group name"
  type        = string
}

variable "location" {
  description = "Azure region"
  type        = string
}

variable "address_space" {
  description = "VNet address space"
  type        = list(string)
}

variable "subnet_name" {
  description = "Subnet name"
  type        = string
}

variable "subnet_prefix" {
  description = "Subnet CIDR prefix"
  type        = string
}
```

The root module passes values to these variables.

## 3.7 Create Child Module Outputs

Create:

```bash
nano modules/vnet/outputs.tf
```

Add:

```hcl
output "vnet_id" {
  description = "Virtual Network ID"
  value       = azurerm_virtual_network.vnet.id
}

output "vnet_name" {
  description = "Virtual Network name"
  value       = azurerm_virtual_network.vnet.name
}

output "subnet_id" {
  description = "Subnet ID"
  value       = azurerm_subnet.subnet.id
}

output "subnet_name" {
  description = "Subnet name"
  value       = azurerm_subnet.subnet.name
}
```

These outputs expose information from the child module to the root module.

## 3.8 Create Root Outputs

Create:

```bash
nano outputs.tf
```

Add:

```hcl
output "resource_group_name" {
  value = azurerm_resource_group.rg.name
}

output "vnet_id" {
  value = module.vnet.vnet_id
}

output "vnet_name" {
  value = module.vnet.vnet_name
}

output "subnet_id" {
  value = module.vnet.subnet_id
}

output "nic_id" {
  value = azurerm_network_interface.nic.id
}

output "nic_private_ip" {
  value = azurerm_network_interface.nic.private_ip_address
}
```

Notice:

```hcl
module.vnet.vnet_id
```

This accesses an output from the child module.

## 3.9 Create terraform.tfvars

Create:

```bash
nano terraform.tfvars
```

Add:

```hcl
subscription_id     = "YOUR_SUBSCRIPTION_ID"
resource_group_name = "rg-module-demo"
location            = "Australia East"
environment         = "Development"

vnet_name     = "vnet-module-demo"
address_space = ["10.10.0.0/16"]

subnet_name   = "snet-app"
subnet_prefix = "10.10.1.0/24"

nic_name = "nic-module-demo"
```

Replace `YOUR_SUBSCRIPTION_ID` with your actual Azure subscription ID.

## 3.10 Understand the Complete Module Reference

The most important configuration is:

```hcl
module "vnet" {
  source = "./modules/vnet"

  vnet_name           = var.vnet_name
  resource_group_name = azurerm_resource_group.rg.name
  location            = azurerm_resource_group.rg.location
  address_space       = var.address_space
  subnet_name         = var.subnet_name
  subnet_prefix       = var.subnet_prefix
}
```

The module creates the subnet and exposes its ID.

The NIC consumes that ID:

```hcl
resource "azurerm_network_interface" "nic" {
  name                = var.nic_name
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name

  ip_configuration {
    name                          = "internal"
    subnet_id                     = module.vnet.subnet_id
    private_ip_address_allocation = "Dynamic"
  }
}
```

Terraform understands the dependency because the NIC references the module output, which depends on the subnet.

---

# 4. Step 03 – Execute Terraform Commands, Verify VNet, Subnet and Access Sample App

## 4.1 Prerequisites

Before executing this lab, ensure:

- Azure subscription is active.
- Azure CLI is installed.
- Terraform is installed.
- Azure login is successful.
- You have permission to create Resource Groups and networking resources.
- The required Azure resource providers are available.

Login:

```bash
az login
```

Check the subscription:

```bash
az account show --output table
```

Set the subscription if required:

```bash
az account set --subscription "<SUBSCRIPTION_ID>"
```

## 4.2 Initialize Terraform

Run this command from the root project directory:

```bash
terraform init
```

Terraform initializes the provider and discovers the local child module.

## 4.3 Format Configuration

```bash
terraform fmt -recursive
```

This formats Terraform configuration files in the root directory and subdirectories.

## 4.4 Validate Configuration

```bash
terraform validate
```

Expected result:

```text
Success! The configuration is valid.
```

## 4.5 Review Terraform Plan

```bash
terraform plan
```

Terraform should identify the resources it plans to create:

- Resource Group
- Virtual Network
- Subnet
- Network Interface

## 4.6 Apply Terraform Configuration

```bash
terraform apply
```

Review the plan and enter:

```text
yes
```

Terraform creates the Azure infrastructure.

## 4.7 Verify Azure Resource Group

```bash
az group show --name rg-module-demo --output table
```

## 4.8 Verify Virtual Network

```bash
az network vnet show --resource-group rg-module-demo --name vnet-module-demo --output table
```

## 4.9 Verify Subnet

```bash
az network vnet subnet show --resource-group rg-module-demo --vnet-name vnet-module-demo --name snet-app --output table
```

## 4.10 Verify Network Interface

```bash
az network nic show --resource-group rg-module-demo --name nic-module-demo --output table
```

## 4.11 Verify Terraform Outputs

```bash
terraform output
```

Check the subnet ID:

```bash
terraform output subnet_id
```

Check the VNet ID:

```bash
terraform output vnet_id
```

Check the NIC private IP:

```bash
terraform output nic_private_ip
```

## 4.12 Understand the Infrastructure Created

```text
Azure Subscription
       |
       v
Resource Group
       |
       +---------------------------+
       |                           |
       v                           v
   VNet Module                 NIC Resource
       |                           |
       v                           |
   Virtual Network                 |
       |                           |
       v                           |
     Subnet -----------------------+
           Subnet ID Reference
```

At this stage, the lab creates the VNet, subnet and NIC.

**Important:** A Network Interface alone does not run an application. To access a sample web application, you also need a Virtual Machine, an appropriate public IP or other access path, and network security rules.

### Optional extension: Attach a VM and run a sample application

The following is an additional exercise if you want to test application access end-to-end.

Create an SSH key pair if you do not already have one:

```bash
ssh-keygen -t ed25519 -f ~/.ssh/terraform_module_demo -N ""
```

Add the following to root `main.tf`, after the NIC resource:

```hcl
resource "azurerm_public_ip" "vm_pip" {
  name                = "pip-module-demo"
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name
  allocation_method   = "Static"
  sku                 = "Standard"
}

resource "azurerm_network_security_group" "nsg" {
  name                = "nsg-module-demo"
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name

  security_rule {
    name                       = "Allow-HTTP"
    priority                   = 100
    direction                  = "Inbound"
    access                     = "Allow"
    protocol                   = "Tcp"
    source_port_range          = "*"
    destination_port_range     = "80"
    source_address_prefix      = "*"
    destination_address_prefix = "*"
  }

  security_rule {
    name                       = "Allow-SSH"
    priority                   = 110
    direction                  = "Inbound"
    access                     = "Allow"
    protocol                   = "Tcp"
    source_port_range          = "*"
    destination_port_range     = "22"
    source_address_prefix      = "YOUR_PUBLIC_IP/32"
    destination_address_prefix = "*"
  }
}

resource "azurerm_network_interface_security_group_association" "nic_nsg" {
  network_interface_id      = azurerm_network_interface.nic.id
  network_security_group_id = azurerm_network_security_group.nsg.id
}

resource "azurerm_network_interface" "nic" {
  name                = var.nic_name
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name

  ip_configuration {
    name                          = "internal"
    subnet_id                     = module.vnet.subnet_id
    private_ip_address_allocation = "Dynamic"
    public_ip_address_id          = azurerm_public_ip.vm_pip.id
  }
}
```

For this extension, replace the earlier NIC resource block with the updated one above. Add a root variable:

```hcl
variable "admin_username" {
  description = "Linux VM administrator username"
  type        = string
  default     = "azureuser"
}
```

Add a Linux VM resource:

```hcl
resource "azurerm_linux_virtual_machine" "vm" {
  name                = "vm-module-demo"
  resource_group_name = azurerm_resource_group.rg.name
  location            = azurerm_resource_group.rg.location
  size                = "Standard_B1s"
  admin_username      = var.admin_username

  network_interface_ids = [
    azurerm_network_interface.nic.id
  ]

  disable_password_authentication = true

  admin_ssh_key {
    username   = var.admin_username
    public_key = file("~/.ssh/terraform_module_demo.pub")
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

  custom_data = base64encode(<<-EOF
    #cloud-config
    package_update: true
    packages:
      - nginx
    runcmd:
      - systemctl enable nginx
      - systemctl start nginx
      - echo '<h1>Hello from Terraform Azure Module Demo</h1>' > /var/www/html/index.html
  EOF
  )
}
```

Add a public IP output:

```hcl
output "vm_public_ip" {
  value = azurerm_public_ip.vm_pip.ip_address
}
```

Add an explicit dependency to the VM if you want to ensure the NIC's NSG association is completed before the VM is created:

```hcl
resource "azurerm_linux_virtual_machine" "vm" {
  # Keep the VM configuration above.

  depends_on = [
    azurerm_network_interface_security_group_association.nic_nsg
  ]
}
```

This `depends_on` line belongs inside the VM resource block.

**Security note:** Restrict SSH to your actual public IP instead of opening port 22 to everyone. HTTP is open in this demonstration for testing; use HTTPS and appropriate access restrictions for production. Check Azure VM quota and regional SKU availability before applying.

Apply:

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

Get the public IP:

```bash
terraform output -raw vm_public_ip
```

Open the sample application in your browser:

```text
http://<VM_PUBLIC_IP>
```

Or test from the terminal:

```bash
curl http://<VM_PUBLIC_IP>
```

Expected sample content:

```text
Hello from Terraform Azure Module Demo
```

---

# 5. Step 04 – Taint Child Module Resources and Clean-Up

## 5.1 What is Terraform Taint?

Terraform taint is a mechanism that marks a resource as needing replacement during the next Terraform apply.

For example, suppose you created an Azure VNet using a child module.

Later, you want Terraform to recreate that VNet.

You can mark the resource for replacement.

## 5.2 Understand Child Module Resource Addresses

Our child module contains:

```hcl
resource "azurerm_virtual_network" "vnet" {
  # VNet configuration
}
```

The root module calls it:

```hcl
module "vnet" {
  source = "./modules/vnet"
}
```

The complete Terraform resource address is:

```text
module.vnet.azurerm_virtual_network.vnet
```

The subnet address is:

```text
module.vnet.azurerm_subnet.subnet
```

These addresses are important when replacing resources inside child modules.

## 5.3 Understand the Taint Command

The traditional syntax is:

```bash
terraform taint <RESOURCE_ADDRESS>
```

Example:

```bash
terraform taint module.vnet.azurerm_virtual_network.vnet
```

This marks the VNet resource as tainted.

Check the plan:

```bash
terraform plan
```

Terraform should plan to replace the marked resource.

Execute the replacement:

```bash
terraform apply
```

**Important:** The traditional `terraform taint` command is deprecated. For new workflows, prefer the `-replace` option with `terraform apply`.

## 5.4 Modern Alternative: terraform apply -replace

Recommended command:

```bash
terraform apply -replace="module.vnet.azurerm_virtual_network.vnet"
```

This tells Terraform to replace the selected VNet resource.

To replace the subnet:

```bash
terraform apply -replace="module.vnet.azurerm_subnet.subnet"
```

Review the plan before confirming.

## 5.5 What Happens When a Child Module Resource Is Replaced?

Consider the following resource relationship:

```text
Child VNet Module
       |
       v
Virtual Network
       |
       v
Subnet
       |
       v
Root Module NIC
```

If you replace the VNet, Terraform must account for the subnet's dependency on it.

The subnet may also need replacement, and the NIC depends on the subnet ID.

Terraform evaluates the dependency graph and plans the required changes.

**Important:** Replacing a VNet can cause downtime or replacement of dependent networking resources. Do not run a replacement command in production without reviewing the complete plan.

## 5.6 Understand the Difference Between taint and replace

| Feature | `terraform taint` | `terraform apply -replace` |
|---|---|---|
| Purpose | Marks a resource for replacement | Requests resource replacement |
| Deprecated | Yes | No |
| Preferred for new workflows | No | Yes |
| Example | `terraform taint module.vnet.azurerm_virtual_network.vnet` | `terraform apply -replace="module.vnet.azurerm_virtual_network.vnet"` |

## 5.7 Clean Up the Lab

After completing the lab, remove the resources if they are not required.

First review what Terraform manages:

```bash
terraform state list
```

Review the destroy plan:

```bash
terraform plan -destroy
```

Destroy the resources:

```bash
terraform destroy
```

Confirm when prompted.

Verify the Resource Group:

```bash
az group exists --name rg-module-demo
```

Expected result:

```text
false
```

Only run this cleanup against the dedicated lab Resource Group. Never destroy shared or production resources as part of a learning exercise.

---

# 6. Important Terraform Module Concepts – Quick Revision

| Concept | Explanation |
|---|---|
| Module | Reusable Terraform configuration |
| Root module | Main Terraform working directory |
| Child module | Module called by another module |
| Module source | Location of the module |
| Input variable | Passes values into a module |
| Module output | Exposes values from a module |
| Public Registry | Platform for sharing Terraform modules |
| Local module | Module stored in a local directory |
| Git module | Module stored in a Git repository |
| Module version | Identifies the selected registry module version |
| Module resource address | Identifies a resource inside a module |
| `terraform init` | Downloads providers and modules |
| `terraform apply -replace` | Replaces a selected resource |

# 7. Common Errors and Troubleshooting

## Error 1: Module Not Found

Example:

```text
Unreadable module directory
```

Possible reasons:

- Incorrect module source path.
- Module directory does not exist.
- Incorrect directory name.

Check:

```bash
ls -R
```

Make sure this directory exists:

```text
modules/vnet/
```

Then run:

```bash
terraform init
```

## Error 2: Module Has No Output Value

Example:

```text
Unsupported attribute
```

Possible reason:

You are referencing an output that has not been defined in the child module.

Incorrect:

```hcl
subnet_id = module.vnet.subnetid
```

Correct:

```hcl
subnet_id = module.vnet.subnet_id
```

The output name in the root module must exactly match the output name in the child module.

## Error 3: Missing Required Module Argument

Example:

```text
Missing required argument
```

Possible reason:

A child module input variable was declared without a default value, but the root module did not pass it.

Check the module call:

```hcl
module "vnet" {
  source = "./modules/vnet"

  vnet_name = var.vnet_name
}
```

Make sure all required variables are passed.

## Error 4: Subnet CIDR Overlaps or Is Outside VNet Address Space

Example:

```text
Invalid address prefix
```

Suppose your VNet uses:

```text
10.10.0.0/16
```

Your subnet should use an address range within that VNet.

Valid example:

```text
10.10.1.0/24
```

Incorrect example:

```text
10.20.1.0/24
```

The incorrect subnet is outside the VNet address space.

## Error 5: Azure Authorization Error

Example:

```text
AuthorizationFailed
```

Possible reasons:

- Insufficient Azure RBAC permissions.
- Wrong subscription selected.
- Incorrect tenant.
- Missing permissions for the resource operation.

Check:

```bash
az account show --output table
```

Check the signed-in identity and ensure it has the required permissions.

## Error 6: Terraform Does Not Detect Module Changes

When you modify module configuration, run:

```bash
terraform plan
```

If you add or change module source references, run:

```bash
terraform init
```

For a registry module version change, initialization is necessary to download the selected module version.

---

# 8. Interview Questions and Answers

## Terraform Modules

### Q1. What is a Terraform module?

A Terraform module is a collection of Terraform configuration files used to create reusable infrastructure.

### Q2. Why do we use Terraform modules?

We use modules to reduce code duplication, improve reusability, organize configuration and maintain consistent infrastructure.

### Q3. What is the root module?

The root module is the main Terraform working directory where Terraform commands are executed.

### Q4. What is a child module?

A child module is a reusable Terraform module called by another module.

### Q5. What is the source argument?

The `source` argument specifies the location of the module.

### Q6. What is the Terraform Registry?

It is a platform where Terraform providers and reusable modules are published and shared.

### Q7. What is the difference between a provider and a module?

A provider interacts with cloud platforms or other services. A module organizes and reuses Terraform configuration.

### Q8. What are module inputs?

Module inputs are variables that allow the calling module to pass configuration values to a child module.

### Q9. What are module outputs?

Module outputs expose values from a child module to its parent module.

### Q10. How do you reference a child module output?

Example:

```hcl
module.vnet.subnet_id
```

### Q11. How do you use a local module?

Example:

```hcl
module "vnet" {
  source = "./modules/vnet"
}
```

### Q12. What does terraform init do with modules?

It initializes the working directory and downloads required modules and providers.

### Q13. Can we use one module multiple times?

Yes. You can call the same module multiple times with different module labels and input values.

### Q14. Why should we specify module versions?

Version pinning makes deployments more predictable and helps avoid unexpected changes when a module is updated.

### Q15. What is a module output reference?

It is a reference used to access a value exposed by a child module.

## Child Module and Resource Replacement

### Q16. How do you reference a resource inside a child module?

Example:

```text
module.vnet.azurerm_virtual_network.vnet
```

### Q17. What is Terraform taint?

It is a legacy command that marks a resource for replacement during the next apply.

### Q18. What is the modern alternative to terraform taint?

Use:

```bash
terraform apply -replace="<RESOURCE_ADDRESS>"
```

### Q19. What happens when you replace a VNet?

Terraform evaluates its dependencies and plans any necessary replacement or changes to dependent resources.

### Q20. Does replacing a child module resource replace the entire module?

Not necessarily. Terraform targets the selected resource, then evaluates any dependent resources that must also change.

---

# 9. Practical Revision Checklist

## Step 00 – Overall Introduction

- [ ] Understand Terraform modules.
- [ ] Understand why modules are required.
- [ ] Understand code reusability.
- [ ] Understand root and child modules.

## Step 01 – Module Features

- [ ] Understand local modules.
- [ ] Understand public registry modules.
- [ ] Understand Git modules.
- [ ] Understand module source.
- [ ] Understand module version.
- [ ] Understand input variables.
- [ ] Understand module outputs.
- [ ] Understand module references.

## Step 02 – Create VNet Module and Reference It in NIC

- [ ] Create a Terraform project directory.
- [ ] Create a child module directory.
- [ ] Create child module `main.tf`.
- [ ] Create child module `variables.tf`.
- [ ] Create child module `outputs.tf`.
- [ ] Create Azure Resource Group.
- [ ] Create Azure VNet using the module.
- [ ] Create subnet inside the child module.
- [ ] Reference the subnet ID in the root module.
- [ ] Create Azure NIC.

## Step 03 – Execute and Verify

- [ ] Run `terraform init`.
- [ ] Run `terraform fmt -recursive`.
- [ ] Run `terraform validate`.
- [ ] Run `terraform plan`.
- [ ] Run `terraform apply`.
- [ ] Verify the Resource Group.
- [ ] Verify the VNet.
- [ ] Verify the subnet.
- [ ] Verify the NIC.
- [ ] Check Terraform outputs.
- [ ] Complete the optional sample web application exercise.

## Step 04 – Taint Child Module Resources and Cleanup

- [ ] Understand Terraform taint.
- [ ] Understand child module resource addresses.
- [ ] Understand resource replacement.
- [ ] Practise `terraform apply -replace`.
- [ ] Review the replacement plan.
- [ ] Understand dependent resource replacement.
- [ ] Clean up lab resources.

---

# 10. Important Commands – Quick Revision

## Terraform Commands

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

```bash
terraform output
```

```bash
terraform state list
```

## Azure Verification Commands

```bash
az group show --name rg-module-demo --output table
```

```bash
az network vnet show --resource-group rg-module-demo --name vnet-module-demo --output table
```

```bash
az network vnet subnet show --resource-group rg-module-demo --vnet-name vnet-module-demo --name snet-app --output table
```

```bash
az network nic show --resource-group rg-module-demo --name nic-module-demo --output table
```

## Resource Replacement

```bash
terraform apply -replace="module.vnet.azurerm_virtual_network.vnet"
```

## Cleanup

```bash
terraform plan -destroy
```

```bash
terraform destroy
```

---

# Final Summary – Section 28

You covered five important topics:

1. **Terraform Modules Introduction:** Understand reusable Terraform configuration and why modules are used.
2. **Module Features:** Understand root modules, child modules, public registry modules, inputs, outputs and module sources.
3. **VNet Module:** Create a reusable VNet and subnet module and reference the subnet output in an Azure NIC.
4. **Verification:** Execute Terraform commands and verify Azure networking resources.
5. **Child Module Resource Replacement:** Understand taint, module resource addresses, the modern `-replace` approach and cleanup.

**Most important practical concept:**

```hcl
subnet_id = module.vnet.subnet_id
```

This line demonstrates how a resource in the root module can use an output generated inside a child module.

