## Question

Problem 1. A Cubic Polynomial
Analyze the monotonicity and extrema of

$$
f(x) = x^3 - 3x^2 + 2.
$$

Sketch the graph based on the results and mark the critical points.

## Solution

### 1. Domain and First Derivative

Because $f(x) = x^3 - 3x^2 + 2$ is a polynomial, it is defined, continuous, and infinitely differentiable across the entire real line $\mathbb{R}$.

Differentiate $f(x)$ term-by-term using the **Sum/Difference Rule**, **Constant Multiple Rule**, **Power Rule**, and **Constant Rule**:

$$
f'(x) = \frac{d}{dx}(x^3) - 3\frac{d}{dx}(x^2) + \frac{d}{dx}(2) = 3x^2 - 6x
$$

Factor out the common factor $3x$ to analyze the roots and sign of $f'(x)$ cleanly:

$$
f'(x) = 3x(x - 2)
$$

---

### 2. Critical Points

Critical points occur where $f'(x) = 0$ or $f'(x)$ is undefined. Since $f'(x)$ is a polynomial, it is defined everywhere, so we solve $f'(x) = 0$:

$$
3x(x - 2) = 0 \implies x = 0 \quad \text{or} \quad x = 2
$$

Evaluate $f(x)$ at each critical number to find the corresponding points on the graph:

* **At $x = 0$:**
  $$f(0) = (0)^3 - 3(0)^2 + 2 = 2 \implies \text{Critical point } (0, 2)$$
* **At $x = 2$:**
  $$f(2) = (2)^3 - 3(2)^2 + 2 = 8 - 12 + 2 = -2 \implies \text{Critical point } (2, -2)$$

---

### 3. Monotonicity and First Derivative Sign Analysis

The critical numbers $x = 0$ and $x = 2$ partition $\mathbb{R}$ into three open intervals: $(-\infty, 0)$, $(0, 2)$, and $(2, +\infty)$. Because $f'(x) = 3x(x - 2)$ is an upward-opening parabola with roots at $0$ and $2$, we determine its sign on each interval:

| Interval | Test Point $x_0$ | Sign of $3x$ | Sign of $(x - 2)$ | Sign of $f'(x) = 3x(x - 2)$ | Monotonicity of $f(x)$ |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **$(-\infty, 0)$** | $x_0 = -1$ | Negative ($-3$) | Negative ($-3$) | **Positive ($f'(x) > 0$)** | **Strictly increasing** |
| **$(0, 2)$** | $x_0 = 1$ | Positive ($+3$) | Negative ($-1$) | **Negative ($f'(x) < 0$)** | **Strictly decreasing** |
| **$(2, +\infty)$** | $x_0 = 3$ | Positive ($+9$) | Positive ($+1$) | **Positive ($f'(x) > 0$)** | **Strictly increasing** |

* **Summary of Monotonicity:**
  * $f(x)$ is **strictly increasing** on $(-\infty, 0]$ and on $[2, +\infty)$.
  * $f(x)$ is **strictly decreasing** on $[0, 2]$.

---

### 4. Local and Global Extrema

Apply the **First Derivative Test** at each critical point (and verify with the **Second Derivative Test**, $f''(x) = 6x - 6$):

1. **Local Maximum at $(0, 2)$:**
   * **First Derivative Test:** $f'(x)$ changes sign from **positive** on $(-\infty, 0)$ to **negative** on $(0, 2)$, so $f$ rises up to $(0, 2)$ and falls immediately afterward.
   * **Second Derivative Check:** $f''(0) = 6(0) - 6 = -6 < 0$ (concave down), confirming a **local maximum** of $f_{\text{max}} = 2$ at $x = 0$.
2. **Local Minimum at $(2, -2)$:**
   * **First Derivative Test:** $f'(x)$ changes sign from **negative** on $(0, 2)$ to **positive** on $(2, +\infty)$, so $f$ falls down to $(2, -2)$ and rises immediately afterward.
   * **Second Derivative Check:** $f''(2) = 6(2) - 6 = +6 > 0$ (concave up), confirming a **local minimum** of $f_{\text{min}} = -2$ at $x = 2$.
3. **Global Extrema:** Because $\lim_{x \to +\infty} (x^3 - 3x^2 + 2) = +\infty$ and $\lim_{x \to -\infty} (x^3 - 3x^2 + 2) = -\infty$, the function $f(x)$ has **no global maximum** and **no global minimum** on $\mathbb{R}$.

*(Note: Setting $f''(x) = 6x - 6 = 0$ also locates the inflection point at $x = 1$, $f(1) = 0$, where the curve switches from concave down to concave up.)*

---

### 5. Additional Key Intercepts and End Behavior for the Sketch

* **y-intercept:** $(0, 2)$ (also the local maximum).
* **x-intercepts ($f(x) = 0$):** Factoring $x^3 - 3x^2 + 2 = (x - 1)(x^2 - 2x - 2) = 0$ gives three exact roots:
  * $x = 1 \implies (1, 0)$ (also the inflection point),
  * $x = 1 - \sqrt{3} \approx -0.732 \implies (1 - \sqrt{3}, 0)$,
  * $x = 1 + \sqrt{3} \approx 2.732 \implies (1 + \sqrt{3}, 0)$.
* **End behavior:** $\lim_{x \to -\infty} f(x) = -\infty$ and $\lim_{x \to +\infty} f(x) = +\infty$.

---



  <!-- Bottom Caption -->
  <text x="380" y="424" text-anchor="middle" font-size="11.5" fill="#374151">
    Dashed red segments show horizontal tangents (slope 0) at the two critical points (0, 2) and (2, −2).
  </text>
</svg>
### 6. Sketch of the Graph

* **Critical Points:**
  * **Local Maximum:** $(0, 2)$ with $f'(0) = 0$ (concave down, $f''(0) = -6 < 0$)
  * **Local Minimum:** $(2, -2)$ with $f'(2) = 0$ (concave up, $f''(2) = +6 > 0$)
* **Inflection Point:** $(1, 0)$ where concavity changes from concave down to concave up.
* **x-Intercepts:** $x = 1 - \sqrt{3} \approx -0.73$, $x = 1$, and $x = 1 + \sqrt{3} \approx 2.73$.
* **Monotonicity:** Increasing on $(-\infty, 0]$ and $[2, +\infty)$; decreasing on $[0, 2]$.
