

# Section 24: Terraform CLI Workspaces with Local and Remote Backends

## Course topics covered

1. Introduction to Terraform CLI Workspaces.
2. Review Terraform configurations and understand the `terraform.workspace` variable.
3. Create resources in the default workspace and learn `terraform workspace list`.
4. Create a new workspace, create resources, and understand state files.
5. Learn to delete resources in workspaces and delete workspaces.
6. Implement CLI Workspaces with a Remote State Storage Backend.

---

# 1. Step 01 – Introduction to Terraform CLI Workspaces

## 1.1 What is a Terraform Workspace?

A Terraform workspace allows you to manage multiple instances of infrastructure using the **same Terraform configuration**.

For example, suppose you have one Terraform configuration that creates an Azure Resource Group.

You want to deploy the same configuration into three environments:

- Development
- Testing
- Production

Instead of maintaining three separate copies of the same Terraform configuration, you can use Terraform workspaces.

Each workspace maintains its own Terraform state.

### Example

```text
Terraform Project
│
├── main.tf
├── variables.tf
├── outputs.tf
│
└── Workspaces
    ├── default
    ├── dev
    ├── test
    └── prod
```

All workspaces use the same Terraform configuration, but their state is separate.

## 1.2 Why do we use Terraform Workspaces?

Consider this situation:

You are working on an Azure infrastructure project.

You need to create:

| Environment | Resource Group |
|---|---|
| Development | rg-dev |
| Testing | rg-test |
| Production | rg-prod |

Without workspaces, you might maintain separate Terraform directories or configurations.

With workspaces, you can reuse the same Terraform files and change resource names based on the selected workspace.

### Benefits

1. Reuse the same Terraform configuration.
2. Maintain separate state files.
3. Manage development, testing and production environments.
4. Reduce configuration duplication.
5. Simplify environment-specific deployments.

## 1.3 Important concept

A workspace does not create a separate Terraform configuration.

It creates a separate state for the same configuration.

**Remember:**

- Same configuration.
- Different workspace.
- Separate state.
- Potentially different infrastructure.

## 1.4 Terraform workspace commands

| Command | Purpose |
|---|---|
| `terraform workspace list` | List all workspaces |
| `terraform workspace show` | Display current workspace |
| `terraform workspace new dev` | Create and select a workspace |
| `terraform workspace select dev` | Switch workspace |
| `terraform workspace delete dev` | Delete a workspace |
| `terraform workspace delete -force dev` | Force-delete a workspace, including its state |

---

# 2. Step 02 – Review TF Configs and Understand terraform.workspace Variable

## 2.1 What is terraform.workspace?

Terraform provides a built-in variable called:

```hcl
terraform.workspace
```

It returns the name of the currently selected workspace.

For example:

- If the current workspace is `default`, it returns `default`.
- If the current workspace is `dev`, it returns `dev`.
- If the current workspace is `prod`, it returns `prod`.

You can use this variable to customize resource names and configurations.

## 2.2 Create Terraform configuration

Create a project directory:

```bash
mkdir terraform-workspace-demo
```

Move into the directory:

```bash
cd terraform-workspace-demo
```

Create a file named `main.tf`.

### main.tf

```hcl
terraform {
  required_version = ">= 1.0.0"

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
  name     = "rg-${terraform.workspace}"
  location = "Australia East"

  tags = {
    Environment = terraform.workspace
    ManagedBy   = "Terraform"
  }
}
```

### Explanation

**Provider block**

```hcl
provider "azurerm" {
  features {}
}
```

Configures Terraform to work with Microsoft Azure.

**Resource block**

```hcl
resource "azurerm_resource_group" "rg"
```

Defines an Azure Resource Group.

**Workspace variable**

```hcl
name = "rg-${terraform.workspace}"
```

Uses the current workspace name in the Resource Group name.

For example:

| Workspace | Generated Resource Group |
|---|---|
| default | rg-default |
| dev | rg-dev |
| test | rg-test |
| prod | rg-prod |

**Tags**

```hcl
tags = {
  Environment = terraform.workspace
}
```

Adds the workspace name as an Azure resource tag.

## 2.3 Initialize Terraform

```bash
terraform init
```

This initializes the working directory and downloads the required provider.

Check the configuration:

```bash
terraform validate
```

Format the configuration:

```bash
terraform fmt
```

Check the current workspace:

```bash
terraform workspace show
```

Expected output:

```text
default
```

---

# 3. Step 03 – Create Resources in Default Workspace and Learn workspace list

## 3.1 What is the default workspace?

Terraform automatically creates a workspace named `default`.

When you initialize a new Terraform project, the default workspace is selected automatically.

You do not need to create it manually.

Check the workspace:

```bash
terraform workspace show
```

Expected output:

```text
default
```

## 3.2 List all workspaces

Run:

```bash
terraform workspace list
```

Expected output:

```text
* default
```

The `*` symbol identifies the currently selected workspace.

## 3.3 Create infrastructure in the default workspace

Generate a Terraform execution plan:

```bash
terraform plan
```

Apply the configuration:

```bash
terraform apply
```

Enter `yes` when Terraform requests confirmation.

Alternatively, for an automated lab:

```bash
terraform apply -auto-approve
```

Terraform creates the following Azure Resource Group:

```text
rg-default
```

## 3.4 Verify the resource

Use Azure CLI:

```bash
az group show --name rg-default --query "{Name:name,Location:location}" --output table
```

Expected result:

```text
Name        Location
----------  --------------
rg-default  australiaeast
```

## 3.5 Understand the state file

Terraform stores information about managed infrastructure in a state file.

With the local backend, the default workspace uses:

```text
terraform.tfstate
```

Terraform uses the state file to understand:

- Which resources it manages.
- Resource IDs.
- Resource attributes.
- Dependencies.
- The relationship between configuration and infrastructure.

**Important:** Never manually edit the state file unless you understand the consequences and have a backup.

---

# 4. Step 04 – Create New Workspace, Create Resources and Understand State Files

## 4.1 Create a development workspace

Run:

```bash
terraform workspace new dev
```

This command:

1. Creates a workspace named `dev`.
2. Switches the current workspace to `dev`.

Verify:

```bash
terraform workspace show
```

Expected output:

```text
dev
```

List the workspaces:

```bash
terraform workspace list
```

Expected output:

```text
  default
* dev
```

## 4.2 Create resources in the dev workspace

Generate a plan:

```bash
terraform plan
```

Because the current workspace is `dev`, the Resource Group name becomes:

```text
rg-dev
```

Apply the configuration:

```bash
terraform apply -auto-approve
```

Verify:

```bash
az group show --name rg-dev --query name --output tsv
```

Expected output:

```text
rg-dev
```

## 4.3 Switch between workspaces

Switch to the default workspace:

```bash
terraform workspace select default
```

Verify:

```bash
terraform workspace show
```

Expected output:

```text
default
```

Switch back to development:

```bash
terraform workspace select dev
```

Verify:

```bash
terraform workspace show
```

Expected output:

```text
dev
```

## 4.4 Understand workspace state files

With the local backend, Terraform stores workspace states in a directory structure similar to this:

```text
terraform-workspace-demo/
│
├── main.tf
├── .terraform/
├── terraform.tfstate
│
└── terraform.tfstate.d/
    │
    └── dev/
        └── terraform.tfstate
```

Explanation:

| File | Purpose |
|---|---|
| `terraform.tfstate` | State for the default workspace |
| `terraform.tfstate.d/dev/terraform.tfstate` | State for the dev workspace |

Each workspace maintains a separate state.

### Important practical point

If you select the `default` workspace, Terraform works with its state.

If you select the `dev` workspace, Terraform works with the dev state.

This is why you should verify your current workspace before applying or destroying infrastructure.

---

# 5. Step 05 – Delete Resources in Workspaces and Delete Workspaces

## 5.1 Why should we clean up workspaces?

During practical labs, you might create infrastructure in multiple workspaces.

For example:

```text
default → rg-default
dev     → rg-dev
test    → rg-test
```

After completing the lab, you should remove resources that are no longer needed to avoid unnecessary Azure charges.

## 5.2 Destroy resources from the dev workspace

First, select the dev workspace:

```bash
terraform workspace select dev
```

Verify:

```bash
terraform workspace show
```

Check the resources that Terraform plans to destroy:

```bash
terraform plan -destroy
```

Destroy the resources:

```bash
terraform destroy
```

Or:

```bash
terraform destroy -auto-approve
```

This removes resources managed by the currently selected workspace.

Verify that the Resource Group no longer exists:

```bash
az group exists --name rg-dev
```

Expected output:

```text
false
```

## 5.3 Switch to the default workspace

Before deleting the dev workspace, switch to another workspace:

```bash
terraform workspace select default
```

Terraform does not allow you to delete the currently selected workspace.

## 5.4 Delete the dev workspace

```bash
terraform workspace delete dev
```

List the remaining workspaces:

```bash
terraform workspace list
```

Expected output:

```text
* default
```

## 5.5 Important difference: Destroy vs Delete Workspace

These commands are not the same.

| Command | What it does |
|---|---|
| `terraform destroy` | Destroys infrastructure tracked in the selected workspace |
| `terraform workspace delete dev` | Deletes the workspace and its state |
| `terraform workspace delete -force dev` | Force-deletes the workspace and state even if it contains resources |

**Warning:** Deleting a workspace does not automatically destroy the Azure infrastructure.

If you delete a workspace while resources still exist, those resources can remain in Azure without being managed by that workspace's state.

The `-force` option is dangerous because it can remove the state reference while leaving the actual infrastructure running.

Recommended approach:

1. Select the workspace.
2. Run `terraform destroy`.
3. Verify that infrastructure is removed.
4. Switch to another workspace.
5. Delete the empty workspace.

---

# 6. Step 06 – Implement CLI Workspaces with Remote State Storage Backend

## 6.1 What is a Terraform Backend?

A backend defines where Terraform stores its state file.

Terraform supports different backend types, including:

- Local backend.
- Azure Storage backend.
- Amazon S3 backend.
- Google Cloud Storage backend.

By default, Terraform uses the local backend.

In a local backend, state is stored on your local machine.

In a remote backend, state is stored in a remote storage service.

## 6.2 What is the problem with local state?

Imagine you and another DevOps engineer are working on the same Terraform project.

You both need access to the latest Terraform state.

If the state exists only on your laptop:

- Other engineers may not have the latest state.
- Team collaboration becomes difficult.
- State synchronization can become a problem.
- State locking is not centrally coordinated.

A remote backend helps solve these problems.

## 6.3 Why use Azure Storage Account?

For Azure projects, Terraform can use Azure Blob Storage as a remote backend.

Benefits:

1. Centralized state storage.
2. Team collaboration.
3. State locking support.
4. Blob versioning and recovery options.
5. Better control over access to state files.

## 6.4 Remote backend architecture

<escape>
DevOps Engineer 1 ─────┐
                      │
DevOps Engineer 2 ─────┼──> Terraform
                      │       │
DevOps Engineer 3 ─────┘       │
                              ▼
                       Azure Storage
                              │
                              ▼
                        Blob Container
                              │
                              ▼
                       Terraform State
</escape>

All authorized engineers use the same remote backend and appropriate workspace.

## 6.5 Create an Azure Storage Account

For this practical example, use:

| Setting | Example |
|---|---|
| Resource Group | rg-terraform-state |
| Location | Australia East |
| Storage Account | prinsstate2026 |
| Container | tfstate |
| Storage type | Standard |
| Replication | LRS |

Storage account names must be globally unique, lowercase, and between 3 and 24 characters. If the example name is unavailable, choose another unique name.

### Step 1: Create the Resource Group

```bash
az group create --name rg-terraform-state --location australiaeast
```

### Step 2: Create the Storage Account

```bash
az storage account create --name prinsstate2026 --resource-group rg-terraform-state --location australiaeast --sku Standard_LRS --kind StorageV2
```

### Step 3: Create a Blob Container

```bash
az storage container create --name tfstate --account-name prinsstate2026 --auth-mode login
```

### Step 4: Assign required access

For Microsoft Entra ID-based Blob access, the signed-in identity needs appropriate data-plane permissions.

For this lab, assign the Storage Blob Data Contributor role at the storage account scope:

```bash
az role assignment create --assignee "$(az account show --query user.name --output tsv)" --role "Storage Blob Data Contributor" --scope "$(az storage account show --name prinsstate2026 --resource-group rg-terraform-state --query id --output tsv)"
```

Role assignment may take some time to become effective.

## 6.6 Configure Azure Remote Backend

Create a Terraform configuration file named `main.tf`.

```hcl
terraform {
  required_version = ">= 1.0.0"

  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = ">= 4.0"
    }
  }

  backend "azurerm" {
    resource_group_name  = "rg-terraform-state"
    storage_account_name = "prinsstate2026"
    container_name       = "tfstate"
    key                  = "workspace-demo.tfstate"
    use_azuread_auth     = true
  }
}

provider "azurerm" {
  features {}
}

resource "azurerm_resource_group" "rg" {
  name     = "rg-${terraform.workspace}"
  location = "Australia East"

  tags = {
    Environment = terraform.workspace
    ManagedBy   = "Terraform"
  }
}
```

### Explanation of backend block

```hcl
backend "azurerm" {
```

Configures Azure Blob Storage as the Terraform backend.

```hcl
resource_group_name = "rg-terraform-state"
```

Identifies the Resource Group containing the Storage Account.

```hcl
storage_account_name = "prinsstate2026"
```

Identifies the Storage Account.

```hcl
container_name = "tfstate"
```

Identifies the Blob Container.

```hcl
key = "workspace-demo.tfstate"
```

Defines the state file name for the default workspace.

```hcl
use_azuread_auth = true
```

Uses Microsoft Entra ID authentication for access to the Blob Storage backend.

## 6.7 Initialize the remote backend

Sign in to Azure:

```bash
az login
```

Check the active subscription:

```bash
az account show --output table
```

Initialize Terraform:

```bash
terraform init
```

Terraform initializes the Azure backend.

If Terraform asks to migrate existing local state to the remote backend, review the migration prompt carefully and confirm only when you intend to move the state.

## 6.8 Create resources using the remote backend

Check the current workspace:

```bash
terraform workspace show
```

Create the infrastructure:

```bash
terraform apply -auto-approve
```

Terraform stores the state in the Azure Storage Account.

Verify the Blob:

```bash
az storage blob list --account-name prinsstate2026 --container-name tfstate --auth-mode login --output table
```

## 6.9 Create another workspace with the remote backend

Create a workspace:

```bash
terraform workspace new dev
```

Check:

```bash
terraform workspace list
```

Expected output:

```text
  default
* dev
```

Create the dev infrastructure:

```bash
terraform apply -auto-approve
```

Terraform uses a separate state for the `dev` workspace.

For the AzureRM backend, the default workspace uses the configured `key`, while non-default workspaces use a workspace-specific state path. By default, the workspace prefix is `env:`.

Conceptually:

```text
Azure Storage Account
│
└── tfstate container
    │
    ├── workspace-demo.tfstate
    │
    └── env:
        │
        └── dev/
            └── workspace-demo.tfstate
```

The default workspace and dev workspace therefore have different state files.

## 6.10 Verify remote workspace state

List the blobs:

```bash
az storage blob list --account-name prinsstate2026 --container-name tfstate --auth-mode login --output table
```

You should see separate state objects for the default and non-default workspaces.

The exact path of the non-default workspace state follows the AzureRM backend workspace naming convention.

## 6.11 Remote State Locking

Terraform uses state locking to prevent multiple operations from modifying the same state simultaneously.

For example:

- Engineer A starts `terraform apply`.
- Engineer B tries to run another operation against the same state.
- Terraform detects the active lock.
- The second operation is prevented from modifying the state until the lock is released.

Azure Blob Storage supports locking through blob leases.

This helps prevent simultaneous state modifications.

**Important:** Workspaces have separate state files, so operations against different workspaces do not necessarily lock each other.

## 6.12 Important security points

Terraform state can contain sensitive information.

For example:

- Database credentials.
- Connection strings.
- Resource configuration details.
- Sensitive output values.

Recommended practices:

1. Restrict Storage Account access.
2. Use Microsoft Entra ID authentication.
3. Avoid storing credentials directly in Terraform files.
4. Enable Blob versioning where appropriate.
5. Use least-privilege RBAC.
6. Never commit Terraform state files to Git.
7. Protect state backups and exported state files.

---

# 7. Local Backend vs Remote Backend

| Feature | Local Backend | Remote Backend |
|---|---|---|
| State location | Local machine | Remote storage |
| Team collaboration | Difficult | Easier |
| Centralized state | No | Yes |
| Locking | Local backend locking | Backend-supported locking |
| Backup management | Manual | Depends on remote storage configuration |
| Common Azure option | Local disk | Azure Blob Storage |
| Suitable for | Individual learning labs | Team infrastructure projects |

---

# 8. Terraform Workspace vs Separate Terraform Directories

This is an important interview topic.

| Terraform Workspaces | Separate Directories |
|---|---|
| Same configuration | Can have different configurations |
| Separate state per workspace | Separate state per project/directory |
| Less code duplication | More flexibility |
| Useful for similar environments | Useful for significantly different environments |
| Same provider/configuration structure | Can use different providers and settings |

### Real-world example

Use workspaces when:

- Dev and test environments have almost identical infrastructure.
- Only names, sizes or environment-specific values change.
- You want to reuse the same configuration.

Use separate directories or separate root modules when:

- Production infrastructure is significantly different.
- Environments need different providers or backend configurations.
- You need stronger organizational separation.
- Different teams manage different infrastructure.

**Important:** Terraform CLI workspaces are not a strong security boundary. Do not rely on workspaces alone to isolate production from development.

---

# 9. Troubleshooting Common Errors

## Error 1: Workspace already exists

Example:

```text
Workspace "dev" already exists
```

Solution:

```bash
terraform workspace list
```

If it exists, select it:

```bash
terraform workspace select dev
```

## Error 2: Cannot delete the current workspace

Solution:

Switch to another workspace:

```bash
terraform workspace select default
```

Then delete:

```bash
terraform workspace delete dev
```

## Error 3: Azure Storage authorization failure

Possible reasons:

- Missing Storage Blob Data Contributor role.
- Wrong Azure subscription.
- Wrong tenant.
- Role assignment has not propagated.
- Azure CLI login is expired.

Check the active identity:

```bash
az account show --output table
```

Sign in again:

```bash
az login
```

Verify the role assignment and backend configuration.

## Error 4: Backend initialization required

Example:

```text
Backend initialization required
```

Solution:

```bash
terraform init
```

If you intentionally changed backend configuration, use:

```bash
terraform init -reconfigure
```

If you intend to migrate existing state, use:

```bash
terraform init -migrate-state
```

Do not use `-reconfigure` as a substitute for state migration.

## Error 5: State lock error

Possible reason:

Another Terraform operation is currently running, or a previous operation did not release its lock.

Solution:

1. Check whether another Terraform operation is active.
2. Wait for the active operation to finish.
3. Inspect the lock information.
4. Only if the lock is stale and no operation is running, consider force-unlocking it.

Never force-unlock a state that is actively being used.

---

# 10. Complete Practical Command Revision

| No. | Command | Purpose |
|---:|---|---|
| 1 | `terraform init` | Initialize Terraform |
| 2 | `terraform validate` | Validate configuration |
| 3 | `terraform fmt` | Format Terraform files |
| 4 | `terraform workspace show` | Show current workspace |
| 5 | `terraform workspace list` | List workspaces |
| 6 | `terraform workspace new dev` | Create dev workspace |
| 7 | `terraform workspace select dev` | Select dev workspace |
| 8 | `terraform plan` | Review execution plan |
| 9 | `terraform apply` | Deploy infrastructure |
| 10 | `terraform destroy` | Destroy managed infrastructure |
| 11 | `terraform workspace select default` | Switch to default |
| 12 | `terraform workspace delete dev` | Delete dev workspace |
| 13 | `terraform init -reconfigure` | Reinitialize with current backend configuration |
| 14 | `terraform init -migrate-state` | Migrate state to a new backend |

---

# 11. Interview Questions and Answers

### Q1. What is a Terraform workspace?

A Terraform workspace allows you to manage multiple state instances using the same Terraform configuration.

### Q2. What is the default workspace?

It is the workspace automatically created by Terraform when a new working directory is initialized.

### Q3. Which command lists all Terraform workspaces?

```bash
terraform workspace list
```

### Q4. Which command creates a new workspace?

```bash
terraform workspace new dev
```

### Q5. What is `terraform.workspace`?

It is a built-in Terraform expression that returns the currently selected workspace name.

### Q6. Do Terraform workspaces share the same state file?

No. Each workspace maintains its own state.

### Q7. What is a Terraform backend?

A backend defines where Terraform stores its state.

### Q8. What is the AzureRM backend?

It is a Terraform backend that stores state in Azure Blob Storage.

### Q9. What is Terraform state locking?

State locking prevents concurrent operations from modifying the same state simultaneously.

### Q10. Does deleting a workspace delete Azure resources?

No. Deleting the workspace removes its state. It does not automatically destroy the infrastructure.

### Q11. What is the difference between local and remote backends?

A local backend stores state on the local machine, while a remote backend stores it in a remote service such as Azure Blob Storage.

### Q12. Are Terraform workspaces suitable for strong production isolation?

Not by themselves. Separate directories, separate state storage and appropriate access controls may be more suitable when strong isolation is required.

---

# 12. Practical Revision Checklist

- [ ] Understand Terraform CLI workspaces.
- [ ] Understand the default workspace.
- [ ] Understand `terraform.workspace`.
- [ ] Create a Resource Group using the workspace name.
- [ ] List all workspaces.
- [ ] Create a new workspace.
- [ ] Switch between workspaces.
- [ ] Understand separate state files.
- [ ] Destroy resources from a selected workspace.
- [ ] Delete an empty workspace.
- [ ] Understand local backend.
- [ ] Create an Azure Storage Account.
- [ ] Create a Blob Container.
- [ ] Configure the AzureRM backend.
- [ ] Initialize the remote backend.
- [ ] Verify remote state storage.
- [ ] Understand remote state locking.
- [ ] Understand local vs remote backend differences.

---

# 13. Real-World DevOps Scenario

Suppose your company manages three Azure environments:

```text
Development
Testing
Production
```

The DevOps team maintains one Terraform configuration.

The team uses workspace-specific resource naming:

```hcl
resource "azurerm_resource_group" "rg" {
  name     = "company-${terraform.workspace}-rg"
  location = "Australia East"
}
```

The result:

| Workspace | Resource Group |
|---|---|
| dev | company-dev-rg |
| test | company-test-rg |
| prod | company-prod-rg |

The team stores Terraform state in Azure Blob Storage.

Each workspace has its own state, while the backend provides centralized storage and locking.

Before deployment, the engineer checks:

```bash
terraform workspace show
```

Then reviews the plan:

```bash
terraform plan
```

Only after verifying the correct workspace and planned changes does the engineer apply:

```bash
terraform apply
```

This reduces the risk of deploying infrastructure into the wrong environment.

---

# Final Summary

Terraform CLI workspaces allow you to manage multiple infrastructure environments using the same Terraform configuration.

The `terraform.workspace` expression identifies the active workspace. Each workspace maintains a separate state.

A local backend stores state on the local machine, whereas an Azure remote backend stores state in Azure Blob Storage and supports team collaboration and state locking.

**Most important concepts to remember:**

1. `terraform workspace list`
2. `terraform workspace show`
3. `terraform workspace new`
4. `terraform workspace select`
5. `terraform workspace delete`
6. `terraform.workspace`
7. Local vs Remote Backend
8. Azure Blob Storage Backend
9. Remote State Locking
10. Workspace state separation

