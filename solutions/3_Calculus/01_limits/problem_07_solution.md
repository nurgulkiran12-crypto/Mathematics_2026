## Question

Exercise 7. Limit at a Point and Canceling a Factor
Compute

$$
\lim_{x \to 3} \frac{x^2 - 4x + 3}{x - 3}.
$$

Explain why the value of the function at x = 3 is not needed to compute the limit.

## Solution

### 1. Calculation of the Limit

First, check direct substitution at x = 3:

* Numerator: 3^2 - 4(3) + 3 = 9 - 12 + 3 = 0
* Denominator: 3 - 3 = 0

This gives the indeterminate form 0/0, which indicates that both the numerator and denominator share the common factor (x - 3).

Factor the quadratic numerator x^2 - 4x + 3 by finding two numbers that multiply to +3 and add to -4 (namely -1 and -3):

$$
x^2 - 4x + 3 = (x - 1)(x - 3)
$$

Substitute the factored numerator back into the limit expression:

$$
\lim_{x \to 3} \frac{x^2 - 4x + 3}{x - 3} = \lim_{x \to 3} \frac{(x - 1)(x - 3)}{x - 3}
$$

Because the limit as x approaches 3 considers only values of x strictly different from 3 (so x - 3 is nonzero), cancel the common factor (x - 3):

$$
= \lim_{x \to 3} (x - 1)
$$

Now evaluate the simplified linear function by direct substitution at x = 3:

$$
= 3 - 1 = 2
$$

### 2. Why the Value of the Function at x = 3 Is Not Needed

1. **Definition of a Limit Punctures the Target Point:** By definition, the limit $\lim_{x \to 3} f(x) = L$ depends exclusively on the values of $f(x)$ for inputs $x$ in a punctured neighborhood $0 < |x - 3| < \delta$. The exact point $x = 3$ is explicitly excluded from consideration.
2. **Valid Algebraic Cancellation for $x \neq 3$:** At $x = 3$, the original function $f(x) = \frac{x^2 - 4x + 3}{x - 3}$ is undefined (division by zero). However, for every $x \neq 3$, the factor $x - 3$ is nonzero, so $f(x)$ is algebraically identical to the continuous line $g(x) = x - 1$.
3. **Removable Discontinuity (Hole in the Graph):** Geometrically, the graph of $f(x)$ is the straight line $y = x - 1$ with a single missing point ("hole") at $(3, 2)$. As $x$ approaches $3$ from either the left or the right, the points $(x, f(x))$ approach height $y = 2$ regardless of whether $f(3)$ is undefined or assigned any arbitrary value.
