# 🐳 Dockerfile — Frontend & Backend Complete Guide

---

## 📁 Project Structure

```
ecommerce/
├── frontend/
│   ├── Dockerfile          ← React Dockerfile
│   ├── .dockerignore
│   ├── .env
│   ├── package.json
│   └── src/
│       └── App.js
│
├── backend/
│   ├── Dockerfile          ← Node.js Dockerfile
│   ├── .dockerignore
│   ├── .env
│   ├── package.json
│   └── server.js
```

---

## 🌐 Frontend Dockerfile — Line by Line Explanation

```dockerfile
# ============================================
# STAGE 1 — BUILD STAGE
# React code ko compile karo
# ============================================
FROM node:20-alpine AS builder
```
> `FROM` — Konsa base image use karna hai.
> `node:20-alpine` — Node.js version 20, alpine matlab chhota size (50MB vs 900MB).
> `AS builder` — Is stage ka naam diya taake Stage 2 mein use kar sakein.

---

```dockerfile
WORKDIR /app
```
> Container ke andar `/app` folder mein kaam karo.
> Agar folder nahi hai toh khud bana dega.

---

```dockerfile
COPY package.json package-lock.json ./
```
> Sirf package files pehle copy karo.
> **Kyun?** Docker caching — agar code change hua magar packages nahi
> toh `npm install` dobara nahi chalega. Build fast hoga.

---

```dockerfile
RUN npm install
```
> Saari dependencies install karo.

---

```dockerfile
COPY . .
```
> Ab baaki sara code copy karo.
> `.dockerignore` mein jo likha hai woh skip hoga (node_modules etc.)

---

```dockerfile
ARG REACT_APP_API_URL
ENV REACT_APP_API_URL=$REACT_APP_API_URL
```
> `ARG` — Build time pe bahar se value aayegi.
> `ENV` — Woh value environment variable bane.
> React build mein inject ho jaayegi.

---

```dockerfile
RUN npm run build
```
> React ka production build banao.
> `/app/build` folder mein HTML/CSS/JS files ban jaayengi.

---

```dockerfile
# ============================================
# STAGE 2 — PRODUCTION STAGE
# ============================================
FROM nginx:alpine
```
> Bilkul naya clean image — nginx.
> Node.js ki zaroorat nahi ab — sirf files serve karni hain.
> **Faida:** Final image bahut chhoti hogi (node 900MB → nginx 25MB)

---

```dockerfile
COPY --from=builder /app/build /usr/share/nginx/html
```
> Stage 1 (builder) se sirf build folder copy karo nginx mein.
> Source code, node_modules — kuch nahi aayega.

---

```dockerfile
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```
> Port 80 open karo aur nginx start karo.

---

## ⚙️ Backend Dockerfile — Line by Line Explanation

```dockerfile
FROM node:20-alpine AS dependencies
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm install --production
```
> `--production` — Sirf production packages.
> `nodemon`, `jest` jaise dev tools install nahi honge.
> Image chhoti rahegi.

---

```dockerfile
FROM node:20-alpine
```
> Naya clean stage — production ke liye.

---

```dockerfile
RUN addgroup -S appgroup && adduser -S appuser -G appgroup
```
> **Security!** Root user se mat chalao.
> Agar koi hacker container mein ghus gaya toh
> sirf `appuser` ke permissions milenge, root nahi.

---

```dockerfile
COPY --from=dependencies /app/node_modules ./node_modules
COPY . .
```
> Pehle packages copy karo, phir apna code.

---

```dockerfile
RUN chown -R appuser:appgroup /app
USER appuser
```
> Saari files ka owner `appuser` banao.
> Ab usi user se app chalao.

---

```dockerfile
EXPOSE 5000
CMD ["node", "server.js"]
```
> Port 5000 open karo aur server start karo.

---

## 🚀 Build & Run Commands

### Frontend Build & Run:

```bash
# Image build karo
docker build \
  --build-arg REACT_APP_API_URL=http://localhost:5000 \
  -t my-react-app:v1.0 \
  ./frontend

# Container chalao
docker run -d \
  --name react-app \
  --restart unless-stopped \
  -p 3000:80 \
  my-react-app:v1.0
```

> `-p 3000:80` matlab:
> Aapka browser → localhost:3000 → container ka port 80

---

### Backend Build & Run:

```bash
# Image build karo
docker build \
  -t my-node-app:v1.0 \
  ./backend

# Container chalao (.env file ke saath)
docker run -d \
  --name node-api \
  --env-file ./backend/.env \
  --restart on-failure:3 \
  -p 5000:5000 \
  my-node-app:v1.0
```

---

### Verify karo — dono chal rahe hain?

```bash
docker ps

# Output aana chahiye:
# react-app    my-react-app:v1.0   Up 2 min   0.0.0.0:3000->80/tcp
# node-api     my-node-app:v1.0    Up 2 min   0.0.0.0:5000->5000/tcp
```

---

## 🔄 Developer ne Code Change Kiya — Update Flow

### Frontend code change hua:

```bash
# 1. Latest code lo
git pull origin main

# 2. Purana container hatao
docker stop react-app && docker rm react-app

# 3. Purani image hatao
docker rmi my-react-app:v1.0

# 4. Naya image build karo
docker build \
  --build-arg REACT_APP_API_URL=http://localhost:5000 \
  -t my-react-app:v2.0 \
  ./frontend

# 5. Naya container chalao
docker run -d \
  --name react-app \
  --restart unless-stopped \
  -p 3000:80 \
  my-react-app:v2.0
```

---

### Backend code change hua:

```bash
# 1. Latest code lo
git pull origin main

# 2. Purana container hatao
docker stop node-api && docker rm node-api

# 3. Naya image build karo
docker build -t my-node-app:v2.0 ./backend

# 4. Naya container chalao
docker run -d \
  --name node-api \
  --env-file ./backend/.env \
  --restart on-failure:3 \
  -p 5000:5000 \
  my-node-app:v2.0
```

---

### Sirf `.env` change hua (backend):

```bash
# Rebuild ki zaroorat nahi!
docker cp ./backend/.env node-api:/app/.env
docker restart node-api
# ✅ 30 second mein done
```

---

## ⚡ Caching Trick — Build Fast Karo

**Galat order (slow):**
```dockerfile
COPY . .              # Pehle sara code
RUN npm install       # Har code change pe install chalega!
```

**Sahi order (fast):**
```dockerfile
COPY package.json ./  # Pehle sirf packages
RUN npm install       # Sirf tab chale jab package.json change ho
COPY . .              # Phir baaki code
```

> Agar sirf `App.js` change ki — `npm install` skip hoga.
> Build 3 minute → 20 second!

---

## 📊 Image Size Comparison

| Approach | Frontend Size | Backend Size |
|----------|--------------|--------------|
| Bina multi-stage | ~900MB | ~600MB |
| Multi-stage (hamara) | ~25MB | ~150MB |
| Farq | **36x chhota!** | **4x chhota!** |

---

## ❌ Common Mistakes

| Galti | Sahi Tarika |
|-------|-------------|
| `.env` file COPY karna | `--env-file` flag use karo |
| `node_modules` copy karna | `.dockerignore` mein add karo |
| `root` user se chalana | Alag user banao |
| Single stage use karna | Multi-stage use karo |
| `npm install` pehle code copy karna | Package.json pehle copy karo |

---

*Project: 3-Tier E-Commerce App — React + Node.js + PostgreSQL*
