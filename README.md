# CAVulnlabs
 
A collection of step-by-step walkthroughs (write-ups) of vulnerable virtual machines and CTF challenges hosted on [VulnHub](https://www.vulnhub.com/), created for educational purposes.
 
Each write-up documents the penetration testing process, from reconnaissance and enumeration to initial access, exploitation, privilege escalation, and flag retrieval, where applicable. The walkthroughs include commands, screenshots, technical analysis, and explanations of the techniques used.
 
> 🚧 **This repository is a work in progress.** New write-ups and labs are added gradually.
 
---
 
## Contents
 
| Lab | Description | Difficulty |
|-----|-------------|-----------|
| [AC-cybersploit](./AC-cybersploit/) | Walkthrough of the Cybersploit vulnerable machine | Easy |
| [AC-deathnote](./AC-deathnote/) | Walkthrough of the Death Note vulnerable machine | Easy |
| [AC-Matrix-breakout-2](./AC-Matrix-breakout-2/) | Walkthrough of the Matrix-Breakout: 2 machine | Easy |
| [AC-Bob](./AC-Bob/) | Walkthrough of the Bob vulnerable machine | Easy/Medium |
| [AC-C0lddBox](./AC-C0lddBox/) | Walkthrough of the C0lddBox vulnerable machine | Easy |
| [AC-HackMePlease](./AC-HackMePlease/) | Walkthrough of the HackMePlease vulnerable machine | Easy/Medium |
| [AC-ICA1](./AC-ICA1/) | Walkthrough of the Project ICA: 1 machine | Easy |
| [AC-Chronos](./AC-Chronos/) | Walkthrough of the Chronos: 1 machine | Medium |
| [AC-Corrosion2](./AC-Corrosion2/) | Walkthrough of the Corrosion: 2 machine | Medium |
| [AC-MoneyBox](./AC-MoneyBox/) | Walkthrough of the MoneyBox machine | Easy |
| [AC-LazySysAdmin](./AC-LazySysAdmin/) | Walkthrough of the LazySysAdmin: 1 machine | Easy / Medium |
| [AC-Jangow](./AC-Jangow/) | Walkthrough of the Jangow: 1.0.1 machine | Easy |
| [AC-Vikings1](./AC-Vikings1/) | Walkthrough of the Vikings: 1 machine | Medium |
| [AC-DoubleTrouble](./AC-DoubleTrouble/) | Walkthrough of the DoubleTrouble: 1 machine | Medium |
 
---
 
## Repository Structure
 
```text
CAVulnlabs/
├── README.md
├── AC-cybersploit/
├── AC-deathnote/
├── AC-Matrix-breakout-2/
├── AC-Bob/
├── AC-C0lddBox/
├── AC-HackMePlease/
├── AC-ICA1/
├── AC-Chronos/
├── AC-Corrosion2/
├── AC-MoneyBox/
├── AC-LazySysAdmin/
├── AC-Jangow/
├── AC-Vikings1/
└── AC-DoubleTrouble/
 
```
 
---
 
## Topics Covered
 
- Network reconnaissance and host discovery (`netdiscover`, `nmap`)
- Port scanning and service enumeration
- Web application enumeration and analysis
- Discovering hidden resources (`dirb`, `gobuster`, `robots.txt`, HTML source analysis)
- HTTP request analysis and manipulation (Burp Suite)
- Data encoding and decoding (Base64, Base58, binary)
- Password cracking and authentication testing (`hydra`, `wpscan`, where applicable)
- Initial access and remote shell exploitation
- Vulnerability research and exploit analysis
- Linux privilege escalation
- Exploiting misconfigured permissions and vulnerable services
- CVE identification and exploitation
- Flag discovery and retrieval
- Post-exploitation analysis
 
---
 
## Tools
 
Kali Linux, VirtualBox, Nmap, Netdiscover, Dirb, Gobuster, fcrackzip, Burp Suite, Hydra, WPScan, MySQL, GCC, CyberChef, Netcat, and other tools used throughout individual labs.
 
---
 
## Lab Environment
 
All vulnerable machines are hosted locally in **VirtualBox** using an isolated Host-Only network (e.g., `192.168.x.x/24`).
 
Kali Linux is used as the primary penetration testing environment.
 
IP addresses, configurations, and tool outputs shown in individual write-ups may differ depending on the network configuration and lab setup.
 
---
 
## How to Use
 
1. Download the vulnerable machine image from the source linked in the corresponding write-up.
2. Import or configure the machine in VirtualBox.
3. Set up an isolated Host-Only network connecting the target machine and Kali Linux.
4. Start the target machine and identify its IP address.
5. Follow the walkthrough, reproducing the commands and analyzing the results.
 
---
 
## Disclaimer
 
These materials are provided **for educational purposes only** and are intended for use in authorized, isolated laboratory environments.
 
The techniques described in these write-ups must only be used against systems you own or have explicit authorization to test.
 
The author assumes no responsibility for misuse of the information provided.
 
---
 
## Acknowledgments
 
Thanks to the creators of the vulnerable machines and the [VulnHub](https://www.vulnhub.com/) community for providing accessible environments for learning and practicing penetration testing.