Question

Problem 4. A Function with Two Vertical Asymptotes

Analyze

$$f(x) = \frac{1}{x^2 - 1}.$$

Determine the domain, asymptotes, sign, and monotonicity on the intervals of the domain. Explain why each interval must be analyzed separately.

Solution
1. Determining the Domain of $f(x)$

$f$ is a rational function, so it is undefined where the denominator is zero:

$$x^2 - 1 = 0 \implies (x - 1)(x + 1) = 0 \implies x = \pm 1$$
$$D_f = \mathbb{R} \setminus \{-1, 1\} = (-\infty, -1) \cup (-1, 1) \cup (1, +\infty)$$

The domain splits into three separate intervals.

2. Zeros, Intercepts, and Symmetry

The numerator is the constant $1$, so $f(x) \neq 0$ for every $x$: there are no zeros. The y-intercept is:

$$f(0) = \frac{1}{0 - 1} = -1$$

Since $f(-x) = \frac{1}{(-x)^2 - 1} = f(x)$, the function is even, so its graph is symmetric about the y-axis. It is enough to understand $x \ge 0$ and mirror the result.

3. Asymptotes

Vertical asymptotes at $x = 1$ and $x = -1$. At both points the denominator is $0$ and the numerator is $1 \neq 0$. The one-sided limits depend on the sign of $x^2 - 1$:

$$\lim_{x \to 1^+} f(x) = +\infty, \qquad \lim_{x \to 1^-} f(x) = -\infty$$
$$\lim_{x \to -1^-} f(x) = +\infty, \qquad \lim_{x \to -1^+} f(x) = -\infty$$

(For $x \to 1^+$: $x^2 - 1 \to 0^+$. For $x \to 1^-$: $x^2 - 1 \to 0^-$. For $x \to -1^-$: $x^2 > 1$, so $x^2 - 1 \to 0^+$. For $x \to -1^+$: $x^2 < 1$, so $x^2 - 1 \to 0^-$.)

Horizontal asymptote at $y = 0$.

$$\lim_{x \to \pm\infty} \frac{1}{x^2 - 1} = 0$$

There is no oblique asymptote.

4. Sign Analysis

The sign of $f$ equals the sign of $x^2 - 1$:

Interval	Sign of $x^2 - 1$	Sign of $f(x)$
$(-\infty, -1)$	$+$	$+$ (above the x-axis)
$(-1, 1)$	$-$	$-$ (below the x-axis)
$(1, +\infty)$	$+$	$+$ (above the x-axis)
5. First Derivative and Monotonicity

Writing $f(x) = (x^2 - 1)^{-1}$ and using the Chain Rule:

$$f'(x) = -(x^2 - 1)^{-2} \cdot 2x = \frac{-2x}{(x^2 - 1)^2}, \qquad x \neq \pm 1$$

The denominator $(x^2 - 1)^2$ is positive on the whole domain, so the sign of $f'$ is the sign of $-2x$. The only critical point is $x = 0$ (which lies in $D_f$).

Interval	Sign of $f'(x)$	Behavior of $f$
$(-\infty, -1)$	$+$ (since $x < 0$)	increasing
$(-1, 0)$	$+$ (since $x < 0$)	increasing
$(0, 1)$	$-$ (since $x > 0$)	decreasing
$(1, +\infty)$	$-$ (since $x > 0$)	decreasing

Local extremum: at $x = 0$, $f'$ changes from $+$ to $-$, so there is a local maximum at $(0, -1)$. It is not a global maximum, because $f \to +\infty$ near the asymptotes.

6. Second Derivative and Convexity (supporting information)
$$f''(x) = \frac{6x^2 + 2}{(x^2 - 1)^3}$$

The numerator is always positive, so the sign of $f''$ equals the sign of $(x^2 - 1)^3$, that is, of $x^2 - 1$:

On $(-\infty, -1)$ and $(1, +\infty)$: $f'' > 0$, so $f$ is concave up.
On $(-1, 1)$: $f'' < 0$, so $f$ is concave down.

Check: $f''(0) = \frac{2}{(-1)^3} = -2 < 0$, which confirms the local maximum at $x = 0$. There are no inflection points, because the sign changes occur only at $x = \pm 1$, which are not in the domain.

7. Why Each Interval Must Be Analyzed Separately
The function is not continuous across $x = \pm 1$. At each vertical asymptote $f$ is undefined and blows up. The graph consists of three disconnected pieces, so there is no way to move from one interval to the next along the graph.
The sign of $f$ flips across each asymptote. On $(-\infty, -1)$ the function is positive, on $(-1, 1)$ it is negative, and on $(1, +\infty)$ it is positive again. Conclusions drawn on one interval do not carry over to the next.
Monotonicity statements only make sense on intervals. The Mean Value Theorem, which links the sign of $f'$ to increasing or decreasing behavior, requires $f$ to be continuous on a closed interval and differentiable inside it. This fails if the interval contains $\pm 1$. A "decreasing on the whole domain" claim would be false here. For example, $-2 < 0$ but $f(-2) = \frac13 > f(0) = -1$, and $0 < 2$ but $f(0) = -1 < f(2) = \frac13$.
The limits at the ends of each interval are different. Each interval has its own boundary behavior:
$(-\infty, -1)$: from $0^+$ (at $-\infty$) up to $+\infty$ (at $-1^-$).
$(-1, 1)$: from $-\infty$ (at $-1^+$) up to $-1$ at $x = 0$, then back down to $-\infty$ (at $1^-$).
$(1, +\infty)$: from $+\infty$ (at $1^+$) down to $0^+$ (at $+\infty$).
8. Sketching the Graph
Feature	Value
Domain	$\mathbb{R} \setminus \{-1, 1\}$
Zeros	none
y-intercept	$(0, -1)$
Vertical asymptotes	$x = -1$, $x = 1$
Horizontal asymptote	$y = 0$
Local maximum	$(0, -1)$
Symmetry	even (about the y-axis)
Range	$(-\infty, -1] \cup (0, +\infty)$
Graph of f(x) = 1/(x^2 - 1)
9. Simple Verification
At $x = 2$: $f(2) = \frac{1}{3} > 0$ and $f'(2) = \frac{-4}{9} < 0$, which matches the positive, decreasing right branch ✓
At $x = -2$: $f(-2) = \frac{1}{3}$ and $f'(-2) = \frac{4}{9} > 0$, which matches the mirror image on the left ✓
At $x = 0.5$: $f(0.5) = \frac{1}{-0.75} = -\frac{4}{3} < -1$, so the middle piece lies below its maximum $-1$ ✓


<img width="892" height="684" alt="image" src="https://github.com/user-attachments/assets/649c7703-4ec7-4565-9dcb-8b6af2c71d29" />
