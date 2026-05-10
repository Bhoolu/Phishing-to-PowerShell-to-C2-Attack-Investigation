Phishing-to-PowerShell-to-C2-Attack-Investigation

 Overview
This project documents a simulated multi-stage cyber attack starting from a phishing email and progressing to endpoint compromise, command-and-control (C2) communication, and potential credential theft.

The goal of this investigation is to demonstrate practical SOC analyst skills in:
- Threat detection
- Incident analysis
- IOC identification
- Response and containment

---
 Scenario
A user reported a suspicious email impersonating PayPal. After clicking the embedded link, multiple alerts were triggered across endpoint, network, and identity systems.

Attack Chain (High-Level)

1. Initial Access – Phishing email
2. Execution – Malicious PowerShell command
3. Persistence – Suspicious executable dropped
4. Command & Control – Beaconing to external IP
5. Credential Access – Suspicious login activity
6. Potential Account Abuse – Impossible travel detected

---

Endpoint Findings

Suspicious PowerShell Execution
powershell.exe -nop -w hidden -enc <encoded_command>

Analysis:
- `-nop` → Runs without loading profile (stealth)
- `-w hidden` → Executes without visible window
- `-enc` → Base64 encoded payload (obfuscation)

This indicates an attempt to execute malicious commands without user awareness.


Malicious File Dropped
C:\Users\Public\update.exe

Observation:
- Executable placed in a public directory
- Likely used for persistence or second-stage payload


Network Findings
C2 Communication
hxxtp[:]//45[.]77[.]102[.]12/update

Behavior:
- Repeated outbound connections every 5 minutes (beaconing)

Interpretation:
- The infected system is communicating with a command-and-control server
- Likely awaiting instructions or exfiltrating data


Identity Findings (Azure AD)

- Normal login location: Nigeria
- Suspicious login: Germany

Conclusion:
- Impossible travel detected
- Strong indicator of credential compromise


Indicators of Compromise (IOCs)

Host-Based
- PowerShell execution with encoded command
- `C:\Users\Public\update.exe`

Network-Based
- IP: `45[.]77[.]102[.]12`
- URL: `hxxtp[:]//45[.]77[.]102[.]12/update`
- Beaconing pattern (5-minute interval)

Identity-Based
- Impossible travel (Nigeria → Germany)
- Suspicious login activity

---

MITRE ATT&CK Mapping

- Initial Access – Phishing
- Execution – PowerShell
- Persistence – Malicious executable
- Command and Control – Beaconing to external server
- Credential Access – Stolen user credentials
- Account Access – Suspicious login activity

---

Response Actions

Containment
- Isolated affected endpoint
- Revoked all active user sessions
- Restricted compromised account

Investigation
- Reviewed PowerShell activity
- Analyzed network connections
- Checked sign-in logs for anomalies
- Identified scope of impact

Eradication
- Removed `update.exe` from endpoint
- Blocked malicious IP and URL
- Added IOCs to detection systems

Recovery
- Reset user password
- Enforced MFA re-registration
- Verified account integrity

---

Lessons Learned

- Users remain a primary entry point for attackers
- Encoded PowerShell is a strong indicator of malicious activity
- Beaconing patterns are critical for identifying C2 communication
- Identity monitoring (impossible travel) is key in detecting compromise

---

Conclusion

This investigation demonstrates how a simple phishing attack can escalate into a multi-stage compromise involving endpoint, network, and identity systems.

Effective detection and response require:
- Correlating alerts across systems
- Acting quickly on containment
- Understanding attacker behavior

---

