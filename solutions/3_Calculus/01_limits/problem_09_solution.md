## Question

Exercise 9. One-Sided Limits and an Asymptote
Analyze the left-hand and right-hand limits of

$$
f(x) = \frac{1}{x - 2}
$$

as x approaches 2. Does the two-sided limit exist? Interpret the result on a sketch of the graph and identify the vertical asymptote.

## Solution

### 1. Analysis of the One-Sided Limits

The function $f(x) = \frac{1}{x - 2}$ has numerator $1$ (a positive constant) and denominator $x - 2$, which approaches $0$ as $x$ approaches $2$. The sign of the denominator determines the sign of the quotient on each side of $x = 2$:

#### Left-Hand Limit ($x \to 2^-$)

* When $x$ approaches $2$ from the left ($x$ is strictly less than $2$), the difference $x - 2$ is negative and approaches $0$ through negative values ($x - 2 \to 0^-$).
* Dividing the positive constant $1$ by a tiny negative number produces a negative number of arbitrarily large magnitude:

$$
\lim_{x \to 2^-} \frac{1}{x - 2} = -\infty
$$

#### Right-Hand Limit ($x \to 2^+$)

* When $x$ approaches $2$ from the right ($x$ is strictly greater than $2$), the difference $x - 2$ is positive and approaches $0$ through positive values ($x - 2 \to 0^+$).
* Dividing the positive constant $1$ by a tiny positive number produces a positive number of arbitrarily large magnitude:

$$
\lim_{x \to 2^+} \frac{1}{x - 2} = +\infty
$$

### 2. Existence of the Two-Sided Limit

**No, the two-sided limit does not exist.**

* A two-sided limit $\lim_{x \to 2} f(x)$ exists only if both one-sided limits exist as the **same finite real number**.
* Here, neither one-sided limit is finite, and moreover the two sides diverge in opposite directions ($-\infty$ on the left versus $+\infty$ on the right). Therefore:

$$
\lim_{x \to 2} \frac{1}{x - 2} \text{ does not exist.}
$$

### 3. Vertical Asymptote and Graphical Interpretation

* **Vertical Asymptote:** Because at least one (here both) of the one-sided limits at $x = 2$ is infinite, the vertical line **$x = 2$** is a vertical asymptote of the graph of $f(x) = \frac{1}{x - 2}$.
* **Graphical Interpretation:**
  * The graph is a rectangular hyperbola shifted $2$ units to the right from $y = \frac{1}{x}$.
  * To the left of $x = 2$ ($x$ strictly less than $2$), the curve lies below the x-axis ($y$ strictly less than $0$) and plunges steeply downward along the left side of the dashed line $x = 2$.
  * To the right of $x = 2$ ($x$ strictly greater than $2$), the curve lies above the x-axis ($y$ strictly greater than $0$) and shoots steeply upward along the right side of the dashed line $x = 2$.
  * As $x \to \pm\infty$, $f(x) \to 0$, so the x-axis ($y = 0$) acts as a horizontal asymptote, and the y-intercept occurs at $f(0) = -\frac{1}{2}$.

### 4. Sketch of the Graph

![Graph of f(x) = 1/(x - 2) and vertical asymptote x = 2](exercise9_asymptote.svg)
