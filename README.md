# Security Projects

Hands-on lab and capstone projects from my cybersecurity and computer science studies. My current professional work (AI products and mobile apps) is private; see my [profile](https://github.com/JHabli20) and [apps-showcase](https://github.com/JHabli20/apps-showcase) for that.

| Project | What it shows | Tools |
|---|---|---|
| [SOCaaS (SOC-as-a-Service)](./SOCaaS) | A simulated managed SOC: monitoring, detection and incident response for a fictional client | Wazuh, Shuffle SOAR, Sysmon, Suricata, OpenEDR |
| [Secure Hotel Network](./Secure%20Hotel%20Network%20Packet%20Tracer) | A segmented hotel network with a DMZ, firewalls and VPN | Cisco Packet Tracer, Cisco ASA |
| Blockchain-Enabled Medical Report Management | A capstone research and development project for sharing medical reports with patient-controlled access | Ethereum smart contracts, IPFS, React, Web3 |

## 1. SOCaaS (SOC-as-a-Service)

A simulated SOC-as-a-Service environment that practises real-world monitoring and incident response.

- Designed a fictional client infrastructure: Windows endpoints, Active Directory, VPN and a SIEM
- Built custom detection rules mapped to MITRE ATT&CK
- Automated response playbooks for phishing, malware triage and IP reputation lookups
- Deliverables: topology diagrams, customer profile, SOC workflow documents and incident reports

Tools: Wazuh, Shuffle SOAR, Sysmon, Suricata, OpenEDR.

## 2. Secure Hotel Network (Packet Tracer)

A secure hotel network architecture simulated in Cisco Packet Tracer.

- Department VLANs (Reception, HR, Sales, Admin, Store)
- A DMZ with web, DHCP and DNS servers
- Cisco ASA firewalls for layered security
- VPN tunnels for secure inter-floor communication
- Centralised logging for monitoring and auditing

## 3. Blockchain-Enabled Medical Report Management

A capstone research and development project that uses blockchain to address long-standing problems in electronic health records: fragmented data silos, breaches and poor interoperability. The write-up is in the Word report in this repository.

- Decentralised design: Ethereum smart contracts with encrypted storage on IPFS for tamper-evident medical reports
- Patient control: patients grant and revoke access for hospitals, pharmacies and labs through blockchain-based consent
- Interoperability: HL7/FHIR-style schemas and APIs to connect hospital, pharmacy and lab systems
- Security by design: audit logs, consent management and immutable records, designed to support HIPAA and GDPR requirements (this is a research prototype, not a certified system)
- Stack: React dashboards, Web3.js and Ethers.js for blockchain access, Firebase or MongoDB for authentication, IPFS for distributed storage

## About

These projects show my practical skills in SOC operations, blue team defence and secure network design. Contact: [LinkedIn](https://www.linkedin.com/in/jad-habli/)
