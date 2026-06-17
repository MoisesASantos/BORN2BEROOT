#  Born2BeRoot – 42 Project

##  About the Project
**Born2BeRoot** is a *system administration* project from the *42 Common Core*.  
Its main goal is to **set up and secure a virtual machine** by following strict rules and best practices for system configuration.

The project focuses on **Linux system management**, **user privilege control**, and **security hardening** — key skills for any system administrator or DevOps engineer.

---

##  Objective
Create a **virtual machine** using **Debian** or **Rocky Linux**, properly configured and secured according to the project’s requirements.

The VM should include:
- Proper **partitioning**
- **LVM (Logical Volume Management)** setup
- A **functional user system**
- A strong **password policy**
- Secure **SSH configuration**
- **UFW firewall**
- **sudo** restrictions
- A **custom monitoring script**

---

##  Key Topics Covered
| Topic | Description |
|--------|-------------|
| Virtualization | Setting up a VM using VirtualBox or UTM |
| Partitioning | Using LVM for flexible disk management |
| User Management | Creating users and groups with proper privileges |
| Security | Implementing password and sudo policies |
| Network | Enabling SSH and configuring the firewall |
| Automation | Writing a monitoring script for system stats |

---

## Technologies Used
- **Debian 12 (Bookworm)** *(recommended)*  
- **LVM (Logical Volume Manager)**  
- **UFW (Uncomplicated Firewall)**  
- **SSH (Secure Shell)**  
-**Sudo** with restricted permissions  
- **Bash scripting** for system monitoring  

---

## System Setup Overview
During the installation of your virtual machine:

### Disk Partitioning (with LVM)
Typical setup:
```

/boot         → 500 MB
swap          → 2 GB
/root (/)     → Remaining space with LVM

````

###  User and Group Creation
- Create a **non-root user** (e.g., `moises`)  
- Add the user to the **sudo** and **user42** groups  
- Enforce **strong password policies** via `/etc/login.defs` and `PAM`

---

## Security Configuration

### Password Policy
Defined in `/etc/login.defs` and `/etc/pam.d/common-password`:
- Minimum length: **10 characters**
- Must contain **uppercase, lowercase, digit, and special character**
- Maximum age: **30 days**
- Minimum age: **2 days**

###  Sudo Configuration
Edit `/etc/sudoers.d/` to restrict usage:
```bash
Defaults    passwd_tries=3
Defaults    badpass_message="Wrong password!"
Defaults    logfile="/var/log/sudo/sudo.log"
Defaults    requiretty
Defaults    secure_path="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"
````

And allow only specific commands for authorized users.

### Firewall (UFW)

```bash
sudo apt install ufw
sudo ufw enable
sudo ufw allow 4242/tcp
sudo ufw status
```

### SSH Configuration

In `/etc/ssh/sshd_config`:

```
Port 4242
PermitRootLogin no
```

Then restart the service:

```bash
sudo systemctl restart ssh
```

---

## Monitoring Script (`monitoring.sh`)

This script runs automatically every 10 minutes via `cron` and displays system information:

Example output:

```
#Architecture: Linux debian 6.1.0-18-amd64 x86_64
#CPU physical: 2
#vCPU: 4
#Memory Usage: 512/2048MB (25%)
#Disk Usage: 3.4G/20G (17%)
#CPU load: 1.2%
#Last boot: 2025-10-10 13:45
#LVM use: yes
#Connections TCP: 2 ESTABLISHED
#User log: 1
#Network: IP 192.168.1.20 (08:00:27:ab:cd:ef)
#Sudo: 12 cmd
```

### Cron setup:

Edit your cron jobs with:

```bash
sudo crontab -e
```

Add:

```
*/10 * * * * /usr/local/bin/monitoring.sh
```

---

## How to Run

1. Open your virtual machine
2. Log in with your non-root user
3. Run:

   ```bash
   sudo ./monitoring.sh
   ```

   or wait for the **cron job** to execute automatically every 10 minutes.

---

## Testing & Validation

Use the **evaluation checklist** to verify:

* User creation and password policy ✅
* Sudo security configuration ✅
* UFW and SSH configuration ✅
* LVM partition setup ✅
* Monitoring script output ✅
* Host-only network accessibility ✅

---

## Learning Objectives

Through **Born2BeRoot**, you’ll learn:

* How to **configure a Linux system from scratch**
* How to apply **security best practices**
* How to automate monitoring with **Bash scripting**
* How to document and **audit system configurations**
* The basics of **system administration and DevOps**

---

## Why It Matters

This project bridges software engineering and system administration — helping you understand how **the environment you code in actually works**.

It lays the foundation for:

*  **NetPractice**
* **Inception**
*  **minishell**
* **DevOps & Cloud Administration**

---

## Makefile (Optional)

If you want to automate installation or testing scripts, you can include a custom Makefile:

```bash
make setup        # Run system setup tasks
make monitor      # Run monitoring script manually
make check        # Run system verification checks
```

---

## Conclusion

The **Born2BeRoot** project transforms you into a **Linux system administrator**.
It’s not just about creating a virtual machine — it’s about understanding how operating systems, security policies, and automation work together.

Once completed, you’ll have:

* A fully functional and secure VM 
* A custom monitoring system 
* A deeper understanding of Linux internals

---

> ⚙️ *“Born2BeRoot teaches that true control of a system begins with understanding how to protect it.”*
