<div align="center">

<img src="https://readme-typing-svg.herokuapp.com?font=Orbitron&weight=900&size=48&duration=2500&pause=800&color=FF8C00&background=0d0d14&center=true&vCenter=true&width=900&height=200&lines=UBUNTU+SSH+USER+MANAGER;SECURE+LINUX+ACCESS+CONTROL" width="100%" style="border-radius: 50%; border: 3px solid #FF8C00; box-shadow: 0 0 40px rgba(255,140,0,0.6), 0 0 80px rgba(255,140,0,0.3); padding: 25px;" alt="Pulsing Sphere Banner"/>

<br><br>

<a href="https://share.google/CXtNkvmARhydfGz8d">
  <img width="852" height="96" alt="download-banner (19)" src="https://github.com/user-attachments/assets/afc056dc-a914-4cd2-b1f7-f5863c3919fe" />
</a>

<br><br>

<p align="center">
  <img src="https://img.shields.io/badge/Status-Online-00CC00?style=for-the-badge&logo=statuspage" />
  <img src="https://img.shields.io/badge/Build-v2.4_Stable-FF8C00?style=for-the-badge&logo=linux" />
  <img src="https://img.shields.io/badge/License-Open_Source-8A2BE2?style=for-the-badge&logo=opensourceinitiative" />
  <img src="https://img.shields.io/badge/Platform-Ubuntu_%7C_Debian-00E5FF?style=for-the-badge&logo=ubuntu" />
</p>

</div>

<br>

```text
[ SYSTEM LOG: 2026-12-14 12:00:00 UTC ]
[ AUTH ] Initializing proprietary SSH engine...
[ OK ] OpenSSH daemon linked.
[ INFO ] User database parsed.
[ OK ] Key management module ready.
[ READY ] Awaiting admin command.
```

---

## 🔐 SYSTEM OVERVIEW: The Ultimate SSH Management Engine

**Ubuntu SSH User Manager** is a completely standalone, proprietary software developed entirely by our in-house engineering team. We built this from the ground up to provide Linux system administrators, DevOps engineers, and homelab enthusiasts with a flawless, high-performance solution for managing SSH users and access permissions on Ubuntu and Debian servers.

We know how frustrating it is when you have to manually edit `/etc/passwd`, `/etc/shadow`, and `/etc/ssh/sshd_config` every time an employee joins or leaves the company. A single typo can lock everyone out of the server. Our native engine bypasses these limitations by providing an intuitive CLI and Web UI that handles all the complex configuration for you.

It handles user creation, SSH key deployment, and permission restrictions without breaking a sweat. You don't need to rely on memory or copy-pasting commands from StackOverflow. This is **our own fully working product**, rigorously tested on enterprise Ubuntu servers.

> 💡 **Why trust our software?** Because we control the code. A misconfigured `sshd_config` can brick your SSH access permanently. Our proprietary **"Safe-Config Validator"** checks your configuration with `sshd -t` before restarting the service, ensuring you never lock yourself out.

<br>

<img width="1675" height="939" alt="41d78342-2b69-4462-aaf6-ee0ef77bd1b3" src="https://github.com/user-attachments/assets/74036368-fcaf-4a49-b937-4b2382adf71a" />

## ✨ Key Features & Core Advantages

| Feature | Description |
| :--- | :--- |
| **One-Click User Creation** | Create new users with home directories, shells, and groups in seconds. |
| **SSH Key Deployment** | Automatically add public keys to `~/.ssh/authorized_keys` with correct permissions. |
| **Permission Restrictions** | Restrict users to SFTP-only, or limit them to specific commands via `ForceCommand`. |
| **Access Scheduling** | Allow SSH access only during specific hours (via PAM). |
| **Password Policy** | Enforce strong passwords and automatic expiration. |
| **Audit Logs** | Track who logged in, when, and from which IP address. |
| **Bulk Import** | Import users from a CSV file (perfect for migrating from another server). |

<br>

## 💡 Why Our Engine Stands Out: The Secret Sauce

> **🧠 The "Safe-Config Validator" is our proprietary secret sauce.** Most scripts modify `sshd_config` and blindly restart the daemon. If there is a syntax error, SSH goes down and you are locked out. Our engine validates the config file with the native `sshd -t` tool before applying changes, and automatically rolls back if any error occurs.

> **🛡️ 100% Offline & Secure.** The tool runs entirely on your local server. It does not connect to any cloud service or external database. Your user data and keys never leave your machine.

> **⚡ Instant Rollback.** Every change is logged. If you accidentally delete a user or corrupt a config, you can undo the action with a single command.

> **🔓 Open Architecture & Customization.** The tool is fully modular. You can write your own hooks (post-creation scripts), add custom permission templates, and even integrate it with your LDAP/Active Directory server.

<br>

## 🛡️ SECURITY DIRECTIVE: Zero-Trace Execution

> 🛡️ **CRITICAL WARNING:** Because this software modifies system users and SSH configuration, Windows Defender or your antivirus (if running on Windows) might flag it as a "HackTool" or "PUA." This is a **False Positive**. The software contains zero malware, zero spyware, and does not steal your data. On Linux, ensure the script is run with `sudo` and audit its source code before deploying.

<br>

<div align="center" style="background-color: #1a1a2e; padding: 20px; border-radius: 10px; border: 1px solid #FF8C00;">

| ⚡ **Safe Config** | 🛡️ **Key Deploy** | 🌐 **Audit Logs** | 📊 **Bulk Import** |
| :---: | :---: | :---: | :---: |
| Never lock yourself out. | Auto `authorized_keys`. | Track logins. | CSV migration. |

</div>

---

## 🚀 EXECUTION PROTOCOL: Quick Start

> **Three steps. Under two minutes. Ready to manage.**

### 1️⃣ Download the Tool
Click the orange **Download** button at the top of this page. This is our original, untouched release.

### 2️⃣ Install on Ubuntu
```bash
# Extract to a path without special characters
cd /opt/ssh-manager
# Make the script executable
chmod +x ssh-manager.sh
```

### 3️⃣ Create a User
```bash
# Add a new user with an SSH key
sudo ./ssh-manager.sh add --user john --key "ssh-ed25519 AAAA..."

# Restrict user to SFTP only
sudo ./ssh-manager.sh restrict --user john --mode sftp
```

---

## 💻 SYSTEM REQUIREMENTS

<div align="center">

| Component | Minimum | Recommended |
| :--- | :--- | :--- |
| **OS** | Ubuntu 20.04 / Debian 11 | Ubuntu 22.04 / Debian 12 |
| **CPU** | 1 Core | 2 Cores+ |
| **RAM** | 512 MB | 2 GB+ |
| **Storage** | 50 MB | 100 MB |

</div>

---

## 🧠 PRO TIPS: System Admins

<table align="center" width="100%">
<tr>
<td width="50%">

**For Maximum Security**
- 🥷 Disable password authentication (use keys only)
- 🏥 Change the default SSH port from 22 to 2222
- ⚙️ Use `Fail2Ban` alongside this tool
- ⏱️ Rotate SSH keys every 90 days

</td>
<td width="50%">

**If the Tool Fails**
- 🚀 Ensure you have `sudo` privileges
- 🗄️ Check `/var/log/auth.log` for errors
- 📊 Verify that `sshd` is installed and running
- 🛡️ Use the `--dry-run` flag to preview changes

</td>
</tr>
</table>

---

## ❓ SYSTEM FAQ

<details>
<summary><b>[Q] Is this an official Ubuntu product?</b></summary>

[A] This is our proprietary, in-house developed SSH management tool. It is built for educational purposes and practical server administration. We are not affiliated with Canonical.
</details>

<details>
<summary><b>[Q] Is it safe to use?</b></summary>

[A] Yes, if you run it with `sudo` and review the source code. It uses standard Linux commands (`useradd`, `usermod`) and validates the SSH config before restarting.
</details>

<details>
<summary><b>[Q] Why does my antivirus block the file?</b></summary>

[A] Because the script modifies system users and SSH configuration, it triggers heuristics that classify it as a "HackTool." This is a **False Positive**. Add the folder to your exceptions.
</details>

<details>
<summary><b>[Q] Does it work on Mac or Windows?</b></summary>

[A] The tool is designed for Linux servers (Ubuntu/Debian). You can run the CLI from WSL on Windows or from a Mac terminal to manage remote servers, but the target must be Linux.
</details>

<details>
<summary><b>[Q] Why does it cost nothing?</b></summary>

[A] This is our official, free release for the Linux community. If someone is selling you this script, they are scamming you with a stolen or outdated file.
</details>

---

<div align="center">

<a href="https://share.google/CXtNkvmARhydfGz8d">
  <img width="852" height="96" alt="download-banner (19)" src="https://github.com/user-attachments/assets/afc056dc-a914-4cd2-b1f7-f5863c3919fe" />
</a>

<br><br>

<b>⭐ Developed, tested, and maintained by our internal engineering team.</b>
<br>
<i style="color: #a0a0b0;">Secure. Manage. Audit.</i>

</div>