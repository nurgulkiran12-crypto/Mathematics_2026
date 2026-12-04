## Question

Exercise 8. A Square Root in a Function Limit
Compute

$$
\lim_{x \to 4} \frac{\sqrt{x} - 2}{x - 4}
$$

by rationalizing the numerator. Compare the idea with Exercise 3 involving a sequence.

## Solution

### 1. Calculation of the Limit by Rationalizing the Numerator

First, check direct substitution at x = 4:

* Numerator: sqrt(4) - 2 = 2 - 2 = 0
* Denominator: 4 - 4 = 0

This produces the indeterminate form 0/0.

To rationalize the numerator, multiply both the numerator and the denominator by the conjugate expression sqrt(x) + 2:

$$
\lim_{x \to 4} \frac{\sqrt{x} - 2}{x - 4} = \lim_{x \to 4} \frac{(\sqrt{x} - 2)(\sqrt{x} + 2)}{(x - 4)(\sqrt{x} + 2)}
$$

Apply the difference of squares identity (A - B)(A + B) = A^2 - B^2 in the numerator:

$$
= \lim_{x \to 4} \frac{(\sqrt{x})^2 - 2^2}{(x - 4)(\sqrt{x} + 2)} = \lim_{x \to 4} \frac{x - 4}{(x - 4)(\sqrt{x} + 2)}
$$

Because the limit as x approaches 4 considers only inputs x strictly different from 4, the factor (x - 4) is nonzero and can be canceled from the numerator and denominator:

$$
= \lim_{x \to 4} \frac{1}{\sqrt{x} + 2}
$$

Now evaluate the simplified expression by direct substitution at x = 4:

$$
= \frac{1}{\sqrt{4} + 2} = \frac{1}{2 + 2} = \frac{1}{4}
$$

### 2. Comparison with Exercise 3 (Sequence Limit)

In Exercise 3, we used the conjugate expression to evaluate the sequence limit:

$$
\lim_{n \to \infty} \left(\sqrt{n^2 + 5n} - n\right) = \lim_{n \to \infty} \frac{5n}{\sqrt{n^2 + 5n} + n} = \frac{5}{2}
$$

#### Shared Core Idea

1. **Difference of Squares Identity:** Both solutions apply (A - B)(A + B) = A^2 - B^2 to eliminate a square root inside a subtraction (sqrt(x) - 2 here; sqrt(n^2 + 5n) - n in Exercise 3).
2. **Converting Subtraction into Addition:** Multiplying by the conjugate replaces a problematic difference with a **sum** of two positive terms in the denominator (sqrt(x) + 2 and sqrt(n^2 + 5n) + n), which never vanishes near the limit and is easy to evaluate.
3. **Revealing the Hidden Cancellation:** Once the square root is squared away, the true algebraic factor governing the limit emerges cleanly (the zero factor x - 4 here; the linear growth factor 5n in Exercise 3).

#### Key Differences

* **Type of Indeterminate Form:** Here, the limit at a finite point x = 4 produces a **0/0** indeterminate form where two quantities approaching 2 are subtracted; in Exercise 3, the limit at infinity produces an **infinity minus infinity** indeterminate form where two unbounded quantities growing like n are subtracted.
* **Final Step After Cancellation:** After canceling (x - 4), this function limit finishes by **direct substitution** at x = 4 (yielding 1/4), whereas Exercise 3 finishes by **dividing numerator and denominator by the dominant growth rate n** as n approaches infinity (yielding 5/2).
