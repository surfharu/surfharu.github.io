---
title: "Docker Errors You Will Hit in 2026 (and How to Fix Each One)"
date: 2026-12-19 00:15:00 +0900
categories: [docker]
tags: [docker, devops, troubleshooting]
---

Docker errors look scary, but the same handful show up again and again. Here are the ones that waste the most time, with the fix that actually works.

## "port is already allocated"

Something else is using the host port. Find it and either stop it or pick another port:

```bash
# who is using port 8080?
lsof -i :8080        # macOS / Linux
netstat -ano | findstr :8080   # Windows
```

Or just remap: `-p 8081:80` instead of `-p 8080:80`.

## "no space left on device"

Docker quietly eats disk with old images and build cache:

```bash
docker system df        # see what is using space
docker system prune -a  # remove unused images, containers, cache
```

Careful: `prune -a` also removes images you might want to keep. Check `docker images` first.

## Container exits immediately with code 0 or 1

Your main process finished or crashed. Check the logs before anything else:

```bash
docker ps -a
docker logs <container>
```

The usual causes: the app binds to `127.0.0.1` instead of `0.0.0.0` inside the container, a missing environment variable, or the start command runs a shell script with Windows line endings (`\r`). For the last one, run `dos2unix entrypoint.sh` or set `git config core.autocrlf false`.

## "Cannot connect to the Docker daemon"

The daemon is not running. On macOS/Windows, start Docker Desktop. On Linux:

```bash
sudo systemctl start docker
sudo usermod -aG docker $USER   # then log out and back in
```

## Build is slow every time

Order your Dockerfile from least-changing to most-changing, and copy dependency files before source code:

```dockerfile
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build
```

That way the expensive install layer is cached unless dependencies actually change. Add a `.dockerignore` with `node_modules`, `.git` and build output to shrink the build context.

## "exec format error"

You built an image for the wrong CPU architecture — common when building on Apple Silicon for an x86 server. Build for the target platform:

```bash
docker buildx build --platform linux/amd64 -t myapp .
```

## Quick checklist

- Read `docker logs` first, always
- Bind to `0.0.0.0`, not `localhost`, inside containers
- Pin image tags (`node:22-alpine`, not `node:latest`) so builds stay reproducible
- Run `docker system prune` before your disk fills up, not after
