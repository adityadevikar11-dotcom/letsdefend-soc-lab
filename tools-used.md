# 🛠️ Tools Used in This Investigation

A reference guide to all tools used during the SOC alert investigations.

---

## 1. LetsDefend
- **URL:** https://letsdefend.io
- **Purpose:** SOC simulation platform
- **Used For:** Viewing alerts, log management, endpoint security, email analysis
- **Free/Paid:** Free tier available

---

## 2. VirusTotal
- **URL:** https://virustotal.com
- **Purpose:** Multi-engine threat intelligence scanner
- **Used For:** Checking IP addresses, file hashes, URLs, and domains against 70+ security vendors
- **How to use:** Paste an IP, URL, hash, or file — get instant reputation results
- **Free/Paid:** Free

---

## 3. AbuseIPDB
- **URL:** https://abuseipdb.com
- **Purpose:** IP address reputation and abuse reporting database
- **Used For:** Checking if an IP has been reported for malicious activity
- **How to use:** Enter an IP address — see abuse confidence score and reports
- **Free/Paid:** Free (API available)

---

## 4. MXToolbox
- **URL:** https://mxtoolbox.com
- **Purpose:** Email and DNS analysis tool
- **Used For:** Analyzing email headers, checking SPF/DKIM/DMARC records
- **How to use:** Paste raw email headers in the Email Header Analyzer
- **Free/Paid:** Free

---

## 5. CyberChef
- **URL:** https://gchq.github.io/CyberChef
- **Purpose:** Data encoding/decoding and analysis tool
- **Used For:** Decoding Base64 strings, URL decoding, hex analysis
- **How to use:** Choose an operation (e.g., "From Base64"), paste your data
- **Free/Paid:** Free, open source

---

## 6. Hybrid Analysis
- **URL:** https://hybrid-analysis.com
- **Purpose:** Free malware sandbox
- **Used For:** Submitting suspicious files to analyze their behavior
- **How to use:** Upload a file — get a full behavioral analysis report
- **Free/Paid:** Free

---

## 7. Whois Lookup
- **URL:** https://whois.domaintools.com
- **Purpose:** Domain registration information
- **Used For:** Checking when a domain was registered, who owns it
- **How to use:** Enter a domain name — see registration details
- **Free/Paid:** Free (basic lookup)

---

## 8. MITRE ATT&CK Framework
- **URL:** https://attack.mitre.org
- **Purpose:** Knowledge base of adversary tactics and techniques
- **Used For:** Identifying and categorizing attack techniques by their MITRE ID
- **How to use:** Search for technique names (e.g., "PowerShell", "Brute Force")
- **Free/Paid:** Free

---

## Quick Reference — When to Use Each Tool

| Situation | Tool to Use |
|-----------|------------|
| Suspicious IP address | VirusTotal + AbuseIPDB |
| Suspicious file/hash | VirusTotal + Hybrid Analysis |
| Suspicious URL/domain | VirusTotal + Whois |
| Phishing email | MXToolbox (headers) + VirusTotal (links) |
| Encoded/obfuscated data | CyberChef |
| Understanding attack technique | MITRE ATT&CK |
| Overall investigation | LetsDefend |
