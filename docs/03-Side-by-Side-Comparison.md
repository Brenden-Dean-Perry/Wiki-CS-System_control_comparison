[← Centralized vs. Decentralized vs. Distributed](../README.md) | [Previous: The three structures](02-The-Three-Structures.md) | [Next: Other structures →](04-Other-Structures.md)

# Side-by-side comparison

> **In short:** no structure wins on every row. Centralized is simplest, distributed handles more load and more failures, and decentralized removes the single owner. Each gain has a price.

Use this page as a reference. You do not need to read it from top to bottom. In the tables, *distributed* means distributed with a single operator, and *decentralized* means run by many independent parties.

## Overview

| Property | Centralized | Distributed | Decentralized |
| --- | --- | --- | --- |
| **Fault tolerance** (working despite failures) | Low, unless a standby exists | High, if designed and tested | High for the network, varies for each user |
| **Scaling** | Up to one machine's limit | Add machines | Varies. File sharing grows with its users, but most blockchains do not |
| **Consistency** (do all copies agree?) | Simple | A trade-off you choose | Hard. Copies may agree only after a delay |
| **Latency** (delay) | Low nearby, high far away | Low if copies are near users | Often higher and less predictable |
| **Operations** | Simplest | Complex | Spread out. Nobody sees everything |
| **Changing the system** | Fast | Fast, with careful rollout | Slow. Needs agreement |
| **Trust needed** | In the operator | In the operator | In the protocol, and partly in other participants |
| **Censorship resistance** (hard to block people or content) | Low | Low | Higher |
| **Accountability** | Clear | Clear | Often unclear |

## Failure

What matters is the **failure domain**: the set of things that break together. Two servers on one power supply are one failure domain, not two.

**Redundancy** helps because independent failures rarely coincide. If one server is available 99% of the time and either of two can do the job:

$$
1 - (1 - 0.99)^2 = 0.9999
$$

The two are both down only 0.01% of the time, so availability is 99.99%.

The opposite happens when every part is **required**. If a request must pass through five services that are each 99% available:

$$
0.99^5 \approx 0.951
$$

Availability falls to about 95.1%. So splitting a system up can make it *less* reliable. More machines help only when they can stand in for each other.

Both sums assume failures are independent. Shared software bugs, bad configuration, and expired certificates break that assumption, because they reach every copy at once.

Decentralization helps here in one specific way: independent operators are less likely to make the same mistake at the same moment. If they all run identical software in the same cloud provider, that benefit mostly disappears.

## Consistency

**Consistency** here means how closely the copies of data agree, and what a reader may see.

- **Centralized:** one copy, so a read normally sees the latest write.
- **Distributed:** you choose. Waiting for other copies gives fresher answers. Not waiting gives faster ones. During a **network partition** (when some nodes cannot reach others), a system must either refuse some requests or risk giving answers that disagree. This is the **CAP theorem**, covered in [Consistency](../../distributed-systems/docs/05-Consistency.md).
- **Decentralized:** the same limits apply, and participants may also lie. Many systems avoid needing one shared answer. Those that need one use **consensus** protocols, in which nodes vote or compete until all accept the same result. They are costly. See [Agreement without an authority](../../decentralized-systems/docs/05-Agreement-Without-an-Authority.md).

## Performance

| | Main advantage | Main cost |
| --- | --- | --- |
| **Centralized** | Calls inside one machine take nanoseconds to microseconds | Distant users wait for the round trip |
| **Distributed** | Work runs in parallel, close to users | Network calls, roughly 0.5 ms within a data center and tens to hundreds of ms between continents |
| **Decentralized** | Can use participants' own capacity | Extra hops, slower peers, and verification work |

A distributed system is not automatically faster. A job that fits on one machine often runs faster there, since no data crosses a network.

## Security and privacy

| | Strength | Weakness |
| --- | --- | --- |
| **Centralized** | One place to protect, patch, and audit | One break-in can expose everything |
| **Distributed** | Can isolate parts from each other | More machines and connections to protect |
| **Decentralized** | No single store of everyone's data | Unknown participants, slow patching, and data that may be impossible to delete |

*Decentralized* does not mean *private*. Public blockchains show every transaction to everyone.

## Cost and governance

**Governance** is how decisions about the system get made.

- **Centralized** systems are cheapest to build and run at small scale. One owner decides, quickly, and users live with it.
- **Distributed** systems add costs for extra machines, network traffic, and engineers who understand them. Governance does not change.
- **Decentralized** systems divide the running cost among participants. The total is often higher because work is repeated. Every change needs persuasion, and a failed negotiation can split the network (a **fork**).

## Common beliefs, checked

| Belief | Reality |
| --- | --- |
| "Distributed means decentralized" | Most distributed systems have one owner |
| "Centralized means one machine" | It can also mean one *authority* over thousands of machines |
| "Decentralized systems have no single point of failure" | They often keep hidden ones, such as a dominant provider or a single software implementation |
| "More nodes means more reliable" | Only if the nodes can replace each other |
| "Centralized is outdated" | It is often the right choice, and the best place to start |
