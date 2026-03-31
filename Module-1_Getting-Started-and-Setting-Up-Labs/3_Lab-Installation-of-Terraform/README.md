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
            
            ![image.png](../../Images/imagewindows.png)
            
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