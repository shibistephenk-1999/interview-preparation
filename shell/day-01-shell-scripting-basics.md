# Shell Scripting & Linux — Day 01 Interview Q&A

**Topic:** Shell Scripting Basics, Shebang, File Permissions (`chmod`), and System Monitoring (`nproc`, `free`, `top`)

---

### Q1: What is shell scripting, and why do DevOps engineers use it?
**Answer:**
Shell scripting is writing a sequence of Linux commands inside a `.sh` file so they can be executed automatically instead of typed manually. DevOps engineers use it for server setup, CI/CD automation, log cleanup, and health monitoring.

**Real-World Analogy (The Coffee Machine Rule):**
Typing the same 15 commands every morning is like grinding coffee beans by hand with two rocks before every meeting. Writing a shell script is buying a coffee machine with a timer—you set it up once, press one button (or use `cron`), and spend your energy on actual problems.

**Ubuntu / Shell Example (Automated Backup Folder + File Setup):**
```bash
#!/bin/bash
# Creates a dated backup folder on Ubuntu automatically
mkdir -p ~/backups/$(date +%F)
touch ~/backups/$(date +%F)/app.log
echo "Backup folder ready for $(date +%F)"
```

---

### Q2: What is the purpose of `#!/bin/bash` at the top of a script?
**Answer:**
That line is called a **shebang** (`#!` + path to interpreter). It tells the Linux kernel which shell program (`/bin/bash`) should read and execute the script.

**Real-World Analogy:**
It's like putting *"Read in English"* on the cover of a manual. Without it, Ubuntu's default `sh` points to `dash`, which is like asking someone who only speaks French to follow your English recipe—it works for basic words, then breaks the moment you use Bash features like arrays.

**Ubuntu / Shell Example (Seeing `sh` vs `bash` on Ubuntu):**
```bash
# On Ubuntu, /bin/sh actually points to dash, not bash:
ls -l /bin/sh
# Output: /bin/sh -> dash

# Always start your script with #!/bin/bash so Bash features work:
#!/bin/bash
echo "Running in: $BASH_VERSION"
```

---

### Q3: What is the difference between `touch` and `vim`?
**Answer:**
- `touch filename.sh` creates an empty file (or updates its timestamp) without opening an editor.
- `vim filename.sh` creates the file if it doesn't exist **and** immediately opens it inside the Vim terminal editor so you can write code.

**Real-World Analogy:**
`touch` is placing a blank sheet of paper on your desk. `vim` is opening the notebook and picking up a pen—and if you're new to Vim, also briefly wondering how to put the pen back down (`Esc` + `:wq`).

**Ubuntu / Shell Example:**
```bash
# 1. Create an empty file (no editor opens)
touch deploy.sh
ls -l deploy.sh

# 2. Open it in Vim to write commands (press 'i' to type, then Esc + :wq to save)
vim deploy.sh
```

---

### Q4: How do file permissions work in Linux, and what does `chmod 777` mean?
**Answer:**
Linux permissions control **Read (4)**, **Write (2)**, and **Execute (1)** access for three groups: **Owner**, **Group**, and **Others**.
- `7` = `4 + 2 + 1` (Read + Write + Execute).
- `chmod 777` gives full read, write, and execute access to everyone.

**Real-World Analogy:**
`chmod 777` is leaving your front door unlocked with a neon sign saying *"Come in, rearrange my furniture, and feel free to drive my car."* Great for a 5-minute local lab, terrible in production—where you should use `chmod 755` or `chmod 700` instead.

**Ubuntu / Shell Example:**
```bash
# Trying to run a new script fails until you give execute permission:
./deploy.sh
# bash: ./deploy.sh: Permission denied

# Production-safe: Owner gets rwx (7), Group & Others get r-x (5)
chmod 755 deploy.sh
ls -l deploy.sh
# -rwxr-xr-x 1 ubuntu ubuntu 42 Dec 05 17:00 deploy.sh

./deploy.sh
```

---

### Q5: How do you check CPU, RAM, and live resource usage from the Linux terminal?
**Answer:**
- `nproc` — Displays the number of CPU cores available.
- `free -m` — Shows total, used, and free RAM (and swap) in megabytes.
- `top` — Displays a live, real-time dashboard of running processes, CPU%, and memory usage.

**Real-World Analogy:**
When a server feels sluggish, `nproc`, `free`, and `top` are your doctor's stethoscope. Instead of guessing *"maybe it's tired,"* `top` immediately points at the one runaway process eating 95% of your RAM like a coworker who took the entire pizza.

**Ubuntu / Shell Example:**
```bash
# Check CPU cores on your Ubuntu server
nproc
# Output: 4

# Check RAM in MB (easier to read than bytes)
free -m
#               total        used        free
# Mem:           7950        2140        4120

# Watch live CPU/RAM hogs (press 'q' to quit)
top
```

---

### Q6: What is the difference between `./script.sh` and `sh script.sh`?
**Answer:**
- `./script.sh` requires the file to have execute permission (`chmod +x`) and uses the **shebang** (`#!/bin/bash`) inside the file to choose the interpreter.
- `sh script.sh` forces the script to run using `sh`, ignoring the shebang and even working without execute permission on the file.

**Real-World Analogy:**
`./script.sh` lets the script drive its own car (`#!/bin/bash`). `sh script.sh` is towing it with a different truck—fine until your script expects Bash features that Ubuntu's `sh` (`dash`) doesn't have.

**Ubuntu / Shell Example:**
```bash
# Script using Bash-only brace expansion {1..3}:
cat test.sh
# #!/bin/bash
# for i in {1..3}; do echo "Run $i"; done

chmod +x test.sh
./test.sh       # Prints: Run 1, Run 2, Run 3 (uses Bash)
sh test.sh      # Prints: Run {1..3} literally (Ubuntu's dash doesn't support {1..3})
```
