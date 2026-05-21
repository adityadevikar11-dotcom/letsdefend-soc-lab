# Alert #5 — SOC177 - Suspicious Outbound Connection (C2 Communication)

## 📋 Alert Details

| Field | Value |
|-------|-------|
| **Alert Name** | SOC177 - Suspicious Outbound Connection |
| **Alert Type** | C2 (Command & Control) Communication |
| **Severity** | Critical |
| **Date** | 2024-01-25 |
| **Source IP** | 10.10.10.55 (Internal host) |
| **Destination IP** | 194.165.16.78 |
| **Destination Port** | 443 (HTTPS) |
| **Data Transferred** | 2.3 MB outbound |
| **Affected Host** | DESKTOP-HR-05 |
| **Affected User** | sarah.smith |
| **Verdict** | ✅ True Positive |

---

## 📖 What Happened

An internal HR workstation was making repeated outbound connections to an external IP address over port 443 (HTTPS). The connection was flagged because the destination IP had no associated domain name, and data was being transferred in regular intervals — a behavior consistent with **Command and Control (C2) malware beaconing**.

---

## 🔍 Investigation Steps

### Step 1 — Initial Triage
- Internal host `DESKTOP-HR-05` connecting to unknown external IP
- Port 443 used (looks like normal HTTPS traffic — camouflage technique)
- 2.3 MB sent outbound — possible data exfiltration
- Connections happening every 5 minutes exactly (beaconing pattern)
- Severity: Critical

### Step 2 — Investigate Destination IP
- Destination IP: `194.165.16.78`
- No domain name associated (raw IP connection = suspicious)
- Checked on **VirusTotal** → Flagged by 15 vendors as C2/malware
- Checked on **AbuseIPDB** → 892 abuse reports, flagged as C2 server
- IP located in: Russia
- Categorized as: Known malware C2 infrastructure

### Step 3 — Analyze the Beaconing Pattern
- Reviewed network logs in **Log Management**
- Connections occur every **300 seconds exactly** (5-minute beacon interval)
- Each connection transfers small amounts of data (50-200 KB)
- This is classic **C2 beaconing** — malware checking in with its server
- Total data exfiltrated: 2.3 MB over 4 hours

### Step 4 — Investigate the Infected Endpoint
- Reviewed endpoint logs on `DESKTOP-HR-05`
- Found suspicious process: `svchost32.exe` (note: fake, real one is `svchost.exe`)
- Process location: `C:\Users\sarah.smith\AppData\Roaming\svchost32.exe`
- Legitimate Windows processes never run from AppData
- Process started: 2024-01-25 08:03:12 (same time as first C2 connection)
- Parent process: `winword.exe` (Microsoft Word — likely malicious macro)

### Step 5 — Investigate How Malware Got In
- Checked email logs for `sarah.smith`
- Found suspicious email received on 2024-01-25 07:58:44
- Email subject: "Q4 Salary Review Document"
- Attachment: `Q4_Salary_Review.docm` (macro-enabled Word document)
- User opened the document at 08:03:05
- Malware executed 7 seconds after document was opened

### Step 6 — Assess Data Exfiltration
- 2.3 MB of data sent to C2 server
- Likely content: credentials, files, system information
- HR user has access to sensitive employee data

---

## 🧠 Analysis

This is a **full malware infection with C2 communication**:

**Attack Chain:**
1. Phishing email with malicious Word macro → delivered to HR employee
2. Employee opened document → macro executed → malware installed
3. Malware (`svchost32.exe`) established C2 connection to attacker server
4. Regular beaconing every 5 minutes to receive commands
5. 2.3 MB of sensitive HR data potentially exfiltrated

**MITRE ATT&CK Techniques:**
- **T1566.001** — Phishing: Spearphishing Attachment
- **T1059.005** — Command and Scripting: Visual Basic (macro)
- **T1071.001** — Application Layer Protocol: Web Protocols (C2 over HTTPS)
- **T1041** — Exfiltration Over C2 Channel

---

## ✅ Verdict: TRUE POSITIVE (Critical Incident)

---

## 🛠️ Remediation Steps

**Immediate Actions:**
1. **Isolate** `DESKTOP-HR-05` from the network immediately
2. **Block** IP `194.165.16.78` at firewall
3. **Kill** process `svchost32.exe` on the endpoint
4. **Reset** `sarah.smith` password and revoke active sessions

**Investigation:**
5. Perform **full forensic analysis** of the infected machine
6. Check all files accessed by `sarah.smith` in the past 24 hours
7. Determine exactly what data was exfiltrated
8. Notify management and legal team (potential data breach)

**Recovery:**
9. **Wipe and reimage** the infected workstation
10. Restore from last known clean backup
11. Change passwords of any accounts that were logged in on the machine

**Prevention:**
12. Block macro execution in Office documents from email attachments
13. Implement email attachment sandboxing
14. Deploy EDR (Endpoint Detection and Response) solution

---

## 📸 Evidence

- Screenshot 1: Critical alert in LetsDefend → `screenshots/alert-05/critical-alert.png`
- Screenshot 2: VirusTotal C2 IP result → `screenshots/alert-05/virustotal-c2.png`
- Screenshot 3: Beaconing pattern in network logs → `screenshots/alert-05/beaconing-logs.png`
- Screenshot 4: Malicious process on endpoint → `screenshots/alert-05/malicious-process.png`
- Screenshot 5: Phishing email that delivered malware → `screenshots/alert-05/phishing-email.png`

---

## 💡 Lessons Learned

- C2 beaconing has a regular pattern — look for connections at exact intervals
- Processes in AppData are almost always malicious — Windows system processes run from System32
- A process spawned by Word/Excel is a red flag — Office should not run executables
- 2.3 MB exfiltration from an HR machine = potential serious data breach
- Always trace back HOW the malware got in — follow the full attack chain
- Critical incidents require immediate isolation — speed matters
