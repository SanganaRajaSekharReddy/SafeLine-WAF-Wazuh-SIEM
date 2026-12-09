# SafeLine WAF + Wazuh SIEM — SOC Security Lab

A controlled cybersecurity lab implementing web application protection with **SafeLine WAF 9.4.4**, log collection and alerting with **Wazuh 4.14.9**, and Linux firewall-based protection against direct backend access.

## Highlights

- Tested SQL injection and XSS detection and blocking in SafeLine.
- Tested request-rate limiting, IP denylisting, and rate-limit-triggered Anti-Bot challenges.
- Connected SafeLine Nginx **access logs** to Wazuh using a custom decoder and five rules (`100500`–`100504`).
- Verified a real Wazuh level 10 alert after a blocked XSS test request.
- Tested automatic IP block/unblock with Wazuh Active Response, then **disabled Active Response** for lab safety.
- Detected direct access to the Python backend on port 8080 and restricted access using `iptables`, with a persistent systemd service.

## Architecture

```mermaid
flowchart TD
  K[Kali test machine] -->|HTTP port 80| W[SafeLine WAF]
  W -->|Allowed HTTP requests| P[Python test backend :8080]
  W -->|Nginx access.log| L[Wazuh log collector]
  L --> D[Custom SafeLine decoder]
  D --> R[Custom Wazuh rules]
  R --> A[Security alerts]
  K -.->|Direct :8080 blocked| F[Ubuntu iptables DROP]
  F -.-> P
  A -.->|Lab tested, currently disabled| AR[Wazuh Active Response]
```

## Stack

Ubuntu VM · Kali Linux VM · Oracle VirtualBox · Docker · SafeLine WAF 9.4.4 · Wazuh 4.14.9 · Python HTTP server · Nginx access logs · iptables · systemd

## Evidence

Screenshots of applications, blocked requests, rate limits, Wazuh alerting, Active Response and firewall hardening are organized under [`screenshots/`](screenshots/README.md).

## Custom Wazuh rule mapping

| Rule | Level | Detection |
|---|---:|---|
| `100500` | 0 | Base SafeLine access log |
| `100501` | 7 | HTTP 403 forbidden |
| `100502` | 8 | HTTP 468 challenge response |
| `100503` | 5 | HTTP 502 backend gateway error |
| `100504` | 10 | HTTP 403 from specifically authorized lab test IP |

The decoder captures HTTP status and source IP from the access log. **An HTTP 403 by itself is not proof of XSS or SQL injection**; specific attack categories are evidenced separately in SafeLine attack records.

## Verified results

| Test | Observed result |
|---|---|
| Normal request through WAF (`:80`) | HTTP 200 |
| XSS test through WAF | HTTP 403; SafeLine XSS event |
| SQL injection test | SafeLine SQL injection event blocked |
| Rate-limit test | Anti-Bot challenge triggered |
| SafeLine denylist | Authorized test IP blocked with 403 |
| Wazuh SIEM | Rule `100504`, level 10, HTTP 403 logged |
| Wazuh Active Response | Historical block and unblocking events, ~60 s interval |
| Direct backend access from Kali (`:8080`) | Connection timeout |
| Firewall service | Enabled, active; DROP rule survived reboot |

## Reproducing the test lab

This is documentation of a local authorized lab, not a public deployment guide. Backend HTTP service was started manually:

```bash
cd ~/safeline-web
python3 -m http.server 8080 --bind 10.157.244.172
```

The address is lab-specific and may change with the VM network. SafeLine reverse proxies to the backend at `10.157.244.172:8080`; a systemd firewall service prevents access on port 8080 from non-loopback interfaces. The screenshot evidence shows the lab configuration; adapt addresses only in your own authorized environment.

## Important limitations

- Wazuh receives **access logs**, not native structured SafeLine attack-event data.
- Automatic Wazuh IP blocking was demonstrated and then disabled; current protection of backend port 8080 is a separate persistent firewall rule.
- The Python backend is manually started and may produce HTTP 502 via the WAF until started.
- Rate-limit challenges do not establish standalone bot classification.
- This is a private, authorized virtual lab; it is not production hardened. HTTP was used for testing.

## Author

Sangana Raja Sekhar Reddy — B.Tech Computer Science and Engineering, aspiring SOC Analyst.

## Ethics

All security testing was performed in a controlled, authorized environment. No production services were targeted.
