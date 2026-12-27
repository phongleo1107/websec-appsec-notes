# MITRE ATT&CK & Shield

## Quick Links

**Jump to a section on this page:**

- [1. WHAT IS IT?](#1-what-is-it)
- [2. Key Terms](#2-key-terms)
- [3. The 14 ATT&CK Tactics (in order)](#3-the-14-attck-tactics-in-order)
- [4. MITRE Shield (Defense)](#4-mitre-shield-defense)
- [5. PRE-ATT&CK (Recon + Weaponize)](#5-pre-attck-recon--weaponize)
- [6. Network Scanning (Reconnaissance in Practice)](#6-network-scanning-reconnaissance-in-practice)
- [7. Scapy Basics (Python Implementation)](#7-scapy-basics-python-implementation)
- [8. Key Takeaways](#8-key-takeaways)

**Related:**

---

## 1. WHAT IS IT?

**ATT&CK** = attacker's playbook - goals, methods, and real-world implementations across the attack lifecycle.

**Shield** = defender's mirror - active-defense tactics using the same structure.

## 2. Key Terms

| Term | Definition | Example |
|---|---|---|
| **Tactic** | Attacker's goal at a given stage | Credential Access, Lateral Movement |
| **Technique** | How the goal is achieved | Brute Force |
| **Sub-technique** | Specific variant of a technique | Password Guessing, Password Cracking |
| **Procedure** | Real-world implementation observed in the wild | Specific malware/tool |

## 3. The 14 ATT&CK Tactics (in order)

| Tactic | Description |
|---|---|
| **Reconnaissance** | Gather information about the target |
| **Resource Development** | Prepare tools/infrastructure for the attack |
| **Initial Access** | Enter the target environment |
| **Execution** | Run malicious code |
| **Persistence** | Maintain long-term access |
| **Privilege Escalation** | Gain higher permissions |
| **Defense Evasion** | Avoid security detection |
| **Credential Access** | Steal credentials |
| **Discovery** | Explore the environment |
| **Lateral Movement** | Move between systems |
| **Collection** | Gather target data |
| **Command & Control** | Communicate with compromised systems |
| **Exfiltration** | Steal data from the environment |
| **Impact** | Disrupt, damage, or manipulate systems |

Only **Reconnaissance** and **Resource Development** happen *before* compromise; the other 12 all assume the attacker already has a foothold.

## 4. MITRE Shield (Defense)

Tactics: `Channel` | `Collect` | `Contain` | `Detect` | `Disrupt` | `Facilitate` | `Legitimize` | `Test`

Both frameworks share the same Tactic -> Technique -> Sub-technique structure - ATT&CK for offense, Shield for active defense.

## 5. PRE-ATT&CK (Recon + Weaponize)

Formerly a standalone matrix, now folded into Enterprise ATT&CK as its first two tactics. Maps to the Recon + Weaponize stages of the Lockheed Martin Cyber Kill Chain.

**Reconnaissance techniques:**

| Technique | Description |
|---|---|
| Active Scanning | Directly probe the target network |
| Victim Info Gathering | Hosts, identities, network, org structure |
| Phishing for Info | Harvesting intel only - no exploitation |
| Search Closed Sources | Paid/private databases |
| Search Open Technical DBs | DNS, WHOIS, certificate logs |
| Search Open Websites/Domains | Public sites, social media |
| Search Victim-Owned Sites | Target's own web presence |

**Resource Development:** acquire/compromise infrastructure, build or obtain malware/tools, establish/compromise accounts. **Happens attacker-side - little defender visibility, highly variable per attacker.**

## 6. Network Scanning (Reconnaissance in Practice)

Attackers map the target's architecture before striking: internet-facing servers, running services/versions, vulnerable software.

| Technique | What It Does |
|---|---|
| **Port Scanning** | Query ports for open/closed status (tool: Nmap) |
| **Banner Grabbing** | Read service banners to ID version -> check against CVEs (e.g. OpenSSH version) |
| **Vulnerability Scanning** | Send exploit packets to test if a service is vulnerable (e.g. EternalBlue -> SMB) |

ATT&CK sub-techniques under Active Scanning: **Scanning IP Blocks** (find live IPs/services across a range), **Vulnerability Scanning** (probe open ports for exploitable weaknesses).

## 7. Scapy Basics (Python Implementation)

```python
from scapy.all import *

packets = rdpcap("file.pcap")   # read capture file
p = packets[0]                  # first packet (0-indexed)
p.show()                        # display all layers + fields
```

Packet layers (outermost -> innermost): `Ethernet -> IP -> TCP/UDP -> Raw (payload)`.

```python
p[TCP].dport = 8080     # change destination port
p[IP].src               # access source IP

p = IP() / TCP()                        # stack layers with /
p = IP(dst="8.8.8.8") / UDP() / DNS()   # with fields set - unset fields get defaults
```

| Function | Purpose |
|---|---|
| `rdpcap("file.pcap")` | Read a packet capture file |
| `p.show()` | Display packet layers and fields |
| `p[TCP].dport` | Access a specific layer's field |
| `IP() / TCP()` | Build a layered packet |

## 8. Key Takeaways

- ATT&CK = attacker playbook, Shield = defender playbook - same Tactic -> Technique -> Sub-technique shape.
- Only Recon + Resource Development are pre-compromise; everything else assumes a foothold already exists.
- Scapy builds/reads packets by stacking protocol layers with `/`.
