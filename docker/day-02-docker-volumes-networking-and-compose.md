# Docker — Day 02 Interview Q&A (Volumes, Networking, Docker Compose & Docker Init)

**Topic:** Persistent Storage (Volumes vs Bind Mounts), Docker Networking (Bridge, Host, Overlay), Docker Compose, and `docker init`

---

### Q1: What happens to data inside a container when the container is deleted, and how do you persist it?
**Answer:**
Containers are **ephemeral**—when a container is removed (`docker rm`), its writable layer is deleted and all data written inside it is lost. To persist data (like database files or logs), you attach a **Docker Volume** or a **Bind Mount**.

**Real-World Analogy:**
A container without a volume is like writing your notes on a whiteboard in a hotel conference room—the moment you check out, the cleaning crew wipes it clean. A **Volume** is your external USB drive that you unplug and keep safe.

**Ubuntu / Docker Example:**
```bash
# Create a persistent volume and attach it to Postgres
docker volume create pgdata
docker run -d --name mydb -v pgdata:/var/lib/postgresql/data postgres:16
```

---

### Q2: What is the difference between a Docker Volume and a Bind Mount?
**Answer:**
- **Docker Volume:** Managed completely by Docker inside `/var/lib/docker/volumes/` on Ubuntu. Safer, portable, works cleanly across OSes, and recommended for **production databases**.
- **Bind Mount:** Maps a **specific host folder** (e.g., `/home/ubuntu/myapp`) directly into the container. Ideal for **local development** (live code reload).

**Real-World Analogy:**
A **Docker Volume** is a bank safety deposit box—Docker manages where it lives and keeps it safe. A **Bind Mount** is leaving a folder on your own kitchen table so both you (host) and your roommate (container) can edit the exact same files in real time.

**Ubuntu / Docker Example:**
```bash
# Bind Mount (local dev: edits on Ubuntu immediately reflect inside container)
docker run -d -p 8080:80 -v /home/ubuntu/html:/usr/share/nginx/html nginx

# Volume (production: Docker manages storage)
docker run -d -v app_logs:/var/log/nginx nginx
```

---

### Q3: Explain Docker Networking: Default Bridge vs. Custom Bridge vs. Host vs. Overlay.
**Answer:**
- **Default `bridge`:** Containers get private IPs (`172.17.0.x`) and can talk by IP, **but NOT by container name**.
- **Custom `bridge`:** Gives **built-in DNS resolution**, so containers can talk using service/container names (e.g., `ping db`) and stays isolated from other networks.
- **`host` network:** Removes network isolation—the container shares the Ubuntu host's IP and ports directly (maximum performance, no port mapping `-p` needed).
- **`overlay` network:** Connects containers running across **multiple different Docker host servers** (used in Docker Swarm).

**Real-World Analogy:**
- **Default Bridge:** An office where everyone only knows each other's cubicle extension numbers (if someone moves desks, calls break).
- **Custom Bridge:** An office with an internal phonebook (DNS)—you just dial `"db"` or `"redis"` by name.
- **Host:** Knocking down the cubicle walls and sitting right at the main front desk.
- **Overlay:** A private VPN tunnel connecting offices in Bangalore, Mumbai, and London.

**Ubuntu / Docker Example:**
```bash
# Create a custom bridge network so 'app' can reach 'db' by name
docker network create my-app-net
docker run -d --name db --network my-app-net postgres:16
docker run -d --name app --network my-app-net my-backend-image
```

---

### Q4: What is Docker Compose, and when do you use it?
**Answer:**
Docker Compose is a tool for defining and running **multi-container applications** (e.g., Frontend + Backend + Database + Redis) using a single declarative `compose.yaml` file and one command (`docker compose up -d`).

**Real-World Analogy:**
Running 5 separate `docker run` commands with long flags every morning is like assembling an orchestra by calling each musician individually. `compose.yaml` is the **sheet music**, and `docker compose up` is the conductor waving the baton so everyone starts together in harmony.

**Ubuntu / Docker Example:**
```bash
# Start all services, networks, and volumes defined in compose.yaml
docker compose up -d

# Check status and follow live logs
docker compose ps
docker compose logs -f

# Tear down containers and networks cleanly (volumes stay unless -v is added)
docker compose down
```

---

### Q5: What does `docker init` do?
**Answer:**
`docker init` is an interactive CLI wizard that inspects your project directory (Python, Node.js, Go, Rust, etc.) and automatically generates production-ready `Dockerfile`, `compose.yaml`, `.dockerignore`, and `README.Docker.md` files.

**Real-World Analogy:**
Instead of staring at a blank `Dockerfile` trying to remember best practices, `docker init` is like a senior DevOps engineer sitting next to you and scaffolding a clean, secure starter template in 10 seconds.

**Ubuntu / Docker Example:**
```bash
cd ~/my-python-app
docker init
# Answer prompts (language, port, start command) -> generates Dockerfile + compose.yaml!
docker compose up --build
```
