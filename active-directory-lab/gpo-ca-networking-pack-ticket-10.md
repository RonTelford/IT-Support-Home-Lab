# GPO / CA / Networking Practice Pack — Ticket 10

## Ticket 10 — Bring it together: London user, M365 sign-in fails, device not compliant

**Scenario:** Grace Thomas (gthomas, UK-London Finance) can't sign in to Microsoft 365, and her device shows not compliant in Company Portal. Walk the whole flow — don't guess the fix.

The answer is the order:

1. **Check the AD account first.** Grace was locked out, so unlock the account before anything else — `Unlock-ADAccount gthomas` on a DC, or unlock it in AD Users and Computers. A locked-out account can't sign in no matter what else is fixed. Locked out is not the same as disabled: locked out means too many bad passwords tripped the lockout; disabled means someone switched the account off. And a non-compliant device never disables an AD account — those are separate systems.
2. **Check password and sync.** Did she change her password on-prem recently? This lab is cloud-only with no Entra Connect, so there is no sync to check here. In a hybrid environment like SSSF, check the sync status next.
3. **Check the device join.** Run `dsregcmd /status` on her device. A hybrid-joined device shows AzureAdJoined YES, DomainJoined YES, EnterpriseJoined NO. The Win11 lab VM shows YES / NO / NO — Entra-joined only, which is normal for this lab and not the problem. DeviceAuthStatus SUCCESS, TpmProtected YES — the Ticket 8 recovery held.
4. **Check compliance.** The compliance policy checks Secure Boot and TPM 2.0. Ticket 8 proved what happens when one breaks: removing the TPM destroyed the device's identity and flipped it non-compliant.
5. **Check Conditional Access.** Look at what the policy actually enforces. The Ticket 7 policy requires MFA, not a compliant device — so a non-compliant device gets an MFA challenge, not a block. Confirm it in the sign-in logs, on the Conditional Access tab.

## Proof screenshot

- `ticket10-dsregcmd-device-state.png` — `dsregcmd /status` Device State on the Win11 VM (AzureAdJoined YES, DomainJoined NO, EnterpriseJoined NO)

## What this teaches

When a user can't sign in and the device is also non-compliant, don't start at the device. AD account state first, then sync, then join, then compliance, then CA. The order is the troubleshooting.

Lab: Windows Server 2025 AD lab (DC01 192.168.243.10, DC02 192.168.243.11), Win11 VM 192.168.243.128, VMnet8 NAT, domain server2025boss.local.
