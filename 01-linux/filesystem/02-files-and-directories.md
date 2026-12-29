<p align="right">
  🌐 <strong>Language:</strong> <strong>English</strong> | <a href="./02-files-and-directories.ar.md">العربية</a>
</p>

# 📁 Part 05: Files & Directories Operations

> **Path:** `01-linux/filesystem/02-files-and-directories.md`  
> **Goal:** Master daily Linux commands for navigating, creating, copying, moving, viewing, and inspecting files and directories, plus safely using output redirection (`>` vs. `>>`).

---

## 1. Essential File & Directory Commands

| Command | Purpose | Practical Example | Important Notes |
| :--- | :--- | :--- | :--- |
| **`pwd`** | Print current working directory. | `pwd` | Use `pwd -P` to resolve symlinks and show the physical path. |
| **`ls -la`** | List all files (including hidden `.` files) in detailed format. | `ls -lah /var/log` | Add `-h` for human-readable file sizes (`K`, `M`, `G`). |
| **`cd`** | Change current directory. | `cd /etc/nginx` | `cd ~` or `cd` = home, `cd -` = previous directory, `cd ..` = parent directory. |
| **`mkdir -p`** | Create nested directories, auto-creating missing parents. | `mkdir -p app/{src,config,logs}` | Succeeds silently if the directory already exists. |
| **`touch`** | Create an empty file, or update timestamps of an existing file. | `touch app/config/app.env` | Supports multiple files at once: `touch a.txt b.txt`. |
| **`cp`** | Copy files and directories. | `cp -r src/ backup/` | Use `-a` (archive) to preserve permissions, timestamps & symlinks; `-i` to prompt before overwrite. |
| **`mv`** | Move or rename files and directories. | `mv old.conf new.conf` | Use `mv -i` to avoid silently overwriting existing files. |
| **`cat`** | Print full contents of small text files or concatenate files. | `cat /etc/hosts` | Add `-n` for line numbers. Avoid on huge files! |
| **`less`** | Page through large files efficiently without loading all into RAM. | `less /var/log/syslog` | Keys: `/` (search), `n` (next match), `G` (end), `g` (start), `q` (quit). |
| **`head`** | Show the first `10` lines of a file (default). | `head -n 20 app.log` | Great for inspecting CSV/log headers. |
| **`tail`** | Show the last `10` lines of a file, or stream live updates. | `tail -n 50 -f app.log` | **`-f`** (follow) is essential for live log debugging. |
| **`file`** | Detect a file's true type by inspecting its content (not its extension). | `file /usr/bin/ls` | Distinguishes ASCII text, ELF binaries, gzip archives, images, etc. |
| **`stat`** | Display complete file metadata. | `stat /etc/hosts` | Shows size, Inode, permissions (octal & symbolic), and Access/Modify/Change timestamps. |

---

## 2. Output Redirection: `>` vs. `>>`

Output redirection sends a command's standard output (`stdout`) into a file instead of printing it to the terminal:

| Operator | Behavior | If File Does Not Exist | If File Already Exists |
| :--- | :--- | :--- | :--- |
| **`>`** | **Overwrite** | Creates the file and writes output. | ⚠️ **Wipes all existing content** and replaces it! |
| **`>>`** | **Append** | Creates the file and writes output. | ✅ **Preserves existing content** and appends to the end. |

```bash
# 1. Create (or overwrite) a file using >
echo "Line 1: Server initialized" > deploy.log

# 2. Append a new line safely using >>
echo "Line 2: Health check passed" >> deploy.log

# 3. Verify contents
cat deploy.log
# Line 1: Server initialized
# Line 2: Health check passed
```

> 💡 **Bonus Redirection Operators:**
> - `2> error.log` : Redirect **errors only (`stderr`)** to a file.
> - `&> all.log` or `> all.log 2>&1` : Redirect **both `stdout` and `stderr`** to the same file.

---

## ⚠️ Gotchas & Best Practices

1. **`ls -ls` vs. `ls -la`:**
   - `ls -la` reveals hidden files (like `.env`, `.gitignore`) in long format.
   - `ls -ls` does NOT show hidden files; it prints allocated disk blocks in the first column.
2. **Avoid `rm -rf` while learning (and use extreme care in Production):**
   - `rm` is **permanent**—there is no Recycle Bin.
   - A stray space like `rm -rf / tmp` can wipe an entire system!
   - **Safer habits:** Use `rm -i` (interactive prompt), preview targets with `ls` first, and use `rmdir` for empty directories.
3. **Accidently wiping a config file with `>` instead of `>>`:**
   - Running `echo "127.0.0.1 app.local" > /etc/hosts` destroys `/etc/hosts`!
   - You can enable `set -o noclobber` in your shell to prevent `>` from overwriting existing files.
4. **Running `cat` on massive logs or binary files:**
   - `cat` on a 5GB log or an ELF binary can freeze or garble your terminal. Check with `file` first, and use `less`, `head`, or `tail`.
5. **Forgetting `-r` when copying directories:**
   - `cp dir1 dir2` fails on directories; always use `cp -r` or `cp -a`.

---

## 🧪 Hands-on Lab

**Objective:** Build a mini project structure, test `>` vs. `>>`, and inspect files with `file`, `stat`, `head`, and `tail`.

```bash
# 1. Create nested directories in one command
mkdir -p ~/linux-lab/part05-files/{configs,logs,backups}
cd ~/linux-lab/part05-files
pwd

# 2. Create config and hidden files, write and append lines
touch configs/app.conf configs/.secret-env
echo "APP_ENV=staging" > configs/app.conf
echo "APP_PORT=8080" >> configs/app.conf

# 3. Generate a 15-line log file
for i in $(seq 1 15); do
  echo "2026-12-29 16:00:$i [INFO] Request #$i processed" >> logs/app.log
done

# 4. Backup config with cp -a and rename a log file with mv
cp -a configs/app.conf backups/app.conf.bak
touch logs/temp.log
mv logs/temp.log logs/archived.log

# 5. Inspect files
ls -la configs/
file configs/app.conf
stat -c "File: %n | Size: %s bytes | Inode: %i | Perms: %A" configs/app.conf
head -n 3 logs/app.log
tail -n 3 logs/app.log
```

### Expected Output:
```text
/home/devops/linux-lab/part05-files
total 12
drwxr-xr-x 2 devops devops 4096 Dec 29 16:35 .
drwxr-xr-x 5 devops devops 4096 Dec 29 16:35 ..
-rw-r--r-- 1 devops devops   30 Dec 29 16:35 app.conf
-rw-r--r-- 1 devops devops    0 Dec 29 16:35 .secret-env
configs/app.conf: ASCII text
File: configs/app.conf | Size: 30 bytes | Inode: 1442015 | Perms: -rw-r--r--
2026-12-29 16:00:1 [INFO] Request #1 processed
2026-12-29 16:00:2 [INFO] Request #2 processed
2026-12-29 16:00:3 [INFO] Request #3 processed
2026-12-29 16:00:13 [INFO] Request #13 processed
2026-12-29 16:00:14 [INFO] Request #14 processed
2026-12-29 16:00:15 [INFO] Request #15 processed
```

### Final Directory Tree:
```text
~/linux-lab/
└── part05-files/
    ├── backups/
    │   └── app.conf.bak
    ├── configs/
    │   ├── .secret-env
    │   └── app.conf
    └── logs/
        ├── app.log
        └── archived.log
```

---

## ⚡ Quick Summary (TL;DR)

- **Navigate & Create:** `pwd`, `cd -` (previous), `ls -lah` (all + human-readable), `mkdir -p`, `touch`.
- **Copy & Move:** `cp -a` (preserve metadata), `mv -i` (safe move/rename).
- **Read & Inspect:** `cat` (small), `less` (large), `head`/`tail -f` (live logs), `file` (true type), `stat` (metadata & Inode).
- **Redirection:** **`>`** overwrites; **`>>`** appends safely.
- **Safety Rule:** Avoid `rm -rf` while learning and always verify paths with `ls` before deleting.
