# The Topological Cone

For any topological space $X$, its cone is the quotient space

$$
CX=\frac{X\times[0,1]}{X\times\{0\}},
$$

obtained by identifying all points of $X\times\{0\}$ to a single point, called the *apex*. The original space $X$ is identified with the copy $X\times\{1\}$ at the base of the cone.

![The topological cone construction](topological-cone.svg)

*The cone construction, illustrated for $X=S^1$. All points of the bottom circle are identified to a single point.*

In particular,

$$
CS^0\cong D^1,\qquad CS^1\cong D^2,\qquad CS^2\cong D^3.
$$

More generally, regarding $S^n$ as the unit sphere in $\mathbb R^{n+1}$, the homeomorphism

$$
CS^n\longrightarrow D^{n+1}
$$

is given explicitly by

$$
[x,t]\longmapsto tx.
$$

Here $[x,t]$ denotes the equivalence class of $(x,t)$ in the quotient.

## Application: extending a map over a ball

Let $C$ be a topological space and let $f:S^2\to C$ be a continuous map. We show that $f$ extends continuously over $D^3$ if and only if $f$ is null-homotopic.

Suppose that $f$ is null-homotopic. Then there is a continuous homotopy

$$
H:S^2\times[0,1]\longrightarrow C
$$

satisfying

$$
H(x,1)=f(x),\qquad H(x,0)=c_0
$$

for a fixed point $c_0\in C$. Since $H$ is constant on the equivalence class that is collapsed to the apex, the universal property of the quotient guarantees that $H$ descends to a continuous map

$$
F:CS^2\cong D^3\longrightarrow C.
$$

Conversely, given an extension $F$, we recover a null-homotopy by setting

$$
H(x,t)=F(tx).
$$

At $t=0$, this is the constant map with value $F(0)$, and at $t=1$, it is $f$. $\square$
