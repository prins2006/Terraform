# Terraform Section 20 – Remote State Storage and Locking Using Azure Storage Account

**Lessons 108–112 | 5 Demos | 29 Minutes**

## Learning Objectives

After completing this section, you will understand:

1. What Terraform State is.
2. What Local State and Remote State mean.
3. Why remote state is required in team environments.
4. What Terraform State Locking is.
5. How Azure Blob Storage stores Terraform State.
6. How to create an Azure Storage Account.
7. How to create a Blob Container.
8. How to configure the Terraform AzureRM Backend.
9. How to migrate local Terraform State to remote storage.
10. How to verify remote state storage.
11. How Terraform automatically locks and unlocks state.
12. How Azure Blob Versioning helps recover previous state versions.
13. How to clean up the lab safely.

---

# 108. Step-01: Introduction to Terraform Remote State Storage and Locking

## 1. What is Terraform State?

Terraform State is a file that stores information about infrastructure managed by Terraform.

The default state file name is:

```text
terraform.tfstate
```

Terraform uses this file to maintain the relationship between your Terraform configuration and actual infrastructure.

For example, suppose you create an Azure Resource Group using Terraform.

Your configuration:

```hcl
resource "azurerm_resource_group" "example" {
  name     = "rg-terraform-demo"
  location = "Australia East"
}
```

Terraform creates the Resource Group in Azure and records information about it in the state file.

The state file helps Terraform understand:

- Which resources it manages.
- Resource IDs.
- Resource attributes.
- Dependencies between resources.
- Resource configuration information.
- Metadata required for future operations.

## 2. Why Does Terraform Need State?

Suppose you have already created a Virtual Machine using Terraform.

Later, you execute:

```bash
terraform plan
```

Terraform needs to compare three things:

1. Your Terraform configuration.
2. The current Terraform State.
3. The actual infrastructure in Azure.

Architecture:

```text
             Terraform Configuration
                       |
                       |
                       v
                 Terraform Plan
                       |
            +----------+----------+
            |                     |
            v                     v
      Terraform State        Azure Infrastructure
            |                     |
            +----------+----------+
                       |
                       v
                Compare Resources
                       |
                       v
                Calculate Changes
                       |
                       v
                 Execution Plan
```

Without state, Terraform cannot reliably track which real resources correspond to the resources declared in your configuration.

## 3. What is Local State?

By default, Terraform stores its state file locally in the working directory.

Example:

```text
terraform-project/
│
├── main.tf
├── variables.tf
├── outputs.tf
├── terraform.tfstate
└── terraform.tfstate.backup
```

Here:

- `main.tf` contains resource configuration.
- `variables.tf` contains input variables.
- `outputs.tf` contains output definitions.
- `terraform.tfstate` contains current state information.
- `terraform.tfstate.backup` may contain a previous state snapshot.

### Advantages of Local State

- Easy to configure.
- No additional cloud storage required.
- Useful for learning and small experiments.
- Works without remote backend configuration.

### Disadvantages of Local State

- Difficult to share with team members.
- State can be lost if the local machine fails.
- Multiple developers may have different state files.
- Collaboration becomes difficult.
- State backup and access control require manual management.

## 4. What is Remote State?

Remote State means storing Terraform State outside the local project directory using a remote backend.

Terraform supports different remote backends.

Examples:

- Azure Blob Storage.
- Amazon S3.
- Google Cloud Storage.
- HCP Terraform.

In this section, we use Azure Blob Storage.

Instead of storing the state file only on your laptop, Terraform stores it in an Azure Storage Account Blob Container.

Example:

```text
Azure Subscription
       |
       v
Resource Group
       |
       v
Storage Account
       |
       v
Blob Container: tfstate
       |
       v
terraform.tfstate
```

## 5. Local State vs Remote State

| Feature | Local State | Remote State |
|---|---|---|
| Storage location | Local machine | Remote backend |
| Team collaboration | Difficult | Easier |
| Centralized storage | No | Yes |
| Shared state | Not automatic | Yes, with shared backend access |
| Locking | Backend-dependent; local locking is limited to local operations | Supported by locking-capable backends |
| Backup | Manual or local backup | Depends on backend protection configuration |
| Access control | File permissions | Cloud IAM/RBAC and storage controls |
| Recommended for teams | Generally no | Yes |

## 6. Why Do We Need Remote State?

Imagine three DevOps engineers working on the same Azure infrastructure.

```text
Engineer A          Engineer B          Engineer C
    |                   |                   |
    +-------------------+-------------------+
                        |
                        v
                Shared Terraform Project
                        |
                        v
                Azure Remote State
                        |
                        v
                 Azure Infrastructure
```

All three engineers need to work with the same Terraform State.

If each engineer uses a separate local state file, they may create duplicate resources or make incorrect changes.

Remote State gives them a shared state location.

However, remote storage alone is not enough. We also need state locking.

## 7. What is Terraform State Locking?

State Locking prevents multiple Terraform operations from modifying the same state simultaneously.

Example:

Engineer A starts:

```bash
terraform apply
```

At the same time, Engineer B also starts:

```bash
terraform apply
```

Without proper locking, both operations could attempt to update the same state.

This can cause inconsistent state or conflicting infrastructure changes.

With state locking:

```text
Engineer A
    |
    v
terraform apply
    |
    v
Acquire State Lock
    |
    v
Execute Changes
    |
    v
Update State
    |
    v
Release Lock
```

Meanwhile:

```text
Engineer B
    |
    v
terraform apply
    |
    v
Lock Already Exists
    |
    v
Wait / Fail After Timeout
```

Engineer B cannot proceed with a conflicting state-writing operation while Engineer A holds the lock.

## 8. How Does Azure State Locking Work?

The AzureRM backend uses Azure Blob Storage native capabilities.

Terraform uses a Blob lease to lock the state blob during operations that require locking.

A simplified workflow:

```text
Terraform Apply
      |
      v
Connect to Azure Blob Storage
      |
      v
Acquire Blob Lease
      |
      v
State Blob Is Locked
      |
      v
Perform Infrastructure Changes
      |
      v
Write Updated State
      |
      v
Release Blob Lease
```

The lock is handled automatically by Terraform.

You normally do not need to create a separate lock resource.

## 9. What is Azure Blob Storage?

Azure Blob Storage is an object storage service used to store unstructured data.

Examples:

- Images.
- Documents.
- Backups.
- Log files.
- Terraform State files.

For Terraform, the Storage Account contains a Blob Container, and the Blob Container stores the state file.

### Azure Storage Structure

```text
Azure Subscription
       |
       v
Resource Group
       |
       v
Storage Account
       |
       v
Blob Service
       |
       v
Container: tfstate
       |
       v
Blob: terraform.tfstate
```

### Important Terminology

| Term | Meaning |
|---|---|
| Storage Account | Azure storage service resource |
| Blob Service | Service for storing Blob objects |
| Container | Logical grouping of Blobs |
| Blob | Stored object or file |
| State File | Terraform's infrastructure tracking file |
| Backend | Terraform configuration for state storage |

## 10. Why Use Azure Storage for Terraform State?

Benefits:

1. Centralized state storage.
2. Shared access for multiple team members.
3. Native state locking using Blob leases.
4. Azure RBAC-based access control.
5. Encryption at rest.
6. Blob versioning for recovery of earlier versions.
7. Integration with Azure DevOps and GitHub Actions.
8. Better collaboration between DevOps engineers.

**Important:** Remote state is not automatically a complete backup strategy. Configure versioning, soft delete, access controls, and appropriate recovery procedures separately.

---

# 109. Step-02: Create Azure Storage Account and Container

## 1. Objective

In this practical, we will create:

1. Azure Resource Group.
2. Azure Storage Account.
3. Azure Blob Container.
4. Terraform State Storage Location.

We will use Azure CLI.

## 2. Architecture

```text
Azure Subscription
       |
       v
Resource Group: rg-terraform-state
       |
       v
Storage Account: unique account name
       |
       v
Blob Container: tfstate
       |
       v
Terraform State Blob
```

## 3. Prerequisites

Make sure you have:

- Azure CLI installed.
- Terraform installed.
- Azure Subscription.
- Permission to create Azure resources.
- Permission to assign RBAC roles if required.
- A working Azure CLI login.

Login:

```bash
az login
```

Check Subscription:

```bash
az account show --output table
```

Get Subscription ID:

```bash
az account show --query id --output tsv
```

## 4. Set Practical Variables

We will use:

```text
Resource Group: rg-terraform-state
Location: Australia East
Storage Account: Unique lowercase name
Container: tfstate
```

Storage Account names must be globally unique, lowercase, and 3–24 characters long.

For this practical, choose your own unique name.

Example:

```text
sttfstateprins001
```

If this name is unavailable, use another unique name.

## 5. Create Resource Group

Command:

```bash
az group create --name rg-terraform-state --location australiaeast
```

Verify:

```bash
az group show --name rg-terraform-state --output table
```

## 6. Create Storage Account

Command:

```bash
az storage account create --name <YOUR_UNIQUE_STORAGE_ACCOUNT_NAME> --resource-group rg-terraform-state --location australiaeast --sku Standard_LRS --kind StorageV2 --https-only true --min-tls-version TLS1_2 --allow-blob-public-access false
```

Example:

```bash
az storage account create --name sttfstateprins001 --resource-group rg-terraform-state --location australiaeast --sku Standard_LRS --kind StorageV2 --https-only true --min-tls-version TLS1_2 --allow-blob-public-access false
```

### Explanation

| Argument | Meaning |
|---|---|
| `--name` | Storage Account name |
| `--resource-group` | Resource Group |
| `--location` | Azure region |
| `--sku Standard_LRS` | Standard locally redundant storage |
| `--kind StorageV2` | General-purpose v2 Storage Account |
| `--https-only true` | Require HTTPS |
| `--min-tls-version TLS1_2` | Minimum TLS version |
| `--allow-blob-public-access false` | Disable anonymous Blob access |

**Important:** `Standard_LRS` is a cost-conscious lab choice. Production storage redundancy should be selected according to availability and disaster-recovery requirements.

## 7. Verify Storage Account

```bash
az storage account show --name <YOUR_UNIQUE_STORAGE_ACCOUNT_NAME> --resource-group rg-terraform-state --output table
```

Get the Storage Account ID:

```bash
az storage account show --name <YOUR_UNIQUE_STORAGE_ACCOUNT_NAME> --resource-group rg-terraform-state --query id --output tsv
```

## 8. Create Blob Container

First, we will use Microsoft Entra ID authentication.

Find your signed-in user object ID:

```bash
az ad signed-in-user show --query id --output tsv
```

Assign Storage Blob Data Contributor at the Storage Account scope:

```bash
az role assignment create --assignee-object-id <YOUR_USER_OBJECT_ID> --assignee-principal-type User --role "Storage Blob Data Contributor" --scope <STORAGE_ACCOUNT_RESOURCE_ID>
```

The role allows the user to read and write Blob data.

Allow some time for RBAC permission propagation.

Create the container:

```bash
az storage container create --name tfstate --account-name <YOUR_UNIQUE_STORAGE_ACCOUNT_NAME> --auth-mode login
```

Example:

```bash
az storage container create --name tfstate --account-name sttfstateprins001 --auth-mode login
```

### Why Use `--auth-mode login`?

It uses your authenticated Azure CLI identity instead of requiring the Storage Account access key.

This is a better learning approach for understanding Microsoft Entra ID authentication.

## 9. Verify Container

```bash
az storage container list --account-name <YOUR_UNIQUE_STORAGE_ACCOUNT_NAME> --auth-mode login --output table
```

Verify the specific container:

```bash
az storage container show --name tfstate --account-name <YOUR_UNIQUE_STORAGE_ACCOUNT_NAME> --auth-mode login --output json
```

## 10. Enable Blob Versioning

Azure Blob Versioning maintains previous versions of a Blob when it is modified or overwritten.

Enable it:

```bash
az storage account blob-service-properties update --account-name <YOUR_UNIQUE_STORAGE_ACCOUNT_NAME> --resource-group rg-terraform-state --enable-versioning true
```

Verify:

```bash
az storage account blob-service-properties show --account-name <YOUR_UNIQUE_STORAGE_ACCOUNT_NAME> --resource-group rg-terraform-state --query isVersioningEnabled
```

Expected result:

```json
true
```

## 11. Enable Blob Soft Delete

Soft delete helps recover deleted Blob data during the configured retention period.

Example: Enable Blob soft delete for 14 days.

```bash
az storage account blob-service-properties update --account-name <YOUR_UNIQUE_STORAGE_ACCOUNT_NAME> --resource-group rg-terraform-state --enable-delete-retention true --delete-retention-days 14
```

Verify:

```bash
az storage account blob-service-properties show --account-name <YOUR_UNIQUE_STORAGE_ACCOUNT_NAME> --resource-group rg-terraform-state --query deleteRetentionPolicy
```

**Important:** Blob versioning and soft delete are separate protections. Versioning helps recover earlier Blob contents; soft delete helps recover deleted Blobs. Container deletion protection requires additional container soft-delete configuration. Account deletion requires separate protection such as an Azure Resource Lock.

## 12. Final Azure Structure

After completing the practical:

```text
Azure Subscription
       |
       v
rg-terraform-state
       |
       v
Storage Account
       |
       v
Blob Container: tfstate
       |
       v
(Initially Empty)
```

At this stage, the container exists but Terraform has not yet stored a state file in it.

---

# 110. Step-03: Create Terraform Backend Block with Azure Storage Account and Review TF Config

## 1. Objective

Now we will configure Terraform to store its state remotely in Azure Blob Storage.

We will learn:

1. What a Terraform Backend is.
2. What the AzureRM Backend does.
3. How to configure the backend block.
4. How to use Azure CLI authentication.
5. How to migrate existing local state to remote state.
6. How to verify the remote state file.

## 2. What is a Terraform Backend?

A Terraform Backend defines where Terraform stores its state.

By default, Terraform uses a local backend.

Example:

```text
Local Backend
      |
      v
terraform.tfstate
      |
      v
Developer's Machine
```

With Azure Remote Backend:

```text
Terraform
    |
    v
AzureRM Backend
    |
    v
Azure Storage Account
    |
    v
Blob Container
    |
    v
terraform.tfstate
```

## 3. What is the AzureRM Backend?

The AzureRM Backend stores Terraform State in an Azure Storage Account Blob Container.

Example:

```text
Storage Account: sttfstateprins001
Container: tfstate
Blob: terraform.tfstate
```

Terraform uses the Blob as its remote state storage.

The AzureRM Backend also supports state locking and consistency checking using Azure Blob Storage capabilities.

## 4. Important Backend Configuration

Example:

```hcl
terraform {
  backend "azurerm" {
    storage_account_name = "sttfstateprins001"
    container_name       = "tfstate"
    key                  = "terraform.tfstate"
    use_cli              = true
    use_azuread_auth     = true
  }
}
```

### Explanation

| Argument | Meaning |
|---|---|
| `backend "azurerm"` | Selects the AzureRM backend |
| `storage_account_name` | Azure Storage Account name |
| `container_name` | Blob Container name |
| `key` | Blob name used for Terraform State |
| `use_cli` | Uses the authenticated Azure CLI session |
| `use_azuread_auth` | Uses Microsoft Entra ID for Blob data-plane authentication |

**Important:** Backend configuration is different from the AzureRM Provider configuration.

The backend handles Terraform State storage.

The provider handles Azure resource operations.

## 5. Backend vs Provider

### Provider Block

```hcl
provider "azurerm" {
  features {}
}
```

The provider allows Terraform to create and manage Azure infrastructure.

### Backend Block

```hcl
terraform {
  backend "azurerm" {
    storage_account_name = "sttfstateprins001"
    container_name       = "tfstate"
    key                  = "terraform.tfstate"
  }
}
```

The backend stores Terraform State in Azure Blob Storage.

| Provider | Backend |
|---|---|
| Manages Azure resources | Stores Terraform State |
| Configured using `provider` | Configured inside `terraform` |
| Uses AzureRM Provider | Uses AzureRM Backend |
| Runs resource operations | Handles state storage and locking |

## 6. Important Backend Rules

1. A Backend block must be inside the `terraform` block.
2. Only one backend type can be configured for a Terraform configuration.
3. Backend configuration cannot reference input variables.
4. Backend configuration cannot reference Local Values.
5. Backend configuration cannot reference Terraform Resources.
6. Backend initialization happens during `terraform init`.
7. Backend changes generally require running `terraform init` again.
8. Backend configuration should not contain hardcoded secrets.
9. Remote state must be protected because it can contain sensitive values.

For example, this is invalid:

```hcl
terraform {
  backend "azurerm" {
    storage_account_name = var.storage_account_name
  }
}
```

Backend configuration cannot use Terraform input variables.

Use literal values or supply backend configuration through a separate configuration file or `-backend-config` arguments.

## 7. Create Project Structure

We will create a separate project for the infrastructure whose state will be stored remotely.

```text
terraform-remote-state/
│
├── main.tf
├── variables.tf
├── outputs.tf
└── terraform.tf
```

## 8. Create terraform.tf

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
    key                  = "terraform.tfstate"
    use_cli              = true
    use_azuread_auth     = true
  }
}
```

Replace the example Storage Account name with your actual name.

## 9. Create main.tf

```hcl
provider "azurerm" {
  features {}
  subscription_id = var.subscription_id
}

resource "azurerm_resource_group" "example" {
  name     = "rg-remote-state-demo"
  location = "Australia East"

  tags = {
    environment = "learning"
    managed_by  = "terraform"
  }
}
```

### Explanation

The provider connects Terraform to Azure.

The Resource Group is the resource managed by Terraform.

Its state will be stored remotely in Azure Blob Storage.

## 10. Create variables.tf

```hcl
variable "subscription_id" {
  description = "Azure Subscription ID"
  type        = string
}
```

Set the variable using Azure CLI:

```bash
export TF_VAR_subscription_id=$(az account show --query id --output tsv)
```

## 11. Create outputs.tf

```hcl
output "resource_group_name" {
  description = "Terraform managed Resource Group name"
  value       = azurerm_resource_group.example.name
}

output "resource_group_id" {
  description = "Terraform managed Resource Group ID"
  value       = azurerm_resource_group.example.id
}
```

## 12. Initialize Terraform

Before initializing, ensure:

- Storage Account exists.
- Blob Container exists.
- Azure CLI login is active.
- You have the required Blob data permissions.

Login:

```bash
az login
```

Check Subscription:

```bash
az account show --output table
```

Initialize Terraform:

```bash
terraform init
```

Terraform will:

1. Read the backend configuration.
2. Connect to Azure Blob Storage.
3. Authenticate using Azure CLI and Microsoft Entra ID.
4. Initialize the AzureRM backend.
5. Prepare the remote state location.

## 13. What if You Already Have Local State?

Suppose you previously initialized a project using the local backend.

Your project contains:

```text
terraform.tfstate
```

Now you add the AzureRM Backend.

Run:

```bash
terraform init -migrate-state
```

Terraform will ask whether you want to copy the existing state to the new backend.

Confirm the migration when prompted.

### Migration Workflow

```text
Existing Local State
        |
        v
terraform.tfstate
        |
        v
Add AzureRM Backend
        |
        v
terraform init -migrate-state
        |
        v
Azure Storage Account
        |
        v
Blob Container
        |
        v
Remote terraform.tfstate
```

**Important:** Do not delete your original local state or backup until you have verified the remote state and completed a successful plan.

If the project has no existing state, a normal `terraform init` is sufficient.

## 14. Plan and Apply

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

Terraform creates the Resource Group and stores the updated state in the Azure Blob.

## 15. Verify the State File in Azure

List Blobs:

```bash
az storage blob list --account-name sttfstateprins001 --container-name tfstate --auth-mode login --output table
```

You should find:

```text
terraform.tfstate
```

The state file is stored remotely.

## 16. Verify Using Terraform

Check state:

```bash
terraform state list
```

Expected resource:

```text
azurerm_resource_group.example
```

Display the resource:

```bash
terraform state show azurerm_resource_group.example
```

Display outputs:

```bash
terraform output
```

**Important:** Terraform State commands still work when the state is remote. Terraform retrieves the state through the configured backend.

---

# 111. Step-04: Execute Terraform Commands, Verify Remote State Storage and Locking Features

## 1. Objective

In this practical, we will verify:

1. Terraform uses remote state.
2. The state file exists in Azure Blob Storage.
3. State locking works.
4. Terraform releases the lock after completing operations.
5. Multiple users cannot simultaneously modify the same state.

## 2. Verify Remote State Storage

First, open your Terraform project.

Check the initialized backend:

```bash
terraform init
```

List the Blob:

```bash
az storage blob list --account-name sttfstateprins001 --container-name tfstate --auth-mode login --output table
```

Expected Blob:

```text
terraform.tfstate
```

This confirms that Terraform State is stored in Azure Blob Storage.

## 3. Verify Terraform State

Run:

```bash
terraform state list
```

Expected:

```text
azurerm_resource_group.example
```

Check the resource:

```bash
terraform state show azurerm_resource_group.example
```

Terraform retrieves the state through the remote backend.

## 4. Understand Automatic State Locking

When you execute an operation that requires state locking, Terraform requests a lock from the backend.

Example:

```bash
terraform apply
```

The AzureRM Backend acquires a Blob lease for the state Blob.

A simplified sequence:

```text
terraform apply
       |
       v
AzureRM Backend
       |
       v
Acquire Blob Lease
       |
       v
Lock Acquired
       |
       v
Apply Infrastructure Changes
       |
       v
Update Remote State
       |
       v
Release Blob Lease
```

You do not need to manually lock the Blob for normal Terraform operations.

## 5. Practical Locking Demonstration

For a safe demonstration, use two terminals and a separate test project or an approved non-production environment.

### Terminal 1

Start an operation:

```bash
terraform apply -lock-timeout=5m
```

If Terraform is waiting for approval, keep the operation active.

For a more controlled demonstration, you can use a temporary configuration with a slow-running provisioner, but do not use artificial delays in production infrastructure.

### Terminal 2

While Terminal 1 holds the lock, attempt another state-writing operation against the same backend and same state key.

Example:

```bash
terraform apply -lock-timeout=10s
```

The second operation should wait for the lock and may fail when its timeout expires.

Typical message:

```text
Error acquiring the state lock

Lock Info:
  ID:        ...
  Operation: OperationTypeApply
```

The exact output depends on the operation and Terraform version.

### Important

Do not test concurrent applies against production infrastructure.

Use a separate lab state key and non-production resources.

## 6. What Happens When the Lock Is Released?

After the first operation finishes successfully, Terraform releases the lock.

Then another user can run:

```bash
terraform plan
```

or:

```bash
terraform apply
```

The next operation can acquire the lock when needed.

## 7. What is Lock Timeout?

The `-lock-timeout` argument tells Terraform how long to wait to acquire a state lock.

Example:

```bash
terraform apply -lock-timeout=5m
```

Meaning:

Terraform can wait up to five minutes to acquire the lock before returning an error.

Another example:

```bash
terraform plan -lock-timeout=2m
```

## 8. What is `-lock=false`?

Terraform provides a `-lock=false` option for certain commands.

Example:

```bash
terraform plan -lock=false
```

This disables state locking for that operation.

**Avoid using this in normal team workflows.**

Disabling locking can allow concurrent operations and create state consistency problems.

## 9. What is Terraform Force Unlock?

Sometimes an operation is interrupted and a lock may remain.

Terraform provides:

```bash
terraform force-unlock <LOCK_ID>
```

This command manually removes a state lock.

### Important Safety Rule

Use `force-unlock` only when:

1. You have confirmed that the operation holding the lock is no longer running.
2. You have verified that no other team member or pipeline is actively modifying the same state.
3. You have identified the correct lock ID.

Never force-unlock a state just because another engineer is using it.

Incorrect force-unlock usage can allow conflicting operations.

## 10. How to Find Lock Information

Terraform normally displays lock information when it fails to acquire a lock.

It may include:

- Lock ID.
- Operation.
- User or identity.
- Terraform version.
- Lock creation information.
- Path to the state file.

Use the lock ID shown in the actual error message.

## 11. Important Remote State Commands

Initialize:

```bash
terraform init
```

Plan:

```bash
terraform plan
```

Apply:

```bash
terraform apply
```

Display state list:

```bash
terraform state list
```

Display state information:

```bash
terraform show
```

Show resource state:

```bash
terraform state show azurerm_resource_group.example
```

Unlock only after verifying the lock is stale:

```bash
terraform force-unlock <LOCK_ID>
```

---

# 112. Step-05: Understand Azure Storage Account Terraform State File Versioning and CleanUp

## 1. Objective

In this practical, we will understand:

1. What Blob Versioning is.
2. Why Terraform State Versioning is useful.
3. How Azure stores previous Blob versions.
4. How to list previous versions.
5. How to recover an earlier state version safely.
6. How to clean up Terraform and Azure lab resources.

## 2. What is Azure Blob Versioning?

Blob Versioning is an Azure Storage feature that keeps previous versions of a Blob when it is modified or overwritten.

For example, Terraform stores its state:

```text
terraform.tfstate
```

After a Terraform apply, the state file may be updated.

With Blob Versioning enabled, Azure can retain previous versions of the same Blob.

Example:

```text
Azure Storage Account
        |
        v
Container: tfstate
        |
        v
terraform.tfstate
        |
        +------ Version 1
        |
        +------ Version 2
        |
        +------ Version 3
        |
        +------ Current Version
```

## 3. Why is Versioning Important?

Imagine an engineer makes an incorrect infrastructure change.

Terraform updates the state file.

Later, the team discovers that an earlier state version is needed for investigation or recovery.

Blob Versioning provides access to earlier Blob versions.

Benefits:

- Recover earlier Blob contents.
- Investigate state changes.
- Support recovery procedures.
- Reduce the impact of accidental overwrites.

**Important:** Restoring an older state file does not automatically roll back Azure infrastructure. State describes Terraform's view of infrastructure; it is not an infrastructure backup.

## 4. Enable Versioning

```bash
az storage account blob-service-properties update --account-name sttfstateprins001 --resource-group rg-terraform-state --enable-versioning true
```

Verify:

```bash
az storage account blob-service-properties show --account-name sttfstateprins001 --resource-group rg-terraform-state --query isVersioningEnabled
```

Expected:

```json
true
```

## 5. Create Multiple State Versions

Make a small configuration change to the Resource Group.

For example, update the tags:

```hcl
resource "azurerm_resource_group" "example" {
  name     = "rg-remote-state-demo"
  location = "Australia East"

  tags = {
    environment = "development"
    managed_by  = "terraform"
    project     = "remote-state-lab"
  }
}
```

Run:

```bash
terraform plan
```

Then:

```bash
terraform apply
```

The state Blob is updated.

If versioning is enabled, Azure retains a previous version when the Blob write creates a new version.

Repeat with another harmless tag change to create more versions.

## 6. List Blob Versions

You can inspect versions using Azure Storage tooling or the Azure Portal.

In the Azure Portal:

1. Open your Storage Account.
2. Open Data Storage.
3. Select Containers.
4. Open `tfstate`.
5. Find `terraform.tfstate`.
6. View the available versions.

You can also use Azure CLI:

```bash
az storage blob list --account-name sttfstateprins001 --container-name tfstate --auth-mode login --include v --output json
```

The output can include version IDs and version metadata.

## 7. How to Recover an Earlier Version

Suppose an earlier state version is needed.

First:

1. Stop Terraform operations against that state.
2. Inform other team members.
3. Confirm the correct Blob and version.
4. Preserve the current state version.
5. Follow an approved recovery procedure.

You can inspect an earlier version in Azure Storage.

For an actual restore, use the Azure Portal's Blob version management or the supported Azure Storage version-copy operations to promote the chosen previous content into the current Blob.

**Do not casually overwrite the current Terraform state with an old version.**

Why?

The actual Azure infrastructure may have changed after that old state was created.

An older state can therefore cause Terraform to have an inaccurate view of the infrastructure.

After an approved recovery:

```bash
terraform plan
```

Review the plan carefully before running:

```bash
terraform apply
```

## 8. Versioning vs Soft Delete

| Feature | Blob Versioning | Blob Soft Delete |
|---|---|---|
| Purpose | Retains previous Blob versions | Retains deleted Blob data |
| Protects against overwrites | Yes, when a new version is created | Not its primary purpose |
| Protects against Blob deletion | Not by itself | Yes, during retention |
| Recovery | Access earlier versions | Recover deleted data |
| Protects against container deletion | No | Requires container soft delete |
| Protects against account deletion | No | No |

## 9. Important Security Practices for Remote State

Terraform State may contain sensitive information such as:

- Passwords.
- Connection strings.
- Resource identifiers.
- Database configuration.
- Other sensitive resource attributes.

Even if a Terraform variable is marked `sensitive`, its value may still be stored in the state file.

Recommended practices:

1. Use Microsoft Entra ID authentication.
2. Assign the minimum required Blob data permissions.
3. Avoid sharing Storage Account keys.
4. Keep the Storage Account private according to your network requirements.
5. Enable HTTPS-only access.
6. Enable Blob Versioning.
7. Enable suitable soft-delete protection.
8. Restrict access to the Blob Container.
9. Do not commit local state or plan files to Git.
10. Use secure CI/CD authentication such as workload identity federation.
11. Monitor Storage Account access.
12. Protect the Storage Account from accidental deletion.

## 10. Cleanup: Understand What You Can Delete

Before deleting resources, understand the ownership.

In our practical:

| Resource | Created By | Purpose |
|---|---|---|
| `rg-terraform-state` | Azure CLI | Holds the backend Storage Account |
| Storage Account | Azure CLI | Stores Terraform State |
| `tfstate` container | Azure CLI | Stores the State Blob |
| `rg-remote-state-demo` | Terraform | Example infrastructure managed by Terraform |

### Step 1: Destroy Terraform-Managed Resources

From the Terraform project directory, run:

```bash
terraform destroy
```

Review the plan and confirm the destruction.

This removes the Resource Group managed by Terraform.

### Step 2: Verify Terraform-Managed Resource Deletion

```bash
az group show --name rg-remote-state-demo
```

The Resource Group should no longer exist.

### Step 3: Protect the Backend During Cleanup

Do not delete the backend Storage Account while Terraform is still using it.

The Storage Account contains the remote state.

If you delete it first, Terraform may no longer be able to read or update its state.

### Step 4: Optional – Migrate State Back to Local Storage

If you want to remove the backend after finishing the lab, first make sure the managed resources have been destroyed or that you have a safe migration plan.

Remove the backend configuration from the Terraform project.

Then run:

```bash
terraform init -migrate-state
```

Follow the prompts to migrate the state to the local backend.

Verify that the local state is available and that Terraform can read it.

For a production project, do not move state back to local storage merely for cleanup. Use an approved backend migration plan.

### Step 5: Delete the Backend Storage Account

Only after the remote state is no longer required and has been safely migrated or backed up:

```bash
az group delete --name rg-terraform-state --yes --no-wait
```

This deletes the Resource Group containing the Storage Account.

**Warning:** This operation permanently removes the backend resources after Azure completes deletion. Make sure you have completed the required state backup or migration first.

---

# Complete End-to-End Practical Architecture

```text
                  DevOps Engineer
                         |
                         v
                   Terraform CLI
                         |
                         v
                  AzureRM Backend
                         |
                         v
                 Azure Blob Storage
                         |
             +-----------+-----------+
             |                       |
             v                       v
       Blob Container           Blob Lease
             |                       |
             v                       v
     terraform.tfstate         State Locking
             |
             v
       Remote State
             |
             v
      Terraform Provider
             |
             v
        Azure Resources
```

### End-to-End Workflow

1. Create an Azure Resource Group for backend storage.
2. Create a Storage Account.
3. Create a Blob Container.
4. Assign the required Blob data permissions.
5. Enable Blob Versioning.
6. Configure the Terraform AzureRM Backend.
7. Run `terraform init`.
8. Run `terraform plan`.
9. Run `terraform apply`.
10. Verify the remote state Blob.
11. Verify Terraform state locking.
12. Review Blob versions.
13. Clean up lab resources safely.

---

# Important Interview Questions and Answers

## Basic Questions

### Q1. What is Terraform State?

Terraform State is a file that records information about infrastructure managed by Terraform.

### Q2. What is Local State?

Local State is Terraform State stored on the local machine, usually in `terraform.tfstate`.

### Q3. What is Remote State?

Remote State is Terraform State stored in a remote backend, such as Azure Blob Storage.

### Q4. Why do we use Remote State?

We use Remote State for centralized storage, team collaboration, shared state access, and backend-supported locking.

### Q5. What is a Terraform Backend?

A Backend defines where Terraform stores and manages its state.

### Q6. What is AzureRM Backend?

AzureRM Backend stores Terraform State in an Azure Storage Account Blob Container.

### Q7. What is State Locking?

State Locking prevents conflicting Terraform operations from modifying the same state simultaneously.

### Q8. What is Azure Blob Storage?

Azure Blob Storage is an Azure object storage service used to store unstructured data, including Terraform State files.

### Q9. What is a Blob Container?

A Blob Container is a logical grouping of Blobs inside an Azure Storage Account.

### Q10. What is the default Terraform State file name?

```text
terraform.tfstate
```

## Intermediate Questions

### Q11. What is the difference between Provider and Backend?

A Provider manages infrastructure. A Backend stores and manages Terraform State.

### Q12. How do you configure Azure Remote State?

Use:

```hcl
terraform {
  backend "azurerm" {
    storage_account_name = "sttfstateprins001"
    container_name       = "tfstate"
    key                  = "terraform.tfstate"
  }
}
```

### Q13. What is the purpose of the `key` argument?

It specifies the Blob name used to store the Terraform State inside the Blob Container.

### Q14. What is the purpose of `terraform init`?

It initializes the Terraform working directory and configures the backend and providers.

### Q15. How do you migrate Local State to Remote State?

Add the remote backend configuration and run:

```bash
terraform init -migrate-state
```

### Q16. How does AzureRM Backend locking work?

It uses Azure Blob Storage's native lease capabilities to lock the state Blob during relevant Terraform operations.

### Q17. Is state locking automatic?

Yes. The AzureRM Backend handles locking automatically for supported state operations.

### Q18. What is `-lock-timeout`?

It specifies how long Terraform should wait to acquire a state lock.

Example:

```bash
terraform apply -lock-timeout=5m
```

### Q19. What is `terraform force-unlock`?

It manually removes a state lock when an operation has been interrupted and the lock is confirmed to be stale.

### Q20. What is Blob Versioning?

Blob Versioning maintains previous versions of a Blob when it is updated or overwritten.

## Scenario-Based Questions

### Q21. Two DevOps engineers run Terraform Apply simultaneously. What happens?

With a shared locking-capable backend, one operation acquires the lock. The other must wait or fail after its configured lock timeout.

### Q22. What happens if the local machine crashes during Terraform Apply?

The remote state remains stored in Azure Storage. However, the infrastructure operation may have partially completed, so the team must inspect the lock and infrastructure before retrying.

### Q23. What happens if an engineer accidentally deletes the local Terraform project?

The remote state remains available in Azure Blob Storage, provided the Storage Account and Blob have not been deleted.

### Q24. What happens if the Storage Account is deleted?

Terraform may lose access to its remote state. Recovery depends on available backups, soft-delete protection, replication, and other configured recovery mechanisms.

### Q25. Can we use Terraform input variables inside the Backend block?

No. Backend configuration is initialized before normal Terraform input variables are evaluated.

### Q26. Does Remote State automatically encrypt sensitive information?

Azure Storage provides encryption at rest, but you must still protect access to the state. Remote State can contain sensitive values.

### Q27. Is Blob Versioning the same as Terraform State Locking?

No. Versioning preserves previous Blob versions. Locking prevents conflicting operations from modifying the state simultaneously.

### Q28. Does restoring an older State file restore Azure resources?

No. Restoring state changes Terraform's recorded view of infrastructure. It does not automatically reverse changes in Azure.

### Q29. Why should we avoid `-lock=false`?

It disables locking for that operation and may allow concurrent state modifications.

### Q30. What is the recommended authentication approach for CI/CD?

Use a secure identity-based method such as OpenID Connect/workload identity federation or managed identity, with least-privilege permissions.

---

# Section 20 – Practical Checklist

## Azure Storage Account

- [ ] Create Resource Group.
- [ ] Create Storage Account.
- [ ] Verify Storage Account.
- [ ] Create Blob Container.
- [ ] Assign Storage Blob Data Contributor.
- [ ] Enable Blob Versioning.
- [ ] Enable Blob Soft Delete.
- [ ] Verify Blob Container.

## Terraform Backend

- [ ] Create Terraform project.
- [ ] Configure AzureRM Backend.
- [ ] Configure AzureRM Provider.
- [ ] Configure Subscription ID.
- [ ] Authenticate using Azure CLI.
- [ ] Run `terraform init`.
- [ ] Run `terraform validate`.
- [ ] Run `terraform plan`.
- [ ] Run `terraform apply`.

## Remote State and Locking

- [ ] Verify `terraform.tfstate` in Azure Blob Storage.
- [ ] Run `terraform state list`.
- [ ] Run `terraform state show`.
- [ ] Understand automatic state locking.
- [ ] Understand lock timeout.
- [ ] Understand force unlock.
- [ ] Understand Blob Versioning.
- [ ] Verify Blob versions.

## Cleanup

- [ ] Destroy Terraform-managed resources.
- [ ] Verify Resource Group deletion.
- [ ] Preserve remote state if still required.
- [ ] Migrate state before removing the backend, if required.
- [ ] Delete backend resources only after verifying recovery and migration requirements.

---

# Section 20 – Final Revision

| Lesson | Topic | Main Learning |
|---|---|---|
| 108 | Remote State Storage and Locking Introduction | Local State, Remote State, Locking |
| 109 | Create Azure Storage Account and Container | Azure Storage and Blob Container |
| 110 | Create Terraform Backend Block | Configure AzureRM Backend |
| 111 | Verify Remote State and Locking | Test Blob Storage and Locking |
| 112 | State File Versioning and Cleanup | Blob Versioning and Safe Cleanup |

## Most Important Commands

```bash
az login
```

```bash
az account show --output table
```

```bash
az group create --name rg-terraform-state --location australiaeast
```

```bash
terraform init
```

```bash
terraform init -migrate-state
```

```bash
terraform fmt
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
terraform state list
```

```bash
terraform state show azurerm_resource_group.example
```

```bash
terraform destroy
```

## Final Concept to Remember

**Local State:** Terraform stores state on the developer's machine.

**Remote State:** Terraform stores state in a centralized remote backend.

**State Locking:** Prevents conflicting Terraform operations from modifying the same state simultaneously.

**Azure Blob Versioning:** Helps recover earlier versions of the Terraform State Blob.

**AzureRM Backend:** Connects Terraform to Azure Blob Storage and provides remote state storage and locking.

These concepts are essential when working with Terraform in real-world DevOps teams, shared infrastructure projects, and CI/CD pipelines.