# Enterprise Linux User & Access Management Lab (RBAC & ACLs)

A hands-on Kali Linux lab demonstrating user and group management, folder permissions, Access Control Lists (ACLs), and limited `sudo` access using the Principle of Least Privilege.

---

## Project Overview

This lab simulates a company server with three teams (**Red Team**, **Blue Team**, and **Managers**) inside an isolated virtual machine. The goal is to ensure each team can only access its own files, share reports safely as read-only, and run specific admin commands without full `root` access.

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

## Tools & Commands Used

| Tool / Command | Purpose |
|---|---|
| **Kali Linux** | Lab server and testing environment |
| `groupadd` / `useradd` / `usermod` | Create groups, user accounts, and assign team memberships |
| `chown` / `chmod` | Set folder owners and lock access (`770`) |
| `setfacl` / `getfacl` | Add read-only cross-team folder access (ACLs) |
| `visudo` | Safely configure limited `sudo` rules in `/etc/sudoers.d/` |

---

## Lab Environment

| User | Team | Groups | Home & Shell |
|---|---|---|---|
| `alice` | Red Team | `Redteam` | `/home/alice` (`/bin/bash`) |
| `bob` | Blue Team | `Blueteam` | `/home/bob` (`/bin/bash`) |
| `charlie` | Manager | `managers`, `Blueteam` | `/home/charlie` (`/bin/bash`) |

**Shared Folders:**
- `/srv/company/red` — Red Team workspace
- `/srv/company/blue` — Blue Team workspace
- `/srv/company/reports` — Managers workspace (read-only for Blue Team)

---

## Quick Setup Steps

1. **Create groups:**
   ```bash
   sudo groupadd Redteam
   sudo groupadd Blueteam
   sudo groupadd managers
   ```

2. **Create users and assign groups:**
   ```bash
   sudo useradd -m -s /bin/bash -G Redteam alice
   sudo useradd -m -s /bin/bash -G Blueteam bob
   sudo useradd -m -s /bin/bash -G managers,Blueteam charlie
   ```

3. **Create folders and restrict permissions (`770`):**
   ```bash
   sudo mkdir -p /srv/company/red /srv/company/blue /srv/company/reports
   sudo chown alice:Redteam /srv/company/red
   sudo chown bob:Blueteam /srv/company/blue
   sudo chown charlie:managers /srv/company/reports
   sudo chmod 770 /srv/company/red /srv/company/blue /srv/company/reports
   ```

4. **Set read-only ACL on `reports` for Blue Team:**
   ```bash
   sudo setfacl -m g:Blueteam:rx /srv/company/reports
   ```

5. **Grant limited `sudo` access to `bob`:**
   ```bash
   sudo visudo -f /etc/sudoers.d/bob-apt
   # Add rule:
   bob ALL=(root) /usr/bin/apt update
   ```

---

## Access Control Results

| Folder | Owner:Group | Permissions | ACL | Who Can Access |
|---|---|---|---|---|
| `/srv/company/red` | `alice:Redteam` | `drwxrwx---` (`770`) | None | `alice` (Full) |
| `/srv/company/blue` | `bob:Blueteam` | `drwxrwx---` (`770`) | None | `bob`, `charlie` (Full) |
| `/srv/company/reports` | `charlie:managers` | `drwxrwx---+` (`770`) | `g:Blueteam:r-x` | `charlie` (Full), `bob` (Read-only) |

---

## Verification & Screenshots

### 1. Users, Groups & Folder Permissions
Verified folder ownership, `770` permissions, the `+` ACL flag on `/srv/company/reports`, and group memberships.

![Users, Groups, and Permissions](Screenshots/01-users-groups-and-permissions.png)

### 2. Testing Alice (`Redteam`)
- **Allowed:** Reading/writing in `/srv/company/red`
- **Blocked:** Opening `/srv/company/reports` (`Permission denied`)

![Access Control Testing Alice](Screenshots/02-access-control-testing-alice.png)

### 3. Testing Bob (`Blueteam`)
- **Allowed:** Listing `/srv/company/reports` via ACL
- **Blocked:** Creating `test.txt` in `/srv/company/reports` (`Permission denied`)

![Access Control Testing Bob](Screenshots/03-access-control-testing-bob.png)

### 4. Configuring Limited `sudo` Access
Created `/etc/sudoers.d/bob-apt` using `visudo` to allow only `/usr/bin/apt update`.

![Sudo Permissions Config](Screenshots/04-sudo-permissions-config.png)

### 5. Verifying Bob's `sudo` Rules
Confirmed with `sudo -l` that `bob` can only execute `/usr/bin/apt update` as root.

![Sudo Permissions Verify](Screenshots/05-sudo-permissions-verify.png)

### 6. Testing Bob's `sudo` Commands
- `sudo apt update` — **Allowed**
- `sudo whoami` — **Blocked**
- `sudo apt install nmap` — **Blocked**

![Sudo Permissions Testing](Screenshots/06-sudo-permissions-testing.png)

---

## Troubleshooting Notes

- **Home Directory Privacy (`700`):** Shared folders were placed in `/srv/company` instead of `/home/noxx` because `/home/noxx` restricts access (`drwx------`) to other users.
- **Missing Home Folder:** When creating `charlie` without `-m`, `/home/charlie` was not created and defaulted to `/bin/sh`. Fixed using `sudo mkhomedir_helper charlie` and `sudo usermod -s /bin/bash charlie`.

---

## Author

**Sandeep Kumar J S**  
Aspiring Cybersecurity Professional  

- **LinkedIn:** [linkedin.com/in/sandeep-kumar-j-s-846a4623a](https://www.linkedin.com/in/sandeep-kumar-j-s-846a4623a)

---

## License

Created for educational and lab practice purposes inside an isolated virtual machine.
