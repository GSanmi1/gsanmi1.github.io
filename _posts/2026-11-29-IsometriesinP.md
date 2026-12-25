---
layout: post
title: "Isometries of the plane."
subtitle: "Invariants subsets, Reflections, Translations, Rotations, "
date: 2026-11-29 09:00:00 +0000
categories: ['Geometría Básica']
tags: ['Maths']
author: German Sanmi
subject: geometry
lang: en
---

# 0. Index.

1. 

# 1. Introduction.

In this chapter we are going to approach Isometries of $\textbf{P}$ in a fenomenologic way, this is, distinguishing between them by means of their effects on points in the plane.

We will say that is suggestionable to keep in mind that Isometries formalize the idea of "move" following the logical structure of the geometry.

<br>

# 2. Preliminaries.

## 2.1. Definition 3.1: Fixed point and Invariant subset.

Let be $\mathcal{M}$ a non-empty set and $\phi \in \mathcal{M}^\mathcal{M}$, then we say that:

- $P \in \mathcal{M}$ is a fixed point by $\phi$ if $\phi(P) = P$.
- $D \subset \mathcal{M}$ is an invariant subset by $\phi$ if $\phi(D) =D$.

Observe that to be a fixed subset is not required to fix al the elements of the set. For example, an axis reflection do fix any point of his axis and do fix any orthogonal line to the axis but it do not fix any point of the orthogonal line out of the axis, it is translated in the same lane but in the other half-plane at the same distance to the axis that the original point.

![axis](/assets/images/Maths/Geometry/axis.png)

<br>

As an example of the use of this terminology, in the post before (point $6.1$ ,Theorem $2.18$) we did see that Isometries of the plane fixs lines or segments.

<br>

## 2.2. Isometries and fixed lines.

Let's see a special case in which fixed points and fixed sets relate between them. We did say before that this two notions are not related in a direct way adn we use the reflection to ilustrate it an Isometry that fix a set do not necesarily fix each point of the set.

We are gonna see now that **any isometry that fix two points of a line necesarily fix the line it self as a set and any other point of the line by the way**, we will say that it strictly fix the line. Quicly, let be $g \in \text{Isom}(\textbf{P})$, a line $r$ and $A,B \in r : A \neq B \wedge g(A) = A \wedge g(B) = B$, then $\forall X(X \in r \implies g(X) = X)$. 

<br>

Observe that this is an immediate consecuence from the fact that the lines (and by the lines we mean any point of a line) are enterely determinated by two of his points, hence: $\forall \text{ line } r \forall A,B ([A,B \in r \wedge A \neq B]\implies r = r_{AB})$, then:

$$\forall g \in \text{Isom}(\textbf{P})(g(A)=A \wedge g(B) = B \implies g(r) = g(r_{AB}) = r_{g(A)g(B)} =r_{AB})$$

So $g$ fix $r$ in this conditions. 

Now, consider $X$, we do know that in $r$ for any $t \in \mathbb{R}$ exists exactly one point $X \in r : d(A,X) = \|t\|$ and $d(X,B) = \|t - d(A,B)\|$ (exercise $9.6$). Then, observe that by above is $g(X) \in r$ and $g(X)$ satisfy:

$$\begin{cases}d(X,A) = d(g(X),g(A)) = d(g(X),A) \\ d(X,B) = d(g(X),g(B)) = d(g(X),B) \end{cases}$$

Then, since the point in $r$ satisfying the conditions is unique, it must be $g(X) = X$ as we wanted to demonstrate.

<br>

## 2.3. Definition 3.3: Equivalence relation of conjugate Isometries.

We are going to present the notion of conjugate Isometries which formalizes the equivalence between Isometries neglecting perspectives.

<br>

First, let be $g,g'\in \text{Isom}(\textbf{P})$, then we say that:

$$g, g' \text{ are conjugates } (g \simeq g') \iff \exists h \in \text{Isom}(\textbf{P}) : g' = h \circ g \circ h^{-1}$$

Then, the notion is easy to read; $g$ and $g'$ produces the same movement in $\textbf{P}$ considering a context comming from a third part $h$. So $g'$ performs as $g$ applying $h$ and then undoing it. 

The most intuitive form of seeing it, is as if $h$ is a "perspective", other observer, other reference system. This way, $g$ and $g'$ are the same transformation over $\textbf{P}$ despite perspective.

<br>

![congruent](/assets/images/Maths/Geometry/congruent.png)

<br>

Let's see that is a equivalent relation:

- $g \simeq g$ since $g = id \circ g \circ id$.
- $g \simeq g' \implies  g' \simeq g$ since $g' = h \circ g \circ h^{-1} \iff h^{-1} \circ g' \circ h = g$. 

    Remeber that $h \in \text{Isom}(\textbf{P}) \implies (h^{-1} \in \text{Isom}(\textbf{P}) \wedge h = (h^{-1})^{-1})$

- $g \simeq g' \wedge g' \simeq g'' \implies g \simeq g''$, is a consecuence from the fact that Isometries composition form Isometries any time aswell and that $(\text{Isom}(\textbf{P}),\circ)$ is a group:

    $$g'' = h \circ g' \circ h^{-1} = h' \circ (h \circ g \circ h^{-1}) \circ (h')^{-1} = (h' \circ h) \circ  g \circ (h^{-1} \circ (h')^{-1})$$

    <br>

Then, Isometries are a equivalence relation we let us to divide $\text{Isom}(\textbf{P})$ in a finite number of types of Isometries.

<br>

## 2.4. Theorem 3.4. Conjugate Isometries preserve fixed structures.

In order to finish the notion of conjugate Isometries, let's see that conjugate Isometries preserves the fixed structutes. Let be $g,g' \in \text{Isom}(\textbf{P}) : g \simeq g'$, then, if $g(X) = X \implies g'(X) = h (g(h^{-1}(X))) = h(h^{-1}(X)) = X$ and this applies to invariant subsets and fixed points.

<br>

Thus, we can say that:

- $X$ is a fixed point by $g'$ only iff $h^{-1}(P)$ is a fixed point of $g$.
- $D$ is an invariant subset by $g'$ iff $h^{-1}(D)$ is an invariant subset by $g$.

    <br>

# 3. Isometries of the plane.

## 3.1. Reflections.

We are now going to recall the fundamental properties of the axial reflection. Let be $r$ a line of the plane, then the axial reflection of axis $r$, $\sigma_r$ has the following properties:

- Fix each point of the axis: $\forall X( X \in r \implies \sigma_r(X) = X)$.
- The composition with himself gives the identity: $\sigma_r \circ \sigma_r = id$. This means that $mid[X,\sigma_r(X)] \in r \quad \forall X$.
- Exchanges the half-planes of the axis: $\sigma_r(H^i) = H^j : i,j \in \Set{1,2} \wedge i \neq j$.
- The image of any point through the reflection is in a orthogonal line with the original point whose midpoint lies in the axis:

    $$\forall X(r_{X\sigma_r(X)}\perp r \wedge mid[X,\sigma_r(X)] \in r)$$

An Isometry with this all four properties is called reflection of axis $r$ and is uniquely determined by $r$.

<br>

## 3.2. Theorem 3.6. Characterization of the Isometry fixing two points.

We are going to see that an Isometry that fix two points is an axis reflection or the identity. Formally:

$$\forall g \in \text{Isom}(\textbf{P}) \forall A,B: A\neq B \ \Big([g(A) = A \wedge g(B)=B] \implies [g=\sigma_{r_{AB}} \oplus g = id_\textbf{P}]\Big)$$

Note immediately that, by $2.2$ is $g(X) = X \quad \forall X \in r$, then the solution is to find what $g$ does with any $Y \in \textbf{P} - r$. Observe that, let be $l \perp r : Y \in l$, then $g(M) = M \in r \cap l$ and, since orthogonality is also preserved by Isometries, $g(l)$ is the orthogonal line to $r$ at $M$, hence $g(l) = l$, then $g(Y) \in l : d(g(Y),M) = d(Y,M)$, in this context it can only be, by the distance of $g(Y)$ to $Y$ and $mid[g(Y),Y]$, $g(Y)=Y$ or $g(Y)=\sigma_r(Y)$.

Note that $\sigma_r(Y)$ swap half-planes and $id$ do not, it can only be $g(Y)=Y \quad \forall Y \in \textbf{P} -r$ or $g(Y) = \sigma_r(Y) \quad \forall Y \in \textbf{P} - r$. 

<br>

## 3.3. Corolary 3.7: Caracterization of the identity isometry.

As an immediate consecuence of the theorem before:

$$\forall g \in \text{Isom}(\textbf{P}) \forall A_1,A_2,A_3: \neg Al(A_1,A_2,A_3) \big(g(A_i) = A_i \quad i=1,2,3 \implies g = id_{\textbf{P}}\big)$$

Then, we state a criteria to say whether two Isometries are in fact the same:

$$\forall g,h \in \text{Isom}(\textbf{P}) \forall A_1,A_2,A_3 : \neg Al(A_1,A_2,A_3)\big(g = h \iff  g \circ h^{-1}(A_i)=A_i \quad i=1,2,3\big)\iff$$

$$\iff \forall g,h \in \text{Isom}(\textbf{P}) \forall A_1,A_2,A_3 : \neg Al(A_1,A_2,A_3)\big(g \neq h \iff  \exists i \in \Set{1,2,3} : g \circ h^{-1}(A_i) \neq A_i\big)$$

Then, we would say that two Isometries of the plane are the same (or different) when do and undo using one at each do not return to the same point for at least one point.

<br>

## 3.4. Rotation and Traslations.

Having clear the notion of reflection and parallalel lines, then let's introduce the concepts of *rotation* and *traslation*.

<br>

### 3.4.1. Rotation.

Strictly, in plane geometry, we denote as a *rotation* to any Isometry which fix only one point in the plane.

$$\rho \in \text{Isom}(\textbf{P}) \text{ is a rotation } \iff \exists ! C \in \textbf{P} : \rho(C)=C$$

And we call $\rho$ rotation of center $C$; $\rho_C$.

<br>

### 3.4.2. Theorem 3.9. Rotations caracterization.

We are going to see now that any rotation is described in terms of reflections of two secant lines. Specifically, let be $\rho \in \text{Isom}(\textbf{P})$ a rotation with center $C$, then:

$$\forall (\text{ line } a:C \in a) \ \exists! (\text{ lines }b,b': C \in b,b') : \rho = \sigma_b \sigma_a = \sigma_a \sigma_b $$

<br>

Let's start checking that since $C \in b,b' \implies \sigma_a \sigma_b(C) = C$, so they do fix $C$.

Now, consider $P \in a - \Set{C}$, note $P \neq C \implies \rho(P) \neq P$ and we can consider the non-trivial segment $[P,\rho(P)]$ without knowing where $\rho(P)$ is. Consider $b=m_{P\rho(P)}$, note that $d(C,P) = d(\rho(C),\rho(P)) = d(C,\rho(P)) \iff C \in b$.

Thus, by $3.2$ (theorem 3.6), $\sigma_b \circ p$ fix two distinct points of $a$ so is $\sigma_b \circ \rho = \sigma_a$ or $\sigma_b \circ \rho = id_\textbf{P}$, but, since $\rho$ doesn't fix more points, it cannot be the second case, otherwise it should be $\sigma_b = \rho$ and it would fix any point in $b$.

Then composing through the left by $\sigma_b$ is $\rho = \sigma_b \circ \sigma_a$.

<br>

Observe that $\rho^{-1}$ is a rotation as well, since is an Isometry and by $\rho$ it can only fix one single point in $\textbf{P}$, hence, applying the same reasoning to $p^{-1}$ we can ensure the existance of $b': C \in b'$ such $\rho^{-1} = \sigma_{b'}\sigma_a \iff \rho = \sigma_a\sigma_{b'}$

<br>

Both lines are unique, observe that if is $c$ a line satisfying $\sigma_c \sigma_a = \rho$ (equivalently to $\sigma_a \sigma_c = \rho$) then, composing by $\sigma_a$ from the right:

$$\sigma_c  \sigma_a = \rho = \sigma_b \sigma_a \iff \sigma_c = \sigma_b \iff c = b$$

<br>

We may recall that $(\text{Isom}(\textbf{P}), \circ)$ is a group, let's take $\mathcal{R_P} \subset \text{Isom}(\textbf{P})$ the subset of isometries that are rotations of center $P$ along with the identity.

<br>

## 3.5. Translations.

Now, we are going to define what a *translation* is. Geometrically speaking, a translation over the plane is any Isometry with no fixed points leaving as invariant subset only some certain equivalence class of parallel lines along with his halfplanes..

We remember that parallelism in $\textbf{P}$ is an equivalence relation and if $r$ is a line, then we call $[r]_\sim = \Set{l : l \parallel r}$ to the parallel class of $r$, which are the set of all the lines of the plane parallel to $c$.

$$\tau \in \text{Isom}(\textbf{P}) \text{ is a traslation } \iff \exists ! [r]_\sim: (\tau(l)=l \quad \forall l \in [r]_\sim)$$

<br>

Note that, let's pick $r$ from $[r]\_\sim$ and take some $X \in \textbf{P} - r$, then by the axiom $P7$, there is a unique line $l \in [r]\_\sim : X \in l$ and by definition $\tau(X) \in l$ since $l \parallel r$ then  is $[X,\tau(X)] \cap r = \varnothing$, so by $P4, \ (ii)$ is $\tau(H_r^i) = H\_r^i : i=1,2$. And since $r$ is arbitrary is:

$$\tau(H_r^i) = H_r^i : i=1,2 \quad \forall r \in [r]_\sim$$

<br>

### 3.5.1. Exercise 3.1: Caracterization of traslations.

- We are now going to see that traslations can also be described in terms of reflections. Let be $\tau$ a traslation of the line $r$ class, then:

    $$\forall (\text{ line } a \perp r) \ \exists! (\text{ lines }b,b':b,b' \perp r) : \tau = \sigma_b \sigma_a = \sigma_a \sigma_{b'}$$

    <br>

    Given some $\tau \in \text{Isom}(\textbf{P}): \tau(l)=l \quad \forall l \in [c]$ and some $a \perp c$. Then, take $A \in \textbf{P} : a \perp_A c$ and consider the line $r  = \tau(a)$, then consider the line $b \perp_M c : M =mid[A, \tau(A)]$. Note that since $\sigma_b(M) = M$ and both $\sigma_b$ and $\tau$ preserves $c$, then $\sigma_b(A)$ and $\tau(A)$ are two points on $c$ at the same distance from $M$ than $A$, distinct from $A$ (since $A \notin b$ and $\tau$ doesnt fix points), so $\sigma_b(A) = \tau(A) \iff \sigma_b \circ \tau (A) = A$

    In fact, for any other point $A' \in a : A' \neq A$, by the axiom $P7$ we can consider the paralel line $c' \in [c] : A' \in c'$. 

    Then:

    - $\tau(A') \in r \cap c'$ (because $\tau(a) = r \wedge \tau(c')=c'$) 

    - Also, since $c' \perp b \implies \sigma_b(c')=c'$ and $\sigma_b(r) = a$ by construction then $\sigma_b(A') \in r \cap c'$.


    Hence, since $r$ and $c'$ are orthogonal lines, they only share one point and $\tau(A') = \sigma_b(A') \iff \sigma_b \circ \tau(A') = A'$.

    Thus, $\sigma_b \circ \tau = \sigma_a \oplus \sigma_b \circ \tau = id_\textbf{P}$ but the second is discarded because it would mean $\tau = \sigma_b$ but $\tau$ does not fix any point at all. So $\tau = \sigma_b \sigma_a$ (remember that $\sigma_b ^{-1} = \sigma_b$ because $\sigma_b \circ \sigma_b = id$).

    <br>

    Now, take $\tau^{-1}$, is an Isometry and obviously $\tau^{-1}(l) = l \quad \forall l \in [c]$ and it not fix any point.

    Then, let's take $P = \tau^{-1}(A)$, and consider $b' \perp_{mid[P,A]} c$, we can argue as the same way as above taking $\tau^{-1} = \sigma_{b'}\sigma_a \iff \tau = \sigma_a \sigma_{b'}$ and ultimately taking:

    $$\tau = \sigma_b\sigma_a = \sigma_a \sigma_{b'}$$

    <br>

    ![Traslations](/assets/images/Maths/Geometry/Translations.png)

    <br>

    The uniqueness comes from the fact that if $t,t' \subset \textbf{P}$ were two lines in the same conditions than $b,b'$ then we would have:

    $$\tau = \sigma_b \sigma_a = \sigma_t \sigma_a \iff b = t$$

    And by the same argument for $b' = t'$.

    <br>

- For any line $r \subset \textbf{P}$, is $\tau(r) = r \iff r \parallel c$. This departs from our definition but, in any case, is inmediate by the point above:

    $$\tau(r) = \sigma_b \circ \sigma_a (r) = r$$

    Since reflections preserve lines.

    <br>

- **For any pairs of points $A,B : A \neq B$, then $r_{A\tau(A)} \parallel r_{B\tau(B)}$.**

    Is an immediate consecuence from the fact that $\tau$ is a composition of reflections of parallel axis.

    Take some point $A \notin c$ (the case $A \in c$ is trivial), then $\tau(A)$ is a point moved far away by two reflections of axis orthogonals to $c$, then $r_{A\tau(A)}$ is orthogonal to both axis and by the relation between orthogonal and parallel lines, $r$ is parallel to $c$.

    Since $A$ is arbitrary then by the transitivity and simmetric properties of parallel lines $r_{A\tau(A)} \parallel r_{B\tau(B)}$ for any pair of distinct points $A,B$.

    <br>

## 3.6. Example 3.10: Product of two rotations.

Let's consider $\rho_1,\rho_2 \in \text{Isom}(\textbf{P})$, let's consider what is $\rho_1\rho_2$.

<br>

By the characterization of rotations, 

- If $C_1 = C_2 = C$, then for any line $a$ passing through $C$ there are lines exists lines $b_1,b_2$, $t_1,t_2$:

    $$\begin{cases} \rho_1 = \sigma_a \sigma_{b_1} = \sigma_{b_2}\sigma_a \\ \rho_2 = \sigma_a \sigma_{t_1} = \sigma_{t_2}\sigma_a  \ \end{cases}$$

    Note than that we can write: $\rho_1 \rho_2 =\sigma_{b_2}\sigma_{t_1}$, if $b_2\neq t_1$, then $C \in b_2 \cap t_1$ and is the only fixed point by $p_1p_2$ which mean is a rotation of center $C$. (Note that if $b_2 = t_1$, then $p_1p_2 = id_{\textbf{P}} \in \mathcal{R_C}$).

    <br>

- If $C_1 \neq C_2$ considering the line $a = r_{C_1C_2}$, then exists lines $b_1,b_2$, $t_1,t_2$ in the same conditions that before relative to $\rho_1,\rho_2$. Hence, again, $\rho_1 \rho_2 = \sigma_{b_2}\sigma_{t_1}$ is a product of two reflextions, the question is, how many points do $\rho_1\rho_2$ fix.

    If both axis, $b_2,t_1$ share a point, then $\rho_1 \rho_2$ is a rotation by the same reasoning than in the point above. 
    
    If not, note that they can't share more than one point by the fact that the lines are different ($C_2 \neq C_1$), then they don't share any and $b_2 \parallel t_1$ and $\rho_1 \rho_2$ is a traslation parallel to $r_{C_2\sigma_{b_2}(C_2)}$.

    <br>

## 3.7. Exercise 3.2. Subgroup of rotations.

We know that in general, the product of isometries is not conmutative. Let's take the second case of the example $3.10$. Consider what happens with $\rho_1 \rho_2(C_1)$ and $\rho_2 \rho_1(C_1)$; since $\rho_1$ fix $C_1$ and $\rho_2 \neq \rho_1$ then $\rho_2(C_1) \neq C_1$ (because it isn't his center) and, consecuently $\rho_1(\rho_2(C_1)) \neq \rho_2(C_1) = \rho_2(\rho_1(C_1))$. 

This means that $\exists g,h \in\text{Isom}(\textbf{P}): gh \neq hg$. 

<br>

Let's study that is conmutative in $\mathcal{R_P}$.

<br>

- First, let's demonstrate $(\mathcal{R_P}, \circ)$ is a group.

    Let's take $\rho_1,\rho_2 \in \mathcal{R_P}$, then, observe that $\rho_2^{-1}$ is also a rotation, and we already see above that the product of two rotations is a rotation or the identity so $\rho_1\rho_2^{-1} \in\mathcal{R}_P$.

    <br>

- $\forall \rho \forall \text{ line } a \big[(\rho \in \mathcal{R}_P \wedge P \in a ) \implies \rho^{-1} = \sigma_a \rho \sigma_a \big]$.

    Note that $\rho \in \mathcal{R}\_P \implies \forall \text{ line } a :P \in a \ \exists! \text{ lines }b,b' : P \in b,b' \wedge (\rho = \sigma\_a \sigma\_b = \sigma\_{b'} \sigma\_a)$ and is $\rho^{-1} = (\sigma\_{b'}\sigma\_a)^{-1} = \sigma\_a\sigma\_{b'}$ and $\rho^{-1} = (\sigma\_a \sigma\_b)^{-1} = \sigma\_b \sigma\_a$.

    Then, simply observe that:

    $$\begin{cases}\rho^{-1} = \sigma_b \sigma_a \iff \ \sigma_a \rho^{-1} \sigma_a = \sigma_a \sigma_b = \rho \\ \rho^{-1} = \sigma_a \sigma_{b'} \iff \ \sigma_a \rho^{-1} \sigma_a = \sigma_{b'} \sigma_a = \rho \end{cases}$$

    <br>

    Note that what we are saying here is that the inverse of a rotation is as perform the movement through a reflection and then come back.

    ![rotations](/assets/images/Maths/Geometry/rotations.png)

    <br>
    
- $\forall g,h(g,h \in \mathcal{R}_P \implies gh = hg)$. Which is as much as say that that $(\mathcal{R_P}, \circ)$ is an abelian group.

    The proof is simple. Take some $g,h \in \mathcal{R_P}$, then take also some line $a \subset \textbf{P} : P \in a$ and observe that exists $b,b' : g = \sigma_b \sigma_a = \sigma_a \sigma_{b'}$ and $t,t' : h = \sigma_t \sigma_a = \sigma_a \sigma_{t'}$. Then, $gh = \sigma_b \sigma_{t'}$ and by the point above:
    
    $$hg = \sigma_a\sigma_{t'} \sigma_{b}\sigma_a = (\sigma_{t'}\sigma_b)^{-1} = ((gh)^{-1})^{-1}  =gh$$
    
    <br>

- $\forall g,h\big[(g,h \in \mathcal{R}_P \wedge \exists X \in \textbf{P} - P : g(X) = h(X)) \implies g = h\big]$. This is, if two rotations coincides in at least other point than the center, then are the same rotation.

    Observe that:

    $$\begin{cases} h(X) = g(X) \\ h(P) = g(P) \end{cases} \iff \begin{cases} h^{-1} \circ g(X) = X \\ h^{-1} \circ g (P) =P \end{cases}$$

    And according to $3.2.$ $h^{-1}g = id_{\textbf{P}} \oplus h^{-1}g=\sigma_{r_{XP}}$, but the second case is imposible since $\mathcal{R}_P$ is a group so $h^{-1} \circ g \in \mathcal{R}_P$ and a reflection do fix more than one single point so it can only be $h^{-1} \circ g = id_\textbf{P} \iff g = h$.

    <br>


## 3.8. Exercise 3.3. Properties of conjugate isometries.

Let $P \in \textbf{P}$ and $h \in \text{Isom}(\textbf{P})$, then, demonstrate that:

- $g \in \mathcal{R}_P - \Set{id_{\textbf{P}}} \implies hgh^{-1} \in \mathcal{R}_{h(P)}$.

    What have to be demonstrated is that $hgh^{-1}$ only fix $h(P)$. This is pretty clear:

    $$hgh^{-1}(h(P)) = h(g(h^{-1}(h(P)))) = h(P)$$

    Now, let's suppose that $Y \in \textbf{P} : hgh^{-1}(Y)=Y$, then:

    $$Y = hgh^{-1}(Y) \iff h^{-1}(Y) = g(h^{-1}(Y)) \underbrace{\iff}_{g \ \in \ \mathcal{R}_P - \Set{id_{\textbf{P}}}} h^{-1}(Y) = P \iff Y =h(P)$$

    Hence, the condition of be fixed by $hgh^{-1}$ automatically force to be $h(P)$.

    <br>

- Let $r \subset \textbf{P}$, a line, then $h\sigma_r h^{-1} = \sigma_{h(r)}$.

    First things first, $h(r)$ is a line since $h$ preserves it, so the expression $\sigma_{h(r)}$ makes sense.

    What characterizes $\sigma_{h(r)}$ is the following two points:

    - $\sigma_{h(r)} \circ \sigma_{h(r)} = id_{\textbf{P}}$
    - $\forall X(X \in h(r) \iff \sigma_{h(r)}(X)=X)$

    Then, immediately $h\sigma_rh^{-1} h \sigma_r h^{-1} = id_{\textbf{P}}$.     
    
    Now, osberve also that:

    $$\forall X \big(h\sigma_r h^{-1}(X) =X \iff \sigma_{r}(h^{-1}(X)) = h^{-1}(X) \iff h^{-1}(X) \in r \iff X \in h(r)\big)$$

    <br>

## 3.9. Exercise 3.4. Another caracterization of orthogonal lines.

Let be $a,b$ two lines, then, :

- $\sigma_a \sigma_b \sigma_a = \sigma_{\sigma_a(b)}$ Immediate from the second point of $3.8$.

- $\sigma_a  \sigma_b = \sigma_b \sigma_a \iff a \perp b \oplus a = b$.

    Suppose $\sigma_a \sigma_b = \sigma_b \sigma_a$, then: 
    
    $$\sigma_a \sigma_b \sigma_a = \sigma_{\sigma_a(b)} = \sigma_b \iff \sigma_a(b) = b \iff (a \perp b \oplus a = b)$$
    
    By the point above and the caracterization of orthogonal lines (observe that since we don't assume $a \neq b$ we can't assume that $a\perp b$ is the only possibility). 
    
    <br>

<br>

## 3.10. Central Symmetry.

### 3.10.1. Definition.

We are going to discuss now a special rotation, the one formed through the reflections of two orthogonal axis. Is called *Central Reflection*: $\sigma_P = \sigma_a \sigma_b$

![Central reflection](/assets/images/Maths/Geometry/CReflection.png)



Central reflection has the following properties:

- $\sigma_P \circ \sigma_P = id_\textbf{P}$

    Let's note that $a \perp b \implies \sigma_a \sigma_b = \sigma_b \sigma_a$, then:

    $$\sigma_P \circ \sigma_P = \sigma_a \sigma_b \sigma_a \sigma_b = \sigma_a \sigma_b \sigma_b \sigma_a = id_\textbf{P}$$

    <br>

- $mid[X,\sigma_P(X)] = P$

    Take some $X$, then $\sigma_P (mid[X,\sigma_P(X)])= mid[X,\sigma_P(X)]$ so $mid[X,\sigma_P(X)] = P$ since is the only fixed point by $\sigma_P$. 

    <br>

- $\sigma_P = \sigma_{a'}\sigma_{b'} \quad \forall a',b' : a' \perp_P b'$.

    Is immediate from the point above.

    <br>

### 3.10.2. Caracterization of the lines through the Central Symmetry.

Let $P \in \textbf{P}$ and $\sigma_P$ and $r \subset \textbf{P}$ a point, central symmetry and a line of the plane, then: $r \parallel \sigma_P(r)$.

<br>

Observe that, if $P \in r$ then $\sigma_P(r)=r$. Take some $X \in r : X \neq P$, then $P = mid[X,\sigma_P(X)] \in r$ so $[X,\sigma_P(X)]$ is in the line passing through $X$ and $P$, then $\sigma_P(r) = r_{XP}=r$.

Let's suppose that $P \notin r$, then is $r \cap \sigma_P(r) = \varnothing$, otherwise:

$$\exists X \in r: \sigma_P(X) \in r \implies [X,\sigma_P(X)] \subset r$$

with $P = mid [X,\sigma_P(X)] \in r$ in contradiction with the premise that $P \notin r$.

<br>

### 3.10.3. Exercise 3.5. Traslations in terms of central symmetries.

- Let $\tau \in Isom(\textbf{P})$ and $A \in \textbf{P}$, then exists unique $B,B' \in \textbf{P}$ such $\tau = \sigma_A \sigma_B = \sigma_{B'}\sigma_A$. 

    <br>

    Observe that if $\tau$ is a traslation parallel to $c$, then, let be $A \in \textbf{P}$ take $c' \parallel c : A \in c'$. Now, for any $a \perp c' \implies \exists b,b'\perp c : \tau  =\sigma_a \sigma_b = \sigma_{b'}\sigma_a$, take then some $a \perp_A c'$ and $b \perp c' : \tau = \sigma_a \sigma_b$ then let's call $B = b \cap c'$ and observe that:

    $$\begin{cases} a \perp_A c' \implies \sigma_A = \sigma_a\sigma_{c'} \\ c' \perp_B b \implies \sigma_B = \sigma_{c'}\sigma_b\end{cases}$$

    Thus, $\tau = \sigma_a\sigma_b = \sigma_a \sigma_{c'}\sigma_{c'}\sigma_b = \sigma_A \sigma_B$. A similar argument demonstrates that $\tau = \sigma_{B'}\sigma_A$, keep in mind that orthogonality is a simmetric relation $a \perp b \iff b \perp a$.

    The uniqness comes directly from the uniqueness of the lines.

    <br>

- Note also that if $\tau$ is a composition of central symmetries, then for any line $r$, $r \parallel \tau(r)$. Is a direct consecuence from the fact that central simmetries send lines to parallel lines and the transitive property of the parallel property:

    $$r \parallel \sigma_B(r) \parallel \sigma_A(\sigma_B (r)) = \tau(r)$$

    <br>

## 3.11. Glide reflection.

We are going to present an isometry such doesn't fix any point but is not a traslation. Is what you get when you compose a reflection with a traslation. Let be $\tau$ a traslation parallel to $c$, then:

$$\varphi = \sigma_c \tau$$

Is an isometry with the following caracteristics:

- Leaves $c$ as an invariant subset.
- Doesn't fix any point.
- Exchange the halfplanes of edge $c$. (This is what distinct from common translations).

    <br>

![glide_reflection](/assets/images/Maths/Geometry/glide_reflection.png)

<br>

# 4. Clasification of the isommetries of the plane.

We are going to see that we've touched all type of isometries in the plane. Meaning that all of them are compositions of reflections and they can be expressed as the composition of four or less reflections.

<br>

## 4.1. Theorem 3.15. Clasification of the isommetries.

Let be $g \in Isom(\textbf{P})$, then $g$ is either a reflection, a rotation, a traslation, a glide reflection or the identity.

<br>

Observe quickly that we can go through the fixed points of $g$:

- By $3.3$ (Corolary $3.7$), if $g$ fix three points non-aligned points (or more), then $g = id_\textbf{P}$.
- By $3.2$ (Theorem $3.6$), if $g$ fix two points is either the identity or a reflection.
- By $3.4$, if $g$ only fix one point then is a rotation.
- By $3.5$, if $g$ does not fix any point, then is either a translation or a glide reflection whether if let invariant the halfplanes of the line that left invariant or exchanges it.

| Type | Notation | Fixed points | Invariant lines | Half-planes of the invariant lines | Product of reflections | $g \circ g$ |
|:---|:---|:---|:---|:---|:---|:---|
| Identity | $id_\textbf{P}$ | $\textbf{P}$ | every line | all preserved | $\sigma_r\sigma_r \quad \forall \text{ line } r \subset \textbf{P}$ | $id_\textbf{P}$ |
| Reflection of axis $r$ | $\sigma_r$ | $r$ | $\Set{r} \cup \Set{l : l \perp r}$ | $\sigma_r(H_r^1) = H_r^2$; $\sigma_r(H_l^i) = H_l^i$ if $l \perp r$ | $\sigma_r$ | $id_\textbf{P}$ |
| Rotation of center $C$ | $\rho_C$ | $\Set{C}$ | none | — | $\sigma_b\sigma_a$, with $a \cap b = \Set{C}$ and $a \not\perp b$ | a rotation of center $C$ |
| Central symmetry of center $C$ | $\sigma_C$ | $\Set{C}$ | $\Set{l: C \in l}$ | $\sigma_C(H_l^1) = H_l^2$ if $C \in l$ | $\sigma_b\sigma_a$, with $a \perp_C b$ | $id_\textbf{P}$ |
| Translation parallel to $c$ | $\tau$ | $\varnothing$ | $\Set{l : l \parallel c}$ | $\tau(H_l^i) = H_l^i$ if $l \parallel c$ | $\sigma_b\sigma_a$, with $a, b \perp c$ and $a \neq b$; also $\sigma_A\sigma_B$, with $A \neq B$ and $r_{AB} \parallel c$ | a translation parallel to $c$ |
| Glide reflection of axis $c$ | $\varphi = \sigma_c\tau$, with $\tau$ parallel to $c$ | $\varnothing$ | only $c$ | $\varphi(H_c^1) = H_c^2$ | $\sigma_c\sigma_b\sigma_a$, with $a, b \perp c$ and $a \neq b$ | $\tau\tau$, a translation parallel to $c$, since $\sigma_c\tau = \tau\sigma_c$ |

The rotation row assumes $\rho_C \neq \sigma_C$. The central symmetry is also a rotation of center $C$; it has its own row because its invariant lines and its square differ.

<br>

## 4.2. Exercise 3.6.

### 4.2.1. Let be $T(\textbf{P})$ the subset of traslations of $\textbf{P}$ along with the identity, then $(T(\textbf{P}),\circ)$ is a subgroup of $(\text{Isom}(\textbf{P}),\circ)$.


Let be $h,g \in T(\textbf{P})$, then is enough to prove that $gh^{-1} \in T(\textbf{P})$. We will do it in two steps:

- First, observe that if $h \in T(\textbf{P})$, then is a composition of reflections of parallel axis $a,b$ (or $b'$) such do not fix any point and left invariant the halfplaces of anny orthogonal line to the axis $a,b,b'$. Then, $h^{-1}$ is the inverse composition of the same reflections and, in consecuence, it left invariants the same subsets and don't fix any point, hence $h^{-1} \in T(\textbf{P})$.

    <br>

- Consider then now $g,h \in T(\textbf{P})$, if both left invariant the same line, then obviously $gh \in T(\textbf{P})$. 

    Suppose then that each translation left invariant different class of parallel lines, meaning that if $a,b$ are lines such $g(a) = a$ and $h(b) = b$, then $a \cap b \neq \varnothing$. 
    
    Let be $P \in a \cap b$, then exists $A,A',B,B' \in \textbf{P}$ such $g=\sigma_A \sigma_P = \sigma_P \sigma_{A'}, h=\sigma_B \sigma_P = \sigma_P \sigma_{B'}$, then $gh = \sigma_A \sigma_{B'}$ and, by the properties of the central symmertries, let's see that is the translation that left invariant the class of lines parallel to $r_{AB'}$:

    Note first that $A \neq B'$ necesarily, so $gh$ doesn't fix any point since $\sigma_A, \sigma_{B'}$ do not fix any other point than $A$ and $B'$ respectively. Take $r_{AB'}$ as $r$, then, consider $l \perp_A r$ and $t \perp_{B'}r$, then is:

    $$gh = \sigma_A \sigma_{B'} = \sigma_l \sigma_r \sigma_r \sigma_t = \sigma_l \sigma_t : l,t \perp r$$

    So $gh(r) = r$ and the halfplanes of edge $r$ are invariant sets as we see in the translation sections, so $gh \in T(\textbf{P})$

    <br>

### 4.2.2. The set of the rotations, translations and the identity of the plane is a group.

Since we did see that the composition of two rotations is a rotation or a traslation or the identity and two translations is a translation or the identity, we have only to demonstrate that the composition between a rotation and a translation is either a rotation or a translation.

Take some rotation $\rho \in \mathcal{R}_C$ and some translation $\tau \in T$. Consider $c$ some line left invariant by $\tau$ then we can consider $c' \parallel_C c$ and $a \perp_C c'$. In this context there are lines $t,t' \perp c' : \tau = \sigma_a \sigma_{t'} = \sigma_t \sigma_a$ and $b,b': C \in b,b'$ such $\rho = \sigma_a \sigma_{b'} = \sigma_b \sigma_a$, hence we have:

$$\begin{cases} \rho \tau = \sigma_b \sigma_{t'} \\ \tau \rho = \sigma_{t}\sigma_{b'}\end{cases}$$

Let's note that since $b,b',a$ pass through $C$ and are different lines, they can't be parallel, hence $b,b',t,t'$ are not parallel either (since $t,t'$ are orthogonal to $c'$ just as $a$), then $b\cap t',t \cap b' \neq \varnothing$ and $\rho \tau, \tau \rho$ are rotations of center $b\cap t'$ and $t \cap b'$ respectively since they are a composition of reflextions of non-parallel axis.