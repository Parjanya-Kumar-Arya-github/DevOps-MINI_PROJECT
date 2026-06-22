# Build 1: Containerize a Single App

This project demonstrates the basics of containerization by packaging a simple Python HTTP server into a Docker image.

## Project Structure

```text
build1/
├── app.py          # The Python application code
├── Dockerfile      # Instructions to build the container image
└── .dockerignore   # Files to exclude from the image
```

## Explanation of Files

### 1. `app.py`

- A lightweight Python web server built with `http.server`.
- Listens on environment variables `HOST` and `PORT`, making it flexible for container configuration.
- Flushes logs to `stdout`, so `docker logs` captures application output in real time.

### 2. `Dockerfile`

The container image configuration includes:

- `FROM python:3.12-slim`: uses a slim base image for smaller size.
- `WORKDIR /app`: sets the working directory inside the container.
- `COPY app.py .`: copies the application code into the image.
- `ENV`: defines default values for the host and port.
- `CMD ["python", "app.py"]`: sets the startup command.

### 3. `.dockerignore`

This file improves security and performance by excluding files that should not be copied into the image, such as:

- `.git`
- `.env`
- cache directories

## How to Run

### Build the image

```bash
docker build -t csot-build1 .
```

### Run the container

```bash
docker run -d --name build1 -p 8000:8000 csot-build1
```

### Verify the application

```bash
curl http://localhost:8000/
```

You should receive a JSON response like:

```json
{"ok": true, ...}
```

### Cleanup

```bash
docker stop build1 && docker rm build1
```

## Learning Notes

- **Why `HOST=0.0.0.0`?**
  - Inside a container, `localhost` refers to the container itself, not the host.
  - Binding to `0.0.0.0` allows the application to accept traffic on all network interfaces.

- **Layer caching**
  - Copy only the files you need and keep Dockerfile instructions efficient to speed up rebuilds and reduce image size.
