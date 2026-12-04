## Question

Exercise 11. An n-th Root
Compute

$$
\lim_{n \to \infty} \sqrt[n]{5^n + 2^n}.
$$

Explain which term dominates and why the transformation looks different from the case of a quotient of polynomials.

## Solution

### 1. Calculation of the Limit

Identify the fastest-growing base inside the n-th root: between 5^n and 2^n, the exponential term 5^n grows much faster as n approaches infinity.

Factor out 5^n from inside the n-th root:

$$
\sqrt[n]{5^n + 2^n} = \sqrt[n]{5^n \left(1 + \frac{2^n}{5^n}\right)} = \sqrt[n]{5^n \left(1 + \left(\frac{2}{5}\right)^n\right)}
$$

Use the radical product property (since all terms are positive, the n-th root of 5^n equals 5):

$$
= \sqrt[n]{5^n} \cdot \sqrt[n]{1 + \left(\frac{2}{5}\right)^n} = 5 \left(1 + \left(\frac{2}{5}\right)^n\right)^{\frac{1}{n}}
$$

Now evaluate the limit as n approaches infinity:

* Because the base 2/5 satisfies 0 strictly less than 2/5 strictly less than 1, the geometric term (2/5)^n converges to 0 as n approaches infinity:

$$
\lim_{n \to \infty} \left(\frac{2}{5}\right)^n = 0
$$

* Consequently, the inner base 1 + (2/5)^n converges to 1 + 0 = 1, while the exponent 1/n converges to 0.
* Since 1^0 is a determinate form equal to 1 (or equivalently, by the Squeeze Theorem, 5 is less than or equal to the n-th root of (5^n + 2^n), which is strictly less than the n-th root of (2 times 5^n) = 5 times 2^(1/n) approaching 5):

$$
\lim_{n \to \infty} \sqrt[n]{5^n + 2^n} = 5 \cdot \lim_{n \to \infty} \left(1 + \left(\frac{2}{5}\right)^n\right)^{\frac{1}{n}} = 5 \cdot 1^0 = 5
$$

### 2. Which Term Dominates

* **The exponential term 5^n dominates.**
* Comparing their ratio confirms how rapidly 5^n outpaces 2^n:

$$
\frac{2^n}{5^n} = \left(\frac{2}{5}\right)^n = (0.4)^n \to 0 \quad \text{as } n \to \infty
$$

* For large n, 2^n adds an exponentially tiny perturbation on top of 5^n, so 5^n + 2^n behaves asymptotically like 5^n alone, and taking the n-th root extracts its base 5.

### 3. Why the Transformation Looks Different from a Quotient of Polynomials

1. **Exponential Growth vs. Power-Law Growth:**
   * In a quotient of polynomials (such as Exercise 1), terms have the form n^k (variable base n, fixed exponent k), so factoring out the dominant term n^p leaves **rational powers** like 1/n or 1/n^2, which decay algebraically to 0.
   * Here, the terms have the form a^n (fixed base a, variable exponent n), so factoring out the dominant exponential 5^n produces a **geometric ratio** (2/5)^n with base strictly less than 1, which decays exponentially to 0.
2. **Extracting an n-th Root vs. Canceling a Common Factor:**
   * In a rational quotient P(n)/Q(n), the dominant power n^p is factored out of both numerator and denominator and **canceled algebraically**, leaving a standard fraction whose limit is computed by arithmetic sum and quotient rules.
   * Here, there is no denominator to cancel against; instead, factoring 5^n out of an **n-th root** extracts the constant base 5 outside the radical (since the n-th root of 5^n equals 5), while compressing the remaining factor 1 + (2/5)^n to the power 1/n, which collapses to 1.
