## Question

Exercise 3. A Square Root and Removing an Indeterminate Form
Compute

$$
\lim_{n \to \infty} \left(\sqrt{n^2 + 5n} - n\right).
$$

Use the conjugate expression and explain why this transformation removes the difficulty.

## Solution

### 1. Multiplying by the Conjugate Expression

As n approaches infinity, both sqrt(n^2 + 5n) and n grow without bound toward +infinity, producing an indeterminate form of type infinity minus infinity.

To rewrite this difference as a single fraction, multiply and divide by the conjugate expression sqrt(n^2 + 5n) + n:

$$
\lim_{n \to \infty} \left(\sqrt{n^2 + 5n} - n\right) = \lim_{n \to \infty} \frac{\left(\sqrt{n^2 + 5n} - n\right)\left(\sqrt{n^2 + 5n} + n\right)}{\sqrt{n^2 + 5n} + n}
$$

Apply the difference of squares identity (A - B)(A + B) = A^2 - B^2 in the numerator:

$$
= \lim_{n \to \infty} \frac{\left(\sqrt{n^2 + 5n}\right)^2 - n^2}{\sqrt{n^2 + 5n} + n}
$$

Simplify the numerator by canceling the n^2 terms:

$$
= \lim_{n \to \infty} \frac{n^2 + 5n - n^2}{\sqrt{n^2 + 5n} + n} = \lim_{n \to \infty} \frac{5n}{\sqrt{n^2 + 5n} + n}
$$

### 2. Factoring Out the Dominant Term and Computing the Limit

Factor n^2 out from inside the square root in the denominator (since n is positive, sqrt(n^2) = n):

$$
\sqrt{n^2 + 5n} = \sqrt{n^2\left(1 + \frac{5}{n}\right)} = n\sqrt{1 + \frac{5}{n}}
$$

Substitute this back into the denominator and factor out n:

$$
\lim_{n \to \infty} \frac{5n}{n\sqrt{1 + \frac{5}{n}} + n} = \lim_{n \to \infty} \frac{5n}{n\left(\sqrt{1 + \frac{5}{n}} + 1\right)}
$$

Cancel the common factor n from the numerator and denominator:

$$
= \lim_{n \to \infty} \frac{5}{\sqrt{1 + \frac{5}{n}} + 1}
$$

As n approaches infinity, 5/n approaches 0, so:

$$
= \frac{5}{\sqrt{1 + 0} + 1} = \frac{5}{1 + 1} = \frac{5}{2}
$$

### 3. Why the Conjugate Transformation Removes the Difficulty

* **Eliminating Cancellation of Leading Terms:** In the original expression sqrt(n^2 + 5n) - n, two unboundedly large quantities of comparable asymptotic size (both behaving like n) are subtracted from each other. Because their leading growth rates cancel out, it is not immediately clear how much residual difference remains.
* **Converting Subtraction into Addition:** Multiplying by the conjugate uses the algebraic identity (A - B)(A + B) = A^2 - B^2 to eliminate the square root in the numerator, canceling the dominant n^2 terms cleanly and leaving only the linear remainder 5n.
* **Well-Behaved Denominator:** At the same time, the denominator becomes a **sum** of two positive unbounded terms (sqrt(n^2 + 5n) + n), which no longer involves any cancellation and grows predictably at the rate 2n. Comparing two terms growing at proportional rates (5n over 2n) directly yields the finite limit 5/2.
