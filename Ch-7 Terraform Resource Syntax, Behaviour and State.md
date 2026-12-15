# Section 9: Terraform Resource Syntax, Behaviour and State

## Course Topics

1. Step-01: Terraform Resource Syntax Introduction
2. Step-02: Create TF Config for Virtual Network
3. Step-03: Create TF Config for Subnet, Public IP and Network Interface
4. Step-04: Terraform Resource Behaviour Introduction
5. Step-05: Resource Behaviour – Create Resource Demo
6. Step-06: Understand Terraform State in Detail
7. Step-07: Resource Behaviour – Update-In-Place, Destroy-Recreate and Destroy Demo's
8. Step-08: Understand Terraform Desired and Current States and CleanUp

---

# 27. Step-01: Terraform Resource Syntax Introduction

## 1. What is a Terraform Resource?

A Terraform resource represents an infrastructure object that Terraform manages.

For example, in Azure, we can use Terraform resources to create:

- Resource Groups
- Virtual Networks
- Subnets
- Public IP Addresses
- Network Interfaces
- Virtual Machines
- Storage Accounts
- Network Security Groups

A resource block tells Terraform what infrastructure we want.

## 2. Basic Resource Syntax

General syntax:

```hcl
resource "RESOURCE_TYPE" "LOCAL_NAME" {
  argument = value
}
```

Example:

```hcl
resource "azurerm_resource_group" "demo" {
  name     = "rg-terraform-demo"
  location = "Australia East"
}
```

Understand each part:

| Component | Meaning |
|---|---|
| `resource` | Terraform resource block |
| `azurerm_resource_group` | Resource type |
| `demo` | Local resource name |
| `name` | Resource argument |
| `location` | Resource argument |
| `Australia East` | Argument value |

## 3. Resource Type and Local Name

Consider:

```hcl
resource "azurerm_virtual_network" "demo_vnet" {
  name = "vnet-demo"
}
```

Here:

- `azurerm_virtual_network` is the resource type.
- `demo_vnet` is the local name used inside Terraform.
- `vnet-demo` is the actual Azure Virtual Network name.

These names are different.

To reference this resource elsewhere:

```hcl
azurerm_virtual_network.demo_vnet.id
```

This returns the Virtual Network ID.

## 4. Resource Arguments and Attributes

Example:

```hcl
resource "azurerm_resource_group" "demo" {
  name     = "rg-terraform-demo"
  location = "Australia East"
}
```

Arguments supplied:

- `name`
- `location`

Attributes exposed by the resource include:

- `id`
- `name`
- `location`

Example of using an attribute:

```hcl
output "resource_group_id" {
  value = azurerm_resource_group.demo.id
}
```

## 5. Resource Dependency

Terraform automatically identifies dependencies when one resource references another.

Example:

```hcl
resource "azurerm_resource_group" "demo" {
  name     = "rg-terraform-demo"
  location = "Australia East"
}

resource "azurerm_virtual_network" "demo_vnet" {
  name                = "vnet-demo"
  location            = azurerm_resource_group.demo.location
  resource_group_name = azurerm_resource_group.demo.name
  address_space       = ["10.0.0.0/16"]
}
```

The Virtual Network references the Resource Group.

Therefore, Terraform creates the Resource Group first and then the Virtual Network.

This is called an **implicit dependency**.

## 6. Terraform Resource Naming Convention

Use meaningful names.

Example:

```hcl
resource "azurerm_virtual_network" "production_vnet" {
}
```

Avoid confusing names such as:

```hcl
resource "azurerm_virtual_network" "abc" {
}
```

Meaningful names make large Terraform projects easier to understand.

---

# 28. Step-02: Create TF Config for Virtual Network

## 1. What is an Azure Virtual Network?

An Azure Virtual Network (VNet) is a private networking environment in Azure.

It allows Azure resources to communicate with each other securely.

For example:

- Virtual Machines can communicate with each other.
- Subnets can separate different workloads.
- Network Security Groups can control traffic.
- VNet peering can connect different VNets.

Example architecture:

```text
             Azure
               |
         Resource Group
               |
         Virtual Network
          10.0.0.0/16
               |
       -----------------
       |               |
    Subnet 1        Subnet 2
    10.0.1.0/24     10.0.2.0/24
       |               |
       VM              VM
```

## 2. Which Terraform Resource Creates a VNet?

Use:

```hcl
azurerm_virtual_network
```

This resource is provided by the AzureRM provider.

## 3. Important VNet Arguments

| Argument | Meaning |
|---|---|
| `name` | Virtual Network name |
| `location` | Azure region |
| `resource_group_name` | Resource Group name |
| `address_space` | VNet IP address range |
| `dns_servers` | Custom DNS server addresses |
| `tags` | Resource tags |

## 4. Understand Address Space

Example:

```hcl
address_space = ["10.0.0.0/16"]
```

This defines the address range available inside the Virtual Network.

A `/16` network contains 65,536 total IPv4 addresses.

You can divide this address space into smaller subnets.

Example:

```text
VNet: 10.0.0.0/16

Subnet 1: 10.0.1.0/24
Subnet 2: 10.0.2.0/24
Subnet 3: 10.0.3.0/24
```

## 5. Create Terraform Configuration for a VNet

Create a project folder:

```bash
mkdir terraform-vnet-lab && cd terraform-vnet-lab
```

Create `versions.tf`:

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

Create `provider.tf`:

```hcl
provider "azurerm" {
  features {}
}
```

Create `main.tf`:

```hcl
resource "azurerm_resource_group" "demo" {
  name     = "rg-network-practical"
  location = "Australia East"
}

resource "azurerm_virtual_network" "demo_vnet" {
  name                = "vnet-terraform-demo"
  location            = azurerm_resource_group.demo.location
  resource_group_name = azurerm_resource_group.demo.name
  address_space       = ["10.0.0.0/16"]

  tags = {
    Environment = "Development"
    ManagedBy   = "Terraform"
  }
}
```

## 6. Understand the Configuration

Resource Group:

```hcl
resource "azurerm_resource_group" "demo" {
  name     = "rg-network-practical"
  location = "Australia East"
}
```

Creates the Azure Resource Group.

Virtual Network:

```hcl
resource "azurerm_virtual_network" "demo_vnet" {
  name                = "vnet-terraform-demo"
  location            = azurerm_resource_group.demo.location
  resource_group_name = azurerm_resource_group.demo.name
  address_space       = ["10.0.0.0/16"]
}
```

Creates the VNet inside that Resource Group.

Notice these references:

```hcl
azurerm_resource_group.demo.location
azurerm_resource_group.demo.name
```

Terraform uses these references to understand the dependency.

## 7. Initialize and Deploy

Login:

```bash
az login
```

Select your subscription:

```bash
az account set --subscription "Azure subscription 1"
```

Set subscription ID for AzureRM v4:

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

Review:

```bash
terraform plan
```

Apply:

```bash
terraform apply
```

## 8. Verify the VNet in Azure

```bash
az network vnet list --output table
```

Show a particular VNet:

```bash
az network vnet show --resource-group rg-network-practical --name vnet-terraform-demo --output table
```

---

# 29. Step-03: Create TF Config for Subnet, Public IP and Network Interface

In this lesson, we will create three Azure networking resources:

1. Subnet
2. Public IP
3. Network Interface (NIC)

## 1. What is a Subnet?

A subnet is a smaller network range inside a Virtual Network.

For example:

```text
VNet: 10.0.0.0/16
       |
       |--------------------
       |                   |
Subnet 1                Subnet 2
10.0.1.0/24             10.0.2.0/24
       |                   |
      VM 1                VM 2
```

Why do we use subnets?

- Separate application and database workloads.
- Organize network resources.
- Apply NSGs to control traffic.
- Manage network architecture.

### Terraform resource for Subnet

```hcl
azurerm_subnet
```

Important arguments:

| Argument | Meaning |
|---|---|
| `name` | Subnet name |
| `resource_group_name` | Resource Group |
| `virtual_network_name` | Parent VNet |
| `address_prefixes` | Subnet IP address ranges |

### Create a Subnet

```hcl
resource "azurerm_subnet" "demo_subnet" {
  name                 = "snet-web"
  resource_group_name  = azurerm_resource_group.demo.name
  virtual_network_name = azurerm_virtual_network.demo_vnet.name
  address_prefixes     = ["10.0.1.0/24"]
}
```

The subnet references the Virtual Network.

Therefore, Terraform creates the VNet before creating the subnet.

## 2. What is a Public IP Address?

A Public IP Address allows an Azure resource to communicate using a publicly routable IP address.

For example, a Virtual Machine may use a Public IP to receive internet traffic.

Use cases:

- SSH access to a Linux VM.
- RDP access to a Windows VM.
- Public-facing application endpoints.
- Internet-facing load balancers.

### Terraform resource for Public IP

```hcl
azurerm_public_ip
```

Important arguments:

| Argument | Meaning |
|---|---|
| `name` | Public IP resource name |
| `location` | Azure region |
| `resource_group_name` | Resource Group |
| `allocation_method` | Static or Dynamic allocation |
| `sku` | Public IP SKU |
| `ip_version` | IPv4 or IPv6 |

### Create a Public IP

```hcl
resource "azurerm_public_ip" "demo_public_ip" {
  name                = "pip-terraform-demo"
  location            = azurerm_resource_group.demo.location
  resource_group_name = azurerm_resource_group.demo.name
  allocation_method   = "Static"
  sku                 = "Standard"

  tags = {
    Environment = "Development"
  }
}
```

Important:

For a Standard SKU Public IP, use Static allocation.

## 3. What is a Network Interface (NIC)?

A Network Interface Card (NIC) is a networking component that connects an Azure Virtual Machine to a Virtual Network.

It connects the VM to a subnet and provides its private IP configuration.

Example:

```text
             Internet
                 |
             Public IP
                 |
                NIC
                 |
              Subnet
                 |
             Virtual Network
                 |
           Azure Virtual Machine
```

Important:

A NIC is not a Public IP.

- Public IP: Provides a public IP address.
- NIC: Connects a VM to a VNet and subnet.
- Private IP: Assigned to the NIC from the subnet.

### Terraform resource for NIC

```hcl
azurerm_network_interface
```

### Create a NIC

```hcl
resource "azurerm_network_interface" "demo_nic" {
  name                = "nic-terraform-demo"
  location            = azurerm_resource_group.demo.location
  resource_group_name = azurerm_resource_group.demo.name

  ip_configuration {
    name                          = "internal"
    subnet_id                     = azurerm_subnet.demo_subnet.id
    private_ip_address_allocation = "Dynamic"
    public_ip_address_id          = azurerm_public_ip.demo_public_ip.id
  }
}
```

Explanation:

- `subnet_id`: Connects the NIC to the subnet.
- `private_ip_address_allocation`: Defines private IP allocation.
- `Dynamic`: Azure assigns a private IP automatically.
- `public_ip_address_id`: Associates the Public IP with the NIC.

## 4. Complete main.tf – VNet, Subnet, Public IP and NIC

Replace your previous `main.tf` with this complete configuration:

```hcl
resource "azurerm_resource_group" "demo" {
  name     = "rg-network-practical"
  location = "Australia East"
}

resource "azurerm_virtual_network" "demo_vnet" {
  name                = "vnet-terraform-demo"
  location            = azurerm_resource_group.demo.location
  resource_group_name = azurerm_resource_group.demo.name
  address_space       = ["10.0.0.0/16"]
}

resource "azurerm_subnet" "demo_subnet" {
  name                 = "snet-web"
  resource_group_name  = azurerm_resource_group.demo.name
  virtual_network_name = azurerm_virtual_network.demo_vnet.name
  address_prefixes     = ["10.0.1.0/24"]
}

resource "azurerm_public_ip" "demo_public_ip" {
  name                = "pip-terraform-demo"
  location            = azurerm_resource_group.demo.location
  resource_group_name = azurerm_resource_group.demo.name
  allocation_method   = "Static"
  sku                 = "Standard"
}

resource "azurerm_network_interface" "demo_nic" {
  name                = "nic-terraform-demo"
  location            = azurerm_resource_group.demo.location
  resource_group_name = azurerm_resource_group.demo.name

  ip_configuration {
    name                          = "internal"
    subnet_id                     = azurerm_subnet.demo_subnet.id
    private_ip_address_allocation = "Dynamic"
    public_ip_address_id          = azurerm_public_ip.demo_public_ip.id
  }
}
```

## 5. Understand the Resource Dependency

Terraform automatically creates the resources in the required order.

```text
Resource Group
      |
      v
Virtual Network
      |
      v
    Subnet
      |
      v
      NIC
      ^
      |
   Public IP
```

The NIC depends on both the subnet and the Public IP.

Terraform detects these dependencies through resource references.

## 6. Add Outputs

Create `outputs.tf`:

```hcl
output "vnet_id" {
  value = azurerm_virtual_network.demo_vnet.id
}

output "subnet_id" {
  value = azurerm_subnet.demo_subnet.id
}

output "public_ip_address" {
  value = azurerm_public_ip.demo_public_ip.ip_address
}

output "nic_private_ip" {
  value = azurerm_network_interface.demo_nic.private_ip_address
}
```

## 7. Deploy the Configuration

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

## 8. Verify Networking Resources

List VNets:

```bash
az network vnet list --output table
```

List subnets:

```bash
az network vnet subnet list --resource-group rg-network-practical --vnet-name vnet-terraform-demo --output table
```

List Public IPs:

```bash
az network public-ip list --output table
```

List NICs:

```bash
az network nic list --output table
```

Important: This lab creates networking resources, not a Virtual Machine. The NIC is ready to be attached to a compatible VM.

---

# 30. Step-04: Terraform Resource Behaviour Introduction

## 1. What is Terraform Resource Behaviour?

Terraform resource behaviour explains how Terraform handles infrastructure when you create, update, or delete resources.

For example, suppose you created an Azure Virtual Network using Terraform.

Later, you change its address space.

Terraform checks the current infrastructure and compares it with the desired configuration.

Based on the resource provider's rules, Terraform may:

1. Create a new resource.
2. Update the existing resource.
3. Destroy and recreate the resource.
4. Destroy the resource.

## 2. Four Important Resource Behaviours

| Behaviour | Meaning |
|---|---|
| Create | Creates a new resource |
| Update in place | Modifies the existing resource |
| Destroy and recreate | Deletes the existing resource and creates a replacement |
| Destroy | Deletes the resource |

## 3. How does Terraform identify changes?

Terraform uses:

- Terraform configuration files.
- Terraform state.
- Information refreshed from the provider.

It compares the desired configuration with the infrastructure it manages.

Example:

Initial configuration:

```hcl
resource "azurerm_resource_group" "demo" {
  name     = "rg-demo"
  location = "Australia East"
}
```

Later, you change:

```hcl
location = "Central India"
```

Terraform checks whether the provider supports updating that attribute in place.

For an Azure Resource Group, changing its location requires replacement.

Therefore, Terraform proposes destroying and recreating it.

## 4. Understand Terraform Plan Symbols

When you run:

```bash
terraform plan
```

Terraform displays symbols showing proposed changes.

| Symbol | Meaning |
|---|---|
| `+` | Create |
| `~` | Update in place |
| `-` | Destroy |
| `-/+` | Destroy and then create replacement |
| `+/-` | Create replacement first, then destroy old resource |

The exact replacement order can depend on resource dependencies and lifecycle settings.

## 5. Why is Resource Behaviour Important?

It helps you understand:

- Whether downtime may occur.
- Whether existing infrastructure will be deleted.
- Whether data might be lost.
- Whether a change is safe for production.
- Whether a replacement resource is required.

Always inspect the Terraform plan before applying important changes.

---

# 31. Step-05: Resource Behaviour – Create Resource Demo

In this lesson, we will demonstrate how Terraform creates a new resource.

## 1. Create a New Project

```bash
mkdir terraform-resource-behaviour && cd terraform-resource-behaviour
```

Create `versions.tf`:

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

Create `provider.tf`:

```hcl
provider "azurerm" {
  features {}
}
```

## 2. Create main.tf

```hcl
resource "azurerm_resource_group" "demo" {
  name     = "rg-resource-behaviour"
  location = "Australia East"
}
```

## 3. Initialize Terraform

```bash
terraform init
```

## 4. Validate Configuration

```bash
terraform validate
```

## 5. Generate a Plan

```bash
terraform plan
```

Expected plan:

```text
Plan: 1 to add, 0 to change, 0 to destroy.
```

Terraform identifies that the Resource Group does not exist in the current managed state and plans to create it.

## 6. Apply Configuration

```bash
terraform apply
```

Enter `yes` after reviewing the plan.

Terraform creates the Resource Group.

## 7. Understand the Create Behaviour

When Terraform creates a resource:

1. It reads the resource configuration.
2. It checks dependencies.
3. It calls the provider.
4. The provider communicates with Azure.
5. Azure creates the resource.
6. Terraform records the resource information in state.

## 8. Verify the Resource

```bash
az group show --name rg-resource-behaviour --output table
```

---

# 32. Step-06: Understand Terraform State in Detail

## 1. What is Terraform State?

Terraform State is a file that stores information about infrastructure managed by Terraform.

Default state file:

```text
terraform.tfstate
```

Terraform uses state to understand which real infrastructure resources are associated with the resources declared in your configuration.

Example:

You create an Azure Resource Group using:

```hcl
resource "azurerm_resource_group" "demo" {
  name     = "rg-state-demo"
  location = "Australia East"
}
```

Terraform records information about this Resource Group in its state.

## 2. Why do we need Terraform State?

Without state, Terraform would have difficulty tracking which real resources belong to its configuration.

State helps Terraform:

- Track managed resources.
- Map Terraform resource addresses to real infrastructure IDs.
- Detect changes.
- Calculate infrastructure plans.
- Understand dependencies.
- Track resource attributes.

## 3. Where is Terraform State Stored?

By default, Terraform stores state locally.

File:

```text
terraform.tfstate
```

Example project:

```text
terraform-project/
│
├── main.tf
├── provider.tf
├── terraform.tfstate
└── .terraform.lock.hcl
```

The state file is generated after Terraform successfully manages resources.

## 4. What Information Does State Store?

Terraform state can contain:

- Resource IDs.
- Resource types.
- Resource attributes.
- Resource dependencies.
- Provider configuration information.
- Other information needed to manage resources.

Important:

State files can contain sensitive values, including secrets returned by providers or stored in resource arguments.

Do not share state files publicly or commit them to a normal Git repository.

## 5. How Does Terraform Use State?

Suppose you have this resource:

```hcl
resource "azurerm_resource_group" "demo" {
  name     = "rg-state-demo"
  location = "Australia East"
}
```

After applying, Terraform records the real Azure resource ID.

Example ID format:

```text
/subscriptions/SUBSCRIPTION_ID/resourceGroups/rg-state-demo
```

This connects the Terraform resource address:

```text
azurerm_resource_group.demo
```

with the real Azure Resource Group.

## 6. Important Terraform State Commands

### A. terraform state list

Displays resources tracked in Terraform state.

```bash
terraform state list
```

Example:

```text
azurerm_resource_group.demo
```

### B. terraform state show

Displays detailed information about a resource in state.

```bash
terraform state show azurerm_resource_group.demo
```

### C. terraform show

Displays the current state or a saved plan.

```bash
terraform show
```

### D. terraform output

Displays configured output values.

```bash
terraform output
```

### E. terraform state pull

Reads the current state from the configured backend and writes it to standard output.

```bash
terraform state pull
```

Be careful: This can expose sensitive information in your terminal output.

## 7. What is the Terraform State File Structure?

Terraform state is stored as JSON.

A simplified example:

```json
{
  "version": 4,
  "terraform_version": "1.x",
  "resources": [
    {
      "type": "azurerm_resource_group",
      "name": "demo",
      "provider": "provider[\"registry.terraform.io/hashicorp/azurerm\"]"
    }
  ]
}
```

This is only a simplified illustration, not a complete state file.

Do not manually edit Terraform state JSON.

Use Terraform state commands or supported state migration workflows.

## 8. Local State vs Remote State

### Local State

Stored on the machine where Terraform is executed.

Example:

```text
terraform.tfstate
```

Advantages:
- Easy for learning.
- Simple setup.
- No remote backend required.

Disadvantages:
- Difficult for team collaboration.
- Risk of losing the state file.
- No built-in shared locking between different local copies.

### Remote State

Stored in a remote backend.

For example, Azure Blob Storage can store Terraform state.

Advantages:
- Shared state for teams.
- Centralized storage.
- Supports state locking.
- Better collaboration.
- Can use Azure security and access controls.

Example backend configuration:

```hcl
terraform {
  backend "azurerm" {
    resource_group_name  = "rg-terraform-state"
    storage_account_name = "terraformstate12345"
    container_name       = "tfstate"
    key                  = "network.terraform.tfstate"
  }
}
```

Important:

The backend Resource Group, Storage Account, and container must exist before initializing this backend.

After configuring or changing a backend, run:

```bash
terraform init
```

Terraform may ask whether you want to migrate existing state.

## 9. Why is State Locking Important?

Imagine two developers are working on the same Terraform project.

Developer A runs `terraform apply`.

At the same time, Developer B also runs `terraform apply`.

Both may attempt to modify the same state.

This can cause conflicts.

State locking prevents multiple Terraform operations from modifying the same state simultaneously when the backend supports locking.

Azure Blob Storage backend supports state locking through blob leases.

## 10. Important State File Best Practices

- Never manually edit state files.
- Never commit state files to public Git repositories.
- Use a remote backend for team projects.
- Enable appropriate access controls.
- Protect state backups.
- Use state locking where supported.
- Avoid exposing state output in logs.
- Treat state as sensitive information.

---

# 33. Step-07: Resource Behaviour – Update-In-Place, Destroy-Recreate and Destroy Demo's

This lesson demonstrates how Terraform behaves when you change or remove resource configuration.

## 1. Update In Place

Update in place means Terraform modifies an existing resource without deleting and recreating it.

Example:

Initial configuration:

```hcl
resource "azurerm_resource_group" "demo" {
  name     = "rg-behaviour-demo"
  location = "Australia East"

  tags = {
    Environment = "Development"
  }
}
```

Now update the tag:

```hcl
resource "azurerm_resource_group" "demo" {
  name     = "rg-behaviour-demo"
  location = "Australia East"

  tags = {
    Environment = "Production"
  }
}
```

Run:

```bash
terraform plan
```

For this tag change, Terraform should normally show an in-place update:

```text
~ update in-place
```

Plan summary:

```text
Plan: 0 to add, 1 to change, 0 to destroy.
```

Apply:

```bash
terraform apply
```

Terraform updates the tag on the existing Resource Group.

The Resource Group itself is not recreated.

## 2. Destroy and Recreate

Destroy and recreate means Terraform deletes the existing resource and creates a replacement.

Some resource attributes cannot be changed in place.

Example:

Initial configuration:

```hcl
resource "azurerm_resource_group" "demo" {
  name     = "rg-behaviour-demo"
  location = "Australia East"
}
```

Now change the Resource Group location:

```hcl
resource "azurerm_resource_group" "demo" {
  name     = "rg-behaviour-demo"
  location = "Central India"
}
```

Run:

```bash
terraform plan
```

Terraform will normally propose replacing the Resource Group because its location cannot be changed in place.

The plan will show a replacement indicator such as:

```text
-/+ destroy and then create replacement
```

Plan summary:

```text
Plan: 1 to add, 0 to change, 1 to destroy.
```

Important:

Changing a Resource Group location can affect all resources inside it. Azure Resource Groups are logical containers, but deleting one deletes its contained resources.

For this reason, do not perform this experiment with production infrastructure.

## 3. Create Before Destroy

Terraform lifecycle configuration can change replacement ordering.

Example:

```hcl
resource "azurerm_resource_group" "demo" {
  name     = "rg-behaviour-demo"
  location = "Australia East"

  lifecycle {
    create_before_destroy = true
  }
}
```

When supported, Terraform tries to create the replacement before destroying the old resource.

However, Azure Resource Group names must be unique within a subscription. If a replacement has the same name, both resources cannot exist at the same time.

Therefore, `create_before_destroy` is not suitable for every resource.

## 4. Destroy Behaviour

Destroy means Terraform removes a resource that it manages.

Example:

Initial configuration:

```hcl
resource "azurerm_resource_group" "demo" {
  name     = "rg-behaviour-demo"
  location = "Australia East"
}
```

If you remove this resource block from your configuration, Terraform detects that the resource is no longer desired.

Run:

```bash
terraform plan
```

Terraform proposes destroying the resource.

You can also use:

```bash
terraform plan -destroy
```

This specifically creates a destruction plan.

To execute:

```bash
terraform destroy
```

Review the plan and enter `yes`.

## 5. Understand the Three Behaviours

| Behaviour | Example | Result |
|---|---|---|
| Update in place | Change a Resource Group tag | Existing resource is updated |
| Destroy and recreate | Change Resource Group location | Existing resource is replaced |
| Destroy | Remove a resource block | Resource is deleted |

## 6. How do you know whether an attribute causes replacement?

Terraform plan shows whether an attribute change requires replacement.

Example plan output may contain:

```text
# azurerm_resource_group.demo must be replaced
```

The plan also shows which attribute causes replacement.

Always review the plan instead of assuming that every attribute can be updated in place.

---

# 34. Step-08: Understand Terraform Desired and Current States and CleanUp

## 1. What is Desired State?

Desired state is the infrastructure you define in your Terraform configuration files.

Example:

```hcl
resource "azurerm_resource_group" "demo" {
  name     = "rg-desired-state"
  location = "Australia East"
}
```

This configuration describes what you want Terraform to manage.

That is the desired state.

## 2. What is Current State?

Current state is the actual infrastructure currently existing in Azure.

For example, Azure may currently have:

```text
Resource Group: rg-desired-state
Location: Australia East
Tags:
  Environment: Development
```

This is the real infrastructure state at that moment.

## 3. What is Terraform State?

Terraform state is the record Terraform maintains to map configuration resources to real infrastructure resources.

Do not confuse:

- Desired state: What you define in `.tf` files.
- Current state: What actually exists in Azure.
- Terraform state: What Terraform records about managed infrastructure.

## 4. How does Terraform compare states?

Terraform compares the desired configuration with the infrastructure information it has recorded and refreshes information from the provider during planning.

Example:

Desired configuration:

```hcl
resource "azurerm_resource_group" "demo" {
  name     = "rg-desired-state"
  location = "Australia East"

  tags = {
    Environment = "Production"
  }
}
```

Current Azure resource:

```text
Environment = Development
```

Terraform detects the difference.

When you run:

```bash
terraform plan
```

Terraform proposes updating the tag to `Production`.

After applying:

```bash
terraform apply
```

Azure is updated to match the desired configuration.

## 5. What is Infrastructure Drift?

Drift occurs when real infrastructure changes outside Terraform.

Example:

Terraform configuration:

```hcl
tags = {
  Environment = "Development"
}
```

Someone manually changes the tag in Azure Portal:

```text
Environment = Production
```

Now Azure and the Terraform configuration are different.

This is called configuration drift.

Terraform can detect many such differences during planning and propose changes to reconcile them.

## 6. How to Detect Drift?

Run:

```bash
terraform plan
```

Terraform refreshes information from the provider and compares it with the desired configuration.

You can also run:

```bash
terraform plan -refresh-only
```

This creates a plan to update Terraform state with changes detected in the remote infrastructure, without proposing configuration changes to the remote resources.

To apply the refresh-only plan:

```bash
terraform apply -refresh-only
```

Important:

A refresh-only operation updates Terraform's recorded view of infrastructure. It does not change the desired configuration files.

## 7. Desired State vs Current State vs Terraform State

| Type | Meaning | Example |
|---|---|---|
| Desired state | What you want | Environment tag = Development |
| Current state | What exists in Azure | Environment tag = Production |
| Terraform state | Terraform's recorded resource information | Resource ID and recorded attributes |

## 8. Clean-Up the Practical Lab

Before cleanup, inspect the resources Terraform manages:

```bash
terraform state list
```

Review the destruction plan:

```bash
terraform plan -destroy
```

Destroy the resources:

```bash
terraform destroy
```

Enter `yes` after reviewing the plan.

Verify the Resource Group:

```bash
az group list --output table
```

If the lab contains a VNet, subnet, Public IP, and NIC, Terraform removes the managed resources according to their dependencies.

Important:

Do not manually delete `terraform.tfstate` as a cleanup method. Destroy resources first using Terraform.

---

# 35. Complete Practical Lab – Azure Networking with Terraform

This lab combines the networking resources covered in this section.

## 1. Project Structure

```text
terraform-networking/
│
├── versions.tf
├── provider.tf
├── main.tf
├── variables.tf
└── outputs.tf
```

## 2. versions.tf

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

## 3. provider.tf

```hcl
provider "azurerm" {
  features {}
}
```

## 4. variables.tf

```hcl
variable "resource_group_name" {
  type    = string
  default = "rg-terraform-networking"
}

variable "location" {
  type    = string
  default = "Australia East"
}

variable "vnet_name" {
  type    = string
  default = "vnet-terraform"
}

variable "address_space" {
  type    = list(string)
  default = ["10.0.0.0/16"]
}
```

## 5. main.tf

```hcl
resource "azurerm_resource_group" "demo" {
  name     = var.resource_group_name
  location = var.location
}

resource "azurerm_virtual_network" "demo_vnet" {
  name                = var.vnet_name
  location            = azurerm_resource_group.demo.location
  resource_group_name = azurerm_resource_group.demo.name
  address_space       = var.address_space
}

resource "azurerm_subnet" "demo_subnet" {
  name                 = "snet-web"
  resource_group_name  = azurerm_resource_group.demo.name
  virtual_network_name = azurerm_virtual_network.demo_vnet.name
  address_prefixes     = ["10.0.1.0/24"]
}

resource "azurerm_public_ip" "demo_public_ip" {
  name                = "pip-terraform"
  location            = azurerm_resource_group.demo.location
  resource_group_name = azurerm_resource_group.demo.name
  allocation_method   = "Static"
  sku                 = "Standard"
}

resource "azurerm_network_interface" "demo_nic" {
  name                = "nic-terraform"
  location            = azurerm_resource_group.demo.location
  resource_group_name = azurerm_resource_group.demo.name

  ip_configuration {
    name                          = "internal"
    subnet_id                     = azurerm_subnet.demo_subnet.id
    private_ip_address_allocation = "Dynamic"
    public_ip_address_id          = azurerm_public_ip.demo_public_ip.id
  }
}
```

## 6. outputs.tf

```hcl
output "resource_group_name" {
  value = azurerm_resource_group.demo.name
}

output "vnet_name" {
  value = azurerm_virtual_network.demo_vnet.name
}

output "subnet_id" {
  value = azurerm_subnet.demo_subnet.id
}

output "public_ip" {
  value = azurerm_public_ip.demo_public_ip.ip_address
}

output "private_ip" {
  value = azurerm_network_interface.demo_nic.private_ip_address
}
```

## 7. Execute the Terraform Workflow

Login:

```bash
az login
```

Select subscription:

```bash
az account set --subscription "Azure subscription 1"
```

Set subscription ID:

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

Review:

```bash
terraform plan
```

Apply:

```bash
terraform apply
```

Check resources:

```bash
terraform state list
```

Display state details:

```bash
terraform state show azurerm_virtual_network.demo_vnet
```

Check outputs:

```bash
terraform output
```

## 8. Clean Up

Review destruction plan:

```bash
terraform plan -destroy
```

Destroy resources:

```bash
terraform destroy
```

Verify in Azure:

```bash
az network vnet list --output table
```

---

# 36. Common Errors and Troubleshooting

## Error 1: Address space overlaps

Example:

```text
Error: The address space overlaps with an existing subnet
```

Reason:

The subnet address range is not valid for the VNet or overlaps with another subnet.

Solution:

Check the VNet address space and subnet ranges.

Example:

```text
VNet:       10.0.0.0/16
Subnet 1:   10.0.1.0/24
Subnet 2:   10.0.2.0/24
```

## Error 2: Subnet not found

Reason:

The subnet references an incorrect VNet name or Resource Group.

Solution:

Check:

```hcl
virtual_network_name = azurerm_virtual_network.demo_vnet.name
```

## Error 3: Public IP name already exists

Reason:

You are using a name that already exists in the same Resource Group.

Solution:

Use a unique resource name or import the existing resource if Terraform should manage it.

## Error 4: Terraform state lock error

Reason:

Another Terraform process may be using the same state, or a previous operation may have left a lock.

Solution:

Check whether another operation is running.

Do not force-unlock a state unless you have verified that no other operation is active.

## Error 5: Resource replacement unexpectedly planned

Reason:

You changed an attribute that the provider or Azure requires to be replaced.

Solution:

Run:

```bash
terraform plan
```

Inspect the attribute marked as requiring replacement and check the provider documentation before applying.

## Error 6: State file is missing

Reason:

The local state file may have been moved or deleted.

Solution:

If using remote state, verify the backend configuration and state access. If the infrastructure already exists but Terraform state is missing, carefully restore a backup or import the existing resources.

Do not create duplicate infrastructure blindly.

---

# 37. Real-World Interview Scenarios

## Scenario 1: You created a VNet using Terraform. Now you want to create a subnet inside it.

Which Terraform resource should you use?

Answer:

`azurerm_subnet`.

Reference the parent VNet using its name and the Resource Group.

## Scenario 2: You changed a Resource Group tag.

Will Terraform recreate the Resource Group?

Answer:

Normally no. It updates the tag in place.

## Scenario 3: You changed an Azure Resource Group location.

What happens?

Answer:

The Resource Group requires replacement because its location cannot be changed in place.

## Scenario 4: Someone manually changes a resource in Azure Portal.

What is this called?

Answer:

Infrastructure drift.

Terraform can detect the difference during planning.

## Scenario 5: Two developers run Terraform apply simultaneously.

What can prevent concurrent state modifications?

Answer:

State locking, when supported by the configured backend.

## Scenario 6: Your Terraform state file is deleted, but Azure resources still exist.

What will happen?

Answer:

Terraform loses its recorded mapping to those resources. It may propose creating duplicates. Restore a valid state backup or import existing resources before applying.

## Scenario 7: You want to check which resources Terraform currently manages.

Which command do you use?

```bash
terraform state list
```

## Scenario 8: You want to inspect one resource in Terraform state.

Which command do you use?

```bash
terraform state show azurerm_resource_group.demo
```

---

# 38. Interview Questions and Answers

### Q1. What is a Terraform resource?

A resource represents an infrastructure object that Terraform creates and manages.

### Q2. What is the difference between resource type and local name?

Resource type identifies the provider resource. Local name is the name used to reference that resource inside Terraform configuration.

### Q3. What is an Azure VNet?

An Azure VNet is a private network that allows Azure resources to communicate securely.

### Q4. What is a subnet?

A subnet divides a Virtual Network into smaller network ranges.

### Q5. What is a Public IP?

A Public IP provides a publicly routable IP address for an Azure resource.

### Q6. What is a Network Interface?

A NIC connects an Azure Virtual Machine to a Virtual Network and provides its private IP configuration.

### Q7. What is Terraform resource behaviour?

It describes how Terraform handles resource creation, updating, replacement, and destruction.

### Q8. What is update in place?

It modifies an existing resource without deleting and recreating it.

### Q9. What is destroy and recreate?

Terraform deletes an existing resource and creates a replacement when a change requires replacement.

### Q10. What is Terraform state?

Terraform state records information about the infrastructure managed by Terraform.

### Q11. Why is Terraform state important?

It maps Terraform resource addresses to real infrastructure and helps Terraform calculate changes.

### Q12. What is the default Terraform state file?

`terraform.tfstate`.

### Q13. What is remote state?

Remote state stores Terraform state in a remote backend instead of only on a local machine.

### Q14. What is state locking?

State locking prevents multiple Terraform operations from modifying the same state simultaneously when the backend supports locking.

### Q15. What is infrastructure drift?

Infrastructure drift occurs when real infrastructure changes outside Terraform and no longer matches the desired configuration.

### Q16. What is the difference between desired state and current state?

Desired state is what you define in Terraform configuration. Current state is what actually exists in the cloud.

### Q17. What is the difference between Terraform state and current state?

Terraform state is Terraform's recorded information about managed resources. Current state is the real infrastructure at that moment.

### Q18. Which command checks the Terraform execution plan?

```bash
terraform plan
```

### Q19. Which command lists resources in Terraform state?

```bash
terraform state list
```

### Q20. Which command destroys managed resources?

```bash
terraform destroy
```

---

# 39. Quick Revision

| Concept | Meaning |
|---|---|
| Resource block | Defines infrastructure |
| Resource type | Identifies the resource |
| Local name | Terraform reference name |
| VNet | Azure private network |
| Subnet | Smaller network range inside a VNet |
| Public IP | Publicly routable IP address |
| NIC | Connects a VM to a network |
| Create | Creates a new resource |
| Update in place | Modifies an existing resource |
| Destroy and recreate | Replaces an existing resource |
| Destroy | Deletes a managed resource |
| Terraform state | Records managed infrastructure |
| `terraform.tfstate` | Default local state file |
| Remote state | Stores state remotely |
| State locking | Prevents concurrent state modification |
| Desired state | Configuration you want |
| Current state | Actual infrastructure |
| Drift | Difference caused by external changes |

---

# 40. Practice Checklist

## Terraform Resource Syntax
- [ ] Understand resource block syntax.
- [ ] Understand resource type and local name.
- [ ] Understand arguments and attributes.
- [ ] Understand implicit dependencies.

## Azure Networking
- [ ] Create a Resource Group.
- [ ] Create a Virtual Network.
- [ ] Create a subnet.
- [ ] Create a Public IP.
- [ ] Create a Network Interface.
- [ ] Understand VNet and subnet CIDR ranges.
- [ ] Understand the relationship between NIC, subnet, and Public IP.

## Resource Behaviour
- [ ] Understand resource creation.
- [ ] Understand update in place.
- [ ] Understand destroy and recreate.
- [ ] Understand resource destruction.
- [ ] Read Terraform plan symbols.

## Terraform State
- [ ] Understand Terraform state.
- [ ] Inspect `terraform.tfstate` safely.
- [ ] Run `terraform state list`.
- [ ] Run `terraform state show`.
- [ ] Understand local and remote state.
- [ ] Understand state locking.
- [ ] Understand infrastructure drift.
- [ ] Understand desired state and current state.

## Final Practical
- [ ] Deploy the complete Azure networking configuration.
- [ ] Verify resources in Azure.
- [ ] Review the Terraform state.
- [ ] Review the destruction plan.
- [ ] Clean up all lab resources using Terraform.

**Next recommended topic:** Terraform Input Variables, Variable Types, Validation, `.tfvars`, and Variable Precedence.