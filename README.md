# LaRon Telford — IT Support Home Lab Portfolio

Career-changer into IT support. 15 years in manufacturing and fabrication (welding, production) taught me how to troubleshoot under pressure, document work, and keep systems running — now I'm applying that to IT.

I lab across two personal Microsoft accounts — one I've had for years (laron.telford516), put to work when I started Azure study, and a second tenant I use to practice tenant-level administration the way a real environment separates it.

**Location:** Milwaukee, WI — open to local roles and remote
**Certifications:** Google IT Support · Microsoft IT Support · Google Cybersecurity
**LinkedIn:** [linkedin.com/rontelford](https://www.linkedin.com/rontelford)

## Projects

### ☁️ [Azure Windows Server 2025 VM Lab](azure-windows-server-vm-lab/)
Built a disposable Windows Server 2025 Datacenter VM in Microsoft Azure from scratch: image and edition selection, VM sizing and capacity troubleshooting, NSG-locked RDP, static private IP, auto-shutdown cost control, tagging, boot diagnostics, Remote Desktop, and Active Directory Domain Services + IIS role installation, domain-controller promotion for a new forest, and `nltest`/`dcdiag` health verification, and IIS default-page, custom-page, and intranet host-header verification.
→ [Full write-up + 32 redacted screenshots](azure-windows-server-vm-lab/)

### 🖥️ [Active Directory Home Lab](active-directory-lab/)
A real, multi-machine Windows domain built from scratch in VMware Workstation and VirtualBox: two Windows Server 2025 domain controllers, domain-joined Windows 11 clients, OU design, AD sites, Group Policy, and DNS — including a full replication-failure diagnosis I troubleshot and fixed myself.
→ [Full write-up + 11 screenshots](active-directory-lab/)

### ☁️ [Entra ID + Intune Lab](entra-intune-lab/)
A Microsoft 365 Business Premium trial tenant with a Windows 11 Pro test VM: test user creation, Entra Join via work/school setup, and verified MDM enrollment — confirmed with `whoami`, `dsregcmd /status`, and Settings > Access work or school. Windows Hello PIN was not set up. Conditional Access, compliance, and app deployment are next steps, not yet claimed.
→ [Full write-up + 3 redacted screenshots](entra-intune-lab/)

### 🎫 [Service Desk Simulator — 30 Tickets Resolved](service-desk-simulator/)
30 simulated support tickets across account/access, network, hardware, printers, and mobile — practicing the full ticket lifecycle: intake, troubleshooting, documentation, resolution, and escalation.
→ [Breakdown by category](service-desk-simulator/)

### ☁️ [Azure Static Web App + GitHub Actions CI/CD Lab](azure-static-web-app-cicd/)
Deployed a Boss Tech IT Lab landing page live to Azure Static Web Apps (Free tier) with a GitHub Actions workflow that publishes on every push to `main` — first run succeeded in 49 seconds, with the deployment token stored only as a GitHub Actions secret.
→ [Full write-up + proof links](azure-static-web-app-cicd/)

## Technical Skills
Microsoft Azure · Azure Virtual Machines · NSGs · Active Directory · Group Policy · DNS · TCP/IP & static IP configuration · Windows 10/11 · Windows Server · IIS · VMware Workstation · VirtualBox · User account management · Ticketing workflow · Hardware troubleshooting · Microsoft Entra ID (device join, in progress) · Microsoft Intune (device enrollment verified)

---

*This repo documents hands-on lab work behind my transition into IT support. Everything here was built and broken (and fixed) by me.*
