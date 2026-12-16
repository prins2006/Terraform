# Section 10: Terraform Meta-Argument depends_on

## Course Topics

1. Step-00: All Meta-Arguments Introduction
2. Step-01: Introduction to Meta-Argument depends_on
3. Step-02: Execute TF Commands without depends_on and Understand Terraform Behaviour
4. Step-03: Execute TF Commands with depends_on and Understand Terraform Behaviour

---

# 41. Step-00: All Meta-Arguments Introduction

## 1. What are Terraform Meta-Arguments?

Meta-arguments are special arguments provided by Terraform that control how resources behave.

They are different from normal resource arguments.

For example:

```hcl
resource "azurerm_resource_group" "demo" {
  name     = "rg-terraform-demo"
  location = "Australia East"
}
```

Here:

- `name` is a normal resource argument.
- `location` is a normal resource argument.

Meta-arguments control Terraform's resource management behaviour.

## 2. Important Terraform Meta-Arguments

| Meta-Argument | Purpose |
|---|---|
| `depends_on` | Defines an explicit dependency between resources |
| `count` | Creates multiple instances of a resource |
| `for_each` | Creates multiple instances using a map or set |
| `provider` | Selects a specific provider configuration |
| `lifecycle` | Controls resource lifecycle behaviour |

## 3. Understand Each Meta-Argument

### A. depends_on

It tells Terraform that one resource must be managed before another resource.

Example:

```hcl
resource "terraform_data" "first" {
  input = "First resource"
}

resource "terraform_data" "second" {
  input = "Second resource"

  depends_on = [
    terraform_data.first
  ]
}
```

Terraform creates `first` before `second`.

### B. count

It creates multiple instances of a resource.

Example:

```hcl
resource "azurerm_resource_group" "demo" {
  count    = 2
  name     = "rg-demo-${count.index}"
  location = "Australia East"
}
```

Terraform creates two Resource Groups:

```text
rg-demo-0
rg-demo-1
```

### C. for_each

It creates multiple resource instances using a map or set.

Example:

```hcl
variable "resource_groups" {
  default = ["dev", "test", "prod"]
}

resource "azurerm_resource_group" "demo" {
  for_each = toset(var.resource_groups)

  name     = "rg-${each.value}"
  location = "Australia East"
}
```

Terraform creates:

```text
rg-dev
rg-test
rg-prod
```

### D. provider

It selects which provider configuration a resource should use.

Example:

```hcl
provider "azurerm" {
  alias    = "india"
  features {}
}
```

Use the provider alias:

```hcl
resource "azurerm_resource_group" "india" {
  provider = azurerm.india

  name     = "rg-india"
  location = "Central India"
}
```

### E. lifecycle

It controls how Terraform creates, updates, replaces, and deletes resources.

Example:

```hcl
resource "azurerm_resource_group" "demo" {
  name     = "rg-lifecycle-demo"
  location = "Australia East"

  lifecycle {
    prevent_destroy = true
  }
}
```

`prevent_destroy = true` prevents Terraform from destroying the resource while that lifecycle rule remains in the configuration.

## 4. Normal Arguments vs Meta-Arguments

| Normal Arguments | Meta-Arguments |
|---|---|
| Configure the actual resource | Control Terraform behaviour |
| `name` | `depends_on` |
| `location` | `count` |
| `address_space` | `for_each` |
| `account_tier` | `provider` |
| `replication_type` | `lifecycle` |

## 5. Important Interview Point

**Meta-arguments are not specific to Azure.**

They are Terraform language features that can be used with supported resource and module blocks.

---

# 42. Step-01: Introduction to Meta-Argument depends_on

## 1. What is depends_on?

`depends_on` is a Terraform meta-argument used to define an explicit dependency between resources or modules.

It tells Terraform:

"Complete the dependency before creating or managing this resource."

Example:

```hcl
resource "terraform_data" "database" {
  input = "Database setup"
}

resource "terraform_data" "application" {
  input = "Application setup"

  depends_on = [
    terraform_data.database
  ]
}
```

Terraform understands:

1. Create the database resource.
2. Then create the application resource.

## 2. Why do we need depends_on?

Terraform automatically identifies many dependencies through resource references.

However, sometimes a resource depends on another resource even though it does not directly reference one of its attributes.

In that situation, Terraform might not understand the required order.

We use `depends_on` to communicate that relationship.

## 3. Understand Implicit Dependency

An implicit dependency is automatically detected by Terraform through references.

Example:

```hcl
resource "azurerm_resource_group" "demo" {
  name     = "rg-depends-demo"
  location = "Australia East"
}

resource "azurerm_virtual_network" "demo_vnet" {
  name                = "vnet-depends-demo"
  location            = azurerm_resource_group.demo.location
  resource_group_name = azurerm_resource_group.demo.name
  address_space       = ["10.0.0.0/16"]
}
```

Look at this reference:

```hcl
resource_group_name = azurerm_resource_group.demo.name
```

Terraform automatically understands that the Virtual Network depends on the Resource Group.

Therefore, the creation order is:

```text
Resource Group
      |
      v
Virtual Network
```

We do not need to write `depends_on` here.

## 4. Understand Explicit Dependency

An explicit dependency is manually defined using `depends_on`.

Example:

```hcl
resource "terraform_data" "database" {
  input = "Database"
}

resource "terraform_data" "application" {
  input = "Application"

  depends_on = [
    terraform_data.database
  ]
}
```

Here, the application resource does not reference any attribute of the database resource.

We explicitly tell Terraform that the database must be created first.

## 5. Difference Between Implicit and Explicit Dependency

| Implicit Dependency | Explicit Dependency |
|---|---|
| Terraform detects it automatically | Developer defines it manually |
| Uses resource references | Uses `depends_on` |
| No need to write `depends_on` | Requires `depends_on` |
| Preferred when a reference already expresses the dependency | Used when a dependency cannot be inferred |

## 6. depends_on Syntax

```hcl
depends_on = [
  RESOURCE_TYPE.LOCAL_NAME
]
```

Example:

```hcl
depends_on = [
  azurerm_resource_group.demo
]
```

You can also specify multiple dependencies:

```hcl
depends_on = [
  azurerm_resource_group.demo,
  azurerm_virtual_network.demo_vnet
]
```

Terraform must complete those dependencies before managing the dependent resource.

## 7. Real-World Scenario

Imagine you have an Azure application that uses a Storage Account.

You create:

1. A user-assigned managed identity.
2. A Storage Account.
3. A role assignment that grants the identity access to the Storage Account.
4. An application workload that needs that permission when it starts.

The application workload may reference the managed identity, but that reference alone does not tell Terraform that the role assignment must be completed first.

An explicit dependency can express this operational requirement.

Conceptually:

```hcl
resource "some_application_workload" "demo" {
  # Application configuration

  depends_on = [
    azurerm_role_assignment.storage_access
  ]
}
```

The example illustrates the dependency relationship; `some_application_workload` is a placeholder, not an actual AzureRM resource type.

## 8. Important Rules

- Use `depends_on` only when necessary.
- Prefer implicit dependencies through resource references.
- Do not add unnecessary dependencies.
- Terraform uses a dependency graph to determine execution order.
- Dependencies affect both creation and destruction order.

---

# 43. Step-02: Execute TF Commands without depends_on and Understand Terraform Behaviour

In this practical, we will understand how Terraform behaves when a dependency is not explicitly defined.

## 1. Understand the Scenario

Suppose we have two resources:

- Resource A: Database setup.
- Resource B: Application setup.

We want the database setup to happen before the application setup.

However, Terraform does not know about this relationship because there is no reference or explicit dependency.

For demonstration, we will use Terraform's built-in `terraform_data` resource.

This example demonstrates Terraform execution ordering. It does not create an actual Azure database or application.

## 2. Create a Project

```bash
mkdir terraform-depends-on-lab && cd terraform-depends-on-lab
```

Create `main.tf`:

```hcl
terraform {
  required_version = ">= 1.5.0"
}

resource "terraform_data" "database" {
  input = "Database setup"
}

resource "terraform_data" "application" {
  input = "Application setup"
}
```

Notice that we have not added `depends_on`.

## 3. Initialize Terraform

```bash
terraform init
```

Terraform initializes the project.

## 4. Validate Configuration

```bash
terraform validate
```

This checks whether the Terraform configuration is valid.

## 5. Generate Terraform Plan

```bash
terraform plan
```

Terraform identifies two new resources.

Expected summary:

```text
Plan: 2 to add, 0 to change, 0 to destroy.
```

## 6. Apply the Configuration

```bash
terraform apply
```

Enter `yes` after reviewing the plan.

Terraform creates both resources.

## 7. Understand Terraform Behaviour without depends_on

Terraform creates a dependency graph.

Because the two resources have no references or explicit dependencies, Terraform considers them independent.

It may create them in parallel.

Important:

Terraform does not guarantee that the database resource will be created first just because it appears first in the file.

Terraform uses the dependency graph, not the order of resource blocks in the file.

## 8. Visualize the Behaviour

Without dependency:

```text
       Terraform
           |
      -------------
      |           |
      v           v
   Database   Application
```

Both resources can be created independently.

Their execution order is not guaranteed.

## 9. Inspect Terraform State

```bash
terraform state list
```

Expected resources:

```text
terraform_data.application
terraform_data.database
```

Inspect database:

```bash
terraform state show terraform_data.database
```

Inspect application:

```bash
terraform state show terraform_data.application
```

## 10. Important Observation

Even though the database block is written first, Terraform does not guarantee that it will be created first.

This is because there is no dependency between the resources.

This is the key concept demonstrated in this lesson.

---

# 44. Step-03: Execute TF Commands with depends_on and Understand Terraform Behaviour

Now we will modify the previous practical and add `depends_on`.

## 1. Understand the Requirement

We want:

1. Database setup to complete first.
2. Application setup to happen after the database setup.

To achieve this, we use `depends_on`.

## 2. Update main.tf

Replace the previous configuration with:

```hcl
terraform {
  required_version = ">= 1.5.0"
}

resource "terraform_data" "database" {
  input = "Database setup"
}

resource "terraform_data" "application" {
  input = "Application setup"

  depends_on = [
    terraform_data.database
  ]
}
```

## 3. Understand the depends_on Block

```hcl
depends_on = [
  terraform_data.database
]
```

This tells Terraform that the application resource depends on the database resource.

Therefore:

- Terraform creates the database first.
- Terraform waits for the database resource operation to complete.
- Terraform then creates the application resource.

## 4. Generate the Terraform Plan

```bash
terraform plan
```

Terraform identifies the dependency.

Expected summary:

```text
Plan: 0 to add, 0 to change, 0 to destroy.
```

Why zero changes?

Because we already created both resources in the previous practical.

We have only added a dependency relationship. We have not changed their actual resource inputs.

## 5. Understand How to Observe the Dependency

Use:

```bash
terraform graph
```

This generates a representation of Terraform's dependency graph in DOT format.

You can save it:

```bash
terraform graph > dependency-graph.dot
```

The graph includes Terraform's internal nodes as well as the resource dependency.

You can inspect it:

```bash
cat dependency-graph.dot
```

The important relationship is:

```text
terraform_data.database
          |
          v
terraform_data.application
```

## 6. Apply the Configuration

```bash
terraform apply
```

Terraform may report:

```text
No changes. Your infrastructure matches the configuration.
```

This is expected because the resources already exist and their configuration has not changed.

The dependency relationship is still recorded in Terraform's configuration and used when planning future operations.

## 7. Demonstrate the Dependency During Creation

To observe the creation order again, destroy the resources:

```bash
terraform destroy
```

Enter `yes`.

Now recreate them:

```bash
terraform apply
```

Enter `yes`.

Terraform must create the database resource before the application resource.

The dependency graph controls the order, regardless of the order in which resource blocks are written.

## 8. Visualize the Behaviour with depends_on

```text
        Terraform
            |
            v
        Database
            |
            v
       Application
```

The application depends on the database.

Terraform must complete the database operation first.

## 9. Compare Without and With depends_on

| Without depends_on | With depends_on |
|---|---|
| No explicit relationship | Explicit relationship |
| Resources may run in parallel | Dependent resource waits |
| Execution order is not guaranteed | Dependency order is guaranteed |
| Terraform cannot infer the operational dependency | Developer communicates the dependency |

## 10. Clean Up

Run:

```bash
terraform destroy
```

Enter `yes`.

Verify the state:

```bash
terraform state list
```

If the resources have been destroyed successfully, Terraform should show no managed resources.

---

# 45. Complete Practical: Understanding depends_on with Azure

## 1. Real-World Azure Scenario

Imagine an application workload uses a Storage Account.

A user-assigned managed identity needs permission to access the Storage Account.

The Terraform resources are:

```text
Storage Account
      |
      |
Role Assignment
      |
      v
Application Workload
```

The role assignment grants the identity permission to access the Storage Account.

If the application workload must start only after the permission assignment is completed, we can use `depends_on`.

## 2. Example Role Assignment

The following is an illustrative AzureRM resource configuration:

```hcl
resource "azurerm_role_assignment" "storage_access" {
  scope                = azurerm_storage_account.demo.id
  role_definition_name = "Storage Blob Data Reader"
  principal_id         = azurerm_user_assigned_identity.demo.principal_id
}
```

This grants the managed identity the Storage Blob Data Reader role on the Storage Account.

## 3. Application Dependency

A dependent application workload can use:

```hcl
depends_on = [
  azurerm_role_assignment.storage_access
]
```

This ensures Terraform completes the role assignment operation before creating or updating that dependent resource.

Important:

Azure role assignments may take time to propagate. Terraform completing the role assignment API operation does not always mean that every Azure service can immediately use the permission.

## 4. Understand the Difference

The application may already reference the managed identity.

That reference creates a dependency on the identity itself.

However, it does not automatically create a dependency on every role assignment associated with that identity.

This is a good example of when `depends_on` can be useful.

---

# 46. Common Mistakes and Troubleshooting

## Mistake 1: Using depends_on unnecessarily

Example:

```hcl
resource "azurerm_resource_group" "demo" {
  name     = "rg-demo"
  location = "Australia East"
}

resource "azurerm_virtual_network" "demo_vnet" {
  name                = "vnet-demo"
  location            = azurerm_resource_group.demo.location
  resource_group_name = azurerm_resource_group.demo.name
  address_space       = ["10.0.0.0/16"]

  depends_on = [
    azurerm_resource_group.demo
  ]
}
```

Here, `depends_on` is unnecessary because Terraform already detects the dependency through the Resource Group references.

Better:

```hcl
resource "azurerm_virtual_network" "demo_vnet" {
  name                = "vnet-demo"
  location            = azurerm_resource_group.demo.location
  resource_group_name = azurerm_resource_group.demo.name
  address_space       = ["10.0.0.0/16"]
}
```

## Mistake 2: Incorrect resource reference

Incorrect:

```hcl
depends_on = [
  database
]
```

Correct:

```hcl
depends_on = [
  terraform_data.database
]
```

Use the complete Terraform resource address.

## Mistake 3: Assuming file order controls execution

Incorrect understanding:

"The first resource block will always execute first."

Correct understanding:

"Terraform uses its dependency graph to determine execution order."

## Mistake 4: Expecting depends_on to guarantee application readiness

`depends_on` guarantees Terraform operation ordering. It does not guarantee that an external service is fully initialized, healthy, or ready to accept traffic.

For readiness, you may also need health checks, retry logic, or application-level waiting.

---

# 47. Interview Questions and Answers

### Q1. What are Terraform meta-arguments?

Meta-arguments control how Terraform manages resources and modules.

Examples include `depends_on`, `count`, `for_each`, `provider`, and `lifecycle`.

### Q2. What is depends_on?

It is a Terraform meta-argument used to define explicit dependencies between resources or modules.

### Q3. Why do we use depends_on?

We use it when Terraform cannot automatically detect an operational dependency through resource references.

### Q4. What is an implicit dependency?

An implicit dependency is automatically detected by Terraform when one resource references another resource's attributes.

### Q5. What is an explicit dependency?

An explicit dependency is manually defined using `depends_on`.

### Q6. What is the difference between implicit and explicit dependency?

Implicit dependencies are automatically detected through references. Explicit dependencies are manually declared using `depends_on`.

### Q7. Does Terraform execute resources according to their order in the .tf file?

No. Terraform determines execution order using its dependency graph.

### Q8. Can Terraform create independent resources in parallel?

Yes. Terraform can create independent resources in parallel, subject to its execution settings and provider behaviour.

### Q9. Can we use multiple resources inside depends_on?

Yes.

Example:

```hcl
depends_on = [
  azurerm_resource_group.demo,
  azurerm_virtual_network.demo_vnet
]
```

### Q10. Does depends_on work during resource destruction?

Yes. Terraform reverses the dependency order for destruction so that dependent resources are destroyed before their dependencies.

### Q11. What happens if we add depends_on to resources that are already created?

Terraform uses the dependency when planning future operations. If no infrastructure changes are needed, adding the dependency alone generally does not recreate the resources.

### Q12. Which command shows the Terraform dependency graph?

```bash
terraform graph
```

### Q13. Should we use depends_on everywhere?

No. Prefer implicit dependencies. Use explicit dependencies only when Terraform cannot infer the required relationship.

### Q14. Does depends_on guarantee that an application is fully ready?

No. It guarantees Terraform operation ordering, not application or service readiness.

---

# 48. Quick Revision

| Topic | Meaning |
|---|---|
| Meta-Arguments | Control Terraform resource behaviour |
| `depends_on` | Defines explicit dependencies |
| `count` | Creates multiple resource instances |
| `for_each` | Creates instances from a map or set |
| `provider` | Selects provider configuration |
| `lifecycle` | Controls resource lifecycle |
| Implicit Dependency | Automatically detected using references |
| Explicit Dependency | Manually configured using `depends_on` |
| `terraform graph` | Displays dependency graph |
| Parallel Execution | Independent resources may execute in parallel |
| Dependency Order | Dependencies are managed before dependent resources |

# 49. Practice Checklist

## Meta-Arguments

- [ ] Understand Terraform meta-arguments.
- [ ] Understand `depends_on`.
- [ ] Understand `count`.
- [ ] Understand `for_each`.
- [ ] Understand `provider`.
- [ ] Understand `lifecycle`.

## Dependency Concepts

- [ ] Understand implicit dependency.
- [ ] Understand explicit dependency.
- [ ] Understand why Terraform uses a dependency graph.
- [ ] Understand why file order does not determine execution order.
- [ ] Understand parallel resource creation.
- [ ] Understand reverse dependency order during destruction.

## Practical Lab

- [ ] Create two independent `terraform_data` resources.
- [ ] Run `terraform init`.
- [ ] Run `terraform plan`.
- [ ] Run `terraform apply`.
- [ ] Inspect resources using `terraform state list`.
- [ ] Add `depends_on`.
- [ ] Generate the dependency graph using `terraform graph`.
- [ ] Destroy and recreate resources to observe the dependency order.
- [ ] Clean up using `terraform destroy`.

---

# 50. Most Important Interview Point

**When should you use depends_on?**

Use `depends_on` when one resource must be managed before another resource, but Terraform cannot automatically detect that relationship through resource references.

**Remember:**

- Prefer implicit dependencies.
- Use explicit dependencies only when required.
- Terraform executes resources using its dependency graph, not the order of blocks in `.tf` files.
- Independent resources can be created in parallel.
- `depends_on` controls Terraform ordering, not application readiness.