## Question

Exercise 1. Dominant Terms in a Sequence
Compute

$$
\lim_{n \to \infty} \frac{4n^2 - 3n + 1}{2n^2 + 5n - 7}.
$$

Explain why the highest-degree terms determine the result.

## Solution

### 1. Calculation of the Limit

Factor out the highest-degree power of n (which is n^2) from both the numerator and the denominator:

$$
\lim_{n \to \infty} \frac{4n^2 - 3n + 1}{2n^2 + 5n - 7} = \lim_{n \to \infty} \frac{n^2 \left(4 - \frac{3}{n} + \frac{1}{n^2}\right)}{n^2 \left(2 + \frac{5}{n} - \frac{7}{n^2}\right)}
$$

For all n greater than 0, cancel the common factor n^2:

$$
= \lim_{n \to \infty} \frac{4 - \frac{3}{n} + \frac{1}{n^2}}{2 + \frac{5}{n} - \frac{7}{n^2}}
$$

As n approaches infinity, every term with a positive power of n in the denominator vanishes:

$$
\lim_{n \to \infty} \frac{3}{n} = 0, \quad \lim_{n \to \infty} \frac{1}{n^2} = 0, \quad \lim_{n \to \infty} \frac{5}{n} = 0, \quad \lim_{n \to \infty} \frac{7}{n^2} = 0
$$

Apply the quotient and sum laws for limits:

$$
= \frac{4 - 0 + 0}{2 + 0 - 0} = \frac{4}{2} = 2
$$

### 2. Why the Highest-Degree Terms Determine the Result

* **Asymptotic Dominance of Leading Powers:** As n grows arbitrarily large, n^2 grows asymptotically much faster than the lower-degree linear term n and the constant term 1.
* **Negligible Relative Contribution:** Dividing every term by n^2 measures each term's size relative to the leading quadratic growth rate. The lower-degree ratios (-3/n, 1/n^2, 5/n, and -7/n^2) shrink toward 0 as n grows without bound, meaning their relative contribution becomes negligible compared to 4n^2 and 2n^2.
* **Ratio of Leading Coefficients:** Because the numerator and denominator share the same highest degree (degree 2), the n^2 factors cancel completely, leaving only the ratio of their leading coefficients:

$$
\frac{4n^2}{2n^2} = \frac{4}{2} = 2
$$
