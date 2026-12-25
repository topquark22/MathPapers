# The Tissue Box Problem

*An observation on colour spaces and homotopy groups*

## 1. Motivation

I was looking at a colourful box of facial tissues when a question occurred to me: given a continuous colouring of the exterior surface of the box, is it always possible to extend that colouring continuously throughout its interior?

The answer depends on the topology of the colour space.

## 2. Mathematical formulation

Let $B$ be a solid rectangular box. Topologically,

$$
B\cong D^3,\qquad \partial B\cong S^2.
$$

Let $C$ denote a topological space of admissible colours. A continuous colouring of the exterior of the box corresponds to a continuous map

$$
f:S^2\longrightarrow C.
$$

We ask whether there exists a continuous extension

$$
F:D^3\longrightarrow C
$$

such that $F|_{S^2}=f$.

![The tissue box extension problem](tissue-box-extension.svg)

*Figure 1. Given a colouring of the boundary, can we assign a colour to every interior point without introducing a discontinuity?*

## 3. The homotopy obstruction

**Proposition.** A continuous map $f:S^2\to C$ extends to $D^3$ if and only if $f$ is null-homotopic.

**Proof.** The closed 3-ball is homeomorphic to the [cone](topological-cone.md) on the 2-sphere:

$$
D^3\cong CS^2.
$$

An extension over the cone is precisely a homotopy between $f$ and a constant map. Conversely, any such homotopy induces a continuous map on the cone. $\square$

Consequently, for a path-connected colour space $C$,

$$
\boxed{\text{Every boundary colouring extends}\iff\pi_2(C)=0.}
$$

For an ordinary RGB colour space, $C=[0,1]^3$, this condition is satisfied, since $C$ is contractible. Indeed, its convexity allows us to construct an extension by radial interpolation.

## 4. A counterexample

Suppose that each of the red, green and blue colour components takes values in $(0,1)$. Using the homeomorphism

$$
\varphi(c)=\log\frac{c}{1-c},
$$

we may identify the colour space with $\mathbb R^3$:

$$
C\cong\mathbb R^3,\qquad
(r,g,b)\mapsto(\varphi(r),\varphi(g),\varphi(b)).
$$

Now modify the colour space by removing a single colour, corresponding to the origin in these coordinates:

$$
C'=\mathbb R^3\setminus\{0\}.
$$

Since $\mathbb R^3\setminus\{0\}$ deformation retracts onto $S^2$,

$$
\pi_2(C')\cong\pi_2(S^2)\cong\mathbb Z.
$$

Consider the natural inclusion

$$
f:S^2\hookrightarrow\mathbb R^3\setminus\{0\}.
$$

This map represents a generator of $\pi_2(C')$, and hence is not null-homotopic.

![The punctured colour space](punctured-colour-space.svg)

*Figure 2. The boundary colouring surrounds a point missing from the colour space, creating a nontrivial homotopy class.*

Therefore, no continuous extension

$$
F:D^3\longrightarrow C'
$$

exists. Any continuous filling of the tissue box with colours from the original space must necessarily encounter the excluded colour somewhere in its interior.

With the logit coordinates, the excluded colour is middle grey, $(\tfrac12,\tfrac12,\tfrac12)$. Removing just this one admissible colour turns an otherwise trivial interpolation problem into a topologically impossible one.

## 5. Generalization

There is nothing special about three dimensions. For an $n$-dimensional ball, with $n\geq 2$ and path-connected colour space $C$, every continuous boundary colouring

$$
f:S^{n-1}\longrightarrow C
$$

extends to $D^n$ if and only if

$$
\pi_{n-1}(C)=0.
$$

Thus, what begins as a seemingly innocuous question about a colourful tissue box provides a concrete interpretation of homotopy groups.
