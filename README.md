# Mail Server Infrastructure Project

📌 Project Overview:
This repository contains the complete documentation and deployment playbook for a production-ready Email Server, designed for a small startup environment (10–15 users).

The project covers the entire lifecycle of a self-hosted mail platform: DNS configuration, VPS hardening, containerized deployment with Mailcow, email authentication (SPF, DKIM, DMARC), backup automation, and daily monitoring/reporting.

**Domain:** `beanstracker.com`  
**Infrastructure:** Contabo Cloud (VPS)— 6 vCPU / 12 GB RAM / 200 GB SSD / 300 Mbit/s — with Cloudflare DNS  
**Operating System:** Ubuntu 24.04 LTS  
**Core Stack:** Docker, Docker Compose, Mailcow (Postfix, Dovecot, SOGo, Rspamd)

### Key Features
- Production-ready Mailcow deployment (Postfix, Dovecot, SOGo, Rspamd, ClamAV)
- Cloudflare DNS with SPF, DKIM, and DMARC authentication
- Validated inbound/outbound and local mail delivery
- Automated daily backups with retention policy and offsite strategy
- Daily Postfix activity reports via `pflogsumm`, delivered by email using `msmtp`
- Real-world troubleshooting notes (IPv6 pull issues, ISP filtering, hashing, fail2ban)

---

🗺️ 1. DNS Configuration (Cloudflare)

Proper email routing and deliverability require the following DNS records. 
> ⚠️ **Critical Note:** The Proxy Status (cloud icon) for the `mail` A-record **must be set to "DNS Only" (Grey)**. If set to "Proxied" (Orange), Cloudflare will block SMTP/IMAP traffic.

| Type | Name | Content | Proxy Status | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **MX** | `@` | `mail.beanstracker.com` (Priority: 10) | N/A | Routes incoming mail for the domain to the mail server. |
| **A** | `mail` | `[VPS_PUBLIC_IP]` | **DNS Only (Grey)** | Resolves the mail hostname to the VPS public IP. Must be DNS Only so SMTP/IMAP traffic is not proxied by Cloudflare. |
| **CNAME** | `autodiscover` | `mail.beanstracker.com` | **DNS Only (Grey)** | Allows Outlook clients to auto-discover server settings. |
| **CNAME** | `autoconfig` | `mail.beanstracker.com` | **DNS Only (Grey)** | Allows Thunderbird and similar clients to auto-configure account settings. |
| **TXT** | `@` | `v=spf1 mx -all` | N/A | SPF: authorizes only this domain’s MX to send mail for the domain; rejects all others. |
| **TXT** | `dkim._domainkey` | `v=DKIM1; k=rsa; p=...` *(Generated in Mailcow)* | N/A | DKIM: publishes the public key used to verify cryptographic signatures on outgoing mail. |
| **TXT** | `_dmarc` | `v=DMARC1; p=none;` | N/A | DMARC: tells receivers to report SPF/DKIM failures without rejecting mail yet (`p=none`). |

| Type | Name | Content | Proxy Status |
| :--- | :--- | :--- | :--- |
| **MX** | `@` | `mail.beanstracker.com` (Priority: 10) | N/A |
| **A** | `mail` | `[VPS_PUBLIC_IP]` | **DNS Only (Grey)** |
| **CNAME** | `autodiscover` | `mail.beanstracker.com` | **DNS Only (Grey)** |
| **CNAME** | `autoconfig` | `mail.beanstracker.com` | **DNS Only (Grey)** |
| **TXT** | `@` | `v=spf1 mx -all` | N/A |
| **TXT** | `dkim._domainkey` | `v=DKIM1; k=rsa; p=...` *(Generated in Mailcow)* | N/A |
| **TXT** | `_dmarc` | `v=DMARC1; p=none;` | N/A |

---

🛠️ 2. VPS Initial Setup & PrerequisitesCreate project directory and clone the repository

Connecting to the server, updating the OS, and preparing the Docker environment.

```bash
# Connect via SSH
ssh root@<VPS_PUBLIC_IP>

# Update system packages
apt update && apt upgrade -y
# Note: Reboot if a new kernel is installed (reboot)

# Install essential tools
apt install curl git jq -y

# Verify outbound SMTP traffic (Port 25) to ensure the provider isn't blocking it
telnet gmail-smtp-in.l.google.com 25
# Expected output: "Connected to gmail-smtp-in.l.google.com"

# Secure & manual Docker installation (avoiding direct curl | sh)
curl -fL https://get.docker.com -o get-docker.sh
chmod +x get-docker.sh
./get-docker.sh
rm get-docker.sh
```

🐳 3. Mailcow Installation & Deployment

```
mkdir -p ~/mailserverproject && cd ~/mailserverproject
git clone https://github.com/mailcow/mailcow-dockerized
cd mailcow-dockerized

# Run the configuration script (Interactive)
./generate_config.sh
# Prompt 1 (FQDN): mail.beanstracker.com
# Prompt 2 (Timezone): Europe/Athens
# Prompt 3 (Branch): 1 (master/stable)
# Prompt 4 (IPv6): Y

# Pull the required Docker images
docker compose pull

# Start the services in detached mode
docker compose up -d

# Verify that all containers are running
docker compose ps
```


🔑 4. Admin Access & Password Recovery
```
# In case the default password is lost or fails, use the official reset script:
./helper-scripts/mailcow-reset-admin.sh
# The script will output a new, randomly generated password for the 'admin' user.
```

✅ 5. Validation & Testing
```
- **Local delivery:** `info@beanstracker.com` → `test@beanstracker.com` — delivered via Dovecot LMTP (`status=sent`).
- **Outbound:** `test@beanstracker.com` → external Gmail — accepted by `gmail-smtp-in.l.google.com` over TLS (`250 2.0.0 OK`).
- **Inbound:** external Gmail → `test@beanstracker.com` — accepted by Postfix over TLS and delivered via Dovecot LMTP (`status=sent`).
- **Queue status:** `postqueue -p` → empty (no deferred/bounced messages).
```

💾 6. Backups local & rsync on Offsite Backup Server.
```
Mailcow backups are handled by the official `backup_and_restore.sh` script.

### Manual backup

cd ~/mailserverproject/mailcow-dockerized
export MAILCOW_BACKUP_LOCATION=/opt/backup/mailcow
THREADS=4 ./helper-scripts/backup_and_restore.sh backup all

### Automated daily backup (cron)
30 2 * * * cd /root/mailserverproject/mailcow-dockerized && MAILCOW_BACKUP_LOCATION=/opt/backup/mailcow THREADS=4 ./helper-scripts/backup_and_restore.sh backup all --delete-days 7 >> /var/log/mailcow-backup.log 2>&1

-Runs daily at 02:30.
-Backs up all components (vmail, mysql, redis, rspamd, postfix, crypt).
-Retains backups for 7 days.
-Logs output to /var/log/mailcow-backup.log.

Offsite backup strategy (recommended)
A backup stored only on the same VPS is not sufficient for disaster recovery. If the VPS is lost (hardware failure, provider incident, accidental deletion, ransomware), the backup is lost as well.

-Keep the local backup on the VPS for fast restore.
-Replicate it to an offsite location (another server, NAS, or cloud storage) using rsync.
-Optionally encrypt the offsite copy.

Example rsync cron entry (to be enabled after configuring SSH key-based access):

45 2 * * * rsync -avz /opt/backup/mailcow/ backupuser@<OFFSITE_HOST>:/backups/mailcow/ >> /var/log/mailcow-offsite.log 2>&1
```

📊 7. Monitoring (pflogsumm)
```
Daily Postfix activity reports are generated using `pflogsumm`.

### Installation

apt update
apt install pflogsumm -y

### Manual report:
docker logs --since 24h $(docker ps -qf name=postfix-mailcow) | /usr/sbin/pflogsumm -d today

### Automated daily report (cron):
59 23 * * * docker logs --since 24h $(docker ps -qf name=postfix-mailcow) | /usr/sbin/pflogsumm -d today >> /var/log/pflogsumm/report-$(date +\%F).log 2>&1

-Runs daily at 23:59.
-Reports last 24 hours of Postfix activity (deliveries, bounces, rejections, warnings).
-Output saved to /var/log/pflogsumm/report-YYYY-MM-DD.log.

### Email delivery of reports (msmtp relay via Mailcow)

apt install msmtp msmtp-mta -y

/etc/msmtprc:
defaults
auth           on
tls            on
tls_trust_file /etc/ssl/certs/ca-certificates.crt

account        mailcow
host           mail.beanstracker.com
port           587
from           postmaster@beanstracker.com
user           postmaster@beanstracker.com
password       <PASSWORD>

account default : mailcow

chmod 600 /etc/msmtprc
echo "Test from msmtp $(date)" | msmtp -v your@email.com

#Runs daily at 23:59. It collects the last 24h of Postfix logs from the `postfix-mailcow` container, generates a summary with `pflogsumm`, and emails the report to `postmaster@beanstracker.com`.
59 23 * * * docker logs --since 24h $(docker ps -qf name=postfix-mailcow) | /usr/sbin/pflogsumm -d today | mail -s "Postfix Report $(date +\%F)" postmaster@beanstracker.com
```

🛡️ 8. Troubleshooting & Hardening Notes

```
During the deployment, the following real-world issues were encountered and resolved:

    Docker Pull Failure (IPv6): Encountered connection reset by peer errors during image download. Resolved by forcing IPv4 or using the --quiet flag.

    Web UI Timeout (ISP Level): The Web UI was initially unreachable (Connection Timeout) from the local network, while accessible via mobile data. Identified as ISP (Vodafone) IP filtering/routing issue, bypassed by adjusting local DNS/routing.

    Admin Hashing Issue: Direct SQL password resets (using MariaDB's ENCRYPT()) failed due to algorithm incompatibility (DES vs. SSHA256). Resolved permanently by utilizing the official mailcow-reset-admin.sh script, which correctly generates the required {SSHA256} hash.

    Fail2ban Lockout: Multiple failed login attempts triggered a temporary block. Resolved by clearing the fail2ban table in the MariaDB database.
```
