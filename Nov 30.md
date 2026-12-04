
# Theorem 7.14

Fix an equivalence relation $R$ on a set $S$. Consider the following.

1. If $x \in [y]$, then $[x] = [y]$.

*Proof.* Assume $x \in [y]$. Since $x$ is in the equivalence class of $y$, we know $yRx$. Then, because $R$ is an equivalence relation, we also know $xRy$. We then show $[x] \subseteq [y]$, so let $a \in [x]$ be arbitrary. Definition $7.11$ tells us $xRz$. Then, transitivity using $yRx$ and $xRz$ implies $yRz$. So, $z \in [y]$. Since $z$ was arbitrary, we conclude $[x] \subseteq [y]$. We can show $[x] \supseteq [y]$ with the same method as $[x] \subseteq [y]$ for an arbitrary $z \in [y]$. Therefore, set equality implies $[x] = [y]$. $\blacksquare$

2. If $x \not\in [y]$ then $[x] \cap [y] = \emptyset$.

*Proof.* We use proof by contradiction, so assume $x \not\in [y]$ and $[x] \cap [y] \not= \emptyset$. Then there exists some element $z \in [x] \cap [y]$. The definition of set intersection then implies $z \in [x]$ and $z \in [y]$. Now definition $7.11$ tells us $xRz$ and $yRz$. Since $R$ is an equivalence relation, symmetry using $yRz$ implies $zRy$. Then transitivity using $xRz$ and $zRy$ implies $xRy$. So $x \in [y]$, which is a contradiction. Therefore, if $x \not\in [y]$ then $[x] \cap [y] = \emptyset$. $\blacksquare$

3. $\bigcup\limits_{x \in S} [x] = S.$

*Proof.* Let $A = \bigcup\limits_{x \in S} [x]$.

$(A \subseteq S).$ Let $i \in A$ be arbitrary. Then, we know $i \in [j]$ for some $j \in S$. Hence, $jRi$. Now, definition $7.1$ implies $R$ describes two elements of $S$. Thus, $i \in S$. Since $i$ is arbitrary, we conclude $A \subseteq S$.

$(A \supseteq S).$ Let $i \in S$ be arbitrary. Consider $[i]$. By reflexivity, we know $iRi$. Thus, $i \in [i]$. Therefore, $i \in A$. Since $i$ is arbitrary, we conclude $A \supseteq S$.

Since $(A \subseteq S)$ and $(A \supseteq S)$, we conclude that $A = S$. $\blacksquare$



# Theorem 7.15

Suppose ~ is an equivalence relation on a set $A$ and let $a, b \in A$. The following are equivalent (TFAE):

$$
[a] = [b] \\
a \sim b \\
[a] \cap [b] \not= \emptyset \\
a \in [b]. \\
$$

*Proof.* We first show that $a \in [b]$ implies the following. Assume $a \in [b]$.

$([a] = [b])$. We know this is true because of Theorem $7.14$. 

$(a \sim b)$. Theorem $7.11$ tells us $b \sim a$. Symmetry then implies $a \sim b$. 

$([a] \cap [b] \not= \emptyset)$. We know $a \sim b$. So $a \in [a], [b]$. The definition of set intersection then implies that $[a] \cap [b]$ contains $a$. Since the $[a] \cap [b]$ contains an element, the definition of the empty set tells us $[a] \cap [b] \not= \emptyset$. 

Thus, $a \in [b] \implies ([a] = [b], a \sim b, [a] \cap [b] \not= \emptyset)$. 

We then know that $a \sim b \implies a \in [b]$ because of definition $7.11$.

Therefore, $a \sim b \iff a \in [b]$ and $[a] = [b] \implies ([a] \cap [b] \not= \emptyset, a \sim b)$. $\blacksquare$



# Theorem 7.17

Let $R$ be an equivalence relation on a set $S$. Then $\set{[x] : x \in S}$ is a partition of $S$. 

*Proof.* Let $\Omega = \set{[x] : x \in S}$. We use proof by contradiction to show the conditions in Definition $7.16$.

Assume that $i \in \Omega$ where $i = \emptyset$. We know $i = [x]$ for some $x \in S$. Since $R$ is an equivalence relation on $S$, we know $xRx$. So $x \in [x]$, which is a contradiction. So, assuming the empty set is an element of $\Omega$ leads to a contradiction. Therefore, $\emptyset \not\in \Omega$. 

Assume that there exists a unique $T_1, T_2 \in \Omega$ such that $T_1 \cap T_2 \not= \emptyset$. Then, we know $T_1 = [x]$ and $T_2 = [y]$ for some $x, y \in S$. For the intersection to not be empty, there then must exist some element $i \in [x], [y]$. Then we know $xRi$ and $yRi$. Then, by transitivity, we know $iRx$ and $iRy$. Thus, Theorem $7.14$ implies $[x] = [i]$ and $[y] = [i]$, which contradicts our original assumption. Therefore, $T_1, T_2 \in \Omega$ such that $T_1 \cap T_2 = \emptyset$.

Assume that there exists an $x \in S$ such that for all $T \in \Omega$, then $x \not\in T$. Since $x \in S$, we know that $[x] \in \Omega$. Since $R$ is reflexive on $S$, we know $x \in [x]$. Thus, there exists a $T$ that contains $x$, which is a contradiction. Therefore, for all $x \in S$, there exists a $T \in \Omega$ with $x \in T$.

Now, Definition $7.16$ implies $\set{[x] : x \in S}$ is a partition of $S$. $\blacksquare$
 


# Theorem 7.18

Let $\Omega$ be a partition of a set $S$. Define a relation $R$ on $S$ by $sRt$ iff $s, t$ lie in the same set $T \in \Omega$. Then $R$ is an equivalence relation. 

*Proof.* Assume $\Omega$ is a partition of a set $S$. Let $s, t, r$ be arbitrary elements in $S$. Then consider the following. 

*(Reflexive).* Consider $s$. We know $s$ is in the same set in $\Omega$ as itself, so $sRs$. Thus, since $s$ is arbitrary, for all $s \in S$, then $sRs$. Thus, the definition of a reflexive relation tells us $R$ is reflexive. 

*(Symmetric).* Assume $sRt$. Then $t$ is in the same set in $\Omega$ as $s$. So, $tRs$. Thus, since $s, t$ are arbitrary, for all $s, t$, then $sRt \implies tRs$. Thus, the definition of a symmetric relation tells us $R$ is symmetric.

*(Transitive).* Assume $sRt$ and $tRr$. Then, we know $s, t \in T$ for some $T \in \Omega$. Since $t \in T$, then $r \in T$. So, $s, r \in T$. Hence, $sRr$. Thus, since $s,t,r$ are arbitrary, for all $s,t,r$, then $sRt$ and $tRr \implies sRr$. So, the definition of a transitive relation tells us $R$ is transitive. 

Therefore, $R$ is reflexive, symmetric, and transitive. So, by the definition of an equivalence relation, $R$ is an equivalence relation. $\blacksquare$



# Proposition 7.19

Fix an integer $a > 0$ and consider the equivalence relation on $\mathbb{Z}$ of congruence modulo $a$. For any $x, y \in \mathbb{Z}$ and any $w \in [x], u \in [y]$ we have $w + u \in [x + y]$ and $w \cdot u \in [xy]$.

*Proof.* Let $x, y \in \mathbb{Z}$ be arbitrary. Then for $w \in [x]$ and $u \in [y]$, let $w, u$ be arbitrary. Hence, $xRw$ and $yRu$. Definition $7.9$ tells us $a|x - w$ and $a|y-u$. Then consider the following.

$(w + u \in [x + y]).$ Since $a$ divides $x - w$ and $y - u$, Theorem $2.18$ implies $a$ divides $x - w + y - u = (x+y) - (w+u)$. Hence, the definition of congruence modulo implies $x+y \equiv w+u$ (mod $a$). Thus, $(w + u \in [x + y])$. Since $w, u$ were arbitrary, for all $w \in [x], u \in [y]$, then, $(w + u \in [x + y])$.

$(w \cdot u \in [xy]).$ Since $a|y - u$, Theorem $2.15$ implies $a$ divides $x(y - u) = xy - xu$. Then, Since $a|x - w$, we know $a$ divides $u(x - w) = ux - uw$. Then, $a|(xy - xu + ux - uw)$. So $a|(xy - uw)$. Hence, $xy \equiv wu$ (mod $a$). Thus, $(wu \in [xy])$. Since $w, u$ were arbitrary, for all $w \in [x], u \in [y]$, then, $(wu \in [xy])$.

Therefore, for all $w \in [x], u \in [y]$ we have $w + u \in [x + y]$ and $w \cdot u \in [xy]$. $\blacksquare$
