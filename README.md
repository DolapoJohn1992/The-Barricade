# 🛡️ The Barricade

## 📌 Project Overview
The Barricade is a cybersecurity-focused project designed to simulate firewall configuration, system hardening, and incident response workflows in a controlled environment. It demonstrates practical skills in Linux security, system auditing, and defensive operations.

---

## 🎯 Objectives
- Configure and test firewall rules
- Analyze system logs and security events
- Practice secure file handling and system isolation
- Simulate real-world defensive cybersecurity scenarios

---

## ⚙️ Technical Stack

- **Operating System:** Ubuntu Linux  
- **Tools:** Nikto, Bash, Git, GitHub  
- **Environment:** VirtualBox, VS Code  

---

## 🔄 Project Phases

### 1. Target Provisioning
A local intentionally vulnerable web server was deployed to simulate a real-world attack surface.

### 2. Automated Scanning
Nikto was used to perform a full vulnerability scan, generating baseline security findings across exposed services.

### 3. Strategic Triage
All scan results were reviewed and filtered to remove false positives and low-risk noise, focusing only on meaningful security issues.

### 4. Risk Prioritization
A risk-based model was applied:

**Risk Score = Likelihood × Impact**

This ensured prioritization of:
- Public-facing vulnerabilities
- Data exposure risks
- Exploitable misconfigurations

rather than purely theoretical CVSS severity.

---

## 📊 Key Outcome
From 20 initial findings, the top 5 critical vulnerabilities were identified and prioritized for remediation based on business impact and exploitability.

---

## 📁 Portfolio Artifacts
This repository includes:

- `remediation_plan.md` → Final prioritized remediation strategy
- `scan_results.txt` → Raw Nikto vulnerability scan output
- `triage_notes.md` → Analysis and filtering notes

---

## 🚀 Value Demonstrated
- Real-world vulnerability triage workflow
- Security prioritization using risk-based thinking
- Hands-on experience with web application scanning
- Ability to translate technical findings into business risk decisions

---

## 👤 Author
Dolapo John
