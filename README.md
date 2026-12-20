# Progree-Cybersecurity-Task-2
Host and Network Vulnerability Assessment Lab using kali linux and metasploitable2.
# Task 2: Host and Network Vulnerability Assessment
# Project Overview
This project was completed as part of my Progree Cybersecurity Internship. It involved conducting a host and network vulnerability assessment in an isolated virtual lab using Kali Linux and Metasploitable 2.

# Lab Environment

| Component | Configuration |
|---|---|
| Attacker VM | Kali Linux |
| Target VM | Metasploitable 2 |
| Kali IP | 192.168.56.10 |
| Target IP | 192.168.56.20 |
| Network | VirtualBox Internal Network |

# Tools Used
- Nmap — host discovery, port scanning and service/version detection.
- Nikto — web server vulnerability and configuration assessment.
- VirtualBox — isolated virtual lab environment.

# Assessment Activities
1. Configured an isolated network between Kali Linux and Metasploitable 2.
2. Verified connectivity between the virtual machines.
3. Identified open TCP ports and running services using Nmap.
4. Performed service/version detection.
5. Conducted a web server assessment using Nikto.
6. Identified potential security weaknesses and prioritized remediation.

# Key Findings
- 30 open TCP ports identified in the full TCP scan.
- Legacy services including Telnet, FTP, rsh and rexec were exposed.
- An exposed bindshell listener was identified on TCP port 1524.
- Samba, Apache, PHP and database services showed legacy version information.
- Nikto identified directory indexing, information disclosure and missing security headers.

# Risk Prioritization
- Critical:Exposed bindshell listener on TCP/1524.
- High:Legacy remote-access services and excessive exposed services.
- High:Web-server information disclosure and directory indexing.
- Medium–High:Legacy software and potential CVE matches requiring further validation.

# Evidence
The repository contains:
- Nmap initial service scan.
- Nmap full TCP port scan.
- Additional service identification.
- Samba discovery results.
- Nikto web assessment results.
- Kali network interface configuration.
- Detailed Word vulnerability assessment report.

# Important Note
This assessment was conducted in an isolated educational lab. No exploitation or destructive testing was performed. Version-based CVE matches are treated as potential findings until package patch status and vulnerability conditions are verified.

## Author
Cybersecurity Intern — Progree Internship
.
