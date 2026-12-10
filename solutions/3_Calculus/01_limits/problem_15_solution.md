## Question

Exercise 15. Observation Versus Proof
Choose one sequence and one function from this set. For the sequence, compute several values for increasingly large n. For the function, prepare a table of values with arguments approaching the limit point from the left and right. Sketch the behavior of both objects.

Compare the observation with the analytical result and explain why a finite number of calculations or a sketch does not constitute a proof that the limit exists.

## Solution

### 1. Chosen Sequence and Numerical Observation (From Exercise 1)

Choose the rational sequence from Exercise 1:

$$
a_n = \frac{4n^2 - 3n + 1}{2n^2 + 5n - 7}
$$

#### Table of Values for Increasingly Large n

| $n$ | Exact Fraction | Decimal Approximation | Distance to Analytical Limit $\lvert a_n - 2 \rvert$ |
| :--- | :--- | :--- | :--- |
| $5$ | $\frac{100 - 15 + 1}{50 + 25 - 7} = \frac{86}{68}$ | $1.264706$ | $0.735294$ |
| $10$ | $\frac{400 - 30 + 1}{200 + 50 - 7} = \frac{371}{243}$ | $1.526749$ | $0.473251$ |
| $100$ | $\frac{39\,701}{20\,493}$ | $1.937296$ | $0.062704$ |
| $1\,000$ | $\frac{3\,997\,001}{2\,004\,993}$ | $1.993524$ | $0.006476$ |
| $10\,000$ | $\frac{399\,970\,001}{200\,049\,993}$ | $1.999350$ | $0.000650$ |

* **Numerical Observation:** As $n$ grows by powers of $10$, the sequence values $a_n$ climb steadily toward $2$ from below, and the error $\lvert a_n - 2 \rvert$ shrinks roughly by a factor of $10$ at each step (behaving like $\frac{6.5}{n}$).

---

### 2. Chosen Function and Numerical Observation (From Exercise 7)

Choose the rational function with a removable discontinuity at $x = 3$ from Exercise 7:

$$
f(x) = \frac{x^2 - 4x + 3}{x - 3} \quad (x \neq 3)
$$

#### Table of Values Approaching $x = 3$ from the Left and Right

| Approach Side | $x$ | Numerator $x^2 - 4x + 3$ | Denominator $x - 3$ | $f(x)$ |
| :--- | :--- | :--- | :--- | :--- |
| **Left ($x \to 3^-$)** | $2.9$ | $-0.19$ | $-0.1$ | $1.9000$ |
| **Left ($x \to 3^-$)** | $2.99$ | $-0.0199$ | $-0.01$ | $1.9900$ |
| **Left ($x \to 3^-$)** | $2.999$ | $-0.001999$ | $-0.001$ | $1.9990$ |
| **Left ($x \to 3^-$)** | $2.9999$ | $-0.00019999$ | $-0.0001$ | $1.9999$ |
| **Limit Point** | **$3$** | **$0$** | **$0$** | **Undefined** |
| **Right ($x \to 3^+$)** | $3.0001$ | $0.00020001$ | $0.0001$ | $2.0001$ |
| **Right ($x \to 3^+$)** | $3.001$ | $0.002001$ | $0.001$ | $2.0010$ |
| **Right ($x \to 3^+$)** | $3.01$ | $0.0201$ | $0.01$ | $2.0100$ |
| **Right ($x \to 3^+$)** | $3.1$ | $0.21$ | $0.1$ | $2.1000$ |

* **Numerical Observation:** Both from the left ($1.9 \to 1.99 \to 1.999 \to 1.9999$) and from the right ($2.1 \to 2.01 \to 2.001 \to 2.0001$), the outputs cluster tightly around $y = 2$, even though $f(3)$ itself is undefined.

---

### 3. Comparison with the Analytical Results

1. **Sequence Comparison (Exercise 1):**
   * **Analytical Result:** Factoring out $n^2$ proved $\lim_{n \to \infty} \frac{4n^2 - 3n + 1}{2n^2 + 5n - 7} = \frac{4}{2} = 2$.
   * **Comparison:** The table confirms this exact limit visually and numerically: $a_n$ approaches the horizontal line $y = 2$ asymptotically from below without ever crossing it for large $n$.
2. **Function Comparison (Exercise 7):**
   * **Analytical Result:** Factoring $(x^2 - 4x + 3) = (x - 1)(x - 3)$ and canceling $(x - 3)$ for $x \neq 3$ proved $\lim_{x \to 3} f(x) = \lim_{x \to 3} (x - 1) = 2$.
   * **Comparison:** The table matches the line $y = x - 1$ punctured at $(3, 2)$: for every $x \neq 3$, $f(x)$ equals $x - 1$, so inputs at distance $\delta$ from $3$ produce outputs at exact distance $\delta$ from $2$.

---

### 4. Why Finite Calculations or a Sketch Do Not Constitute a Proof

1. **Infinitely Many Unchecked Inputs Remain:**
   * A limit statement ($\lim_{n \to \infty} a_n = L$ or $\lim_{x \to c} f(x) = L$) is a universal claim about **all** $n \ge N$ or **all** real numbers $x$ in an entire punctured interval $0 < \lvert x - c \rvert < \delta$.
   * Evaluating $5$, $10$, or even $1\,000\,000$ points leaves infinitely many indices $n$ (or infinitely many real numbers $x$ between the sampled points and the target $c$) completely unverified.
2. **Deceptive Delayed Divergence or Hidden Oscillation:**
   * **For sequences:** A sequence can appear to converge for millions of terms before diverging. For instance, $b_n = a_n + \frac{n}{10^{50}}$ matches $a_n$ to more than $40$ decimal places across the entire table above, yet $\lim_{n \to \infty} b_n = +\infty$.
   * **For functions:** Sampling a grid of points such as $x = 3 \pm 10^{-k}$ ($k = 1, 2, 3, 4$) can miss rapid oscillations occurring between sample points. For example, $g(x) = (x - 1) + \sin\left(\frac{\pi}{x - 3}\right)$ evaluates to $x - 1$ at every point $x = 3 \pm 10^{-k}$ (because $\sin(\pm 10^k \pi) = 0$), producing the **exact same table** as above while actually oscillating between $1$ and $3$ and having **no limit** at $x = 3$.
3. **Finite Resolution of Graphs and Floating-Point Arithmetic:**
   * Any hand-drawn or computer-generated sketch has finite pixel or ink thickness; it cannot resolve behavior inside arbitrarily tiny neighborhoods around $x = 3$ or beyond the right edge of the axes as $n \to \infty$, nor can it visually distinguish a single missing point (open circle at $(3, 2)$) from a filled point without symbolic proof.
   * Similarly, finite-precision calculators suffer from catastrophic cancellation near $0/0$ (as $x \to 3$, both $x^2 - 4x + 3$ and $x - 3$ lose significant digits). Only an algebraic transformation and limit laws guarantee that the limit exists and equals $2$.

---

### 5. Task-Specific Sketches

![Exercise 15 Sketches](exercise15_observation_vs_proof.svg)
