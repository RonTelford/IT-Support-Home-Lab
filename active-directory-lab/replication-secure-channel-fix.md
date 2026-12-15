# AD Replication Failure — Broken Secure Channel Between DC01 and DC02

**Date:** December 14, 2026
**Lab:** Two Windows Server 2025 domain controllers (DC01, DC02), domain `server2025boss.local`

## What broke

Replication between my two domain controllers stopped completely, and DC02 refused logon with *"a device attached to the system is not functioning."*

`repadmin /replsummary` showed the full picture:

- **Largest delta: 7 days** — no successful replication in a week
- **5/5 fails, 100%, error (5) Access is denied** in both directions
- **Error 1326** (logon failure) retrieving replication info from DC02

![Broken state: 7-day delta, 100% Access Denied](screenshots/01-replsummary-broken-7day-access-denied.png)

## How I read it

The DCs could reach each other — this wasn't DNS or network. Error 1326 plus Access Denied plus DC02 rejecting logon pointed at the **machine account trust / secure channel** between the DCs: they no longer trusted each other's credentials.

After the trust recovered, a second `repadmin /replsummary` showed partial healing:

- DC01 as source: **0/5 fails**, delta ~5 minutes
- DC02 as destination: **0/5 fails**
- DC02 as source: **1/5 fails**, Access Denied, delta still 7 days
- DC01 as destination: **1/5 fails**

Four of five partitions were flowing. One partition DC02 → DC01 was still stuck.

![Partial recovery: one partition still failing](screenshots/02-replsummary-partial-recovery-1-of-5.png)

## Isolating the stuck partition

`repadmin /showrepl DC01` named it:

- Domain partition — successful 20:10
- Configuration — successful 20:10
- **Schema — Access Denied, last attempt 19:50, last success December 7**
- DomainDnsZones — successful 20:05
- ForestDnsZones — successful 20:05

The key detail: Schema's last attempt (19:50) was **before** the trust healed. Everything that retried after ~20:05 succeeded. Schema replication only triggers on schema changes or long intervals, so it simply hadn't retried yet — stale, not broken.

![showrepl isolating the Schema partition](screenshots/03-showrepl-schema-partition-isolated.png)

## The fix

Force the Schema partition to replicate:

```
repadmin /replicate DC01 DC02 "CN=Schema,CN=Configuration,DC=server2025boss,DC=local"
```

Result: *"Sync from DC02 to DC01 completed successfully."*

## Verification

Final `repadmin /replsummary` at 20:14:

- Source DC01: **0/5 fails**, delta 9m32s
- Source DC02: **0/5 fails**, delta 9m14s
- Destination DC01: **0/5 fails**, delta 9m28s
- Destination DC02: **0/5 fails**, delta 9m47s

![Forced Schema sync and clean 0/5 summary](screenshots/04-forced-schema-sync-clean-0-of-5.png)

## Verification with dcdiag

One tool saying "fixed" is a claim. I verified with a second tool: `dcdiag /test:dns` on DC01.

- **Connectivity: passed**
- **DNS: passed**
- Partition tests ran on all five partitions — ForestDnsZones, DomainDnsZones, Schema, Configuration, and the domain — with no failures
- Enterprise DNS test on `server2025boss.local`: **passed**

![dcdiag /test:dns running on DC01](screenshots/05-dcdiag-dns-test-running.png)

![dcdiag complete: all tests passed](screenshots/06-dcdiag-dns-all-passed.png)

Fix it, then prove it with a second tool. repadmin said replication healed; dcdiag independently confirmed DNS and partitions. Two tools agreeing is proof.

## Key learning

Read the delta and the error before touching anything. A 7-day delta with 100% Access Denied and error 1326 is a trust problem, not a network problem. And when most partitions heal but one doesn't, check the **last attempt time** before assuming it's still broken — a partition that hasn't retried since the fix may only need a forced replication, not another repair.
