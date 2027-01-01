# What is a Container?

## <img src="https://cdn-icons-png.flaticon.com/512/8592/8592294.png" width="10%"/> Overview

---

A **container** is a **process (or group of processes) isolated by the operating system** and started from a package that carries everything it needs: code, runtime, libraries and default settings. That package is called an **image**. The same image runs on a laptop, a CI server or a production cluster, provided the host has a compatible kernel and CPU architecture.

```mermaid
flowchart LR
    subgraph I[Image - the package]
        direction TB
        A[Your code] ~~~ R[Runtime<br/>Java, Node.js, Python]
        R ~~~ L[System libraries]
        L ~~~ S[Default settings]
    end
    I -->|start| C1[Container<br/>on a laptop]
    I -->|start| C2[Container<br/>on a CI server]
    I -->|start| C3[Container<br/>in production]
```

**Reading the diagram:** the image on the left holds everything the app needs. Starting it creates a **container**, which is the running, isolated process. The same image can be started many times and in different places, and each container is independent of the others.

A container is **not a small virtual machine**. A VM virtualizes the hardware and boots its own operating system. A container **shares the host's [kernel](operating-system.md)** and only gets its own *view* of the system, so it starts faster and uses less memory, but is less strongly isolated:

| | **Virtual Machine** | **Container** |
|---|---|---|
| **What is virtualized** | Hardware | The operating system's view (processes, network, files) |
| **Kernel** | One per VM | Shared with the host |
| **Typical startup** | Tens of seconds | Under a second, plus the app's own startup |
| **Typical size** | GBs | MBs to hundreds of MBs |
| **Density per host** | Tens | Hundreds |
| **Isolation** | Strong (hypervisor) | Weaker (a kernel bug can affect every container) |

The two are often combined: in most clouds, containers run **inside** VMs, which adds a stronger boundary between customers.

**Does a container always need Linux?** A **Linux container** does, and that is what people almost always mean by "container". It brings the app, libraries and tools, but **not a kernel**, so it uses the one on the machine where it runs. If that kernel isn't Linux, a VM has to provide one:

| Where you run it | Is a VM needed? | Why |
|---|---|---|
| **Linux** | No | The container uses the host's Linux kernel directly (Docker Desktop uses a VM even here, but Docker Engine doesn't) |
| **macOS** | Yes | macOS has a different kernel (XNU) |
| **Windows** | Yes, usually WSL 2 | Windows has a different kernel (NT) |

You don't create this VM yourself, because tools like Docker Desktop do it for you. What you may notice is slower access to files shared between your computer and the container. The exception is **Windows containers**, which run Windows apps on a Windows kernel and are much less common.

#### Essential knowledge: Namespaces and Cgroups

The Linux kernel has no single "container" object. Containers are built mainly from two kernel features, plus a separate root filesystem:

| Feature | Question it answers | What it controls |
|---|---|---|
| **Namespaces** | What can this process **see**? | Process IDs, network interfaces, mounts, hostname, users |
| **Cgroups** (control groups) | How much can this process **use**? | CPU, memory, disk I/O, number of processes |

Runtimes such as Docker also limit what the process may **do**, by dropping some of root's privileges (**capabilities**) and blocking risky system calls (**seccomp**).

**The basic idea:** a container is a normal process that has been given a private view (namespaces) and a budget (cgroups). You can confirm it on a Linux host, where the containerized process appears in the ordinary process list:

```bash
docker run -d --name web --memory=256m --cpus=0.5 nginx

docker exec web cat /proc/1/comm   # inside: nginx is PID 1
ps -ef | grep nginx                # on the host: same process, with a different PID
```

What happens at the limit depends on the resource:

- **Memory**: if the container goes over its limit and nothing can be reclaimed, the kernel kills a process in it (**OOMKilled**, usually exit code 137).
- **CPU**: the container is **throttled**. It gets slower, but it isn't killed.

> **Analogy — an apartment building.** Tenants share the structure and the plumbing (the kernel). Walls stop them from seeing each other (namespaces), and individual meters cap their water and power (cgroups). A VM is a detached house: more private, but each one needs its own foundation.

A container describes **how a box is packaged and run**, not what the box does. A [server](../components/server.md), a [worker](../components/worker.md) or a [cache](../components/cache.md) can each run in one.

#### Essential knowledge: Server and Worker

Two kinds of program appear in most examples below. A **server** waits for requests and replies right away. A **worker** does jobs **in the background**, usually taking them from a queue:

| | **Server** | **Worker** |
|---|---|---|
| **Gets work from** | Client requests | Usually a queue or a schedule |
| **Is someone waiting?** | Yes, for the response | Usually not |
| **Typical work** | Login, product search | Emails, reports, video processing |
| **Add more containers when** | There are too many requests | The queue keeps growing |

For example, a user asks for a large report. The API puts a job in the queue and immediately replies "we're preparing it". A worker picks up the job, spends **2 minutes** generating the file and marks it as done. Without the worker, the user would wait those 2 minutes for a response, and the request would probably time out.

**Do more workers reduce the job time?** Partly. They finish the **whole queue** sooner, but they don't make a **single job** faster. With jobs that take 2 minutes each:

| | **1 worker** | **5 workers** |
|---|---|---|
| **One job** | 2 min | 2 min |
| **10 jobs in the queue** | 20 min | 4 min |

- **To speed up one job**, split it into parts that run at the same time. For example, a 12-month report can become 12 smaller jobs, plus a final step that joins the results.
- **There is a limit**: if all workers depend on the same database or API, adding more only moves the wait there, and can even overload it.

> **Analogy — a restaurant.** The waiter (server) takes your order and answers you. The cook (worker) picks up the order tickets and prepares the food. More cooks shorten the **line of tickets**, not the cooking time of one dish. A single order gets faster only if it can be split, with one cook on the steak and another on the salad. And if the kitchen has only one oven (the shared database), extra cooks just wait for it.

Don't confuse these with **Nginx or Gunicorn workers**, which are processes a server starts to handle requests in parallel, as covered in [concurrency and parallelism](concurrency-and-parallelism.md).

---

### <img src="https://cdn-icons-png.flaticon.com/512/7963/7963858.png" width="80"/> Introduction

Containers became popular as an answer to *"it works on my machine"*. Without them, an app depends on whatever is installed on each server: the Java version, a system library, a certificate bundle. With them, those dependencies travel with the app and are fixed at build time.

The life cycle has three steps: **build** an image, **ship** it to a registry, **run** it as a container.

```mermaid
flowchart LR
    D[Dockerfile<br/>+ source code] -->|build| I[Image<br/>shop-api:1.4.0]
    I -->|push| R[(Registry)]
    R -->|pull| H1[Staging host]
    R -->|pull| H2[Production host]
    H1 -->|run| C1[Container]
    H2 -->|run| C2[Container 1]
    H2 -->|run| C3[Container 2]
```

**Reading the diagram:** the image is built **once** and pushed to a registry. Staging and production pull that same image, and one image can start many containers. Only the values around it change, as described in [config & secrets](../components/config-secrets.md).

Two practices shape how systems are designed around containers:

- **Treat them as immutable**: you don't patch a running application container. You build a new image and replace the old containers.
- **Treat them as ephemeral**: a container can be stopped, moved or replaced at any time. Files written to its own layer disappear when it is removed, so data that matters belongs in a [volume](../components/volume.md), a [database](../components/database.md) or [object storage](../components/object-storage.md).

---

### <img src="https://cdn-icons-png.flaticon.com/512/5557/5557844.png" width="80"/> Why use it?

- **Consistency**: the artifact tested in CI is the same one that runs in production.
- **Fast scaling**: a new replica takes seconds once the image is on the host, instead of waiting for a VM to boot.
- **Better use of hardware**: many services share one machine, each with its own CPU and memory limits.
- **Dependency isolation**: Java 11 and Java 21 services run side by side without conflict.
- **Simple rollback**: going back means running the previous image tag.
- **Portability**: images follow the **OCI** standard, so one built with Docker also runs on containerd, Podman or Kubernetes.

---

### <img src="https://cdn-icons-png.flaticon.com/512/16682/16682307.png" width="80"/> Types

The types below differ in **what runs inside** and **how strong the isolation is**:

| Type | Runs | Kernel | Examples | Best indicated for |
|---|---|---|---|---|
| **Application Container** | One application | Shared with the host | Docker, Podman, containerd | APIs, workers, most services |
| **System Container** | A full OS userland with many services | Shared with the host | LXC, Incus | Replacing lightweight VMs |
| **Sandboxed Container** | One application behind an extra barrier | Separate or intercepted | gVisor, Kata Containers | Untrusted or multi-tenant code |

#### <img src="https://cdn-icons-png.flaticon.com/512/4902/4902644.png" width="60"/> Type 1 — Application Container

The most common type, and what people usually mean by "container". It packages **one application** and lives exactly as long as that application's main process: when the process exits, the container stops.

##### <img src="https://cdn-icons-png.flaticon.com/512/7527/7527144.png" width="40"/> How it works?

```mermaid
flowchart TB
    subgraph Host[Host machine]
        subgraph A[Container A]
            PA[shop-api<br/>Java 21]
        end
        subgraph B[Container B]
            PB[billing-api<br/>Java 11]
        end
        subgraph C[Container C]
            PC[email-worker<br/>Python]
        end
        K[Shared Linux kernel<br/>namespaces + cgroups]
        PA --> K
        PB --> K
        PC --> K
    end
```

**Reading the diagram:** three applications with incompatible runtimes share one host. Each sees only its own files, processes and network, while all of them make system calls to the **same kernel**.

---

> **Analogy — shipping containers.** Ports don't care whether a container holds shoes or motorcycles, because every crane and truck handles the same standard box. In the same way, the platform starts, stops and moves any image without knowing what is inside.

##### <img src="https://cdn-icons-png.flaticon.com/512/6404/6404564.png" width="40"/> Use Cases

- Stateless APIs and microservices behind a [load balancer](../components/loadbalance.md).
- Queue consumers and scheduled jobs.
- Reproducible CI builds and local development environments.

##### <img src="https://cdn-icons-png.flaticon.com/512/6675/6675847.png" width="40"> Limitations

- The shared kernel makes isolation weaker than a VM's, especially if the container runs as **root** or in privileged mode.
- Linux containers need a Linux kernel. On macOS and Windows, Docker Desktop runs them inside a VM. On Windows, that VM is usually **WSL 2** (Windows Subsystem for Linux), which includes a real Linux kernel.
- Stateful workloads need extra care with volumes, backups and placement.

---

> **Scenario — jobs cut off on every deploy.** An export worker's Dockerfile uses `CMD ./start.sh`, so a shell becomes PID 1 and doesn't forward the stop signal (`SIGTERM`) to the app. On each deploy the worker carries on as if nothing happened, even picking up new jobs, until the grace period ends (**30 s** by default in Kubernetes) and it is force-killed mid-job. Using `exec` in the script, with the exec form `CMD ["./start.sh"]`, lets the signal reach the app. The app must also **handle** it: stop taking new work, finish the current job and exit before the grace period ends.

#### <img src="https://cdn-icons-png.flaticon.com/512/4902/4902644.png" width="60"/> Type 2 — System Container

A container that behaves like a **complete Linux machine**. It runs an init system (such as `systemd`), several services, SSH and user accounts, but still shares the host's kernel. It is usually long-lived and updated in place, much like a VM.

##### <img src="https://cdn-icons-png.flaticon.com/512/7527/7527144.png" width="40"/> How it works?

```mermaid
flowchart TB
    subgraph Host[Host machine]
        subgraph SC[System container - Debian userland]
            I[init / systemd] --> S1[sshd]
            I --> S2[cron]
            I --> S3[legacy app]
        end
        K[Shared Linux kernel]
        SC --> K
    end
```

**Reading the diagram:** the first process is an init system that starts and supervises several services, instead of a single application. No second kernel boots, so the container is lighter than a VM doing the same job.

---

> **Analogy — a furnished apartment vs. a hotel room.** An application container is a hotel room: used for one purpose, then reset. A system container is an apartment: you move in, install things and stay.

##### <img src="https://cdn-icons-png.flaticon.com/512/6404/6404564.png" width="40"/> Use Cases

- Moving legacy apps that expect a full operating system.
- Development or lab machines that are cheaper than VMs.
- High-density Linux hosting.

##### <img src="https://cdn-icons-png.flaticon.com/512/6675/6675847.png" width="40"> Limitations

- Changes made in place cause **configuration drift**, the problem immutable images avoid.
- It can't run a different kernel from the host's.
- It fits poorly with Kubernetes-style platforms, which expect application containers.

---

> **Scenario — consolidating old VMs.** A team runs **20** small Linux VMs, each using about **500 MB** of RAM just for its operating system, or roughly **10 GB** in total. As system containers at around **50 MB** of overhead each, the same machines need about **1 GB**, with no application rewrite.

#### <img src="https://cdn-icons-png.flaticon.com/512/4902/4902644.png" width="60"/> Type 3 — Sandboxed Container

An application container with an **extra barrier between it and the host kernel**. It uses the same images and tools, but a kernel exploit inside the container no longer reaches the host directly. There are two main approaches:

- **User-space kernel** (gVisor): system calls are intercepted and handled by a separate program.
- **Lightweight VM** (Kata Containers): each container or [pod](../components/kubernetes.md) (a small group of containers) gets its own small VM and kernel.

##### <img src="https://cdn-icons-png.flaticon.com/512/7527/7527144.png" width="40"/> How it works?

```mermaid
flowchart LR
    subgraph G[gVisor]
        A1[App] -->|system call| U[User-space kernel]
    end
    subgraph Kt[Kata Containers]
        A2[App] -->|system call| GK[Guest kernel<br/>in a small VM]
    end
    U -->|few, filtered calls| HK[Host kernel]
    GK -->|via hypervisor| HK
```

**Reading the diagram:** in both cases the app talks to something **other than the host kernel**. gVisor answers most calls itself and passes only a restricted set to the host. Kata gives the app a real kernel of its own, separated from the host by a hypervisor.

---

> **Analogy — a bank teller's window.** In a regular container, customers walk up to the vault, and rules limit what they may touch. In a sandbox, they speak to a teller behind glass, who handles the request for them.

##### <img src="https://cdn-icons-png.flaticon.com/512/6404/6404564.png" width="40"/> Use Cases

- Running code submitted by users, such as online judges, notebooks and CI runners.
- Executing code generated by AI agents.
- Platforms where different customers share the same hosts.

##### <img src="https://cdn-icons-png.flaticon.com/512/6675/6675847.png" width="40"> Limitations

- Extra overhead: slower system calls and I/O (gVisor), or more memory and startup time (Kata).
- Some system calls or devices may not be supported.
- VM-based sandboxes need hardware virtualization, which some cloud instances don't expose.

---

> **Scenario — an AI agent that runs Python.** An assistant executes code written by a model for **1,000** users. In regular containers, one kernel exploit could expose every session on that host. With a sandbox per session, plus no network access, a **512 MB** memory limit and a **30 s** timeout, a malicious script is far more likely to stay contained in its own session.

---

For most services, start with **application containers**. Use sandboxes when you don't trust the code, and system containers when the software needs a whole operating system.

---

### <img src="https://cdn-icons-png.flaticon.com/512/2299/2299623.png" width="80"/> Components

These are the parts that take a container from source code to production: the **image** is the package, the **registry** distributes it, the **runtime** starts it, and the **orchestrator** manages many of them.

#### <img src="https://cdn-icons-png.flaticon.com/512/2581/2581930.png" width="60"/> Component 1 — Image

A **read-only template** containing the app's filesystem and startup command. It is made of **layers**, each holding the file changes from a build step. Layers are identified by a hash of their content, so they can be cached and shared between images.

##### <img src="https://cdn-icons-png.flaticon.com/512/7527/7527144.png" width="40"/> How it works?

```dockerfile
# Stage 1: build, with compilers and dev tools
FROM node:22 AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build && npm prune --omit=dev

# Stage 2: runtime, with only what is needed to run
FROM node:22-slim
WORKDIR /app
COPY --from=build /app/package.json ./
COPY --from=build /app/node_modules ./node_modules
COPY --from=build /app/dist ./dist
USER node
CMD ["node", "dist/server.js"]
```

List `node_modules`, `.git` and `.env` in a `.dockerignore` file. Otherwise, `COPY . .` can overwrite the clean install with your local one and bring secrets into the build.

```mermaid
flowchart BT
    L1[Base layers: node:22-slim<br/>read-only] --> L2[Dependencies<br/>read-only]
    L2 --> L3[Application code<br/>read-only]
    L3 --> W1[Container 1<br/>writable layer]
    L3 --> W2[Container 2<br/>writable layer]
```

**Reading the diagram:**

1. **Shared layers**: both containers use the same read-only layers, which are stored once on the host.
2. **Writable layer**: each container gets a thin layer of its own. Changing a file copies it there first (**copy-on-write**).
3. **Order matters** (see the Dockerfile above): `package*.json` is copied before the source code, so a code change reuses the cached `npm ci` step.

---

> **Analogy — transparent sheets on a projector.** Each sheet adds something to the drawing, and you see the stack as one picture. A container adds a blank sheet on top: you can draw on it, but the sheets below never change.

##### <img src="https://cdn-icons-png.flaticon.com/512/6404/6404564.png" width="40"/> Use Cases

- Packaging a service with its exact dependencies.
- Sharing a company-wide base image that already has certificates and security patches.
- Multi-stage builds that leave compilers out of production.

##### <img src="https://cdn-icons-png.flaticon.com/512/6675/6675847.png" width="40"> Limitations

- **Secrets stay in the layers**: deleting a file in a later step doesn't remove it from the earlier one.
- Images age: vulnerabilities found after the build remain until you rebuild.
- Images are built per CPU architecture, so an `amd64` image doesn't run natively on `arm64`.

---

> **Scenario — a one-line change that takes 5 minutes.** A Dockerfile runs `COPY . .` before installing dependencies, so any code change invalidates the cache and reinstalls everything: **5 minutes** per build. Copying only the dependency files first brings it down to about **30 s**. At 40 builds a day, that saves around **3 hours** of CI time daily.

#### <img src="https://cdn-icons-png.flaticon.com/512/2581/2581930.png" width="60"/> Component 2 — Registry

The **store that images are pushed to and pulled from**. Examples are Docker Hub, Amazon ECR, GitHub Container Registry and Harbor. An image is referenced in one of two ways:

| Reference | Example | Can it change? |
|---|---|---|
| **Tag** | `shop-api:1.4.0` | Yes, a tag can be moved to another image |
| **Digest** | `shop-api@sha256:9f2c…` | No, it identifies the exact content |

##### <img src="https://cdn-icons-png.flaticon.com/512/7527/7527144.png" width="40"/> How it works?

```mermaid
sequenceDiagram
    participant CI as CI pipeline
    participant R as Registry
    participant H as Production host
    CI->>R: push shop-api:1.4.0
    R->>R: store new layers, scan for vulnerabilities
    H->>R: request manifest for shop-api:1.4.0
    R-->>H: manifest (list of layer digests)
    H->>R: download only the missing layers
    R-->>H: layers
    Note over H: verify hashes, start container
```

**Reading the diagram:**

1. **Push**: CI uploads the image, skipping layers the registry already has. Many registries can scan it for known vulnerabilities.
2. **Manifest**: the host first asks which layers the image is made of.
3. **Pull**: it downloads only the layers it doesn't have, then checks them against their hashes.

---

> **Analogy — a library with numbered editions.** A tag is a label on the shelf saying "current edition", which the librarian can move. A digest is the fingerprint of one specific printing.

##### <img src="https://cdn-icons-png.flaticon.com/512/6404/6404564.png" width="40"/> Use Cases

- Distributing one build to every environment and region.
- Controlling who can publish and who can deploy.
- Keeping previous versions available for rollback.

##### <img src="https://cdn-icons-png.flaticon.com/512/6675/6675847.png" width="40"> Limitations

- If it is unavailable, hosts without a cached image can't start new containers.
- Public registries may limit the number of pulls and can host malicious images.
- Storage grows with every build unless old images are cleaned up.

---

> **Scenario — the `latest` surprise.** Three replicas run `shop-api:latest`. A host fails at night and the replacement pulls `latest`, which now points to an untested build. Two replicas run the old version and one runs the new, and **a third** of requests fail. Deploying by unique version or digest prevents this.

#### <img src="https://cdn-icons-png.flaticon.com/512/2581/2581930.png" width="60"/> Component 3 — Container Runtime

The software that **turns an image into a running process**. It usually has two levels:

- **High-level** (containerd, CRI-O): pulls images, prepares the filesystem and manages the life cycle.
- **Low-level** (runc, or `runsc` for gVisor): asks the kernel to create the isolated process.

##### <img src="https://cdn-icons-png.flaticon.com/512/7527/7527144.png" width="40"/> How it works?

```mermaid
sequenceDiagram
    participant U as Docker / Kubernetes
    participant C as containerd
    participant R as runc
    participant K as Linux kernel
    U->>C: run shop-api:1.4.0 (512 MB, 1 CPU)
    C->>C: pull image, stack layers, add writable layer
    C->>R: create container from this spec
    R->>K: create namespaces, set cgroup limits
    R->>K: start the app as PID 1
    Note over R: runc exits, the app keeps running
```

**Reading the diagram:**

1. **Request**: Docker or Kubernetes asks for a container with certain limits.
2. **Prepare**: containerd gets the image and assembles its filesystem.
3. **Isolate**: runc sets up the namespaces and cgroups.
4. **Start**: runc launches the app and exits. The app now runs directly on the host's kernel, with no emulation in between.

---

> **Analogy — a stage crew.** The crew sets up the scenery, lights and walls, then leaves before the show. The actor performs on a real stage, not a simulated one.

##### <img src="https://cdn-icons-png.flaticon.com/512/6404/6404564.png" width="40"/> Use Cases

- Running containers on a single machine, through Docker or Podman.
- Serving as the engine under each Kubernetes node.
- Switching to a sandboxed runtime for specific workloads without changing their images.

##### <img src="https://cdn-icons-png.flaticon.com/512/6675/6675847.png" width="40"> Limitations

- It manages **one host** only and knows nothing about the rest of the cluster.
- Access to the Docker socket is effectively **root on the host** in a default installation.
- A runtime vulnerability can let a container escape, so it needs regular patching.

---

> **Scenario — a Java service that keeps dying.** A container has a **512 MB** limit and the JVM is started with `-Xmx512m`. The heap alone may take the whole budget, and threads, metaspace and buffers need more on top. Under load the kernel kills it with exit code **137**, and there is no `OutOfMemoryError` in the logs. Setting the heap to around **60–75%** of the limit, then measuring, leaves room for the rest.

#### <img src="https://cdn-icons-png.flaticon.com/512/2581/2581930.png" width="60"/> Component 4 — Orchestrator

The system that **runs containers across many machines**. You declare the desired state ("3 replicas of version 1.4.0") and it works continuously to keep it true. **[Kubernetes](../components/kubernetes.md)** is the most widely used, and cloud providers offer it as a managed service: **Amazon EKS**, Google GKE and Azure AKS. Amazon ECS, Nomad and Docker Swarm are alternatives to Kubernetes.

**What is a pod?** Kubernetes doesn't manage containers one by one. Its smallest unit is the **pod**: one or more containers that always run on the **same machine** and share the same **network address** and, if needed, the same volumes.

| | **Container** | **Pod** |
|---|---|---|
| **What it is** | An isolated process, started from an image | A group of one or more containers |
| **Where it exists** | Any container platform | Kubernetes (Podman has a similar concept) |
| **Network** | In a pod, shared with the other containers | One IP address for the whole pod |
| **Scaling** | Not scaled on its own inside a pod | Scaled by adding more pods |

Most pods have a **single container**. A second one, called a **sidecar**, supports the main one, for example by sending its logs to another system. In the diagram below, each `shop-api` replica would be one pod. Workloads, Services, health checks and scaling are covered in [Kubernetes](../components/kubernetes.md).

##### <img src="https://cdn-icons-png.flaticon.com/512/7527/7527144.png" width="40"/> How it works?

```mermaid
flowchart TB
    U[Desired state<br/>shop-api: 3 replicas] --> CP[Control plane<br/>compare desired vs. actual]
    CP -->|schedule| N1
    CP -->|schedule| N2
    CP -.->|node lost| N3
    subgraph N1[Node 1]
        A1[shop-api #1]
        A3[shop-api #3<br/>replacement]
    end
    subgraph N2[Node 2]
        A2[shop-api #2]
    end
    subgraph N3[Node 3 - failed]
        X[shop-api #3<br/>lost]
    end
```

**Reading the diagram:**

1. **Declare**: the team asks for three replicas and doesn't choose the machines.
2. **Schedule**: the control plane places each one on a node with enough free CPU and memory.
3. **Detect**: node 3 fails, so only two of the three replicas are left.
4. **Reconcile**: the control plane starts a replacement on node 1, with no human action. This isn't instant: by default, Kubernetes waits about **5 minutes** after detecting that a node is down, so the remaining replicas must be able to carry the load.

---

> **Analogy — a thermostat.** You set 21 °C, not "turn the heater on for 10 minutes". It keeps comparing the room with the target and corrects any difference.

##### <img src="https://cdn-icons-png.flaticon.com/512/6404/6404564.png" width="40"/> Use Cases

- Running many services across several machines.
- Self-healing, rolling updates and automatic scaling.
- Built-in service discovery and load balancing between containers.

##### <img src="https://cdn-icons-png.flaticon.com/512/6675/6675847.png" width="40"> Limitations

- Significant operational complexity: networking, storage, upgrades and access control.
- Often excessive for a few services, where a managed container platform or a single host is enough.
- Wrong health checks or resource requests can make it restart healthy containers or overload nodes.

---

> **Scenario — a rolling update that stops itself.** A service runs **10** replicas, configured to add at most one extra at a time and never drop below 10. Version 1.5.0 has a bug and its first replica never passes the readiness check. It receives no traffic, the rollout stalls, and the **10** old replicas keep serving **100%** of requests. Without that check, the broken version would have gradually replaced them all.

---

In short: the **image** makes software portable, the **kernel** isolates it, the **registry** distributes it, and the **orchestrator** keeps it running. To benefit from all four, keep containers **stateless, small and replaceable**, set CPU and memory limits deliberately, and avoid running them as root.

---

### <img src="https://cdn-icons-png.flaticon.com/512/3345/3345293.png" width="80"> Resources:

- https://docs.docker.com/get-started/docker-overview/
- https://docs.docker.com/build/building/best-practices/
- https://kubernetes.io/docs/concepts/containers/
- https://kubernetes.io/docs/concepts/workloads/pods/
- https://man7.org/linux/man-pages/man7/namespaces.7.html
- https://man7.org/linux/man-pages/man7/cgroups.7.html
- https://gvisor.dev/docs/
- https://opencontainers.org/
