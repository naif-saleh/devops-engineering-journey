<p align="right">
  🌐 <strong>Language:</strong> <strong>English</strong> | <a href="./01-filesystem-hierarchy.ar.md">العربية</a>
</p>

# 🗂️ Part 04: Linux Filesystem Hierarchy

> **Path:** `01-linux/filesystem/01-filesystem-hierarchy.md`  
> **Goal:** Understand the Linux root `/` directory tree under the **FHS (Filesystem Hierarchy Standard)**, modern merged `/usr` symlinks, key system directories, `/etc/machine-id`, and safe log cleanup in production.

---

## 1. The Single Root `/` Tree

Unlike Windows (`C:\`, `D:\`), Linux organizes everything under a single inverted tree starting at **`/` (Root Directory)**. Every disk, USB drive, and network share is mounted as a directory within this tree.

```text
/  (Root Directory)
├── bin   -> usr/bin      (Symlink: essential user binaries)
├── sbin  -> usr/sbin     (Symlink: system admin binaries)
├── lib   -> usr/lib      (Symlink: shared libraries)
├── lib64 -> usr/lib64    (Symlink: 64-bit shared libraries)
├── boot/                 (Linux kernel & GRUB bootloader files)
├── dev/                  (Device files such as /dev/sda and /dev/null)
├── etc/                  (System & application configuration files)
├── home/                 (Regular users' home directories)
├── opt/                  (Optional / third-party software packages)
├── proc/                 (Virtual in-memory filesystem for kernel & process info)
├── root/                 (Home directory for the root superuser)
├── run/                  (Runtime volatile data: PID files & sockets)
├── srv/                  (Service-specific data such as web/FTP roots)
├── sys/                  (Kernel hardware & device subsystem info)
├── tmp/                  (Temporary files, typically cleared on reboot)
├── usr/                  (System binaries, libraries, and read-only userland)
└── var/                  (Variable data: logs, databases, caches)
```

---

## 2. Modern Merged `/usr` Symlinks

On modern distributions (Ubuntu 20.04+, Debian 12, RHEL 8/9), `ls -la /` shows symbolic links (indicated by the leading `l`):

```text
lrwxrwxrwx  1 root root  7 Apr 22  2024 bin -> usr/bin
lrwxrwxrwx  1 root root  7 Apr 22  2024 lib -> usr/lib
lrwxrwxrwx  1 root root  9 Apr 22  2024 lib64 -> usr/lib64
lrwxrwxrwx  1 root root  8 Apr 22  2024 sbin -> usr/sbin
```

**Why were they merged?**
Historically, `/bin` and `/usr/bin` were separated due to small disks. Modern Linux unifies binaries and libraries under `/usr/` to simplify atomic updates and snapshots, while keeping symlinks (`bin -> usr/bin`) for backward compatibility with scripts like `#!/bin/bash`.

---

## 3. Core Directories Explained

| Directory / Path | Primary Role | Common DevOps Examples |
| :--- | :--- | :--- |
| **`/home`** | Home directories for all regular users. | `/home/devops/.ssh/authorized_keys` |
| **`/root`** | Home directory for the **`root`** superuser only (isolated from `/home` so it stays accessible even if `/home` fails to mount). | `/root/.bashrc`, `/root/.ssh` |
| **`/etc`** | Host-specific text configuration files for the OS and services. | `/etc/passwd`, `/etc/hosts`, `/etc/ssh/sshd_config`, `/etc/nginx/`, `/etc/os-release` |
| **`/var`** | Variable data that constantly grows and shrinks during operation. | `/var/log/`, `/var/lib/docker/`, `/var/cache/` |
| **`/var/log/journal`** | Persistent binary log storage managed by **`systemd-journald`**. | Read and managed exclusively with `journalctl`. |
| **`/proc`** | **Virtual Filesystem** living purely in RAM (0 disk space). Exposes live kernel and process state. | `/proc/cpuinfo`, `/proc/meminfo`, `/proc/<PID>/status` |
| **`/dev/null`** | The "Black Hole" (Null Device). Discards all data written to it silently. | Suppress errors: `find / -name "*.conf" 2>/dev/null` |
| **`/opt`** | Add-on / third-party software installed outside the distro's package manager. | `/opt/prometheus`, `/opt/datadog-agent`, `/opt/google` |
| **`/boot`** | Kernel images (`vmlinuz-*`), initial RAM disks (`initrd.img-*`), and `grub/`. | Full `/boot` blocks kernel updates; deleting it makes the server unbootable! |

---

## 4. What is `/etc/machine-id` and Why Does It Matter?

- **What is it?** A unique 32-character hexadecimal ID generated at OS installation to identify the machine.
- **Who uses it?** `systemd-journald` (to name `/var/log/journal/<machine-id>`), DHCP clients (to request IP leases), and monitoring agents.
- **Cloud / VM Cloning Tip:** When creating a **VM Template** before cloning, always clear `/etc/machine-id`. Otherwise, cloned VMs share the exact same ID and can receive **duplicate DHCP IP addresses**!
  ```bash
  # View machine-id
  cat /etc/machine-id

  # Clear before converting a VM into a cloneable template:
  sudo truncate -s 0 /etc/machine-id
  ```

---

## 5. Safe Log Cleanup in Production

When `/var/log` fills your disk, **never delete active log files with `rm`!** Use these safe methods instead:

### A. Vacuum `systemd-journald` Logs (`/var/log/journal`)
```bash
# 1. Check current disk space used by journald
journalctl --disk-usage

# 2. Shrink logs to a maximum of 100MB
sudo journalctl --vacuum-size=100M

# 3. Or retain only the last 7 days of logs
sudo journalctl --vacuum-time=7d
```

### B. Empty an Active Plain-Text Log File (e.g., Nginx / App Log)
```bash
# Reset file size to 0 bytes while keeping the file, inode, and open file descriptor intact
sudo truncate -s 0 /var/log/app/application.log
```

**Why `truncate -s 0` instead of `rm`?**
If you `rm` a log file currently held open by a running service (`nginx`, `java`, etc.):
1. The filename disappears, **but the process still holds the open file descriptor**.
2. **Disk space is NOT freed** (`df -h` stays 100% full!) until you restart the service.
3. `truncate -s 0` zeroes the file immediately and frees disk space on the spot without restarting the service.

---

## ⚠️ Gotchas & Best Practices

1. **`root` vs. `/root` vs. `/`:**
   - Never confuse `cd /` (filesystem root) with `cd /root` (superuser's home directory).
2. **Never `rm` active log files:**
   - Always use `truncate -s 0` for active text logs, `journalctl --vacuum-*` for systemd journals, and configure `logrotate` for permanent rotation.
3. **Never manually modify or delete `/var/lib`:**
   - `/var/lib` stores stateful application data (PostgreSQL/MySQL databases, Docker images/containers, `dpkg`/`rpm` state). Manual tampering can corrupt databases or break package management.
4. **Avoid slow `du -sh /*` scans:**
   - Scanning `/proc` and `/sys` wastes time and produces permission noise. Always restrict to one filesystem:
     ```bash
     sudo du -shx /* 2>/dev/null | sort -h
     ```
5. **Never edit `/etc/fstab` or `/boot` without a backup:**
   - A typo in `/etc/fstab` or missing `/boot` files can prevent the server from booting.

---

## 🧪 Hands-on Lab

**Objective:** Inspect root symlinks, read live data from `/proc`, test `/dev/null`, and safely empty a mock log file with `truncate -s 0`.

```bash
# 1. Create the lab directory
mkdir -p ~/linux-lab/part04-filesystem

# 2. List symlinks in /
ls -la / | grep '^l' > ~/linux-lab/part04-filesystem/root-symlinks.txt

# 3. Read machine-id and CPU model from /proc
cat /etc/machine-id > ~/linux-lab/part04-filesystem/machine-id.txt
grep -m 1 "model name" /proc/cpuinfo > ~/linux-lab/part04-filesystem/cpu-model.txt

# 4. Simulate a log file and safely truncate it to 0 bytes
printf '2026-12-29 INFO Sample log line\n%.0s' {1..100} > ~/linux-lab/part04-filesystem/demo.log
ls -lh ~/linux-lab/part04-filesystem/demo.log

truncate -s 0 ~/linux-lab/part04-filesystem/demo.log
ls -lh ~/linux-lab/part04-filesystem/demo.log

# 5. Test /dev/null to silence permission errors
ls /root /etc/os-release 2>/dev/null
```

### Expected Output:
```text
-rw-r--r-- 1 devops devops 3.2K Dec 29 16:30 /home/devops/linux-lab/part04-filesystem/demo.log
-rw-r--r-- 1 devops devops    0 Dec 29 16:30 /home/devops/linux-lab/part04-filesystem/demo.log
/etc/os-release
```

### Final Directory Tree:
```text
~/linux-lab/
└── part04-filesystem/
    ├── cpu-model.txt
    ├── demo.log          (now 0 bytes)
    ├── machine-id.txt
    └── root-symlinks.txt
```

---

## ⚡ Quick Summary (TL;DR)

- Everything starts at **`/`**; modern distros symlink `bin -> usr/bin`, `sbin -> usr/sbin`, `lib -> usr/lib`.
- **`/etc`** = configs, **`/var`** = logs & variable state, **`/proc`** = in-memory kernel info, **`/opt`** = third-party apps, **`/boot`** = kernel/GRUB, **`/dev/null`** = black hole.
- **`/etc/machine-id`** uniquely identifies the host (truncate it before cloning VM templates).
- **Safe log cleanup:** `journalctl --vacuum-size=100M` and `truncate -s 0` — **never `rm` active logs and never touch `/var/lib` manually**.
