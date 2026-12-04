# Hi, I'm Taine

*“The only truly secure system is one that is powered off, cast in a block of concrete and sealed in a lead-lined room with armed guards - and even then I have my doubts.”* - Gene Spafford

I build security tools that work end-to-end - scanners that scan, detection systems that detect, attacks that break things.

## Pinned

**[fuzzer](https://github.com/eniat/fuzzer)** - crawls a target, fuzzes every endpoint it finds, flags SQLi/XSS/path traversal, and uses an LLM to cut noise out of the wordlist.

**[probe-goblin](https://github.com/eniat/probe-goblin)** - automated first-pass web app checks for pentesters: security headers, cookies, TLS, CORS, clickjacking, exposed files, and outdated JS libraries matched to CVEs.

**[port-goblin](https://github.com/eniat/port-goblin)** - nmap scan and triage for infrastructure tests: full TCP and top UDP scans (or imported results), read-only quick-win checks, and service versions matched to CVEs with KEV, EPSS, Exploit-DB, and Metasploit coverage.

**[apiary](https://github.com/eniat/apiary)** - self-scaling honeypot infrastructure: Docker honeypots that spin up on demand, with network virtualisation steering attacker traffic into them and monitoring that captures what attackers do once inside.

**[recon-mapper](https://github.com/eniat/recon-mapper)** - maps external attack surface: certificate-transparency subdomains, Nmap service scanning, NVD CVE correlation, and an interactive risk-scored graph.

**[attack-detection-and-response](https://github.com/eniat/attack-detection-and-response)** - a SOC platform that catches password spray, impossible travel, and MFA fatigue, then maps the response to MITRE ATT&CK.

## Also here

Attack detection for industrial control systems, attacks on machine learning models (poisoning, evasion, prompt injection), a cryptographic voting system with a full threat model, and CVE risk analysis across UK sectors using CVSS and EPSS.
