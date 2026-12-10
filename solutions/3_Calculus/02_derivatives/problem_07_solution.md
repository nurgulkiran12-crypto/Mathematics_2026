## Question

Problem 7. A Trigonometric Composition
For

$$
f(x) = \sin(x^2 + 1)
$$

compute the derivative. Explicitly identify the outer function, the inner function, and the derivative of the inner function. Finally, determine the sign of $f'(0)$.

## Solution

### 1. Identifying the Outer Function, Inner Function, and Inner Derivative

The function $f(x) = \sin(x^2 + 1)$ is a composite function $f(x) = g(u(x))$ because the quadratic expression $x^2 + 1$ sits inside the sine function rather than $x$ alone:

* **Outer function:**
  $$g(u) = \sin u$$
* **Inner function:**
  $$u = u(x) = x^2 + 1$$
* **Derivative of the inner function (with respect to $x$):**
  $$u'(x) = \frac{d}{dx}(x^2 + 1) = 2x$$

*(The derivative of the outer function with respect to $u$ is $g'(u) = \frac{d}{du}(\sin u) = \cos u$, assuming $x$ and $u$ are measured in radians.)*

---

### 2. Computing the Derivative $f'(x)$ Using the Chain Rule

Because $f(x)$ is a composition of two differentiable functions, we apply the **Chain Rule**:

$$
f'(x) = g'(u(x)) \cdot u'(x)
$$

Substitute $g'(u) = \cos u$, $u(x) = x^2 + 1$, and $u'(x) = 2x$:

$$
f'(x) = \cos(x^2 + 1) \cdot (2x)
$$

Writing the algebraic factor first for standard clarity:

$$
f'(x) = 2x\cos(x^2 + 1)
$$

---

### 3. Determining the Sign of $f'(0)$ and Geometric Interpretation

Substitute $x = 0$ into $f'(x) = 2x\cos(x^2 + 1)$:

$$
f'(0) = 2(0)\cos(0^2 + 1) = 0 \cdot \cos(1) = 0
$$

* **Sign of $f'(0)$:** $f'(0) = 0$, so the value is **zero (neither positive nor negative)**.
* **Geometric Meaning:** At $x = 0$, the graph passes through $(0, \sin 1) \approx (0, 0.8415)$ with a **horizontal tangent line** ($y = \sin 1$). Because the inner function $u(x) = x^2 + 1$ has a stationary minimum at $x = 0$ ($u'(0) = 0$), its instantaneous rate of change vanishes there, forcing the rate of change of the entire composite function $f(x)$ to vanish as well.

---

### 4. Simple Verification via Symmetry and Difference Quotient Near $x = 0$

Notice that $f(-x) = \sin((-x)^2 + 1) = \sin(x^2 + 1) = f(x)$, so $f(x)$ is an **even function** symmetric about the $y$-axis. Any differentiable even function must have a horizontal tangent at $x = 0$, confirming $f'(0) = 0$. Checking numerically at $h = 0.001$:

$$
\frac{f(0.001) - f(-0.001)}{0.002} = \frac{\sin(1.000001) - \sin(1.000001)}{0.002} = 0
$$
