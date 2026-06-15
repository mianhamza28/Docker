# 🐳 Docker Topics — 3-Tier App Project Guide
### Real Project mein Kab, Kahan, Kyon Use Hoga?

---

## 🏗️ Project Overview: E-Commerce 3-Tier App

```
┌─────────────────────────────────────────────────────┐
│                  TIER 1 — Frontend                  │
│              React App (Port 3000)                  │
├─────────────────────────────────────────────────────┤
│                  TIER 2 — Backend                   │
│              Node.js API (Port 5000)                │
├─────────────────────────────────────────────────────┤
│                  TIER 3 — Database                  │
│              PostgreSQL (Port 5432)                 │
└─────────────────────────────────────────────────────┘
```

> **Scenario:** Aap ek online store bana rahe ho. Frontend React mein, Backend Node.js mein, aur Database PostgreSQL mein hai. Yeh guide batati hai ke in 3 tiers ko Docker ke saath kab kaise manage karoge.

---

## 📅 Phase 1 — Project Setup (Day 1)

### Topic 2: `docker run` — Containers Start Karna

**Kab use hoga?**
Jab aap pehli baar teenon services start karte ho.

```bash
# Database start karo (Tier 3)
docker run -d \
  --name postgres-db \
  -e POSTGRES_PASSWORD=secret \
  -e POSTGRES_DB=ecommerce \
  -p 5432:5432 \
  postgres:15

# Backend start karo (Tier 2)
docker run -d \
  --name node-api \
  -e DB_HOST=postgres-db \
  -p 5000:5000 \
  my-node-app

# Frontend start karo (Tier 1)
docker run -d \
  --name react-app \
  -p 3000:3000 \
  my-react-app
```

**Real Situation:**
> "Project mein naya developer aaya, usay poora environment setup karna tha. Sirf teen `docker run` commands aur sab kuch ready!"

---

### Topic 3: `docker ps` — Check Karo Sab Chal Raha Hai

**Kab use hoga?**
`docker run` ke baad verify karo ke teenon containers running hain.

```bash
docker ps

# Expected output:
# CONTAINER ID   IMAGE          STATUS         PORTS
# abc123         my-react-app   Up 2 minutes   0.0.0.0:3000->3000/tcp
# def456         my-node-app    Up 2 minutes   0.0.0.0:5000->5000/tcp
# ghi789         postgres:15    Up 2 minutes   0.0.0.0:5432->5432/tcp
```

**Real Situation:**
> "Team lead ne pucha — 'Sab containers chal rahe hain?' — `docker ps` se ek second mein pata chal gaya."

---

## 📅 Phase 2 — Development & Debugging (Day 2-3)

### Topic 4: `docker exec` — Container ke Andar Jaana

**Kab use hoga?**
Jab database mein manually tables check karni hon, ya backend container mein koi file dekhni ho.

```bash
# PostgreSQL container mein jaao aur database check karo
docker exec -it postgres-db psql -U postgres -d ecommerce

# Andar jaake:
# \dt          -- tables dekho
# SELECT * FROM products;  -- data check karo
# \q           -- bahar niklo

# Node.js container mein jaao
docker exec -it node-api bash
# Andar jaake:
# ls /app/node_modules  -- dependencies check karo
# cat .env              -- environment variables dekho
```

**Real Situation:**
> "API se products nahi aa rahe the. `docker exec` se database container mein gaya, toh pata chala `products` table hi exist nahi karta tha!"

---

### Topic 9: `docker logs` — Errors Dekhna

**Kab use hoga?**
Jab koi tier kaam nahi kar raha aur aapko error dhundhni ho.

```bash
# Backend ki logs dekho
docker logs node-api

# Live logs dekho (real-time)
docker logs -f node-api

# Sirf last 50 lines
docker logs --tail 50 node-api

# Example output:
# Error: connect ECONNREFUSED 127.0.0.1:5432
# ← Matlab backend database se connect nahi ho pa raha!
```

**Real Situation:**
> "Frontend se order submit ho raha tha but kuch nahi ho raha. `docker logs node-api` chalaya toh pata chala ke DB connection refuse ho raha tha — environment variable galat thi!"

---

### Topic 5: `docker inspect` — Deep Detail Nikalna

**Kab use hoga?**
Jab networking issue ho — containers ek doosre se baat nahi kar pa rahe.

```bash
# Database container ki network detail dekho
docker inspect postgres-db

# Specific info nikalna (IP address)
docker inspect -f '{{range.NetworkSettings.Networks}}{{.IPAddress}}{{end}}' postgres-db

# Output: 172.17.0.2
# Yeh IP backend ke DB_HOST mein use hogi
```

**Real Situation:**
> "Backend postgres se connect nahi ho raha tha. `docker inspect` se pata chala ke postgres container ka IP `172.17.0.2` hai, magar humne `localhost` set kiya hua tha — yahan problem thi!"

---

### Topic 6: `docker cp` — Files Copy Karna

**Kab use hoga?**
Jab backend container mein koi config file update karni ho bina container restart kiye, ya container se logs/files bahar nikalni hon.

```bash
# Updated .env file container mein daalo
docker cp .env.production node-api:/app/.env

# Container se error log bahar nikalo
docker cp node-api:/app/logs/error.log ./local-error.log

# Database backup bahar nikalo
docker cp postgres-db:/var/lib/postgresql/data/backup.sql ./backup.sql
```

**Real Situation:**
> "Production mein payment gateway ki API key change hui. Server restart nahi kar sakte the. `docker cp` se nai `.env` file andar daali aur kaam ho gaya!"

---

## 📅 Phase 3 — Production Setup (Week 2)

### Topic 10: `docker restart policies` — Auto-Restart

**Kab use hoga?**
Production mein agar koi container crash kare toh automatically restart ho.

```bash
# Database ko always restart karo (production critical)
docker run -d \
  --name postgres-db \
  --restart always \
  postgres:15

# Backend — crash pe restart karo
docker run -d \
  --name node-api \
  --restart on-failure:3 \
  my-node-app

# Frontend — unless manually stop karo
docker run -d \
  --name react-app \
  --restart unless-stopped \
  my-react-app
```

**Policies Table:**

| Policy | Kab Use Karo |
|--------|-------------|
| `no` | Development mein (default) |
| `always` | Database jaise critical services |
| `on-failure` | Backend — crash pe restart |
| `unless-stopped` | Frontend — manual stop allow karo |

**Real Situation:**
> "Raat 2 baje server pe memory issue hua, node-api crash ho gaya. `--restart on-failure` ki wajah se 10 second mein automatic restart ho gaya, kisi ko pata bhi nahi chala!"

---

### Topic 8: `docker resource management` — CPU/Memory Limits

**Kab use hoga?**
Jab ek container doosre ki resources kha jaye.

```bash
# Database ko zyada memory do
docker run -d \
  --name postgres-db \
  --memory="1g" \
  --cpus="1.0" \
  postgres:15

# Backend medium resources
docker run -d \
  --name node-api \
  --memory="512m" \
  --cpus="0.5" \
  my-node-app

# Frontend kam resources
docker run -d \
  --name react-app \
  --memory="256m" \
  --cpus="0.25" \
  my-react-app
```

**Real Situation:**
> "Database queries slow thi, pata chala ke react-app ne poori server memory le li thi! Resource limits lagaye aur database fast ho gaya."

---

## 📅 Phase 4 — Data Management (Week 2-3)

### Topic 11: Volumes & Data Loss Concept

**Kab use hoga?**
Jab aapko samajhna ho ke container delete hone pe data kya hoga.

```
Container delete = Container ka data delete ✗
Volume data     = Safe rehta hai          ✓
```

**Real Situation:**
> "Ek developer ne `docker rm postgres-db` kiya aur poora database delete ho gaya! Volume use nahi ki thi. Yeh concept pehle samajhna zaroori hai."

---

### Topic 12: Docker Volumes — Named, Bind Mount, Anonymous, tmpfs

**Kab use hoga?**

```bash
# Named Volume — Database data (permanent storage)
docker run -d \
  --name postgres-db \
  -v ecommerce-data:/var/lib/postgresql/data \
  postgres:15

# Bind Mount — Development mein live code changes
docker run -d \
  --name node-api \
  -v $(pwd)/src:/app/src \
  my-node-app
# Ab local code change karo — container mein instantly reflect hoga!

# Anonymous Volume — Temporary node_modules
docker run -d \
  --name node-api \
  -v /app/node_modules \
  my-node-app

# tmpfs — Sensitive data (RAM mein, disk pe nahi)
docker run -d \
  --name node-api \
  --tmpfs /app/sessions \
  my-node-app
```

**Volume Selection Guide:**

| Volume Type | 3-Tier App mein Use |
|------------|---------------------|
| Named | PostgreSQL data |
| Bind Mount | Development mein React/Node source code |
| Anonymous | node_modules, build cache |
| tmpfs | User sessions, JWT tokens |

---

### Topic 13: Volume Export & Import — Backup

**Kab use hoga?**
Production database ka backup lena, ya ek server se doosre pe migrate karna.

```bash
# Database volume ka backup lena
docker run --rm \
  -v ecommerce-data:/data \
  -v $(pwd):/backup \
  alpine tar czf /backup/db-backup-2024.tar.gz /data

# Backup doosre server pe restore karna
docker run --rm \
  -v ecommerce-data:/data \
  -v $(pwd):/backup \
  alpine tar xzf /backup/db-backup-2024.tar.gz -C /

# Real situation: Weekly cron job se automatic backup
```

**Real Situation:**
> "Server migrate karna tha. Volume export kiya, naye server pe copy kiya, volume import kiya — 5 minute mein poora database transfer!"

---

## 📅 Phase 5 — Image Management (Week 3)

### Topic 7: Import, Load, Export, Save & Commit

**Kab use hoga?**

```bash
# Save — Image ko file mein save karo (share karne ke liye)
docker save my-node-app:v1.0 -o node-app-v1.tar
# Use case: Internet nahi — pen drive pe image bhejo

# Load — Saved image load karo
docker load -i node-app-v1.tar
# Use case: Air-gapped server pe deploy karna

# Export — Running container ko tar mein export karo
docker export node-api > node-api-snapshot.tar
# Use case: Debugging — exact state capture karo

# Import — Exported tar se image banao
docker import node-api-snapshot.tar my-node-debug:latest

# Commit — Running container se nai image banao
docker exec node-api npm install extra-package
docker commit node-api my-node-app:v1.1
# Use case: Dockerfile ke bina quick image update
```

**3-Tier App mein Real Use:**

| Command | Scenario |
|---------|----------|
| `save` + `load` | Internet-free office mein deploy karna |
| `export` + `import` | Bug reproduce karne ke liye exact container state capture |
| `commit` | Topic 16 — Dockerfile ke bina debugging |

---

### Topic 14: Image Tags & Variants

**Kab use hoga?**
Jab multiple environments hon — dev, staging, production.

```bash
# Different tags — different environments
docker build -t my-node-app:dev .
docker build -t my-node-app:staging .
docker build -t my-node-app:v1.0 .
docker build -t my-node-app:latest .

# Official image variants
docker run postgres:15          # Full version
docker run postgres:15-alpine   # Chhota (80% kam size)
docker run node:20-slim         # Medium size
docker run node:20-alpine       # Sab se chhota

# 3-Tier app ke liye recommended:
# Frontend: node:20-alpine (build environment)
# Backend:  node:20-slim (runtime)
# Database: postgres:15-alpine
```

**Real Situation:**
> "Staging pe v1.2 test karna tha magar production v1.1 pe chal rahi thi. Tags ki wajah se dono parallel chal sake!"

---

### Topic 15 & 16: Customize Images & Debug Without Dockerfile

**Kab use hoga?**
Jab production issue ko jaldi fix karna ho bina proper Dockerfile ke.

```bash
# Backend mein koi npm package install karo aur test karo
docker run -it --name debug-api my-node-app bash

# Andar:
npm install debug-package
node test-script.js
# Kaam kiya? Ab Dockerfile mein add karo

# Ya phir — broken container ko debug karo
docker run -it --entrypoint bash my-node-app
# Normal startup bypass karo — seedha shell mein jao
# Dekho kya missing hai

# Kaam karne wale container se nai image banao
docker commit debug-api my-node-app:hotfix
docker run -d --name node-api my-node-app:hotfix
```

**Real Situation:**
> "Production pe `TypeError: Cannot read property` aa raha tha. Dockerfile update karne ka time nahi tha. Container mein gaye, fix kiya, `commit` se nai image banayi, deploy kiya — 10 minute mein live!"

---

## 🗓️ Complete Timeline Summary

```
Week 1 (Day 1-2):  docker run → docker ps → docker exec
                   [ Containers start karo aur manage karo ]

Week 1 (Day 3-5):  docker logs → docker inspect → docker cp
                   [ Debug karo aur files manage karo ]

Week 2 (Day 6-10): restart policies → resource management
                   [ Production-ready banao ]

Week 2 (Day 8-12): data loss concept → volumes → volume export
                   [ Data safe rakho aur backup lo ]

Week 3 (Day 13+):  save/load/export → image tags → customize
                   [ Advanced image management ]
```

---

## ⚡ Quick Reference — Problem → Solution

| Problem | Topic | Command |
|---------|-------|---------|
| Container start nahi ho raha | 2 | `docker run --name ...` |
| Sab containers dekhne hain | 3 | `docker ps -a` |
| Database mein manually jaana | 4 | `docker exec -it db bash` |
| Error dhundni hai | 9 | `docker logs -f api` |
| Network issue debug karna | 5 | `docker inspect container` |
| Config file update karni hai | 6 | `docker cp file container:/path` |
| Production mein auto-restart | 10 | `--restart always` |
| Memory limit lagani hai | 8 | `--memory="512m"` |
| Data lose na ho | 11, 12 | `-v volume-name:/path` |
| Database backup lena | 13 | Volume export |
| Internet-free deploy | 7 | `docker save` + `docker load` |
| Multiple environments | 14 | Image tags |
| Quick production fix | 15, 16 | `docker exec` + `docker commit` |

---

*Guide prepared for: 3-Tier E-Commerce App with React + Node.js + PostgreSQL*
