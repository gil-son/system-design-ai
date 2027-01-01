
# What is a Client?

## <img src="https://cdn-icons-png.flaticon.com/512/8592/8592294.png" width="10%"/> Overview

---

A **client** is any software (and the device running it) that **initiates requests** to a server and consumes the response. It is the part of the system the user actually sees and touches — a browser tab, a mobile app, a desktop program, even another service calling an API. In the client–server model, the client asks; the server answers.

In system design, the client is the **edge of the system**: it renders the interface, captures user input, holds some amount of state, and talks to the backend over the network. How much work it does locally — versus pushing to the server — is one of the first architectural decisions a team makes, because it shapes latency, offline behavior, security and cost.

Clients differ mainly by **how much logic and data they keep locally**. The main categories are:

| Type | Where the logic lives | Examples | Best indicated for |
|---|---|---|---|
| **Thin Client** | Almost all logic on the server | Web apps in a browser, SSR pages, terminals | Reach, zero-install, central control |
| **Thick (Fat) Client** | Most logic on the client device | Desktop apps, native mobile, games | Rich UX, offline work, heavy local compute |
| **Hybrid Client** | Split between client and server | SPAs, PWAs, mobile apps with sync | Balance of reach, speed and offline support |

---

### <img src="https://cdn-icons-png.flaticon.com/512/7963/7963858.png" width="80"/> Introduction

A client works as the **requesting half** of the client–server contract. It builds a request (a URL, headers, a body), sends it over a protocol like HTTP or WebSocket, waits for the response, and turns that response into something a human or another program can use.

The key design question is **how much the client should do on its own**. A *thin* client trusts the server for nearly everything and just displays what it receives; a *thick* client carries business logic, caches data and can keep working without a connection. Most modern apps land somewhere in the middle — rendering and caching locally, but relying on the server as the source of truth.

Because the client runs on **hardware the system owner doesn't control** — someone else's phone, laptop or network — it is treated as **untrusted**. Anything the client sends can be tampered with, so validation, authentication and authorization must always be re-enforced on the server, no matter what the client claims.

---

### <img src="https://cdn-icons-png.flaticon.com/512/5557/5557844.png" width="80"/> Why use it?

- **User interface** — it's the layer that presents data and captures input; without a client there is nothing for a person to interact with.
- **Responsiveness** — local rendering, caching and optimistic updates make the experience feel instant instead of waiting on every round-trip.
- **Reduced server load** — work done on the client (validation, rendering, light computation) is work the server doesn't have to do for every user.
- **Offline capability** — a capable client can store data locally and keep functioning when the network drops, syncing later.
- **Reach & portability** — different client builds (web, iOS, Android, desktop) can target the same backend and reach users on any platform.
- **Separation of concerns** — a clean client/server split lets front-end and back-end teams evolve independently behind a stable API.

---

### <img src="https://cdn-icons-png.flaticon.com/512/16682/16682307.png" width="80"/> Types

#### <img src="https://cdn-icons-png.flaticon.com/512/4902/4902644.png" width="60"/> Type 1 — Thin Client

A client that keeps **almost no logic or data locally**. It is essentially a window onto the server: it sends input, and renders whatever HTML or data the server returns. The classic example is a web page in a browser, where the server does the heavy lifting and the client mostly displays the result.

##### <img src="https://cdn-icons-png.flaticon.com/512/7527/7527144.png" width="40"/> How it works?

```mermaid
sequenceDiagram
    participant U as User
    participant T as Thin Client (Browser)
    participant S as Server
    U->>T: click "My orders"
    T->>S: GET /orders (little local logic)
    S->>S: auth + business logic + render
    S-->>T: ready-to-display HTML / JSON
    T-->>U: paints the screen
```

Every meaningful action becomes a request to the server. The client's job is narrow — collect input, send it, show the answer — so the device needs very little power and nothing to install.

---

> **Analogy — a TV with a set-top box.** The TV (thin client) has no shows stored inside it; it just displays whatever the cable box (server) streams. Swap the TV and your channels are unchanged, because all the intelligence lives upstream. That's why a thin client works on a cheap laptop, a library PC or a locked-down kiosk — the device barely matters.

##### <img src="https://cdn-icons-png.flaticon.com/512/6404/6404564.png" width="40"/> Use Cases

- Internal business apps and admin panels accessed from any browser.
- Kiosks, point-of-sale terminals and tightly managed corporate fleets.
- Anything that must run with zero install and be updated centrally.

##### <img src="https://cdn-icons-png.flaticon.com/512/6675/6675847.png" width="40"> Limitations

- **Useless offline** — no server connection means no app.
- Every interaction is a round-trip, so latency is very visible.
- Puts **all** the load on the server, which must scale for every user action.

---

> **Scenario — the latency tax.** A support tool where each keystroke-triggered search hits the server means a user on a 200 ms connection waits ~200 ms *per action* — opening a record, filtering, paging. For **5,000 agents** doing dozens of actions a minute, that's a constant, unavoidable stream of requests the backend must absorb, and any server hiccup freezes everyone at once.

#### <img src="https://cdn-icons-png.flaticon.com/512/4902/4902644.png" width="60"/> Type 2 — Thick (Fat) Client

A client that holds **most of the application logic and data on the user's device**. It can validate, compute and render locally, and often keeps working without a connection — reaching the server only to sync or fetch what it genuinely needs. Native desktop apps, native mobile apps and games are typical examples.

##### <img src="https://cdn-icons-png.flaticon.com/512/7527/7527144.png" width="40"/> How it works?

```mermaid
sequenceDiagram
    participant U as User
    participant F as Thick Client (Native App)
    participant S as Server
    U->>F: edit document
    F->>F: validate + apply locally (instant)
    Note over F: works even offline
    F-->>U: UI updates immediately
    F->>S: sync changes when online
    S-->>F: ack / merged state
```

The client does the work first and talks to the server second. Actions feel instant because they're handled locally; the network is used to persist and share state, not to drive every interaction.

---

> **Analogy — a fully stocked kitchen vs. ordering takeout.** A thin client orders every dish from a restaurant (server) and waits. A thick client is a stocked kitchen: you cook on the spot, no waiting on delivery, and you can still eat when the roads are closed (offline). The trade is that every kitchen must be equipped and kept up to date:
>
> | | Thin Client | Thick Client |
> |---|---|---|
> | Local logic | minimal | **most of it** |
> | Works offline | no | **yes** |
> | Perceived speed | network-bound | **instant** |
> | Updates | central, instant | **per-device, must be pushed** |

##### <img src="https://cdn-icons-png.flaticon.com/512/6404/6404564.png" width="40"/> Use Cases

- Productivity and creative tools (editors, IDEs, design software).
- Mobile apps that must work on the move with spotty connectivity.
- Games and anything needing heavy local compute or low input latency.

##### <img src="https://cdn-icons-png.flaticon.com/512/6675/6675847.png" width="40"> Limitations

- **Install & update friction** — new versions must be distributed to every device.
- Platform-specific builds (Windows, macOS, iOS, Android) multiply the work.
- Local data and logic widen the **attack/tamper surface** on untrusted devices.

---

> **Scenario — the version fragmentation problem.** Ship a critical fix to a native app with **2 million** installs and you can't update them centrally: users update on their own schedule, so days later you still have dozens of live versions in the wild. The backend must stay backward-compatible with all of them, and a bug that needs a client fix can linger for weeks — a problem the always-current thin client never has.

#### <img src="https://cdn-icons-png.flaticon.com/512/4902/4902644.png" width="60"/> Type 3 — Hybrid Client

A client that **deliberately splits work between device and server**. It renders and caches locally for speed and offline use, but defers the source of truth, heavy processing and security to the backend. Single-Page Apps (SPAs), Progressive Web Apps (PWAs) and most modern mobile apps live here — the pragmatic middle ground.

##### <img src="https://cdn-icons-png.flaticon.com/512/7527/7527144.png" width="40"/> How it works?

```mermaid
flowchart LR
    U[User] --> C[Hybrid Client<br/>SPA / PWA]
    C -->|local cache + UI logic| C
    C -->|API calls for data| API[Backend API]
    C -->|offline writes| Q[(Local store / queue)]
    Q -->|sync when online| API
    API --> C
```

The client handles presentation, routing and light logic itself, and talks to the backend through an API for real data. Writes made offline are queued locally and reconciled with the server once the connection returns.

---

> **Analogy — a hybrid car.** It runs on the electric motor (local logic) for everyday, low-speed city driving — quiet and efficient — and switches to the engine (the server) for the heavy lifting. You get responsiveness *and* range without committing fully to either extreme. The same profile screen loads from cache instantly, then quietly refreshes from the API in the background.

##### <img src="https://cdn-icons-png.flaticon.com/512/6404/6404564.png" width="40"/> Use Cases

- Consumer web apps that need app-like speed in the browser (SPAs).
- PWAs that must stay usable on flaky mobile networks.
- Mobile apps that cache data locally and sync in the background.

##### <img src="https://cdn-icons-png.flaticon.com/512/6675/6675847.png" width="40"> Limitations

- **Sync complexity** — merging offline edits with server state invites conflicts.
- Larger initial download/bundle than a plain server-rendered page.
- Logic duplicated on both sides can drift out of step if not disciplined.

---

> **Scenario — the sync conflict.** A field tech updates a job status offline on their phone while a dispatcher changes the *same* job in the office. Both edits target the same record; when the phone reconnects, the client and server must decide **who wins** — last-write-wins, merge, or prompt the user. Get the conflict strategy wrong and you silently lose someone's work — the price a hybrid client pays for the offline speed users love.

---

### <img src="https://cdn-icons-png.flaticon.com/512/3345/3345293.png" width="80"> Resources:

- https://www.cloudflare.com/learning/serverless/glossary/client-side-vs-server-side/
- https://aws.amazon.com/what-is/client-server/
- https://developer.mozilla.org/en-US/docs/Learn/Server-side/First_steps/Client-Server_overview
