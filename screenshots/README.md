# 📸 Screenshots

This folder contains screenshots taken during each alert investigation.

## Folder Structure

```
screenshots/
├── alert-01/     ← EICAR malware alert screenshots
├── alert-02/     ← Phishing email alert screenshots
├── alert-03/     ← PowerShell web attack screenshots
├── alert-04/     ← RDP brute force screenshots
└── alert-05/     ← C2 communication screenshots
```

## What Screenshots to Take

For each alert, take screenshots of:

1. **Alert dashboard** — the initial alert as seen in LetsDefend
2. **VirusTotal results** — for any IP, hash, or URL you investigated
3. **AbuseIPDB results** — for any IP you checked
4. **Log analysis** — relevant logs from LetsDefend Log Management
5. **Endpoint details** — if you checked endpoint security
6. **Email headers** — if the alert involved an email (use MXToolbox)
7. **CyberChef output** — if you decoded any data
8. **Final verdict screen** — when you close the alert in LetsDefend

## How to Take Screenshots

- **Windows:** Press `Win + Shift + S` to snip a region
- **Mac:** Press `Cmd + Shift + 4` to select a region
- Save screenshots as `.png` files
- Name them clearly: `alert-01-virustotal.png`, `alert-01-dashboard.png`

## Note

> Replace this file with your actual screenshots after completing your investigations on LetsDefend.
