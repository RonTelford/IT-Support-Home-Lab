# Azure Load Balancer Lab

Built a Standard Load Balancer by hand in the Azure portal, in the same resource group as the virtual network lab.

## What was built

- **Resource group:** `vnet-lab_group`
- **Load balancer:** `lb-lab` (Central US)
- **SKU / Tier:** Standard / Regional — Basic SKU is retired for new deployments; Gateway Load Balancer is a specialty tool for inserting third-party security appliances inline, not general traffic distribution.
- **Frontend IP:** new Standard public IP (`lb-lab-pip`), IPv4, static, zone-redundant, Microsoft network routing (traffic rides Microsoft's backbone from the nearest edge; internet routing is the cheaper, less predictable alternative).
- **Backend pool:** `backend-pool`, NIC-based, tied to `vnet-lab`. NIC-based pools track Azure VMs by their network interface; IP-based pools register raw addresses and are for on-prem, peered-VNet, or other non-standard backends. Pool starts empty — no VMs in the VNet yet; structure first.
- **Health probe:** `http-probe`, TCP port 80, every 5 seconds. If the probe fails, no new connections go to that backend until it passes again.
- **Load balancing rule:** `http-rule`, TCP frontend 80 → backend 80, session persistence None (any healthy backend can take any request), idle timeout 4 minutes, floating IP and TCP reset off, outbound SNAT via outbound rules (recommended, avoids SNAT port exhaustion).

## Concepts practiced

- A load balancer is the host at the restaurant door: one public address, traffic distributed to healthy backends, health probe checking which tables are open.
- Frontend IP, backend pool, health probe, and rule are the four parts every load balancer needs.
- Existing public IPs attached to other resources cannot be reused — the frontend needs its own.
- Standard Load Balancer bills hourly even when idle, so lab load balancers get deleted after proof is captured.

## Proof

![lb-lab overview](screenshots/01-lb-lab-overview.png)

Created December 27, 2026; overview shows Standard SKU, backend pool, http-rule (Tcp/80), and http-probe (Tcp:80).
