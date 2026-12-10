## Question

Problem 12. Several Rules at Once
For

$$
f(x) = (x^2 + 1)^3 e^x
$$

compute the derivative. Before calculating, write down a plan: which rule applies to the whole expression and which rule applies to one of its factors. Finally, organize the result by factoring out common factors.

## Solution

### 1. Differentiation Plan

Before computing any derivatives, analyze the top-level structure of $f(x) = (x^2 + 1)^3 e^x$:

1. **Whole Expression — Product Rule:** At the outermost level, $f(x)$ is the product of two non-constant, differentiable functions of $x$:
   * First factor: $u(x) = (x^2 + 1)^3$
   * Second factor: $v(x) = e^x$
   
   Therefore, the **Product Rule** $\frac{d}{dx}[u(x)v(x)] = u'(x)v(x) + u(x)v'(x)$ governs the overall differentiation.
2. **First Factor $u(x) = (x^2 + 1)^3$ — Chain Rule (with Power, Sum, and Constant Rules):** When computing $u'(x)$, we see that $u(x)$ is a composite function with outer layer $g(w) = w^3$ ($g'(w) = 3w^2$) and inner layer $w(x) = x^2 + 1$ ($w'(x) = 2x$). Thus, the **Chain Rule** is required to differentiate the first factor:
   $$u'(x) = 3(x^2 + 1)^2 \cdot \frac{d}{dx}(x^2 + 1) = 3(x^2 + 1)^2(2x) = 6x(x^2 + 1)^2$$
3. **Second Factor $v(x) = e^x$ — Natural Exponential Rule:** Differentiating the second factor directly gives $v'(x) = e^x$.

---

### 2. Step-by-Step Computation of $f'(x)$

Apply the **Product Rule** using the components identified in the plan:

$$
f'(x) = \frac{d}{dx}\left[(x^2 + 1)^3\right] \cdot e^x + (x^2 + 1)^3 \cdot \frac{d}{dx}\left[e^x\right]
$$

Substitute $u'(x) = 6x(x^2 + 1)^2$ (from the **Chain Rule**) and $v'(x) = e^x$:

$$
f'(x) = \left[6x(x^2 + 1)^2\right] e^x + (x^2 + 1)^3 e^x
$$

---

### 3. Organizing the Result by Factoring Out Common Factors

Examine both terms in $6x(x^2 + 1)^2 e^x + (x^2 + 1)^3 e^x$ to identify all shared factors:

* Both terms contain $(x^2 + 1)^2$ (the lower power of the common binomial factor $x^2 + 1$).
* Both terms contain $e^x$.

Factor out $(x^2 + 1)^2 e^x$ from both terms:

$$
f'(x) = (x^2 + 1)^2 e^x \left[6x + (x^2 + 1)\right]
$$

Write the remaining quadratic factor in standard descending order:

$$
f'(x) = (x^2 + 1)^2 (x^2 + 6x + 1) e^x
$$

*(Note: The discriminant of $x^2 + 6x + 1$ is $\Delta = 6^2 - 4(1)(1) = 32$, so it has irrational roots $x = -3 \pm 2\sqrt{2}$ and does not factor further over the integers.)*

---

### 4. Sign Analysis and Simple Verification at $x = 0$

* **Sign and Tangent Slope at $x = 0$:** Because $(x^2 + 1)^2 \ge 1 > 0$ and $e^x > 0$ for all $x \in \mathbb{R}$, the sign of $f'(x)$ is determined entirely by the quadratic factor $x^2 + 6x + 1$. At $x = 0$:
  $$f'(0) = (0^2 + 1)^2 (0^2 + 6(0) + 1) e^0 = 1 \cdot 1 \cdot 1 = 1 > 0$$
  Since $f'(0) = 1 > 0$, the tangent line at $(0, 1)$ rises with slope $m = 1$ ($y = x + 1$).
* **Numerical Sanity Check ($h = 0.001$):**
  $$f(0) = 1, \qquad f(0.001) = (1.000001)^3 e^{0.001} \approx (1.000003)(1.0010005) \approx 1.0010035$$
  $$\frac{f(0.001) - f(0)}{0.001} \approx \frac{0.0010035}{0.001} \approx 1.0035 \approx 1$$
