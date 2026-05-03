# Network Diagnostics Script

## Overview
Bash script to diagnose network issues including DNS, latency, ports and HTTP status.

## Usage
```bash
./scripts/network-diagnose.sh [target]
```

## What it checks
| Check | Tool Used | What it detects |
|-------|-----------|-----------------|
| DNS Lookup | nslookup | Cannot resolve hostname |
| Latency | ping | Host unreachable, high latency |
| Port Scan | netcat | Closed/blocked ports |
| HTTP Status | curl | Server errors, redirects |

## Example Output - Healthy Host (github.com)



--- DNS Lookup ---
Address: 20.205.243.166
DNS: OK
--- Latency Test ---
4 packets transmitted, 4 received, 0% packet loss
rtt min/avg/max/mdev = 75.536/84.024/102.842/10.999 ms
Latency: OK
--- Port Scan ---
Port 22: OPEN
Port 80: OPEN
Port 443: OPEN
--- HTTP Status Check ---
HTTP Status: 301
HTTPS Status: 200

## Example Output - Broken DNS
--- DNS Lookup ---
DNS: FAILED - Cannot resolve invalidhost123.fake
--- Latency Test ---
Latency: FAILED - Host unreachable
--- Port Scan ---
Port 22: CLOSED
Port 80: CLOSED
Port 443: CLOSED
--- HTTP Status Check ---
HTTP: FAILED - No response
HTTPS: FAILED - No response

## Test Scenarios
| Scenario | Command | Expected Result |
|----------|---------|-----------------|
| Normal host | `./network-diagnose.sh google.com` | All checks pass |
| Broken DNS | `./network-diagnose.sh invalidhost123.fake` | All checks fail |
| GitHub | `./network-diagnose.sh github.com` | All ports open |
<img width="1919" height="1027" alt="Screenshot 2026-05-03 125233" src="https://github.com/user-attachments/assets/048b9611-9dce-40c8-93ca-98b4831d0140" />
<img width="1172" height="526" alt="Screenshot 2026-05-03 125907" src="https://github.com/user-attachments/assets/312cc070-e740-4b9d-af3c-672f84f68c66" />
<img width="1756" height="637" alt="Screenshot 2026-05-03 125926" src="https://github.com/user-attachments/assets/59c798b4-ee9a-4469-b32b-02040170c2ea" />

