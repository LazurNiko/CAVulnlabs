# Jangow — OWASP Top 10 Category Mapping
 
| OWASP Category | Finding | Description |
|---|---|---|
| **A03:2021 — Injection** | Command Injection via the `buscar=` parameter | This occurs when user-supplied data (like `pwd` or `ls`) is sent to an interpreter as part of a command without proper validation. |
| **A07:2021 — Identification and Authentication Failures** | Exposed Credentials in the `.backup` file | Storing plaintext passwords (`abygurl69`) in accessible files allows attackers to bypass authentication. |
| **A05:2021 — Security Misconfiguration** | Insecure FTP & Apache configurations | Using unencrypted protocols like FTP and leaving default/unsecured services active creates easy entry points. |
| **A06:2021 — Vulnerable and Outdated Components** | Old Kernel Version (4.4.0-31-generic) | Running software with known, unpatched vulnerabilities (like the kernel exploit used for root access). |
| **A01:2021 — Broken Access Control** | Hidden `.backup` file and directory listing | Failure to restrict access to sensitive files or directories allows attackers to discover and exploit internal data. |