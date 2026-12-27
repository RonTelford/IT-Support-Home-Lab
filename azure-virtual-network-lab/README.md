# Azure Virtual Network Lab

Built a virtual network by hand in the Azure portal instead of accepting the defaults Azure creates during VM/cluster deployment.

## What was built

- **Resource group:** `vnet-lab_group`
- **Virtual network:** `vnet-lab` (Central US)
- **Address space:** `10.0.0.0/16` — 65,536 addresses (10.0.0.0 – 10.0.255.255)
- **Subnets carved from the /16:**
  - `default` — `10.0.0.0/24` (256 addresses)
  - `subnet-app` — `10.0.1.0/24` (256 addresses)
- **Security extras:** none enabled (no Bastion, Firewall, DDoS protection, or NAT gateway) — lab-appropriate, no added cost. The VNet itself is free; only resources inside it and optional gateways bill.

## Concepts practiced

- **CIDR notation:** `/16` locks the first 16 bits as the network; the remaining 16 bits give 2^16 = 65,536 addresses. `/24` = subnet mask `255.255.255.0`, 256 addresses.
- **Carving subnets:** slicing one large address block into smaller, non-overlapping blocks, each with its own purpose and security rules.
- **Private subnets:** new VNets default to private subnets (no default outbound internet). Left disabled for the lab so VMs keep outbound access for updates without a NAT gateway; in production, private subnet + NAT gateway is the secure design.
- **Azure reserves 5 addresses per subnet**, so usable hosts are always the total minus 5.

## Proof

![vnet-lab overview](screenshots/01-vnet-lab-overview.png)

Deployment completed December 27, 2026; overview shows address space `10.0.0.0/16` with 2 subnets in Central US.
