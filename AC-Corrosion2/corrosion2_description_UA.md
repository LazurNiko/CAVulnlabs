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

**Результат:** Цільову машину було виявлено за IP-адресою `192.168.56.x`.

### 1.2 Сканування портів та визначення сервісів

Наступним кроком було сканування портів з визначенням версій запущених сервісів.

```bash
sudo nmap -sV 192.168.56.x
```

**Результати сканування:**

```text
...
...
```

У результаті сканування було виявлено *n* відкриті порти:

- **...** — ? (service?)
- **...** — ? (service?)
- **...** — ? (service?)

---

## 2. Дослідження веб-додатку (Web Enumeration)

### 2.1 Аналіз веб-додатку на порту 80

![Web page on port 80](/AC-Corrosion2/src/)



---

### 2.2 Аналіз вихідного коду сторінки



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
