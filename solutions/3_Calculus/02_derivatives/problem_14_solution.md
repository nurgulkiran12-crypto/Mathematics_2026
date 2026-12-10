## Question

Problem 14. Continuity and Differentiability of a Piecewise Function
Investigate the behavior at $x = 0$ of

$$
f(x) = \begin{cases}
x^2, & x \ge 0, \\
ax, & x < 0.
\end{cases}
$$

For which values of $a$ is the function continuous? For which values do the one-sided derivatives exist and agree? For which value of $a$ is the function differentiable? Explain why continuity alone is not sufficient.

## Solution

### 1. Continuity Analysis at $x = 0$

A function $f(x)$ is continuous at $x = 0$ if and only if:
1. $f(0)$ is defined,
2. $\lim_{x \to 0} f(x)$ exists (meaning $\lim_{x \to 0^-} f(x) = \lim_{x \to 0^+} f(x)$), and
3. $\lim_{x \to 0} f(x) = f(0)$.

Compute each component at $x = 0$:

* **Function value at $x = 0$:** Using the top branch ($x \ge 0$),
  $$f(0) = 0^2 = 0$$
* **Right-hand limit ($x \to 0^+$):** For $x > 0$, $f(x) = x^2$, so
  $$\lim_{x \to 0^+} f(x) = \lim_{x \to 0^+} x^2 = 0^2 = 0$$
* **Left-hand limit ($x \to 0^-$):** For $x < 0$, $f(x) = ax$, so
  $$\lim_{x \to 0^-} f(x) = \lim_{x \to 0^-} (ax) = a(0) = 0$$

Because $\lim_{x \to 0^-} f(x) = 0 = \lim_{x \to 0^+} f(x) = f(0)$ holds regardless of the value of $a$, the two pieces always meet at the origin $(0, 0)$ without any jump or gap.

* **Conclusion for Continuity:** $f(x)$ is continuous at $x = 0$ for **all real values of $a$** ($a \in \mathbb{R}$).

---

### 2. One-Sided Derivatives at $x = 0$

Because the formula for $f(x)$ switches at $x = 0$, we compute the left-hand derivative $f'_-(0)$ and the right-hand derivative $f'_+(0)$ directly from the limit definition of the derivative:

#### Right-Hand Derivative ($f'_+(0)$)

For $h > 0$, we have $0 + h = h > 0$, so $f(h) = h^2$ and $f(0) = 0$:

$$
f'_+(0) = \lim_{h \to 0^+} \frac{f(0 + h) - f(0)}{h} = \lim_{h \to 0^+} \frac{h^2 - 0}{h} = \lim_{h \to 0^+} h = 0
$$

* Thus, $f'_+(0) = 0$ exists for all $a \in \mathbb{R}$ (the right-hand parabola $y = x^2$ flattens out horizontally at $(0, 0)$).

#### Left-Hand Derivative ($f'_-(0)$)

For $h < 0$, we have $0 + h = h < 0$, so $f(h) = ah$ and $f(0) = 0$:

$$
f'_-(0) = \lim_{h \to 0^-} \frac{f(0 + h) - f(0)}{h} = \lim_{h \to 0^-} \frac{ah - 0}{h} = \lim_{h \to 0^-} a = a
$$

* Thus, $f'_-(0) = a$ exists for all $a \in \mathbb{R}$ (the left-hand ray $y = ax$ approaches $(0, 0)$ with constant slope $a$).

#### When Do the One-Sided Derivatives Exist and Agree?

* Both one-sided derivatives $f'_-(0) = a$ and $f'_+(0) = 0$ **exist** as finite real numbers for every $a \in \mathbb{R}$.
* They **agree** ($f'_-(0) = f'_+(0)$) if and only if:

$$
a = 0
$$

---

### 3. Differentiability at $x = 0$

By definition, $f'(0) = \lim_{h \to 0} \frac{f(0 + h) - f(0)}{h}$ exists if and only if $f$ is continuous at $0$ and both one-sided derivatives exist and are equal ($f'_-(0) = f'_+(0)$):

| Parameter Value | Continuity at $x = 0$ | Left Slope $f'_-(0)$ | Right Slope $f'_+(0)$ | Differentiability at $x = 0$ | Geometric Shape at $(0, 0)$ |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **$a \neq 0$** | Continuous | $a \neq 0$ | $0$ | **Not differentiable** | Sharp corner (kink) where line $y = ax$ meets parabola $y = x^2$ at a non-zero angle. |
| **$a = 0$** | Continuous | $0$ | $0$ | **Differentiable ($f'(0) = 0$)** | Smooth transition where horizontal line $y = 0$ meets $y = x^2$ with a shared horizontal tangent. |

* **Conclusion for Differentiability:** $f(x)$ is differentiable at $x = 0$ **only for $a = 0$**, in which case $f'(0) = 0$.

---

### 4. Why Continuity Alone Is Not Sufficient for Differentiability

1. **Continuity Controls Position, Not Direction (Slope):** Continuity at $x = 0$ guarantees only that the left and right pieces meet at the same height ($y = 0$) without breaking apart. Differentiability imposes a strictly stronger geometric requirement: zooming in arbitrarily close to $(0, 0)$ must make the graph look like a **single non-vertical straight line** (a unique tangent line).
2. **Sharp Corners Break Uniqueness of the Tangent Line:** When $a \neq 0$ (for example, $a = -1$, which gives $f(x) = -x$ for $x < 0$ and $f(x) = x^2$ for $x \ge 0$), the graph is connected at $(0, 0)$, so it is continuous. However, approaching $(0, 0)$ from the left gives slope $-1$, whereas approaching from the right gives slope $0$. Because these limiting slopes disagree, the two-sided difference quotient limit $\lim_{h \to 0} \frac{f(h) - f(0)}{h}$ does not exist, leaving a **sharp corner** with no unique tangent line.
3. **General Principle:** Every differentiable function is necessarily continuous, but the converse is false—continuity is a **necessary** condition for differentiability, not a **sufficient** one.
