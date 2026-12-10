## Question

Problem 5. The Chain Rule as Working Through Layers
For

$$
f(x) = (3x^2 - 2x + 1)^5
$$

identify the inner and outer functions, compute their derivatives, and combine the result according to the chain rule. Explain the origin of the additional factor.

## Solution

### 1. Identifying the Inner and Outer Functions

The function $f(x) = (3x^2 - 2x + 1)^5$ is a composite function $f(x) = g(u(x))$ built from two layers:

* **Inner function (inside layer):**
  $$u = u(x) = 3x^2 - 2x + 1$$
* **Outer function (outside layer):**
  $$g(u) = u^5$$

Substituting $u = 3x^2 - 2x + 1$ into $g(u)$ recovers $g(u(x)) = (3x^2 - 2x + 1)^5 = f(x)$.

---

### 2. Computing the Derivatives of Each Layer

Differentiate each layer with respect to its own input variable:

* **Derivative of the outer function with respect to $u$** (using the Power Rule):
  $$g'(u) = \frac{d}{du}\left(u^5\right) = 5u^4$$
* **Derivative of the inner function with respect to $x$** (using the Sum/Difference, Constant Multiple, Power, and Constant Rules):
  $$u'(x) = \frac{d}{dx}\left(3x^2 - 2x + 1\right) = 6x - 2$$

---

### 3. Combining the Result via the Chain Rule

According to the **Chain Rule**, the derivative of a composite function $f(x) = g(u(x))$ is the derivative of the outer function evaluated at the inner function, multiplied by the derivative of the inner function:

$$
f'(x) = g'(u(x)) \cdot u'(x)
$$

Substitute $g'(u) = 5u^4$, $u(x) = 3x^2 - 2x + 1$, and $u'(x) = 6x - 2$:

$$
f'(x) = 5(3x^2 - 2x + 1)^4 \cdot (6x - 2)
$$

Factoring $2$ out of $(6x - 2) = 2(3x - 1)$ gives the clean factored form:

$$
f'(x) = 10(3x - 1)(3x^2 - 2x + 1)^4
$$

---

### 4. Origin of the Additional Factor $(6x - 2)$

A common mistake is to differentiate only the outer fifth power—writing $5(3x^2 - 2x + 1)^4$—which treats the base as if it were simply $x$ instead of the varying quadratic $u(x) = 3x^2 - 2x + 1$.

The additional factor $u'(x) = 6x - 2$ arises from **multiplying rates of change across the two composition layers**:

1. **Leibniz Rate-of-Change View ($\frac{df}{dx} = \frac{df}{du} \cdot \frac{du}{dx}$):**
   * The outer rate $\frac{df}{du} = 5u^4$ measures how fast the output $f$ changes **per unit change in $u$**.
   * The inner rate $\frac{du}{dx} = 6x - 2$ measures how fast the intermediate variable $u$ changes **per unit change in $x$**.
   * When $x$ changes by a small amount $\Delta x$, $u$ changes by $\Delta u \approx (6x - 2)\Delta x$, which in turn causes $f$ to change by $\Delta f \approx 5u^4 \Delta u \approx 5u^4 (6x - 2)\Delta x$. Dividing by $\Delta x$ produces the extra factor $6x - 2$.
2. **Simple Verification at $x = 0$:**
   * At $x = 0$, $u(0) = 1$ and $u'(0) = -2$. Without the extra factor, the naive formula $5(1)^4 = 5$ would predict a positive slope. With the Chain Rule factor $u'(0) = -2$, we get $f'(0) = 5(1)^4(-2) = -10$.
   * Checking the linear approximation near $x = 0$: $f(0) = 1^5 = 1$, and $f(0.001) = (3(0.001)^2 - 2(0.001) + 1)^5 \approx (0.998003)^5 \approx 0.990055$, giving $\frac{f(0.001) - f(0)}{0.001} \approx -9.95 \approx -10$, confirming the essential role of the inner derivative factor $6x - 2$.
