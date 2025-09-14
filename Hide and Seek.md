
# Threat Emulation & Persistence Investigation Write-up – "Hide and Seek"

This write-up documents the process of investigating persistence mechanisms on a Linux host, guided by poetic hints left by the “attacker.” The goal was to uncover hidden footholds, decode payloads, and recover the system flag. The investigation combined system enumeration, user file inspection, service analysis, cron review, and MOTD checks.

---

## 1. Initial Setup & Overview

**Initial Checks:**

```bash
ps -eFH
````

* All running processes looked normal. Nothing immediately suspicious.

**Service Enumeration:**

```bash
sudo systemctl list-units --all --type=service
```

* A non-standard service, `cipher.service`, was discovered.

**Observation:** The poem hinted at persistence methods:

* *“I run with the big dogs, booting up alongside the system.”* → systemd service
* *“A secret handshake gets me in every time.”* → SSH keys
* *“Whenever you set the stage, I make my entrance.”* → `.bashrc` startup files
* *“Time is on my side, always running like clockwork.”* → cron jobs
* *“I love welcome messages.”* → MOTD scripts

These hints shaped the investigation strategy.

---

## 2. Malicious Systemd Service – `cipher.service` (T1547.002)

**Step 1: Check Service Status**

```bash
sudo systemctl status cipher.service
```

* Service was present but deactivated.

**Step 2: Inspect Service File**

```bash
sudo systemctl cat cipher.service
```

* Contained **Base64-encoded content**, decoded with CyberChef to reveal a portion of the flag.

**Analysis:** This was a classic persistence implant. If enabled, it could run at boot and maintain access.

---

## 3. SSH Key Backdoor – `zeroday` User (T1078.004)

**Step 1: Inspect User Directories**

```bash
ls /home
```

* `zeroday` was the only user with a `.ssh` folder.

**Step 2: Examine Keys**

* Encoded Hex content detected.
* Decoding in CyberChef revealed additional attacker data and another fragment of the flag.

**Analysis:** SSH keys allow passwordless remote access—a stealthy persistence method.

---

## 4. Malicious `.bashrc` – `specter` User (T1546.003)

**Step 1: Check User Shell Files**

* `.bashrc` for `specter` differed in size from other users (not default).

**Step 2: Inspect File**

```bash
cat /home/specter/.bashrc
```

* Contained a netcat reverse shell command, **double-encoded** (Hex → Base64).

**Analysis:** Each shell launch for `specter` could execute attacker commands, creating a user-level backdoor.

---

## 5. Cron Job Persistence – Root (T1053.003)

**Step 1: System-wide Cron**

```bash
cat /etc/crontab
```

* Clean, no anomalies.

**Step 2: Root Cron Check**

```bash
sudo crontab -l -u root
```

* Found suspicious Hex-encoded cron job.
* Decoding revealed attacker instructions and a flag fragment.

**Analysis:** Cron jobs provide scheduled, automated persistence at root level.

---

## 6. MOTD Tampering – `/etc/update-motd.d/00-header` (T1546.008)

**Step 1: Inspect MOTD Script**

```bash
cat /etc/update-motd.d/00-header
```

* File modified with injected text.
* Contained the final portion of the flag.

**Analysis:** MOTD used for stealthy attacker messaging or persistence.

---

## 7. Results

| Persistence Mechanism              | MITRE Technique | Evidence                                        
| ---------------------------------- | --------------- | ----------------------------------------------- 
| Systemd service (`cipher.service`) | T1547.002       | Base64 payload in service file                  
| SSH Key (`zeroday`)                | T1078.004       | Hex-encoded key                                 
| `.bashrc` (`specter`)              | T1546.003       | Double-encoded netcat payload                  
| Root Cron Job                      | T1053.003       | Hex-encoded cron task                           
| MOTD Tampering                     | T1546.008       | Injected text in `/etc/update-motd.d/00-header` 

## 8. Recommendations

### Immediate Containment

* Disable and remove `cipher.service`.
* Audit and remove unauthorized SSH keys from all users.
* Restore `.bashrc` for all accounts from known-good backups.
* Delete unauthorized cron jobs.
* Revert `/etc/update-motd.d/00-header` to its default version.

### System Hardening

* Enforce strict monitoring of `/etc/systemd/system/`, `.ssh/`, `.bashrc`, `/etc/cron*`, and MOTD directories.
* Configure file integrity monitoring (e.g., Tripwire, AIDE).
* Restrict sudo access to essential accounts only.

### Detection & Monitoring

* Centralize logs (Syslog/Journalctl) for anomaly detection.
* Enable alerts for suspicious service creation or modification.
* Monitor for unauthorized changes in cron and MOTD scripts.

### Long-Term Response

* Conduct a full forensic analysis to determine attacker entry point.
* Reset all credentials.
* Patch and update all services.
* Consider a full system rebuild if compromise is severe.

---

## 9. Conclusion

The investigation confirmed multiple persistence mechanisms placed on the system by an attacker. By following the poem’s hints, each persistence method was identified, decoded, and analyzed. Left unchecked, these implants could have ensured ongoing unauthorized access and control. Swift remediation and hardening are required to restore system integrity.

**Flag obtained:**

```
THM{u_g0t_3v3ryt_h1ng_D0wn}
```

