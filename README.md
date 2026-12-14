# CIA-Traid-Cyberchef_demo
Hands-on CyberChef demo for Security Concerns in Big Data: SHA-256 integrity, AES confidentiality, MD5 vs bcrypt credential theft, and log-based brute-force detection. All data is fake.

# 🛡️ Security Concerns in Big Data: Hands-on CIA Triad Demos

<div align="center">

![Topic](https://img.shields.io/badge/Topic-Security_Concerns-00d4ff?style=for-the-badge&logo=hackthebox&logoColor=white)
![Big Data](https://img.shields.io/badge/Big_Data-Security-0E9488?style=for-the-badge)
![CIA Triad](https://img.shields.io/badge/CIA-Triad-0F2444?style=for-the-badge)
![CyberChef](https://img.shields.io/badge/Tool-CyberChef-F55036?style=for-the-badge)
![SHA-256](https://img.shields.io/badge/Integrity-SHA--256-4285F4?style=for-the-badge)
![AES](https://img.shields.io/badge/Confidentiality-AES-3776AB?style=for-the-badge)
![SOC](https://img.shields.io/badge/Detection-Log_Analysis-FF4B4B?style=for-the-badge)

**Live, hands-on demonstrations of the CIA triad, common threats and security controls for Big Data systems, built for the module Data Governance, Ethics and Responsible AI.**

</div>

> ⚠️ All data, passwords, keys and logs in this repository are **fake** and used only for learning.

---

## 📌 Why Big Data is a security target

- **Valuable:** customer, financial and health data stored in one place
- **Huge attack surface:** high volume, velocity and variety mean many entry points
- **Distributed storage:** many nodes (Hadoop, cloud) that all need protection
- **Third-party sharing:** data moves between vendors and tools

## 🔺 1. The CIA Triad

The CIA triad is a basic model for protecting information systems.

| Principle | Meaning | Example |
|---|---|---|
| **Confidentiality** | Only authorised people can view data | A college portal keeps marks private |
| **Integrity** | Data stays correct and unaltered | Marks cannot be changed secretly |
| **Availability** | Systems and data are accessible when needed | The portal stays up on result day |

<div align="center">

![CIA Triad](images/cia-triad.svg)

</div>

## 🧪 Demo overview

| # | Demo | Concept | Tool |
|---|---|---|---|
| 1 | SHA-256 hashing | Integrity | CyberChef |
| 2 | AES encrypt / decrypt | Confidentiality | CyberChef |
| 3 | MD5 vs bcrypt | Credential theft | CyberChef |
| 4 | Log analysis | Detection and incident response | CyberChef |
| - | Backups, replication, load balancing | Availability | Slides |

*(Demo steps and screenshots are added below.)*
