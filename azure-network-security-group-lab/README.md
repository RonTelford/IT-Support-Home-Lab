# Azure Network Security Group Lab

Built by hand in the Azure portal (Dec 28, 2026): a network security group securing the app subnet of my lab virtual network.

## What I built
- **nsg-app** in resource group `vnet-lab_group`, Central US
- Associated with **subnet-app** (10.0.1.0/24) in **vnet-lab** (10.0.0.0/16)

## Custom inbound rules
| Priority | Name | Port | Protocol | Action |
|---|---|---|---|---|
| 100 | Allow-HTTP | 80 | TCP | Allow |
| 110 | Allow-HTTPS | 443 | TCP | Allow |
| 4000 | Deny-All-Inbound | Any | Any | Deny |

## Key learnings
- Rules are evaluated by priority — lowest number first, first match wins. Custom rules (100–4096) always beat Azure's defaults (65000+).
- A fresh NSG is secure by default: AllowVnetInBound (65000), AllowAzureLoadBalancerInBound (65001, health probes), DenyAllInBound (65500).
- The Deny-All at 4000 makes the intent explicit: only 80/443 get in from outside, everything else is dropped before the defaults are even reached.
- NSGs are stateful — return traffic for an allowed connection is permitted automatically.
- One NSG can guard a whole subnet (every NIC in it) or a single network interface; subnet-level is the standard for tier-based design.

## Proof
![nsg-app inbound rules](screenshots/01-nsg-app-inbound-rules.png)
