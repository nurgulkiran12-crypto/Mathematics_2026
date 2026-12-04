## Question

Exercise 10. Continuity of a Piecewise Function
Find a so that

$$
f(x) = \begin{cases} ax + 1, & x < 2, \\ x^2 - 1, & x \ge 2 \end{cases}
$$

is continuous at x = 2. Explicitly compare the left-hand limit, right-hand limit, and function value.

## Solution

### 1. Definition of Continuity at x = 2

A function $f(x)$ is continuous at $x = 2$ if and only if three conditions hold simultaneously:

1. $f(2)$ is defined,
2. The two-sided limit $\lim_{x \to 2} f(x)$ exists (meaning the left-hand limit and right-hand limit exist and are equal), and
3. The two-sided limit equals the function value:

$$
\lim_{x \to 2^-} f(x) = \lim_{x \to 2^+} f(x) = f(2)
$$

### 2. Computing and Comparing the Three Quantities

#### Left-Hand Limit ($x \to 2^-$)

For $x$ strictly less than $2$, the function follows the first branch $f(x) = ax + 1$. Since $ax + 1$ is a linear polynomial, evaluate its limit as $x$ approaches $2$ from the left by direct substitution:

$$
\lim_{x \to 2^-} f(x) = \lim_{x \to 2^-} (ax + 1) = a(2) + 1 = 2a + 1
$$

#### Right-Hand Limit ($x \to 2^+$)

For $x$ strictly greater than $2$, the function follows the second branch $f(x) = x^2 - 1$. Since $x^2 - 1$ is a polynomial, evaluate its limit as $x$ approaches $2$ from the right by direct substitution:

$$
\lim_{x \to 2^+} f(x) = \lim_{x \to 2^+} (x^2 - 1) = 2^2 - 1 = 4 - 1 = 3
$$

#### Function Value at $x = 2$

Because the second branch is defined for $x \ge 2$, the exact point $x = 2$ belongs to the second formula $x^2 - 1$:

$$
f(2) = 2^2 - 1 = 4 - 1 = 3
$$

#### Explicit Comparison

| Quantity | Formula Used | Value |
| :--- | :--- | :--- |
| **Left-hand limit** $\lim_{x \to 2^-} f(x)$ | $ax + 1$ (since $x < 2$) | $2a + 1$ |
| **Right-hand limit** $\lim_{x \to 2^+} f(x)$ | $x^2 - 1$ (since $x > 2$) | $3$ |
| **Function value** $f(2)$ | $x^2 - 1$ (since $x \ge 2$) | $3$ |

* Notice that the right-hand limit and the function value already match ($\lim_{x \to 2^+} f(x) = f(2) = 3$), meaning the function is automatically right-continuous at $x = 2$ for every real number $a$.
* For full two-sided continuity at $x = 2$, the left-hand limit must equal this common value $3$.

### 3. Solving for a

Set the left-hand limit equal to the right-hand limit and function value:

$$
\lim_{x \to 2^-} f(x) = \lim_{x \to 2^+} f(x) = f(2)
$$

$$
2a + 1 = 3
$$

Subtract $1$ from both sides:

$$
2a = 2
$$

Divide by $2$:

$$
a = 1
$$

### 4. Verification

When $a = 1$, the piecewise function becomes:

$$
f(x) = \begin{cases} x + 1, & x < 2, \\ x^2 - 1, & x \ge 2 \end{cases}
$$

Checking all three quantities at $x = 2$:

$$
\lim_{x \to 2^-} f(x) = 2 + 1 = 3, \quad \lim_{x \to 2^+} f(x) = 2^2 - 1 = 3, \quad f(2) = 2^2 - 1 = 3
$$

Because all three values equal $3$, $f(x)$ is continuous at $x = 2$ when **$a = 1$**.
