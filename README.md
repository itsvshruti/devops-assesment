# README – Phase 1 & Phase 2 (Local Server Deployment)
This document explains **Phase 1 (Containerization)** and **Phase 2 (Local Deployment / CI-CD for Local Server)** step by step. It is written in **README / DEVOPS.md style** so that any teammate or evaluator can run the project locally without confusion.

---

## 📌 Project Overview

**Application Type:** Full-Stack Application

* **Backend:** Django (REST API)
* **Frontend:** React (Vite + TypeScript)
* **Deployment Target:** Local machine (Docker & Docker Compose)

---

## 🧩 Phase 1: Containerization (Local Server)

### 🎯 Objective

Containerize frontend and backend using Docker best practices:

* Multi-stage builds
* Non-root user
* Optimized image size
* Environment-based configuration

---

## 🔹 Prerequisites

Ensure the following are installed:

* Docker Desktop
* Docker Compose (comes with Docker Desktop)
* Git

Verify:

```bash
docker --version
docker compose version
```

---

## 🔹 Project Structure

```
project-root/
│
├── backend/
│   ├── Dockerfile
│   ├── requirements.txt
│   └── manage.py
│
├── frontend/
│   ├── Dockerfile
│   ├── package.json
│   └── src/
│
├── docker-compose.yml
└── README.md / DEVOPS.md
```

---

## 🔹 Backend Dockerization (Django)

### Step 1: Backend Dockerfile (Multi-stage)

Key points:

* Python slim image
* Dependencies installed in build stage
* Non-root user in runtime stage

Backend container exposes:

```
Port: 8000
```

---

### Step 2: Environment Variables (Backend)

Configured using `docker-compose.yml`:

* `DEBUG`
* `DJANGO_ALLOWED_HOSTS`

No secrets are hardcoded.

---

## 🔹 Frontend Dockerization (React)

### Step 1: Frontend Dockerfile (Multi-stage)

Key points:

* Node image for build stage
* Nginx unprivileged image for runtime
* Runs as non-root user

Frontend container exposes:

```
Port: 8080
```

---

### Step 2: Frontend Environment Variables

Configured using `docker-compose.yml`:

* `VITE_API_URL`

This allows frontend to communicate with backend service.

---

## 🔹 Docker Compose Configuration

### Step 1: Define Services

`docker-compose.yml` runs:

* Backend service
* Frontend service

Both services:

* Run on the same Docker network
* Use service name for communication

---

### Step 2: Service Communication

Frontend talks to backend using:

```
http://backend:8000
```

Docker internal DNS resolves service names automatically.

---

### Step 3: Run Application Locally

From project root:

```bash
docker compose up --build
```

---

### Step 4: Verify Application

* Frontend: [http://localhost:8080](http://localhost:8080)
* Backend API: [http://localhost:8000](http://localhost:8000)

---

## 📌 Phase 2: Local Deployment & Automation

### 🎯 Objective

Automate build and deployment **on local machine** without cloud dependency.

---

## 🔹 Local Deployment Script (Manual CI/CD Style)

Each code change follows this flow:

1. Code pushed to repository
2. Images rebuilt
3. Containers restarted

---

### Step 1: Stop Existing Containers

```bash
docker compose down
```

---

### Step 2: Rebuild Images

```bash
docker compose build
```

---

### Step 3: Deploy Locally

```bash
docker compose up -d
```

Application is now running in **production-like local environment**.

---

## 🔹 Environment Configuration (Local Server)

All configuration is controlled via:

* `docker-compose.yml`

Benefits:

* No hardcoded values
* Easy environment switching

---

## 🔹 Security Best Practices Applied

* ✅ Non-root containers
* ✅ No secrets in code
* ✅ Minimal base images
* ✅ Isolated Docker network

---

## 🔹 Common Issues & Fixes

### Issue 1: `terraform / docker / npm command not found`

**Fix:** Ensure tools are installed and added to PATH.

---

### Issue 2: Frontend cannot reach backend

**Fix:** Use service name (`backend`) instead of `localhost` inside Docker.

---

### Issue 3: Port already in use

**Fix:** Stop conflicting services or change exposed ports.

---

