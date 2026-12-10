# Docker & Docker Desktop Notes

### A practical guide from running one application to production-ready containers

> **Scenario:** We are building a small Task Manager application. It has a Node.js API and a PostgreSQL database. We will use the same scenario throughout these notes, starting with running a container and gradually moving to images, storage, networking, Docker Compose, debugging, and production practices.

---

## Table of contents

1. [The problem Docker solves](#1-the-problem-docker-solves)
2. [Docker Desktop and the basic workflow](#2-docker-desktop-and-the-basic-workflow)
3. [Run the first container](#3-run-the-first-container)
4. [Create an image for the API](#4-create-an-image-for-the-api)
5. [Container lifecycle and debugging](#5-container-lifecycle-and-debugging)
6. [Persist database data with volumes](#6-persist-database-data-with-volumes)
7. [Connect containers with a network](#7-connect-containers-with-a-network)
8. [Run the complete app with Docker Compose](#8-run-the-complete-app-with-docker-compose)
9. [Environment variables and configuration](#9-environment-variables-and-configuration)
10. [Health checks and startup order](#10-health-checks-and-startup-order)
11. [Build smaller and safer images](#11-build-smaller-and-safer-images)
12. [Development workflow with bind mounts](#12-development-workflow-with-bind-mounts)
13. [Container resource management](#13-container-resource-management)
14. [Image tags and container registries](#14-image-tags-and-container-registries)
15. [Advanced Docker topics](#15-advanced-docker-topics)
16. [Troubleshooting checklist](#16-troubleshooting-checklist)
17. [Quick revision](#17-quick-revision)

---

# 1. The problem Docker solves

Imagine the Task Manager API works on your laptop but fails on another developer's machine.

Possible reasons:

- Different Node.js versions.
- Missing system dependencies.
- Different environment configuration.
- PostgreSQL is not installed or is configured differently.
- The application expects a particular directory or command.

Installing and configuring every dependency manually makes setup inconsistent.

**Docker packages an application and its required runtime environment into an image.** A container is a running instance of that image.

## 1.1 Image vs container

| Image | Container |
|---|---|
| Read-only template | Running or stopped instance |
| Contains application files and dependencies | Uses the image to run a process |
| Can create many containers | Has its own writable container layer |
| Built or pulled from a registry | Created with `docker run` or Compose |

Think of an image as a class and a container as an object created from it.

## 1.2 Where Docker Desktop fits

Docker Desktop provides a graphical interface and manages the local Docker environment.

It commonly includes:

- Docker Engine / daemon.
- Docker CLI.
- Docker Compose.
- Image, container, volume, and network management.
- Logs, terminal access, and resource settings.

On Windows with the WSL 2 backend, Docker Desktop runs the Linux container environment through its managed Linux environment. You can use the terminal or the Desktop UI for the same Docker resources.

**Remember:** Docker Desktop is the management application. Docker Engine does the container work.

---

# 2. Docker Desktop and the basic workflow

Start Docker Desktop and wait until the engine is running.

Check the installation:

```bash
docker --version
docker compose version
docker info
```

The normal workflow is:

```text
Application code
      |
      v
Dockerfile
      |
      v
Build image
      |
      v
Run container
      |
      v
Inspect logs / test application
```

In Docker Desktop, the main areas you will use are:

- **Containers:** running and stopped containers, logs, terminal, and resource usage.
- **Images:** locally available images.
- **Volumes:** persistent data storage.
- **Networks:** communication between containers.
- **Builds:** image build history and details.

The CLI commands and Desktop UI are two ways to inspect and manage the same Docker environment.

---

# 3. Run the first container

Before creating our API image, run a ready-made web server.

```bash
docker run -d --name demo-web -p 8080:80 nginx
```

What each part means:

| Part | Meaning |
|---|---|
| `docker run` | Create and start a container |
| `-d` | Run in the background |
| `--name demo-web` | Give the container a readable name |
| `-p 8080:80` | Map host port 8080 to container port 80 |
| `nginx` | Image to use |

Open `http://localhost:8080`. The Nginx welcome page should appear.

Check it:

```bash
docker ps
docker ps -a
docker logs demo-web
```

Stop, start, and remove it:

```bash
docker stop demo-web
docker start demo-web
docker rm -f demo-web
```

**Port mapping:** `-p HOST_PORT:CONTAINER_PORT`. The browser connects to the host port; Docker forwards traffic to the container port.

---

# 4. Create an image for the API

Create this small project:

```text
task-manager/
├── app.js
├── package.json
└── Dockerfile
```

## 4.1 Application files

`package.json`:

```json
{
  "name": "task-manager-api",
  "version": "1.0.0",
  "scripts": {
    "start": "node app.js"
  },
  "dependencies": {
    "express": "^5.0.0"
  }
}
```

`app.js`:

```javascript
const express = require("express");

const app = express();
app.use(express.json());

app.get("/health", (req, res) => {
  res.json({ status: "ok" });
});

app.get("/tasks", (req, res) => {
  res.json([
    { id: 1, title: "Learn Docker", completed: false }
  ]);
});

const port = process.env.PORT || 3000;

app.listen(port, "0.0.0.0", () => {
  console.log(`Task Manager API listening on ${port}`);
});
```

Important: listen on `0.0.0.0`, not only `localhost` / `127.0.0.1`. Otherwise, the service may only accept connections from inside its own container.

## 4.2 Write the Dockerfile

`Dockerfile`:

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .

EXPOSE 3000

CMD ["npm", "start"]
```

Understand each instruction:

- `FROM`: starting base image.
- `WORKDIR`: working directory for following instructions.
- `COPY`: copy files from the build context into the image.
- `RUN`: execute a command while building the image.
- `EXPOSE`: document the port the application listens on; it does not publish the port.
- `CMD`: default command when a container starts.

## 4.3 Build and run

Run these commands from the project directory:

```bash
docker build -t task-manager-api:1.0 .
docker run -d --name task-api -p 3000:3000 task-manager-api:1.0
```

Test:

```bash
curl http://localhost:3000/health
curl http://localhost:3000/tasks
```

Useful image commands:

```bash
docker images
docker image inspect task-manager-api:1.0
docker image history task-manager-api:1.0
```

The final dot in `docker build` is the **build context**: the files Docker is allowed to access for this build.

---

# 5. Container lifecycle and debugging

A container is not the image itself. It is an instance created from an image.

Useful commands:

```bash
docker ps                    # Running containers
docker ps -a                 # All containers
docker logs task-api         # Container output
docker logs -f task-api      # Follow output
docker inspect task-api      # Detailed configuration
docker stats                 # Live resource usage
docker exec -it task-api sh  # Open a shell inside it
```

If the container exits:

1. Run `docker ps -a`.
2. Check `docker logs task-api`.
3. Inspect its exit status and configuration with `docker inspect task-api`.
4. Fix the application or configuration, then recreate the container.

A container normally runs while its main process runs. If that process exits, the container stops.

## 5.1 Stop vs remove

```bash
docker stop task-api
docker start task-api
docker rm task-api
```

- `stop` stops the container but keeps it.
- `start` starts an existing stopped container.
- `rm` removes a stopped container.
- `rm -f` force-stops and removes it.

Changing a Dockerfile does not modify an already-created container. Build a new image and recreate the container to use the changes.

---

# 6. Persist database data with volumes

Now add PostgreSQL. A database stores important data, so it must survive container replacement.

A container's writable layer is temporary. Removing the container removes that layer.

A **volume** stores data outside the container's writable layer and can be attached to another container.

Create and inspect a volume:

```bash
docker volume create task-db-data
docker volume ls
docker volume inspect task-db-data
```

Run PostgreSQL:

```bash
docker run -d \
  --name task-db \
  -e POSTGRES_DB=tasks \
  -e POSTGRES_USER=appuser \
  -e POSTGRES_PASSWORD=change-this-local-password \
  -v task-db-data:/var/lib/postgresql/data \
  -p 5432:5432 \
  postgres:17
```

The important mapping is:

`HOST_VOLUME:CONTAINER_PATH`

Here, `task-db-data` is the named volume and `/var/lib/postgresql/data` is where PostgreSQL stores its data in the container.

Even if you remove and recreate the database container, the named volume remains:

```bash
docker rm -f task-db
docker volume ls
```

Do not run `docker volume prune` or `docker system prune --volumes` casually. They can remove data you still need.

## 6.1 Volume vs bind mount

| Named volume | Bind mount |
|---|---|
| Managed by Docker | Uses a specific host path |
| Good for database data | Good for source-code development |
| Example: `task-db-data:/var/lib/postgresql/data` | Example: `./src:/app/src` |

---

# 7. Connect containers with a network

Our API and database are separate containers. They need a network to communicate.

Create a user-defined network:

```bash
docker network create task-network
docker network ls
```

Start the database on that network:

```bash
docker run -d \
  --name task-db \
  --network task-network \
  -e POSTGRES_DB=tasks \
  -e POSTGRES_USER=appuser \
  -e POSTGRES_PASSWORD=change-this-local-password \
  -v task-db-data:/var/lib/postgresql/data \
  postgres:17
```

Connect the API:

```bash
docker run -d \
  --name task-api \
  --network task-network \
  -p 3000:3000 \
  -e DB_HOST=task-db \
  task-manager-api:1.0
```

Inside the Docker network, the API uses **`task-db` as the hostname**. Docker's embedded DNS resolves the container name.

Do not use `localhost` as the database hostname from the API container. Inside that container, `localhost` means the API container itself.

Useful commands:

```bash
docker network inspect task-network
docker network connect task-network task-api
docker network disconnect task-network task-api
```

---

# 8. Run the complete app with Docker Compose

Manually creating several containers requires many commands. Docker Compose describes the application stack in one YAML file.

Create `compose.yaml` in the project root:

```yaml
services:
  api:
    build: .
    ports:
      - "3000:3000"
    environment:
      PORT: 3000
      DB_HOST: db
      DB_PORT: 5432
      DB_NAME: tasks
      DB_USER: appuser
      DB_PASSWORD: ${DB_PASSWORD:-local-dev-password}
    depends_on:
      db:
        condition: service_healthy

  db:
    image: postgres:17
    environment:
      POSTGRES_DB: tasks
      POSTGRES_USER: appuser
      POSTGRES_PASSWORD: ${DB_PASSWORD:-local-dev-password}
    volumes:
      - task-db-data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U appuser -d tasks"]
      interval: 5s
      timeout: 3s
      retries: 5

volumes:
  task-db-data:
```

This example demonstrates the container infrastructure. The API code must also implement the PostgreSQL connection using the supplied environment variables before it can query the database.

Start the stack:

```bash
docker compose up -d --build
```

Inspect it:

```bash
docker compose ps
docker compose logs
docker compose logs -f api
docker compose exec api sh
docker compose exec db psql -U appuser -d tasks
```

Stop the containers:

```bash
docker compose down
```

Stop and also remove named volumes:

```bash
docker compose down -v
```

Be careful: `down -v` deletes the Compose-managed database volume and its data.

## 8.1 How Compose networking works

Compose creates a default network for the project. Services can reach one another using their service names.

In this example:

```text
Browser
   |
   | localhost:3000
   v
API service --------------> DB service
  (api)       db:5432        (db)
                              |
                              v
                       task-db-data
```

The API connects to host `db`, not `localhost`. The database port does not need to be published to the host unless a host application or database tool needs direct access.

## 8.2 Common Compose commands

```bash
docker compose up             # Start in foreground
docker compose up -d          # Start in background
docker compose up --build     # Build images and start
docker compose down           # Stop and remove containers/network
docker compose ps             # List project containers
docker compose logs -f        # Follow logs
docker compose restart api    # Restart one service
docker compose pull           # Pull service images
docker compose config         # Validate/render Compose configuration
```

---

# 9. Environment variables and configuration

Do not hardcode environment-specific configuration into application code.

For local development, create a `.env` file:

```env
DB_PASSWORD=local-dev-password
```

Compose can read this file for variable substitution. The `.env` file is not automatically copied into every container; the Compose file must pass variables through `environment` or `env_file`.

Add it to `.gitignore`:

```gitignore
.env
```

Commit a safe template instead:

` .env.example `:

```env
DB_PASSWORD=replace-me
```

**Important:** A `.env` file is convenient for local development, not a complete production secrets-management solution. Use your deployment platform's secret manager or an appropriate Docker secrets workflow for production credentials.

---

# 10. Health checks and startup order

A running container is not necessarily a ready application.

For example, PostgreSQL may take a few seconds to initialize. The API may start before the database can accept connections.

A health check tests whether a service is ready:

```yaml
healthcheck:
  test: ["CMD-SHELL", "pg_isready -U appuser -d tasks"]
  interval: 5s
  timeout: 3s
  retries: 5
  start_period: 10s
```

Then Compose can wait for the database health check:

```yaml
depends_on:
  db:
    condition: service_healthy
```

- `depends_on` controls startup order.
- `service_healthy` waits for the dependency's health check to pass.
- A health check reports health; it does not automatically repair application bugs.

The API should still handle temporary database failures and retry connections where appropriate.

---

# 11. Build smaller and safer images

The first Dockerfile is useful for learning, but it can be improved.

## 11.1 Add a .dockerignore file

Create `.dockerignore`:

```text
node_modules
.git
.env
npm-debug.log
coverage
Dockerfile*
compose*.yaml
```

This prevents unnecessary files from entering the build context. It also helps avoid copying local dependencies and secrets into the image.

## 11.2 Use reproducible dependency installation

Commit `package-lock.json`, then use `npm ci` instead of `npm install` for a repeatable installation from the lockfile.

## 11.3 Use a multi-stage Dockerfile

```dockerfile
FROM node:22-alpine AS dependencies
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev

FROM node:22-alpine AS runtime
WORKDIR /app
ENV NODE_ENV=production

COPY --from=dependencies /app/node_modules ./node_modules
COPY package*.json ./
COPY app.js ./

USER node

EXPOSE 3000
CMD ["node", "app.js"]
```

Multi-stage builds let us separate build-time dependencies from the final runtime image. This example has a dependency stage and a runtime stage; larger applications may use additional build stages.

## 11.4 Image layers and build cache

Each Dockerfile instruction can create a layer. Docker can reuse unchanged layers during later builds.

That is why we copy dependency manifests and install packages before copying frequently changing source files:

```dockerfile
COPY package*.json ./
RUN npm ci
COPY . .
```

If only `app.js` changes, Docker can often reuse the dependency-installation layer.

## 11.5 Run as a non-root user

Processes inside a container should run with only the permissions they need.

The `USER node` instruction switches away from root in the official Node image. Ensure the application can read and write only the directories it actually needs.

## 11.6 Practical security rules

- Use trusted, maintained base images.
- Pin important production dependencies and review image updates.
- Do not copy secrets into images.
- Do not run as root unless required.
- Keep the image small and remove unnecessary packages.
- Scan images for known vulnerabilities.
- Expose only required ports.
- Avoid using `--privileged` unless there is a clear, reviewed need.

---

# 12. Development workflow with bind mounts

During development, rebuilding an image after every source-code change is slow.

A bind mount lets the container access files from the host machine.

Example:

```bash
docker run --rm -it \
  -p 3000:3000 \
  -v "$PWD:/app" \
  -w /app \
  node:22-alpine sh
```

Inside the container, you can install dependencies and run the application. The mounted project directory is shared with the host.

For real development, use a development-specific Compose configuration and a file watcher such as Nodemon. Do not mount the host's `node_modules` over the container's Linux dependencies without understanding the platform differences.

**Bind mount:** host directory ↔ container directory.

**Named volume:** Docker-managed storage ↔ container directory.

Use bind mounts for source-code editing and named volumes for persistent application data.

---

# 13. Container resource management

Containers share the host's resources. Limits help prevent one service from consuming everything.

Example:

```bash
docker run -d \
  --name limited-api \
  --memory="512m" \
  --cpus="1.0" \
  task-manager-api:1.0
```

Inspect resource usage:

```bash
docker stats
docker inspect limited-api
```

In Docker Desktop, use the resource settings to inspect or configure the resources available to its Linux environment. Exact settings depend on the Desktop version and backend.

A container is not automatically a virtual machine with a fixed amount of CPU and RAM. Resource limits must be configured when needed.

---

# 14. Image tags and container registries

An image tag identifies a particular image version.

```bash
docker build -t username/task-manager-api:1.0 .
docker tag username/task-manager-api:1.0 username/task-manager-api:latest
docker images
```

Log in and push:

```bash
docker login
docker push username/task-manager-api:1.0
```

On another machine:

```bash
docker pull username/task-manager-api:1.0
docker run -d -p 3000:3000 username/task-manager-api:1.0
```

A registry stores and distributes images. Docker Hub is one example; organizations can also use private registries.

Avoid relying on `latest` for controlled deployments. Prefer explicit version tags, and use immutable image digests when exact artifact identity is required.

---

# 15. Advanced Docker topics

## 15.1 Build arguments vs environment variables

- `ARG` is available during image build.
- `ENV` is stored as an environment variable in the resulting image/container configuration.

Example:

```dockerfile
ARG NODE_VERSION=22
FROM node:${NODE_VERSION}-alpine
ENV NODE_ENV=production
```

Do not pass secrets through build arguments: build metadata and layers may expose them. Use BuildKit secret mounts for build-time secrets.

## 15.2 BuildKit and build cache

Modern Docker builds use BuildKit. It supports efficient caching, parallel build steps, and secure build-time secret mounts.

Example secret mount:

```dockerfile
# syntax=docker/dockerfile:1
RUN --mount=type=secret,id=npmrc,target=/root/.npmrc npm ci
```

Build with:

```bash
docker build --secret id=npmrc,src=$HOME/.npmrc -t task-manager-api:1.0 .
```

The secret is mounted for that build instruction instead of being copied into a normal image layer.

## 15.3 Multi-platform images with Buildx

A laptop may use ARM64 while a production server uses AMD64. Buildx can build images for multiple target platforms:

```bash
docker buildx create --use
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -t username/task-manager-api:1.0 \
  --push .
```

A multi-platform image tag can point to a manifest that selects the appropriate platform image when pulled.

## 15.4 Read-only containers and least privilege

For suitable applications, consider:

- Read-only root filesystem.
- Dropping unnecessary Linux capabilities.
- Running as a non-root user.
- Restricting writable paths with temporary filesystems or volumes.
- Avoiding host networking and privileged mode unless required.

These settings need application testing because some processes legitimately need writable temporary directories.

## 15.5 Docker contexts

A Docker context selects the Docker daemon that the CLI communicates with.

```bash
docker context ls
docker context show
docker context use default
```

This matters when working with multiple Docker environments. Check the active context before running commands that create or delete resources.

## 15.6 Compose profiles

Profiles let one Compose file define optional services.

Example:

```yaml
services:
  api:
    build: .

  db:
    image: postgres:17

  adminer:
    image: adminer
    profiles: ["debug"]
    ports:
      - "8080:8080"
```

Start the normal application:

```bash
docker compose up -d
```

Start with the optional debug service:

```bash
docker compose --profile debug up -d
```

## 15.7 Cleanup unused resources

Inspect before deleting:

```bash
docker system df
docker container prune
docker image prune
docker builder prune
```

Broader cleanup:

```bash
docker system prune
```

This removes unused resources. Adding `--volumes` can delete unused volumes, including data you may want to keep. Always inspect what will be removed and back up important data first.

---

# 16. Troubleshooting checklist

| Problem | Check |
|---|---|
| Port is already in use | Change the host side of `-p HOST:CONTAINER` |
| Container exits immediately | `docker ps -a` and `docker logs CONTAINER` |
| API cannot reach database | Use Compose service name such as `db`, not `localhost` |
| Database data disappears | Confirm a named volume is mounted at the database data path |
| Changes are not visible | Rebuild/recreate, or configure a development bind mount |
| Image build is unexpectedly large | Check `.dockerignore`, layers, and base image |
| Permission denied | Check container user and mounted-directory permissions |
| Container cannot resolve another service | Confirm both services share a Docker network |
| API starts before DB is ready | Add a health check and handle connection retries |

Useful diagnostic sequence:

```bash
docker compose ps
docker compose logs -f
docker inspect CONTAINER
docker stats
docker network ls
docker volume ls
docker system df
```

---

# 17. Quick revision

| Concept | Remember |
|---|---|
| Image | Read-only template used to create containers |
| Container | Isolated running or stopped instance of an image |
| Dockerfile | Instructions to build an image |
| Build context | Files available to the image build |
| Port mapping | `HOST:CONTAINER` |
| Volume | Persistent Docker-managed data |
| Bind mount | Shares a host path with a container |
| Network | Enables container-to-container communication |
| Compose | Defines and runs a multi-container application |
| `RUN` | Executes during image build |
| `CMD` | Default command when the container starts |
| `ENTRYPOINT` | Main executable for the container |
| `ARG` | Build-time variable |
| `ENV` | Image/container environment variable |
| Multi-stage build | Uses multiple stages to produce a lean runtime image |
| Registry | Stores and distributes images |
| Buildx | Extended build tool, including multi-platform builds |
| Context | Selects the Docker daemon used by the CLI |

## The complete scenario in one flow

```text
Task Manager source code
          |
          v
      Dockerfile
          |
          v
   Build API image
          |
          v
   Docker Compose
      /       \
     v         v
   API       PostgreSQL
     |          |
     |          v
     |     Named volume
     |
     v
 Published host port
     |
     v
 Browser / API client
```

**The main idea:** Build an image once, run it as a container, connect services through networks, persist important data with volumes, and use Compose to manage the complete application.

---

## Suggested hands-on order

1. Run and remove the Nginx container.
2. Build and run the Task Manager API image.
3. Inspect logs, execute a shell, stop, and recreate the container.
4. Run PostgreSQL with a named volume and verify that data survives container replacement.
5. Put API and database on the same network and test service-name DNS.
6. Move both services into Compose.
7. Add health checks, environment configuration, and a `.dockerignore`.
8. Improve the image with multi-stage builds and a non-root user.
9. Push a versioned image to a registry.
10. Practise Buildx, profiles, resource limits, and cleanup.

