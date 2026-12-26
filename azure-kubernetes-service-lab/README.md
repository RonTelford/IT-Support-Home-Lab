# Azure Kubernetes Service (AKS) Lab

Built and verified by LaRon Telford — December 26, 2026.

## What I built

A single-node AKS cluster (`aks-lab`) in Central US, created in the Azure portal with cost and quota checked before clicking:

- **Preset:** Dev/Test (not Production Standard/Economy — those load production sizing and paid tiers)
- **Pricing tier:** Free — $0 control plane; only the node VM bills while running
- **Kubernetes version:** 1.36.6 (default)
- **Node pool:** `agentpool`, System mode, 1 node, Manual scaling (autoscale off)
- **Node size:** Standard_D2as_v7 (2 vCPU, 8 GiB), Ubuntu Linux
  - The default Standard_DS2_v2 was unavailable on this subscription in Central US; D2as_v7 deployed cleanly
  - B-series is not supported for AKS system node pools
- **Upgrades:** automatic patch channel + Node Image security channel, weekly
- **Networking:** Azure CNI Overlay (default); virtual nodes and node auto-provisioning disabled
- **Resource group:** `aks-lab_group`, with Azure managing the node resources in the `MC_aks-lab_group_aks-lab_centralus` group

## Verified

Connected from Azure Cloud Shell (Bash, ephemeral session, no storage account) and confirmed the node is Ready:

```bash
az aks get-credentials --resource-group aks-lab_group --name aks-lab
kubectl get nodes
# aks-agentpool-33241645-vmss000000   Ready   <none>   10m   v1.36.6
```

![kubectl get nodes showing Ready node](screenshots/01-kubectl-get-nodes-ready.png)

## Authentication choice

This lab uses **local accounts with Kubernetes RBAC** for simplicity.

> For the lab I used local accounts for simplicity, but in production I'd integrate Entra ID with Azure RBAC so access follows identity, MFA, and group membership — same as the rest of the Microsoft stack.

## Cost control

Free tier covers the control plane; the node VM and disk bill only while the cluster runs. Lab clusters get stopped or deleted the same day — a forgotten running cluster is the real cost risk, not the creation.

## Skills practiced

- AKS cluster creation with preset/tier selection
- Node pool sizing against subscription quota
- Cloud Shell + kubectl cluster access
- Cost-aware lab design (Free tier, single node, manual scaling)
