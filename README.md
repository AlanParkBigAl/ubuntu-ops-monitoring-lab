# Ubuntu Linux Operations & Monitoring Lab

Linux server administration lab on **Ubuntu 24.04 LTS** covering security hardening, web and database hosting, observability, Bash automation and incident troubleshooting.

**Skills demonstrated:** Linux administration, SSH hardening, users and permissions, systemd, Nginx, MariaDB, Prometheus, Grafana, Bash scripting, cron, troubleshooting.

---

## Part 1: Server Provisioning, SSH Hardening & User Permissions

### 0. Server Baseline Overview

Provisioned Ubuntu 24.04 LTS (`4 GB RAM`, `2 vCPUs`) and verified hostname, network interfaces, storage layout and memory allocation.

![Server Overview](screenshots/00-server-overview.png)

### 1. User Created

Created a dedicated non-root operations user (`opsadmin`) with `sudo` privileges.

![User Created](screenshots/01-user-created.png)

### 2. SSH Hardened

Set `.ssh` permissions (`700`/`600`) and disabled root and password logins.

![SSH Hardened](screenshots/02-ssh-hardened.png)

### 3. Access Tested

Verified that Ed25519 key-based login succeeds, while login with public key authentication disabled is rejected (`Permission denied`).

![Access Tested](screenshots/03-access-tested.png)

### 4. Permissions Tested

Confirmed the effective SSH settings with `sshd -T`. Restricted `/srv/webops` to its owner and group (`chmod 2770`): `opsadmin` can write, while `viewer` is denied.

![Permissions Tested](screenshots/04-permissions-tested.png)

---

## Part 2: Web Service Deployment & Incident Troubleshooting

### 5. Initial Deployment & Port 80 Conflict

Installed Nginx, MariaDB, Prometheus, Node Exporter and Grafana. `nginx.service` failed to start (`Job for nginx.service failed`).

![Nginx Startup Failure](screenshots/05-nginx-failure.png)

### 6. Root-Cause Diagnosis

Used `systemctl status nginx` and `ss -tlnp` to find an existing `apache2` service bound to TCP port 80 (`Address already in use`).

![Apache2 Port 80 Conflict](screenshots/06-apache2-conflict.png)

### 7. Service Recovery

Disabled the unneeded `apache2` service (`systemctl disable --now apache2`), started Nginx and confirmed all five services were `active`.

![Nginx Recovery](screenshots/07-nginx-recovery.png)

### 8. Custom Web Service & Least-Privilege Access

Deployed a status page in `/srv/webops` with an Nginx virtual host. Added `www-data` to the `webops` group so the `2770` permissions stayed in place. Verified `HTTP/1.1 200 OK`, with MariaDB listening on `127.0.0.1:3306` only.

![Nginx Web Service Verified](screenshots/08-nginx-web-service.png)

---

## Part 3: Observability (Prometheus & Grafana)

### 9. Prometheus Data Source

Added Prometheus (`http://localhost:9090`) to Grafana and confirmed the connection.

![Prometheus Data Source](screenshots/09-prometheus-datasource.png)

### 10. System Metrics Dashboard

Imported dashboard `1860` (Node Exporter Full) to track CPU, memory, swap, root filesystem usage (`83.9%`) and `ens33` network traffic.

![Grafana System Metrics](screenshots/10-grafana-system-metrics.png)

---

## Part 4: Bash Health Checks & Log Monitoring

### 11. Scripts and Cron Automation

`webops-healthcheck.sh` checks service states, HTTP `200` and an `80%` disk threshold. `webops-logwatch.sh` reports SSH authentication failures and Nginx `4xx`/`5xx` responses. Both run on a schedule via `/etc/cron.d/webops-monitoring`.

![Bash Monitoring Scripts and Cron](screenshots/11-bash-monitoring-scripts.png)

Scripts are in the [`scripts/`](scripts/) folder.

---

## Part 5: Simulated Incident Troubleshooting

### 12. Stopped Database (`mariadb`) & Automated Alert
Stopped `mariadb` to simulate an outage, verified `webops-healthcheck.sh` raised `[ALERT] Service mariadb is DOWN!`, inspected logs via `journalctl -u mariadb`, restarted the service and confirmed recovery.

![MariaDB Outage and Recovery](screenshots/12-mariadb-outage-recovery.png)

### 13. Broken Nginx Configuration & Rollback
Backed up the virtual host config, injected an invalid directive, caught the syntax error with `nginx -t` before reloading, restored the backup config and reloaded cleanly.

![Nginx Config Troubleshooting](screenshots/13-nginx-config-troubleshooting.png)

### 14. Disk Threshold Investigation
Followed up on the `80%` disk threshold warning using `df -h /` and `du -xh` to identify top storage consumers (`/usr`, `/var/lib/snapd` and Grafana packages).

![Disk Usage Investigation](screenshots/14-disk-usage-investigation.png)

---

## Part 6: Automated Backups & Disaster Recovery

### 15. Automated Database & Config Backups
Created `webops-backup.sh` with `umask 077` (`700`/`600` permissions) to compress `mariadb-dump` exports and `tar` archives of `/srv/webops` and Nginx configs into `/var/backups/webops` with 7-day retention, scheduled daily at `02:00` via `/etc/cron.d/webops-backup` and verified with a live cron test run.

![Automated Backup Setup](screenshots/15-automated-backup-1.png)
![Automated Backup Cron Verified](screenshots/15-automated-backup-2.png)
![Daily Schedule Restored](screenshots/15-automated-backup-3.png)

### 16. Simulated Data Loss & Full Recovery
Deleted `/srv/webops/index.html` and dropped `webops_db`, verified HTTP failure, restored both from the latest `.tar.gz` and `.sql.gz` backups and confirmed the web page and database records were intact.

![Disaster Recovery Verified](screenshots/16-disaster-recovery.png)
