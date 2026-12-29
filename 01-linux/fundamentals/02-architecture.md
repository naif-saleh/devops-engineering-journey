<p align="right">
  🌐 <strong>Language:</strong> <strong>English</strong> | <a href="./02-architecture.ar.md">العربية</a>
</p>

# 🏗️ Part 02: Linux Architecture & Command Execution Flow

> **Path:** `01-linux/fundamentals/02-architecture.md`  
> **Goal:** Understand Linux system layers, User Space vs. Kernel Space, and trace the complete lifecycle of a command like `ls -la` from the Terminal down to Hardware and back.

---

## 1. Linux System Layers

Linux isolates execution into two distinct privilege domains for security and stability:
1. **User Space (Unprivileged — Ring 3):** Where your applications, Terminal, Shell, and standard libraries (`glibc`) run. Programs here **cannot** access hardware directly.
2. **Kernel Space (Privileged — Ring 0):** Where the Linux Kernel runs with full access to CPU, memory, disks, and network devices.

The only controlled bridge between them is the **System Call Interface (Syscalls)**.

```text
+-----------------------------------------------------------------------+
|  USER SPACE (Unprivileged - Ring 3)                                   |
|  +-----------------------+  +-------------------+  +---------------+  |
|  | Applications & Tools  |  |  Shell (bash/zsh) |  |  User Daemons |  |
|  | (ls, nginx, python)   |  |  inside Terminal  |  |  (sshd, etc.) |  |
|  +-----------+-----------+  +---------+---------+  +-------+-------+  |
|              |                        |                    |          |
|  +-----------v------------------------v--------------------v-------+  |
|  |             C Standard Library (glibc / musl)                   |  |
|  +----------------------------------+------------------------------+  |
+-------------------------------------|---------------------------------+
                                      |  System Calls (openat, read, write, execve)
+-------------------------------------v---------------------------------+
|  KERNEL SPACE (Privileged - Ring 0)                                   |
|  +-----------------------------------------------------------------+  |
|  |                    System Call Interface                        |  |
|  +----------------+-----------------+----------------+-------------+  |
|  | Process Mgmt   | Memory Mgmt     | VFS & FS       | Network     |  |
|  | (Scheduler)    | (Paging/Swap)   | (ext4, xfs)    | Stack (TCP) |  |
|  +----------------+-----------------+----------------+-------------+  |
|  |                    Device Drivers                               |  |
|  +----------------------------------+------------------------------+  |
+-------------------------------------|---------------------------------+
                                      |
+-------------------------------------v---------------------------------+
|  HARDWARE LAYER:  [ CPU ]   [ RAM ]   [ SSD / NVMe ]   [ NIC ]        |
+-----------------------------------------------------------------------+
```

---

## 2. Step-by-Step Journey of Executing `ls -la`

When you type `ls -la` and press `Enter`, the following happens in milliseconds:

| Step | Layer | What Happens Under the Hood? |
| :--- | :--- | :--- |
| **1. Input** | Terminal Emulator | Captures the characters `ls -la` from your keyboard and forwards them via a Pseudo-Terminal (`pts`) to the Shell (`bash`). |
| **2. Parsing** | Shell (`bash`) | Splits input into command (`ls`) and arguments (`-la`). Checks if `ls` is an alias, shell built-in, or external binary. |
| **3. `$PATH` Lookup** | Shell (`bash`) | Searches directories listed in `$PATH` in order until it locates `/usr/bin/ls`. |
| **4. Process Creation** | Shell → Kernel | The Shell invokes `fork()` to clone itself into a child process, then `execve("/usr/bin/ls", ["ls", "-la"], env)` to load and run `ls`. |
| **5. Reading Directory** | `ls` → Kernel (Syscalls) | `ls` makes syscalls: `openat()` to open the current directory, `getdents64()` to list directory entries, and `statx()` to fetch metadata (permissions, size, timestamps) for each entry (due to `-l`). |
| **6. Hardware Access** | Kernel → Hardware | The Virtual File System (VFS) and filesystem driver (`ext4`/`xfs`) fetch blocks from the SSD/NVMe—or serve them directly from RAM (**Page Cache**) if cached. |
| **7. Output Rendering** | Kernel → `ls` → Terminal | `ls` formats the text and calls `write(1, ...)` to send bytes to `stdout`, which the Terminal renders on your screen. |
| **8. Termination** | `ls` → Shell | `ls` exits via `exit_group(0)` (`0` = success). Control returns to the Shell, which displays a new prompt. |

---

## 3. Useful Tools to Inspect Execution

| Command | Description |
| :--- | :--- |
| `type ls` | Shows whether a command is an alias, built-in, or external executable. |
| `which ls` | Prints the full path of the executable found in `$PATH`. |
| `echo $PATH` | Prints the search directories used by the Shell. |
| `echo $?` | Prints the exit code of the last executed command (`0` = success, non-zero = error). |
| `strace -e trace=openat,getdents64,write ls -la` | Traces real-time system calls sent by `ls -la` to the Kernel. |

```bash
# Inspect command type and binary location
type ls
which ls

# View PATH search order
echo "$PATH"

# Check exit code of the last command
ls -la > /dev/null
echo "Exit Code: $?"
```

---

## ⚠️ Gotchas & Best Practices

1. **Confusing Terminal vs. Shell:**
   - **Terminal** (GNOME Terminal, iTerm2, Windows Terminal): Just the window that displays text and captures keystrokes.
   - **Shell** (`bash`, `zsh`, `sh`): The command interpreter that parses commands and talks to the Kernel.
2. **Confusing `ls -ls` with `ls -la`:**
   - `ls -la`: Lists **all files**, including hidden files (starting with `.`), in long format (`-l` = long, `-a` = all).
   - `ls -ls`: Does **not** show hidden files! It adds the allocated block size in the first column (`-s` = size in blocks).
3. **Never add `.` (current directory) to the start of `$PATH`:**
   - Especially as `root`, putting `.` in `$PATH` means entering a folder containing a malicious `ls` binary and typing `ls` will execute the attacker's binary instead of `/usr/bin/ls`.
4. **Accidentally overwriting `$PATH`:**
   - Always append with `export PATH="$PATH:/new/path"`—never `export PATH="/new/path"`, or you will lose access to basic commands like `ls` and `cat` in that session.

---

## 🧪 Hands-on Lab

**Objective:** Trace how the shell resolves `ls`, inspect `$PATH`, and test exit codes for successful vs. failed commands.

```bash
# 1. Create the lab directory
mkdir -p ~/linux-lab/part02-architecture

# 2. Save command lookup and PATH info
{
  echo "=== TYPE ==="
  type ls
  echo "=== WHICH ==="
  which ls
  echo "=== PATH ==="
  echo "$PATH"
} > ~/linux-lab/part02-architecture/command-lookup.txt

# 3. Capture exit codes for a valid and an invalid command
ls /etc/os-release > /dev/null 2>&1
echo "Valid command exit code: $?" > ~/linux-lab/part02-architecture/exit-codes.txt

ls /nonexistent-path-123 > /dev/null 2>&1
echo "Invalid command exit code: $?" >> ~/linux-lab/part02-architecture/exit-codes.txt

# 4. View results
cat ~/linux-lab/part02-architecture/command-lookup.txt
cat ~/linux-lab/part02-architecture/exit-codes.txt
```

### Expected Output:
```text
=== TYPE ===
ls is aliased to `ls --color=auto'
=== WHICH ===
/usr/bin/ls
=== PATH ===
/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
Valid command exit code: 0
Invalid command exit code: 2
```

### Final Directory Tree:
```text
~/linux-lab/
└── part02-architecture/
    ├── command-lookup.txt
    └── exit-codes.txt
```

---

## ⚡ Quick Summary (TL;DR)

- **User Space** is isolated from **Kernel Space**; **System Calls** are the controlled bridge between them.
- `ls -la` flow: **Terminal** → **Shell** (`$PATH` lookup) → `fork()`/`execve()` → **Syscalls** (`openat`, `getdents64`, `statx`, `write`) → **Kernel (VFS + Driver)** → **Hardware** → output to `stdout`.
- Use `type` and `which` to inspect commands, and `echo $?` to verify exit codes (`0` = success).
- Remember: `ls -la` shows hidden files in long format; `ls -ls` shows block sizes without hidden files.
