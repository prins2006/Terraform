# Section 11: Provision Azure Linux VM using Terraform, file and filebase64 Functions

## Course Topics

1. Step-01: Introduction to Azure Linux VM using Terraform
2. Step-02: Create TF Config for Azure Linux VM
3. Step-03: Review CloudInit file for custom_data and filebase64 function
4. Step-04: Execute TF Commands, Verify and Clean-Up Azure All resources

---

# 51. Step-01: Introduction to Azure Linux VM using Terraform

## 1. What is an Azure Linux Virtual Machine?

An Azure Linux Virtual Machine is a virtual server running a Linux operating system in Microsoft Azure.

You can use it to:

- Host web applications.
- Run Docker containers.
- Deploy backend applications.
- Install Nginx or Apache.
- Run databases.
- Perform DevOps and CI/CD tasks.

For example, you can create an Ubuntu Linux VM and install Nginx on it to host a website.

## 2. Why use Terraform to create an Azure Linux VM?

We can create a VM manually through the Azure Portal or automatically using Terraform.

Using Terraform, we can define all required infrastructure in configuration files.

For example:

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
    v
Public IP
    |
    v
Network Interface
    |
    v
Linux Virtual Machine
```

Terraform creates the infrastructure according to the dependency graph.

## 3. What resources are required to create a Linux VM?

| Azure Resource | Purpose |
|---|---|
| Resource Group | Holds all related resources |
| Virtual Network | Provides private networking |
| Subnet | Provides a network segment |
| Public IP | Allows public connectivity |
| Network Interface | Connects VM to the network |
| Network Security Group | Controls network traffic |
| Linux VM | Provides the virtual server |

For this practical, we will create these resources using Terraform.

## 4. What is an SSH Key?

SSH stands for Secure Shell.

It is used to connect securely to a Linux VM.

Azure Linux VMs commonly use SSH key authentication.

SSH authentication uses two keys:

| Key | Purpose |
|---|---|
| Private Key | Kept securely on your local machine |
| Public Key | Configured on the Azure VM |

Example:

```text
Your Local Machine
       |
       | SSH Connection
       |
       v
Azure Linux VM
       |
       | Checks Public Key
       |
       v
Authentication Successful
```

Example SSH command:

```bash
ssh -i ~/.ssh/id_ed25519 azureuser@PUBLIC_IP
```

Replace `PUBLIC_IP` with the actual VM public IP.

**Important:** Never upload or commit your private SSH key to GitHub.

## 5. What is Cloud-init?

Cloud-init is a tool used to initialize and configure cloud instances when they first boot.

For example, when an Ubuntu VM starts, Cloud-init can automatically:

- Update packages.
- Install Nginx.
- Install Docker.
- Create users.
- Configure services.
- Execute shell commands.

Without Cloud-init, you might need to connect to the VM manually and execute installation commands.

With Cloud-init, you can automate the initial configuration.

## 6. What is custom_data in Terraform?

`custom_data` is an argument of the Azure Linux Virtual Machine resource.

It allows you to provide custom initialization data to the VM.

Example:

```hcl
resource "azurerm_linux_virtual_machine" "demo" {
  name                = "vm-linux-demo"
  resource_group_name = azurerm_resource_group.demo.name
  location            = azurerm_resource_group.demo.location
  size                = "Standard_B1s"

  custom_data = filebase64("${path.module}/cloud-init.yaml")
}
```

Here:

- `custom_data` passes initialization data to the VM.
- `filebase64()` reads the file and encodes its contents in Base64.
- `cloud-init.yaml` contains the initialization configuration.

## 7. What is Base64?

Base64 is an encoding method that converts data into a text representation.

For example:

```text
Hello
```

Its Base64 representation is:

```text
SGVsbG8=
```

Base64 is an encoding method, not encryption.

It does not protect passwords or secrets.

---

# 52. Step-02: Create TF Config for Azure Linux VM

In this practical, we will create an Ubuntu Linux VM using Terraform.

## 1. Create the Project Folder

```bash
mkdir terraform-linux-vm && cd terraform-linux-vm
```

Project structure:

```text
terraform-linux-vm/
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

Explanation:

- `required_version`: Specifies compatible Terraform CLI versions.
- `required_providers`: Declares provider dependencies.
- `azurerm`: Azure provider.
- `~> 4.0`: Allows compatible AzureRM 4.x releases.

## 3. Create provider.tf

```hcl
provider "azurerm" {
  features {}
}
```

This configures the AzureRM provider.

## 4. Create variables.tf

```hcl
variable "resource_group_name" {
  description = "Name of the Resource Group"
  type        = string
  default     = "rg-linux-vm-terraform"
}

variable "location" {
  description = "Azure region"
  type        = string
  default     = "Australia East"
}

variable "vm_name" {
  description = "Linux VM name"
  type        = string
  default     = "vm-linux-demo"
}

variable "admin_username" {
  description = "Linux administrator username"
  type        = string
  default     = "azureuser"
}

variable "admin_source_cidr" {
  description = "Public IP CIDR allowed to access SSH"
  type        = string
}
```

We use variables so that we can easily change configuration values without modifying the main resource definitions.

## 5. Create main.tf

We will create the following resources:

1. Resource Group
2. Virtual Network
3. Subnet
4. Network Security Group
5. NSG rule for SSH
6. Public IP
7. Network Interface
8. Network Interface and NSG association
9. Linux Virtual Machine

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
  name                = "vnet-linux-demo"
  location            = azurerm_resource_group.demo.location
  resource_group_name = azurerm_resource_group.demo.name
  address_space       = ["10.0.0.0/16"]
}
```

### C. Create Subnet

```hcl
resource "azurerm_subnet" "demo_subnet" {
  name                 = "snet-linux-vm"
  resource_group_name  = azurerm_resource_group.demo.name
  virtual_network_name = azurerm_virtual_network.demo_vnet.name
  address_prefixes     = ["10.0.1.0/24"]
}
```

### D. Create Network Security Group

```hcl
resource "azurerm_network_security_group" "demo_nsg" {
  name                = "nsg-linux-vm"
  location            = azurerm_resource_group.demo.location
  resource_group_name = azurerm_resource_group.demo.name
}
```

### E. Create SSH Security Rule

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

Explanation:

- Port `22` is the default SSH port.
- `Inbound` means traffic coming into the VM.
- `Allow` permits matching traffic.
- `var.admin_source_cidr` restricts SSH access to your specified public IP range.

For security, use your public IP with `/32`, rather than allowing SSH from the entire internet.

### F. Create Public IP

```hcl
resource "azurerm_public_ip" "demo_public_ip" {
  name                = "pip-linux-vm"
  location            = azurerm_resource_group.demo.location
  resource_group_name = azurerm_resource_group.demo.name
  allocation_method   = "Static"
  sku                 = "Standard"
}
```

This creates a Standard static Public IP.

### G. Create Network Interface

```hcl
resource "azurerm_network_interface" "demo_nic" {
  name                = "nic-linux-vm"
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

The NIC connects the VM to the subnet and associates the Public IP.

### H. Associate NSG with NIC

```hcl
resource "azurerm_network_interface_security_group_association" "demo" {
  network_interface_id      = azurerm_network_interface.demo_nic.id
  network_security_group_id = azurerm_network_security_group.demo_nsg.id
}
```

This associates the NSG with the NIC.

### I. Create Azure Linux Virtual Machine

```hcl
resource "azurerm_linux_virtual_machine" "demo" {
  name                = var.vm_name
  resource_group_name = azurerm_resource_group.demo.name
  location            = azurerm_resource_group.demo.location
  size                = "Standard_B1s"

  admin_username                  = var.admin_username
  disable_password_authentication = true

  network_interface_ids = [
    azurerm_network_interface.demo_nic.id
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

Explanation:

| Argument | Meaning |
|---|---|
| `name` | VM name |
| `size` | VM hardware size |
| `admin_username` | Linux administrator username |
| `network_interface_ids` | NIC attached to the VM |
| `admin_ssh_key` | Configures SSH public key authentication |
| `os_disk` | Configures the OS disk |
| `source_image_reference` | Specifies the Ubuntu image |
| `custom_data` | Passes Cloud-init configuration |
| `depends_on` | Ensures NIC security association is completed before VM creation |

The `depends_on` here is explicit because the VM references the NIC, but it does not directly reference the NSG association resource.

## 6. Create outputs.tf

```hcl
output "resource_group_name" {
  value = azurerm_resource_group.demo.name
}

output "vm_name" {
  value = azurerm_linux_virtual_machine.demo.name
}

output "public_ip_address" {
  value = azurerm_public_ip.demo_public_ip.ip_address
}

output "private_ip_address" {
  value = azurerm_network_interface.demo_nic.private_ip_address
}

output "ssh_command" {
  value = "ssh -i ~/.ssh/id_ed25519 ${var.admin_username}@${azurerm_public_ip.demo_public_ip.ip_address}"
}
```

---

# 53. Step-03: Review CloudInit File for custom_data and filebase64 Function

This is one of the most important parts of this section.

## 1. What is Cloud-init?

Cloud-init automatically configures a cloud VM during its initial boot.

For example, suppose you create an Ubuntu VM.

You want Nginx to be installed automatically.

Without Cloud-init:

1. Create the VM.
2. Connect using SSH.
3. Update the package list.
4. Install Nginx.
5. Start Nginx.

With Cloud-init:

1. Define the installation commands in a YAML file.
2. Pass the file through Terraform's `custom_data`.
3. Create the VM.
4. Cloud-init executes the initialization configuration during boot.

## 2. Create cloud-init.yaml

Create a file named:

```text
cloud-init.yaml
```

Add:

```yaml
#cloud-config

package_update: true

packages:
  - nginx

runcmd:
  - systemctl enable nginx
  - systemctl start nginx
  - echo "<h1>Hello from Azure Linux VM using Terraform!</h1>" > /var/www/html/index.html
```

Explanation:

| Configuration | Purpose |
|---|---|
| `#cloud-config` | Identifies Cloud-init configuration |
| `package_update` | Updates package information |
| `packages` | Installs the specified packages |
| `nginx` | Web server package |
| `runcmd` | Executes commands during initialization |
| `systemctl enable nginx` | Enables Nginx at startup |
| `systemctl start nginx` | Starts Nginx |

After the VM boots and Cloud-init completes, Nginx should be installed and running.

## 3. What is the Terraform file() Function?

The `file()` function reads the contents of a file and returns them as a string.

Syntax:

```hcl
file("FILE_PATH")
```

Example:

```hcl
locals {
  cloud_init_content = file("${path.module}/cloud-init.yaml")
}
```

Here:

- `file()` reads the file.
- `path.module` represents the directory containing the current module.
- `cloud_init_content` stores the file contents as a string.

You can display the content through an output for testing:

```hcl
output "cloud_init_content" {
  value = local.cloud_init_content
}
```

Do not output files containing secrets.

## 4. What is the Terraform filebase64() Function?

The `filebase64()` function reads a file and returns its contents encoded in Base64.

Syntax:

```hcl
filebase64("FILE_PATH")
```

Example:

```hcl
locals {
  cloud_init_base64 = filebase64("${path.module}/cloud-init.yaml")
}
```

Here:

1. Terraform reads `cloud-init.yaml`.
2. It converts the file contents into Base64.
3. It returns the encoded string.

## 5. Difference Between file() and filebase64()

| file() | filebase64() |
|---|---|
| Reads file contents | Reads file contents |
| Returns a string | Returns a Base64-encoded string |
| Does not encode the content | Encodes the content using Base64 |
| Useful for reading text files | Useful when an argument expects Base64-encoded data |

Example:

```hcl
locals {
  normal_content = file("${path.module}/cloud-init.yaml")
  encoded_content = filebase64("${path.module}/cloud-init.yaml")
}
```

## 6. Why do we use filebase64() with custom_data?

The AzureRM `azurerm_linux_virtual_machine` resource expects `custom_data` to be Base64-encoded.

Therefore, we can write:

```hcl
custom_data = filebase64("${path.module}/cloud-init.yaml")
```

This reads the Cloud-init file and encodes its contents automatically.

We do not need to manually encode the file using another command.

## 7. Understand the Complete Workflow

```text
cloud-init.yaml
      |
      v
Terraform filebase64()
      |
      v
Base64-Encoded Content
      |
      v
custom_data
      |
      v
Azure Linux VM
      |
      v
Cloud-init
      |
      v
Install Nginx
      |
      v
Start Nginx
```

## 8. Important Difference: file() vs filebase64() vs base64encode()

| Function | Purpose |
|---|---|
| `file()` | Reads a file and returns its text contents |
| `filebase64()` | Reads a file and returns Base64-encoded contents |
| `base64encode()` | Encodes a string that you already have |

Example:

```hcl
locals {
  content = file("${path.module}/cloud-init.yaml")

  encoded_content = base64encode(local.content)

  direct_encoded_content = filebase64("${path.module}/cloud-init.yaml")
}
```

Both `encoded_content` and `direct_encoded_content` represent the same file content encoded in Base64.

**Interview point:** Use `filebase64()` when you want to read a file and directly obtain its Base64-encoded content.

## 9. Important Rules for file() and filebase64()

- The file must exist when Terraform evaluates the function.
- The path must be correct.
- `path.module` helps avoid dependence on the current working directory.
- These functions read files that are already available; they do not wait for a Terraform resource to generate a file.
- Base64 is not encryption.
- Do not use these functions to hide passwords or secrets.

## 10. Verify Cloud-init on the Linux VM

After connecting to the VM using SSH, check Cloud-init status:

```bash
cloud-init status --long
```

View Cloud-init logs:

```bash
sudo cat /var/log/cloud-init.log
```

View Cloud-init output:

```bash
sudo cat /var/log/cloud-init-output.log
```

Check Nginx status:

```bash
sudo systemctl status nginx
```

Check whether Nginx is listening:

```bash
sudo ss -tlnp | grep ':80'
```

---

# 54. Step-04: Execute TF Commands, Verify and Clean-Up Azure All Resources

Now we will execute the complete practical.

## 1. Check SSH Key

Check whether your SSH public key exists:

```bash
ls -l ~/.ssh/id_ed25519.pub
```

If the key does not exist, generate one:

```bash
ssh-keygen -t ed25519 -C "terraform-azure-vm"
```

Use the default file path when prompted.

This creates:

```text
~/.ssh/id_ed25519
~/.ssh/id_ed25519.pub
```

Remember:

- `id_ed25519` is your private key.
- `id_ed25519.pub` is your public key.

Never share the private key.

## 2. Find Your Public IP

Find your current public IP using a trusted IP-checking service.

For this practical, set the value in Terraform using a `/32` CIDR.

Example:

```text
203.0.113.10/32
```

This is an example address. Replace it with your actual public IP.

## 3. Create terraform.tfvars

Create:

```text
terraform.tfvars
```

Add:

```hcl
admin_source_cidr = "YOUR_PUBLIC_IP/32"
```

Replace the placeholder with your public IP and `/32`.

Example:

```hcl
admin_source_cidr = "203.0.113.10/32"
```

The example address is for illustration only.

## 4. Azure Login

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

Verify the selected subscription:

```bash
az account show --output table
```

## 5. Initialize Terraform

```bash
terraform init
```

This downloads the AzureRM provider and initializes the working directory.

## 6. Format Configuration

```bash
terraform fmt -recursive
```

This formats all Terraform files in the project.

## 7. Validate Configuration

```bash
terraform validate
```

This checks whether your Terraform configuration is syntactically valid.

## 8. Generate Terraform Plan

```bash
terraform plan
```

Terraform checks the configuration and prepares the proposed infrastructure changes.

Expected summary for a new deployment:

```text
Plan: 9 to add, 0 to change, 0 to destroy.
```

The exact resource count may differ if you modify the configuration.

## 9. Apply Terraform Configuration

```bash
terraform apply
```

Review the plan and enter:

```text
yes
```

Terraform creates the Azure infrastructure.

## 10. Check Terraform Outputs

```bash
terraform output
```

You should see:

- Resource Group name.
- VM name.
- Public IP address.
- Private IP address.
- SSH command.

## 11. Verify the Resource Group

```bash
az group show --name rg-linux-vm-terraform --output table
```

## 12. Verify the Linux VM

```bash
az vm list --resource-group rg-linux-vm-terraform --output table
```

Show detailed VM information:

```bash
az vm show --resource-group rg-linux-vm-terraform --name vm-linux-demo --show-details --output table
```

## 13. Verify the Public IP

```bash
az network public-ip list --resource-group rg-linux-vm-terraform --output table
```

## 14. Connect to the Linux VM

Get the Public IP:

```bash
terraform output -raw public_ip_address
```

Connect:

```bash
ssh -i ~/.ssh/id_ed25519 azureuser@PUBLIC_IP
```

Replace `PUBLIC_IP` with the actual address.

## 15. Verify Nginx

Check service status:

```bash
sudo systemctl status nginx
```

Check the website locally:

```bash
curl http://localhost
```

You should see:

```html
<h1>Hello from Azure Linux VM using Terraform!</h1>
```

You can also open the Public IP in a browser:

```text
http://PUBLIC_IP
```

Important: The current NSG configuration only allows SSH on port 22. To access Nginx from your browser, you must add an inbound NSG rule allowing TCP port 80. Do not open SSH to everyone.

## 16. Clean-Up All Azure Resources

Before deleting resources, inspect the destruction plan:

```bash
terraform plan -destroy
```

Destroy all resources managed by Terraform:

```bash
terraform destroy
```

Enter `yes` after reviewing the plan.

Verify that the Resource Group has been removed:

```bash
az group list --output table
```

The VM, NIC, Public IP, VNet, subnet, NSG, and related resources will be deleted through Terraform.

---

# 55. Complete Project Structure

Your final project should look like this:

```text
terraform-linux-vm/
│
├── versions.tf
├── provider.tf
├── variables.tf
├── main.tf
├── outputs.tf
├── cloud-init.yaml
├── terraform.tfvars
├── terraform.tfstate
└── .terraform.lock.hcl
```

Important Git practices:

Do not commit these files:

```gitignore
.terraform/
*.tfstate
*.tfstate.*
*.tfvars
*.tfplan
```

Commit these files:

```text
versions.tf
provider.tf
variables.tf
main.tf
outputs.tf
cloud-init.yaml
.terraform.lock.hcl
```

Do not commit SSH private keys.

For a team project, use a secure remote backend for Terraform state and a secure method for supplying sensitive variables.

---

# 56. Common Errors and Troubleshooting

## Error 1: SSH public key file not found

Example:

```text
Invalid value for "path" parameter: no file exists
```

Reason:

Terraform cannot find the SSH public key.

Solution:

Check:

```bash
ls -l ~/.ssh/id_ed25519.pub
```

If missing, generate it:

```bash
ssh-keygen -t ed25519 -C "terraform-azure-vm"
```

## Error 2: Cloud-init is not installing Nginx

Reason:

- YAML syntax is incorrect.
- Cloud-init configuration is invalid.
- Package installation failed.
- The VM has no outbound connectivity.

Solution:

Check:

```bash
cloud-init status --long
```

Check logs:

```bash
sudo cat /var/log/cloud-init-output.log
```

Check Nginx:

```bash
sudo systemctl status nginx
```

## Error 3: Cannot connect to the VM using SSH

Possible reasons:

- Incorrect Public IP.
- Incorrect SSH private key.
- Wrong username.
- NSG does not allow port 22.
- Your public IP changed.
- VM is not running.

Check VM status:

```bash
az vm get-instance-view --resource-group rg-linux-vm-terraform --name vm-linux-demo --output table
```

Check NSG rules:

```bash
az network nsg rule list --resource-group rg-linux-vm-terraform --nsg-name nsg-linux-vm --output table
```

## Error 4: SSH connection timed out

Reason:

Your current public IP may not match the source CIDR configured in the NSG.

Solution:

Update `admin_source_cidr` in `terraform.tfvars` and run:

```bash
terraform plan
```

Then:

```bash
terraform apply
```

## Error 5: VM size is unavailable

Reason:

The requested VM size may not be available in the selected Azure region or subscription.

Solution:

Check available VM sizes:

```bash
az vm list-sizes --location australiaeast --output table
```

Select a size that is available and permitted for your subscription.

## Error 6: Public IP is not reachable through HTTP

Reason:

The NSG only permits SSH on port 22.

Solution:

Add an inbound NSG rule for TCP port 80 if you want to access Nginx from a browser.

---

# 57. Real-World Scenarios

## Scenario 1: You want to install Nginx automatically while creating an Azure Linux VM.

Which technology will you use?

Answer: Cloud-init with Terraform `custom_data`.

## Scenario 2: You have a Cloud-init YAML file and need to pass it to Azure Linux VM.

Which Terraform function should you use?

Answer: `filebase64()`.

Example:

```hcl
custom_data = filebase64("${path.module}/cloud-init.yaml")
```

## Scenario 3: You want to read a text file and return its content as a string.

Which function will you use?

Answer: `file()`.

## Scenario 4: You want to encode an existing string into Base64.

Which function will you use?

Answer: `base64encode()`.

## Scenario 5: You want to connect securely to an Azure Linux VM.

Which authentication method can you use?

Answer: SSH key authentication.

## Scenario 6: You want to allow only your public IP to access SSH.

What will you configure?

Answer: An NSG inbound rule allowing TCP port 22 from your public IP using `/32`.

## Scenario 7: You want to install Docker automatically during the VM's first boot.

What can you use?

Answer: Cloud-init with package installation and initialization commands.

## Scenario 8: You update the Cloud-init file after creating the VM.

Will Cloud-init necessarily run all commands again?

Answer: No. Cloud-init normally performs first-boot initialization. Also, changing Azure Linux VM `custom_data` can require VM replacement under the AzureRM provider. Check the Terraform plan before applying.

---

# 58. Interview Questions and Answers

### Q1. What is an Azure Linux VM?

It is a virtual server running a Linux operating system in Azure.

### Q2. What is the purpose of Terraform in Azure VM provisioning?

Terraform automates the creation and management of the VM and its supporting infrastructure.

### Q3. What is Cloud-init?

Cloud-init is a tool used to initialize and configure cloud virtual machines during their first boot.

### Q4. What is custom_data in Terraform?

It is an argument used to provide custom initialization data to an Azure Linux VM.

### Q5. What is the file() function?

It reads the contents of an existing file and returns them as a string.

### Q6. What is the filebase64() function?

It reads a file and returns its contents encoded in Base64.

### Q7. What is the difference between file() and filebase64()?

`file()` returns the original text content, whereas `filebase64()` returns the Base64-encoded content.

### Q8. What is the difference between filebase64() and base64encode()?

`filebase64()` reads and encodes a file. `base64encode()` encodes a string that is already available.

### Q9. Why do we use filebase64() with Azure Linux VM custom_data?

Because the AzureRM Linux VM resource expects Base64-encoded custom data.

### Q10. What is an SSH key?

An SSH key is a cryptographic key used for secure authentication between a client and a remote server.

### Q11. What is the difference between a public key and a private key?

The public key is configured on the server. The private key remains securely on the client machine.

### Q12. What is the purpose of an NSG?

A Network Security Group controls inbound and outbound network traffic using security rules.

### Q13. Which port is used by default for SSH?

TCP port 22.

### Q14. Which port is used by default for HTTP?

TCP port 80.

### Q15. What is the purpose of path.module?

It returns the filesystem path of the module containing the expression.

### Q16. Does Base64 provide encryption?

No. Base64 is an encoding method, not encryption.

### Q17. What happens if the Cloud-init file does not exist?

Terraform cannot read the file, and configuration evaluation fails.

### Q18. Can Cloud-init install Docker or Nginx automatically?

Yes. It can install packages and configure services during VM initialization.

### Q19. What does custom_data do after the VM is created?

Azure provides the custom data to the VM during provisioning. Cloud-init can use it during initialization. It does not automatically rerun all first-boot commands every time Terraform is applied.

### Q20. How do you clean up all Terraform-created Azure resources?

Use:

```bash
terraform destroy
```

---

# 59. Quick Revision

| Topic | Meaning |
|---|---|
| Azure Linux VM | Linux virtual server in Azure |
| SSH | Secure Shell |
| Private Key | Kept on your local machine |
| Public Key | Configured on the VM |
| Cloud-init | First-boot VM initialization |
| `custom_data` | Passes initialization data to VM |
| `file()` | Reads a file as a string |
| `filebase64()` | Reads a file and Base64-encodes it |
| `base64encode()` | Encodes an existing string |
| `path.module` | Current module's directory path |
| NSG | Controls network traffic |
| Port 22 | SSH |
| Port 80 | HTTP |
| `terraform apply` | Creates or updates infrastructure |
| `terraform destroy` | Deletes managed infrastructure |

---

# 60. Practice Checklist

## Azure Linux VM
- [ ] Understand Azure Linux VM.
- [ ] Understand VM networking.
- [ ] Understand NIC and Public IP.
- [ ] Understand SSH authentication.
- [ ] Create an SSH key pair.

## Terraform Configuration
- [ ] Configure AzureRM provider.
- [ ] Create Resource Group.
- [ ] Create VNet and subnet.
- [ ] Create NSG.
- [ ] Create Public IP.
- [ ] Create NIC.
- [ ] Create Linux VM.

## File and Cloud-init Functions
- [ ] Understand Cloud-init.
- [ ] Create `cloud-init.yaml`.
- [ ] Understand `custom_data`.
- [ ] Understand `file()`.
- [ ] Understand `filebase64()`.
- [ ] Understand `base64encode()`.
- [ ] Understand `path.module`.
- [ ] Install Nginx automatically.

## Deployment and Verification
- [ ] Run `terraform init`.
- [ ] Run `terraform fmt`.
- [ ] Run `terraform validate`.
- [ ] Run `terraform plan`.
- [ ] Run `terraform apply`.
- [ ] Connect to VM using SSH.
- [ ] Verify Nginx.
- [ ] Verify Cloud-init logs.
- [ ] Clean up using `terraform destroy`.

---

# 61. Most Important Interview Points

1. **Cloud-init:** Automates Linux VM initialization.
2. **custom_data:** Passes initialization data to the VM.
3. **file():** Reads file contents as a string.
4. **filebase64():** Reads a file and returns Base64-encoded content.
5. **SSH:** Provides secure remote access to Linux VMs.
6. **NSG:** Controls inbound and outbound traffic.
7. **Terraform:** Automates Azure VM and networking resource provisioning.

**Remember this example:**

```hcl
resource "azurerm_linux_virtual_machine" "demo" {
  # Other VM configuration

  custom_data = filebase64("${path.module}/cloud-init.yaml")
}
```

This single line connects Terraform file handling with Azure VM initialization.