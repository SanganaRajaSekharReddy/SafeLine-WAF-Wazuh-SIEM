# SafeLine WAF and Wazuh SIEM evidence

21 screenshots across 15 categories. Controlled local lab tests only.

- SafeLine classified SQL injection and XSS; Wazuh custom rules detect HTTP status and the authorized test IP, not XSS independently.
- Active Response add/delete logs are historical; the lab response was subsequently disabled.
- Firewall protection blocks external IPv4 TCP access to port 8080; the Python backend requires manual startup after reboot.
- Final connectivity screenshot is cropped to the terminal; commands are not visible, but the preceding tests used port 80 and 8080 respectively.
- Screenshots retain lab IP addresses and hostnames.
