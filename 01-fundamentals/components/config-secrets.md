# What is Config & Secrets Management?

## <img src="https://cdn-icons-png.flaticon.com/512/8592/8592294.png" width="10%"/> Overview

---

**Config & secrets management** is how a system stores, protects and delivers the values that **change between environments** without changing the code. **Configuration** is the non-sensitive part (timeouts, URLs, feature flags, log levels). **Secrets** are the sensitive part (database passwords, API keys, TLS private keys, tokens): anyone who obtains one can act as your system.

In system design, this component sits **beside the services** rather than in the request path. Each service reads its values at startup (and sometimes again while running) from a config store and a secrets manager. The same build can then run in development, staging and production, with only the values around it changing.

The two are often confused because both reach the app as key/value pairs, but they need different treatment:

| | Configuration | Secrets |
|---|---|---|
| **Examples** | `LOG_LEVEL`, `TIMEOUT_MS`, feature flags | `DB_PASSWORD`, API keys, private keys |
| **If it leaks** | Usually minor | Security incident: revoke and rotate now |
| **Where it may live** | Git, config files, config store | Secrets manager, encrypted; never plaintext in Git |
| **Who can read it** | Most of the team | Only the services and people that need it |
| **Main concern** | Correctness and safe rollout | Confidentiality, rotation and auditing |

Each side splits again by **how the value changes over time**, which gives the four types covered below:

| Type | When the value changes | Best indicated for |
|---|---|---|
| **Static Config** | On deploy or restart | Ports, URLs, pool sizes |
| **Dynamic Config** | At runtime, no restart | Feature flags, rate limits, kill switches |
| **Static Secrets** | When someone (or a schedule) rotates it | Third-party API keys, signing keys |
| **Dynamic Secrets** | Generated per consumer, expires by itself | Database and cloud credentials |

---

### <img src="https://cdn-icons-png.flaticon.com/512/7963/7963858.png" width="80"/> Introduction

The starting point is a simple rule from the Twelve-Factor App: **keep config separate from code**. A good test is to ask whether the repository could be made public right now without exposing a credential. If the answer is no, a secret is living in the wrong place. Deleting it in a new commit is not enough either, because it **stays in the Git history**; the only safe fix is to revoke it and issue a new one.

Once values live outside the code, they have to be delivered to the running app. There are three common ways:

| Delivery | How the app reads it | Trade-off |
|---|---|---|
| **Environment variables** | `process.env.DB_HOST` | Simple and universal, but fixed until restart and easy to leak through crash dumps or debug logs |
| **Mounted files** | Reads `/run/secrets/db` | Can be updated while running, but the app must re-read the file |
| **SDK / API call** | Asks the store directly | Freshest values and best auditing, but couples the app to the store |

One problem remains: to fetch secrets, a service must first prove who it is, and giving it a password for that just creates another secret to protect. This is the **"secret zero"** problem. The usual answer is **workload identity**: the platform (a cloud IAM role, a Kubernetes service account) vouches for the service, so no initial password has to be stored.

---

### <img src="https://cdn-icons-png.flaticon.com/512/5557/5557844.png" width="80"/> Why use it?

- **One build, many environments**: the artifact tested in staging is exactly the one that runs in production.
- **Smaller blast radius**: each service can read only its own secrets, so one compromised service doesn't expose the rest.
- **Fast rotation**: a leaked credential is replaced in one place instead of being hunted across repositories and servers.
- **Runtime control**: a feature can be turned off in seconds, without a deploy.
- **Auditability**: the store records who read or changed each value, and when.
- **Consistency**: all replicas read from the same source, which avoids servers that drift apart after manual edits.

---

### <img src="https://cdn-icons-png.flaticon.com/512/16682/16682307.png" width="80"/> Types

#### <img src="https://cdn-icons-png.flaticon.com/512/4902/4902644.png" width="60"/> Type 1 — Static Config

Values read **once, at startup**, and kept until the process restarts. They come from environment variables, config files (YAML, TOML, JSON) or a Kubernetes ConfigMap. This is the simplest type and the right default for anything that rarely changes.

##### <img src="https://cdn-icons-png.flaticon.com/512/7527/7527144.png" width="40"/> How it works?

```mermaid
flowchart LR
    B[Same build<br/>app:v1.4] --> S[Staging]
    B --> P[Production]
    CS[staging.yaml<br/>POOL_SIZE=5] --> S
    CP[production.yaml<br/>POOL_SIZE=50] --> P
```

**Reading the diagram:**

1. **One build**: `app:v1.4` is built once and deployed unchanged to both environments.
2. **Different values**: each environment supplies its own file, so the connection pool is 5 in staging and 50 in production.
3. **Read at startup**: the app loads and validates the values when it boots. Changing one means a restart or a new deploy.

---

> **Analogy — the same appliance in two countries.** The machine is identical; only the voltage switch on the back differs. You set it before plugging the machine in, and you don't flip it while it is running.

##### <img src="https://cdn-icons-png.flaticon.com/512/6404/6404564.png" width="40"/> Use Cases

- Ports, hostnames and URLs of other services.
- Connection pool sizes, timeouts and memory limits.
- Values that should go through code review and be versioned in Git.

##### <img src="https://cdn-icons-png.flaticon.com/512/6675/6675847.png" width="40"> Limitations

- Any change requires a restart or redeploy, which is slow during an incident.
- During a rolling deploy, old and new values run side by side.
- A missing or invalid value may only show up when that code path runs, unless it is validated at startup.

---

> **Scenario — fail fast.** `PAYMENT_TIMEOUT_MS` is missing in production. Without validation, the app starts normally and fails hours later on the first checkout. With validation at startup, the new instance refuses to boot, the rolling deploy stops, and the old version keeps serving **100%** of the traffic.

#### <img src="https://cdn-icons-png.flaticon.com/512/4902/4902644.png" width="60"/> Type 2 — Dynamic Config

Values that can change **while the app is running**. The service subscribes to a config store (or polls it) and applies updates in memory, with no restart. **Feature flags** are the best-known example.

##### <img src="https://cdn-icons-png.flaticon.com/512/7527/7527144.png" width="40"/> How it works?

```mermaid
sequenceDiagram
    participant O as Operator
    participant C as Config Store
    participant A as App Instances
    A->>C: load config + watch for changes
    C-->>A: new_checkout = true
    Note over A: serving traffic from in-memory copy
    O->>C: set new_checkout = false
    C-->>A: change notification
    Note over A: applied in memory, no restart
```

**Reading the diagram:**

1. **Load and watch**: each instance reads the current values at boot and asks to be told about changes.
2. **Serve from memory**: requests use the in-memory copy, so the config store is not called on every request.
3. **Operator changes a value**: `new_checkout` is switched off in the store.
4. **Notification**: the store pushes the change (or the instance picks it up on its next poll).
5. **Applied live**: every instance switches behavior within seconds, without a deploy.

---

> **Analogy — a highway's electronic speed sign.** A painted sign (static config) needs a crew to replace it. An electronic sign is updated from the control room, and every driver sees the new limit within moments.

##### <img src="https://cdn-icons-png.flaticon.com/512/6404/6404564.png" width="40"/> Use Cases

- **Feature flags** and gradual rollouts (1% → 10% → 100% of users).
- **Kill switches** that disable a failing feature or dependency.
- Tuning rate limits, cache TTLs or log levels during an incident.

##### <img src="https://cdn-icons-png.flaticon.com/512/6675/6675847.png" width="40"> Limitations

- A bad value reaches **every instance at once**, so it needs validation and staged rollout, just like code.
- Instances don't update at the same instant; for a short time they may disagree.
- Old flags pile up and leave dead branches in the code unless they are removed.

---

> **Scenario — rollback in seconds.** A new checkout flow is released to **10%** of users and its error rate rises from 0.1% to 4%. Redeploying the previous version would take about 15 minutes. Turning the flag off takes effect in about **5 seconds**, and the other 90% of users never saw the problem.

#### <img src="https://cdn-icons-png.flaticon.com/512/4902/4902644.png" width="60"/> Type 3 — Static Secrets

Long-lived credentials that stay **valid until someone replaces them**: a payment provider's API key, a signing key, a shared database password. They are stored encrypted in a secrets manager and should be **rotated** on a schedule and immediately after any suspected leak.

##### <img src="https://cdn-icons-png.flaticon.com/512/7527/7527144.png" width="40"/> How it works?

Rotating without downtime requires a period in which **both the old and the new credential work**:

```mermaid
sequenceDiagram
    participant R as Rotation Job
    participant P as Provider / Database
    participant S as Secrets Manager
    participant A as App
    R->>P: create key B (key A still valid)
    R->>S: store key B as current version
    A->>S: refresh secret
    S-->>A: key B
    Note over A: all instances now use key B
    R->>P: revoke key A
```

**Reading the diagram:**

1. **Create the new key**: key B is issued while key A keeps working, so nothing breaks.
2. **Store it**: the secrets manager marks key B as the current version.
3. **Apps refresh**: each instance picks up key B on its next refresh or restart.
4. **Overlap**: until every instance has switched, some use A and some use B, and both are accepted.
5. **Revoke the old key**: only after A is no longer in use is it revoked. Revoking earlier causes an outage.

---

> **Analogy — changing the office lock.** You install a second lock, hand out the new keys, confirm everyone has one, and only then remove the old lock. Removing it first leaves people stuck outside.

##### <img src="https://cdn-icons-png.flaticon.com/512/6404/6404564.png" width="40"/> Use Cases

- Third-party API keys (payments, email, maps, LLM providers).
- Webhook and token signing keys.
- Legacy systems that can't issue short-lived credentials.

##### <img src="https://cdn-icons-png.flaticon.com/512/6675/6675847.png" width="40"> Limitations

- A leaked secret works **until it is revoked**, which may take months if nobody notices.
- Often shared by several consumers, so it is hard to tell which one leaked it.
- Manual rotation is risky and tends to be postponed.

---

> **Scenario — the key in the commit.** A developer pushes an API key to a public repository and deletes it **2 minutes** later. Bots scan public commits continuously, so the key must be treated as stolen. The right order is **revoke or rotate first**, then check the access logs, then clean the Git history.

#### <img src="https://cdn-icons-png.flaticon.com/512/4902/4902644.png" width="60"/> Type 4 — Dynamic Secrets

Credentials **generated on demand** for one consumer, with a short lifetime (a **lease**). Instead of storing a password, the secrets manager creates a new one when asked and deletes it when the lease ends.

##### <img src="https://cdn-icons-png.flaticon.com/512/7527/7527144.png" width="40"/> How it works?

```mermaid
sequenceDiagram
    participant A as App (orders)
    participant S as Secrets Manager
    participant D as Database
    A->>S: request DB credentials (proves identity)
    S->>D: CREATE USER orders_x7f with limited grants
    S-->>A: orders_x7f + password, lease 1h
    A->>D: connect as orders_x7f
    Note over A,S: app renews the lease while running
    S->>D: lease ends, DROP USER orders_x7f
```

**Reading the diagram:**

1. **Request with identity**: the app proves who it is through its platform identity, not a stored password.
2. **Create a user**: the secrets manager creates a temporary database user with only the permissions `orders` needs.
3. **Return with a lease**: the app receives credentials that are valid for 1 hour.
4. **Connect and renew**: the app uses them normally and renews the lease, or requests new credentials, before it ends.
5. **Automatic cleanup**: when the lease ends, the user is removed and the credentials stop working.

---

> **Analogy — a hotel key card.** Reception issues a card for your room and your dates only. Lose it and it stops working at checkout, and the log shows exactly which card opened the door.

##### <img src="https://cdn-icons-png.flaticon.com/512/6404/6404564.png" width="40"/> Use Cases

- Database access for services and for engineers debugging production.
- Temporary cloud credentials (for example, AWS STS) for apps and CI/CD pipelines.
- Environments with strict auditing, since each credential maps to one consumer.

##### <img src="https://cdn-icons-png.flaticon.com/512/6675/6675847.png" width="40"> Limitations

- The secrets manager becomes a **runtime dependency**: if it is down when leases end, apps lose access.
- Apps must handle renewal and reconnect with new credentials.
- Only works with systems that can create and revoke credentials through an API.

---

> **Scenario — how long a leak matters.** The same credential leaks through a log file and is found by an attacker **6 hours** later. A static password rotated every 90 days could still work for weeks. A dynamic one with a **1-hour** lease that was not renewed is already useless.

---

> **Static vs Dynamic Secrets at a glance:**
>
> | | Static Secrets | Dynamic Secrets |
> |---|---|---|
> | Lifetime | weeks to years | minutes to hours |
> | Shared by | often many consumers | one consumer |
> | Rotation | a process you must run | built in |
> | If leaked | valid until revoked | expires on its own |
> | Main cost | rotation effort and risk | dependency on the secrets manager |

---

### <img src="https://cdn-icons-png.flaticon.com/512/2299/2299623.png" width="80"/> Components

#### <img src="https://cdn-icons-png.flaticon.com/512/2581/2581930.png" width="60"/> Component 1 — Config Store

The central place where **non-sensitive** configuration lives, versioned and organized by service and environment. Examples: Consul, etcd, AWS AppConfig, Azure App Configuration, Spring Cloud Config.

##### <img src="https://cdn-icons-png.flaticon.com/512/7527/7527144.png" width="40"/> How it works?

```mermaid
flowchart LR
    G[Git / Admin UI] -->|validated change| C[(Config Store)]
    C -->|watch / poll| A1[App 1]
    C -->|watch / poll| A2[App 2]
    A1 -.->|store unavailable| L1[Last known good copy]
    A2 -.->|store unavailable| L2[Last known good copy]
```

**Reading the diagram:**

1. **Change enters**: a value is edited through Git or an admin UI and validated before it is saved.
2. **Distribution**: the apps receive it by watching the store or polling it.
3. **Fallback (dotted)**: if the store is unavailable, each app keeps using its **last known good** copy instead of failing.

Values are usually resolved in layers, where the more specific one wins: **defaults in code → environment file → config store → per-instance override**.

---

> **Analogy — the restaurant chain's head office.** Head office publishes the menu and prices, and each restaurant keeps a printed copy. If the phone line to head office drops, the restaurants keep serving from the last menu they received.

##### <img src="https://cdn-icons-png.flaticon.com/512/6404/6404564.png" width="40"/> Use Cases

- Sharing settings across many services and replicas.
- Feature flags and operational limits that change at runtime.
- Keeping a history of changes, with quick rollback.

##### <img src="https://cdn-icons-png.flaticon.com/512/6675/6675847.png" width="40"> Limitations

- Not designed for secrets: values are often readable by many people and may be stored in plaintext.
- If apps can't start without it, it becomes a **single point of failure**.
- Without validation, a typo spreads as fast as a correct change.

---

> **Scenario — polling is cheap.** **200** instances polling every **30 s** generate only about **7 requests/sec** on the config store. The cost is freshness: a change takes up to 30 s to reach every instance. If that is too slow for a kill switch, use watch/push instead.

#### <img src="https://cdn-icons-png.flaticon.com/512/2581/2581930.png" width="60"/> Component 2 — Secrets Manager

A hardened store for **sensitive** values. It encrypts them, checks identity and permissions on every read, keeps versions, supports rotation and records each access. Examples: HashiCorp Vault, AWS Secrets Manager, Google Secret Manager, Azure Key Vault.

##### <img src="https://cdn-icons-png.flaticon.com/512/7527/7527144.png" width="40"/> How it works?

```mermaid
flowchart LR
    A[App: orders] -->|1 - platform identity| N{Authenticate}
    N -->|2 - who is it?| P{Policy check}
    P -->|3 - allowed| S[(Encrypted secrets)]
    S -->|4 - secret over TLS| A
    P -->|denied| X[403 Forbidden]
    P -.-> L[Audit log]
```

**Reading the diagram:**

1. **Authenticate**: the app presents its platform identity (IAM role, service account), which solves the "secret zero" problem.
2. **Policy check**: the manager checks whether this identity may read this specific secret. `orders` can read `orders/db`, but not `payments/db`.
3. **Read and decrypt**: if allowed, the secret is decrypted; if not, the answer is `403`.
4. **Return over TLS**: the app keeps the value in memory and never writes it to logs.
5. **Audit (dotted)**: allowed and denied attempts are both recorded.

---

> **Analogy — the bank's safe-deposit room.** The clerk checks your ID, confirms which box is yours, opens only that one, and writes the visit in a logbook. Being a customer doesn't give you access to the other boxes.

##### <img src="https://cdn-icons-png.flaticon.com/512/6404/6404564.png" width="40"/> Use Cases

- Storing database passwords, API keys, certificates and tokens.
- Automating rotation and issuing dynamic secrets.
- Meeting audit and compliance requirements.

##### <img src="https://cdn-icons-png.flaticon.com/512/6675/6675847.png" width="40"> Limitations

- A critical dependency: it needs high availability, backups and a recovery plan.
- Once delivered, the secret is in the app's hands, and a careless log line can still leak it.
- Managed services charge per secret and per call; self-hosted ones cost operational effort.

---

> **Scenario — cache, don't hammer.** **500** instances serving **100 req/sec** each, fetching the secret on every request, would send **50,000 reads/sec** to the secrets manager: slow, expensive and likely throttled. Caching it in memory for **5 minutes** cuts that to about **2 reads/sec**. The trade-off is that a rotated secret can take up to 5 minutes to be noticed, so the overlap period must be longer than the cache time.

> **Kubernetes Secrets are not encrypted by default.** They are only **base64-encoded**, which anyone can reverse, and are stored unencrypted in etcd unless encryption at rest is enabled. In production, enable it, restrict access with RBAC, or sync the values from an external secrets manager.

#### <img src="https://cdn-icons-png.flaticon.com/512/2581/2581930.png" width="60"/> Component 3 — Key Management Service (KMS)

The service that guards the **encryption keys** that protect the secrets. A secrets manager stores *values*; a KMS holds *keys* and performs cryptographic operations with them, normally without ever letting the master key out. Examples: AWS KMS, Google Cloud KMS, or a dedicated hardware security module (HSM).

##### <img src="https://cdn-icons-png.flaticon.com/512/7527/7527144.png" width="40"/> How it works?

Most systems use **envelope encryption**: one key encrypts the data, and another key encrypts that key.

```mermaid
sequenceDiagram
    participant S as Secrets Manager
    participant K as KMS
    participant D as Storage
    S->>K: generate data key
    K-->>S: data key (plaintext + encrypted copy)
    Note over S: encrypt secret, discard plaintext key
    S->>D: store encrypted secret + encrypted data key
    D-->>S: on read, load both
    S->>K: decrypt data key
    K-->>S: plaintext data key
    Note over S: decrypt secret in memory
```

**Reading the diagram:**

1. **Generate a data key**: the KMS returns it in two forms, plaintext and encrypted with the master key.
2. **Encrypt locally**: the secret is encrypted with the plaintext data key, which is then discarded.
3. **Store both**: the encrypted secret and the encrypted data key are saved together. Neither is useful without the KMS.
4. **Read**: the manager loads both and asks the KMS to decrypt the data key.
5. **Decrypt in memory**: the secret is recovered, and the master key never left the KMS.

---

> **Analogy — a key inside a lockbox.** Each document sits in its own locked drawer, and each drawer's key is kept in a lockbox that only the guard can open. Stealing the cabinet gets you nothing without the guard.

##### <img src="https://cdn-icons-png.flaticon.com/512/6404/6404564.png" width="40"/> Use Cases

- Encrypting secrets, databases, disks and object storage at rest.
- Keeping encrypted secrets in Git (for example, SOPS with a KMS key).
- Signing tokens or artifacts without exposing the private key.

##### <img src="https://cdn-icons-png.flaticon.com/512/6675/6675847.png" width="40"> Limitations

- Losing or deleting the master key makes everything encrypted with it **unrecoverable**.
- Each call adds network latency and counts toward quotas, which is why data keys are used for bulk data.
- It protects data at rest, not a secret already loaded into a compromised app.

---

> **Scenario — the stolen backup.** An attacker copies a full backup of the secrets database with **2,000** secrets. All they have is encrypted values and encrypted data keys. Without permission to call the KMS, they can read **none** of them, and every refused attempt appears in the KMS audit log.

---

In short: keep config **out of the code**, keep secrets **out of the config**, and prefer credentials that **expire on their own**. The config store controls how the system behaves, the secrets manager controls who can access what, and the KMS protects the keys underneath it all.

---

### <img src="https://cdn-icons-png.flaticon.com/512/3345/3345293.png" width="80"> Resources:

- https://12factor.net/config
- https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html
- https://kubernetes.io/docs/concepts/configuration/secret/
- https://developer.hashicorp.com/vault/docs/secrets/databases
- https://docs.aws.amazon.com/kms/latest/developerguide/kms-cryptography.html
