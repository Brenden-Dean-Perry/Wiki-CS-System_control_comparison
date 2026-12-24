[← Centralized vs. Decentralized vs. Distributed](../README.md) | [Previous: Two questions: placement and control](01-Placement-and-Control.md) | [Next: Side-by-side comparison →](03-Side-by-Side-Comparison.md)

# The three structures

> **In short:** the same chat app, built three ways. Adding machines helps it survive broken *hardware*. Adding independent operators helps it survive a change of *owner*.

This page designs the same product, a chat app, three ways. Watch what happens to one message, "Hi Ben" from Ana, and what happens when something breaks.

## Centralized

All messages go through one server and one database.

```mermaid
flowchart LR
    Ana[Ana's phone] --> S[Chat server]
    Ben[Ben's phone] --> S
    S --> DB[(One database)]
```

**What happens:** Ana's phone sends "Hi Ben" to the server. The server saves it, gives it a position in the conversation, and sends it to Ben.

**Why it works well:** there is one copy of the truth. The order of messages is simply the order the database saved them in. Debugging means looking in one place.

**What breaks it:** the server is a **single point of failure**, a component whose loss stops the whole system. It also has a ceiling. You can buy a larger machine (**vertical scaling**), but only up to the largest machine available.

A central design is not automatically fragile. One well-run server with tested backups can be more reliable than a poorly run cluster, because there is less to go wrong.

## Distributed, with one operator

The same company now runs many servers. Each conversation is stored on three of them.

```mermaid
flowchart LR
    Ana[Ana's phone] --> LB[Load balancer]
    Ben[Ben's phone] --> LB
    LB --> S1[Chat server 1]
    LB --> S2[Chat server 2]
    S1 --> L[(Leader copy)]
    S2 --> L
    L --> F1[(Follower copy)]
    L --> F2[(Follower copy)]
```

A **load balancer** shares requests among servers. (It must be duplicated too, or it becomes the new single point of failure.) **Replication** means keeping copies of data on several nodes.

**What happens:** a chat server sends the message to the **leader**, the copy that accepts writes. The leader saves it, sends it to the **followers**, and confirms to Ana once enough copies have it.

**Why it works well:** a server can fail without stopping the service, and capacity grows by adding machines (**horizontal scaling**).

**What is now harder:**

- *Copies can disagree.* If Ben reads from a follower that is 200 ms behind, "Hi Ben" is not there yet.
- *Failure is ambiguous.* If the leader stops answering, is it dead, slow, or cut off? Promote a new leader too eagerly and two leaders may accept writes at once, a situation called **split brain**.

The company still controls everything. It can change the rules or close the service.

[Distributed Systems](../../distributed-systems/README.md) covers how these problems are solved.

## Decentralized

No company runs the whole service. Two common forms exist.

### Federated: many independent servers

```mermaid
flowchart LR
    Ana[Ana's phone] --> A[Server run by Ana's university]
    A <-->|shared protocol| B[Server run by Ben's employer]
    B --> Ben[Ben's phone]
    A <-->|shared protocol| C[Server run by a hobbyist]
    B <-->|shared protocol| C
```

**What happens:** Ana's server passes the message to Ben's server using a **protocol**, an agreed set of message formats and rules. Email works this way. So does the Matrix chat network.

If the university's server goes down, its users are cut off, but everyone else continues.

### Peer-to-peer: no servers in the middle

```mermaid
flowchart LR
    Ana[Ana's phone] <--> Ben[Ben's phone]
    Ana <--> Cara[Cara's laptop]
    Cara <--> Dev[Dev's phone]
    Ben <--> Dev
```

**What happens:** Ana's phone finds Ben's phone and sends the message directly, or through other peers.

**Why these work well:** no single party can shut the service down, read everything, or change the terms for everyone.

**What is now harder:**

- *Finding people.* With no central directory, how does Ana's phone locate Ben's?
- *Being offline.* If Ben's phone is off, who holds the message?
- *Trust.* Who says this account is really Ben? Who stops spam?
- *Change.* Adding a feature means persuading many operators to upgrade.

[Decentralized Systems](../../decentralized-systems/README.md) covers how these problems are solved.

## The same event in all three

| Event | Centralized | Distributed, one operator | Decentralized (federated) |
| --- | --- | --- | --- |
| A machine loses power | Chat stops until it is repaired or restored | Another machine takes over, usually in seconds | Only users relying on that machine are affected |
| Traffic doubles | Buy a bigger server | Add servers | Each operator handles its own share |
| A new "edit message" feature | Deploy once | Deploy gradually, with old and new versions running together | Agree on a protocol change, then wait for operators to upgrade |
| A user must be banned | One action | One action | Each operator decides for itself |
| The company closes | The service ends | The service ends | The network can continue |

Look at which columns resemble each other:

- **The first two rows are about machines.** Here the distributed design clearly beats the centralized one.
- **The last two rows are about control.** Here the centralized and distributed columns are identical, because one company decides in both. Only the decentralized column differs.
- **The middle row is about both.** One company can decide alone, but many machines still make the rollout more careful.

That is the difference between placement and control in practice.
