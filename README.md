# Centralized vs. Decentralized vs. Distributed

A guide to the three words people use for the shape of a system, what each one really tells you, and how to choose between the designs they describe.

## What this is about

Think about how a group of friends could keep a shared address book:

- **Centralized:** Ana keeps the only copy. Everyone asks Ana.
- **Distributed:** Ana still runs it, but keeps synchronized copies at home, at work, and at her parents' house. Any copy can answer, and losing one is not a disaster.
- **Decentralized:** everyone keeps their own address book and swaps updates. Nobody is in charge, and nobody can shut it down.

Software systems face the same choice. A **node** is any computer (or running program) taking part in the system. The three words describe how the nodes are arranged and who runs them.

## The one idea to remember

The three words are often drawn as points on a single line. They actually answer **two different questions**:

| Question | One answer | The other answer |
| --- | --- | --- |
| **Placement:** where do the work and data live? | In one place | Spread over many nodes: **distributed** |
| **Control:** who has the final say? | One authority: **centralized** | Many independent parties: **decentralized** |

Because the questions are separate, the answers combine. A large cloud database is *distributed* (thousands of machines) under *centralized* control (one company runs them all). Email is *distributed* and *decentralized*.

> **Watch out for the word "centralized".** In everyday use it often means both answers at once: one place *and* one authority, like Ana's single address book. In this guide, **a centralized system** means that everyday case, and **centralized control** means one authority, however many machines it runs.

```mermaid
quadrantChart
    title Placement and control are separate questions
    x-axis One place --> Many places
    y-axis One authority --> Many authorities
    quadrant-1 Decentralized and distributed
    quadrant-2 Shared control, one place
    quadrant-3 Centralized
    quadrant-4 Distributed, centrally controlled
    Single-server app: [0.12, 0.12]
    Global cloud database: [0.85, 0.12]
    Co-op run server: [0.15, 0.68]
    Email: [0.72, 0.72]
    BitTorrent: [0.90, 0.90]
```

The positions are illustrative, not measured.

## The short comparison

| | Centralized | Distributed, one operator | Decentralized |
| --- | --- | --- | --- |
| **In one line** | One place does the work | Many machines act as one system | Many independent parties cooperate |
| **Who controls it** | One authority | One authority | No single authority |
| **If one node dies** | The service may stop | Others take over, if designed for it | Others carry on, though that node's own users may be affected |
| **Hardest problem** | Outgrowing or losing the center | Parts failing separately, and copies that disagree | Trust and coordination between strangers |
| **Example** | A web app with one database | A replicated cloud database | Email, BitTorrent, Bitcoin |

## Why the distinction matters

Suppose a team says, "Our service keeps going down, so let's decentralize it." What they need is **redundancy** (spare copies that can take over), which is a *placement* change. If they adopt a design with no central authority instead, they inherit problems such as identity, trust, and slow upgrades, and gain nothing they asked for.

The reverse mistake also happens. A company replicates its service across five regions and calls it decentralized. One company can still change the rules, read the data, or switch it off. Users who wanted independence did not get it.

## Pages

No background in system design is needed. **Pages 1 and 2 are enough for the main idea.** Page 3 is a reference to dip into, and pages 4 and 5 help when you are describing or designing a system.

1. [Two questions: placement and control](docs/01-Placement-and-Control.md): where the terms came from, why definitions disagree, and how to classify a system
2. [The three structures](docs/02-The-Three-Structures.md): one chat app designed three ways
3. [Side-by-side comparison](docs/03-Side-by-Side-Comparison.md): failure, scaling, consistency, security, cost, and governance
4. [Other structures](docs/04-Other-Structures.md): client-server, peer-to-peer, federated, hierarchical, mesh, hybrid, and more
5. [Choosing a structure](docs/05-Choosing-a-Structure.md): a decision guide, worked examples, and common mistakes

## Related guides

- [Decentralized Systems](../decentralized-systems/README.md): how systems work with nobody in charge
- [Distributed Systems](../distributed-systems/README.md): how many machines behave as one

## Further reading

- Paul Baran, [On Distributed Communications: I. Introduction to Distributed Communications Networks](https://www.rand.org/pubs/research_memoranda/RM3420.html) (1964), the source of the three-network drawing
- Vitalik Buterin, [What Does Decentralization Really Mean?](https://fee.org/articles/what-does-decentralization-really-mean/), on the architectural, political, and logical axes
- Van Steen and Tanenbaum, [Distributed Systems, 4th edition](https://www.distributed-systems.net/), whose first chapter compares distributed and decentralized
