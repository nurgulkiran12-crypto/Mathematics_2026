## Question

Problem 2. Powers, Roots, and the Domain
For

$$
f(x) = 2\sqrt{x} - \frac{3}{x^2} + x^{3/2}
$$

1. rewrite the function using powers,
2. determine the domain,
3. compute the derivative,
4. compare the domain of the function with the domain of its derivative.

*(Note: Because copy-pasting plain text strips root and fraction formatting—turning $2\sqrt{x} - \frac{3}{x^2} + x^{3/2}$ into `2x−3x2+x3/2`—the solution below treats the standard root-and-reciprocal expression matching the title "Powers, Roots, and the Domain".)*

## Solution

### 1. Rewriting the Function Using Powers

To apply the Power Rule uniformly, convert every root and reciprocal term into the form $c \cdot x^r$:

* **First term ($2\sqrt{x}$):** By the fractional exponent definition $\sqrt{x} = x^{1/2}$, this becomes $2x^{1/2}$.
* **Second term ($-\frac{3}{x^2}$):** By the negative exponent law $\frac{1}{x^n} = x^{-n}$, this becomes $-3x^{-2}$.
* **Third term ($x^{3/2}$):** Already written in power form as $x^{3/2}$ (which corresponds to $\sqrt{x^3} = x\sqrt{x}$).

Combining all three terms gives the power representation:

$$
f(x) = 2x^{1/2} - 3x^{-2} + x^{3/2}
$$

---

### 2. Determining the Domain of $f(x)$

Examine the restrictions imposed by each term over the real numbers $\mathbb{R}$:

* **$2x^{1/2} = 2\sqrt{x}$:** Even-index roots require a non-negative radicand, so $x \ge 0$.
* **$-3x^{-2} = -\frac{3}{x^2}$:** Division by zero is undefined, so $x^2 \neq 0 \implies x \neq 0$.
* **$x^{3/2} = (\sqrt{x})^3$:** Requires $x \ge 0$.

Taking the intersection of $x \ge 0$ and $x \neq 0$ excludes $0$ and leaves all strictly positive real numbers:

$$
D_f = (0, +\infty) = \{x \in \mathbb{R} : x > 0\}
$$

---

### 3. Computing the Derivative $f'(x)$

Because $f(x)$ is a sum of power functions on $(0, +\infty)$, differentiate term-by-term using the **Sum/Difference Rule**, the **Constant Multiple Rule**, and the **General Power Rule** $\frac{d}{dx}[x^r] = r x^{r-1}$ (valid for all real exponents $r$ on $x > 0$):

$$
f'(x) = \frac{d}{dx}\left(2x^{1/2} - 3x^{-2} + x^{3/2}\right)
$$

$$
= 2 \cdot \frac{d}{dx}\left(x^{1/2}\right) - 3 \cdot \frac{d}{dx}\left(x^{-2}\right) + \frac{d}{dx}\left(x^{3/2}\right)
$$

$$
= 2 \left(\frac{1}{2} x^{-1/2}\right) - 3 \left(-2 x^{-3}\right) + \frac{3}{2} x^{1/2}
$$

$$
= x^{-1/2} + 6x^{-3} + \frac{3}{2}x^{1/2}
$$

Rewriting back in radical and fraction form:

$$
f'(x) = \frac{1}{\sqrt{x}} + \frac{6}{x^3} + \frac{3}{2}\sqrt{x}
$$

---

### 4. Comparing the Domain of $f(x)$ with the Domain of $f'(x)$

Inspect the domain of $f'(x) = \frac{1}{\sqrt{x}} + \frac{6}{x^3} + \frac{3}{2}\sqrt{x}$:

* $\frac{1}{\sqrt{x}}$ requires $x > 0$ (both inside a square root and in a denominator).
* $\frac{6}{x^3}$ requires $x \neq 0$.
* $\frac{3}{2}\sqrt{x}$ requires $x \ge 0$.

Intersecting these conditions yields:

$$
D_{f'} = (0, +\infty)
$$

#### Key Comparison Insights

1. **Identical Domains Here ($D_f = D_{f'} = (0, +\infty)$):** Because the term $-\frac{3}{x^2}$ already excluded $x = 0$ from $D_f$, both $f$ and $f'$ share the exact same open interval $(0, +\infty)$.
2. **Boundary Behavior at $x = 0$ (Why $x^{1/2}$ Cannot Be Differentiated at $0$):** Even if the $-\frac{3}{x^2}$ term were absent—leaving $g(x) = 2\sqrt{x} + x^{3/2}$ with domain $[0, +\infty)$—its derivative $g'(x) = \frac{1}{\sqrt{x}} + \frac{3}{2}\sqrt{x}$ would still have domain $(0, +\infty)$. Because $\lim_{x \to 0^+} \frac{1}{\sqrt{x}} = +\infty$, the graph has a vertical tangent at $x = 0$, illustrating the general rule that $D_{f'} \subseteq D_f$ (a derivative's domain can shrink at boundary or corner points, and can never exceed the original function's domain).

---

### 5. Simple Verification at $x = 1$

Evaluate $f'(1)$ directly from the formula and verify it against the symmetric difference quotient $\frac{f(1+h) - f(1-h)}{2h}$ with $h = 0.001$:

* **Exact Derivative Value:**

$$
f'(1) = \frac{1}{\sqrt{1}} + \frac{6}{1^3} + \frac{3}{2}\sqrt{1} = 1 + 6 + 1.5 = 8.5
$$

* **Numerical Check ($h = 0.001$):**

$$
f(1.001) \approx 2(1.000499875) - 3(0.998002996) + 1.001500375 \approx 0.008500375
$$

$$
f(0.999) \approx 2(0.999499875) - 3(1.002003004) + 0.998500375 \approx -0.008500375
$$

$$
\frac{f(1.001) - f(0.999)}{0.002} \approx \frac{0.01700075}{0.002} \approx 8.5004
$$

This confirms the derivative formula $f'(1) = 8.5$.
