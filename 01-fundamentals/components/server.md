
# What is a Server?

## <img src="https://cdn-icons-png.flaticon.com/512/8592/8592294.png" width="10%"/> Overview

---

A **server** is any software (and the machine running it) that **listens for requests and responds to them**. It is the "answering half" of the client–server model: while the client asks, the server receives the request, does the work — look something up, run logic, store data — and sends a response back. A server doesn't act on its own; it waits, and reacts.

In system design, the word "server" means two things at once. There is the **physical/virtual machine** (CPU, RAM, disk, network) and there is the **server program** running on it (a web server, a database engine, a cache). One machine can run many server programs, and one logical server can be spread across many machines behind a load balancer.

Servers are usually classified by the **role they play** in the request's journey. The main ones are:

| Type | Primary role | Examples | Best indicated for |
|---|---|---|---|
| **Web Server** | Serve HTTP, static files, TLS, routing | Nginx, Apache | Static assets, reverse proxy, the public front door |
| **Application Server** | Run business logic, build dynamic responses | Tomcat, Node.js, Gunicorn | APIs, dynamic pages, server-side processing |
| **Proxy Server** | Sit between client and server as an intermediary | Nginx, HAProxy, Squid | Load balancing, caching, security, anonymity |
| **Database Server** | Store, query and protect persisted data | PostgreSQL, MySQL, MongoDB | Durable state, transactions, complex queries |
| **Cache Server** | Serve hot data from memory | Redis, Memcached | Sub-millisecond reads, offloading the database |

---

### <img src="https://cdn-icons-png.flaticon.com/512/7963/7963858.png" width="80"/> Introduction

A server works as the **providing half** of the request/response contract. It binds to an address and a port (for example `0.0.0.0:443`), opens a listening socket, and then loops forever: accept a connection, read the request, process it, write the response, repeat. A single modern server can juggle **thousands** of these conversations concurrently using threads, async event loops or worker processes.

The defining trait of a server is that it is **trusted and controlled** by the system owner, which is the opposite of the client. Because the server runs on hardware the team controls, it is where the real decisions live — authentication, authorization, validation, business rules and the source-of-truth data. Anything a client claims is re-checked here before it is believed.

In a real architecture these roles **stack up** rather than compete: a request usually passes through a proxy, hits a web server, is handed to an application server, which in turn talks to a cache and a database server. Understanding the types is really about understanding **which job each hop is doing**.

---

### <img src="https://cdn-icons-png.flaticon.com/512/5557/5557844.png" width="80"/> Why use it?

- **Centralized logic** — business rules live in one controlled place instead of being trusted to every client.
- **Source of truth** — the server owns the authoritative data and state the whole system agrees on.
- **Security** — authentication, authorization and validation are enforced on hardware the owner controls.
- **Resource sharing** — one powerful machine (or cluster) serves many clients at once, pooling CPU, memory and storage.
- **Scalability** — stateless servers can be cloned behind a load balancer to absorb more traffic on demand.
- **Separation of concerns** — splitting web, application, cache and database servers lets each layer scale and evolve independently.

---

### <img src="https://cdn-icons-png.flaticon.com/512/16682/16682307.png" width="80"/> Types

#### <img src="https://cdn-icons-png.flaticon.com/512/4902/4902644.png" width="60"/> Type 1 — Web Server

A server specialized in speaking **HTTP**. Its core job is to accept HTTP requests, serve **static content** (HTML, CSS, JS, images) directly from disk at very high speed, terminate **TLS**, and route everything else to an application server behind it. It is the public-facing front door of most systems.

##### <img src="https://cdn-icons-png.flaticon.com/512/7527/7527144.png" width="40"/> How it works?

```mermaid
sequenceDiagram
    participant C as Client
    participant W as Web Server (Nginx)
    participant A as App Server
    C->>W: GET /logo.png
    W-->>C: 200 OK (static file, straight from disk)
    C->>W: GET /api/orders
    W->>A: proxy_pass /api/orders
    A-->>W: JSON response
    W-->>C: 200 OK (JSON)
```

The web server answers requests it can satisfy by itself (files on disk) instantly, and **forwards** the rest to the application layer. It also handles TLS, compression (gzip) and caching headers so the app behind it doesn't have to.

---

> **Analogy — the hotel front desk.** The front desk hands out brochures and maps on the spot (static files) without bothering anyone upstairs, and only calls a specific department (the app server) when you need something custom. A single Nginx process can serve **tens of thousands** of static requests per second from disk, because no logic or database is involved — it's just reading bytes and writing them to a socket.

##### <img src="https://cdn-icons-png.flaticon.com/512/6404/6404564.png" width="40"/> Use Cases

- Serving static sites, SPAs and assets (images, JS bundles, downloads).
- TLS termination and HTTP/2 or HTTP/3 at the edge.
- Reverse proxy and routing in front of one or more application servers.

##### <img src="https://cdn-icons-png.flaticon.com/512/6675/6675847.png" width="40"> Limitations

- Doesn't run business logic on its own — it needs an app server behind it for anything dynamic.
- Misconfiguration (caching, headers, routing rules) is a common source of subtle bugs.
- Static-file strength is wasted if almost every request is dynamic anyway.

---

> **Scenario — absorbing a traffic spike.** A product launch sends **50,000 requests/sec**, but 90% are for the same JS bundle, logo and CSS. The web server serves those **45,000/sec** directly from memory/disk and never touches the app, so only ~**5,000/sec** of genuinely dynamic calls reach the backend — turning a would-be meltdown into a quiet afternoon for the application servers.

#### <img src="https://cdn-icons-png.flaticon.com/512/4902/4902644.png" width="60"/> Type 2 — Application Server

The server that **runs your code**. It holds the business logic, validates input, talks to databases and caches, and builds the dynamic response for each request. A web server serves *files*; an application server serves *decisions*.

##### <img src="https://cdn-icons-png.flaticon.com/512/7527/7527144.png" width="40"/> How it works?

```mermaid
flowchart LR
    W[Web Server] -->|/api/checkout| A[App Server]
    A -->|read session| R[(Cache)]
    A -->|load + save order| D[(Database)]
    A -->|business rules<br/>+ build JSON| A
    A -->|response| W
```

The app server receives the forwarded request, executes the relevant code path (auth, rules, calculations), orchestrates calls to the cache and database, assembles the result, and returns it to the web server to send back to the client.

---

> **Analogy — the kitchen behind the counter.** The web server is the counter that takes your order; the application server is the kitchen that actually *cooks* it, pulling ingredients from the pantry (database) and the fridge of ready items (cache). The counter can't make the dish — and the kitchen shouldn't be the one chatting with every customer.

##### <img src="https://cdn-icons-png.flaticon.com/512/6404/6404564.png" width="40"/> Use Cases

- REST/GraphQL/gRPC APIs and dynamic, server-rendered pages.
- Any request that needs business rules, auth decisions or computation.
- Orchestrating calls across databases, caches and other services.

##### <img src="https://cdn-icons-png.flaticon.com/512/6675/6675847.png" width="40"> Limitations

- Heavier per request than static serving — CPU and memory bound.
- If it holds in-memory session state, it becomes **stateful** and harder to scale freely.
- Slow database or downstream calls directly become slow app responses.

---

> **Scenario — stateless beats sticky.** Store user sessions *inside* each app server and the load balancer must pin every user to one box (sticky sessions); if that box dies, thousands of users are logged out. Move the session into a **shared cache (Redis)** instead and every app server becomes interchangeable — the load balancer can spread **10** identical replicas evenly, and losing one simply reroutes its traffic with nobody logged out.

#### <img src="https://cdn-icons-png.flaticon.com/512/4902/4902644.png" width="60"/> Type 3 — Proxy Server

An **intermediary** that stands between clients and servers and relays traffic on their behalf. "Proxy server" is the **general** term; it comes in **two kinds** that sit on opposite ends of the conversation. A *forward proxy* acts for the **client** (hiding who is asking); a *reverse proxy* acts for the **server** (hiding and protecting what is answering). It is the Swiss-army layer for load balancing, caching, and security.

> **A proxy server is not automatically a reverse proxy.** The two differ by *whose side they are on*: a forward proxy is placed by (and protects) the clients; a reverse proxy is placed by (and protects) the servers. The previous version of this doc only showed the reverse case — both are drawn separately below.

##### <img src="https://cdn-icons-png.flaticon.com/512/7527/7527144.png" width="40"/> How it works?

**Kind 1 — Forward Proxy** *(acts for the client — sits in front of the clients)*

```mermaid
flowchart LR
    C1[Client 1] --> FP[Forward Proxy]
    C2[Client 2] --> FP
    C3[Client 3] --> FP
    FP -->|one outgoing identity| I[(Internet)]
    I --> O[Origin Server]
    FP -.filter / cache / anonymize.-> FP
```

A forward proxy receives requests **from a group of clients** and forwards them out to the wider internet. The origin server only ever sees the proxy, not the individual clients — so it can enforce corporate policy, filter sites, cache downloads and anonymize who is really asking.

**Kind 2 — Reverse Proxy** *(acts for the server — sits in front of the backends)*

```mermaid
flowchart LR
    C[Client] --> RP[Reverse Proxy]
    RP -->|balance| S1[App Server 1]
    RP -->|balance| S2[App Server 2]
    RP -->|balance| S3[App Server 3]
    RP -.caches hot responses.-> RP
```

A reverse proxy receives every incoming request **from the outside** and decides **which** backend should handle it (load balancing). It can answer from its own **cache** if it already has the response, and it shields the backends — their real addresses are never exposed to the client.

---

> **Analogy — forward proxy vs reverse proxy.** A *forward* proxy is like a personal assistant who makes calls *for you* so the other side only ever sees the assistant's number. A *reverse* proxy is like a company switchboard: outsiders dial one number, and the switchboard routes them to whichever free agent can help — callers never learn the agents' direct lines.
>
> | | Forward Proxy | Reverse Proxy |
> |---|---|---|
> | Acts on behalf of | the **client** | the **server** |
> | Hides | who is asking | what is answering |
> | Typical use | corporate filtering, anonymity | load balancing, TLS, caching |

##### <img src="https://cdn-icons-png.flaticon.com/512/6404/6404564.png" width="40"/> Use Cases

- Load balancing and health-checking across backend replicas.
- Caching and compressing responses close to the edge.
- Security: hiding backends, rate limiting, and blocking bad traffic (WAF).

##### <img src="https://cdn-icons-png.flaticon.com/512/6675/6675847.png" width="40"> Limitations

- Adds an extra network hop and one more thing to operate and monitor.
- If not made redundant, it becomes a **single point of failure**.
- Caching stale responses can serve users outdated data if TTLs are wrong.

---

> **Scenario — one door, many rooms.** A system has **5** app servers, but the client only ever sees `api.shop.com`. The reverse proxy maps that single hostname to the healthy backends, quietly pulls a crashed one out of rotation, and serves cached product listings itself — cutting backend load by ~**40%** while the client remains blissfully unaware anything changed behind the door.

#### <img src="https://cdn-icons-png.flaticon.com/512/4902/4902644.png" width="60"/> Type 4 — Database Server

A server dedicated to **storing, protecting and serving data**. It owns the system's durable source of truth, answers queries, enforces consistency, and guarantees that committed data survives crashes. Application servers come and go; the database server is where state actually lives.

##### <img src="https://cdn-icons-png.flaticon.com/512/7527/7527144.png" width="40"/> How it works?

```mermaid
sequenceDiagram
    participant A as App Server
    participant D as Database Server
    A->>D: BEGIN; UPDATE accounts SET bal = bal - 100 WHERE id=1
    A->>D: UPDATE accounts SET bal = bal + 100 WHERE id=2
    A->>D: COMMIT
    D->>D: write to durable log (WAL) + enforce ACID
    D-->>A: OK (both rows changed, atomically)
```

The database server accepts connections, parses and plans each query, reads or writes the data safely on disk (often through a write-ahead log), and enforces rules like transactions, constraints and isolation so concurrent clients never corrupt each other's data.

---

> **Analogy — the bank vault.** App servers are the tellers out front; the database server is the vault in the back. Only the vault keeps the authoritative balances, and its whole job is to make sure that a transfer either **fully** happens or **not at all** — never "money left account A but never arrived at account B." That all-or-nothing guarantee is the *A* (atomicity) in **ACID**.

##### <img src="https://cdn-icons-png.flaticon.com/512/6404/6404564.png" width="40"/> Use Cases

- Durable persistence of users, orders, transactions and system state.
- Complex queries, joins, aggregations and reporting.
- Workloads that need transactions and strong consistency guarantees.

##### <img src="https://cdn-icons-png.flaticon.com/512/6675/6675847.png" width="40"> Limitations

- Hard to scale horizontally — a single primary often becomes the bottleneck.
- Disk I/O and lock contention make it the slowest hop in most requests.
- Losing it (without replicas/backups) means losing the source of truth.

---

> **Scenario — the read bottleneck.** A single database primary comfortably handles writes, but a viral post drives **20,000 reads/sec** of the same data and the box saturates. The fix is to stop treating the database as the only answer: add **read replicas** to spread reads, and put a **cache** in front so the hottest rows are served from memory — leaving the primary free to do what only it can, the writes.

#### <img src="https://cdn-icons-png.flaticon.com/512/4902/4902644.png" width="60"/> Type 5 — Cache Server

A server that keeps **frequently used data in memory (RAM)** so it can be served in microseconds, absorbing reads that would otherwise hammer the database. It trades durability for raw speed: data here is disposable and can always be rebuilt from the source of truth.

##### <img src="https://cdn-icons-png.flaticon.com/512/7527/7527144.png" width="40"/> How it works?

```mermaid
flowchart LR
    A[App Server] -->|1. GET user:42| K[(Cache Server<br/>Redis)]
    K -->|2a. HIT: return instantly| A
    K -.->|2b. MISS| A
    A -->|3. query on miss| D[(Database)]
    A -->|4. store for next time| K
```

This is the **cache-aside** (lazy-loading) pattern — the app always talks to the cache *first* and only "falls aside" to the database when the cache can't help. Following the numbered arrows:

1. **Ask the cache first** — the app server needs `user:42`, so it sends a `GET user:42` to the cache server (Redis) before touching the database.
2. **The cache answers one of two ways:**
   - **2a — HIT:** the key is in RAM, so the cache returns it **instantly** (well under a millisecond). The flow stops here — steps 3 and 4 are skipped, and the database is never touched.
   - **2b — MISS:** the key isn't there. The cache replies "not found" (the dotted arrow), handing control back to the app.
3. **Fall back to the database** — only on a miss does the app run the real query against the database server (slower: ~10–50 ms).
4. **Backfill the cache** — the app writes that fresh result into the cache so the **next** request for `user:42` becomes a fast hit (2a) instead of another miss.

A **TTL** (time-to-live) later expires the entry, forcing a fresh miss so the cached copy can't drift too far from the database's source of truth. The first read of any key is always a miss (steps 1 → 2b → 3 → 4); every read after that, until the TTL expires, is a cheap hit (steps 1 → 2a).

---

> **Analogy — the notepad on your desk.** Instead of walking to the archive room (database) for a number you look up constantly, you jot it on the sticky note at your desk (cache). The note isn't the official record and you might erase it, but reaching it is **instant**. The real difference in cost:
>
> | Source | Typical read latency |
> |---|---|
> | Cache (RAM) | **~0.2 ms** |
> | Database (disk + query) | ~10–50 ms |
>
> That's often a **50–100×** speedup for the hottest data.

##### <img src="https://cdn-icons-png.flaticon.com/512/6404/6404564.png" width="40"/> Use Cases

- Caching hot reads: sessions, profiles, product listings, computed results.
- Shared session/state store for stateless app servers.
- Rate limiting, leaderboards and real-time counters.

##### <img src="https://cdn-icons-png.flaticon.com/512/6675/6675847.png" width="40"> Limitations

- Not durable — a restart can wipe everything (unless persistence is configured).
- **Stale data** risk: the cache can disagree with the database until it expires.
- Invalidation is famously hard — deciding *when* to drop or refresh entries.

---

> **Scenario — surviving the thundering herd.** With a 90% hit rate, a cache serving **20,000 reads/sec** sends only **2,000/sec** through to the database. But if a popular key expires at the exact moment traffic peaks, thousands of requests miss *simultaneously* and stampede the database at once (the "thundering herd") — which is why teams add jittered TTLs, request coalescing or "stale-while-revalidate" so one miss refills the key while everyone else keeps reading the old value.

---

The five types are **layers, not rivals** — a single `/api/checkout` request typically flows **client → proxy → web server → application server → cache → database**, with each server doing the one job it is best at. Mastering servers in system design is mostly about placing the right responsibility at the right hop.

---

### <img src="https://cdn-icons-png.flaticon.com/512/3345/3345293.png" width="80"> Resources:

- https://aws.amazon.com/what-is/web-server/
- https://www.nginx.com/resources/glossary/reverse-proxy-server/
- https://redis.io/docs/latest/develop/use/patterns/
