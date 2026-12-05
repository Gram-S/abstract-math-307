# Implications

## Proof A implies B (if A is true, then B is true)

Given statements $A, B$, prove "if $A$, then $B$."

*Proof.* Assume $A$. 

[*Show B is true*]

Thus, $B$. Therefore, $A \implies B$. $\blacksquare$

<div style="height: 5em"></div>



## Proof by Contrapositive

Given statements $A, B$, prove "if $A$, then $B$."

*Proof.* We proceed by contrapositive, so assume $\lnot B$.

[*Show $\lnot A$ is true*]

Thus, $\lnot B \implies \lnot A$. Therefore, by Theorem $3.34$, then $A \implies B$ is true.

<div style="height: 5em"></div>



## Proof A if and only if B

Given statements $A, B$, prove "$A \iff B$".

*Proof.* 

($\implies$). Assume $A$. 

[*Show B is true*]

Thus, $B$. Therefore, $A \implies B$. 

<div style="height: 2em"></div>

($\impliedby$). Assume $B$.

[*Show A is true*]

Thus, $A$ is true. Therefore, $B \implies A$. 

<div style="height: 2em"></div>

Since both $A \implies B$ and $B \implies A$ are true, Theorem $3.12$ tells us $A \iff B$. $\blacksquare$

<div style="height: 5em"></div>



# Logic

## Proof by Contradiction

Prove a statement $A$ is true.

*Proof.* We use proof by contradiction, so assume $\lnot A$.

[*Show an impossible statement or contradiction to a previous assumption*]

Thus, assuming $\lnot A$ leads to a contradiction. Therefore, $A$ is true. $\blacksquare$

<div style="height: 5em"></div>



## Proof of existence

For some set $S$ and statement $P$, prove there exists $x \in S$ such that $P(x)$ is true.

*Proof.* Consider $FOO$ (for some fixed value FOO). 

[*Show $FOO \in S$*].

[*Show $P(FOO)$ is true*]

Thus, there exists an $x \in S$ such that $P(x)$ is true. $\blacksquare$

<div style="height: 5em"></div>



## Proof of existence by contradiction

For some set $S$ and statement $P$, prove there exists $x \in S$ such that $P(x)$ is true.

*Proof.* We use proof by contradiction, so assume for all $x \in S$, then $\lnot P(x)$ is true.

[*Show an impossible statement or contradiction to a previous assumption*]

Thus, assuming for all $x \in S$, then $\lnot P(x)$ is true leads to a contradiction. 

Therefore, there exists $x \in S$ such that $P(x)$ is true. 

<div style="height: 5em"></div>



## Proof of for all

For some set $S$ and statement $P$, prove for all $x \in S$, then $P(x)$ is true.

*Proof.* Let $x$ in $S$ be arbitrary. 

[*Show $P(x)$ is true*].

Since $x$ was arbitrary, for all $x \in S$, then $P(x)$ is true. $\blacksquare$

<div style="height: 5em"></div>



## Proof of for all by contradiction 

For some set $S$ and statement $P$, prove for all $x \in S$, then $P(x)$ is true.

*Proof.* We use proof by contradiction, so assume there exists $x \in S$ such that $\lnot P(x)$ is true.

[*Show an impossible statement or contradiction to a previous assumption*]

Thus, assuming there exists $x \in S$ such that $\lnot P(x)$ is true leads to a contradiction. 

Therefore, for all $x \in S$, then $P(x)$ is true. $\blacksquare$

<div style="height: 5em"></div>



# Sets

## Proof of Subset

For sets $A$ and $B$, prove $A \subseteq B$.

*Proof.* Let $x$ be an arbitrary [*element*] in $A$.

[*Show that $x \in B$*].

Since $x \in A$ was arbitrary, we conclude that $A \subseteq B$. $\blacksquare$

<div style="height: 5em"></div>



## Proof of set equality

For sets $A$ and $B$, prove $A = B$.

*Proof.*

$(A \subseteq B)$. Let $x$ be an arbitrary [*element*] in $A$.

[*Show that $x \in B$*].

Since $x \in A$ was arbitrary, we conclude that $A \subseteq B$.

<div style="height: 2em"></div>

$(B \subseteq A)$. Let $x$ be an arbitrary [*element*] in $B$.

[*Show that $x \in A$*].

Since $x \in B$ was arbitrary, we conclude that $B \subseteq A$.

<div style="height: 2em"></div>

Now, because $A \subseteq B$ and $B \subseteq A$, the definition of set equality implies $A = B$. $\blacksquare$

<div style="height: 5em"></div>


## Union-Intersect-SetDiff ETC

TODO




# Relations

## Proof R is reflexive

Consider the relation $R$ on $S$, where $aRb$ is defined by $a$ [*relationship*] $b$. Prove $R$ is reflexive.

*Proof.*  Let $x \in S$ be arbitrary. 

[*Show* $xRx$]. 

Thus, since $x$ is arbitrary, for all $x$, then $xRx$. 

Therefore, the definition of a reflexive relation tells us $R$ is reflexive. $\blacksquare$ 

<div style="height: 5em"></div>



## Proof R is symmetric

Consider the relation $R$ on $S$, where $aRb$ is defined by $a$ [*relationship*] $b$. Prove $R$ is symmetric.

*Proof.* Let $x, y \in S$ be arbitrary.

Assume $xRy$.

[*Show* $yRx$]. 

Thus, since $x, y$ are arbitrary, for all $x,y$, then $xRy \implies yRx$. 

Therefore, the definition of a symmetric relation tells us $R$ is symmetric. $\blacksquare$

<div style="height: 5em"></div>



## Proof R is Antisymmetric

Consider the relation $R$ on $S$, where $aRb$ is defined by $a$ [*relationship*] $b$. Prove $R$ is Antisymmetric.

*Proof.* Let $x, y \in S$ be arbitrary.

Assume $xRy$ and $yRx$.

[*Show* $x = y$]. 

Thus, since $x, y$ are arbitrary, for all $x, y$, then $xRy$ and $yRx \implies x = y$. 

Therefore, the definition of an antisymmetric relation tells us $R$ is antisymmetric.

<div style="height: 5em"></div>



## Proof R is Transitive

Consider the relation $R$ on $S$, where $aRb$ is defined by $a$ [relationship] $b$. Prove $R$ is transitive. 

*Proof.* Let $x, y, z \in S$ be arbitrary.

Assume $xRy$ and $yRz$. 

[*Show xRz*]. 

Thus, since $x,y,z$ are arbitrary, for all $x, y, z$, then $xRy$ and $yRz \implies xRz$. 

Therefore, the definition of a transitive relation tells us $R$ is transitive. $\blacksquare$

<div style="height: 5em"></div>



## Proof R is an equivalence relation


Consider the relation $R$ on $S$, where $aRb$ is defined by $a$ [*relationship*] $b$.  

*Proof.* Define $x, y, z$ to be arbitrary elements of $S$.

*(Reflexive).* Consider $x$. 

[*Show xRx*]. 

Thus, since $x$ is arbitrary, for all $x$, then $xRx$. Thus, the definition of a reflexive relation tells us $R$ is reflexive. 

<div style="height: 2em"></div>

*(Symmetric).* Assume $xRy$. 

[*Show yRx*]. 

Thus, since $x, y$ are arbitrary, for all $x,y$, then $xRy \implies yRx$. Thus, the definition of a symmetric relation tells us $R$ is symmetric.

<div style="height: 2em"></div>

*(Transitive).* Assume $xRy$ and $yRz$. 

[*Show xRz*].

Thus, since $x,y,z$ are arbitrary, for all $x, y, z$, then $xRy$ and $yRz \implies xRz$. Thus, the definition of a transitive relation tells us $R$ is transitive. 

<div style="height: 2em"></div>

Therefore, $R$ is reflexive, symmetric, antisymmetric, and transitive. So, by the definition of an equivalence relation, $R$ is an equivalence relation on $S$. $\blacksquare$

## Proof R is NOT reflexive 

TODO
