## Question

Problem 3. The Product Rule — Why Is It Needed?
For

$$
f(x) = (x^2 + 1)e^x
$$

compute the derivative. Then compare the correct result with the incorrect idea

$$
f'(x) \stackrel{?}{=} (2x)e^x
$$

and explain which term is missing.

## Solution

### 1. Computing the Derivative Using the Product Rule

The function $f(x) = (x^2 + 1)e^x$ is the product of two differentiable, non-constant functions of $x$:

* $u(x) = x^2 + 1$, with derivative $u'(x) = 2x$
* $v(x) = e^x$, with derivative $v'(x) = e^x$

Because both factors change as $x$ changes, we must apply the **Product Rule**:

$$
\frac{d}{dx}[u(x)v(x)] = u'(x)v(x) + u(x)v'(x)
$$

Substitute $u(x)$, $u'(x)$, $v(x)$, and $v'(x)$ into the formula:

$$
f'(x) = \frac{d}{dx}(x^2 + 1) \cdot e^x + (x^2 + 1) \cdot \frac{d}{dx}(e^x)
$$

$$
= (2x)e^x + (x^2 + 1)e^x
$$

Factoring out the common exponential factor $e^x$ gives the simplified form:

$$
f'(x) = (x^2 + 2x + 1)e^x = (x + 1)^2 e^x
$$

---

### 2. Comparison with the Incorrect Idea $f'(x) \stackrel{?}{=} (2x)e^x$

| Expression | Formula | Value at $x = 0$ | Behavior & Validity |
| :--- | :--- | :--- | :--- |
| **Correct Derivative** | $(2x)e^x + (x^2 + 1)e^x = (x + 1)^2 e^x$ | $(0 + 1)^2 e^0 = 1$ | Accounts for the simultaneous change of **both** factors $(x^2 + 1)$ and $e^x$. |
| **Incorrect Idea** | $(2x)e^x$ | $2(0)e^0 = 0$ | Only differentiates the first factor $(x^2 + 1)$ while treating the second factor $e^x$ as if it were a constant. |

#### Which Term Is Missing and Why?

* **The Missing Term:** Comparing the correct derivative $(2x)e^x + (x^2 + 1)e^x$ against $(2x)e^x$ shows that the entire second term

$$
(x^2 + 1)e^x
$$

is missing.

* **Why This Term Must Appear:**
  1. **Analytical Reason (Definition of the Derivative):** When $x$ increases by a small amount $h$, both factors change: $u(x + h) \approx u(x) + u'(x)h$ and $v(x + h) \approx v(x) + v'(x)h$. Multiplying them gives:

$$
u(x + h)v(x + h) - u(x)v(x) \approx u'(x)v(x)h + u(x)v'(x)h + u'(x)v'(x)h^2
$$

Dividing by $h$ and taking $h \to 0$ leaves **two** first-order contributions: $u'(x)v(x) = (2x)e^x$ (from the change in $x^2 + 1$ while $e^x$ is held at its current value) **plus** $u(x)v'(x) = (x^2 + 1)e^x$ (from the change in $e^x$ while $x^2 + 1$ is held at its current value).
  2. **Geometric / Numerical Check at $x = 0$:** At $x = 0$, the parabola $y = x^2 + 1$ has a horizontal tangent ($u'(0) = 0$), so the naive formula $(2x)e^x$ falsely predicts a horizontal tangent ($f'(0) = 0$). However, $f(x) = (x^2 + 1)e^x$ is strictly increasing through $(0, 1)$ because the exponential factor $e^x$ is growing with slope $e^0 = 1$, contributing the missing term $(0^2 + 1)e^0 = 1$ to give the true slope $f'(0) = 0 + 1 = 1$.
