# 📖 Docker — Definitions & Examples

> Roadmap: [`../Roadmap/06-Docker.md`](../Roadmap/06-Docker.md)

### 📚 Reference docs
- [Docker documentation](https://docs.docker.com/) · [Get Started guide](https://docs.docker.com/get-started/)
- [Dockerfile reference](https://docs.docker.com/reference/dockerfile/) · [Dockerfile best practices](https://docs.docker.com/develop/develop-images/dockerfile_best-practices/)
- [Docker CLI reference](https://docs.docker.com/reference/cli/docker/) · [Compose](https://docs.docker.com/compose/)
- [Amazon ECR docs](https://docs.aws.amazon.com/ecr/) · [Docker Hub](https://hub.docker.com/)
- [Multi-stage builds](https://docs.docker.com/build/building/multi-stage/) · [Trivy (image scan)](https://trivy.dev/) · [distroless images](https://github.com/GoogleContainerTools/distroless)

---

## Core concepts
**Container vs VM** 🔥🔥 — a container shares the **host kernel** and isolates at process level (lightweight, seconds to start). A VM runs a **full guest OS** on a hypervisor (heavy, GBs).

**Image** 🔥 — immutable, layered template. **Container** — a running instance of an image (image : container ≈ class : object).

**Layer** — each Dockerfile instruction creates a cached layer; changing one busts all layers below it (why you copy `package.json` + install **before** copying source).

**Registry** — stores images: Docker Hub, **Amazon ECR** (private).

**Dockerfile** — build recipe.
```dockerfile
FROM node:20-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
CMD ["node","server.js"]
```

**CMD vs ENTRYPOINT** 🔥 — `ENTRYPOINT` = fixed executable; `CMD` = default args (easily overridden at `docker run`). Common: `ENTRYPOINT ["python"]` + `CMD ["app.py"]`.

**COPY vs ADD** 🔥 — `COPY` just copies; `ADD` also extracts tar + fetches URLs. **Prefer COPY**.

**EXPOSE** — documents a port (doesn't publish). `-p 8080:80` actually maps host→container.

**Multi-stage build** 🔥🔥 — compile in a build stage, copy only the artifact into a slim runtime image → smaller, no build tools, fewer vulns.

**Volume vs bind mount** — volume = Docker-managed persistent storage; bind mount = host path. Containers are ephemeral — use volumes to persist data.

---

## ECR flow 🔥
```bash
aws ecr get-login-password --region us-east-1 \
  | docker login --username AWS --password-stdin <acct>.dkr.ecr.us-east-1.amazonaws.com
docker build -t app:$GIT_SHA .
docker tag app:$GIT_SHA <acct>.dkr.ecr.us-east-1.amazonaws.com/app:$GIT_SHA
docker push <acct>.dkr.ecr.us-east-1.amazonaws.com/app:$GIT_SHA
```

## Image optimization 🔥
- Multi-stage + alpine/distroless base.
- `.dockerignore` (skip node_modules, .git).
- Order layers least→most changing.
- Combine `RUN` steps, pin versions.

## Security
- Run as **non-root** `USER`. Scan images (Trivy / ECR scan). No secrets in layers (they persist in history). Minimal base image.

---

## 🎯 Likely interview Qs
- Container vs VM. Image vs container. What is a layer?
- CMD vs ENTRYPOINT. COPY vs ADD.
- What is a multi-stage build and why use it?
- How do you reduce image size?
- How do you persist data? (volumes)
- Debug a container that exits immediately. (`docker logs`, check ENTRYPOINT/CMD)
- Push an image to ECR.

---

## ✍️ Elaborated model answers

**Reduce image size**
1. Multi-stage build: compile in a `builder` stage, copy only the artifact into the final stage.
2. Small base: `alpine`, `-slim`, or `distroless` (Node: about 1GB → about 150MB).
3. A `.dockerignore` for `node_modules`, `.git`, tests and docs.
4. Combine RUN commands and clean in the same layer:
   `RUN apt-get update && apt-get install -y --no-install-recommends curl && rm -rf /var/lib/apt/lists/*`
5. Production dependencies only: `npm ci --omit=dev`, `pip install --no-cache-dir`.
Check with `docker images` and `docker history img` (or the `dive` tool).

**Persisting data**
A container's writable layer is lost when the container is removed. Use:
- **Named volume**: `docker run -v pgdata:/var/lib/postgresql/data postgres`, managed by Docker and survives removal.
- **Bind mount**: `-v $(pwd)/conf:/etc/nginx/conf.d`, good for dev and config.
- In ECS/EKS: EFS volumes or EBS-backed PVCs. For real DBs, prefer a managed service (RDS).

**Debug a container that exits immediately**
```bash
docker ps -a                       # status Exited (1) / (137) / (0)
docker logs <id>                   # app error?
docker inspect <id> --format '{{.State.ExitCode}} {{.Config.Cmd}}'
docker run -it --entrypoint sh img # poke around inside
```
Typical causes: CMD runs a command that finishes (e.g. `service nginx start` instead of `nginx -g 'daemon off;'`), a missing env var or config, a wrong ENTRYPOINT path or missing exec permission, or OOM (exit code 137).

**Push to ECR**
```bash
aws ecr create-repository --repository-name myapp
aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin 123456789012.dkr.ecr.us-east-1.amazonaws.com
docker tag myapp:1.0 123456789012.dkr.ecr.us-east-1.amazonaws.com/myapp:1.0
docker push 123456789012.dkr.ecr.us-east-1.amazonaws.com/myapp:1.0
```
Enable scan-on-push, tag immutability and a lifecycle policy (keep the last 20 images).
