# SQ10: The Scaling of Mt. Ransummit

Dec 24, 2026

## Scenario

SQ10 is the finale side quest of TryHackMe’s Advent of Cyber chain, rated **Insane**, and it only unlocks after clearing at least 6 of the 9 earlier side quests, SQ9 among them. The frame: Summit Capital Partners quietly bought out the trustees who controlled the Creek Wallet, Cypher Creek’s shared ledger, and now siphons the town’s money uphill every night. Getting it back runs through eight hosts, starting at a public-facing web server and ending at a vault door locked behind a key split five ways among “the Frosty Five.”

**Scope:** the network reachable over the TryHackMe VPN. The VPN gateway itself is out of scope.

**Flags:** 13 in total across the full climb; this write-up covers the 8 I reached. Per TryHackMe’s write-up policy, flag values are redacted below — the focus is the path, the techniques and the commands, not the answer strings.

**Worth repeating:** nothing in the room needs guessing or brute-forcing the platform itself. If you find yourself spraying passwords at random, you’ve wandered off the mountain.

## Solve Path Overview

| # | Host | Core technique | Outcome |
| --- | --- | --- | --- |
| 1 | stream-web | IIS remote code execution | Initial foothold |
| 2 | stream-broker | Unauthenticated API / message-queue disclosure | Leaked SSH key |
| 3 | creek-gw | systemd timer + group-writable script | Linux root |
| 4 | creek-fs | Kerberoasting + RBCD / S4U | Administrator over CIFS |
| 5 | DC-CREEK | Backup Operators abuse → DCSync | krbtgt hash |
| 6 | DC-CYPHER | Golden Ticket + cross-domain trust (Extra SIDs) | Access into parent domain |
| 7 | SUMMIT-DC | AD CS misissuance + PKINIT | DCSync in parent domain |
| 8 | Summit Wallet | Shamir Secret Sharing reconstruction (GF(256)) | Vault key, final flag |

## Stage 1 — stream-web: the stream’s public face

The entry point is an internet-facing IIS web server hosting the Cypher Creek Stream site, vulnerable to an IIS remote-code-execution bug that lets an unauthenticated attacker get the application pool identity to execute commands.

Once code execution lands, the first flag sits in the web app’s data directory under `App_Data`. The real lesson isn’t the exploit itself so much as what it hands you next: IIS application-pool identities, and how much of the filesystem they can touch, matter once you’re pivoting from this box.

## Stage 2 — stream-broker: the midnight sweep

The second host runs a small API on a non-standard port, fronting a message queue. A handful of endpoints let anyone peek into queue contents with no authentication at all — textbook broken access control:

```
GET /api/peek?queue=broker.identity
GET /api/peek?queue=gw.provision
```

Reading through the queues turns up credentials for a service account, including an SSH private key — the pivot into the next machine. An internal API that was never meant to be internet-reachable is still internet-reachable the moment it’s bound to the wrong interface; authorization has to live at the endpoint, not in an assumption about network position.

## Stage 3 — creek-gw: where the stream leaves town

SSH in as the service account from Stage 2, then look at what runs on a timer. `systemd` timers are a recurring privilege-escalation vector because people harden the services they call but forget the timer units and the scripts those units invoke:

```bash
cat /etc/systemd/system/*.timer
ls -la /opt/databus/bin/
```

A timer here fires a script under `/opt/databus/bin/` that’s group-writable by a group the service account belongs to, while the timer itself runs with elevated privilege. Dropping a payload into that script and letting the timer (or a manual trigger) run it gets root. Insecure file permissions on anything invoked by a higher-privileged scheduled task are enough on their own — no exotic technique required.

## Stage 4 — creek-fs: the town’s records

The first proper Active Directory box, layering two classic attacks.

**Kerberoasting** — any account with a Service Principal Name (SPN) can have its Kerberos service ticket requested and cracked offline:

```bash
GetUserSPNs.py creek.local/svc-databus -request -outputfile hashes.txt
hashcat -m 13100 hashes.txt rockyou.txt
```

**Resource-Based Constrained Delegation (RBCD)** — the compromised service account holds write access over a computer account’s delegation attribute, which is enough to configure delegation in the attacker’s favor and impersonate a privileged principal via S4U2Self/S4U2Proxy:

```bash
rbcd.py -delegate-from svc-databus -delegate-to 'CREEK-FS$' -action write 'creek.local/svc-databus'
getST.py -spn cifs/creek-fs.creek.local -impersonate Administrator creek.local/'CREEK-FS$'
```

The forged service ticket gets Administrator-equivalent access to the CIFS share. Two separate misconfigurations — a crackable service account and a writable delegation attribute — chain into full compromise of the box.

## Stage 5 — DC-CREEK: the town’s keeper

DC-CREEK is a domain controller, and the way in is Windows’ **Backup Operators** group. Membership carries backup/restore privileges routinely used to read raw registry hives, bypassing normal file ACLs:

| Hive | What it holds |
| --- | --- |
| SAM | Local accounts and password hashes |
| SECURITY | LSA secrets |
| SYSTEM | Boot key needed to decrypt the above |

With all three hives in hand, `secretsdump.py` extracts local credential material. The bigger prize on a DC, though, is **DCSync**: abusing replication rights to impersonate a domain controller and pull credential data straight out of Active Directory’s replication protocol — including the `krbtgt` hash, the master key for forging Kerberos tickets domain-wide.

## Stage 6 — DC-CYPHER: the town’s crown

With `krbtgt`’s hash, a **Golden Ticket** can be forged — a self-signed TGT that asserts any identity and group membership in the domain, since it’s authenticated with the same key the domain controller trusts.

Cypher Creek isn’t a single domain, though — DC-CYPHER sits across a parent/child trust from DC-CREEK. Golden Tickets forged in a child domain can carry **Extra SIDs**, claiming membership in a parent-domain group such as Enterprise Admins. Where the trust has no SID-filtering protection, that lets a child-domain compromise climb straight into the parent:

```bash
ticketer.py -nthash <krbtgt_hash> -domain-sid <child_sid> -domain creek.local \
  -extra-sid <parent_enterprise_admins_sid> Administrator
```

This is the step that turns “I own one domain” into “I own the forest.”

## Stage 7 — SUMMIT-DC: Andy Tibet’s office

SUMMIT-DC is the parent-domain controller and runs **Active Directory Certificate Services (AD CS)**, which lets certificates stand in for passwords during authentication via Kerberos **PKINIT** — a well-known escalation surface when templates are misconfigured.

Enumerating the Certificate Authority and its templates with **Certipy** turns up a template that lets a lower-privileged account request a certificate usable for authenticating as something more privileged — issued here to the `SUMMIT-DC$` machine account itself. Requesting that certificate and using it for PKINIT authentication yields a TGT for the machine account, and from there, replication rights against the parent domain: a second DCSync, this time at the top of the forest.

## Stage 8 — Summit Wallet: the vault door

The final stage isn’t another box to root — it’s cryptographic reconstruction. The Frosty Five each hold one share of a secret split with **Shamir Secret Sharing**, threshold 3-of-5: any three shares reconstruct the original key, fewer than three reveal nothing.

Three of those shares sit recoverable across three of the already-compromised hosts. Reconstruction happens over a finite field, **GF(256)**, using polynomial (Lagrange) interpolation to recover the secret from the gathered points. Rebuilding the key unlocks the Summit Wallet’s vault — the room’s final objective.

## Tools Used

| Tool | Purpose |
| --- | --- |
| Nmap | Network / service enumeration |
| curl | HTTP / API enumeration |
| GetUserSPNs.py (Impacket) | Kerberoasting |
| Hashcat | Offline hash cracking |
| rbcd.py | Configuring / abusing RBCD |
| getST.py (Impacket) | S4U2Self / S4U2Proxy ticket requests |
| secretsdump.py (Impacket) | Credential extraction from hives / NTDS |
| ticketer.py (Impacket) | Kerberos ticket forgery (Golden Ticket) |
| Certipy | AD CS enumeration and abuse |
| A small Shamir reconstruction script | Rebuilding the final secret over GF(256) |

## Takeaways

- **Multi-stage beats single zero-day.** Nothing here was one dramatic exploit — it’s eight ordinary weaknesses (a web RCE, an open API, a bad file permission, a crackable SPN, a writable delegation attribute, an over-privileged group, a trust misconfiguration, a certificate template) chained in sequence.
- **“Soft” privileged groups are DA-adjacent.** Anything that can read SAM / SECURITY / SYSTEM should be treated as a path to full compromise, not a convenience group.
- **Replication rights are the real crown jewels.** DCSync-capable permissions, not just group membership, are what should be audited and alerted on.
- **Trusts propagate compromise.** A Golden Ticket with an Extra SID turns a child-domain breach into a forest-wide one wherever SID filtering isn’t enforced.
- **AD CS stays one of the highest-value, least-audited parts of AD.** A certificate template that lets a low-privileged principal authenticate as something else is a direct line to domain dominance.
- **Not every final step is a shell.** Shamir Secret Sharing was a nice reminder that threshold cryptography shows up in CTFs too — “enough shares, not all of them” is the whole point of the scheme.

Overall a genuinely well-built *Insane* room: nothing pixel-hunted, every step justified by what the previous one handed over, and a narrative that actually pays off mechanically — the Frosty Five really do map onto a threshold cryptosystem.
