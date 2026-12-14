# Cybersecurity Engineer Lab — Secure Network Build & Hardening

Simulated security-engineering practice across six labs, set in a fictional
company ("Northgate Labs"): home-lab architecture, vulnerability
management, firewall rules, cloud misconfigurations, Python log parsing,
and web-app security.

> **Lab work, simulated data.** Every host, finding, and network here is
> fictional. This is practice for junior security analyst / engineer roles,
> not production engineering experience.

> Built with AI assistance — I designed the labs, directed the build, and tested every exercise myself.

## What I practised — lab by lab

| Lab | Focus |
| --- | --- |
| 1 — Home-lab architecture | Isolated virtual lab design with snapshots and known-good baselines, so testing never touches production |
| 2 — Vulnerability management | Assessed and prioritized five findings by severity and exploitability, remediated, and verified fixes with follow-up scans |
| 3 — Network security | Default-deny firewall ruleset that blocks port-scanning while preserving legitimate SSH |
| 4 — Cloud security | Found and fixed four misconfigurations: public storage exposure, open SSH, wildcard IAM permissions, logging gaps |
| 5 — Python automation | Log-parser script to extract and summarize security events |
| 6 — Web-app security | Identified and remediated a Cross-Site Scripting (XSS) vulnerability, then retested to verify the fix |

## Principles throughout

Least-privilege access, network isolation, verify-after-fix, and documenting
findings so another engineer can act on them.
