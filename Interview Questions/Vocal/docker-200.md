# 🐳 Docker: 200 Interview Questions (Basics → Scenarios)

> These follow commonly reported question patterns; they are **typical questions, not verified transcripts**. 🔥 = very frequently asked.
> 🟢 1–50 Basics · 🟡 51–110 Intermediate · 🟠 111–150 Advanced · 🔴 151–200 Scenarios & problem solving.

---

## 🟢 Basics (1–50)

1. 🔥 **What is Docker?** A platform to build, ship and run applications in containers: lightweight, isolated processes packaged together with their dependencies.
2. 🔥 **Container vs VM?** Containers share the host kernel (MBs in size, start in seconds). VMs include a full guest OS on a hypervisor (GBs, start in minutes) and give stronger isolation.
3. **What problem does Docker solve?** "Works on my machine": you get the same artifact in every environment.
4. **Image vs container?** An image is a read-only layered template. A container is a running (or stopped) instance of it, with a writable layer on top.
5. **What is a Dockerfile?** A text file of instructions for building an image.
6. **What is Docker Hub?** The public registry for images.
7. **What is a registry vs a repository?** A registry is the server (Docker Hub, ECR). A repository is a collection of tags for one image name.
8. **Docker architecture?** The client (CLI) talks to the daemon (`dockerd`) over a REST API. The daemon uses containerd and runc to run containers.
9. **What is containerd?** An industry-standard container runtime that manages the container lifecycle. Kubernetes uses it directly.
10. **What is runc?** A low-level OCI runtime that creates containers using namespaces and cgroups.
11. 🔥 **Namespaces and cgroups?** Namespaces provide isolation (pid, net, mnt, uts, ipc, user). Cgroups limit resources (CPU, memory, I/O).
12. **`docker run` vs `docker start`?** `run` creates and starts a new container. `start` starts an existing stopped one.
13. **Run in the background?** `docker run -d nginx`.
14. **Publish a port?** `-p 8080:80` maps host 8080 to container 80.
15. **List containers?** `docker ps` (running) and `docker ps -a` (all).
16. **View logs?** `docker logs -f <id>`.
17. **Get a shell inside?** `docker exec -it <id> sh`.
18. **Stop vs kill?** `stop` sends SIGTERM, waits (10s by default), then SIGKILL. `kill` sends SIGKILL immediately.
19. **Remove containers/images?** `docker rm`, `docker rmi`, `docker system prune -a`.
20. **Build an image?** `docker build -t app:1.0 .`.
21. **Tag and push?** `docker tag app:1.0 repo/app:1.0` then `docker push repo/app:1.0`.
22. **Pull an image?** `docker pull nginx:1.27`.
23. **What is the `latest` tag?** Just the default tag name. It doesn't mean "newest", so avoid it in production.
24. **Common Dockerfile instructions?** FROM, RUN, COPY, ADD, WORKDIR, ENV, ARG, EXPOSE, USER, CMD, ENTRYPOINT, HEALTHCHECK, VOLUME, LABEL.
25. 🔥 **CMD vs ENTRYPOINT?** ENTRYPOINT is the fixed executable. CMD gives default arguments that the user can override. Combined: `ENTRYPOINT ["python","app.py"]` + `CMD ["--port","8080"]`.
26. **Shell vs exec form?** Exec form `["nginx","-g","daemon off;"]` runs as PID 1 and receives signals. Shell form runs through `/bin/sh -c` and signals don't reach the app.
27. 🔥 **COPY vs ADD?** COPY copies local files. ADD can also extract tar files and fetch URLs. Prefer COPY.
28. **ARG vs ENV?** ARG exists only at build time. ENV exists at runtime too (and also during the build).
29. **What does EXPOSE do?** Documents the port only. It doesn't publish it.
30. **WORKDIR?** Sets the working directory for the following instructions, creating it if needed.
31. **USER?** Sets the user that runs the following instructions and the container.
32. **What is `.dockerignore`?** Excludes files from the build context (`.git`, `node_modules`, secrets), which makes builds faster and safer.
33. **What is the build context?** The files sent to the daemon for the build (the `.` in `docker build .`).
34. **What is an image layer?** Each filesystem-changing instruction creates a cached, read-only layer.
35. **Inspect an image's layers?** `docker history img` or the `dive` tool.
36. **Inspect a container?** `docker inspect <id>` (JSON: IPs, mounts, env, state).
37. **Resource usage?** `docker stats`.
38. **Copy files to/from a container?** `docker cp`.
39. **What is a volume?** Persistent storage managed by Docker and independent of the container lifecycle.
40. **What is a bind mount?** Mounts a host path into the container.
41. **What is tmpfs mount?** In-memory storage, used for sensitive or temporary data.
42. **Docker network drivers?** bridge (default), host, none, overlay (Swarm), macvlan.
43. **What is Docker Compose?** A YAML file defining multi-container apps: `docker compose up -d`.
44. **What is Docker Swarm?** Docker's built-in orchestrator. It's mostly replaced by Kubernetes.
45. **Restart policies?** `no`, `on-failure[:N]`, `always`, `unless-stopped`.
46. **Set env variables at runtime?** `-e KEY=val` or `--env-file .env`.
47. **Check the Docker version and info?** `docker version`, `docker info`.
48. **What is a dangling image?** An untagged image layer (`<none>`).
49. **Save/load vs export/import?** `save`/`load` work on images and keep layers. `export`/`import` work on a container filesystem and flatten it.
50. **What is OCI?** The Open Container Initiative: standard image and runtime specs.

## 🟡 Intermediate (51–110)


51. 🔥 **Multi-stage builds?** Several FROM stages: build in a fat image and copy only the artifacts into a small final image.
```dockerfile
FROM golang:1.23 AS build
WORKDIR /src
COPY . .
RUN CGO_ENABLED=0 go build -o /app
FROM gcr.io/distroless/static
COPY --from=build /app /app
USER 65532
ENTRYPOINT ["/app"]
```
52. 🔥 **How does layer caching work?** Each instruction is cached. If an instruction or its input files change, that layer and every layer after it are rebuilt.
53. **Optimise the cache for Node?** `COPY package*.json ./` → `RUN npm ci` → `COPY . .`, so dependencies are reinstalled only when the manifests change.
54. **Reduce image size?** Multi-stage builds, slim/alpine/distroless bases, combined RUN commands with cleanup, `--no-install-recommends`, `.dockerignore`, production dependencies only.
55. **Alpine caveats?** It uses musl libc, so some Python wheels and glibc-dependent binaries break, and DNS behaves differently. Debian-slim is safer.
Ans: Alpine Linux is a lightweight Linux distribution that uses the musl C library and BusyBox. While it results in smaller image sizes, it can cause compatibility issues with certain software that relies on glibc or expects a more standard Linux environment. Some Python wheels and other precompiled binaries may not work correctly on Alpine, and DNS resolution may behave differently compared to other distributions. Therefore, while Alpine is popular for creating minimal Docker images, developers should be aware of these potential pitfalls and consider using Debian-slim or other base images when compatibility is a concern.
56. **What is distroless?** An image with only the app and its runtime: no shell or package manager, so a minimal attack surface.
57. **What is scratch?** An empty base image, used for static binaries.
58. 🔥 **Why run as a non-root user?** If a process escapes the container, root in the container can mean root on the host. Add `USER 10001`.
ans: Running containers as a non-root user enhances security by limiting the potential impact of a container escape. If a process running as root inside the container were to escape, it could gain root privileges on the host system, leading to severe security risks. By using a non-root user (e.g., `USER 10001`), you reduce the attack surface and mitigate the risk of privilege escalation, making it harder for an attacker to compromise the host system.
59. **What is BuildKit?** The modern builder: parallel stages, cache mounts, secret mounts, multi-platform builds. On by default.
60. **Build secrets safely?** `RUN --mount=type=secret,id=npmrc,target=/root/.npmrc npm ci`, then `docker build --secret id=npmrc,src=.npmrc .` The secret isn't stored in any layer.
61. **Cache mounts?** `RUN --mount=type=cache,target=/root/.cache/pip pip install -r req.txt` speeds up rebuilds.
62. **Multi-architecture images?** `docker buildx build --platform linux/amd64,linux/arm64 -t repo/app:1 --push .`
63. **What is a manifest list?** One tag that points to images for several architectures.
64. **HEALTHCHECK instruction?** `HEALTHCHECK CMD curl -f http://localhost:8080/health || exit 1`. The status shows in `docker ps`.
65. **PID 1 problem?** PID 1 doesn't get default signal handling and must reap zombie processes. Use `--init` or `tini`, and use the exec form.
Ans: The PID 1 problem refers to the behavior of the first process (PID 1) in a container, which does not receive default signal handling and is responsible for reaping zombie processes. In a containerized environment, if PID 1 does not properly handle signals or reap child processes, it can lead to resource leaks and unresponsive containers. To mitigate this issue, you can use the `--init` flag when running a container, which runs an init process (like `tini`) as PID 1 to handle signal forwarding and process reaping. Additionally, using the exec form of commands in the Dockerfile ensures that the application runs as PID 1, allowing it to receive signals directly and manage child processes effectively.
66. **Graceful shutdown?** The app must handle SIGTERM. `docker stop -t 30` gives it 30 seconds.
Ans: Graceful shutdown in Docker involves ensuring that the application running inside the container can handle the SIGTERM signal properly. When you stop a container using `docker stop`, Docker sends a SIGTERM signal to the main process (PID 1) of the container, allowing it to perform any necessary cleanup operations before shutting down. By default, Docker waits for 10 seconds before sending a SIGKILL signal to forcefully terminate the process. You can specify a custom timeout using the `-t` option (e.g., `docker stop -t 30`), which gives the application 30 seconds to complete its shutdown procedures. It is important for applications to implement signal handling logic to ensure they can exit gracefully and release resources appropriately.
67. **Default bridge vs user-defined bridge?** A user-defined bridge has built-in DNS (containers resolve each other by name) and better isolation.
Ans: The default bridge network in Docker is a pre-configured network that allows containers to communicate with each other using IP addresses. However, it does not provide built-in DNS resolution, meaning that containers cannot resolve each other's names by default. In contrast, a user-defined bridge network allows for better isolation and includes built-in DNS functionality, enabling containers to resolve each other by name. This makes it easier to manage container communication and improves the overall networking experience within the Docker environment.
68. **Host network mode?** The container uses the host's network stack directly: no port mapping and best performance, but no isolation.Ans: Host network mode in Docker allows a container to share the host's network stack directly, meaning that the container will use the same IP address and network interfaces as the host. This mode provides the best network performance since there is no overhead from network address translation (NAT) or port mapping. However, it also means that there is no isolation between the container and the host's network, which can pose security risks. In host network mode, containers can access all services running on the host and vice versa, so it should be used with caution, especially in multi-tenant environments or when security is a concern.
69. **How do containers talk across hosts?** Overlay networks (Swarm), or orchestrator networking (Kubernetes CNI).
70. **Port mapping internals?** iptables DNAT rules created by Docker, plus docker-proxy.
Ans:  Port mapping in Docker allows you to expose container ports to the host machine, enabling external access to services running inside containers. Internally, Docker uses iptables to create DNAT (Destination Network Address Translation) rules that redirect traffic from the specified host port to the corresponding container port. Additionally, Docker may use a process called `docker-proxy` to facilitate the forwarding of network traffic between the host and the container. This setup ensures that incoming requests to the host's mapped port are correctly routed to the appropriate container, allowing seamless communication between external clients and containerized applications.
71. **Docker DNS?** An embedded DNS server at `127.0.0.11` for user-defined networks.
72. **Volume drivers?** Local (default) or plugins for NFS, EFS and cloud storage.
73. **Named vs anonymous volumes?** Named volumes are reusable and easy to reference. Anonymous volumes get a random name and are easily orphaned.
74. **Back up a volume?** `docker run --rm -v data:/d -v $(pwd):/b alpine tar czf /b/data.tgz -C /d .`
75. **Compose: `depends_on` limitation?** It controls start order only. To wait until a dependency is ready, use `condition: service_healthy` with a healthcheck.
76. **Compose override files?** `docker-compose.override.yml` or `-f base.yml -f prod.yml`.
77. **Compose profiles?** Optional services that start only when enabled: `--profile debug`.
78. **Scale in Compose?** `docker compose up --scale worker=3`.
79. **Env var precedence in Compose?** Shell env > `.env` file > defaults in the compose file.
80. **Limit memory and CPU?** `--memory=512m --cpus=1.5`.
81. **What happens when a container exceeds its memory limit?** The OOM killer stops it, with exit code 137.
82. 🔥 **Exit codes 0, 1, 125, 126, 127, 137, 139, 143?** 0 success; 1 app error; 125 Docker daemon error; 126 command not executable; 127 command not found; 137 SIGKILL/OOM; 139 segfault; 143 SIGTERM.
83. **Log drivers?** json-file (default), local, awslogs, fluentd, syslog, journald.
84. **Prevent logs filling the disk?** `--log-opt max-size=10m --log-opt max-file=3`, or set it in `daemon.json`.
85. **What is `daemon.json`?** Daemon settings: log driver, registry mirrors, data-root, insecure registries.
86. **Change Docker's data directory?** Set `data-root` in `/etc/docker/daemon.json` and restart the daemon.
87. **Private registry login?** `docker login registry`. ECR: `aws ecr get-login-password | docker login --username AWS --password-stdin <acct>.dkr.ecr.<region>.amazonaws.com`.
88. **Image scanning tools?** Trivy, Grype, Docker Scout, Snyk, ECR scan-on-push (Inspector).
89. **Image signing?** Cosign (Sigstore) or Notation, verified at deploy time.
90. **SBOM?** A software bill of materials: `docker buildx build --sbom=true` or `syft img`.
91. **Pin images by digest?** `FROM node:20@sha256:...` gives reproducible, tamper-resistant builds.
92. **What is a read-only container?** `--read-only` plus `--tmpfs /tmp` hardens the runtime.
93. **Drop capabilities?** `--cap-drop ALL --cap-add NET_BIND_SERVICE`.
94. **What is `--privileged`?** Gives the container (almost) every host capability. Avoid it.
95. **Seccomp/AppArmor?** Kernel-level syscall and MAC profiles. Docker applies a default seccomp profile.
96. **Rootless Docker?** The daemon runs as a non-root user, which reduces host risk.
97. **Docker socket mounting risk?** Mounting `/var/run/docker.sock` gives root-equivalent control of the host.
98. **Docker-in-Docker vs socket mounting in CI?** DinD runs a nested daemon (privileged). Socket mounting shares the host daemon. Kaniko or Buildah build without a daemon at all.
99. **What is Kaniko?** Builds images inside Kubernetes without a Docker daemon or privileged mode.
100. **What is Podman?** A daemonless, rootless, Docker-compatible CLI.
101. **ENTRYPOINT script pattern?** `docker-entrypoint.sh` does the setup, then `exec "$@"` so the app becomes PID 1.
102. **Override the entrypoint?** `docker run --entrypoint sh img`.
ans: The ENTRYPOINT script pattern is a common practice in Docker to allow for flexible container behavior. A typical `docker-entrypoint.sh` script performs necessary setup tasks (like configuring environment variables, preparing directories, or initializing services) before executing the main application. The use of `exec "$@"` at the end of the script ensures that the command passed to the container (via CMD or command line) replaces the shell process, making it PID 1. This is important for proper signal handling and process management within the container.
but entrypoint cannot be overridden by CMD. To override the entrypoint, you can use the `--entrypoint` flag when running the container, like so: `docker run --entrypoint sh img`. This allows you to specify a different command to run instead of the default entrypoint defined in the Dockerfile.
103. **Image labels?** `LABEL org.opencontainers.image.source=...` adds metadata.
104. **ONBUILD?** A trigger that runs when the image is used as a base for another build. It's rarely used.
105. **Squashing layers?** Rarely needed with multi-stage builds. `--squash` is experimental.
106. **Docker events?** `docker events` streams lifecycle events.
107. **Inspect networks?** `docker network ls`, `docker network inspect bridge`.
108. **Connect a running container to a network?** `docker network connect net1 c1`.
109. **Docker Desktop vs Engine?** Desktop is a GUI with a VM for macOS/Windows. Engine is the Linux daemon.
110. **Containers on macOS run how?** Inside a Linux VM (Docker Desktop, Colima). That's why bind mounts can be slow there.

## 🟠 Advanced (111–150)

111. **Union filesystem / overlay2?** It stacks the read-only image layers with a writable upper layer. Copy-on-write happens on modification.
112. **Copy-on-write impact?** Writing a large file in the container copies it up into the writable layer, which is slow. Use volumes for heavy I/O.
113. **How are images stored?** Content-addressable layers (sha256), plus manifest and config JSON.
114. **Image manifest vs config?** The manifest lists the layer digests. The config holds the env, cmd, history and rootfs diff IDs.
115. **Registry API flow on pull?** Get the manifest → fetch the config → fetch the layers that are missing locally (in parallel).
116. **Why do two images share layers?** They use the same base, so layers with the same digest are stored once.
117. **What is a container really?** A Linux process with namespaces, cgroups, a rootfs (pivot_root), capabilities and seccomp.
118. **cgroups v1 vs v2?** v2 is a unified hierarchy with better memory accounting, and it's the default on modern distros.
119. **User namespace remapping?** Maps root in the container to an unprivileged UID on the host.
120. **Container escape risks?** Privileged mode, the Docker socket, host mounts, kernel CVEs, excess capabilities.
121. **Docker networking internals?** veth pairs connect each container to a `docker0` bridge, with iptables NAT for egress.
122. **macvlan use case?** The container gets its own MAC and IP on the physical LAN (legacy apps).
123. **IPv6 in Docker?** Turn it on in `daemon.json` with `"ipv6": true` and a `fixed-cidr-v6`.
124. **Reproducible builds?** Pin the base digest and dependency versions, set `SOURCE_DATE_EPOCH`, avoid `apt-get upgrade` without pinning.
125. **CI cache strategy?** `buildx --cache-to type=registry,ref=repo/app:cache --cache-from ...` or `type=gha`.
126. **Bake?** `docker buildx bake` builds several targets declared in HCL or Compose.
127. **Remote builders?** BuildKit on a remote host or Kubernetes for faster CI builds.
128. **Image promotion strategy?** Build once, tag with the git SHA, promote the same digest to staging and prod with semantic tags.
129. **Immutable tags?** ECR tag immutability stops a tag from being overwritten.
130. **Registry cleanup?** ECR lifecycle policies (e.g. keep the last 30 images, expire untagged ones after 7 days).
131. **Docker vs containerd for Kubernetes?** Kubernetes removed dockershim in 1.24 and uses containerd/CRI-O. Images built by Docker still work, because they're OCI.
132. **crictl?** The CLI for CRI runtimes, used on Kubernetes nodes instead of `docker`.
133. **Debug a distroless container?** `kubectl debug` with an ephemeral container, or `docker run --pid=container:<id> -it busybox`.
134. **nsenter?** Enters a container's namespaces from the host: `nsenter -t <pid> -n ip a`.
135. **Detect a memory leak in a container?** `docker stats` trends, app profilers, cgroup `memory.stat`.
136. **Java in containers?** Modern JVMs respect cgroup limits. Set `-XX:MaxRAMPercentage=75`.
137. **Container time zone?** Set `TZ` and install tzdata, or mount `/etc/localtime`.
138. **Healthcheck vs orchestrator probes?** Kubernetes ignores the Docker HEALTHCHECK and uses its own probes.
139. **Hadolint?** A Dockerfile linter (best practices, shell issues).
140. **Docker Scout / Trivy in CI?** Fail the build on CRITICAL/HIGH findings and generate a report.
141. **Supply chain security (SLSA)?** Provenance attestations, signing, SBOMs, pinned trusted bases.
142. **Docker Content Trust?** `DOCKER_CONTENT_TRUST=1` enforces signed images (Notary v1, legacy).
143. **Air-gapped environments?** `docker save` → transfer → `docker load`, or a private mirror registry.
144. **Registry mirror / pull-through cache?** Avoids Docker Hub rate limits (e.g. an ECR pull-through cache).
145. **Docker Hub rate limits?** Anonymous pulls are limited per IP. Authenticate or use a mirror.
146. **Compose in production?** OK for a single host. For multi-host with HA, use ECS or Kubernetes.
147. **Converting Compose to ECS/K8s?** Kompose, or rewrite as Helm charts or ECS task definitions.
148. **Windows containers?** They need a Windows host. Process vs Hyper-V isolation.
149. **GPU containers?** NVIDIA Container Toolkit, then `--gpus all`.
150. **Init containers / sidecars in Docker?** Not native. Use Compose with `depends_on` and healthchecks.

## 🔴 Scenarios & problem solving (151–200)

151. 🔥 **Container exits immediately.** `docker ps -a` for the exit code and `docker logs`. Usually the main process ended (it ran in daemon mode or was a one-off command), env or config is missing, or the entrypoint path is wrong. Debug with `docker run -it --entrypoint sh img`.
152. 🔥 **Image is 1.5GB. Reduce it.** Multi-stage build, slim/distroless base, `.dockerignore`, clean caches in the same RUN, remove build tools, check with `dive`.
153. 🔥 **"port is already allocated".** Another container or process uses the host port. Find it with `docker ps` or `ss -lntp | grep 8080` and change the mapping.
154. **App inside can't be reached from the host.** The app is bound to `127.0.0.1`. Bind it to `0.0.0.0`. Also check `-p` and the firewall.
155. **Containers can't resolve each other by name.** They're on the default bridge. Use a user-defined network or Compose.
156. **Container can't reach the internet.** DNS settings (`--dns`), a corporate proxy (`HTTP_PROXY`), iptables/firewall changes, IP forwarding disabled.
157. 🔥 **Disk full on the Docker host.** `docker system df` → `docker system prune -a --volumes` (carefully), rotate logs with max-size, move data-root to a bigger disk.
158. **Build is slow every time.** The cache is busted by an early `COPY . .`. Reorder layers, use `.dockerignore`, cache mounts, and a remote cache in CI.
159. **Build fails "no space left on device".** Prune the builder cache with `docker builder prune` and free disk.
160. **Build can't reach a private package repo.** Pass a build secret or use SSH forwarding (`--ssh default`). Never use ARG for passwords.
161. **Secret found in an image layer.** Rotate the secret, rebuild with BuildKit secrets, delete the old tags from the registry, and scan for more.
162. 🔥 **Container is OOMKilled (137).** Raise the memory limit, fix the leak, set the JVM/Node heap below the limit (`--max-old-space-size`).
163. **Container is slow on CPU.** It's throttled by `--cpus`. Check `docker stats` and cgroup `cpu.stat` throttling.
164. **Logs not appearing in `docker logs`.** The app writes to a file instead of stdout/stderr. Symlink the log file to `/dev/stdout` or reconfigure the app.
165. **Changes lost after the container restarts.** The data was written to the container layer. Use volumes.
166. **Permission denied writing to a mounted volume.** UID/GID mismatch. Run with a matching `--user`, `chown` in the image, or use a named volume.
167. **Image works on a laptop (M1/M2), fails on the server with "exec format error".** Architecture mismatch. Build for `linux/amd64` with buildx.
168. **"exec user process caused: no such file or directory" on a shell script.** Windows CRLF line endings, or a missing interpreter (bash not present on alpine). Fix with `dos2unix` or `#!/bin/sh`.
169. **Containers lose connectivity after a VPN connects.** Subnet overlap with the Docker bridge. Change `bip` or `default-address-pools` in `daemon.json`.
170. **Docker daemon won't start.** `journalctl -u docker`. Usually an invalid `daemon.json`, full disk, or a storage driver issue.
171. **`docker: permission denied` on the socket.** Add the user to the `docker` group (aware that it's root-equivalent) or use rootless Docker.
172. **Pull fails with "toomanyrequests".** Docker Hub rate limit. Authenticate, mirror, or cache through ECR.
173. **Pull fails with "x509: certificate signed by unknown authority".** Corporate MITM proxy. Add the CA to the host trust store or `/etc/docker/certs.d`.
174. **SIGTERM ignored; stop takes 10s and then kills it.** Shell-form CMD or no signal handler. Use the exec form, `tini`, and handle SIGTERM.
175. **Zombie processes inside a container.** PID 1 doesn't reap children. Use `--init` or tini.
176. **Compose app: the web service starts before the DB is ready.** Add a healthcheck on the DB and `depends_on: condition: service_healthy`, plus retry logic in the app.
177. **Different behaviour between dev Compose and prod.** Env drift. Use the same image, override config with env vars only, follow 12-factor principles.
178. **Hot reload in dev.** Bind-mount the source and run the app with a watcher (nodemon). Or use `docker compose watch`.
179. 🔥 **Write a production Dockerfile for a Python Flask app.**
```dockerfile
FROM python:3.12-slim AS base
ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
RUN useradd -u 10001 app && chown -R app /app
USER app
EXPOSE 8000
HEALTHCHECK CMD python -c "import urllib.request;urllib.request.urlopen('http://localhost:8000/health')"
CMD ["gunicorn","-b","0.0.0.0:8000","-w","3","app:app"]
```
180. 🔥 **Write a Dockerfile for a React app served by nginx.**
```dockerfile
FROM node:20-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build
FROM nginx:1.27-alpine
COPY --from=build /app/dist /usr/share/nginx/html
EXPOSE 80
```
181. **Write a Compose file for app + Postgres + Redis.** Define three services; Postgres gets a named volume and a healthcheck (`pg_isready`). The app uses `depends_on` with a health condition, reads env from `.env`, and all three share a user-defined network.
182. **Pipeline: build → scan → push to ECR.** GitHub Actions with OIDC for AWS auth → `docker/build-push-action` with a GHA cache → Trivy scan (fail on CRITICAL) → push tagged with the SHA → update the deployment.
183. **Roll back a bad image in production.** Redeploy the previous immutable tag or digest. Never rebuild "latest".
184. **Which version is running?** Labels with the git SHA (`org.opencontainers.image.revision`), `docker inspect`, and an app `/version` endpoint.
185. **Clean up old images on build agents automatically.** A cron job running `docker image prune -af --filter "until=72h"`.
186. **Critical CVE in the base image.** Rebuild on a patched base, scan, and redeploy. Automate base image updates with Renovate or Dependabot.
187. **Need to debug a production container that has no shell.** Ephemeral debug container, or `nsenter` from the host, or a debug image variant.
188. **Container time is wrong.** Containers use the host clock, so fix the host's NTP. TZ only affects how time is displayed.
189. **Big monorepo build context is slow to send.** Tighten `.dockerignore`, use a subdirectory context, or BuildKit named contexts.
190. **Need a different config per environment without rebuilding.** Env vars, mounted config files, or a secrets manager at runtime.
191. **Run a one-off DB migration in Docker.** `docker compose run --rm app python manage.py migrate`.
192. **Container keeps restarting with `restart: always`.** Check logs and the exit code. Use `on-failure:5` to avoid an infinite loop while debugging.
193. **High I/O latency in a DB container.** Overlay2 copy-on-write overhead. Use a volume on fast disk (gp3/io2).
194. **Migrate Docker Compose workloads to ECS.** Create task definitions (one per service or a sidecar pattern), push images to ECR, use Service Connect or Cloud Map for discovery, secrets from Secrets Manager.
195. **Docker vs ECS vs EKS: what do you recommend for a small team?** ECS Fargate (lowest operations overhead).
196. **Prevent developers from pushing unscanned images.** CI-only push permissions, registry scanning, and admission policies that require signatures.
197. **Image pulled in prod differs from what was tested.** Tags were overwritten. Use digests and tag immutability.
198. **Healthcheck passes but the app is broken.** The check is too shallow. Check dependencies in the readiness endpoint, carefully, so a failing DB doesn't trigger restart storms.
199. **Explain your Dockerization of a legacy app.** Externalise config, log to stdout, run stateless with volumes for data, health endpoint, non-root user, multi-stage build, CI pipeline.
200. 🔥 **Tell me about a Docker issue you fixed in production.** Use STAR, e.g. "Pods OOMKilled after a Java upgrade; set MaxRAMPercentage and right-sized limits; restarts dropped to zero."
