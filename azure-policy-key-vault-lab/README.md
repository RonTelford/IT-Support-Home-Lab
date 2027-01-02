# Azure Policy + Key Vault Lab

Hands-on lab: governance enforcement with Azure Policy, and secrets management with Azure Key Vault, in a retail-style resource group.

## Azure Policy — require a cost tag

- Assigned the built-in policy **"Require a tag and its value on resources"** scoped to a single lab resource group.
- Parameters: tag name `CostCenter`, tag value `Retail`. Effect: **Deny**. Enforcement: on.
- Deny test: attempted to create a storage account in the resource group **without** the tag. The portal blocked it at validation with an error naming the policy assignment. Nothing was created.
- Allow test: the Key Vault below was created **with** the `CostCenter=Retail` tag and deployed successfully.

Key learning: RBAC controls *who* can do something. Azure Policy controls *what* is allowed to exist. A deny-effect policy stops non-compliant resources before they are deployed, not after.

## Azure Key Vault — secrets out of code

- Created a Standard-tier Key Vault in Central US with the **Azure RBAC permission model** (recommended) instead of vault access policies.
- Soft delete enabled with 90-day retention, so a deleted vault or secret can be recovered.
- Deployment access options (VMs for deployment, Resource Manager template deployment, Disk Encryption) left disabled — least privilege.
- Stored a placeholder connection-string secret (`lab-connection-string`) to prove the workflow. No real credentials in the lab.

Key learning: application secrets belong in Key Vault, retrieved at runtime through a managed identity — never hardcoded in code or config files.

## Networking note — lab vs production

- Lab choice: public endpoint, all networks, so the vault is reachable from home for practice. RBAC still controls who can read secrets.
- Production choice: **Selected networks** or a **private endpoint**, so the vault is only reachable from inside the virtual network. Public access to a production vault should be disabled.

## Retail scenario mapping

For an online retailer handling sensitive customer and payment data: Policy enforces tagging/compliance rules across resource groups, Key Vault centralizes database connection strings and API keys with RBAC-controlled access and audit logging, and private endpoints keep the vault off the public internet.

## Proof

![Assigning Require a tag and its value policy scoped to vnet-lab_group](01-policy-assignment.png)

*Assigning Require a tag and its value policy scoped to vnet-lab_group*

![Key Vault kv-retail-lab516 deployment complete, tagged CostCenter=Retail — allow test](02-key-vault-deployment-complete.png)

*Key Vault kv-retail-lab516 deployment complete, tagged CostCenter=Retail — allow test*

![Placeholder secret lab-connection-string created, Enabled](03-secret-created-enabled.png)

*Placeholder secret lab-connection-string created, Enabled*
