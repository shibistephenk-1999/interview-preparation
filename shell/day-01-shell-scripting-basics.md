# Shell Scripting & Linux — Day 01 Interview Q&A

**Topic:** Shell Scripting Basics, Shebang, File Permissions (`chmod`), and System Monitoring (`nproc`, `free`, `top`)

---

### Q1: What is shell scripting, and why do DevOps engineers use it?
**Answer:**
Shell scripting is writing a sequence of Linux commands inside a `.sh` file so they can be executed automatically instead of typed manually. DevOps engineers use it for server setup, CI/CD automation, log cleanup, and health monitoring.

**Real-World Analogy (The Coffee Machine Rule):**
Typing the same 15 commands every morning is like grinding coffee beans by hand with two rocks before every meeting. Writing a shell script is buying a coffee machine with a timer—you set it up once, press one button (or use `cron`), and spend your energy on actual problems.

---

### Q2: What is the purpose of `#!/bin/bash` at the top of a script?
**Answer:**
That line is called a **shebang** (`#!` + path to interpreter). It tells the Linux kernel which shell program (`/bin/bash`) should read and execute the script.

**Real-World Analogy:**
It's like putting *"Read in English"* on the cover of a manual. Without it, the system might hand your Bash script to a different interpreter (like `sh` or `dash`), which is like asking someone who only speaks French to follow your English recipe—it works for basic words, then explodes the moment you use a Bash array.

---

### Q3: What is the difference between `touch` and `vim`?
**Answer:**
- `touch filename.sh` creates an empty file (or updates its timestamp) without opening an editor.
- `vim filename.sh` creates the file if it doesn't exist **and** immediately opens it inside the Vim terminal editor so you can write code.

**Real-World Analogy:**
`touch` is placing a blank sheet of paper on your desk. `vim` is opening the notebook and picking up a pen—and if you're new to Vim, also briefly wondering how to put the pen back down (`Esc` + `:wq`).

---

### Q4: How do file permissions work in Linux, and what does `chmod 777` mean?
**Answer:**
Linux permissions control **Read (4)**, **Write (2)**, and **Execute (1)** access for three groups: **Owner**, **Group**, and **Others**.
- `7` = `4 + 2 + 1` (Read + Write + Execute).
- `chmod 777` gives full read, write, and execute access to everyone.

**Real-World Analogy:**
`chmod 777` is leaving your front door unlocked with a neon sign saying *"Come in, rearrange my furniture, and feel free to drive my car."* Great for a 5-minute local lab, terrible in production—where you should use `chmod 755` or `chmod 700` instead.

---

### Q5: How do you check CPU, RAM, and live resource usage from the Linux terminal?
**Answer:**
- `nproc` — Displays the number of CPU cores available.
- `free -m` — Shows total, used, and free RAM (and swap) in megabytes.
- `top` — Displays a live, real-time dashboard of running processes, CPU%, and memory usage.

**Real-World Analogy:**
When a server feels sluggish, `nproc`, `free`, and `top` are your doctor's stethoscope. Instead of guessing *"maybe it's tired,"* `top` immediately points at the one runaway process eating 95% of your RAM like a coworker who took the entire pizza.

---

### Q6: What is the difference between `./script.sh` and `sh script.sh`?
**Answer:**
- `./script.sh` requires the file to have execute permission (`chmod +x`) and uses the **shebang** (`#!/bin/bash`) inside the file to choose the interpreter.
- `sh script.sh` forces the script to run using `sh`, ignoring the shebang and even working without execute permission on the file.

**Real-World Analogy:**
`./script.sh` lets the script drive its own car (`#!/bin/bash`). `sh script.sh` is towing it with a different truck—fine until your script expects Bash features that `sh` doesn't have.
