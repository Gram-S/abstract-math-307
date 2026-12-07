Grant Smith, Lexi Gladeau

# Exercises 7.20

Example of $2 + 11$ mod $n = 12$ and $7 + 30$ mod $n = 31$. The reasoning is because there is no number bigger than $12$ or $31$ in their respective universes.

<div style="page-break-after: always;"></div>



# Exercises 7.21

1. Real numbers $p/q$ and $a/b$ are equal if and only if, $pb=aq$.

*Proof.* By the definition of real numbers, let $p,q,a,b \in \mathbb{R}$ and $q,b \not= 0$.

$(\implies)$ Assume $p/q$ and $a/b$ are equal. So $p/q = a/b$. Then, multiplying this equation by $qb$ results in $pb = aq$.

$(\impliedby)$ Assume $pb=aq$. Then, dividing this equation by $qb$ results in $p/q = a/b$. Thus, $p/q$ and $a/b$ are equal.

Thus, $pq = a/b \iff pb = aq$. $\blacksquare$

2. The relation $\sim$ is an equivalence relation on the set $\set{(p,q) : p \in \mathbb{Z}, q \in (\mathbb{Z} \setminus \set{0})}$.

*Proof.*

Let $S = \set{(p,q) : p \in \mathbb{Z}, q \in (\mathbb{Z} \setminus \set{0})}$. Define the pairs of integers $(a, b), (c, d), (e, f)$ to be arbitrary elements of $S$. Then, consider the following parts of our definition of an equivalence relation. 

*(Reflexive).* Consider $(a, b)$. We know $a/b = a/b$, so $(a,b) \sim (a,b)$. Then, since $(a, b)$ is arbitrary, for all $(a, b) \in S$, then $(a, b) \sim (a, b)$. Thus, the definition of a reflexive relation tells us $\sim$ is reflexive. 

*(Symmetric).* Assume $(a, b) \sim (c, d)$. We know if $a/b = c/d$, then $c/d = a/b$. So, $(c,d) \sim (a,b)$  Thus, since $(a,b), (c,d)$ are arbitrary, for all $(a,b), (c,d)$, then $(a, b) \sim (c, d) \implies (c,d) \sim (a,b)$. Thus, the definition of a symmetric relation tells us $\sim$ is symmetric.

*(Transitive).* Assume $(a, b) \sim (c, d)$ and $(c, d) \sim (e, f)$. We know if $a/b = c/d$ and $c/d = e/f$, then $a/b = e/f$. So, $a/b \sim e/f$. Thus, since $(a,b), (c,d), (e,f)$ are arbitrary, for all $(a,b), (c,d), (e,f)$, then $(a, b) \sim (c, d)$ and $(c, d) \sim (e, f) \implies (a,b) \sim (e,f)$. Thus, the definition of a transitive relation tells us $\sim$ is transitive. 

Thus, $\sim$ is reflexive, symmetric, and transitive. So, by the definition of an equivalence relation, $\sim$ is an equivalence relation on $S$. $\blacksquare$

3. If $p/q = a/b$ and $r/s = c/d$ then $p/q + r/s = a/b + c/d$ and $pr/qs = ac/bd$.

*Proof.* Assume $p/q = a/b$ and $r/s = c/d$. Then, multiplying each side by $r/s$ results in $pr/qs = a/b \cdot r/s$. Using $r/s = c/d$, then $pr/qs = ac/bd$. Thus, $p/q = a/b$ and $r/s = c/d \implies pr/qs = ac/bd$. We then can show $p/q + r/s = a/b + c/d$ by adding $r/s$ to each side instead. Therefore, $p/q = a/b$ and $r/s = c/d \implies pr/qs = ac/bd$ and $p/q + r/s = a/b + c/d$. $\blacksquare$

<div style="page-break-after: always;"></div>



# Exercises 7.22

1. Prove that $R$ is an equivalence relation on $S$. 

Define $x, y, z$ to be arbitrary elements of $S$. 

*(Reflexive).* Consider $x$. We know $x$ has the same number of elements as $x$, so $xRx$. Now, since $x$ is arbitrary, for all $x$, then $xRx$. Thus, the definition of a reflexive relation tells us $R$ is reflexive. 

*(Symmetric).* Let $xRy$. Then $x$ has the same number of elements as $y$. So, $y$ has the same number of elements as $x$. Hence, $yRx$. Thus, since $x, y$ are arbitrary, for all $x,y$, then $xRy \implies yRx$. Thus, the definition of a symmetric relation tells us $R$ is symmetric.

*(Transitive).* Let $xRy$ and $yRz$. We know $x$ contains the same number of elements as $y$. We know $y$ contains the same number of elements as $z$. So, $x$ contains the same number of elements as $z$. Hence, $xRz$. Now, since $x,y,z$ are arbitrary, for all $x, y, z$, then $xRy$ and $yRz \implies xRz$. Thus, the definition of a transitive relation tells us $R$ is transitive. 

Therefore, $R$ is reflexive, symmetric, and transitive. So, by the definition of an equivalence relation, $R$ is an equivalence relation on $S$. $\blacksquare$

2. If $aRb$ and $cRd$, then $(a \cup c)R(b \cup d)$.

Consider $T = \set{1,2,3}$. Then let $a, b = \set{1}$, $c = \set{1,2}$, $b = \set{2,3}$. Now, $a \cup c$ contains $2$ elements, but $b \cup d$ contains $3$ elements. Thus, $(a \cup c)\not R(b \cup d)$. Thus, the set union operation is not well defined on all $\mathcal{P}(T)$. $\blacksquare$ 

3. If $aRb$ and $cRd$, then $(a \cap c)R(b \cap d)$.

Consider $T = \set{0, 1}$. Then let $a, b, c = \set{1}$ and $d = \set{0}$. Now, $a \cap c$ contains $1$ element and $b \cap d$ contains no elements. Thus, $(a \cap c)\not R(b \cap d)$. Thus, the set intersection operation is not well defined on all $\mathcal{P}(T)$. $\blacksquare$

4. If $aRb$ and $cRd$, then $(a \Delta c)R(b \Delta d)$.

Consider $T = \set{0, 1}$. Then let $a, b, c = \set{1}$ and $d = \set{0}$. Now, $a \Delta c$ contains no elements and $b \Delta d$ contains $2$ elements. Thus, $(a \Delta c)\not R(b \Delta d)$. Thus, the symmetric difference operation is not well defined on all $\mathcal{P}(T)$. $\blacksquare$
