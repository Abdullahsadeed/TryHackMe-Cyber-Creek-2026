<div align="center">

# 🏴‍☠️ TRYHACKME · CYBER CREEK

### ADVENT OF CYBER 2026 — SIDE QUEST

[![TryHackMe](https://img.shields.io/badge/Platform-TryHackMe-red?style=for-the-badge&logo=tryhackme&logoColor=white)](https://tryhackme.com/)
[![Event](https://img.shields.io/badge/Event-Advent%20of%20Cyber-111827?style=for-the-badge)](https://tryhackme.com/)
[![Focus](https://img.shields.io/badge/Track-Cyber%20Creek-6d28d9?style=for-the-badge)](#)
[![Progress](https://img.shields.io/badge/Progress-1%20Room%20Completed-16a34a?style=for-the-badge)](#challenge-index)

<br>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&pause=1200&color=38BDF8&center=true&vCenter=true&width=650&lines=Reconnaissance+%2F%2F+Enumeration;Exploit+%2F%2F+Escalate+%2F%2F+Understand;One+side+quest+at+a+time..." alt="Animated typing text" />

<br>

**A collection of hands-on write-ups for the Cyber Creek Side Quest.**

*Documenting the process, the discoveries, the exploitation paths, and the lessons learned.*

</div>

---

## `01` · About This Repository

This repository contains my write-ups for the **Cyber Creek Side Quest** from **TryHackMe Advent of Cyber 2026**.

It is separate from my main Advent of Cyber room write-ups and focuses only on the Side Quest challenges.

Each room gets its own directory with a detailed walkthrough, supporting screenshots, and scripts where applicable. The goal is to explain **why** each step works—not just paste commands and flags.

> [!NOTE]
> This repository is a work in progress. New room folders and write-ups will be added as I complete the challenges.

## `02` · Challenge Index

| Day | Room | Topics | Progress | Walkthrough |
|:--:|---|---|:--:|---|
| 01 | **The Unwinnable Game** | Recon · Web Exploitation · Command Injection · Privilege Escalation | 🟢 Complete | [Open write-up →](Day-01-The-Unwinnable-Game/README.md) |
| 02 | **Box Office** | Video Forensics · MP4 Analysis · ELF Reconstruction · BFS | 🟢 Complete | [Open write-up →](Day-02-Box-Office/README.md) |
| 03 | **Doctor's Orders** | OSINT · DICOM Forensics · Privilege Escalation | 🟢 Complete | [Open write-up →](Day-03-Doctors-Order/README.md) |
| 04 | **Hand-Me-Down** | Windows Forensics · Reverse Engineering · Privilege Escalation | 🟢 Complete | [Open write-up →](Day-04-Hand-Me-Down/README.md) |
| 05 | **Silent Night** | Memory Forensics · DLL Analysis · RSA Cryptanalysis · TLS Decryption · RC4 | 🟢 Complete | [Open write-up →](Day-05-Silent-Night/README.md) |
| 06 | **Matryoshka** | Boot2Root · Web Exploitation · SSTI · Service Enumeration · Container Investigation | 🟢 Complete | [Open write-up →](Day-06-Matryoshka/README.md) |
| 07 | **Peak 404: Summit Not Found** | Boot2Root · Web Recon · Authentication · Access Control · Multi-Path Progression | 🟢 Complete | [Open write-up →](Day-07-Peak-404-Summit-Not-Found/README.md) |
| 08 | **The Stream** | AI & Cloud · Prompt Injection · CI/CD · OIDC · Azure · AWS · Cloud Pivoting | 🟢 Complete | [Open write-up →](Day-08-The-Stream/README.md) |
| 09 | **Dashing Through the CAN-mas** | Boot2Root · PHP Deserialization · Privilege Escalation · WAF Bypass · Network Pivoting · Automotive Security · CAN Bus · UDS | 🟢 Complete | [Open write-up →](Day-09-Dashing-Through-The-CAN-mas/README.md) |
| 10 | **The Scaling of Mt. Ransummit** | Network Pivoting · IIS Exploitation · Active Directory · Kerberoasting · RBCD · DCSync · AD CS · Cloud & Cryptography | 🟢 Complete | [Open write-up →](Day-10-The-Scaling-of-Mt-Ransummit/README.md) |

<div align="center">

**More challenges will appear here as they are completed.**

</div>

## `03` · Attack Path Preview

The first room, **Boot 2 Root**, followed this high-level path:

```mermaid
flowchart TD
    A["🔎 Reconnaissance"] --> B["🌐 Web Enumeration"]
    B --> C["🔐 Client-side Secret Discovery"]
    C --> D["🎟️ Score Forgery"]
    D --> E["💻 Command Injection"]
    E --> F["👤 User Access"]
    F --> G["🔑 Credential Discovery"]
    G --> H["⬆️ Privilege Escalation"]
    H --> I["🏴 Root Access"]
    classDef startEnd fill:#172554,stroke:#38bdf8,color:#fff
    classDef step fill:#1e293b,stroke:#64748b,color:#fff
    class A,I startEnd
    class B,C,D,E,F,G,H step
```

## `04` · Repository Layout

```text
TryHackMe-Cyber-Creek-2026/
│
├── README.md
│
├── Day-01-Boot-2-Root/
│   └── README.md
│
├── Day-02-Box-Office/
│   └── README.md
│
├── Day-03-Doctors-Order/
│   └── README.md
│
├── Day-04-Hand-Me-Down/
│   └── README.md
│
├── Day-05-Silent-Night/
│   └── README.md
│
├── Day-06-Matryoshka/
│   └── README.md
│
└── Day-07-Peak-404-Summit-Not-Found/
│    └── README.md
│
└── Day-08-The-Stream/
│    └── README.md
│
│
└── Day-09-Dashing-Through-The-CAN-mas/
│   └── README.md
│
│
└── Day-10-The-Scaling-of-Mt-Ransummit/
    └── README.md
```


## `05` · What You'll Find in the Write-ups

Each walkthrough may include:

- **Reconnaissance** — discovering exposed services and the attack surface.
- **Enumeration** — investigating services, web applications, and system configuration.
- **Initial Access** — identifying and exploiting the entry point.
- **Privilege Escalation** — analyzing weaknesses that lead to higher privileges.
- **Evidence** — screenshots, command output, and relevant findings.
- **Lessons Learned** — understanding the vulnerability and its security implications.

## `06` · Disclaimer

These write-ups are for **educational purposes** and document activity carried out in authorized TryHackMe lab environments.

All testing should remain within the scope and rules of the relevant lab. Do not use these techniques against systems without explicit authorization.

---

<div align="center">

### `END OF TRANSMISSION`

**Learn · Enumerate · Exploit · Understand**

<br>

Made by **Abdullah Sadeed**

[GitHub Profile](https://github.com/Abdullahsadeed)

</div>
