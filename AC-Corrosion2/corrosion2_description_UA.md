# Corrosion: 2 — CTF Walkthrough

> **Платформа:** VulnHub  
> **Ціль:** Corrosion: 2 
> **Рівень складності:** Середній (Medium)  
> **Основні напрямки:** Web Enumeration, ..., ..., Privilege Escalation  
> **Мета:** Отримати root-доступ до цільової машини та прочитати фінальний флаг.

---

## 1. Розвідка (Reconnaissance)

### 1.1 Виявлення цільової машини

На першому етапі було проведено пошук активних пристроїв у локальній віртуальній мережі.

```bash
sudo netdiscover -r 192.168.56.0/24
```

*Примітка: IP-адреси атакуючої та цільової машин можуть відрізнятися залежно від конфігурації мережі.*

**Результат:** Цільову машину було виявлено за IP-адресою `192.168.56.111`.

### 1.2 Сканування портів та визначення сервісів

Наступним кроком було сканування портів з визначенням версій запущених сервісів.

```bash
sudo nmap -sV -p- 192.168.56.111
```

**Результати сканування:**

```text
22/tcp   open  ssh     OpenSSH 8.2p1 Ubuntu 4ubuntu0.3 (Ubuntu Linux; protocol 2.0)
80/tcp   open  http    Apache httpd 2.4.41 ((Ubuntu))
8080/tcp open  http    Apache Tomcat 9.0.53
```

---

## 2. Дослідження веб-додатку (Web Enumeration)

То проведемо дослідження структури вебсайту та проведемо пошук файлів за допомогою **gobuster**:
```sh
gobuster dir --url http://192.168.56.111:8080/ -w /usr/share/wordlists/dirbuster/directory-list-2.3-small.txt -x php,txt,html,js,zip
```

![gobuster](/AC-Corrosion2/src/gobuster.png)

Знайшли readme.txt, де зазаначається що пароль користувача randy схований десь на сервері:

![readme.txt](/AC-Corrosion2/src/readmetxt.png)

Також виявлено архів backup.zip, але при спробі розпакувати вимагається пароль:

![unzip backup.zip](/AC-Corrosion2/src/backupzip.png)

Спробуємо brute force за словником за допомогою утиліти **fcrackzip**:
```sh
fcrackzip -D -p /usr/share/wordlists/rockyou.txt -u backup.zip
```
![fcrackzip](/AC-Corrosion2/src/fcrackzip.png)

**Результат**:

Знайдено пароль від архіву:
```text
@administrator_hi5
```
При розпакуванні архіву знаходимо файли:
```text

```
У файлі **tomcat-users.xml** знаходимо паролі адміністратора від вебсервера:

![tomcat-users.xml](/AC-Corrosion2/src/admin-gui.png)

```text
<role rolename="manager-gui"/>
<user username="manager" password="melehifokivai" roles="manager-gui"/>

<role rolename="admin-gui"/>
<user username="admin" password="melehifokivai" roles="admin-gui, manager-gui"/>

```
Спробуємо ввести отримані логін пароль користувача manager на сторінці **192.168.56.111:8080/manager**:
```text
login: manager
password: melehifokivai
```
**Результат**:

Успішний логін:

![Web page on port 80](/AC-Corrosion2/src/managerlogin.png)


### 2.1 

![...](/AC-Corrosion2/src/)





---

## 3. Аналіз HTTP-запиту



---

## 4. ......



---

### 4.1 ......



---

### 4.2 ......



---

### 4.3 ......



---

## 5. .......



---

## n. Отримання Root Flag

Переходимо до директорії `/root/` та отримуємо фінальний флаг.

![Root flag](/AC-corrosion2/src/)


**Фінальний флаг успішно отримано. CTF завершено.**

---

## 10. Висновок (Conclusion)

### Підсумок Attack Path

| Етап | Результат |
|---|---|
| Reconnaissance | Виявлено IP-адресу цільової машини та проведено сканування портів |
| Enumeration | Виявлено HTTP-сервіси на портах 80 та 8000 |
| Web Analysis | Досліджено веб-додаток Chronos та його JavaScript-запити |
| ... | ... |
| Initial Exploitation | ... |
| Initial Access | ... |
| Vulnerability Discovery | CVE? |
| Exploitation | ... |
| Privilege Escalation | ...vulnerabilities? |
| Root Access | ... |
| Post-Exploitation | Отримано та декодовано фінальний флаг |

### Продемонстровані навички (Key Skills)

- Network Reconnaissance та сканування портів за допомогою Nmap.
- Web Application Enumeration.
- ...
- ...
- ...
- ...
- ...
- ...
- Linux Filesystem Enumeration.
- ...
- CVE Research та Exploit Analysis.
- ...
- Linux Privilege Escalation через некоректну ...?
- GTFOBins-based privilege escalation...?
- ...

---

**Статус CTF: Completed — Root Access Obtained.**
