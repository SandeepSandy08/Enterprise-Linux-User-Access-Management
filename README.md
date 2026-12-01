# Enterprise-Linux-User-Access-Management


# Enterprise Linux User & Access Management (RBAC & ACLs)

## Project Overview
This project simulates an enterprise Linux server environment configured under the **Principle of Least Privilege**. Built from scratch on Kali Linux without automation scripts, it isolates departmental data across three teams—**Red Team**, **Blue Team**, and **Managers**—using Role-Based Access Control (RBAC), Linux Access Control Lists (ACLs), and restricted `sudo` privilege delegation.

---

## Architecture & Security Requirements

| Department / Role | User Account | Primary / Secondary Groups | Directory Path | Required Access Level |
| :--- | :--- | :--- | :--- | :--- |
| **Red Team** | `alice` | `Redteam` | `/srv/company/red` | Full (`rwx`) for `alice` / `Redteam`; zero access (`---`) for others. |
| **Blue Team** | `bob` | `Blueteam` | `/srv/company/blue` | Full (`rwx`) for `Blueteam` (`bob` & `charlie`); zero access (`---`) for others. |
| **Managers** | `charlie` | `managers`, `Blueteam` | `/srv/company/reports` | Full (`rwx`) for `managers`; **Read-only (`r-x`)** for `Blueteam`; zero access (`---`) for `Redteam`. |

---

## Implementation Steps

### 1. Identity & Group Hierarchy
Created departmental groups and provisioned user accounts with isolated home directories and `/bin/bash` shells:
```bash
sudo groupadd Redteam
sudo groupadd Blueteam
sudo groupadd managers

sudo useradd -m -s /bin/bash -G Redteam alice
sudo useradd -m -s /bin/bash -G Blueteam bob
sudo useradd -m -s /bin/bash -G managers,Blueteam charlie
```

### 2. Shared Directory Isolation (`/srv/company`)
Provisioned shared corporate folders under `/srv/company` and enforced strict `770` (`rwxrwx---`) base permissions:
```bash
sudo mkdir -p /srv/company/red /srv/company/blue /srv/company/reports

sudo chown alice:Redteam /srv/company/red
sudo chown bob:Blueteam /srv/company/blue
sudo chown charlie:managers /srv/company/reports

sudo chmod 770 /srv/company/red /srv/company/blue /srv/company/reports
```

### 3. Granular Permissions via Linux ACLs (`setfacl`)
Standard Linux permissions (`chmod`) only support assigning one group per directory. To grant `Blueteam` read-only audit access to `/srv/company/reports` without exposing it to `Redteam` or granting write privileges, an Access Control List (ACL) was applied:
```bash
sudo setfacl -m g:Blueteam:rx /srv/company/reports
getfacl /srv/company/reports
```

### 4. Restricted Privilege Delegation (`visudo`)
To allow `bob` to update system packages without granting full `root` access, a dedicated drop-in rule was created in `/etc/sudoers.d/` using `visudo`:
```bash
sudo visudo -f /etc/sudoers.d/bob-apt
# Added rule:
bob ALL=(root) /usr/bin/apt update
```

---

## Security Verification & Testing
Each account was audited using `su - <username>` to confirm both authorized access and negative (`Permission denied`) boundaries:
* **`alice` (Red Team):** Verified full read/write access in `/srv/company/red`; confirmed `Permission denied` when attempting to enter or list `/srv/company/blue` and `/srv/company/reports`.
* **`bob` (Blue Team):** Verified read-only (`r-x`) traversal in `/srv/company/reports` and confirmed `Permission denied` when attempting to create or modify files (`touch`). Verified `sudo apt update` succeeds while unauthorized commands (`sudo whoami`) are blocked.
* **`charlie` (Managers):** Verified full administrative control over `/srv/company/reports` and collaborative access in `/srv/company/blue`.

---

## Real-World Troubleshooting & Lessons Learned
1. **Home Directory Privacy vs. Shared Data:** Initially tested creating project folders inside `/home/noxx`, but discovered `/home/noxx` had `700` (`drwx------`) permissions—blocking other users from traversing the parent directory. Rather than weakening personal home directory permissions, shared folders were properly architected under `/srv/company` in accordance with the Linux Filesystem Hierarchy Standard (FHS).
2. **Missing Home Directory on `useradd`:** When provisioning `charlie` without `-m`, switching users (`su - charlie`) dropped into the previous user's working directory. Resolved cleanly using `sudo mkhomedir_helper charlie`.

---

## Evidence / Screenshots
* `screenshots/01-users-and-groups.png` — `/etc/group` and `id` verification
* `screenshots/02-permissions-and-acls.png` — `ls -ld /srv/company/*` and `getfacl` output
* `screenshots/03-access-control-testing.png` — Negative testing (`Permission denied`) across `alice` and `bob`
* `screenshots/04-sudo-delegation.png` — `sudo -l` and restricted `apt update` execution
