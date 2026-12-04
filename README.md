<img src="header.svg" alt="Rakshitha, security graduate" width="100%">

Computer science graduate in Chennai, looking for an entry-level security role. **SOC analyst** is the first goal, with **AI security** and **VAPT** as the areas I am growing into. I build small labs and tools, and I write up what the evidence actually shows.

**Portfolio site:** https://rakshi1709.github.io

---

## Inside the lab

```mermaid
flowchart LR
  K["Kali Linux<br/>192.168.205.133"] -- "Nmap scan" --> W["Windows 11 client<br/>192.168.205.136"]
  W -- "domain join" --- D["corp.local DC<br/>192.168.205.135"]
  W == "agent 002 sends events" ==> S["Wazuh SIEM<br/>192.168.205.132"]
```

| What I generated | Result in Wazuh |
|---|---|
| Failed logons (4625) | **Detected**, rule 60122 |
| Successful logons (4624) | **Visible**, used as the baseline |
| Nmap scan | **Wire only**: clear in Wireshark, no scan-specific Wazuh alert confirmed. This is the Version 2 plan |

---

## Investigations

**[SOC Home Lab](https://github.com/Rakshi1709/SOC-Home-Lab-Portfolio)**: Wazuh + Active Directory, failed and successful logon reports, Nmap/Wireshark network investigation.

**[APEX](https://github.com/Rakshi1709/APEX-api-security-framework)**: reads an OpenAPI spec and detects BOLA, sensitive path exposure and attack chains. Tested against VAmPI. Built during my C-DAC internship.

**[Adaptive cyber defense for industrial systems](https://github.com/Rakshi1709/adaptive-cyber-defense-industrial-cps)**: final-year project. Autoencoder anomaly detection with Dueling DDQN reinforcement learning.

**[IDSAI](https://github.com/Rakshi1709/idsai)**: intrusion detection model running as a live demo on Hugging Face Spaces.

---

## Coverage

| Area | Hands-on with |
|---|---|
| Log analysis and SIEM | Wazuh, Windows Security events 4624 / 4625 |
| Network | Nmap, Wireshark |
| Identity | Active Directory |
| VAPT | Kali Linux, Nmap, automated API testing, preparing for eJPT |
| Application security | OWASP API Top 10, BOLA, VAmPI |
| AI security | Autoencoder anomaly detection, reinforcement learning for defense, ML intrusion detection |

## How I work

- **Evidence first.** A finding gets a screenshot or log line, or it is labeled as not verified.
- **Triage against a baseline.** One failed logon is noise until I know what normal looks like.
- **Write for the next person.** Reports should make sense to someone who was not there.

---

[LinkedIn](https://www.linkedin.com/in/rakshitha-s-1a0034295) | [Email](mailto:rakshithas1709@gmail.com)
