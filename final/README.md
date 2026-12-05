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
<span hidden>\newpage</span>

# References
