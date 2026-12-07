# GPO / CA / Networking Practice Pack — Ticket 9

## Ticket 9 — "User can't reach the internet" — run the checks in order

**Scenario:** A user on the Win11 VM says the internet is down. Nobody else is complaining.

Do not start with a reboot. Run the checks in this order, and write down the result of each one before moving to the next. The order is the skill.

1. **`ipconfig /all`** — Is there an IP address at all? Is it 192.168.243.x (the NAT range)? What is the Default Gateway? What DNS server is listed? If there is no IP, or a 169.254.x address, the problem is DHCP / the adapter — not the internet.
2. **`ping 192.168.243.2`** — the gateway. If this fails, the VM can't even reach its own gateway.
3. **`ping 8.8.8.8`** — an internet IP, by number, no DNS involved. If the gateway ping worked and this fails, the problem is past the gateway. If this works, the internet is up and the problem is DNS.
4. **`nslookup microsoft.com`** — DNS by name. If step 3 worked and this fails, DNS is the problem.
5. **`tracert 8.8.8.8`** — only if step 3 failed. Where does the trace stop? First hop should be the gateway.

## What I did

- Changed the Win11 VM's Preferred DNS to `192.0.2.1` (TEST-NET — an address that goes nowhere). The Alternate stayed `192.168.243.11`.
- Ran the checks: gateway ping passed, `8.8.8.8` ping passed, `nslookup` failed first — "DNS request timed out. Server: Unknown." The internet was up; name lookup was broken.
- Restored DNS to the DCs (`192.168.243.10` preferred, `192.168.243.11` alternate) and re-ran. `nslookup` failed again — because both DCs were down at that moment (DC01 didn't even answer ping). Once the DCs were back up, `nslookup` resolved microsoft.com to `150.171.110.212` via DC01.
- Note: `nslookup` only asks the **first** DNS server in the list — it doesn't fall back to the second. That's why it timed out with `.11` listed second.

## Proof screenshots

- `ticket9-broken-dns-nslookup-fails.png` — DNS set to 192.0.2.1; gateway and 8.8.8.8 pass, nslookup fails
- `ticket9-fixed-dns-nslookup-resolves.png` — DNS back on the DCs; nslookup resolves microsoft.com

## What this teaches

"Internet is down" is never one problem. IP, gateway, internet-by-number, DNS-by-name, then trace — in that order — tells you *where* it broke, instead of guessing. And the fix can be right while the server is still down — check the server before doubting the fix.

Lab: Windows Server 2025 AD lab (DC01 192.168.243.10, DC02 192.168.243.11), Win11 VM 192.168.243.128, VMnet8 NAT, domain server2025boss.local.
