## Question

Problem 13. A Multi-Layer Composition
For

$$
f(x) = e^{\sin(x^2)}
$$

compute the derivative. First write the layers

$$
x \longrightarrow x^2 \longrightarrow \sin(x^2) \longrightarrow e^{\sin(x^2)}
$$

and explain why differentiation moves through them in the reverse order.

## Solution

### 1. Decomposition into Composition Layers

Reading from the innermost input $x$ outward to the final output $f(x)$, the function $f(x) = e^{\sin(x^2)}$ is built from three successive transformations:

$$
x \longrightarrow u = x^2 \longrightarrow v = \sin(u) = \sin(x^2) \longrightarrow y = e^v = e^{\sin(x^2)}
$$

Explicitly, the three component functions are:

1. **Innermost layer:** $u(x) = x^2$ (squaring)
2. **Middle layer:** $v(u) = \sin u$ (sine function, with $u$ in radians)
3. **Outermost layer:** $y(v) = e^v$ (natural exponential function)

---

### 2. Why Differentiation Moves Through the Layers in Reverse Order

When **evaluating** $f(x)$ for a specific input $x$, you work from the **inside out** ($x \to u \to v \to y$), because you cannot apply $\sin$ until you have computed $u = x^2$, and you cannot apply $e^{(\cdot)}$ until you have computed $v = \sin(x^2)$.

When **differentiating** $f(x)$, the **Chain Rule** reverses this direction—moving from the **outside in** ($y \to v \to u \to x$)—for two fundamental reasons:

1. **Structural Peeling of Functions:** To find the rate of change of the final output $y = e^v$, you must first differentiate the **outermost** operation that actually produces $y$ (the exponential function $e^v$), holding its entire inner argument $v = \sin(x^2)$ intact. Only after peeling off the exponential layer are you left with $\frac{dv}{dx} = \frac{d}{dx}[\sin(x^2)]$, where $\sin$ is now the outermost remaining operation. Peeling off $\sin$ next exposes the innermost layer $\frac{du}{dx} = \frac{d}{dx}[x^2]$.
2. **Leibniz Product of Rates of Change:** In Leibniz notation, the total sensitivity of $y$ to a small change $\Delta x$ is the product of the local sensitivities across the chain:

$$
\frac{dy}{dx} = \underbrace{\frac{dy}{dv}}_{\text{outermost}} \cdot \underbrace{\frac{dv}{du}}_{\text{middle}} \cdot \underbrace{\frac{du}{dx}}_{\text{innermost}}
$$

Writing each derivative in terms of the variables preceding it naturally starts with $\frac{dy}{dv}$ (evaluated at $v = \sin(x^2)$), multiplies by $\frac{dv}{du}$ (evaluated at $u = x^2$), and finishes with $\frac{du}{dx}$ (evaluated at $x$).

---

### 3. Step-by-Step Computation of $f'(x)$

Compute the derivative of each layer with respect to its own input variable:

* **Outermost layer ($y = e^v$):** $\frac{dy}{dv} = e^v = e^{\sin(x^2)}$
* **Middle layer ($v = \sin u$):** $\frac{dv}{du} = \cos u = \cos(x^2)$
* **Innermost layer ($u = x^2$):** $\frac{du}{dx} = 2x$

Multiply the three derivatives together according to the three-layer **Chain Rule**:

$$
f'(x) = \frac{dy}{dv} \cdot \frac{dv}{du} \cdot \frac{du}{dx}
$$

$$
f'(x) = e^{\sin(x^2)} \cdot \cos(x^2) \cdot (2x)
$$

Writing the algebraic factor first for standard clarity:

$$
f'(x) = 2x \cos(x^2) e^{\sin(x^2)}
$$

---

### 4. Sign Check and Simple Verification Near $x = 0$

* **Sign and Behavior at $x = 0$:** Since $e^{\sin(x^2)} > 0$ for all $x \in \mathbb{R}$, near $x = 0$ (where $\cos(x^2) \approx \cos 0 = 1 > 0$) the sign of $f'(x)$ matches the sign of $2x$:
  * $f'(x) < 0$ for small $x < 0$ (decreasing),
  * $f'(0) = 2(0)\cos(0)e^{\sin(0)} = 0$ (horizontal tangent at $(0, 1)$),
  * $f'(x) > 0$ for small $x > 0$ (increasing).
* **Small-$x$ Series Check:** For $x \approx 0$, $\sin(x^2) \approx x^2$, so $f(x) = e^{\sin(x^2)} \approx e^{x^2} \approx 1 + x^2$. Differentiating $1 + x^2$ gives $2x$, which matches $f'(x) = 2x \cos(x^2) e^{\sin(x^2)} \approx 2x \cdot 1 \cdot 1 = 2x$ near $x = 0$.
