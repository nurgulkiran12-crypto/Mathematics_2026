## Question

Problem 10. The Tangent Line as an Application of the Derivative
For

$$
f(x) = x^2 - 3x + 1
$$

find the equation of the tangent line at the point with $x = 2$. Give the point of tangency, the value $f'(2)$, the equation of the line, and verify that the point lies on the obtained tangent line.

## Solution

### 1. Finding the Point of Tangency

To determine the exact coordinates $(x_0, y_0)$ of the point of tangency at $x_0 = 2$, evaluate the original function $f(x) = x^2 - 3x + 1$ at $x = 2$:

$$
f(2) = (2)^2 - 3(2) + 1 = 4 - 6 + 1 = -1
$$

* **Point of tangency:** $(2, -1)$

---

### 2. Computing the Derivative $f'(x)$ and the Slope $f'(2)$

The derivative $f'(x)$ gives the instantaneous rate of change of $f(x)$ and the slope of the tangent line at any point $x$. Differentiating $f(x) = x^2 - 3x + 1$ term-by-term using the **Sum/Difference Rule**, **Constant Multiple Rule**, **Power Rule**, and **Constant Rule**:

$$
f'(x) = \frac{d}{dx}(x^2) - 3\frac{d}{dx}(x) + \frac{d}{dx}(1) = 2x - 3
$$

Now substitute $x = 2$ into $f'(x)$ to obtain the slope $m_{\text{tan}}$ of the tangent line at $(2, -1)$:

$$
f'(2) = 2(2) - 3 = 4 - 3 = 1
$$

* **Slope of the tangent line:** $m_{\text{tan}} = f'(2) = 1$ (since $f'(2) = 1 > 0$, the tangent line rises at a $45^\circ$ angle from left to right).

---

### 3. Finding the Equation of the Tangent Line

Using the point-slope form of a line, $y - y_0 = m_{\text{tan}}(x - x_0)$, with $(x_0, y_0) = (2, -1)$ and $m_{\text{tan}} = 1$:

$$
y - (-1) = 1(x - 2)
$$

$$
y + 1 = x - 2
$$

Subtracting $1$ from both sides gives the slope-intercept form:

$$
y = x - 3
$$

* **Equation of the tangent line:** $y = x - 3$

---

### 4. Verification That the Point Lies on the Tangent Line (and Tangency Check)

1. **Incidence Check (Point Lies on the Line):** Substitute the coordinates of the point of tangency $(x, y) = (2, -1)$ into the line equation $y = x - 3$:

$$
\text{Left-hand side: } y = -1
$$

$$
\text{Right-hand side: } x - 3 = 2 - 3 = -1
$$

Since $-1 = -1$, the point $(2, -1)$ lies on the line $y = x - 3$.

2. **Algebraic Tangency Check (Double Root at $x = 2$):** Setting the parabola equal to the tangent line confirms they meet exclusively at $x = 2$ without crossing:

$$
x^2 - 3x + 1 = x - 3 \iff x^2 - 4x + 4 = 0 \iff (x - 2)^2 = 0
$$

The repeated root $x = 2$ confirms that $y = x - 3$ is indeed the unique tangent line to $f(x) = x^2 - 3x + 1$ at $(2, -1)$.
