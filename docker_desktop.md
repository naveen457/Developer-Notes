# Docker & Docker Desktop Notes

### A connected developer guide: from the first container to production architecture

> **Running scenario:** We are building a Task Manager application with a Node.js API and PostgreSQL. Every major concept will be connected to this same application, so each new capability solves a problem introduced by the previous step.

## How to read these notes

Follow the chapters in order. Each chapter answers a question raised by the previous one:

1. Why do we need Docker, and what components make it work?
2. What exactly happens when a container starts?
3. How do we build an image, and how are its layers reused?
4. How do containers store data and communicate?
5. How do we package the whole application and distribute it?
6. How do we secure, operate, and scale it?

The commands are practical checkpoints, not a substitute for understanding the architecture. Run them as you reach each topic.

## Table of contents

1. [The problem Docker solves](#1-the-problem-docker-solves)
2. [Docker Desktop and the developer workflow](#2-docker-desktop-and-the-developer-workflow)
3. [Docker Engine architecture: from command to process](#3-docker-engine-architecture-from-command-to-process)
4. [Docker Desktop on Windows and macOS](#4-docker-desktop-on-windows-and-macos)
5. [Run your first container](#5-run-your-first-container)
6. [What a container is inside the Linux kernel](#6-what-a-container-is-inside-the-linux-kernel)
7. [Build an image for the Task Manager API](#7-build-an-image-for-the-task-manager-api)
8. [How image layers work and why they are reusable](#8-how-image-layers-work-and-why-they-are-reusable)
9. [Build cache and cache invalidation](#9-build-cache-and-cache-invalidation)
10. [BuildKit: the modern build engine](#10-buildkit-the-modern-build-engine)
11. [Container lifecycle and debugging](#11-container-lifecycle-and-debugging)
12. [Storage: writable layers, snapshots, and volumes](#12-storage-writable-layers-snapshots-and-volumes)
13. [Networking: connect the API and database](#13-networking-connect-the-api-and-database)
14. [Compose: describe the complete application](#14-compose-describe-the-complete-application)
15. [A development workflow with bind mounts](#15-a-development-workflow-with-bind-mounts)
16. [Image optimization and container security](#16-image-optimization-and-container-security)
17. [Resource limits and runtime controls](#17-resource-limits-and-runtime-controls)
18. [Image tags and registries](#18-image-tags-and-registries)
19. [How image push and pull work](#19-how-image-push-and-pull-work)
20. [OCI manifests, digests, and multi-platform images](#20-oci-manifests-digests-and-multi-platform-images)
21. [Daemon configuration, contexts, and remote Engines](#21-daemon-configuration-contexts-and-remote-engines)
22. [From Compose to Swarm and Kubernetes](#22-from-compose-to-swarm-and-kubernetes)
23. [Production delivery and operations](#23-production-delivery-and-operations)
24. [Troubleshooting checklist](#24-troubleshooting-checklist)
25. [Hands-on Docker internals lab](#25-hands-on-docker-internals-lab)
26. [Quick revision and the complete mental model](#26-quick-revision-and-the-complete-mental-model)
27. [Official references](#27-official-references)

---

# 1. The problem Docker solves

We begin with the problem before learning the tool: making the Task Manager API behave consistently across machines.

## The problem Docker solves

Imagine the Task Manager API works on your laptop but fails on another developer's machine.

Possible reasons:

- Different Node.js versions.
- Missing system dependencies.
- Different environment configuration.
- PostgreSQL is not installed or is configured differently.
- The application expects a particular directory or command.

Installing and configuring every dependency manually makes setup inconsistent.

**Docker packages an application and its required runtime environment into an image.** A container is a running instance of that image.

### Image vs container

| Image | Container |
|---|---|
| Read-only template | Running or stopped instance |
| Contains application files and dependencies | Uses the image to run a process |
| Can create many containers | Has its own writable container layer |
| Built or pulled from a registry | Created with `docker run` or Compose |

Think of an image as a class and a container as an object created from it.

### Where Docker Desktop fits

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

---

# 2. Docker Desktop and the developer workflow

First identify the environment you are controlling. Docker Desktop is the local management environment; the CLI is how we interact with its Engine.

## Docker Desktop and the basic workflow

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

---

# 3. Docker Engine architecture: from command to process

Before running more commands, understand who receives them and who actually starts the process. This is the architecture behind every Docker operation.

## Docker Engine architecture: what happens after docker run

Until now, we have used Docker commands as if Docker were one program. Internally, Docker is a collection of components that communicate with each other.

The important distinction is:

- The Docker CLI is a client.
- Docker Engine exposes an API and manages resources.
- containerd manages container lifecycle and image-related operations.
- runc creates and starts the actual container process using Linux kernel features.
- The Linux kernel provides process isolation, resource controls, filesystems, and networking.

### High-level architecture

~~~mermaid
flowchart TD
    U["Developer / terminal"] --> CLI["Docker CLI"]
    CLI -->|"Docker Engine REST API"| D["dockerd: Docker daemon"]
    D -->|"container lifecycle request"| C["containerd"]
    C --> SHIM["containerd-shim"]
    SHIM --> R["runc / OCI runtime"]
    R --> K["Linux kernel"]
    K --> P["Container processes"]
    D --> IMG["Image and network management"]
    C --> SNAP["Image content and snapshots"]
    D --> VOL["Volumes and networks"]
    REG["Container registry"] <--> D
    CLI -. "docker build" .-> BK["BuildKit builder"]
    BK --> IMG
~~~

This is a conceptual view. Exact process boundaries and implementation details vary by Docker Engine version, platform, and configured image store.

### Docker CLI

When we run:

~~~bash
docker run -d --name task-api -p 3000:3000 task-manager-api:1.0
~~~

The CLI does not directly create a Linux process. It:

1. Parses the command and its flags.
2. Selects the Docker context / endpoint.
3. Sends an HTTP request to the Docker Engine API.
4. Displays the result returned by the daemon.

The API can be accessed through a local Unix socket, a Windows named pipe, or a configured remote endpoint.

This client-server separation is why a Docker CLI can control a Docker daemon running on another machine.

### Docker daemon: dockerd

The Docker daemon is commonly called dockerd.

It is responsible for Docker Engine management, including:

- Creating and managing containers.
- Managing networks and volumes.
- Managing images and registry interactions.
- Handling Docker API requests.
- Coordinating container lifecycle operations through lower-level components.

The daemon is long-running. If the daemon is unavailable, ordinary Docker CLI commands cannot manage that Engine.

Check daemon information:

~~~bash
docker info
docker version
~~~

The client and server versions are shown separately by docker version.

### containerd

containerd is a lower-level container runtime service used by Docker Engine.

It handles core container lifecycle and image-related responsibilities, including:

- Image content management.
- Snapshot management through a snapshotter.
- Container creation and task lifecycle.
- Coordinating runtime shims.

Do not confuse containerd with Docker Desktop or dockerd. They are different components with different responsibilities.

### containerd shim

A shim sits between containerd and the container runtime process.

It helps manage the container task lifecycle and keeps the runtime management process separated from the container process.

A useful reason for this separation is that containerd can manage many container tasks without needing to remain the direct parent of every application process.

### runc and the OCI runtime

runc is a commonly used low-level OCI runtime.

It receives an OCI runtime bundle containing configuration and a root filesystem, then asks the Linux kernel to create the isolated process environment.

At a high level, it:

1. Reads the runtime configuration.
2. Sets up namespaces and cgroups.
3. Configures mounts and process credentials.
4. Applies capabilities and security settings.
5. Starts the configured process.
6. Exits after the container process has been started.

The OCI Runtime Specification defines the standard configuration and lifecycle interface. runc is an implementation of that specification.

### What happens in order when we run a container?

For the Task Manager API:

1. The CLI sends a container-create request to dockerd.
2. dockerd checks whether the requested image is available locally.
3. If required, the image is pulled from a registry.
4. Docker prepares the container filesystem and writable layer / snapshot.
5. Docker configures networking, mounts, environment, and resource limits.
6. dockerd asks containerd to create the container task.
7. containerd invokes the configured runtime through a shim.
8. runc configures the Linux process isolation and starts the application.
9. The application becomes the container's main process.
10. Docker reports the container state and exposes logs and lifecycle controls.

The exact ordering of setup operations can differ, but this is the right mental model.

### What happens when the process exits?

The container's main process exits.

- The runtime reports the task exit.
- containerd records the task state and exit status.
- Docker exposes the stopped state through the Engine API.
- The container metadata and writable layer remain until the container is removed.
- A restart policy may ask Docker to start it again, subject to that policy.

A stopped container is not automatically deleted.

---

---

# 4. Docker Desktop on Windows and macOS

Now place that Engine architecture on your actual laptop. Linux containers need a Linux kernel, which explains the WSL 2 or lightweight VM layer on desktop systems.

## Docker Desktop architecture on Windows and macOS

Docker Desktop is not simply a terminal with a graphical interface. It provides a managed Linux environment for running Linux containers on non-Linux desktop operating systems.

### Why does Windows need a Linux environment?

Most Docker images developers use are Linux images. Linux containers rely on Linux kernel features such as namespaces, cgroups, and Linux filesystem behavior.

Windows does not provide the Linux kernel required to run ordinary Linux containers directly.

Docker Desktop therefore uses a lightweight Linux environment.

On Windows, this commonly uses the WSL 2 backend. On macOS, Docker Desktop uses a lightweight Linux virtual machine.

### Windows + WSL 2 mental model

~~~mermaid
flowchart TD
    W["Windows host"] --> T["Terminal / Docker Desktop UI"]
    T --> CLI["Docker CLI"]
    CLI --> SOCK["Docker API endpoint"]
    SOCK --> LINUX["Docker-managed Linux environment"]
    LINUX --> D["dockerd / containerd"]
    D --> R["runc"]
    R --> K["Linux kernel"]
    K --> C["Linux containers"]
    W <--> FS["File sharing / bind mount integration"]
~~~

The important point: Linux containers use the Linux kernel inside the managed Linux environment, not the Windows kernel.

### Is every container a virtual machine?

No.

- Docker Desktop may use a lightweight Linux VM to provide a Linux kernel.
- Containers running inside that Linux environment are isolated processes.
- Docker does not normally create a separate full VM for every container.

This is why containers are generally faster to create and more lightweight than full virtual machines.

### Windows containers vs Linux containers

These are different container types.

| Linux containers | Windows containers |
|---|---|
| Use a Linux kernel | Use a Windows kernel |
| Common for Node, Python, Java, Nginx, PostgreSQL | Used for Windows-specific applications and Windows Server workloads |
| Run inside Docker Desktop's Linux environment on Windows | Require compatible Windows container support |
| Linux filesystem and process semantics | Windows filesystem and process semantics |

A Linux image cannot simply be run as a Windows container, or vice versa.

### File sharing and performance

With Docker Desktop, bind mounts cross the boundary between the native host filesystem and the Linux environment.

Docker Desktop provides integration to make this work, but file-heavy workloads can behave differently from native Linux filesystem access.

For WSL 2 development, keeping source code inside the Linux filesystem can improve performance for many workloads compared with repeatedly accessing files through a mounted Windows path.

---

---

# 5. Run your first container

With the client and Engine in mind, run a ready-made image. We will use Nginx to observe the simplest container lifecycle.

## Run the first container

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

---

# 6. What a container is inside the Linux kernel

The Nginx container raises the key question: what did Docker isolate? A container is a process with a configured filesystem, namespaces, cgroups, and security controls—not a small virtual machine.

## How containers actually work inside the Linux kernel

A container is not a miniature operating system. It is one or more ordinary Linux processes running with isolated views and resource controls.

The kernel provides the isolation.

Two major mechanisms are:

1. Namespaces: control what a process can see.
2. Cgroups: control and account for resource usage.

### Namespaces: isolation of views

| Namespace | What it isolates | Example |
|---|---|---|
| PID | Process IDs and process visibility | Container has its own process tree |
| NET | Network interfaces, routes, ports | Container has its own network stack |
| MNT | Mount points and filesystem view | Container sees its own root filesystem |
| UTS | Hostname and domain name | Container can have its own hostname |
| IPC | Inter-process communication objects | Isolates IPC resources |
| USER | User and group ID mappings | Container root can map to an unprivileged host ID |
| CGROUP | Cgroup hierarchy view | Isolates the visible cgroup hierarchy |

Namespaces do not create a new kernel. Processes still use the host's Linux kernel.

### PID namespace example

On the host, the Node process may have PID 23145.

Inside its PID namespace, the same process may appear as PID 1.

~~~text
Host process view:
PID 23145  node app.js

Container process view:
PID 1      node app.js
~~~

The process has different visible PID numbers depending on the namespace.

PID 1 has special responsibilities. It must handle signals and reap child processes. Applications that spawn subprocesses may need a small init process such as tini.

### Cgroups: resource control

Control groups organize processes and allow the kernel to account for and limit resources.

Docker can configure cgroups for:

- Memory.
- CPU time and scheduling.
- Block I/O.
- Process count.
- Other supported resources.

Example:

~~~bash
docker run -d \
  --name api-limited \
  --memory=512m \
  --cpus=1.5 \
  --pids-limit=200 \
  task-manager-api:1.0
~~~

The process still runs on the host kernel, but the kernel enforces the configured limits.

Check the container's runtime configuration:

~~~bash
docker inspect api-limited
docker stats api-limited
~~~

### Container vs virtual machine

| Container | Virtual machine |
|---|---|
| Shares the host kernel | Runs a guest OS kernel |
| Isolated processes | Virtualized hardware and OS |
| Usually starts quickly | Usually takes longer to boot |
| Uses namespaces and cgroups | Uses a hypervisor / virtual hardware |
| Shares kernel vulnerabilities with other workloads unless additional isolation is used | Has a stronger OS boundary, though not an absolute security guarantee |

Containers are process isolation, not a replacement for every security boundary a VM provides.

### Container process lifecycle

~~~text
Image
  |
  v
Create container configuration
  |
  v
Prepare root filesystem and mounts
  |
  v
Create namespaces and cgroups
  |
  v
Apply security settings
  |
  v
Start container's configured process
  |
  v
Running -> Exited -> Removed
~~~

The configured ENTRYPOINT and CMD ultimately determine the main process that starts.

---

---

# 7. Build an image for the Task Manager API

We have run someone else's image. Next, package our own application so the same runtime can be recreated on another machine.

## Create an image for the API

Create this small project:

```text
task-manager/
├── app.js
├── package.json
└── Dockerfile
```

### Application files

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

### Write the Dockerfile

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

### Build and run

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

---

# 8. How image layers work and why they are reusable

The Dockerfile produced an image. To understand its size, reuse, and behavior, look inside it: an image is assembled from immutable content-addressed layers and configuration.

## Image internals: layers, metadata, digests, and sharing

This is one of the most important Docker topics for a developer.

A Docker image is not one giant filesystem copy. It is a description of a filesystem assembled from immutable, reusable layers plus image configuration metadata.

### What is an image layer?

A layer is a filesystem change set.

It can contain:

- New files.
- Modified files.
- Deletions represented using filesystem-layer whiteout entries.

Example Dockerfile:

~~~dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .

CMD ["node", "app.js"]
~~~

Conceptually, the filesystem-related result is:

~~~text
Base image layers
       |
       v
Application working directory
       |
       v
Dependency files
       |
       v
Installed node_modules
       |
       v
Application source files
~~~

Important correction: not every Dockerfile instruction creates a filesystem layer.

- FROM selects a base image.
- COPY and ADD add filesystem content.
- RUN may change the filesystem.
- WORKDIR, ENV, LABEL, EXPOSE, CMD, and ENTRYPOINT primarily change image configuration metadata.
- BuildKit may represent build operations and cache records differently internally.

Think in terms of filesystem changes versus image configuration.

### Why are layers immutable?

Once an image layer is created, it is treated as read-only.

If a later build changes a file, Docker creates a new layer rather than modifying an older layer in place.

Benefits:

- Existing images remain stable.
- Multiple images can share common layers.
- Containers can be created without copying the full image.
- Build caching can reuse unchanged results.
- Image distribution can avoid transferring content that already exists at the destination.

### One image, multiple containers

Suppose we run:

~~~bash
docker run -d --name api-1 task-manager-api:1.0
docker run -d --name api-2 task-manager-api:1.0
docker run -d --name api-3 task-manager-api:1.0
~~~

Docker does not make three complete independent copies of all read-only image layers.

Conceptually:

~~~text
                Same read-only image
                 /       |       \
                v        v        v
             api-1     api-2     api-3
               |         |         |
             RW layer  RW layer  RW layer
~~~

Each container gets its own writable layer / snapshot. The immutable image content is shared.

### Copy-on-write

Assume the image contains:

~~~text
/app/config.json
~~~

When a container reads the file, it can read the existing lower image layer.

When it modifies the file, the storage backend makes the required copy into the container's writable layer and applies the change there.

This is called copy-on-write (CoW).

The original image is not modified.

With OverlayFS, the first modification of a lower-layer file can trigger a copy-up operation. The exact implementation depends on the storage backend.

### Deleting a file does not erase the old layer

Suppose one layer adds a 100 MB file and a later layer deletes it.

The later layer records the deletion, but the earlier immutable layer still contains the original file data.

Therefore, the total image can still contain that 100 MB.

Bad pattern:

~~~dockerfile
RUN apt-get update
RUN apt-get install -y build-essential
RUN apt-get remove -y build-essential
~~~

The removed packages may still occupy space in previous layers.

Better: perform temporary installation and cleanup in the same filesystem-changing build instruction, or use a multi-stage build.

~~~dockerfile
RUN apt-get update \
    && apt-get install -y --no-install-recommends build-essential \
    && make build \
    && apt-get purge -y build-essential \
    && rm -rf /var/lib/apt/lists/*
~~~

For production builds, multi-stage builds are often cleaner because build tools never enter the final runtime stage.

### Layer identity and content addressing

Docker and OCI image systems use cryptographic digests to identify content.

A digest looks like:

~~~text
sha256:9f86d081884c7d659a2feaa0c55ad015...
~~~

Content addressing means the identifier is derived from the content.

If two images use identical layer content, they can refer to the same content object.

This enables deduplication and integrity checking.

Useful commands:

~~~bash
docker image history task-manager-api:1.0
docker image inspect task-manager-api:1.0
docker image inspect --format '{{json .RootFS.Layers}}' task-manager-api:1.0
~~~

The history command shows build history, not a perfect one-to-one map of every low-level stored object.

### Image ID vs layer digest vs manifest digest

These identifiers are related but not interchangeable.

| Identifier | What it identifies |
|---|---|
| Image ID | The image configuration object, identified by its digest |
| Layer digest | A filesystem layer blob |
| Manifest digest | A manifest describing a particular platform image |
| Index digest | A multi-platform index that can point to multiple manifests |
| Tag | A human-readable, mutable name pointing to a manifest or index |

A tag can be moved to another image. A digest identifies exact content.

For reproducible deployments, a digest is stronger than relying on a mutable tag.

---

---

# 9. Build cache and cache invalidation

Reusable image layers lead naturally to faster builds. The builder can reuse previous results when the relevant operation and inputs have not changed.

## Build cache: why Docker rebuilds or reuses a layer

Image layers and build cache are connected, but they are not the same concept.

- An image layer is part of the image filesystem.
- A build-cache record allows a builder to reuse the result of a previous build operation.

BuildKit's cache is based on build operations and their inputs, not merely a simplistic comparison of the final image.

### Example: why instruction order matters

Bad Dockerfile:

~~~dockerfile
FROM node:22-alpine
WORKDIR /app
COPY . .
RUN npm ci
CMD ["node", "app.js"]
~~~

If app.js changes, the COPY step changes. The later npm ci step may need to run again.

Better Dockerfile:

~~~dockerfile
FROM node:22-alpine
WORKDIR /app

COPY package.json package-lock.json ./
RUN npm ci

COPY app.js ./

CMD ["node", "app.js"]
~~~

Now a change to app.js does not invalidate the dependency installation step.

### Cache invalidation

A build cache entry can be reused only when the operation and relevant inputs match.

For COPY, the builder considers source-file checksums and relevant metadata.

For RUN, the command and build operation inputs matter. Docker does not automatically know that an external package repository has changed since a previous cached RUN operation.

Example:

~~~dockerfile
RUN apk add curl
~~~

A later build may reuse the cached result even if a newer curl package is available upstream.

Use explicit package versions or intentionally refresh the relevant build step when required.

### Layer cache vs cache mount

A cache mount is not a normal image layer.

Example:

~~~dockerfile
# syntax=docker/dockerfile:1
FROM node:22-alpine
WORKDIR /app

COPY package*.json ./

RUN --mount=type=cache,target=/root/.npm npm ci

COPY app.js ./
~~~

The npm cache can persist across builds without being included in the final image filesystem.

This is useful when the install step must rerun but many downloaded packages can be reused.

### External build cache

CI machines are often temporary. Their local cache disappears after the job.

BuildKit can export cache to a registry or another cache backend so later CI runs can reuse it.

Example:

~~~bash
docker buildx build \
  --cache-from=type=registry,ref=username/task-api:buildcache \
  --cache-to=type=registry,ref=username/task-api:buildcache,mode=max \
  -t username/task-api:1.0 \
  --push .
~~~

This is particularly useful for multi-stage builds and CI pipelines.

### Inspect cache behavior

~~~bash
docker build --progress=plain -t task-manager-api:1.0 .
docker history task-manager-api:1.0
docker builder du
docker builder prune
~~~

Do not prune the build cache just because an image is old. Cache is a performance optimization; removing it can make future builds slower.

---

---

# 10. BuildKit: the modern build engine

Now go one level deeper than Dockerfile syntax. BuildKit turns build instructions into a dependency graph, solves it, and manages cache, secrets, and outputs.

## BuildKit internals and advanced build features

BuildKit is the modern build backend used by Docker.

It is more than a faster version of docker build.

### BuildKit architecture

~~~mermaid
flowchart TD
    DF["Dockerfile"] --> FE["Dockerfile frontend"]
    FE --> LLB["LLB build graph"]
    LLB --> SOLVER["BuildKit solver"]
    SOLVER --> CACHE["Build cache"]
    SOLVER --> EXEC["Build execution workers"]
    EXEC --> OUT["Image / OCI output"]
    CACHE <--> EXT["External cache backend"]
~~~

### LLB: Low-Level Build

BuildKit converts a high-level build description into LLB, a lower-level build graph.

The graph describes dependencies between build operations.

This allows BuildKit to:

- Execute independent steps concurrently.
- Skip unused build stages.
- Reuse cache based on operation inputs.
- Transfer only changed build-context data where possible.
- Export cache for reuse by another builder.

### Multi-stage builds

A multi-stage build separates build dependencies from the final runtime image.

~~~dockerfile
FROM node:22-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:22-alpine AS runtime
WORKDIR /app
ENV NODE_ENV=production
COPY package*.json ./
RUN npm ci --omit=dev
COPY --from=build /app/dist ./dist
USER node
CMD ["node", "dist/app.js"]
~~~

The runtime stage receives only the required output. It does not inherit every file from the build stage.

### Build secrets

Never copy a private token into an image layer.

Use BuildKit secret mounts:

~~~dockerfile
# syntax=docker/dockerfile:1
RUN --mount=type=secret,id=npmrc,target=/root/.npmrc npm ci
~~~

~~~bash
docker build --secret id=npmrc,src=$HOME/.npmrc -t task-manager-api:1.0 .
~~~

The secret is mounted for the build instruction rather than stored as an ordinary image filesystem layer.

### Build arguments and environment variables

- ARG is a build-time parameter.
- ENV is image configuration that becomes available to the container process.

Neither should be treated as a secure secret store.

### Buildx and Bake

Buildx is an extended Docker build client.

It supports:

- Multiple target platforms.
- Advanced cache import/export.
- Multiple builders.
- BuildKit features.
- Build output to registries and other exporters.

Docker Buildx Bake allows multiple build targets to be described and built together from a declarative file.

### Build attestations, provenance, and SBOM

Modern image pipelines can produce additional metadata:

- SBOM: Software Bill of Materials; lists software components in an artifact.
- Provenance: records how an artifact was built and what inputs were used.
- Attestations: cryptographically associated metadata about the image.

These help answer: what is inside this image, where did it come from, and how was it built?

They complement, but do not replace, vulnerability scanning and image signing.

---

---

# 11. Container lifecycle and debugging

Images describe what can run; containers are the instances that actually run. Learn how to inspect, stop, restart, and diagnose those instances.

## Container lifecycle and debugging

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

### Stop vs remove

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

---

# 12. Storage: writable layers, snapshots, and volumes

The next practical problem is data. The container filesystem is not the right place for database state, so first understand the writable layer and storage backend, then use volumes for persistence.

## Persist database data with volumes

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

### Volume vs bind mount

| Named volume | Bind mount |
|---|---|
| Managed by Docker | Uses a specific host path |
| Good for database data | Good for source-code development |
| Example: `task-db-data:/var/lib/postgresql/data` | Example: `./src:/app/src` |

---

## Storage internals: OverlayFS, snapshots, and volumes

Docker storage has two separate concerns:

1. Image/container filesystem storage.
2. Application data persistence.

Do not confuse them.

### Classic OverlayFS model

On Linux, the classic overlay2 storage driver uses OverlayFS.

Important terms:

- lowerdir: read-only image layers.
- upperdir: writable container layer.
- workdir: internal working directory used by OverlayFS.
- merged: unified filesystem view presented to the container.

~~~text
              Container process
                     |
                     v
              Merged filesystem
                     |
          -------------------------
          |                       |
          v                       v
     upperdir                 lowerdirs
  writable container       read-only image
       layer                    layers
          |                       |
          +-----------+-----------+
                      |
                  OverlayFS
~~~

The container sees one filesystem even though it is assembled from multiple layers.

### Important version distinction: storage drivers vs snapshotters

Do not assume every modern Docker installation uses the old overlay2 storage-driver architecture.

- Classic Docker storage drivers include overlay2.
- Docker Engine 29.0 and later uses the containerd image store by default on fresh installations.
- Docker Desktop uses the containerd image store by default.
- The containerd image store uses snapshotters to manage image and container filesystem snapshots.

The concepts of immutable layers and writable snapshots still apply, but the backend implementation differs.

Check your environment:

~~~bash
docker info
docker info --format '{{json .Driver}}'
~~~

The exact fields shown depend on the Docker Engine version and backend.

### Why databases should use volumes

A database performs frequent writes.

Writing database data into the container writable layer creates unnecessary coupling to the container lifecycle and can add filesystem overhead.

Use a named volume:

~~~yaml
services:
  db:
    image: postgres:17
    volumes:
      - task-db-data:/var/lib/postgresql/data

volumes:
  task-db-data:
~~~

The volume is managed separately from the container and survives container replacement.

### Volume, bind mount, and tmpfs

| Storage type | Location | Persists after container removal? | Typical use |
|---|---|---|---|
| Writable layer | Container storage | No | Temporary runtime changes |
| Named volume | Docker-managed storage | Yes, until removed | Database data |
| Bind mount | Host path | Yes, as host data | Source code and configuration |
| tmpfs | Memory | No | Temporary sensitive or transient files |

### Volume lifecycle

~~~bash
docker volume create task-db-data
docker volume inspect task-db-data
docker volume ls
docker volume rm task-db-data
~~~

A volume cannot normally be removed while it is in use by a container.

### Volume backup and recovery

A volume is persistent, but it is not automatically a backup.

For PostgreSQL, prefer database-aware backup tools such as pg_dump or pg_basebackup according to the recovery requirements.

A generic file-level volume archive can be useful for suitable workloads, but copying live database files without understanding consistency can produce an unusable backup.

Always test restoration.

---

---

# 13. Networking: connect the API and database

Once data has a home, the API and database need a path to communicate. Start with a user-defined network, then understand bridges, veth pairs, DNS, NAT, and published ports.

## Connect containers with a network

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

## Networking internals: bridge, veth, NAT, DNS, and ports

When the API container talks to PostgreSQL, Docker networking makes the connection possible.

### Network namespace

Each ordinary bridge-networked container gets its own network namespace.

It has its own view of:

- Network interfaces.
- IP addresses.
- Routing table.
- Network sockets.
- Port space.

Two containers can both listen on port 3000 because they have separate network namespaces.

### veth pair and Linux bridge

A veth pair behaves like a virtual Ethernet cable with two ends.

One end is placed in the container's network namespace. The other end connects to a bridge on the host.

~~~text
Task API namespace                    Host network namespace
+------------------+                  +----------------------+
| eth0             |<---- veth pair ->| veth interface       |
| 172.20.0.2       |                  |          |           |
+------------------+                  |          v           |
                                       |    docker bridge     |
Task DB namespace                      |          |           |
+------------------+                  |          v           |
| eth0             |<---- veth pair ->| veth interface       |
| 172.20.0.3       |                  +----------------------+
+------------------+
~~~

Both containers can communicate through the bridge if firewall and network policies allow it.

### Bridge network

Create a network:

~~~bash
docker network create task-network
docker network inspect task-network
~~~

Run containers on it:

~~~bash
docker run -d --name task-db --network task-network postgres:17
docker run -d --name task-api --network task-network task-manager-api:1.0
~~~

A user-defined bridge provides automatic DNS resolution between connected containers.

The API can connect to hostname task-db.

### Why localhost is wrong between containers

Inside the API container:

~~~text
localhost = API container's own network namespace
~~~

Inside the database container:

~~~text
localhost = database container's own network namespace
~~~

Therefore, API-to-database communication uses the database service/container name and its listening port.

### Docker embedded DNS

On user-defined networks, Docker provides embedded DNS resolution.

A container commonly uses 127.0.0.11 as its embedded DNS resolver.

When the API looks up task-db, Docker resolves the service/container name to the appropriate network address.

### Port publishing and NAT

Example:

~~~bash
docker run -d -p 8080:80 nginx
~~~

The browser connects to host port 8080. Docker configures networking rules to forward traffic to port 80 in the container.

~~~text
Browser
   |
   v
Host IP:8080
   |
   v
Docker port publishing / firewall rules
   |
   v
Container IP:80
   |
   v
Nginx
~~~

Port publishing is different from EXPOSE.

- EXPOSE documents a port in image metadata.
- -p publishes a container port through the host.
- -P publishes exposed ports to dynamically assigned host ports.

### Network drivers

| Driver | Main purpose |
|---|---|
| bridge | Communication between containers on one Docker host |
| host | Share the host network namespace; no normal network isolation |
| none | No normal network connectivity |
| overlay | Connect workloads across Docker hosts, commonly with Swarm |
| macvlan | Give containers their own MAC address on a physical network |
| ipvlan | Connect containers through an IP-based interface model |

Macvlan has platform limitations and is not supported in Docker Desktop for Windows or macOS.

### Network isolation as architecture

For a production-style stack, use separate networks:

~~~text
                 Public network
                       |
                 Reverse proxy
                       |
                Application network
                       |
                    API
                       |
                 Database network
                       |
                   Database
~~~

Only publish the reverse proxy or API entry point as required. Keep the database unexposed to the public host network.

---

---

# 14. Compose: describe the complete application

We can now assemble the pieces: API image, database image, persistent volume, and private network. Compose describes this multi-container application declaratively, with configuration and health dependencies.

## Run the complete app with Docker Compose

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

### How Compose networking works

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

### Common Compose commands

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

## Environment variables and configuration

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

## Health checks and startup order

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

---

# 15. A development workflow with bind mounts

The production-style stack is reproducible, but rebuilding for every source edit is slow. Bind mounts solve a different problem: sharing actively changing source files during development.

## Development workflow with bind mounts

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

---

# 16. Image optimization and container security

After the application works, make it efficient and safer. Separate build-time and runtime dependencies, keep secrets out of images, run with least privilege, and understand the isolation boundary.

## Build smaller and safer images

The first Dockerfile is useful for learning, but it can be improved.

### Add a .dockerignore file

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

### Use reproducible dependency installation

Commit `package-lock.json`, then use `npm ci` instead of `npm install` for a repeatable installation from the lockfile.

### Use a multi-stage Dockerfile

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

### Image layers and build cache

Each Dockerfile instruction can create a layer. Docker can reuse unchanged layers during later builds.

That is why we copy dependency manifests and install packages before copying frequently changing source files:

```dockerfile
COPY package*.json ./
RUN npm ci
COPY . .
```

If only `app.js` changes, Docker can often reuse the dependency-installation layer.

### Run as a non-root user

Processes inside a container should run with only the permissions they need.

The `USER node` instruction switches away from root in the official Node image. Ensure the application can read and write only the directories it actually needs.

### Practical security rules

- Use trusted, maintained base images.
- Pin important production dependencies and review image updates.
- Do not copy secrets into images.
- Do not run as root unless required.
- Keep the image small and remove unnecessary packages.
- Scan images for known vulnerabilities.
- Expose only required ports.
- Avoid using `--privileged` unless there is a clear, reviewed need.

---

## Advanced Docker topics

### Build arguments vs environment variables

- `ARG` is available during image build.
- `ENV` is stored as an environment variable in the resulting image/container configuration.

Example:

```dockerfile
ARG NODE_VERSION=22
FROM node:${NODE_VERSION}-alpine
ENV NODE_ENV=production
```

Do not pass secrets through build arguments: build metadata and layers may expose them. Use BuildKit secret mounts for build-time secrets.

### BuildKit and build cache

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

### Multi-platform images with Buildx

A laptop may use ARM64 while a production server uses AMD64. Buildx can build images for multiple target platforms:

```bash
docker buildx create --use
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -t username/task-manager-api:1.0 \
  --push .
```

A multi-platform image tag can point to a manifest that selects the appropriate platform image when pulled.

### Read-only containers and least privilege

For suitable applications, consider:

- Read-only root filesystem.
- Dropping unnecessary Linux capabilities.
- Running as a non-root user.
- Restricting writable paths with temporary filesystems or volumes.
- Avoiding host networking and privileged mode unless required.

These settings need application testing because some processes legitimately need writable temporary directories.

### Docker contexts

A Docker context selects the Docker daemon that the CLI communicates with.

```bash
docker context ls
docker context show
docker context use default
```

This matters when working with multiple Docker environments. Check the active context before running commands that create or delete resources.

### Compose profiles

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

### Cleanup unused resources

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

## Container security and isolation boundaries

A container is isolated, but it is not automatically a complete security boundary.

A container normally shares the host kernel. A kernel vulnerability or excessive privilege can affect the host.

### Main security layers

~~~text
Application
    |
Container user and filesystem permissions
    |
Linux capabilities and seccomp
    |
Namespaces and cgroups
    |
AppArmor / SELinux and kernel controls
    |
Host kernel
    |
Hardware / virtual machine
~~~

### Linux capabilities

Linux capabilities split traditional root privileges into smaller permissions.

A process may need one capability without needing unrestricted root privileges.

For example, a web server may need permission to bind a privileged port but should not receive every root capability.

Drop capabilities that the application does not need.

### Seccomp

Seccomp filters which system calls a process can make.

Docker uses a default seccomp profile in supported configurations. It reduces the system-call surface available to a container.

### AppArmor and SELinux

These are mandatory access-control systems.

They can restrict what processes access even when ordinary Unix file permissions would allow it.

Support and defaults vary by Linux distribution and Docker environment.

### Rootless Docker

Rootless mode runs the Docker daemon and containers without a root-owned daemon.

It uses user namespaces and subordinate UID/GID mappings to reduce the impact of a daemon compromise.

Rootless mode has compatibility and feature limitations, so verify requirements before adopting it.

### Practical container hardening

~~~bash
docker run -d \
  --name hardened-api \
  --read-only \
  --tmpfs /tmp \
  --cap-drop=ALL \
  --security-opt=no-new-privileges \
  --user 10001:10001 \
  --memory=512m \
  --cpus=1.0 \
  task-manager-api:1.0
~~~

This is an illustrative hardening profile, not a command that every application can run unchanged. The application may need specific capabilities, writable paths, or a different user ID.

### Never mount the Docker socket casually

The Docker socket gives access to the Docker Engine API.

A process with broad access to the socket can often create privileged containers or mount host paths. This can effectively grant host-level control.

Do not mount /var/run/docker.sock into an application container unless the use case and trust boundary are understood.

---

---

# 17. Resource limits and runtime controls

Isolation is not only about what a process can see; it is also about how much CPU, memory, and process capacity it can consume.

## Container resource management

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

---

# 18. Image tags and registries

An image becomes useful to a team when it can be named, versioned, and stored centrally. Learn the registry and repository naming model before following the actual transfer.

## Image tags and container registries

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

---

# 19. How image push and pull work

A push does not upload a running container. It publishes image content and metadata; a pull resolves that metadata and downloads only the content the target does not already have.

## How pushing and pulling images really works

This is the missing link between building locally and deploying on a server.

A registry does not receive a running container. It receives image content and metadata.

### Push flow

Suppose we build:

~~~bash
docker build -t username/task-manager-api:1.0 .
docker login
docker push username/task-manager-api:1.0
~~~

Conceptually, the push process is:

1. Docker resolves the registry and repository name.
2. It authenticates with the registry.
3. It prepares the image manifest and referenced content.
4. The registry is checked for blobs it already has.
5. Missing layer blobs are uploaded.
6. The image configuration blob is made available.
7. The manifest is uploaded, connecting the config and layer descriptors.
8. The tag is associated with the pushed manifest or index.

The exact protocol includes registry API requests and blob upload operations.

### Why does Docker not upload every layer every time?

Because image content is content-addressed.

Suppose the base Node image and dependency layer already exist in the registry. A new build only changes the source-code layer.

Docker can reuse existing content and upload only the missing blobs.

~~~text
Local image:
  Base OS layer          [already in registry]
  Node runtime layer     [already in registry]
  Dependencies layer     [already in registry]
  New source layer       [not in registry]

Push:
  Reuse existing content
  Upload new source layer
  Publish updated manifest
~~~

This is one of the biggest benefits of immutable, reusable layers.

### Pull flow

On the production server:

~~~bash
docker pull username/task-manager-api:1.0
~~~

Conceptually:

1. Contact the registry.
2. Resolve the tag to a manifest or image index.
3. Select the platform-specific manifest if an index is used.
4. Download the configuration and missing layer blobs.
5. Verify content using digests.
6. Store and unpack the image content using the configured image store and snapshotter.
7. Make the image available for container creation.

If the server already has some identical layers, it does not need to download them again.

### Deploying is not the same as pushing

Push:

~~~text
Developer machine -> Registry
~~~

Pull:

~~~text
Production machine <- Registry
~~~

Run:

~~~text
Production image -> Container process
~~~

The registry stores images. The target Docker Engine creates and runs containers from those images.

### Why image size matters

Smaller images generally mean:

- Faster uploads.
- Faster downloads.
- Less registry storage.
- Faster deployment and rollback.
- Less unnecessary software in the runtime environment.

Use multi-stage builds, smaller trusted base images, .dockerignore, and layer-cache optimization.

---

---

# 20. OCI manifests, digests, and multi-platform images

Tags are convenient names, but production needs content identity and platform selection. OCI manifests, indexes, and digests explain how the same tag can serve different CPU architectures.

## Registries, manifests, tags, digests, and multi-platform images

### Registry and repository

A registry is a service that stores and distributes container artifacts.

Examples:

- Docker Hub.
- GitHub Container Registry.
- Amazon Elastic Container Registry.
- Google Artifact Registry.
- Azure Container Registry.
- Self-hosted OCI-compatible registries.

A repository is a named collection of related images inside a registry.

Example:

~~~text
docker.io/username/task-manager-api:1.0
|        |        |                 |
registry owner    repository       tag
~~~

### Tag vs digest

~~~bash
docker pull nginx:latest
docker pull nginx@sha256:REPLACE_WITH_REAL_DIGEST
~~~

A tag is a mutable pointer. A digest identifies exact content.

If a publisher moves the latest tag, a later pull can retrieve different content.

For production, use controlled version tags and preferably pin the exact digest in deployment definitions.

### OCI image structure

The Open Container Initiative (OCI) defines interoperable formats for container images and runtime bundles.

A simplified OCI image structure:

~~~text
Image index (optional)
       |
       +---- linux/amd64 manifest
       |          |
       |          +---- config descriptor
       |          +---- filesystem layer descriptors
       |
       +---- linux/arm64 manifest
                  |
                  +---- config descriptor
                  +---- filesystem layer descriptors
~~~

The manifest describes the image configuration and layer blobs. The index can reference different platform manifests.

### Multi-platform images

A developer laptop may use ARM64 while a cloud server uses AMD64.

Build for both:

~~~bash
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -t username/task-manager-api:1.0 \
  --push .
~~~

When pulling the tag, the client selects the matching platform image from the index.

A multi-platform image is not one binary that runs everywhere. It is a collection of platform-specific image manifests under a shared index.

### Inspect platform support

~~~bash
docker buildx imagetools inspect username/task-manager-api:1.0
docker image inspect username/task-manager-api:1.0
~~~

Be careful with native dependencies. A Node package containing native binaries may need to be built for each target architecture.

---

---

# 21. Daemon configuration, contexts, and remote Engines

So far the CLI has controlled the local Engine. Contexts make the client-server boundary explicit and let the same CLI target a remote Engine safely.

## Docker daemon configuration, contexts, and remote engines

### Docker daemon configuration

On a typical Linux Engine installation, daemon configuration can be stored in:

~~~text
/etc/docker/daemon.json
~~~

Example:

~~~json
{
  "log-driver": "local",
  "live-restore": true
}
~~~

The supported settings depend on Engine version and platform. Validate configuration and restart/reload the daemon according to the relevant setting.

Docker Desktop has its own settings interface and managed environment; do not assume Linux host paths apply directly to it.

### Docker contexts

A context tells the Docker CLI which Docker Engine endpoint to use.

~~~bash
docker context ls
docker context show
docker context inspect default
docker context use default
~~~

A context can target:

- Local Docker Desktop.
- A local Linux Engine.
- A remote Docker Engine over a secure connection.
- Other configured endpoints.

Always check the active context before deleting resources or deploying.

### Remote Docker Engine

The CLI and daemon do not need to run on the same machine.

~~~text
Developer laptop
  Docker CLI
      |
      | Secure Docker API connection
      v
Remote server
  dockerd
      |
      v
  Containers
~~~

Do not expose an unauthenticated Docker TCP API to the public internet. Use secure transport and tightly controlled access.

### Live restore and daemon lifecycle

The daemon and container process lifecycle are related but not identical.

Docker's live-restore option can allow containers to continue running during certain daemon outages or restarts, depending on configuration and supported conditions.

It does not mean containers survive a host reboot without an appropriate restart policy and service management.

---

---

# 22. From Compose to Swarm and Kubernetes

Compose describes an application on an Engine. When workloads must be scheduled and maintained across machines, orchestration systems solve a larger problem.

## Compose, Swarm, Kubernetes, and orchestration

These tools solve different levels of the deployment problem.

### Docker Compose

Compose describes a multi-container application on a Docker Engine.

It is useful for:

- Local development.
- Integration testing.
- Single-host deployments.
- Reproducible application environments.

Compose is not a full multi-node scheduler.

### Docker Swarm

Swarm is Docker's native clustering and orchestration mode.

It can manage:

- Multiple Docker nodes.
- Replicated services.
- Desired service state.
- Service updates and rollback.
- Overlay networks.
- Service discovery and load balancing.

A Swarm service describes the desired number and configuration of task replicas. Swarm tries to maintain that desired state.

Example:

~~~bash
docker swarm init
docker service create --name task-api --replicas 3 -p 3000:3000 username/task-manager-api:1.0
docker service ls
docker service ps task-api
docker service scale task-api=5
~~~

This requires a Swarm manager node and an appropriate cluster setup. Do not run it as if it were just another local Compose command.

### Kubernetes

Kubernetes is a separate container orchestration platform.

It provides:

- Scheduling across nodes.
- Deployments and ReplicaSets.
- Services and service discovery.
- ConfigMaps and Secrets.
- Persistent volumes and claims.
- Health probes.
- Autoscaling.
- Rollout and rollback controls.

Kubernetes does not require Docker Engine as its container runtime. It commonly uses containerd or CRI-O through the Container Runtime Interface.

### Comparison

| Capability | Compose | Swarm | Kubernetes |
|---|---|---|---|
| Main scope | Multi-container app | Docker cluster | General cluster orchestration |
| Multi-node scheduling | No | Yes | Yes |
| Desired replica count | Limited/manual | Yes | Yes |
| Service discovery | Yes, project network | Yes | Yes |
| Rolling deployments | Limited | Yes | Yes |
| Ecosystem | Simple and focused | Docker-native | Large ecosystem |
| Typical use | Local development and single host | Simpler Docker cluster | Production platforms and complex workloads |

Do not learn Kubernetes as a replacement for understanding containers. Kubernetes builds on the same image, runtime, networking, and storage fundamentals.

---

---

# 23. Production delivery and operations

Now connect the complete lifecycle: build once, test and scan the image, push it, deploy by digest, observe health, and roll back safely when necessary.

## Production lifecycle: CI/CD, observability, and operations

A developer's job does not end when an image builds.

A production image needs a controlled path from source code to deployment.

### Typical delivery pipeline

~~~mermaid
flowchart TD
    A["Git commit / pull request"] --> B["CI tests and lint"]
    B --> C["BuildKit image build"]
    C --> D["Image scan and SBOM"]
    D --> E["Tag and sign image"]
    E --> F["Push to registry"]
    F --> G["Deploy by immutable digest"]
    G --> H["Health checks and smoke tests"]
    H --> I["Monitor and roll back if required"]
~~~

### Build once, promote the same artifact

Avoid rebuilding a different image for every environment if the goal is to deploy the exact tested artifact.

A common pattern:

1. Build image from a commit.
2. Test that image.
3. Scan and attest it.
4. Push it to a registry.
5. Promote the same image digest from staging to production.
6. Roll back to a previously known digest if required.

Configuration changes by environment; the application artifact remains consistent.

### Logging

Containers commonly send application logs to stdout and stderr.

Docker logging drivers collect or route these logs.

Commands:

~~~bash
docker logs task-api
docker logs --tail=100 -f task-api
docker inspect --format '{{.HostConfig.LogConfig.Type}}' task-api
~~~

In production, configure log retention, rotation, collection, and centralized search.

### Metrics and health

Monitor:

- CPU and memory.
- Container restarts and exit codes.
- Request latency and error rate.
- Database connections and query latency.
- Disk and volume usage.
- Network traffic.
- Deployment health.

A process being alive does not prove the application is ready to serve traffic.

Use health checks and application-level telemetry.

### Restart policies

~~~bash
docker run -d --restart unless-stopped nginx
~~~

Common policies:

- no
- on-failure
- always
- unless-stopped

Restart policies are not a replacement for a proper supervisor, orchestration platform, or application-level recovery strategy.

### Rollback

A simple rollback strategy is to retain known-good image versions or digests and redeploy the previous one.

Never assume that rolling back an application image also rolls back database schema changes. Database migrations need their own compatibility and recovery plan.

---

---

# 24. Troubleshooting checklist

Use this checklist after learning the architecture. Diagnose failures by locating the layer where they occur: build, image, process, storage, network, or orchestration.

## Troubleshooting checklist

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

---

# 25. Hands-on Docker internals lab

The concepts become useful when you can verify them. Use these commands against the Task Manager stack and compare what Docker reports with the architecture described above.

## Docker internals lab: inspect the Task Manager stack

The goal of this lab is to connect the theory to real Docker output.

### Inspect Engine components

~~~bash
docker version
docker info
docker context ls
docker context show
~~~

Observe:

- Client version.
- Server version.
- Operating system and architecture.
- Container runtime.
- Storage backend / driver.
- Available resources.
- Active context.

### Inspect image layers

~~~bash
docker image history task-manager-api:1.0
docker image inspect task-manager-api:1.0
docker image inspect --format '{{json .RootFS.Layers}}' task-manager-api:1.0
~~~

Questions:

1. Which layers came from the base image?
2. Which operation added application dependencies?
3. Which operations only changed image metadata?
4. Which layer is likely to change when app.js changes?

### Compare two containers from one image

~~~bash
docker run -d --name api-a task-manager-api:1.0
docker run -d --name api-b task-manager-api:1.0
docker ps --size
docker diff api-a
docker diff api-b
~~~

Create a file in one container:

~~~bash
docker exec api-a sh -c "echo hello > /tmp/example.txt"
docker diff api-a
docker diff api-b
~~~

Observe that the containers have separate writable state.

Remove them:

~~~bash
docker rm -f api-a api-b
~~~

### Inspect networks

~~~bash
docker network ls
docker network inspect task-network
docker inspect task-api
~~~

Find the container's IP address and attached network.

### Inspect volumes

~~~bash
docker volume ls
docker volume inspect task-db-data
~~~

Check that the database mount is attached to the expected path.

### Inspect process and resource behavior

~~~bash
docker top task-api
docker stats task-api
docker inspect task-api
~~~

Compare the process running inside the container with the host process view. On Docker Desktop, remember that Linux containers run inside the managed Linux environment.

### Watch a push

~~~bash
docker image inspect username/task-manager-api:1.0
docker push username/task-manager-api:1.0
~~~

Observe which layers are reported as already existing and which are pushed.

Change only app.js, rebuild, and push a new tag. Compare the output.

---

---

# 26. Quick revision and the complete mental model

Finish by connecting each capability to the problem it solves. This is the map to revisit when designing or debugging a real application.

## Quick revision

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



---

## Architecture decision guide and final mental model

### Which Docker capability solves which problem?

| Problem | Docker capability |
|---|---|
| Same runtime on every developer machine | Images |
| Repeatable application packaging | Dockerfile |
| Fast rebuilds | BuildKit cache |
| Avoid downloading common layers again | Layer sharing and content addressing |
| Run multiple isolated application instances | Containers |
| Preserve database files | Volumes |
| Share source code during development | Bind mounts |
| Connect API and database | Networks and embedded DNS |
| Manage a multi-container application | Docker Compose |
| Publish an application artifact | Registry |
| Limit CPU and memory | Cgroups / resource constraints |
| Restrict process visibility | Namespaces |
| Reduce runtime privileges | Capabilities, seccomp, user mapping |
| Build for ARM and AMD64 | Buildx / multi-platform images |
| Run services across multiple Docker hosts | Swarm or another orchestrator |

### The full Docker architecture

~~~mermaid
flowchart TB
    SRC["Application source + Dockerfile"] --> BK["BuildKit"]
    BK --> CACHE["Build cache / LLB"]
    BK --> IMG["OCI image: config + layers"]
    IMG <--> REG["Container registry"]
    REG --> PULL["Pull image on target host"]
    PULL --> STORE["Image store / snapshotter"]
    CLI["Docker CLI / Compose"] --> API["Docker Engine API"]
    API --> D["dockerd"]
    D --> STORE
    D --> NET["Networks / DNS / port publishing"]
    D --> VOL["Volumes / mounts"]
    D --> CT["containerd"]
    CT --> SHIM["containerd shim"]
    SHIM --> R["runc / OCI runtime"]
    R --> K["Linux kernel"]
    K --> NS["Namespaces"]
    K --> CG["Cgroups"]
    K --> FS["Filesystem / mounts"]
    K --> PROC["Application process"]
    NET --> PROC
    VOL --> PROC
~~~

### Remember the responsibility boundaries

- Dockerfile: describes how to build an image.
- BuildKit: executes and caches build operations.
- Image: immutable application filesystem and configuration.
- Registry: distributes image content.
- Docker CLI: sends requests.
- dockerd: manages Docker Engine resources.
- containerd: manages image and container lifecycle internals.
- runc: creates the isolated process using the OCI runtime model.
- Linux kernel: enforces isolation, resource controls, filesystem and networking.
- Compose: defines a multi-container application.
- Swarm / Kubernetes: orchestrate workloads across machines.

### Final mental model

Docker is not just a command that runs code.

It is a complete workflow and set of components for:

1. Building reproducible artifacts.
2. Packaging them as reusable images.
3. Distributing images through registries.
4. Starting isolated processes from those images.
5. Connecting processes through networks.
6. Persisting application data independently.
7. Controlling resource usage and security.
8. Observing, updating, and operating workloads.

If you understand the boundaries between these components, Docker stops feeling like a collection of commands and starts making architectural sense.

---

---

# 27. Official references

Use the official documentation for details that depend on Engine version, operating system, storage backend, or runtime implementation.

## Official references

Use these official references when going deeper or checking version-specific behavior.

## Docker architecture and runtime

- [Docker Engine overview](https://docs.docker.com/engine/)
- [Docker daemon reference](https://docs.docker.com/reference/cli/dockerd/)
- [Docker Engine security](https://docs.docker.com/engine/security/)
- [Alternative container runtimes](https://docs.docker.com/engine/daemon/alternative-runtimes/)
- [OCI Runtime Specification](https://github.com/opencontainers/runtime-spec)

## Images, layers, and builds

- [Docker image layers and storage drivers](https://docs.docker.com/engine/storage/drivers/)
- [OverlayFS storage driver](https://docs.docker.com/engine/storage/drivers/overlayfs-driver/)
- [Containerd image store](https://docs.docker.com/engine/storage/containerd/)
- [How image layers and build cache work](https://docs.docker.com/learn/content/how-image-layers-and-the-build-cache-work/)
- [BuildKit](https://docs.docker.com/build/buildkit/)
- [Build cache invalidation](https://docs.docker.com/build/cache/invalidation/)
- [Build cache optimization](https://docs.docker.com/build/cache/optimize/)
- [OCI Image Specification](https://github.com/opencontainers/image-spec)

## Storage and networking

- [Docker storage overview](https://docs.docker.com/engine/storage/)
- [Volumes](https://docs.docker.com/engine/storage/volumes/)
- [Bind mounts](https://docs.docker.com/engine/storage/bind-mounts/)
- [Networking overview](https://docs.docker.com/engine/network/)
- [Network drivers](https://docs.docker.com/engine/network/drivers/)
- [Bridge networking](https://docs.docker.com/engine/network/drivers/bridge/)
- [Overlay networking](https://docs.docker.com/engine/network/drivers/overlay/)

## Security and operations

- [Rootless mode](https://docs.docker.com/engine/security/rootless/)
- [Resource constraints](https://docs.docker.com/engine/containers/resource_constraints/)
- [Docker Desktop documentation](https://docs.docker.com/desktop/)
- [Docker Compose documentation](https://docs.docker.com/compose/)
- [Docker Swarm mode](https://docs.docker.com/engine/swarm/)

**Version note:** Docker's storage and runtime internals evolve. In particular, distinguish classic storage drivers such as overlay2 from the containerd image store and snapshotters. Use docker info and the official documentation for the exact version installed on your machine.

---

