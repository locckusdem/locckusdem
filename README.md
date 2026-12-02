# 👋 Hey, I'm Lucio

<img src="assets/profile-card.svg" alt="neofetch-style card: locckus@homelab. Role: Information Systems Eng. student at UTN FRLP. Focus: Blue Team, detection and response. Research: GIC. Homelab: Proxmox VE, KVM, LXC, Docker. OS: Fedora Linux (Hyprland), Windows 11, Debian. Shell: bash, PowerShell, Python. Uptime: 3+ years in IT support. Status: looking for a SOC / Blue Team role." width="860">

I like understanding how systems work under the hood, from packet flow and Linux internals to breaking, automating and fixing things in my own lab. I prefer reproducible setups, hands-on evidence and command-line automation over manual checklists.

I'm looking for my first role as a **SOC / Blue Team analyst**. My background is hands-on: I keep real systems backed up and running, and I build labs to attack and defend on purpose.

### 🔗 Connect
[![LinkedIn](https://img.shields.io/badge/LinkedIn-212C42?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/lucio-angel-7958a7299)
[![Gmail](https://img.shields.io/badge/Gmail-212C42?style=for-the-badge&logo=gmail&logoColor=white)](mailto:luciobartolomeangel@gmail.com)
[![TryHackMe](https://img.shields.io/badge/TryHackMe-212C42?style=for-the-badge&logo=tryhackme&logoColor=white)](https://tryhackme.com/p/locckus)

<a href="https://tryhackme.com/p/locckus"><img src="https://cdn-images.tryhackme.com/public-profile/locckus/badge-dark-da84e752458e.png" alt="locckus's TryHackMe badge: Top 7%" width="360"></a>

---

### 🧭 At a glance

| Area | Focus & Setup |
| :--- | :--- |
| **🎓 Education & Research** | 3rd-year Information Systems Engineering at UTN FRLP. Researcher at the Cybersecurity Research Group (GIC). Applied Cybersecurity Diploma (9 months), graduated with a 10/10. |
| **🛡️ Security & Defense** | Deception technology (`auditd` honeytokens, honeyports), automated containment, incident triage, MITRE ATT&CK mapping, Sigma, Wireshark, Nmap, Linux hardening. |
| **🏗️ Homelab & Infra** | Proxmox VE (KVM VMs and LXC containers), isolated lab networks, Docker, encrypted off-site backups with rclone and Robocopy, Windows and Linux administration. |
| **🌐 Networking** | TCP/IP, network segmentation, tunneling and pivoting with Ligolo-ng. |
| **🛠️ Tooling & Code** | Bash, Python for automation and sockets, C fundamentals, Git, Docker for university software projects ([roadmap-cursos](https://github.com/locckusdem/roadmap-cursos): React, FastAPI and PostgreSQL with Docker Compose). |
| **🐧 Daily Drivers** | Fedora Linux (Hyprland) and Windows 11 on a custom AMD desktop, Debian on servers. Remote support with RustDesk (open source; moved from AnyDesk after constant license disconnects). |
| **🧠 Cares about** | Evidence-based security, root-cause troubleshooting, open-source infrastructure, privacy and documentation that tells the truth about limitations. |

<details>
<summary><b>📜 <code>git log --oneline career</code></b></summary>

```diff
$ git log --oneline career
+ a1f3c9e  2026-11  talk: speaker at FoCo 2026 (UBA), deception & real-time response
+ 7be21d4  2026-11  win: 1st place UTN FRLP site, HACKLAB 2026 International
+ 4c90e1a  2026-11  cert: Applied Cybersecurity Diploma (UTN), graduated 10/10
+ 93d2b7f  2026-05  community: mentor at CyberTech Women Hackathon (UNAD)
+ 5e08f6c  2026-03  job: Junior SysAdmin at Ruca Panel
+ 2d7a0b3  2025-06  research: joined GIC, Cybersecurity Research Group (UTN)
+ 0c4e9f2  2023-10  job: started freelance IT support for offices & SMBs
+ 1a2b3c4  2023-04  init: Information Systems Engineering at UTN FRLP
```

</details>

---

### 📂 Featured projects

#### 🛡️ [Azure Deception & Kernel Telemetry Lab](https://github.com/locckusdem/azure-deception-telemetry-lab)
Catches an intruder who already has valid credentials: an `auditd` honeytoken and passive honeyports trigger automatic PAM-level containment of the account that touched them, plus a forensic ticket mapped to ISO/IEC 27001 and NIST CSF 2.0, all in a zero-dependency Python daemon using ~10 MB of RAM.
<br><sub>Python · auditd · Detection & response · tests + CI</sub>

#### 🧪 [Proxmox Isolated Security Lab](https://github.com/locckusdem/proxmox-isolated-lab)
An offline cyber range on a recycled IBM server: attacker, Windows and Linux templates, one-command lab cloning, and a script that proves the lab network has no way out. Includes the hardware audit that found where half the RAM went.
<br><sub>Proxmox VE · KVM · Bash · Network isolation · tests + CI</sub>

#### 💾 [Legacy Windows 7 Nightly Backup](https://github.com/locckusdem/legacy-win7-backup)
A real 3-2-1 backup I built and run for a small office on an old Windows 7 machine with no budget: Robocopy to a local mirror, client-side encrypted sync with `rclone crypt` to any backend, push alerts, and an abort-before-upload rule so a bad night never overwrites a good backup.
<br><sub>cmd.exe · Robocopy · rclone crypt · ntfy · in production</sub>

#### 📝 [Cybersecurity Write-ups](https://github.com/locckusdem/cybersecurity-writeups)
Investigations written as SOC reports: summary, IOCs, MITRE ATT&CK, **detection opportunities** and lessons learned.

---

### 🎤 Talks

- **FoCo 2026** (Universidad de Buenos Aires, November 2026), on behalf of GIC: *"Hackeando la mente del atacante: tecnologías de engaño y respuesta en tiempo real"* (Hacking the attacker's mind: deception technology and real-time response). Assume Breach, honeytokens and automated containment, built on the Azure lab above.

### 📰 Latest write-ups

| Date | Case | Platform | Focus |
| :--- | :--- | :--- | :--- |
| Oct 2026 | [LummaStealer: "Just a VPN Login"](https://github.com/locckusdem/cybersecurity-writeups/blob/main/blue-team/2026-10-thm-just-a-vpn-login.md) | TryHackMe | Infostealer triage, ATT&CK, Sigma detection |

### 🔨 Now breaking

- [ ] A pivoting lab on the Proxmox range with Ligolo-ng, reproducible end to end
- [ ] A SIEM (Wazuh) in the lab, ingesting the honeytoken and honeyport alerts
- [ ] A self-hosted RustDesk relay, instead of the public servers I use today

<details>
<summary>🐧 <code>sudo cat /etc/motd</code></summary>

```text
$ sudo cat /etc/motd
    __                __             
   / /___  __________/ /____  _______
  / / __ \/ ___/ ___/ //_/ / / / ___/
 / / /_/ / /__/ /__/ ,< / /_/ (__  ) 
/_/\____/\___/\___/_/|_|\__,_/____/

  Welcome to locckus@homelab.
  Authorized users only. Careful what you open:
  any file around here could be a honeytoken.

  Last login: just now, from a curious browser
```

</details>

---
*"If you break it, understand why it broke, document the fix, and automate the prevention."*
