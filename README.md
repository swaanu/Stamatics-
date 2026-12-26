# Constructing the Real Numbers

**Stamatics 2024 · Project I**

The sequence $1, 1.4, 1.41, 1.414, \ldots$ gets arbitrarily close to $\sqrt{2}$. Every term is rational, yet its limit lies outside the rational numbers. How can we describe that limit using only rationals?

## From approximations to real numbers

A **Cauchy sequence** gives us a way to describe the approximation without naming its limit. For any tolerance we choose, all sufficiently late terms must lie within that tolerance of one another.

Different sequences can still describe the same number. For example, $0.9, 0.99, 0.999, \ldots$ and the constant sequence $1, 1, 1, \ldots$ approach each other. The construction groups two rational Cauchy sequences together whenever

$$
(x_n) \sim (y_n) \quad \Longleftrightarrow \quad \lim_{n \to \infty} |x_n-y_n| = 0.
$$

Each equivalence class represents one real number. The set of all these classes gives $\mathbb{R}$.

## Reading guide

1. [Construction notes](contructing_r.pdf) introduce convergence, Cauchy sequences, and the equivalence relation.
2. [Exercise sheet](exercises-1.pdf) covers Bézout’s lemma, group identities, metrics, and fields. Exercise 6 returns to the construction above.
3. [Worked solutions](Stamatics%20.pdf) contain proofs and working notes for selected exercises, including cancellation in groups and equivalence of sequences.
