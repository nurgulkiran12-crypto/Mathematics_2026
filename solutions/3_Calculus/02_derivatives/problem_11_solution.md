## Question

Problem 11. Derivative from the Definition
Using only

$$
f'(x) = \lim_{h \to 0} \frac{f(x + h) - f(x)}{h},
$$

find the derivative of $f(x) = x^2$. Compare the result with the power rule and indicate where the limit is used in the calculation.

## Solution

### 1. Computing the Derivative Using Only the Limit Definition

Start from the definition of the derivative as the limit of the difference quotient:

$$
f'(x) = \lim_{h \to 0} \frac{f(x + h) - f(x)}{h}
$$

#### Step 1: Substitute $f(x) = x^2$ and $f(x + h) = (x + h)^2$

$$
f'(x) = \lim_{h \to 0} \frac{(x + h)^2 - x^2}{h}
$$

#### Step 2: Expand and Simplify the Numerator

Expand $(x + h)^2 = x^2 + 2xh + h^2$ and cancel $x^2 - x^2$:

$$
f'(x) = \lim_{h \to 0} \frac{(x^2 + 2xh + h^2) - x^2}{h} = \lim_{h \to 0} \frac{2xh + h^2}{h}
$$

#### Step 3: Factor Out $h$ and Cancel (for $h \neq 0$)

Because the limit as $h \to 0$ evaluates the quotient only at values $h \neq 0$, we can safely factor $h$ from the numerator and divide numerator and denominator by $h$:

$$
f'(x) = \lim_{h \to 0} \frac{h(2x + h)}{h} = \lim_{h \to 0} (2x + h)
$$

#### Step 4: Evaluate the Limit as $h \to 0$

Now that the $0/0$ indeterminacy is removed, $2x + h$ is a linear polynomial in $h$, which is continuous everywhere. Direct substitution $h = 0$ evaluates the limit:

$$
f'(x) = 2x + 0 = 2x
$$

---

### 2. Where the Limit Is Used in the Calculation

The limit operation $\lim_{h \to 0}$ plays two crucial roles in the derivation:

1. **Before Step 4 (Justifying the Cancellation of $h$):** Inside a limit as $h \to 0$, $h$ approaches $0$ without ever equaling $0$ ($0 < \lvert h \rvert$). This guarantees $h \neq 0$, making the algebraic cancellation $\frac{h(2x + h)}{h} = 2x + h$ completely valid (whereas plugging $h = 0$ directly into the original difference quotient would produce the undefined expression $\frac{0}{0}$).
2. **In Step 4 (Passing from Secant Slope to Tangent Slope):** For any $h \neq 0$, the simplified expression $2x + h$ represents the slope of the **secant line** connecting $(x, x^2)$ and $(x + h, (x + h)^2)$. Taking $\lim_{h \to 0} (2x + h) = 2x + 0 = 2x$ collapses the secant interval to zero width, eliminating the residual $+h$ term and yielding the exact instantaneous slope of the **tangent line** at $x$.

---

### 3. Comparison with the Power Rule

* **Power Rule Formula:** $\frac{d}{dx}[x^n] = n x^{n-1}$.
* **Application to $f(x) = x^2$ ($n = 2$):**

$$
\frac{d}{dx}\left(x^2\right) = 2x^{2 - 1} = 2x^1 = 2x
$$

* **Comparison & Takeaway:** Both methods produce the exact same derivative, $f'(x) = 2x$. The Power Rule is not a separate coincidence—it is a general shortcut proved once and for all using the exact same limit definition (via the Binomial Theorem $(x + h)^n = x^n + n x^{n-1}h + O(h^2)$) so we do not have to expand and take limits from scratch every time we differentiate a power function.

---

### 4. Simple Verification at $x = 3$

At $x = 3$, the formula gives $f'(3) = 2(3) = 6$. Checking the difference quotient $\frac{f(3 + h) - f(3)}{h} = 6 + h$ for shrinking values of $h$:

* $h = 0.1 \implies \frac{3.1^2 - 3^2}{0.1} = \frac{9.61 - 9}{0.1} = 6.1$
* $h = 0.01 \implies \frac{3.01^2 - 3^2}{0.01} = \frac{9.0601 - 9}{0.01} = 6.01$
* $h = 0.001 \implies \frac{3.001^2 - 3^2}{0.001} = \frac{9.006001 - 9}{0.001} = 6.001 \longrightarrow 6 \text{ as } h \to 0$
