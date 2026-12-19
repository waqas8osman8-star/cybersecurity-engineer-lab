# Cybersecurity Engineer Lab

Six simulated security engineering labs set in a fictional company called
Northgate Labs. The topics are home-lab architecture, vulnerability
management, firewall rules, cloud misconfigurations, Python log parsing,
and web app security.

Everything here is simulated. The hosts, findings, and network are made up,
and this is practice for junior security roles, not production experience.
I built it with AI help: I designed the labs, directed the build, and
tested every exercise myself.

## The six labs

1. Home-lab architecture. Designed an isolated virtual lab with snapshots
   and known-good baselines so testing never touches production.
2. Vulnerability management. Assessed five findings, prioritized them by
   severity and exploitability, remediated them, and verified the fixes
   with follow-up scans.
3. Network security. Wrote a default-deny firewall ruleset that blocks
   port scanning while still allowing legitimate SSH.
4. Cloud security. Found and fixed four misconfigurations: public storage
   exposure, open SSH, wildcard IAM permissions, and logging gaps.
5. Python automation. Wrote a log parser script to pull out and summarize
   security events.
6. Web app security. Found a Cross-Site Scripting (XSS) vulnerability,
   fixed it, and retested to verify the fix worked.

The same ideas come up in every lab: least privilege, network isolation,
verify after you fix, and write findings down clearly enough that another
engineer can act on them.
