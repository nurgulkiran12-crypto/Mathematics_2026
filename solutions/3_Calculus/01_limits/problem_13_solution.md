## Question

Exercise 13. Fundamental Trigonometric Limit
Using

$$
\lim_{x \to 0} \frac{\sin x}{x} = 1,
$$

compute

$$
\lim_{x \to 0} \frac{\sin 5x}{x},
$$

$$
\lim_{x \to 0} \frac{\sin 2x}{\sin 3x}.
$$

In each case, show how you reduce the expression to the fundamental limit.

## Solution

### 1. First Limit: $\lim_{x \to 0} \frac{\sin 5x}{x}$

#### Reduction to the Fundamental Limit

Direct substitution at $x = 0$ produces the indeterminate form $\frac{\sin 0}{0} = \frac{0}{0}$.

To match the fundamental limit structure $\frac{\sin u}{u}$ with $u = 5x$, the denominator must also be $5x$. Multiply both the numerator and the denominator by $5$:

$$
\lim_{x \to 0} \frac{\sin 5x}{x} = \lim_{x \to 0} \left(5 \cdot \frac{\sin 5x}{5x}\right) = 5 \cdot \lim_{x \to 0} \frac{\sin 5x}{5x}
$$

Introduce the change of variable $u = 5x$:

* As $x$ approaches $0$, $u = 5x$ also approaches $0$ (with $u \neq 0$ whenever $x \neq 0$).
* Apply the fundamental trigonometric limit $\lim_{u \to 0} \frac{\sin u}{u} = 1$:

$$
= 5 \cdot \lim_{u \to 0} \frac{\sin u}{u} = 5 \cdot 1 = 5
$$

---

### 2. Second Limit: $\lim_{x \to 0} \frac{\sin 2x}{\sin 3x}$

#### Reduction to the Fundamental Limit

Direct substitution at $x = 0$ again gives the indeterminate form $\frac{\sin 0}{\sin 0} = \frac{0}{0}$.

To express both $\sin 2x$ and $\sin 3x$ in the form $\frac{\sin u}{u}$, divide both the numerator and the denominator by $x$ (valid for all $x \neq 0$), and then adjust the constants so each sine matches its argument:

$$
\lim_{x \to 0} \frac{\sin 2x}{\sin 3x} = \lim_{x \to 0} \frac{\frac{\sin 2x}{x}}{\frac{\sin 3x}{x}}
$$

Multiply the top fraction by $\frac{2}{2}$ (to create $\frac{\sin 2x}{2x}$) and the bottom fraction by $\frac{3}{3}$ (to create $\frac{\sin 3x}{3x}$):

$$
= \lim_{x \to 0} \frac{2 \cdot \frac{\sin 2x}{2x}}{3 \cdot \frac{\sin 3x}{3x}}
$$

Apply the quotient and constant-multiple laws for limits (valid because the denominator's limit is $3 \cdot 1 = 3 \neq 0$):

$$
= \frac{2 \cdot \lim_{x \to 0} \frac{\sin 2x}{2x}}{3 \cdot \lim_{x \to 0} \frac{\sin 3x}{3x}}
$$

Using the substitutions $u = 2x \to 0$ and $v = 3x \to 0$, both individual limits equal $1$:

$$
\lim_{x \to 0} \frac{\sin 2x}{2x} = 1 \quad \text{and} \quad \lim_{x \to 0} \frac{\sin 3x}{3x} = 1
$$

Substitute these values back into the quotient:

$$
= \frac{2 \cdot 1}{3 \cdot 1} = \frac{2}{3}
$$

---

### 3. Summary of the Reduction Principle

* Whenever $\sin(kx)$ appears as $x \to 0$ ($k \neq 0$), multiplying and dividing by $kx$ isolates the standard quotient $\frac{\sin(kx)}{kx} \to 1$, showing that $\sin(kx)$ behaves asymptotically like $kx$ near $x = 0$.
* Consequently, $\frac{\sin 5x}{x} \approx \frac{5x}{x} = 5$ and $\frac{\sin 2x}{\sin 3x} \approx \frac{2x}{3x} = \frac{2}{3}$.
