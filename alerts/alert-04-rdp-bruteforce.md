# Alert #4 — SOC176 - RDP Brute Force Detected

## 📋 Alert Details

| Field | Value |
|-------|-------|
| **Alert Name** | SOC176 - RDP Brute Force Detected |
| **Alert Type** | Brute Force |
| **Severity** | Medium |
| **Date** | 2024-01-22 |
| **Source IP** | 91.92.249.120 |
| **Destination IP** | 10.10.10.20 |
| **Target Port** | 3389 (RDP) |
| **Failed Attempts** | 523 attempts in 10 minutes |
| **Affected Host** | WINDOWS-SERVER-02 |
| **Verdict** | ✅ True Positive |

---

## 📖 What Happened

The SIEM detected over 500 failed Remote Desktop Protocol (RDP) login attempts from a single external IP address within 10 minutes. This is a classic brute force attack where an attacker systematically tries username and password combinations to gain unauthorized access to a Windows server.

---

## 🔍 Investigation Steps

### Step 1 — Initial Triage
- 523 failed RDP login attempts in 10 minutes from one IP
- Normal failed logins: 1-5 per day per user
- 523 in 10 minutes = automated brute force tool
- Target: Port 3389 (RDP) on internal Windows server

### Step 2 — Investigate Source IP
- Source IP: `91.92.249.120`
- Checked on **VirusTotal** → Flagged by 12 vendors
- Checked on **AbuseIPDB** → 1,847 abuse reports (very high!)
- Categorized as: Brute-Force, SSH, RDP attacker
- Country: Romania
- ISP: A known bulletproof hosting provider

### Step 3 — Analyze Login Attempt Logs
- Reviewed Windows Security Event Logs (Event ID 4625 - Failed Login)
- Usernames attempted: `admin`, `administrator`, `user`, `guest`, `root`, `test`
- Pattern: Dictionary attack using common usernames
- All attempts failed — no successful login
- Attempts stopped after 10 minutes (possibly blocked automatically)

### Step 4 — Check If Any Login Succeeded
- Searched for Event ID **4624** (Successful Login) from same IP
- Result: **No successful logins** ✅
- Checked for any new user accounts created
- Result: No new accounts found
- Checked for any scheduled tasks or persistence
- Result: None found

### Step 5 — Check Server Configuration
- RDP (port 3389) is exposed directly to the internet — this is a risk
- No account lockout policy was configured (allows unlimited attempts)
- Default administrator account is enabled

---

## 🧠 Analysis

This is a **RDP Brute Force Attack**:
- Attacker used automated tool to try hundreds of password combinations
- Target: The exposed RDP port on an internet-facing server
- Attack failed — no successful authentication
- The lack of account lockout policy allowed 523 attempts

MITRE ATT&CK Technique: **T1110.001** — Brute Force: Password Guessing

---

## ✅ Verdict: TRUE POSITIVE

---

## 🛠️ Remediation Steps

1. **Immediately block** IP `91.92.249.120` at firewall
2. **Disable public RDP access** — do not expose port 3389 to the internet
3. **Use VPN** for remote access instead of direct RDP
4. **Enable account lockout policy** — lock after 5 failed attempts
5. **Rename default Administrator account** to something non-obvious
6. **Enable MFA** for all RDP connections
7. **Use RDP Gateway** if RDP access is required externally
8. Review all other externally exposed ports on the server

---

## 📸 Evidence

- Screenshot 1: SIEM alert dashboard → `screenshots/alert-04/siem-alert.png`
- Screenshot 2: AbuseIPDB report → `screenshots/alert-04/abuseipdb-report.png`
- Screenshot 3: Failed login event logs → `screenshots/alert-04/failed-login-logs.png`
- Screenshot 4: Login attempt pattern → `screenshots/alert-04/login-pattern.png`

---

## 💡 Lessons Learned

- Never expose RDP directly to the internet — always use VPN
- Account lockout policies are essential to prevent brute force
- High volume of failed logins from one IP = automated brute force tool
- Check AbuseIPDB — known attacker IPs often have thousands of reports
- Always verify no successful logins occurred during the attack window
