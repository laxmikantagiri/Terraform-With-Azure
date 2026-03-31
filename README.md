## **Module 1: Getting Started & Setting Up Labs**

1. Introduction to Infrastructure as Code (IaC) and Terraform
2. Lab: Installation of Terraform on Windows
3. Comparison between Terraform and Ansible
4. Understanding Terraform Providers
5. Azure Resource Manager (ARM) concepts vs Terraform
6. Authenticate Azure with Terraform (Service Principal, Azure CLI)
7. Lab: Setting Up Terraform on Windows and Azure Authentication
8. Basic Terraform commands: `init`, `plan`, `apply`
9. Lab: Defining AzureRM Provider & Using Basic Terraform Commands
10. Azure CAF (Cloud Adoption Framework) basics

---

## **Module 2: Building Cloud Infrastructure with Terraform**

1. Lab: Creating Virtual Machines (Linux & Windows) in Azure
2. Lab: Provisioning Virtual Network (VNet), Subnets, Public IPs, NICs
3. Lab: Deploying Linux and Windows Azure VMs
4. Managed Identities with Terraform
5. Lab: Configuring Azure Storage Accounts, Network Security Groups (NSG)
6. Understanding Terraform State File
7. Understanding Desired State vs Current State
8. Terraform Provider Versioning
9. Lab: Methods to Define Terraform Provider Versions

---

## **Module 3: Read, Generate, Modify Configurations**

1. Understanding Attributes and Output Values in Terraform
2. Lab: Handling Terraform Attributes and Output Values
3. Lab: Referencing Attributes Across Azure Resources
4. Understanding Terraform Variables and Data Types
    - String, Number, Boolean, List, Map
5. Lab: Methods to Define Variables & Variable Arguments
6. Lab: Fetching Data from List & Map Variables
7. Understanding Meta-Arguments (`for_each`, `count`)
8. Lab: Using Meta-Arguments with Azure Resources
9. Understanding Conditional Expressions and Locals
10. Lab: Using Conditional Expressions and Locals
11. Understanding Expressions – `for` & Splat Expressions
12. Lab: Using `for` and Splat Expressions
13. Understanding Data Sources & Dynamic Blocks
14. Azure Key Vault integration with Terraform
15. Lab: Using Azure Data Sources
16. Lab: Using Dynamic Blocks (NSG rules, subnets, tags)
17. Lab: Debugging Techniques in Terraform
18. Terraform Commands – `validate`, `fmt`
19. Lab: Using `terraform validate` and `terraform fmt`
20. Lab: Replacing Resources Manually – `taint` and `replace`
21. Lab: Using Terraform Graph Utility
22. Lab: Saving Terraform Plan to a File and Applying from Plan File

---

## **Module 4: Terraform Provisioners**

1. Understanding Provisioners in Terraform
2. Understanding Connection Block
3. Types of Provisioners
4. Lab: Implementing `file`, `remote-exec`, and `local-exec` Provisioners on Azure VMs

---

## **Module 5: Terraform Modules & Workspaces**

1. Applying the DRY (Don’t Repeat Yourself) Principle
2. Understanding Usage of Terraform Modules
3. Standard Structure of Terraform Modules
4. Lab: Creating and Using Local Azure Modules
5. Lab: Utilizing Modules from Terraform Registry
6. Understanding and Implementing Terraform Workspaces
7. Lab: Working with Terraform Workspaces for Dev/Test/Prod

---

## **Module 6: Remote State Management**

1. Integrating Terraform with Git for Team Collaboration
2. Understanding Basic Working of Git
3. Lab: Git Commands (init, commit, push, tagging, branching)
4. Challenges and Security Considerations in Terraform State
5. RBAC implementation via Terraform
6. Lab: Remote State Management & Importing Existing Azure Resources
7. Terraform Backend Configuration
8. Lab: Storing Terraform State in **Azure Storage Account (Blob Backend)**

---

## **Module 7: Terraform Cloud & Enterprise Overview**

1. Introduction to Terraform Cloud
2. Creating Azure Infrastructure with Terraform Cloud
3. Overview of Sentinel Security Policies
4. Lab: Deploying Azure Infrastructure Using Terraform Cloud & Sentinel

## Projects

### 1. Terraform + Docker + Jenkins CI/CD for Azure

### 2. Terraform with AKS (Advanced)
