

# Section 25: Terraform Provisioners – File, remote-exec and local-exec

## Course topics covered

1. Step 00 – Terraform Provisioners Overall Introduction.
2. Step 01 – Understand File Provisioner, Self Object and Create Connection Block.
3. Step 02 – Understand Creation-Time Provisioner and Create File Provisioners.
4. Step 03 – Execute Terraform Commands and Verify Files Provisioned to Linux VM.
5. Step 04 – Provisioners `on_failure = continue` or `fail`, Verify and Cleanup.
6. Step 05 – Remote-exec Provisioner Demo.
7. Step 06 – Local-exec Provisioner Demo.

---

# 1. Step 00 – Terraform Provisioners Overall Introduction

## 1.1 What is a Terraform Provisioner?

A Terraform provisioner is a feature that allows you to execute scripts or commands during the creation or destruction of a resource.

Terraform is primarily designed to create and manage infrastructure.

For example, Terraform can create:

- Azure Virtual Machines.
- Azure Virtual Networks.
- Azure Storage Accounts.
- AWS EC2 Instances.
- Google Cloud Virtual Machines.

Sometimes, after creating a resource, you also need to perform additional configuration.

For example:

- Copy a configuration file to a Linux VM.
- Install a package.
- Execute a shell script.
- Create a directory.
- Start an application.
- Configure a service.

Terraform provisioners can perform these tasks.

## 1.2 Why do we need provisioners?

Consider this real-world scenario:

You have created an Azure Linux Virtual Machine using Terraform.

After creating the VM, you want to:

1. Copy an application configuration file to the VM.
2. Install Nginx.
3. Start the Nginx service.
4. Verify that the service is running.

Terraform can create the VM, while provisioners can execute the additional commands.

## 1.3 Types of Terraform Provisioners

Terraform commonly provides three built-in provisioner types:

| Provisioner | Purpose | Execution location |
|---|---|---|
| `file` | Copy files to or from a remote machine | Transfers files between local and remote |
| `remote-exec` | Execute commands on a remote machine | Remote machine |
| `local-exec` | Execute commands or scripts locally | Machine running Terraform |

### A. File Provisioner

The file provisioner transfers files or directories between the machine running Terraform and a remote resource.

Example:

```hcl
provisioner "file" {
  source      = "app.conf"
  destination = "/tmp/app.conf"
}
```

Meaning:

- `source`: File on the machine running Terraform.
- `destination`: Location on the remote machine.

### B. Remote-exec Provisioner

The remote-exec provisioner executes commands on a remote machine.

Example:

```hcl
provisioner "remote-exec" {
  inline = [
    "sudo apt-get update",
    "sudo apt-get install -y nginx",
    "sudo systemctl start nginx"
  ]
}
```

These commands execute on the remote Linux VM, not on your local computer.

### C. Local-exec Provisioner

The local-exec provisioner executes a command on the machine running Terraform.

Example:

```hcl
provisioner "local-exec" {
  command = "echo Terraform deployment completed"
}
```

This command runs locally.

## 1.4 How provisioners work

<escape>
Terraform Configuration
        |
        v
terraform apply
        |
        v
Create Infrastructure
        |
        v
Provisioner Execution
        |
        +-----------------------+
        |                       |
        v                       v
   File Provisioner       Remote-exec
        |                       |
        v                       v
   Copy Files             Run Remote Commands

        Local-exec
             |
             v
      Run Local Commands
</escape>

## 1.5 Important: Provisioners are a last resort

Terraform documentation recommends using provisioners only when there is no better alternative.

Why?

- Provisioners can fail independently of infrastructure creation.
- Terraform cannot fully model the actions performed inside arbitrary scripts.
- Re-running a provisioner may not be automatic.
- Provisioners can make infrastructure deployments harder to maintain.

Prefer these alternatives where appropriate:

| Requirement | Preferred alternative |
|---|---|
| Install software on Azure VM | Azure VM Custom Script Extension |
| Configure Linux servers | Ansible or configuration management |
| Build application image | Docker image or Packer |
| Configure Azure infrastructure | Terraform resources and modules |
| Run CI/CD tasks | GitHub Actions or Azure DevOps pipelines |

**Remember:** Use Terraform provisioners when other infrastructure or configuration-management approaches are not suitable.

---

# 2. Step 01 – Understand File Provisioner, Self Object and Create Connection Block

## 2.1 What is the File Provisioner?

The file provisioner is used to copy files and directories between the local machine and a remote machine.

For example:

You have an application configuration file on your Ubuntu laptop:

```text
app.conf
```

You want to copy this file to an Azure Linux VM:

```text
/tmp/app.conf
```

Terraform can perform this operation using the file provisioner.

## 2.2 File Provisioner Syntax

```hcl
provisioner "file" {
  source      = "local-file-path"
  destination = "remote-file-path"
}
```

### Explanation

**source**

The location of the file or directory on the machine running Terraform.

**destination**

The destination location on the remote machine.

## 2.3 What is a Connection Block?

The connection block specifies how Terraform connects to a remote machine.

For example, when connecting to a Linux VM, Terraform generally uses SSH.

For a Windows VM, Terraform can use WinRM.

### SSH Connection Example

```hcl
connection {
  type        = "ssh"
  user        = "azureuser"
  private_key = file("~/.ssh/id_rsa")
  host        = self.public_ip_address
}
```

Explanation:

| Attribute | Meaning |
|---|---|
| `type` | Connection protocol |
| `user` | Remote machine username |
| `private_key` | SSH private key used for authentication |
| `host` | IP address or hostname of the remote machine |

### Important

The VM must be reachable from the machine running Terraform.

For an SSH connection, check:

- The VM has a reachable IP address or hostname.
- SSH port 22 is allowed by the network security rules.
- The username is correct.
- The private key matches the public key configured on the VM.
- The SSH service is running.

## 2.4 What is the Self Object?

Terraform provides a special reference called:

```hcl
self
```

It allows a provisioner or connection block to reference attributes of the resource that contains the provisioner.

For example:

```hcl
host = self.public_ip_address
```

This retrieves the public IP address from the resource containing the provisioner.

### Why use self?

Consider this resource:

```hcl
resource "azurerm_linux_virtual_machine" "vm" {
  # VM configuration

  provisioner "remote-exec" {
    inline = [
      "echo Connected successfully"
    ]

    connection {
      type        = "ssh"
      user        = "azureuser"
      private_key = file("~/.ssh/id_rsa")
      host        = self.public_ip_address
    }
  }
}
```

The `self` object refers to the VM resource.

**Important:** Inside a provisioner or its connection block, use `self` to access the containing resource's attributes. Do not reference the resource by its full Terraform address there, because that can create a self-reference dependency cycle.

## 2.5 Resource-Level and Provisioner-Level Connection Blocks

You can define a connection block at the resource level:

```hcl
resource "azurerm_linux_virtual_machine" "vm" {
  # VM configuration

  connection {
    type        = "ssh"
    user        = "azureuser"
    private_key = file("~/.ssh/id_rsa")
    host        = self.public_ip_address
  }

  provisioner "file" {
    source      = "app.conf"
    destination = "/tmp/app.conf"
  }

  provisioner "remote-exec" {
    inline = [
      "echo File uploaded successfully"
    ]
  }
}
```

In this example, the connection settings can be inherited by the provisioners in the resource.

Alternatively, you can define the connection inside an individual provisioner:

```hcl
provisioner "file" {
  source      = "app.conf"
  destination = "/tmp/app.conf"

  connection {
    type        = "ssh"
    user        = "azureuser"
    private_key = file("~/.ssh/id_rsa")
    host        = self.public_ip_address
  }
}
```

Use a resource-level connection when multiple provisioners share the same connection settings.

---

# 3. Step 02 – Understand Creation-Time Provisioner and Create File Provisioners

## 3.1 What is a Creation-Time Provisioner?

A creation-time provisioner executes when Terraform creates a resource.

For example:

1. Terraform starts creating a Linux VM.
2. Azure creates the VM.
3. The VM becomes reachable.
4. Terraform connects to the VM.
5. The provisioner executes its configured operation.

A creation-time provisioner is the default provisioner behavior.

## 3.2 Creation-Time Provisioner Syntax

```hcl
provisioner "local-exec" {
  command = "echo VM creation completed"
}
```

The above provisioner executes after the associated resource is created.

For a remote operation:

```hcl
provisioner "remote-exec" {
  inline = [
    "echo VM is ready",
    "mkdir -p /tmp/terraform-demo"
  ]
}
```

This executes on the remote machine after resource creation.

## 3.3 What is the Creation-Time Provisioner Trigger?

Creation-time provisioners execute when the resource is initially created.

They can also execute when Terraform replaces a resource and creates its replacement.

However, they do not automatically execute every time you run `terraform apply`.

For example:

| Operation | Creation-time provisioner |
|---|---|
| Initial resource creation | Runs |
| No infrastructure changes | Does not run |
| Resource replacement | Runs for the new resource |
| Ordinary in-place resource update | Generally does not run |

## 3.4 Create a File Provisioner Configuration

Suppose you want to upload a file named `app.conf` to an existing Linux VM managed by Terraform.

Create this local file:

```text
app.conf
```

Add the following content:

```text
APP_NAME=TerraformDemo
APP_ENV=Development
APP_PORT=8080
```

Now add the file provisioner to your VM resource:

```hcl
provisioner "file" {
  source      = "app.conf"
  destination = "/tmp/app.conf"
}
```

Add the SSH connection:

```hcl
connection {
  type        = "ssh"
  user        = "azureuser"
  private_key = file("~/.ssh/id_rsa")
  host        = self.public_ip_address
}
```

### Complete provisioner example

The following is the provisioner portion of an existing Linux VM resource:

```hcl
resource "azurerm_linux_virtual_machine" "vm" {
  # Keep your existing VM arguments here.

  connection {
    type        = "ssh"
    user        = "azureuser"
    private_key = file("~/.ssh/id_rsa")
    host        = self.public_ip_address
  }

  provisioner "file" {
    source      = "app.conf"
    destination = "/tmp/app.conf"
  }
}
```

The placeholder comment is not a complete VM configuration. Keep the VM's required arguments and other existing configuration in your project.

## 3.5 File Provisioner with Directory

You can also upload an entire directory.

Example local structure:

```text
terraform-project/
│
├── main.tf
└── config/
    ├── app.conf
    ├── database.conf
    └── nginx.conf
```

Provisioner:

```hcl
provisioner "file" {
  source      = "config/"
  destination = "/tmp/config/"
}
```

This copies the contents of the local `config/` directory to the remote destination.

## 3.6 File Provisioner with Content

You can provide file content directly instead of using a local source file.

```hcl
provisioner "file" {
  content     = "APP_NAME=TerraformDemo\nAPP_ENV=Development\n"
  destination = "/tmp/app.conf"
}
```

Important:

- Use `source` when uploading an existing local file or directory.
- Use `content` when providing the content directly.
- Use `destination` to specify the remote path.

---

# 4. Step 03 – Execute Terraform Commands and Verify Files Provisioned to Linux VM

## 4.1 Prerequisites

Before executing the file provisioner demo, make sure you have:

- Terraform installed.
- Azure CLI installed.
- Azure account access.
- An existing Terraform-managed Linux VM.
- A reachable VM public IP or private network connection.
- SSH access to the VM.
- A valid SSH private key.
- Network Security Group rules allowing SSH from the Terraform execution machine.
- The local file that you want to upload.

For example:

```text
terraform-file-demo/
│
├── main.tf
└── app.conf
```

## 4.2 Check Azure Login

```bash
az login
```

Check the active subscription:

```bash
az account show --output table
```

## 4.3 Check SSH Access

For an existing VM:

```bash
ssh -i ~/.ssh/id_rsa azureuser@<VM_PUBLIC_IP>
```

Replace `<VM_PUBLIC_IP>` with the actual VM IP address.

If SSH access fails, fix connectivity before running Terraform.

## 4.4 Create the Local Configuration File

```bash
nano app.conf
```

Add:

```text
APP_NAME=TerraformDemo
APP_ENV=Development
APP_PORT=8080
```

Save the file.

## 4.5 Execute Terraform Commands

Format your configuration:

```bash
terraform fmt
```

Validate your configuration:

```bash
terraform validate
```

Review the plan:

```bash
terraform plan
```

Apply the configuration:

```bash
terraform apply
```

Terraform creates or updates infrastructure as needed and executes the file provisioner when its associated resource is created.

## 4.6 Verify the File on the Linux VM

Connect to the Linux VM:

```bash
ssh -i ~/.ssh/id_rsa azureuser@<VM_PUBLIC_IP>
```

Check whether the file exists:

```bash
ls -l /tmp/app.conf
```

Read the file:

```bash
cat /tmp/app.conf
```

Expected output:

```text
APP_NAME=TerraformDemo
APP_ENV=Development
APP_PORT=8080
```

Verify the file content:

```bash
grep "APP_NAME" /tmp/app.conf
```

Expected output:

```text
APP_NAME=TerraformDemo
```

## 4.7 Understand the Complete Workflow

```text
Local Ubuntu Machine
        |
        | app.conf
        |
        v
Terraform Apply
        |
        v
Azure Linux VM
        |
        | SSH Connection
        |
        v
File Provisioner
        |
        | Copy app.conf
        |
        v
/tmp/app.conf
```

The local file is transferred to the remote Linux VM through the configured SSH connection.

---

# 5. Step 04 – Provisioners on_failure = continue or fail, Verify and Cleanup

## 5.1 What is on_failure?

The `on_failure` argument controls what Terraform should do if a provisioner fails.

Terraform supports two values:

```hcl
on_failure = continue
```

and:

```hcl
on_failure = fail
```

The default behavior is `fail`.

## 5.2 on_failure = fail

When a provisioner fails, Terraform treats the provisioner execution as failed.

Example:

```hcl
resource "azurerm_linux_virtual_machine" "vm" {
  # Existing VM configuration

  provisioner "remote-exec" {
    inline = [
      "echo Starting application setup",
      "invalid-command"
    ]

    on_failure = fail
  }
}
```

Expected behavior:

1. Terraform creates the VM.
2. The provisioner starts executing.
3. The first command succeeds.
4. The invalid command fails.
5. The provisioner fails.
6. Terraform reports an error.

### Important

A failed creation-time provisioner can cause Terraform to mark the associated resource as tainted, meaning Terraform may plan to replace it in a subsequent operation.

The exact state behavior depends on the resource and operation, so always inspect the next plan.

## 5.3 on_failure = continue

When a provisioner fails, Terraform records the error but continues with the remaining provisioning operations instead of treating that failure as a reason to stop the apply operation.

Example:

```hcl
resource "azurerm_linux_virtual_machine" "vm" {
  # Existing VM configuration

  provisioner "remote-exec" {
    inline = [
      "echo Starting application setup",
      "invalid-command",
      "echo This is the next command"
    ]

    on_failure = continue
  }
}
```

Expected behavior:

- Terraform attempts to execute the provisioner.
- The invalid command fails.
- Terraform continues according to the provisioner's failure policy.
- The apply operation is not failed solely because of this provisioner error.

**Note:** `on_failure = continue` does not guarantee that a later command inside the same shell session will execute after a failed command. Shell behavior and command chaining also matter.

## 5.4 Difference Between fail and continue

| Feature | fail | continue |
|---|---|---|
| Default behavior | Yes | No |
| Provisioner failure | Treated as an apply failure | Failure is tolerated |
| Apply operation | Can stop with an error | Continues |
| Resource taint behavior | A failed creation-time provisioner can taint the resource | Not tainted solely because the tolerated provisioner failed |
| Recommended usage | When provisioning is essential | When provisioning is optional or non-critical |

## 5.5 Practical Demo: on_failure = fail

```hcl
resource "azurerm_linux_virtual_machine" "vm" {
  # Existing VM configuration

  provisioner "remote-exec" {
    inline = [
      "echo Testing provisioner failure",
      "this-command-does-not-exist"
    ]

    on_failure = fail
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

Observe the error in the Terraform output.

## 5.6 Practical Demo: on_failure = continue

Change the provisioner to:

```hcl
provisioner "remote-exec" {
  inline = [
    "echo Testing continue behavior",
    "this-command-does-not-exist"
  ]

  on_failure = continue
}
```

Run:

```bash
terraform apply
```

Observe that the provisioner failure does not cause Terraform to fail the apply operation.

## 5.7 Cleanup and Verification

Check the Terraform state:

```bash
terraform state list
```

Review the next execution plan:

```bash
terraform plan
```

If Terraform indicates that a resource needs replacement because a previous creation-time provisioner failed, inspect the reason before applying.

If the lab infrastructure is no longer needed:

```bash
terraform destroy
```

Only destroy resources that you own and intend to remove.

---

# 6. Step 05 – Remote-exec Provisioner Demo

## 6.1 What is Remote-exec?

The remote-exec provisioner executes commands or scripts on a remote machine.

For example, Terraform creates an Azure Linux VM and then runs commands inside that VM through SSH.

Typical use cases:

- Install Nginx.
- Install required packages.
- Create application directories.
- Configure services.
- Execute shell scripts.
- Start an application.

## 6.2 Remote-exec Syntax

Terraform supports three ways to provide commands:

### A. inline

Use `inline` to provide multiple commands directly.

```hcl
provisioner "remote-exec" {
  inline = [
    "sudo apt-get update",
    "sudo apt-get install -y nginx",
    "sudo systemctl enable nginx",
    "sudo systemctl start nginx"
  ]
}
```

### B. script

Use `script` to execute a local script file on the remote machine.

```hcl
provisioner "remote-exec" {
  script = "install-nginx.sh"
}
```

Terraform uploads the local script to the remote machine and executes it.

### C. scripts

Use `scripts` to execute multiple local script files on the remote machine.

```hcl
provisioner "remote-exec" {
  scripts = [
    "install-nginx.sh",
    "configure-nginx.sh"
  ]
}
```

## 6.3 Create a Remote-exec Script

Create a file:

```bash
nano install-nginx.sh
```

Add:

```bash
#!/bin/bash

set -e

sudo apt-get update
sudo apt-get install -y nginx

sudo systemctl enable nginx
sudo systemctl start nginx

echo "Nginx installation completed"
```

Save the file.

The script runs on the remote Linux VM.

## 6.4 Configure Remote-exec Provisioner

Inside your existing Azure Linux VM resource:

```hcl
provisioner "remote-exec" {
  script = "install-nginx.sh"

  connection {
    type        = "ssh"
    user        = "azureuser"
    private_key = file("~/.ssh/id_rsa")
    host        = self.public_ip_address
  }
}
```

Terraform will:

1. Create the VM.
2. Connect through SSH.
3. Upload the script.
4. Execute the script remotely.
5. Report whether the provisioner succeeded.

## 6.5 Remote-exec with inline Commands

You can also avoid creating a separate script file:

```hcl
provisioner "remote-exec" {
  inline = [
    "sudo apt-get update",
    "sudo apt-get install -y nginx",
    "sudo systemctl enable nginx",
    "sudo systemctl start nginx",
    "sudo systemctl status nginx --no-pager"
  ]

  connection {
    type        = "ssh"
    user        = "azureuser"
    private_key = file("~/.ssh/id_rsa")
    host        = self.public_ip_address
  }
}
```

## 6.6 Execute Terraform Commands

Format:

```bash
terraform fmt
```

Validate:

```bash
terraform validate
```

Plan:

```bash
terraform plan
```

Apply:

```bash
terraform apply
```

## 6.7 Verify Nginx on the Linux VM

Connect:

```bash
ssh -i ~/.ssh/id_rsa azureuser@<VM_PUBLIC_IP>
```

Check Nginx service:

```bash
sudo systemctl status nginx --no-pager
```

Check Nginx version:

```bash
nginx -v
```

Check whether port 80 is listening:

```bash
sudo ss -tlnp | grep ':80'
```

Test locally from the VM:

```bash
curl -I http://localhost
```

If you want to access Nginx from your browser, make sure the VM's network security rules and any host firewall allow HTTP traffic on port 80.

## 6.8 Important Remote-exec Points

- Commands execute on the remote machine.
- SSH is commonly used for Linux.
- WinRM can be used for Windows.
- The connection must be reachable.
- The remote account needs sufficient permissions.
- Use `sudo` when administrative permissions are required.
- The provisioner normally runs during resource creation, not every time Terraform runs.

---

# 7. Step 06 – Local-exec Provisioner Demo

## 7.1 What is Local-exec?

The local-exec provisioner executes a command or script on the machine running Terraform.

For example, if you run Terraform from your Ubuntu laptop, local-exec commands execute on your Ubuntu laptop.

It does not execute commands inside the Azure VM.

## 7.2 Why do we use Local-exec?

Examples:

- Print a deployment message.
- Create a local log file.
- Execute a local shell script.
- Trigger a local notification command.
- Run a local automation script after resource creation.

## 7.3 Local-exec Syntax

```hcl
provisioner "local-exec" {
  command = "echo Terraform deployment completed"
}
```

## 7.4 Create a Local-exec Configuration

Add this to a Terraform-managed resource:

```hcl
resource "azurerm_resource_group" "rg" {
  name     = "rg-local-exec-demo"
  location = "Australia East"

  provisioner "local-exec" {
    command = "echo Resource Group created successfully"
  }
}
```

When Terraform creates the Resource Group, the command executes locally.

## 7.5 Create a Local Log File

Example:

```hcl
resource "azurerm_resource_group" "rg" {
  name     = "rg-local-exec-demo"
  location = "Australia East"

  provisioner "local-exec" {
    command = "echo 'Terraform deployment completed' >> deployment.log"
  }
}
```

After the resource is created, Terraform runs the command on your local machine.

Check the file:

```bash
cat deployment.log
```

Expected output:

```text
Terraform deployment completed
```

## 7.6 Local-exec with Environment Variables

You can pass environment variables to a local command.

```hcl
resource "azurerm_resource_group" "rg" {
  name     = "rg-local-exec-demo"
  location = "Australia East"

  provisioner "local-exec" {
    command = "echo Deployment environment: $ENVIRONMENT"

    environment = {
      ENVIRONMENT = "Development"
    }
  }
}
```

The local shell receives the `ENVIRONMENT` variable.

## 7.7 Local-exec with a Script

Create a local script:

```bash
nano deployment.sh
```

Add:

```bash
#!/bin/bash

echo "Terraform deployment completed"
echo "Deployment date: $(date)"
```

Make it executable:

```bash
chmod +x deployment.sh
```

Configure the provisioner:

```hcl
resource "azurerm_resource_group" "rg" {
  name     = "rg-local-exec-demo"
  location = "Australia East"

  provisioner "local-exec" {
    command = "./deployment.sh"
  }
}
```

Terraform executes the script on the local machine.

## 7.8 Execute Terraform Commands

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

Verify the generated log:

```bash
cat deployment.log
```

## 7.9 Difference Between Local-exec and Remote-exec

| Feature | Local-exec | Remote-exec |
|---|---|---|
| Execution location | Local machine | Remote machine |
| Requires SSH/WinRM connection | No | Yes |
| Executes shell commands | Yes | Yes |
| Can install software on remote VM | Not directly | Yes |
| Can create local log files | Yes | Not directly |
| Typical use | Local automation | Remote machine configuration |

**Easy way to remember:**

- `local-exec` = Run commands locally.
- `remote-exec` = Run commands remotely.
- `file` = Transfer files.

---

# 8. Complete Comparison of All Three Provisioners

| Feature | file | remote-exec | local-exec |
|---|---|---|---|
| Main purpose | Transfer files | Execute remote commands | Execute local commands |
| Remote connection required | Yes | Yes | No |
| Common protocol | SSH/WinRM | SSH/WinRM | Local shell |
| Main arguments | `source`, `destination`, `content` | `inline`, `script`, `scripts` | `command`, `environment` |
| Example | Upload config file | Install Nginx | Create deployment log |

---

# 9. Important Terraform Provisioner Concepts

## 9.1 Creation-Time Provisioners

Creation-time provisioners are the default.

```hcl
provisioner "local-exec" {
  command = "echo Resource created"
}
```

They execute during resource creation.

## 9.2 Destroy-Time Provisioners

Terraform also supports destroy-time provisioners.

Example:

```hcl
provisioner "local-exec" {
  when    = destroy
  command = "echo Resource is being destroyed"
}
```

A destroy-time provisioner runs before Terraform destroys the associated resource.

Important limitations:

- It runs only when Terraform destroys the resource.
- It does not run when the resource is removed from the configuration while `create_before_destroy` applies.
- It is not run if the resource is tainted and replaced.
- The resource must still have the destroy-time provisioner in its configuration.

## 9.3 Provisioner Failure

```hcl
provisioner "local-exec" {
  command     = "some-command"
  on_failure = continue
}
```

Possible values:

- `fail`
- `continue`

Default is `fail`.

## 9.4 Self Object

```hcl
host = self.public_ip_address
```

Used to access the containing resource's attributes inside its provisioner and connection block.

## 9.5 Connection Block

```hcl
connection {
  type        = "ssh"
  user        = "azureuser"
  private_key = file("~/.ssh/id_rsa")
  host        = self.public_ip_address
}
```

Defines the connection used to reach a remote machine.

---

# 10. Common Errors and Troubleshooting

## Error 1: SSH connection timeout

Example:

```text
Timeout connecting to SSH
```

Possible reasons:

- Incorrect VM IP address.
- Port 22 blocked.
- VM is not running.
- SSH service is not running.
- Terraform execution machine cannot reach the VM.

Check VM status:

```bash
az vm get-instance-view --resource-group <RESOURCE_GROUP> --name <VM_NAME> --query instanceView.statuses[].displayStatus --output table
```

Test SSH:

```bash
ssh -i ~/.ssh/id_rsa azureuser@<VM_PUBLIC_IP>
```

## Error 2: Permission denied (publickey)

Example:

```text
Permission denied (publickey)
```

Possible reasons:

- Wrong SSH username.
- Wrong private key.
- Incorrect SSH public key configured on the VM.
- Incorrect file permissions.

Fix private-key permissions:

```bash
chmod 600 ~/.ssh/id_rsa
```

Test SSH again.

## Error 3: Source file does not exist

Example:

```text
file provisioner error: source file not found
```

Check the local file:

```bash
ls -l app.conf
```

Make sure the source path is correct relative to the Terraform working directory.

## Error 4: Permission denied while writing remote file

Possible reasons:

- Remote user cannot write to the destination directory.
- The destination directory does not exist.
- File ownership or permissions are incorrect.

Use a directory writable by the SSH user, such as:

```text
/tmp/
```

If you need a protected directory, upload to a writable temporary location and then move the file with an appropriately privileged remote command.

## Error 5: Nginx installation fails

Check:

```bash
sudo apt-get update
```

Check the service:

```bash
sudo systemctl status nginx --no-pager
```

Review package manager errors and ensure the VM has network access to its package repositories.

## Error 6: Local-exec command not found

Example:

```text
command not found
```

Possible reasons:

- Required program is not installed locally.
- Command is not in the local PATH.
- Wrong command syntax.

Check:

```bash
which bash
```

Check a utility:

```bash
which curl
```

Use an absolute path when required.

---

# 11. Interview Questions and Answers

### Q1. What is a Terraform provisioner?

A Terraform provisioner executes scripts or commands during resource creation or destruction.

### Q2. What are the three commonly used provisioners?

- File
- Remote-exec
- Local-exec

### Q3. What is the purpose of the file provisioner?

It transfers files or directories between the machine running Terraform and a remote machine.

### Q4. What is the purpose of remote-exec?

It executes commands or scripts on a remote machine.

### Q5. What is the purpose of local-exec?

It executes commands or scripts on the machine running Terraform.

### Q6. What is a connection block?

It defines how Terraform connects to a remote resource, such as through SSH or WinRM.

### Q7. What is the self object?

It is a special reference used inside a provisioner or connection block to access attributes of the resource containing that provisioner.

### Q8. What is a creation-time provisioner?

It is a provisioner that runs during resource creation. It is the default provisioner behavior.

### Q9. What is on_failure?

It controls what Terraform does when a provisioner fails.

### Q10. What are the possible on_failure values?

- `fail`
- `continue`

### Q11. What happens when on_failure is set to continue?

Terraform tolerates the provisioner failure and continues the apply operation.

### Q12. Does local-exec require SSH?

No. Local-exec runs on the machine executing Terraform and does not need an SSH connection.

### Q13. Does remote-exec run on the Terraform machine?

No. It executes commands on the remote machine.

### Q14. Are provisioners recommended for every deployment?

No. They should generally be used as a last resort when more suitable alternatives are unavailable.

### Q15. What is the difference between source and destination in the file provisioner?

`source` identifies the local file or directory, while `destination` identifies the remote location.

---

# 12. Practical Revision Checklist

- [ ] Understand Terraform provisioners.
- [ ] Understand the file provisioner.
- [ ] Understand `source` and `destination`.
- [ ] Understand the connection block.
- [ ] Understand SSH connectivity.
- [ ] Understand the `self` object.
- [ ] Understand creation-time provisioners.
- [ ] Upload a local file to a Linux VM.
- [ ] Verify the uploaded file on the VM.
- [ ] Understand `on_failure = fail`.
- [ ] Understand `on_failure = continue`.
- [ ] Understand remote-exec.
- [ ] Execute inline remote commands.
- [ ] Execute a remote script.
- [ ] Install and verify Nginx.
- [ ] Understand local-exec.
- [ ] Execute a local command.
- [ ] Create and verify a local log file.
- [ ] Understand provisioner limitations.

---

# 13. Real-World DevOps Scenario

Suppose your company deploys an application on an Azure Linux VM.

The deployment workflow is:

1. Terraform creates the VM.
2. File provisioner uploads the application configuration.
3. Remote-exec installs the required software.
4. Remote-exec starts the application service.
5. Local-exec creates a local deployment log.

Example workflow:

```text
Terraform Apply
      |
      v
Create Azure Linux VM
      |
      v
File Provisioner
      |
      v
Upload app.conf
      |
      v
Remote-exec
      |
      v
Install Nginx
      |
      v
Start Application Service
      |
      v
Local-exec
      |
      v
Create deployment.log
```

This demonstrates how Terraform provisioners can perform additional actions around infrastructure deployment.

For a production DevOps environment, consider using VM extensions, cloud-init, configuration-management tools or CI/CD pipelines instead of relying heavily on Terraform provisioners.

---

# Final Summary

Terraform provisioners help execute additional operations during infrastructure creation and destruction.

The three main provisioners covered in this section are:

1. **File:** Transfers files to or from a remote machine.
2. **Remote-exec:** Executes commands on a remote machine.
3. **Local-exec:** Executes commands on the machine running Terraform.

Other important concepts:

- `connection` defines remote connectivity.
- `self` references the containing resource.
- Creation-time provisioners execute during resource creation.
- `on_failure` controls provisioner failure handling.
- Provisioners should generally be used as a last resort.

**Most important commands for this section:**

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
terraform destroy
```


