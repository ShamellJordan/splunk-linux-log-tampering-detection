## Overview
This project demonstrates how a Blue Team / SOC analyst can detect Linux authentication log tampering using Splunk SIEM. The lab simulates an attacker clearing /var/log/auth.log to remove evidence of intrusion activity, restarting the logging service, and continuing SSH authentication attempts. Splunk is then used to identify abnormal timeline gaps, confirm log history resets, and correlate post-tampering attacker behavior.

This project focuses on post-exploitation defense evasion detection and maps to MITRE ATT&CK technique T1070.002 – Indicator Removal on Host (Clear Linux Logs).

## Environment and Tools
- Ubuntu Linux Virtual Machine
- Splunk Enterprise (Search & Reporting App)
- OpenSSH Server
- Termius (remote SSH client)
- Tailscale (secure remote access VPN)
- Git & GitHub

## Lab Steps Performed
1. Verified baseline authentication log size and metadata using:
   - ls -lh /var/log/auth.log
   - stat /var/log/auth.log

2. Simulated attacker log tampering by truncating the authentication log:
   sudo truncate -s 0 /var/log/auth.log

3. Restarted the logging service to resume normal logging:
   sudo systemctl restart rsyslog

4. Generated new SSH authentication failures using invalid users to create post-tampering activity:
   ssh fakeuser@localhost

5. Used Splunk SPL to detect:
   - Timeline gaps in authentication logs
   - Log history reset (earliest event timestamp shifting forward)
   - Continued attacker behavior after tampering

## Relevance to Blue Team / SOC Operations
Log tampering is a common post-exploitation technique used by attackers to evade detection and disrupt forensic investigations. SOC analysts must be able to identify when log integrity has been compromised, even if the original events have been deleted.

This lab demonstrates real-world SOC workflows including:
- Monitoring authentication telemetry
- Detecting missing log coverage via time-series analysis
- Identifying service restarts related to logging
- Correlating attacker activity before and after log manipulation
- Building SIEM-based detections for defense evasion techniques

## Key Skills and Knowledge Gained
- Linux authentication log structure and behavior
- Post-exploitation attacker techniques for evidence removal
- Splunk SPL for time-series analysis and anomaly detection
- Timeline gap detection using streamstats
- Log integrity validation using statistical event analysis
- MITRE ATT&CK technique mapping
- SIEM-based incident investigation methodology
- Secure remote lab access using SSH and VPN tooling

## Future Enhancements Planned
- Implement Splunk alerting for timeline gaps exceeding a defined threshold
- Deploy auditd to detect file truncation events at the filesystem level
- Build a Splunk dashboard to visualize log tampering indicators over time
- Add detection for additional defense evasion techniques
- Expand to multi-host correlation scenarios

## Screenshot Descriptions
- Auth Log Baseline: Original /var/log/auth.log file size and timestamps before tampering
- Auth Log After Tampering: Reduced file size and modified timestamps after truncation
- Splunk Timeline Gap Detection: Table identifying abnormal time gaps in authentication events
- Splunk Timeline Reset Statistics: Output showing earliest and latest event timestamps after log deletion
- Fake User SSH Events: Raw authentication failures demonstrating attacker activity after tampering

## Conclusion
This lab demonstrates how authentication log tampering can be reliably detected using SIEM-based timeline analysis, even when attackers attempt to erase their tracks. By combining file-level verification, service behavior monitoring, and Splunk analytics, Blue Team analysts can identify defense evasion techniques that would otherwise go unnoticed.
The project reinforces the importance of log integrity monitoring as a critical component of modern SOC operations and provides a practical detection framework that can be adapted to enterprise environments.
