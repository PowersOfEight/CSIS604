---
title: "Final Exam"
subtitle: "CSIS 604 - Distributed Systems"
author: "Dan Johnson"
documentClass: article
geometry: margin=1in
linestretch: 2
indent: true
header-includes:
  - \usepackage{setspace}
  - \usepackage{etoolbox}
  - \usepackage{indentfirst}
  - \AtBeginEnvironment{quote}{\singlespacing}
bibliography: references.bib
csl: https://raw.githubusercontent.com/citation-style-language/styles/master/chicago-notes-bibliography.csl
---

<!--toc:start-->

- [Final](#final)
  - [1. Fault Tolerance and Replication](#1-fault-tolerance-and-replication)
    - [Prompt](#prompt)
    - [Answer](#answer)
  - [2. Consistency Models and Synchronization](#2-consistency-models-and-synchronization)
    - [Prompt](#prompt-1)
    - [Answer](#answer-1)
  - [3. Distributed File Systems](#3-distributed-file-systems)
    - [Prompt](#prompt-2)
    - [Answer](#answer-2)
  - [4. Concurrency Control and Distributed Transactions](#4-concurrency-control-and-distributed-transactions)
    - [Prompt](#prompt-3)
    - [Answer](#answer-3)
  - [5. Leader Election and Consensus Algorithms](#5-leader-election-and-consensus-algorithms)
    - [Prompt](#prompt-4)
    - [Answer](#answer-4)

<!--toc:end-->

# Final

## 1. Fault Tolerance and Replication

### Prompt

> - An experimental file server is available 75% of the time and down 25% due to bugs.
> - Question: How many times does this file server have to be replicated to achieve an availability of at least 99%? Assume a worst-case scenario where all servers must be down simultaneously for the service to be unavailable, and that the failures are independent. Justify your mathematical approach and discuss the practical limitations of this simple model in a real-world distributed system.

### Answer

Availability is the probability that the system is up and able to serve requests at a random time, denoted $P(A) = P(U) = 1 - P(D)$, where $U$ is the event that the system is up and $D$ is the event that all replicas are down simultaneously. To maintain a minimum availability threshold $A_{\min} = 0.99$:

$$
P(A) = 1 - P(D) \ge A_{\min}
$$

<span hidden>\noindent</span>Let $R$ be the set of $n = |R|$ identical server replicas, and let $D_i$ be the event that replica $r_i \in R$ is down. Under independent failures with per-replica downtime probability $d = P(D_i)$:

$$
P(D) = \prod_{i=1}^{n} P(D_i) = d^n
$$

<span hidden>\noindent</span>Substituting $P(D) = d^n$ into the availability requirement gives:

$$
\begin{align}
  1 - d^n &\ge A_{\min} \\
  d^n &\le 1 - A_{\min}
\end{align}
$$

<span hidden>\noindent</span>Since $0 < d < 1$ ($d = 0.25$), taking $\log_d$ of both sides reverses the inequality:

$$
n \ge \log_d(1 - A_{\min}) \implies n = \left\lceil \log_d(1 - A_{\min}) \right\rceil
$$

<span hidden>\noindent</span>Evaluating for $d = 0.25$ and $A_{\min} = 0.99$:

$$
\begin{align}
  n &= \left\lceil \log_{0.25}(1 - 0.99) \right\rceil \\
    &= \left\lceil \log_{0.25}(0.01) \right\rceil \\
    &\approx \lceil 3.322 \rceil = 4
\end{align}
$$

<span hidden>\noindent</span>Thus, $n = 4$ total replicas are required under this model ($1 - 0.25^4 \approx 99.61\%$, whereas $n = 3$ only reaches $98.44\%$).

In practice, this model's assumptions break down in several ways. Independent downtime is unlikely across identical replicas: deterministic software bugs, shared configuration pushes, or cascading load when surviving replicas absorb extra traffic can cause correlated or simultaneous failures. The model also omits power and network faults, state synchronization/consistency overhead (stale reads, split-brain risk, or quorum constraints on a mutable file server), and geographic trade-offs—geographically dispersed replicas reduce correlated site outages at the cost of higher latency or regional degradation, while co-located replicas share fate against local power or network failures.

## 2. Consistency Models and Synchronization

### Prompt

> - **Question**: Compare and contrast sequential consistency and causal consistency in the context of a distributed shared data store. Explain a specific scenario (e.g., a simple social media feed) where a system providing only causal consistency might exhibit behavior that violates a user's intuitive understanding of "correctness," but which is still technically allowed by the model. Discuss why one might choose the weaker causal consistency over the stronger sequential consistency, considering performance trade-offs.

### Answer

In a distributed shared data store, **sequential consistency** requires that all observers see the exact same sequence of operations, and that operations issued by any single client appear in that global sequence in the order that client issued them. **Causal consistency** is weaker: it requires all observers to agree on the relative order of **causally related** operations, while permitting **concurrent** (causally unrelated) operations to be observed in different orders by different nodes or clients.

This distinction maps cleanly onto how **Lamport clocks** and **vector clocks** handle ordering. **Lamport clocks** assign a single scalar timestamp to each event so that if event $a$ happens before event $b$ ($a \to b$), then $L(a) < L(b)$. While tie-breaking can turn Lamport timestamps into a total order, $L(a) < L(b)$ does not imply a causal dependency between $a$ and $b$, nor do Lamport clocks alone guarantee sequential consistency without coordination or consensus to agree on execution order. By contrast, **vector clocks** maintain a vector of logical counters across nodes, capturing causal history so a system can tell whether one operation causally precedes another or whether two operations are concurrent—enabling causal consistency without forcing a global total order on concurrent writes.

Consider a simple social media feed with causal consistency where Bob creates a post $P$, Alice reads $P$ and posts a reply $R$ (so $P$ causally precedes $R$), and Bob concurrently deletes $P$ (operation $D$, without having seen $R$, so $R$ and $D$ are concurrent). Because $R$ and $D$ are concurrent rather than causally ordered, different observers or replicas can see events in ways that violate a user's intuitive sense of "correctness" yet remain valid under causal consistency: a user might see Alice's reply $R$ while the parent post $P$ is missing or already deleted (an "orphan" reply), or see post and reply states settle differently across replicas until eventual convergence. (If Bob _had_ observed $R$ before issuing $D$, then $P \to R \to D$ would form a causal chain that observers seeing $D$ would have to respect.)

Choosing causal consistency over sequential consistency trades strict global ordering for lower latency, higher availability during network partitions, and reduced coordination overhead. For a banking ledger—where concurrent debits, credits, or balance-dependent interest calculations must appear in a single agreed sequence to prevent double-spending or conflicting balances—stronger ordering is worth the higher latency and synchronization cost. For a social media feed, brief anomalies around concurrent operations (such as a reply appearing alongside a deleted or delayed post) are typically acceptable in exchange for fast local responsiveness, partition tolerance, and simpler scaling.

## 3. Distributed File Systems

### Prompt

> - **Question**: Design a strategy to handle file caching in a large-scale, highly available distributed file system, similar in concept to systems like the Google File System (GFS) or AFS.
> - Describe the client-side caching mechanism and specifically address the cache coherence problem.
> - Detail a specific invalidation protocol or update protocol you would use to ensure clients do not operate on stale data.
> - Discuss the trade-offs between consistency and performance in your proposed solution.

### Answer

For a large-scale distributed file system, clients cache versioned file blocks locally with a short time-bounded lease and callback registration. Callbacks and versioning are handled by a regional coordination server responsible for validating and versioning updates. For read-intensive or append-heavy workloads (similar to GFS-style large chunks), immutable blocks cache cleanly, whereas leases (delegations) dictate whether a client can read locally or hold write authority.

To maintain coherence against stale data, the system employs a lease-plus-push-invalidation strategy with lease expiration as a fallback. When a client caches a block, the coordination server registers the client as a subscriber in a per-block sharers set and grants a lease. When a writer wants to modify a block, it sends a request to the coordinator, which increments the block's version and publishes an **asynchronous invalidation RPC (callback)** to all clients in the sharers set. Each sharer invalidates its cached copy and responds with an ACK. If a client is partitioned or slow to acknowledge, the coordinator blocks completion until the client's lease expires (and fences stale version numbers on subsequent requests), preventing a partitioned client from treating expired cached data as authoritative.

This design trades immediate consistency and low write latency for fewer stale reads, incurring higher write latency when waiting on invalidation acknowledgments and higher control-plane RPC traffic under heavy sharing or frequent writes. Lease duration introduces an additional trade-off: shorter leases expire quickly so partitioned or slow clients are fenced sooner, yet they increase lease-renewal overhead, whereas longer leases reduce renewal traffic at the cost of longer recovery/stall windows during partitions. Making the lease duration dynamically tunable by operators adds moderate configuration complexity, though the read-latency and scalability gains from client-side caching generally outweigh the overhead for suitable workloads.

## 4. Concurrency Control and Distributed Transactions

### Prompt

> - **Question**: Explain the two-phase commit (2PC) protocol used for ensuring atomicity in distributed transactions.
> - Identify and explain the major vulnerability or "single point of failure" inherent in the basic 2PC protocol.
> - Propose an extension or alternative (e.g., using a three-phase commit or a compensation-based approach) that mitigates this vulnerability, and discuss any new trade-offs introduced by your solution.

### Answer

The two-phase commit (2PC) protocol addresses the **distributed commit** problem, where a transaction must be committed by every participating process or aborted by all of them to preserve atomicity. The protocol uses a coordinator $C$ that brokers a decision across participant processes $P_i$, modeled as state machines that reach a final decision across two phases. Participants and the coordinator durably record state transitions to stable storage (such as a write-ahead log) before sending messages so they can recover after a crash. In Phase 1, $C$ multicasts a $\text{VOTE-REQUEST}$ and transitions $\text{INIT} \to \text{WAIT}$. Each participant $P_i$ either votes $\text{VOTE-ABORT}$ and transitions $\text{INIT} \to \text{ABORT}$, or votes $\text{VOTE-COMMIT}$ and enters $\text{INIT} \to \text{READY}$ (a blocking state, as it has promised to commit or abort according to the coordinator's decision). In Phase 2, if $C$ receives unanimous $\text{VOTE-COMMIT}$ responses, it transitions $\text{WAIT} \to \text{COMMIT}$ and multicasts $\text{GLOBAL-COMMIT}$; otherwise, it transitions $\text{WAIT} \to \text{ABORT}$ and multicasts $\text{GLOBAL-ABORT}$. Each $P_i$ then transitions to $\text{COMMIT}$ or $\text{ABORT}$ upon receiving the global directive and returns an acknowledgment.

Because 2PC relies on a centralized coordinator to collect votes and disseminate the final outcome, $C$ acts as a **single point of failure** for liveness/progress—most acutely when participants are in the $\text{READY}$ state. If $C$ crashes or is partitioned after participants enter $\text{READY}$ (having voted $\text{VOTE-COMMIT}$) but before $\text{GLOBAL-COMMIT}$ or $\text{GLOBAL-ABORT}$ is delivered, those participants cannot unilaterally abort (another participant may already be committing) and cannot unilaterally commit (another participant may have voted $\text{VOTE-ABORT}$ or failed). Even if participants poll one another, none of them know whether $C$ reached a decision or what an unreachable node did, forcing them to block and hold locks until $C$ recovers.

One way to mitigate this single point of failure is to back the coordinator's state and leadership with a consensus protocol such as Raft, where coordinator log entries are replicated across a group and a new leader can be elected if the active coordinator fails or partitions. While this removes single-coordinator blocking when a majority quorum remains available, it introduces trade-offs: higher write latency and extra message round-trips because coordinator decisions require quorum replication, increased protocol and operational complexity, and potential unavailability on a minority side of a network partition (or conflict/recovery complexity if non-quorum/split-brain behavior is permitted).

## 5. Leader Election and Consensus Algorithms

### Prompt

> - **Question**: In a distributed system with no central authority, the components must agree on a leader or a common value (consensus).
> - Describe how the Paxos algorithm (or another relevant consensus algorithm like Raft) ensures progress and consistency even if some nodes fail or messages are lost.
> - Focus your explanation on the roles of the different processes (proposers, acceptors, learners) and the message exchange during a successful leader election.
> - Explain what happens if the proposed leader fails immediately after being elected but before fully coordinating with all other nodes.

### Answer

Due to its understandability and clear decomposition of consensus, the Raft algorithm has achieved widespread adoption. Under Raft, clusters of peer nodes divide time into monotonically increasing terms and elect at most one leader per term via a **majority quorum** ($\lfloor \frac{n}{2} \rfloor + 1$ votes). Because each node votes at most once per term and any two majorities overlap in at least one node, two leaders cannot be elected in the same term; if votes split without a majority, a new election follows. Raft ensures consistency through **log replication**: clients send writes to the leader, which appends entries to its log and replicates them via the $\text{AppendEntries}$ RPC. An entry is committed once replicated across a majority, and Raft's **Election Restriction** guarantees that a candidate can win only if its log is at least as up-to-date as that of every voter in its electing majority (comparing last log term, then last log index)—ensuring committed entries are never lost. Randomized election timeouts prevent perpetual split votes, periodic heartbeats maintain authority, and dropped RPCs are retried idempotently until acknowledged, allowing Raft to make progress whenever a majority of nodes remain reachable.

Raft's processes assume one of three roles: (1) **follower**, (2) **candidate**, and (3) **leader** (conceptually paralleling Paxos's proposers, acceptors, and learners, while separating leader election from log replication). The **follower** is the default, passive role assumed by peers. Followers reset their **election timers** each time they receive a valid heartbeat ($\text{AppendEntries}$) from a current leader. If a follower's randomized election timer expires without a heartbeat, it transitions to **candidate**, increments its term counter, votes for itself, resets its timer, and multicasts $\text{RequestVote}$ RPCs to all peers. Each peer votes at most once per term (on a first-come, first-served basis) when the candidate's term is at least its own and the candidate's log is at least as up-to-date as its own. Once a candidate collects votes from a majority, it transitions to **leader** and immediately broadcasts heartbeats to establish authority and suppress competing elections for the term.

To see Raft's robustness in action, suppose a newly elected leader crashes immediately after winning a majority vote and before sending heartbeats to all followers. Followers that never received heartbeats (or whose heartbeat timers later expire) detect the silence when their randomized election timers fire, transitioning to **candidate** and starting a new election in a higher term. Any surviving followers that _did_ receive a heartbeat—or that had already updated their term—adopt the higher term upon receiving the new $\text{RequestVote}$ RPCs (stepping down to follower if needed) and participate in voting. Because no new entries were committed by the crashed leader—and any uncommitted entries it may have written locally before crashing are overwritten by the new leader's log—consistency is preserved and a new leader is elected as soon as a majority is reachable.
