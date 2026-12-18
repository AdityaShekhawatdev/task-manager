# Task Manager Docker

A simple task management system built using the MERN stack (MongoDB, Express, React, Node.js), being progressively set up with full DevOps practices without modifying the original application source code.

## Features

- **Create, Read, Update, and Delete (CRUD) tasks:** Manage your tasks easily with a user-friendly interface.
- **Priority levels:** Assign priority levels to tasks.
- **Step-by-step DevOps workflow:** Containerized first, with CI/CD and further DevOps stages added as each milestone is completed.

---

## App Architecture & Tech Stack

### Tech Stack

- **Frontend:** React (`client/`)
- **Backend:** Node.js, Express (`app/`)
- **Database:** MongoDB
- **Reverse Proxy / Web Server:** Nginx
- **Containerization:** Docker & Docker Compose

### Architecture Flow

```text
Browser (http://localhost:8080)
   │
   ├── Static UI & /api/* requests ──▶ Nginx (Frontend Container)
   │                                         │
   │                                         ▼ (app_net bridge network)
   │                                  Backend API (:5000)
   │                                         │
   │                                         ▼ (MONGO_URI + authSource=admin)
   │                                  MongoDB (:27017, mongo_data volume)
```

---

## DevOps Implementation (Step-by-Step)

### 1. Dockerization & Containerization 

The application was containerized using Docker and Docker Compose while keeping the original application source code unchanged:

- **Multi-Stage Frontend Build & Nginx (`taskflow-frontend`):** Built into production static files and served via Nginx on port `8080`, with reverse proxy routing to forward `/api/` requests (and handle `/undefined/api/` paths) to `http://backend:5000`.
- **Backend Service (`taskflow-backend`):** Runs the Node.js/Express server on port `5000` inside the custom `app_net` bridge network, connected to MongoDB using `MONGO_URI` with authentication (`authSource=admin`).
- **MongoDB Persistence & Healthcheck (`mongo`):** Configured with root credentials, a named Docker volume (`mongo_data`), and a healthcheck (`service_healthy`) so the backend waits until MongoDB is ready.
- **Dependency Compatibility Fix (`mongoose@7.6.3`):** Because the backend code uses `Task.findByIdAndRemove()` (removed in Mongoose `8.x`), `mongoose@7.6.3` is installed during the backend image build in `Dockerfile` without modifying source files.

#### Run Containerized Setup

```bash
docker compose up -d --build
```

Check running services and logs:

```bash
docker compose ps
docker compose logs -f backend
```

Stop containers:

```bash
docker compose down
```

---

### 2. Continuous Integration (CI) 

Automated image building and registry publishing configured with **GitHub Actions** (`.github/workflows/ci.yml`) on pushes to `master`:

- **Checkout & Registry Auth:** Checks out the repository and authenticates to Docker Hub using `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN` secrets.
- **Dual Tagging for Rollback Safety:** Builds `./app` and `./client` images and pushes both `:latest` and `:${{ github.sha }}` tags to Docker Hub (`taskflow-backend` and `taskflow-frontend`).

---

## Troubleshooting

- **Delete returns `500 Internal Server Error`:** Verify `mongoose@7.6.3` is installed inside the backend container so `findByIdAndRemove` works.
- **API calls fail (`405` or `502`):** Check Nginx `/api/` proxy rules and confirm `backend` is running on `app_net`.
- **MongoDB connection issues:** Verify `MONGO_INITDB_ROOT_USERNAME`, `MONGO_INITDB_ROOT_PASSWORD`, `?authSource=admin` in `MONGO_URI`, and `mongo` container health status.