[← Centralized vs. Decentralized vs. Distributed](../README.md) | [Next: The three structures →](02-The-Three-Structures.md)

# Two questions: placement and control

> **In short:** ask two questions of any system. *Where does it run?* tells you if it is distributed. *Who can change or stop it alone?* tells you if it is decentralized.

This page explains where the three terms came from, why people use them differently, and a method for classifying any system.

## Where the terms came from

In 1964 Paul Baran, an engineer at RAND, compared communication networks that had to survive an attack. His report drew three network shapes.

**Centralized:** every node connects to one hub.

```mermaid
flowchart LR
    c1((1)) --- c0((hub))
    c2((2)) --- c0
    c0 --- c3((3))
    c0 --- c4((4))
```

**Decentralized:** several hubs, each with its own nodes.

```mermaid
flowchart LR
    d1((1)) --- A((hub A))
    d2((2)) --- A
    A --- B((hub B))
    B --- d3((3))
    B --- d4((4))
```

**Distributed:** a mesh with no hubs. Every node has several routes to the others.

```mermaid
flowchart LR
    m1((1)) --- m2((2))
    m1 --- m3((3))
    m2 --- m3
    m2 --- m4((4))
    m3 --- m4
```

Baran's question was: *how many nodes can be destroyed before the survivors can no longer talk to each other?* Losing the hub ends a centralized network. Losing one hub splits a decentralized one. A mesh keeps finding other routes.

This picture is still widely shared, and it is correct **for network connections**. It says nothing about who owns the nodes.

## Why definitions disagree

Different fields took the same words and asked different questions:

| Field | What "decentralized" usually means | What "distributed" usually means |
| --- | --- | --- |
| Network topology (Baran) | Several hubs instead of one | A mesh with no hubs |
| System design | No single party controls the system | Components on several networked machines work together |
| Blockchain | No single party controls or can halt it | Often used loosely, sometimes as a synonym |

Textbooks vary too. Van Steen and Tanenbaum separate the terms by *why* the parts are spread out: in a decentralized system they **have to be** (for example, because separate organizations own them), while in a distributed system they are spread out **as far as is useful** (for example, for speed or reliability).

This guide uses the system design meanings. When another source seems to contradict it, check which question that source is answering. Often both are right.

## Question 1: Placement

> If I drew the running system on a map, how many machines would do the work and hold the data?

- **One place:** a single server, or a tightly coupled group that fails as a unit.
- **Many places:** nodes that communicate over a network and can fail separately.

*Can fail separately* is the important part. It makes a system **distributed** in the technical sense, and it is where the difficulty comes from: one part can be broken while the rest keeps running and does not know it.

## Question 2: Control

> Who could change the rules, block a user, or turn it off, without asking anyone?

- **One authority:** a person, team, or company can do it alone. Control is **centralized**.
- **Many authorities:** nobody can do it alone. Control is **decentralized**.

An **authority** here means whoever has the final say, not a particular machine. A company with 10,000 servers is still one authority.

## A third question: how many versions of the truth?

*This section goes a little deeper. You can skip it on a first read.*

Ethereum co-founder Vitalik Buterin proposed splitting decentralization into three axes: *architectural* (how many computers), *political* (how many controllers), and *logical* (does it look like one object or a swarm?). The first two match placement and control. The third adds something useful:

- **Logically centralized:** everyone sees one agreed **state** (the system's current data). A bank ledger, its record of all balances and payments, is like this. So is Bitcoin, even though nobody controls it.
- **Logically decentralized:** the pieces make sense alone. Cut BitTorrent in half and both halves keep sharing files.

One shared state is expensive when many independent parties must agree on it. That is why Bitcoin needs heavier machinery than BitTorrent.

## Classifying real systems

| System | Placement | Control | One agreed state? |
| --- | --- | --- | --- |
| Web app with one server | One place | One authority | Yes |
| Globally replicated cloud database | Many | One authority | Usually, though some reads may be slightly old |
| DNS | Many | Delegated: each domain owner controls its part, under one shared root | One namespace, with cached copies |
| Email | Many | Many mail providers | No. Each server holds its own mailboxes |
| Git | Many full copies | Depends on the project. Often one agreed main repository | No. Copies differ until merged |
| BitTorrent | Many | Many peers | No |
| Bitcoin | Many | Many miners, nodes, and developers | Yes, after some delay |

DNS and Git show that control is a **spectrum**, not a switch. DNS spreads control widely but depends on one root. Git *permits* fully independent copies, but most teams choose to treat one hosted copy as official.

## What about many authorities in one place?

This corner of the chart is rare but real: a cooperative whose members vote on how one shared server is run. Control is shared, but one power cut stops everything. In practice, independent parties nearly always run their own machines, so **decentralized systems are nearly always distributed too**. The reverse is not true: most distributed systems have a single operator.

## Summary

- *Distributed* answers **where**. *Decentralized* answers **who**.
- The opposite of *distributed* is "in one place". The opposite of *decentralized* is "one authority".
- Say which one you mean. "Distributed across three regions, run by us" is clearer than either word alone.
