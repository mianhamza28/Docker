Bilkul! Dono cheezein step by step samjhte hain.

---

## Part 1: `.env` file kaise banate hain?

### Sabse simple tarika — terminal mein:

```bash
# Sirf yeh likho
nano .env
```

Phir andar yeh likho:
```
DB_PASSWORD=secret123
API_KEY=abc456
PORT=5000
```

`Ctrl+S` save, `Ctrl+X` bahar. **Bas ho gaya.**

---

### Ya seedha command se banao:

```bash
# Ek line add karna
echo "PORT=5000" >> .env

# Multiple lines
cat > .env << EOF
DB_HOST=localhost
DB_PASSWORD=secret123
PORT=5000
JWT_SECRET=myjwtsecret
EOF
```

---

### Frontend `.env` example (React):

```bash
# frontend/.env
REACT_APP_API_URL=http://localhost:5000
REACT_APP_APP_NAME=MyStore
REACT_APP_VERSION=1.0
```

> ⚠️ React mein **sirf** `REACT_APP_` se shuru hone wali variables kaam karti hain

---

### Backend `.env` example (Node.js):

```bash
# backend/.env
PORT=5000
DB_HOST=postgres-db
DB_PORT=5432
DB_NAME=ecommerce
DB_PASSWORD=secret123
JWT_SECRET=myjwtsecret123
NODE_ENV=production
```

---

---

## Part 2: Developer ne changes kiye — Image Update karke Run karna

### Real Scenario samjho pehle:

```
Developer ne code change kiya
        ↓
Git pe push kiya
        ↓
Aap pull karo
        ↓
Naya image build karo
        ↓
Purana container hatao
        ↓
Naya container chalao
```

---

### Step by Step — Pura Flow:

#### Step 1: Developer ka updated code lo

```bash
git pull origin main
```

---

#### Step 2: Purana container band karo

```bash
# Frontend
docker stop react-app
docker rm react-app

# Backend
docker stop node-api
docker rm node-api
```

---

#### Step 3: Naya image build karo

```bash
# Backend image build
docker build -t my-node-app:v2.0 ./backend

# Frontend image build  
docker build -t my-react-app:v2.0 ./frontend
```

---

#### Step 4: Naya container chalao

```bash
# Backend — .env file ke saath
docker run -d \
  --name node-api \
  --env-file ./backend/.env \
  --restart on-failure \
  -p 5000:5000 \
  my-node-app:v2.0

# Frontend
docker run -d \
  --name react-app \
  --restart unless-stopped \
  -p 3000:3000 \
  my-react-app:v2.0
```

---

### Kaun si cheez change hui — kya karna hoga?

| Change | Frontend | Backend | Rebuild? |
|--------|----------|---------|----------|
| Sirf `.env` change | ❌ Rebuild | ✅ Sirf restart | Backend: No |
| Code change (JS/CSS) | ✅ Rebuild | ✅ Rebuild | Dono: Yes |
| Package add (`npm install`) | ✅ Rebuild | ✅ Rebuild | Dono: Yes |
| Database password change | ❌ | ✅ Sirf restart | No |

---

### Purani image ka kya karo?

```bash
# Purani images dekhna
docker images

# Purani image delete karo
docker rmi my-node-app:v1.0
docker rmi my-react-app:v1.0

# Ya sab unused images ek saath clean karo
docker image prune
```

---

### Tags ka smart use — rollback ke liye:

```bash
# Versions tag karo
docker build -t my-node-app:v1.0 .   # purana
docker build -t my-node-app:v2.0 .   # naya

# v2.0 mein bug nikla? Foran wapas jao
docker stop node-api
docker rm node-api
docker run -d --name node-api my-node-app:v1.0
# ✅ 30 second mein rollback!
```

> Yahi wajah hai ke **Topic 14 — Image Tags** important hai. Bina tags ke rollback possible nahi.

---

Koi specific part aur detail mein chahiye — jaise Dockerfile kaise likhte hain, ya `docker-compose` se yeh sab ek command mein kaise hota hai?
