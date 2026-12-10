Question

Problem 1. A Cubic Polynomial

Analyze the monotonicity and extrema of

$$f(x) = x^3 - 3x^2 + 2.$$

Sketch the graph based on the results and mark the critical points.

Solution
1. Determining the Domain of $f(x)$

The function $f(x) = x^3 - 3x^2 + 2$ is a polynomial. A polynomial is defined and continuous for all real numbers:

$$D_f = \mathbb{R} = (-\infty, +\infty)$$
2. Zeros and Intercepts

Since $f(1) = 1 - 3 + 2 = 0$, $x = 1$ is a root, so $(x - 1)$ is a factor. Factoring:

$$f(x) = (x - 1)(x^2 - 2x - 2)$$

Solving $x^2 - 2x - 2 = 0$ with the quadratic formula:

$$x = \frac{2 \pm \sqrt{4 + 8}}{2} = 1 \pm \sqrt{3}$$

So the zeros are:

$$x = 1 - \sqrt{3} \approx -0.732, \qquad x = 1, \qquad x = 1 + \sqrt{3} \approx 2.732$$

The y-intercept is $f(0) = 2$.

3. Limits and Asymptotes

The leading term $x^3$ dominates as $|x| \to \infty$:

$$\lim_{x \to +\infty} f(x) = +\infty, \qquad \lim_{x \to -\infty} f(x) = -\infty$$

(Note: Since $f$ is a polynomial, it has no vertical, horizontal, or oblique asymptotes.)

4. Computing the First Derivative, Monotonicity, and Extrema

Using the Power Rule:

$$f'(x) = 3x^2 - 6x = 3x(x - 2)$$

Critical points (where $f'(x) = 0$):

$$3x(x - 2) = 0 \implies x = 0 \quad \text{or} \quad x = 2$$

Sign analysis of $f'(x)$:

Interval	Test point	$f'(x)$	Behavior of $f$
$(-\infty, 0)$	$f'(-1) = 9$	$+$	increasing
$(0, 2)$	$f'(1) = -3$	$-$	decreasing
$(2, +\infty)$	$f'(3) = 9$	$+$	increasing

By the First Derivative Test:

At $x = 0$, $f'$ changes from $+$ to $-$, so there is a local maximum: $f(0) = 2$, i.e. the point $(0, 2)$.
At $x = 2$, $f'$ changes from $-$ to $+$, so there is a local minimum: $f(2) = 8 - 12 + 2 = -2$, i.e. the point $(2, -2)$.

(Note: Because $\lim_{x \to \pm\infty} f(x) = \pm\infty$, these are only local extrema, not global ones.)

5. Second Derivative and Convexity
$$f''(x) = 6x - 6 = 6(x - 1)$$
For $x < 1$: $f''(x) < 0$, so $f$ is concave down.
For $x > 1$: $f''(x) > 0$, so $f$ is concave up.
At $x = 1$: $f''$ changes sign, so $(1, 0)$ is an inflection point.

Second Derivative Test (confirming the extrema):

$f''(0) = -6 < 0$, confirming a local maximum at $x = 0$.
$f''(2) = 6 > 0$, confirming a local minimum at $x = 2$.
6. Sketching the Graph

Summary of key points to mark:

Feature	Point
Local maximum	$(0, 2)$
Local minimum	$(2, -2)$
Inflection point	$(1, 0)$
Zeros	$(1 - \sqrt{3}, 0)$, $(1, 0)$, $(1 + \sqrt{3}, 0)$

Reading the graph from left to right: it rises from $-\infty$, crosses the x-axis at $x \approx -0.73$, and reaches the local maximum $(0, 2)$. It then decreases (concave down), passes through the inflection point $(1, 0)$ where it turns concave up, and reaches the local minimum $(2, -2)$. Finally, it increases, crosses the x-axis at $x \approx 2.73$, and goes to $+\infty$.

<img width="885" height="684" alt="image" src="https://github.com/user-attachments/assets/96a5abe3-14fa-4820-bebe-1dc762353db7" />

