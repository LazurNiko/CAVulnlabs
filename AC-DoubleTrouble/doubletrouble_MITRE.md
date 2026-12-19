#  MITRE ATT&CK Mapping — CTF *DoubleTrouble*

---

##  Phase 1 — Reconnaissance / Discovery

### 🔹 Виявлення хостів у мережі

**Дія:**

```bash
netdiscover -r 10.0.2.0/24
```

| MITRE Тактика | Техніка                   | ID    |
| ------------- | ------------------------- | ----- |
| Discovery     | Network Service Discovery | T1046 |

### Виявлення активних вузлів у локальній мережі за допомогою ARP-сканування.

---

### 🔹 Сканування портів та сервісів

**Дія:**

```bash
nmap -A -sV 10.0.2.14
```

| MITRE Тактика | Техніка                  | ID    |
| ------------- | ------------------------ | ----- |
| Discovery     | Network Service Scanning | T1046 |

### Виявлення відкритих портів, сервісів, версій ПЗ.

---

### 🔹 Перелік директорій вебсервера

**Дія:**

```bash
gobuster dir ...
dirb http://10.0.2.16
```

| MITRE Тактика | Техніка                      | ID    |
| ------------- | ---------------------------- | ----- |
| Discovery     | File and Directory Discovery | T1083 |

### Виявлення прихованих каталогів та ресурсів.

---

---

##  Phase 2 — Initial Access

### 🔹 Отримання облікових даних через стеганографію

**Дія:**

```bash
stegcracker doubletrouble.jpg
```

| MITRE Тактика     | Техніка               | ID    |
| ----------------- | --------------------- | ----- |
| Credential Access | Unsecured Credentials | T1552 |

### Отримання пароля з прихованих даних у файлі.

---

### 🔹 SQL Injection для доступу до бази даних

**Дія:**

```bash
sqlmap -r sql --dump
```

| MITRE Тактика     | Техніка                           | ID    |
| ----------------- | --------------------------------- | ----- |
| Initial Access    | Exploit Public-Facing Application | T1190 |
| Credential Access | Credentials from Web Application  | T1555 |

### Експлуатація SQL-інʼєкції для отримання логінів і паролів.

---

### 🔹 Вхід по SSH з викраденими обліковими даними

**Дія:**

```bash
ssh clapton@host
```

| MITRE Тактика    | Техніка               | ID        |
| ---------------- | --------------------- | --------- |
| Lateral Movement | Remote Services (SSH) | T1021.004 |

### Доступ до системи через легітимний сервіс.

---

---

##  Phase 3 — Execution / Persistence

### 🔹 Завантаження та виконання реверс-шеллу

**Дія:**

* Завантаження PHP reverse shell
* Виконання через уразливий qdPM

| MITRE Тактика | Техніка                                 | ID        |
| ------------- | --------------------------------------- | --------- |
| Execution     | Command and Scripting Interpreter (PHP) | T1059.004 |
| Persistence   | Web Shell                               | T1505.003 |

### Розміщення бекдору на вебсервері.

---

---

##  Phase 4 — Privilege Escalation

### 🔹 Escalation через sudo + awk

**Дія:**

```bash
sudo awk 'BEGIN { system("/bin/bash") }'
```

| MITRE Тактика        | Техніка                           | ID    |
| -------------------- | --------------------------------- | ----- |
| Privilege Escalation | Abuse Elevation Control Mechanism | T1548 |
| Execution            | Command and Scripting Interpreter | T1059 |

### Неправильна конфігурація sudo дозволяє виконувати довільні команди з root-правами.

---

### 🔹 Escalation через Dirty COW

**Дія:**

```bash
gcc exploit.c
./dirty
```

| MITRE Тактика        | Техніка                               | ID    |
| -------------------- | ------------------------------------- | ----- |
| Privilege Escalation | Exploitation for Privilege Escalation | T1068 |

### Експлуатація уразливості ядра Linux.

---

---

##  Phase 5 — Credential Access

### 🔹 Dump облікових даних з бази

**Дія:** SQLMap dump

| MITRE Тактика     | Техніка                          | ID    |
| ----------------- | -------------------------------- | ----- |
| Credential Access | Credentials from Password Stores | T1555 |

---

---

##  Phase 6 — Collection

### 🔹 Пошук флагів

**Дія:**

```bash
cat user.txt
cat root.txt
```

| MITRE Тактика | Техніка                | ID    |
| ------------- | ---------------------- | ----- |
| Collection    | Data from Local System | T1005 |

### Отримання цільових даних.

---

---

#  Зведена таблиця (коротка)

| Крок                  | Дія                | MITRE ID              |
| --------------------- | ------------------ | --------------------- |
| Network scan          | netdiscover / nmap | T1046                 |
| Directory brute-force | gobuster / dirb    | T1083                 |
| Steganography creds   | stegcracker        | T1552                 |
| SQL Injection         | sqlmap             | T1190                 |
| Dump credentials      | sqlmap             | T1555                 |
| SSH access            | ssh                | T1021.004             |
| Reverse shell         | PHP shell          | T1059.004 / T1505.003 |
| Sudo misconfig        | awk                | T1548                 |
| Kernel exploit        | Dirty COW          | T1068                 |
| Flag collection       | cat                | T1005                 |

---