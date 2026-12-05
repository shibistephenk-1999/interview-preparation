# Docker — Day 01 Interview Q&A (Containers, Architecture, Dockerfiles & Multi-Stage Builds)

**Topic:** Containers vs VMs, Docker Architecture, Image Layers, `CMD` vs `ENTRYPOINT`, `COPY` vs `ADD`, Multi-Stage Builds & Distroless Images

---

### Q1: What is the difference between a Virtual Machine (VM) and a Docker Container?
**Answer:**
- A **VM** virtualizes hardware and runs a **full Guest OS** (several GBs, minutes to boot) on top of a Hypervisor.
- A **Docker Container** shares the **host machine's Linux kernel** and only packages the application + its libraries/dependencies (MBs, milliseconds to boot).

**Real-World Analogy:**
A **VM** is building a brand-new standalone house (with its own plumbing, foundation, and roof) for every single tenant. A **Container** is an **apartment building**—every tenant gets their own locked, isolated apartment, but they all share the same building foundation and plumbing (the Linux Kernel).

**Ubuntu / Docker Example:**
```bash
# Start an isolated Ubuntu container in under 1 second:
docker run -it --rm ubuntu:24.04 bash
# Inside the container, notice it shares the host's kernel:
uname -r
```

---

### Q2: What is the difference between a Docker Image and a Docker Container?
**Answer:**
- A **Docker Image** is a read-only, immutable blueprint/template containing the app code, runtime, and dependencies.
- A **Docker Container** is a live, running instance of that image (with a thin writable layer on top). You can run 10 containers from 1 image.

**Real-World Analogy:**
A **Docker Image** is a **class** (or a pizza recipe). A **Container** is an **object** (or the actual hot pizza baked from that recipe). You can eat or throw away the pizza without changing the recipe.

**Ubuntu / Docker Example:**
```bash
# Pull the blueprint (Image)
docker pull nginx:latest

# Spin up 2 separate running instances (Containers) on different ports
docker run -d --name web1 -p 8081:80 nginx:latest
docker run -d --name web2 -p 8082:80 nginx:latest
docker ps
```

---

### Q3: What is the difference between `COPY` and `ADD` in a Dockerfile?
**Answer:**
- `COPY` simply copies local files/folders into the image.
- `ADD` does everything `COPY` does, **plus** it can auto-extract `.tar.gz` archives and download files from remote URLs.
- **Best Practice:** Always use `COPY` unless you specifically need auto-extraction.

**Real-World Analogy:**
`COPY` is a normal delivery driver who puts the box on your porch. `ADD` is an over-enthusiastic driver who also opens your boxes and orders stuff from random URLs—helpful sometimes, unpredictable if you didn't ask for it.

**Ubuntu / Docker Example:**
```dockerfile
# Preferred in production Dockerfiles:
COPY requirements.txt /app/
COPY . /app/
```

---

### Q4: What is the difference between `CMD` and `ENTRYPOINT` in a Dockerfile?
**Answer:**
- **`CMD`** sets the default command/arguments—and **can be completely overridden** when you pass arguments to `docker run`.
- **`ENTRYPOINT`** sets the main executable that **always runs**; any arguments passed to `docker run` are **appended** to `ENTRYPOINT` instead of replacing it.

**Real-World Analogy:**
`ENTRYPOINT` is the restaurant's fixed rule: *"We only serve coffee."* `CMD` is the default suggestion: *"Medium Latte."* If the customer says *"Large Espresso"*, `CMD` gets replaced, but `ENTRYPOINT` still ensures you're getting coffee, not a car tire.

**Ubuntu / Docker Example:**
```dockerfile
# If Dockerfile has:
ENTRYPOINT ["ping", "-c", "3"]
CMD ["127.0.0.1"]

# Running without args pings 127.0.0.1:
docker run my-ping

# Passing google.com overrides CMD, so it runs: ping -c 3 google.com
docker run my-ping google.com
```

---

### Q5: What are Multi-Stage Docker Builds and Distroless Images, and why do we use them?
**Answer:**
- **Multi-Stage Builds** use multiple `FROM` statements in one Dockerfile: Stage 1 ("builder") compiles the code using heavy build tools (`gcc`, `maven`, `npm`), and Stage 2 copies **only the compiled binary/artifact** into a tiny final image.
- **Distroless Images** contain *only* your app and its runtime—no shell (`bash`/`sh`), no package manager (`apt`), and no OS utilities—dramatically shrinking image size and attack surface.

**Real-World Analogy:**
Building a house requires scaffolding, cement mixers, and cranes—but you don't leave the crane parked in your living room after you move in! Multi-stage builds leave the construction tools behind and move only the finished house into production.

**Ubuntu / Docker Example:**
```dockerfile
# Stage 1: Heavy builder (800MB+)
FROM golang:1.22 AS builder
WORKDIR /src
COPY . .
RUN go build -o server main.go

# Stage 2: Tiny Distroless runtime (~20MB, no shell for hackers!)
FROM gcr.io/distroless/static-debian12
COPY --from=builder /src/server /server
CMD ["/server"]
```
