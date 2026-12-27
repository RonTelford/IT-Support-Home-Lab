# Azure Route Table Lab

Built a route table with a user-defined route (UDR) and associated it with a subnet, completing the networking set alongside the virtual network and load balancer labs. Route tables are free.

## What was built

- **Resource group:** `vnet-lab_group`
- **Route table:** `rt-lab` (Central US), gateway route propagation enabled
- **User-defined route:** `block-internet-test` — destination `0.0.0.0/0`, next hop type **None** (traffic dropped/blackholed)
- **Association:** `subnet-app` (10.0.1.0/24) in `vnet-lab` — a route table only takes effect when associated with a subnet; every resource in that subnet follows it. One table per subnet, but one table can serve many subnets.

## Concepts practiced

- A route table is the GPS instructions for a subnet. Without one, Azure's system routes drive; a UDR overrides them.
- **Route priority:** user-defined routes beat BGP routes, which beat system routes. Longest prefix match wins within a type.
- **Next hop types:** Virtual appliance (send to an NVA/firewall IP — the hub-and-spoke forced-tunneling pattern), Virtual network gateway (VPN/ExpressRoute to on-prem), Virtual network (stay local), Internet (straight out), None (drop).
- **NVA** = Network Virtual Appliance: a third-party firewall (Palo Alto, Fortinet, etc.) running as a VM in Azure. Gateway Load Balancer exists to insert NVAs inline; Azure Firewall is Microsoft's managed equivalent.
- Routing decides where traffic goes; load balancers decide which server gets it. Application Gateway is the Layer 7 option (URL routing, TLS termination, WAF) versus the Standard Load Balancer's Layer 4 distribution.

## Proof

![rt-lab routes](screenshots/01-rt-lab-routes.png)

![rt-lab subnet association](screenshots/02-rt-lab-subnet-association.png)

Created December 27, 2026. The blackhole route is a lab demonstration; the association is removed after proof so the subnet is clean for future VM labs.
