
# What is a Load Balancer?

## <img src="https://cdn-icons-png.flaticon.com/512/8592/8592294.png" width="10%"/> Overview

---

A **load balancer** is the component that sits in front of a group of servers and **spreads incoming requests across them** so no single server is overwhelmed. It is the "traffic cop" of a distributed system: clients send their request to **one** address, and the load balancer decides **which** of the many backends behind it should actually handle it.

Its job is to answer a simple question on every request — *"who is the best server to send this to right now?"* — while making a pool of many machines look like a single, always-available service. If a backend crashes, the load balancer stops sending it traffic; if traffic grows, more backends can be added behind the same front door without the client ever noticing.

Load balancers are usually classified by **where in the network stack they make their decision** (the OSI layer) and by **how far apart** the servers they balance are:

| Type | Decides based on | Examples | Best indicated for |
|---|---|---|---|
| **Layer 4 (Transport)** | IP address + TCP/UDP port | AWS NLB, HAProxy (TCP mode) | Raw speed, any protocol, millions of connections |
| **Layer 7 (Application)** | HTTP content: URL, headers, cookies | Nginx, AWS ALB, Traefik | Smart routing, path/host rules, TLS termination |
| **Global / DNS (GSLB)** | Client location, region health | Route 53, Cloudflare, Akamai | Multi-region, disaster recovery, lowest latency |

---

### <img src="https://cdn-icons-png.flaticon.com/512/7963/7963858.png" width="80"/> Introduction

A load balancer works as the **single entry point** to a pool of identical (or specialized) backends. Clients connect to the load balancer's address — usually a stable virtual IP or hostname like `api.shop.com` — and the load balancer relays each request to a chosen backend, then returns the response. The client never learns, and never needs to learn, the real addresses of the servers doing the work.

Two mechanisms make this possible. First, a **balancing algorithm** (round robin, least connections, hashing, …) picks the target for each request. Second, continuous **health checks** probe each backend ("are you still alive and ready?") so that failing or overloaded servers are quietly pulled out of rotation and added back when they recover.

The payoff is that the load balancer turns many fragile, finite machines into **one elastic, resilient service**. It is what makes **horizontal scaling** practical (add more boxes instead of a bigger box) and what gives a system **high availability**, because the failure of any one backend becomes a routing decision instead of an outage.

---

### <img src="https://cdn-icons-png.flaticon.com/512/5557/5557844.png" width="80"/> Why use it?

- **High availability** — if one backend dies, traffic is instantly rerouted to healthy ones, so a single failure is never a user-facing outage.
- **Horizontal scalability** — add or remove backends behind the same address to match demand, without changing anything on the client.
- **Even resource use** — work is spread across the pool so no server sits idle while another melts down.
- **Health awareness** — automatic health checks keep traffic away from broken or slow instances.
- **A single front door** — clients talk to one stable endpoint; the messy reality of many servers is hidden behind it.
- **Zero-downtime deploys** — drain one backend at a time, update it, and return it to rotation while the others keep serving.
- **Security & offloading** — a central place to terminate TLS, apply rate limits and absorb or filter malicious traffic.

---

### <img src="https://cdn-icons-png.flaticon.com/512/16682/16682307.png" width="80"/> Types

#### <img src="https://cdn-icons-png.flaticon.com/512/4902/4902644.png" width="60"/> Type 1 — Layer 4 (Transport) Load Balancer

A load balancer that routes using only the **transport-layer** facts of a connection: the source/destination **IP address and port**. It does **not** open the packets or understand HTTP — it simply forwards TCP/UDP streams to a chosen backend. Because it reads so little, it is extremely **fast** and works with **any** protocol.

##### <img src="https://cdn-icons-png.flaticon.com/512/7527/7527144.png" width="40"/> How it works?

```mermaid
sequenceDiagram
    participant C as Client
    participant L as L4 Load Balancer
    participant S1 as Server 1
    participant S2 as Server 2
    C->>L: TCP connect to 1.2.3.4:443
    Note over L: pick backend by IP/port<br/>(does NOT read the payload)
    L->>S1: forward the TCP stream
    S1-->>L: response bytes
    L-->>C: response bytes
    C->>L: new TCP connect
    L->>S2: forward (next backend)
```

**Reading the diagram:** the client opens a connection to the load balancer's virtual IP. The L4 balancer looks only at connection-level information (addresses and ports), picks a backend, and then shuttles the raw bytes back and forth. It treats the traffic as an opaque pipe — it never parses the request.

---

> **Analogy — the postal sorting machine.** An L4 balancer is like a sorter that reads only the **zip code** on the envelope and drops it into the right regional bin. It is blazingly fast because it never opens the letter to read what's inside — but for the same reason it can't make decisions based on the *content* of the message.

##### <img src="https://cdn-icons-png.flaticon.com/512/6404/6404564.png" width="40"/> Use Cases

- Extremely high-throughput, low-latency traffic (millions of concurrent connections).
- Non-HTTP protocols: databases, game servers, message brokers, raw TCP/UDP.
- When routing decisions don't depend on request content.

##### <img src="https://cdn-icons-png.flaticon.com/512/6675/6675847.png" width="40"> Limitations

- Can't route by URL, header or cookie — it's blind to the application layer.
- Can't terminate TLS or inspect/modify HTTP (it never sees it).
- Smart features like content-based routing or caching are impossible here.

---

> **Scenario — raw speed at scale.** A multiplayer game pushes **2,000,000** concurrent UDP connections. An L4 balancer forwards these at near-wire speed because each packet costs only a cheap address lookup — no parsing, no TLS, no per-request logic. The same box asked to inspect HTTP on every packet would need far more CPU and fall over long before reaching that number.

#### <img src="https://cdn-icons-png.flaticon.com/512/4902/4902644.png" width="60"/> Type 2 — Layer 7 (Application) Load Balancer

A load balancer that reads the **application-layer** content — for HTTP that means the **URL path, host, headers, cookies and method** — and routes based on what the request actually *says*. It is slower per request than L4 (it must parse the request), but far **smarter**: it can send `/images/*` to one pool and `/api/*` to another, terminate TLS, and rewrite or cache responses.

##### <img src="https://cdn-icons-png.flaticon.com/512/7527/7527144.png" width="40"/> How it works?

```mermaid
flowchart LR
    C[Client] --> L7[L7 Load Balancer]
    L7 -->|path = /api/*| A1[API Servers]
    L7 -->|path = /images/*| A2[Static / Image Servers]
    L7 -->|path = /checkout| A3[Payment Servers]
    L7 -.terminates TLS<br/>+ reads headers/cookies.-> L7
```

**Reading the diagram:** the balancer accepts the HTTPS request, **decrypts** it, inspects the path (and optionally headers or cookies), and routes each request to the backend pool responsible for that kind of work. One hostname can thus fan out to many specialized services based on the request's meaning.

---

> **Analogy — the hotel concierge.** Where the L4 sorter only reads the zip code, the L7 balancer is a concierge who **reads the whole request** and sends you to exactly the right department: "spa questions to the 2nd floor, billing to the back office, room service to the kitchen." It costs a moment to read and understand you, but you always end up in the right place.

##### <img src="https://cdn-icons-png.flaticon.com/512/6404/6404564.png" width="40"/> Use Cases

- Content-based routing: send different paths/hosts to different service pools.
- TLS termination, HTTP/2 or HTTP/3, compression and response caching at the edge.
- Sticky sessions by cookie, A/B testing, canary releases and WAF rules.

##### <img src="https://cdn-icons-png.flaticon.com/512/6675/6675847.png" width="40"> Limitations

- Higher per-request cost — it must parse (and often decrypt) every request.
- Only understands application protocols it supports (mostly HTTP/HTTPS/gRPC).
- More configuration surface means more ways to misroute or misconfigure.

---

> **Scenario — one hostname, many services.** `shop.com` must serve a React app, a REST API and a payment flow, each on its own autoscaling pool. A single L7 balancer maps `/` → web pool, `/api/*` → API pool, and `/checkout` → payment pool — so the client sees one clean domain while three independent fleets scale on their own, and a spike in checkouts never steals capacity from image serving.

#### <img src="https://cdn-icons-png.flaticon.com/512/4902/4902644.png" width="60"/> Type 3 — Global / DNS Load Balancer (GSLB)

A load balancer that works at the **DNS level** to distribute traffic **across regions or data centers**, not just across servers in one building. When a client resolves your hostname, the GSLB returns the IP of the **best** location for *that* client — usually the nearest healthy region — then a local (L4/L7) balancer takes over inside that region.

##### <img src="https://cdn-icons-png.flaticon.com/512/7527/7527144.png" width="40"/> How it works?

```mermaid
flowchart TB
    U1[User in Europe] -->|DNS: api.shop.com?| G[Global DNS Load Balancer]
    U2[User in USA] -->|DNS: api.shop.com?| G
    G -->|return EU IP| EU[EU Region<br/>local LB + servers]
    G -->|return US IP| US[US Region<br/>local LB + servers]
    G -.health-checks each region.-> G
```

**Reading the diagram:** two users ask DNS to resolve the same hostname. The global balancer answers **differently** depending on where each user is (and which regions are healthy), steering the European user to the EU region and the US user to the US region. Each region then has its own local load balancer fronting its own servers.

---

> **Analogy — a franchise with one phone number.** You dial one national number (the hostname), and the system automatically connects you to the **branch nearest you**. If that branch is closed (a region is down), the call is rerouted to the next nearest open branch — the caller never dials a different number.

##### <img src="https://cdn-icons-png.flaticon.com/512/6404/6404564.png" width="40"/> Use Cases

- Multi-region deployments serving a global audience with low latency.
- Disaster recovery / failover: route away from an entire region that goes down.
- Compliance routing (keep EU users' traffic in the EU).

##### <img src="https://cdn-icons-png.flaticon.com/512/6675/6675847.png" width="40"> Limitations

- **DNS caching / TTLs** mean failover isn't instant — clients may cling to a stale IP for the TTL window.
- Coarse-grained: it balances *regions*, not individual requests or connections.
- Needs real per-region health data, which is harder to measure than a single server's.

---

> **Scenario — surviving a regional outage.** An entire US data center goes dark. With a GSLB and a short DNS TTL (say **60s**), health checks mark the US region unhealthy and new lookups for `api.shop.com` start returning the **EU** IP within about a minute — so US users fail over to Europe (a bit slower, but *up*) instead of hitting a dead site. Without it, every US user would stare at a timeout until the data center came back.

---

### <img src="https://cdn-icons-png.flaticon.com/512/2299/2299623.png" width="80"/> Components

The *type* decides **where** a balancer makes its decision. The components below are what it works with: the **algorithms** that decide **how** it picks a backend (interchangeable "brains" for any L4 or L7 balancer) and the **server pool** that receives the requests.

#### <img src="https://cdn-icons-png.flaticon.com/512/2581/2581930.png" width="60"/> Algorithm 1 — Round Robin

The simplest strategy: hand requests to backends **in turn**, one after another, cycling back to the start. Request 1 → Server A, request 2 → Server B, request 3 → Server C, request 4 → Server A again.

##### <img src="https://cdn-icons-png.flaticon.com/512/7527/7527144.png" width="40"/> How it works?

```mermaid
flowchart LR
    R1[Req 1] --> A[Server A]
    R2[Req 2] --> B[Server B]
    R3[Req 3] --> C[Server C]
    R4[Req 4] --> A
    R5[Req 5] --> B
```

**Reading the diagram:** requests are dealt out like cards around a table — each server gets the next one in strict rotation, regardless of how busy it currently is.

---

> **Analogy — dealing cards.** The dealer goes around the table giving one card to each player in order, never skipping or doubling up. Fair and effortless — **as long as every player can handle a card equally fast.** A **weighted** round robin extends this by giving stronger servers *more* cards per lap (e.g. a 2× machine gets 2 requests for every 1 a smaller one gets).

##### <img src="https://cdn-icons-png.flaticon.com/512/6404/6404564.png" width="40"/> Use Cases

- Backends with roughly **equal capacity** and short, uniform requests.
- A sensible, low-cost default when requests cost about the same.

##### <img src="https://cdn-icons-png.flaticon.com/512/6675/6675847.png" width="40"> Limitations

- Ignores how busy each server is — a slow server still gets its full share.
- Uneven request costs (one slow query, many fast ones) cause imbalance.

---

> **Scenario — when "fair" isn't balanced.** Five requests are dealt round-robin, but request 3 is a heavy **10-second** report while the rest take 50 ms. Server C is now pinned for 10 seconds, yet round robin cheerfully keeps sending it its turn anyway — because it counts *requests*, not *load*. This is exactly the gap **least connections** closes.

#### <img src="https://cdn-icons-png.flaticon.com/512/2581/2581930.png" width="60"/> Algorithm 2 — Least Connections

Send each new request to the backend that currently has the **fewest active connections**. Instead of blindly rotating, the balancer looks at real-time load and favors whichever server is least busy right now.

##### <img src="https://cdn-icons-png.flaticon.com/512/7527/7527144.png" width="40"/> How it works?

```mermaid
flowchart LR
    N[New Request] --> L{Fewest active<br/>connections?}
    L -->|A: 8 conns| A[Server A]
    L -->|B: 3 conns ✅| B[Server B]
    L -->|C: 7 conns| C[Server C]
```

**Reading the diagram:** before routing, the balancer checks each backend's live connection count and sends the new request to the least-loaded one (Server B, with 3). The decision adapts continuously as connections open and close.

---

> **Analogy — the supermarket checkout.** You don't join the *next* lane in order — you scan the lanes and head for the one with the **shortest queue**. If one shopper has a huge cart (a long-lived request), their lane stays long and new shoppers naturally flow to the emptier lanes.

##### <img src="https://cdn-icons-png.flaticon.com/512/6404/6404564.png" width="40"/> Use Cases

- **Long-lived or uneven** requests (streaming, WebSockets, slow queries).
- Backends whose per-request time varies a lot.

##### <img src="https://cdn-icons-png.flaticon.com/512/6675/6675847.png" width="40"> Limitations

- Connection count ≠ actual CPU load; a server can be busy with few connections.
- Slightly more state to track than plain round robin.

---

> **Scenario — absorbing the slow query.** Reusing the earlier case: request 3 is a 10-second report. Under least connections, while Server C holds that one long connection, the balancer *sees* its higher count and routes the next fast requests to A and B instead — so the heavy job doesn't drag down the users behind it. Load, not turn order, drives the choice.

#### <img src="https://cdn-icons-png.flaticon.com/512/2581/2581930.png" width="60"/> Algorithm 3 — IP Hash (Sticky Sessions)

Compute a **hash of the client's IP** (or a session key) and always map that client to the **same** backend. The same user keeps landing on the same server for the life of the mapping — this is how **session affinity** ("sticky sessions") is achieved.

##### <img src="https://cdn-icons-png.flaticon.com/512/7527/7527144.png" width="40"/> How it works?

```mermaid
flowchart LR
    C1[Client 1.1.1.1] -->|hash → A| A[Server A]
    C2[Client 2.2.2.2] -->|hash → C| C[Server C]
    C1b[Client 1.1.1.1<br/>returns later] -->|same hash → A| A
```

**Reading the diagram:** each client IP is run through the same hash function, which deterministically yields a backend. Because the input (the IP) doesn't change, the same client is pinned to the same server on every visit — even after a gap.

---

> **Analogy — your assigned doctor.** At the clinic you always see **the same doctor**, who already knows your history, instead of a random one each visit. Convenient — but if your doctor is out sick (the server goes down), your record (in-memory session) may be stranded until you're reassigned.

##### <img src="https://cdn-icons-png.flaticon.com/512/6404/6404564.png" width="40"/> Use Cases

- Legacy apps that keep **session state in server memory**.
- Caches or connections that benefit from a client reusing the same backend.

##### <img src="https://cdn-icons-png.flaticon.com/512/6675/6675847.png" width="40"> Limitations

- If a backend dies, every client hashed to it loses its session/state.
- Can become **uneven** — a few busy IPs (e.g. a corporate NAT) overload one server.
- Adding/removing servers reshuffles the mapping and breaks existing stickiness.

---

> **Scenario — stickiness vs. statelessness.** An old app stores login sessions in each server's RAM, so IP hash keeps users pinned to "their" server and keeps them logged in. But when that server is redeployed, those users are logged out. The modern fix is to delete the need for stickiness entirely — move sessions into a **shared cache (Redis)** so any backend can serve any user, and fall back to plain **least connections**.

---

#### <img src="https://cdn-icons-png.flaticon.com/512/2581/2581930.png" width="60"/> Component — Autoscaling Server Pool

The group of identical servers behind the balancer, whose size **grows and shrinks with traffic**. An **autoscaler** adds or removes servers, and the load balancer spreads requests across whichever ones are healthy at that moment.

##### <img src="https://cdn-icons-png.flaticon.com/512/7527/7527144.png" width="40"/> How it works?

```mermaid
flowchart LR
    U[Thousands of users] -->|requests to api.shop.com| LB[Load Balancer]
    LB --> S1[Server 1]
    LB --> S2[Server 2]
    LB --> S3[Server 3]
    LB -.->|added on demand| SN[Servers 4 to 12]
    S1 & S2 & S3 & SN --> R[(Shared cache<br/>sessions)]
    S1 & S2 & S3 & SN --> DB[(Database)]
    M[Autoscaler] -.watches load.-> LB
    M -.adds / removes servers.-> SN
```

**Reading the diagram:** users only know the load balancer's address. It spreads their requests across whichever servers are healthy at that moment. The autoscaler watches the load and changes the size of the pool, and the servers keep sessions in a shared cache, so any server can answer any request.

**What happens step by step:**

1. The sale starts and traffic climbs, pushing the 3 servers past the 70% target.
2. The autoscaler launches new servers.
3. The load balancer **health-checks** each new server and sends it traffic only once it is ready.
4. The same requests are now shared by more machines, so the load on each one drops. Clients change nothing.
5. When the sale ends, extra servers are **drained** (they finish their current requests, receive no new ones) and then removed.

---

> **Scenario — a flash sale.** Each server of an online store handles about **500 requests/s**, and the autoscaler keeps each one near **70%** of that (about 350 requests/s).

| Moment | Total traffic | Servers | Per server | Capacity used |
|---|---|---|---|---|
| Quiet night | 300 req/s | 2 (minimum, for availability) | 150 req/s | 30% |
| Normal day | 1,000 req/s | 3 | ~333 req/s | ~67% |
| Flash sale | 4,000 req/s | 12 | ~333 req/s | ~67% |
| One server crashes during the sale | 4,000 req/s | 11 | ~364 req/s | ~73% |

##### <img src="https://cdn-icons-png.flaticon.com/512/6404/6404564.png" width="40"/> Use Cases

- Traffic with large peaks and quiet periods, such as flash sales, ticket releases or business-hours apps.
- **Stateless** services, where sessions live in a shared cache and any server can answer any request.
- Replacing failed servers automatically to keep a minimum number running.

##### <img src="https://cdn-icons-png.flaticon.com/512/6675/6675847.png" width="40"> Limitations

- Scaling is not instant: a new server may take a minute or more to boot, so keep spare capacity or scale ahead of a planned sale.
- The bottleneck can move: 12 servers send far more queries to the **database**, which may then need caching or read replicas.
- The load balancer itself must be redundant, or it becomes the single point of failure.

---

> **Analogy — opening more checkout lanes.** When the supermarket fills up, the manager opens more lanes; when it empties, they close them after the last shopper in each one is served.

---

### <img src="https://cdn-icons-png.flaticon.com/512/3345/3345293.png" width="80"> Resources:

- https://aws.amazon.com/what-is/load-balancing/
- https://www.nginx.com/resources/glossary/load-balancing/
- https://www.cloudflare.com/learning/performance/what-is-load-balancing/
- https://learn.microsoft.com/en-us/azure/architecture/guide/technology-choices/load-balancing-overview
