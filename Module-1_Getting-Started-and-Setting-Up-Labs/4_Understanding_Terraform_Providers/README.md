## What are Providers?

- **Plugins** that let Terraform talk to different platforms.
- They interact with **cloud providers, SaaS providers, or other APIs**.
- Without providers, Terraform can’t manage anything.

---

## What Providers Do

- Add **resources** (things you can create/manage).
- Add **data sources** (things you can read/import).
- Examples:
    - **Azure Provider** → manage virtual machines, vnet, storage accounts
    - **AWS provider** → manage EC2, S3, VPCs.
    - **GitHub provider** → manage repos, teams.
    - **Cloudflare provider** → manage DNS, firewall.

---

## Where Providers Come From

- Providers are **separate from Terraform itself**.
- Distributed via the **Terraform Registry**.
- Types of providers:
    - **Official** → made by HashiCorp.
    - **Partner** → made by third-party companies.
    - **Community** → made by users.
    - **Archived** → no longer maintained.

---

## How to Use Providers

1.  **Declare provider requirements (versions & source)**
    
    This goes in the `terraform {}` block so `terraform init` knows which provider plugin to download and which versions are allowed.
    
    ```
    terraform {
      required_providers {
        azurerm = {
          source  = "hashicorp/azurerm"
          version = "=4.1.0"
        }
      }
    }
    ```
    
2. **Provider block — the actual configuration**
    
    Put provider settings (region, tokens, endpoints, assume role, etc.) in a `provider` block.
    
    ```jsx
    provider "azurerm" {
     feature {}
    }
    ```
    
3. **Initialize**:
    
    downloads and installs the provider.
    
    ```jsx
    terraform init
    ```
    

### Provider Versions

- Providers have their own versions (not tied to Terraform’s version).
- Best practice: lock provider versions in config → ensures consistency.

## How to Find Providers in Terraform

Terraform providers live in the **Terraform Registry** → registry.terraform.io

That’s where you search for providers for cloud platforms, SaaS tools, or APIs you want to manage.

### Provider Types (Badges)

When browsing, you’ll see **badges** that tell you who maintains the provider:

| Tier | Who maintains it? | Namespace Example | Notes |
| --- | --- | --- | --- |
| **Official** | HashiCorp | `hashicorp/azurerm` | Fully owned & maintained by HashiCorp. |
| **Partner** | Vendor/Company | `mongodb/mongodbatlas` | Built & maintained by the platform company (validated by HashiCorp). |
| **Community** | Individual/community maintainers | `DeviaVir/gsuite` | Made by users, may not be as actively supported. |
| **Archived** | Was Official/Partner but no longer maintained | `hashicorp/some-old-provider` | Usually happens if API is deprecated or usage is very low. |

### Multiple Provider Configurations (Aliases)

Useful when deploying to multiple azure regions.

```
provider "azurerm" {
  features {}
}

resource "azurerm_resource_group" "east" {
  name     = "rg-east"
  location = "eastus"
}

resource "azurerm_resource_group" "west" {
  name     = "rg-west"
  location = "westus"
}

resource "azurerm_storage_account" "east_sa" {
  name                     = "eaststorage123"
  resource_group_name      = azurerm_resource_group.east.name
  location                 = azurerm_resource_group.east.location
  account_tier             = "Standard"
  account_replication_type = "LRS"
}

resource "azurerm_storage_account" "west_sa" {
  name                     = "weststorage123"
  resource_group_name      = azurerm_resource_group.west.name
  location                 = azurerm_resource_group.west.location
  account_tier             = "Standard"
  account_replication_type = "LRS"
}
```

### Azure provider alias example (correct equivalent to AWS accounts)

```hcl
# Default subscription
provider "azurerm" {
  features {}
  subscription_id = var.sub_primary
}

# Secondary subscription
provider "azurerm" {
  alias           = "secondary"
  features {}
  subscription_id = var.sub_secondary
}

```

---

### Using default vs aliased provider (Azure)

Default subscription

```hcl
resource "azurerm_resource_group" "primary_rg" {
  name     = "primary-rg"
  location = "eastus"
}
```

Secondary subscription

```hcl
resource "azurerm_resource_group" "secondary_rg" {
  provider = azurerm.secondary
  name     = "secondary-rg"
  location = "westus"
}
```

## Summary of Key Points

- **Providers are essential plugins** that allow Terraform to interact with cloud platforms, SaaS products, and external APIs (for example: AWS, Azure, GCP, Kubernetes, GitHub).
- **Provider functionality** consists of:
    - **Resources** – objects Terraform can create, update, and delete (e.g., Azure Resource Group, VM, VNet)
    - **Data sources** – read-only objects used to fetch existing infrastructure details (e.g., existing VNet, subscription info)
- **Provider types** include:
    - **Official providers** (maintained by HashiCorp, e.g., `aws`, `azurerm`)
    - **Partner providers** (maintained by third-party vendors)
    - **Community providers** (open-source, community-maintained)
    - **Archived providers** (deprecated or no longer maintained)
- **Provider usage workflow** typically involves:
    - Declaring provider requirements in `required_providers`
    - Configuring authentication and settings in provider blocks
    - Running `terraform init` to download and initialize providers
- **Version locking is strongly recommended** to ensure consistent behavior across environments and to avoid unexpected breaking changes during provider upgrades.
- **Provider aliases allow multiple configurations of the same provider**, primarily used for:
    - Managing **multiple accounts or subscriptions** (common in Azure)
    - Managing **multiple regions** (common in AWS)
    - Supporting cross-account or cross-subscription deployments
- **Provider scope differs by cloud platform**:
    - In **AWS**, providers are region-scoped and aliases are commonly used for multi-region deployments
    - In **Azure**, providers are global and aliases are typically used for **multiple subscriptions or tenants**, while regions are specified at the resource level
- **Terraform Registry** is the central source for discovering providers, documentation, version information, and supported resources and data sources.