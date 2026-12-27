# DDoS - Distributed Denial of Service

## Quick Links

**Jump to a section on this page:**

- [1. What Is It?](#1-what-is-it)
- [2. How It Works: The Botnet](#2-how-it-works-the-botnet)
- [3. Attack Categories](#3-attack-categories)
- [4. Motives](#4-motives)

**Related:**

---

## 1. What Is It?

**Distributed Denial of Service (DDoS)** - overwhelming a target server, service, or network with traffic to disrupt normal access. Like a crowd deliberately blocking a shop doorway so real customers can't get in.

## 2. How It Works: The Botnet

```mermaid
flowchart LR
    A["Attacker"] --> C2["C2 Server"]
    C2 --> B1["Bot 1 (IoT / PC)"]
    C2 --> B2["Bot 2 (IoT / PC)"]
    C2 --> B3["Bot N (Hijacked Device)"]
    B1 --> T["Target Server / Service"]
    B2 --> T
    B3 --> T
```

Unlike a single-source DoS attack, DDoS uses an army of hijacked devices spread across the globe:

- **Botnet** - the network of hijacked devices (computers, phones, IoT devices, smart TVs)
- **Bots/zombies** - individual compromised devices within the botnet
- **C2 (Command & Control)** - the attacker's server orchestrating the botnet

Because traffic originates from thousands of legitimate-looking IPs, separating attack traffic from real users is hard.

## 3. Attack Categories

| Category | Target | Mechanism | Examples |
|---|---|---|---|
| **Volumetric** | Network bandwidth | Floods the pipeline with spoofed traffic to saturate bandwidth | UDP flood, ICMP flood, DNS amplification |
| **Protocol** | Firewall / load balancer / server resources | Exploits protocol weaknesses to exhaust processing capacity | SYN flood, Ping of Death, Smurf attack |
| **Application layer** | Web server / app | Mimics legitimate requests, targeting specific functions (search, login) | HTTP flood, Slowloris, large payload requests |

## 4. Motives

Rarely involves direct data theft - usually deployed for:

1. **Extortion** - pay a ransom or stay offline
2. **Hacktivism** - digital protest against a company, political figure, or government
3. **Competitive sabotage** - take a rival offline during peak traffic (e.g. Black Friday) to divert customers
4. **Cyber warfare** - nation-state disruption of infrastructure or financial/communication systems
5. **Smokescreen** - distract the security team while attackers quietly exfiltrate data through a separate vulnerability
