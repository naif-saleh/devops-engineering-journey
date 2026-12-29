<p align="right">
  🌐 <strong>Language:</strong> <strong>English</strong> | <a href="./01-basics-and-distros.ar.md">العربية</a>
</p>

# 🐧 Part 01: Linux Basics & Distributions

> **Path:** `01-linux/fundamentals/01-basics-and-distros.md`  
> **Goal:** Understand what Linux actually is, the difference between the Kernel and a Distribution, and how to choose the right distribution for DevOps and Production environments.

---

## 1. What is Linux?

People commonly call Linux an "operating system," but technically:
- **Linux** is strictly the **Kernel**—the core program that manages hardware resources (CPU, RAM, Disk, Network) and acts as the intermediary between software and hardware.
- The complete operating system we use every day is **GNU/Linux**, commonly referred to as a **Linux Distribution (Distro)**. A distro bundles the Linux Kernel with essential userland utilities (like `bash`, `ls`, `cp`, `gcc`), a **Package Manager**, an **Init System** (`systemd`), and default configurations.

---

## 2. Kernel vs. Distribution

| Comparison | Linux Kernel | Linux Distribution (Distro) |
| :--- | :--- | :--- |
| **Definition** | The core of the OS that communicates directly with hardware. | A complete, ready-to-use operating system built around the Linux Kernel. |
| **Responsibilities** | CPU scheduling, memory management, filesystems, networking, and device drivers. | User tools, package management, security patches, default configs, and desktop/server environments. |
| **Example** | Linux Kernel `6.8.0` (developed at `kernel.org`). | Ubuntu 24.04 LTS, Debian 12, RHEL 9. |
| **Update Model** | Unified upstream releases from the kernel community. | Each distro picks a kernel version and maintains it with security backports. |

```text
+-------------------------------------------------------------------+
|                 Linux Distribution (e.g. Ubuntu)                  |
|  +-----------------------------+  +----------------------------+  |
|  |  User Tools (GNU Coreutils) |  | Package Manager (apt/dnf)  |  |
|  +-----------------------------+  +----------------------------+  |
|  +-----------------------------+  +----------------------------+  |
|  |   Init System (systemd)     |  |  Services & Default Config |  |
|  +-----------------------------+  +----------------------------+  |
|  ===============================================================  |
|  |                     Linux Kernel (Core)                     |  |
|  ===============================================================  |
+-------------------------------------------------------------------+
                                  |
                     [ Hardware: CPU, RAM, Disk ]
```

---

## 3. Popular Linux Distributions in DevOps

Most production Linux servers belong to two major families: **Debian** and **Red Hat**.

| Distribution | Family | Package Manager | Package Format | Release Cycle | Primary DevOps Use Cases |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Debian** | Debian | `apt` / `dpkg` | `.deb` | Slow, rock-solid (~every 2 years) | Mission-critical servers, stable container base images (`debian:bookworm-slim`). |
| **Ubuntu** | Debian | `apt` / `dpkg` | `.deb` | **LTS** releases every 2 years (5+ years support) | Most popular on Cloud (AWS/GCP/Azure), Kubernetes nodes, and dev environments. |
| **RHEL** *(Red Hat Enterprise Linux)* | Red Hat | `dnf` (formerly `yum`) / `rpm` | `.rpm` | Long-term enterprise support (10 years) | Banks, large enterprises, regulated workloads requiring commercial support & compliance. |

> 💡 **Real-world Note:** In enterprise environments you will also frequently encounter free, 100% binary-compatible RHEL alternatives like **Rocky Linux** and **AlmaLinux**, as well as **Alpine Linux** (uses `apk`, ~5MB footprint) for lightweight, secure Docker images.

---

## 4. Inspecting the Distribution & Kernel

| Command | Description |
| :--- | :--- |
| `cat /etc/os-release` | Displays complete distro metadata (name, version, codename) — **the universal standard**. |
| `hostnamectl` | Displays hostname, OS, kernel version, and architecture in a clean summary. |
| `uname -r` | Displays only the Linux Kernel release version. |
| `lsb_release -a` | Displays distro details (common on Ubuntu/Debian; may not be installed in minimal containers). |

```bash
# Inspect distro details
cat /etc/os-release

# Show system and kernel summary
hostnamectl

# Show kernel version only
uname -r
```

---

## ⚠️ Gotchas & Best Practices

1. **Confusing `root`, `/root`, and `/`:**
   - `root`: The Superuser account (`UID=0`) with unrestricted privileges.
   - `/root`: The home directory of the `root` user.
   - `/`: The root directory of the entire filesystem tree.
2. **Deploying non-LTS Ubuntu releases in Production:**
   - Always stick to **LTS** releases (e.g., `22.04 LTS`, `24.04 LTS`) for servers. Interim releases (e.g., `23.10`) only receive security updates for 9 months.
3. **Working permanently as `root`:**
   - Never run daily sessions as `root`. Use a standard user with `sudo` for administrative tasks only, reducing blast radius and preserving audit logs.
4. **Mixing up package managers in scripts:**
   - `apt` is for Debian/Ubuntu; `dnf`/`yum` is for RHEL/Rocky/AlmaLinux. Always detect the distro via `/etc/os-release` in automation scripts.

---

## 🧪 Hands-on Lab

**Objective:** Create a lab directory, capture your distribution and kernel details into files, and verify the output.

```bash
# 1. Create the lab directory
mkdir -p ~/linux-lab/part01-basics

# 2. Save distribution and kernel details
cat /etc/os-release > ~/linux-lab/part01-basics/distro-info.txt
uname -a > ~/linux-lab/part01-basics/kernel-info.txt

# 3. Display distro name and kernel version
grep -E '^(PRETTY_NAME|VERSION_ID)=' ~/linux-lab/part01-basics/distro-info.txt
cat ~/linux-lab/part01-basics/kernel-info.txt
```

### Expected Output:
```text
PRETTY_NAME="Ubuntu 24.04.1 LTS"
VERSION_ID="24.04"
Linux devops-vm 6.8.0-45-generic #45-Ubuntu SMP PREEMPT_DYNAMIC x86_64 GNU/Linux
```

### Final Directory Tree:
```text
~/linux-lab/
└── part01-basics/
    ├── distro-info.txt
    └── kernel-info.txt
```

---

## ⚡ Quick Summary (TL;DR)

- **Linux** = the **Kernel** only (manages hardware and resources).
- **Distribution** = Kernel + GNU tools + Package Manager (`apt`/`dnf`) + `systemd` + default configs.
- **Debian family** (`Debian`, `Ubuntu`) uses `.deb` & `apt` — dominant in Cloud & Dev.
- **Red Hat family** (`RHEL`, `Rocky`, `AlmaLinux`) uses `.rpm` & `dnf` — dominant in Enterprise.
- Check distro with `cat /etc/os-release`, check kernel with `uname -r`.
