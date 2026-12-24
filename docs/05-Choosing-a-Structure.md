[← Centralized vs. Decentralized vs. Distributed](../README.md) | [Previous: Other structures](04-Other-Structures.md)

# Choosing a structure

> **In short:** start with the simplest design that meets a requirement you can state. Go distributed when one machine is not enough. Go decentralized only when no single party may be in charge.

The structure should follow from a requirement you can state. This page gives a decision path, worked examples, and the mistakes to avoid.

## Decision guide

Settle control first. It depends on who must trust whom, and it is much harder to change later than the number of machines.

```mermaid
flowchart TD
    A{Must it work without any one party in charge?}
    A -->|No| B{Is one machine plus a standby enough?}
    B -->|Yes| C[Centralized]
    B -->|No| D[Distributed, one operator]
    A -->|Yes| E{Must everyone agree on one shared record?}
    E -->|No| F{Will people use servers, or only their own devices?}
    F -->|Servers| G[Federated]
    F -->|Own devices| H[Peer-to-peer]
    E -->|Yes| I{Are the members known?}
    I -->|Yes| J[Voting among members]
    I -->|No, anyone can join| K[Public blockchain]
```

"Enough" means enough for the load, the uptime, and the delay that users will accept. A **standby** is a second machine kept ready to take over.

## Questions to ask

**About control**

1. Do the participants already trust one party? If so, let that party run it.
2. Would users be harmed if the operator closed, changed the rules, or was forced to block them?
3. Who fixes it at 3 a.m., and who is legally responsible for the data?

**About placement**

1. What is the peak load, in requests per second and in gigabytes? Compare it with what one server can do, which is often more than expected.
2. How long can it be down, and how much recent data can be lost?
3. Where are the users, and how much delay will they accept?

## Worked examples

| System | Choice | Reason |
| --- | --- | --- |
| Internal tool for 200 staff | Centralized, with backups | Small load, one trusted owner, short outages are acceptable |
| Online shop with global customers | Distributed, one operator | Needs uptime and low latency. Customers already trust the shop |
| Messaging between government agencies | Federated | Each agency must control its own data but still reach the others |
| Sending a large public file to millions | Peer-to-peer, or a content delivery network | P2P if nobody should pay for all the bandwidth. A content delivery network if one party will pay for predictable speed |
| Money with no issuing bank | Blockchain-style | Strangers need one shared ledger and accept no operator |
| Shared records for five hospitals | Usually one jointly governed service, or a federation | The members are known and have contracts, so a blockchain rarely adds anything |

## Evolving one step at a time

Most systems should start simple and change when a measured limit is reached. A common path:

| Step | Problem it solves | New problem it brings |
| --- | --- | --- |
| 1. One server | You have a working product | Everything stops if it fails |
| 2. Database on its own machine | App and database compete for resources | A network call between them |
| 3. Standby database, plus backups | Losing the database loses everything | Switching over safely |
| 4. Several app servers | One app server is not enough | Sharing traffic, and keeping login sessions |
| 5. **Read replicas** (extra copies that only answer reads) and a **cache** (fast storage for frequent answers) | Too many reads | Answers can be slightly old |
| 6. Data split across machines, or several regions | Too much data or too many writes, or distant users | Most of the [Distributed Systems](../../distributed-systems/README.md) guide |

If you do not have the problem in the middle column yet, you pay the cost in the last column for nothing.

Moving from one operator to many is not a further step along this path. It changes ownership, identity, and rules, so it is close to a new product.

## Common mistakes

- **Decentralizing to get uptime.** Redundancy under one operator is simpler and usually more reliable.
- **Calling a multi-region service decentralized.** Users will expect independence they do not have.
- **Distributing too early.** A team of three with 50 requests per second gains failure modes, not capacity.
- **Building a distributed monolith.** Services that must all be deployed together, and all be running for anything to work, have the costs of distribution and none of the independence.
- **Ignoring the hidden center.** A "decentralized" app may still rely on one login provider, one cloud, or one website. Ask: *what single thing, if it vanished, would stop everything?*

## Checklist

- [ ] We can name the requirement that rules out the simpler option.
- [ ] We have said separately who controls the system and where it runs.
- [ ] We know every single point of failure, and have accepted or removed each one.
- [ ] We know what users see when the network splits.
- [ ] We know how the system will be upgraded, and by whom.
