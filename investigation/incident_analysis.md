# Incident Analysis — Suspicious SSH Activity

## Summary
A SOC alert reported multiple failed SSH login attempts against scanme.nmap.org (45.33.32.156) on port 22 within a short time window.

## Evidence Observed
 10 failed login attempts total
 Two source IPs involved:
   203.0.113.10 (5 failures)
   198.51.100.99 (5 failures)
 Target service: SSH (22/tcp)

## Likely Technique
**Brute-force attempt** (repeated authentication failures in a short window).

## Impact Assessment
 No proof of successful login in this dataset
 Risk: account compromise if weak credentials exist

## Recommended SOC Actions
1. Confirm whether any logins succeeded (check auth logs / SIEM).
2. Temporarily block the source IPs at firewall (if authorized).
3. Enforce strong password policy + MFA for SSH (where possible).
4. Disable password auth and require SSH keys (best practice).
5. Create a monitoring rule for repeated failures (threshold alert).

## Severity (My Assessment)
**Medium** — attempted unauthorized access with repeated failures.
