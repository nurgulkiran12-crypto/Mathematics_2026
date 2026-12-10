## Question

Problem 9. A Logarithm and the Chain Rule
For

$$
f(x) = \ln(x^2 + 1)
$$

compute the derivative. Then determine the sign of $f'(x)$ for $x < 0$, $x = 0$, and $x > 0$, and describe qualitatively how the function behaves around zero.

## Solution

### 1. Computing the Derivative $f'(x)$ Using the Chain Rule

First, note that since $x^2 \ge 0$ for all real numbers $x$, the argument $x^2 + 1 \ge 1 > 0$ is strictly positive everywhere. Hence, $f(x) = \ln(x^2 + 1)$ is defined and differentiable on the entire real line $\mathbb{R}$.

Because $f(x)$ is a composite function $f(x) = g(u(x))$ with:

* **Outer function:** $g(u) = \ln u$, whose derivative is $g'(u) = \frac{1}{u}$
* **Inner function:** $u(x) = x^2 + 1$, whose derivative is $u'(x) = 2x$

we apply the **Chain Rule** $\frac{d}{dx}[\ln(u(x))] = \frac{u'(x)}{u(x)}$:

$$
f'(x) = \frac{1}{x^2 + 1} \cdot \frac{d}{dx}(x^2 + 1)
$$

$$
f'(x) = \frac{1}{x^2 + 1} \cdot (2x) = \frac{2x}{x^2 + 1}
$$

---

### 2. Sign Analysis of $f'(x)$ for $x < 0$, $x = 0$, and $x > 0$

In the derivative $f'(x) = \frac{2x}{x^2 + 1}$, the denominator $x^2 + 1$ is **always strictly positive** ($x^2 + 1 \ge 1 > 0$) for every $x \in \mathbb{R}$. Therefore, the sign of $f'(x)$ is determined entirely by the sign of the numerator $2x$:

| Region / Point | Denominator $x^2 + 1$ | Numerator $2x$ | Derivative $f'(x) = \frac{2x}{x^2 + 1}$ | Sign of $f'(x)$ |
| :--- | :--- | :--- | :--- | :--- |
| **$x < 0$** | $> 0$ (strictly positive) | $< 0$ (strictly negative) | $\frac{\text{negative}}{\text{positive}} < 0$ | **Negative ($f'(x) < 0$)** |
| **$x = 0$** | $0^2 + 1 = 1 > 0$ | $2(0) = 0$ | $\frac{0}{1} = 0$ | **Zero ($f'(0) = 0$)** |
| **$x > 0$** | $> 0$ (strictly positive) | $> 0$ (strictly positive) | $\frac{\text{positive}}{\text{positive}} > 0$ | **Positive ($f'(x) > 0$)** |

---

### 3. Qualitative Behavior of $f(x)$ Around Zero

1. **Decreasing to the Left of Zero ($x < 0$):** Because $f'(x) < 0$ on $(-\infty, 0)$, the function $f(x)$ is **strictly decreasing** as $x$ approaches $0$ from the left (its tangent lines slope downward).
2. **Horizontal Tangent and Global Minimum at Zero ($x = 0$):** At $x = 0$, $f(0) = \ln(0^2 + 1) = \ln 1 = 0$ and $f'(0) = 0$. The graph touches the origin $(0, 0)$ with a **horizontal tangent line** ($y = 0$). Since $f'(x)$ changes sign from negative ($x < 0$) to positive ($x > 0$), $(0, 0)$ is a **local (and global) minimum**—for every $x \neq 0$, $x^2 + 1 > 1 \implies \ln(x^2 + 1) > 0$.
3. **Increasing to the Right of Zero ($x > 0$):** Because $f'(x) > 0$ on $(0, +\infty)$, the function $f(x)$ is **strictly increasing** as $x$ moves away from $0$ to the right (its tangent lines slope upward).
4. **Even Symmetry and Parabolic Shape Near the Origin:** Because $f(-x) = \ln((-x)^2 + 1) = f(x)$, the graph is symmetric across the $y$-axis, forming a smooth U-shaped valley around $(0, 0)$ that closely resembles the parabola $y = x^2$ for small $x$ (since $\ln(1 + x^2) \approx x^2$ when $x \approx 0$).

---

### 4. Simple Verification Near $x = 0$

Using the approximation $\ln(1 + u) \approx u$ for small $u$, near $x = 0$ we have $f(x) = \ln(1 + x^2) \approx x^2$, whose derivative is $2x$. For instance, at $x = \pm 0.1$:

* $f'(-0.1) = \frac{2(-0.1)}{(-0.1)^2 + 1} = \frac{-0.2}{1.01} \approx -0.1980 < 0$ (falling)
* $f'(0) = 0$ (flat)
* $f'(0.1) = \frac{2(0.1)}{(0.1)^2 + 1} = \frac{0.2}{1.01} \approx +0.1980 > 0$ (rising)
