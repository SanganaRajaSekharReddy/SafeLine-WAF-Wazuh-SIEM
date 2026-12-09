# Screenshot evidence

Screenshots were captured from the authorized VirtualBox lab in November–December 2026. The image files are packaged separately as `SafeLine-WAF-Wazuh-Screenshots.zip`; place the extracted image files under the folders listed below before committing to GitHub.

## 01-SafeLine-WAF
- Overview dashboard, application configuration and reverse proxy
- SQL injection and XSS blocked events
- Rate limiting and HTTP flood challenge events
- IP blacklist rule and deny logs
- Anti-Bot events and settings

## 02-Wazuh-SIEM
- Dashboard summary
- Custom decoder and rules
- Level 10 alert for HTTP 403 test request

## 03-Automated-Threat-Response
- Historical Wazuh `firewall-drop` add/delete events. Active Response currently disabled.

## 04-Firewall-Protection
- Enabled backend firewall service and DROP rule
- Port 80 HTTP 200; port 8080 direct connection timed out

**Note:** The dashboard alert totals include unrelated Wazuh events; they are not all SafeLine detections. Avoid publishing credentials or session cookies.
