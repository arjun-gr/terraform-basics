# 🌍 Terraform CLI Commands Cheat Sheet

## 🔹 Core Workflow
- `terraform init` → Prepare working directory (download providers, set up backend).  
- `terraform validate` → Check configuration is valid.  
- `terraform plan` → Show execution plan (preview changes).  
- `terraform apply` → Apply changes.  
- `terraform destroy` → Destroy managed infrastructure.  

---

## 🔹 State Management
- `terraform state list` → List resources in state.  
- `terraform state show <addr>` → Show details of a resource.  
- `terraform state mv <src> <dst>` → Move/rename resource in state.  
- `terraform state rm <addr>` → Remove from state (infra stays).  
- `terraform state replace-provider <src> <dst>` → Swap provider in state.  

---

## 🔹 Workspace (multi-environment)
- `terraform workspace list` → Show all workspaces.  
- `terraform workspace new <name>` → Create workspace.  
- `terraform workspace select <name>` → Switch workspace.  
- `terraform workspace show` → Show current workspace.  
- `terraform workspace delete <name>` → Remove workspace.  

---

## 🔹 Formatting, Docs & Style
- `terraform fmt` → Auto-format config files.  
- `terraform fmt -check` → Verify formatting (CI/CD use).  
- `terraform providers` → Show required/installed providers.  
- `terraform console` → Interactive console (evaluate expressions).  
- `terraform graph` → Output dependency graph (DOT format).  

---

## 🔹 Modules
- `terraform get` → Download modules.  
- `terraform get -update` → Update modules.  
- `terraform login` → Authenticate with Terraform Cloud / registry.  
- `terraform logout` → Remove credentials.  

---

## 🔹 Debugging & Info
- `terraform version` → Show version.  
- `terraform output` → Show output values.  
- `terraform show` → Show state or plan details.  
- `terraform providers mirror` → Copy providers locally.  

---

## ✅ Daily Workflow (most common)
```bash
terraform init
terraform plan
terraform apply
terraform destroy
terraform fmt
terraform validate
terraform state list
