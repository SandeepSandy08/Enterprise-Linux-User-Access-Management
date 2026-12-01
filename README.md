# Enterprise Linux User & Access Management Lab (RBAC & ACLs)

## Project Overview

The **Enterprise Linux User & Access Management Lab** is a hands-on Linux system administration and Blue Team security project focused on user management, access control, and privilege management.

The lab is built from scratch on **Kali Linux** using built-in Linux commands without any automation scripts, simulating a company server with three departments: **Red Team**, **Blue Team**, and **Managers**.

The primary objective is to enforce the **Principle of Least Privilege** so each team can only access their own files, share reports safely without editing them, and run specific admin tasks without having full `root` access.

The project demonstrates fundamental Linux security concepts, including user and group creation, file permissions (`chmod` and `chown`), Access Control Lists (`setfacl` and `getfacl`), safe `sudo` delegation (`visudo`), and access control testing.

All setups and security tests were performed inside an isolated virtual machine lab environment.

---

## Features

- Departmental group setup (`Redteam`, `Blueteam`, `managers`)
- User account creation with home directories and `/bin/bash` shells
- Multi-group user assignment (primary and secondary groups)
- Shared directory structure under `/srv/company`
- Strict folder permissions (`770`) to block unauthorized users
- Read-only cross-team folder access using Linux ACLs (`setfacl`)
- Limited `sudo` command access using `/etc/sudoers.d/` (`visudo`)
- Security testing across user accounts to confirm `Permission denied` restrictions

---

## Tools & Technologies Used

| Tool | Purpose |
|---|---|
| Kali Linux | Linux server and testing environment |
| `groupadd` / `useradd` / `usermod` | Creating groups and managing user accounts |
| `chown` / `chmod` | Setting folder owners and basic permissions |
| `setfacl` / `getfacl` | Configuring and viewing Linux Access Control Lists (ACLs) |
| `visudo` | Safely setting limited `sudo` privileges |
| VMware / VirtualBox | Virtual machine management and snapshots |

---

## Repository Structure

```text
Linux-Enterprise-Access-Management/
│
├── README.md
│
└── Screenshots/
    ├── 01-users-groups-and-permissions.png
    ├── 02-access-control-testing-alice.png
    ├── 03-access-control-testing-bob.png
    ├── 04-sudo-permissions-config.png
    ├── 05-sudo-permissions-verify.png
    └── 06-sudo-permissions-testing.png
```

---

## Lab Environment

The lab consists of a multi-user Linux environment configured on a single virtual machine:

| User Account | Role / Team | Assigned Groups | Home Directory & Shell |
|---|---|---|---|
| `alice` | Red Team | `Redteam` | `/home/alice` (`/bin/bash`) |
| `bob` | Blue Team | `Blueteam` | `/home/bob` (`/bin/bash`) |
| `charlie` | Manager | `managers`, `Blueteam` | `/home/charlie` (`/bin/bash`) |

**Configured Shared Directories:**

- `/srv/company/red` — Red Team folder
- `/srv/company/blue` — Blue Team folder
- `/srv/company/reports` — Managers and Blue Team shared reports folder

**Privacy and Scope:** All user accounts and directories were created locally inside an isolated virtual machine for practice purposes.

---

## How It Works

1. Took a snapshot of the Kali Linux virtual machine before making system changes.
2. Created three departmental groups (`Redteam`, `Blueteam`, and `managers`) using `groupadd`.
3. Created user accounts (`alice`, `bob`, and `charlie`) with home directories and `/bin/bash` shells.
4. Added users to their respective groups using `usermod -aG` (assigning `charlie` to both `managers` and `Blueteam`).
5. Created shared department folders under `/srv/company` instead of `/home` to protect personal home directory privacy.
6. Set folder owners (`chown`) and restricted permissions to `770` (`rwxrwx---`) using `chmod` so outsiders have zero access.
7. Applied a Linux ACL rule (`setfacl -m g:Blueteam:rx`) on `/srv/company/reports` so `Blueteam` can read reports without editing or deleting them.
8. Created a restricted `sudo` rule in `/etc/sudoers.d/bob-apt` using `visudo` so `bob` can run only `sudo apt update`.
9. Switched into each user account (`su - <user>`) to test allowed actions and verify `Permission denied` blocks on restricted folders.

---

## Access Control Results Summary

### Folder Permissions

| Directory Path | Owner | Group | Permissions | ACL Rule | Access Summary |
|---|---|---|---|---|---|
| `/srv/company/red` | `alice` | `Redteam` | `drwxrwx---` (`770`) | None | `alice` has full access; `bob` and `charlie` blocked |
| `/srv/company/blue` | `bob` | `Blueteam` | `drwxrwx---` (`770`) | None | `bob` and `charlie` have full access; `alice` blocked |
| `/srv/company/reports` | `charlie` | `managers` | `drwxrwx---+` (`770`) | `g:Blueteam:r-x` | `charlie` has full access; `bob` has read-only; `alice` blocked |

### Security Verification Tests

| User Tested | Action Performed | Expected Result | Status |
|---|---|---|---|
| `alice` | Create a file in `/srv/company/red` | Allowed | Passed |
| `alice` | Open `/srv/company/reports` | `Permission denied` | Passed |
| `bob` | Read files in `/srv/company/reports` | Allowed | Passed |
| `bob` | Create a file in `/srv/company/reports` | `Permission denied` | Passed |
| `bob` | Run `sudo apt update` | Allowed | Passed |
| `bob` | Run `sudo whoami` | Blocked | Passed |

---

## Troubleshooting & Findings

### 1. Home Directory Privacy (`drwx------`) vs. Shared Folders

- Issue: Creating project folders inside `/home/noxx` prevented `alice`, `bob`, and `charlie` from entering the path because `/home/noxx` has `700` (`drwx------`) permissions.
- Fix: Kept `/home/noxx` private and moved shared company directories to `/srv/company`, which is the standard Linux location for shared data.

### 2. Missing Home Directory on `useradd`

- Issue: Creating `charlie` without the `-m` flag left `/home/charlie` missing and assigned `/bin/sh` as the default shell.
- Fix: Created the home folder using `sudo mkhomedir_helper charlie` and updated the shell to `/bin/bash` using `sudo usermod -s /bin/bash charlie`.

---

## Lab Setup & Usage

### Prerequisites

- Kali Linux or any Debian-based Linux virtual machine
- `sudo` or `root` access
- `acl` package installed (`getfacl` and `setfacl`)

### Basic Setup

1. Create the departmental groups:
   ```bash
   sudo groupadd Redteam
   sudo groupadd Blueteam
   sudo groupadd managers
   ```
2. Create users and assign groups:
   ```bash
   sudo useradd -m -s /bin/bash -G Redteam alice
   sudo useradd -m -s /bin/bash -G Blueteam bob
   sudo useradd -m -s /bin/bash -G managers,Blueteam charlie
   ```
3. Create shared folders and set permissions:
   ```bash
   sudo mkdir -p /srv/company/red /srv/company/blue /srv/company/reports
   sudo chown alice:Redteam /srv/company/red
   sudo chown bob:Blueteam /srv/company/blue
   sudo chown charlie:managers /srv/company/reports
   sudo chmod 770 /srv/company/red /srv/company/blue /srv/company/reports
   ```
4. Apply ACL and restricted `sudo` access:
   ```bash
   sudo setfacl -m g:Blueteam:rx /srv/company/reports
   sudo visudo -f /etc/sudoers.d/bob-apt
   # Add line: bob ALL=(root) /usr/bin/apt update
   ```

---

## Learning Outcomes

Through this project, I gained practical experience in:

- Managing Linux users, groups, and login shells (`/etc/passwd` and `/etc/group`).
- Applying the Principle of Least Privilege in a multi-user environment.
- Setting folder ownership and permissions using `chown` and `chmod`.
- Using Linux Access Control Lists (`setfacl` and `getfacl`) for granular permissions.

---

## Disclaimer

This project was created strictly for educational and defensive learning purposes inside an isolated virtual lab environment. All user accounts, groups, and configurations were tested locally on a personal virtual machine.

---

## Author

Sandeep Kumar J S
Aspiring Cybersecurity Professional  

- **LinkedIn:** [linkedin.com/in/sandeep-kumar-j-s-846a4623a](https://www.linkedin.com/in/sandeep-kumar-j-s-846a4623a)

---

---

## License

This project is developed for educational and internship purposes.

