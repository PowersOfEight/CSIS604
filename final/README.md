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

Determining the number of server replications necessary to achieve a particular availability necessitates defining availability mathematically. Typically availability is measured by the percentage of time that the system may respond to requests, under the assumption that no faults exist in the underlying network and power infrastructure. This measurement is logically equivalent to the probability that the system is up and can handle a request at some random time, which is denoted here as $P(A) \in [0,1]$. If $U$ is the event that the system is up then $P(A) = P(U)$. Note that if $D$ is the event that the system is down, then:

$$
  P(A) = P(U) = 1 - P(D)
$$

<span hidden>\noindent</span>Because the goal is to maintain a _minimum availability_, the problem statement can be rewritten as:

$$
\begin{align}
  P(A) &\geq 1 - P(D)
\end{align}
$$

<span hidden>\noindent</span>Let $R$ be the set of server replicas, with $n = \mid R \mid$, and let $D_i$ be the event that replica $r_i \in R$ is down. Because the problem statement assumes that these events are independent, then it can be easily shown that:

$$
\begin{align}
  P(D) &= \prod_{i=1}^{n} P(D_i)
\end{align}
$$

<span hidden>\noindent</span>Since the problem statements assume that all of the replicas have the same $P(D_i) = d$, then $(2)$ can be rewritten as:

$$
\begin{align}
  P(D) &= d^n
\end{align}
$$

<span hidden>\noindent</span>With this equivalence, $(1)$ can be rewritten to solve for $n$:

$$
\begin{align}
  P(A) &\geq 1-  d^n \\
  d^n &\geq 1 - P(A) \\
  n &\geq \log_d{( 1-P(A) )} \\
  n &= \lceil \log_d{(1-P(A))} \rceil
\end{align}
$$

<span hidden>\noindent</span>All that is left to do is plug in the values, with $d = 0.25$, $P(A)=0.99$ to calculate $n$.

$$
\begin{align}
  n &= \lceil \log_{0.25}{(1-0.99)} \rceil \\
    &= \lceil \log_{0.25}{0.01} \rceil \\
  \log_{0.25}{0.01}  &\approx 3.322 \\
  \lceil 3.32\rceil &= 4 \\
  n &= 4
\end{align}
$$

<span hidden>\noindent</span>Thus, for the system to maintain 99\% availability, $4$ replicas are required under this framework.

As for the practical limitations, note that in real-world distributed systems involving replicating a file server, independence of the downtime is unlikely. Due to the fact that all of these replicas are homogeneous, a bug affecting one replica will likely affect all of them. Note also that the above model assumes that no issues arise out of the power or networking infrastructure, all of which is necessary to consider when designing such a system. If the system is geographically dispersed, then a request from a region close to that server might experience a period of unavailability or at the very least high latency and performance degradation. On the other hand, if the system is not geographically dispersed, a power failure or network failure could bring the entire system down at once. These trade-offs are to be considered carefully when designing a robust and reliable distributed system.
<span hidden>\newpage</span>

# References
