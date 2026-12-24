[← Centralized vs. Decentralized vs. Distributed](../README.md) | [Previous: Side-by-side comparison](03-Side-by-Side-Comparison.md) | [Next: Choosing a structure →](05-Choosing-a-Structure.md)

# Other structures

> **In short:** terms such as *client-server*, *federated*, and *mesh* describe how the parts connect and what each one does. You combine them with centralized, decentralized, or distributed, and do not choose between them.

Many other terms describe a system's shape. Most of them answer a *third* question: **how are the parts connected, and what role does each play?** For example, a client-server system can run on one machine or on thousands.

This is a reference page. Read the table, then jump to what you need.

## At a glance

| Structure | Main idea | Usual control | Example |
| --- | --- | --- | --- |
| [Client-server](#client-server) | Some nodes serve, others ask | One authority | Most web apps |
| [Peer-to-peer](#peer-to-peer) | Every node both serves and asks | Many | BitTorrent |
| [Federated](#federated) | Independent servers share a protocol | Many operators | Email, Matrix, Mastodon |
| [Hierarchical](#hierarchical) | A tree of delegated responsibility | Shared, under one root | DNS |
| [Hub-and-spoke](#hub-and-spoke) | Everything passes through a middle point | One authority | A message broker |
| [Mesh](#mesh) | Nodes connect directly to many others | Either | Mesh Wi-Fi |
| [Leader-follower](#leader-follower) | One node decides, others copy | Usually one | Replicated databases |
| [Hybrid](#hybrid) | A central part and a peer part | Mixed | Peer-to-peer video calls |
| [Multi-region and edge](#multi-region-and-edge) | Copies placed near users | One authority | Content delivery networks (CDNs), which serve files from many locations |

## Client-server

**Clients** ask, and **servers** answer. It describes roles, not size: the "server" may be one machine or ten thousand behind one address. A client-server system can therefore be centralized or distributed.

## Peer-to-peer

In **peer-to-peer** (P2P), each node is both client and server. Capacity can grow with demand, because each new user also brings resources.

P2P is a *communication pattern*, not a statement about control. A company can use P2P between its own servers, for example to copy a large file to all of them quickly. That is still centralized control.

## Federated

A **federation** is a set of independently run servers that cooperate through a shared protocol. Users choose a server, and can reach users on the others.

```mermaid
flowchart TB
    A[Server A] <--> B[Server B]
    B <--> C[Server C]
    A <--> C
    a1[User] --> A
    a2[User] --> A
    b1[User] --> B
    c1[User] --> C
```

It sits between the extremes. Each server is centralized for its own users, while the network as a whole is decentralized. Users avoid running their own node, but must trust the server they pick.

## Hierarchical

Responsibility is arranged as a **tree**, and each level delegates to the one below.

```mermaid
flowchart TB
    R[Root] --> COM[com]
    R --> ORG[org]
    COM --> EX[example.com]
    ORG --> WK[wikipedia.org]
    EX --> S[shop.example.com]
```

DNS works like this. No single server knows every name. The root knows only who handles `com`, and so on down. Hierarchies scale very well because each level handles a small part, but the upper levels need strong protection.

## Hub-and-spoke

All traffic passes through a central **hub**. Connecting 10 services directly to each other takes up to 45 links ($n(n-1)/2$ with $n = 10$), while a hub needs only 10. The hub gives one place to monitor and control, and it must be made redundant because everything depends on it.

Message brokers and airline networks both use this shape.

## Mesh

Nodes connect directly to several others, so messages have more than one route. In a **full mesh** every node connects to every other. In a **partial mesh** each connects to a few. This is the shape Baran called *distributed*.

A **service mesh** is something different despite the name: a layer that manages traffic between the services of one operator. Its data flows service to service, but its configuration is centralized.

## Leader-follower

One node, the **leader**, makes decisions such as the order of writes, and **followers** copy it. This puts a small central role inside a distributed system. If the leader fails, the others elect a new one, so the *role* is central but no *machine* is permanent.

This is a useful reminder that distributed systems often centralize on purpose, because one decider is simpler than many.

## Hybrid

Many successful systems centralize what is hard to spread out and spread out the rest:

| System | Central part | Spread-out part |
| --- | --- | --- |
| Peer-to-peer video calls | Finding and connecting the callers | The audio and video |
| BitTorrent with a tracker | The tracker, which lists the peers | The file data |
| Git with a hosting service | The agreed main repository | Every developer's full copy |
| Kubernetes | The control plane, which decides | The worker nodes, which run the work |

The last row shows a widely used split. The **control plane** decides what should happen, and the **data plane** does it. If the control plane stops, existing work can usually continue, but nothing new can be arranged.

## Multi-region and edge

One operator places copies in several **regions** (separate geographic areas) or at the **edge** (many small sites close to users). This is a form of distribution. It improves latency and survival, and leaves control where it was.

## What about monoliths and microservices?

These describe how *code* is divided and deployed, which is a separate decision again:

- A **monolith** is one deployable application. Run 20 copies behind a load balancer and you have a distributed deployment of a monolith.
- **Microservices** are many small applications that call each other over a network. They are always distributed, and nearly always run by one organization.

Moving to microservices therefore turns function calls into network calls, and brings in every problem in the [Distributed Systems](../../distributed-systems/README.md) guide.

## Describing a system fully

Combine the answers instead of choosing one label:

> "A **client-server** app with **leader-follower** replication, **distributed** over two regions, under **centralized** control."

> "A **federated** network. Each server is a **centralized** service for its users, and control of the network is **decentralized**."
