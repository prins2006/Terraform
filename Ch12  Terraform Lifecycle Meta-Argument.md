# Section 14: Terraform Lifecycle Meta-Argument

## Course Topics

1. Step-01: Lifecycle Meta-Argument Introduction
2. Step-02: Explore Default Resource Behavior – Delete and Recreate Resource
3. Step-03: Lifecycle Meta-Argument create_before_destroy Demo
4. Step-04: Lifecycle Meta-Argument prevent_destroy Demo
5. Step-05: Without Lifecycle Meta-Argument ignore_changes – Understand Terraform Behavior
6. Step-06: Lifecycle Meta-Argument ignore_changes Demo

---

# 88. Step-01: Lifecycle Meta-Argument Introduction

## 1. What is the Lifecycle Meta-Argument?

In Terraform, the `lifecycle` meta-argument controls how Terraform manages the lifecycle of a resource.

It helps us control what happens when:

- A resource needs to be replaced.
- A resource is going to be deleted.
- Someone manually changes a resource in Azure Portal.
- Terraform detects configuration differences.
- We want to protect important resources from accidental deletion.

The `lifecycle` block is written inside a resource block.

### Syntax

```hcl
resource "resource_type" "resource_name" {
  # Resource configuration

  lifecycle {
    # Lifecycle rules
  }
}
```

## 2. Three Important Lifecycle Arguments

| Lifecycle argument | Meaning |
|---|---|
| `create_before_destroy` | Create the replacement resource before destroying the old resource. |
| `prevent_destroy` | Prevent Terraform from destroying the resource while this rule remains in configuration. |
| `ignore_changes` | Ignore changes to specified resource attributes during normal planning. |

## 3. Understand Each Lifecycle Argument

### A. create_before_destroy

By default, some resource changes require Terraform to destroy the existing resource and then create a replacement.

With `create_before_destroy = true`, Terraform attempts to create the replacement first and destroy the old resource afterward.

```hcl
lifecycle {
  create_before_destroy = true
}
```

### B. prevent_destroy

This protects a resource from accidental destruction through Terraform.

```hcl
lifecycle {
  prevent_destroy = true
}
```

If Terraform plans to destroy or replace that resource, it will return an error while this rule is present in the configuration.

### C. ignore_changes

Sometimes someone manually updates a resource through Azure Portal, and Terraform detects that the actual configuration is different from the Terraform configuration.

If we want Terraform to ignore selected attributes, we can use `ignore_changes`.

```hcl
lifecycle {
  ignore_changes = [
    tags
  ]
}
```

This tells Terraform to ignore changes to the `tags` attribute when planning updates.

---

# 89. Step-02: Explore Default Resource Behavior – Delete and Recreate Resource

## 1. Understand Default Terraform Behavior

By default, Terraform manages resources according to the configuration and the provider's resource schema.

When you change an attribute, Terraform determines whether it can update the existing resource or must replace it.

There are two important operations:

**A. Update in-place**

Terraform updates the existing resource without deleting it.

Example:

```text
Before:
Resource Group: rg-dev
Location: Australia East

After:
Resource Group: rg-dev
Tags: Environment = Development
```

If the provider supports the tag update in-place, Terraform updates the existing Resource Group.

**B. Destroy and recreate**

Some attributes cannot be changed on an existing resource. Terraform must replace the resource.

Example:

```text
Existing Resource Group
        |
        v
   Destroy old RG
        |
        v
   Create new RG
```

This is the default replacement order when no lifecycle rule changes it.

## 2. Practical: Create an Azure Resource Group

Create a project:

```bash
mkdir terraform-lifecycle-default && cd terraform-lifecycle-default
```

Create `main.tf`:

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
  name     = "rg-lifecycle-old"
  location = "Australia East"

  tags = {
    Environment = "Development"
  }
}
```

## 3. Initialize Terraform

```bash
az login
```

Select your subscription:

```bash
az account set --subscription "Azure subscription 1"
```

Set the subscription ID for the AzureRM provider:

```bash
export ARM_SUBSCRIPTION_ID=$(az account show --query id --output tsv)
```

Initialize:

```bash
terraform init
```

Validate:

```bash
terraform validate
```

Create the resource:

```bash
terraform apply
```

Review the plan and enter `yes`.

## 4. Verify the Resource Group

```bash
az group show --name rg-lifecycle-old --output table
```

## 5. Change the Resource Group Name

Now update `main.tf`:

```hcl
resource "azurerm_resource_group" "demo" {
  name     = "rg-lifecycle-new"
  location = "Australia East"

  tags = {
    Environment = "Development"
  }
}
```

Run:

```bash
terraform plan
```

Terraform detects that the Resource Group name requires replacement.

The normal replacement sequence is:

```text
Destroy rg-lifecycle-old
          |
          v
Create rg-lifecycle-new
```

The exact plan symbols and replacement details are shown in Terraform's output.

## 6. Apply the Changes

```bash
terraform apply
```

Confirm the plan.

Verify:

```bash
az group list --output table
```

The new Resource Group should exist, and the old one should be removed.

### Important Point

Changing the name of an Azure Resource Group requires replacement.

This example demonstrates Terraform's default replacement behavior. In a production environment, remember that destroying a Resource Group can also affect the resources inside it.

---

# 90. Step-03: Lifecycle Meta-Argument create_before_destroy Demo

## 1. What is create_before_destroy?

`create_before_destroy` changes the replacement order.

Default behavior:

```text
Destroy old resource
        |
        v
Create new resource
```

With `create_before_destroy = true`:

```text
Create new resource
        |
        v
Destroy old resource
```

This can help reduce downtime during resource replacement.

## 2. Syntax

```hcl
lifecycle {
  create_before_destroy = true
}
```

## 3. Practical: Azure Resource Group

Create a project:

```bash
mkdir terraform-create-before-destroy && cd terraform-create-before-destroy
```

Create `main.tf`:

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
  name     = "rg-cbd-old"
  location = "Australia East"

  tags = {
    Environment = "Development"
  }

  lifecycle {
    create_before_destroy = true
  }
}
```

## 4. Initialize and Apply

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

## 5. Change the Resource Group Name

Update:

```hcl
resource "azurerm_resource_group" "demo" {
  name     = "rg-cbd-new"
  location = "Australia East"

  tags = {
    Environment = "Development"
  }

  lifecycle {
    create_before_destroy = true
  }
}
```

Run:

```bash
terraform plan
```

Terraform plans to create the new Resource Group before destroying the old one.

Expected replacement sequence:

```text
1. Create rg-cbd-new
2. Destroy rg-cbd-old
```

Apply:

```bash
terraform apply
```

## 6. Real-World Scenario

Suppose your application is running on an infrastructure resource that must be replaced.

If Terraform destroys the old resource first, your application might experience downtime.

With `create_before_destroy`, Terraform can create the replacement before removing the old resource.

This can help maintain availability, provided the old and new resources can coexist.

## 7. Important Limitations

`create_before_destroy` does not guarantee zero downtime.

Consider these situations:

- The replacement resource must have a unique name.
- Azure must allow both resources to exist simultaneously.
- Dependent resources may need additional planning.
- Some resources cannot coexist because of naming or service restrictions.
- The application may still need traffic switching or health checks.

For example, two Azure Storage Accounts cannot have the same globally unique name. A replacement with the same name may therefore not be possible while the old account exists.

---

# 91. Step-04: Lifecycle Meta-Argument prevent_destroy Demo

## 1. What is prevent_destroy?

`prevent_destroy` is used to protect important infrastructure resources from accidental deletion through Terraform.

For example:

- Production databases.
- Important Storage Accounts.
- Production Resource Groups.
- Critical networking infrastructure.

Syntax:

```hcl
lifecycle {
  prevent_destroy = true
}
```

## 2. Practical: Protect an Azure Resource Group

Create a project:

```bash
mkdir terraform-prevent-destroy && cd terraform-prevent-destroy
```

Create `main.tf`:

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

resource "azurerm_resource_group" "production" {
  name     = "rg-production-protected"
  location = "Australia East"

  tags = {
    Environment = "Production"
  }

  lifecycle {
    prevent_destroy = true
  }
}
```

## 3. Initialize and Create the Resource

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

Confirm with `yes`.

## 4. Try to Destroy the Resource

Run:

```bash
terraform destroy
```

Terraform should return an error because `prevent_destroy = true` is configured.

Conceptually:

```text
Error: Instance cannot be destroyed

Resource has lifecycle.prevent_destroy set,
but the plan calls for this resource to be destroyed.
```

## 5. What Happens If We Change the Resource Name?

Suppose you update:

```hcl
name = "rg-production-new"
```

The Resource Group name requires replacement.

However, Terraform cannot replace the resource because replacement requires destroying the existing instance, and `prevent_destroy` blocks that operation.

## 6. Important Limitation of prevent_destroy

`prevent_destroy` is not a complete Azure security control.

It protects against Terraform-planned destruction only while the lifecycle rule remains in the configuration.

For example:

- If you remove the resource block and its lifecycle rule from configuration, Terraform can plan its destruction.
- If someone deletes the resource directly through Azure Portal, `prevent_destroy` cannot stop that action.
- If someone has sufficient Azure permissions, they can potentially delete the resource outside Terraform.

For stronger protection, consider Azure Resource Locks.

### Azure Resource Lock Example

A CanNotDelete lock protects an Azure Resource Group from deletion through supported Azure management operations.

Create a lock:

```bash
az lock create --name DoNotDelete --lock-type CanNotDelete --resource-group rg-production-protected
```

List locks:

```bash
az lock list --resource-group rg-production-protected --output table
```

Delete the lock when authorized:

```bash
az lock delete --name DoNotDelete --resource-group rg-production-protected
```

**Remember:** Terraform `prevent_destroy` and Azure Resource Locks are different protection mechanisms. They can be used together.

---

# 92. Step-05: Without Lifecycle Meta-Argument ignore_changes – Understand Terraform Behavior

## 1. What is ignore_changes?

`ignore_changes` tells Terraform to ignore changes to selected resource attributes when it compares the configuration with the actual resource.

This is useful when some resource attributes are managed outside Terraform.

Example:

Your Terraform configuration creates an Azure Resource Group with:

```hcl
tags = {
  Environment = "Development"
  Owner       = "DevOps"
}
```

Later, another team updates the `Owner` tag through Azure Portal:

```text
Owner = Cloud-Team
```

Terraform detects that the actual tag value differs from the configuration.

If the tag is managed by another team, you may not want Terraform to overwrite that change.

## 2. Practical Without ignore_changes

Create a project:

```bash
mkdir terraform-ignore-changes-default && cd terraform-ignore-changes-default
```

Create `main.tf`:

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
  name     = "rg-ignore-demo"
  location = "Australia East"

  tags = {
    Environment = "Development"
    Owner       = "DevOps"
  }
}
```

## 3. Create the Resource Group

```bash
terraform init
```

```bash
terraform apply
```

Verify the tags:

```bash
az group show --name rg-ignore-demo --query tags --output json
```

Expected:

```json
{
  "Environment": "Development",
  "Owner": "DevOps"
}
```

## 4. Manually Change the Tag in Azure

Run:

```bash
az group update --name rg-ignore-demo --set tags.Owner=Cloud-Team
```

Verify:

```bash
az group show --name rg-ignore-demo --query tags --output json
```

Expected:

```json
{
  "Environment": "Development",
  "Owner": "Cloud-Team"
}
```

## 5. Run Terraform Plan

```bash
terraform plan
```

Terraform detects that the actual `Owner` tag is different from the configuration.

It may propose changing the tag back to:

```text
Owner = DevOps
```

If you apply the plan, Terraform will attempt to restore the configured value.

This is the normal behavior when the attribute is managed by Terraform and no ignore rule is configured.

---

# 93. Step-06: Lifecycle Meta-Argument ignore_changes Demo

Now we will use `ignore_changes` to ignore the `Owner` tag.

## 1. Update main.tf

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
  name     = "rg-ignore-demo"
  location = "Australia East"

  tags = {
    Environment = "Development"
    Owner       = "DevOps"
  }

  lifecycle {
    ignore_changes = [
      tags["Owner"]
    ]
  }
}
```

## 2. Understand the Configuration

```hcl
lifecycle {
  ignore_changes = [
    tags["Owner"]
  ]
}
```

This means:

- Terraform continues managing the Resource Group.
- Terraform continues managing the `Environment` tag.
- Terraform ignores changes to the `Owner` tag during normal planning.

## 3. Apply the Configuration

```bash
terraform plan
```

```bash
terraform apply
```

## 4. Manually Change Owner Tag Again

```bash
az group update --name rg-ignore-demo --set tags.Owner=Cloud-Team
```

Check the actual tag:

```bash
az group show --name rg-ignore-demo --query tags --output json
```

Expected:

```json
{
  "Environment": "Development",
  "Owner": "Cloud-Team"
}
```

## 5. Run Terraform Plan

```bash
terraform plan
```

Terraform should not propose changing the `Owner` tag back to `DevOps`, because that attribute is ignored.

## 6. What If We Change Environment Tag?

Run:

```bash
az group update --name rg-ignore-demo --set tags.Environment=Production
```

Now run:

```bash
terraform plan
```

Terraform can detect the `Environment` tag difference because only the `Owner` tag is ignored.

It can propose restoring:

```text
Environment = Development
```

This is the important difference between ignoring one attribute and ignoring the complete resource.

## 7. Ignore All Changes

Terraform also supports:

```hcl
lifecycle {
  ignore_changes = all
}
```

This tells Terraform to ignore all resource attribute changes when planning updates to an existing resource.

Use this carefully.

It does not mean Terraform stops managing the resource completely. Terraform can still create and destroy the resource, subject to other lifecycle rules.

## 8. Real-World Scenario

Suppose your company has a DevOps team and a Security team.

The DevOps team manages infrastructure through Terraform.

The Security team manages a specific security tag through Azure Policy or another automation process.

You can configure:

```hcl
lifecycle {
  ignore_changes = [
    tags["SecurityOwner"]
  ]
}
```

This prevents Terraform from trying to overwrite that particular tag during normal planning.

**Important:** Use `ignore_changes` only when there is a clear reason for another process or team to manage the selected attribute. Otherwise, Terraform may not correct unwanted drift.

---

# 94. Difference Between All Three Lifecycle Arguments

| Feature | create_before_destroy | prevent_destroy | ignore_changes |
|---|---|---|---|
| Main purpose | Control replacement order | Protect from Terraform destruction | Ignore selected attribute differences |
| Creates replacement first | Yes | No | No |
| Prevents deletion | No | Yes, while configured | No |
| Ignores attribute changes | No | No | Yes |
| Common use case | Reduce replacement downtime | Protect important resources | Shared management of attributes |

## Quick Syntax Revision

### create_before_destroy

```hcl
lifecycle {
  create_before_destroy = true
}
```

### prevent_destroy

```hcl
lifecycle {
  prevent_destroy = true
}
```

### ignore_changes

```hcl
lifecycle {
  ignore_changes = [
    tags["Owner"]
  ]
}
```

### Ignore All Changes

```hcl
lifecycle {
  ignore_changes = all
}
```

---

# 95. Real-World DevOps Scenarios

## Scenario 1: Production Database

Your company has a production database that must not be accidentally deleted by Terraform.

Recommended:

```hcl
lifecycle {
  prevent_destroy = true
}
```

Also consider Azure Resource Locks, backups, and access controls.

## Scenario 2: Reduce Downtime During Replacement

Your application requires a replacement infrastructure resource.

You want Terraform to create the new resource before deleting the old one.

Recommended:

```hcl
lifecycle {
  create_before_destroy = true
}
```

Make sure both resources can exist simultaneously.

## Scenario 3: External Team Manages Tags

Your DevOps team manages Azure infrastructure, but the Security team updates a specific tag manually.

Recommended:

```hcl
lifecycle {
  ignore_changes = [
    tags["SecurityOwner"]
  ]
}
```

## Scenario 4: Shared Resource Management

An external automation process manages a particular resource attribute.

You want Terraform to ignore changes to that attribute.

Recommended: Use `ignore_changes` for the specific attribute.

## Scenario 5: Production Infrastructure Protection

You want to reduce the risk of accidental deletion of critical infrastructure.

Recommended combination:

- Terraform `prevent_destroy`.
- Azure Resource Locks.
- RBAC permissions.
- Backup and recovery strategy.

---

# 96. Important Terraform Lifecycle Notes

1. `create_before_destroy` changes the order of replacement.
2. `prevent_destroy` blocks Terraform-planned destruction while the rule remains configured.
3. `ignore_changes` ignores specified attributes during normal planning.
4. Lifecycle rules are written inside the resource block.
5. `prevent_destroy` does not stop someone from deleting a resource directly in Azure Portal.
6. `ignore_changes = all` should be used carefully.
7. `create_before_destroy` does not guarantee zero downtime.
8. Azure Resource Locks provide a separate protection layer.
9. Terraform lifecycle behavior depends on the provider's resource schema.
10. A resource replacement may affect dependent resources.

---

# 97. Interview Questions and Answers

### Q1. What is the Terraform lifecycle meta-argument?

It controls how Terraform creates, updates, replaces, and destroys resources.

### Q2. What are the three important lifecycle arguments?

- `create_before_destroy`
- `prevent_destroy`
- `ignore_changes`

### Q3. What is create_before_destroy?

It creates a replacement resource before destroying the existing resource.

### Q4. What is the default replacement behavior?

Terraform normally destroys the old resource before creating its replacement when the provider requires replacement and no lifecycle rule changes the order.

### Q5. What is prevent_destroy?

It prevents Terraform from planning to destroy a resource while `prevent_destroy = true` remains in its configuration.

### Q6. Does prevent_destroy protect resources from Azure Portal deletion?

No. It protects against Terraform-planned destruction, not direct deletion outside Terraform.

### Q7. How can we protect Azure resources from deletion?

We can use Azure Resource Locks with the `CanNotDelete` lock type, along with Terraform lifecycle protection.

### Q8. What is ignore_changes?

It tells Terraform to ignore changes to specified resource attributes during normal planning.

### Q9. Can we ignore a specific tag?

Yes.

```hcl
lifecycle {
  ignore_changes = [
    tags["Owner"]
  ]
}
```

### Q10. What is ignore_changes = all?

It tells Terraform to ignore all resource attribute changes when planning updates to an existing resource.

### Q11. Does ignore_changes stop Terraform from creating a resource?

No. Terraform can still create the resource.

### Q12. Does ignore_changes stop Terraform from destroying a resource?

No. It does not provide deletion protection.

### Q13. Does create_before_destroy guarantee zero downtime?

No. It only changes replacement order. Additional availability and traffic-management configurations may be required.

### Q14. Can create_before_destroy fail?

Yes. For example, when the old and new resources cannot coexist because they require the same unique name.

### Q15. Where do we write lifecycle configuration?

Inside a Terraform resource block.

### Q16. What happens if prevent_destroy is true and we change an attribute that requires replacement?

Terraform reports an error because replacing the resource requires destroying the existing instance.

### Q17. What is infrastructure drift?

Infrastructure drift occurs when the actual infrastructure differs from the Terraform configuration or expected state.

### Q18. Which lifecycle argument is useful when another team manages selected attributes?

`ignore_changes`.

### Q19. Which lifecycle argument is useful for protecting a production database?

`prevent_destroy`, combined with appropriate backup, access-control, and platform protection.

### Q20. What is the difference between prevent_destroy and ignore_changes?

`prevent_destroy` protects against Terraform-planned deletion, while `ignore_changes` ignores selected attribute differences during normal planning.

---

# 98. Practice Checklist

## Lifecycle Basics

- [ ] Understand the lifecycle meta-argument.
- [ ] Understand default resource replacement behavior.
- [ ] Understand update-in-place versus replacement.
- [ ] Understand where lifecycle blocks are written.

## create_before_destroy

- [ ] Create an Azure Resource Group.
- [ ] Change the Resource Group name.
- [ ] Add create_before_destroy.
- [ ] Review the replacement plan.
- [ ] Understand why old and new resources must coexist.

## prevent_destroy

- [ ] Create a protected Resource Group.
- [ ] Add prevent_destroy.
- [ ] Try terraform destroy.
- [ ] Understand the error.
- [ ] Learn about Azure Resource Locks.

## ignore_changes

- [ ] Create an Azure Resource Group with tags.
- [ ] Manually update a tag through Azure CLI.
- [ ] Run terraform plan without ignore_changes.
- [ ] Add ignore_changes for one tag.
- [ ] Update another tag and observe Terraform behavior.
- [ ] Understand ignore_changes = all.

---

# 99. Final Revision – Remember These Examples

### 1. Create Replacement First

```hcl
lifecycle {
  create_before_destroy = true
}
```

### 2. Protect Resource from Terraform Destruction

```hcl
lifecycle {
  prevent_destroy = true
}
```

### 3. Ignore a Specific Attribute

```hcl
lifecycle {
  ignore_changes = [
    tags["Owner"]
  ]
}
```

### 4. Ignore All Attribute Changes

```hcl
lifecycle {
  ignore_changes = all
}
```

**Most important interview explanation:**

Terraform lifecycle rules give us more control over infrastructure changes. `create_before_destroy` controls replacement order, `prevent_destroy` helps protect resources from accidental Terraform deletion, and `ignore_changes` allows selected attributes to be managed outside Terraform without Terraform continuously trying to overwrite them.