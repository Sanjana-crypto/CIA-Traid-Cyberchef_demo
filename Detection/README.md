# 🔍 Demo 4: Detection and Incident Response – Log Analysis

## 🎯 Objective
To identify suspicious login activities by analyzing SSH logs using CyberChef.

---
## What is Log Analysis?

Log analysis is the process of examining system and authentication logs to identify suspicious activities, security incidents and possible attacks.

Security analysts use log analysis to detect unusual login attempts and investigate potential threats.

## Input – Sample SSH Logs

The following sample logs represent failed and successful SSH login attempts.

All IP addresses used in this demonstration belong to reserved documentation ranges and are not real attacker addresses.

```text
Dec 12 10:01:01 server sshd: Failed password for admin from 203.0.113.45
Dec 12 10:01:03 server sshd: Failed password for admin from 203.0.113.45
Dec 12 10:01:05 server sshd: Failed password for root from 203.0.113.45
Dec 12 10:01:07 server sshd: Failed password for admin from 203.0.113.45
Dec 12 10:01:09 server sshd: Failed password for user from 203.0.113.45
Dec 12 10:01:11 server sshd: Failed password for admin from 203.0.113.45
Dec 12 10:02:15 server sshd: Failed password for sanjana from 198.51.100.7
Dec 12 10:02:40 server sshd: Accepted password for sanjana from 198.51.100.7
```

## ⚙️ Recipe – CyberChef



1. **Filter** – Set Delimiter to `Line feed` and Regex to `Failed`. This keeps only failed logins.
2. **Extract IP addresses** – Extract IPv4 addresses from the filtered logs.
3. **Sort** – Arrange the extracted IP addresses.
4. **Unique** – Enable `Display count` to count IP occurrences.

---

**Recipe Flow:** Extract IP addresses → Sort → Unique

---

## 📸 Screenshots

![Detection Demo](Detection.png)

---

## 📊 Output Analysis

| 🌐 IP Address | 🔢 Occurrences |
|---|---:|
| `203.0.113.45` | 6 |
| `198.51.100.7` | 2 |

- 🚨 `203.0.113.45` appears 6 times, indicating repeated login activity.
- 🔐 `198.51.100.7` appears 2 times (one failed and one successful login).

## 🛡️ Incident Response – Six Steps

1. 📝 **Prepare:** Configure logging and alert rules.
2. 🔍 **Detect:** Identify repeated failed login attempts.
3. 🚧 **Contain:** Block the suspicious IP.
4. 🧹 **Eradicate:** Reset affected passwords.
5. 🔄 **Recover:** Restore normal service.
6. 📚 **Learn:** Implement rate limiting and MFA.

## 💡 Key Takeaways

- 📂 Log analysis helps identify suspicious activities.
- ⚠️ Repeated login failures may indicate brute-force attempts.
- 🌐 IP frequency analysis supports threat detection.
- 🖥️ SIEM tools help automate monitoring and alerts.

**🛠️ Tools Used:** CyberChef | SSH Logs | Log Analysis



- Incident response helps security teams investigate, contain and recover from attacks.

---

**Tools Used:** CyberChef | SSH Logs | Log Analysis | IP Extraction

**Domain:** Cybersecurity – Detection and Incident Response
