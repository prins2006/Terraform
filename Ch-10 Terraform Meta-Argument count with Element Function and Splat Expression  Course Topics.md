# Section 12: Terraform Meta-Argument count with Element Function and Splat Expression

## Course Topics

1. Step-01: Introduction to Meta-Argument count
2. Step-02: Meta-Argument Count – Azure Resource Group Demo
3. Step-03: Introduction to Meta-Argument count for Azure Linux VM
4. Step-04: Learn Terraform Element, Length Functions and Splat Expressions
5. Step-05: Apply Element Function, Splat Expression to VMNIC and Linux VM
6. Step-06: Execute Terraform Commands, Verify 2 Linux VMs and CleanUp

---

# 62. Step-01: Introduction to Meta-Argument count

## 1. What is count in Terraform?

`count` is a Terraform meta-argument used to create multiple instances of the same resource or module.

For example, suppose you want to create three Azure Resource Groups.

Without `count`, you might write three separate resource blocks.

With `count`, you can create all three using a single resource block.

### Without count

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

### With count

```hcl
resource "azurerm_resource_group" "demo" {
  count    = 3
  name     = "rg-demo-${count.index}"
  location = "Australia East"
}
```

Terraform creates:

```text
rg-demo-0
rg-demo-1
rg-demo-2
```

## 2. What is count.index?

`count.index` is a special value available inside a resource or module block that uses `count`.

It represents the index of each resource instance.

The index starts from `0`.

Example:

```hcl
resource "azurerm_resource_group" "demo" {
  count    = 3
  name     = "rg-demo-${count.index}"
  location = "Australia East"
}
```

| Resource Instance | count.index | Resource Name |
|---|---:|---|
| First | 0 | rg-demo-0 |
| Second | 1 | rg-demo-1 |
| Third | 2 | rg-demo-2 |

## 3. How does count work?

```text
              Terraform
                  |
                  v
              count = 3
                  |
          -------------------
          |        |        |
          v        v        v
       Index 0  Index 1  Index 2
          |        |        |
          v        v        v
       RG-0     RG-1     RG-2
```

Terraform creates three instances from one resource block.

## 4. Resource Address with count

When you use `count`, Terraform identifies each resource instance using an index.

Example:

```text
azurerm_resource_group.demo[0]
azurerm_resource_group.demo[1]
azurerm_resource_group.demo[2]
```

You can inspect an individual resource using:

```bash
terraform state show 'azurerm_resource_group.demo[0]'
```

## 5. When should we use count?

Use `count` when:

- You need multiple similar resources.
- The resources have similar configurations.
- You want to control the number of instances using a variable.
- You want to avoid repeating resource blocks.

## 6. Important limitation of count

Terraform identifies `count` instances using numeric indexes.

Suppose you have:

```hcl
variable "environments" {
  default = ["dev", "test", "prod"]
}
```

If you remove `"test"`, the indexes of later elements can shift.

This can cause Terraform to update or replace existing resources.

For resources with stable individual identities, `for_each` is often a better choice.

---

# 63. Step-02: Meta-Argument Count – Azure Resource Group Demo

In this practical, we will create multiple Azure Resource Groups using a single Terraform resource block.

## 1. Create Project Folder

```bash
mkdir terraform-count-rg && cd terraform-count-rg
```

Create the following files:

```text
terraform-count-rg/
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
variable "resource_group_names" {
  description = "Names of Azure Resource Groups"
  type        = list(string)

  default = [
    "rg-dev-count",
    "rg-test-count",
    "rg-prod-count"
  ]
}

variable "location" {
  type    = string
  default = "Australia East"
}
```

Here, we define a list containing three Resource Group names.

## 5. Create main.tf

```hcl
resource "azurerm_resource_group" "demo" {
  count    = length(var.resource_group_names)
  name     = var.resource_group_names[count.index]
  location = var.location
}
```

### Understand the configuration

**A. count**

```hcl
count = length(var.resource_group_names)
```

`length()` calculates the number of elements in the list.

Our list contains three names, so:

```text
length(var.resource_group_names) = 3
```

Terraform creates three Resource Groups.

**B. name**

```hcl
name = var.resource_group_names[count.index]
```

Terraform selects a different name for every instance.

| count.index | Selected Name |
|---:|---|
| 0 | rg-dev-count |
| 1 | rg-test-count |
| 2 | rg-prod-count |

## 6. Create outputs.tf

```hcl
output "resource_group_names" {
  value = azurerm_resource_group.demo[*].name
}
```

This uses a splat expression to retrieve the names of all Resource Groups.

## 7. Execute Terraform Commands

Login to Azure:

```bash
az login
```

Select your subscription:

```bash
az account set --subscription "Azure subscription 1"
```

Set the subscription ID for AzureRM v4:

```bash
export ARM_SUBSCRIPTION_ID=$(az account show --query id --output tsv)
```

Initialize Terraform:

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

Generate the plan:

```bash
terraform plan
```

Apply:

```bash
terraform apply
```

Enter `yes` after reviewing the plan.

## 8. Verify Resource Groups

```bash
az group list --output table
```

You should find:

```text
rg-dev-count
rg-test-count
rg-prod-count
```

Inspect Terraform state:

```bash
terraform state list
```

Expected addresses:

```text
azurerm_resource_group.demo[0]
azurerm_resource_group.demo[1]
azurerm_resource_group.demo[2]
```

## 9. Clean Up

```bash
terraform destroy
```

Enter `yes` after reviewing the destruction plan.

---

# 64. Step-03: Introduction to Meta-Argument count for Azure Linux VM

Now we will understand how to use `count` with Azure Linux Virtual Machines.

## 1. Understand the Scenario

Suppose your project requires two Linux VMs:

- VM 1: Development server.
- VM 2: Testing server.

You could create two separate VM resource blocks.

However, using `count`, we can create both VMs using one resource block.

## 2. Without count

```hcl
resource "azurerm_linux_virtual_machine" "dev" {
  name = "vm-dev"
  # Other configuration
}

resource "azurerm_linux_virtual_machine" "test" {
  name = "vm-test"
  # Other configuration
}
```

This requires repeating the VM configuration.

## 3. With count

```hcl
variable "vm_names" {
  type = list(string)

  default = [
    "vm-dev",
    "vm-test"
  ]
}

resource "azurerm_linux_virtual_machine" "demo" {
  count = length(var.vm_names)

  name = var.vm_names[count.index]

  # Other VM configuration
}
```

Terraform creates:

```text
vm-dev
vm-test
```

## 4. Understand the Resource Creation Flow

```text
             Terraform
                 |
                 v
       var.vm_names (list)
                 |
                 v
             count = 2
                 |
          ---------------
          |             |
          v             v
       Index 0       Index 1
          |             |
          v             v
        vm-dev        vm-test
```

## 5. Important: VM Supporting Resources

A Linux VM also requires networking resources.

For two VMs, we can create:

| Azure Resource | Number of Instances |
|---|---:|
| Resource Group | 1 |
| Virtual Network | 1 |
| Subnet | 1 |
| Network Security Group | 1 |
| Public IP | 2 |
| Network Interface | 2 |
| Linux Virtual Machine | 2 |

We can use `count` for Public IPs, NICs, and VMs.

The VNet, subnet, and NSG can be shared.

---

# 65. Step-04: Learn Terraform Element, Length Functions and Splat Expressions

This is the most important theory section.

## 1. What is the element() Function?

The Terraform `element()` function retrieves an element from a list using its index.

Syntax:

```hcl
element(LIST, INDEX)
```

Example:

```hcl
locals {
  vm_names = ["vm-dev", "vm-test", "vm-prod"]
}

output "first_vm" {
  value = element(local.vm_names, 0)
}
```

Output:

```text
vm-dev
```

Why?

Because the index starts from `0`.

| Index | Value |
|---:|---|
| 0 | vm-dev |
| 1 | vm-test |
| 2 | vm-prod |

## 2. Special Behaviour of element()

One important feature of `element()` is that it wraps around the list when the index is larger than the list length.

Example:

```hcl
locals {
  vm_names = ["vm-dev", "vm-test", "vm-prod"]
}

output "fourth_element" {
  value = element(local.vm_names, 3)
}
```

Output:

```text
vm-dev
```

Why?

There are only three elements, and the index wraps around to the beginning.

The behaviour is equivalent to:

```text
index = 3
list length = 3

3 modulo 3 = 0
```

Therefore, Terraform returns the element at index `0`.

**Important:** An empty list causes an error. For ordinary indexed access, use `list[index]` when you do not want wraparound behaviour.

## 3. What is the length() Function?

The `length()` function returns the number of elements in a collection or the number of characters in a string.

Syntax:

```hcl
length(VALUE)
```

Example with a list:

```hcl
locals {
  vm_names = ["vm-dev", "vm-test", "vm-prod"]
}

output "total_vms" {
  value = length(local.vm_names)
}
```

Output:

```text
3
```

Example with a string:

```hcl
output "name_length" {
  value = length("Terraform")
}
```

Output:

```text
9
```

### Why do we use length() with count?

Example:

```hcl
resource "azurerm_resource_group" "demo" {
  count = length(var.resource_group_names)

  name     = var.resource_group_names[count.index]
  location = "Australia East"
}
```

If the list contains four names, Terraform creates four Resource Groups.

## 4. Difference Between element() and length()

| Function | Purpose | Example |
|---|---|---|
| `element()` | Returns an element from a list | `element(var.vm_names, 0)` |
| `length()` | Returns the number of elements | `length(var.vm_names)` |

## 5. What is a Splat Expression?

A splat expression is a Terraform expression used to retrieve a particular attribute from multiple resource instances.

When you create multiple resources using `count`, you can use splat expressions to collect their attributes.

Syntax:

```hcl
RESOURCE_TYPE.RESOURCE_NAME[*].ATTRIBUTE
```

Example:

```hcl
resource "azurerm_resource_group" "demo" {
  count    = 2
  name     = "rg-demo-${count.index}"
  location = "Australia East"
}

output "resource_group_names" {
  value = azurerm_resource_group.demo[*].name
}
```

Output:

```text
[
  "rg-demo-0",
  "rg-demo-1"
]
```

Here:

- `azurerm_resource_group.demo` refers to the collection of resource instances.
- `[*]` selects all instances.
- `.name` retrieves the name attribute from each instance.

## 6. More Splat Expression Examples

Get all VM names:

```hcl
output "vm_names" {
  value = azurerm_linux_virtual_machine.demo[*].name
}
```

Get all VM IDs:

```hcl
output "vm_ids" {
  value = azurerm_linux_virtual_machine.demo[*].id
}
```

Get all Public IP addresses:

```hcl
output "public_ip_addresses" {
  value = azurerm_public_ip.demo[*].ip_address
}
```

Get all NIC IDs:

```hcl
output "nic_ids" {
  value = azurerm_network_interface.demo[*].id
}
```

## 7. Difference Between count.index and Splat Expression

| count.index | Splat Expression |
|---|---|
| Used inside a resource or module with `count` | Used to collect attributes from multiple instances |
| Refers to the current instance index | Refers to all instances |
| Example: `count.index` | Example: `demo[*].name` |

## 8. What is the Difference Between Splat and Normal Indexing?

Normal indexing:

```hcl
azurerm_linux_virtual_machine.demo[0].name
```

Returns the name of the first VM.

Splat expression:

```hcl
azurerm_linux_virtual_machine.demo[*].name
```

Returns the names of all VMs.

---

# 66. Step-05: Apply Element Function, Splat Expression to VMNIC and Linux VM

Now we will implement `count`, `element()`, `length()`, and splat expressions in an Azure Linux VM deployment.

## 1. Project Structure

Create:

```bash
mkdir terraform-two-linux-vms && cd terraform-two-linux-vms
```

Project files:

```text
terraform-two-linux-vms/
│
├── versions.tf
├── provider.tf
├── variables.tf
├── main.tf
├── outputs.tf
└── cloud-init.yaml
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
variable "resource_group_name" {
  type    = string
  default = "rg-two-linux-vms"
}

variable "location" {
  type    = string
  default = "Australia East"
}

variable "vm_names" {
  type = list(string)

  default = [
    "vm-dev",
    "vm-test"
  ]
}

variable "admin_username" {
  type    = string
  default = "azureuser"
}

variable "admin_source_cidr" {
  description = "Public IP CIDR allowed to connect using SSH"
  type        = string
}
```

## 5. Create cloud-init.yaml

```yaml
#cloud-config

package_update: true

packages:
  - nginx

runcmd:
  - systemctl enable nginx
  - systemctl start nginx
  - echo "Hello from Terraform Linux VM" > /var/www/html/index.html
```

This installs Nginx automatically on both VMs.

## 6. Create main.tf

### A. Create Resource Group

```hcl
resource "azurerm_resource_group" "demo" {
  name     = var.resource_group_name
  location = var.location
}
```

### B. Create Virtual Network

```hcl
resource "azurerm_virtual_network" "demo_vnet" {
  name                = "vnet-two-linux-vms"
  location            = azurerm_resource_group.demo.location
  resource_group_name = azurerm_resource_group.demo.name
  address_space       = ["10.0.0.0/16"]
}
```

### C. Create Subnet

```hcl
resource "azurerm_subnet" "demo_subnet" {
  name                 = "snet-linux-vms"
  resource_group_name  = azurerm_resource_group.demo.name
  virtual_network_name = azurerm_virtual_network.demo_vnet.name
  address_prefixes     = ["10.0.1.0/24"]
}
```

### D. Create NSG

```hcl
resource "azurerm_network_security_group" "demo_nsg" {
  name                = "nsg-two-linux-vms"
  location            = azurerm_resource_group.demo.location
  resource_group_name = azurerm_resource_group.demo.name
}
```

### E. Create SSH Inbound Rule

```hcl
resource "azurerm_network_security_rule" "ssh" {
  name                        = "Allow-SSH"
  priority                    = 100
  direction                   = "Inbound"
  access                      = "Allow"
  protocol                    = "Tcp"
  source_port_range           = "*"
  destination_port_range      = "22"
  source_address_prefix       = var.admin_source_cidr
  destination_address_prefix  = "*"
  resource_group_name         = azurerm_resource_group.demo.name
  network_security_group_name = azurerm_network_security_group.demo_nsg.name
}
```

### F. Create Two Public IP Addresses Using count

```hcl
resource "azurerm_public_ip" "demo" {
  count               = length(var.vm_names)
  name                = "pip-${var.vm_names[count.index]}"
  location            = azurerm_resource_group.demo.location
  resource_group_name = azurerm_resource_group.demo.name
  allocation_method   = "Static"
  sku                 = "Standard"
}
```

Here:

```hcl
count = length(var.vm_names)
```

Creates two Public IPs because the list contains two VM names.

### G. Create Two Network Interfaces Using count

```hcl
resource "azurerm_network_interface" "demo" {
  count               = length(var.vm_names)
  name                = "nic-${var.vm_names[count.index]}"
  location            = azurerm_resource_group.demo.location
  resource_group_name = azurerm_resource_group.demo.name

  ip_configuration {
    name                          = "internal"
    subnet_id                     = azurerm_subnet.demo_subnet.id
    private_ip_address_allocation = "Dynamic"
    public_ip_address_id          = azurerm_public_ip.demo[count.index].id
  }
}
```

Explanation:

- `count` creates two NICs.
- Each NIC gets a unique name.
- `count.index` connects the NIC to its matching Public IP.
- Both NICs use the same subnet.

### H. Associate NSG with Both NICs

```hcl
resource "azurerm_network_interface_security_group_association" "demo" {
  count = length(var.vm_names)

  network_interface_id      = azurerm_network_interface.demo[count.index].id
  network_security_group_id = azurerm_network_security_group.demo_nsg.id
}
```

Terraform creates two NSG associations.

Each NIC receives the same NSG.

### I. Create Two Azure Linux VMs Using count

```hcl
resource "azurerm_linux_virtual_machine" "demo" {
  count               = length(var.vm_names)
  name                = element(var.vm_names, count.index)
  resource_group_name = azurerm_resource_group.demo.name
  location            = azurerm_resource_group.demo.location
  size                = "Standard_B1s"

  admin_username                  = var.admin_username
  disable_password_authentication = true

  network_interface_ids = [
    azurerm_network_interface.demo[count.index].id
  ]

  admin_ssh_key {
    username   = var.admin_username
    public_key = file(pathexpand("~/.ssh/id_ed25519.pub"))
  }

  os_disk {
    caching              = "ReadWrite"
    storage_account_type = "Standard_LRS"
  }

  source_image_reference {
    publisher = "Canonical"
    offer     = "0001-com-ubuntu-server-jammy"
    sku       = "22_04-lts-gen2"
    version   = "latest"
  }

  custom_data = filebase64("${path.module}/cloud-init.yaml")

  depends_on = [
    azurerm_network_interface_security_group_association.demo
  ]

  tags = {
    Environment = "Development"
    ManagedBy   = "Terraform"
  }
}
```

### Understand the Important Arguments

**1. count**

```hcl
count = length(var.vm_names)
```

Creates two VM instances.

**2. element()**

```hcl
name = element(var.vm_names, count.index)
```

Selects the VM name based on the current instance index.

**3. Network Interface**

```hcl
network_interface_ids = [
  azurerm_network_interface.demo[count.index].id
]
```

Connects each VM to its corresponding NIC.

**4. custom_data**

```hcl
custom_data = filebase64("${path.module}/cloud-init.yaml")
```

Passes Cloud-init configuration to both VMs.

**5. depends_on**

```hcl
depends_on = [
  azurerm_network_interface_security_group_association.demo
]
```

Ensures the NSG association operations complete before Terraform creates the VMs.

## 7. Create outputs.tf

### A. Output All VM Names

```hcl
output "vm_names" {
  value = azurerm_linux_virtual_machine.demo[*].name
}
```

### B. Output All VM IDs

```hcl
output "vm_ids" {
  value = azurerm_linux_virtual_machine.demo[*].id
}
```

### C. Output All Public IP Addresses

```hcl
output "public_ip_addresses" {
  value = azurerm_public_ip.demo[*].ip_address
}
```

### D. Output All Private IP Addresses

```hcl
output "private_ip_addresses" {
  value = azurerm_network_interface.demo[*].private_ip_address
}
```

### E. Output Total VM Count

```hcl
output "total_vms" {
  value = length(azurerm_linux_virtual_machine.demo)
}
```

### F. Output SSH Commands

```hcl
output "ssh_commands" {
  value = [
    for i, vm in azurerm_linux_virtual_machine.demo :
    "ssh -i ~/.ssh/id_ed25519 ${var.admin_username}@${azurerm_public_ip.demo[i].ip_address}"
  ]
}
```

This uses a `for` expression to produce an SSH command for each VM.

---

# 67. Step-06: Execute Terraform Commands, Verify 2 Linux VMs and CleanUp

## 1. Check SSH Public Key

```bash
ls -l ~/.ssh/id_ed25519.pub
```

If the key does not exist:

```bash
ssh-keygen -t ed25519 -C "terraform-two-vms"
```

## 2. Configure Your Public IP

Create `terraform.tfvars`:

```hcl
admin_source_cidr = "YOUR_PUBLIC_IP/32"
```

Replace the placeholder with your actual public IP and `/32`.

## 3. Login to Azure

```bash
az login
```

Select your subscription:

```bash
az account set --subscription "Azure subscription 1"
```

Set the subscription ID:

```bash
export ARM_SUBSCRIPTION_ID=$(az account show --query id --output tsv)
```

Verify:

```bash
az account show --output table
```

## 4. Initialize Terraform

```bash
terraform init
```

## 5. Format Terraform Files

```bash
terraform fmt -recursive
```

## 6. Validate Configuration

```bash
terraform validate
```

## 7. Generate Terraform Plan

```bash
terraform plan
```

Expected resources for a new deployment:

| Resource | Number |
|---|---:|
| Resource Group | 1 |
| VNet | 1 |
| Subnet | 1 |
| NSG | 1 |
| SSH Rule | 1 |
| Public IP | 2 |
| NIC | 2 |
| NSG Association | 2 |
| Linux VM | 2 |
| **Total** | **13** |

Expected plan summary:

```text
Plan: 13 to add, 0 to change, 0 to destroy.
```

The exact plan can differ if you modify the configuration or Terraform/provider behaviour.

## 8. Apply Configuration

```bash
terraform apply
```

Enter `yes` after reviewing the plan.

Terraform creates two Linux VMs and their supporting infrastructure.

## 9. Verify VM Names

```bash
terraform output vm_names
```

Expected:

```text
[
  "vm-dev",
  "vm-test"
]
```

## 10. Verify Total VMs

```bash
terraform output total_vms
```

Expected:

```text
2
```

## 11. Verify Public IP Addresses

```bash
terraform output public_ip_addresses
```

This returns the Public IP addresses of both VMs.

## 12. Verify Private IP Addresses

```bash
terraform output private_ip_addresses
```

This returns the private IP addresses of both NICs.

## 13. Verify Azure VMs

```bash
az vm list --resource-group rg-two-linux-vms --output table
```

## 14. Verify Public IP Resources

```bash
az network public-ip list --resource-group rg-two-linux-vms --output table
```

## 15. Verify NIC Resources

```bash
az network nic list --resource-group rg-two-linux-vms --output table
```

## 16. Connect to the First VM

Get the first Public IP:

```bash
terraform output -json public_ip_addresses
```

Connect using the first IP:

```bash
ssh -i ~/.ssh/id_ed25519 azureuser@FIRST_PUBLIC_IP
```

Replace `FIRST_PUBLIC_IP` with the first actual IP.

## 17. Connect to the Second VM

```bash
ssh -i ~/.ssh/id_ed25519 azureuser@SECOND_PUBLIC_IP
```

Replace `SECOND_PUBLIC_IP` with the second actual IP.

## 18. Verify Nginx on Both VMs

On each VM:

```bash
sudo systemctl status nginx
```

Check:

```bash
curl http://localhost
```

Expected response:

```text
Hello from Terraform Linux VM
```

## 19. Inspect Terraform State

```bash
terraform state list
```

You should find addresses such as:

```text
azurerm_linux_virtual_machine.demo[0]
azurerm_linux_virtual_machine.demo[1]
azurerm_network_interface.demo[0]
azurerm_network_interface.demo[1]
azurerm_public_ip.demo[0]
azurerm_public_ip.demo[1]
```

Inspect the first VM:

```bash
terraform state show 'azurerm_linux_virtual_machine.demo[0]'
```

Inspect the second VM:

```bash
terraform state show 'azurerm_linux_virtual_machine.demo[1]'
```

## 20. Clean Up All Azure Resources

First, inspect the destruction plan:

```bash
terraform plan -destroy
```

Destroy the infrastructure:

```bash
terraform destroy
```

Enter `yes`.

Verify Resource Group removal:

```bash
az group list --output table
```

---

# 68. Understand the Complete Terraform Architecture

```text
                    Terraform
                        |
                        v
                 Resource Group
                        |
                        v
                 Virtual Network
                        |
                        v
                     Subnet
                        |
                        |
              ---------------------
              |                   |
              v                   v
           Public IP 0         Public IP 1
              |                   |
              v                   v
            NIC 0               NIC 1
              |                   |
              v                   v
           Linux VM 0          Linux VM 1
              |                   |
              v                   v
            Nginx               Nginx
```

Both VMs use the same:

- Resource Group
- Virtual Network
- Subnet
- Network Security Group
- Cloud-init configuration

Each VM gets its own:

- Public IP
- NIC
- Linux VM instance

---

# 69. Important Difference: count vs for_each

| count | for_each |
|---|---|
| Uses numeric indexes | Uses map keys or set values |
| Resource address uses `[0]`, `[1]` | Resource address uses `["dev"]`, `["test"]` |
| Good for similar instances identified by position | Good for resources with stable identities |
| List ordering can affect resource identity | Keys provide more stable identity |

Example using count:

```hcl
resource "azurerm_resource_group" "demo" {
  count    = 2
  name     = "rg-demo-${count.index}"
  location = "Australia East"
}
```

Resource addresses:

```text
azurerm_resource_group.demo[0]
azurerm_resource_group.demo[1]
```

Example using for_each:

```hcl
resource "azurerm_resource_group" "demo" {
  for_each = toset(["dev", "test"])

  name     = "rg-${each.value}"
  location = "Australia East"
}
```

Resource addresses:

```text
azurerm_resource_group.demo["dev"]
azurerm_resource_group.demo["test"]
```

---

# 70. Common Mistakes and Troubleshooting

## Mistake 1: Incorrect count.index

Incorrect:

```hcl
name = var.vm_names[count]
```

Correct:

```hcl
name = var.vm_names[count.index]
```

`count.index` identifies the current instance.

## Mistake 2: Incorrect list index

Example:

```hcl
vm_names = ["vm-dev", "vm-test"]
```

Valid indexes:

```text
0
1
```

Trying to access index `2` using normal list indexing causes an error.

## Mistake 3: Empty list with count

Example:

```hcl
count = length(var.vm_names)
```

If the list is empty, Terraform creates zero instances.

However, functions such as `element()` cannot return an element from an empty list.

## Mistake 4: Changing the list order

Initially:

```hcl
vm_names = ["vm-dev", "vm-test"]
```

Later:

```hcl
vm_names = ["vm-test", "vm-dev"]
```

Terraform identifies instances by their indexes.

This may cause resource updates or replacements depending on the resource and which attributes changed.

## Mistake 5: Public IP not accessible

Check:

- VM is running.
- Correct Public IP is used.
- NSG allows SSH on port 22.
- The source CIDR matches your current public IP.
- Correct private key and username are used.

## Mistake 6: VM size is unavailable

Check available sizes:

```bash
az vm list-sizes --location australiaeast --output table
```

Choose a size available to your subscription in that region.

## Mistake 7: Cloud-init installation failed

Check:

```bash
cloud-init status --long
```

Check logs:

```bash
sudo cat /var/log/cloud-init-output.log
```

---

# 71. Real-World Scenarios

## Scenario 1: You need to create five Resource Groups with similar configuration.

Which Terraform meta-argument will you use?

Answer: `count`.

## Scenario 2: You need to create two Azure Linux VMs with similar configurations.

Which Terraform meta-argument will you use?

Answer: `count`, if the VMs can be identified by their numeric indexes.

## Scenario 3: You have a list of VM names and want to create the same number of VMs.

Which function will you use?

Answer: `length()`.

Example:

```hcl
count = length(var.vm_names)
```

## Scenario 4: You want to select a VM name based on the current instance index.

Which function can you use?

Answer: `element()`.

Example:

```hcl
name = element(var.vm_names, count.index)
```

## Scenario 5: You want to retrieve the names of all created VMs.

What will you use?

Answer: A splat expression.

```hcl
value = azurerm_linux_virtual_machine.demo[*].name
```

## Scenario 6: You want to retrieve only the first VM's name.

What will you use?

Answer: Normal index access.

```hcl
value = azurerm_linux_virtual_machine.demo[0].name
```

## Scenario 7: You need to create VMs named dev, test, and production, and you want their identities to remain stable if the list changes.

Which meta-argument is generally more suitable?

Answer: `for_each`, because it uses stable keys instead of numeric indexes.

---

# 72. Interview Questions and Answers

### Q1. What is count in Terraform?

`count` is a meta-argument used to create multiple instances of a resource or module.

### Q2. What is count.index?

It represents the numeric index of the current resource instance. Indexing starts from zero.

### Q3. What is the purpose of count?

It avoids writing repeated resource blocks when multiple similar instances are required.

### Q4. Can we use count with Azure Linux VMs?

Yes. We can create multiple Azure Linux VMs using a single resource block with `count`.

### Q5. What is the element() function?

It retrieves an element from a list using an index. It also wraps around when the index exceeds the list length.

### Q6. What is the length() function?

It returns the number of elements in a collection or the number of characters in a string.

### Q7. What is a splat expression?

A splat expression retrieves a specified attribute from multiple resource instances.

### Q8. What does `[*]` mean in Terraform?

It selects all instances in a collection and can retrieve an attribute from each one.

### Q9. What is the difference between count.index and splat expression?

`count.index` identifies the current resource instance. A splat expression retrieves attributes from all instances.

### Q10. How can you get all VM names?

```hcl
azurerm_linux_virtual_machine.demo[*].name
```

### Q11. How can you get the first VM name?

```hcl
azurerm_linux_virtual_machine.demo[0].name
```

### Q12. Does count start from zero or one?

Zero.

### Q13. What happens if count is zero?

Terraform creates zero instances of that resource or module.

### Q14. What is the difference between count and for_each?

`count` uses numeric indexes, whereas `for_each` uses map keys or set values to identify instances.

### Q15. Can we use count with modules?

Yes. Terraform supports `count` on module blocks.

### Q16. What happens when we change the order of elements in a list used with count?

The resource instances retain their numeric indexes, so changing list order can cause configuration changes or replacements.

### Q17. Can we use length() with count?

Yes. It is commonly used to create a number of instances equal to the number of elements in a list.

### Q18. What is the difference between element() and normal list indexing?

`element()` wraps around when the index exceeds the list length. Normal list indexing returns an error when the index is out of range.

### Q19. How can we get all Public IP addresses?

```hcl
azurerm_public_ip.demo[*].ip_address
```

### Q20. Which Terraform command verifies the created resource instances?

```bash
terraform state list
```

---

# 73. Quick Revision

| Topic | Meaning |
|---|---|
| `count` | Creates multiple resource instances |
| `count.index` | Current resource instance index |
| `element()` | Retrieves a list element with wraparound |
| `length()` | Returns collection size or string length |
| Splat Expression | Retrieves attributes from all instances |
| `[*]` | Selects all instances |
| `for_each` | Creates resources using stable keys or set values |
| `terraform state list` | Lists resources in Terraform state |
| `terraform apply` | Creates or updates infrastructure |
| `terraform destroy` | Deletes managed infrastructure |

# 74. Practice Checklist

## Terraform count
- [ ] Understand `count`.
- [ ] Understand `count.index`.
- [ ] Create multiple Azure Resource Groups.
- [ ] Create multiple Linux VMs.
- [ ] Understand resource addresses with indexes.

## Terraform Functions
- [ ] Understand `element()`.
- [ ] Understand `length()`.
- [ ] Understand list indexing.
- [ ] Understand wraparound behaviour of `element()`.

## Splat Expressions
- [ ] Understand `[*]`.
- [ ] Retrieve all VM names.
- [ ] Retrieve all VM IDs.
- [ ] Retrieve all Public IP addresses.
- [ ] Retrieve all NIC IDs.

## Practical
- [ ] Create one Resource Group.
- [ ] Create one VNet and subnet.
- [ ] Create two Public IPs.
- [ ] Create two NICs.
- [ ] Associate the NSG with both NICs.
- [ ] Create two Linux VMs using `count`.
- [ ] Install Nginx using Cloud-init.
- [ ] Verify both VMs using SSH.
- [ ] Verify Terraform outputs.
- [ ] Clean up all Azure resources.

---

# 75. Most Important Interview Points

**1. count**

Used to create multiple instances of a resource or module.

**2. count.index**

Identifies each instance using an index starting from zero.

**3. element()**

Retrieves a list element using an index, with wraparound behaviour.

**4. length()**

Returns the number of elements in a collection.

**5. Splat Expression**

Retrieves an attribute from all resource instances.

**6. count vs for_each**

Use `count` for instances identified by position. Prefer `for_each` when resources have stable individual identities.

## Important Example to Remember

```hcl
resource "azurerm_linux_virtual_machine" "demo" {
  count = length(var.vm_names)

  name = element(var.vm_names, count.index)

  # Other VM configuration
}
```

This creates multiple Linux VMs based on the number of names in `var.vm_names`.

To retrieve all VM names:

```hcl
output "vm_names" {
  value = azurerm_linux_virtual_machine.demo[*].name
}
```