# Build 1: Single App Containerization

## Overview
A simple demonstration of containerizing a Python-based HTTP server using a `Dockerfile`.

## Setup & Running
1. Build the image:
   ```bash
   docker build -t csot-build1 .
   ```
2. Run the container:
   ```bash
   docker run -d --name build1 -p 8000:8000 csot-build1
   ```

Access the application at `http://localhost:8000`.

## Key Features
- Slim Base Image: Uses `python:3.12-slim` to minimize image footprint.
- Isolation: `.dockerignore` is configured to exclude sensitive files like `.env` and local caches.
- Environment Control: Uses `ENV` instructions to set `HOST` and `PORT` for consistent runtime behavior.

---

# Build 2: Multi-Service Compose Stack

## Overview
A containerized stack featuring an application, a PostgreSQL database, and Redis for caching.

## Prerequisites
- Docker Engine
- Docker Compose Plugin

## Setup & Running
1. Start the stack:
   ```bash
   docker compose up -d --build
   ```

The application will be available at `http://localhost:8000`.

## Architecture
- App: Communicates with `db` and `redis` via service names defined in `compose.yaml`.
- Database: Uses a named volume `pgdata` to ensure persistence across container restarts.
- Healthchecks: The app depends on the `db` service passing its healthcheck, ensuring the database is ready before the application starts.

## Verification
- Check service status:
  ```bash
  docker compose ps
  ```
- Verify persistence: Stop the stack with `docker compose down`, start it again, and confirm data remains in the database.
