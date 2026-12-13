
# What is a CDN (Content Delivery Network)?

## <img src="https://cdn-icons-png.flaticon.com/512/8592/8592294.png" width="10%"/> Overview

---

A **CDN (Content Delivery Network)** is a **geographically distributed network of servers** that stores copies of your content close to your users, so each request is answered by a nearby machine instead of travelling all the way to your origin server. It is the "distance-killer" of system design: while the origin holds the master copy, the CDN keeps **cached copies at the edge** — in dozens or hundreds of locations worldwide — and serves whichever one is closest to the person asking.

In system design, a CDN sits **between the client and the origin**. The user's request hits the nearest **edge server (Point of Presence, or PoP)** first. If that edge already has the content, it answers instantly; if not, it fetches it from the origin once, keeps a copy, and serves everyone else in that region from the cache. The origin does the work **once per region**, not once per user.

CDNs are usually classified by **how content gets onto the edge servers** and by **what kind of content they serve**:

| Type | How content arrives | Best indicated for |
|---|---|---|
| **Pull CDN** | Edge fetches from origin on the **first miss**, then caches | Sites with lots of content, unpredictable traffic |
| **Push CDN** | You **upload/publish** content to the CDN ahead of time | Small, stable asset sets; large files; infrequent updates |
| **Static CDN** | Serves unchanging files (images, JS, CSS, video) | Assets that are identical for every user |
| **Dynamic CDN** | Accelerates personalized/changing responses via edge routing | APIs, personalized pages, dynamic acceleration |

---

### <img src="https://cdn-icons-png.flaticon.com/512/7963/7963858.png" width="80"/> Introduction

A CDN works by **replicating content outward** from a central origin to many edge locations. When a user in Tokyo and a user in São Paulo both request the same logo, neither waits for a round trip to a data center in Virginia — each is served by an edge server on their own continent. The physics is simple: light takes time, and shaving **thousands of kilometers** off every request removes **tens to hundreds of milliseconds** of latency.

The defining trait of a CDN is **caching at the edge**. Each edge server keeps content for a defined **TTL (time-to-live)**. Within that window, requests are **cache hits** served from the edge in milliseconds; when the TTL expires (or the cache is empty), the next request is a **cache miss** that reaches back to the origin, refreshes the copy, and the cycle repeats. A well-tuned CDN serves **90–99%** of traffic from the edge and lets only a trickle through to the origin.

Beyond raw speed, a modern CDN also absorbs **load and attacks**: because the edge answers most requests, the origin is shielded from traffic spikes, and because there are hundreds of PoPs, a **DDoS** flood is spread thin across the whole network instead of crushing one server.

---

### <img src="https://cdn-icons-png.flaticon.com/512/5557/5557844.png" width="80"/> Why use it?

- **Lower latency** — content is served from a PoP physically near the user, cutting round-trip time dramatically.
- **Reduced origin load** — the edge absorbs most reads, so the origin does the work once per region instead of once per user.
- **Higher availability** — if the origin is slow or down, edges can keep serving cached content (and reroute around failed PoPs).
- **Bandwidth savings** — serving from the edge offloads expensive origin/egress bandwidth, often lowering cost.
- **Scalability** — traffic spikes are absorbed by a global fleet of servers instead of one data center.
- **Security** — CDNs provide TLS termination, DDoS mitigation, and often a Web Application Firewall (WAF) at the edge.

---

### <img src="https://cdn-icons-png.flaticon.com/512/16682/16682307.png" width="80"/> Types

#### <img src="https://cdn-icons-png.flaticon.com/512/4902/4902644.png" width="60"/> Type 1 — Pull CDN

A **pull CDN** lazily fills its cache: you change **nothing** about how you publish content. The first time someone requests a file through the edge, the edge has a **miss**, pulls the file from your origin, stores it, and serves it. Every later request in that region (until the TTL expires) is a fast **hit**. The CDN "pulls" content on demand.

##### <img src="https://cdn-icons-png.flaticon.com/512/7527/7527144.png" width="40"/> How it works?

```mermaid
sequenceDiagram
    participant U as User
    participant E as Edge Server (PoP)
    participant O as Origin
    U->>E: GET /logo.png (first request)
    E->>O: MISS — pull /logo.png
    O-->>E: 200 OK (file + TTL)
    E-->>U: 200 OK (now cached at edge)
    U->>E: GET /logo.png (later request)
    E-->>U: 200 OK (HIT — straight from edge)
```

**Reading the diagram:**

1. **First request** — the user asks the nearest edge for `/logo.png`. The edge has never seen it, so this is a **miss**.
2. **Edge pulls from origin** — the edge forwards the request upstream to the origin to get the real file.
3. **Origin responds** — the origin returns the file along with a TTL telling the edge how long it may reuse the copy.
4. **Edge serves + caches** — the edge hands the file to the user *and* keeps a local copy.
5. **Later request** — a second user in the same region asks for the same file.
6. **HIT** — the edge answers straight from its cache; the origin is never touched again until the TTL expires.

The edge acts as a self-filling cache sitting in front of the origin. Only the **first** request per region (or after a TTL expiry) touches the origin; the rest are served locally. You control freshness with `Cache-Control` headers and TTLs on the origin.

---

> **Analogy — the local library's inter-branch loan.** You ask your neighborhood branch for a book it doesn't have (miss). The branch orders one copy from the central archive (origin), then keeps it on the shelf. The next hundred readers who want that book borrow it right there (hits) — nobody else has to contact the central archive until the copy wears out (TTL).

##### <img src="https://cdn-icons-png.flaticon.com/512/6404/6404564.png" width="40"/> Use Cases

- Content-heavy sites where pre-uploading everything is impractical (news, blogs, e-commerce catalogs).
- Traffic that is **unpredictable** — only requested content gets cached, so storage follows demand.
- The common default: most general-purpose CDN setups are pull-based.

##### <img src="https://cdn-icons-png.flaticon.com/512/6675/6675847.png" width="40"> Limitations

- The **first request per region is slow** (a guaranteed miss that hits the origin).
- A "cold" cache after a TTL expiry or deploy can briefly stampede the origin.
- Less control over *exactly* what is cached and when, compared to pushing.

---

> **Scenario — the first-visitor tax.** A blog post goes viral and gets **100,000** hits across one region. With a pull CDN, exactly **1** of those requests is a miss that reaches the origin; the other **99,999** are served from the edge. The origin effectively handled the launch with a **single** request — the "cost" of pull is just that one unlucky first visitor who waited for the full round trip.

#### <img src="https://cdn-icons-png.flaticon.com/512/4902/4902644.png" width="60"/> Type 2 — Push CDN

A **push CDN** is filled **ahead of time**: *you* upload (publish) content to the CDN's storage whenever it changes, and the edges serve from that pre-placed copy. The CDN never has to "discover" content with a miss, because you put it there proactively. The CDN "receives" content from you.

##### <img src="https://cdn-icons-png.flaticon.com/512/7527/7527144.png" width="40"/> How it works?

```mermaid
sequenceDiagram
    participant D as Developer / CI
    participant C as CDN Storage
    participant E as Edge Server (PoP)
    participant U as User
    D->>C: PUSH /release/app-v2.js (on deploy)
    C->>E: distribute to edges
    U->>E: GET /release/app-v2.js
    E-->>U: 200 OK (HIT — already pre-placed)
```

**Reading the diagram:**

1. **Push on deploy** — the developer (or CI pipeline) uploads `/release/app-v2.js` to the CDN's storage as part of shipping the release.
2. **CDN distributes** — the CDN replicates that file out to its edge servers *before* any user asks for it.
3. **User request** — a user requests the file.
4. **HIT on first try** — because the file was pre-placed, even the very first visitor gets an edge hit; the origin is never involved in serving it.

Content is published to the CDN as part of your deploy/release step, and the CDN replicates it out to the edges. Because the content is already there, **even the first user gets a hit** — but it's now your job to re-push whenever the content changes, and to remove what's stale.

---

> **Analogy — stocking the vending machines.** Instead of waiting for someone to ask for a soda and then driving to the warehouse (pull), the supplier **pre-stocks** every machine before the crowd arrives. Everyone gets their drink instantly — but the supplier must remember to restock and to pull expired cans, because the machines won't fetch anything on their own.

##### <img src="https://cdn-icons-png.flaticon.com/512/6404/6404564.png" width="40"/> Use Cases

- **Large files** (software downloads, installers, game assets, big videos) you'd rather not pull on demand.
- Small, **stable** asset sets that change infrequently and on a known schedule.
- Workloads where you want **explicit control** over exactly what lives on the edge.

##### <img src="https://cdn-icons-png.flaticon.com/512/6675/6675847.png" width="40"> Limitations

- **You** manage freshness and cleanup — stale or orphaned files are your responsibility.
- Wasted storage if you push content that few users ever request.
- Extra publish step in your pipeline; frequently changing content becomes a chore.

---

> **Scenario — shipping a 4 GB game patch.** A studio releases a patch to **10 million** players at launch hour. With a push CDN, the patch is distributed to every PoP *before* the gate opens, so the first million simultaneous downloads are all edge hits — the origin is never asked for the 4 GB file during the stampede. A pull CDN would instead risk many regions missing at once and dragging that massive file from the origin repeatedly.

---

> **Push vs Pull at a glance:**
>
> | | Pull CDN | Push CDN |
> |---|---|---|
> | Who fills the cache | the **CDN**, on first miss | **you**, ahead of time |
> | First request | slow (guaranteed miss) | fast (already placed) |
> | Freshness managed by | TTL / origin headers | your publish step |
> | Best for | lots of changing content | large or stable files |

---

### <img src="https://cdn-icons-png.flaticon.com/512/2299/2299623.png" width="80"/> Components

#### <img src="https://cdn-icons-png.flaticon.com/512/2581/2581930.png" width="60"/> Component 1 — Edge Server / Point of Presence (PoP)

The **edge servers**, grouped into **PoPs**, are the heart of a CDN: the hundreds of cache locations scattered across the globe that actually answer users. A PoP is a cluster of caching servers in a specific city or region; the whole value of a CDN is having one **near** every user.

##### <img src="https://cdn-icons-png.flaticon.com/512/7527/7527144.png" width="40"/> How it works?

```mermaid
flowchart LR
    U1[User · Tokyo] --> P1[PoP · Tokyo]
    U2[User · London] --> P2[PoP · London]
    U3[User · São Paulo] --> P3[PoP · São Paulo]
    P1 -.miss.-> O[(Origin)]
    P2 -.miss.-> O
    P3 -.miss.-> O
```

**Reading the diagram:**

1. **Nearest PoP wins** — each user (Tokyo, London, São Paulo) is routed to the PoP on their own continent, not to a distant central server.
2. **Hits stay local** — whatever each PoP already has cached is served right there, in milliseconds.
3. **Only misses go upstream** — the dotted arrows show the single origin being contacted *only* when a PoP lacks the content, so its load is divided region by region instead of multiplied user by user.

Each user is routed to their **nearest** PoP (usually via DNS or Anycast). The PoP serves hits locally and only reaches back to the origin on a miss. Hundreds of PoPs mean the origin's workload is divided region by region, not multiplied user by user.

---

> **Analogy — neighborhood warehouses.** Instead of one giant central warehouse shipping to the whole planet, a retailer puts a small warehouse in every major city. Your order ships from across town, not across the ocean — and if one city's warehouse is swamped, it doesn't affect the others.

##### <img src="https://cdn-icons-png.flaticon.com/512/6404/6404564.png" width="40"/> Use Cases

- Serving cached static assets with single-digit-millisecond latency.
- TLS termination and request routing close to the user.
- Spreading traffic (and attack surface) across many independent locations.

##### <img src="https://cdn-icons-png.flaticon.com/512/6675/6675847.png" width="40"> Limitations

- Each PoP has **finite cache**; unpopular content gets evicted and re-fetched.
- More PoPs mean more places a cached copy can go **stale** or need invalidation.
- A misconfigured routing layer can send users to a far-away PoP, erasing the benefit.

---

> **Scenario — distance is latency.** A user in Sydney hitting an origin in Virginia faces a ~**200 ms** round trip just from geography. Put a PoP in Sydney and the same cached asset returns in ~**10 ms** — a **20×** improvement that no amount of faster origin hardware could buy, because the bottleneck was the **distance**, not the server.

#### <img src="https://cdn-icons-png.flaticon.com/512/2581/2581930.png" width="60"/> Component 2 — Origin Server

The **origin** is the **source of truth** — your own server or storage where the master, authoritative copy of every file lives. The CDN is just a fleet of caches in front of it; whenever the edge doesn't have (or can't trust) a copy, the origin is where the real answer comes from.

##### <img src="https://cdn-icons-png.flaticon.com/512/7527/7527144.png" width="40"/> How it works?

```mermaid
flowchart LR
    E[Edge Server] -->|HIT| U[User]
    E -.->|MISS: fetch fresh copy| O[(Origin Server)]
    O -.->|200 + Cache-Control / TTL| E
```

**Reading the diagram:**

1. **Hit path (solid arrow)** — when the edge already holds a valid copy, it answers the user directly and the origin is never touched.
2. **Miss path (dotted, upstream)** — only when the edge is missing or expired does it reach back to the origin for a fresh copy.
3. **Origin response (dotted, downstream)** — the origin returns the content stamped with `Cache-Control` / TTL rules that tell the edge how long it may reuse that copy before asking again.

The origin answers only the **misses** the edge forwards, and stamps each response with caching rules (`Cache-Control`, `ETag`, TTL) that tell the edge how long it may reuse the copy. Everything users see is ultimately *this* content — the CDN just distributes and reuses it.

---

> **Analogy — the master recording.** The origin is the original studio master tape; the edges are copies pressed and shipped worldwide. Listeners hear the copies, but every copy traces back to that one master — and if you remaster the track (update the origin), the old pressings must be recalled or expired.

##### <img src="https://cdn-icons-png.flaticon.com/512/6404/6404564.png" width="40"/> Use Cases

- Holding the authoritative, always-correct version of all content.
- Generating dynamic/personalized responses the edge can't cache blindly.
- Serving as the fallback for every cache miss and TTL refresh.

##### <img src="https://cdn-icons-png.flaticon.com/512/6675/6675847.png" width="40"> Limitations

- A **single point of failure** if the CDN can't serve stale content when it's down.
- Can be overwhelmed by a **cache stampede** if many edges miss at once.
- Still needs to be reasonably fast and available — the CDN hides it, but doesn't replace it.

---

> **Scenario — origin shielding.** During a flash sale, traffic jumps to **500,000 req/sec**. With a 98% edge hit rate, only ~**10,000 req/sec** reach the origin — a load it can handle. Add an **origin shield** (a mid-tier cache that consolidates all PoP misses) and even those are deduplicated, so a single popular miss hits the origin **once** instead of once per PoP.

---

A CDN is best understood as **caching plus geography**: edge PoPs put content near users, the origin stays the source of truth, and the push/pull choice decides *how* copies get to the edge. Master those and you've mastered the component that makes global systems feel local.

---

### <img src="https://cdn-icons-png.flaticon.com/512/3345/3345293.png" width="80"> Resources:

- https://aws.amazon.com/what-is/cdn/
- https://www.cloudflare.com/learning/cdn/what-is-a-cdn/
- https://developer.mozilla.org/en-US/docs/Web/HTTP/Caching
