# Jangow — MITRE ATT&CK Mapping
 
| Tactic | Technique (ID) | Specific Action in Jangow 1.0.1 |
|---|---|---|
| **Reconnaissance** | Active Scanning (T1595) | Using Nmap to identify open ports (21, 80) and services. |
| **Reconnaissance** | Search Victim-Owned Websites (T1594) | Browsing the web server and using Gobuster to find directories like `/site/`. |
| **Execution** | Command and Scripting Interpreter (T1059) | Executing system commands (like `pwd` and `ls`) via the unsecured `buscar=` URL parameter. |
| **Credential Access** | Unsecured Credentials (T1552) | Discovering plaintext credentials (`jangow01:abygurl69`) inside a hidden `.backup` file. |
| **Lateral Movement** | Exploitation of Remote Services (T1210) | Using the leaked credentials to gain access via the FTP service. |
| **Privilege Escalation** | Exploitation for Privilege Escalation (T1068) | Using a Linux Kernel exploit (CVE-2017-16995) to jump from a standard user to root access. |
| **Discovery** | System Information Discovery (T1082) | Running LinPEAS to gather details about the OS and kernel version. |