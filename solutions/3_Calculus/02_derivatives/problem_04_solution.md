## Question

Problem 4. A Quotient and Domain Control
For

$$
f(x) = \frac{x^2 + 1}{x - 1}
$$

determine the domain, compute the derivative, simplify the result, and explain why the restriction $x \neq 1$ remains important.

## Solution

### 1. Determining the Domain of $f(x)$

The function $f(x) = \frac{x^2 + 1}{x - 1}$ is a rational function (a quotient of two polynomials). A rational function is defined for all real numbers except where its denominator equals zero:

$$
x - 1 = 0 \implies x = 1
$$

Excluding $x = 1$ gives the domain:

$$
D_f = \mathbb{R} \setminus \{1\} = (-\infty, 1) \cup (1, +\infty)
$$

---

### 2. Computing and Simplifying the Derivative $f'(x)$

Because $f(x)$ is the quotient of two differentiable functions—numerator $u(x) = x^2 + 1$ and denominator $v(x) = x - 1$—we apply the **Quotient Rule**:

$$
\frac{d}{dx}\left[\frac{u(x)}{v(x)}\right] = \frac{u'(x)v(x) - u(x)v'(x)}{[v(x)]^2}
$$

Compute the individual derivatives:

* $u(x) = x^2 + 1 \implies u'(x) = 2x$
* $v(x) = x - 1 \implies v'(x) = 1$

Substitute these into the Quotient Rule formula:

$$
f'(x) = \frac{(2x)(x - 1) - (x^2 + 1)(1)}{(x - 1)^2}
$$

Expand the numerator carefully (distributing the minus sign across $x^2 + 1$) and combine like terms:

$$
f'(x) = \frac{2x^2 - 2x - x^2 - 1}{(x - 1)^2}
$$

$$
f'(x) = \frac{x^2 - 2x - 1}{(x - 1)^2} \quad (x \neq 1)
$$

*(Note: The quadratic numerator $x^2 - 2x - 1$ has roots $x = 1 \pm \sqrt{2}$, so it shares no common factors with $x - 1$, meaning the fraction is fully simplified.)*

---

### 3. Why the Restriction $x \neq 1$ Remains Important

1. **Zero Denominator in the Derivative Formula:** Even after algebraic simplification, $(x - 1)^2$ remains in the denominator of $f'(x) = \frac{x^2 - 2x - 1}{(x - 1)^2}$. At $x = 1$, the denominator becomes $(1 - 1)^2 = 0$, while the numerator equals $1^2 - 2(1) - 1 = -2 \neq 0$, making $f'(1)$ completely undefined.
2. **A Derivative Can Only Exist Where the Original Function Is Defined (and Continuous):** Differentiability at a point $x = c$ requires $f(c)$ to exist in the first place (because the limit definition $f'(c) = \lim_{h \to 0} \frac{f(c + h) - f(c)}{h}$ explicitly uses $f(c)$). Since $1 \notin D_f$, $f$ cannot have a tangent line or a rate of change at $x = 1$, guaranteeing $D_{f'} \subseteq D_f$.
3. **Geometric Meaning (Vertical Asymptote at $x = 1$):** Near $x = 1$, the numerator $x^2 + 1 \to 2$ while the denominator $x - 1 \to 0$, so the line $x = 1$ is a vertical asymptote of $f(x)$ ($\lim_{x \to 1^-} f(x) = -\infty$ and $\lim_{x \to 1^+} f(x) = +\infty$). Meanwhile, as $x \to 1$, $f'(x) = \frac{x^2 - 2x - 1}{(x - 1)^2} \to -\infty$, showing that the graph plunges vertically downward on both sides of the asymptote $x = 1$.

---

### 4. Simple Verification at $x = 0$ and Sign Check

* **At $x = 0$:**

$$
f'(0) = \frac{0^2 - 2(0) - 1}{(0 - 1)^2} = \frac{-1}{1} = -1
$$

Using polynomial long division, $f(x) = x + 1 + \frac{2}{x - 1}$, whose derivative is $1 - \frac{2}{(x - 1)^2}$. At $x = 0$, this gives $1 - \frac{2}{1} = -1$, confirming our Quotient Rule result and showing that the tangent line at $(0, -1)$ slopes downward with $m = -1$.
