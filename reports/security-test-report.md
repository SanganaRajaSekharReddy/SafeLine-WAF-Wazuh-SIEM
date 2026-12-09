# SafeLine WAF + Wazuh SIEM — Security Test Report

**Environment:** Authorized Ubuntu and Kali VirtualBox lab.
**Evidence window:** 12 November–9 December 2026.
**Backend:** Python HTTP test server on TCP 8080.

## Executive summary

A web test application was protected by SafeLine WAF. WAF Nginx access logs were forwarded to Wazuh for custom decoding and alerting. The lab tested Wazuh Active Response and mitigated a direct-backend WAF bypass.

## Observations

| ID | Test | Evidence | Outcome |
|---|---|---|---|
| WAF-01 | Normal traffic | HTTP 200 via port 80 | Passed |
| WAF-02 | SQL injection | SafeLine SQLi attack details | Blocked |
| WAF-03 | XSS | SafeLine XSS event and HTTP 403 | Blocked |
| WAF-04 | Rate limiting | 5 requests/10 s triggered challenge | Tested |
| WAF-05 | IP denylist | Test IP denied; rule later disabled | Tested |
| SIEM-01 | Access log collection | Wazuh log collector monitored access.log | Verified |
| SIEM-02 | Custom alert | Rule 100504, level 10 on HTTP 403 | Verified |
| IR-01 | Active Response | firewall-drop add and delete approximately 62 s apart | Tested, now disabled |
| NET-01 | WAF bypass | Direct 8080 was initially reachable | Finding |
| NET-02 | Firewall mitigation | Kali direct 8080 timed out; WAF 80 returned 200 | Verified |
| NET-03 | Persistence | systemd enabled; rule present after reboot | Verified |

## Findings and remediation

**Finding:** The Python backend was directly reachable on port 8080 and could bypass WAF inspection.

**Mitigation:** A Linux INPUT firewall rule now drops TCP port 8080 traffic from non-loopback interfaces. A systemd one-shot service restores the rule at startup. Verified access through port 80 while direct access to port 8080 timed out.

## Detection notes

The Wazuh decoder parses nginx access logs. HTTP 403 alone is not specific proof of XSS or SQL injection: these were separately verified in SafeLine attack-event details. Rate-limit-triggered Anti-Bot challenge does not prove independent bot classification.

## Limitations

- Wazuh receives access logs, not native SafeLine attack events.
- Wazuh Active Response was tested, then disabled for lab safety.
- Python test backend must be started manually after reboot.
- Windows agent was disconnected; manager-local monitoring was still working.
- This was an authorized, internal HTTP test lab, not a production configuration.

## Conclusion

The lab demonstrated defensive WAF request handling, SIEM detection, historical automated response, and mitigation of a direct-backend bypass.
