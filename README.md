# lab2
Below is a **clean, exact, step-by-step guide to run Program-2 (Multi-Stage Dockerfile)** exactly matching your lab manual.
❌ **No optional steps**
❌ **No removal/cleanup commands**
✅ **Exam-ready format**

---

# ✅ Program-2

## Develop a Multi-Stage Dockerfile for Container Orchestration

---

## 🔹 Step 0: Prerequisite

Make sure Docker and Node.js are installed.

Check:

```bash
docker --version
node --version
npm --version
```

---

## 📁 Step 1: Create Project Directory

```bash
mkdir Program-2
cd Program-2
```

---

## 📄 Step 2: Create `Dockerfile`

```bash
nano Dockerfile
```

**Paste EXACT content:**

```dockerfile
### Start the Multi-Stage Dockerfile - 1 & 2
### (Build & Production Stage)

# Stage 1: Build Stage
FROM node:20-alpine AS builder

# Set working directory
WORKDIR /app

# Copy package files and install dependencies
COPY package.json package-lock.json ./
RUN npm install

# Copy application source code
COPY . .

# Build the application
RUN npm run build

# Stage 2: Production Stage
FROM node:20-alpine

# Set working directory
WORKDIR /app

# Copy only necessary files from build stage
COPY --from=builder /app/package.json ./
COPY --from=builder /app/package-lock.json ./
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules

# Expose the application port
EXPOSE 3000

# Start the application
CMD ["node", "dist/index.js"]
```

Save → **CTRL + X → Y → Enter**

---

## 📂 Step 3: Create `src` Folder and `index.js`

```bash
mkdir src
nano src/index.js
```

**Paste:**

```javascript
const express = require('express');
const app = express();
const PORT = 3000;

app.get('/', (req, res) => {
  res.send('Hello from multi-stage Docker!');
});

app.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});
```

Save and exit.

---

## 📦 Step 4: Create `package.json`

```bash
nano package.json
```

**Paste EXACT content:**

```json
{
  "name": "program-2",
  "version": "1.0.0",
  "description": "A Node.js app with multi-stage Dockerfile",
  "main": "dist/index.js",
  "scripts": {
    "start": "node dist/index.js",
    "build": "mkdir -p dist && cp -r src/* dist/"
  },
  "author": "Deepika K",
  "license": "MIT",
  "dependencies": {
    "express": "^4.18.2"
  }
}
```

Save and exit.

---

## 📄 Step 5: Generate `package-lock.json`

Run:

```bash
npm init -y
```

(This creates `package-lock.json` as mentioned in the manual)

---

## 📥 Step 6: Install Node Modules

```bash
npm install
```

✔️ `node_modules` folder will be created.

---

## 🏗️ Step 7: Build Docker Image

```bash
docker build -t program-2 .
```

Verify:

```bash
docker images
```

---

## ▶️ Step 8: Run Docker Container

```bash
docker run -it -p 3000:3000 program-2
```

---

## 🌐 Step 9: Test in Browser

Open browser and visit:

```
http://localhost:3000
```

✅ Output:

```
Hello from multi-stage Docker!
```

---

## 📁 Final Project Structure

```
Program-2/
│
├── Dockerfile
├── package.json
├── package-lock.json
├── node_modules/
└── src/
    └── index.js
```

---

If you want next:

* **Viva questions & answers**
* **5/10-mark exam explanation**
* **Multi-stage Dockerfile advantages**
* **Flowchart**

Just say 👍
