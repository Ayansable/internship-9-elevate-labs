# internship-9-elevate-labs
Network Vulnerability Scanning

## 🛠 Tools Used

* **Nmap (Network Mapper)** – Network discovery and security auditing
* **Masscan (Alternative)** – High-speed port scanning for large networks
* **Operating System:** Linux / Kali Linux (recommended)

---

## 🎯 Objectives

* Scan a local network to identify live hosts
* Detect open and closed ports
* Enumerate running services and versions
* Identify operating systems
* Analyze potential vulnerabilities
* Save and document scan results
* Interpret security risks responsibly

---

## 🔍 Methodology

### 1️⃣ Scan Local Network (Host Discovery)

Identify active devices on the network:

```bash
nmap -sn 192.168.1.0/24
```

### 2️⃣ Identify Open Ports

Discover open ports on a target system:

```bash
nmap 192.168.1.10
```

### 3️⃣ Service Enumeration

Detect running services and versions:

```bash
nmap -sV 192.168.1.10
```

### 4️⃣ Operating System Detection

Identify the target operating system:

```bash
nmap -O 192.168.1.10
```

### 5️⃣ Vulnerability Analysis (Safe & Ethical)

Identify known vulnerabilities using Nmap scripts:
```bash
nmap --script vuln 192.168.1.10```
### 6️⃣ Save Scan Results
Store results for reporting and analysis:

```bash
nmap -sV -O 192.168.1.10 -oA scan_results
```
---
## 📊 Sample Findings

| IP Address   | Open Ports | Services  | OS    |
| ------------ | ---------- | --------- | ----- |
| 192.168.1.10 | 22, 80     | SSH, HTTP | Linux |

---## ⚠️ Risk Interpretation

* **Open SSH Port:** Risk of brute-force attacks if weak credentials are used
* **Outdated Services:** May contain known vulnerabilities (CVEs)
* **Unused Open Ports:** Increase attack surface


⭐ If you find this project useful, feel free to star the repository!
