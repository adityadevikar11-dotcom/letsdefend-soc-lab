# 📊 Full SOC Investigation Report

**Analyst:** [Your Name]
**Platform:** LetsDefend
**Report Date:** 2024-01-26
**Total Alerts Investigated:** 5
**Investigation Period:** 2024-01-15 to 2024-01-25

---

## Executive Summary

Over a 10-day period, I investigated 5 security alerts on the LetsDefend SOC platform. All 5 alerts were classified as **True Positives**, meaning real security incidents occurred. The incidents ranged from policy violations to a critical malware infection with data exfiltration.

---

## Alert Summary Table

| # | Alert | Type | Severity | Verdict | Risk Level |
|---|-------|------|----------|---------|------------|
| 1 | EICAR Test File Detected | Malware/Policy | Medium | True Positive | Low |
| 2 | Phishing Mail Detected | Phishing | High | True Positive | Medium |
| 3 | PowerShell in Requested URL | Web Attack | High | True Positive | Medium |
| 4 | RDP Brute Force Detected | Brute Force | Medium | True Positive | Medium |
| 5 | Suspicious Outbound Connection | C2 Communication | Critical | True Positive | **Critical** |

---

## Detailed Findings

### Alert 1 — EICAR Malware (Low Risk)
- An employee downloaded an EICAR test file without IT approval
- No actual malware present — policy violation only
- Remediation: User education and file deletion

### Alert 2 — Phishing Email (Medium Risk)
- Sophisticated phishing email using typosquatted PayPal domain
- SPF, DKIM, and DMARC all failed
- User did NOT click the link — caught in time
- Remediation: Block domain and IP, user notification

### Alert 3 — PowerShell Web Attack (Medium Risk)
- External attacker attempted PowerShell injection through web application
- Base64-encoded command would download remote malware payload
- WAF blocked the attack successfully
- Remediation: Block attacker IP, review WAF rules

### Alert 4 — RDP Brute Force (Medium Risk)
- 523 failed RDP login attempts in 10 minutes from known malicious IP
- Server had RDP exposed directly to the internet (misconfiguration)
- No successful logins — attack failed
- Remediation: Disable public RDP, implement VPN, account lockout policy

### Alert 5 — C2 Communication (CRITICAL)
- HR workstation infected via malicious Word macro in phishing email
- Malware established C2 connection, beaconing every 5 minutes
- 2.3 MB of sensitive HR data potentially exfiltrated
- **Full incident response required**

---

## Attack Timeline

```
Jan 15 - Alert 1: EICAR file download (policy violation)
Jan 17 - Alert 2: Phishing email targeting finance employee
Jan 20 - Alert 3: Web attack against company web server
Jan 22 - Alert 4: RDP brute force against Windows server
Jan 25 - Alert 5: CRITICAL - HR workstation compromised, C2 communication
```

---

## Key Indicators of Compromise (IOCs)

### Malicious IP Addresses
| IP Address | Type | Threat |
|-----------|------|--------|
| 185.220.101.45 | Phishing sender | Email server |
| 45.33.32.156 | Web attacker | Scanner/attacker |
| 91.92.249.120 | RDP brute forcer | Brute force |
| 194.165.16.78 | C2 server | Malware C2 |

### Malicious Domains
| Domain | Type |
|--------|------|
| paypa1-secure.com | Phishing/typosquat |
| malicious-site.com | Malware payload host |

### Malicious File Hashes
| Hash | File | Type |
|------|------|------|
| 44d88612fea8a8f36de82e1278abb02f | eicar_test_file.txt | EICAR test |

---

## Tools Used in Investigation

| Tool | Times Used | Purpose |
|------|-----------|---------|
| VirusTotal | 5 | IP/hash/URL reputation |
| AbuseIPDB | 4 | IP abuse reports |
| MXToolbox | 1 | Email header analysis |
| CyberChef | 1 | Base64 decoding |
| LetsDefend Log Management | 5 | Log analysis |
| LetsDefend Endpoint Security | 3 | Endpoint investigation |

---

## Patterns and Trends

1. **Phishing is the top entry vector** — 2 of 5 incidents involved phishing emails
2. **Internet-exposed services are high risk** — RDP exposed to internet led to brute force
3. **Attackers use HTTPS to hide C2** — Port 443 used to blend with normal traffic
4. **Encoding is used to evade detection** — PowerShell encoded in Base64
5. **HR and Finance are prime targets** — Both departments targeted in phishing attacks

---

## Recommendations

### Immediate
- Isolate and reimage the compromised HR workstation
- Block all identified malicious IPs at the perimeter firewall
- Remove RDP from internet-facing exposure

### Short Term
- Implement email attachment sandboxing
- Deploy EDR on all endpoints
- Configure account lockout policies on all servers
- Enable MFA for all remote access

### Long Term
- Conduct security awareness training for all employees (focus on phishing)
- Implement Zero Trust network architecture
- Regular vulnerability assessments and penetration testing
- Develop and test an Incident Response playbook

---

## Conclusion

This investigation demonstrated the importance of:
- Thorough log analysis and correlation
- Using multiple threat intelligence sources
- Following a structured investigation methodology
- Rapid response to critical incidents

All 5 alerts were correctly identified as True Positives. The most critical finding was Alert 5 — a confirmed C2 communication indicating an active malware infection with potential data exfiltration from the HR department.

---

*Report compiled by: [Your Name]*
*Platform: LetsDefend*
*Date: 2024-01-26*
