# Section 15: Terraform Input Variables – Complete Detailed Notes
## Continuation: Lessons 81–90

Topics:
- Azure MySQL Flexible Server and Database
- Structural Type: Object
- Structural Type: Tuple
- Collection Type: Set

---

# 81. Step-20: Terraform Input Variables – Create Azure MySQL Server Resources

## 1. Introduction

In this lesson, we learn how to create Azure Database for MySQL resources using Terraform.

Before starting, understand the difference between a MySQL Server and a MySQL Database.

### Azure MySQL Flexible Server

Azure Database for MySQL Flexible Server is a managed database service provided by Microsoft Azure.

Microsoft manages infrastructure-related tasks such as:
- Server provisioning
- Database platform maintenance
- Backups
- Availability options
- Server configuration

We manage:
- Database users and permissions
- Database schemas
- Database configuration
- Application connectivity
- Data and queries

### MySQL Server vs MySQL Database

| MySQL Server | MySQL Database |
|---|---|
| Provides the database server environment | Stores application tables and data |
| Has administrator credentials | Belongs to a server |
| Has compute and storage configuration | Has a database name, charset and collation |
| Can host multiple databases | Runs inside a MySQL server |

Example:

MySQL Server:
`prins-mysql-server`

Databases:
- `company_db`
- `employee_db`
- `student_db`

One server can host multiple databases.

## 2. Terraform Resources

For Azure MySQL Flexible Server, we use:

```hcl
azurerm_mysql_flexible_server
```

For creating a database inside the server, we use:

```hcl
azurerm_mysql_flexible_database
```

For controlling public access through firewall rules, we can use:

```hcl
azurerm_mysql_flexible_server_firewall_rule
```

## 3. Project Structure

```text
terraform-mysql-demo/
│
├── main.tf
├── variables.tf
├── outputs.tf
└── terraform.tfvars
```

## 4. Define Input Variables

### variables.tf

```hcl
variable "resource_group_name" {
  description = "Azure Resource Group name"
  type        = string
  default     = "rg-terraform-mysql"
}

variable "location" {
  description = "Azure deployment region"
  type        = string
  default     = "Australia East"
}

variable "mysql_server_name" {
  description = "Globally unique MySQL server name"
  type        = string
}

variable "mysql_admin_username" {
  description = "MySQL administrator username"
  type        = string
  default     = "mysqladminuser"
}

variable "mysql_admin_password" {
  description = "MySQL administrator password"
  type        = string
  sensitive   = true
}

variable "mysql_sku_name" {
  description = "MySQL Flexible Server SKU"
  type        = string
  default     = "B_Standard_B1ms"
}

variable "mysql_database_name" {
  description = "MySQL database name"
  type        = string
  default     = "company_db"
}

variable "client_ip_address" {
  description = "Public IP address allowed to connect to MySQL"
  type        = string
}
```

## 5. Create Azure Resource Group and MySQL Server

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

resource "azurerm_resource_group" "mysql_rg" {
  name     = var.resource_group_name
  location = var.location
}

resource "azurerm_mysql_flexible_server" "mysql_server" {
  name                   = var.mysql_server_name
  resource_group_name    = azurerm_resource_group.mysql_rg.name
  location               = azurerm_resource_group.mysql_rg.location
  administrator_login    = var.mysql_admin_username
  administrator_password = var.mysql_admin_password
  sku_name               = var.mysql_sku_name
  version                = "8.0.21"

  backup_retention_days = 7

  public_network_access = "Enabled"
}
```

### Explanation

**resource "azurerm_resource_group"**

Creates an Azure Resource Group.

**resource "azurerm_mysql_flexible_server"**

Creates an Azure MySQL Flexible Server.

**administrator_login**

Defines the MySQL administrator username.

**administrator_password**

Provides the administrator password.

**sku_name**

Defines the server compute SKU.

**version**

Specifies the MySQL server version.

**backup_retention_days**

Specifies how many days automated backups are retained.

**public_network_access**

Enables public network access, subject to firewall rules.

## 6. Configure the MySQL Firewall Rule

Enabling public network access does not mean every IP address can connect.

We must create an appropriate firewall rule.

Add this resource to `main.tf`:

```hcl
resource "azurerm_mysql_flexible_server_firewall_rule" "client_access" {
  name                = "allow-client-ip"
  resource_group_name = azurerm_resource_group.mysql_rg.name
  server_name         = azurerm_mysql_flexible_server.mysql_server.name

  start_ip_address = var.client_ip_address
  end_ip_address   = var.client_ip_address
}
```

### Explanation

- `start_ip_address`: Starting IP address allowed by the rule.
- `end_ip_address`: Ending IP address allowed by the rule.
- If both are the same, only that IP address is allowed.

For production, prefer private connectivity where possible. Avoid opening MySQL to the entire internet.

## 7. Provide Variable Values

### terraform.tfvars

```hcl
mysql_server_name     = "replace-with-a-unique-server-name"
mysql_admin_username  = "mysqladminuser"
mysql_database_name   = "company_db"
client_ip_address     = "REPLACE_WITH_YOUR_PUBLIC_IP"
```

Do not put the real password in a committed `.tfvars` file.

For a Linux terminal, set the password through an environment variable:

```bash
export TF_VAR_mysql_admin_password='Use-A-Strong-Test-Password!'
```

Replace the sample password with a strong password for your own lab.

## 8. Initialize Terraform

```bash
terraform init
```

This downloads the required AzureRM provider.

## 9. Validate Terraform Configuration

```bash
terraform validate
```

This checks Terraform configuration syntax and structure.

## 10. Generate Execution Plan

```bash
terraform plan
```

Review the plan before deploying.

## 11. Create Azure Resources

```bash
terraform apply
```

Enter `yes` after reviewing the plan.

Terraform creates:
1. Resource Group
2. MySQL Flexible Server
3. Firewall rule

## 12. Important Practical Notes

- MySQL server names must satisfy Azure naming requirements and be unique.
- The chosen SKU must be available in the selected Azure region.
- MySQL Flexible Server creation can take several minutes.
- Azure resources incur charges while running.
- A successful Terraform deployment does not automatically prove that a database client can connect.

---

# 82. Step-21: Terraform Input Variables – Create Azure MySQL DB, Test and CleanUp

## 1. Objective

In the previous lesson, we created an Azure MySQL Flexible Server.

Now we will create a database inside that server.

We will also:
- Verify the database.
- Test connectivity.
- Clean up the resources.

## 2. What is a MySQL Database?

A database is a logical container that stores related application data.

For example, a company application may use:

`company_db`

Inside this database, we can create tables such as:
- employees
- departments
- salaries
- attendance

## 3. Create MySQL Database Resource

Add the following code to `main.tf`:

```hcl
resource "azurerm_mysql_flexible_database" "company_db" {
  name                = var.mysql_database_name
  resource_group_name = azurerm_resource_group.mysql_rg.name
  server_name         = azurerm_mysql_flexible_server.mysql_server.name

  charset   = "utf8mb4"
  collation = "utf8mb4_unicode_ci"
}
```

### Explanation

| Argument | Meaning |
|---|---|
| name | Database name |
| resource_group_name | Resource Group containing the server |
| server_name | MySQL Flexible Server name |
| charset | Character encoding |
| collation | Rules for comparing and sorting text |

### What is charset?

Charset defines how characters are stored and represented.

`utf8mb4` supports a broad range of Unicode characters, including many emoji and multilingual characters.

### What is collation?

Collation defines how text is compared and sorted.

For example, collation can determine how uppercase and lowercase characters are compared.

## 4. Add Outputs

### outputs.tf

```hcl
output "resource_group_name" {
  value = azurerm_resource_group.mysql_rg.name
}

output "mysql_server_name" {
  value = azurerm_mysql_flexible_server.mysql_server.name
}

output "mysql_server_fqdn" {
  value = azurerm_mysql_flexible_server.mysql_server.fqdn
}

output "mysql_database_name" {
  value = azurerm_mysql_flexible_database.company_db.name
}

output "mysql_admin_username" {
  value = var.mysql_admin_username
}
```

The FQDN is the fully qualified domain name used by clients to locate the server.

## 5. Execute Terraform

Format files:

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

## 6. Verify Database Using Terraform

```bash
terraform output
```

Check the server FQDN:

```bash
terraform output mysql_server_fqdn
```

Check the database name:

```bash
terraform output mysql_database_name
```

## 7. Verify Using Azure CLI

You can verify the database using Azure CLI:

```bash
az mysql flexible-server db show --resource-group rg-terraform-mysql --server-name YOUR_MYSQL_SERVER_NAME --database-name company_db
```

Replace `YOUR_MYSQL_SERVER_NAME` with the actual server name.

To list databases:

```bash
az mysql flexible-server db list --resource-group rg-terraform-mysql --server-name YOUR_MYSQL_SERVER_NAME
```

## 8. Test MySQL Connectivity

If you have a MySQL client installed, connect using:

```bash
mysql -h YOUR_MYSQL_SERVER_FQDN -u mysqladminuser -p --ssl-mode=REQUIRED
```

Enter the password when prompted.

Select the database:

```sql
USE company_db;
```

Create a test table:

```sql
CREATE TABLE students (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100),
    course VARCHAR(100)
);
```

Insert a record:

```sql
INSERT INTO students (name, course)
VALUES ('Practical Student', 'DevOps');
```

Read the data:

```sql
SELECT * FROM students;
```

Exit:

```sql
EXIT;
```

The connection test requires:
- Correct server FQDN.
- Correct username and password.
- An allowed client IP.
- Network connectivity.
- TLS support.

## 9. Understand Terraform Dependency

Look at this reference:

```hcl
server_name = azurerm_mysql_flexible_server.mysql_server.name
```

Terraform understands that the database depends on the MySQL server.

Therefore, Terraform creates the server before creating the database.

This is an example of an implicit dependency.

## 10. Clean Up Resources

Before deleting, review the destroy plan:

```bash
terraform plan -destroy
```

Apply the cleanup:

```bash
terraform destroy
```

Enter `yes` after reviewing the proposed deletions.

Remove the temporary password environment variable:

```bash
unset TF_VAR_mysql_admin_password
```

**Important:** Destroying the server and database deletes the lab infrastructure and may result in data loss. Back up anything you need before cleanup.

---

# 83. Step-22: Terraform Input Variables – Structural Type Object Introduction

## 1. What is a Structural Type?

Terraform has two structural types:

1. Object
2. Tuple

Structural types allow us to group multiple values that may have different data types.

For example, a VM configuration may contain:
- VM name: string
- VM size: string
- Disk size: number
- Monitoring: Boolean

Instead of creating four separate variables, we can group them into one object.

## 2. What is an Object?

An Object is a collection of named attributes, where each attribute has a defined data type.

Syntax:

```hcl
variable "variable_name" {
  type = object({
    attribute1 = string
    attribute2 = number
    attribute3 = bool
  })
}
```

## 3. Simple Object Example

```hcl
variable "server_config" {
  description = "Server configuration"
  type = object({
    name     = string
    size     = string
    disk_gb  = number
    enabled  = bool
  })

  default = {
    name    = "web-server"
    size    = "Standard_B2s"
    disk_gb = 64
    enabled = true
  }
}
```

Here, all four attributes are grouped into one variable.

## 4. Access Object Attributes

We use dot notation to access object attributes.

VM name:

```hcl
var.server_config.name
```

VM size:

```hcl
var.server_config.size
```

Disk size:

```hcl
var.server_config.disk_gb
```

Monitoring status:

```hcl
var.server_config.enabled
```

## 5. Object vs Map

| Object | Map |
|---|---|
| Contains named attributes | Contains key-value pairs |
| Attributes can have different types | All values follow the map element type |
| Has a defined schema | Uses a common value type |
| Example: string, number and bool together | Example: multiple strings |

Object example:

```hcl
object({
  name    = string
  disk_gb = number
  enabled = bool
})
```

Map example:

```hcl
map(string)
```

## 6. Why Use Object?

Suppose we are creating a VM.

We need:
- VM name
- VM size
- Operating system
- Disk size
- Enable monitoring

An object can group these related values in one variable.

This makes Terraform configurations easier to organize and maintain.

---

# 84. Step-23: Terraform Input Variables – Create TF Configs of ST Object

## 1. Objective

Create a Terraform configuration using a structural object variable.

We will define an Azure VM configuration object.

## 2. Project Structure

```text
terraform-object-demo/
│
├── main.tf
├── variables.tf
└── outputs.tf
```

## 3. Define Object Variable

### variables.tf

```hcl
variable "vm_config" {
  description = "Azure virtual machine configuration"

  type = object({
    vm_name      = string
    vm_size      = string
    disk_size_gb = number
    enable_backup = bool
  })

  default = {
    vm_name       = "dev-vm"
    vm_size       = "Standard_B2s"
    disk_size_gb  = 64
    enable_backup = true
  }
}
```

## 4. Create Outputs

### main.tf

```hcl
output "vm_name" {
  value = var.vm_config.vm_name
}

output "vm_size" {
  value = var.vm_config.vm_size
}

output "disk_size" {
  value = var.vm_config.disk_size_gb
}

output "backup_status" {
  value = var.vm_config.enable_backup
}
```

## 5. Understand the Configuration

The variable name is:

`vm_config`

Its attributes are:

| Attribute | Type | Example |
|---|---|---|
| vm_name | string | dev-vm |
| vm_size | string | Standard_B2s |
| disk_size_gb | number | 64 |
| enable_backup | bool | true |

The object variable groups all these attributes together.

## 6. Access the Object

```hcl
var.vm_config.vm_name
```

Returns:

`dev-vm`

```hcl
var.vm_config.disk_size_gb
```

Returns:

`64`

```hcl
var.vm_config.enable_backup
```

Returns:

`true`

## 7. Override Object Values Using CLI

We can pass an object through `-var`:

```bash
terraform plan -var='vm_config={vm_name="prod-vm",vm_size="Standard_D4s_v5",disk_size_gb=128,enable_backup=true}'
```

Terraform uses the supplied object values instead of the default object.

## 8. Use Object in terraform.tfvars

```hcl
vm_config = {
  vm_name       = "prod-vm"
  vm_size       = "Standard_D4s_v5"
  disk_size_gb  = 128
  enable_backup = true
}
```

Run:

```bash
terraform plan
```

## 9. Important Points

- Object attributes have names.
- Each attribute has its own data type.
- We access attributes using dot notation.
- Object types help group related configuration values.
- Required attributes must be present when converting an input value to the declared object type.

---

# 85. Step-24: Terraform Input Variables – Execute TF Commands, Verify and CleanUp ST Object

## 1. Objective

Execute and verify the object variable configuration.

We will use the object variable created in Lesson 84.

## 2. Initialize Terraform

```bash
terraform init
```

Terraform initializes the working directory.

## 3. Format Configuration

```bash
terraform fmt
```

This formats Terraform files.

## 4. Validate Configuration

```bash
terraform validate
```

This checks configuration syntax and type constraints.

## 5. Generate Plan

```bash
terraform plan
```

Terraform displays the outputs using the default object values.

## 6. Apply Configuration

```bash
terraform apply
```

If the configuration contains only outputs, Terraform does not create Azure infrastructure.

## 7. Verify Output

```bash
terraform output
```

Check an individual output:

```bash
terraform output vm_name
```

Check disk size:

```bash
terraform output disk_size
```

## 8. Test Object Override

```bash
terraform plan -var='vm_config={vm_name="prod-vm",vm_size="Standard_D4s_v5",disk_size_gb=128,enable_backup=false}'
```

Observe how Terraform uses the new object values.

## 9. Clean Up

For an output-only example, no cloud infrastructure is created.

You can remove the Terraform state and generated files after the lab if you no longer need them.

For a real resource deployment, review the destroy plan and run:

```bash
terraform destroy
```

---

# 86. Step-25: Terraform Input Variables – Create TF Configs for ST Tuple

## 1. What is a Tuple?

A Tuple is a structural type that represents an ordered sequence of values.

Each position can have a different data type.

For example:

```hcl
tuple([string, number, bool])
```

This means:
- First element: string
- Second element: number
- Third element: Boolean

## 2. Tuple Variable Syntax

```hcl
variable "server_details" {
  type = tuple([
    string,
    number,
    bool
  ])

  default = [
    "web-server",
    64,
    true
  ]
}
```

## 3. Understanding Tuple Elements

| Index | Value | Type |
|---|---|---|
| 0 | web-server | string |
| 1 | 64 | number |
| 2 | true | bool |

## 4. Access Tuple Values

First element:

```hcl
var.server_details[0]
```

Second element:

```hcl
var.server_details[1]
```

Third element:

```hcl
var.server_details[2]
```

Remember that tuple indexing starts at zero.

## 5. Create Terraform Configuration

### variables.tf

```hcl
variable "server_details" {
  description = "Server configuration tuple"

  type = tuple([
    string,
    number,
    bool
  ])

  default = [
    "web-server",
    64,
    true
  ]
}
```

### main.tf

```hcl
output "server_name" {
  value = var.server_details[0]
}

output "disk_size" {
  value = var.server_details[1]
}

output "monitoring_enabled" {
  value = var.server_details[2]
}
```

## 6. Tuple vs List

| Feature | Tuple | List |
|---|---|---|
| Type | Structural | Collection |
| Element types | Can differ by position | All elements share one element type |
| Length | Fixed by declared tuple schema | Can vary |
| Access | Numeric index | Numeric index |
| Order | Preserved | Preserved |
| Example | tuple([string, number, bool]) | list(string) |

Tuple example:

```hcl
[
  "web-server",
  64,
  true
]
```

List example:

```hcl
[
  "web-server",
  "app-server",
  "db-server"
]
```

## 7. Important Points

- Tuple is an ordered sequence.
- Tuple elements can have different types.
- Each position has a declared type.
- Tuple indexing starts from zero.
- The declared tuple schema fixes the number and type of elements.

---

# 87. Step-26: Terraform Input Variables – Run TF Plan and Verify Tuple Variable Values

## 1. Objective

Execute and verify the tuple variable configuration.

Use the configuration from Lesson 86.

## 2. Initialize Terraform

```bash
terraform init
```

## 3. Validate Configuration

```bash
terraform validate
```

## 4. Generate Terraform Plan

```bash
terraform plan
```

Terraform evaluates the tuple variable and displays the output values.

Expected values:

```text
server_name        = "web-server"
disk_size          = 64
monitoring_enabled = true
```

## 5. Override Tuple Values

We can pass tuple values through CLI:

```bash
terraform plan -var='server_details=["production-server",128,false]'
```

New values:

| Index | Value | Type |
|---|---|---|
| 0 | production-server | string |
| 1 | 128 | number |
| 2 | false | bool |

## 6. Understand Type Errors

Suppose we pass:

```bash
terraform plan -var='server_details=["production-server","128",false]'
```

The second value is provided as a string.

Terraform may attempt certain automatic type conversions when they are valid, so this example is not guaranteed to fail.

A more clearly incompatible example is:

```bash
terraform plan -var='server_details=["production-server",true,false]'
```

The second position expects a number, but the supplied value is Boolean. Terraform should report a type conversion error.

## 7. Verify Outputs

```bash
terraform apply
```

Display outputs:

```bash
terraform output
```

## 8. Clean Up

If the configuration only defines outputs, there are no Azure resources to delete.

For resource-based practicals, review:

```bash
terraform plan -destroy
```

Then execute:

```bash
terraform destroy
```

---

# 88. Step-27: Terraform Input Variables – Introduction to Collection Type Set

## 1. What is a Set?

A Set is a collection type that stores unique values.

Unlike a List:
- A Set does not preserve a meaningful element order.
- Duplicate values are removed.
- Elements are accessed by collection operations rather than reliable numeric indexes.

Example:

```hcl
variable "environments" {
  type = set(string)

  default = [
    "dev",
    "qa",
    "prod"
  ]
}
```

## 2. Set Syntax

```hcl
variable "variable_name" {
  type = set(string)
}
```

A set can also store numbers:

```hcl
variable "ports" {
  type    = set(number)
  default = [80, 443, 8080]
}
```

## 3. Duplicate Values in a Set

Example:

```hcl
toset(["dev", "qa", "dev", "prod"])
```

The resulting set contains only:

```text
dev
qa
prod
```

The duplicate `dev` value is removed.

Do not rely on a particular display order.

## 4. List vs Set

| Feature | List | Set |
|---|---|---|
| Duplicate values | Allowed | Not retained |
| Order | Preserved | Not guaranteed |
| Index access | Yes | No reliable index access |
| Type | Collection | Collection |
| Example | list(string) | set(string) |

## 5. Why Do We Use Sets?

Sets are useful when we need unique values.

Real-world examples:
- Unique Azure region names.
- Unique environment names.
- Unique allowed ports.
- Unique resource identifiers.
- Resource creation using `for_each`.

## 6. Example

```hcl
variable "allowed_regions" {
  type = set(string)

  default = [
    "Australia East",
    "Central India",
    "East US"
  ]
}
```

Display the set:

```hcl
output "regions" {
  value = var.allowed_regions
}
```

Count the elements:

```hcl
output "region_count" {
  value = length(var.allowed_regions)
}
```

## 7. Convert List to Set

Terraform provides the `toset()` function.

Example:

```hcl
toset(["dev", "qa", "dev", "prod"])
```

This converts the list into a set and removes duplicate values.

---

# 89. Step-28: Terraform Input Variables – Review TF Configs for CT Set

## 1. Objective

Review Terraform configurations using Collection Type Set.

We will create a set of Azure environment names.

## 2. Define Set Variable

### variables.tf

```hcl
variable "environment_names" {
  description = "Unique environment names"
  type        = set(string)

  default = [
    "dev",
    "qa",
    "prod"
  ]
}
```

## 3. Reference the Set Variable

### main.tf

```hcl
output "environment_names" {
  value = var.environment_names
}

output "environment_count" {
  value = length(var.environment_names)
}
```

## 4. Understand Set Values

The set contains:

- dev
- qa
- prod

The set has three unique values.

## 5. Override Set Using CLI

```bash
terraform plan -var='environment_names=["dev","qa","prod","dev"]'
```

Although the input contains `dev` twice, the set retains only unique values.

## 6. Use Set with for_each

One important use case of sets is creating multiple Azure Resource Groups.

### variables.tf

```hcl
variable "resource_group_names" {
  type = set(string)

  default = [
    "rg-dev",
    "rg-qa",
    "rg-prod"
  ]
}

variable "location" {
  type    = string
  default = "Australia East"
}
```

### main.tf

```hcl
resource "azurerm_resource_group" "environment" {
  for_each = var.resource_group_names

  name     = each.value
  location = var.location
}
```

### Explanation

`for_each` creates one resource instance for each unique set element.

`each.value` contains the current resource group name.

Terraform creates:

- rg-dev
- rg-qa
- rg-prod

## 7. Verify Terraform State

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

List resources in Terraform state:

```bash
terraform state list
```

You should see resource addresses similar to:

```text
azurerm_resource_group.environment["rg-dev"]
azurerm_resource_group.environment["rg-prod"]
azurerm_resource_group.environment["rg-qa"]
```

The order in which addresses are displayed is not guaranteed to represent the set's order.

---

# 90. Step-29: Terraform Input Variables – Execute TF Commands, Verify and CleanUp CT Set

## 1. Objective

Execute and verify the Set variable configuration.

We will use the Azure Resource Group example from Lesson 89.

## 2. Initialize Terraform

```bash
terraform init
```

## 3. Format Terraform Files

```bash
terraform fmt
```

## 4. Validate Configuration

```bash
terraform validate
```

## 5. Generate Plan

```bash
terraform plan
```

Review the Resource Groups Terraform proposes to create.

## 6. Apply Configuration

```bash
terraform apply
```

Confirm the deployment after reviewing the plan.

## 7. Verify Resources

List resources in state:

```bash
terraform state list
```

Check an individual resource:

```bash
terraform state show 'azurerm_resource_group.environment["rg-dev"]'
```

You can also verify Resource Groups in the Azure Portal.

## 8. Test Duplicate Values

Run:

```bash
terraform plan -var='resource_group_names=["rg-dev","rg-qa","rg-dev","rg-prod"]'
```

Because the variable is a set, duplicate values are not retained.

## 9. Clean Up

First review the destroy plan:

```bash
terraform plan -destroy
```

Then destroy the resources:

```bash
terraform destroy
```

Confirm the cleanup.

**Important:** This destroys the Resource Groups managed by this practical. Only use test Resource Groups that you are comfortable deleting.

---

# Additional Concept: Structural Types vs Collection Types

This is one of the most important concepts in these lessons.

Terraform complex types are divided into two main categories.

## 1. Collection Types

Collection types group values of one common element type.

Examples:

- list(string)
- set(string)
- map(string)

### List

```hcl
list(string)
```

Stores ordered values of the same type.

### Set

```hcl
set(string)
```

Stores unique values of the same type without meaningful ordering.

### Map

```hcl
map(string)
```

Stores key-value pairs where values share the same type.

## 2. Structural Types

Structural types group values that can have different types.

Examples:

- object
- tuple

### Object

```hcl
object({
  name    = string
  disk_gb = number
  enabled = bool
})
```

Stores named attributes with different types.

### Tuple

```hcl
tuple([
  string,
  number,
  bool
])
```

Stores ordered values with potentially different types at each position.

## 3. Complete Comparison

| Feature | List | Set | Map | Object | Tuple |
|---|---|---|---|---|---|
| Category | Collection | Collection | Collection | Structural | Structural |
| Access | Index | No reliable index | Key | Attribute name | Index |
| Ordering | Preserved | Not guaranteed | Key-based | Attribute names | Preserved |
| Duplicate values | Allowed | Not retained | Values can repeat | Depends on attributes | Allowed |
| Element types | Same | Same | Same | Can differ | Can differ |
| Example | list(string) | set(string) | map(string) | object({...}) | tuple([...]) |

---

# Additional Practical Lab: Object, Tuple and Set Together

## Objective

Understand all three types in one Terraform project.

### Project Structure

```text
terraform-complex-types/
│
├── main.tf
└── variables.tf
```

## Step 1: Create variables.tf

```hcl
variable "vm_config" {
  type = object({
    name    = string
    size    = string
    disk_gb = number
    enabled = bool
  })

  default = {
    name    = "dev-vm"
    size    = "Standard_B2s"
    disk_gb = 64
    enabled = true
  }
}

variable "server_details" {
  type = tuple([
    string,
    number,
    bool
  ])

  default = [
    "web-server",
    64,
    true
  ]
}

variable "environment_names" {
  type    = set(string)
  default = ["dev", "qa", "prod"]
}
```

## Step 2: Create main.tf

```hcl
output "vm_configuration" {
  value = var.vm_config
}

output "vm_name" {
  value = var.vm_config.name
}

output "tuple_server_name" {
  value = var.server_details[0]
}

output "tuple_disk_size" {
  value = var.server_details[1]
}

output "environment_names" {
  value = var.environment_names
}

output "environment_count" {
  value = length(var.environment_names)
}
```

## Step 3: Initialize Terraform

```bash
terraform init
```

## Step 4: Validate Configuration

```bash
terraform validate
```

## Step 5: Generate Plan

```bash
terraform plan
```

## Step 6: Apply Configuration

```bash
terraform apply
```

## Step 7: Verify Outputs

```bash
terraform output
```

## Step 8: Test Variable Overrides

Override the object:

```bash
terraform plan -var='vm_config={name="prod-vm",size="Standard_D4s_v5",disk_gb=128,enabled=false}'
```

Override the tuple:

```bash
terraform plan -var='server_details=["production-server",128,false]'
```

Override the set:

```bash
terraform plan -var='environment_names=["dev","staging","prod","dev"]'
```

## Step 9: Clean Up

This practical contains only output values and no Azure infrastructure.

---

# Common Errors and Troubleshooting

## Error 1: Incorrect Object Attribute

Incorrect:

```hcl
var.vm_config.vmname
```

Correct:

```hcl
var.vm_config.vm_name
```

Reason: The attribute name must match the declared object schema.

## Error 2: Missing Required Object Attribute

If the object type requires:

```hcl
object({
  name = string
  size = string
})
```

But we supply only:

```hcl
{
  name = "web-vm"
}
```

Terraform cannot construct the required object because the `size` attribute is missing.

## Error 3: Incorrect Tuple Position Type

Declared:

```hcl
tuple([
  string,
  number,
  bool
])
```

Incorrect input:

```hcl
["web-vm", true, false]
```

The second position expects a number, but receives a Boolean.

## Error 4: Duplicate Values in Set

Input:

```hcl
["dev", "qa", "dev"]
```

A set retains unique values only.

This is expected behavior, not an error.

## Error 5: MySQL Firewall Connection Failure

Possible reasons:

- The current public IP is not allowed.
- Public network access is disabled.
- The server FQDN is incorrect.
- The username or password is incorrect.
- Network connectivity is blocked.
- TLS requirements are not met.

Check the firewall rule and server networking configuration.

## Error 6: MySQL Server Creation Failure

Possible reasons:

- Server name is invalid or unavailable.
- SKU is unavailable in the region.
- Subscription quota is insufficient.
- Resource provider is not registered.
- Subscription does not allow the selected service or configuration.

Check the Azure deployment error in the Portal or Azure Activity Log.

---

# Interview Questions and Answers – Lessons 81–90

## Q1. What is Azure Database for MySQL Flexible Server?

It is a managed Azure service that provides MySQL database hosting without requiring us to manage the underlying server infrastructure.

## Q2. Which Terraform resource creates a MySQL Flexible Server?

```hcl
azurerm_mysql_flexible_server
```

## Q3. Which Terraform resource creates a database inside a Flexible Server?

```hcl
azurerm_mysql_flexible_database
```

## Q4. What is the difference between MySQL Server and MySQL Database?

A server provides the database hosting environment, while a database is a logical container for application data inside that server.

## Q5. What is a Structural Type?

A structural type groups values with different types.

Terraform structural types are object and tuple.

## Q6. What is an Object in Terraform?

An object is a collection of named attributes, where each attribute can have its own data type.

## Q7. What is a Tuple in Terraform?

A tuple is an ordered sequence where each position can have a different data type.

## Q8. What is the difference between Object and Map?

An object has named attributes with potentially different types, while a map stores key-value pairs whose values share one common type.

## Q9. What is the difference between Tuple and List?

A tuple can have different types at different positions, while a list has a common element type.

## Q10. What is a Set in Terraform?

A set is a collection of unique values that does not guarantee a meaningful order.

## Q11. Does a Set allow duplicate values?

No. Duplicate values are not retained in a set.

## Q12. Can we access Set elements using numeric indexes?

No. Sets do not provide reliable numeric index access.

## Q13. What is the purpose of toset()?

It converts a compatible collection into a set and removes duplicate values.

## Q14. Can we use a Set with for_each?

Yes. A set of strings can be used directly with for_each to create one resource instance for each unique value.

## Q15. What is the purpose of each.value?

It represents the current value being processed by a for_each resource or module.

## Q16. What is an implicit dependency?

An implicit dependency occurs when one resource references an attribute of another resource. Terraform uses this reference to determine creation order.

## Q17. Why do we use utf8mb4 in MySQL?

It supports a broad range of Unicode characters.

## Q18. Does enabling MySQL public network access allow every IP to connect?

No. Firewall rules and other network access requirements still control connectivity.

---

# Practice Exercises

## Exercise 1: Azure MySQL Server

Create a MySQL Flexible Server using Terraform.

Requirements:
- Resource Group: rg-mysql-practical
- Location: Australia East
- Server name: a unique name
- Administrator username: mysqladminuser
- Password: sensitive input variable
- Backup retention: 7 days

Tasks:
- Create the server.
- Verify the server FQDN.
- Review the Terraform state.
- Clean up resources.

## Exercise 2: Azure MySQL Database

Create a database named `company_db`.

Tasks:
- Use `azurerm_mysql_flexible_database`.
- Configure charset and collation.
- Verify through Azure CLI.
- Test connection if networking permits.
- Clean up resources.

## Exercise 3: Object Variable

Create an object named `app_config`.

Required attributes:
- app_name: string
- port: number
- enable_ssl: bool
- environment: string

Display each attribute using Terraform outputs.

## Exercise 4: Tuple Variable

Create a tuple with:

- Application name: string
- Instance count: number
- Monitoring enabled: bool

Access each element using its index.

## Exercise 5: Set Variable

Create a set of environment names:

- dev
- qa
- prod

Add a duplicate `dev` value and verify that only unique values are retained.

## Exercise 6: for_each with Set

Use a set of Resource Group names and create multiple Azure Resource Groups using one Terraform resource block.

Verify using:

```bash
terraform state list
```

---

# Final Revision Checklist

## Azure MySQL

- [ ] Understand MySQL Flexible Server.
- [ ] Understand MySQL Database.
- [ ] Understand AzureRM MySQL resource blocks.
- [ ] Configure administrator credentials using sensitive variables.
- [ ] Configure firewall rules.
- [ ] Create a MySQL database.
- [ ] Verify server and database.
- [ ] Test MySQL connectivity.
- [ ] Clean up resources safely.

## Structural Types

- [ ] Understand structural types.
- [ ] Define object variables.
- [ ] Access object attributes.
- [ ] Understand object vs map.
- [ ] Define tuple variables.
- [ ] Access tuple values using indexes.
- [ ] Understand tuple vs list.

## Collection Types

- [ ] Understand set(string).
- [ ] Understand unique values.
- [ ] Understand ordering behavior.
- [ ] Understand toset().
- [ ] Use set with for_each.
- [ ] Verify Terraform state.

---

# Final Summary

Lessons 81–90 introduce practical Azure MySQL deployment and advanced Terraform variable types.

1. Azure MySQL Flexible Server: Creates a managed MySQL server.
2. Azure MySQL Database: Creates a logical database inside the server.
3. Object: Groups named attributes with different data types.
4. Tuple: Groups ordered values with different data types.
5. Set: Stores unique values without meaningful ordering.
6. for_each with Set: Creates multiple resources from unique values.

**Most important interview concept:**

- Use a List when order and duplicate values matter.
- Use a Set when values must be unique.
- Use a Map when values need keys and share one type.
- Use an Object when related named attributes have different types.
- Use a Tuple when an ordered sequence has different types at different positions.

**Section 15 progress:** Lessons 61–90 are now covered in your notes. Continue with the next screenshot to complete the remaining Terraform Input Variables modules.
