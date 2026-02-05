# 🔐 Hack The Box – SMB (Tier 0)

## 📌 Overview
This repository documents my approach to solving the **SMB** machine on **Hack The Box (HTB)** under the **Starting Point – Tier 0** category.

The lab introduces **Server Message Block (SMB)** enumeration and highlights risks associated with **misconfigured file sharing services**.

> ⚠️ This write-up is for educational purposes only and was completed in a legal lab environment.

---

## 🎯 Objectives
- Enumerate SMB services
- Identify shared resources
- Access misconfigured network shares
- Understand common SMB security issues

---

## 🧠 What is SMB?
SMB (Server Message Block) is a protocol used for **file and printer sharing** across a network, mainly on Windows systems.

🚨 **Security risks**:
- Anonymous access to shares
- Weak permissions
- Exposure of sensitive files

---

## 🛠️ Tools Used
- **Nmap** – Port and service scanning
- **SMB client utilities**
- **Linux terminal (Kali Linux)**

---

## 🔍 Enumeration
- Open ports **139 and 445** were discovered
- SMB service was detected
- Anonymous access was permitted

This suggested weak access controls on shared resources.

---

## 🚪 Initial Access
- Connected to the SMB service without credentials
- Enumerated available shares
- Accessed publicly exposed files

---

## 🏁 Flag Capture
- Navigated the accessible share
- Located and retrieved the user flag

✅ Machine successfully completed.

---

## 📚 Key Lessons Learned
- SMB shares must be properly secured
- Anonymous access should be disabled
- Least privilege is critical in network services

---

## 🧩 Skills Practiced
- SMB enumeration
- Network share analysis
- Ethical hacking methodology
- Clear technical documentation

---

## 📸 Screenshots
Included screenshots:
- SMB enumeration results
- Share access
- Flag discovery

*(All sensitive details have been hidden.)*

---

## ✍️ Author
**Hackorama**  
Aspiring Ethical Hacker | Cybersecurity Learner

---
