## Question

Exercise 5. The Classical Limit Leading to the Number e
Compute

$$
\lim_{n \to \infty} \left(1 + \frac{1}{n}\right)^n.
$$

Calculate several values for increasing n and compare the observed behavior with the value of the limit. Explain why a few values do not constitute a proof.

## Solution

### 1. Value of the Classical Limit

By definition (and standard proof via the Monotone Convergence Theorem showing that the sequence is strictly increasing and bounded above by 3), this classical limit equals Euler's number e:

$$
\lim_{n \to \infty} \left(1 + \frac{1}{n}\right)^n = e \approx 2.718281828459\dots
$$

### 2. Numerical Values for Increasing n and Comparison with e

Let $a_n = \left(1 + \frac{1}{n}\right)^n$. Evaluating $a_n$ for progressively larger powers of 10 gives:

| $n$ | Expression $\left(1 + \frac{1}{n}\right)^n$ | Decimal Approximation | Difference $e - a_n$ |
| :--- | :--- | :--- | :--- |
| $1$ | $(1 + 1)^1 = 2$ | $2.000000$ | $0.718282$ |
| $2$ | $\left(1 + \frac{1}{2}\right)^2 = \frac{9}{4}$ | $2.250000$ | $0.468282$ |
| $10$ | $(1.1)^{10}$ | $2.593742$ | $0.124539$ |
| $100$ | $(1.01)^{100}$ | $2.704814$ | $0.013468$ |
| $1\,000$ | $(1.001)^{1000}$ | $2.716924$ | $0.001358$ |
| $10\,000$ | $(1.0001)^{10000}$ | $2.718146$ | $0.000136$ |
| $100\,000$ | $(1.00001)^{100000}$ | $2.718268$ | $0.000014$ |

#### Comparison with the Limit Value

* **Monotonic Approach from Below:** Every calculated term is strictly less than $e \approx 2.718282$, and each increase in $n$ produces a strictly larger value ($a_1 < a_2 < a_{10} < a_{100} < \dots < e$).
* **Slow Algebraic Convergence ($O(1/n)$):** Unlike geometric sequences that converge exponentially fast, the approximation error $e - a_n$ shrinks proportionally to $\frac{e}{2n} \approx \frac{1.359}{n}$. Multiplying $n$ by $10$ yields roughly one additional accurate decimal digit of $e$.
* **Balance of Two Competing Trends:** Inside $\left(1 + \frac{1}{n}\right)^n$, the base $1 + \frac{1}{n}$ decreases toward $1$ while the exponent $n$ increases toward $+\infty$. Neither trend completely overwhelms the other; instead, they balance out at the finite transcendental constant $e$.

### 3. Why a Few Numerical Values Do Not Constitute a Proof

1. **Convergence Governs the Infinite Tail, Not Finitely Many Terms:** By definition, $\lim_{n \to \infty} a_n = L$ requires that for every $\varepsilon > 0$, there exists an index $N$ such that $|a_n - L| < \varepsilon$ holds for **all** integers $n \ge N$. Checking any finite table (even up to $n = 100\,000$) leaves infinitely many indices $n > 100\,000$ unverified.
2. **Finite Samples Cannot Rule Out Delayed Divergence or Different Limits:** A sequence can appear to stabilize over thousands or millions of terms before diverging or drifting to another value. For example:
   * Partial sums of the harmonic series $H_n = \sum_{k=1}^n \frac{1}{k}$ grow so slowly ($H_{100\,000} \approx 12.09$) that finite inspection looks bounded, yet $H_n \to +\infty$.
   * A modified sequence such as $b_n = \left(1 + \frac{1}{n}\right)^n + \frac{n}{10^{100}}$ agrees with $a_n$ to nearly $100$ decimal places throughout the entire table above, yet $b_n \to +\infty$ as $n \to \infty$.
3. **Inability to Identify the Exact Value $e$ or Prevent Machine Rounding Errors:** Numerical decimals alone cannot distinguish $e \approx 2.7182818\dots$ from nearby rational or algebraic approximations (such as $2.718282$), and evaluating $\left(1 + \frac{1}{n}\right)^n$ on a computer for very large $n$ eventually suffers from floating-point underflow (rounding $1 + 1/n$ to $1$ and outputting $1^n = 1$). Only an analytical proof—such as expanding via the Binomial Theorem and applying the Monotone Convergence Theorem—proves both convergence and the exact limit $e$.
