# LazySysAdmin: 1 — Step-by-Step CTF Walkthrough

> **Platform:** VulnHub  
> **Target:** LazySysAdmin: 1  
> **Difficulty:** Easy / Medium  
> **Main Topics:** Network Enumeration, SMB Enumeration, Web Enumeration, Credential Discovery, SSH Access, Privilege Escalation  
> **Objective:** Obtain initial access to the target system and escalate privileges to `root`.

---

## Table of Contents

1. [Reconnaissance](#1-reconnaissance)
   - 1.1 Target Discovery
   - 1.2 Port Scanning and Service Enumeration
2. [SMB Enumeration](#2-smb-enumeration)
   - 2.1 SMB Configuration Analysis
   - 2.2 Listing Available SMB Shares
   - 2.3 Downloading and Analyzing Files
3. [Credential Discovery](#3-credential-discovery)
   - 3.1 Analyzing `deets.txt`
   - 3.2 Analyzing the WordPress Configuration
   - 3.3 Testing MySQL Access
4. [Initial Access](#4-initial-access)
5. [System Privilege Enumeration](#5-system-privilege-enumeration)
6. [Privilege Escalation](#6-privilege-escalation)
7. [Obtaining the Root Flag](#7-obtaining-the-root-flag)
8. [Attack Path Summary](#8-attack-path-summary)
9. [Skills and Tools Demonstrated](#9-skills-and-tools-demonstrated)
10. [Conclusion](#10-conclusion)

---

## 1. Reconnaissance

### 1.1 Target Discovery

To identify active hosts on the local virtual network, we use `netdiscover`.

```bash
sudo netdiscover -r 192.168.56.0/24
```

**Result:**

The target machine was discovered at the following IP address:

```text
Target IP: 192.168.56.114
```

> **Note:** The IP addresses of the attacker and target machines may differ depending on the virtual network configuration. In this scenario, Kali Linux uses `192.168.56.108`, while the target machine uses `192.168.56.114`.

### 1.2 Port Scanning and Service Enumeration

To identify open TCP ports, determine service versions, and run default Nmap NSE scripts, we perform a full TCP port scan.

```bash
sudo nmap -sC -sV -p- 192.168.56.114
```

![Nmap scan results](./src/nmap.png)

**Scan results:**

| Port | Service | Detected Version / Information |
|---|---|---|
| 22/tcp | SSH | OpenSSH 6.6.1p1 Ubuntu |
| 80/tcp | HTTP | Apache 2.4.7, Silex 2.2.7 |
| 139/tcp | NetBIOS | Samba 3.x–4.x |
| 445/tcp | SMB | Samba 4.3.11-Ubuntu |
| 3306/tcp | MySQL | MySQL, unauthorized |
| 6667/tcp | IRC | InspIRCd |

Additional information obtained through NSE scripts:

- HTTP title: `Backnode`.
- Four directories excluded from search engine indexing were found in `robots.txt`: `/old/`, `/test/`, `/TR2/`, and `/Backnode_files/`.
- SMB workgroup: `WORKGROUP`.
- NetBIOS hostname: `LAZYSYSADMIN`.
- IRC server: `Admin.local`.
- Target network interface MAC address: `08:00:27:FE:4D:FF` (Oracle VirtualBox).

**Analysis:**

Three services are particularly interesting and require further investigation:

1. **SMB (139/445)** — check for anonymous access and available network shares.
2. **HTTP (80)** — investigate the web server, directories, and configuration files.
3. **MySQL (3306)** — examine database accessibility and possible authentication restrictions.

The `LAZYSYSADMIN` identifier obtained through SMB also confirms the target machine's hostname.

---

## 2. SMB Enumeration

### 2.1 SMB Configuration Analysis

The Nmap scan returned the following SMB security information:

```text
smb-security-mode:
  account_used: guest
  authentication_level: user
  message_signing: disabled

smb2-security-mode:
  3.1.1:
  Message signing enabled but not required
```

These results indicate that:

- The `guest` account was used during SMB enumeration.
- Message signing is disabled for SMB1.
- Message signing is enabled but not required for SMB2/3.

These settings do not, by themselves, prove the existence of an exploitable vulnerability. However, they provide a reason to investigate the available access permissions further.

We use `enum4linux` to gather information about the SMB service, users, and available shares:

```bash
enum4linux -a 192.168.56.114
```

![enum4linux scan results 1](./src/enumforlinux_togie.png)

**Result:** The local username `togie` was identified during SMB enumeration.

### 2.2 Listing Available SMB Shares

To retrieve the list of available network shares, we check whether an anonymous connection is permitted:

```bash
smbclient -L //192.168.56.114 -N
```

![Available SMB shares](./src/shares.png)

**Result:** An interesting share named `share$` was discovered.

### 2.3 Downloading and Analyzing Files

We attempt to connect to the `share$` resource without providing a password and retrieve its contents:

```bash
smbclient //192.168.56.114/share$ -N
```

Once connected, execute the following commands:

```text
ls
recurse ON
prompt OFF
mget *
```

![Downloading files through smbclient](./src/sharesMget.png)

**Result:** Access to the SMB share was successful. The following files and directories were available:

```text
wordpress/
Backnode_files/
wp/
deets.txt
robots.txt
todolist.txt
apache/
index.html
info.php
test/
old/
```

The most interesting items are:

- `deets.txt` — potentially contains credentials.
- `todolist.txt` — may contain information about system configuration or administrative tasks.
- `wordpress/` and `wp/` — web application directories.
- `info.php` — a PHP file that may disclose information about the server.
- `robots.txt` — lists directories excluded from search engine indexing.

These files provide useful information for the next stage of credential discovery.

---

## 3. Credential Discovery

### 3.1 Analyzing `deets.txt`

First, we inspect the `deets.txt` file retrieved from the SMB share.

```bash
cat deets.txt
```

![Contents of deets.txt](./src/deettxt.png)

**Result:** The password `12345` was discovered in the file.

These credentials are worth testing against local services on the target system.

### 3.2 Analyzing the WordPress Configuration

During the investigation of the `wordpress` directory, we discovered the `wp-config.php` configuration file.

![Contents of wp-config.php](./src/wpconfig.png)

**Result:** The configuration file contained credentials used by WordPress to connect to the MySQL database:

- **Database user:** `Admin`
- **Database password:** The value discovered in `wp-config.php`.

This is an important finding because web application configuration files can contain credentials used to access backend databases.

### 3.3 Testing MySQL Access

We attempt to use the discovered credentials to connect to the MySQL server.

```bash
mysql -h 192.168.56.114 -u Admin -p --ssl-mode=DISABLED
```

Enter the password when prompted with `Enter password:`.

![Failed MySQL login attempt](./src/mysglLoginFailed.png)

**Result:** The remote connection failed. The server returned the following error:

```text
ERROR 1130 (HY000):
Host '192.168.56.108' is not allowed to connect to this MySQL server
```

**Analysis:**

The `ERROR 1130` message indicates that MySQL does not allow connections from the client's IP address, `192.168.56.108`.

MySQL access control is based not only on the username but also on the host or host pattern from which the connection is made.

Therefore, this error does not confirm that the password is incorrect. It indicates that remote access is restricted for the corresponding MySQL account.

Since the discovered MySQL credentials did not allow a remote connection, we continue the investigation using the password found in `deets.txt`.

---

## 4. Initial Access

In the previous stage, we discovered the password `12345` in `deets.txt` and identified the local username `togie` through SMB enumeration.

We now test access to the target system over SSH:

```bash
ssh togie@192.168.56.114
```

When prompted, enter the password:

```text
12345
```

![Successful SSH connection](./src/sshtogiesuccess.png)

**Result:** The SSH connection was successful. An interactive shell on the remote system was obtained under the `togie` account.

This confirms that the password discovered in `deets.txt` is valid for the `togie` SSH account.

Initial access to the target machine has now been achieved.

---

## 5. System Privilege Enumeration

After obtaining SSH access, we check the current user's identity and group memberships:

```bash
id
```

The command returns:

```text
uid=1000(togie) gid=1000(togie)
groups=1000(togie),4(adm),24(cdrom),27(sudo),
30(dip),46(plugdev),110(lpadmin),111(sambashare)
```

**Analysis:**

- `uid=1000` — the account is a regular local user.
- `adm` — membership in a group that typically has access to system logs.
- `sudo` — the user belongs to the administrative group.
- `sambashare` — membership in a group associated with Samba share access.

The user's membership in the `sudo` group is particularly interesting. We need to check the actual sudo permissions before drawing conclusions.

---

## 6. Privilege Escalation

### 6.1 Enumerating sudo Permissions

To check which commands the current user is allowed to execute with elevated privileges, we run:

```bash
sudo -l
```

![sudo -l results](./src/sudoLTogie.png)

The output is:

```text
Matching Defaults entries for togie on LazySysAdmin:
    env_reset, mail_badpass,
    secure_path=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin

User togie may run the following commands on LazySysAdmin:
    (ALL : ALL) ALL
```

**Analysis:**

The rule:

```text
(ALL : ALL) ALL
```

means that the `togie` user is allowed to execute any command as any user and group, including `root`.

These are excessively broad sudo permissions that effectively allow the user to obtain full administrative access to the system.

### 6.2 Obtaining Root Access

Since the user is allowed to execute any command through `sudo`, we use:

```bash
sudo -i
```

To verify the elevated privileges, execute:

```bash
echo "Hey, Lizard is a root!" >> proof1.txt
hostname && whoami && /bin/cat proof.txt
```

![Root access obtained](./src/root.png)

**Result:** An interactive shell with `root` privileges was obtained.

In this scenario, privilege escalation did not require exploiting a kernel vulnerability or a SUID binary. It was possible because the `togie` account had unrestricted sudo permissions.

---

## 7. Obtaining the Root Flag

After obtaining root access, navigate to the superuser's home directory:

```bash
cd /root
```

List its contents:

```bash
ls -la
```

Read the proof file:

```bash
cat /root/proof.txt
```

![Contents of proof.txt](./src/prooftxt.png)

**Result:** Access to `proof.txt` was obtained, confirming successful completion of the machine and root-level access.

---

## 8. Attack Path Summary

**Overall attack path:**

```text
Network Discovery
       |
       v
Nmap Full Port Scan
       |
       v
SMB Enumeration
       |
       v
Anonymous SMB Access
       |
       v
Access to share$
       |
       v
Download and Analysis of Files
       |
       +--------------------------+
       |                          |
       v                          v
   deets.txt                  wp-config.php
       |                          |
       v                          v
  Password: 12345             MySQL Credentials
       |                          |
       v                          v
  SSH Access                Remote MySQL Access
       |                    Denied (ERROR 1130)
       v
  User: togie
       |
       v
  sudo -l
       |
       v
  Unrestricted sudo Permissions
       |
       v
  sudo -i
       |
       v
  ROOT ACCESS
       |
       v
  /root/proof.txt
```

**Key compromise steps:**

1. Discovering open services using Nmap.
2. Identifying the accessible SMB share `share$`.
3. Downloading files through anonymous SMB access.
4. Discovering the user's password in `deets.txt`.
5. Obtaining SSH access as `togie`.
6. Identifying unrestricted sudo permissions.
7. Obtaining root access using `sudo -i`.
8. Accessing `/root/proof.txt`.

---

## 9. Skills and Tools Demonstrated

### 9.1 Skills Demonstrated

- **Network Reconnaissance** — identifying active hosts and open ports.
- **Service Enumeration** — identifying running services and their versions.
- **SMB Enumeration** — investigating Samba shares and testing anonymous access.
- **Web Configuration Analysis** — analyzing WordPress configuration files.
- **Credential Discovery** — locating credentials in accessible files.
- **SSH Authentication** — obtaining remote access to a Linux system.
- **Privilege Enumeration** — inspecting local user permissions.
- **Privilege Escalation** — obtaining root access through unrestricted sudo permissions.

### 9.2 Tools Used

| Tool | Purpose |
|---|---|
| `netdiscover` | Discovering active hosts on the local network |
| `Nmap` | Port scanning and service identification |
| `enum4linux` | Gathering SMB information |
| `smbclient` | Browsing and downloading SMB shares |
| `cat` | Inspecting text and configuration files |
| `MySQL Client` | Testing database connectivity |
| `SSH` | Obtaining remote access to the target system |
| `sudo` | Enumerating and using administrative privileges |

---

## 10. Conclusion

During the LazySysAdmin assessment, a complete investigation of the target Linux system was performed, starting with network reconnaissance and ending with root-level access.

Initial access was obtained through an incorrectly configured SMB share that allowed anonymous connections and file downloads. Analysis of the retrieved files revealed user credentials, which were subsequently used to authenticate over SSH.

During local system enumeration, we discovered that the `togie` account had unrestricted sudo permissions. This allowed us to obtain root access using the standard `sudo -i` command.

### Key Security Takeaways

- **Excessive SMB access:** Anonymous access to network shares can expose confidential files.
- **Insecure credential storage:** Passwords stored in accessible text files or configuration files can lead to system compromise.
- **Credential reuse:** A password discovered in one file provided access to another service.
- **Excessive sudo permissions:** Granting a regular user unrestricted sudo access effectively removes privilege separation.

This scenario demonstrates how a combination of network service misconfigurations, insecure credential storage, and excessive system privileges can lead to complete Linux system compromise.

---

**Platform:** VulnHub  
**Machine:** LazySysAdmin: 1  
**Status:** Completed  
**Result:** Root Access Obtained