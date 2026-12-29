# Azure Three-Tier NSG Lab — Defense in Depth

Built by hand in the Azure portal (Dec 28, 2026): secure a three-tier web application so each tier only trusts the tier in front of it. Internet → web → app → database.

## Design (vnet-lab 10.0.0.0/16, Central US)
| Tier | Subnet | NSG | Inbound allowed |
|---|---|---|---|
| Web | subnet-web 10.0.2.0/24 | nsg-web | HTTP 80 + HTTPS 443 from Internet; deny all else |
| App | subnet-app 10.0.1.0/24 | nsg-app | HTTP/HTTPS from web tier only (10.0.2.0/24); deny all else |
| Database | subnet-db 10.0.3.0/24 (private subnet) | nsg-db | SQL 1433 from app tier only (10.0.1.0/24); deny all else |

## Key learnings
- **Chain of trust:** an attacker who compromises the web tier still cannot reach the database — the app tier is the only source nsg-db accepts.
- **Source-scoped rules** are what make tiers real: Allow-App-To-DB pins source to 10.0.1.0/24 instead of Any.
- **Private subnet** on the database tier removes default outbound internet access — the deeper the tier, the less internet it touches. The web tier keeps outbound for patching and replies.
- Explicit Deny-All at priority 4000 on every tier documents intent before Azure's 65000+ defaults.
- Verify associations on the VNet subnets list — all three tiers showing their NSG in one view.

## Proof
![Three tiers with NSGs](screenshots/01-three-tier-subnets-nsgs.png)
![nsg-db rules](screenshots/02-nsg-db-rules.png)
![nsg-web rules](screenshots/03-nsg-web-rules.png)
