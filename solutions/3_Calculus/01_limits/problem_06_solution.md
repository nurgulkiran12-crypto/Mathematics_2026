## Question

Exercise 6. From a Sequence to a Function — Limit at Infinity
Compute

$$\lim_{x \to \infty} \frac{3x^2 - x + 1}{5x^2 + 4x - 2}.$$

Compare the method with Exercise 1. Explain what changes when moving from n to a real variable x, and what stays the same.

## Solution

### 1. Calculation of the Limit

Factor out the highest power of x (which is x^2) from both the numerator and the denominator:

$$\lim_{x \to \infty} \frac{3x^2 - x + 1}{5x^2 + 4x - 2} = \lim_{x \to \infty} \frac{x^2 \left(3 - \frac{1}{x} + \frac{1}{x^2}\right)}{x^2 \left(5 + \frac{4}{x} - \frac{2}{x^2}\right)}$$

For all x strictly greater than 0, cancel the common factor x^2:

$$= \lim_{x \to \infty} \frac{3 - \frac{1}{x} + \frac{1}{x^2}}{5 + \frac{4}{x} - \frac{2}{x^2}}$$

As x approaches infinity, every reciprocal power term vanishes:

$$\lim_{x \to \infty} \frac{1}{x} = 0, \quad \lim_{x \to \infty} \frac{1}{x^2} = 0, \quad \lim_{x \to \infty} \frac{4}{x} = 0, \quad \lim_{x \to \infty} \frac{2}{x^2} = 0$$

Apply the quotient and sum laws for limits:

$$= \frac{3 - 0 + 0}{5 + 0 - 0} = \frac{3}{5}$$

### 2. Comparison with Exercise 1

In Exercise 1, we evaluated the discrete sequence limit:

$$\lim_{n \to \infty} \frac{4n^2 - 3n + 1}{2n^2 + 5n - 7} = \frac{4}{2} = 2$$

#### What Stays the Same

1. **Identical Algebraic Technique:** In both cases, we factor out the highest power of the variable (n^2 for the sequence, x^2 for the rational function), cancel it from the numerator and denominator, and use the fact that negative powers (1/n, 1/n^2 and 1/x, 1/x^2) converge to 0.
2. **Dominance of Highest-Degree Terms:** In both settings, lower-degree linear and constant terms become asymptotically negligible relative to the leading quadratic terms, so the limit is determined solely by the ratio of the leading coefficients (3/5 here, 4/2 = 2 in Exercise 1).
3. **Limit Laws:** Sum, difference, product, and quotient laws for limits apply in the exact same way when the denominator's limit is nonzero.

#### What Changes When Moving from n to a Real Variable x

1. **Domain (Discrete vs. Continuous):** The index n takes only discrete positive integer values (n = 1, 2, 3, ...), whereas x ranges continuously over all sufficiently
