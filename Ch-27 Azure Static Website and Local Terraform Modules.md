

## Terraform Sections 29–30: Azure Static Website and Local Terraform Modules

# Section 29: Terraform Azure Static Website

## Course topics covered

1. Step 01 – Create Static Website Manually Using Azure Storage Account.
2. Step 02 – Create Terraform Configurations for Static Website Automation.
3. Step 03 – Execute Terraform Commands, Verify Static Website and Clean Up.

---

# 1. Step 01 – Create Static Website Manually Using Azure Storage Account

## 1.1 What is an Azure Static Website?

An Azure Static Website is a website hosted directly from an Azure Storage Account.

It is suitable for hosting static content such as:

- HTML files
- CSS files
- JavaScript files
- Images
- Fonts
- Static documentation
- Frontend application build files

A static website does not require a traditional web server such as Apache or Nginx to serve its files.

Azure Storage serves the website content through its static website endpoint.

### Example

Suppose you have developed a simple frontend website containing:

```text
index.html
style.css
script.js
logo.png
```

You can upload these files to an Azure Storage Account and enable its Static Website feature.

Azure provides an endpoint similar to:

```text
https://<storage-account>.zXX.web.core.windows.net/
```

The exact endpoint is provided by Azure after enabling the feature.

## 1.2 Static Website Architecture

```text
             User Browser
                  |
                  |
                  v
           Azure Static Website
                  |
                  |
                  v
           Azure Storage Account
                  |
                  |
                  v
               $web Container
                  |
          +-------+-------+
          |       |       |
          v       v       v
       index    CSS     JavaScript
       .html    Files     Files
```

### How does it work?

1. A user opens the website URL.
2. Azure Storage receives the HTTP request.
3. Azure Storage searches for the requested file in the `$web` container.
4. It returns the requested HTML, CSS, JavaScript or image file.
5. The browser displays the website.

## 1.3 What is an Azure Storage Account?

An Azure Storage Account provides cloud storage services.

It supports different storage services:

| Storage service | Purpose                                          |
| --------------- | ------------------------------------------------ |
| Blob Storage    | Store unstructured data                          |
| File Storage    | Shared file storage                              |
| Queue Storage   | Message storage                                  |
| Table Storage   | NoSQL key-value data                             |
| Static Website  | Host static website content through Blob Storage |

For Azure Static Website hosting, the Storage Account uses Blob Storage.

## 1.4 What is the `$web` Container?

When you enable Static Website hosting, Azure creates a special container called:

```text
$web
```

This container stores your website files.

Example:

```text
Storage Account
       |
       v
    $web
       |
       +----------------+
       |                |
       v                v
   index.html        error.html
       |
       +----------------+
       |                |
       v                v
    style.css        script.js
```

Important:

- `$web` is a special container.
- It stores static website files.
- The static website endpoint serves content from this container.
- You do not need to create a normal container with another name for the website.

## 1.5 What is the Index Document?

The index document is the default page displayed when someone opens the website's root URL.

Example:

```text
index.html
```

Suppose a user opens:

```text
https://<storage-account>.zXX.web.core.windows.net/
```

Azure Storage returns the configured index document.

## 1.6 What is the Error Document?

The error document is displayed when a requested website resource cannot be found or another applicable static website error occurs.

Example:

```text
error.html
```

You can configure a custom error page to provide a better user experience.

## 1.7 Create Static Website Manually Using Azure Portal

### Step 1: Open Azure Portal

Open:

[https://portal.azure.com/](https://portal.azure.com/)

Sign in using your Azure account.

### Step 2: Create a Storage Account

1. Search for **Storage accounts**.
2. Select **Create**.
3. Select your subscription.
4. Select or create a Resource Group.
5. Enter the Storage Account name.
6. Select the region.
7. Select the required performance and redundancy options.
8. Review the configuration.
9. Select **Create**.

Example:

| Property        | Example value        |
| --------------- | -------------------- |
| Resource Group  | `rg-static-website`  |
| Storage Account | `prinsstaticwebsite` |
| Region          | Australia East       |
| Performance     | Standard             |
| Redundancy      | LRS                  |

Storage Account names must be globally unique, lowercase and contain only letters and numbers.

### Step 3: Enable Static Website

After the Storage Account is created:

1. Open the Storage Account.
2. Go to **Data management**.
3. Select **Static website**.
4. Change the Static Website setting to **Enabled**.
5. Enter the index document name:

```text
index.html
```

6. Enter the error document path:

```text
error.html
```

7. Save the configuration.

Azure enables static website hosting and creates the `$web` container.

### Step 4: Upload Website Files

1. Open the Storage Account.
2. Select **Containers**.
3. Open `$web`.
4. Select **Upload**.
5. Upload your website files.

Example:

```text
index.html
error.html
style.css
script.js
```

### Step 5: Access the Website

Return to the Static Website page.

Copy the **Primary endpoint**.

Open the URL in your browser.

Your website should load.

\<text color="secondary" size="sm">Note: The website endpoint is separate from the normal Blob service endpoint.\</text>

## 1.8 Create a Sample Website

Create a working directory:

```bash
mkdir azure-static-website
```

Move into it:

```bash
cd azure-static-website
```

Create an HTML file:

```bash
nano index.html
```

Add:

```html
<!DOCTYPE html>
<html>
<head>
    <title>Azure Static Website</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <h1>Welcome to Azure Static Website</h1>
    <p>This website is hosted using Azure Storage Account.</p>
    <button onclick="showMessage()">Click Me</button>
    <script src="script.js"></script>
</body>
</html>
```

Create a CSS file:

```bash
nano style.css
```

Add:

```css
body {
    font-family: Arial, sans-serif;
    text-align: center;
    background-color: #f2f2f2;
    padding: 50px;
}

h1 {
    color: #0078d4;
}
```

Create a JavaScript file:

```bash
nano script.js
```

Add:

```javascript
function showMessage() {
    alert("Azure Static Website is working!");
}
```

Create the error document:

```bash
nano error.html
```

Add:

```html
<!DOCTYPE html>
<html>
<head>
    <title>Page Not Found</title>
</head>
<body>
    <h1>404 - Page Not Found</h1>
    <p>The requested page could not be found.</p>
</body>
</html>
```

Your project structure:

```text
azure-static-website/
│
├── index.html
├── error.html
├── style.css
└── script.js
```

---

# 2. Step 02 – Create Terraform Configurations for Static Website Automation

## 2.1 What is Infrastructure Automation?

Infrastructure automation means creating, configuring and managing cloud infrastructure through code instead of performing every operation manually.

Without Terraform:

- Create a Storage Account manually.
- Enable Static Website manually.
- Upload website files manually.
- Configure website settings manually.

With Terraform:

- Define Storage Account configuration.
- Enable Static Website hosting.
- Create website content resources.
- Upload website files through Terraform.
- Manage infrastructure using Terraform commands.

## 2.2 Architecture with Terraform

```text
             Terraform Configuration
                       |
                       v
                Azure Provider
                       |
                       v
                Azure Storage
                   Account
                       |
                       v
              Static Website Enabled
                       |
                       v
                  $web Container
                       |
             +---------+---------+
             |         |         |
             v         v         v
          index.html  CSS      JavaScript
                       |
                       v
               Static Website URL
```

## 2.3 Create Terraform Project Structure

Create a directory:

```bash
mkdir terraform-static-website
```

Move into the directory:

```bash
cd terraform-static-website
```

Create these files:

```text
terraform-static-website/
│
├── main.tf
├── variables.tf
├── outputs.tf
├── terraform.tfvars
│
└── website/
    ├── index.html
    ├── error.html
    ├── style.css
    └── script.js
```

Create the website folder:

```bash
mkdir website
```

Copy the website files into this folder.

## 2.4 Configure the Terraform Provider

Create `main.tf`:

```bash
nano main.tf
```

Add:

```hcl
terraform {
  required_version = ">= 1.3.0"

  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 4.0"
    }
  }
}

provider "azurerm" {
  features {}

  subscription_id = var.subscription_id
}

resource "azurerm_resource_group" "rg" {
  name     = var.resource_group_name
  location = var.location

  tags = {
    Environment = var.environment
    ManagedBy   = "Terraform"
  }
}

resource "azurerm_storage_account" "storage" {
  name                     = var.storage_account_name
  resource_group_name      = azurerm_resource_group.rg.name
  location                 = azurerm_resource_group.rg.location
  account_tier             = "Standard"
  account_replication_type = "LRS"

  min_tls_version                 = "TLS1_2"
  allow_nested_items_to_be_public = false

  static_website {
    index_document     = "index.html"
    error_404_document = "error.html"
  }

  tags = {
    Environment = var.environment
    ManagedBy   = "Terraform"
  }
}

resource "azurerm_storage_blob" "website_files" {
  for_each = fileset("${path.module}/website", "**")

  name                   = each.value
  storage_account_name   = azurerm_storage_account.storage.name
  storage_container_name = "$web"
  type                   = "Block"
  source                 = "${path.module}/website/${each.value}"

  content_type = lookup(
    {
      html = "text/html"
      css  = "text/css"
      js   = "application/javascript"
      png  = "image/png"
      jpg  = "image/jpeg"
      jpeg = "image/jpeg"
      svg  = "image/svg+xml"
    },
    lower(element(reverse(split(".", each.value)), 0)),
    "application/octet-stream"
  )
}
```

### Explanation of the configuration

#### Terraform Block

```hcl
terraform {
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 4.0"
    }
  }
}
```

Defines the required Azure provider.

#### Provider Block

```hcl
provider "azurerm" {
  features {}

  subscription_id = var.subscription_id
}
```

Configures Terraform to work with Azure.

#### Resource Group

```hcl
resource "azurerm_resource_group" "rg"
```

Creates the Azure Resource Group.

#### Storage Account

```hcl
resource "azurerm_storage_account" "storage"
```

Creates the Azure Storage Account.

#### Static Website Block

```hcl
static_website {
  index_document     = "index.html"
  error_404_document = "error.html"
}
```

Enables static website hosting and configures the default and error documents.

#### Website Blob Resource

```hcl
resource "azurerm_storage_blob" "website_files"
```

Uploads the website files to the `$web` container.

#### Understand `for_each`

```hcl
for_each = fileset("${path.module}/website", "**")
```

This retrieves files from the website directory.

For example:

```text
index.html
error.html
style.css
script.js
```

Terraform creates a Blob resource for every file returned by `fileset`.

#### Understand `path.module`

```hcl
path.module
```

This represents the filesystem path of the module containing the expression.

It helps Terraform locate the website files relative to the configuration.

#### Understand `lookup`

```hcl
lookup(map, key, default)
```

The lookup function retrieves the correct MIME content type based on the file extension.

Examples:

| File         | Content type             |
| ------------ | ------------------------ |
| `index.html` | `text/html`              |
| `style.css`  | `text/css`               |
| `script.js`  | `application/javascript` |
| `logo.png`   | `image/png`              |

The default is `application/octet-stream`.

## 2.5 Create Input Variables

Create `variables.tf`:

```bash
nano variables.tf
```

Add:

```hcl
variable "subscription_id" {
  description = "Azure subscription ID"
  type        = string
}

variable "resource_group_name" {
  description = "Resource Group name"
  type        = string
}

variable "location" {
  description = "Azure region"
  type        = string
  default     = "Australia East"
}

variable "storage_account_name" {
  description = "Globally unique Storage Account name"
  type        = string
}

variable "environment" {
  description = "Deployment environment"
  type        = string
  default     = "Development"
}
```

## 2.6 Create terraform.tfvars

```bash
nano terraform.tfvars
```

Add:

```hcl
subscription_id      = "YOUR_SUBSCRIPTION_ID"
resource_group_name  = "rg-static-website"
location             = "Australia East"
storage_account_name = "YOURUNIQUESTORAGE123"
environment          = "Development"
```

Replace the placeholder subscription ID and Storage Account name with valid values.

Storage Account names must be globally unique.

## 2.7 Create Output Values

Create `outputs.tf`:

```bash
nano outputs.tf
```

Add:

```hcl
output "resource_group_name" {
  value = azurerm_resource_group.rg.name
}

output "storage_account_name" {
  value = azurerm_storage_account.storage.name
}

output "static_website_endpoint" {
  description = "Azure Static Website endpoint"
  value       = azurerm_storage_account.storage.primary_web_endpoint
}

output "static_website_host" {
  value = azurerm_storage_account.storage.primary_web_host
}
```

### Understand the Output

```hcl
primary_web_endpoint
```

Returns the static website endpoint.

Example:

```text
https://yourstorage.zXX.web.core.windows.net/
```

This is the URL you can open in your browser.

## 2.8 Important Security Consideration

The static website endpoint is designed to serve public website content.

Do not upload:

- Passwords
- API keys
- Private certificates
- Database credentials
- Sensitive application configuration

The `allow_nested_items_to_be_public = false` setting prevents ordinary container-level anonymous access configuration, but it does not make static website content private. The static website endpoint is publicly accessible.

For private website delivery, consider a different architecture with appropriate authentication and access controls.

---

# 3. Step 03 – Execute Terraform Commands, Verify Static Website and Clean Up

## 3.1 Prerequisites

Before executing Terraform, verify:

- Azure CLI installed.
- Terraform installed.
- Azure subscription available.
- Azure authentication successful.
- Required Azure permissions available.
- Website files exist in the website directory.

Login:

```bash
az login
```

Check Azure subscription:

```bash
az account show --output table
```

Set the subscription:

```bash
az account set --subscription "<SUBSCRIPTION_ID>"
```

## 3.2 Initialize Terraform

```bash
terraform init
```

Terraform initializes the working directory and downloads the Azure provider.

## 3.3 Format Configuration

```bash
terraform fmt -recursive
```

This formats Terraform configuration files.

## 3.4 Validate Configuration

```bash
terraform validate
```

Expected result:

```text
Success! The configuration is valid.
```

## 3.5 Generate Terraform Plan

```bash
terraform plan
```

Terraform identifies the resources it plans to create.

Expected resources:

1. Azure Resource Group.
2. Azure Storage Account.
3. Website blobs in `$web`.

## 3.6 Apply Terraform Configuration

```bash
terraform apply
```

Review the plan and confirm with:

```text
yes
```

Terraform creates the Storage Account, enables static website hosting and uploads website files.

## 3.7 Verify Storage Account

```bash
az storage account show --name "<STORAGE_ACCOUNT_NAME>" --resource-group rg-static-website --output table
```

## 3.8 Verify Static Website Configuration

```bash
az storage blob service-properties show --account-name "<STORAGE_ACCOUNT_NAME>" --auth-mode login --query "staticWebsite" --output json
```

This command displays static website configuration.

## 3.9 Verify the `$web` Container

```bash
az storage container show --account-name "<STORAGE_ACCOUNT_NAME>" --name '$web' --auth-mode login --output table
```

## 3.10 Verify Uploaded Website Files

```bash
az storage blob list --account-name "<STORAGE_ACCOUNT_NAME>" --container-name '$web' --auth-mode login --output table
```

You should see files such as:

```text
index.html
error.html
style.css
script.js
```

## 3.11 Get Static Website URL

```bash
terraform output -raw static_website_endpoint
```

Example:

```text
https://yourstorage.zXX.web.core.windows.net/
```

Open the URL in your browser.

## 3.12 Test Using curl

```bash
curl -I "$(terraform output -raw static_website_endpoint)"
```

You should receive an HTTP success response if the website is correctly configured.

Check the page content:

```bash
curl "$(terraform output -raw static_website_endpoint)"
```

You should see the HTML content.

## 3.13 Understand the Deployment Workflow

```text
Developer
   |
   v
Website Files
   |
   v
Terraform Configuration
   |
   v
terraform init
   |
   v
terraform validate
   |
   v
terraform plan
   |
   v
terraform apply
   |
   v
Azure Storage Account
   |
   v
Static Website Enabled
   |
   v
Website Files Uploaded
   |
   v
Public Website Endpoint
```

## 3.14 Clean Up Resources

Before cleanup:

```bash
terraform plan -destroy
```

Destroy resources:

```bash
terraform destroy
```

Confirm with:

```text
yes
```

Verify the Resource Group:

```bash
az group exists --name rg-static-website
```

Expected result:

```text
false
```

**Important:** Terraform destroy removes the resources managed by the Terraform state. Only run this in your dedicated practice environment.

---

# Section 29 – Important Interview Questions

### Q1. What is Azure Static Website hosting?

It is a feature of Azure Storage that allows you to host static HTML, CSS, JavaScript and other website files.

### Q2. Which Azure service is used for static website hosting?

Azure Storage Account with Blob Storage.

### Q3. What is the `$web` container?

It is a special Blob Storage container used to store static website content.

### Q4. What is the index document?

It is the default HTML file displayed when a user opens the website root URL.

### Q5. What is the error document?

It is the configured page used when a requested website resource cannot be found or an applicable error occurs.

### Q6. Does Azure Static Website hosting require an Azure VM?

No. Azure Storage serves static website content without requiring a VM.

### Q7. Can we host a React frontend on Azure Static Website?

Yes. You can upload the production build output of a React application.

### Q8. Can we host a backend API in Azure Static Website hosting?

No. Static Website hosting does not execute server-side application code. A backend API needs a separate service such as Azure App Service or Azure Functions.

### Q9. What is `primary_web_endpoint`?

It is the Terraform output attribute that provides the static website URL.

### Q10. How can Terraform upload website files?

You can use the `azurerm_storage_blob` resource, together with `fileset` and `for_each`, to upload multiple files.

---

# Section 30: Terraform Modules – Build Local Terraform Module

## Course topics covered

1. Step 01 – Understand Child Modules and Create It.
2. Step 02 – Create Root Module Terraform Configurations.
3. Step 03 – Execute Terraform Commands, Verify and Clean Up Static Website Created.
4. Step 04 – Understand Terraform `get` Command.

---

# 4. Step 01 – Understand Child Modules and Create It

## 4.1 What is a Local Child Module?

A local child module is a reusable Terraform configuration stored in a local directory.

Instead of keeping all infrastructure configuration in one `main.tf` file, you can separate it into multiple modules.

For example:

```text
terraform-project/
│
├── main.tf
│
└── modules/
    └── static-website/
        ├── main.tf
        ├── variables.tf
        └── outputs.tf
```

Here:

- Root module: `terraform-project`
- Child module: `modules/static-website`

The root module calls the child module.

## 4.2 Why Do We Need Local Modules?

Suppose you have multiple projects:

- Project A – Static Website
- Project B – Documentation Website
- Project C – Frontend Website

All three projects require an Azure Storage Account with static website hosting.

Instead of writing the same Terraform code repeatedly, create a reusable local module.

```text
                Root Project
                     |
          +----------+----------+
          |          |          |
          v          v          v
       Project A  Project B  Project C
          |          |          |
          +----------+----------+
                     |
                     v
              Static Website
                 Module
                     |
                     v
              Azure Storage
                 Account
```

## 4.3 Root Module vs Child Module

| Root module             | Child module                      |
| ----------------------- | --------------------------------- |
| Main Terraform project  | Reusable Terraform configuration  |
| Runs Terraform commands | Called by root module             |
| Passes module inputs    | Receives module inputs            |
| Uses module outputs     | Exposes module outputs            |
| Contains module blocks  | Contains infrastructure resources |

## 4.4 Create Local Module Project Structure

Create a project:

```bash
mkdir terraform-local-module
```

Move into it:

```bash
cd terraform-local-module
```

Create the module folder:

```bash
mkdir -p modules/static-website/website
```

Create the following structure:

```text
terraform-local-module/
│
├── main.tf
├── variables.tf
├── outputs.tf
├── terraform.tfvars
│
└── modules/
    └── static-website/
        │
        ├── main.tf
        ├── variables.tf
        ├── outputs.tf
        │
        └── website/
            ├── index.html
            ├── error.html
            ├── style.css
            └── script.js
```

## 4.5 Create Child Module main.tf

```bash
nano modules/static-website/main.tf
```

Add:

```hcl
resource "azurerm_storage_account" "storage" {
  name                     = var.storage_account_name
  resource_group_name      = var.resource_group_name
  location                 = var.location
  account_tier             = "Standard"
  account_replication_type = "LRS"

  min_tls_version                 = "TLS1_2"
  allow_nested_items_to_be_public = false

  static_website {
    index_document     = var.index_document
    error_404_document = var.error_document
  }

  tags = {
    Environment = var.environment
    ManagedBy   = "Terraform Child Module"
  }
}

resource "azurerm_storage_blob" "website_files" {
  for_each = fileset("${path.module}/website", "**")

  name                   = each.value
  storage_account_name   = azurerm_storage_account.storage.name
  storage_container_name = "$web"
  type                   = "Block"
  source                 = "${path.module}/website/${each.value}"

  content_type = lookup(
    {
      html = "text/html"
      css  = "text/css"
      js   = "application/javascript"
      png  = "image/png"
      jpg  = "image/jpeg"
      jpeg = "image/jpeg"
      svg  = "image/svg+xml"
    },
    lower(element(reverse(split(".", each.value)), 0)),
    "application/octet-stream"
  )
}
```

This child module creates:

1. Azure Storage Account.
2. Static Website configuration.
3. Website content blobs.

## 4.6 Create Child Module Variables

Create:

```bash
nano modules/static-website/variables.tf
```

Add:

```hcl
variable "storage_account_name" {
  description = "Globally unique Storage Account name"
  type        = string
}

variable "resource_group_name" {
  description = "Resource Group name"
  type        = string
}

variable "location" {
  description = "Azure region"
  type        = string
}

variable "environment" {
  description = "Deployment environment"
  type        = string
  default     = "Development"
}

variable "index_document" {
  description = "Static website index file"
  type        = string
  default     = "index.html"
}

variable "error_document" {
  description = "Static website error file"
  type        = string
  default     = "error.html"
}
```

## 4.7 Create Child Module Outputs

Create:

```bash
nano modules/static-website/outputs.tf
```

Add:

```hcl
output "storage_account_name" {
  value = azurerm_storage_account.storage.name
}

output "static_website_endpoint" {
  value = azurerm_storage_account.storage.primary_web_endpoint
}

output "static_website_host" {
  value = azurerm_storage_account.storage.primary_web_host
}

output "storage_account_id" {
  value = azurerm_storage_account.storage.id
}
```

These outputs allow the root module to retrieve information from the child module.

---

# 5. Step 02 – Create Root Module Terraform Configurations

## 5.1 What is the Root Module?

The root module is the main Terraform project directory.

It calls the child module and passes the required input variables.

In our example, the root module creates a Resource Group and calls the static website child module.

## 5.2 Create Root main.tf

```bash
nano main.tf
```

Add:

```hcl
terraform {
  required_version = ">= 1.3.0"

  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 4.0"
    }
  }
}

provider "azurerm" {
  features {}

  subscription_id = var.subscription_id
}

resource "azurerm_resource_group" "rg" {
  name     = var.resource_group_name
  location = var.location

  tags = {
    Environment = var.environment
    ManagedBy   = "Terraform"
  }
}

module "static_website" {
  source = "./modules/static-website"

  storage_account_name = var.storage_account_name
  resource_group_name  = azurerm_resource_group.rg.name
  location             = azurerm_resource_group.rg.location
  environment          = var.environment

  index_document = "index.html"
  error_document = "error.html"
}
```

## 5.3 Understand the Module Block

```hcl
module "static_website" {
  source = "./modules/static-website"
}
```

Explanation:

- `module` – Terraform module block.
- `static_website` – Module label.
- `source` – Location of the child module.

The root module calls the child module using this block.

## 5.4 Understand Input Variable Passing

```hcl
storage_account_name = var.storage_account_name
```

This passes the root variable to the child module.

Similarly:

```hcl
resource_group_name = azurerm_resource_group.rg.name
```

This passes the Resource Group name created by the root module.

## 5.5 Create Root variables.tf

```bash
nano variables.tf
```

Add:

```hcl
variable "subscription_id" {
  description = "Azure subscription ID"
  type        = string
}

variable "resource_group_name" {
  description = "Resource Group name"
  type        = string
}

variable "location" {
  description = "Azure region"
  type        = string
  default     = "Australia East"
}

variable "storage_account_name" {
  description = "Globally unique Storage Account name"
  type        = string
}

variable "environment" {
  description = "Deployment environment"
  type        = string
  default     = "Development"
}
```

## 5.6 Create Root terraform.tfvars

```bash
nano terraform.tfvars
```

Add:

```hcl
subscription_id      = "YOUR_SUBSCRIPTION_ID"
resource_group_name  = "rg-local-module-demo"
location             = "Australia East"
storage_account_name = "YOURUNIQUESTORAGE456"
environment          = "Development"
```

Replace the placeholders with valid values.

## 5.7 Create Root outputs.tf

```bash
nano outputs.tf
```

Add:

```hcl
output "resource_group_name" {
  value = azurerm_resource_group.rg.name
}

output "storage_account_name" {
  value = module.static_website.storage_account_name
}

output "static_website_endpoint" {
  value = module.static_website.static_website_endpoint
}

output "static_website_host" {
  value = module.static_website.static_website_host
}

output "storage_account_id" {
  value = module.static_website.storage_account_id
}
```

### Important concept: Module Output Referencing

The following line:

```hcl
value = module.static_website.static_website_endpoint
```

means:

1. Access the child module named `static_website`.
2. Access the output named `static_website_endpoint`.
3. Return the value from the root module.

## 5.8 Understand the Complete Architecture

```text
              ROOT MODULE
                   |
                   |
             main.tf
                   |
                   v
          Resource Group Created
                   |
                   v
        module "static_website"
                   |
                   v
           CHILD MODULE
                   |
          +--------+--------+
          |                 |
          v                 v
    Storage Account     Website Files
          |                 |
          v                 v
    Static Website       Blob Upload
          |
          v
     $web Container
          |
          v
   Static Website Endpoint
          |
          v
       ROOT OUTPUT
```

---

# 6. Step 03 – Execute Terraform Commands, Verify and Clean Up Static Website Created

## 6.1 Login to Azure

```bash
az login
```

Check subscription:

```bash
az account show --output table
```

Set the required subscription:

```bash
az account set --subscription "<SUBSCRIPTION_ID>"
```

## 6.2 Initialize Terraform

Run from the root module directory:

```bash
terraform init
```

Terraform initializes the provider and local child module.

## 6.3 Format Terraform Configuration

```bash
terraform fmt -recursive
```

## 6.4 Validate Configuration

```bash
terraform validate
```

## 6.5 Review Terraform Plan

```bash
terraform plan
```

Terraform should identify:

- Resource Group
- Storage Account
- Static Website configuration
- Website files

## 6.6 Apply Terraform Configuration

```bash
terraform apply
```

Review the plan and enter:

```text
yes
```

Terraform deploys the resources.

## 6.7 Verify Terraform Outputs

```bash
terraform output
```

Get the static website URL:

```bash
terraform output -raw static_website_endpoint
```

## 6.8 Verify Azure Resource Group

```bash
az group show --name rg-local-module-demo --output table
```

## 6.9 Verify Storage Account

```bash
az storage account show --name "<STORAGE_ACCOUNT_NAME>" --resource-group rg-local-module-demo --output table
```

## 6.10 Verify Website Files

```bash
az storage blob list --account-name "<STORAGE_ACCOUNT_NAME>" --container-name '$web' --auth-mode login --output table
```

## 6.11 Test Website

```bash
curl -I "$(terraform output -raw static_website_endpoint)"
```

Open the output URL in your browser.

## 6.12 Understand Why We Use Modules

Suppose another application also requires a static website.

You can call the same child module again:

```hcl
module "second_static_website" {
  source = "./modules/static-website"

  storage_account_name = "anotheruniquestorage789"
  resource_group_name  = azurerm_resource_group.rg.name
  location             = azurerm_resource_group.rg.location
  environment          = "Testing"

  index_document = "index.html"
  error_document = "error.html"
}
```

However, this second module call expects its website files in the same module directory because the child module uses `path.module`.

For different website content, create a configurable source directory variable or separate module directories. Also ensure each Storage Account name is globally unique.

## 6.13 Clean Up

Review the destroy plan:

```bash
terraform plan -destroy
```

Destroy resources:

```bash
terraform destroy
```

Verify the Resource Group:

```bash
az group exists --name rg-local-module-demo
```

Expected output:

```text
false
```

---

# 7. Step 04 – Understand Terraform get Command

## 7.1 What is terraform get?

The `terraform get` command downloads and updates child modules referenced in the Terraform configuration.

It is particularly useful when working with local, Git or Registry modules.

Example:

```hcl
module "static_website" {
  source = "./modules/static-website"
}
```

Terraform identifies the module source.

## 7.2 Basic Syntax

```bash
terraform get
```

This downloads missing child modules.

## 7.3 Update Modules

```bash
terraform get -update
```

This updates installed modules where the source permits an update.

For versioned Registry modules, the version constraints in the module block still apply.

## 7.4 Understand the `.terraform/modules` Directory

After initializing or downloading modules, Terraform stores downloaded module information under:

```text
.terraform/
    |
    v
 modules/
    |
    v
 modules.json
```

The module source and downloaded module information are tracked in the local Terraform working directory.

## 7.5 Difference Between terraform init and terraform get

| Feature                      | terraform init                   | terraform get  |
| ---------------------------- | -------------------------------- | -------------- |
| Initialize working directory | Yes                              | No             |
| Download providers           | Yes                              | No             |
| Download child modules       | Yes                              | Yes            |
| Update module installation   | With `-upgrade` where applicable | With `-update` |
| Configure backend            | Yes                              | No             |
| Recommended initial command  | Yes                              | No             |

### Important

In modern Terraform workflows, `terraform init` is the standard command for initializing providers, backends and modules.

`terraform get` is a narrower command for retrieving child modules.

For most new projects, run:

```bash
terraform init
```

If you change module source references, run `terraform init` again.

---

# 8. Section 30 – Common Errors and Troubleshooting

## Error 1: Local Module Directory Not Found

Example:

```text
Unreadable module directory
```

Possible causes:

- Incorrect source path.
- Module directory not created.
- Incorrect folder name.

Check:

```bash
ls -R
```

Expected directory:

```text
modules/static-website/
```

Then:

```bash
terraform init
```

## Error 2: Missing Required Module Input

Example:

```text
Missing required argument
```

Check that the root module passes every required child module variable.

Example:

```hcl
module "static_website" {
  source = "./modules/static-website"

  storage_account_name = var.storage_account_name
  resource_group_name  = azurerm_resource_group.rg.name
  location             = var.location
}
```

## Error 3: Unsupported Module Output

Example:

```text
Unsupported attribute
```

Possible reason:

The root module references an output that does not exist in the child module.

Verify:

```hcl
output "static_website_endpoint" {
  value = azurerm_storage_account.storage.primary_web_endpoint
}
```

And the root module reference:

```hcl
module.static_website.static_website_endpoint
```

Both names must match.

## Error 4: Storage Account Name Already Exists

Example:

```text
StorageAccountAlreadyTaken
```

Storage Account names must be globally unique.

Choose a different lowercase name containing only letters and numbers.

## Error 5: Website Returns 404

Possible reasons:

- Index document is missing.
- Incorrect filename.
- Website file was not uploaded.
- Static website hosting is disabled.

Verify the `$web` container:

```bash
az storage blob list --account-name "<STORAGE_ACCOUNT_NAME>" --container-name '$web' --auth-mode login --output table
```

Check that the index file exists:

```text
index.html
```

## Error 6: Static Website Returns 403

Possible reasons:

- Static website hosting is not enabled.
- The request is being sent to the wrong endpoint.
- A network or security policy is blocking access.

Check the static website endpoint and configuration in Azure Portal.

## Error 7: Terraform Does Not Detect New Website Files

Check the file path used by `fileset`:

```hcl
for_each = fileset("${path.module}/website", "**")
```

Ensure the files exist inside the expected directory.

Then run:

```bash
terraform plan
```

---

# 9. Important Interview Questions and Answers

## Azure Static Website

### Q1. What is Azure Static Website hosting?

It is a feature of Azure Storage used to host static website files.

### Q2. What is the `$web` container?

It is the special container that stores static website files.

### Q3. Can we host an Angular or React application?

Yes. Upload the production build files to the `$web` container.

### Q4. Can we run backend APIs in static website hosting?

No. Static website hosting does not execute backend code.

### Q5. What is the index document?

It is the default document displayed when a user opens the website root URL.

### Q6. What is the error document?

It is the configured error page used when an applicable website error occurs.

### Q7. How can Terraform enable static website hosting?

By using the `static_website` block inside `azurerm_storage_account`.

### Q8. How can Terraform upload website files?

Using the `azurerm_storage_blob` resource.

### Q9. What is `fileset`?

It is a Terraform function that returns a set of filenames matching a pattern inside a directory.

### Q10. What is `path.module`?

It returns the filesystem path of the module where the expression is defined.

## Terraform Local Modules

### Q11. What is a local child module?

A reusable Terraform configuration stored in a local directory.

### Q12. How do you call a local module?

Example:

```hcl
module "static_website" {
  source = "./modules/static-website"
}
```

### Q13. What is the root module?

It is the main Terraform working directory from which Terraform commands are executed.

### Q14. What is the difference between root and child modules?

The root module calls and coordinates child modules. Child modules contain reusable infrastructure configuration.

### Q15. How do you pass variables to a child module?

By specifying input arguments in the module block.

### Q16. How do you access a child module output?

Example:

```hcl
module.static_website.static_website_endpoint
```

### Q17. What is terraform get?

It retrieves child modules referenced in Terraform configuration.

### Q18. What is the difference between terraform init and terraform get?

`terraform init` initializes the working directory and installs providers, configures the backend and downloads modules. `terraform get` focuses on downloading or updating child modules.

### Q19. Can we reuse the same child module multiple times?

Yes. You can call the same module with different labels and input values.

### Q20. Why do we use local modules?

To reuse code, improve organization, reduce duplication and simplify maintenance.

---

# 10. Real-World DevOps Scenario

## Scenario: Deploy Multiple Static Websites

Imagine your organization has three frontend applications:

- Company Website
- Employee Portal
- Documentation Website

Each website needs its own Azure Storage Account and static website configuration.

Instead of writing the same Terraform configuration three times, create one reusable local module.

```text
                 ROOT MODULE
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
      Company      Employee    Documentation
      Website       Portal       Website
          |           |           |
          +-----------+-----------+
                      |
                      v
             Static Website Module
                      |
                      v
               Azure Storage
                  Accounts
```

### Benefits

- Common infrastructure configuration.
- Less code duplication.
- Easier maintenance.
- Standard deployment process.
- Consistent resource configuration.
- Easier expansion when new websites are required.

---

# 11. Final Revision Checklist

## Section 29 – Azure Static Website

- [ ] Understand Azure Static Website hosting.
- [ ] Understand Azure Storage Account.
- [ ] Understand `$web` container.
- [ ] Understand index document.
- [ ] Understand error document.
- [ ] Create Storage Account manually.
- [ ] Enable Static Website hosting.
- [ ] Upload HTML, CSS and JavaScript files.
- [ ] Access the website endpoint.
- [ ] Create Terraform configuration.
- [ ] Configure the Azure provider.
- [ ] Create Storage Account using Terraform.
- [ ] Enable Static Website using Terraform.
- [ ] Upload files using `azurerm_storage_blob`.
- [ ] Use `fileset` and `for_each`.
- [ ] Verify website endpoint.
- [ ] Clean up resources.

## Section 30 – Local Terraform Modules

- [ ] Understand child modules.
- [ ] Understand root modules.
- [ ] Create local module directory.
- [ ] Create child module `main.tf`.
- [ ] Create child module `variables.tf`.
- [ ] Create child module `outputs.tf`.
- [ ] Create root module configuration.
- [ ] Call the child module using `source`.
- [ ] Pass input variables.
- [ ] Reference child module outputs.
- [ ] Run `terraform init`.
- [ ] Run `terraform validate`.
- [ ] Run `terraform plan`.
- [ ] Run `terraform apply`.
- [ ] Verify the static website.
- [ ] Understand `terraform get`.
- [ ] Understand `terraform get -update`.
- [ ] Clean up resources.

---

# 12. Important Commands – Quick Revision

| Command                    | Purpose                         |
| -------------------------- | ------------------------------- |
| `terraform init`           | Initialize Terraform            |
| `terraform fmt -recursive` | Format all Terraform files      |
| `terraform validate`       | Validate configuration          |
| `terraform plan`           | Review infrastructure changes   |
| `terraform apply`          | Create or update infrastructure |
| `terraform output`         | Display Terraform outputs       |
| `terraform get`            | Download child modules          |
| `terraform get -update`    | Update child modules            |
| `terraform destroy`        | Remove managed infrastructure   |

## Final Summary

**Section 29 – Azure Static Website**

You learned how to create an Azure Static Website manually and automate its deployment using Terraform. You also learned how to configure the `$web` container, upload website files and verify the website endpoint.

**Section 30 – Local Terraform Modules**

You learned how to create a reusable local child module, call it from the root module, pass input variables, reference module outputs and use the `terraform get` command.

**Most important concepts to remember:**

```hcl
static_website {
  index_document     = "index.html"
  error_404_document = "error.html"
}
```

```hcl
for_each = fileset("${path.module}/website", "**")
```

```hcl
module "static_website" {
  source = "./modules/static-website"
}
```

```hcl
module.static_website.static_website_endpoint
```

