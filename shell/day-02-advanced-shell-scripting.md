# Shell Scripting & Linux — Day 02 Interview Q&A

**Topic:** Debugging (`set -x`), Error Handling (`set -e`, `set -o pipefail`), Piping (`|`), `grep`, `awk`, `curl` vs `wget`, and `trap`

---

### Q1: How does `set -x` help when debugging a shell script?
**Answer:**
`set -x` turns on Bash debug mode, printing every command and its expanded variable values to the terminal right before executing it.

**Real-World Analogy:**
Running a script without `set -x` is like a friend saying *"Trust me, I followed the recipe,"* while handing you a burnt cake. `set -x` forces them to narrate every step out loud—*"Now putting salt instead of sugar..."*—so you catch the mistake instantly.

**Ubuntu / Shell Example:**
```bash
#!/bin/bash
set -x
APP_ENV="staging"
echo "Deploying to $APP_ENV"
```
**Output on Ubuntu:**
```text
+ APP_ENV=staging
+ echo 'Deploying to staging'
Deploying to staging
```
*(Every line prefixed with `+` shows the exact command and variable value Bash actually ran.)*

---

### Q2: What is the difference between `set -e` and `set -o pipefail`?
**Answer:**
- `set -e` stops the script immediately if any standalone command fails (returns a non-zero exit code).
- However, in a pipe (`cmd1 | cmd2`), `set -e` only checks the **last** command (`cmd2`). `set -o pipefail` ensures that if **any** command in the pipeline fails, the whole pipeline fails.

**Real-World Analogy:**
Imagine a relay race where runner #1 drops the baton, falls flat on their face, and walks off—but runner #2 still sprints across the finish line. Without `pipefail`, the referee only looks at runner #2 and says *"Great job, everything passed!"* `set -o pipefail` makes sure if *anyone* in the chain fails, the race is flagged immediately.

**Ubuntu / Shell Example:**
```bash
# Without pipefail: 'cat missing.txt' fails, but 'wc -l' succeeds -> script keeps going!
set -e
cat missing_file.txt | wc -l
echo "Still running even though file was missing!"

# With pipefail: script stops immediately when cat fails
set -eo pipefail
cat missing_file.txt | wc -l
echo "You will never see this line."
```

---

### Q3: Why does `date | echo "hello"` ignore the output of `date`?
**Answer:**
The pipe (`|`) sends the `stdout` of the left command to the `stdin` of the right command. `echo` only reads command-line arguments, not `stdin`, so it ignores the piped date.

**Real-World Analogy:**
It's like passing a handwritten note to someone who is wearing noise-canceling headphones and only responds to emails—you handed it to them, they just aren't listening on that channel.

**Ubuntu / Shell Example:**
```bash
# Does NOT print the date:
date | echo "Today is:"
# Output: Today is:

# Fix: Use command substitution $(...) or a command that reads stdin like 'xargs' or 'cat'
echo "Today is: $(date)"
# Output: Today is: Sat Dec  5 17:45:00 IST 2026
```

---

### Q4: What is the difference between `grep` and `awk`?
**Answer:**
- **`grep`** searches text and filters out **rows/lines** matching a pattern.
- **`awk`** splits each line into fields/columns and lets you extract or transform specific **columns** (e.g., `awk -F" " '{print $2}'` to grab the PID).

**Real-World Analogy:**
`grep` is asking a waiter for *"only the pages of the menu that have pizza."* `awk` is saying *"great, now read me only the prices column."*

**Ubuntu / Shell Example (Finding a Running Service's Process ID):**
```bash
# 1. List all processes, then use grep to find only 'nginx' lines
ps -ef | grep nginx
# www-data  1423  1420  0 10:00 ?  00:00:00 nginx: worker process

# 2. Add awk to extract ONLY column 2 (the Process ID: 1423)
ps -ef | grep "[n]ginx" | awk '{print $2}'
# Output: 1423
```

---

### Q5: What is the difference between `curl` and `wget`?
**Answer:**
- **`curl`** transfers data and prints the response directly to the terminal (`stdout`) by default—ideal for testing APIs and piping output.
- **`wget`** is a non-interactive downloader designed to save files directly to your disk.

**Real-World Analogy:**
`curl` is taste-testing a soup right at the counter (`stdout`). `wget` is packing it in a container and taking it home in a bag (saving it as a file).

**Ubuntu / Shell Example:**
```bash
# curl prints the API response right to your terminal (great for health checks):
curl -s https://api.github.com/zen
# Output: Practicality beats purity.

# wget downloads the file directly onto your Ubuntu disk:
wget https://example.com/app-v1.tar.gz
# Saves 'app-v1.tar.gz' in the current directory
```

---

### Q6: What is a signal in Linux, and what does the `trap` command do?
**Answer:**
Signals are notifications sent to a running process (like `SIGINT` when you press `Ctrl+C`, or `SIGKILL` with `kill -9`). The `trap` command catches specific signals so your script can clean up temporary files or log a message before exiting.

**Real-World Analogy:**
`trap` is like an automatic *"Save Draft & Lock Door"* rule when someone pulls the fire alarm (`Ctrl+C`)—instead of leaving half-baked files lying around on the server, your script cleans up neatly on its way out.

**Ubuntu / Shell Example:**
```bash
#!/bin/bash
# Create a temp file, and guarantee it gets deleted if user presses Ctrl+C (SIGINT)
TEMP_FILE="/tmp/my_job.lock"
touch "$TEMP_FILE"

trap 'echo "Interrupted! Cleaning up $TEMP_FILE..."; rm -f "$TEMP_FILE"; exit 1' INT

echo "Working... Press Ctrl+C to test trap."
sleep 30
```
