# Section 15: Terraform Input Variables – Complete Notes

## Introduction

Terraform Input Variables allow us to make Terraform configurations reusable, flexible, and dynamic.

Instead of hardcoding values directly inside Terraform resource blocks, we define variables and pass different values whenever required.

For example, suppose we create an Azure Resource Group.

Without variables:

resource "azurerm_resource_group" "example" {
  name     = "rg-dev"
  location = "Australia East"
}

Here, the resource group name and location are hardcoded.

If we want to create another environment, such as production, we need to modify the Terraform code.

With input variables, we can reuse the same configuration for multiple environments.

Example:

resource "azurerm_resource_group" "example" {
  name     = var.resource_group_name
  location = var.location
}

Now, we can provide different values without modifying the resource configuration.

---

# 61. Step-00: Terraform Input Variables Overall Introduction

## 1. What are Terraform Input Variables?

Terraform Input Variables are parameters that allow users to provide values to Terraform configurations from outside the configuration.

They make Terraform code:

- Reusable
- Flexible
- Maintainable
- Easy to configure
- Suitable for multiple environments

## 2. Why do we use input variables?

Imagine we are working on an application that needs three environments:

1. Development
2. Testing
3. Production

Each environment requires different resource names and configurations.

Without variables, we need to maintain separate Terraform configurations or repeatedly modify hardcoded values.

With variables, we can use the same Terraform configuration and provide different input values.

## 3. Basic Terraform Variable Workflow

1. Define the input variable.
2. Reference the variable in Terraform resources.
3. Assign a value to the variable.
4. Execute Terraform commands.
5. Terraform uses the supplied value while creating infrastructure.

## 4. Basic Syntax

variable "resource_group_name" {
  description = "Name of the Azure Resource Group"
  type        = string
  default     = "rg-default"
}

Reference the variable:

var.resource_group_name

## 5. Important Variable Components

| Component | Meaning |
|---|---|
| variable | Defines an input variable |
| name | Variable identifier |
| description | Explains the variable |
| type | Defines the expected data type |
| default | Provides a default value |
| sensitive | Hides values in normal CLI output where supported |
| validation | Defines custom validation rules |
| nullable | Controls whether null is accepted |

## 6. Real-World Scenario

Suppose a DevOps engineer manages infrastructure for multiple clients.

Client A requires:
- Resource Group: rg-client-a
- Location: Australia East

Client B requires:
- Resource Group: rg-client-b
- Location: Central India

Instead of writing separate Terraform files, the engineer can reuse the same configuration and change the input values.

---

# 62. Step-01: Define Terraform Input Variable

## 1. How do we define an input variable?

We define variables using the variable block.

Syntax:

variable "variable_name" {
  description = "Description of variable"
  type        = string
  default     = "value"
}

Example:

variable "resource_group_name" {
  description = "Azure Resource Group name"
  type        = string
  default     = "rg-terraform-demo"
}

variable "location" {
  description = "Azure deployment region"
  type        = string
  default     = "Australia East"
}

## 2. Where do we define variables?

Terraform allows us to define variables in any Terraform configuration file.

However, the common naming convention is:

- variables.tf: Variable definitions
- main.tf: Main infrastructure resources
- outputs.tf: Output definitions
- terraform.tfvars: Variable values

Example project structure:

terraform-project/
│
├── main.tf
├── variables.tf
├── outputs.tf
└── terraform.tfvars

Important:

Terraform automatically loads all .tf files in the current working directory.

The names main.tf and variables.tf are conventions. Terraform does not require those exact filenames.

## 3. Complete Azure Example

### variables.tf

variable "resource_group_name" {
  description = "Resource Group name"
  type        = string
  default     = "rg-terraform-demo"
}

variable "location" {
  description = "Azure region"
  type        = string
  default     = "Australia East"
}

### main.tf

terraform {
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = ">= 3.0"
    }
  }
}

provider "azurerm" {
  features {}
}

resource "azurerm_resource_group" "example" {
  name     = var.resource_group_name
  location = var.location
}

### outputs.tf

output "resource_group_name" {
  value = azurerm_resource_group.example.name
}

output "resource_group_location" {
  value = azurerm_resource_group.example.location
}

## 4. Explanation

The variable block defines the input.

The var keyword references the variable.

For example:

name = var.resource_group_name

Terraform reads the value of resource_group_name and assigns it to the resource name.

## 5. Important Commands

Initialize Terraform:

terraform init

Validate configuration:

terraform validate

Generate execution plan:

terraform plan

Apply configuration:

terraform apply

Display outputs:

terraform output

Destroy resources after the practical:

terraform destroy

---

# 63. Step-02: Terraform Input Variable Basics Demo

## 1. Understanding the basic variable workflow

Let's create a simple project using input variables.

Project structure:

terraform-variable-demo/
│
├── main.tf
└── variables.tf

### variables.tf

variable "environment" {
  description = "Environment name"
  type        = string
  default     = "development"
}

variable "instance_count" {
  description = "Number of instances"
  type        = number
  default     = 2
}

variable "enable_monitoring" {
  description = "Enable monitoring"
  type        = bool
  default     = true
}

### main.tf

output "environment_name" {
  value = var.environment
}

output "instance_count" {
  value = var.instance_count
}

output "monitoring_status" {
  value = var.enable_monitoring
}

## 2. Understanding Terraform Data Types

Terraform supports different variable data types.

### A. String

Used for text values.

variable "environment" {
  type    = string
  default = "development"
}

### B. Number

Used for numeric values.

variable "instance_count" {
  type    = number
  default = 2
}

### C. Bool

Used for true or false values.

variable "enable_monitoring" {
  type    = bool
  default = true
}

### D. List

Used to store multiple values in an ordered collection.

variable "regions" {
  type    = list(string)
  default = ["Australia East", "Central India"]
}

Access a list element:

var.regions[0]

Result:

Australia East

### E. Map

Used to store key-value pairs.

variable "resource_tags" {
  type = map(string)

  default = {
    Environment = "Development"
    Owner       = "DevOps"
  }
}

Access a map value:

var.resource_tags["Environment"]

Result:

Development

### F. Object

Used to store multiple named attributes with defined types.

variable "server_configuration" {
  type = object({
    name   = string
    size   = string
    enable = bool
  })

  default = {
    name   = "web-server"
    size   = "Standard_B2s"
    enable = true
  }
}

Access object attributes:

var.server_configuration.name

var.server_configuration.size

## 3. Execute the Demo

terraform init

terraform validate

terraform plan

terraform apply

View output:

terraform output

## 4. Important Concept: Default Values

When a variable has a default value, Terraform can use that value if no other value is supplied.

Example:

variable "environment" {
  type    = string
  default = "development"
}

If we do not provide another value, Terraform uses development.

If we provide another value, the supplied value can override the default.

---

# 64. Step-03: Terraform Input Variables – Assign When Prompted Demo

## 1. What does assigning variables when prompted mean?

If a variable does not have a default value and no other value has been supplied, Terraform asks the user to enter the value during execution.

Example:

variable "resource_group_name" {
  description = "Enter Resource Group name"
  type        = string
}

variable "location" {
  description = "Enter Azure region"
  type        = string
}

Notice that neither variable has a default value.

## 2. Terraform Execution

Run:

terraform init

Generate the plan:

terraform plan

Terraform prompts:

var.location
  Enter Azure region

  Enter a value:

Provide:

Australia East

Next:

var.resource_group_name
  Enter Resource Group name

  Enter a value:

Provide:

rg-input-demo

Terraform then generates the plan using those values.

## 3. Apply Configuration

Run:

terraform apply

Terraform may prompt for the values again if they are not otherwise supplied.

Terraform will also ask for approval before applying the plan unless automatic approval is used.

## 4. Why is this useful?

This method is useful when:

- A user runs Terraform manually.
- The configuration needs values that should not be hardcoded.
- We want Terraform to request missing input values.

## 5. Important: Non-Interactive Execution

Interactive prompts are not ideal for CI/CD pipelines.

A pipeline should receive variable values automatically through approved mechanisms such as:

- Environment variables
- Variable files
- CLI arguments
- Pipeline secret variables

If a required variable is missing in a non-interactive run, Terraform can fail rather than wait for input.

---

# 65. Step-04: Terraform Input Variables – CLI Argument -var

## 1. What is the -var argument?

The -var argument allows us to pass input variable values directly through Terraform CLI commands.

It overrides the default value of a variable.

Syntax:

terraform plan -var="variable_name=value"

## 2. Example

### variables.tf

variable "environment" {
  type    = string
  default = "development"
}

variable "location" {
  type    = string
  default = "Australia East"
}

### main.tf

output "environment" {
  value = var.environment
}

output "location" {
  value = var.location
}

## 3. Execute with -var

terraform init

Pass environment:

terraform plan -var="environment=production"

Pass location:

terraform plan -var="location=Central India"

Pass multiple variables:

terraform plan -var="environment=production" -var="location=Central India"

## 4. How does it work?

Suppose we define:

variable "environment" {
  type    = string
  default = "development"
}

Now execute:

terraform plan -var="environment=production"

Terraform uses:

production

Instead of:

development

The CLI-provided value takes precedence over the default.

## 5. Using -var with terraform apply

terraform apply -var="environment=production"

This generates and applies the configuration using the supplied value.

## 6. Important Points

- -var is useful for quick testing.
- It can pass multiple variable values.
- It overrides the default value.
- Values must match the variable's expected type.
- Avoid passing passwords or secrets directly in commands because command history and process information may expose them.

## 7. Practical Scenario

Suppose we want to deploy the same infrastructure in two environments.

Development:

terraform plan -var="environment=development"

Production:

terraform plan -var="environment=production"

We can use the same Terraform code for both environments.

---

# 66. Step-05: Terraform Input Variables – CLI Argument -var by Generating a TF Plan File

## 1. What is a Terraform Plan File?

A Terraform plan file stores a generated execution plan.

It allows us to separate the planning stage from the applying stage.

Normally:

terraform plan

Terraform displays the proposed infrastructure changes.

However, if we save the plan using -out, Terraform generates a plan file that can later be applied.

## 2. Why do we use a Plan File?

In real-world DevOps workflows, we may want to:

1. Generate a Terraform plan.
2. Review the proposed changes.
3. Approve the changes.
4. Apply the exact saved plan.

This is useful in CI/CD pipelines.

## 3. Example

### variables.tf

variable "environment" {
  type    = string
  default = "development"
}

### main.tf

output "environment" {
  value = var.environment
}

## 4. Generate a Plan File with -var

terraform init

Generate the plan:

terraform plan -var="environment=production" -out=tfplan

Explanation:

- terraform plan: Generates the execution plan.
- -var: Supplies the variable value.
- environment=production: Sets the environment variable.
- -out=tfplan: Saves the generated plan to a file named tfplan.

## 5. Apply the Saved Plan

terraform apply tfplan

Terraform applies the saved execution plan.

Important:

When applying a saved plan file, do not pass new -var arguments. The plan already contains the planned variable values.

## 6. Inspect the Saved Plan

terraform show tfplan

This displays the contents of the saved plan in a readable format.

## 7. Real-World CI/CD Workflow

Developer pushes Terraform code to GitHub.

        |
        v

CI/CD pipeline starts.

        |
        v

terraform init

        |
        v

terraform plan -out=tfplan

        |
        v

Plan review and approval.

        |
        v

terraform apply tfplan

        |
        v

Infrastructure is deployed.

## 8. Security Warning

Terraform plan files can contain sensitive information.

Do not commit plan files to public Git repositories.

Add this to .gitignore:

*.tfplan
tfplan

Also remember that Terraform state files can contain sensitive values.

---

# 67. Step-06: Terraform Input Variables – Override with Environment Variables

## 1. What are Environment Variables?

Environment variables are values stored in the operating system environment.

Terraform can read environment variables that use the TF_VAR_ prefix.

Syntax:

TF_VAR_variable_name

For example, if the Terraform variable is:

variable "environment" {
  type    = string
  default = "development"
}

We can set its value through:

TF_VAR_environment

## 2. Linux / Ubuntu Example

Set the environment variable:

export TF_VAR_environment="production"

Execute Terraform:

terraform plan

Terraform automatically reads the environment variable.

It uses production instead of the default development value.

## 3. Multiple Environment Variables

export TF_VAR_environment="production"

export TF_VAR_location="Central India"

Terraform reads both variables when running:

terraform plan

## 4. Example Configuration

### variables.tf

variable "environment" {
  type    = string
  default = "development"
}

variable "location" {
  type    = string
  default = "Australia East"
}

### main.tf

output "environment" {
  value = var.environment
}

output "location" {
  value = var.location
}

## 5. Remove an Environment Variable

Linux / Ubuntu:

unset TF_VAR_environment

unset TF_VAR_location

After removing the environment variables, Terraform uses the next applicable value source, such as a variable file or default.

## 6. Windows PowerShell Example

Set:

$env:TF_VAR_environment = "production"

Run:

terraform plan

Remove:

Remove-Item Env:TF_VAR_environment

## 7. Real-World Scenario

In a CI/CD pipeline, we may have a pipeline variable:

TF_VAR_environment = production

Terraform reads it automatically.

This avoids putting environment-specific values directly inside Terraform configuration files.

## 8. Important Security Point

Environment variables are not automatically secure.

Sensitive values may still be exposed through:
- Pipeline logs
- Debug output
- Process environments
- Terraform state

Use a proper secrets-management approach and protect pipeline access.

---

# 68. Step-07: Terraform Input Variables – Override with terraform.tfvars

## 1. What is terraform.tfvars?

terraform.tfvars is a Terraform variable values file.

It allows us to store variable values separately from variable declarations.

Instead of passing every value through the command line, we can define values inside this file.

## 2. Project Structure

terraform-project/
│
├── main.tf
├── variables.tf
└── terraform.tfvars

## 3. Define Variables

### variables.tf

variable "environment" {
  description = "Deployment environment"
  type        = string
  default     = "development"
}

variable "location" {
  description = "Azure region"
  type        = string
  default     = "Australia East"
}

## 4. Assign Values

### terraform.tfvars

environment = "production"

location = "Central India"

## 5. Reference Variables

### main.tf

output "environment" {
  value = var.environment
}

output "location" {
  value = var.location
}

## 6. Execute Terraform

terraform init

terraform plan

Terraform automatically loads terraform.tfvars from the current working directory.

No additional -var-file argument is required.

## 7. Apply Configuration

terraform apply

Terraform uses the values from terraform.tfvars.

## 8. What happens if we also use -var?

Suppose terraform.tfvars contains:

environment = "development"

Now run:

terraform plan -var="environment=production"

The CLI value production takes precedence over the terraform.tfvars value.

## 9. Why is terraform.tfvars useful?

- Keeps variable values separate from resource definitions.
- Makes configurations easier to manage.
- Supports environment-specific values.
- Reduces the need for long CLI commands.

## 10. Security Warning

Do not commit sensitive terraform.tfvars files to Git.

If the file contains credentials, passwords, or secret values, add it to .gitignore and use a secure secrets-management solution.

---

# 69. Step-08: Terraform Input Variables – Any Filename.tfvars with -var-file Argument

## 1. What is -var-file?

The -var-file argument allows us to specify a custom Terraform variable values file.

Unlike terraform.tfvars, a custom filename such as production.tfvars is not automatically loaded.

We must explicitly provide it.

## 2. Project Structure

terraform-project/
│
├── main.tf
├── variables.tf
├── dev.tfvars
└── prod.tfvars

## 3. Variable Definitions

### variables.tf

variable "environment" {
  type = string
}

variable "location" {
  type = string
}

## 4. Development Variable File

### dev.tfvars

environment = "development"

location = "Australia East"

## 5. Production Variable File

### prod.tfvars

environment = "production"

location = "Central India"

## 6. Run Development Plan

terraform plan -var-file="dev.tfvars"

Terraform reads values from dev.tfvars.

## 7. Run Production Plan

terraform plan -var-file="prod.tfvars"

Terraform reads values from prod.tfvars.

## 8. Apply with a Custom Variable File

terraform apply -var-file="prod.tfvars"

## 9. Generate a Plan File

terraform plan -var-file="prod.tfvars" -out=prod.tfplan

Apply the saved plan:

terraform apply prod.tfplan

## 10. Why is this useful?

Suppose a company maintains:

- Development environment
- QA environment
- Staging environment
- Production environment

We can create a separate variable file for each environment.

Example:

dev.tfvars

qa.tfvars

staging.tfvars

prod.tfvars

The Terraform infrastructure code remains reusable.

Only the input values change.

---

# 70. Step-09: Terraform Input Variables – Understand .auto.tfvars

## 1. What is .auto.tfvars?

Terraform automatically loads variable values from files whose names end with:

.auto.tfvars

For example:

dev.auto.tfvars

production.auto.tfvars

network.auto.tfvars

These files are automatically loaded when Terraform runs in the directory.

We do not need to specify -var-file for them.

## 2. Project Structure

terraform-project/
│
├── main.tf
├── variables.tf
├── dev.auto.tfvars
└── production.auto.tfvars

## 3. Define Variables

### variables.tf

variable "environment" {
  type = string
}

variable "location" {
  type = string
}

## 4. Create an Auto Variable File

### dev.auto.tfvars

environment = "development"

location = "Australia East"

## 5. Execute Terraform

terraform init

terraform plan

Terraform automatically loads dev.auto.tfvars.

## 6. Important: Multiple .auto.tfvars Files

Suppose we have:

dev.auto.tfvars

production.auto.tfvars

Terraform automatically loads both files.

When multiple automatically loaded variable files assign a value to the same variable, later files in lexical filename order take precedence.

For example:

a.auto.tfvars

b.auto.tfvars

If both define environment, the value in b.auto.tfvars wins.

This means having separate environment files with the same variable names in one directory can cause unexpected overrides.

A common solution is to keep environment-specific files separate and explicitly load the required file using -var-file.

## 7. Difference Between terraform.tfvars and .auto.tfvars

| Feature | terraform.tfvars | .auto.tfvars |
|---|---|---|
| Automatically loaded | Yes | Yes |
| Requires -var-file | No | No |
| Custom filename | No | Yes |
| Example | terraform.tfvars | dev.auto.tfvars |
| Supports multiple files | Multiple auto files can be used alongside it | Yes |
| Used for environment values | Yes | Yes |

## 8. Important Difference: .tfvars vs .auto.tfvars

A file named:

production.tfvars

is not automatically loaded.

We must use:

terraform plan -var-file="production.tfvars"

But a file named:

production.auto.tfvars

is automatically loaded.

We can simply execute:

terraform plan

---

# Additional Important Concepts for Section 15

The visible screenshot ends at lesson 70. The following are additional supporting concepts useful for understanding Terraform input variables. They are not confirmed as lesson titles in the screenshot.

## 1. Variable Type Constraints

Terraform variables can use different types.

### String

variable "name" {
  type    = string
  default = "web-server"
}

### Number

variable "count" {
  type    = number
  default = 2
}

### Bool

variable "enabled" {
  type    = bool
  default = true
}

### List

variable "ports" {
  type    = list(number)
  default = [80, 443, 8080]
}

### Map

variable "tags" {
  type = map(string)

  default = {
    Environment = "Production"
    Owner       = "DevOps"
  }
}

### Set

variable "allowed_regions" {
  type    = set(string)
  default = ["Australia East", "Central India"]
}

A set stores unique values and does not preserve list ordering.

### Object

variable "vm_config" {
  type = object({
    name = string
    size = string
  })

  default = {
    name = "web-vm"
    size = "Standard_B2s"
  }
}

## 2. Variable Validation

Validation allows us to check whether the supplied variable value meets specific conditions.

Example:

variable "environment" {
  type        = string
  description = "Environment name"

  validation {
    condition     = contains(["dev", "qa", "prod"], var.environment)
    error_message = "Environment must be dev, qa, or prod."
  }
}

If we provide:

environment = "testing"

Terraform reports a validation error because testing is not in the allowed list.

## 3. Sensitive Variables

We can use sensitive = true to mark a variable as sensitive.

Example:

variable "database_password" {
  description = "Database password"
  type        = string
  sensitive   = true
}

This redacts the value in normal Terraform CLI output where supported.

Important:

sensitive = true does not encrypt the value in Terraform state or plan files.

Protect state files, plan files, and secret inputs carefully.

## 4. Nullable Variables

The nullable argument controls whether a variable can receive null.

Example:

variable "environment" {
  type     = string
  default  = "development"
  nullable = false
}

With nullable = false, the variable cannot be assigned null.

## 5. Variable Precedence

Terraform can receive values from multiple places.

A simplified precedence order, from lower to higher priority, is:

1. Variable default values.
2. Environment variables using TF_VAR_.
3. terraform.tfvars or terraform.tfvars.json.
4. Automatically loaded *.auto.tfvars or *.auto.tfvars.json files, in lexical filename order.
5. Command-line -var and -var-file arguments, in command-line order.

Important:

If the same variable is assigned more than once, the higher-precedence source wins.

If multiple -var or -var-file arguments are supplied, later command-line assignments take precedence over earlier assignments.

Example:

Default:

variable "environment" {
  type    = string
  default = "development"
}

Environment variable:

export TF_VAR_environment="qa"

terraform.tfvars:

environment = "staging"

CLI:

terraform plan -var="environment=production"

Final value:

production

## 6. Common Terraform Variable Commands

Initialize:

terraform init

Validate:

terraform validate

Create a plan:

terraform plan

Pass a variable:

terraform plan -var="environment=production"

Pass a variable file:

terraform plan -var-file="prod.tfvars"

Save a plan:

terraform plan -out=tfplan

Apply a saved plan:

terraform apply tfplan

Display a saved plan:

terraform show tfplan

Show outputs:

terraform output

Show one output:

terraform output environment

Open interactive Terraform console:

terraform console

Exit the console:

exit

---

# Practical Lab: Deploy an Azure Resource Group Using Input Variables

## Objective

Create an Azure Resource Group using Terraform input variables.

We will use:
- Azure Resource Manager provider
- Input variables
- terraform.tfvars
- CLI -var
- Custom .tfvars file
- .auto.tfvars

## Step 1: Create Project Directory

mkdir terraform-input-variable-lab

cd terraform-input-variable-lab

## Step 2: Create variables.tf

variable "resource_group_name" {
  description = "Azure Resource Group name"
  type        = string
}

variable "location" {
  description = "Azure deployment region"
  type        = string
  default     = "Australia East"
}

variable "environment" {
  description = "Deployment environment"
  type        = string
  default     = "development"
}

## Step 3: Create main.tf

terraform {
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = ">= 3.0"
    }
  }
}

provider "azurerm" {
  features {}
}

resource "azurerm_resource_group" "example" {
  name     = var.resource_group_name
  location = var.location

  tags = {
    Environment = var.environment
    ManagedBy   = "Terraform"
  }
}

## Step 4: Create terraform.tfvars

resource_group_name = "rg-terraform-variable-lab"

location = "Australia East"

environment = "development"

## Step 5: Initialize Terraform

terraform init

## Step 6: Validate Configuration

terraform validate

## Step 7: Generate Plan

terraform plan

Terraform automatically reads terraform.tfvars.

## Step 8: Apply Configuration

terraform apply

Review the plan and enter yes when prompted.

## Step 9: Verify in Azure

Open Azure Portal.

Navigate to:

Resource Groups

Find:

rg-terraform-variable-lab

Verify the location and tags.

## Step 10: Test CLI Override

terraform plan -var="environment=production"

Terraform uses production instead of development for this plan.

## Step 11: Test Custom Variable File

Create:

prod.tfvars

Add:

resource_group_name = "rg-terraform-variable-prod"

location = "Central India"

environment = "production"

Run:

terraform plan -var-file="prod.tfvars"

Review the proposed changes.

Note: Applying a different resource group name can create a new resource group and may destroy or replace the previously managed resource. Review the plan carefully.

## Step 12: Clean Up

terraform destroy

Review the destruction plan and enter yes when prompted.

---

# Common Errors and Troubleshooting

## Error 1: No value for required variable

Example:

Error: No value for required variable

Reason:

A variable has no default value and no input was supplied.

Solution:

Provide a value using -var:

terraform plan -var="environment=production"

Or use a variable file:

terraform plan -var-file="prod.tfvars"

## Error 2: Incorrect variable type

Example:

A variable expects a number but receives a string.

Incorrect:

instance_count = "three"

Correct:

instance_count = 3

## Error 3: Custom .tfvars file is not loaded

Reason:

Terraform does not automatically load arbitrary .tfvars filenames.

Solution:

terraform plan -var-file="production.tfvars"

## Error 4: Environment variable not working

Check the variable name.

Terraform expects:

TF_VAR_environment

Not:

environment

Linux check:

printenv TF_VAR_environment

## Error 5: Variable value is unexpectedly overridden

Reason:

The same variable is assigned in multiple places.

Solution:

Review the variable precedence rules and inspect the automatically loaded files.

## Error 6: Sensitive information exposed

Reason:

Sensitive values may appear in plan files, state files, logs, or command history.

Solution:

- Protect Terraform state.
- Avoid committing secret files.
- Use a secrets manager.
- Restrict access to pipeline logs and artifacts.
- Mark sensitive variables as sensitive where appropriate.

---

# Interview Questions and Answers

## Q1. What are Terraform input variables?

Input variables allow us to pass values into Terraform configurations without hardcoding them.

They make Terraform configurations reusable and flexible.

## Q2. Why do we use input variables?

We use input variables to reuse the same Terraform configuration across multiple environments without changing the infrastructure code.

## Q3. How do you define an input variable?

Using a variable block:

variable "location" {
  type    = string
  default = "Australia East"
}

## Q4. How do you reference an input variable?

Using the var keyword:

var.location

## Q5. What happens if a variable has no default value?

If no other value is supplied, Terraform prompts for the value during an interactive operation.

In a non-interactive execution, Terraform can fail because the required value is missing.

## Q6. How do you pass variables through the CLI?

Using the -var argument:

terraform plan -var="environment=production"

## Q7. What is terraform.tfvars?

It is a standard variable values file that Terraform automatically loads.

## Q8. What is the purpose of -var-file?

It allows us to explicitly provide a custom variable file.

Example:

terraform plan -var-file="prod.tfvars"

## Q9. What is the difference between .tfvars and .auto.tfvars?

A standard custom .tfvars file must be specified using -var-file.

An .auto.tfvars file is automatically loaded by Terraform.

## Q10. What is TF_VAR_?

It is the prefix Terraform uses to recognize environment variables as input variable values.

Example:

TF_VAR_environment

## Q11. What is the purpose of -out in terraform plan?

It saves a generated Terraform execution plan into a file.

Example:

terraform plan -out=tfplan

## Q12. How do you apply a saved plan?

terraform apply tfplan

## Q13. Can input variables have different data types?

Yes. Examples include:

- string
- number
- bool
- list
- set
- map
- object
- tuple

## Q14. What is variable validation?

Variable validation checks whether the supplied value meets defined conditions.

It helps prevent invalid configuration values.

## Q15. What does sensitive = true do?

It marks a variable as sensitive and redacts its value in normal CLI output where supported.

It does not guarantee encryption in state or plan files.

## Q16. Can we use the same Terraform code for dev and production?

Yes. We can use the same Terraform configuration and supply different variable values through separate variable files.

## Q17. What happens if the same variable is assigned in terraform.tfvars and through -var?

The CLI -var value takes precedence over terraform.tfvars.

## Q18. Does Terraform automatically load production.tfvars?

No. A custom file such as production.tfvars must be passed using -var-file.

## Q19. Does Terraform automatically load production.auto.tfvars?

Yes. Terraform automatically loads matching .auto.tfvars files from the working directory.

## Q20. Why should we avoid committing terraform.tfvars to Git?

It may contain sensitive values or environment-specific information. Secret values should be protected and should not be exposed through public repositories.

---

# Real-World DevOps Scenarios

## Scenario 1: Multiple Environments

A company has dev, QA, staging, and production environments.

Solution:

Use one Terraform configuration and separate variable files.

dev.tfvars

qa.tfvars

staging.tfvars

prod.tfvars

Execute the required environment using -var-file.

## Scenario 2: CI/CD Pipeline

A company uses GitHub Actions or Azure DevOps to deploy Azure infrastructure.

Solution:

- Store non-sensitive configuration in variable files or pipeline variables.
- Provide secrets through a secure secret-management integration.
- Run terraform init.
- Generate a saved plan.
- Review and approve the plan.
- Apply the approved plan.

## Scenario 3: Different Azure Regions

A company wants to deploy infrastructure in Australia East and Central India.

Solution:

Use a location input variable and supply the required region.

## Scenario 4: Avoid Hardcoding Passwords

A database needs a password.

Solution:

Use a sensitive input variable and provide its value through a secure pipeline or secret-management system.

Do not assume sensitive = true protects the value in state.

## Scenario 5: Reusable Infrastructure Module

A company wants to create multiple virtual machines with different names and sizes.

Solution:

Create a reusable Terraform module and expose its configurable properties as input variables.

---

# Revision Checklist

## Concepts

- [ ] Understand Terraform input variables.
- [ ] Understand variable blocks.
- [ ] Understand variable references using var.
- [ ] Understand default values.
- [ ] Understand string, number, and bool.
- [ ] Understand list, set, map, and object.
- [ ] Understand variable prompts.

## Variable Assignment

- [ ] Assign variables interactively.
- [ ] Pass values using -var.
- [ ] Generate a plan using -out.
- [ ] Apply a saved plan.
- [ ] Override using TF_VAR_ environment variables.
- [ ] Use terraform.tfvars.
- [ ] Use custom .tfvars files with -var-file.
- [ ] Understand .auto.tfvars.

## Advanced Supporting Concepts

- [ ] Understand variable precedence.
- [ ] Understand type constraints.
- [ ] Understand variable validation.
- [ ] Understand sensitive variables.
- [ ] Understand nullable variables.
- [ ] Understand secret-management practices.

## Practical Skills

- [ ] Create variables.tf.
- [ ] Create main.tf.
- [ ] Create terraform.tfvars.
- [ ] Deploy an Azure Resource Group.
- [ ] Override values using CLI arguments.
- [ ] Deploy using a custom variable file.
- [ ] Review a saved plan.
- [ ] Destroy test infrastructure safely.

---

# Final Summary

Terraform Input Variables make infrastructure code reusable and flexible.

Important commands:

terraform plan

terraform plan -var="environment=production"

terraform plan -out=tfplan

terraform apply tfplan

terraform plan -var-file="prod.tfvars"

terraform apply -var-file="prod.tfvars"

Important file types:

- variables.tf: Defines input variables.
- terraform.tfvars: Automatically loaded variable values.
- custom.tfvars: Custom variable values; use -var-file.
- dev.auto.tfvars: Automatically loaded variable values.
- main.tf: Main Terraform configuration.
- outputs.tf: Defines output values.

Most important interview concept:

**Input Variables allow us to use the same Terraform configuration for different environments by changing input values instead of modifying the infrastructure code.**