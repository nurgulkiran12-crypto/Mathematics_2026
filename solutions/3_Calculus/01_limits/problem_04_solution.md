## Question

Exercise 4. Powers and Oscillation
Analyze

$$
\left(\frac{2}{3}\right)^n,
$$

$$
\left(\frac{3}{2}\right)^n,
$$

$$
(-1)^n,
$$

$$
\frac{(-1)^n}{n}.
$$

For each sequence, describe the type of behavior and justify your answer.

## Solution

### 1. First Sequence: Geometric Decay to Zero

$$
a_n = \left(\frac{2}{3}\right)^n
$$

* **Type of Behavior:** **Convergent** (monotonically decreasing toward 0).
* **Justification:** This is a geometric sequence of the form r^n with base r = 2/3. Because the absolute value of the ratio satisfies |r| = 2/3 strictly less than 1, multiplying by 2/3 at each step shrinks the magnitude of the terms exponentially toward 0:

$$
\lim_{n \to \infty} \left(\frac{2}{3}\right)^n = 0
$$

---

### 2. Second Sequence: Unbounded Geometric Growth

$$
b_n = \left(\frac{3}{2}\right)^n
$$

* **Type of Behavior:** **Divergent to +infinity** (monotonically increasing without bound).
* **Justification:** This is a geometric sequence of the form r^n with base r = 3/2. Because the base satisfies r = 3/2 strictly greater than 1 (or equivalently r = 1 + 1/2), each step multiplies the previous term by 1.5, so the terms grow exponentially without any upper bound:

$$
\lim_{n \to \infty} \left(\frac{3}{2}\right)^n = +\infty
$$

---

### 3. Third Sequence: Bounded Non-Convergent Oscillation

$$
c_n = (-1)^n
$$

* **Type of Behavior:** **Divergent by oscillation** (bounded, alternating between two distinct values).
* **Justification:** The sequence alternates endlessly between -1 for odd indices and +1 for even indices:

$$
c_{2k} = (-1)^{2k} = 1, \quad c_{2k+1} = (-1)^{2k+1} = -1
$$

Because the even-indexed subsequence converges to 1 while the odd-indexed subsequence converges to -1 (two different limits), the sequence does not approach a single limit and therefore diverges:

$$
\lim_{n \to \infty} (-1)^n \text{ does not exist.}
$$

---

### 4. Fourth Sequence: Damped Oscillation Converging to Zero

$$
d_n = \frac{(-1)^n}{n}
$$

* **Type of Behavior:** **Convergent** (damped oscillation approaching 0 from both sides).
* **Justification:** Although the numerator (-1)^n alternates signs between -1 and +1, dividing by n forces the amplitude 1/n to shrink to 0 as n grows large. Formally, for every n greater than or equal to 1, the sequence is trapped between two bounds:

$$
-\frac{1}{n} \le \frac{(-1)^n}{n} \le \frac{1}{n}
$$

Since both the lower bound -1/n and the upper bound 1/n converge to 0 as n approaches infinity, the Squeeze Theorem guarantees that:

$$
\lim_{n \to \infty} \frac{(-1)^n}{n} = 0
$$

### 5. Summary Comparison

* **Geometric sequences r^n** converge to 0 when |r| is strictly less than 1, diverge to +infinity when r is strictly greater than 1, and oscillate without converging when r = -1.
* **Alternating signs alone do not prevent convergence:** (-1)^n diverges because its oscillation amplitude remains fixed at 1, whereas (-1)^n / n converges to 0 because its oscillation amplitude 1/n decays to 0.
