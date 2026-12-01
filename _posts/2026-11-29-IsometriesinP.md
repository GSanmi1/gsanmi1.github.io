---
layout: post
title: "Isometries of the plane."
subtitle: "Invariants subsets, Reflexions, Translations, Rotations, "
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

In this chapter we are going to approach isometries of $\textbf{P}$ in a fenomenologic way, this is, distinguishing between them by means of their effects on points in the plane.

We will say that is suggestionable to keep in mind that isometries formalize the idea of "move" following the logical structure of the geometry.

<br>

# 2. Preliminaries.

## 2.1. Definition 3.1: Fixed point and Invariant subset.

Let be $\mathcal{M}$ a non-empty set and $\phi \in \mathcal{M}^\mathcal{M}$, then we say that:

- $P \in \mathcal{M}$ is a fixed point by $\phi$ if $\phi(P) = P$.
- $D \subset \mathcal{M}$ is an invariant subset by $\phi$ if $\phi(D) =D$.

Observe that to be a fixed subset is not required to fix al the elements of the set. For example, an axis reflection do fix any point of his axis and do fix any orthogonal line to the axis but it do not fix any point of the orthogonal line out of the axis, it is translated in the same lane but in the other half-plane at the same distance to the axis that the original point.

![axis](/assets/images/Maths/Geometry/axis.png)

<br>

As an example of the use of this terminology, in the post before (point $6.1$ ,Theorem $2.18$) we did see that isometries of the plane fixs lines or segments.

<br>

## 2.2. Isometries and fixed lines.

Let's see a special case in which fixed points and fixed sets relate between them. We did say before that this two notions are not related in a direct way adn we use the reflexion to ilustrate it an isometry that fix a set do not necesarily fix each point of the set.

We are gonna see now that **any isometry that fix two points of a line necesarily fix the line it self as a set and any other point of the line by the way**, we will say that it strictly fix the line. Quicly, let be $g \in Isom(\textbf{P})$, a line $r$ and $A,B \in r : A \neq B \wedge g(A) = A \wedge g(B) = B$, then $\forall X(X \in r \implies g(X) = X)$. 

<br>

Observe that this is an immediate consecuence from the fact that the lines (and by the lines we mean any point of a line) are enterely determinated by two of his points, hence: $\forall \text{ line } r \forall A,B ([A,B \in r \wedge A \neq B]\implies r = r_{AB})$, then:

$$\forall g \in Isom(\textbf{P})(g(A)=A \wedge g(B) = B \implies g(r) = g(r_{AB}) = r_{g(A)g(B)} =r_{AB})$$

So $g$ fix $r$ in this conditions. 

Now, consider $X$, we do know that in $r$ for any $t \in \mathbb{R}$ exists exactly one point $X \in r : d(A,X) = \|t\|$ and $d(X,B) = \|t - d(A,B)\|$ (exercise $9.6$). Then, observe that by above is $g(X) \in r$ and $g(X)$ satisfy:

$$\begin{cases}d(X,A) = d(g(X),g(A)) = d(g(X),A) \\ d(X,B) = d(g(X),g(B)) = d(g(X),B) \end{cases}$$

Then, since the point in $r$ satisfying the conditions is unique, it must be $g(X) = X$ as we wanted to demonstrate.

<br>

## 2.3. Definition 3.3: Equivalence relation of conjugate isometries.

We are going to present the notion of conjugate isometries which formalizes the equivalence between isometries neglecting perspectives.

<br>

First, let be $g,g'\in Isom(\textbf{P})$, then we say that:

$$g, g' \text{ are conjugates } (g \simeq g') \iff \exists h \in Isom(\textbf{P}) : g' = h \circ g \circ h^{-1}$$

Then, the notion is easy to read; $g$ and $g'$ produces the same movement in $\textbf{P}$ considering a context comming from a third part $h$. So $g'$ performs as $g$ applying $h$ and then undoing it. 

The most intuitive form of seeing it, is as if $h$ is a "perspective", other observer, other reference system. This way, $g$ and $g'$ are the same transformation over $\textbf{P}$ despite perspective.

<br>

![congruent](/assets/images/Maths/Geometry/congruent.png)

<br>

Let's see that is a equivalent relation:

- $g \simeq g$ since $g = id \circ g \circ id$.
- $g \simeq g' \implies  g' \simeq g$ since $g' = h \circ g \circ h^{-1} \iff h^{-1} \circ g' \circ h = g$. 

    Remeber that $h \in Isom(\textbf{P}) \implies (h^{-1} \in Isom(\textbf{P}) \wedge h = (h^{-1})^{-1})$

- $g \simeq g' \wedge g' \simeq g'' \implies g \simeq g''$, is a consecuence from the fact that isometries composition form isometries any time aswell and that $(Isom(\textbf{P}),\circ)$ is a group:

    $$g'' = h \circ g' \circ h^{-1} = h' \circ (h \circ g \circ h^{-1}) \circ (h')^{-1} = (h' \circ h) \circ  g \circ (h^{-1} \circ (h')^{-1})$$

    <br>

Then, isometries are a equivalence relation we let us to divide $Isom(\textbf{P})$ in a finite number of types of isometries.

<br>

## 2.4. Theorem 3.4. Conjugate isometries preserve fixed structures.

In order to finish the notion of conjugate isometries, let's see that conjugate isometries preserves the fixed structutes. Let be $g,g' \in Isom(\textbf{P}) : g \simeq g'$, then, if $g(X) = X \implies g'(X) = h (g(h^{-1}(X))) = h(h^{-1}(X)) = X$ and this applies to invariant subsets and fixed points.

<br>

Thus, we can say that:

- $X$ is a fixed point by $g'$ only iff $h^{-1}(P)$ is a fixed point of $g$.
- $D$ is an invariant subset by $g'$ iff $h^{-1}(D)$ is an invariant subset by $g$.

    <br>

# 3. Isometries of the plane.

## 3.1. Reflexions.

We are now going to recall the fundamental properties of the axial reflexion. Let be $r$ a line of the plane, then the axial reflexion of axis $r$, $\sigma_r$ has the following properties:

- Fix each point of the axis: $\forall X( X \in r \implies \sigma_r(X) = X)$.
- The composition with himself gives the identity: $\sigma_r \circ \sigma_r = id$.
- Exchanges the half-planes of the axis: $\sigma_r(H^i) = H^j : i,j \in \Set{1,2} \wedge i \neq j$.
- The image of any point through the reflexion is in a orthogonal line with the original point whose midpoint lies in the axis:

    $$\forall X(r_{X\sigma_r(X)}\perp r \wedge mid[X,\sigma_r(X)] \in r)$$

An isometry with this all four properties is called reflexion of axis $r$ and is uniquely determined by $r$.

<br>

## 3.2. Theorem 3.6. Characterization of the isometry fixing two points.

We are going to see that an isometry that fix two points is an axis reflexion or the identity. Formally:

$$\forall g \in Isom(\textbf{P}) \forall A,B: A\neq B \ \Big([g(A) = A \wedge g(B)=B] \implies [g=\sigma_{r_{AB}} \oplus g = id_\textbf{P}]\Big)$$

Note immediately that, by $2.2$ is $g(X) = X \quad \forall X \in r$, then the solution is to find what $g$ does with any $Y \in \textbf{P} - r$. Observe that, let be $l \perp r : Y \in l$, then $g(M) = M \in r \cap l$ and, since orthogonality is also preserved by isometries, $g(l)$ is the orthogonal line to $r$ at $M$, hence $g(l) = l$, then $g(Y) \in l : d(g(Y),M) = d(Y,M)$, in this context it can only be, by the distance of $g(Y)$ to $Y$ and $mid[g(Y),Y]$, $g(Y)=Y$ or $g(Y)=\sigma_r(Y)$.

Note that $\sigma_r(Y)$ swap half-planes and $id$ do not, it can only be $g(Y)=Y \quad \forall Y \in \textbf{P} -r$ or $g(Y) = \sigma_r(Y) \quad \forall Y \in \textbf{P} - r$. 

<br>

## 3.3. Corolary 3.7: Distinction between isometries of the plane.

As an immediate consecuence of the theorem before:

$$\forall g \in Isom(\textbf{P}) \forall A_1,A_2,A_3: \neg Al(A_1,A_2,A_3) \big(g(A_i) = A_i \quad i=1,2,3 \implies g = id_{\textbf{P}}\big)$$

Then, we state a criteria to say whether two isometries are in fact the same:

$$\forall g,h \in Isom(\textbf{P}) \forall A_1,A_2,A_3 : \neg Al(A_1,A_2,A_3)\big(g = h \iff  g \circ h^{-1}(A_i)=A_i \quad i=1,2,3\big)\iff$$

$$\iff \forall g,h \in Isom(\textbf{P}) \forall A_1,A_2,A_3 : \neg Al(A_1,A_2,A_3)\big(g \neq h \iff  \exists i \in \Set{1,2,3} : g \circ h^{-1}(A_i) \neq A_i\big)$$

Then, we would say that two isometries of the plane are the same (or different) when do and undo using one at each do not return to the same point for at least one point.

<br>

## 3.4. Rotation and Traslations.



<br>