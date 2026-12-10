## Question

Problem 15. The Difference Quotient as a Check of the Derivative
Choose one function from the problem set and a point $x_0$ at which the derivative exists. Compute $f'(x_0)$ exactly, and then calculate

$$
\frac{f(x_0 + h) - f(x_0)}{h}
$$

for $h = 1$, $0.1$, and $0.01$. Compare the values with $f'(x_0)$ and explain why the difference quotient approaching a single number is consistent with the definition of the derivative, while a few computations do not replace a limit argument.

## Solution

### 1. Chosen Function, Point $x_0$, and Exact Derivative $f'(x_0)$

Choose the quadratic polynomial from Problem 10,

$$
f(x) = x^2 - 3x + 1,
$$

and select the point $x_0 = 2$ (where $f(x)$ is a polynomial and therefore differentiable everywhere on $\mathbb{R}$).

#### Exact Value of $f'(2)$

Differentiating $f(x) = x^2 - 3x + 1$ using the **Sum/Difference**, **Constant Multiple**, **Power**, and **Constant Rules** gives:

$$
f'(x) = 2x - 3
$$

Evaluating at $x_0 = 2$:

$$
f'(2) = 2(2) - 3 = 4 - 3 = 1
$$

* **Exact Derivative:** $f'(2) = 1$.

---

### 2. Computing the Difference Quotient for $h = 1$, $0.1$, and $0.01$

First, evaluate $f(x_0) = f(2)$:

$$
f(2) = 2^2 - 3(2) + 1 = 4 - 6 + 1 = -1
$$

Now compute the difference quotient $Q(h) = \frac{f(2 + h) - f(2)}{h}$ for each specified step size $h$:

#### Case 1: $h = 1$

$$
f(2 + 1) = f(3) = 3^2 - 3(3) + 1 = 9 - 9 + 1 = 1
$$

$$
\frac{f(3) - f(2)}{1} = \frac{1 - (-1)}{1} = \frac{2}{1} = 2
$$

#### Case 2: $h = 0.1$

$$
f(2 + 0.1) = f(2.1) = (2.1)^2 - 3(2.1) + 1 = 4.41 - 6.3 + 1 = -0.89
$$

$$
\frac{f(2.1) - f(2)}{0.1} = \frac{-0.89 - (-1)}{0.1} = \frac{0.11}{0.1} = 1.1
$$

#### Case 3: $h = 0.01$

$$
f(2 + 0.01) = f(2.01) = (2.01)^2 - 3(2.01) + 1 = 4.0401 - 6.03 + 1 = -0.9899
$$

$$
\frac{f(2.01) - f(2)}{0.01} = \frac{-0.9899 - (-1)}{0.01} = \frac{0.0101}{0.01} = 1.01
$$

---

### 3. Comparison with the Exact Derivative $f'(2) = 1$

| Step Size $h$ | Point $2 + h$ | Value $f(2 + h)$ | Difference Quotient $\frac{f(2 + h) - f(2)}{h}$ | Error $\lvert Q(h) - f'(2) \rvert$ |
| :--- | :--- | :--- | :--- | :--- |
| $h = 1$ | $3$ | $1$ | $2$ | $\lvert 2 - 1 \rvert = 1$ |
| $h = 0.1$ | $2.1$ | $-0.89$ | $1.1$ | $\lvert 1.1 - 1 \rvert = 0.1$ |
| $h = 0.01$ | $2.01$ | $-0.9899$ | $1.01$ | $\lvert 1.01 - 1 \rvert = 0.01$ |
| **$h \to 0$ (Limit)** | **$2$** | **$-1$** | **$f'(2) = 1$** | **$0$** |

* **Numerical Pattern:** As $h$ shrinks by a factor of $10$ at each stage ($1 \to 0.1 \to 0.01$), the difference quotient values ($2 \to 1.1 \to 1.01$) approach the exact derivative $f'(2) = 1$, and the approximation error $\lvert Q(h) - 1 \rvert$ decreases linearly at the exact same rate ($1 \to 0.1 \to 0.01$).

---

### 4. Consistency with the Derivative Definition vs. Why Finite Checks Do Not Replace a Proof

1. **Why the Numerical Trend Is Consistent with the Definition of the Derivative:**
   * By definition, $f'(x_0) = \lim_{h \to 0} \frac{f(x_0 + h) - f(x_0)}{h}$, which means that for every nonzero increment $h$ sufficiently close to $0$, the secant slope $\frac{f(x_0 + h) - f(x_0)}{h}$ must lie arbitrarily close to $f'(x_0)$.
   * Algebraically, for $f(x) = x^2 - 3x + 1$ at $x_0 = 2$ and any $h \neq 0$:
     $$\frac{f(2 + h) - f(2)}{h} = \frac{[(2 + h)^2 - 3(2 + h) + 1] - (-1)}{h} = \frac{(4 + 4h + h^2 - 6 - 3h + 1) + 1}{h} = \frac{h + h^2}{h} = 1 + h$$
     This exact identity explains why $Q(1) = 1 + 1 = 2$, $Q(0.1) = 1 + 0.1 = 1.1$, and $Q(0.01) = 1 + 0.01 = 1.01$ all exceed $1$ by exactly $h$, and why $\lim_{h \to 0} (1 + h) = 1$.

2. **Why a Few Computations Do Not Replace a Limit Argument:**
   * **Only Right-Hand Steps ($h > 0$) Were Tested:** The derivative requires a **two-sided** limit ($h \to 0^+$ and $h \to 0^-$). Testing only $h = 1, 0.1, 0.01$ ignores $h < 0$; for instance, at a corner like $g(x) = \lvert x \rvert$ at $x_0 = 0$, the right-hand quotients for $h = 1, 0.1, 0.01$ all equal $1$, yet $g'(0)$ does not exist because $h < 0$ yields $-1$.
   * **Infinitely Many Smaller Values of $h$ Remain Unchecked:** A limit requires $\left\lvert \frac{f(x_0 + h) - f(x_0)}{h} - L \right\rvert < \varepsilon$ for **all** $0 < \lvert h \rvert < \delta$. Three sample points cannot rule out wild oscillations or blow-up at scales smaller than $h = 0.01$ (for example, adding $h^2 \sin(\pi / h)$ gives $0$ at $h = 1, 0.1, 0.01$, yet alters behavior on finer scales).
   * **Conclusion:** Finite difference-quotient evaluations serve as a reliable **numerical sanity check** against algebraic differentiation errors, whereas only a symbolic limit proof (or general differentiation theorems proved from limits) establishes that the derivative exists and equals $1$.
