# Koyo Keiter (CyberKoyo)

CS student at **Stony Brook University** (B.S. Computer Science, cybersecurity specialization) in New York. CompTIA Security+ (June 2026). Former cybersecurity research intern at the **Air Force Research Laboratory**.

I build detection, threat-intelligence, and AI-agent security tools, and I'm working toward penetration testing and red teaming (HackTheBox CPTS path).

[LinkedIn](https://www.linkedin.com/in/koyo-keiter-20962b37a/) · koyo.keiter@gmail.com

---

## Featured projects

| Project | What it is | Highlights |
|---|---|---|
| [**Cloud_Security**](https://github.com/CyberKoyo/Cloud_Security) | AWS auto-remediation: CloudTrail → EventBridge → Lambda fixes risky changes in seconds, all in Terraform, with GuardDuty alerts enriched by IOC-Inquest and detections in Wazuh. | Fixed 29 of 30 simulated attacks (3.6–7.3 s median); Security Hub CIS score 58% → 78%; the missed case is documented. |
| [**IOC-Inquest**](https://github.com/CyberKoyo/IOC-Inquest) | Async Python CLI that checks hashes, IPs, domains, and URLs across 11 OSINT sources, with offline static analysis (PE, YARA, Office/PDF). | 960+ tests, CI on Python 3.10 and 3.12; reports in JSON, PDF, CSV, Markdown, MISP, and STIX. |
| [**SIEM-Simulation**](https://github.com/CyberKoyo/SIEM-Simulation) | Wazuh SOC lab on Proxmox with pfSense segmentation, a Windows domain, Sysmon, and Kali attacks mapped to MITRE ATT&CK. | Detected T1110, T1059.001, T1547.001; wrote a custom rule for an encoded-PowerShell gap. |

## Research experience

### Cybersecurity Research Intern, Air Force Research Laboratory (July–August 2026)

**[SmartMCPwall](https://github.com/CyberKoyo/SmartMCPwall)** is a session-level firewall for AI agent tool calls (Model Context Protocol). I implemented the ChainWatch paper with a Hidden Markov Model and 5 sequential rules.

- Caught 74 of 76 successful AgentDojo attacks (97.4%) at a 10.5% false-positive rate, with 3.9 ms median latency per call.
- The README documents what didn't hold up, including rule R2's false-positive rate and rule R5, which no benchmark could test.

## Also here

- [**Malware-Analysis**](https://github.com/CyberKoyo/Malware-Analysis): static and dynamic analysis of a MalwareBazaar sample in an isolated REMnux/FLARE-VM lab.
- [**Home-Network-Security-Audit**](https://github.com/CyberKoyo/Home-Network-Security-Audit): audit and hardening of a home network.
- **Pentest writeups:** HackTheBox and TryHackMe machines with Nmap scans, exploits, and reports. (Available on request.)

## Skills

**Languages:** Python, C++, PowerShell, SQL, Bash
**Security:** detection engineering, SIEM (Wazuh), threat intelligence, OSINT automation, MITRE ATT&CK, malware analysis, AI/LLM agent security
**Cloud and systems:** AWS, Terraform, Linux, Docker, Active Directory, pfSense, Proxmox

*Currently: working through CPTS prep and building out offensive-security writeups.*# Koyo Keiter (CyberKoyo)

CS student at **Stony Brook University** (B.S. Computer Science, cybersecurity specialization) in New York. CompTIA Security+ (June 2026). Former cybersecurity research intern at the **Air Force Research Laboratory**.

I build detection, threat-intelligence, and AI-agent security tools, and I'm working toward penetration testing and red teaming (HackTheBox CPTS path).

[LinkedIn](https://www.linkedin.com/in/koyo-keiter-20962b37a/) · koyo.keiter@gmail.com

---

## Featured projects

| Project | What it is | Highlights |
|---|---|---|
| [**Cloud_Security**](https://github.com/CyberKoyo/Cloud_Security) | AWS auto-remediation: CloudTrail → EventBridge → Lambda fixes risky changes in seconds, all in Terraform, with GuardDuty alerts enriched by IOC-Inquest and detections in Wazuh. | Fixed 29 of 30 simulated attacks (3.6–7.3 s median); Security Hub CIS score 58% → 78%; the missed case is documented. |
| [**IOC-Inquest**](https://github.com/CyberKoyo/IOC-Inquest) | Async Python CLI that checks hashes, IPs, domains, and URLs across 11 OSINT sources, with offline static analysis (PE, YARA, Office/PDF). | 960+ tests, CI on Python 3.10 and 3.12; reports in JSON, PDF, CSV, Markdown, MISP, and STIX. |
| [**SIEM-Simulation**](https://github.com/CyberKoyo/SIEM-Simulation) | Wazuh SOC lab on Proxmox with pfSense segmentation, a Windows domain, Sysmon, and Kali attacks mapped to MITRE ATT&CK. | Detected T1110, T1059.001, T1547.001; wrote a custom rule for an encoded-PowerShell gap. |

Research experience
Cybersecurity Research Intern, Air Force Research Laboratory (July–August 2026)

SmartMCPwall is a session-level firewall for AI agent tool calls (Model Context Protocol). I implemented the ChainWatch paper with a Hidden Markov Model and 5 sequential rules.

Caught 74 of 76 successful AgentDojo attacks (97.4%) at a 10.5% false-positive rate, with 3.9 ms median latency per call.
The README documents what didn't hold up, including rule R2's false-positive rate and rule R5, which no benchmark could test.

## Also here

- [**Malware-Analysis**](https://github.com/CyberKoyo/Malware-Analysis): static and dynamic analysis of a MalwareBazaar sample in an isolated REMnux/FLARE-VM lab.
- [**Home-Network-Security-Audit**](https://github.com/CyberKoyo/Home-Network-Security-Audit): audit and hardening of a home network.
- **Pentest writeups:** HackTheBox and TryHackMe machines with Nmap scans, exploits, and reports. (Available on request.)

## Skills

**Languages:** Python, C++, PowerShell, SQL, Bash
**Security:** detection engineering, SIEM (Wazuh), threat intelligence, OSINT automation, MITRE ATT&CK, malware analysis, AI/LLM agent security
**Cloud and systems:** AWS, Terraform, Linux, Docker, Active Directory, pfSense, Proxmox

*Currently: working through CPTS prep and building out offensive-security writeups.*
