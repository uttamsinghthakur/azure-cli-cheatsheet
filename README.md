# Azure CLI Cheatsheet

Everyday Azure CLI commands for cloud support and administration.
Replace names like `demo-rg` with your own. Always check `--help` before
running a command in production.

## Sign in and subscriptions
```bash
az login
az account list -o table
az account set --subscription "<subscription-id-or-name>"
az account show -o table
```

## Resource groups
```bash
az group list -o table
az group create --name demo-rg --location centralindia
az group delete --name demo-rg --yes --no-wait   # deletes everything inside!
```

## Virtual machines
```bash
az vm list -o table
az vm show -d -g demo-rg -n demo-vm --query "{power:powerState, ip:publicIps}" -o table
az vm start -g demo-rg -n demo-vm
az vm deallocate -g demo-rg -n demo-vm   # stops compute billing
```

## Networking
```bash
az network vnet list -o table
az network nsg list -o table
az network public-ip list -o table
```

## Storage
```bash
az storage account list -o table
az storage container list --account-name <name> --auth-mode login -o table
```

## RBAC
```bash
az role assignment list --resource-group demo-rg -o table
az role definition list --query "[].roleName" -o tsv
```

## Cost safety tips
- Deallocate VMs you are not using
- Delete test resource groups the same day
- Set a budget alert in Cost Management

## License
MIT
