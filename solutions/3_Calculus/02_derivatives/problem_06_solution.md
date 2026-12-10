## Question

Problem 6. Product Rule and Trigonometry
For

$$
f(x) = x\sin x + \cos x
$$

compute the derivative and simplify the result. Then compute $f'(0)$ and interpret the direction of the tangent line at that point.

## Solution

### 1. Computing and Simplifying the Derivative $f'(x)$

The function $f(x) = x\sin x + \cos x$ is the sum of two terms: a product $x\sin x$ and a basic trigonometric function $\cos x$. We apply the following rules:

1. **Sum Rule:** $\frac{d}{dx}[x\sin x + \cos x] = \frac{d}{dx}[x\sin x] + \frac{d}{dx}[\cos x]$ lets us differentiate the two terms separately.
2. **Product Rule (for $x\sin x$):** Because both $u(x) = x$ and $v(x) = \sin x$ depend on $x$, we use $\frac{d}{dx}[u(x)v(x)] = u'(x)v(x) + u(x)v'(x)$ with $u'(x) = 1$ and $v'(x) = \cos x$.
3. **Standard Trigonometric Derivatives:** $\frac{d}{dx}[\sin x] = \cos x$ and $\frac{d}{dx}[\cos x] = -\sin x$ (with $x$ measured in radians).

Applying these rules step by step:

$$
f'(x) = \frac{d}{dx}(x\sin x) + \frac{d}{dx}(\cos x)
$$

$$
= \left[\frac{d}{dx}(x) \cdot \sin x + x \cdot \frac{d}{dx}(\sin x)\right] + (-\sin x)
$$

$$
= (1 \cdot \sin x + x \cos x) - \sin x
$$

Notice that $+\sin x$ and $-\sin x$ cancel each other out completely, leaving the simplified derivative:

$$
f'(x) = x\cos x
$$

---

### 2. Computing $f'(0)$ and Interpreting the Tangent Line Direction

#### Evaluating $f'(0)$

Substitute $x = 0$ into the simplified derivative $f'(x) = x\cos x$:

$$
f'(0) = 0 \cdot \cos(0) = 0 \cdot 1 = 0
$$

#### Geometric Interpretation of the Tangent Line at $x = 0$

* **Point of Tangency:** At $x = 0$, the function value is $f(0) = 0\sin(0) + \cos(0) = 0 + 1 = 1$, so the point on the graph is $(0, 1)$.
* **Direction of the Tangent Line:** Because the slope is $m_{\text{tan}} = f'(0) = 0$, the tangent line is **completely horizontal** (neither rising nor falling), with equation $y = 1$.
* **Local Behavior & Sign Check:**
  * For small $x < 0$ (e.g., $x = -0.1$), $\cos x > 0$, so $f'(x) = x\cos x < 0$ (the function is decreasing toward $(0, 1)$).
  * For small $x > 0$ (e.g., $x = +0.1$), $\cos x > 0$, so $f'(x) = x\cos x > 0$ (the function is increasing away from $(0, 1)$).
  * Thus, $x = 0$ is a stationary point (specifically a **local minimum**) where the graph turns smoothly around a horizontal tangent line.

---

### 3. Simple Verification via Small-Angle Approximations

For $x$ very close to $0$ (in radians), $\sin x \approx x$ and $\cos x \approx 1 - \frac{x^2}{2}$. Substituting these into $f(x)$ gives:

$$
f(x) = x\sin x + \cos x \approx x(x) + \left(1 - \frac{x^2}{2}\right) = 1 + \frac{x^2}{2}
$$

Differentiating this quadratic approximation yields $f'(x) \approx x$, which matches $x\cos x \approx x(1) = x$ near $x = 0$ and confirms both $f'(0) = 0$ and the horizontal tangent at $(0, 1)$.
