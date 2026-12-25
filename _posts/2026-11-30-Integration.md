---
layout: post
title: "Integration"
subtitle: "Antiderivatives. Indefinite Integral. Areas. Definite Integral. FTC. NCT."
date: 2026-11-30 09:00:00 +0000
categories: ['Cálculo']
tags: ['Maths']
author: German Sanmi
subject: preliminary-calculus
lang: en
---

# 0. Index.



<br>

# 1. Introduction.

In this section we are gradually aproximate to integration methods. We will start by presenting the antiderivates and relating it with the indefinite integral and then with the definite integral and several integration methods.

<br>

# 2. Antiderivatives.

## 2.1. Definition.

The antiderivative is known as the inverse differentiation process. This is, a function $F \in B^A$ is an *antiderivative* of the function $f \in B^A$ if:

$$F'(x) = f(x) \quad \forall x \in A$$

<br>

## 2.2. General Form of an Antiderivate.

Let $f \in B^A$ and $F \in B^A$ his antiderivative. Then:

- For each constant $C$, $F+C \in B^A$ is also an antiderivative of $f$. This comes from the fact that constants functions has a $0$ value when are differentiated.

- If $G$ is an antiderivative of $f$ over $A$, then $\exists C \in A : G = F + C$.

In other words, the general form of the antiderivatives is $F(x) +C$.

<br>

# 3. Indefinite Integrals.

## 3.1. Definition.

Indefinite Integrals are, at first, other kind of notation for the antiderivative of a function. This is, let be $f \in B^A$ and $F \in B^A$, his derivative then:

$$\int f(x) dx = F(x) + C$$

The simbol $\int$ is called integral, and $\int f(x)dx$ is called the indefinite integral of $f$, where $f(x)$ is the integrand and $dx$ is the variable of integration.

<br>

## 3.2. Properties of indefinite integrals.



### 3.2.1. Integration rules.

The indefinite integral is defined as the inverse of differentiation, so its basic rules are differentiation rules read backwards, meaning that, the integration (the process of antidifferentiation) can be summarized in the following table:

| Function | Antiderivative | Valid for |
|:---|:---|:---|
| $x^{n}$, with $n \in \mathbb{Z}$, $n \neq -1$ | $\dfrac{x^{n+1}}{n+1}$ | $x \in \mathbb{R}$ if $n \geq 0$; $x \neq 0$ if $n \leq -2$ |
| $x^{a}$, with $a \in \mathbb{R}$, $a \neq -1$ | $\dfrac{x^{a+1}}{a+1}$ | $x > 0$ |
| $\dfrac{1}{x}$ | $\ln\lvert x\rvert$ | $x \neq 0$ |
| $e^{x}$ | $e^{x}$ | $x \in \mathbb{R}$ |
| $a^{x}$, with $a > 0$, $a \neq 1$ | $\dfrac{a^{x}}{\ln a}$ | $x \in \mathbb{R}$ |
| $\sin x$ | $-\cos x$ | $x \in \mathbb{R}$ |
| $\cos x$ | $\sin x$ | $x \in \mathbb{R}$ |
| $\dfrac{1}{\cos^{2} x} = 1 + \tan^{2} x$ | $\tan x$ | $\cos x \neq 0$ |
| $\dfrac{1}{\sin^{2} x} = 1 + \cot^{2} x$ | $-\cot x$ | $\sin x \neq 0$ |
| $\dfrac{1}{\sqrt{1 - x^{2}}}$ | $\arcsin x$, or $-\arccos x$ | $\lvert x\rvert < 1$ |
| $\dfrac{1}{1 + x^{2}}$ | $\arctan x$ | $x \in \mathbb{R}$ |
| $\sinh x$ | $\cosh x$ | $x \in \mathbb{R}$ |
| $\cosh x$ | $\sinh x$ | $x \in \mathbb{R}$ |

<br>

### 3.2.2. Integration process.

In the other hand, some integration properties can be read through the differentiation as well:

| Rule | Derivative identity | Integral identity | Requirement |
|:---|:---|:---|:---|
| Linearity | $(\alpha F + \beta G)' = \alpha F' + \beta G'$ | $\int (\alpha f + \beta g)\,dx = \alpha \int f\,dx + \beta \int g\,dx$ | $F' = f$ and $G' = g$ |
| Product → integration by parts | $(uv)' = u'v + uv'$ | $\int u v'\,dx = uv - \int u' v\,dx$ | $u$, $v$ differentiable; $u'v$ has an antiderivative |
| Chain → substitution | $(F \circ g)' = (F' \circ g) \cdot g'$ | $\int f(g(x))\,g'(x)\,dx = F(g(x)) + C$ | $g$ differentiable on an interval $I$; $F' = f$ on an interval containing $g(I)$ |
| Inverse function | $(f^{-1})' = \dfrac{1}{f' \circ f^{-1}}$ | $\int f^{-1}(y)\,dy = y f^{-1}(y) - F(f^{-1}(y)) + C$ | $f$ differentiable on an interval $I$, $f' \neq 0$; $F' = f$; valid on $f(I)$ |
| Logarithmic derivative | $(\ln\lvert g\rvert)' = \dfrac{g'}{g}$ | $\int \dfrac{g'(x)}{g(x)}\,dx = \ln\lvert g(x)\rvert + C$ | $g$ differentiable, $g(x) \neq 0$ |

<br>

# 4. The definite integral: approximating areas.

## 4.1. Riemann sum. Area under the curve.

Let $f(x)$ be defined on a closed interval $[a, b]$ and let $P$ be a regular partition of $[a, b]$. Let $\Delta x$ be the width of each subinterval $[x_{i-1}, x_i]$ and for each $i$, let $x_i^*$ be any point in $[x_{i-1}, x_i]$. A **Riemann sum** is defined for $f(x)$ as

$$\sum_{i=1}^{n} f(x_i^*)\Delta x$$


Then, we call to the area under the curve of $f$ in $[a,b]$ to

$$\lim_{n \to \infty}\sum_{i=1}^{n} f(x_i^*)\Delta x$$

<br>

## 4.2. Definite integral.

### 4.2.1. Definition.

If $f(x)$ is a function defined on an interval $[a, b]$, the **definite integral** of $f$ from $a$ to $b$ is given by

$$\int_a^b f(x)\,dx = \lim_{n \to \infty} \sum_{i=1}^{n} f(x_i^*)\,\Delta x, \tag{5.8}c$$

provided the limit exists. 

If this limit exists, the function $f(x)$ is said to be integrable on $[a, b]$, or is an **integrable function**.

Observe then that the properties of the definite integral comes from the merged properties of the limits and the summatories.

<br>

### 4.2.2. Integration and Continuity.

If $f$ is continuous in $[a,b]$, then $f$ is integrable on $[a,b]$.

Functions that are not continuous on may still be integrable, depending on the nature of the discontinuities. For example, functions continuous on a closed interval, apart from a finite number of jump discontinuities, are integrable. 

<br> 

### 4.2.3. Definite Integral and Net-Signed and Total Area.

Let $f(x)$ be an integrable function defined on an interval $[a, b]$. Let $A_1$ represent the area between $f(x)$ and the $x$-axis that lies *above* the axis and let $A_2$ represent the area between $f(x)$ and the $x$-axis that lies *below* the axis. Then, the **net signed area** between $f(x)$ and the $x$-axis is given by

$$\int_a^b f(x)\,dx = A_1 - A_2$$

The **total area** between $f(x)$ and the $x$-axis is given by

$$\int_a^b |f(x)|\,dx = A_1 + A_2$$

<br>
