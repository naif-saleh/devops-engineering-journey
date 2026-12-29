<p align="right">
  🌐 <strong>Language:</strong> <strong>English</strong> | <a href="./README.ar.md">العربية</a>
</p>

# 🐧 01 - Linux for DevOps Engineers

A practical, production-oriented **Cheat Sheet & Study Guide** for mastering **Linux**—from core fundamentals to real-world system administration—as part of the **`devops-engineering-journey`** repository.

---

## 🗺️ Table of Contents

### 1️⃣ Fundamentals, Architecture & System Inspection (`fundamentals/`)
| Part | File | Topics Covered |
| :--- | :--- | :--- |
| **Part 01** | [`fundamentals/01-basics-and-distros.md`](./fundamentals/01-basics-and-distros.md) | What Linux is, Kernel vs. Distribution, comparing Ubuntu / Debian / RHEL |
| **Part 02** | [`fundamentals/02-architecture.md`](./fundamentals/02-architecture.md) | System layers, User Space vs. Kernel Space, tracing `ls -la` down to hardware |
| **Part 03** | [`fundamentals/03-system-inspection.md`](./fundamentals/03-system-inspection.md) | System inspection (`whoami`, `id`, `uname`, `uptime`, `free`, `df`, `htop`), Threads, Swap, `VIRT` vs. `RES` |

### 2️⃣ Filesystem & File Operations (`filesystem/`)
| Part | File | Topics Covered |
| :--- | :--- | :--- |
| **Part 04** | [`filesystem/01-filesystem-hierarchy.md`](./filesystem/01-filesystem-hierarchy.md) | Root `/` hierarchy, merged `/usr` symlinks (`bin -> usr/bin`), core directories, `/etc/machine-id`, safe log cleanup |
| **Part 05** | [`filesystem/02-files-and-directories.md`](./filesystem/02-files-and-directories.md) | Core file/directory commands (`pwd`, `ls -la`, `mkdir -p`, `cp`, `mv`, `less`, `tail`, `file`, `stat`), `>` vs. `>>` |

### 🔜 Upcoming Sections
- [`permissions/`](./permissions/) — Permissions, ownership, `chmod`, `chown`, `umask`, and ACLs.
- [`processes/`](./processes/) — Process lifecycle, signals (`kill`, `SIGTERM`, `SIGKILL`), and background jobs.
- [`services/`](./services/) — Managing services with `systemd`, `systemctl`, and `journalctl`.

---

## 🎯 How to Use This Guide
1. Read the core concepts to understand **why** Linux behaves the way it does.
2. Run the commands directly in a terminal (ideally inside a VM or Docker container).
3. Pay close attention to the **⚠️ Gotchas & Best Practices** section to avoid production incidents.
4. Complete each **Hands-on Lab** and compare your output against the expected output.
5. Review the **Quick Summary (TL;DR)** at the end of each guide for 30-second interview prep.
