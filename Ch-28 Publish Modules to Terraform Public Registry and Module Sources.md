

# Terraform Sections 31–32: Publish Modules to Terraform Public Registry and Module Sources

## Section 31: Terraform Modules – Publish to Terraform Public Registry

### 1. Introduction to Terraform Public Registry

The **Terraform Public Registry** is an online repository where developers can publish and share reusable Terraform modules and providers.

Instead of writing the same Terraform configuration repeatedly, we can create a module once, publish it to the registry, and reuse it in multiple Terraform projects.

**Example:**

Suppose we create a Terraform module that provisions an Azure Virtual Network with:
- Virtual Network
- Subnets
- Address spaces
- Network configuration

We can publish this module to the Terraform Public Registry. Other developers can then use it in their projects.

**Official website:** https://registry.terraform.io/

### 2. Benefits of Terraform Public Registry

1. **Reusability:** Reuse the same Terraform module across multiple projects.
2. **Version management:** Publish multiple versions of a module.
3. **Collaboration:** Share modules with other developers.
4. **Standardization:** Maintain consistent infrastructure configurations.
5. **Easy integration:** Reference a module directly using its registry address.

### 3. Terraform Module Repository Structure

A module repository should have a clear structure.

Example:

```text
terraform-azurerm-network/
│
├── main.tf
├── variables.tf
├── outputs.tf
├── README.md
├── LICENSE
└── examples/
    └── basic/
        ├── main.tf
        └── variables.tf
```

**File explanations:**

| File | Purpose |
|---|---|
| `main.tf` | Defines Azure resources |
| `variables.tf` | Defines module input variables |
| `outputs.tf` | Defines module output values |
| `README.md` | Documents module usage |
| `LICENSE` | Defines usage and distribution permissions |
| `examples/` | Contains example configurations |

### 4. Create a GitHub Repository for a Terraform Module

For a module published through the Terraform Public Registry, follow the standard repository naming convention:

```text
terraform-<PROVIDER>-<NAME>
```

Example:

```text
terraform-azurerm-network
```

Where:

- `terraform` identifies it as a Terraform module.
- `azurerm` identifies the Azure provider.
- `network` identifies the module's purpose.

Create a GitHub repository with this name.

**Important:** The repository should be public if you want to publish it through the public registry.

### 5. Create Terraform Module Configuration

**main.tf**

```hcl
terraform {
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = ">= 4.0"
    }
  }
}

provider "azurerm" {
  features {}
}

resource "azurerm_resource_group" "rg" {
  name     = var.resource_group_name
  location = var.location
}

resource "azurerm_virtual_network" "vnet" {
  name                = var.vnet_name
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name
  address_space       = var.address_space
}
```

**variables.tf**

```hcl
variable "resource_group_name" {
  description = "Name of the Azure Resource Group"
  type        = string
}

variable "location" {
  description = "Azure region"
  type        = string
  default     = "Australia East"
}

variable "vnet_name" {
  description = "Name of the Virtual Network"
  type        = string
}

variable "address_space" {
  description = "Address space of the Virtual Network"
  type        = list(string)
}
```

**outputs.tf**

```hcl
output "resource_group_name" {
  description = "Created Resource Group name"
  value       = azurerm_resource_group.rg.name
}

output "virtual_network_name" {
  description = "Created Virtual Network name"
  value       = azurerm_virtual_network.vnet.name
}

output "virtual_network_id" {
  description = "Created Virtual Network ID"
  value       = azurerm_virtual_network.vnet.id
}
```

### 6. Initialize and Test the Module

Run these commands inside the module repository:

```bash
terraform init
```

Validate the configuration:

```bash
terraform validate
```

Review the execution plan:

```bash
terraform plan
```

Apply the configuration:

```bash
terraform apply
```

After successful testing, clean up resources when they are no longer required:

```bash
terraform destroy
```

### 7. Push Terraform Module Files to GitHub

Initialize Git:

```bash
git init
```

Add the GitHub repository as a remote:

```bash
git remote add origin https://github.com/<USERNAME>/terraform-azurerm-network.git
```

Add files:

```bash
git add .
```

Commit the files:

```bash
git commit -m "Initial Terraform Azure Network Module"
```

Rename the branch:

```bash
git branch -M main
```

Push the code:

```bash
git push -u origin main
```

### 8. Publish the Module to Terraform Public Registry

Follow these steps:

1. Open https://registry.terraform.io/.
2. Sign in using GitHub.
3. Authorize Terraform Registry to access the required GitHub repository.
4. Select **Publish** and choose the module publishing option.
5. Select the GitHub repository containing your Terraform module.
6. Review the repository and module details.
7. Publish the module.

**Important:** Publishing requirements include a correctly named repository, a supported provider name, and a Git tag representing the module version.

### 9. Understand Terraform Module Versioning

Terraform modules should use semantic versioning.

Example:

```text
v1.0.0
v1.1.0
v1.2.0
v2.0.0
```

Semantic versioning follows:

```text
MAJOR.MINOR.PATCH
```

| Version | Meaning |
|---|---|
| MAJOR | Breaking changes |
| MINOR | New backward-compatible features |
| PATCH | Backward-compatible bug fixes |

Create and push a version tag:

```bash
git tag v1.0.0
```

```bash
git push origin v1.0.0
```

After pushing a supported version tag, the registry can make that version available.

**Note:** A Git tag is not the same as publishing a module. The repository must also be connected and published through the registry.

### 10. Create a Root Module That Uses the Published Module

Once the module is published, another Terraform project can reference it.

**main.tf**

```hcl
module "network" {
  source  = "<NAMESPACE>/network/azurerm"
  version = "1.0.0"

  resource_group_name = "rg-module-demo"
  location            = "Australia East"
  vnet_name           = "vnet-module-demo"
  address_space       = ["10.0.0.0/16"]
}
```

Replace `<NAMESPACE>` with your Terraform Registry namespace.

Initialize:

```bash
terraform init
```

Review:

```bash
terraform plan
```

Apply:

```bash
terraform apply
```

Terraform downloads the published module and uses its resources to build the infrastructure.

### 11. Understand Module Management in Public Registry

When a module is published, you can manage its versions and documentation.

Common activities:

- Publish new module versions.
- Review module documentation.
- Maintain backward compatibility.
- Update the GitHub repository.
- Test new module versions.
- Deprecate older versions when appropriate.

To use a new version, update the version constraint in your root configuration and run:

```bash
terraform init -upgrade
```

This asks Terraform to look for newer versions that satisfy the version constraint.

---

## Section 32: Terraform Module Sources – Multiple Options

### 1. Introduction to Terraform Module Sources

A module source tells Terraform where to find the module configuration.

Terraform supports different module sources, including:

1. Local filesystem.
2. Terraform Public Registry.
3. GitHub repository.
4. Git repository using HTTPS.
5. Git repository using SSH.
6. Git repository with a specific branch, tag, or commit.
7. Remote package or archive sources supported by Terraform's module source mechanism.

**Example:**

```hcl
module "network" {
  source = "./modules/network"
}
```

Here, Terraform loads the module from a local directory.

### 2. Local Module Source

A local module is stored inside your project or on the local filesystem.

Example directory structure:

```text
terraform-project/
│
├── main.tf
│
└── modules/
    └── network/
        ├── main.tf
        ├── variables.tf
        └── outputs.tf
```

Reference the module:

```hcl
module "network" {
  source = "./modules/network"
}
```

**Other local path examples:**

```hcl
source = "../modules/network"
```

```hcl
source = "../../shared/network"
```

**Advantages:**

- Easy to develop and test.
- No GitHub repository is required.
- Useful for small projects.

**Disadvantages:**

- Not automatically shared with other developers.
- Module changes are not independently versioned.
- The module directory must be available locally.

### 3. Terraform Public Registry Module Source

When a module is published in the Terraform Public Registry, reference it using its namespace, module name, and provider.

Syntax:

```hcl
module "network" {
  source  = "<NAMESPACE>/<MODULE_NAME>/<PROVIDER>"
  version = "1.0.0"
}
```

Example:

```hcl
module "network" {
  source  = "Azure/network/azurerm"
  version = "1.0.0"
}
```

The example illustrates the source format; verify that the module and version exist in the registry before using them.

**Advantages:**

- Simple module references.
- Version management.
- Publicly reusable modules.
- Registry documentation and metadata.

### 4. GitHub HTTPS Module Source

Terraform can download a module directly from a GitHub repository.

Example:

```hcl
module "network" {
  source = "git::https://github.com/<USERNAME>/terraform-azurerm-network.git"
}
```

Terraform downloads the repository during module initialization.

### 5. GitHub Module Source with a Branch

You can specify a Git branch using the `ref` query parameter.

Example:

```hcl
module "network" {
  source = "git::https://github.com/<USERNAME>/terraform-azurerm-network.git?ref=develop"
}
```

Here, `develop` is the Git branch.

**Use case:** You want to test changes from a development branch before using a stable release.

### 6. GitHub Module Source with a Version Tag

Instead of using a branch, you can reference a specific Git tag.

Example:

```hcl
module "network" {
  source = "git::https://github.com/<USERNAME>/terraform-azurerm-network.git?ref=v1.0.0"
}
```

**Benefits:**

- More predictable deployments.
- Easier rollback.
- Consistent module versions across environments.

For production, prefer a version tag or commit over a branch that can change over time.

### 7. GitHub Module Source with SSH

Terraform also supports SSH-based Git access.

Example:

```hcl
module "network" {
  source = "git::ssh://git@github.com/<USERNAME>/terraform-azurerm-network.git"
}
```

This is useful for private Git repositories when SSH authentication is configured.

**Prerequisites:**

- SSH key generated.
- Public key added to GitHub.
- SSH authentication tested.
- Terraform execution environment has access to the private repository.

### 8. Reference a Subdirectory Inside a Git Repository

Sometimes a repository contains multiple Terraform modules.

Example:

```text
terraform-modules/
│
├── network/
│   ├── main.tf
│   ├── variables.tf
│   └── outputs.tf
│
├── storage/
│   ├── main.tf
│   ├── variables.tf
│   └── outputs.tf
│
└── database/
    ├── main.tf
    ├── variables.tf
    └── outputs.tf
```

To reference only the network module:

```hcl
module "network" {
  source = "git::https://github.com/<USERNAME>/terraform-modules.git//network?ref=v1.0.0"
}
```

To reference the storage module:

```hcl
module "storage" {
  source = "git::https://github.com/<USERNAME>/terraform-modules.git//storage?ref=v1.0.0"
}
```

**Important syntax:**

```text
repository.git//subdirectory?ref=version
```

The double slash `//` identifies the module directory inside the repository.

### 9. Other Supported Module Source Types

Terraform also supports remote module packages and archives through its module source system.

Examples include:

- Git repositories.
- Mercurial repositories.
- HTTP URLs pointing to supported archives.
- S3-based sources.
- GCS-based sources.

The exact source address and authentication requirements depend on the source type.

For Azure-hosted module archives, you can use a supported HTTPS archive URL, provided the archive is accessible and follows Terraform's expected package structure.

### 10. Initialize and Download Module Sources

Whenever you add or change a module source, run:

```bash
terraform init
```

Terraform initializes the working directory and downloads required modules.

To update downloaded modules where permitted by their source/version constraints:

```bash
terraform get -update
```

To upgrade registry modules within their configured version constraints and update other eligible dependencies:

```bash
terraform init -upgrade
```

**Important difference:**

| Command | Purpose |
|---|---|
| `terraform init` | Initializes providers and downloads required modules |
| `terraform get` | Downloads and updates modules |
| `terraform get -update` | Checks for module source updates |
| `terraform init -upgrade` | Upgrades eligible providers and modules |

### 11. Where Does Terraform Store Downloaded Modules?

Terraform normally stores downloaded modules under:

```text
.terraform/modules/
```

Example:

```text
terraform-project/
│
├── main.tf
├── terraform.tfstate
│
└── .terraform/
    └── modules/
        ├── modules.json
        └── network/
```

The `.terraform/modules/modules.json` file contains information about installed modules and their source details.

Avoid manually editing downloaded module files inside `.terraform`.

### 12. Module Source Comparison

| Module source | Example | Typical use |
|---|---|---|
| Local | `./modules/network` | Local development |
| Registry | `namespace/name/provider` | Shared public modules |
| Git HTTPS | `git::https://...` | GitHub repositories |
| Git SSH | `git::ssh://...` | Private Git repositories |
| Git tag | `?ref=v1.0.0` | Fixed module release |
| Git branch | `?ref=develop` | Development/testing |
| Git subdirectory | `repo.git//network` | Multiple modules in one repository |
| HTTP archive | Supported archive URL | Remote packaged module |

---

## Practical Hands-on Lab: Create and Reuse a Terraform Module

### Lab objective

Create a reusable Azure Resource Group module locally, then reference it from a root Terraform project.

### Step 1: Create the project structure

```bash
mkdir -p terraform-module-lab/modules/resource-group
```

```bash
cd terraform-module-lab
```

### Step 2: Create the child module

Create `modules/resource-group/main.tf`:

```hcl
resource "azurerm_resource_group" "rg" {
  name     = var.resource_group_name
  location = var.location
}
```

Create `modules/resource-group/variables.tf`:

```hcl
variable "resource_group_name" {
  type        = string
  description = "Azure Resource Group name"
}

variable "location" {
  type        = string
  description = "Azure region"
}
```

Create `modules/resource-group/outputs.tf`:

```hcl
output "resource_group_name" {
  value = azurerm_resource_group.rg.name
}

output "resource_group_id" {
  value = azurerm_resource_group.rg.id
}
```

### Step 3: Create the root module

Create the root `main.tf`:

```hcl
terraform {
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = ">= 4.0"
    }
  }
}

provider "azurerm" {
  features {}
}

module "resource_group" {
  source = "./modules/resource-group"

  resource_group_name = "rg-terraform-module-lab"
  location            = "Australia East"
}

output "created_resource_group_name" {
  value = module.resource_group.resource_group_name
}

output "created_resource_group_id" {
  value = module.resource_group.resource_group_id
}
```

### Step 4: Authenticate with Azure

```bash
az login
```

Check your subscription:

```bash
az account show --output table
```

If required, select your subscription:

```bash
az account set --subscription "<SUBSCRIPTION_ID>"
```

### Step 5: Initialize Terraform

```bash
terraform init
```

### Step 6: Validate configuration

```bash
terraform validate
```

### Step 7: Review the plan

```bash
terraform plan
```

### Step 8: Create the Resource Group

```bash
terraform apply
```

Confirm the requested operation when prompted.

### Step 9: Verify the output

```bash
terraform output
```

### Step 10: Clean up

```bash
terraform destroy
```

**Expected result:** Terraform uses the local child module to create the Azure Resource Group and exposes its name and ID through module outputs.

---

## Real-World DevOps Scenarios

### Scenario 1: Standardized Azure Infrastructure

An organization has multiple application teams. Each team needs a Virtual Network.

**Solution:** Create one reusable Azure VNet module and publish it to the Terraform Public Registry or an internal module registry.

### Scenario 2: Development and Production Module Versions

The development environment needs a newer module, but production must remain stable.

**Solution:** Use versioned module releases.

```hcl
module "network" {
  source  = "company/network/azurerm"
  version = "1.0.0"
}
```

Upgrade only after testing a newer version.

### Scenario 3: Private Company Modules

A company does not want its Terraform modules publicly available.

**Solution:** Store the module in a private Git repository and reference it using Git HTTPS or SSH with suitable authentication.

### Scenario 4: Multiple Modules in One Repository

A DevOps team maintains VNet, Storage, and Database modules in one Git repository.

**Solution:** Use the Git subdirectory source syntax to reference each module separately.

---

## Important Interview Questions and Answers

**Q1. What is Terraform Public Registry?**

It is an online repository for discovering and sharing reusable Terraform modules and providers.

**Q2. What is a Terraform module source?**

It identifies where Terraform should download or load a module.

**Q3. What is the standard Terraform Registry module source format?**

`namespace/module-name/provider`

**Q4. Why do we use module versioning?**

To control changes, maintain stable deployments, and make upgrades predictable.

**Q5. What is the difference between a local module and a registry module?**

A local module is loaded from a local filesystem path, whereas a registry module is downloaded from a module registry.

**Q6. How do you reference a GitHub module?**

Use a Git source address such as:

`git::https://github.com/USERNAME/REPOSITORY.git`

**Q7. How do you specify a Git branch or tag?**

Use the `ref` query parameter:

`?ref=v1.0.0`

**Q8. What does `//` mean in a Git module source?**

It identifies a subdirectory inside the downloaded repository.

**Q9. Which command downloads Terraform modules?**

`terraform init` downloads modules required by the configuration. `terraform get` can also download or update modules.

**Q10. Where are downloaded modules stored?**

Normally under the `.terraform/modules/` directory.

**Q11. What is the difference between `terraform init` and `terraform init -upgrade`?**

`terraform init` initializes dependencies using the existing selections where possible. `terraform init -upgrade` checks for newer eligible dependency versions.

**Q12. Why should production modules use fixed versions?**

It helps prevent unexpected changes from affecting production infrastructure.

---

## Revision Checklist

- [ ] Understand Terraform Public Registry.
- [ ] Understand module repository naming conventions.
- [ ] Create a GitHub repository for a module.
- [ ] Create `main.tf`, `variables.tf`, and `outputs.tf`.
- [ ] Push module code to GitHub.
- [ ] Understand Git tags and semantic versioning.
- [ ] Publish a module to Terraform Public Registry.
- [ ] Reference a published module in a root module.
- [ ] Understand local module sources.
- [ ] Understand Git HTTPS and SSH module sources.
- [ ] Reference a specific Git tag or branch.
- [ ] Reference a module subdirectory.
- [ ] Understand `terraform init` and `terraform get`.
- [ ] Understand where Terraform stores downloaded modules.

## Key Commands Quick Revision

```bash
terraform init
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
terraform get
```

```bash
terraform get -update
```

```bash
terraform init -upgrade
```

```bash
git tag v1.0.0
```

```bash
git push origin v1.0.0
```

```bash
terraform destroy
```

**Final takeaway:** Terraform modules help create reusable infrastructure configurations. The Public Registry makes modules easy to share, while module sources allow Terraform to load modules from local directories, registries, Git repositories, and supported remote packages.

