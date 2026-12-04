## Question

Exercise 2. Different Growth Rates
Compute

$$\lim_{n \to \infty} \frac{3n + 1}{n^2 + 4},$$

$$\lim_{n \to \infty} \frac{2n^3 - n}{5n^2 + 1}.$$

Compare the two cases and formulate a general observation about the degrees of the polynomials in the numerator and denominator.

## Solution

### 1. First Limit: Denominator Grows Faster

$$\lim_{n \to \infty} \frac{3n + 1}{n^2 + 4}$$

Factor out the highest power of n from the denominator (which is n^2) in both the numerator and the denominator:

$$\lim_{n \to \infty} \frac{n^2 \left(\frac{3}{n} + \frac{1}{n^2}\right)}{n^2 \left(1 + \frac{4}{n^2}\right)} = \lim_{n \to \infty} \frac{\frac{3}{n} + \frac{1}{n^2}}{1 + \frac{4}{n^2}}$$

As n approaches infinity, the reciprocal terms 3/n, 1/n^2, and 4/n^2 all approach 0:

$$= \frac{0 + 0}{1 + 0} = \frac{0}{1} = 0$$

### 2. Second Limit: Numerator Grows Faster

$$\lim_{n \to \infty} \frac{2n^3 - n}{5n^2 + 1}$$

Factor out the highest power of n from the denominator (which is n^2) in both the numerator and the denominator:

$$\lim_{n \to \infty} \frac{n^2 \left(2n - \frac{1}{n}\right)}{n^2 \left(5 + \frac{1}{n^2}\right)} = \lim_{n \to \infty} \frac{2n - \frac{1}{n}}{5 + \frac{1}{n^2}}$$

Inspect the asymptotic behavior as n approaches infinity:

* The numerator 2n - 1/n grows without bound toward positive infinity (+infinity).
* The denominator 5 + 1/n^2 approaches the finite positive constant 5.

Dividing an unboundedly growing positive quantity by a positive constant yields:

$$= +\infty$$

### 3. Comparison of the Two Cases

* **Case 1 (Degree 1 over Degree 2):** The numerator grows linearly (n^1) while the denominator grows quadratically (n^2). Because n^2 outpaces n^1 as n grows large, the denominator dominates and pulls the quotient down to **0**.
* **Case 2 (Degree 3 over Degree 2):** The numerator grows cubically (n^3) while the denominator grows quadratically (n^2). Because n^3 outpaces n^2 by an extra factor of n, the numerator dominates and drives the quotient to **+infinity**.

### 4. General Observation on Polynomial Degrees

For any rational sequence defined by polynomials

$$a_n = \frac{P(n)}{Q(n)} = \frac{a_p n^p + \dots + a_0}{b_q n^q + \dots + b_0} \quad (a_p \neq 0,\ b_q \neq 0),$$

where p is the degree of the numerator and q is the degree of the denominator, the limit as n
