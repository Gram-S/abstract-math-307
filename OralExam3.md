1. Let $P, Q, R$ be statements. Must the following pairs of statements be equivalent? Please prove your answers.

- $(P \lor Q) \Rightarrow R$ and $(P \Rightarrow R) \land (Q \Rightarrow R)$

- $(P \land Q) \lor \lnot R$ and $(P \land Q) \lor (P \land \lnot R)$




2. **Theorem:** $\set{12n + 25k : n, k \in \mathbb{Z}} = \mathbb{Z}$.

*Proof.* Let $A = \set{12n + 25k : n, k \in \mathbb{Z}}$. Then consider the following.

$(A \subseteq \mathbb{Z}).$ Let $x$ be an arbitrary integer in $A$. Now, $x = 12n + 25k$ for some $n, k \in \mathbb{Z}$. Fact $2.3$ tells us $x$ is an integer. So $x \in \mathbb{Z}.$ Since $x$ was arbitrary, we conclude $A \subseteq \mathbb{Z}$.

$(\mathbb{Z} \subseteq A).$ Consider a subset of $A$ where $n = -2k$. So $\set{12(-2k) + 25k : k \in \mathbb{Z}} = \set{k : k \in \mathbb{Z}}$. Observe this subset is $\mathbb{Z}$. Thus, we conclude $\mathbb{Z} \subseteq A$. 

Because $(A \subseteq \mathbb{Z})$ and $(\mathbb{Z} \subseteq A)$, the definition of set equality implies $A = \mathbb{Z}$. $\blacksquare$

<div style="height: 4em"></div>



3. Are the following statements true or false? Please prove your answers.

- $(\exists x \in \mathbb{R})(\forall y \in \mathbb{R})(x + y > xy)$

- For every $n \in \mathbb{N}$, $4 \nmid (n^2 + 2)$.






4. **Theorem:** For all $n \in \mathbb{N}$, $(1 + 2 + \cdots + n)^2 = 1^3 + 2^3 + \cdots + n^3$.





5. Prove the following Theorem by contradiction.

**Theorem:** Suppose $a, b$ are integers. If both $ab$ and $a + b$ are even then $a$ and $b$ are both even.

*Proof.* We use proof by contradiction, so assume if both $ab$ and $a + b$ are even for integers $a, b$, then $a$ and $b$ are both odd. 

Let $ab$ and $a + b$ be even. The definition of even numbers tells us $ab = 2k$ for some integer $k$.  

Then, the definition of odd numbers tells us $a = 2n + 1$ and $b = 2m + 1$ for integers $n, m$. So,

$$
(2n+1)(2m+1) \\
4mn + 2n + 2m + 1 \\
2(2mn + n + m) + 1.
$$

Now Fact $2.3$ implies the term $(2mn + n + m)$ is an integer. So $2(2mn + n + m) + 1$ is odd. Thus, $ab$ is odd, which is a contradiction. So, assuming if both $ab$ and $a + b$ are even for integers $a, b$, then $a$ and $b$ are both odd leads to a contradiction. Therefore, if both $ab$ and $a + b$ are even for integers $a, b$, then $a$ and $b$ are both even. $\blacksquare$


