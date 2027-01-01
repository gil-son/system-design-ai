# What are Concurrency and Parallelism?

## <img src="https://cdn-icons-png.flaticon.com/512/8592/8592294.png" width="10%"/> Overview

---

**Concurrency** and **parallelism** describe how a program gets several pieces of work done in the same window of time. They are often used as synonyms, but they mean different things:

- **Concurrency** is about **structure**: the program is split into tasks that can make progress **independently**, and their execution can be **interleaved**. One CPU core can run many concurrent tasks by switching between them.
- **Parallelism** is about **execution**: several tasks run **at the same instant** on different CPU cores (or machines).

> *"Concurrency is about **dealing with** lots of things at once. Parallelism is about **doing** lots of things at once."* — Rob Pike

The units that carry this work are **processes**, **threads** and **coroutines** (lightweight or "green" threads). They differ in how much memory they share, how much they cost to create, and who decides when they switch:

| Unit | Memory | Cost to create / switch | Who schedules it | Typical examples |
|---|---|---|---|---|
| **Process** | Own, isolated address space | High (MBs, ~µs to ms) | Operating system | PostgreSQL backends, Nginx workers, Gunicorn workers |
| **Thread** | Shared with the other threads of its process | Medium (~1 MB stack, ~µs) | Operating system | Tomcat / Spring MVC request threads, Java executors |
| **Coroutine / virtual thread** | Shared, very small stack | Low (a few KB, ~ns) | Runtime (event loop or language scheduler) | Node.js, Python `asyncio`, Go goroutines, Java virtual threads |

#### Essential knowledge: Stack and Heap

Every process divides its memory into areas. The two that matter most for concurrency are the **stack** and the **heap**:

| | **Stack** | **Heap** |
|---|---|---|
| **What it stores** | Local variables, function parameters, return addresses | Objects and data that must outlive a single function call (`new User()`, lists, caches) |
| **Who owns it** | **One per thread**: each thread has its own private stack | **One per process**: shared by all threads of that process |
| **How it's managed** | Automatically: a *frame* is pushed when a function is called and popped when it returns | Allocated on demand; freed by the garbage collector (Java, Go, Python) or manually (C, C++) |
| **Size** | Small and fixed (~**1 MB** per thread on the JVM, ~**8 MB** on Linux by default; a few KB for goroutines) | Large and growable (up to GBs, limited by RAM or settings like `-Xmx`) |
| **Speed** | Very fast: allocating is just moving a pointer | Slower: must find free space, and garbage collection adds pauses |
| **Thread safety** | **Safe by default**: no other thread can see it | **Not safe by default**: concurrent access needs synchronization |
| **Typical error** | `StackOverflowError`: recursion too deep | `OutOfMemoryError`: too many or too large objects kept alive |

**The basic idea:** when a function runs, its local variables live on the **stack** of the thread running it. They are private to that thread and disappear as soon as the function returns. Anything created to be kept, shared or returned lives on the **heap**, and the stack only holds a **reference** (a pointer) to it.

```java
void handleRequest() {
    int retries = 3;              // stack: private to this thread, gone when the method returns
    User user = new User("Ana");  // 'user' reference on the stack → User object on the heap
    cache.put(user.id, user);     // the heap object is now reachable by every thread
}
```

This is the reason behind most concurrency bugs: **if data stays on the stack, threads can't interfere with each other; once it is on the heap and shared, they can.** Processes avoid the problem by having separate heaps, threads share one heap, and coroutines share it too but usually switch only at `await` points.

> **Analogy — a desk and a shared filing cabinet.** Each employee (thread) has a personal **desk** (stack) for the papers they're working on right now; when the task is done, the desk is cleared. The office has one **filing cabinet** (heap) that everyone can open. Papers there last as long as someone needs them, but if two people edit the same folder at the same time without coordinating, the result is a mess.

These are **not** components you draw as a box on an architecture diagram. They describe **how the code runs inside a box**, such as a [server](../components/server.md) or a [worker](../components/worker.md), and they decide how much work each box can handle before you need to add more boxes.

---

### <img src="https://cdn-icons-png.flaticon.com/512/7963/7963858.png" width="80"/> Introduction

A CPU core executes **one instruction stream at a time**. Everything else is built on top of that fact:

- With **one core**, the [operating system](operating-system.md) creates the *illusion* of simultaneity by switching between tasks thousands of times per second. That is **concurrency without parallelism**.
- With **several cores**, tasks can truly run side by side. That is **parallelism**, and it needs a concurrent design to make use of it.

```mermaid
gantt
    title Same two tasks: concurrent on 1 core vs. parallel on 2 cores
    dateFormat X
    axisFormat %s
    section 1 core (concurrent)
    Task A :a1, 0, 2
    Task B :b1, 2, 4
    Task A :a2, 4, 6
    Task B :b2, 6, 8
    section Core 1 (parallel)
    Task A :p1, 0, 4
    section Core 2 (parallel)
    Task B :p2, 0, 4
```

**Reading the diagram:** on a single core, tasks A and B take turns, so both make progress but the total time is **8 units**. With two cores, A and B run at the same moment and both finish after **4 units**. The work is identical; only the execution changed.

Which one helps depends on what the work spends its time on:

| Workload | Spends its time | What helps | Example |
|---|---|---|---|
| **I/O-bound** | Waiting for network, disk, database | **Concurrency**: while one task waits, run another | A REST API calling a database and two other services |
| **CPU-bound** | Computing | **Parallelism**: more cores working at once | Image resizing, video encoding, model inference, hashing |

A typical web request is mostly I/O-bound: it might spend **5 ms** on the CPU and **95 ms** waiting for the database. A single core can therefore serve many requests at once, as long as it does not sit idle during the waits.

---

### <img src="https://cdn-icons-png.flaticon.com/512/5557/5557844.png" width="80"/> Why use it?

- **Higher throughput** — a server that handles one request at a time wastes the CPU while it waits on I/O. Concurrency keeps the CPU busy with other requests during those waits.
- **Use all the hardware** — a modern machine has 8, 32 or 96 cores. A single-threaded CPU-bound program uses only one of them.
- **Responsiveness** — a slow task (a report, a big upload) doesn't block the fast ones. UIs stay interactive, and APIs keep answering health checks.
- **Lower latency for fan-out** — calling three services **concurrently** takes as long as the slowest call (e.g. `max(40, 60, 80) = 80 ms`) instead of their sum (`40 + 60 + 80 = 180 ms`).
- **Cost efficiency** — getting 10× more out of each box means fewer boxes before you have to [scale horizontally](../components/loadbalance.md).
- **It's how every server component works** — web servers, databases, caches and message brokers are all built around one of these models. Knowing the model explains their limits (connection caps, pool sizes, "single-threaded" warnings).

---

### <img src="https://cdn-icons-png.flaticon.com/512/16682/16682307.png" width="80"/> Types

The types below are the **units of execution** a program can use to run work concurrently or in parallel.

#### <img src="https://cdn-icons-png.flaticon.com/512/4902/4902644.png" width="60"/> Type 1 — Process

A **process** is a running instance of a program. The operating system gives each process its **own isolated memory** (address space), its own file handles and at least one thread. Processes cannot read each other's memory. To cooperate they must use **inter-process communication (IPC)**: pipes, sockets, shared-memory segments or a message queue.

##### <img src="https://cdn-icons-png.flaticon.com/512/7527/7527144.png" width="40"/> How it works?

```mermaid
flowchart LR
    OS[Operating System<br/>scheduler]
    subgraph P1[Process A - PID 101]
        M1[(Own memory<br/>heap + stack)]
        T1[Main thread]
    end
    subgraph P2[Process B - PID 102]
        M2[(Own memory<br/>heap + stack)]
        T2[Main thread]
    end
    OS --> P1
    OS --> P2
    P1 <-->|IPC: pipe / socket / queue| P2
```

**Reading the diagram:** the OS schedules two processes independently, possibly on different cores. Each has its own private memory, so a bug or crash in A cannot corrupt B. When they need to share data, they must send it explicitly through an IPC channel.

---

> **Analogy — separate houses.** Each process is a house with its own kitchen, furniture and locks. Neighbours can't walk into each other's kitchen. To share something they must call or send a letter (IPC). Very safe, but building a new house is expensive, and passing things over the fence is slower than reaching across a table.

##### <img src="https://cdn-icons-png.flaticon.com/512/6404/6404564.png" width="40"/> Use Cases

- **Isolation and fault tolerance**: one crashing worker doesn't take the others down (PostgreSQL uses one process per connection; Chrome uses one per tab).
- **CPU-bound work in languages with a global lock**, such as Python's `multiprocessing` or Gunicorn workers, to use every core.
- **Pre-fork servers**: Nginx and Gunicorn start one worker process per core.
- **Security boundaries**: sandboxing untrusted code.

##### <img src="https://cdn-icons-png.flaticon.com/512/6675/6675847.png" width="40"> Limitations

- **Expensive** to create and to switch between (new address space, page tables, cache misses).
- **Memory-hungry**: each process duplicates its runtime and data. 50 Python workers at 150 MB each use **7.5 GB**.
- **Sharing data is slow and awkward**: everything crossing the boundary must be serialized and copied.

---

> **Scenario — why PostgreSQL needs a connection pooler.** PostgreSQL forks one process per client connection, each using roughly **5–10 MB**. With 2,000 microservice instances each opening 10 connections, the database would need **20,000 processes** and well over **100 GB** of RAM just for connections. That is why tools like **PgBouncer** sit in front of it and multiplex thousands of client connections over a few hundred real ones.

#### <img src="https://cdn-icons-png.flaticon.com/512/4902/4902644.png" width="60"/> Type 2 — Thread

A **thread** is an independent flow of execution **inside a process**. All threads of a process **share the same heap memory**, but each has its own **stack** and its own instruction pointer. Threads are scheduled by the OS, so on a multi-core machine they run **in parallel**.

##### <img src="https://cdn-icons-png.flaticon.com/512/7527/7527144.png" width="40"/> How it works?

```mermaid
flowchart TB
    subgraph P[Process - PID 200]
        H[(Shared heap<br/>objects, caches, connection pools)]
        subgraph T1[Thread 1]
            S1[Own stack]
        end
        subgraph T2[Thread 2]
            S2[Own stack]
        end
        subgraph T3[Thread 3]
            S3[Own stack]
        end
        T1 --> H
        T2 --> H
        T3 --> H
    end
    C1[Core 1] -.runs.-> T1
    C2[Core 2] -.runs.-> T2
```

**Reading the diagram:** three threads live in one process and all read and write the same shared heap. Each keeps its local variables on its own stack. Two cores run two threads at the same instant, and the third waits for its turn. Shared memory makes communication instant, but it also means two threads can modify the same object at the same time.

---

> **Analogy — roommates in one house.** Threads are roommates sharing the kitchen and the fridge (the heap), each with their own bedroom (the stack). Sharing is fast: just open the fridge. But if two roommates grab the last carton of milk at the same moment without talking, someone ends up disappointed. That is a **race condition**, and you need house rules (**locks**) to prevent it.

##### <img src="https://cdn-icons-png.flaticon.com/512/6404/6404564.png" width="40"/> Use Cases

- **Thread-per-request servers**: Tomcat behind Spring MVC handles each HTTP request on a thread from a pool (200 by default).
- **CPU-bound parallel work** in languages without a global lock (Java, C#, C++, Rust, Go).
- **Background tasks** next to the main work: flushing logs, refreshing caches, sending heartbeats.

##### <img src="https://cdn-icons-png.flaticon.com/512/6675/6675847.png" width="40"> Limitations

- **Shared memory bugs**: race conditions, deadlocks and visibility issues are hard to reproduce and debug.
- **Not free**: each OS thread reserves a stack (~**1 MB** by default on the JVM), and switching costs a few microseconds. 10,000 threads means ~**10 GB** of reserved stack and a busy scheduler.
- **Blocking I/O wastes them**: a thread waiting 95 ms for the database holds its memory but does nothing.
- **Python's GIL**: in CPython, only one thread runs Python bytecode at a time, so threads help with I/O but not with CPU-bound work. A free-threaded build exists since Python 3.13, but it is still optional.

---

> **Scenario — thread pool exhaustion.** A Spring MVC service has **200** Tomcat threads. A downstream payment API slows from 50 ms to **5 s**. Each request now holds its thread 100× longer, so all 200 threads are waiting within seconds. New requests, even for health checks, queue up and time out, and the load balancer marks the instance as dead. The CPU is almost idle the whole time. The fixes are **timeouts**, a **circuit breaker**, a **separate pool** (bulkhead) for the slow dependency, or a model that doesn't hold a thread while waiting (Type 3).

#### <img src="https://cdn-icons-png.flaticon.com/512/4902/4902644.png" width="60"/> Type 3 — Coroutine / Virtual Thread (Green Thread)

A **coroutine** is a task scheduled **by the language runtime instead of the OS**. When it hits an I/O wait, it **suspends itself** (`await`, or a blocking call on a virtual thread) and hands the thread back to the runtime, which immediately runs another ready task. Thousands or millions of coroutines are multiplexed over a **small number of OS threads**.

There are two flavours:
- **Event loop (async/await)**: one thread runs a loop that resumes whichever task is ready (Node.js, Python `asyncio`, Spring WebFlux / Netty).
- **M:N scheduler**: many lightweight threads mapped onto a few OS threads, often one per core, so they also run in parallel (Go goroutines, Java 21 virtual threads, Kotlin coroutines).

##### <img src="https://cdn-icons-png.flaticon.com/512/7527/7527144.png" width="40"/> How it works?

```mermaid
sequenceDiagram
    participant L as Event loop (1 OS thread)
    participant A as Coroutine A
    participant B as Coroutine B
    participant DB as Database
    L->>A: run
    A->>DB: query (non-blocking)
    A-->>L: await → suspend
    L->>B: run while A waits
    B-->>L: done
    DB-->>L: A's result is ready
    L->>A: resume with result
    A-->>L: done
```

**Reading the diagram:** a single OS thread runs the event loop. Coroutine A sends a database query and, instead of blocking, **suspends** and returns control to the loop. The loop runs coroutine B in the meantime. When the database answers, the loop resumes A exactly where it stopped. The thread never sits idle while there is work to do.

---

> **Analogy — a waiter in a restaurant.** A waiter (the thread) takes table 1's order, hands it to the kitchen and, instead of standing by the kitchen door until the food is ready, goes to take table 2's order. When a dish is ready, the waiter delivers it. One waiter serves ten tables because most of the time is spent **waiting on the kitchen**, not serving.

##### <img src="https://cdn-icons-png.flaticon.com/512/6404/6404564.png" width="40"/> Use Cases

- **Highly I/O-bound services**: API gateways, proxies, chat and WebSocket servers holding many idle connections.
- **Fan-out calls**: querying several services or LLM endpoints at once and gathering the results.
- **Massive concurrency on small machines**: tens of thousands of open connections per instance.

##### <img src="https://cdn-icons-png.flaticon.com/512/6675/6675847.png" width="40"> Limitations

- **CPU-bound work blocks everyone** on an event loop: a 2-second JSON parse freezes every other request on that thread. Offload it to a worker thread or process.
- **One blocking call ruins it**: calling a synchronous library (e.g. `requests` inside `asyncio`) blocks the whole loop.
- **"Function coloring"**: async/await spreads through the codebase, since only async functions can call `await`. Virtual threads and goroutines avoid this.
- **Doesn't remove downstream limits**: 100,000 coroutines still share a database pool of 50 connections.

---

> **Scenario — 10,000 concurrent WebSocket clients.** With thread-per-connection at ~1 MB per stack, 10,000 mostly-idle connections reserve ~**10 GB** just for stacks. With coroutines at a few KB each, the same 10,000 connections fit in roughly **20–50 MB**, served by one thread per core. This is why chat systems, notification gateways and proxies such as Nginx are built on event loops.

---

#### Where each model shows up in real systems

| System | Model | What it means for you |
|---|---|---|
| **Nginx** | One worker **process** per core, each running an **event loop** | Tens of thousands of connections per box |
| **Node.js** | Single-threaded **event loop** (plus a small thread pool for some I/O) | Never run heavy CPU work on the main thread |
| **Redis** | Executes commands on a **single thread** | Each command is atomic, but one slow command (`KEYS *`) blocks all clients |
| **PostgreSQL** | One **process** per connection | Use a connection pooler (PgBouncer) |
| **Spring MVC / Tomcat** | **Thread** per request from a pool | Pool size caps concurrency; slow dependencies exhaust it |
| **Spring WebFlux / Netty** | **Event loop** | High concurrency, but blocking calls are forbidden |
| **Go services** | **Goroutines** on an M:N scheduler | Write blocking-style code, get async-style scale |
| **Java 21+** | **Virtual threads** | Thread-per-request code with coroutine-level scale |
| **Python (Gunicorn + Uvicorn)** | **Processes** for cores × **event loop** per process | Combine both to get parallelism and concurrency |

---

### <img src="https://cdn-icons-png.flaticon.com/512/2299/2299623.png" width="80"/> Components

The *types* above are the units that carry the work. The building blocks below are what make them run safely and efficiently: the **scheduler** that decides who runs, the **synchronization primitives** that protect shared data, and the **pool** that limits how many run at once.

#### <img src="https://cdn-icons-png.flaticon.com/512/2581/2581930.png" width="60"/> Component 1 — Scheduler & Context Switch

The **scheduler** decides which task runs on which core and for how long. When it stops one task and starts another, it performs a **context switch**: it saves the current task's registers and instruction pointer, then loads the next one's. The OS scheduler does this for processes and threads, and a language runtime does it for coroutines.

Scheduling can be:
- **Preemptive**: the scheduler interrupts a task when its time slice ends (OS threads, Go).
- **Cooperative**: a task runs until it voluntarily yields, for example at an `await` (event loops).

##### <img src="https://cdn-icons-png.flaticon.com/512/7527/7527144.png" width="40"/> How it works?

```mermaid
sequenceDiagram
    participant Core as CPU core
    participant S as Scheduler
    participant T1 as Thread 1
    participant T2 as Thread 2
    S->>Core: run Thread 1
    Core->>T1: execute
    Note over S,T1: time slice ends or T1 blocks on I/O
    S->>T1: save registers + instruction pointer
    S->>T2: load registers + instruction pointer
    S->>Core: run Thread 2
    Core->>T2: execute
```

**Reading the diagram:** the core runs Thread 1 until its time slice ends or it blocks on I/O. The scheduler saves Thread 1's state, restores Thread 2's, and the core continues with Thread 2. The switch itself does no useful work, so its cost is pure overhead.

---

> **Analogy — a chess master playing simultaneous games.** One player walks between 20 boards, making a move on each. Every time they step to a new board they need a moment to re-read the position (the context switch). With 20 boards that's fine. With 2,000 boards, they spend more time re-reading positions than playing.

##### <img src="https://cdn-icons-png.flaticon.com/512/6404/6404564.png" width="40"/> Use Cases

- Explains why **more threads than cores** helps for I/O-bound work (waiting threads don't use the core) but hurts for CPU-bound work (they just fight over it).
- Explains why **coroutine switches** (~nanoseconds, no kernel involvement) scale better than **OS thread switches** (~1–5 µs, plus lost CPU cache).

##### <img src="https://cdn-icons-png.flaticon.com/512/6675/6675847.png" width="40"> Limitations

- **Thrashing**: with too many runnable threads, switching overhead and cache misses eat a large part of the CPU.
- **Cooperative scheduling needs discipline**: a task that never yields starves everyone else.
- **No control over order**: you can't assume which thread runs first. Correct code must not depend on timing.

---

> **Scenario — 8 cores, 800 CPU-bound threads.** An image-resizing service starts one thread per job and receives 800 jobs. Only 8 can run at a time, so the other 792 wait while the scheduler constantly switches between all 800. Each job finishes **later** than it would with 8 threads processing a queue, and memory use is 100× higher. For CPU-bound work, **threads ≈ cores** is the right number.

#### <img src="https://cdn-icons-png.flaticon.com/512/2581/2581930.png" width="60"/> Component 2 — Synchronization Primitives (Mutex, Semaphore, Atomics)

When concurrent tasks touch **shared state**, their operations can interleave in ways that corrupt it. That is a **race condition**. Synchronization primitives prevent it:

| Primitive | What it does | Example |
|---|---|---|
| **Mutex / lock** | Only one task at a time may enter a critical section | Updating an in-memory account balance |
| **Read-write lock** | Many readers or one writer | A config cache read often, updated rarely |
| **Semaphore** | At most *N* tasks at a time | Max 10 concurrent calls to a rate-limited API |
| **Atomic variable** | A single read-modify-write done as one indivisible step | Request counters, sequence numbers |

##### <img src="https://cdn-icons-png.flaticon.com/512/7527/7527144.png" width="40"/> How it works?

```mermaid
sequenceDiagram
    participant T1 as Thread 1 (withdraw $80)
    participant B as balance = $100
    participant T2 as Thread 2 (withdraw $80)
    Note over T1,T2: WITHOUT a lock
    T1->>B: read 100
    T2->>B: read 100
    T1->>B: 100 ≥ 80 → write 20
    T2->>B: 100 ≥ 80 → write 20
    Note over B: $160 withdrawn, balance $20 ❌
    Note over T1,T2: WITH a lock
    T1->>B: lock, read 100, write 20, unlock
    T2->>B: lock, read 20 → 20 < 80 → reject, unlock
    Note over B: $80 withdrawn, balance $20 ✅
```

**Reading the diagram:** without a lock, both threads read the balance **before** either writes, so both see $100 and both approve the withdrawal. The bank pays out $160 from a $100 account. With a lock, the read-check-write sequence becomes **one indivisible step**: Thread 2 waits until Thread 1 finishes and then sees the correct balance of $20.

---

> **Analogy — the single bathroom key.** A café with one bathroom keeps one key at the counter (a mutex). Whoever has the key goes in; everyone else waits. A parking garage with 50 spots and a counter at the gate is a semaphore: up to 50 cars, then the gate stays closed until one leaves.

##### <img src="https://cdn-icons-png.flaticon.com/512/6404/6404564.png" width="40"/> Use Cases

- Protecting shared in-memory state: caches, counters, connection pools.
- Limiting concurrency toward a fragile dependency (semaphore as a local **bulkhead** or rate limiter).
- Coordinating producer/consumer handoffs inside one process.

##### <img src="https://cdn-icons-png.flaticon.com/512/6675/6675847.png" width="40"> Limitations

- **Deadlock**: Thread 1 holds lock A and waits for B, while Thread 2 holds B and waits for A. Both wait forever. Prevent it by always taking locks in the **same order** and using timeouts.
- **Contention**: a hot lock turns parallel code back into sequential code, so adding cores stops helping.
- **Only works inside one process**: a mutex doesn't protect a row read by **two server instances**. Across machines you need database transactions, `SELECT ... FOR UPDATE`, optimistic locking (version columns) or a distributed lock.

---

> **Scenario — the same bug at system scale.** The withdrawal race above doesn't disappear when the balance moves to a database and the service runs on **4 instances** behind a load balancer. Two requests hitting two different instances reproduce the exact same read-then-write race. In-process locks can't see each other, so the fix has to live where the data lives: an atomic `UPDATE accounts SET balance = balance - 80 WHERE id = 1 AND balance >= 80`, or a version check that rejects the second write.

#### <img src="https://cdn-icons-png.flaticon.com/512/2581/2581930.png" width="60"/> Component 3 — Thread Pool / Worker Pool

A **pool** creates a fixed (or bounded) number of threads or processes **once** and reuses them. Work is submitted as tasks to a **queue**, and idle workers take the next task. This avoids the cost of creating a thread per task and, more importantly, puts a **hard cap** on concurrency.

##### <img src="https://cdn-icons-png.flaticon.com/512/7527/7527144.png" width="40"/> How it works?

```mermaid
flowchart LR
    R1[Task] --> Q[[Task queue<br/>bounded]]
    R2[Task] --> Q
    R3[Task] --> Q
    Q --> W1[Worker 1]
    Q --> W2[Worker 2]
    Q --> W3[Worker 3]
    Q --> W4[Worker 4]
    Q -.queue full.-> X[Reject / apply backpressure]
```

**Reading the diagram:** incoming tasks are placed in a queue. A fixed set of four workers takes tasks one at a time and goes back for more when done. If tasks arrive faster than the workers can finish them, the queue grows. When the **bounded** queue is full, new tasks are rejected so the system can push back instead of running out of memory.

---

> **Analogy — a bank with a fixed number of tellers.** The bank doesn't hire a new teller for every customer who walks in. It has 4 tellers and a numbered queue. When the queue reaches the door, the guard asks newcomers to come back later (backpressure) instead of letting the lobby overflow.

##### <img src="https://cdn-icons-png.flaticon.com/512/6404/6404564.png" width="40"/> Use Cases

- Web servers (Tomcat's request pool), database **connection pools** (HikariCP), background job processors.
- Isolating dependencies: one pool per downstream service (**bulkhead pattern**), so one slow dependency can't consume all threads.
- Parallel batch processing with a fixed number of workers per core.

##### <img src="https://cdn-icons-png.flaticon.com/512/6675/6675847.png" width="40"> Limitations

- **Sizing is tricky**: too small and the CPU sits idle; too large and you get context-switch overhead or overwhelm the database.
- **Unbounded queues hide problems**: latency grows silently until the process runs out of memory.
- **Pool-induced deadlock**: a task that waits for another task submitted to the **same** full pool can wait forever.

---

> **Scenario — sizing a pool.** A common starting formula is
> `threads = cores × (1 + wait time / compute time)`.
> - A CPU-bound image resizer on **8 cores** (no waiting): `8 × (1 + 0) = 8` threads.
> - An API on **8 cores** where each request spends **90 ms** waiting on the database and **10 ms** computing: `8 × (1 + 90/10) = 80` threads.
>
> Then check the downstream limit: 80 threads × 4 instances = 320 possible concurrent queries, but if the database only accepts **100** connections, the pools must be sized around **that** number instead.

---

#### Parallelism has a ceiling: Amdahl's law

Adding cores only speeds up the part of the work that can run in parallel. If a fraction `P` of a job is parallelizable, the maximum speedup on `N` cores is:

`speedup = 1 / ((1 − P) + P / N)`

> **Example — a nightly report job.** On 1 core the job takes **100 s**: **10 s** reading a config and writing the final file (must run alone) and **90 s** processing records (can be split across cores). So `P = 90 / 100 = 0.9`. Running it on **8 cores**:
>
> `speedup = 1 / ((1 − 0.9) + 0.9 / 8) = 1 / (0.1 + 0.1125) = 1 / 0.2125 ≈ 4.71×`
>
> In seconds: the sequential part still takes **10 s**, and the parallel part drops to `90 / 8 = 11.25 s`, so the job takes `10 + 11.25 = 21.25 s` instead of 100 s (`100 / 21.25 ≈ 4.71×`). You paid for **8×** the cores but got **4.71×** the speed, because the 10-second sequential part didn't get any faster.

| Parallel fraction (P) | 2 cores | 8 cores | 64 cores | ∞ cores |
|---|---|---|---|---|
| 50% | 1.33× | 1.78× | 1.97× | **2×** |
| 90% | 1.82× | 4.71× | 8.77× | **10×** |
| 99% | 1.98× | 7.48× | 39.3× | **100×** |

Even with 90% of the work parallelized, **no number of cores** can make it more than 10× faster, because the sequential 10% (a lock, a single database write, a final merge) always runs alone. This is why system designs try to **remove shared bottlenecks** (partitioning, sharding, stateless services) instead of only adding hardware.

---

### <img src="https://cdn-icons-png.flaticon.com/512/3345/3345293.png" width="80"> Resources:

- https://go.dev/blog/waza-talk
- https://pages.cs.wisc.edu/~remzi/OSTEP/
- https://docs.python.org/3/library/asyncio.html
- https://openjdk.org/jeps/444
- https://en.wikipedia.org/wiki/Amdahl%27s_law
