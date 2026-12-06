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

The trade-offs of this strategy manifest in fewer stale reads, but higher write latency while waiting on invalidation acknowledgements reaching the coordinator server along with more control-plane RPC traffic under heavy sharing.
<span hidden>\newpage</span>

# References
