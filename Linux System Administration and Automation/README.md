# Project 01: Linux System Administration and Automation

## Table of Contents

- [Project Overview](#project-overview)
- [Project Objectives](#project-objectives)
- [Project Architecture](#project-architecture)
- [Lab Environment](#lab-environment)
- [Tools and Technologies](#tools-and-technologies)
- [Prerequisites](#prerequisites)
- [Project Implementation](#project-implementation)
- [Final Project Structure](#final-project-structure)
- [Project Validation](#project-validation)
- [Troubleshooting](#troubleshooting)
- [Project Deliverables](#project-deliverables)
- [Learning Outcomes](#learning-outcomes)
- [Official References](#official-references)

---

## Project Overview

This project demonstrates enterprise-level Linux system administration and automation practices used in production infrastructure environments.

The implementation focuses on Linux server provisioning, user and permission management, SSH hardening, network configuration, firewall management, storage administration, application hosting, system services, resource monitoring, log management, Bash scripting, scheduled automation, backup and recovery, and system troubleshooting.

The objective is to configure and maintain a secure, reliable, automated, and production-oriented Linux server environment.

## Project Objectives

- Configure and administer Linux servers.
- Implement secure user and group management.
- Configure file permissions and access control lists.
- Implement SSH hardening and firewall security.
- Configure Linux networking and DNS resolution.
- Manage disks, partitions, filesystems, and LVM.
- Deploy and manage applications using systemd.
- Configure Nginx as a reverse proxy.
- Monitor system resources and application availability.
- Automate administrative tasks using Bash scripting.
- Configure scheduled jobs using Cron and systemd timers.
- Implement centralized local log management and rotation.
- Configure backup and recovery mechanisms.
- Perform system auditing and troubleshooting.
- Simulate infrastructure failures and recovery operations.

---

## Project Architecture

```mermaid
flowchart TD
    A[Administrator] -->|SSH| B[Linux Server]
    C[Application Users] --> D[UFW Firewall]
    D --> E[Nginx Reverse Proxy]
    E --> F[Application Service]
    F --> G[Application Storage]

    B --> H[User and Access Management]
    B --> I[Systemd Service Management]
    B --> J[Network Management]
    B --> K[LVM Storage Management]
    B --> L[Bash Automation]

    L --> M[Cron and Systemd Timers]
    M --> N[Health Monitoring]
    M --> O[Automated Backups]

    B --> P[System and Application Logs]
    P --> Q[Log Rotation and Auditing]

    O --> R[Backup Server]
```

---

## Lab Environment

The project uses two Ubuntu Linux servers to simulate a production server and a dedicated backup server.

| Component | Production Server | Backup Server |
|-----------|-------------------|---------------|
| Hostname | linux-prod-01 | linux-backup-01 |
| Operating System | Ubuntu Server 24.04 LTS | Ubuntu Server 24.04 LTS |
| CPU | 2 vCPU | 1-2 vCPU |
| RAM | 4 GB | 2 GB |
| OS Disk | 20 GB | 20 GB |
| Additional Disk | 10 GB | 20 GB recommended |
| Network | Private Network | Private Network |
| Purpose | Application hosting and administration | Backup and recovery |

### Supported Environments

- VMware Workstation
- Oracle VirtualBox
- AWS EC2
- Azure Virtual Machines
- Google Compute Engine
- Physical Linux servers

A full Linux virtual machine is recommended because storage management, firewall configuration, networking, and systemd operations may behave differently inside containers or WSL.

---

## Tools and Technologies

| Tool | Purpose |
|------|---------|
| Ubuntu Linux | Server operating system |
| Bash | Administration and automation |
| OpenSSH | Secure remote administration |
| UFW | Host-based firewall |
| Nginx | Web server and reverse proxy |
| Gunicorn | Python application server |
| Python Flask | Sample application |
| systemd | Service and process management |
| Cron | Scheduled automation |
| LVM | Logical volume management |
| ACL | Advanced file access control |
| rsync | File synchronization and backup |
| tar | Backup archive creation |
| Logrotate | Log rotation and retention |
| auditd | System auditing |
| Fail2ban | Protection against repeated authentication failures |
| sysstat | System performance monitoring |
| OpenSSL | TLS certificate generation |

---

## Prerequisites

- Basic Linux command-line knowledge.
- Basic networking knowledge.
- Two Linux virtual machines.
- SSH access to both servers.
- Administrative privileges.
- Internet connectivity for package installation.
- An additional unused disk attached to the production server.
- Basic understanding of Bash scripting.

> All destructive storage and failure simulation operations must be performed only on dedicated lab servers.

---

## Project Implementation

### Step 1: Provision and Configure Linux Servers

Create two Ubuntu Server virtual machines.

Configure the production server hostname.

```bash
sudo hostnamectl set-hostname linux-prod-01
```

Configure the backup server hostname.

```bash
sudo hostnamectl set-hostname linux-backup-01
```

Verify the hostname.

```bash
hostnamectl
hostname
```

Update the operating system on both servers.

```bash
sudo apt update
sudo apt upgrade -y
```

Configure the timezone.

```bash
sudo timedatectl set-timezone Asia/Kolkata
```

Enable network time synchronization.

```bash
sudo timedatectl set-ntp true
```

Verify the configuration.

```bash
timedatectl
uptime
uname -r
cat /etc/os-release
```

---

### Step 2: Install Required Packages

Install the required administration and troubleshooting packages on the production server.

```bash
sudo apt install -y \
    nginx \
    openssh-server \
    ufw \
    fail2ban \
    acl \
    lvm2 \
    rsync \
    curl \
    wget \
    unzip \
    tree \
    htop \
    sysstat \
    lsof \
    dnsutils \
    iputils-ping \
    traceroute \
    tcpdump \
    netcat-openbsd \
    auditd \
    audispd-plugins \
    logrotate \
    python3 \
    python3-venv \
    python3-pip \
    openssl
```

Install the required packages on the backup server.

```bash
sudo apt install -y \
    openssh-server \
    rsync \
    ufw \
    acl \
    tree
```

Verify installed packages.

```bash
dpkg -l
```

Verify important services.

```bash
systemctl status ssh
systemctl status nginx
systemctl status auditd
```

---

### Step 3: Configure User and Group Management

Create departmental groups.

```bash
sudo groupadd devops
sudo groupadd developers
sudo groupadd operations
```

Create administrative and application users.

```bash
sudo useradd -m -s /bin/bash -G devops,sudo devopsadmin

sudo useradd -m -s /bin/bash -G developers developer01

sudo useradd -m -s /bin/bash -G operations operator01
```

Create a dedicated application service account.

```bash
sudo useradd \
    --system \
    --user-group \
    --no-create-home \
    --shell /usr/sbin/nologin \
    appuser
```

Configure passwords for interactive users.

```bash
sudo passwd devopsadmin
sudo passwd developer01
sudo passwd operator01
```

Verify users and groups.

```bash
id devopsadmin
id developer01
id operator01
id appuser
```

```bash
getent group devops
getent group developers
getent group operations
```

Configure password expiration for a lab user.

```bash
sudo chage -M 90 -m 1 -W 7 developer01
```

Verify password policies.

```bash
sudo chage -l developer01
```

---

### Step 4: Configure Privilege Management Using Sudo

Create a restricted sudo configuration for the operations team.

```bash
sudo visudo -f /etc/sudoers.d/operations
```

Add the following configuration.

```text
%operations ALL=(root) /usr/bin/systemctl status nginx.service, /usr/bin/systemctl restart nginx.service
```

Configure the required permissions.

```bash
sudo chmod 440 /etc/sudoers.d/operations
```

Validate the sudo configuration.

```bash
sudo visudo -c
```

Switch to the operations user.

```bash
sudo -iu operator01
```

Verify available sudo privileges.

```bash
sudo -l
```

Test the permitted operation.

```bash
sudo systemctl restart nginx.service
```

Return to the administrative user.

```bash
exit
```

> Avoid granting unrestricted sudo privileges to application service accounts.

---

### Step 5: Configure File Permissions and Ownership

Create the application directory structure.

```bash
sudo mkdir -p /opt/enterprise-app
sudo mkdir -p /etc/enterprise-app
sudo mkdir -p /var/log/enterprise-app
sudo mkdir -p /srv/shared
sudo mkdir -p /var/backups/enterprise-app
```

Configure application ownership.

```bash
sudo chown root:appuser /opt/enterprise-app
sudo chmod 750 /opt/enterprise-app
```

Configure application configuration permissions.

```bash
sudo chown root:appuser /etc/enterprise-app
sudo chmod 750 /etc/enterprise-app
```

Configure application log permissions.

```bash
sudo chown appuser:appuser /var/log/enterprise-app
sudo chmod 750 /var/log/enterprise-app
```

Configure the shared directory.

```bash
sudo chown root:developers /srv/shared
sudo chmod 2770 /srv/shared
```

The setgid permission ensures that newly created files inherit the directory's group ownership.

Verify permissions.

```bash
ls -ld /opt/enterprise-app
ls -ld /etc/enterprise-app
ls -ld /var/log/enterprise-app
ls -ld /srv/shared
```

---

### Step 6: Implement Access Control Lists

Grant the operations user read and execute permissions on the shared directory.

```bash
sudo setfacl -m u:operator01:rx /srv/shared
```

Configure default ACL permissions.

```bash
sudo setfacl -d -m u:operator01:rx /srv/shared
```

Verify ACL configuration.

```bash
getfacl /srv/shared
```

Test access using the operations user.

```bash
sudo -u operator01 ls /srv/shared
```

Test developer access.

```bash
sudo -u developer01 touch /srv/shared/developer-test.txt
```

Verify ownership and permissions.

```bash
ls -l /srv/shared
getfacl /srv/shared/developer-test.txt
```

---

### Step 7: Configure Secure SSH Authentication

Generate an SSH key on the administrator's local machine.

```bash
ssh-keygen -t ed25519 -C "linux-administrator"
```

Copy the public key to the production server.

```bash
ssh-copy-id devopsadmin@PRODUCTION_SERVER_IP
```

Test SSH authentication.

```bash
ssh devopsadmin@PRODUCTION_SERVER_IP
```

Back up the SSH configuration.

```bash
sudo cp /etc/ssh/sshd_config \
    /etc/ssh/sshd_config.backup
```

Create an SSH hardening configuration.

```bash
sudo nano /etc/ssh/sshd_config.d/00-hardening.conf
```

Add the following configuration.

```text
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
PubkeyAuthentication yes
PermitEmptyPasswords no
MaxAuthTries 3
LoginGraceTime 30
X11Forwarding no
AllowUsers devopsadmin
```

Validate the configuration.

```bash
sudo sshd -t
```

Inspect the effective SSH configuration.

```bash
sudo sshd -T | grep -E \
'permitrootlogin|passwordauthentication|pubkeyauthentication|allowusers'
```

Reload SSH.

```bash
sudo systemctl reload ssh
```

Verify SSH connectivity from a second terminal.

```bash
ssh devopsadmin@PRODUCTION_SERVER_IP
```

> Keep the existing SSH session open until the new connection is successfully verified. Incorrect SSH configuration can lock administrators out of the server.

---

### Step 8: Configure Firewall Security Using UFW

Configure the default firewall policies.

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
```

Allow SSH from the administrator's IP address.

```bash
sudo ufw allow from ADMIN_IP to any port 22 proto tcp
```

Allow HTTP and HTTPS traffic.

```bash
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
```

Enable the firewall.

```bash
sudo ufw enable
```

Verify firewall rules.

```bash
sudo ufw status verbose
sudo ufw status numbered
```

Enable firewall logging.

```bash
sudo ufw logging on
```

Inspect firewall logs.

```bash
sudo journalctl -k | grep UFW
```

> Replace `ADMIN_IP` with the actual source IP used for SSH administration. Cloud security groups or network security groups must also permit the required traffic.

---

### Step 9: Configure Fail2ban

Create a dedicated Fail2ban configuration.

```bash
sudo nano /etc/fail2ban/jail.d/sshd.local
```

Add the following configuration.

```ini
[sshd]
enabled = true
port = ssh
backend = systemd
maxretry = 5
findtime = 10m
bantime = 1h
```

Enable and start Fail2ban.

```bash
sudo systemctl enable --now fail2ban
```

Verify the service.

```bash
sudo systemctl status fail2ban
```

Inspect the SSH jail.

```bash
sudo fail2ban-client status
sudo fail2ban-client status sshd
```

Inspect Fail2ban logs.

```bash
sudo journalctl -u fail2ban
```

---

### Step 10: Configure Linux Networking

Inspect available network interfaces.

```bash
ip link show
ip addr show
ip -br addr
```

Inspect the routing table.

```bash
ip route show
```

Inspect DNS configuration.

```bash
resolvectl status
cat /etc/resolv.conf
```

Inspect active network connections.

```bash
sudo ss -tulnp
```

#### Configure Local Hostname Resolution

Edit the hosts file on both servers.

```bash
sudo nano /etc/hosts
```

Add the private IP addresses.

```text
192.168.56.10 linux-prod-01
192.168.56.20 linux-backup-01
```

Replace the example addresses with the actual server IP addresses.

Verify hostname resolution.

```bash
getent hosts linux-prod-01
getent hosts linux-backup-01
```

Test communication between servers.

```bash
ping -c 4 linux-backup-01
```

Test DNS resolution.

```bash
dig ubuntu.com
nslookup ubuntu.com
```

Test outbound HTTP connectivity.

```bash
curl -I https://ubuntu.com
```

---

### Step 11: Configure Static IP Addressing Using Netplan

Inspect the available Netplan configuration.

```bash
ls -l /etc/netplan/
sudo netplan get
```

Back up the existing configuration.

```bash
sudo cp -a /etc/netplan /root/netplan-backup
```

For a local VM using a dedicated host-only network, an example static IP configuration is shown below.

```yaml
network:
  version: 2
  ethernets:
    enp0s8:
      dhcp4: false
      addresses:
        - 192.168.56.10/24
```

Add the configuration to the appropriate Netplan file.

Validate the configuration.

```bash
sudo netplan generate
```

Test the configuration.

```bash
sudo netplan try
```

Apply the configuration.

```bash
sudo netplan apply
```

Verify the network interface.

```bash
ip -br addr
ip route
```

> Interface names and IP addresses vary between environments. Preserve the existing internet-facing interface configuration. Cloud virtual machines should normally retain their provider-managed network configuration.

---

### Step 12: Perform Network Troubleshooting

Inspect listening ports.

```bash
sudo ss -tulnp
```

Identify the process using port 80.

```bash
sudo lsof -i :80
```

Test SSH connectivity to the backup server.

```bash
nc -zv linux-backup-01 22
```

Trace the network path.

```bash
traceroute ubuntu.com
```

Capture HTTP traffic.

```bash
sudo tcpdump -i any -nn port 80
```

Capture DNS traffic.

```bash
sudo tcpdump -i any -nn port 53
```

Generate an HTTP request from another terminal.

```bash
curl http://PRODUCTION_SERVER_IP
```

Stop packet capture using `Ctrl+C`.

---

### Step 13: Configure Disk Partitioning and LVM

Attach an additional unused disk to the production server.

Inspect available storage devices.

```bash
lsblk
sudo fdisk -l
df -hT
```

For this lab, assume the additional unused disk is `/dev/sdb`.

> Verify the disk name before proceeding. The following operations modify disk metadata and can destroy existing data if the wrong disk is selected.

Create a GPT partition table and an LVM partition.

```bash
sudo fdisk /dev/sdb
```

Use the following interactive options.

```text
g       Create GPT partition table
n       Create new partition
Enter   Default partition number
Enter   Default first sector
Enter   Default last sector
t       Change partition type
L       List partition types
        Select Linux LVM
w       Write changes
```

Refresh the partition table.

```bash
sudo partprobe /dev/sdb
```

Verify the partition.

```bash
lsblk
```

Create the physical volume.

```bash
sudo pvcreate /dev/sdb1
```

Create the volume group.

```bash
sudo vgcreate vg_app /dev/sdb1
```

Create a logical volume.

```bash
sudo lvcreate -L 5G -n lv_data vg_app
```

Create an EXT4 filesystem.

```bash
sudo mkfs.ext4 /dev/vg_app/lv_data
```

Create the mount point.

```bash
sudo mkdir -p /data
```

Mount the logical volume.

```bash
sudo mount /dev/vg_app/lv_data /data
```

Verify LVM configuration.

```bash
sudo pvs
sudo vgs
sudo lvs
df -hT /data
```

---

### Step 14: Configure Persistent Storage Mounting

Retrieve the filesystem UUID.

```bash
sudo blkid /dev/vg_app/lv_data
```

Back up the filesystem table.

```bash
sudo cp /etc/fstab /etc/fstab.backup
```

Edit the filesystem table.

```bash
sudo nano /etc/fstab
```

Add the following entry.

```text
UUID=YOUR_FILESYSTEM_UUID /data ext4 defaults 0 2
```

Reload systemd configuration.

```bash
sudo systemctl daemon-reload
```

Validate the filesystem table.

```bash
sudo findmnt --verify
```

Test persistent mounting.

```bash
sudo umount /data
sudo mount -a
```

Verify the mounted filesystem.

```bash
findmnt /data
df -hT /data
```

Create application data directories.

```bash
sudo mkdir -p /data/enterprise-app
sudo chown appuser:appuser /data/enterprise-app
sudo chmod 750 /data/enterprise-app
```

---

### Step 15: Perform Online LVM Storage Expansion

Inspect the available volume group capacity.

```bash
sudo vgs
sudo lvs
```

Extend the logical volume by 2 GB.

```bash
sudo lvextend -L +2G -r /dev/vg_app/lv_data
```

The `-r` option automatically resizes the supported filesystem.

Verify the expanded storage.

```bash
sudo lvs
df -hT /data
```

Expected result:

```text
Initial logical volume size: 5 GB
Additional storage:          2 GB
Final logical volume size:   7 GB
```

This demonstrates storage expansion without unmounting the EXT4 filesystem.

---

### Step 16: Configure Process and Resource Management

Inspect running processes.

```bash
ps aux
ps -ef
top
htop
```

Inspect CPU and memory utilization.

```bash
free -h
uptime
vmstat 1 5
mpstat 1 5
```

Inspect disk performance.

```bash
iostat -xz 1 5
```

Inspect resource utilization by process.

```bash
pidstat 1 5
```

Create a temporary background process.

```bash
sleep 300 &
```

Retrieve the process ID.

```bash
PID=$!
echo "$PID"
```

Inspect the process.

```bash
ps -p "$PID" -o pid,ppid,user,ni,stat,cmd
```

Modify its scheduling priority.

```bash
renice 10 -p "$PID"
```

Terminate the process gracefully.

```bash
kill -TERM "$PID"
```

Verify process termination.

```bash
ps -p "$PID"
```

---

### Step 17: Deploy a Sample Python Application

Create a Python virtual environment.

```bash
sudo python3 -m venv /opt/enterprise-app/venv
```

Install application dependencies.

```bash
sudo /opt/enterprise-app/venv/bin/pip install flask gunicorn
```

Create the application file.

```bash
sudo nano /opt/enterprise-app/app.py
```

Add the following application code.

```python
from flask import Flask, jsonify
from datetime import datetime, timezone
import socket

app = Flask(__name__)

@app.route("/")
def home():
    return jsonify({
        "application": "Enterprise Linux Application",
        "status": "running",
        "hostname": socket.gethostname()
    })

@app.route("/health")
def health():
    return jsonify({
        "status": "healthy",
        "timestamp": datetime.now(timezone.utc).isoformat()
    })

if __name__ == "__main__":
    app.run(host="127.0.0.1", port=8000)
```

Create the application configuration file.

```bash
sudo nano /etc/enterprise-app/app.env
```

Add the following configuration.

```text
APP_ENV=production
PYTHONUNBUFFERED=1
```

Configure application permissions.

```bash
sudo chown -R root:appuser /opt/enterprise-app
sudo chmod 750 /opt/enterprise-app
sudo chmod 640 /opt/enterprise-app/app.py

sudo chown root:appuser /etc/enterprise-app/app.env
sudo chmod 640 /etc/enterprise-app/app.env
```

Test the application manually.

```bash
cd /opt/enterprise-app
```

If the current user cannot access the directory, run the application using the service account.

```bash
sudo -u appuser \
    /opt/enterprise-app/venv/bin/gunicorn \
    --chdir /opt/enterprise-app \
    --bind 127.0.0.1:8000 \
    app:app
```

From another terminal, test the application.

```bash
curl http://127.0.0.1:8000/
curl http://127.0.0.1:8000/health
```

Stop the manually started application using `Ctrl+C`.

---

### Step 18: Configure Application Service Using systemd

Create a systemd service file.

```bash
sudo nano /etc/systemd/system/enterprise-app.service
```

Add the following configuration.

```ini
[Unit]
Description=Enterprise Python Application
After=network.target
RequiresMountsFor=/data/enterprise-app

[Service]
Type=simple
User=appuser
Group=appuser

WorkingDirectory=/opt/enterprise-app
EnvironmentFile=/etc/enterprise-app/app.env

ExecStart=/opt/enterprise-app/venv/bin/gunicorn \
    --workers 2 \
    --bind 127.0.0.1:8000 \
    --access-logfile /var/log/enterprise-app/access.log \
    --error-logfile /var/log/enterprise-app/error.log \
    app:app

Restart=on-failure
RestartSec=5

NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=strict
ProtectHome=true

ReadWritePaths=/var/log/enterprise-app
ReadWritePaths=/data/enterprise-app

MemoryMax=512M
CPUQuota=80%

[Install]
WantedBy=multi-user.target
```

Reload systemd.

```bash
sudo systemctl daemon-reload
```

Enable and start the application.

```bash
sudo systemctl enable --now enterprise-app
```

Verify the service.

```bash
sudo systemctl status enterprise-app
```

Inspect application logs.

```bash
sudo journalctl -u enterprise-app -n 50
```

Test the health endpoint.

```bash
curl http://127.0.0.1:8000/health
```

Inspect service security settings.

```bash
sudo systemd-analyze security enterprise-app.service
```

---

### Step 19: Configure Nginx Reverse Proxy

Create an Nginx virtual host configuration.

```bash
sudo nano /etc/nginx/sites-available/enterprise-app
```

Add the following configuration.

```nginx
server {
    listen 80;
    server_name _;

    access_log /var/log/nginx/enterprise-app-access.log;
    error_log /var/log/nginx/enterprise-app-error.log;

    location / {
        proxy_pass http://127.0.0.1:8000;

        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;

        proxy_set_header X-Forwarded-For
                         $proxy_add_x_forwarded_for;

        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_connect_timeout 5s;
        proxy_read_timeout 30s;
    }
}
```

Enable the configuration.

```bash
sudo ln -s \
    /etc/nginx/sites-available/enterprise-app \
    /etc/nginx/sites-enabled/enterprise-app
```

Disable the default virtual host.

```bash
sudo rm -f /etc/nginx/sites-enabled/default
```

Validate Nginx configuration.

```bash
sudo nginx -t
```

Enable and reload Nginx.

```bash
sudo systemctl enable --now nginx
sudo systemctl reload nginx
```

Test the application.

```bash
curl http://127.0.0.1/
curl http://127.0.0.1/health
```

Access the application from the browser.

```text
http://PRODUCTION_SERVER_IP
```

#### Application Traffic Flow

```mermaid
flowchart LR
    A[Client Browser] -->|HTTP Port 80| B[UFW Firewall]
    B --> C[Nginx Reverse Proxy]
    C -->|Localhost Port 8000| D[Gunicorn]
    D --> E[Flask Application]
    E --> D
    D --> C
    C --> A
```

The Gunicorn application is bound to localhost and is not directly exposed to external clients.

---

### Step 20: Configure HTTPS Using OpenSSL

Create a directory for TLS certificates.

```bash
sudo mkdir -p /etc/nginx/ssl
```

Generate a self-signed certificate.

```bash
sudo openssl req \
    -x509 \
    -nodes \
    -days 365 \
    -newkey rsa:2048 \
    -keyout /etc/nginx/ssl/enterprise-app.key \
    -out /etc/nginx/ssl/enterprise-app.crt \
    -subj "/CN=linux-prod-01" \
    -addext "subjectAltName=DNS:linux-prod-01"
```

Secure the private key.

```bash
sudo chmod 600 /etc/nginx/ssl/enterprise-app.key
```

Replace the existing Nginx virtual host configuration.

```bash
sudo nano /etc/nginx/sites-available/enterprise-app
```

Add the following configuration.

```nginx
server {
    listen 80;
    server_name _;

    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    server_name linux-prod-01;

    ssl_certificate /etc/nginx/ssl/enterprise-app.crt;
    ssl_certificate_key /etc/nginx/ssl/enterprise-app.key;

    ssl_protocols TLSv1.2 TLSv1.3;

    access_log /var/log/nginx/enterprise-app-access.log;
    error_log /var/log/nginx/enterprise-app-error.log;

    location / {
        proxy_pass http://127.0.0.1:8000;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;

        proxy_set_header X-Forwarded-For
                         $proxy_add_x_forwarded_for;

        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Validate and reload Nginx.

```bash
sudo nginx -t
sudo systemctl reload nginx
```

Test HTTP redirection.

```bash
curl -I http://127.0.0.1
```

Test HTTPS.

```bash
curl -k https://127.0.0.1/health
```

> The self-signed certificate and `curl -k` are used only for lab validation. Production environments should use trusted TLS certificates and certificate verification.

---

### Step 21: Configure System and Application Log Management

Inspect system logs.

```bash
sudo journalctl -xe
sudo journalctl -p err
sudo journalctl --since today
```

Inspect SSH logs.

```bash
sudo journalctl -u ssh
```

Inspect Nginx logs.

```bash
sudo tail -f /var/log/nginx/enterprise-app-access.log
```

Inspect application logs.

```bash
sudo tail -f /var/log/enterprise-app/error.log
```

Configure persistent systemd journal storage.

```bash
sudo mkdir -p /etc/systemd/journald.conf.d
```

```bash
sudo nano /etc/systemd/journald.conf.d/retention.conf
```

Add the following configuration.

```ini
[Journal]
Storage=persistent
SystemMaxUse=500M
MaxRetentionSec=30day
```

Restart journald.

```bash
sudo systemctl restart systemd-journald
```

Verify journal storage usage.

```bash
journalctl --disk-usage
```

---

### Step 22: Configure Log Rotation

Create an application log rotation configuration.

```bash
sudo nano /etc/logrotate.d/enterprise-app
```

Add the following configuration.

```text
/var/log/enterprise-app/*.log {
    daily
    rotate 14
    compress
    delaycompress
    missingok
    notifempty
    su appuser appuser
    create 0640 appuser appuser
    sharedscripts

    postrotate
        /usr/bin/systemctl kill --kill-who=main \
        --signal=USR1 enterprise-app.service
    endscript
}
```

The USR1 signal instructs Gunicorn to reopen its log files.

Validate the configuration.

```bash
sudo logrotate -d /etc/logrotate.d/enterprise-app
```

Force log rotation for testing.

```bash
sudo logrotate -f /etc/logrotate.d/enterprise-app
```

Verify rotated log files.

```bash
sudo ls -lh /var/log/enterprise-app/
```

---

### Step 23: Implement Linux Health Monitoring Using Bash

Create an automation directory.

```bash
sudo mkdir -p /opt/automation
```

Create a health monitoring script.

```bash
sudo nano /opt/automation/health-check.sh
```

Add the following script.

```bash
#!/usr/bin/env bash

set -euo pipefail

LOG_FILE="/var/log/linux-health.log"
DISK_THRESHOLD=80
MEMORY_THRESHOLD=85
STATUS=0

log() {
    echo "$(date '+%F %T') - $1" >> "$LOG_FILE"
}

log "Starting system health check"

DISK_USAGE=$(df -P /data | awk 'NR==2 {
    gsub("%","",$5); print $5
}')

MEMORY_USAGE=$(free | awk '/Mem:/ {
    printf "%.0f", ($2-$7)/$2*100
}')

if (( DISK_USAGE >= DISK_THRESHOLD )); then
    log "WARNING: Disk usage is ${DISK_USAGE}%"
    STATUS=1
else
    log "Disk usage is normal: ${DISK_USAGE}%"
fi

if (( MEMORY_USAGE >= MEMORY_THRESHOLD )); then
    log "WARNING: Memory usage is ${MEMORY_USAGE}%"
    STATUS=1
else
    log "Memory usage is normal: ${MEMORY_USAGE}%"
fi

for SERVICE in nginx enterprise-app ssh; do
    if systemctl is-active --quiet "$SERVICE"; then
        log "Service $SERVICE is running"
    else
        log "CRITICAL: Service $SERVICE is not running"
        STATUS=1
    fi
done

if curl -fsS --max-time 5 \
    http://127.0.0.1:8000/health > /dev/null; then

    log "Application health check passed"
else
    log "CRITICAL: Application health check failed"
    STATUS=1
fi

log "Health check completed"

exit "$STATUS"
```

Configure script permissions.

```bash
sudo chown root:root /opt/automation/health-check.sh
sudo chmod 750 /opt/automation/health-check.sh
```

Validate Bash syntax.

```bash
sudo bash -n /opt/automation/health-check.sh
```

Execute the script.

```bash
sudo /opt/automation/health-check.sh
```

Inspect the monitoring logs.

```bash
sudo cat /var/log/linux-health.log
```

---

### Step 24: Implement Automated Service Recovery

Create a service recovery script.

```bash
sudo nano /opt/automation/service-recovery.sh
```

Add the following script.

```bash
#!/usr/bin/env bash

set -euo pipefail

LOG_FILE="/var/log/service-recovery.log"
SERVICES=("nginx" "enterprise-app")

log() {
    echo "$(date '+%F %T') - $1" >> "$LOG_FILE"
}

for SERVICE in "${SERVICES[@]}"; do

    if systemctl is-active --quiet "$SERVICE"; then

        log "$SERVICE is running"

    else

        log "$SERVICE is stopped. Attempting recovery."

        if [[ "$SERVICE" == "nginx" ]]; then
            if ! nginx -t; then
                log "CRITICAL: Invalid Nginx configuration"
                continue
            fi
        fi

        if systemctl restart "$SERVICE"; then

            if systemctl is-active --quiet "$SERVICE"; then
                log "$SERVICE recovered successfully"
            else
                log "CRITICAL: $SERVICE is not active"
            fi

        else
            log "CRITICAL: Failed to recover $SERVICE"
        fi

    fi

done
```

Configure script permissions.

```bash
sudo chown root:root /opt/automation/service-recovery.sh
sudo chmod 750 /opt/automation/service-recovery.sh
```

Validate the script.

```bash
sudo bash -n /opt/automation/service-recovery.sh
```

Simulate a service failure.

```bash
sudo systemctl stop nginx
```

Execute the recovery script.

```bash
sudo /opt/automation/service-recovery.sh
```

Verify recovery.

```bash
sudo systemctl status nginx
sudo cat /var/log/service-recovery.log
```

> Automatic recovery should be disabled during planned maintenance to prevent intentionally stopped services from being restarted.

---

### Step 25: Configure Scheduled Automation Using Cron

Verify the Cron service.

```bash
sudo systemctl enable --now cron
sudo systemctl status cron
```

Create the administrative Cron configuration.

```bash
sudo nano /etc/cron.d/linux-automation
```

Add the following configuration.

```cron
SHELL=/bin/bash
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin

*/5 * * * * root /usr/bin/flock -n /run/health-check.lock /opt/automation/health-check.sh

*/10 * * * * root /usr/bin/flock -n /run/service-recovery.lock /opt/automation/service-recovery.sh
```

Configure file permissions.

```bash
sudo chmod 644 /etc/cron.d/linux-automation
```

Verify scheduled jobs.

```bash
sudo cat /etc/cron.d/linux-automation
```

Inspect Cron execution logs.

```bash
sudo journalctl -u cron
```

#### Cron Schedule Format

```text
* * * * *
| | | | |
| | | | +--- Day of week
| | | +----- Month
| | +------- Day of month
| +--------- Hour
+----------- Minute
```

---

### Step 26: Implement Automated Local Backups

Create the backup script.

```bash
sudo nano /opt/automation/backup.sh
```

Add the following script.

```bash
#!/usr/bin/env bash

set -euo pipefail

umask 077

BACKUP_DIR="/var/backups/enterprise-app"
TIMESTAMP=$(date '+%Y-%m-%d_%H-%M-%S')
BACKUP_FILE="enterprise-app-${TIMESTAMP}.tar.gz"
LOG_FILE="/var/log/enterprise-backup.log"

mkdir -p "$BACKUP_DIR"

log() {
    echo "$(date '+%F %T') - $1" >> "$LOG_FILE"
}

log "Starting application backup"

tar -czf "$BACKUP_DIR/${BACKUP_FILE}.partial" \
    --exclude='opt/enterprise-app/venv' \
    -C / \
    opt/enterprise-app \
    etc/enterprise-app \
    etc/nginx/sites-available/enterprise-app \
    etc/systemd/system/enterprise-app.service \
    data/enterprise-app

mv "$BACKUP_DIR/${BACKUP_FILE}.partial" \
   "$BACKUP_DIR/$BACKUP_FILE"

cd "$BACKUP_DIR"

sha256sum "$BACKUP_FILE" > "${BACKUP_FILE}.sha256"

sha256sum -c "${BACKUP_FILE}.sha256"

log "Backup completed: $BACKUP_FILE"

find "$BACKUP_DIR" -maxdepth 1 -type f \
    \( -name 'enterprise-app-*.tar.gz' \
    -o -name 'enterprise-app-*.tar.gz.sha256' \) \
    -mtime +7 -delete

log "Backup retention cleanup completed"
```

Configure permissions.

```bash
sudo chmod 750 /opt/automation/backup.sh
sudo chown root:root /opt/automation/backup.sh
```

Secure the backup directory.

```bash
sudo chmod 700 /var/backups/enterprise-app
```

Execute the backup script.

```bash
sudo /opt/automation/backup.sh
```

Verify backup files.

```bash
sudo ls -lh /var/backups/enterprise-app/
```

Inspect backup logs.

```bash
sudo cat /var/log/enterprise-backup.log
```

> This file-based backup is suitable for the sample application. Applications with active databases require application-consistent database backup procedures.

---

### Step 27: Configure Remote Backups Using Rsync

#### Configure the Backup Server

Create a dedicated backup user.

```bash
sudo useradd -m -s /bin/bash backupuser
```

Create the remote backup directory.

```bash
sudo mkdir -p /srv/backups/linux-prod-01
```

Configure ownership and permissions.

```bash
sudo chown backupuser:backupuser \
    /srv/backups/linux-prod-01

sudo chmod 700 /srv/backups/linux-prod-01
```

Configure the backup server firewall.

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing

sudo ufw allow from ADMIN_IP to any port 22 proto tcp

sudo ufw allow from PRODUCTION_PRIVATE_IP \
    to any port 22 proto tcp

sudo ufw enable
```

#### Configure the Production Server

Generate a dedicated SSH key for backup automation.

```bash
sudo ssh-keygen \
    -t ed25519 \
    -f /root/.ssh/backup_ed25519 \
    -N ""
```

Display the public key.

```bash
sudo cat /root/.ssh/backup_ed25519.pub
```

On the backup server, create the authorized keys file.

```bash
sudo install -d -m 700 \
    -o backupuser -g backupuser \
    /home/backupuser/.ssh
```

```bash
sudo nano /home/backupuser/.ssh/authorized_keys
```

Add the production server's public key with restrictions.

```text
restrict,from="PRODUCTION_PRIVATE_IP" ssh-ed25519 YOUR_PUBLIC_KEY
```

Configure permissions.

```bash
sudo chown backupuser:backupuser \
    /home/backupuser/.ssh/authorized_keys

sudo chmod 600 \
    /home/backupuser/.ssh/authorized_keys
```

Test authentication from the production server.

```bash
sudo ssh \
    -i /root/.ssh/backup_ed25519 \
    backupuser@linux-backup-01
```

Verify the backup server's SSH host fingerprint before accepting it.

Create a remote backup synchronization script.

```bash
sudo nano /opt/automation/remote-backup.sh
```

Add the following script.

```bash
#!/usr/bin/env bash

set -euo pipefail

rsync -av \
    --partial \
    -e "ssh -i /root/.ssh/backup_ed25519 \
    -o BatchMode=yes \
    -o StrictHostKeyChecking=yes" \
    /var/backups/enterprise-app/ \
    backupuser@linux-backup-01:/srv/backups/linux-prod-01/
```

Configure permissions.

```bash
sudo chmod 750 /opt/automation/remote-backup.sh
sudo chown root:root /opt/automation/remote-backup.sh
```

Execute the synchronization.

```bash
sudo /opt/automation/remote-backup.sh
```

Verify the backup files on the backup server.

```bash
sudo ls -lh /srv/backups/linux-prod-01/
```

> The remote synchronization intentionally excludes the `--delete` option to prevent local backup deletion from automatically removing remote backup copies. Production backup systems should additionally use immutable storage and independent retention policies.

---

### Step 28: Configure Backup Automation Using systemd Timers

Create a backup service.

```bash
sudo nano /etc/systemd/system/enterprise-backup.service
```

Add the following configuration.

```ini
[Unit]
Description=Enterprise Application Backup
Wants=network-online.target
After=network-online.target
RequiresMountsFor=/data/enterprise-app

[Service]
Type=oneshot
User=root

ExecStart=/usr/bin/flock /run/enterprise-backup.lock /opt/automation/backup.sh
ExecStart=/opt/automation/remote-backup.sh
```

Create the systemd timer.

```bash
sudo nano /etc/systemd/system/enterprise-backup.timer
```

Add the following configuration.

```ini
[Unit]
Description=Daily Enterprise Application Backup

[Timer]
OnCalendar=*-*-* 02:00:00
Persistent=true
Unit=enterprise-backup.service

[Install]
WantedBy=timers.target
```

Reload systemd.

```bash
sudo systemctl daemon-reload
```

Enable and start the timer.

```bash
sudo systemctl enable --now enterprise-backup.timer
```

Verify scheduled timers.

```bash
systemctl list-timers --all
```

Manually test the backup service.

```bash
sudo systemctl start enterprise-backup.service
```

Inspect execution logs.

```bash
sudo journalctl -u enterprise-backup.service
```

---

### Step 29: Perform Backup Restoration and Disaster Recovery

List available backups.

```bash
sudo ls -lh /var/backups/enterprise-app/
```

Select the required backup file.

```bash
BACKUP_FILE="enterprise-app-YYYY-MM-DD_HH-MM-SS.tar.gz"
```

Verify backup integrity.

```bash
sudo bash -c \
"cd /var/backups/enterprise-app && \
sha256sum -c '${BACKUP_FILE}.sha256'"
```

Inspect archive contents.

```bash
sudo tar -tzf \
    "/var/backups/enterprise-app/$BACKUP_FILE"
```

Create an isolated restoration directory.

```bash
sudo mkdir -p /restore-test
```

Extract the backup.

```bash
sudo tar -xzf \
    "/var/backups/enterprise-app/$BACKUP_FILE" \
    -C /restore-test
```

Verify restored files.

```bash
sudo tree /restore-test
```

Compare the restored application with the original application.

```bash
sudo diff \
    /opt/enterprise-app/app.py \
    /restore-test/opt/enterprise-app/app.py
```

#### Simulate Application File Loss

Temporarily disable automated service recovery.

```bash
sudo mv /etc/cron.d/linux-automation \
    /root/linux-automation.disabled
```

Stop the application.

```bash
sudo systemctl stop enterprise-app
```

Move the existing application file.

```bash
sudo mv /opt/enterprise-app/app.py \
    /opt/enterprise-app/app.py.failed
```

Restore the application file.

```bash
sudo cp \
    /restore-test/opt/enterprise-app/app.py \
    /opt/enterprise-app/app.py
```

Restore ownership and permissions.

```bash
sudo chown root:appuser /opt/enterprise-app/app.py
sudo chmod 640 /opt/enterprise-app/app.py
```

Start the application.

```bash
sudo systemctl start enterprise-app
```

Validate application recovery.

```bash
curl http://127.0.0.1:8000/health
curl -k https://127.0.0.1/health
```

Re-enable automated monitoring and recovery.

```bash
sudo mv /root/linux-automation.disabled \
    /etc/cron.d/linux-automation
```

Record the recovery time and the timestamp of the restored backup.

| Metric | Description |
|--------|-------------|
| RTO | Time required to restore application availability |
| RPO | Maximum acceptable data loss measured in time |
| Backup Integrity | Successful checksum verification |
| Recovery Validation | Successful application health check |

---

### Step 30: Configure Linux System Auditing

Enable the audit service.

```bash
sudo systemctl enable --now auditd
```

Create persistent audit rules.

```bash
sudo nano /etc/audit/rules.d/enterprise.rules
```

Add the following rules.

```text
-w /etc/passwd -p wa -k user_management
-w /etc/group -p wa -k group_management
-w /etc/shadow -p wa -k password_changes
-w /etc/sudoers -p wa -k privilege_changes
-w /etc/sudoers.d/ -p wa -k privilege_changes
-w /etc/ssh/ -p wa -k ssh_configuration
-w /etc/nginx/ -p wa -k nginx_configuration
-w /opt/enterprise-app/ -p wa -k application_changes
-w /opt/automation/ -p wa -k automation_changes
```

Load the audit rules.

```bash
sudo augenrules --load
```

Verify active rules.

```bash
sudo auditctl -l
```

Generate an auditable application configuration change.

```bash
sudo touch /opt/enterprise-app/audit-test.txt
```

Search audit records.

```bash
sudo ausearch -k application_changes -i
```

Inspect user management events.

```bash
sudo ausearch -k user_management -i
```

Generate an audit summary.

```bash
sudo aureport --summary
```

Remove the test file.

```bash
sudo rm /opt/enterprise-app/audit-test.txt
```

---

### Step 31: Configure System Resource Limits

Create a resource limits configuration.

```bash
sudo nano /etc/security/limits.d/enterprise.conf
```

Add the following configuration.

```text
@developers soft nofile 4096
@developers hard nofile 8192

@operations soft nofile 4096
@operations hard nofile 8192
```

Start a new login session for the developer user.

```bash
sudo -iu developer01
```

Verify resource limits.

```bash
ulimit -Sn
ulimit -Hn
```

Return to the administrator session.

```bash
exit
```

Inspect application service resource limits.

```bash
systemctl show enterprise-app \
    -p MemoryMax \
    -p CPUQuotaPerSecUSec \
    -p TasksMax
```

> PAM limits apply to supported login sessions. Systemd-managed services should use systemd resource control directives.

---

### Step 32: Implement Linux Kernel Network Hardening

Create a dedicated sysctl configuration.

```bash
sudo nano /etc/sysctl.d/99-enterprise-hardening.conf
```

Add the following configuration.

```text
net.ipv4.conf.all.accept_redirects = 0
net.ipv4.conf.default.accept_redirects = 0

net.ipv4.conf.all.send_redirects = 0
net.ipv4.conf.default.send_redirects = 0

net.ipv4.conf.all.accept_source_route = 0
net.ipv4.conf.default.accept_source_route = 0

net.ipv4.tcp_syncookies = 1

kernel.randomize_va_space = 2
```

Apply the configuration.

```bash
sudo sysctl --system
```

Verify the settings.

```bash
sysctl net.ipv4.tcp_syncookies
sysctl net.ipv4.conf.all.accept_redirects
sysctl kernel.randomize_va_space
```

> Kernel hardening settings must be evaluated against application and networking requirements before applying them to production infrastructure.

---

### Step 33: Configure Automation Log Rotation

Create a log rotation configuration for administration scripts.

```bash
sudo nano /etc/logrotate.d/linux-automation
```

Add the following configuration.

```text
/var/log/linux-health.log
/var/log/service-recovery.log
/var/log/enterprise-backup.log
{
    weekly
    rotate 4
    compress
    delaycompress
    missingok
    notifempty
    create 0640 root adm
}
```

Validate the configuration.

```bash
sudo logrotate -d /etc/logrotate.d/linux-automation
```

Test log rotation.

```bash
sudo logrotate -f /etc/logrotate.d/linux-automation
```

Verify the log files.

```bash
sudo ls -lh /var/log/linux-health*
sudo ls -lh /var/log/service-recovery*
sudo ls -lh /var/log/enterprise-backup*
```

---

### Step 34: Simulate Production Failure Scenarios

Perform the following failure scenarios to validate troubleshooting and recovery capabilities.

#### Scenario 1: Application Service Failure

Stop the application.

```bash
sudo systemctl stop enterprise-app
```

Test application availability.

```bash
curl -k https://127.0.0.1/health
```

Expected result:

```text
502 Bad Gateway
```

Identify the failed service.

```bash
sudo systemctl status enterprise-app
sudo journalctl -u enterprise-app -n 50
```

Recover the service.

```bash
sudo /opt/automation/service-recovery.sh
```

Verify recovery.

```bash
curl -k https://127.0.0.1/health
```

#### Scenario 2: Nginx Configuration Failure

Back up the virtual host configuration.

```bash
sudo cp /etc/nginx/sites-available/enterprise-app \
    /root/enterprise-app.nginx.backup
```

Introduce an invalid directive.

```bash
echo "invalid_directive;" | \
    sudo tee -a /etc/nginx/sites-available/enterprise-app
```

Validate the configuration.

```bash
sudo nginx -t
```

Restore the valid configuration.

```bash
sudo cp /root/enterprise-app.nginx.backup \
    /etc/nginx/sites-available/enterprise-app
```

Validate and reload Nginx.

```bash
sudo nginx -t
sudo systemctl reload nginx
```

#### Scenario 3: Port Conflict

Identify listening ports.

```bash
sudo ss -tulnp
```

Attempt to start another process using the existing application port.

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

Expected result:

```text
Address already in use
```

Identify the process occupying the port.

```bash
sudo lsof -i :8000
```

#### Scenario 4: File Permission Failure

Create a temporary permission test file.

```bash
sudo touch /data/enterprise-app/permission-test.txt

sudo chown root:root \
    /data/enterprise-app/permission-test.txt

sudo chmod 600 \
    /data/enterprise-app/permission-test.txt
```

Test access using the application account.

```bash
sudo -u appuser \
    cat /data/enterprise-app/permission-test.txt
```

Expected result:

```text
Permission denied
```

Correct the permissions.

```bash
sudo chown appuser:appuser \
    /data/enterprise-app/permission-test.txt

sudo chmod 640 \
    /data/enterprise-app/permission-test.txt
```

Verify access.

```bash
sudo -u appuser \
    cat /data/enterprise-app/permission-test.txt
```

#### Scenario 5: Disk Usage Threshold

Create a dedicated temporary filesystem to safely simulate high disk utilization.

```bash
sudo fallocate -l 128M /tmp/disk-test.img
sudo mkfs.ext4 -F /tmp/disk-test.img

sudo mkdir -p /mnt/disk-test

sudo mount -o loop \
    /tmp/disk-test.img /mnt/disk-test
```

Create a temporary file.

```bash
sudo fallocate -l 100M /mnt/disk-test/testfile
```

Inspect disk utilization.

```bash
df -h /mnt/disk-test
sudo du -sh /mnt/disk-test/*
```

Clean up the test environment.

```bash
sudo rm /mnt/disk-test/testfile
sudo umount /mnt/disk-test
sudo rm /tmp/disk-test.img
sudo rmdir /mnt/disk-test
```

This demonstrates disk utilization troubleshooting without filling the production filesystem.

#### Scenario 6: DNS Resolution Failure

Test a deliberately invalid hostname.

```bash
getent hosts nonexistent.invalid
```

Inspect DNS configuration.

```bash
resolvectl status
```

Test a valid hostname.

```bash
dig ubuntu.com
```

Identify whether the failure is related to hostname resolution, DNS connectivity, or routing.

---

### Step 35: Perform Final System Validation

Verify system uptime.

```bash
uptime
```

Verify failed services.

```bash
systemctl --failed
```

Verify critical services.

```bash
systemctl is-active nginx
systemctl is-active enterprise-app
systemctl is-active ssh
systemctl is-active fail2ban
systemctl is-active auditd
```

Verify network ports.

```bash
sudo ss -tulnp
```

Verify firewall configuration.

```bash
sudo ufw status verbose
```

Verify storage configuration.

```bash
lsblk
df -hT
sudo pvs
sudo vgs
sudo lvs
```

Verify application availability.

```bash
curl -k https://127.0.0.1/health
```

Verify scheduled automation.

```bash
sudo cat /etc/cron.d/linux-automation
systemctl list-timers --all
```

Verify backup availability.

```bash
sudo ls -lh /var/backups/enterprise-app/
```

Verify system audit rules.

```bash
sudo auditctl -l
```

Inspect recent system errors.

```bash
sudo journalctl -p err --since today
```

---

## Final Project Structure

The GitHub repository should contain the scripts, sanitized configuration files, application source code, documentation, and validation evidence.

```text
01-linux-system-administration-and-automation/
│
├── README.md
│
├── architecture/
│   └── architecture.png
│
├── application/
│   ├── app.py
│   └── requirements.txt
│
├── scripts/
│   ├── health-check.sh
│   ├── service-recovery.sh
│   ├── backup.sh
│   └── remote-backup.sh
│
├── configurations/
│   │
│   ├── nginx/
│   │   └── enterprise-app.conf
│   │
│   ├── ssh/
│   │   └── 00-hardening.conf
│   │
│   ├── systemd/
│   │   ├── enterprise-app.service
│   │   ├── enterprise-backup.service
│   │   └── enterprise-backup.timer
│   │
│   ├── cron/
│   │   └── linux-automation
│   │
│   ├── logrotate/
│   │   ├── enterprise-app
│   │   └── linux-automation
│   │
│   ├── fail2ban/
│   │   └── sshd.local
│   │
│   ├── audit/
│   │   └── enterprise.rules
│   │
│   ├── sysctl/
│   │   └── 99-enterprise-hardening.conf
│   │
│   └── security/
│       └── enterprise-limits.conf
│
├── documentation/
│   ├── server-configuration.md
│   ├── backup-and-recovery.md
│   ├── security-hardening.md
│   └── troubleshooting.md
│
├── screenshots/
│   ├── application-running.png
│   ├── firewall-rules.png
│   ├── lvm-configuration.png
│   ├── systemd-service.png
│   ├── health-monitoring.png
│   ├── backup-validation.png
│   └── audit-validation.png
│
└── .gitignore
```

### Configure Repository .gitignore

```gitignore
# Credentials and secrets
.env
*.pem
*.key
id_rsa*
id_ed25519*
authorized_keys

# Backup archives
*.tar.gz
*.sha256
*.backup

# Logs
*.log

# Python
__pycache__/
*.pyc
venv/
.venv/

# Temporary files
*.tmp
*.img

# Operating system files
.DS_Store
Thumbs.db
```

Never upload SSH private keys, TLS private keys, passwords, production backups, or sensitive audit logs to GitHub.

---

## Project Validation

| Component | Expected Result |
|-----------|-----------------|
| Server Provisioning | Linux servers configured successfully |
| User Management | Dedicated administrative and service accounts |
| Group Management | Role-based group access |
| Sudo Configuration | Restricted administrative privileges |
| File Permissions | Unauthorized access prevented |
| ACL | Granular directory access configured |
| SSH Hardening | Key-based authentication enabled |
| Firewall | Only required ports accessible |
| Fail2ban | SSH authentication protection enabled |
| Networking | Successful server communication |
| DNS | Hostname resolution working |
| LVM | Logical volumes configured |
| Storage Expansion | Online filesystem expansion successful |
| Persistent Mounting | Storage available after reboot |
| Application Service | Application managed by systemd |
| Nginx | Reverse proxy configured |
| HTTPS | TLS-enabled application access |
| Log Management | System and application logs available |
| Log Rotation | Automated log retention configured |
| Health Monitoring | Resource and service checks operational |
| Service Recovery | Failed services recovered |
| Cron | Scheduled administrative tasks running |
| Systemd Timer | Automated backups scheduled |
| Local Backup | Backup archives generated |
| Remote Backup | Backup files synchronized |
| Disaster Recovery | Application restored successfully |
| System Auditing | Configuration changes recorded |
| Resource Limits | User and service limits configured |
| Kernel Hardening | Selected security parameters applied |
| Troubleshooting | Failure scenarios resolved |

---

## Troubleshooting

| Issue | Diagnostic Command | Possible Solution |
|-------|--------------------|-------------------|
| SSH connection refused | `systemctl status ssh` | Verify SSH service and firewall |
| SSH permission denied | `journalctl -u ssh` | Verify SSH keys and permissions |
| Application unavailable | `systemctl status enterprise-app` | Inspect and restart application |
| 502 Bad Gateway | `ss -tulnp` | Verify Gunicorn service |
| Nginx configuration failure | `nginx -t` | Correct configuration syntax |
| Port already in use | `lsof -i :PORT` | Identify conflicting process |
| Disk space exhausted | `df -h` | Remove unnecessary files or expand storage |
| High memory utilization | `free -h` | Identify memory-intensive processes |
| High CPU utilization | `top` | Identify resource-intensive processes |
| Disk performance issue | `iostat -xz` | Inspect disk utilization and latency |
| Filesystem mounting failure | `findmnt --verify` | Correct fstab configuration |
| LVM capacity issue | `vgs` | Verify available volume group capacity |
| Permission denied | `namei -l PATH` | Verify ownership and directory permissions |
| DNS resolution failure | `resolvectl status` | Verify DNS configuration |
| Network connectivity failure | `ip route` | Verify interfaces and routing |
| Cron job not running | `journalctl -u cron` | Verify schedule and script permissions |
| Timer not executing | `systemctl list-timers` | Verify timer configuration |
| Backup synchronization failure | `ssh -v USER@HOST` | Verify authentication and connectivity |
| Backup integrity failure | `sha256sum -c FILE` | Restore from another verified backup |
| Audit events unavailable | `auditctl -l` | Verify loaded audit rules |

---

## Project Deliverables

- Configured Linux production server.
- Configured dedicated backup server.
- Secure user and group management.
- Restricted sudo privilege configuration.
- File permission and ACL implementation.
- SSH hardening configuration.
- UFW firewall configuration.
- Fail2ban security configuration.
- Linux network configuration.
- LVM storage implementation.
- Persistent filesystem mounting.
- Online storage expansion demonstration.
- Python application source code.
- Systemd application service configuration.
- Nginx reverse proxy configuration.
- HTTPS configuration.
- Bash health monitoring script.
- Automated service recovery script.
- Local and remote backup scripts.
- Cron automation configuration.
- Systemd backup timer configuration.
- Log rotation configuration.
- Linux auditing configuration.
- Backup and disaster recovery documentation.
- Production failure simulation results.
- Architecture diagram and validation screenshots.

---

## Learning Outcomes

After completing this project, you will be able to:

- Administer Linux servers in enterprise infrastructure environments.
- Implement secure user and privilege management.
- Configure advanced Linux file permissions and ACLs.
- Secure remote administration using SSH and firewalls.
- Configure and troubleshoot Linux networking.
- Manage disks, filesystems, and logical volumes.
- Perform online storage expansion.
- Deploy and manage applications using systemd.
- Configure Nginx reverse proxy and HTTPS.
- Monitor Linux system resources and application availability.
- Automate administrative operations using Bash scripting.
- Implement scheduled automation using Cron and systemd timers.
- Configure system and application log management.
- Implement local and remote backup strategies.
- Perform application restoration and disaster recovery.
- Implement Linux system auditing and security hardening.
- Diagnose and resolve common production infrastructure failures.

---

## Official References

- [Ubuntu Server Documentation](https://documentation.ubuntu.com/server/)
- [Linux Kernel Documentation](https://docs.kernel.org/)
- [GNU Bash Documentation](https://www.gnu.org/software/bash/manual/)
- [Systemd Documentation](https://www.freedesktop.org/software/systemd/man/latest/)
- [Nginx Documentation](https://nginx.org/en/docs/)
- [OpenSSH Documentation](https://www.openssh.com/manual.html)
- [Ubuntu Firewall Documentation](https://documentation.ubuntu.com/server/how-to/security/firewalls/)
- [LVM Documentation](https://man7.org/linux/man-pages/man8/lvm.8.html)
- [Rsync Documentation](https://download.samba.org/pub/rsync/rsync.1)
- [Logrotate Documentation](https://github.com/logrotate/logrotate)
- [Fail2ban Documentation](https://github.com/fail2ban/fail2ban)
- [Linux Audit Documentation](https://github.com/linux-audit/audit-userspace)
- [Gunicorn Documentation](https://docs.gunicorn.org/)
- [Flask Documentation](https://flask.palletsprojects.com/)
- [OpenSSL Documentation](https://docs.openssl.org/)

---
