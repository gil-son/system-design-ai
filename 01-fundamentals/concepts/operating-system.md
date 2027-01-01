# What is an Operating System?

## <img src="https://cdn-icons-png.flaticon.com/512/8592/8592294.png" width="10%"/> Overview

---

An **operating system (OS)** is the software that **manages a machine's hardware and lets many programs share it safely**. Programs don't talk to the disk, network card or CPU directly. They ask the OS, which decides who gets what, and when.

It has two main parts, and the difference matters:

| Part | What it is | Examples |
|---|---|---|
| **Kernel** | The core, with full access to the hardware. It schedules programs and manages memory, files and the network | Linux, XNU (macOS), Windows NT |
| **User space** | Everything that runs on top of the kernel, without direct hardware access | Shell, system libraries, databases, your application |

Strictly speaking, **Linux is a kernel**. Ubuntu, Debian and Alpine are operating systems (distributions) that combine it with different user-space tools. This is why a [container](container.md) based on Alpine can run on an Ubuntu host: it brings its own user space and shares the host's kernel.

#### Essential knowledge: User Mode, Kernel Mode and System Calls

The CPU itself enforces the separation, by running code in one of two modes:

| | **User mode** | **Kernel mode** |
|---|---|---|
| **Who runs in it** | Applications | The kernel and most drivers |
| **Hardware access** | None directly | Full |
| **Memory access** | Only its own | All of it |
| **If it crashes** | That process dies | The whole machine may go down |

A **system call** (syscall) is how a program in user mode asks the kernel to do something for it. Common ones are `read`, `write`, `openat`, `connect` and `clone` (which creates processes and threads).

```mermaid
sequenceDiagram
    participant A as App (user mode)
    participant K as Kernel (kernel mode)
    participant D as Disk
    A->>K: read(file)
    K->>K: check permissions
    K->>D: fetch data, if not in memory
    D-->>K: data
    K-->>A: copy data, return
```

**Reading the diagram:** the app can't reach the disk, so it makes a system call. The CPU switches to kernel mode, and the kernel checks permissions, gets the data and copies it to the app. The CPU then returns to user mode.

> **Analogy — a bank counter.** Customers (apps) can't walk into the vault (hardware). They hand a request to the teller (the kernel), who checks their identity and brings back what they asked for. Each trip to the counter takes time, so it's better to make one request for $100 than a hundred requests for $1.

That last point has practical effects. Writing a **1 MiB** file one byte at a time takes about **1 million** system calls. With an 8 KiB buffer, it takes **128**. This is why languages offer buffered I/O and databases group their writes.

---

### <img src="https://cdn-icons-png.flaticon.com/512/7963/7963858.png" width="80"/> Introduction

You rarely add an "operating system" box to an architecture diagram, because it's **inside every box**. A [server](../components/server.md), a [database](../components/database.md) and a [load balancer](../components/loadbalance.md) all depend on the same four kernel services:

```mermaid
flowchart TB
    A[Applications<br/>API, database, proxy] -->|system calls| K{{Kernel}}
    K --> S[Process scheduler]
    K --> M[Memory manager]
    K --> F[File system and I/O]
    K --> N[Network stack]
    S --> CPU[CPU]
    M --> RAM[RAM]
    F --> DISK[Disk]
    N --> NIC[Network card]
```

**Reading the diagram:** applications enter the kernel through system calls. Inside it, each part manages one kind of hardware. The **Components** section covers these four parts one by one.

Many production problems are really one of these parts reaching a limit:

| Symptom | Likely part | Typical cause |
|---|---|---|
| Slow at regular intervals, average CPU looks fine | Scheduler | CPU limit throttling a container |
| Process disappears without an error in its log | Memory | Killed by the OOM killer |
| `Too many open files` | Files and I/O | File descriptor limit or a leak |
| Confirmed data missing after a power cut | Files and I/O | Write never forced to disk |
| Connection timeouts while the CPU is idle | Network | Full connection queue or no free ports |

---

### <img src="https://cdn-icons-png.flaticon.com/512/5557/5557844.png" width="80"/> Why use it?

- **Abstraction**: a program calls `write()` without knowing whether the disk is an SSD, a hard drive or a network volume.
- **Isolation**: a crashing process can't overwrite another one's memory.
- **Fair sharing**: many programs share the CPU, memory and network of one machine.
- **Security**: users, permissions and system call checks limit what each program can do.
- **Portability**: the same program runs on different hardware with the same OS and CPU architecture.

Understanding it also helps you **read limits correctly**: whether to add CPU, memory, faster disks or more machines depends on which part is saturated.

---

### <img src="https://cdn-icons-png.flaticon.com/512/16682/16682307.png" width="80"/> Types

Operating systems are often classified by **how much runs in kernel mode**. This rarely changes a system design, since most servers run Linux, but it explains the trade-off between speed and isolation.

#### <img src="https://cdn-icons-png.flaticon.com/512/4902/4902644.png" width="60"/> Type 1 — Monolithic Kernel

The scheduler, memory manager, file systems, network stack and most drivers run together **in kernel mode**. **Linux** and FreeBSD work this way. Linux can also load and remove parts, called **modules**, while running.

##### <img src="https://cdn-icons-png.flaticon.com/512/7527/7527144.png" width="40"/> How it works?

```mermaid
flowchart TB
    A[Applications<br/>user mode] -->|system call| K
    subgraph K[Kernel mode]
        direction LR
        S[Scheduler] --- M[Memory] --- F[File systems] --- N[Network] --- D[Drivers]
    end
    K --> H[Hardware]
```

**Reading the diagram:** a single system call enters the kernel, and all parts then work together through direct function calls. Nothing separates them, which makes them fast but lets a fault in one affect the others.

---

> **Analogy — an open-plan office.** Everyone is in the same room, so asking a colleague takes a second. But if someone sets off the fire alarm, the whole office has to leave.

##### <img src="https://cdn-icons-png.flaticon.com/512/6404/6404564.png" width="40"/> Use Cases

- General-purpose servers, cloud instances and containers.
- Workloads that need high disk or network throughput.

##### <img src="https://cdn-icons-png.flaticon.com/512/6675/6675847.png" width="40"> Limitations

- A faulty driver can crash the whole machine (a **kernel panic**).
- More code runs with full privileges, so there is more to attack.
- Most kernel updates require a reboot, though live patching covers some security fixes.

---

> **Scenario — patching 200 servers.** A kernel vulnerability is announced. Rebuilding the container images doesn't help, because the kernel belongs to the **host**. The team replaces the **200** hosts in batches of **10**, moving the workloads off each batch first. Services with several replicas stay online during the process.

#### <img src="https://cdn-icons-png.flaticon.com/512/4902/4902644.png" width="60"/> Type 2 — Microkernel

Only the essentials (scheduling, basic memory management and message passing) run in kernel mode. Drivers, file systems and networking run as **separate user-mode processes**. Examples are **seL4** and **QNX**.

##### <img src="https://cdn-icons-png.flaticon.com/512/7527/7527144.png" width="40"/> How it works?

```mermaid
flowchart TB
    A[Application] -->|1. message| K[Microkernel<br/>scheduling, memory, messages]
    K -->|2. deliver| F[File system<br/>user mode]
    F -->|3. message| K
    K -->|4. deliver| D[Disk driver<br/>user mode]
```

**Reading the diagram:** the app's request goes through the kernel as a message to the file system, which sends another message to the disk driver. If the driver crashes, it can be restarted without taking the kernel down, but each request takes more steps.

---

> **Analogy — separate offices with a mail room.** Each department has its own locked office and communicates by internal mail. A problem in one stays there, but every request takes longer than a chat across the desk.

##### <img src="https://cdn-icons-png.flaticon.com/512/6404/6404564.png" width="40"/> Use Cases

- Cars, medical devices and industrial control (QNX).
- Systems that need formally verified security (seL4).

##### <img src="https://cdn-icons-png.flaticon.com/512/6675/6675847.png" width="40"> Limitations

- Message passing adds overhead compared with direct function calls.
- Fewer drivers and applications than Linux.
- Rarely an option for ordinary web backends.

---

> **Scenario — a driver crash in a car.** The audio driver fails while the car is moving. In a microkernel, only that process stops, and the system restarts it while the instrument display keeps working. In a monolithic kernel, the same fault could stop everything on that computer.

#### <img src="https://cdn-icons-png.flaticon.com/512/4902/4902644.png" width="60"/> Type 3 — Hybrid Kernel

A mix of both: a design influenced by microkernels, but with most services kept **in kernel mode** for speed. **Windows NT** and **XNU** (macOS and iOS) are usually described this way.

##### <img src="https://cdn-icons-png.flaticon.com/512/7527/7527144.png" width="40"/> How it works?

```mermaid
flowchart TB
    A[Applications<br/>user mode] -->|system call| K
    U[Some drivers and services<br/>user mode] <-->|messages| K
    subgraph K[Kernel mode]
        direction LR
        C[Core kernel] --- F[File systems] --- N[Network] --- D[Most drivers]
    end
```

**Reading the diagram:** performance-critical parts stay in kernel mode, as in a monolithic kernel. Some drivers and services run in user mode, where a crash does less harm.

---

> **Analogy — an open-plan office with a few closed rooms.** Teams that talk constantly share the room, while the noisy or risky work happens behind a door.

##### <img src="https://cdn-icons-png.flaticon.com/512/6404/6404564.png" width="40"/> Use Cases

- Desktops, laptops and phones.
- Windows Server workloads, such as Active Directory and older .NET Framework applications.

##### <img src="https://cdn-icons-png.flaticon.com/512/6675/6675847.png" width="40"> Limitations

- Drivers that remain in kernel mode can still crash the machine.
- Linux containers need a Linux kernel, so on these systems they run inside a virtual machine.

---

> **Scenario — fast on the server, slow on the laptop.** A test suite takes **1 minute** on a Linux CI server and **4 minutes** in a container on macOS. The container runs in a Linux VM, and every access to a [bind-mounted](../components/volume.md) source folder crosses the boundary between the two systems. Keeping dependencies in a named volume, inside the VM, avoids most of those crossings.

---

| | Monolithic | Microkernel | Hybrid |
|---|---|---|---|
| **Runs in kernel mode** | Almost everything | The minimum | Most services |
| **Main strength** | Speed | Fault isolation | A balance of both |
| **Examples** | Linux, FreeBSD | seL4, QNX | Windows, macOS |
| **Where you'll meet it** | Most servers | Embedded and critical systems | Desktops, some servers |

---

### <img src="https://cdn-icons-png.flaticon.com/512/2299/2299623.png" width="80"/> Components

These four parts of the kernel affect system design the most. The details below refer to **Linux**.

#### <img src="https://cdn-icons-png.flaticon.com/512/2581/2581930.png" width="60"/> Component 1 — Process Scheduler

Decides **which thread runs on which CPU core, and for how long**. It also enforces the CPU limits set on containers. How processes, threads and context switches work is covered in [concurrency and parallelism](concurrency-and-parallelism.md); this section is about **limits**.

##### <img src="https://cdn-icons-png.flaticon.com/512/7527/7527144.png" width="40"/> How it works?

A container's CPU limit is a **time budget per period**, which is 100 ms by default. A limit of 1 CPU means 100 ms of CPU time in every 100 ms, **added up across all threads**.

```mermaid
gantt
    title Limit of 1 CPU, 4 busy threads, 100 ms period
    dateFormat x
    axisFormat %L ms
    section Thread 1
    Runs :a1, 0, 25
    Throttled :crit, a2, 25, 100
    section Thread 2
    Runs :b1, 0, 25
    Throttled :crit, b2, 25, 100
    section Thread 3
    Runs :c1, 0, 25
    Throttled :crit, c2, 25, 100
    section Thread 4
    Runs :d1, 0, 25
    Throttled :crit, d2, 25, 100
```

**Reading the diagram:** four threads run in parallel on four cores, so they use the whole 100 ms budget in only **25 ms**. The kernel then pauses all of them for the remaining **75 ms**, even if the host has idle cores.

---

> **Analogy — a shared phone plan.** Four people share 100 minutes a month. If they all talk at once, the minutes are gone in the first week, and everyone waits for the next month, although the network is free.

##### <img src="https://cdn-icons-png.flaticon.com/512/6404/6404564.png" width="40"/> Use Cases

- Sharing a host between services without letting one take all the CPU.
- Giving important workloads a larger share when the CPU is contended.
- Explaining latency spikes in containers with low CPU limits.

##### <img src="https://cdn-icons-png.flaticon.com/512/6675/6675847.png" width="40"> Limitations

- Average CPU usage **hides throttling**. Monitor the throttled periods too.
- Some runtimes start one thread per **host** core, not per CPU allowed by the limit.
- It can't create capacity: more busy threads than cores only means more waiting.

---

> **Scenario — slow requests at 40% CPU.** An API has a limit of **1 CPU** on a **32-core** host and starts **32** worker threads. A burst uses up the budget in about **3 ms**, and requests then wait up to **97 ms** for the next period. The dashboard shows **40%** average usage, so nobody suspects the CPU. Matching the number of threads to the limit, or raising the limit, removes the pauses.

#### <img src="https://cdn-icons-png.flaticon.com/512/2581/2581930.png" width="60"/> Component 2 — Memory Manager

Gives each process its own **virtual memory** and maps it to physical RAM in small blocks called **pages** (usually 4 KB). It also decides what to do when RAM runs out.

##### <img src="https://cdn-icons-png.flaticon.com/512/7527/7527144.png" width="40"/> How it works?

```mermaid
flowchart TB
    P[Process needs memory] --> Q{Free RAM?}
    Q -->|yes| G[Assign pages]
    Q -->|no| R[Reclaim page cache<br/>or move pages to swap]
    R --> E{Enough now?}
    E -->|yes| G
    E -->|no| O[OOM killer<br/>ends a process]
```

**Reading the diagram:**

1. **Free RAM**: the kernel simply assigns it.
2. **Reclaim**: if there is none, the kernel drops cached file data, which can be read again from disk. If **swap** is enabled, it can also move inactive memory to disk.
3. **OOM killer**: if that isn't enough, the kernel kills a process to save the rest of the system.

The **page cache** is spare RAM used to keep recently read and written file data. It is why reading a file for the second time is much faster, and it's given back when programs need the memory.

---

> **Analogy — a desk.** Free space on your desk is useless, so you leave recent documents there in case you need them again (page cache). When a new task arrives, you put some away. If the desk is still full, you use a slow cabinet down the hall (swap), and if nothing else works, one task is thrown out (OOM killer).

##### <img src="https://cdn-icons-png.flaticon.com/512/6404/6404564.png" width="40"/> Use Cases

- Isolating processes from each other.
- Speeding up file access without any change to the application. PostgreSQL and Kafka both rely on the page cache.
- Limiting the memory of each container.

##### <img src="https://cdn-icons-png.flaticon.com/512/6675/6675847.png" width="40"> Limitations

- The OOM killer uses `SIGKILL`, so the process can't clean up or log an error.
- Heavy swapping makes a system so slow that it may look frozen.
- Allocating memory can succeed even when there isn't enough RAM (**overcommit**), so the failure comes later, when it's used.

---

> **Scenario — the server that looks full.** A server with **16 GB** shows only **1 GB** free, and someone asks for a bigger one. In reality, applications use **5 GB** and the page cache uses **10 GB**, most of which can be reclaimed. The number to watch is **available** memory (`free -h`), not **free** memory.

#### <img src="https://cdn-icons-png.flaticon.com/512/2581/2581930.png" width="60"/> Component 3 — File System and I/O

Turns raw disk blocks into **files and folders**, and gives programs a uniform way to use them. An open file, socket or pipe is represented by a number called a **file descriptor**.

##### <img src="https://cdn-icons-png.flaticon.com/512/7527/7527144.png" width="40"/> How it works?

```mermaid
sequenceDiagram
    participant A as App
    participant C as Page cache (RAM)
    participant D as Disk
    A->>C: write("order 42")
    C-->>A: OK
    Note over C: only in RAM, lost on a power cut
    A->>C: fsync()
    C->>D: flush the file's data
    D-->>C: stored
    C-->>A: OK, now it is durable
```

**Reading the diagram:**

1. **`write`**: the kernel copies the data to the page cache and returns immediately. The data is **not on disk yet**.
2. **Risk window**: if the process crashes, the kernel still has the data. If the **machine** loses power, it is gone.
3. **`fsync`**: the app waits until the disk confirms. Only now is the write durable.

---

> **Analogy — the outbox tray.** Putting a letter in the office outbox (`write`) is quick, but it hasn't been sent. If the building burns down before the mail is collected, the letter is lost. `fsync` means going to the post office and waiting for a receipt.

##### <img src="https://cdn-icons-png.flaticon.com/512/6404/6404564.png" width="40"/> Use Cases

- Database durability: by default, PostgreSQL flushes its log before confirming a commit.
- Fast logs and temporary files that don't need `fsync`.
- Storing data on local disks or [volumes](../components/volume.md) through the same interface.

##### <img src="https://cdn-icons-png.flaticon.com/512/6675/6675847.png" width="40"> Limitations

- `fsync` is slow compared with a memory write: often under a millisecond on a good SSD, and around 10 ms on a hard drive.
- Each process has a **limit on open file descriptors**, often 1,024 by default. Sockets count too.
- A full disk makes writes fail, and running out of **inodes** has the same effect even with free space left.

---

> **Scenario — confirmed orders that vanish.** A service appends each order to a file and answers "confirmed" right after `write()`. The machine loses power. On default settings, data can wait around **30 s** in RAM before being written, so at **20 orders/s** up to about **600** confirmed orders are lost. Calling `fsync` before confirming fixes it. Grouping several orders into one `fsync` (**group commit**) keeps it fast.

#### <img src="https://cdn-icons-png.flaticon.com/512/2581/2581930.png" width="60"/> Component 4 — Network Stack

Implements TCP, UDP and IP, and gives programs **sockets** to send and receive data. It keeps the state of each connection, puts packets back in order and resends the ones that were lost.

##### <img src="https://cdn-icons-png.flaticon.com/512/7527/7527144.png" width="40"/> How it works?

```mermaid
sequenceDiagram
    participant C as Client
    participant K as Kernel
    participant N as Nginx worker
    N->>K: listen on port 443
    N->>K: epoll_wait: wake me when something happens
    C->>K: TCP handshake
    Note over K: connection waits in the accept queue
    K-->>N: new connection ready
    N->>K: accept
    C->>K: request data
    K-->>N: this socket has data
    N->>K: read, process, write response
    K-->>C: response
```

**Reading the diagram:**

1. **Listen**: Nginx asks for connections on a port.
2. **Wait**: with **`epoll`**, a single thread waits for events on thousands of sockets at once.
3. **Queue**: the kernel completes the TCP handshake by itself and keeps the connection in the **accept queue** until the app takes it.
4. **Handle**: the kernel reports only the sockets that need attention, so idle connections cost almost no CPU.

---

> **Analogy — a restaurant with table buzzers.** Instead of walking around asking every table whether it needs something, the waiter waits for a buzzer. One waiter can look after a hundred tables, because only a few need attention at any moment.

##### <img src="https://cdn-icons-png.flaticon.com/512/6404/6404564.png" width="40"/> Use Cases

- Servers with thousands of open connections, such as Nginx, Redis and Node.js.
- Load balancing and packet filtering inside the kernel.

##### <img src="https://cdn-icons-png.flaticon.com/512/6675/6675847.png" width="40"> Limitations

- If the app accepts connections too slowly, the accept queue fills up and clients see timeouts or refused connections.
- Each connection uses kernel memory and a file descriptor.
- Outgoing connections use temporary ports, which are limited for each destination.

---

> **Scenario — running out of ports.** A service opens a **new** connection to the same database address for every query. Linux offers **28,232** temporary ports by default, and each one stays reserved for about **60 s** after the service closes the connection. Above roughly **470 connections/s**, no port is free and new connections fail, while CPU and memory look healthy. A **connection pool** solves it by reusing a few open connections.

---

In short: the kernel shares the **CPU**, **memory**, **disk** and **network** between programs, and each has a limit that can look like an application bug. When a service is slow but its code seems fine, check **CPU throttling, available memory, disk flushes and connection queues** before adding more machines.

---

### <img src="https://cdn-icons-png.flaticon.com/512/3345/3345293.png" width="80"> Resources:

- https://docs.kernel.org/admin-guide/mm/concepts.html
- https://docs.kernel.org/scheduler/sched-bwc.html
- https://man7.org/linux/man-pages/man2/syscalls.2.html
- https://man7.org/linux/man-pages/man2/fsync.2.html
- https://man7.org/linux/man-pages/man7/epoll.7.html
- https://man7.org/linux/man-pages/man2/listen.2.html
- https://sel4.systems/About/
- https://pages.cs.wisc.edu/~remzi/OSTEP/
