# 🍯 HoneyTrap — Live Honeypot Attack Monitor with AI Analysis

> A cybersecurity lab that captures real attacker behavior through a honeypot, analyzes it with AI, and delivers live reports directly to Telegram.

---

## 📌 Objective

The goal of this project is to build a controlled attack-and-monitor lab environment using three virtual machines. An attacker VM simulates real-world SSH brute-force attacks against a honeypot VM running Cowrie. A third VM running Parrot OS acts as the silent analyst — it monitors Cowrie logs in real time, enriches attack data with GeoIP location info, runs AI-powered analysis via Groq AI, and delivers a full structured report to a Telegram bot — all live, as the attack happens.

---

## 🧠 Skills Learned

- Setting up and configuring Cowrie SSH honeypot in an isolated virtual environment
- Redirecting real SSH traffic to a honeypot using `iptables` rules (persisted across reboots)
- Building fake filesystem environments to deceive and engage attackers
- Serving live log data securely over HTTP between VMs with firewall access control
- Scripting real-time log parsers and alert systems in Python
- Integrating Groq AI API for automated, intelligent attack analysis
- Using GeoIP tools to geolocate attacker IPs
- Connecting Python scripts to Telegram Bot API for live notifications
- Network testing with Nmap and traffic verification with `iptables`

---

## 🛠️ Tools Used

| Tool | Role |
|------|------|
| **Kali Linux VM 1** | Attacker machine — performs SSH brute-force attacks on the honeypot |
| **Kali Linux VM 2** | Honeypot machine — runs Cowrie to intercept and log attacker sessions |
| **Parrot OS VM** | Analysis machine — monitors logs, triggers alerts, and sends reports |
| **Cowrie** | SSH/Telnet honeypot that simulates a real server and logs all attacker commands |
| **Python** | Core scripting language used for the log monitor and alert system (`honeypotalert.py`) |
| **Groq AI** | Cloud AI API used to analyze attack patterns and generate human-readable threat summaries |
| **Telegram Bot** | Receives and displays live attack alerts with full AI analysis |
| **GeoIP Tools** | Resolves attacker IP addresses to physical locations (country, city, ISP) |
| **iptables** | Redirects real SSH traffic (port 22) to Cowrie (port 22222) and restricts HTTP log access |
| **Nmap** | Used to test and verify honeypot exposure from attacker perspective |

---

## 🔬 Lab Setup Overview

```
┌─────────────────┐        SSH Attack        ┌──────────────────────┐
│  Kali VM 1      │ ──────────────────────►  │  Kali VM 2           │
│  (Attacker)     │                          │  (Honeypot - Cowrie) │
└─────────────────┘                          └──────────┬───────────┘
                                                        │ HTTP (logs only)
                                                        ▼
                                             ┌──────────────────────┐
                                             │  Parrot OS VM        │
                                             │  (Analysis Engine)   │
                                             │  honeypotalert.py    │
                                             └──────────┬───────────┘
                                                        │
                                          ┌─────────────┴────────────┐
                                          │                          │
                                     Groq AI                  Telegram Bot
                                   (AI Analysis)           (Live Alerts 📲)
```

---

## 📋 Steps & Process

### Step 1 — Network Connectivity Check
Pinged all three VMs to confirm they are reachable on the internal network:
- Kali VM 1 (Attacker)
- Kali VM 2 (Honeypot)
- Parrot OS (Analysis)

---

### Step 2 — Installing Dependencies
Installed all required packages and libraries on each respective VM before starting configuration.

---

### Step 3 — Creating the Cowrie User & Environment
On the Honeypot VM:
- Created a dedicated `cowrie` system user
- Installed and configured Cowrie inside a fresh Python virtual environment for isolation

---

### Step 4 — Building the Fake User Database
Configured Cowrie's fake SSH credential store with decoy usernames and passwords. When an attacker uses these credentials, they are silently let in to a fake shell — and everything they do is logged.

---

### Step 5 — Port Redirection
- Changed Cowrie's listening port from `22` to `22222`
- Used `iptables` to redirect all incoming traffic on port `22` → `22222` (to Cowrie)
- Saved the rules permanently so they survive reboots
- Verified the redirect was working correctly

---

### Step 6 — Creating Fake Files on the Honeypot
Populated the Cowrie fake filesystem with realistic-looking files and directories to make the fake server more convincing and encourage attackers to explore deeper.

---

### Step 7 — Installing Dependencies on Parrot OS
Installed all required Python packages and system tools on the Parrot OS analysis VM.

---

### Step 8 — Project Folder & Python Environment (Parrot OS)
- Created a dedicated project directory on Parrot OS
- Set up and activated a new Python virtual environment for the alert script

---

### Step 9 — Setting Up the Log HTTP Server
To feed Cowrie's live JSON log to the Python script on Parrot OS:
- Started a lightweight HTTP server on the Honeypot VM to expose the log file
- Restricted access using `iptables` — only Parrot OS's IP is allowed to reach it; all other devices are blocked

---

### Step 10 — Verifying the HTTP Server Access Control
Tested the HTTP server to confirm it is only accessible from the Parrot OS VM and blocked from all other hosts on the network.

---

### Step 11 — Configuring `honeypotalert.py`
Configured the main alert script with:
- **Groq API key** for AI-powered attack analysis
- **Telegram Bot token + Chat ID** for live alert delivery
- **GeoIP integration** to resolve attacker IPs to real-world locations

---

### Step 12 — Starting Services & Verifying Persistence
- Started the Cowrie honeypot service
- Started the HTTP log server
- Verified that all `iptables` rules are still correctly applied after a system reboot

---

### Step 13 — Testing with Nmap & iptables Verification
- Performed a local Nmap scan to verify the honeypot appears as a real SSH server
- Confirmed that `iptables` rules are functioning correctly

---

### Step 14 — GeoIP Verification
GeoIP resolution does not work on private/local IP ranges (expected behavior). Verified the GeoIP functionality using public IP addresses — successfully resolved location data including country, city, and ISP.

---

### Step 15 — Live Attack Demo
- Launched SSH brute-force attack from the Attacker VM
- Confirmed Cowrie captured and logged the session
- Verified the Python alert script detected the attack in real time
- Received full Telegram alert with AI-generated analysis of the attack 📲

---

## 📁 Project Structure

```
honeytrap/
├── honeypotalert.py       # Main monitoring & alert script
├── requirements.txt       # Python dependencies
└── README.md
```

---

## ⚠️ Disclaimer

This project is built strictly for educational purposes in an isolated lab environment. All attacks were performed on virtual machines owned and controlled by the author. Do not deploy or use this against systems you do not own or have explicit permission to test.

---

*Built as part of a Networking & Cybersecurity undergraduate project.*
