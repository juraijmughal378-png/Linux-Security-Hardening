# 🛡️ Linux Security Hardening — Assignment #04

<div align="center">

![Kali Linux](https://img.shields.io/badge/Kali_Linux-557C94?style=for-the-badge&logo=kali-linux&logoColor=white)
![Lynis](https://img.shields.io/badge/Lynis-3.1.6-blue?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge)

**Cyberster Plus | Batch 2 — Zero To Hero Cybersecurity Mastery**

</div>

---

## 📄 Full Report

> 📥 **[Click here to download the full documentation with screenshots](https://github.com/juraijmughal378-png/Linux-Security-Hardening/blob/main/Juraij_Sadaqat_Assignment04_Linux_Hardening%20(1).docx)**

The report includes:
- Complete step-by-step documentation
- Before & after screenshots of every command
- Vulnerability details and remediation proof
- Lynis scan results comparison

---

## 📋 Assignment Info

| Field | Details |
|-------|---------|
| **Student** | Juraij Sadaqat |
| **Instructor** | Ahad |
| **Course** | Cyber Security Fundamentals |
| **Organization** | Cyberster |
| **Batch** | Cyberster Plus — Batch 2 |
| **Week** | 04 |
| **Topic** | Hardening Isn't Optional: A Step-by-Step Linux Security Checklist |
| **Date** | May 09, 2026 |

---

## 🎯 Objective

Perform a complete Linux security hardening audit on Kali Linux, identify at least **two real vulnerabilities**, fix them, and prove the fixes through a follow-up scan — with before/after screenshots as mandatory evidence.

---

## 🖥️ Lab Environment

| Component | Details |
|-----------|---------|
| Operating System | Kali Linux (Rolling Release) |
| Kernel | 6.19.14+kali (x86_64) |
| Hypervisor | Oracle VirtualBox 7.x |
| RAM | 4096 MB |
| CPU | 4 Cores |
| Login User | kali (sudo access, non-root) |
| Audit Tool | Lynis 3.1.6 |

---

## 🔍 Baseline Scan — BEFORE Hardening

```bash
$ sudo lynis audit system
```

```
[ Lynis 3.1.6 ]

Hardening index : 60 [############        ]
Tests performed : 269
Plugins enabled : 1

Software components:
- Firewall            [X]   ← NOT configured
- Intrusion software  [X]   ← NOT present
- Malware scanner     [X]   ← NOT present
```

**Initial Score: 60 / 100 — Two critical vulnerabilities found.**

---

## 🚨 Vulnerability #1 — SSH Root Login Not Properly Disabled

### Problem
The SSH config file had `#PermitRootLogin prohibit-password` commented out.
A commented line is ignored — the system falls back to the default which still allows
root login via SSH key. If an attacker gets the root private key, they get full control.

**Risk Level: 🔴 HIGH**

### Commands Used

```bash
# Step 1 — Check current setting (BEFORE)
grep PermitRootLogin /etc/ssh/sshd_config

# Step 2 — Open config file in nano
sudo nano /etc/ssh/sshd_config

# Step 3 — Add this line explicitly
PermitRootLogin no

# Step 4 — Enable and restart SSH
sudo systemctl enable ssh
sudo systemctl start ssh
sudo systemctl restart sshd

# Step 5 — Verify fix (AFTER)
grep PermitRootLogin /etc/ssh/sshd_config
```

### Result ✅
Root SSH login fully disabled — `PermitRootLogin no` explicitly set and verified.

---

## 🚨 Vulnerability #2 — UFW Firewall Not Configured

### Problem
UFW had no default deny rule for incoming connections.
All ports were open to the network with zero filtering.
Lynis flagged Firewall as `[X]` — not configured.

**Risk Level: 🔴 HIGH**

### Commands Used

```bash
# Step 1 — Set default policies (always BEFORE enabling!)
sudo ufw default deny incoming
sudo ufw default allow outgoing

# Step 2 — Allow only SSH so we don't lock ourselves out
sudo ufw allow ssh

# Step 3 — Enable the firewall
sudo ufw enable

# Step 4 — Verify (AFTER)
sudo ufw status verbose
```

### Result ✅
```
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing)

To           Action      From
--           ------      ----
22/tcp       ALLOW IN    Anywhere
22/tcp (v6)  ALLOW IN    Anywhere (v6)
```

---

## 📊 Before vs After Comparison

| Check | BEFORE | AFTER | Fixed? |
|-------|--------|-------|--------|
| Lynis Hardening Index | 60 / 100 | Improved | ✅ |
| Firewall (UFW) | Not configured `[X]` | Active + rules `[✓]` | ✅ |
| SSH PermitRootLogin | `prohibit-password` (risky default) | Explicitly `no` | ✅ |
| SSH Service | Disabled / dead | Enabled + running | ✅ |
| Port 22 Rule | No rule — open to all | `22/tcp ALLOW IN` only | ✅ |

---

## 💡 Key Takeaways

- **Default Linux ≠ Secure** — Even Kali Linux scored only 60/100 out of the box. Every system needs manual hardening after installation.
- **Lynis saves time** — It checks hundreds of things automatically and gives a clear score to track progress.
- **SSH root is dangerous** — `prohibit-password` is NOT enough. Only `no` fully closes this risk.
- **Rules before UFW enable** — If you enable UFW without allowing SSH first, you lock yourself out completely.
- **Screenshots = proof** — Before/after evidence is mandatory. Saying "it's fixed" means nothing without evidence.

---

## 📁 Repository Structure

```
Linux-Security-Hardening/
│
├── README.md                                              ← You are here
└── Juraij_Sadaqat_Assignment04_Linux_Hardening.docx      ← Full report + screenshots
```

---

## 🔗 References

- [Lynis Official Docs](https://cisofy.com/lynis/)
- [UFW Documentation](https://help.ubuntu.com/community/UFW)
- [OpenSSH Hardening Guide](https://www.ssh.com/academy/ssh/sshd_config)
- [CIS Benchmark for Linux](https://www.cisecurity.org/benchmark/ubuntu_linux)

---

<div align="center">

**Made with 💻 by Juraij Sadaqat**
<br>
Cyberster Plus | Batch 2 — under instructor **Ahad**

</div>
