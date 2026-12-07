Real numbers $p/q$ and $a/b$ are equal if and only if, $pb=aq$.

*Proof.* By the definition of real numbers, let $p,q,a,b \in \mathbb{R}$ and $q,b \not= 0$.

$(\implies)$ Assume $p/q$ and $a/b$ are equal. So $p/q = a/b$. Then, multiplying this equation by $qb$ results in $pb = aq$.

$(\impliedby)$ Assume $pb=aq$. Then, dividing this equation by $qb$ results in $p/q = a/b$. Thus, $p/q$ and $a/b$ are equal.

Thus, $pq = a/b \iff pb = aq$. $\blacksquare$

<div style="page-break-after: always;"></div>

The relation $\sim$ is an equivalence relation on the set $\set{(p,q) : p \in \mathbb{Z}, q \in (\mathbb{Z} \setminus \set{0})}$.

*Proof.*

Let $S = \set{(p,q) : p \in \mathbb{Z}, q \in (\mathbb{Z} \setminus \set{0})}$. Define the pairs of integers $(a, b), (c, d), (e, f)$ to be arbitrary elements of $S$. Then, consider the following parts of our definition of an equivalence relation. 

*(Reflexive).* Consider $(a, b)$. We know $a/b = a/b$, so $(a,b) \sim (a,b)$. Then, since $(a, b)$ is arbitrary, for all $(a, b) \in S$, then $(a, b) \sim (a, b)$. Thus, the definition of a reflexive relation tells us $\sim$ is reflexive. 

*(Symmetric).* Assume $(a, b) \sim (c, d)$. We know if $a/b = c/d$, then $c/d = a/b$. So, $(c,d) \sim (a,b)$  Thus, since $(a,b), (c,d)$ are arbitrary, for all $(a,b), (c,d)$, then $(a, b) \sim (c, d) \implies (c,d) \sim (a,b)$. Thus, the definition of a symmetric relation tells us $\sim$ is symmetric.

*(Transitive).* Assume $(a, b) \sim (c, d)$ and $(c, d) \sim (e, f)$. We know if $a/b = c/d$ and $c/d = e/f$, then $a/b = e/f$. So, $a/b \sim e/f$. Thus, since $(a,b), (c,d), (e,f)$ are arbitrary, for all $(a,b), (c,d), (e,f)$, then $(a, b) \sim (c, d)$ and $(c, d) \sim (e, f) \implies (a,b) \sim (e,f)$. Thus, the definition of a transitive relation tells us $\sim$ is transitive. 

Thus, $\sim$ is reflexive, symmetric, and transitive. So, by the definition of an equivalence relation, $\sim$ is an equivalence relation on $S$. $\blacksquare$

