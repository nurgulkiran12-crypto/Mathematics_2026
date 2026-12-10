## Question

Problem 1. Derivative of a Polynomial and the Slope of a Tangent Line
For

$$
f(x) = 3x^5 - 2x^3 + 7x - 4
$$

find $f'(x)$. Then compute $f'(0)$ and $f'(1)$, determine the signs of the obtained values, and explain what they say about the slope of the tangent line to the graph at these two points.

## Solution

### 1. Computing the Derivative $f'(x)$

Because $f(x) = 3x^5 - 2x^3 + 7x - 4$ is a polynomial, it is a linear combination of power functions. We differentiate term-by-term using the following basic differentiation rules:

1. **Sum and Difference Rule:** $\frac{d}{dx}[u(x) \pm v(x)] = u'(x) \pm v'(x)$ allows us to differentiate each term separately.
2. **Constant Multiple Rule:** $\frac{d}{dx}[c \cdot u(x)] = c \cdot u'(x)$ lets us pull numerical coefficients ($3$, $-2$, and $7$) outside the derivative.
3. **Power Rule:** $\frac{d}{dx}[x^n] = n x^{n-1}$ applies to each power of $x$ ($x^5$, $x^3$, and $x^1$).
4. **Constant Rule:** $\frac{d}{dx}[c] = 0$ applies to the constant term $-4$, because a constant has zero rate of change.

Applying these rules step by step:

$$
f'(x) = \frac{d}{dx}\left(3x^5 - 2x^3 + 7x - 4\right)
$$

$$
= 3 \cdot \frac{d}{dx}(x^5) - 2 \cdot \frac{d}{dx}(x^3) + 7 \cdot \frac{d}{dx}(x^1) - \frac{d}{dx}(4)
$$

$$
= 3(5x^4) - 2(3x^2) + 7(1x^0) - 0
$$

$$
= 15x^4 - 6x^2 + 7
$$

---

### 2. Evaluating $f'(0)$ and $f'(1)$ and Determining Their Signs

#### At $x = 0$

Substitute $x = 0$ into $f'(x) = 15x^4 - 6x^2 + 7$:

$$
f'(0) = 15(0)^4 - 6(0)^2 + 7 = 0 - 0 + 7 = 7
$$

* **Sign:** $f'(0) = 7 > 0$ (**positive**).

#### At $x = 1$

Substitute $x = 1$ into $f'(x) = 15x^4 - 6x^2 + 7$:

$$
f'(1) = 15(1)^4 - 6(1)^2 + 7 = 15 - 6 + 7 = 16
$$

* **Sign:** $f'(1) = 16 > 0$ (**positive**).

---

### 3. Geometric Interpretation: Slope of the Tangent Line and Rate of Change

The derivative $f'(a)$ measures the instantaneous rate of change of $f(x)$ at $x = a$ and equals the slope $m_{\text{tan}}$ of the tangent line to the graph $y = f(x)$ at the point $(a, f(a))$:

| Point $x = a$ | Point on Graph $(a, f(a))$ | Derivative $f'(a)$ | Sign | Geometric Meaning for the Tangent Line and Graph |
| :--- | :--- | :--- | :--- | :--- |
| $x = 0$ | $(0, -4)$ | $7$ | Positive ($> 0$) | The tangent line at $(0, -4)$ rises from left to right with slope $m = 7$ ($y = 7x - 4$). Near $x = 0$, $f(x)$ is increasing at an instantaneous rate of $7$ units of $y$ per unit of $x$. |
| $x = 1$ | $(1, 4)$ | $16$ | Positive ($> 0$) | The tangent line at $(1, 4)$ rises even more steeply from left to right with slope $m = 16$ ($y = 16x - 12$). Near $x = 1$, $f(x)$ is increasing more than twice as fast as at $x = 0$. |

* **Overall Conclusion:** Because both $f'(0) = 7$ and $f'(1) = 16$ are **strictly positive**, the tangent lines at both $(0, -4)$ and $(1, 4)$ slant upward (have positive slope), indicating that the function $f(x)$ is locally increasing at both points—and rising significantly steeper at $x = 1$ than at $x = 0$.

---

### 4. Simple Verification via Difference Quotient Near $x = 0$

As a quick numerical sanity check at $x = 0$, evaluate the average rate of change over a tiny interval $[0, 0.001]$:

$$
f(0) = -4, \qquad f(0.001) = 3(0.001)^5 - 2(0.001)^3 + 7(0.001) - 4 \approx -3.993000002
$$

$$
\frac{f(0.001) - f(0)}{0.001 - 0} \approx \frac{0.006999998}{0.001} \approx 7.000
$$

This closely matches the exact derivative $f'(0) = 7$.
