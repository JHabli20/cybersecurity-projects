<p align="center">
  <img src="assets/banner.svg" alt="Cybersecurity Projects" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/SOC-Wazuh%20%7C%20Shuffle%20%7C%20Suricata-0EA5E9?style=flat-square" alt="SOC stack">
  <img src="https://img.shields.io/badge/MITRE_ATT%26CK-mapped_detections-DC2626?style=flat-square" alt="MITRE ATT&CK">
  <img src="https://img.shields.io/badge/network-Cisco_Packet_Tracer-1BA0D7?style=flat-square&logo=cisco&logoColor=white" alt="Cisco Packet Tracer">
  <img src="https://img.shields.io/badge/blockchain-Ethereum%20%7C%20IPFS-6366F1?style=flat-square&logo=ethereum&logoColor=white" alt="Ethereum and IPFS">
</p>

<p align="center">
  <a href="#soc-as-a-service">SOCaaS</a> ·
  <a href="#secure-hotel-network">Hotel network</a> ·
  <a href="#blockchain-medical-reports">Blockchain capstone</a>
</p>

Three projects from my computer science and cybersecurity studies, each built end to end: a managed SOC for a fictional law firm, a segmented hotel network, and a capstone on patient-controlled medical records. My current work is AI products and mobile apps. It is private, but you can see it on my [profile](https://github.com/JHabli20).

| Project | What it shows | Tools |
|---|---|---|
| [SOC-as-a-Service](#soc-as-a-service) | Monitoring, detection and triage for a fictional client | Wazuh, Shuffle SOAR, Sysmon, Suricata, OpenEDR |
| [Secure Hotel Network](#secure-hotel-network) | Segmentation, a DMZ, firewalls and VPN | Cisco Packet Tracer, Cisco ASA |
| [Blockchain medical reports](#blockchain-medical-reports) | Patient-controlled access to health records | Ethereum smart contracts, IPFS, React, Web3 |

## SOC-as-a-Service

A managed SOC designed and simulated for **Vanguard**, a fictional law firm of 50+ people with offices in Beirut and Saida. The firm handles confidential case files on a small budget, so the first phase covers 5 Windows workstations and one Domain Controller hosted on Google Cloud, with staff connecting over Tailscale VPN.

The design combines Zero Trust (continuous verification, least privilege, micro-segmentation) with defense in depth (endpoint, network, log correlation and SOAR layers), so no single failed control leaves the firm blind.

```mermaid
flowchart LR
  EP["5 Windows endpoints<br/>Sysmon + OpenEDR + Wazuh agent"] --> WM
  DC["Domain Controller<br/>Security events + Sysmon"] --> WM
  IDS["Suricata IDS<br/>VPN and LAN sensor"] --> WM
  WM["Wazuh manager<br/>correlation, MITRE-mapped rules"] -- webhook --> SH["Shuffle SOAR<br/>playbooks"]
  SH --> ENR["Enrichment<br/>VirusTotal, AbuseIPDB"]
  SH --> DIS["Discord<br/>analyst notifications"]

  classDef src fill:#DBEAFE,stroke:#3B82F6,color:#0B1220
  classDef core fill:#DCFCE7,stroke:#22C55E,color:#0B1220
  classDef out fill:#FEF3C7,stroke:#D97706,color:#0B1220
  class EP,DC,IDS src
  class WM,SH core
  class ENR,DIS out
```

**Detection content.** Custom Wazuh rules, each mapped to a MITRE ATT&CK technique and tested against simulated events such as brute-force logins, privilege escalation and ransomware precursors.

| Rule | Detects | Technique |
|---|---|---|
| 100010 | Repeated failed RDP logons (brute force) | T1078 Valid Accounts |
| 100015 | Changes to Domain Admins membership | T1098 Account Manipulation |
| 100014 | Group Policy modification | T1484.001 Domain Policy Modification |
| 100100 | A process accessing `lsass.exe` | T1003.001 LSASS Memory |
| 100104 | Shadow copy deletion (`vssadmin`, `wmic`) | T1490 Inhibit System Recovery |

The detection sheet lists nine rules in total, including encoded PowerShell (`-enc`, `-nop`) and `rclone` execution.

**Triage and automation.** Each rule has a Level 1 triage playbook with investigation steps, escalation criteria and closure conditions. Five Shuffle SOAR workflows then enrich the alerts: they look up source IPs in AbuseIPDB, hashes in VirusTotal, decode encoded PowerShell and pull out indicators, check GPO changes against an admin list, and send the result to Discord. Automated containment was not part of this phase. The write-up lists it, along with covering all 50+ workstations and Microsoft 365, as next steps.

<p align="center">
  <img src="SOCaaS/5%20-%20SOAR%20Automation/SOAR_Flowchart%20Images/Playbook%20for%20LSASS%20Access.png" width="80%" alt="Shuffle workflow for LSASS access: parse the alert, look up the process hash in VirusTotal, then escalate or close">
  <br><sub>The LSASS workflow in Shuffle: parse the alert, look up the hash in VirusTotal, escalate or close.</sub>
</p>

<details>
<summary>Everything in the SOCaaS folder</summary>

| Folder | Contents |
|---|---|
| `1 - Security Aligned Topology Design` | Customer profile, customer topology diagram, security model justification |
| `2 - SOCaaS Design Package` | The full SOCaaS design |
| `3 - Environment Simulation` | Environment simulation report |
| `4 - Detection Content and Triage Playbooks` | Detection rules sheet, triage playbooks and their diagrams |
| `5 - SOAR Automation` | Workflow description, flowchart images, exported Shuffle playbooks |
| `6 - Final Presentation` | Slides and a 17-page summary |

</details>

## Secure Hotel Network

A three-floor hotel network built in Cisco Packet Tracer, with the departments segmented and the public-facing servers kept in a DMZ behind layered firewalls.

<p align="center">
  <img src="Secure%20Hotel%20Network%20Packet%20Tracer/network-overview.webp" width="100%" alt="Packet Tracer topology: two inside floors, a DMZ floor and an outside network, joined by routers and ASA firewalls">
  <br><sub>Passwords written on the original lab diagram are blacked out here.</sub>
</p>

- Department VLANs for Sales, HR, Admin, the admin room, the store and reception, each on its own subnet.
- A DMZ floor with web, DHCP and DNS servers on their own VLAN.
- Cisco ASA 5506-X firewalls on the inside floors, with routers between floors and out to the internet.
- VPN tunnels for traffic between floors.
- A central logging host for monitoring and auditing.

The Packet Tracer file is in [`Secure Hotel Network Packet Tracer`](./Secure%20Hotel%20Network%20Packet%20Tracer).

## Blockchain medical reports

A capstone project on a long-standing problem in electronic health records: data split across hospitals, frequent breaches and poor interoperability. The full write-up is the Word report in this repository.

- **Decentralised storage.** Ethereum smart contracts with encrypted storage on IPFS, so reports are tamper-evident.
- **Patient control.** Patients grant and revoke access for hospitals, pharmacies and labs through blockchain-based consent.
- **Interoperability.** HL7/FHIR-style schemas and APIs connect hospital, pharmacy and lab systems.
- **Security by design.** Audit logs, consent management and immutable records, designed to support HIPAA and GDPR requirements. It is a research prototype, not a certified system.
- **Stack.** React dashboards, Web3.js and Ethers.js for blockchain access, Firebase or MongoDB for authentication, and IPFS for distributed storage.

<p align="center">
  <sub>Built by <a href="https://www.linkedin.com/in/jad-habli/">Jad Habli</a> · <a href="https://github.com/JHabli20">More work</a></sub>
</p>
