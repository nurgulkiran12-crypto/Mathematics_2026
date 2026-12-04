## Question

Exercise 12. Exponential Function Limit
Compute

$$
\lim_{x \to 0} (1 + 3x)^{1/x}.
$$

Connect the result with the limit from Exercise 5 and show the appropriate transformation.

## Solution

### 1. Indeterminate Form Check

As x approaches 0:

* The base 1 + 3x approaches 1 + 3(0) = 1.
* The exponent 1/x diverges to +infinity (as x approaches 0 from the right) or -infinity (as x approaches 0 from the left).

This produces the classical exponential indeterminate form of type 1^infinity.

### 2. Transformation Connecting to the Limit for e (Exercise 5)

Recall the fundamental Euler limit from Exercise 5:

$$
\lim_{n \to \infty} \left(1 + \frac{1}{n}\right)^n = e,
$$

which generalizes to any continuous real variable t approaching +infinity or -infinity (or equivalently, setting u = 1/t approaching 0):

$$
\lim_{t \to \pm\infty} \left(1 + \frac{1}{t}\right)^t = e \quad \Longleftrightarrow \quad \lim_{u \to 0} (1 + u)^{1/u} = e.
$$

To match the structure (1 + u)^(1/u), introduce the substitution:

$$
u = 3x
$$

* As x approaches 0, the new variable u = 3x also approaches 0 (and u is nonzero whenever x is nonzero).
* Express the original exponent 1/x in terms of u using x = u/3:

$$
\frac{1}{x} = \frac{1}{u / 3} = \frac{3}{u} = 3 \cdot \frac{1}{u}
$$

### 3. Step-by-Step Computation of the Limit

Substitute u = 3x and 1/x = 3/u into the original expression, then apply the exponent power rule a^(bc) = (a^b)^c:

$$
\lim_{x \to 0} (1 + 3x)^{1/x} = \lim_{u \to 0} (1 + u)^{3/u} = \lim_{u \to 0} \left[ (1 + u)^{1/u} \right]^3
$$

Because the outer power function g(z) = z^3 is continuous everywhere on the real line, pass the limit inside the third power:

$$
= \left( \lim_{u \to 0} (1 + u)^{1/u} \right)^3
$$

Apply the fundamental limit lim_{u -> 0} (1 + u)^(1/u) = e:

$$
= e^3
$$

*(Equivalently, setting t = 1/(3x) gives x = 1/(3t), so as x approaches 0^+, t approaches +infinity, and as x approaches 0^-, t approaches -infinity. In both cases, (1 + 1/t)^(3t) = [(1 + 1/t)^t]^3 approaches e^3.)*

### 4. Connection with Exercise 5

* **Exercise 5** established the baseline constant e = lim_{n -> infinity} (1 + 1/n)^n, where the reciprocal perturbation 1/n inside the base matches the exact reciprocal of the exponent n.
* **Exercise 12** scales the perturbation inside the base by a factor of 3 (using 3x instead of x) while keeping the exponent at 1/x. Rewriting the exponent as 3 times (1/(3x)) aligns the inner increment 3x with its exact reciprocal 1/(3x), reducing the limit to the baseline limit from Exercise 5 raised to the 3rd power, yielding **e^3**.
