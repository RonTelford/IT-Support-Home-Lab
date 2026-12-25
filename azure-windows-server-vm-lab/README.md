# Azure Windows Server 2025 VM Lab

**Date:** December 25, 2026  
**Built by:** LaRon Telford  
**Goal:** Build a disposable Windows Server 2025 virtual machine in Microsoft Azure for Microsoft Cloud Support Associate study and hybrid Active Directory practice, while controlling cost and security from the start.

This lab documents the full build: Azure free-account credits, image selection, VM sizing and capacity troubleshooting, networking, cost controls, deployment, Remote Desktop, Windows Server roles, and preparation for Active Directory promotion.

> Account identifiers, email addresses, public IP addresses, and correlation IDs are redacted in the screenshots.

## Final configuration

| Setting | Choice |
|---|---|
| VM name | `vm-course01` |
| Resource group | `vm-course01_group` |
| Region | Central US |
| Image | Windows Server 2025 Datacenter - x64 Gen2 |
| Security type | Standard |
| Size | Standard_D2as_v7 |
| Compute | 2 vCPUs, 8 GiB RAM |
| Estimated VM price | $0.1830/hour with subscription credits applying |
| OS disk | Standard SSD, delete with VM |
| RDP access | TCP 3389 restricted to my public IP as a `/32` |
| Private IP | Static, reserved for future domain-controller/DNS use |
| Auto-shutdown | 8:00 AM Central Time (US & Canada) |
| Monitoring | Boot diagnostics with managed storage |
| Tags | `environment=lab`, `owner=LaRon`, `workload=course`, expiration date |
| Roles installed | Active Directory Domain Services and Web Server (IIS) |

## 1. Started with Azure free-account credits

I created a separate Azure free account for course practice and confirmed the $200 credit balance before creating resources. I did not upgrade to pay-as-you-go or remove the spending limit.

![Azure free credits](screenshots/01-azure-free-credits.png)

**Learning point:** A budget alert only notifies; it does not stop spending. A disposable resource group, auto-shutdown, and deleting resources when finished are the real cost controls.

## 2. Compared Windows images

The image list included Ubuntu, Windows Server 2025 Datacenter, Windows Server 2025 Datacenter: Azure Edition, Server Core, and Windows 11 Pro.

![Windows Server image options](screenshots/02-windows-server-image-options.png)

I chose **Windows Server 2025 Datacenter - x64 Gen2** because:

- It includes Desktop Experience, Server Manager, and the full server-role set.
- Plain Datacenter can run on physical hardware, local hypervisors, and Azure, which matches hybrid environments.
- Azure Edition is optimized for Azure/Azure Local and supports Hotpatch, but it is virtual-only.
- Server Core is command-line focused; I wanted the GUI for this practice session.
- Windows 11 Pro is a client OS and does not provide the full server roles.

**Learning point:** Azure Edition is the right choice for Azure-first features such as Hotpatch. Plain Datacenter is the better match for hybrid/on-premises Windows Server skills.

## 3. Troubleshot VM size availability

My first B-series choices were unavailable or greyed out for the subscription and region. Trusted Launch also blocks older B-series sizes such as B2s.

![B-series sizes unavailable](screenshots/03-b-series-unavailable.png)

I compared deployable sizes by vCPU, RAM, local storage, premium-storage support, generation, and monthly cost. I selected **Standard_D2as_v7** instead of paying more for a low-memory size with a temporary local NVMe disk.

![VM size comparison](screenshots/04-vm-size-comparison.png)

Size-name breakdown:

- **D** = general-purpose family
- **2** = 2 vCPUs
- **a** = AMD processor
- **s** = premium-storage capable
- **_v7** = seventh generation

**Learning points:**

- A size appearing in the catalog does not mean the subscription can deploy it in that region.
- Security type affects size compatibility.
- Local NVMe `d` sizes provide temporary scratch storage, not a replacement for the managed OS disk.
- The `l` in a size name means low memory.

### Why Standard security instead of Trusted Launch?

I used Standard security for this disposable lab because Trusted Launch blocked the older, cheaper B-series VM sizes available to the free subscription, and the remaining deployable sizes were larger and more expensive. This was a compatibility and deployability tradeoff, not a production recommendation.

Trusted Launch provides Secure Boot, a virtual TPM (vTPM), and boot-integrity monitoring. In a production or hybrid environment, those protections matter for BitLocker, Credential Guard, Windows Hello, and device attestation. On-premises servers use physical TPM/Secure Boot; Azure VMs should use Trusted Launch when the selected VM size supports it.

Why is Standard acceptable here when a work environment should use Secure Boot/TPM protections? Because the risk profile is different. A work environment protects real users, real data, and systems that stay online; a compromised boot chain there can affect the whole organization, so Trusted Launch/Secure Boot is the right default. This lab is a short-lived practice VM with no production data, RDP restricted to one IP, daily auto-shutdown, and a planned resource-group deletion. I accepted the smaller lab risk to get a deployable, affordable VM in the free subscription, while documenting that production should use Trusted Launch.

Compensating controls for this lab were:

- RDP restricted to my public IP only (`/32`)
- Daily auto-shutdown
- No production data on the VM
- Delete the entire resource group when the lab is finished

Production rule: use Trusted Launch by default, verify VM-size compatibility first, and only fall back to Standard for a disposable, locked-down lab.

## 4. Configured the VM basics

I used one disposable resource group, Central US, no infrastructure redundancy, Standard security, and Windows Server 2025 Datacenter x64 Gen2.

![VM basics](screenshots/05-vm-basics.png)

**Learning point:** Putting every lab resource in one resource group makes cleanup reliable: delete the group and the VM, disk, NIC, public IP, NSG, and virtual network go with it.

## 5. Chose a cost-conscious OS disk

I used a Standard SSD OS disk, enabled delete-with-VM, left Ultra Disk compatibility off, kept platform-managed encryption, and added no data disks.

![OS disk settings](screenshots/06-os-disk-settings.png)

**Learning point:** Premium SSD and extra disks were unnecessary for this practice VM. Disk and public IP charges can continue while a VM is stopped, so deletion is the clean end state.

## 6. Locked down Remote Desktop

Instead of leaving RDP open to all source addresses, I edited the network security group rule so TCP 3389 is allowed only from my public IP.

![NSG RDP rule restricted to my IP](screenshots/07-nsg-rdp-my-ip.png)

During validation, the portal did not persist the **My IP address** selection correctly. I fixed it by entering the address explicitly as a `/32`, using an explicit source-port range, and resolving the rule-priority validation message.

**Learning point:** Never leave RDP open to the internet. Restrict the NSG source, use a strong local administrator password, and verify the final rule before deployment.

## 7. Set management and patching options

I enabled daily auto-shutdown, shutdown notification, and automatic patching by the OS. Disaster Recovery stayed off for this disposable lab.

![Management and auto-shutdown settings](screenshots/08-management-auto-shutdown.png)

Hotpatch was unavailable because this is plain Datacenter, not Azure Edition. I also corrected the time zone to Central Time (US & Canada), which follows daylight saving time.

**Learning point:** Time-zone selection matters. A fixed UTC-06 zone would make the shutdown time drift relative to Milwaukee time during daylight saving time.

## 8. Enabled boot diagnostics

I enabled boot diagnostics with a managed storage account and left OS guest diagnostics and Application Insights health monitoring off.

![Monitoring settings](screenshots/09-monitoring-boot-diagnostics.png)

**Learning point:** Boot diagnostics helps troubleshoot startup failures without adding unnecessary monitoring services to a short-lived lab.

## 9. Tagged the resources

I added environment, owner, workload, and expiration tags for governance and cleanup.

![Resource tags](screenshots/10-resource-tags.png)

**Learning point:** Tags support cost reporting, ownership, automation, and finding temporary resources that should be deleted. Secrets and personal information never belong in tags.

## 10. Reviewed cost and configuration before creating

The review page showed Standard_D2as_v7 at **$0.1830/hour** with subscription credits applying.

![Review and cost validation](screenshots/11-review-cost-validation.png)

**Learning point:** Monthly estimates assume the VM runs 24/7. Hourly cost, auto-shutdown, disk/public-IP charges, and deletion plan are what control the real lab cost.

## 11. Deployed the VM

Deployment completed successfully in the disposable resource group.

![Deployment complete](screenshots/12-deployment-complete.png)

## 12. Connected by Remote Desktop

After downloading the RDP file, I verified the certificate name matched `vm-course01` before accepting the self-signed certificate warning. I then signed in and reached the Windows Server desktop with Server Manager open.

![Windows Server desktop and Server Manager](screenshots/13-server-manager-desktop.png)

**Learning point:** A self-signed RDP certificate warning is expected on a new VM, but the computer name should still be verified before connecting.

## 13. Learned the first-boot restart check

When I opened Add Roles and Features, Windows warned that the server had a pending restart.

![Pending restart warning](screenshots/14-pending-restart-lesson.png)

I cancelled the wizard, restarted the VM, reconnected, and started the role installation again.

**Learning point:** On a new Windows Server VM, check Windows Update and pending-restart state before installing roles, especially Active Directory Domain Services.

## 14. Selected Active Directory and IIS roles

I selected:

- Active Directory Domain Services
- Web Server (IIS)

The wizard automatically added Group Policy Management, AD DS tools, Active Directory Administrative Center, and the Active Directory module for Windows PowerShell.

![AD DS and IIS roles selected](screenshots/15-ad-ds-iis-roles-selected.png)

I did not install DHCP Server because Azure's virtual network already provides DHCP. Certificate Services, WSUS, Hyper-V, and Remote Desktop Services are separate future labs.

## 15. Confirmed the role installation

The confirmation page showed AD DS, Group Policy Management, Remote Server Administration Tools, AD administration tools, PowerShell module, and IIS.

![Role installation confirmation](screenshots/16-role-installation-confirmation.png)

## 16. Verified installation success

The installation succeeded. “Configuration required” means AD DS is installed but the server has not yet been promoted to a domain controller.

![Role installation succeeded](screenshots/17-role-installation-succeeded.png)

## 17. Reserved a static private IP

Before domain-controller promotion, I changed the NIC private IP allocation to **Static** while keeping the same private address.

![Static private IP configuration](screenshots/18-static-private-ip.png)

**Learning point:** Domain clients locate domain controllers through DNS. A domain controller/DNS server needs a stable private IP so DNS records and authentication keep pointing to the right server.

## 18. Verified auto-shutdown after deployment

I verified auto-shutdown remained enabled for 8:00 AM Central Time (US & Canada), with notification before shutdown.

![Auto-shutdown verified](screenshots/19-auto-shutdown-verified.png)

**Learning point:** Verify cost controls after deployment; do not assume a creation-wizard setting stuck.

## 19. Promoted the server to a domain controller

I promoted `vm-course01` to the first domain controller in a new forest:

- Forest/domain: `azure.bosstech.local`
- NetBIOS name: `AZUREBOSS`
- Forest and domain functional levels: Windows Server 2025
- DNS Server: Yes
- Global Catalog: Yes
- Read-only domain controller: No
- Database/log path: `C:\Windows\NTDS`
- SYSVOL path: `C:\Windows\SYSVOL`

![Domain Controller Options](screenshots/20-domain-controller-options.png)

The DNS delegation warning was expected because this is a new forest with no authoritative parent zone.

![DNS delegation warning](screenshots/21-dns-delegation-warning.png)

I changed the NetBIOS name from the generic `AZURE` to `AZUREBOSS` so it is distinct from my home-lab domain.

![NetBIOS name](screenshots/22-netbios-name.png)

I kept the default AD database, log, and SYSVOL paths.

![AD database paths](screenshots/23-ad-database-paths.png)

The review page confirmed the forest, functional levels, DNS, Global Catalog, and preferred DNS configuration.

![Promotion review](screenshots/24-promotion-review.png)

All prerequisite checks passed. The static-IP warning is expected in Azure: Windows sees DHCP inside the guest, while Azure reserves the private IP as Static on the NIC. The DNS delegation warning is also expected for a new forest.

![Prerequisites passed](screenshots/25-prerequisites-passed.png)

After promotion and reboot, Server Manager showed AD DS, DNS, File and Storage Services, and IIS manageable.

![AD DS, DNS, and IIS healthy](screenshots/26-ad-ds-dns-iis-healthy.png)

## 20. Verified domain-controller health

I verified the domain with `Get-ADDomain`, `Get-ADDomainController`, `nltest`, and `dcdiag`.

`nltest /dsgetdc:azure.bosstech.local` found `vm-course01.azure.bosstech.local` at the static private IP and reported PDC, GC, DS, LDAP, KDC, TIMESERV, WRITABLE, and DNS flags.

![nltest domain controller found](screenshots/27-nltest-domain-controller-found.png)

`dcdiag` passed the partition and enterprise tests shown, including ForestDnsZones, DomainDnsZones, Schema, Configuration, domain, LocatorCheck, and Intersite tests. The SystemLog test reported a Secure Boot update error because this disposable VM uses Standard security instead of Trusted Launch; that is not an Active Directory failure.

![dcdiag results](screenshots/28-dcdiag-results.png)

## 21. Verified IIS

I opened `http://localhost` in Microsoft Edge on the VM and confirmed the default IIS welcome page loads. This proves the Web Server (IIS) role is installed, the default website is started, and the server can answer HTTP requests locally.

![IIS default page](screenshots/29-iis-default-page.png)

## 22. Customized the IIS page

I created a custom `index.html` in `C:\inetpub\wwwroot` with PowerShell and refreshed `http://localhost`. The Boss Tech IT Lab page loaded, proving I can publish content to IIS and that the default document is being served correctly.

![Custom IIS Boss Tech page](screenshots/30-custom-iis-boss-tech-page.png)

## 23. Added an intranet name with DNS and an IIS host header

I created a DNS A record for `intranet.azure.bosstech.local` pointing to the server's static private IP and added an IIS HTTP binding with that host header to the Default Web Site. Browsing to `http://intranet.azure.bosstech.local` loaded the Boss Tech IT Lab page, proving DNS resolution and IIS host-header routing work together. The browser shows “Not secure” because this lab page uses HTTP; production would use HTTPS with a trusted certificate.

![IIS intranet host header](screenshots/31-iis-intranet-host-header.png)

## 24. Stopped and deallocated the VM

After the lab session, I stopped the VM from the Azure portal and confirmed the status was **Stopped (deallocated)**. Deallocation is what stops compute charges; shutting down inside Windows alone is not enough. Disks and the public IP can still incur small charges until the resource group is deleted.

![VM stopped deallocated](screenshots/32-vm-stopped-deallocated.png)

## Skills practiced

- Azure free-account and credit management
- Azure Portal VM creation
- Windows Server image and edition selection
- VM size, generation, quota, capacity, and security-type troubleshooting
- Resource groups and tagging
- Managed disks and delete-with-VM settings
- Virtual networks, NICs, public/private IPs, and NSGs
- RDP security and certificate verification
- Auto-shutdown and cost control
- Boot diagnostics
- Windows Server Manager
- Active Directory Domain Services role installation and domain-controller promotion
- New forest creation, DNS, Global Catalog, and functional levels
- `nltest` and `dcdiag` health verification
- IIS role installation, default-page verification, custom page publishing, DNS A records, and host-header bindings
- Group Policy Management and RSAT tools
- Static IP planning for a domain controller
- Documentation and screenshot redaction

## Next steps

1. Create OUs, users, and groups.
2. Practice password resets, account lockouts, and Group Policy.
3. Add HTTPS with a certificate for the intranet name.
4. Delete the entire resource group when the lab is finished.
