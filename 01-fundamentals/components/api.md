
# What is an API?

## <img src="https://cdn-icons-png.flaticon.com/512/8592/8592294.png" width="10%"/> Overview

---

An **API (Application Programming Interface)** is a contract that lets two pieces of software talk to each other without knowing how the other is built. It defines *what* can be requested, *how* to request it, and *what* comes back — hiding the internal details behind a stable, documented interface.

In system design, the API is the **front door** of a service: clients, mobile apps, other microservices and third parties never touch the database or the business logic directly. They all go through the API, which decides what is allowed, validates the input and shapes the response.

Different needs lead to different **API styles**. The main ones are:

| Style | How it communicates | Format | Best indicated for |
|---|---|---|---|
| **REST** | Stateless HTTP verbs over resources (URLs) | JSON | Public web/mobile APIs, CRUD services |
| **GraphQL** | Single endpoint, client asks for exact fields | JSON | Rich clients that need flexible, precise data |
| **gRPC** | Binary RPC over HTTP/2 with a strict schema | Protobuf | Fast internal service-to-service calls |
| **WebSocket** | Persistent, bidirectional connection | Any | Real-time, push-based apps |
| **SOAP** | Strict, contract-first messaging | XML | Legacy enterprise, banking, high-compliance |

---

### <img src="https://cdn-icons-png.flaticon.com/512/7963/7963858.png" width="80"/> Introduction

An API works as a request/response **contract** between a **client** (the caller) and a **server** (the provider). The client sends a request that follows the agreed format; the server processes it and returns a response with data and a status.

The power of an API is **abstraction**: the client doesn't care whether the data lives in PostgreSQL, comes from a cache, or is assembled from three other services. As long as the contract stays the same, the team behind the API can rewrite everything underneath without breaking a single caller.

In a system design context, the API layer is also where **cross-cutting concerns** live — authentication, authorization, rate limiting, validation and versioning — which is why it sits right behind the load balancer and in front of the actual business logic.

---

### <img src="https://cdn-icons-png.flaticon.com/512/5557/5557844.png" width="80"/> Why use it?

- **Decoupling** — clients depend on a stable contract, not on internal implementation.
- **Reusability** — one API can serve a web app, a mobile app and partners at once.
- **Security** — a single controlled entry point to enforce auth, validation and rate limits.
- **Interoperability** — different languages and platforms communicate over a shared format.
- **Scalability** — stateless APIs can be replicated behind a load balancer on demand.
- **Evolvability** — versioning lets the backend change without breaking existing callers.

---

### <img src="https://cdn-icons-png.flaticon.com/512/16682/16682307.png" width="80"/> Types

#### <img src="https://cdn-icons-png.flaticon.com/512/4902/4902644.png" width="60"/> Type 1 — REST

An architectural style built on top of HTTP. Everything is modeled as a **resource** (a user, an order) identified by a URL, and acted on with standard HTTP verbs (`GET`, `POST`, `PUT`, `DELETE`). Each request is **stateless** — it carries everything the server needs.

##### <img src="https://cdn-icons-png.flaticon.com/512/7527/7527144.png" width="40"/> How it works?

```mermaid
sequenceDiagram
    participant C as Client
    participant A as REST API
    participant D as Database
    C->>A: GET /users/42
    A->>D: SELECT * FROM users WHERE id=42
    D-->>A: row
    A-->>C: 200 OK { "id": 42, "name": "Alice" }
```

The client calls a URL with a verb; the server maps that to an action, talks to the database, and returns a JSON body plus an HTTP status code. Because it is stateless, any server replica can answer any request.

---

> **Analogy — a restaurant menu.** The menu lists exactly what you can order (`GET /dishes`), how to order (`POST /orders`) and how to cancel (`DELETE /orders/7`). You never enter the kitchen; you just use the agreed items. The HTTP status is the waiter's answer:
>
> | Status | Meaning |
> |---|---|
> | **200** | Here is your dish |
> | **201** | Your order was created |
> | **404** | That dish isn't on the menu |
> | **401** | You're not allowed to order |
>
> A single `GET /products/9` is one clean round-trip of a few KB — simple enough that browsers, mobile apps and `curl` all speak it with no special tooling.

##### <img src="https://cdn-icons-png.flaticon.com/512/6404/6404564.png" width="40"/> Use Cases

- Public web and mobile APIs where simplicity and caching matter.
- Standard CRUD services over clear resources.
- Any integration where broad client compatibility is required.

##### <img src="https://cdn-icons-png.flaticon.com/512/6675/6675847.png" width="40"> Limitations

- **Over-fetching / under-fetching** — endpoints return fixed shapes, rarely the exact fields a client wants.
- Complex screens often need **multiple round-trips** to several endpoints.
- No built-in schema/type contract; relies on external docs (e.g. OpenAPI).

---

> **Scenario — the mobile screen problem.** A profile screen needs a user's name, their last 3 orders and their loyalty points. With REST that's often **3 calls**: `GET /users/42`, `GET /users/42/orders?limit=3`, `GET /users/42/points`. On a slow 4G link at ~150 ms each, that's **~450 ms** of latency and three payloads — and `GET /users/42` still returns 20 fields the screen never shows.

#### <img src="https://cdn-icons-png.flaticon.com/512/4902/4902644.png" width="60"/> Type 2 — GraphQL

A query language for APIs with a **single endpoint**. Instead of many fixed URLs, the client sends a query describing *exactly* the fields and relationships it wants, and gets back precisely that shape — no more, no less.

##### <img src="https://cdn-icons-png.flaticon.com/512/7527/7527144.png" width="40"/> How it works?

```mermaid
flowchart LR
    C[Client] -->|query users+orders+points| G[GraphQL Server]
    G --> R1[Users service]
    G --> R2[Orders service]
    G --> R3[Points service]
    R1 --> G
    R2 --> G
    R3 --> G
    G -->|one JSON, exact fields| C
```

The client posts one query to one endpoint. A resolver on the server fetches each requested field — possibly from several sources — and assembles a single response matching the query's shape.

---

> **Analogy — a buffet with a checklist.** Instead of accepting fixed plates (REST endpoints), you tick exactly what you want on one form, hand it in once, and get back one tray with only those items. The same profile screen becomes **one request**:
>
> ```graphql
> {
>   user(id: 42) {
>     name
>     orders(last: 3) { id total }
>     points
>   }
> }
> ```
>
> One round-trip (~150 ms instead of ~450 ms), and the payload carries *only* `name`, 3 orders and `points` — no wasted fields.

##### <img src="https://cdn-icons-png.flaticon.com/512/6404/6404564.png" width="40"/> Use Cases

- Mobile and rich front-ends that need flexible, precise data.
- Aggregating several backend services behind one graph.
- Rapidly evolving UIs where client data needs change often.

##### <img src="https://cdn-icons-png.flaticon.com/512/6675/6675847.png" width="40"> Limitations

- HTTP caching is harder (everything is a `POST` to one URL).
- A careless query can trigger expensive, deep fetches (**N+1 problem**).
- More server-side complexity: schema, resolvers and query-cost control.

---

> **Scenario — the expensive query.** Because the client controls the shape, nothing stops someone asking for `users { friends { friends { friends { name } } } }`. One innocent-looking query can explode into **thousands** of database hits (the N+1 problem), so the team must add query-depth limits, cost analysis and `DataLoader` batching — complexity a fixed REST endpoint never faced.

#### <img src="https://cdn-icons-png.flaticon.com/512/4902/4902644.png" width="60"/> Type 3 — gRPC

A high-performance **Remote Procedure Call** framework. You define the service and messages in a `.proto` schema; calls are serialized to compact **binary** (Protobuf) and sent over **HTTP/2**, so a client calls a remote method as if it were local.

##### <img src="https://cdn-icons-png.flaticon.com/512/7527/7527144.png" width="40"/> How it works?

```mermaid
flowchart TB
    PROTO["user.proto<br/>rpc GetUser(UserId) → User"]
    PROTO -. generates .-> STUB["Client stub<br/>(Service A)"]
    PROTO -. generates .-> SRV["Server code<br/>(Service B)"]
    STUB -->|"① call GetUser(42) — binary / HTTP2"| SRV
    SRV -->|"② return User {42, Alice} — binary / HTTP2"| STUB
```

A shared `.proto` file generates client **stubs** and server code in many languages. The client calls a generated method; the arguments travel as compact binary over a persistent HTTP/2 connection, and the typed response comes back.

---

> **Analogy — a pre-printed order form vs. a handwritten letter.** JSON is a verbose handwritten letter; Protobuf is a tiny coded form where field `1` means `id`. The savings are real for internal traffic:
>
> | | REST + JSON | gRPC + Protobuf |
> |---|---|---|
> | Payload size | ~1.0 KB | **~0.3 KB** |
> | Transport | HTTP/1.1, text | **HTTP/2, binary** |
> | Contract | external docs | **enforced `.proto`** |
> | Streaming | limited | **native bidirectional** |
>
> Across **millions** of internal calls between microservices, smaller payloads plus HTTP/2 multiplexing can cut latency and bandwidth several-fold.

##### <img src="https://cdn-icons-png.flaticon.com/512/6404/6404564.png" width="40"/> Use Cases

- Fast service-to-service communication inside a microservices cluster.
- Low-latency, high-throughput internal systems.
- Streaming data between services (bidirectional streams).

##### <img src="https://cdn-icons-png.flaticon.com/512/6675/6675847.png" width="40"> Limitations

- **Not browser-friendly** — needs a proxy (gRPC-Web) to reach the web directly.
- Binary payloads aren't human-readable, so debugging is harder.
- Tighter coupling to the shared `.proto` schema across teams.

---

> **Scenario — great inside, awkward outside.** Two backend services exchanging **50,000 calls/sec** love gRPC's binary speed. But when the public mobile app tries to call the same endpoint, it hits a wall: browsers can't speak raw gRPC, so the team must stand up a **gRPC-Web proxy** or expose a separate REST gateway — which is exactly why gRPC usually stays *internal* while REST/GraphQL face the outside world.

#### <img src="https://cdn-icons-png.flaticon.com/512/4902/4902644.png" width="60"/> Type 4 — WebSocket

A protocol that upgrades a single HTTP connection into a **persistent, bidirectional channel**. Once open, both client and server can push messages at any time, without the client having to ask first.

##### <img src="https://cdn-icons-png.flaticon.com/512/7527/7527144.png" width="40"/> How it works?

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: HTTP Upgrade (handshake)
    S-->>C: 101 Switching Protocols
    Note over C,S: Connection stays open
    S-->>C: push: new message
    C->>S: send: typing...
    S-->>C: push: price update
```

After a one-time handshake, the connection stays open. Either side sends frames whenever it has something to say, so the server can **push** updates instantly instead of waiting to be polled.

---

> **Analogy — a phone call vs. sending letters.** REST is mailing a letter and waiting for a reply each time; WebSocket is an open phone line where either side just talks. For a live chat:
>
> | Approach | To receive new messages |
> |---|---|
> | REST polling | ask *"anything new?"* every **2 s** — mostly "no" |
> | **WebSocket** | server **pushes** the moment a message arrives |
>
> Polling 10,000 users every 2 s is ~**5,000 wasted requests/sec**; one WebSocket per user sends data only when something actually changes — near-zero delay, far less traffic.

##### <img src="https://cdn-icons-png.flaticon.com/512/6404/6404564.png" width="40"/> Use Cases

- Chat and messaging applications.
- Live dashboards, stock tickers and sports scores.
- Multiplayer games and collaborative editing.

##### <img src="https://cdn-icons-png.flaticon.com/512/6675/6675847.png" width="40"> Limitations

- **Stateful** — each open connection consumes server memory, complicating scaling.
- Doesn't benefit from standard HTTP caching.
- Needs extra handling for reconnection and load balancing (sticky sessions).

---

> **Scenario — the cost of staying connected.** A live sports app with **1 million** concurrent fans means 1 million open WebSocket connections held in memory across your servers. Unlike stateless REST — where any replica answers any request — a dropped server drops thousands of live connections at once, so you need connection managers, heartbeats and a pub/sub layer (e.g. Redis) just to fan a single score update out to everyone.

#### <img src="https://cdn-icons-png.flaticon.com/512/4902/4902644.png" width="60"/> Type 5 — SOAP

A strict, **contract-first** messaging protocol built on XML. The service is described by a formal **WSDL** document, and every message follows a rigid envelope with built-in standards for security and transactions.

##### <img src="https://cdn-icons-png.flaticon.com/512/7527/7527144.png" width="40"/> How it works?

```mermaid
flowchart LR
    C[Client] -->|SOAP XML envelope| S[SOAP Service]
    W[WSDL contract] -.describes.-> S
    W -.generates.-> C
    S -->|XML response| C
```

A WSDL file formally defines every operation and message type. The client wraps its call in a standardized XML **envelope** (header + body); the server validates it against the contract and replies with another XML envelope.

---

> **Analogy — a notarized legal contract.** Where REST is a casual note, SOAP is a notarized document: rigid format, signatures, stamps — heavy, but ironclad. It ships enterprise-grade guarantees *in the protocol itself*:
>
> | Feature | REST | SOAP |
> |---|---|---|
> | Format | JSON (light) | **XML envelope (verbose)** |
> | Contract | optional | **mandatory (WSDL)** |
> | Security | add-on (TLS, OAuth) | **built-in (WS-Security)** |
> | Transactions | manual | **built-in (ACID, WS-AT)** |
>
> A SOAP payload is often **several times larger** than the JSON equivalent — the price paid for formal, enforceable guarantees.

##### <img src="https://cdn-icons-png.flaticon.com/512/6404/6404564.png" width="40"/> Use Cases

- Banking, payments and insurance systems.
- Enterprise integrations with strict compliance requirements.
- Legacy systems where WSDL contracts are already in place.

##### <img src="https://cdn-icons-png.flaticon.com/512/6675/6675847.png" width="40"> Limitations

- Verbose XML makes payloads large and slower to parse.
- Steep learning curve and heavy tooling.
- Overkill for simple, public-facing web and mobile APIs.

---

> **Scenario — right for a bank, wrong for an app.** For a **funds transfer** that must be atomic and auditable, SOAP's built-in WS-Security and transaction support are exactly what you want. But put that same protocol behind a mobile weather app and every request balloons into a bulky XML envelope with headers and signatures — **several KB** to fetch a single temperature that REST would return in a few bytes of JSON. The formality that protects the bank just becomes dead weight.

### <img src="https://cdn-icons-png.flaticon.com/512/3345/3345293.png" width="80"> Resources:

- https://www.redhat.com/en/topics/api/what-are-application-programming-interfaces
- https://aws.amazon.com/what-is/api/
