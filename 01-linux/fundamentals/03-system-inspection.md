<p align="right">
  🌐 <strong>Language:</strong> <strong>English</strong> | <a href="./03-system-inspection.ar.md">العربية</a>
</p>

# 📊 Part 03: System Inspection & Performance Monitoring

> **Path:** `01-linux/fundamentals/03-system-inspection.md`  
> **Goal:** Master the essential "First 60 Seconds" server inspection commands and accurately interpret CPU, RAM, Disk, and process metrics (`Load Average`, `Threads`, `Swap`, `VIRT`, `RES`).

---

## 1. Essential Inspection & Monitoring Commands

| Command | Purpose | Common DevOps Flags |
| :--- | :--- | :--- |
| `whoami` | Displays the current effective username. | `whoami` |
| `id` | Displays `UID`, primary `GID`, and all supplementary groups (e.g., `sudo`, `docker`). | `id` or `id username` |
| `hostname` | Displays the server's hostname. | `hostname -I` (displays all host IP addresses) |
| `uname` | Displays kernel and hardware architecture info. | `uname -a` (all), `uname -r` (kernel release), `uname -m` (arch, e.g., `x86_64`) |
| `uptime` | Displays uptime, logged-in users, and **Load Average** (`1, 5, 15` min). | `uptime` or `uptime -p` (human-readable) |
| `free` | Displays RAM and Swap memory usage. | `free -h` (human-readable), `free -h -s 2` (refresh every 2s) |
| `df` | Displays disk usage across mounted filesystems. | `df -h` (space), `df -Th` (with filesystem type), `df -i` (**Inode** usage) |
| `htop` | Interactive real-time monitor for CPU, RAM, Swap, processes, and threads. | Keys: `F6` (sort), `t` (tree view), `H` (toggle user threads), `/` (search), `q` (quit) |

```bash
# First-Minute Server Triage Routine
whoami && id
hostname && hostname -I
uname -a
nproc                    # Number of CPU cores
uptime
free -h
df -Th
df -ih
```

---

## 2. Core Performance Concepts Explained

### A. Load Average in `uptime`
Example output:
```text
14:32:10 up 12 days,  4:15,  1 user,  load average: 0.45, 0.80, 1.10
```
- The three numbers represent the average number of processes **running or waiting** for CPU (or uninterruptible disk I/O) over the last **1 min**, **5 min**, and **15 min**.
- **Golden Rule:** Always interpret Load Average relative to your CPU core count (`nproc`):
  - `4 Cores` with Load `2.0` → Healthy (50% capacity).
  - `4 Cores` with Load `4.0` → Fully utilized without queuing.
  - `4 Cores` with Load `8.0` → Saturated / bottlenecked!

---

### B. Processes vs. Threads
- **Process:** An executing program with its own isolated memory space, resources, and `PID`.
- **Thread:** The smallest unit of execution inside a process. A single process (e.g., Nginx, JVM, Python worker) can spawn multiple **Threads** that share the same memory space to run tasks concurrently with lower overhead.
- **In `htop`:** Press **`H`** to toggle displaying user-space threads (usually highlighted in green).

---

### C. Swap Memory
- **Swap** is dedicated disk space (a file or partition) used as overflow when physical RAM fills up.
- **How it works:** The Kernel moves inactive memory pages from RAM to Swap so active applications have room.
- **Why it can be dangerous:** Disks are orders of magnitude slower than RAM. Heavy constant paging back and forth (**Swap Thrashing**) will bring server performance to a halt.
- Check how aggressively Linux swaps (`0` to `100`):
  ```bash
  cat /proc/sys/vm/swappiness
  ```

---

### D. `VIRT` vs. `RES` vs. `SHR` in `htop` / `top`

| Column | Full Name | Exact Meaning | Actual RAM Used? |
| :--- | :--- | :--- | :--- |
| **`VIRT`** | Virtual Memory Size | Total virtual address space **requested/mapped** by the process (includes shared libraries, memory-mapped files `mmap`, Swap, and reserved memory not yet touched). | ❌ **No** — High `VIRT` is completely normal and does not indicate a memory leak. |
| **`RES`** | Resident Set Size | Actual physical **RAM** currently occupied by the process (non-swapped). | ✅ **Yes** — The primary metric to monitor for real memory consumption and memory leaks. |
| **`SHR`** | Shared Memory Size | Portion of `RES` that can be shared with other processes (e.g., shared `.so` libraries). | Partially (shared across processes). |

---

## ⚠️ Gotchas & Best Practices

1. **Panicking over a low `free` column in `free -h`:**
   - Linux intentionally uses spare RAM as **Page Cache (`buff/cache`)** to speed up disk reads and immediately reclaims it when applications need memory.
   - **Rule:** Always check the **`available`** column, not `free`.
2. **Why `du -sh /*` is slow and how to avoid it:**
   - Running `du -sh /*` scans virtual filesystems (`/proc`, `/sys`, `/dev`), mounted network shares (NFS), and huge subtrees all at once, causing hangs and permission errors.
   - **Safe & fast alternative:** Use `-x` (`--one-file-system`) to stay on the root filesystem only, or target a specific directory:
     ```bash
     sudo du -shx /* 2>/dev/null | sort -h
     # Or inspect a specific directory 1 level deep
     sudo du -h --max-depth=1 /var 2>/dev/null | sort -h
     ```
3. **`No space left on device` when `df -h` shows free space:**
   - You likely ran out of **Inodes** (caused by millions of tiny files like cache or session files). Always verify with `df -ih`.
4. **Be cautious running `htop` with `sudo`:**
   - Accidentally pressing `F9` (`kill`) in a privileged `htop` session can terminate critical production services. Run `htop` without `sudo` for routine monitoring.

---

## 🧪 Hands-on Lab

**Objective:** Generate a structured system health snapshot and save it to disk.

```bash
# 1. Create the lab directory
mkdir -p ~/linux-lab/part03-inspection

# 2. Save identity and system summary
{
  echo "User: $(whoami)"
  echo "ID: $(id)"
  echo "Hostname: $(hostname)"
  echo "Kernel: $(uname -r)"
  echo "CPU Cores: $(nproc)"
  echo "Uptime: $(uptime)"
} > ~/linux-lab/part03-inspection/system-summary.txt

# 3. Save memory, disk space, and inode reports
free -h > ~/linux-lab/part03-inspection/memory.txt
df -Th > ~/linux-lab/part03-inspection/disk-space.txt
df -ih > ~/linux-lab/part03-inspection/disk-inodes.txt

# 4. Review summary
cat ~/linux-lab/part03-inspection/system-summary.txt
cat ~/linux-lab/part03-inspection/memory.txt
```

### Expected Output:
```text
User: devops
ID: uid=1000(devops) gid=1000(devops) groups=1000(devops),27(sudo)
Hostname: devops-vm
Kernel: 6.8.0-45-generic
CPU Cores: 4
Uptime:  14:40:12 up 2 days,  3:11,  1 user,  load average: 0.18, 0.22, 0.19
               total        used        free      shared  buff/cache   available
Mem:           7.7Gi       1.4Gi       4.2Gi       120Mi       2.1Gi       6.0Gi
Swap:          2.0Gi          0B       2.0Gi
```

### Final Directory Tree:
```text
~/linux-lab/
└── part03-inspection/
    ├── disk-inodes.txt
    ├── disk-space.txt
    ├── memory.txt
    └── system-summary.txt
```

---

## ⚡ Quick Summary (TL;DR)

- **Identity & OS:** `whoami`, `id`, `hostname`, `uname -a`.
- **Load Average:** Always compare `uptime` against `nproc` (CPU core count).
- **Memory:** Check **`available`** in `free -h`, not `free`. Heavy **Swap** activity degrades performance drastically.
- **`VIRT` vs. `RES`:** `VIRT` = reserved virtual memory; **`RES`** = actual physical RAM used.
- **Disk:** `df -Th` for space, `df -ih` for Inodes, and use `du -shx /*` instead of `du -sh /*`.
