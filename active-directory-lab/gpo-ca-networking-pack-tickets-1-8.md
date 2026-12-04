# GPO / Conditional Access / Networking Practice — Tickets 1–8 (Home Lab)

**Date:** November 29 and December 3, 2026
**Environment:** GlobalCompany lab (100 users, OU=GlobalCompany, DC01 192.168.243.10, DC02 192.168.243.11, domain server2025boss.local) plus the Entra ID / Intune test tenant and the Windows 11 VM (DESKTOP-TJ3HUP4) managed by Intune. Practice lab only — not a production procedure.

## What I did

Worked the first eight tickets of a 10-ticket GPO / Conditional Access / networking practice pack, in order. Tickets 1–5 are on-prem AD (Group Policy, DNS, FSMO roles, replication); Tickets 6–7 are Conditional Access in Entra ID; Ticket 8 is Intune device compliance. Tickets 9–10 and the final test are still to do and will be posted separately.

### Ticket 1 — Screen-lock GPO for London only

Created a GPO called **GC-London-Screen-Lock** in Group Policy Management (`gpmc.msc`) and linked it to OU=UK-London only — nowhere else. User Configuration > Policies > Administrative Templates > Control Panel > Personalization: Enable screen saver (Enabled), Screen saver timeout (Enabled, 600 seconds), Password protect the screen saver (Enabled).

Proved it applies with a Group Policy Modeling report for gthomas on DC01: under **User Details > Group Policy Objects > Applied GPOs**, `GC-London-Screen-Lock [{8EDBA3B8-F631-41A5-B972-FE5AFE039C3}]` is listed. Then cleaned up: unlinked the GPO from OU=UK-London and deleted the GPO itself.

A GPO is a *setting + a link*. No link, no effect — and linking to the wrong OU is how a London-only policy hits Milwaukee. A user policy shows up under User Details in the modeling report, not under Summary or Computer Details.

![Group Policy Modeling report — GC-London-Screen-Lock under Applied GPOs for gthomas on DC01](screenshots/image-20af5002.png)

### Ticket 2 — Password and lockout settings: read them, don't break them

Read the **Default Domain Policy** (linked at the domain root) and did not change it. Account Lockout Policy: lockout duration Not Defined, lockout threshold 0 invalid logon attempts, reset counter Not Defined. Password Policy: enforce password history 24 passwords remembered, maximum password age 42 days, minimum password age 1 day, minimum password length 7 characters, password must meet complexity requirements Enabled, store passwords using reversible encryption Disabled.

Practised making the GPO anyway (`GC-Password-Lockout-Practice`, linked to OU=UK-London) so I know the path — then unlinked and deleted it, same as Ticket 1.

The point of the ticket: account lockout and password policies are **domain-level policies**. A GPO linked to OU=UK-London does **not** change the lockout threshold for domain users in that OU — those settings only take effect from a GPO linked at the domain root. Per-group rules need a fine-grained password policy (a password settings object), not a GPO.

![Default Domain Policy — Account Lockout Policy, all Not Defined](screenshots/image-db0ad500.png)

![Default Domain Policy — Password Policy values](screenshots/image-3a71c922.png)

### Ticket 3 — DNS: what happens when DNS points wrong

A user can't reach the file server by name but can ping its IP: first suspect is DNS. On DC01, DNS Manager shows the Forward Lookup Zones **server2025boss.local** and **_msdcs.server2025boss.local**, both Active Directory-Integrated and Running. DC01's forwarders are 8.8.8.8 and 1.1.1.1. From DC01: `nslookup DC01` → 192.168.243.10, `nslookup server2025boss.local` → 192.168.243.11 and 192.168.243.10, `nslookup DC02` → 192.168.243.11, and `nslookup microsoft.com` resolves through the forwarders.

The finding: the Win11 VM's DNS server was **192.168.243.2 — the VMware NAT gateway**, not a DC. Its `ipconfig /all` showed IPv4 192.168.243.128, gateway 192.168.243.2, DNS Servers 192.168.243.2, connection-specific suffix "localdomain".

Break test on the VM only: DNS changed to 8.8.8.8 — `nslookup DC01` and `nslookup server2025boss.local` both fail (Google's DNS knows nothing about the lab domain). DNS changed back to DC01 (192.168.243.10): the domain resolves to both DCs, but bare `nslookup DC01` still fails because the VM appends "localdomain"; the full name proves it — `nslookup DC01.server2025boss.local` → 192.168.243.10. End state: the VM's DNS is both DCs — Preferred 192.168.243.10, Alternate 192.168.243.11.

AD *is* DNS. A client pointing at the wrong DNS server can't find AD names even though the internet still works.

![Win11 VM ipconfig — DNS server is the NAT gateway 192.168.243.2, not a DC](screenshots/image-be44c951.png)

![Break test — with DNS at 8.8.8.8, DC01 and the domain both fail to resolve](screenshots/image-fbe53ada.png)

![Full-name proof — nslookup DC01.server2025boss.local resolves to 192.168.243.10](screenshots/image-0674b8f4.png)

### Ticket 4 — FSMO roles: who holds what, and why it matters

`netdom query fsmo` on DC01: all five roles are on **DC01.server2025boss.local** — Schema master, Domain naming master, PDC emulator, RID master (RID pool manager), Infrastructure master.

If DC01 dies: users can still log in (DC02 authenticates them, if DNS points at DC02 too). What breaks is replication, new users/computers once DC02 runs out of RIDs, and password/lockout handling slows without the PDC (which is also the domain time source). Nothing is permanently lost — the roles can be **seized** on DC02 if DC01 is never coming back. Seizing is a last resort, not a first step; no role was seized in this lab.

![netdom query fsmo — all five roles on DC01](screenshots/image-2287ba19.png)

### Ticket 5 — DC failure drill: what can DC02 still do?

Read-only drill, no DC was shut down. `repadmin /replsummary` on DC01 at 17:46: DC02→DC01 showed **1/5 fails, error 1722, largest delta 20h58m**. `repadmin /showrepl` at 17:49: all 5 partitions' last attempts successful — replication **recovered on its own** (4 consecutive failures since Nov 28, 20:47:56, last error 1256). `Get-ADUser gthomas` is identical on DC01 and DC02 (Grace Thomas, UK-London Finance, Enabled, ObjectGUID 0f8dd173-fc7e-4a65-9d33-4523da255363, SID ending -1159). The Win11 VM's DNS lists both DCs.

A second DC only helps if clients can *reach* it — DNS must point at both DCs, and replication must be healthy *before* the outage. Check both now, not during the outage.

![repadmin /replsummary — DC02 to DC01, 1 of 5 fails, error 1722, largest delta 20h58m](screenshots/image-55f9d862.png)

![Get-ADUser gthomas on DC01 — same object on both DCs](screenshots/image-aa2e5e35.png)

### Ticket 6 — Conditional Access: what would Report-only have blocked?

Read-only. The CA policy **"Test - Require MFA for Testuser"**: test user only, All resources, Grant Require multifactor authentication, Enable policy **Report-only**.

Fresh test-user One Outlook sign-in on December 3, 4:21:01 PM. In the sign-in details, the **Report-only tab** shows BOTH policies — "Test - Require MFA for Testuser" and "Test - Require compliant device" — each **"Report-only: Success."**

The lesson that cost the most time: Report-only results live on the **Report-only tab** in sign-in details, **not** the Conditional Access tab. The Conditional Access tab on that same entry showed only "Security defaults — Success", and the sign-in list's Conditional Access column reads "Not Applied" for entries where only Report-only policies evaluated — that column counts enforced policies only. Report-only means the policy **evaluated** the sign-in and **logged** what it would have done, but it **blocked or required nothing**. "Success" means: had it been On, that sign-in would have passed.

![Sign-in details, Report-only tab — both policies "Report-only: Success"](screenshots/image-1a7a0cbb.png)

### Ticket 7 — Flip the CA policy to On — carefully, and with the admin excluded

Before touching the switch, the policy details showed the problem: State Report-only, 1 user included, All resources, Require MFA — and **Excluded identities 0 users, 0 groups, 0 roles**. The admin was not excluded. Fixed first: Exclude tab > Directory roles > **Global Administrator**. Policy details then confirmed "0 users, 0 groups, 1 role".

Then **security defaults were disabled** (~4:42 PM). Disabling them auto-created **4 Microsoft-managed CA policies, all On**: Block legacy authentication; Multifactor authentication for Azure Management; Multifactor authentication for all users; Multifactor authentication for admins. Those are the replacement baseline — left alone.

Then the policy was flipped to **On** and saved (~4:53 PM, audit log 4:53:06 PM "Update conditional access... — Success").

Verification at 5:20 PM, after learning that a sign-in reusing an old browser session creates no new sign-in log entry (use a private window for a truly fresh sign-in): the sign-in log shows **5:20:24 PM "Interrupted", error 50140** — the MFA challenge interrupting the sign-in — then **5:20:31 PM and 5:20:49 PM "Success"** with Conditional Access "Success" (vs "Not Applied" on all pre-flip entries). The MFA prompt (Authenticator approval on the phone) was seen and approved.

CA is powerful because it is silent until it isn't. Exclude the admin, test with one user, check the logs — and only then widen the scope. Exclude beats Include.

![Policy details after the exclusion was saved — 0 users, 0 groups, 1 role; 4 Microsoft-managed policies now listed](screenshots/image-3692d3ab.png)

![Sign-in log verification — 5:20:24 PM Interrupted (error 50140), then Success](screenshots/image-7a480b9a.png)

### Ticket 8 — Make the device non-compliant, watch it flip, fix it back

The ticket says: turn Secure Boot off on the Win11 VM, watch Company Portal and Intune flip Compliant → Noncompliant, then turn it back on. What actually happened was longer and more instructive than the ticket.

**The wrong break.** I removed the TPM instead of just turning Secure Boot off. The device stopped checking in (last check-in 4:03 PM, still showed Compliant) and Company Portal sign-in failed repeatedly with a generic "Login error occurred" — even after approving on Authenticator. The TPM holds the device's sign-in identity (the PRT / device certificate), so the device couldn't finish signing in or check in at all. **Removing the TPM breaks the device's identity, not just its compliance.** A real PC's TPM is a motherboard chip; a VM's TPM is a virtual TPM whose contents live in a file — removing it discards the stored state, and re-adding creates a **brand-new empty vTPM with new keys**.

TPM re-added and Secure Boot disabled — Portal still failed, because the new vTPM's keys don't match the old registration. `dsregcmd /status` showed the smoking gun: AzureAdJoined YES, DomainJoined NO (normal — this VM is cloud-only, it was never domain-joined), **KeySignTest FAILED (device key)**. `dsregcmd /forcerecovery` re-registered the device with fresh keys, but re-enrollment then blocked on **error 8018000a "This device is already enrolled"** on every sign-in attempt. The stale device record was deleted from Intune (0 devices) — 8018000a persisted after a restart, so the stale enrollment was stuck on the device itself.

**The recovery.** A fallback local admin (LabAdmin) was created — the first attempts in a non-elevated shell failed with **System error 5 (Access is denied)**, which is the tell that the shell isn't elevated. Then: Settings > Accounts > Access work or school > work account > Disconnect (entering the local admin as the alternate account), then Connect and **"Join this device to Microsoft Entra ID"** — not "Next", which would only register the device instead of joining it. After the re-join, `dsregcmd /status` KeySignTest **PASSED**. Intune showed the device again under management name Testuser_Windows_12/4/2026_1:11 AM, last check-in 7:15 PM; a Sync at 7:26 PM reported policies 3 of 3 succeeded.

**The second surprise.** The compliance evaluation still said Compliant with Secure Boot off. The reason: the "Test_Win11 Compliance" policy only had **two** settings — Require a password to unlock mobile devices, and Trusted Platform Module — **no Secure Boot requirement was ever saved in it**. TPM was present, so it evaluated Compliant. The policy was edited to add Require Secure Boot and saved. (The ticket says not to change the policy — this was a correction, because the saved policy didn't contain the requirement the ticket itself describes.)

**The flip, both ways.** Flip to Noncompliant observed ~8:17 PM — the device page showed Device compliance status Total 2: Error 1, **Not Compliant: 1**. Secure Boot was turned back on in VM Settings > Options > Advanced, and the fix-back was confirmed at 8:19:05 PM in Company Portal: **"Can access company resources — This device meets BOSS Tech IT compliance and security policies."**

![dsregcmd — KeySignTest FAILED (device key), and the 8018000a "already enrolled" error](screenshots/image-80d62b40.png)

![Intune device page — Device compliance status: Error 1, Not Compliant 1](screenshots/image-cf3a4724.png)

![Company Portal — "Can access company resources" again, 8:19:05 PM](screenshots/image-da721ffa.png)

## Key learning

- **Report-only results live on the Report-only tab**, not the Conditional Access tab. The sign-in list's Conditional Access column counts enforced policies only, so it reads "Not Applied" when only Report-only policies evaluated.
- **The TPM is the device's identity, not just a compliance checkbox.** Remove it and the device can't sign in or check in at all — `dsregcmd` KeySignTest FAILED is the giveaway. A VM's TPM is software: remove and re-add it and you get brand-new keys that match nothing.
- **Read what the policy actually requires.** The ticket said Secure Boot + TPM; the saved compliance policy only had TPM. The device was "Compliant" with Secure Boot off because nobody had ever saved Secure Boot into the policy.
- **Compliance is a state, not a one-time stamp.** A device that was Compliant yesterday can be Noncompliant today if its hardware state changes — and Conditional Access can then block it.
- **AD is DNS.** If a name fails and the IP works, check which DNS server the client is actually using before anything else. A VM pointing at the NAT gateway instead of a DC can't find AD names.
- **Lockout and password policy only take effect from the domain root.** An OU-linked lockout GPO is ignored for domain accounts.
- **Know which DC holds the FSMO roles before one fails.** DC02 still authenticates users; what breaks is replication, new objects once RIDs run out, and lockout handling without the PDC.
- **A sync is not a sign-in** and won't appear in sign-in logs, and a reused browser session creates no new sign-in log entry — use a private window for a truly fresh sign-in. Intune policy changes also take minutes to evaluate; the backend is not instant.
- **System error 5 means the shell isn't elevated.** And in Settings, "Join this device to Microsoft Entra ID" joins it — "Next" only registers it.

## Screenshots

All screenshots for Tickets 1–8 are in `screenshots/` in this folder (54 files). The key proof shots are embedded above: the Ticket 1 modeling report, the Ticket 2 policy values, the Ticket 3 DNS findings and break test, the Ticket 4 FSMO output, the Ticket 5 replication summary, the Ticket 6 Report-only tab, the Ticket 7 exclusion and 5:20 PM verification, and the Ticket 8 KeySignTest failure, Noncompliant flip, and Compliant fix-back.

## Still to do

Tickets 9–10 (the "user can't reach the internet" checks in order, and the bring-it-together ticket: London user, M365 sign-in fails, device not compliant) plus the final 10-question test. Those will be posted separately once finished.
