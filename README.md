# 🛡️ LetsDefend SOC Monitoring Lab

![SOC Lab](https://img.shields.io/badge/Project-SOC%20Monitoring%20Lab-blue)
![Platform](https://img.shields.io/badge/Platform-LetsDefend-green)
![Status](https://img.shields.io/badge/Status-Completed-success)
![Alerts](https://img.shields.io/badge/Alerts%20Investigated-5-orange)

## 📌 Project Overview

This project documents my hands-on SOC (Security Operations Center) analyst experience using the **LetsDefend** platform. I investigated **5 real-world security alerts**, performed threat analysis, and documented my findings just like a professional SOC analyst would.

This is my **first cybersecurity project** and part of my journey to become a SOC Analyst.

---

## 🎯 Objectives

- Get real SOC analyst investigation experience
- Learn how to triage and analyze security alerts
- Practice using threat intelligence tools
- Document findings professionally
- Understand true positive vs false positive classification

---

## 🛠️ Tools Used

| Tool | Purpose |
|------|---------|
| [LetsDefend](https://letsdefend.io) | SOC simulation platform |
| [VirusTotal](https://virustotal.com) | IP, hash, and URL reputation |
| [AbuseIPDB](https://abuseipdb.com) | IP abuse reputation check |
| [MXToolbox](https://mxtoolbox.com) | Email header analysis |
| [Hybrid Analysis](https://hybrid-analysis.com) | Malware sandbox |
| [CyberChef](https://gchq.github.io/CyberChef) | Data decoding and analysis |
| [Whois Lookup](https://whois.domaintools.com) | Domain investigation |

---

## 📋 Alerts Investigated

| # | Alert Name | Type | Severity | Verdict |
|---|-----------|------|----------|---------|
| 1 | SOC169 - Possible EICAR Test File Detected | Malware | Medium | ✅ True Positive |
| 2 | SOC173 - Phishing Mail Detected | Phishing | High | ✅ True Positive |
| 3 | SOC175 - PowerShell Found in Requested URL | Web Attack | High | ✅ True Positive |
| 4 | SOC176 - RDP Brute Force Detected | Brute Force | Medium | ✅ True Positive |
| 5 | SOC177 - Suspicious Outbound Connection | C2 Communication | Critical | ✅ True Positive |

---

## 📁 Repository Structure

```
letsdefend-soc-lab/
│
├── README.md                          ← You are here
├── tools-used.md                      ← Detailed tool descriptions
│
├── alerts/
│   ├── alert-01-eicar-malware.md      ← Alert 1 investigation
│   ├── alert-02-phishing.md           ← Alert 2 investigation
│   ├── alert-03-powershell-attack.md  ← Alert 3 investigation
│   ├── alert-04-rdp-bruteforce.md     ← Alert 4 investigation
│   └── alert-05-c2-communication.md   ← Alert 5 investigation
│
├── reports/
│   └── full-investigation-report.md   ← Complete summary report
│
└── screenshots/
    ├── alert-01/                       ← Screenshots for alert 1
    ├── alert-02/                       ← Screenshots for alert 2
    ├── alert-03/                       ← Screenshots for alert 3
    ├── alert-04/                       ← Screenshots for alert 4
    └── alert-05/                       ← Screenshots for alert 5
```

---

## 🔍 Skills Demonstrated

- **Alert Triage** — Prioritizing and categorizing security alerts
- **Log Analysis** — Reading and interpreting system and network logs
- **Threat Intelligence** — Using OSINT tools to investigate IOCs
- **Email Header Analysis** — Identifying phishing attempts
- **Network Traffic Analysis** — Identifying suspicious connections
- **Incident Documentation** — Writing professional analyst reports
- **True/False Positive Classification** — Making accurate verdicts

---

## 📚 What I Learned

1. How a real SOC dashboard works and how alerts are generated
2. The importance of checking multiple threat intel sources before making a verdict
3. How attackers use PowerShell for malicious purposes
4. How to trace C2 (Command & Control) communication
5. The difference between a true positive and false positive alert
6. How to write clear, professional investigation notes

---

## 🚀 How to Use This Repo

1. Browse the `alerts/` folder to see each investigation
2. Read the `reports/` folder for the full summary
3. Check `tools-used.md` for tool descriptions and how I used them

---

## 👤 About Me

I am learning cybersecurity and working toward becoming a **SOC Analyst**. This project is part of my hands-on learning journey.

- 🔗 GitHub: [Your GitHub Profile]
- 💼 LinkedIn: [Your LinkedIn Profile]

---

## ⭐ Acknowledgments

- [LetsDefend](https://letsdefend.io) for the amazing SOC simulation platform
- The cybersecurity community for learning resources

---

*This project was completed as part of my cybersecurity learning journey.*
