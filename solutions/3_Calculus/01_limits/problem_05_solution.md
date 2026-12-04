## Question

Exercise 5. The Classical Limit Leading to the Number e
Compute

$$\lim_{n \to \infty} \left(1 + \frac{1}{n}\right)^n.$$

Calculate several values for increasing n and compare the observed behavior with the value of the limit. Explain why a few values do not constitute a proof.

## Solution

### 1. Value of the Classical Limit

By definition (and standard proof via the Monotone Convergence Theorem showing that the sequence is strictly increasing and bounded above by 3), this classical limit equals Euler's number e:

$$\lim_{n \to \infty} \left(1 + \frac{1}{n}\right)^n = e \approx 2.718281828459\dots$$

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
