# What is Kubernetes?

## <img src="https://cdn-icons-png.flaticon.com/512/8592/8592294.png" width="10%"/> Overview

---

**Kubernetes** (often written **K8s**) is an **orchestrator**: a system that runs [containers](../concepts/container.md) across many machines and keeps them running. You describe the result you want, such as "3 copies of version 1.4.0, reachable at this address", and Kubernetes places the containers, restarts the ones that fail, replaces them during updates and sends traffic to the healthy ones.

A group of machines managed by Kubernetes is called a **cluster**. These are the words used throughout this doc:

| Term | What it is |
|---|---|
| **Node** | One machine in the cluster, physical or virtual |
| **Pod** | The smallest unit you run: one or more containers kept together |
| **Workload** | An object that creates and manages pods, such as a Deployment |
| **Service** | A stable address for a group of pods |
| **Control plane** | The part that makes decisions and stores the cluster's state |
| **Manifest** | A file, usually YAML, that describes what you want |
| **Namespace** | A named section of the cluster that separates teams or environments |
| **ConfigMap / Secret** | Settings and credentials given to pods, see [config & secrets](config-secrets.md) |

#### Essential knowledge: The hierarchy

Everything lives inside a **cluster**, and there are two ways to look at it. Both end at the same pods:

- **Physical view, where it runs**: cluster → node → pod → container.
- **Logical view, how it's organized**: cluster → namespace → workload → pod → container.

```mermaid
flowchart TB
    C[Cluster]
    C -->|physical| N1[Node 1]
    C -->|physical| N2[Node 2]
    C -->|logical| NS[Namespace<br/>production]
    NS --> W[Workload<br/>Deployment shop-api]
    N1 -->|runs| P1[Pod 1]
    N2 -->|runs| P2[Pod 2]
    W -->|manages| P1
    W -->|manages| P2
    P1 --> K1[Container<br/>shop-api]
    P2 --> K2[Container<br/>shop-api]
```

**Reading the diagram:** each pod has two "parents". A **node** gives it CPU and memory, and a **workload** decides that it should exist. The two are independent: pods from the same namespace can be spread over many nodes, and one node can run pods from many namespaces. That is why a namespace is **not** a group of nodes.

#### Essential knowledge: Cluster

A cluster is a set of machines that you use **as if they were one**. You send a request to the cluster, not to a specific machine, and it finds a place to run it. It has two parts:

- **Control plane**: decides what runs and where, and stores the cluster's state.
- **Nodes**: run your applications.

```mermaid
flowchart LR
    U[You<br/>kubectl] -->|I want 3 pods| CP
    subgraph CL[Cluster]
        CP[Control plane<br/>decides] --> N1[Node 1<br/>1 pod]
        CP --> N2[Node 2<br/>1 pod]
        CP --> N3[Node 3<br/>1 pod]
    end
```

**Reading the diagram:** you only talk to the control plane. It spreads the pods over the nodes, so losing one machine doesn't take down the whole application.

A cluster is also a strong **boundary**: a problem in one doesn't normally reach another. For this reason, many companies keep **production in its own cluster** and separate smaller things, such as teams, with namespaces.

#### Essential knowledge: Node

A node is **one machine** of the cluster, physical or virtual. It provides the CPU, memory and disk that pods use, and it can run **many pods**, from different applications:

```mermaid
flowchart TB
    subgraph N[Node - 4 CPUs, 16 GiB]
        K[kubelet<br/>starts and watches the pods]
        K --> P1[Pod<br/>shop-api]
        K --> P2[Pod<br/>web]
        K --> P3[Pod<br/>worker]
    end
```

**Reading the diagram:** an agent called **kubelet** runs on every node. It receives the list of pods assigned to that machine and keeps their containers running.

- **Capacity is limited**: a pod must fit entirely on one node. A pod that requests 8 CPUs never runs on nodes with 4, no matter how many there are.
- **Nodes fail**: their pods aren't moved. After about **5 minutes** without contact, by default, the workload creates new ones on other nodes.
- **You rarely choose the node**: the scheduler does. When it matters, such as pods that need a GPU, you use labels to restrict the choice.

> **Analogy — a city of food trucks.** The city (cluster) has several parking lots (nodes), each with limited space. The trucks (pods) park wherever there is room, and the city hall (control plane) decides where each one goes. If a lot closes, new trucks are sent to the others.

#### Essential knowledge: Pod

Kubernetes doesn't run containers directly. It runs **pods**. A pod wraps **one or more containers** that are always placed on the **same node** and share:

- **Network**: one IP address. Containers in the same pod reach each other through `localhost`, so they can't use the same port.
- **Volumes**: the containers can mount the same [volume](volume.md) to exchange files.
- **Life cycle**: they are scheduled, replaced and deleted together.

```mermaid
flowchart LR
    U[Other pods] -->|10.1.2.7:8080| A
    subgraph P[Pod - IP 10.1.2.7]
        A[shop-api<br/>main container] -->|writes logs| V[(Shared volume)]
        V -->|reads logs| S[log-shipper<br/>sidecar]
    end
```

**Reading the diagram:** the pod has a single IP address, and other pods use it to reach the main container. The second container, called a **sidecar**, reads the log files from a shared volume and sends them elsewhere, without changing the application.

Most pods have **one container**. Add another only when it can't do its job apart from the main one. An API and its database belong in **separate pods**, because they scale, update and fail independently.

```mermaid
flowchart TB
    subgraph BAD[Avoid: API and database in the same pod]
        direction LR
        subgraph P1[Pod 1]
            A1[shop-api] --> D1[(database)]
        end
        subgraph P2[Pod 2]
            A2[shop-api] --> D2[(another database)]
        end
    end
    subgraph GOOD[Prefer: separate pods]
        direction LR
        subgraph P3[API pod 1]
            A3[shop-api]
        end
        subgraph P4[API pod 2]
            A4[shop-api]
        end
        subgraph P5[Database pod]
            D3[(database)]
        end
        A3 --> D3
        A4 --> D3
    end
    BAD ~~~ GOOD
```

**Reading the diagram:** in the first case, scaling the API to 2 pods also creates a second database, with different data, and updating the API restarts the database too. In the second case, you can add, update or lose API pods while the single database keeps running.

Pods are also **disposable**. A pod that is lost isn't repaired or moved: a **new** one is created, with a new name (in most cases) and a new IP address. That is why you rarely create pods by hand or use their IPs directly. Workloads create them, and Services give them a stable address.

> **Analogy — a food truck.** The truck (pod) is the unit that gets parked somewhere, not the people in it. The cook and the cashier (containers) share the same space and address. If the truck breaks down, a new one is sent to another spot, with a new address. When you need more capacity, you send another truck instead of squeezing in more cooks.

---

### <img src="https://cdn-icons-png.flaticon.com/512/7963/7963858.png" width="80"/> Introduction

Kubernetes is based on **desired state**. You don't say "start a container on machine 7". You save a description of the result, and programs called **controllers** keep comparing it with reality and correcting the difference:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: shop-api
spec:
  replicas: 3                  # keep 3 pods running
  selector:
    matchLabels:
      app: shop-api
  template:                    # how to create each pod
    metadata:
      labels:
        app: shop-api
    spec:
      containers:
        - name: shop-api
          image: registry.example.com/shop-api:1.4.0
          ports:
            - containerPort: 8080
```

```mermaid
flowchart LR
    M[Manifest<br/>replicas: 3] -->|kubectl apply| D[Desired state]
    D --> C{Same as<br/>actual state?}
    C -->|yes| W[Keep watching]
    C -->|no| F[Create or remove pods]
    W --> C
    F --> C
```

**Reading the diagram:** applying the manifest only stores what you want. The controller then runs in a loop: if there are 2 pods instead of 3, it creates one, and if there are 4, it removes one. The same loop handles the first deploy, a crash and a scaling change.

**When is it worth it?** Kubernetes solves problems of scale, and it has a cost in learning and operation:

| Situation | Usually a better fit |
|---|---|
| One app, small team | A single host, or a managed container platform such as Google Cloud Run or AWS Fargate (on ECS) |
| Many services and teams, frequent deploys | Kubernetes, preferably managed (EKS, GKE, AKS) |
| The same platform is needed in several clouds or on-premises | Kubernetes |

---

### <img src="https://cdn-icons-png.flaticon.com/512/5557/5557844.png" width="80"/> Why use it?

- **Self-healing**: failed containers are restarted, and pods from lost nodes are recreated elsewhere (for a Deployment, about 5 minutes after the node is detected as down, by default).
- **Safe deploys**: new versions replace old ones gradually, and a rollback is one command.
- **Scaling**: pods and nodes can be added or removed according to load.
- **Service discovery**: services find each other by name, even though pods change all the time.
- **Better use of hardware**: many services share the same nodes, each with reserved CPU and memory.
- **Common platform**: the same manifests work across providers, with differences mainly in storage, load balancers and permissions.

---

### <img src="https://cdn-icons-png.flaticon.com/512/16682/16682307.png" width="80"/> Types

A **workload** tells Kubernetes how to manage a group of pods. The types differ in how the pods are identified, placed and finished:

| Type | Pods are | Best indicated for |
|---|---|---|
| **Deployment** | Identical and replaceable | Stateless APIs, [workers](worker.md) |
| **StatefulSet** | Numbered, each with its own storage | Databases, message brokers |
| **DaemonSet** | One per node | Log and metric agents |
| **Job / CronJob** | Run until they finish | Migrations, reports, backups |

#### <img src="https://cdn-icons-png.flaticon.com/512/4902/4902644.png" width="60"/> Type 1 — Deployment

Runs a number of **identical, interchangeable pods** and updates them gradually. It is the default choice for anything that keeps no data of its own.

##### <img src="https://cdn-icons-png.flaticon.com/512/7527/7527144.png" width="40"/> How it works?

```mermaid
flowchart TB
    D[Deployment shop-api<br/>1.4.0 → 1.5.0] --> R1[ReplicaSet 1.4.0<br/>shrinking]
    D --> R2[ReplicaSet 1.5.0<br/>growing]
    R1 --> A[Pod 1.4.0]
    R1 --> B[Pod 1.4.0]
    R2 --> C[Pod 1.5.0]
```

**Reading the diagram:** the Deployment manages one **ReplicaSet** per version, and each ReplicaSet keeps its number of pods running. During an update, the new one grows while the old one shrinks. A rollback does the reverse.

---

> **Analogy — taxis.** You ask for a taxi, not for a specific one. If a car breaks down, the company sends another, and to renew the fleet it swaps the cars a few at a time.

##### <img src="https://cdn-icons-png.flaticon.com/512/6404/6404564.png" width="40"/> Use Cases

- REST and gRPC APIs, web front ends and [API gateways](api-gateway.md).
- Workers that take jobs from a [queue](message-queue.md).

##### <img src="https://cdn-icons-png.flaticon.com/512/6675/6675847.png" width="40"> Limitations

- Pods have no fixed identity or individual storage.
- Two versions run side by side during an update, so APIs and database changes must be compatible with both.
- A failed update stops, but **isn't rolled back automatically**.

---

> **Scenario — the renamed column.** Version 1.5.0 renames the column `phone` to `mobile`, and its migration runs first. During the update, the **1.4.0** pods still receive traffic and fail on every query that uses `phone`. The safe way takes several deploys: add the new column, write to both, copy the old data, switch the reads, stop writing to the old column, and only then remove it.

#### <img src="https://cdn-icons-png.flaticon.com/512/4902/4902644.png" width="60"/> Type 2 — StatefulSet

Runs pods that each have a **stable name and their own storage**. Pod `db-0` is always `db-0`: if it's recreated, it gets the same name and the same volume. The storage is requested through a **PersistentVolumeClaim** per pod, explained in [volume](volume.md).

##### <img src="https://cdn-icons-png.flaticon.com/512/7527/7527144.png" width="40"/> How it works?

```mermaid
flowchart TB
    S[StatefulSet db] --> P0[db-0<br/>primary]
    S --> P1[db-1<br/>replica]
    S --> P2[db-2<br/>replica]
    P0 --> V0[(data-db-0)]
    P1 --> V1[(data-db-1)]
    P2 --> V2[(data-db-2)]
    P0 -.->|replication done by the database| P1
    P0 -.->|replication done by the database| P2
```

**Reading the diagram:** each pod has a numbered name and its own volume. By default, pods are created in order and updated in reverse order. Kubernetes gives them identity and storage, but the dotted arrows, which copy data between replicas, are the **database's** job.

---

> **Analogy — assigned seats.** In a Deployment, people sit anywhere. In a StatefulSet, seat 0 belongs to one person, with their things in the drawer. If they leave and come back, they return to the same seat.

##### <img src="https://cdn-icons-png.flaticon.com/512/6404/6404564.png" width="40"/> Use Cases

- [Databases](database.md), such as PostgreSQL or Cassandra.
- Brokers and search engines, such as Kafka or Elasticsearch.

##### <img src="https://cdn-icons-png.flaticon.com/512/6675/6675847.png" width="40"> Limitations

- It **doesn't replicate data, take backups or promote a replica**. An **operator** (a controller written for one product) or a managed service has to do that.
- If a node stops responding, its pod isn't replaced until the node comes back, is removed from the cluster, or someone force-deletes the pod. Force it only when you are sure the node is really down, or two copies may write at once.
- Volumes are kept by default when you scale down, and keep costing money.

---

> **Scenario — three replicas, three different databases.** A team changes a plain PostgreSQL StatefulSet from **1** to **3** replicas, expecting high availability. Each new pod starts with an **empty** volume, and the Service sends reads to all three, so about **two thirds** of the queries find no data. Replication has to be configured, usually with an operator such as CloudNativePG.

#### <img src="https://cdn-icons-png.flaticon.com/512/4902/4902644.png" width="60"/> Type 3 — DaemonSet

Runs **one pod on every node**, or on a chosen group of nodes. When a node joins the cluster, it gets its pod automatically.

##### <img src="https://cdn-icons-png.flaticon.com/512/7527/7527144.png" width="40"/> How it works?

```mermaid
flowchart TB
    D[DaemonSet log-agent] --> A1
    D --> A2
    D -->|added automatically| A3
    subgraph N1[Node 1]
        A1[log-agent]
    end
    subgraph N2[Node 2]
        A2[log-agent]
    end
    subgraph N3[Node 3 - new]
        A3[log-agent]
    end
```

**Reading the diagram:** you don't set a number of replicas, because it follows the number of nodes. When node 3 joins, the DaemonSet creates a pod there.

---

> **Analogy — a fire extinguisher on every floor.** You don't decide how many the building needs. The rule is one per floor, and a new floor gets its own.

##### <img src="https://cdn-icons-png.flaticon.com/512/6404/6404564.png" width="40"/> Use Cases

- Collecting logs and metrics from each node ([monitoring](monitoring.md)).
- Network and storage plugins, such as the node part of a CSI driver.
- Security agents.

##### <img src="https://cdn-icons-png.flaticon.com/512/6675/6675847.png" width="40"> Limitations

- Uses resources on **every** node, so the cost grows with the cluster.
- A bad update can affect all nodes, so roll it out gradually.
- It isn't meant for applications that scale with traffic.

---

> **Scenario — the agent that costs 25 nodes.** A monitoring agent reserves **0.5 CPU** per node. On **200** nodes with 4 CPUs each, that is **100 CPUs**, the same as **25 whole nodes**. Reducing it to 0.1 CPU, after measuring real usage, frees the equivalent of **20 nodes**.

#### <img src="https://cdn-icons-png.flaticon.com/512/4902/4902644.png" width="60"/> Type 4 — Job and CronJob

A **Job** runs pods until the work **finishes successfully**, and retries if it fails. A **CronJob** creates Jobs on a schedule.

##### <img src="https://cdn-icons-png.flaticon.com/512/7527/7527144.png" width="40"/> How it works?

```mermaid
flowchart LR
    C[CronJob<br/>every day at 02:00] -->|creates| J[Job]
    J -->|creates| P[Pod]
    P --> Q{Succeeded?}
    Q -->|yes| D[Complete]
    Q -->|no| R{Retries left?}
    R -->|yes| P
    R -->|no| F[Failed]
```

**Reading the diagram:** at the scheduled time, the CronJob creates a Job, which creates a pod. If it fails, the Job tries again, up to **6** times by default, before it is marked as failed.

---

> **Analogy — a contractor.** An employee (Deployment) is expected to be there every day. A contractor (Job) comes for one task and leaves when it's done.

##### <img src="https://cdn-icons-png.flaticon.com/512/6404/6404564.png" width="40"/> Use Cases

- Database migrations before a deploy.
- Nightly reports, backups and cleanup.
- Batch processing and ML training.

##### <img src="https://cdn-icons-png.flaticon.com/512/6675/6675847.png" width="40"> Limitations

- The same work may run **more than once**, so it must be safe to repeat (**idempotent**).
- By default, a CronJob starts a new run even if the previous one is still going.
- Failures are easy to miss without an alert.

---

> **Scenario — reports that pile up.** A CronJob runs every **10 minutes** and usually takes 4. The database gets slow, and each run now takes **25 minutes**. New runs keep starting, so up to **3** run at once, which slows the database even more. Setting `concurrencyPolicy: Forbid` skips a run while the previous one is active, so at most **one** runs at a time.

---

### <img src="https://cdn-icons-png.flaticon.com/512/2299/2299623.png" width="80"/> Components

The types above say **what** to run. These parts make it work: the **control plane and nodes** run the cluster, **probes and resources** tell Kubernetes how to treat each pod, **Services** send traffic to them, and **autoscalers** adjust the capacity.

#### <img src="https://cdn-icons-png.flaticon.com/512/2581/2581930.png" width="60"/> Component 1 — Control Plane and Nodes

The **control plane** decides, and the **nodes** execute:

| Part | Where | What it does |
|---|---|---|
| **API server** | Control plane | Entry point for every read and change |
| **etcd** | Control plane | Database that stores the cluster's state |
| **Scheduler** | Control plane | Chooses a node for each new pod |
| **Controller manager** | Control plane | Runs the loops that compare desired and actual state |
| **kubelet** | Each node | Starts the pod's containers and reports their health |
| **Container runtime** | Each node | Runs the containers (containerd, CRI-O) |
| **kube-proxy** | Each node (optional) | Sends Service traffic to the right pods |

##### <img src="https://cdn-icons-png.flaticon.com/512/7527/7527144.png" width="40"/> How it works?

```mermaid
sequenceDiagram
    participant U as kubectl
    participant A as API server + etcd
    participant C as Controllers
    participant S as Scheduler
    participant K as kubelet on node 2
    U->>A: apply Deployment, 3 replicas
    A-->>U: saved
    C->>A: sees 0 of 3 pods, creates 3
    S->>A: sees pods without a node, assigns them
    K->>A: sees a pod assigned to node 2
    K->>K: pull image, start containers
    K->>A: pod is running
```

**Reading the diagram:**

1. **Save**: the API server validates the request and stores it. Nothing is running yet.
2. **Create**: a controller notices the missing pods and creates them.
3. **Schedule**: the scheduler assigns each pod to a node with enough free resources.
4. **Run**: the kubelet on that node starts the containers and reports back.

The parts don't call each other. Each one watches the API server and does its share.

---

> **Analogy — a restaurant kitchen's order board.** Orders are pinned to a board (API server). One person assigns them to stations (scheduler), and each cook (kubelet) works on the orders for their station and updates the board.

##### <img src="https://cdn-icons-png.flaticon.com/512/6404/6404564.png" width="40"/> Use Cases

- Running services across several machines and zones.
- Offering teams a self-service platform with permissions and quotas.

##### <img src="https://cdn-icons-png.flaticon.com/512/6675/6675847.png" width="40"> Limitations

- etcd needs a **majority** of its members: 3 tolerate the loss of 1, and 5 tolerate 2.
- Upgrades are frequent and can remove old APIs.
- Running the control plane yourself is hard work. Managed services do this part for you.

---

> **Scenario — the control plane goes down.** The API server is unavailable for **20 minutes**. Running pods **keep serving** traffic, because the nodes don't need it to run what they already have. However, nobody can deploy, nothing scales, and pods from a node that fails in that time aren't recreated. This is why production clusters run several control plane replicas in different zones.

#### <img src="https://cdn-icons-png.flaticon.com/512/2581/2581930.png" width="60"/> Component 2 — Probes and Resources

Kubernetes can't guess whether your app is healthy or how much CPU it needs, so you tell it.

**Probes** are periodic health checks:

| Probe | Question | If it fails |
|---|---|---|
| **Startup** | Has it finished starting? | The other probes wait. After too many failures, the container is restarted |
| **Readiness** | Can it receive traffic now? | The pod stops receiving Service traffic, but **isn't restarted** |
| **Liveness** | Is it stuck? | The container is **restarted** |

**Resources** are set for each container:

| Setting | Used for | If it's wrong |
|---|---|---|
| **Request** | Reserving capacity when choosing a node | Too high wastes nodes, too low overloads them |
| **Limit** | Maximum allowed while running | CPU is throttled, and going over the memory limit gets the container killed |

##### <img src="https://cdn-icons-png.flaticon.com/512/7527/7527144.png" width="40"/> How it works?

```yaml
containers:
  - name: shop-api
    image: registry.example.com/shop-api:1.4.0
    resources:
      requests: { cpu: 250m, memory: 256Mi }   # 250m = a quarter of a CPU
      limits: { memory: 512Mi }
    readinessProbe:
      httpGet: { path: /ready, port: 8080 }
    livenessProbe:
      httpGet: { path: /live, port: 8080 }
```

```mermaid
flowchart LR
    K[kubelet] --> R{Readiness OK?}
    R -->|yes| T[Receives traffic]
    R -->|no| N[No traffic,<br/>keeps running]
    K --> L{Liveness OK?}
    L -->|yes| G[Leave it alone]
    L -->|no| X[Restart container]
```

**Reading the diagram:** the kubelet runs the two checks separately. A pod that is loading data or overloaded fails readiness and gets time to recover. Only a container that can't recover by itself should fail liveness.

---

> **Analogy — a shop.** Readiness is the "open / closed" sign: when it's closed, customers go elsewhere and the staff keep working. Liveness is checking whether anyone is still inside: if nobody answers, you send in a new team. The request is the space you rent, and the limit is the wall you can't go past.

##### <img src="https://cdn-icons-png.flaticon.com/512/6404/6404564.png" width="40"/> Use Cases

- Updates without downtime, because a new pod only gets traffic when it's ready.
- Recovering from deadlocks.
- Placing pods where there is enough capacity.

##### <img src="https://cdn-icons-png.flaticon.com/512/6675/6675847.png" width="40"> Limitations

- A bad liveness probe causes restarts that make an incident worse.
- The scheduler looks at **requests**, not at real usage. A node can be "full" at 10% CPU.
- A container that keeps crashing is restarted with growing delays, up to **5 minutes** (`CrashLoopBackOff`).

---

> **Scenario — a slow database restarts every pod.** The liveness probe of an API runs a database query. The database becomes slow for **1 minute**, the probe times out in all **20** pods, and Kubernetes restarts them all. The cold pods then reconnect at the same time and overload the database again. Liveness should check **only the process itself**, and dependencies should be handled with timeouts and circuit breakers in the code.

#### <img src="https://cdn-icons-png.flaticon.com/512/2581/2581930.png" width="60"/> Component 3 — Service, Ingress and Gateway

Pods come and go, and their IPs change. A **Service** gives a group of pods a **stable name and address**, and spreads connections among the ones that are ready:

| Service type | Reachable from | Typical use |
|---|---|---|
| **ClusterIP** (default) | Inside the cluster | Calls between services |
| **NodePort** | A port on every node | Tests, or behind your own load balancer |
| **LoadBalancer** | Outside, through a cloud [load balancer](loadbalance.md) | Exposing one service |

For HTTP traffic from outside, an **Ingress** or a **Gateway** routes many hosts and paths through one entry point. Ingress is widely used, but its API is frozen, and the Kubernetes project now recommends the **Gateway API**.

#### Essential knowledge: localhost, Pod IP, Service IP and Node IP

The same application can be reached through different addresses. Which one works depends on **where the caller is**:

| Address | Points to | Works from | How long it lasts | Example |
|---|---|---|---|---|
| **localhost** (`127.0.0.1`) | The caller's own pod | Containers in the same pod | Always the same, but means a different pod for each caller | `localhost:8080` |
| **Pod IP** | One specific pod | Any pod or node in the cluster | Until the pod is replaced | `10.1.2.7:8080` |
| **Service IP** (ClusterIP) | A group of ready pods | Inside the cluster | Until the Service is deleted | `10.96.0.20:80` |
| **Node IP** | One machine | Other nodes, and any network that can reach the machine | Usually until the node is replaced | `192.168.1.10:30080` |

```mermaid
flowchart LR
    E[Client outside<br/>the cluster] -->|Node IP<br/>192.168.1.10:30080| N[NodePort<br/>on the node]
    N --> S[Service IP<br/>10.96.0.20:80]
    C[Another pod] -->|shop-api:80| S
    S -->|Pod IP<br/>10.1.2.7:8080| A
    S -->|Pod IP<br/>10.1.3.4:8080| B[Pod 2<br/>shop-api]
    subgraph P[Pod 1]
        X[sidecar] -->|localhost:8080| A[shop-api]
    end
```

**Reading the diagram:** the sidecar uses `localhost` because it is in the same pod. Another pod calls the Service by name, and the Service picks one of the Pod IPs. A client outside enters through a Node IP, on a port opened by a **NodePort** Service (30000 to 32767 by default). The drawing shows the logical path: the Service IP is **virtual**, with no machine or process behind it. Rules on each node, usually set up by **kube-proxy**, replace it with a Pod IP.

- **Between services, use the Service name**, such as `http://shop-api`, instead of any IP.
- **`localhost` never reaches another pod.** If the API and its database are in separate pods, `localhost:5432` in the API looks for a database inside the API's own pod and fails.
- **The application must listen on `0.0.0.0`**, not only on `127.0.0.1`. Otherwise it answers inside its own pod but refuses connections made to the Pod IP, including those from the Service.
- **`kubectl port-forward` is a special case**: `localhost` is then your own computer, and the command creates a tunnel to a pod for testing.

##### <img src="https://cdn-icons-png.flaticon.com/512/7527/7527144.png" width="40"/> How it works?

```mermaid
flowchart LR
    U[Users] --> G[Ingress or Gateway<br/>shop.com]
    G -->|/api| S1[Service<br/>shop-api]
    G -->|/| S2[Service<br/>web]
    S1 --> A1[Pod - ready]
    S1 --> A2[Pod - ready]
    S1 -.->|no traffic| A3[Pod - not ready]
    S2 --> B1[Pod - ready]
```

**Reading the diagram:** one entry point chooses a Service by path, and the Service sends the request to one of its ready pods. A pod that fails its readiness probe stays out until it recovers. Inside the cluster, pods in the same namespace call `http://shop-api`, and the cluster's [DNS](dns.md) resolves the name. In this example, the Service listens on port 80 and forwards to port 8080 of the pods.

---

> **Analogy — a company's phone number.** You call the support number (Service), not a specific person. People join and leave the team, but the number stays the same. The receptionist (Ingress or Gateway) hears what you need and transfers you to the right department.

##### <img src="https://cdn-icons-png.flaticon.com/512/6404/6404564.png" width="40"/> Use Cases

- Service discovery between microservices.
- One public address, with TLS, for many services.
- Sending a small share of traffic to a new version (Gateway API).

##### <img src="https://cdn-icons-png.flaticon.com/512/6675/6675847.png" width="40"> Limitations

- A Service balances **connections**, not individual requests.
- An Ingress or Gateway does nothing until a **controller** is installed.
- By default, any pod can call any other. Restricting it takes a **NetworkPolicy** and a network plugin that supports it.

---

> **Scenario — ten pods, one of them busy.** A client calls a gRPC service with **10** pods through a ClusterIP Service. gRPC keeps **one long connection** open and sends every request through it, so a single pod gets **100%** of that client's traffic while the others sit idle. The solution is to balance requests rather than connections, with client-side balancing or a proxy that understands HTTP/2, such as a service mesh.

#### <img src="https://cdn-icons-png.flaticon.com/512/2581/2581930.png" width="60"/> Component 4 — Autoscalers

They adjust capacity to the load, at two levels:

- **Horizontal Pod Autoscaler (HPA)**: changes the **number of pods** based on a metric, such as CPU or requests per second.
- **Node autoscaler** (Cluster Autoscaler, Karpenter): adds **nodes** when pods don't fit, and removes underused ones.

A third one, the **Vertical Pod Autoscaler (VPA)**, adjusts the **requests** of each pod, and is often used just to recommend values.

##### <img src="https://cdn-icons-png.flaticon.com/512/7527/7527144.png" width="40"/> How it works?

```mermaid
flowchart LR
    M[Metrics<br/>CPU at 90%, target 60%] --> H[HPA<br/>4 → 6 pods]
    H --> Q{Do they fit on<br/>the current nodes?}
    Q -->|yes| R[Pods start]
    Q -->|no| P[Pods stay Pending]
    P --> N[Node autoscaler<br/>adds a node]
    N --> R
```

**Reading the diagram:**

1. **Measure**: average CPU is at 90% of the **request**, and the target is 60%.
2. **Calculate**: the HPA needs `4 × 90 / 60 = 6` pods.
3. **Place**: if the nodes have room, the pods start right away.
4. **Add nodes**: if not, they stay **Pending** until a new node is ready, which often takes a minute or more.

---

> **Analogy — a supermarket.** When the lines grow, the manager opens more checkouts (HPA). When there are no more checkouts to open, the store has to be extended (node autoscaler), which takes longer.

##### <img src="https://cdn-icons-png.flaticon.com/512/6404/6404564.png" width="40"/> Use Cases

- Traffic that changes during the day.
- Workers that scale with the queue size, often with **KEDA**, which can also scale to zero.
- Paying for fewer nodes at night.

##### <img src="https://cdn-icons-png.flaticon.com/512/6675/6675847.png" width="40"> Limitations

- It reacts **after** the load goes up, so sudden spikes need spare capacity or scaling ahead of time.
- To scale on CPU percentage, the HPA needs the **Metrics Server** add-on (included in some managed clusters) and a CPU **request** on the pods.
- It doesn't help if the bottleneck is elsewhere, such as the database.

---

> **Scenario — scaling that breaks the database.** Each API pod opens **20** database connections, and the database accepts **500**. A promotion makes the HPA grow from **10** pods (200 connections) to **40** (800). From the 26th pod on, new connections are refused and errors spread. Set the maximum number of pods according to what the dependencies can take, and use a connection pooler.

---

In short: you declare the **desired state**, a **workload** creates the **pods**, a **Service** gives them a stable address, and **autoscalers** adjust their number. Start with Deployments, set requests and readiness probes from day one, and prefer a managed cluster. If you have only a few services, check first whether you need Kubernetes at all.

---

### <img src="https://cdn-icons-png.flaticon.com/512/3345/3345293.png" width="80"> Resources:

- https://kubernetes.io/docs/concepts/overview/
- https://kubernetes.io/docs/concepts/workloads/pods/
- https://kubernetes.io/docs/concepts/workloads/controllers/
- https://kubernetes.io/docs/concepts/architecture/
- https://kubernetes.io/docs/concepts/services-networking/service/
- https://kubernetes.io/docs/concepts/workloads/pods/probes/
- https://kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/
- https://gateway-api.sigs.k8s.io/
