# 🖥️ HomeLab SIEM

> Building a SOC home lab from scratch to simulate real attacks and detect them with custom rules in Elastic SIEM.

## The idea

Instead of just reading about how SOC analysts detect attacks, I learnt how to build the an environment. Two virtual machines, one as the attacker, one as the victim; connected to a cloud SIEM. Then I attacked my own machine and wrote the detection rules to catch myself.

---

## Lab architecture

```
My Laptop (Windows 11)
        │
        ├── Kali Linux VM (192.168.56.102) — Attacker
        │   Tools: Nmap, Hydra, Metasploit, msfvenom
        │
        └── Windows 10 VM (192.168.56.103) — Victim
            Elastic Agent → ships logs to →  Elastic Cloud SIEM
                                                    │
                                             Kibana Dashboard
                                             Detection Rules
                                             Alerts
```

Both VMs connected via a Host-only network — attacks stay contained, nothing touches the real network.

---

## Attacks simulated & detected

### Attack 1 — Port Scan (Nmap)
**What happened:** Ran an Nmap SYN scan from Kali against Windows. Nmap knocked on every port looking for open services.

**What the logs showed:**
- Multiple ANONYMOUS LOGON events (Event ID 4624) in rapid succession
- Source IP: `192.168.56.102` (Kali)
- Workstation name: `nmap` — Windows literally logged the tool name
- Ports discovered: 135 (RPC), 139 (NetBIOS), 445 (SMB)

**What I learned:** Port 445 (SMB) is chatty — it triggers authentication attempts even from a scan. Also discovered SMB signing was disabled on the target, which is the vulnerability that made WannaCry and NotPetya possible.

**Detection rule:**
```
user.name: "ANONYMOUS LOGON"
```
**Result:** 8 Medium severity alerts (risk score: 47) ✅

---

### Attack 2 — SSH Brute Force (Hydra)
**What happened:** Used Hydra with the rockyou.txt wordlist (14.3 million real passwords from a 2009 data breach) to guess the SSH password on Windows.

**What the logs showed:**
- Multiple Event ID 4625 (failed logon) from `sshd.exe`
- Followed by Event ID 4624 (successful logon) — Logon Type 8 (NetworkCleartext)
- Password cracked: `password123` — entry 16 in the wordlist

**What I learned:** 
- Windows OpenSSH has built-in rate limiting that blocks automated tools — a real defence mechanism
- Logon Type 8 (NetworkCleartext) is a red flag — credentials sent unencrypted
- Logon Types matter: Type 3 = network, Type 8 = cleartext, Type 10 = RDP

**Detection rule:**
```
event.code: 4625 AND process.executable: *sshd*
```
**Result:** 10 High severity alerts (risk score: 73) ✅

---

### Attack 3 — Reverse Shell (Metasploit + msfvenom)
**What happened:** Created a malicious `.exe` using msfvenom, served it over HTTP from Kali, and got Windows to download and run it. The exe called back to Kali giving full command line access to the Windows machine.

**Why reverse shell and not a normal connection?** Firewalls block incoming connections but allow outgoing ones. A reverse shell makes the victim connect TO the attacker — bypassing firewall rules.

**The chain:**
```
msfvenom → created reverse_shell.exe
Metasploit → listened on port 4444
Windows ran .exe → called back to Kali
Metasploit caught connection → shell opened
whoami → windows10-victi\vboxuser
```

**What I learned:** Windows Defender deleted the payload repeatedly-attackers have to disable AV before deploying payloads. This is why "Defence Evasion" is a MITRE ATT&CK tactic.

**Detection rule:**
```
event.action: "logged-in" AND winlog.event_data.LogonType: "5" AND user.name: "SYSTEM"
```
**Result:** 8 Critical severity alerts (risk score: 90) ✅

---

### Attack 4 — Data Exfiltration (SCP)
**What happened:** Created a 10MB dummy "sensitive" file on Windows, then used SCP over SSH to transfer it to Kali — simulating an attacker stealing data after gaining access.

**What the logs showed:**
- SSH login event for `vboxuser` from Kali IP
- "Execute a Remote Command" event — logged by PowerShell
- "Credential Manager credentials were read" — suspicious post-access behaviour
- Login then immediate logout — SCP pattern (connects, transfers, disconnects)

**Detection rule:**
```
event.action: "logged-in" AND user.name: "vboxuser" AND event.category: "authentication"
```
**Result:** 2 High severity alerts (risk score: 80) ✅

---

## Alert summary

| Attack | Tool | Alerts | Severity | Risk Score |
|--------|------|--------|----------|------------|
| Port Scan | Nmap | 24 | Medium | 47 |
| Brute Force | Hydra | 10 | High | 73 |
| Reverse Shell | Metasploit | 8 | Critical | 90 |
| Data Exfiltration | SCP | 2 | High | 80 |

---

## Screenshots

### Attack 1 — Port Scan Alerts
![Port Scan Alerts](images/portscan.png)

### Attack 2 — Brute Force Alerts
![Brute Force Alerts](images/bruteforce.png)

### Attack 3 — Reverse Shell Alerts
![Reverse Shell Alerts](images/logon.png)

### Attack 4 — Exfiltration Alerts
![Exfiltration Alerts](images/exfiltration.png)

## The bits that nearly broke me

Nobody tells you that Windows is genuinely trying to stop you the whole time. Defender deleted the reverse shell payload every single time I downloaded it. The Elastic Cloud trial expired mid-project. DNS stopped working on the Windows VM for no obvious reason. The network adapters kept losing their IP addresses. SSH rate limiting blocked Hydra after two attempts.

Every single one of those was a lesson. Windows Defender deleting my payload taught me more about why attackers disable AV first than any article ever could. The DNS failure taught me how agents lose connectivity in production. The rate limiting showed me that Windows OpenSSH has real built-in defences that actually work.

The frustration was the point.

---

## Stack

`VirtualBox` `Kali Linux` `Windows 10` `Elastic Cloud` `Kibana` `KQL` `Nmap` `Hydra` `Metasploit` `msfvenom` `Elastic Agent`