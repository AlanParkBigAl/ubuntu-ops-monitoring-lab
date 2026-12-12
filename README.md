# Ubuntu Linux Operations & Monitoring Lab

End-to-end Linux server administration, security hardening, web/database hosting, observability, and automated incident recovery lab built on **Ubuntu 24.04 LTS**.

---

## 1. Server Provisioning, SSH Hardening & User Permissions

### 0. Server Baseline Overview
Provisioned Ubuntu 24.04 LTS (`4 GB RAM`, `2 vCPUs`) and verified hostname, network interfaces, storage layout, and memory allocation.

![Server Overview](ubuntu-ops-monitoring-lab/00-server-overview.png)

### 1. User Created
Created a dedicated non-root operations user (`opsadmin`) with `sudo` privileges.

![User Created](ubuntu-ops-monitoring-lab/01-user-created.png)

### 2. SSH Hardened
Set `.ssh` permissions (`700`/`600`) and disabled root and password logins.

![SSH Hardened](ubuntu-ops-monitoring-lab/02-ssh-hardened.png)

### 3. Access Tested
Verified that Ed25519 key-based login succeeds, while login with public key authentication disabled is rejected (`Permission denied`).

![Access Tested](ubuntu-ops-monitoring-lab/03-access-tested.png)

### 4. Permissions Tested
Confirmed the effective SSH settings with `sshd -T`. Restricted `/srv/webops` to its owner and group (`chmod 2770`): `opsadmin` can write, while `viewer` is denied.

![Permissions Tested](ubuntu-ops-monitoring-lab/04-permissions-tested.png)
