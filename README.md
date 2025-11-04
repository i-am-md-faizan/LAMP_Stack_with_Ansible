# ☁️ Automating LAMP Stack Deployment using Ansible on Ubuntu

This project automates the installation and configuration of the **LAMP stack (Linux, Apache, MySQL, PHP)** using **Ansible**.  
It demonstrates the power of **Infrastructure as Code (IaC)** to achieve consistent, repeatable, and fully automated server setups on Ubuntu.

---

## 🔧 Project Overview

Manually setting up Apache, PHP, and MySQL can be time-consuming and error-prone.  
With Ansible, this process becomes seamless — from updating the server to configuring services — all in one playbook.

### This playbook performs:
- 🧱 Apache2 installation and service enablement  
- 💡 PHP installation with required modules  
- 🗄️ MySQL server installation and startup  
- 🧾 PHP info page creation for validation  

---

## 🧩 Files Included

| File Name | Description |
|------------|-------------|
| `hosts` | Inventory file containing target server IPs and SSH details |
| `install_lamp.yml` | Main Ansible playbook for LAMP stack installation |
| `info.php` | PHP test file automatically created in `/var/www/html/` |

---

Linkedin Link: https://www.linkedin.com/posts/i-am-md-faizan_ansible-devops-cloud-activity-7391381948201431041-eu4F?utm_source=share&utm_medium=member_desktop&rcm=ACoAADqFwb0B3mY-3tfXzS8MUobP_65azcolSNo