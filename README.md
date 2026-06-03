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
- Kali VM 1 (Attacker) to parrot OS
<img width="1920" height="1080" alt="ping from kali 1 to parrot" src="https://github.com/user-attachments/assets/eee9257d-e3b9-425f-9754-f711d1c339de" />

- Kali VM 1 (Attacker) to kali VM 2
<img width="1920" height="1080" alt="ping from kali 1 to kali 2" src="https://github.com/user-attachments/assets/151802c6-1b4d-4ed6-9add-5852041f0235" />

- Kali VM 2 (Honeypot) to parrot OS
<img width="1920" height="1080" alt="pinging fom kali 2 to parrot" src="https://github.com/user-attachments/assets/c8f2344e-3d25-4e25-83cc-aecfd1bf9fe1" />

- Kali VM 2 (Honeypot) to Kali VM 1
<img width="1920" height="1080" alt="pinging from kali 2 to kali 1" src="https://github.com/user-attachments/assets/ad141882-499c-4010-ba84-f39cf4713e7b" />

- Parrot OS (Analysis) to Kali VM 1
<img width="1920" height="1080" alt="ping from parrot os to kali 1" src="https://github.com/user-attachments/assets/80d5d765-54da-436e-b924-7a004c907d6a" />

- Parrot OS (Analysis) to Kali VM 2
<img width="1920" height="1080" alt="ping from parrot os to kali 2" src="https://github.com/user-attachments/assets/f3011cd0-27cb-4d93-a652-91dfc64200eb" />

---

### Step 2 — Installing Dependencies
Installed all required packages and libraries on each respective VM before starting configuration.

- Kali VM 2 (Honeypot)
<img width="1920" height="1080" alt="installing all dependories" src="https://github.com/user-attachments/assets/22d956a6-58a0-4818-b317-71b43197f2d2" />


### Step 3 — Creating the Cowrie User & Environment
On the Honeypot VM:
- Created a dedicated `cowrie` system user
<img width="1920" height="1080" alt="creating a new user cowrie" src="https://github.com/user-attachments/assets/5a3d64e1-8077-4d35-b685-c3f2cf5d21a0" />

- Cloned cowrie tool
<img width="1920" height="1080" alt="cloning cowrie" src="https://github.com/user-attachments/assets/a8fa93be-2faa-496b-863f-4e42afa80605" />

- Installed and configured Cowrie inside a fresh Python virtual environment for isolation
<img width="1920" height="1080" alt="creating a virtual python environment" src="https://github.com/user-attachments/assets/17983772-f1b7-469a-bb1d-2b2158fcfe60" />

- Activated python virtual environment
<img width="1920" height="1080" alt="activating virtual environment" src="https://github.com/user-attachments/assets/e222ac14-47a1-4caa-8bc3-615eeb98361e" />

### Step 4 - Configuring cowrie by installing requirements and changing the server name
- Installed requirements
<img width="1920" height="1080" alt="installing requirements" src="https://github.com/user-attachments/assets/6fd84f5a-b6cd-45e0-a7f8-501552db726c" />

- Configured server name
<img width="1920" height="1080" alt="configuring the server name" src="https://github.com/user-attachments/assets/ebb278ec-2653-4a6d-87f5-f5d56cf408ff" />

### Step 5 — Building the Fake User Database
Configured Cowrie's fake SSH credential store with decoy usernames and passwords. When an attacker uses these credentials, they are silently let in to a fake shell — and everything they do is logged.

<img width="1920" height="1080" alt="creating userdbtxt" src="https://github.com/user-attachments/assets/2bf77395-4bf9-4e63-be9c-5cde386551c9" />

<img width="1920" height="1080" alt="creating userdb txt 2" src="https://github.com/user-attachments/assets/1e82a2bd-2170-4103-8012-ec8a37340b35" />



### Step 6 — Port Redirection
- Changed Cowrie's listening port from `22` to `22222` (so i can enable regular SSH and redirect its traffic to cowrie)

<img width="1920" height="1080" alt="changing the cowrie port to 22 to 22222" src="https://github.com/user-attachments/assets/074fcd4e-ad3e-4356-9a65-efb67dd4d639" />

- Used `iptables` to redirect all incoming traffic on port `22` → `22222` (to Cowrie)

- Saved the rules permanently so they survive reboots
<img width="1920" height="1080" alt="save it permenently" src="https://github.com/user-attachments/assets/88732ee8-82c7-4a68-8740-d657ff97f064" />

<img width="1920" height="1080" alt="maing ip rules permenet 2" src="https://github.com/user-attachments/assets/fc5abf9a-cf70-4e5d-9945-707aec8eab15" />

<img width="1920" height="1080" alt="making ip rules perment 3" src="https://github.com/user-attachments/assets/e48d7ff1-6375-43ae-9ea6-b8ddf24907f9" />


- Verified the redirect was working correctly

<img width="1920" height="1080" alt="ip rules are permenent now bich" src="https://github.com/user-attachments/assets/9af34a41-1d52-47d0-a7a1-68a5451c64ba" />

<img width="1920" height="1080" alt="verifying it" src="https://github.com/user-attachments/assets/bb081364-d078-48fb-b4fc-66ce9fd91627" />


---

### Step 7 — Creating Fake Files on the Honeypot
Populated the Cowrie fake filesystem with realistic-looking files and directories to make the fake server more convincing and encourage attackers to explore deeper.

<img width="1920" height="1080" alt="creating files in honeypot so the attacker can get fool 1" src="https://github.com/user-attachments/assets/d265ec14-93dc-40e8-9d78-7ef638d054d5" />

<img width="1920" height="1080" alt="creating other text files in honeypot so the attacker can get fool 2" src="https://github.com/user-attachments/assets/5ef2a279-f6b4-4ce6-8d35-1c8ca777f25a" />

---

### Step 8 — Installing Dependencies on Parrot OS
Installed all required Python packages and system tools on the Parrot OS analysis VM.

<img width="1920" height="1080" alt="PARROT OS THE ANALYZER isntalling dependories" src="https://github.com/user-attachments/assets/1b5690d7-762b-4d2e-bfac-6e340dccc94d" />


### Step 9 — Project Folder & Python Environment (Parrot OS)
- Created a dedicated project directory on Parrot OS
<img width="1920" height="1080" alt="creating a folder for the project" src="https://github.com/user-attachments/assets/07e6e00c-068b-421f-8bb8-9b805d6fc598" />

<img width="1920" height="1080" alt="creating a vnv for the pythonai project" src="https://github.com/user-attachments/assets/20d57539-1eb2-47a6-9449-5f067cb768e5" />

- Activated honeypot venv
<img width="1920" height="1080" alt="activating honeypot venv" src="https://github.com/user-attachments/assets/b10670ad-aa67-4f76-9ff5-0d2ca63c2f0c" />

### Step 10 stalling requests and python support for telegram bots

- Installed requests so python can connect to the APIs
<img width="1920" height="1080" alt="installing python3 requests so python can connect to the APIs" src="https://github.com/user-attachments/assets/86c8c0e5-474f-404a-987c-595adb54ccdf" />

- Installed python telegram bot to enable telegram bot support
<img width="1920" height="1080" alt="installing python support for telegram bot" src="https://github.com/user-attachments/assets/1f47a2bd-7675-4f0f-b765-df3543beb0ea" />


### Step 11 — Setting Up the Log HTTP Server

To feed Cowrie's live JSON log to the Python script on Parrot OS:

Started a lightweight HTTP server on the Honeypot VM to expose the log file

- blocked every one from the HTTP server in honeypot VM and then I allowed only parrot OS to get access to the cowrie log
  
<img width="1920" height="1080" alt="block everyone in http server" src="https://github.com/user-attachments/assets/bc74aefb-7186-4095-9016-4a09f316657b" />

<img width="1920" height="1080" alt="only accept parrot os" src="https://github.com/user-attachments/assets/c9dc2d72-ec09-48c0-99d2-2027c6f4ae4b" />




### Step 12 — Verifying the HTTP Server Access Control
Tested the HTTP server to confirm it is only accessible from the Parrot OS VM and blocked from all other hosts on the network.

<img width="1920" height="1080" alt="test - starting the web server accessible only in parrot os" src="https://github.com/user-attachments/assets/1c1cf11d-ac70-4494-8bbe-8c1445016f98" />

<img width="1920" height="1080" alt="test - web server working on parrot os" src="https://github.com/user-attachments/assets/992470cf-e181-4907-a2d8-8981c7ac9c05" />


### Step 13 - Creating the HTTP server as aservice in honeypot VM so I don't need to start it again after reboot.
<img width="1920" height="1080" alt="making cowrie http server start as a service 1" src="https://github.com/user-attachments/assets/64cc9cf1-30a1-4b22-8253-5663cfff66eb" />

<img width="1920" height="1080" alt="2" src="https://github.com/user-attachments/assets/e6f24c7c-8344-4042-acef-de91b578936b" />

<img width="1920" height="1080" alt="3" src="https://github.com/user-attachments/assets/cc014d79-1f79-44fa-b851-e1722c6dda81" />



### Step 14 — Configuring `honeypotalert.py`
Configured the main alert script with:

- **Groq API key** for AI-powered attack analysis
- **Telegram Bot token + Chat ID** for live alert delivery
- **GeoIP integration** to resolve attacker IPs to real-world locations

<img width="1920" height="1080" alt="creatinbg the honeypotaipy in parrot os" src="https://github.com/user-attachments/assets/ba8fb90a-6ba4-4b06-b822-971e1f1a241d" />

### Step 15 — GeoIP Verification
GeoIP resolution does not work on private/local IP ranges (expected behavior). Verified the GeoIP functionality using public IP addresses — successfully resolved location data including country, city, and ISP.

- GeoIP does not worked here because I used a local network (Isolated) in my lab
<img width="1170" height="1200" alt="telegram geoip" src="https://github.com/user-attachments/assets/49e00f54-55f1-4051-b09f-bda2c40954ff" />

- Verified Geoip working on public IPs
<img width="1920" height="1080" alt="verifying goeip working" src="https://github.com/user-attachments/assets/71475657-0883-4874-b993-82a7df9340a6" />

---

### Step 16 — Live Attack Demo

- Started SSH server on honeypot VM (port 22 open)
<img width="1920" height="1080" alt="starting ssh server new" src="https://github.com/user-attachments/assets/52c7f9d7-02fe-490d-af0b-16580deef225" />

- Started cowire venv and cowrie in honeypot VM
<img width="1920" height="1080" alt="activating cowrie env" src="https://github.com/user-attachments/assets/1b73049b-804d-42da-913b-c0821dea07e7" />

<img width="1920" height="1080" alt="starting cowrie for the demo" src="https://github.com/user-attachments/assets/234ab123-fefc-47f3-847d-cee20cb00fa0" />

- Verified IP table rules are added
<img width="1920" height="1080" alt="final verifying ip tables" src="https://github.com/user-attachments/assets/9132debd-84f1-4237-99ff-2ea0874fa71f" />

- Started honeypotalert.py in parrot OS which send live data to a telegram chatbot
<img width="1920" height="1080" alt="running honeypot alerttpy" src="https://github.com/user-attachments/assets/9805b820-d0d3-4ade-a78b-47ff44f9d795" />

- Performed attack to the fake ssh server from Kali 1 VM (attacker)
<img width="1920" height="1080" alt="performing attack" src="https://github.com/user-attachments/assets/a9dc3cbc-b1e8-41de-a975-49bdc4cc5927" />

- Telegram alerts
Telegram alerts are send after the attacker exited from the fake cowrie SSH server by analysing the cowrie log (with AI analysis)

It contains

---
> Date and time of the attack
---
> attacker IP
---
> Session ID with starting and ending time
---
> Total commands run by the attacker
---
> Attack summary ( With groq AI analysis)
---
> Attacker objective
---
> Threat level
---
> Commands executed
---
> Attacker profile
---
> GeopIP location ( if the attacker is in external network)
---
> Recommended actions
---


### Telegram alerts SS

<img width="591" height="1280" alt="telegram 1" src="https://github.com/user-attachments/assets/07f18b1f-e30e-41e1-b009-b73734f49287" />

<img width="591" height="1280" alt="tel 2" src="https://github.com/user-attachments/assets/659c61a5-9737-4d14-8c53-f533cf35985f" />

<img width="591" height="1280" alt="tel 3" src="https://github.com/user-attachments/assets/fde8d20e-d386-4364-80ed-30b7ef76e7c2" />

<img width="591" height="1280" alt="tel 4" src="https://github.com/user-attachments/assets/d1992dce-2349-413f-8c3f-543e646c0819" />

<img width="591" height="1280" alt="tel 5" src="https://github.com/user-attachments/assets/4bc005bd-159a-42d3-bc66-4e213a83c4bd" />


### ⚡ Challenges Faced & Mitigations
 
| # | Challenge | Mitigation |
|---|-----------|------------|
| 1 | **iptables rules resetting after reboot** — Port redirection from 22 → 22222 was lost every time the VM restarted | Saved rules permanently to auto-apply on boot |
| 2 | **Cowrie not binding to port 22222** — Initial config errors caused Cowrie to fail silently on startup | Carefully reviewed `cowrie.cfg`, confirmed the correct listener port, and used `systemctl status cowrie` + log output to diagnose |
| 3 | **HTTP log server accessible to all VMs** — The Cowrie JSON log feed was reachable by any machine on the network, which is a security risk in a real setup | Restricted access using an `iptables` rule that whitelists only the Parrot OS VM IP, dropping all other connections to that port |
| 4 | **Cowrie virtual environment activation issues** — The Cowrie service failed when run outside its Python venv, causing import errors | Configured the `systemd` service file to explicitly use the venv Python binary path |
| 5 | **Telegram bot not receiving messages** — Bot alerts were silently failing due to a wrong Chat ID format | Verified the correct Chat ID using the Telegram `getUpdates` API endpoint and corrected it in `honeypotalert.py` |




## ⚠️ Disclaimer

This project is built strictly for educational purposes in an isolated lab environment. All attacks were performed on virtual machines owned and controlled by the author. Do not deploy or use this against systems you do not own or have explicit permission to test.

---

*Built as part of a Networking & Cybersecurity undergraduate project.*
