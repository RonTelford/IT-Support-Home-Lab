# LaRon Telford — IT Support Home Lab Portfolio

IT Support Specialist in Milwaukee. I started in IT with CCNA coursework, spent a career in manufacturing and fabrication learning to troubleshoot under pressure, document the work, and keep systems running — then came back to the field I started in. I bring that same work ethic and reliability to IT support, and I lab constantly: Azure networking, Entra ID, Intune, Active Directory, each project documented below with proof.

I'm company-goal and vision oriented. I learn the mission, align my work to it, and grow with the organization I'm part of.

I lab across two personal Microsoft accounts — one I've had for years (laron.telford516), put to work when I started Azure study, and a second tenant I use to practice tenant-level administration the way a real environment separates it.

**Location:** Milwaukee, WI
**Certifications:** Google IT Support · Microsoft IT Support · Google Cybersecurity
**LinkedIn:** [linkedin.com/rontelford](https://www.linkedin.com/rontelford)

## Projects

### ☁️ Azure Networking
- **[Virtual Network Lab](azure-virtual-network-lab/)** — vnet-lab 10.0.0.0/16 with app subnet, built by hand in the portal.
- **[Load Balancer Lab](azure-load-balancer-lab/)** — Standard public load balancer: frontend IP, backend pool, health probe, load-balancing rule. Built, proofed, then deleted to control cost.
- **[Route Table Lab](azure-route-table-lab/)** — user-defined route (0.0.0.0/0 → None) associated to the app subnet; longest-prefix-match routing.
- **[Network Security Group Lab](azure-network-security-group-lab/)** — nsg-app on the app subnet: Allow HTTP/HTTPS, explicit Deny-All, priority-ordered rules over Azure defaults.
- **[Three-Tier NSG Lab — Defense in Depth](azure-three-tier-nsg-lab/)** — web/app/database tiers, each trusting only the tier in front: Internet → web (80/443) → app (web subnet only) → database (SQL 1433 from app subnet only, private subnet).

### 🔐 Identity & Access
- **[RBAC Custom Role Lab](azure-rbac-custom-role-lab/)** — onboarded a Marketing employee end to end: Entra ID user, security group, least-privilege custom role cloned from Reader, assigned to the group at resource-group scope.
- **[Entra ID + Intune Lab](entra-intune-lab/)** — Microsoft 365 Business Premium tenant with a Windows 11 Pro test VM: test user creation, Entra Join, verified MDM enrollment (`whoami`, `dsregcmd /status`). Conditional Access, compliance, and app deployment are next steps, not yet claimed.

### 🖥️ Servers & Directory
- **[Azure Windows Server 2025 VM Lab](azure-windows-server-vm-lab/)** — Windows Server 2025 Datacenter VM built from scratch: sizing/capacity troubleshooting, NSG-locked RDP, static private IP, auto-shutdown cost control, AD DS + IIS installation, domain-controller promotion, `nltest`/`dcdiag` health checks, intranet host-header verification. 32 redacted screenshots.
- **[Active Directory Home Lab](active-directory-lab/)** — multi-machine Windows domain in VMware/VirtualBox: two Server 2025 domain controllers, domain-joined Windows 11 clients, OU design, AD sites, Group Policy, DNS — including a replication-failure diagnosis I troubleshot and fixed myself.

### 🚀 Cloud & DevOps
- **[Azure Kubernetes Service Lab](azure-kubernetes-service-lab/)** — AKS cluster (Free tier, 1 node) connected via Cloud Shell: `az aks get-credentials`, `kubectl get nodes/pods`, system pods verified Running.
- **[Static Web App + GitHub Actions CI/CD](azure-static-web-app-cicd/)** — landing page deployed live to Azure Static Web Apps (Free tier), published on every push to `main`, deployment token stored only as a GitHub Actions secret.
- **[Azure DevOps Pipeline Lab](azure-devops-pipeline/)** — Azure DevOps organization + project deploying the same site through a YAML pipeline with a secret variable.

### 🎫 Support Practice
- **[Service Desk Simulator — 30 Tickets Resolved](service-desk-simulator/)** — 30 simulated tickets across account/access, network, hardware, printers, and mobile: intake, troubleshooting, documentation, resolution, escalation.

## Technical Skills

Microsoft Azure (VMs, VNets, subnets, NSGs, route tables, load balancers, RBAC, AKS, Static Web Apps) · Azure DevOps · GitHub Actions · Active Directory · Group Policy · DNS · TCP/IP & static IP configuration · Windows 10/11 · Windows Server · IIS · VMware Workstation · VirtualBox · User account management · Ticketing workflow · Hardware troubleshooting · Microsoft Entra ID · Microsoft Intune

---

*This repo documents hands-on lab work behind my transition into IT support. Everything here was built and broken (and fixed) by me.*
