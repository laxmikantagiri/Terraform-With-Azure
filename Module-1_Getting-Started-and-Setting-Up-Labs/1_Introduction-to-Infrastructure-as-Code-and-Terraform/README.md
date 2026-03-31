- Infrastructure as Code (IaC) tools allow you to manage infrastructure with configuration files rather than through a graphical user interface. IaC allows you to build, change, and manage your infrastructure in a safe, consistent, and repeatable way by defining resource configurations that you can version, reuse, and share.
- Terraform is HashiCorp's infrastructure as code tool. It lets you define resources and infrastructure in human-readable, declarative configuration files, and manages your infrastructure's lifecycle. Using Terraform has several advantages over manually managing your infrastructure:
    - Terraform can manage infrastructure on multiple cloud platforms.
    - The human-readable configuration language helps you write infrastructure code quickly.
    - Terraform's state allows you to track resource changes throughout your deployments.
    - You can commit your configurations to version control to safely collaborate on infrastructure.

### **Manage any infrastructure**

Terraform plugins called providers let Terraform interact with cloud platforms and other services via their application programming interfaces (APIs). HashiCorp and the Terraform community have written over 1,000 providers to manage resources on Amazon Web Services (AWS), Azure, Google Cloud Platform (GCP), Kubernetes, Helm, GitHub, Splunk, and DataDog, just to name a few. Find providers for many of the platforms and services you already use in the [Terraform Registry](https://registry.terraform.io/browse/providers). If we don't find the provider you're looking for, we can write your own.

### **Standardize your deployment workflow**

Providers define individual units of infrastructure, for example compute instances or private networks, as resources. You can compose resources from different providers into reusable Terraform configurations called modules, and manage them with a consistent language and workflow.

Terraform's configuration language is declarative, meaning that it describes the desired end-state for your infrastructure, in contrast to procedural programming languages that require step-by-step instructions to perform tasks. Terraform providers automatically calculate dependencies between resources to create or destroy them in the correct order.

[Terraform deployment workflow](https://developer.hashicorp.com/_next/image?url=https%3A%2F%2Fcontent.hashicorp.com%2Fapi%2Fassets%3Fproduct%3Dtutorials%26version%3Dmain%26asset%3Dpublic%252Fimg%252Fterraform%252Fterraform-iac.png%26width%3D2400%26height%3D870&w=3840&q=75&dpl=dpl_4nnFcyAjBu5QSZnFoRwJgVuBz9WJ)

To deploy infrastructure with Terraform:

- **Scope** - Identify the infrastructure for your project.
- **Author** - Write the configuration for your infrastructure.
- **Initialize** - Install the plugins Terraform needs to manage the infrastructure.
- **Plan** - Preview the changes Terraform will make to match your configuration.
- **Apply** - Make the planned changes.

### **Track your infrastructure**

Terraform keeps track of your real infrastructure in a state file, which acts as a source of truth for your environment. Terraform uses the state file to determine the changes to make to your infrastructure so that it will match your configuration.

### **Collaborate**

Terraform allows you to collaborate on your infrastructure with its remote state backends. When you use HCP Terraform (free for up to five users), you can securely share your state with your teammates, provide a stable environment for Terraform to run in, and prevent race conditions when multiple people make configuration changes at once.

You can also connect HCP Terraform to version control systems (VCSs) like GitHub, GitLab, and others, allowing it to automatically propose infrastructure changes when you commit configuration changes to VCS. This lets you manage changes to your infrastructure through version control, as you would with application code.

## Lab: Installation of Terraform on Windows

### Windows:

- Go to the below URL. Based on your OS choose the install method on the side bar.
- Here we will see installation on Windows.
- https://developer.hashicorp.com/terraform/install#windows
- **Download the ZIP file**
    - Example: `terraform_1.9.x_windows_amd64.zip`
- **Extract the ZIP file**
    - Inside you’ll find a single executable: `terraform.exe`
- **Move terraform.exe to a system PATH directory**
    - Example: `C:\Program Files\Terraform\`
    - Or place it somewhere convenient and add that folder to the **PATH environment variable**:
        - Press `Win + R` → type `sysdm.cpl` → **Advanced** tab → Environment Variables → System variables →  Edit PATH → Add your folder path.
            
            ![image.png](../../Images/image.png)
            
- **Verify Installation**
    
    Open Command Prompt or PowerShell and run:
    
    ```bash
    terraform -version
    ```
    


> [!NOTE]
>
>Unlike typical Windows apps, **Terraform doesn’t come with an installer (no `.msi` or `.exe` setup wizard)**.
>
>When you download it from HashiCorp, you only get a **ZIP file** containing a single binary: `terraform.exe`.
>
>That means:
>
>- If you just double-click or “right-click → run”, it will open and close immediately (because it’s a CLI tool, not a GUI app).
>- Windows won’t automatically know where to find `terraform.exe` unless you either:
>    - Move it into a folder that’s already in the **PATH** (like `C:\Windows\System32`), or
>    - Put it in your own folder (like `C:\Program Files\Terraform\`) and then add that folder to the **PATH** environment variable.
>
>👉 This “move it manually + update PATH” step is what makes `terraform` work globally from **Command Prompt or PowerShell**, so you can type `terraform -version` anywhere without navigating to its folder.
>

### Linux:

**Update your machine first.**

```jsx
sudo apt get update
```

**Add HashiCorp’s GPG Key**

```bash
wget -O - https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
```

- `wget -O -`: Downloads the GPG key file from HashiCorp and outputs it to `stdout`.
- `gpg --dearmor`: Converts the GPG key into a format usable by APT.
- Saves it in `/usr/share/keyrings/hashicorp-archive-keyring.gpg` so APT can verify package authenticity.

---

**Add the HashiCorp APT Repository**

```bash
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(grep -oP '(?<=UBUNTU_CODENAME=).*' /etc/os-release || lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
```

- This creates a new file `/etc/apt/sources.list.d/hashicorp.list` that points to HashiCorp’s official package repository.
- It dynamically picks your system’s architecture (`amd64`, `arm64`, etc.) and Ubuntu codename (like `jammy`, `focal`).
- Now APT knows where to fetch Terraform packages.

---

**Update Package Index & Install Terraform**

```bash
sudo apt update && sudo apt install terraform
```

- `sudo apt update`: Refreshes APT package cache so it knows about the new repo.
- `sudo apt install terraform`: Installs the latest stable Terraform package directly from HashiCorp’s repo.

## Tasks

1. **Verify Installation**
    - Run `terraform -version` and take a screenshot.
2. **Create a Project Folder**
    - Make a new folder named `terraform-assignment`
    - Inside it, create a file `main.tf`.
3. **Write a Terraform Configuration**
    - In `main.tf`, define a simple resource.
        
        Example (no cloud account needed, uses a local resource provider):
        
    
    ```hcl
    terraform {
      required_providers {
        random = {
          source = "hashicorp/random"
        }
      }
    }
    
    resource "random_pet" "name" {
      length    = 2
      separator = "-"
    }
    
    output "pet_name" {
      value = random_pet.name.id
    }
    ```
    
     This will generate random pet names like `happy-dog` or `quick-bear`.
    
4. **Run Terraform Commands**
    - `terraform init` → Initialize project
    - `terraform plan` → Preview changes
    - `terraform apply` → Apply configuration (note output)
    - `terraform destroy` → Clean up
    

## Summary of Terraform with Azure

- **Infrastructure as Code (IaC):** Terraform enables managing infrastructure through configuration files rather than GUIs, providing consistent, repeatable deployment.
- **Multi-platform support:** Works across many cloud providers including AWS through providers that interact with their APIs.
- **Declarative approach:** Describes desired end-state rather than step-by-step procedures, with automatic dependency calculation.
- **Deployment workflow:** Follows a clear process: Scope, Author, Initialize, Plan, and Apply.
- **State management:** Maintains a state file as the source of truth for your infrastructure.
- **Collaboration features:** Offers remote state backends and integrates with version control systems.
- **Installation options:** Available for multiple platforms including Windows and Linux with straightforward setup processes.