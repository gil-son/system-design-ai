# What is a Volume?

## <img src="https://cdn-icons-png.flaticon.com/512/8592/8592294.png" width="10%"/> Overview

---

A **volume** is a **unit of storage attached to a server or container as if it were a local folder or disk**, with a life cycle separate from the thing using it. The application reads and writes ordinary files, while the data may live on the same machine, in memory or on a storage system across the network.

Volumes matter most with [containers](../concepts/container.md). A container's own writable layer is deleted when the container is removed, so anything worth keeping has to be stored somewhere else:

| Where the file is written | Container restarts | Container is replaced | Host is lost |
|---|---|---|---|
| **Container's writable layer** | Kept | **Lost** | **Lost** |
| **Volume on the host** | Kept | Kept | **Lost** |
| **Network volume** | Kept | Kept | Kept |

"Restarts" here means restarting the **same** container, as `docker restart` does. When Kubernetes restarts a container it creates a new one, so files in the writable layer are lost.

This doc covers four types, which differ in where the data lives and how long it lasts:

| Type | Where the data lives | Survives | Best indicated for |
|---|---|---|---|
| **Bind Mount** | A host folder you choose | The container | Local development, host files |
| **Named Volume** | A host folder managed by the runtime | The container | Data on a single host |
| **In-Memory Mount** | RAM | Nothing | Temporary and sensitive files |
| **Network Volume** | A storage system on the network | The container **and** the host | Production databases, shared files |

#### Essential knowledge: Block, File and Object Storage

Storage systems offer data in three forms. Volumes are normally built on the first two:

| | **Block** | **File** | **Object** |
|---|---|---|---|
| **What you get** | A raw disk, which you format | A shared folder | An HTTP API (`PUT`, `GET`) |
| **Smallest change** | A block (often 4 KB) | Part of a file | Usually the whole object |
| **Typical writers** | One machine | Many machines | Many clients |
| **Relative latency** | Lowest | Medium | Highest |
| **Examples** | Amazon EBS, Google Persistent Disk | NFS, Amazon EFS | Amazon S3, MinIO |
| **Good for** | [Databases](database.md) | Files shared between servers | Images, videos, backups |

> **Analogy — three ways to store papers.** Block storage is an empty cabinet that you organize yourself. File storage is a shared cabinet with labelled folders that the whole office uses. [Object storage](object-storage.md) is a warehouse: you hand over a sealed box, get a code, and use the code to get the box back.

---

### <img src="https://cdn-icons-png.flaticon.com/512/7963/7963858.png" width="80"/> Introduction

Using a volume means **mounting** it: connecting the storage to a path such as `/var/lib/postgresql/data`. From then on, reads and writes under that path go to the volume instead of the container's own layer.

```bash
docker volume create pgdata

docker run -d --name db \
  -e POSTGRES_PASSWORD=dev-only \
  -v pgdata:/var/lib/postgresql/data \
  postgres:17

docker rm -f db     # the container is gone, but pgdata still has the data
```

```mermaid
flowchart LR
    A[PostgreSQL<br/>in a container] -->|/tmp| W[Writable layer]
    A -->|data directory| V[(Volume: pgdata)]
    W -.->|container removed| X[Data deleted]
    V -.->|container removed| N[New container<br/>mounts the same data]
```

**Reading the diagram:** the same process writes to two places. Files in `/tmp` go to the writable layer and disappear with the container. Files in the data directory go to the volume, which the next container can mount.

This separation is what lets you upgrade a stateful service: the **software** is replaced and the **data** stays. It also explains why stateless services are easier to scale. With no volume attached, any replica can run on any machine.

---

### <img src="https://cdn-icons-png.flaticon.com/512/5557/5557844.png" width="80"/> Why use it?

- **Persistence**: data survives restarts, deploys and image upgrades.
- **Independent life cycle**: compute and storage are created, resized and replaced separately.
- **Performance**: writes skip the container's copy-on-write layer, which adds overhead for write-heavy workloads.
- **Sharing**: some volumes let several containers or servers work on the same files.
- **Recovery**: a network volume can be attached to another machine after a host fails.
- **Snapshots**: many storage systems can copy a volume's state at a point in time.

---

### <img src="https://cdn-icons-png.flaticon.com/512/16682/16682307.png" width="80"/> Types

#### <img src="https://cdn-icons-png.flaticon.com/512/4902/4902644.png" width="60"/> Type 1 — Bind Mount

A **specific file or folder from the host**, made visible inside the container. Both sides see the same files, so a change on one side appears on the other. You choose the path and you manage it.

##### <img src="https://cdn-icons-png.flaticon.com/512/7527/7527144.png" width="40"/> How it works?

```mermaid
flowchart LR
    E[Editor on the laptop] -->|save| H[Host folder<br/>~/shop-api/src]
    H <-->|same files| C[Container path<br/>/app/src]
    C --> S[Dev server reloads]
```

**Reading the diagram:** the developer saves a file on the laptop. The container sees the change immediately, because `/app/src` **is** the host folder and not a copy. The dev server reloads without an image rebuild.

---

> **Analogy — a window between two rooms.** Both rooms look at the same table. Moving something from one side changes what the other side sees, and that includes breaking it.

##### <img src="https://cdn-icons-png.flaticon.com/512/6404/6404564.png" width="40"/> Use Cases

- Live code reload during development.
- Giving a container a single config file from the host.
- Host agents that read system logs or metrics.

##### <img src="https://cdn-icons-png.flaticon.com/512/6675/6675847.png" width="40"> Limitations

- Ties the container to the folder layout of one machine.
- **Writable by default**: a compromised container can change those host files. Use read-only (`:ro`) when possible.
- File ownership often mismatches between the host user and the container user.

---

> **Scenario — the dependencies that vanished.** An image installs its packages in `/app/node_modules`. A developer runs it with `-v ./:/app`, and the app fails with "module not found". The mount **hides** everything the image had in `/app`, including the installed packages. Mounting only `./src` to `/app/src` keeps them visible.

#### <img src="https://cdn-icons-png.flaticon.com/512/4902/4902644.png" width="60"/> Type 2 — Named Volume

Storage **created and managed by the container runtime** and referenced by name. By default it is still a folder on the host, but you don't depend on its location.

##### <img src="https://cdn-icons-png.flaticon.com/512/7527/7527144.png" width="40"/> How it works?

```mermaid
sequenceDiagram
    participant D as Docker
    participant V as Volume pgdata
    participant C1 as postgres:17.4
    participant C2 as postgres:17.5
    D->>V: create pgdata
    D->>C1: start, mount pgdata
    C1->>V: write tables
    D->>C1: stop and remove
    Note over V: data remains
    D->>C2: start, mount pgdata
    C2->>V: read the same tables
```

**Reading the diagram:**

1. **Create**: the volume exists on its own, outside any container.
2. **First container**: version 17.4 mounts it and writes data.
3. **Replace**: that container is removed, and the volume isn't touched.
4. **Second container**: version 17.5 mounts the same volume and finds the data in place.

---

> **Analogy — a storage unit with your name on it.** You can move house as often as you like. The unit stays rented and its contents stay put until someone cancels it.

##### <img src="https://cdn-icons-png.flaticon.com/512/6404/6404564.png" width="40"/> Use Cases

- Databases and queues in local or single-server setups.
- Caches worth keeping between runs, such as downloaded dependencies.
- Sharing files between containers on the same host.

##### <img src="https://cdn-icons-png.flaticon.com/512/6675/6675847.png" width="40"> Limitations

- With the default driver, data lives on **one host** and is lost if its disk fails.
- Unused volumes pile up and consume disk until someone removes them.
- Major version upgrades may still need a data migration, because the file format can change.

---

> **Scenario — one flag too many.** A developer resets a test environment with `docker compose down -v`. The `-v` also removes the project's named volumes, and **3 weeks** of test data disappear. Without it, the containers are removed and the data stays.

#### <img src="https://cdn-icons-png.flaticon.com/512/4902/4902644.png" width="60"/> Type 3 — In-Memory Mount (`tmpfs`)

A folder that lives in **RAM**. It is fast and disappears when the container stops. In Kubernetes, the equivalent is an `emptyDir` volume with `medium: Memory`, which lasts as long as the **pod**.

##### <img src="https://cdn-icons-png.flaticon.com/512/7527/7527144.png" width="40"/> How it works?

```mermaid
flowchart LR
    A[App] -->|temporary files| T[/tmpfs: /run/work/]
    A -->|results to keep| V[(Persistent volume)]
    T --> R[RAM<br/>counts toward memory limit]
    T -.->|container stops| X[Gone]
```

**Reading the diagram:** the app keeps short-lived files in memory and sends only the results to persistent storage. The in-memory files use part of the container's memory budget and vanish when it stops.

---

> **Analogy — a whiteboard.** It is quick to write on and good for working things out, but it gets wiped at the end of the meeting. Whatever matters must be copied to paper.

##### <img src="https://cdn-icons-png.flaticon.com/512/6404/6404564.png" width="40"/> Use Cases

- Secrets delivered as files, as covered in [config & secrets](config-secrets.md).
- Scratch space for processing small files.
- Writable temporary folders in containers with a read-only filesystem.

##### <img src="https://cdn-icons-png.flaticon.com/512/6675/6675847.png" width="40"> Limitations

- Nothing is persistent.
- Uses the container's **memory limit**, so large files can get it killed.
- Data may still reach the disk if the host uses swap.

---

> **Scenario — the upload that kills the container.** A service has a **512 MB** limit, uses **300 MB** and unpacks uploads into `tmpfs`. A **250 MB** file brings the total to **550 MB**, and the kernel kills the process. Limiting the mount's size turns this into a "no space left" error that the app can handle. Larger files belong on disk.

#### <img src="https://cdn-icons-png.flaticon.com/512/4902/4902644.png" width="60"/> Type 4 — Network Volume

Storage provided by **another system over the network**, which makes it independent of any single host. It comes in two forms:

| | **Network block** | **Network file** |
|---|---|---|
| **Examples** | Amazon EBS, Google Persistent Disk | NFS, Amazon EFS |
| **Attached to** | Usually one machine at a time | Many machines at once |
| **Latency** | Lower | Higher, especially with many small files |
| **Reach** | Often a single zone | Often several zones |
| **Typical use** | Databases | Shared uploads, media, models |

##### <img src="https://cdn-icons-png.flaticon.com/512/7527/7527144.png" width="40"/> How it works?

```mermaid
flowchart TB
    subgraph Z[Availability zone A]
        H1[Host 1 - failed]
        H2[Host 2<br/>database restarts here]
        B[(Block volume)]
    end
    H1 -.->|detached| B
    H2 -->|attached| B
    W1[Web server 1] --> F[(File volume)]
    W2[Web server 2] --> F
    W3[Web server 3] --> F
```

**Reading the diagram:**

1. **Block volume**: it was attached to host 1. When that host fails, the volume is attached to host 2 and the database restarts with its data.
2. **Zone limit**: both hosts are in zone A, because this kind of volume can't be attached from another zone.
3. **File volume**: three web servers read and write the same folder at the same time.

---

> **Analogy — an external drive and a shared drive.** Block storage is an external drive: fast, and you can unplug it and move it to another computer, but it's normally plugged into one at a time. File storage is the office's shared drive: everyone can open it, but it's slower.

##### <img src="https://cdn-icons-png.flaticon.com/512/6404/6404564.png" width="40"/> Use Cases

- Self-hosted databases, message brokers and search engines.
- Files that several servers need, such as uploads in a legacy application.
- Large ML models shared by many inference servers.

##### <img src="https://cdn-icons-png.flaticon.com/512/6675/6675847.png" width="40"> Limitations

- Every operation crosses the network, so latency is higher than on a local disk.
- Performance is capped by IOPS (operations per second) and throughput limits, and more of either costs extra.
- Attaching a block volume to several machines needs special support and a filesystem or application designed for it. An ordinary filesystem would be corrupted.

---

> **Scenario — a slow database with an idle CPU.** An EBS `gp3` volume includes **3,000 IOPS** by default. At peak, a database needs **9,000**. Requests queue at the disk and queries slow down, while CPU stays at **20%**, so a bigger server changes nothing. The options are to provision more IOPS, or to need fewer of them with better indexes, more RAM or a [cache](cache.md).

---

#### Trade-offs to decide before choosing

| Question | Why it matters |
|---|---|
| **One writer or many?** | Block volumes normally serve one machine. Several writers point to file storage, object storage or a database. |
| **What if the zone fails?** | A single-zone volume becomes unavailable with it. Use replication between zones, usually by the database itself. |
| **How fast must it be?** | Local disks are fastest but die with the host. Network volumes trade latency for durability. |
| **How will you restore it?** | A volume is **not a backup**. It faithfully stores a bad `DELETE` too. |

**Snapshots** help with the last question, but they have limits. A snapshot taken while a database is running may capture the state of a sudden power cut, which the database must recover from. Keep copies outside the original account or region, and **test the restore**.

---

### <img src="https://cdn-icons-png.flaticon.com/512/2299/2299623.png" width="80"/> Components

On one machine, the runtime handles volumes by itself. In a cluster, containers move between machines, so the storage has to be requested, created and attached automatically. Kubernetes splits that work into the parts below.

#### <img src="https://cdn-icons-png.flaticon.com/512/2581/2581930.png" width="60"/> Component 1 — PersistentVolume and PersistentVolumeClaim

A **PersistentVolume (PV)** represents a real piece of storage. A **PersistentVolumeClaim (PVC)** is an app's request for it: "I need 100 GB that one node can write to". The app refers only to the claim and doesn't need to know which storage product is behind it.

The claim also states an **access mode**:

| Mode | Who can mount it |
|---|---|
| **ReadWriteOnce** (RWO) | One **node**, read-write (several pods on that node may share it) |
| **ReadWriteOncePod** (RWOP) | One **pod**, read-write |
| **ReadOnlyMany** (ROX) | Many nodes, read-only |
| **ReadWriteMany** (RWX) | Many nodes, read-write (usually needs file storage) |

##### <img src="https://cdn-icons-png.flaticon.com/512/7527/7527144.png" width="40"/> How it works?

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: orders-db-data
spec:
  accessModes: ["ReadWriteOnce"]
  storageClassName: fast-ssd
  resources:
    requests:
      storage: 100Gi
```

```mermaid
flowchart LR
    P[Pod<br/>orders-db] -->|uses| C[PVC<br/>100 GB, RWO]
    C <-->|bound| V[PV]
    V -->|represents| D[(Cloud disk)]
```

**Reading the diagram:** the pod points to the claim, the claim is bound to one volume, and that volume represents the real disk. If the pod is replaced, the new one uses the same claim and gets the same data.

---

> **Analogy — a hotel reservation.** You ask for "a double room with a view" (the claim), and the hotel assigns room 304 (the volume). You use the reservation without choosing the room yourself.

##### <img src="https://cdn-icons-png.flaticon.com/512/6404/6404564.png" width="40"/> Use Cases

- Giving each replica of a database its own disk, with a StatefulSet.
- Keeping the same manifest across cloud providers and changing only the storage class.

##### <img src="https://cdn-icons-png.flaticon.com/512/6675/6675847.png" width="40"> Limitations

- A claim binds to **one** volume. It doesn't copy data between replicas.
- Volumes can often be expanded, but Kubernetes doesn't support shrinking them.
- Claims left behind by deleted apps keep costing money.

---

> **Scenario — replicas that never start.** A Deployment with one RWO claim on a cloud disk is scaled from **1** to **3** replicas. Those placed on other nodes stay stuck in `ContainerCreating`, because the disk is attached to the first node. If all of them need the same files, use RWX storage. If each needs its own data, use a StatefulSet.

#### <img src="https://cdn-icons-png.flaticon.com/512/2581/2581930.png" width="60"/> Component 2 — StorageClass

A **template for creating volumes on demand**. It defines the kind of storage (such as fast SSD or cheap disk), which driver creates it, and what happens to it when the claim is deleted. Without it, an administrator would have to create each volume by hand.

##### <img src="https://cdn-icons-png.flaticon.com/512/7527/7527144.png" width="40"/> How it works?

```mermaid
sequenceDiagram
    participant A as App team
    participant K as Kubernetes
    participant S as StorageClass fast-ssd
    participant C as Cloud storage
    A->>K: create PVC (100 GB, fast-ssd)
    A->>K: create pod using the PVC
    K->>S: how do I create this?
    S-->>K: driver, disk type, reclaim policy
    K->>C: create disk in the pod's zone
    C-->>K: disk ready
    K->>K: create PV, bind it to the PVC
```

**Reading the diagram:**

1. **Request**: the team creates a claim that names a class, and a pod that uses it.
2. **Look up**: the class says how to create the storage.
3. **Create**: the disk is created in the zone where the pod will run. This needs `volumeBindingMode: WaitForFirstConsumer`.
4. **Bind**: Kubernetes connects the new volume to the claim.

---

> **Analogy — a menu.** Customers order "the fast one" or "the cheap one". The kitchen knows the recipe, and nobody has to explain it with each order.

##### <img src="https://cdn-icons-png.flaticon.com/512/6404/6404564.png" width="40"/> Use Cases

- Offering a few tiers, such as `fast-ssd` for databases and `standard` for logs.
- Enforcing rules like encryption for every new volume.

##### <img src="https://cdn-icons-png.flaticon.com/512/6675/6675847.png" width="40"> Limitations

- With the default binding mode, a disk may be created in a zone where the pod can't run.
- Class names and options differ between clusters and providers.
- Easy self-service also makes it easy to overspend.

---

> **Scenario — deleting the claim deletes the data.** Someone deletes an old namespace that still held a production claim. The class used the default reclaim policy, **`Delete`**, so the cloud disk was deleted too. With **`Retain`**, the disk would have remained and could have been recovered manually. Use `Retain` for important data, along with backups.

#### <img src="https://cdn-icons-png.flaticon.com/512/2581/2581930.png" width="60"/> Component 3 — CSI Driver

The **Container Storage Interface (CSI)** is a standard that lets storage providers write plugins for orchestrators. The driver does the real work: creating disks, attaching them to nodes and mounting them for the containers.

##### <img src="https://cdn-icons-png.flaticon.com/512/7527/7527144.png" width="40"/> How it works?

```mermaid
flowchart LR
    K[Kubernetes] -->|standard CSI calls| D[CSI driver]
    D -->|1. create disk| API[Storage provider API]
    D -->|2. attach to node| API
    D -->|3. format and mount| N[Node]
    N --> P[Pod sees a folder]
```

**Reading the diagram:** Kubernetes makes the same standard calls for any provider. The driver translates them into that provider's API, then prepares the disk on the node, and the pod sees only a normal folder.

---

> **Analogy — a printer driver.** Every app prints the same way, and the driver knows how to talk to each printer model.

##### <img src="https://cdn-icons-png.flaticon.com/512/6404/6404564.png" width="40"/> Use Cases

- Connecting a cluster to EBS, EFS, Persistent Disk, Ceph or on-premises storage.
- Taking snapshots and resizing volumes through Kubernetes, when the driver supports it.

##### <img src="https://cdn-icons-png.flaticon.com/512/6675/6675847.png" width="40"> Limitations

- Features vary: not every driver supports snapshots, resizing or RWX.
- It needs permissions to manage storage in the cloud account, so restrict them.
- If it fails, running pods usually keep their mounts, but new ones can't attach volumes.

---

> **Scenario — a failover that takes minutes.** A node stops responding, and its database pod must move. Kubernetes can't be sure that the old node has stopped writing, so it waits before detaching the disk: roughly **5 minutes** before evicting the pod, and by default about **6 more** before forcing the detach. That is the timing for a Deployment. A **StatefulSet** pod isn't replaced at all until the old node comes back, is removed from the cluster, or someone force-deletes the pod. If that is too long, run a **database replica** with its own volume and promote it, instead of waiting for the disk to move.

---

In short: use **bind mounts** for development, **named volumes** on a single host, **`tmpfs`** for temporary data and **network volumes** when data must outlive the machine. Keep services stateless where you can, and give the data that remains a tested backup.

---

### <img src="https://cdn-icons-png.flaticon.com/512/3345/3345293.png" width="80"> Resources:

- https://docs.docker.com/engine/storage/
- https://docs.docker.com/engine/storage/volumes/
- https://kubernetes.io/docs/concepts/storage/persistent-volumes/
- https://kubernetes.io/docs/concepts/storage/storage-classes/
- https://docs.aws.amazon.com/ebs/latest/userguide/general-purpose.html
- https://docs.aws.amazon.com/efs/latest/ug/how-it-works.html
- https://kubernetes-csi.github.io/docs/
