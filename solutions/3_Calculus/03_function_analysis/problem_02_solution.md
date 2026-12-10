Question

Problem 2. A Parabola from the Perspective of the Derivative

For

$$f(x) = x^2 - 4x + 1,$$

find the minimum using the derivative. Compare the result with the vertex form and explain why both approaches lead to the same point.

Solution
1. Finding the Minimum with the Derivative

The function $f(x) = x^2 - 4x + 1$ is a polynomial, so its domain is $D_f = \mathbb{R}$ and it is differentiable everywhere.

Using the Power Rule:

$$f'(x) = 2x - 4$$

Critical point (where $f'(x) = 0$):

$$2x - 4 = 0 \implies x = 2$$

Sign analysis of $f'(x)$:

Interval	Test point	$f'(x)$	Behavior of $f$
$(-\infty, 2)$	$f'(0) = -4$	$-$	decreasing
$(2, +\infty)$	$f'(3) = 2$	$+$	increasing

By the First Derivative Test, $f'$ changes from $-$ to $+$ at $x = 2$, so there is a minimum there:

$$f(2) = 2^2 - 4(2) + 1 = 4 - 8 + 1 = -3$$

Second Derivative Test: $f''(x) = 2 > 0$ for all $x$, so $f$ is concave up everywhere, which confirms a minimum at $x = 2$.

Because $f$ decreases on all of $(-\infty, 2)$ and increases on all of $(2, +\infty)$, this is the global minimum:

$$\text{Minimum point: } (2, -3)$$
2. Finding the Vertex with the Vertex Form

Complete the square:

$$f(x) = x^2 - 4x + 1 = (x^2 - 4x + 4) - 4 + 1 = (x - 2)^2 - 3$$

This is the vertex form $f(x) = a(x - h)^2 + k$ with $a = 1$, $h = 2$, $k = -3$, so the vertex is:

$$(h, k) = (2, -3)$$

Since $(x - 2)^2 \geq 0$ with equality only at $x = 2$, we get $f(x) \geq -3$ for all $x$, so the minimum value is $-3$, attained at $x = 2$.

3. Comparison: Why Both Approaches Give the Same Point

Both methods give the same point, $(2, -3)$. This is no coincidence, for three reasons:

It is the same function written in two forms. $x^2 - 4x + 1$ and $(x - 2)^2 - 3$ are equal for every $x$, so they have the same graph and the same lowest point.
Differentiating the vertex form gives the same derivative.
$$\frac{d}{dx}\left[(x - 2)^2 - 3\right] = 2(x - 2) = 2x - 4$$

This is exactly $f'(x)$ from Section 1. In general, for $f(x) = a(x - h)^2 + k$ we have $f'(x) = 2a(x - h)$, which is zero exactly at $x = h$, the vertex.

The geometric meaning is the same. The vertex is the point where the parabola turns around. The derivative detects this as the place where the tangent line is horizontal ($f'(x) = 0$), and the vertex form shows it as the place where the squared term vanishes.

For a general parabola $f(x) = ax^2 + bx + c$, the derivative gives $f'(x) = 2ax + b = 0$, so $x = -\dfrac{b}{2a}$. Completing the square gives the same $h = -\dfrac{b}{2a}$. Here, $x = -\dfrac{-4}{2 \cdot 1} = 2$ ✓.

4. Simple Verification
Tangent at the vertex: $f'(2) = 2(2) - 4 = 0$, so the tangent line at $(2, -3)$ is horizontal.
Symmetry check: $f(1) = 1 - 4 + 1 = -2$ and $f(3) = 9 - 12 + 1 = -2$. Points equally far from $x = 2$ have equal values, which confirms the axis of symmetry $x = 2$.
Value check: every other point is higher than $-3$, for example $f(0) = 1$ and $f(4) = 1$.
