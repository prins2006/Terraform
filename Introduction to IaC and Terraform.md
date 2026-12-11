# Step 01: Introduction to IaC and Terraform

**Level:** Beginner to Intermediate  
**Domain:** DevOps & Cloud Engineering  
**Cloud Platform:** Microsoft Azure  
**Tool:** Terraform by HashiCorp

---

# 1. What is Infrastructure as Code (IaC)?

Infrastructure as Code (IaC) is a method of creating, configuring, managing, and deleting infrastructure using code instead of manually performing tasks through a cloud provider's GUI or portal.

In simple words:

Instead of manually creating an Azure Virtual Machine, Virtual Network, Storage Account, or Database through Azure Portal, we write code that tells Azure what infrastructure we need.

## 1.1 Without IaC vs With IaC

### Without IaC (Manual Approach)

Suppose you want to create an Azure environment:

1. Open Azure Portal.
2. Create a Resource Group.
3. Create a Virtual Network.
4. Create a Subnet.
5. Create a Network Security Group.
6. Create a Virtual Machine.
7. Configure networking.
8. Configure other required resources.

You need to repeat these steps whenever you want to create the same environment.

### With IaC (Automated Approach)

You write infrastructure configuration in a file.

Example:

```hcl
resource "azurerm_resource_group" "example" {
  name     = "rg-terraform-demo"
  location = "Australia East"
}
```

Terraform reads this code and creates the Resource Group in Azure.

You don't need to manually perform each step through the portal.

## 1.2 Why Do We Use IaC?

| Benefit | Explanation |
|---|---|
| Automation | Automatically creates infrastructure. |
| Consistency | Creates the same infrastructure every time. |
| Reusability | Reuse code for different environments. |
| Version Control | Track infrastructure changes using Git. |
| Time Saving | Reduces repetitive manual work. |
| Scalability | Manage multiple resources easily. |
| Disaster Recovery | Recreate infrastructure using saved code. |
| Collaboration | Multiple engineers can work on infrastructure code. |

## 1.3 Real-World Scenario

Suppose a company has three environments:

- Development
- Testing
- Production

Each environment needs:

- 1 Virtual Network
- 2 Subnets
- 1 Virtual Machine
- 1 Network Security Group
- 1 Storage Account

Without IaC, engineers must manually create these resources three times.

With IaC, engineers can reuse the same Terraform configuration and change environment-specific values.

---

# 2. What is Terraform?

Terraform is an Infrastructure as Code (IaC) tool developed by HashiCorp.

It allows us to provision, manage, and modify infrastructure using configuration files.

Terraform supports multiple platforms:

- Microsoft Azure
- Amazon Web Services (AWS)
- Google Cloud Platform (GCP)
- Kubernetes
- VMware
- Docker

For example, if you want to create an Azure VM, Terraform can communicate with Azure through the Azure Resource Manager provider.

**Important:** Terraform does not directly create infrastructure by itself. It uses providers and their APIs to communicate with infrastructure platforms.

Official documentation:

https://developer.hashicorp.com/terraform

---

# 3. How Does Terraform Work?

Terraform follows a workflow to manage infrastructure.

The main workflow consists of four commands:

| Command | Purpose |
|---|---|
| `terraform init` | Initializes the Terraform working directory. |
| `terraform plan` | Shows what changes Terraform will make. |
| `terraform apply` | Creates or updates infrastructure. |
| `terraform destroy` | Deletes Terraform-managed infrastructure. |

## Step 1: Write Configuration

Create a file named:

`main.tf`

Write your infrastructure configuration inside it.

## Step 2: Initialize Terraform

```bash
terraform init
```

Terraform downloads the required provider plugins and initializes the working directory.

## Step 3: Check the Execution Plan

```bash
terraform plan
```

Terraform checks the configuration and compares the desired infrastructure with its current state.

It shows which resources will be created, updated, or destroyed.

## Step 4: Apply the Configuration

```bash
terraform apply
```

Terraform asks for confirmation and then performs the planned changes.

## Step 5: Destroy Infrastructure

```bash
terraform destroy
```

Terraform removes the resources managed by that configuration and state.

**Important:** Never run `terraform destroy` on a production environment without understanding its impact and obtaining the required approval.

---

# 4. Terraform Architecture and Important Components

To understand Terraform properly, you need to understand its main components.

## 4.1 Terraform Core

Terraform Core is responsible for:

- Reading Terraform configuration files.
- Understanding the desired infrastructure.
- Comparing desired infrastructure with existing infrastructure.
- Creating an execution plan.
- Managing dependencies between resources.
- Updating Terraform state.

## 4.2 Providers

A provider is a plugin that allows Terraform to communicate with a particular platform or service.

Examples:

| Provider | Purpose |
|---|---|
| `azurerm` | Microsoft Azure |
| `aws` | Amazon Web Services |
| `google` | Google Cloud |
| `kubernetes` | Kubernetes |
| `docker` | Docker |

For Azure, we use the AzureRM provider.

Example:

```hcl
provider "azurerm" {
  features {}
}
```

This tells Terraform to use the Azure Resource Manager provider.

Documentation:

https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs

## 4.3 Resources

A resource represents an infrastructure object that Terraform creates and manages.

Examples:

- Virtual Machine
- Resource Group
- Virtual Network
- Subnet
- Storage Account
- Network Security Group

Example:

```hcl
resource "azurerm_resource_group" "demo" {
  name     = "rg-terraform-demo"
  location = "Australia East"
}
```

Understand the syntax:

```hcl
resource "RESOURCE_TYPE" "LOCAL_NAME" {
  ARGUMENT = VALUE
}
```

In our example:

| Element | Meaning |
|---|---|
| `resource` | Declares a resource. |
| `azurerm_resource_group` | Azure Resource Group resource type. |
| `demo` | Local name used inside Terraform. |
| `name` | Actual Azure Resource Group name. |
| `location` | Azure region. |

Important: `demo` is not the actual Azure resource name. It is a reference name used by Terraform.

## 4.4 Variables

Variables allow us to reuse Terraform code without hardcoding values everywhere.

Without variables:

```hcl
resource "azurerm_resource_group" "demo" {
  name     = "rg-dev"
  location = "Australia East"
}
```

With variables:

```hcl
variable "resource_group_name" {
  type    = string
  default = "rg-dev"
}

variable "location" {
  type    = string
  default = "Australia East"
}

resource "azurerm_resource_group" "demo" {
  name     = var.resource_group_name
  location = var.location
}
```

Here:

- `variable` declares a variable.
- `var.resource_group_name` accesses its value.
- `default` defines the default value.
- `type` specifies the data type.

### Common Variable Types

| Type | Example |
|---|---|
| string | `"Australia East"` |
| number | `2` |
| bool | `true` |
| list | `["dev", "test", "prod"]` |
| map | `{ environment = "dev" }` |
| object | Structured collection of values |

## 4.5 Outputs

Outputs display useful information after Terraform creates infrastructure.

Example:

```hcl
output "resource_group_name" {
  value = azurerm_resource_group.demo.name
}
```

After applying the configuration, Terraform displays the Resource Group name.

You can also retrieve it using:

```bash
terraform output
```

## 4.6 Data Sources

A data source allows Terraform to read information about an existing resource without creating that resource.

Example:

Suppose a Resource Group already exists in Azure, and you want to retrieve its details.

```hcl
data "azurerm_resource_group" "existing" {
  name = "rg-existing"
}
```

You can then access its location:

```hcl
output "existing_location" {
  value = data.azurerm_resource_group.existing.location
}
```

**Difference:**

- Resource: Creates and manages infrastructure.
- Data source: Reads existing infrastructure information.

## 4.7 Terraform State

Terraform State is a file that stores information about infrastructure managed by Terraform.

The default local state file is:

`terraform.tfstate`

It maintains information such as:

- Resource IDs.
- Resource attributes.
- Relationships between resources.
- Mapping between Terraform configuration and real infrastructure.

### Example Scenario

You create a Virtual Machine using Terraform.

Terraform creates the VM in Azure and records its information in the state file.

Next time you execute `terraform plan`, Terraform uses this state information and checks Azure to determine whether changes are required.

Without state management, Terraform would have difficulty tracking which real resources correspond to the configuration.

### Types of Terraform State

| Type | Explanation |
|---|---|
| Local State | State is stored on your local machine. |
| Remote State | State is stored in a centralized remote backend. |

For production environments, teams commonly use Azure Storage Account as a remote backend.

Why?

- Centralized state management.
- Team collaboration.
- State locking to prevent conflicting operations.
- Better access control and backup options.

Example backend configuration:

```hcl
terraform {
  backend "azurerm" {
    resource_group_name  = "rg-terraform-state"
    storage_account_name = "tfstateexample123"
    container_name       = "tfstate"
    key                  = "dev.terraform.tfstate"
  }
}
```

The Storage Account and container must exist before Terraform can initialize this backend.

**Security warning:** State files can contain sensitive values. Never commit state files or secrets to a public GitHub repository. Use access controls and secure remote storage.

## 4.8 Modules

Modules allow us to organize and reuse Terraform configurations.

Suppose you need to create 10 Virtual Machines with similar configurations.

Instead of writing the same code 10 times, you can create one reusable VM module and call it with different parameters.

Example structure:

```text
terraform-project/
│
├── main.tf
├── variables.tf
├── outputs.tf
│
└── modules/
    └── virtual-machine/
        ├── main.tf
        ├── variables.tf
        └── outputs.tf
```

We will cover modules in a separate advanced topic.

---

# 5. Terraform Installation and Prerequisites

Since we are working with Azure and Ubuntu/Linux, we can use Terraform through the Linux terminal.

## Prerequisites

Before starting:

1. Ubuntu/Linux or Windows machine.
2. Internet connection.
3. Azure subscription.
4. Azure CLI.
5. Terraform CLI.
6. VS Code (recommended).
7. Basic understanding of Azure resources.

## Step 1: Check Azure CLI

```bash
az version
```

If Azure CLI is installed, it displays the installed version.

## Step 2: Install Terraform on Ubuntu

Use the official HashiCorp installation instructions:

https://developer.hashicorp.com/terraform/install

For Ubuntu, install Terraform through HashiCorp's official APT repository:

```bash
sudo apt-get update
```

```bash
sudo apt-get install -y gnupg software-properties-common curl
```

```bash
wget -O- https://apt.releases.hashicorp.com/gpg | gpg --dearmor | sudo tee /usr/share/keyrings/hashicorp-archive-keyring.gpg > /dev/null
```

```bash
echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(. /etc/os-release && echo $VERSION_CODENAME) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
```

```bash
sudo apt-get update
```

```bash
sudo apt-get install terraform
```

## Step 3: Verify Terraform Installation

```bash
terraform version
```

Expected output will look similar to:

```text
Terraform vX.Y.Z
on linux_amd64
```

The exact version depends on the version installed.

## Step 4: Login to Azure

```bash
az login
```

If you have multiple subscriptions, check them:

```bash
az account list --output table
```

Set the correct subscription:

```bash
az account set --subscription "Azure subscription 1"
```

Verify the active subscription:

```bash
az account show --output table
```

Terraform's AzureRM provider can use the authenticated Azure CLI session for local development.

For production automation, use an appropriately configured managed identity or service principal with least-privilege permissions.

---

# 6. Hands-on Practical: Create an Azure Resource Group Using Terraform

**Practical Lab 01**

## Objective

Create an Azure Resource Group using Terraform instead of the Azure Portal.

### Step 1: Create a Project Directory

```bash
mkdir terraform-practical
```

Navigate inside:

```bash
cd terraform-practical
```

### Step 2: Create the Terraform Configuration File

```bash
touch main.tf
```

Open it using VS Code:

```bash
code main.tf
```

If you don't have VS Code configured, use:

```bash
nano main.tf
```

### Step 3: Write Terraform Code

Add the following configuration:

```hcl
terraform {
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 4.0"
    }
  }
}

provider "azurerm" {
  features {}
}

resource "azurerm_resource_group" "demo" {
  name     = "rg-terraform-demo"
  location = "Australia East"
}

output "resource_group_name" {
  value = azurerm_resource_group.demo.name
}

output "resource_group_location" {
  value = azurerm_resource_group.demo.location
}
```

### Understanding This Configuration

1. `terraform`: Defines Terraform configuration and provider requirements.
2. `required_providers`: Specifies which provider Terraform needs.
3. `source`: Identifies the official AzureRM provider.
4. `version`: Specifies the allowed provider version range.
5. `provider`: Configures Azure connectivity.
6. `resource`: Defines the Azure Resource Group.
7. `output`: Displays the created resource information.

### Step 4: Initialize Terraform

```bash
terraform init
```

Expected result:

```text
Initializing provider plugins...
Installing hashicorp/azurerm...
Terraform has been successfully initialized!
```

Terraform downloads the AzureRM provider plugin and prepares the working directory.

### Step 5: Format the Configuration

```bash
terraform fmt
```

This automatically formats Terraform configuration files.

### Step 6: Validate the Configuration

```bash
terraform validate
```

Expected result:

```text
Success! The configuration is valid.
```

This checks the Terraform configuration for syntax and structural errors.

### Step 7: Generate an Execution Plan

```bash
terraform plan
```

Expected result:

```text
Plan: 1 to add, 0 to change, 0 to destroy.
```

Terraform is telling you that it intends to create one resource.

**Important:** `terraform plan` does not create the Resource Group. It only previews the changes.

### Step 8: Apply the Configuration

```bash
terraform apply
```

Terraform displays the execution plan and asks for confirmation.

Type:

```text
yes
```

Expected result:

```text
Apply complete! Resources: 1 added, 0 changed, 0 destroyed.
```

Your Azure Resource Group is now created.

### Step 9: Verify from Azure CLI

```bash
az group show --name rg-terraform-demo --output table
```

You should see the Resource Group and its location.

You can also check it through Azure Portal:

1. Open Azure Portal.
2. Search for Resource Groups.
3. Find `rg-terraform-demo`.
4. Open the resource.

### Step 10: Check Terraform Outputs

```bash
terraform output
```

Expected result:

```text
resource_group_location = "Australia East"
resource_group_name     = "rg-terraform-demo"
```

### Step 11: Destroy the Resource

For this learning lab, after verifying the Resource Group, remove it:

```bash
terraform destroy
```

Type `yes` when prompted.

Expected result:

```text
Destroy complete! Resources: 1 destroyed.
```

**Note:** Destroying this Resource Group also deletes all resources inside it. This is a disposable lab, so verify that it contains nothing important before running the command.

---

# 7. Terraform File Structure

As Terraform projects become larger, we divide the configuration into multiple files.

Example:

```text
terraform-project/
│
├── main.tf
├── provider.tf
├── variables.tf
├── outputs.tf
├── terraform.tfvars
├── versions.tf
├── .gitignore
│
├── modules/
│   ├── networking/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   │
│   └── virtual-machine/
│       ├── main.tf
│       ├── variables.tf
│       └── outputs.tf
│
└── README.md
```

| File | Responsibility |
|---|---|
| `main.tf` | Main infrastructure resources. |
| `provider.tf` | Provider configuration. |
| `variables.tf` | Input variable declarations. |
| `outputs.tf` | Output values. |
| `terraform.tfvars` | Variable values. |
| `versions.tf` | Terraform and provider version constraints. |
| `.gitignore` | Files that Git should ignore. |
| `README.md` | Project documentation. |

Important: Terraform automatically loads `.tf` files in the current working directory. Separating them is an organizational practice, not a requirement.

---

# 8. How Does Terraform Know Which Resource to Create First?

This is called **Dependency Management**.

Suppose you want to create:

1. Resource Group
2. Virtual Network
3. Subnet
4. Virtual Machine

A Virtual Network needs a Resource Group.

A Subnet needs a Virtual Network.

A Virtual Machine needs a Subnet and other dependencies.

Terraform identifies these dependencies through resource references and builds a dependency graph.

Example:

```hcl
resource "azurerm_resource_group" "demo" {
  name     = "rg-network-demo"
  location = "Australia East"
}

resource "azurerm_virtual_network" "demo" {
  name                = "vnet-demo"
  location            = azurerm_resource_group.demo.location
  resource_group_name = azurerm_resource_group.demo.name
  address_space       = ["10.0.0.0/16"]
}
```

Notice this reference:

```hcl
azurerm_resource_group.demo.location
```

Terraform understands that the Virtual Network depends on the Resource Group.

Therefore, Terraform creates the Resource Group first.

This is called an **Implicit Dependency**.

You can also create an explicit dependency using:

```hcl
depends_on = [azurerm_resource_group.demo]
```

Use `depends_on` only when Terraform cannot infer a dependency from resource references.

---

# 9. Terraform vs Other Infrastructure as Code Tools

There are multiple IaC tools available.

| Tool | Main Purpose |
|---|---|
| Terraform | Multi-cloud infrastructure provisioning. |
| ARM Templates | Azure infrastructure deployment. |
| Bicep | Simplified Azure-native infrastructure deployment. |
| AWS CloudFormation | AWS infrastructure deployment. |
| Pulumi | Infrastructure using general-purpose programming languages. |
| Ansible | Configuration management and automation, also capable of provisioning infrastructure. |

## 9.1 Terraform vs ARM Templates

| Terraform | ARM Templates |
|---|---|
| Uses HCL language. | Uses JSON. |
| Supports multiple providers. | Azure-specific. |
| Uses Terraform state. | Uses Azure Resource Manager deployment management. |
| Supports reusable modules. | Supports linked and nested templates. |
| Uses Terraform CLI. | Uses Azure deployment mechanisms. |

## 9.2 Terraform vs Ansible

| Terraform | Ansible |
|---|---|
| Mainly infrastructure provisioning. | Mainly configuration management and automation. |
| Declarative approach. | Primarily procedural task execution. |
| Maintains state. | Does not use Terraform-style infrastructure state. |
| Creates VMs, networks, storage, etc. | Installs packages, configures services, deploys applications, etc. |

### Real-World Example

Suppose a company wants to deploy a web application.

- Terraform: Creates Azure VM, VNet, NSG and other infrastructure.
- Ansible: Installs Nginx, configures Linux, installs dependencies and deploys the application.

Both tools can work together in a DevOps pipeline.

---

# 10. Important Terraform Concepts for DevOps Engineers

## 10.1 Declarative vs Imperative

Terraform primarily uses a declarative approach.

### Declarative Approach

You tell Terraform what you want.

Example:

"I want one Azure Virtual Machine with 2 CPUs and 8 GB RAM."

Terraform determines how to create it.

### Imperative Approach

You specify the exact steps to perform.

Example:

1. Create a Resource Group.
2. Create a VNet.
3. Create a Subnet.
4. Create a VM.
5. Configure networking.

| Declarative | Imperative |
|---|---|
| Defines desired state. | Defines execution steps. |
| Terraform uses this approach. | Shell scripts commonly use this approach. |
| Terraform determines the required operations. | Engineer specifies the operations. |

## 10.2 Idempotency

Idempotency means executing the same configuration multiple times should not repeatedly create duplicate resources.

Example:

You create one Resource Group using Terraform.

First execution:

```text
Plan: 1 to add, 0 to change, 0 to destroy.
```

Second execution, without configuration or infrastructure changes:

```text
No changes. Your infrastructure matches the configuration.
```

This is an important feature of infrastructure automation.

## 10.3 Infrastructure Drift

Drift happens when someone manually changes infrastructure outside Terraform.

Example:

1. Terraform creates an Azure Virtual Machine.
2. An engineer manually changes its configuration through Azure Portal.
3. The actual infrastructure no longer matches Terraform configuration.
4. Terraform detects the difference during a subsequent plan.

This difference is called configuration drift.

## 10.4 Terraform Lifecycle

Terraform has lifecycle settings that control resource management.

Example:

```hcl
lifecycle {
  prevent_destroy = true
}
```

This prevents Terraform from destroying the resource through normal Terraform operations while this lifecycle rule is active.

Other important lifecycle arguments:

- `create_before_destroy`
- `prevent_destroy`
- `ignore_changes`

These are useful when managing production infrastructure.

---

# 11. Advantages and Disadvantages of Terraform

## Advantages

1. Multi-cloud support.
2. Infrastructure automation.
3. Reusable configuration through modules.
4. Version control integration.
5. Consistent infrastructure deployment.
6. Infrastructure changes can be reviewed before execution.
7. Supports CI/CD pipelines.
8. Reduces manual configuration mistakes.

## Disadvantages

1. Requires knowledge of HCL.
2. State management needs careful handling.
3. Incorrect configuration can destroy important infrastructure.
4. Provider compatibility and version changes can cause issues.
5. Secrets in configuration or state can create security risks.
6. Complex projects require proper module and dependency management.
7. Manual changes to infrastructure can introduce drift.

---

# 12. How Terraform Is Used in a Real DevOps Project

Consider a company deploying a web application on Microsoft Azure.

The workflow:

1. Developer pushes application code to GitHub.
2. DevOps engineer maintains Terraform infrastructure code.
3. Terraform initializes the project.
4. Terraform generates an execution plan.
5. Team reviews the plan.
6. Terraform creates Azure infrastructure.
7. CI/CD pipeline deploys the application.
8. Monitoring tools monitor the application and infrastructure.

Example infrastructure:

```text
Azure Environment
│
├── Resource Group
│
├── Virtual Network
│   ├── App Subnet
│   └── Database Subnet
│
├── Network Security Group
│
├── App Service
│
├── PostgreSQL Database
│
└── Storage Account
```

Instead of manually creating all these resources, Terraform can manage the infrastructure through reusable code.

You can also integrate Terraform with:

- GitHub Actions
- Azure DevOps Pipelines
- Jenkins
- GitLab CI/CD

---

# 13. Terraform Best Practices

These are important when working on real projects.

| Best Practice | Reason |
|---|---|
| Use remote state | Centralized state management. |
| Use modules | Reuse infrastructure code. |
| Use variables | Avoid hardcoding values. |
| Use Git | Track configuration changes. |
| Use provider version constraints | Maintain consistent provider versions. |
| Review Terraform plan | Prevent unexpected changes. |
| Protect state files | Avoid exposing sensitive information. |
| Use least privilege | Restrict infrastructure permissions. |
| Use separate environments | Separate Dev, QA and Production. |
| Enable state locking | Avoid conflicting state operations. |

### Important Files to Avoid Committing to Git

```gitignore
.terraform/
*.tfstate
*.tfstate.*
*.tfvars
*.tfplan
```

Keep `terraform.lock.hcl` in Git because it records the selected provider versions and checksums.

If you need to share variable examples, use `terraform.tfvars.example` with placeholder values instead of real secrets.

---

# 14. Interview Questions and Answers

## Q1. What is Infrastructure as Code?

**Answer:** Infrastructure as Code is a method of managing and provisioning infrastructure using configuration files instead of manually creating resources through a GUI.

## Q2. What is Terraform?

**Answer:** Terraform is an Infrastructure as Code tool developed by HashiCorp. It allows us to provision and manage infrastructure across multiple cloud providers using declarative configuration files.

## Q3. Is Terraform a programming language?

**Answer:** No. Terraform is an IaC tool that uses HashiCorp Configuration Language (HCL) to define infrastructure.

## Q4. What is a Terraform provider?

**Answer:** A provider is a plugin that allows Terraform to communicate with external platforms such as Azure, AWS and GCP.

## Q5. What is Terraform state?

**Answer:** Terraform state is a file that maintains information about infrastructure managed by Terraform. It helps Terraform map configuration resources to actual infrastructure.

## Q6. What is the difference between `terraform plan` and `terraform apply`?

**Answer:**

- `terraform plan` previews the infrastructure changes.
- `terraform apply` executes the changes and creates or updates the infrastructure.

## Q7. What happens when you execute Terraform apply twice?

**Answer:** If the configuration and actual infrastructure have not changed, Terraform generally reports no changes and does not recreate the resources.

## Q8. What is Terraform drift?

**Answer:** Drift occurs when actual infrastructure changes outside Terraform, causing a difference between the declared configuration and the real infrastructure.

## Q9. What is a Terraform module?

**Answer:** A module is a reusable collection of Terraform configuration files that helps organize and reuse infrastructure code.

## Q10. Can Terraform manage existing Azure resources?

**Answer:** Yes. We can import existing infrastructure into Terraform management using Terraform import workflows.

## Q11. What happens if the Terraform state file is deleted?

**Answer:** Terraform loses its local mapping between configuration and managed resources. It may propose creating resources again or encounter conflicts. Existing cloud resources are not automatically deleted just because the state file is removed.

## Q12. Why do we use remote state?

**Answer:** Remote state allows teams to share infrastructure state centrally and can provide state locking, access control and better collaboration.

---

# 15. Practical Scenarios

## Scenario 1: Creating Infrastructure for Multiple Environments

A company wants the same infrastructure for Dev, QA and Production.

**Question:** How will you approach it?

**Answer:** I will create reusable Terraform configurations using variables and modules. I will provide different environment-specific values and manage the environments separately.

## Scenario 2: Someone Manually Deletes a Virtual Machine from Azure Portal

**Question:** What will you do?

**Answer:** I will execute `terraform plan` to identify the difference between the actual infrastructure and Terraform configuration. Then I will review the proposed changes and apply the appropriate remediation.

## Scenario 3: Two Engineers Are Executing Terraform Apply Simultaneously

**Question:** What is the potential issue?

**Answer:** They might attempt conflicting infrastructure changes or state updates. I will use a remote backend that supports state locking to prevent concurrent state operations.

## Scenario 4: You Want to Create 20 Virtual Machines with Similar Configurations

**Question:** How will you do it?

**Answer:** I will create a reusable VM module and use `count` or `for_each` to provision multiple instances.

---

# 16. Practice Tasks

Complete these tasks to check your understanding.

- [ ] Explain IaC with a real-world example.
- [ ] Explain Terraform architecture and its components.
- [ ] Install Terraform on Ubuntu and verify its version.
- [ ] Authenticate Terraform using Azure CLI.
- [ ] Create an Azure Resource Group using Terraform.
- [ ] Understand provider, resource, variable and output blocks.
- [ ] Execute init, fmt, validate, plan and apply.
- [ ] Verify the Resource Group through Azure CLI.
- [ ] Understand Terraform state and remote backend.
- [ ] Destroy the lab resources safely.

---

# 17. Quick Revision

| Topic | Remember |
|---|---|
| IaC | Infrastructure managed through code. |
| Terraform | HashiCorp IaC tool. |
| HCL | Terraform configuration language. |
| Provider | Connects Terraform to cloud platforms. |
| Resource | Infrastructure object managed by Terraform. |
| Variable | Reusable input value. |
| Output | Displays useful resource information. |
| Data Source | Reads existing infrastructure. |
| Module | Reusable Terraform configuration. |
| State | Tracks managed infrastructure. |
| Drift | Difference between actual and desired infrastructure. |
| Remote Backend | Centralized state storage. |

## The Most Important Terraform Workflow

```text
1. Write Terraform configuration
              |
              v
2. terraform init
              |
              v
3. terraform fmt
              |
              v
4. terraform validate
              |
              v
5. terraform plan
              |
              v
6. terraform apply
              |
              v
7. terraform destroy (when required)
```

---

# 18. Official Learning Resources

1. Terraform Documentation:
   https://developer.hashicorp.com/terraform

2. Terraform Core Workflow:
   https://developer.hashicorp.com/terraform/intro/core-workflow

3. Terraform Resources:
   https://developer.hashicorp.com/terraform/language/resources

4. Terraform Init:
   https://developer.hashicorp.com/terraform/cli/commands/init

5. Terraform Plan:
   https://developer.hashicorp.com/terraform/cli/commands/plan

6. AzureRM Provider:
   https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs

7. Terraform Installation:
   https://developer.hashicorp.com/terraform/install

---

# Step 01 - Final Learning Outcome

After completing this topic, you should understand:

- What Infrastructure as Code is.
- Why companies use IaC.
- What Terraform is and how it works.
- Terraform architecture and its components.
- Providers, resources, variables, outputs and data sources.
- Terraform state and remote backend.
- Terraform modules and dependency management.
- Terraform installation on Ubuntu.
- Azure authentication.
- Creating an Azure Resource Group using Terraform.
- Important Terraform commands.
- Terraform best practices.
- Common DevOps interview questions and scenarios.

**Next Step:** Step 02 - Terraform HCL Syntax, Blocks, Arguments, Attributes, Expressions and Hands-on Azure Configuration.

Build on the Resource Group practical and start writing more advanced Terraform configurations.