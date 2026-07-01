# PC Diagnostic & Troubleshooting

**Slow / Unresponsive Windows PC | Root Cause Isolation & System Recovery | Tier 1 Technical Support**

[![Status](https://img.shields.io/badge/Ticket%20Status-Resolved-success)](#resolution)
[![Category](https://img.shields.io/badge/Category-System%20Performance-blue)](#scenario)
[![Detection](https://img.shields.io/badge/Multi--Engine%20Scan-61%2F72%20Flagged-red)](#diagnostic-steps)

---

## Scenario

A user reported their Windows PC was running slow, behaving unpredictably, and showing signs of degraded performance. As the assigned support specialist, I walked through a structured diagnostic process to identify the root cause — starting with the running processes, isolating a suspicious file, confirming it was harmful, removing it safely, and verifying the system was fully restored before closing the ticket.

---

## Tools Used

| Tool | Purpose |
|------|---------|
| Process Explorer | Inspected currently running processes and their file paths |
| WinPatrol | Reviewed startup programs and active background tasks |
| VirusTotal | Cross-checked the suspicious file against 70+ security engines |
| PE Explorer | Examined the suspicious file's internal structure and headers |
| IDA (Disassembler) | Reviewed the file's low-level code for further confirmation |
| OllyDbg | Traced running threads tied to the suspicious process |
| Malwarebytes | Ran a full system scan, quarantined, and removed the threat |
| Windows Server Backup | Restored files affected during the incident |
| Firewall Rule Configuration | Blocked the offending connection at the network level |

---

## Diagnostic Steps

### 1. Identified an Unfamiliar Running Process

Starting with the list of active processes, I noticed one running from a location it had no business being in — the user's startup folder, not a standard installed-program directory:

```
C:\Users\Adam\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup\Trojan.exe
```

A legitimate application does not normally place itself directly in the Startup folder with a generic executable name. This was flagged as the primary suspect for the performance issue.

`[Insert Screenshot Here — Process Explorer showing suspicious startup process]`

---

### 2. Confirmed the Process Was Set to Auto-Run on Boot

Using a startup-monitoring tool, I confirmed the file was configured to launch automatically every time the PC started — explaining why the performance issue was persistent rather than occasional.

`[Insert Screenshot Here — Startup program monitor / active tasks list]`

---

### 3. Verified the File Against Multiple Security Engines

Before taking any action, I submitted the file for a multi-engine reputation scan to confirm it was actually harmful and not a false alarm.

**Result:** 61 out of 72 independent security engines flagged the file as malicious.

`[Insert Screenshot Here — Multi-engine scan result]`

---

### 4. Reviewed the File's Internal Structure

To fully understand what the file was doing on the system, I examined its internal header information and file structure using a PE (Portable Executable) inspection tool.

`[Insert Screenshot Here — File header/structure inspection]`

---

### 5. Reviewed the File's Section Layout

I inspected the file's internal sections to understand how it was packaged and what parts of the system it was designed to interact with.

`[Insert Screenshot Here — File section breakdown]`

---

### 6. Reviewed the File's Low-Level Code

For a deeper technical confirmation, I opened the file in a disassembler to view its underlying instructions and confirm the behavior matched what the reputation scan indicated.

`[Insert Screenshot Here — Disassembled code view]`

---

### 7. Traced Active Threads Tied to the Process

I used a debugging tool to review the active threads associated with the running process, confirming it was actively executing in the background and consuming system resources.

`[Insert Screenshot Here — Active thread trace]`

---

### 8. Ran a Full System Scan to Locate All Related Files

With the root cause confirmed, I ran a complete system scan to identify every file, process, and process module tied to the issue — not just the one file already found.

**Scan Result:** 3 related items detected — the malicious file itself, its running process, and an associated process module.

`[Insert Screenshot Here — Full system scan results]`

---

### 9. Quarantined and Removed the Threat

I quarantined all detected items to safely neutralize them without permanently deleting anything until confirmed safe to do so, then completed the removal.

`[Insert Screenshot Here — Quarantine summary / removal confirmation]`

---

### 10. Verified the System Was Fully Restored

After removal, I restarted the system and ran a second full scan to confirm zero remaining threats, then enabled real-time protection to prevent future recurrence.

---

### 11. Restored Any Affected Files

In a related recovery step, I confirmed that files affected during the incident could be successfully restored from backup, and verified the recovered files matched the originals on the system.

`[Insert Screenshot Here — Restored files verification]`

---

## Resolution

| Item | Outcome |
|------|---------|
| **Root Cause** | Unauthorized executable running from the Startup folder |
| **Confirmation Method** | 61/72 security engines confirmed the file was malicious |
| **Action Taken** | File quarantined and permanently removed via Malwarebytes |
| **Verification** | Second full system scan returned zero threats |
| **Prevention** | Real-time protection enabled to block recurrence |
| **Affected Files** | Successfully restored from backup and verified |
| **Ticket Status** | Closed — system performance restored to normal |

---

## Best Practices Shared With the User

1. **Keep real-time antivirus protection enabled at all times** — not just for periodic scans
2. **Avoid installing software from unverified sources** — this is the most common entry point for unwanted programs
3. **Run periodic full system scans**, even when the PC seems to be running fine
4. **Keep Windows and all applications updated** to patch known vulnerabilities
5. **Maintain regular backups** so files can always be recovered if something goes wrong

---

## What I Learned

This ticket reinforced the importance of a structured, step-by-step diagnostic approach rather than jumping straight to a fix. By first isolating the suspicious process, then independently verifying it before taking action, I was able to confirm the exact root cause, safely remove it, and confidently tell the user their system was clean — with evidence to back it up.

---

## Contact

**Kanhay Thakore**
[LinkedIn](https://www.linkedin.com/in/kanhaythakore/) | [GitHub](https://github.com/Kanhay-Thakore) | [Email](mailto:thakorekanhay70@gmail.com)
