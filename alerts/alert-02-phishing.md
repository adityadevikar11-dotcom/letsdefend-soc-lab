# Alert #2 — SOC173 - Phishing Mail Detected

## 📋 Alert Details

| Field | Value |
|-------|-------|
| **Alert Name** | SOC173 - Phishing Mail Detected |
| **Alert Type** | Phishing |
| **Severity** | High |
| **Date** | 2024-01-17 |
| **Sender Email** | support@paypa1-secure.com |
| **Recipient Email** | employee@company.com |
| **Subject** | Urgent: Verify Your Account Now |
| **Affected Host** | MAIL-SERVER-01 |
| **Verdict** | ✅ True Positive |

---

## 📖 What Happened

A suspicious email was flagged by the email security gateway. The email claimed to be from PayPal asking the user to verify their account urgently. The sender domain appeared to impersonate PayPal using a typosquat domain (`paypa1-secure.com` instead of `paypal.com`).

---

## 🔍 Investigation Steps

### Step 1 — Initial Triage
- Email flagged by email security system
- Severity: High — phishing emails can lead to credential theft
- Recipient is a finance department employee (high-risk target)

### Step 2 — Analyze Email Headers
- Used **MXToolbox** to analyze email headers
- **Return-Path:** bounces@paypa1-secure.com
- **Originating IP:** 185.220.101.45
- **SPF Check:** FAIL
- **DKIM Check:** FAIL
- **DMARC Check:** FAIL
- All three email authentication checks failed → strong indicator of spoofing

### Step 3 — Investigate Sender Domain
- Domain: `paypa1-secure.com` (note: number "1" instead of letter "l")
- Checked on **VirusTotal** → Flagged as phishing by 8 vendors
- Checked on **AbuseIPDB** → IP `185.220.101.45` has 47 abuse reports
- Domain registered 3 days before the email was sent (newly registered = suspicious)
- Used **Whois** → Domain registered anonymously

### Step 4 — Analyze Email Body
- Email contained urgent language: "Your account will be suspended in 24 hours"
- Contained a link: `http://paypa1-secure.com/verify`
- Checked URL on **VirusTotal** → Detected as phishing
- Link leads to a fake PayPal login page to steal credentials

### Step 5 — Check If Link Was Clicked
- Reviewed proxy logs in **Log Management**
- No outbound connection to `paypa1-secure.com` found
- User did NOT click the link ✅

---

## 🧠 Analysis

This is a classic **phishing attack** using:
- **Typosquatting** — fake domain looks like real PayPal
- **Urgency tactics** — "verify now or lose access"
- **Credential harvesting** — fake login page
- **Failed SPF/DKIM/DMARC** — email not from legitimate PayPal

---

## ✅ Verdict: TRUE POSITIVE

---

## 🛠️ Remediation Steps

1. Block sender domain `paypa1-secure.com` at email gateway
2. Block IP `185.220.101.45` at firewall
3. Delete the phishing email from recipient mailbox
4. Notify the employee about the phishing attempt
5. Send company-wide awareness alert about this phishing campaign
6. Report domain to PhishTank and Google Safe Browsing

---

## 📸 Evidence

- Screenshot 1: Email alert in LetsDefend → `screenshots/alert-02/email-alert.png`
- Screenshot 2: MXToolbox header analysis → `screenshots/alert-02/email-headers.png`
- Screenshot 3: VirusTotal domain result → `screenshots/alert-02/virustotal-domain.png`
- Screenshot 4: AbuseIPDB IP report → `screenshots/alert-02/abuseipdb-result.png`

---

## 💡 Lessons Learned

- Always check SPF, DKIM, and DMARC — all three failing is a major red flag
- Typosquatting is very common — look carefully at domain names
- Newly registered domains used in phishing are a common tactic
- Check proxy logs to see if the user clicked any malicious links
