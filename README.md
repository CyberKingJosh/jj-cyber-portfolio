# JJ Cyber Portfolio

![Status](https://img.shields.io/badge/status-active%20build-success)
![Cadence](https://img.shields.io/badge/cadence-weekend%20labs-blue)
![Author](https://img.shields.io/badge/author-CyberKingJosh-FF9900)
![Pathway](https://img.shields.io/badge/pathway-SOC%20Analyst-darkred)

My living cyber security portfolio. Each folder under `labs/` is a hands-on home-lab project I'm building across an 8-week weekend cadence (Fri-Sat-Sun) leading up to my **August 2026** graduation from Australian Catholic University's Bachelor of Information Technology, in Sydney.

Each lab has its own README, build notes, screenshots, and (where applicable) the configuration files / scripts that made it work.

---

## The 8-week build plan

| Week | Lab | Status | Folder |
|------|-----|--------|--------|
| 1 | **Wazuh SIEM home lab** — Ubuntu 22.04 VM in VirtualBox, Windows agent enrolled, real-time event ingestion | 🟡 In build (this weekend) | [`labs/wazuh-siem/`](labs/wazuh-siem/) |
| 2 | **Splunk Free + Wazuh forwarding** — Splunk Free local install, Universal Forwarder pushing Wazuh alerts | ⚪ Planned | [`labs/splunk-wazuh-integration/`](labs/splunk-wazuh-integration/) |
| 3 | **M365 Conditional Access + Intune** — Microsoft 365 developer tenant, MFA enforcement, device compliance policies | ⚪ Planned | [`labs/m365-conditional-access/`](labs/m365-conditional-access/) |
| 4 | (ACU finals + transcript pull + PY application — no lab) | ⚪ Planned | — |
| 5 | **pfSense + Wireshark** — home network mapped with Nmap, firewall rules enforced, packet capture | ⚪ Planned | [`labs/pfsense-wireshark/`](labs/pfsense-wireshark/) |
| 6 | **OWASP Top 10 walkthroughs** — PortSwigger Web Security Academy (XSS + SQL Injection cleared and documented) | ⚪ Planned | [`labs/owasp-top-10/`](labs/owasp-top-10/) |
| 7 | **Azure AD risk-based MFA** — sign-in risk policies, MFA fatigue countermeasures, Privileged Identity Management | ⚪ Planned | [`labs/azure-ad-risk-mfa/`](labs/azure-ad-risk-mfa/) |
| 8 | Portfolio polish + interview prep | ⚪ Planned | — |

Each lab is intentionally scoped to ~90 minutes of build time per weekend day, so a recruiter looking at the commit history sees a real, dated, weekly cadence — not a single weekend dump.

---

## What this portfolio demonstrates

| Skill area | Where it shows |
|------------|----------------|
| **SIEM operation** | Wazuh + Splunk labs (live DQL + SPL queries) |
| **Endpoint security** | Wazuh agent, M365 Intune compliance, Microsoft Defender concepts |
| **Identity + access mgmt** | M365 Conditional Access, Azure AD risk-based MFA, Entra ID PIM |
| **Network security** | pfSense firewall + Wireshark captures + Nmap mapping |
| **Web app security** | OWASP Top 10 PortSwigger labs |
| **Documentation discipline** | Every lab has its own README with what + why + screenshots |
| **Investigation mindset** | Loop detection, alert triage, MITRE ATT&CK mapping (see `notes/`) |

---

## Companion repos

- 🔍 [**port-scanner-suite**](https://github.com/CyberKingJosh/port-scanner-suite) — Python TCP port scanner suite (4 progressive stages)
- 🛡️ [**AgentGuard**](https://github.com/CyberKingJosh) *(in active build)* — runtime defence layer against agentic resource exhaustion attacks on Amazon Bedrock AgentCore. Built for ACU x AWS Hackathon, 23 June 2026.

---

## Folder layout

```
jj-cyber-portfolio/
├── README.md                      ← you are here
├── labs/
│   ├── wazuh-siem/                ← Week 1
│   ├── splunk-wazuh-integration/  ← Week 2
│   ├── m365-conditional-access/   ← Week 3
│   ├── pfsense-wireshark/         ← Week 5
│   ├── owasp-top-10/              ← Week 6
│   ├── azure-ad-risk-mfa/         ← Week 7
│   └── _assets/                   ← shared screenshots, diagrams, sample data
├── notes/                         ← module summaries, TryHackMe write-ups, study notes
└── certifications/                ← cert PDFs (AI-900, Splunk Fundamentals 1, etc)
```

Each `labs/{lab-name}/` folder will have its own `README.md` with:
1. **What I built** — 1-paragraph project summary
2. **Architecture** — ASCII diagram or screenshot
3. **Stack** — every tool + version
4. **What I learned** — 5-10 concrete takeaways
5. **Demo / screenshot** — proof it worked
6. **What I'd do next** — honest roadmap

---

## About me

Final-year **Bachelor of Information Technology** student at Australian Catholic University, Sydney — graduating **August 2026**. Building toward an SOC Analyst pathway with detection engineering and incident response focus in Microsoft and AWS environments.

- 🟦 Microsoft Certified: **Azure AI Fundamentals (AI-900)**
- 🎓 ACU **Network Security and Applications** — Distinction (81/100)
- 📍 Sydney, Australia

**Connect:**
- 💼 [LinkedIn — Joshua Ogugua](https://linkedin.com/in/joshua-ogugua)
- 🐙 [GitHub Profile (CyberKingJosh)](https://github.com/CyberKingJosh)
- ✉️ joshuaogugua10@gmail.com

---

*If you're a recruiter hiring for L1/L2 SOC Analyst, junior Incident Responder, or IT Support roles in Sydney — let's talk.*
