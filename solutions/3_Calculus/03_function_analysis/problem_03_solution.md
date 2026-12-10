Question

Problem 3. A Rational Function

Analyze the domain, zeros, asymptotes, and monotonicity of

$$f(x) = \frac{x+1}{x-2}.$$

Finally, sketch a graph consistent with all the information obtained.

Solution
1. Determining the Domain of $f(x)$

$f$ is a rational function, so it is defined wherever the denominator is nonzero:

$$x - 2 = 0 \implies x = 2$$
$$D_f = \mathbb{R} \setminus \{2\} = (-\infty, 2) \cup (2, +\infty)$$
2. Zeros and Intercepts

A fraction is zero when its numerator is zero (and the denominator is not):

$$x + 1 = 0 \implies x = -1$$

Since $-1 \in D_f$, the zero is $(-1, 0)$. The y-intercept is:

$$f(0) = \frac{0 + 1}{0 - 2} = -\frac{1}{2}$$
3. Asymptotes

Vertical asymptote at $x = 2$. The denominator vanishes at $x = 2$ while the numerator equals $3 \neq 0$, so:

$$\lim_{x \to 2^+} f(x) = +\infty, \qquad \lim_{x \to 2^-} f(x) = -\infty$$

(For $x \to 2^+$: numerator $\to 3 > 0$, denominator $\to 0^+$. For $x \to 2^-$: numerator $\to 3 > 0$, denominator $\to 0^-$.)

Horizontal asymptote at $y = 1$. Dividing numerator and denominator by $x$:

$$\lim_{x \to \pm\infty} \frac{x + 1}{x - 2} = \lim_{x \to \pm\infty} \frac{1 + \frac{1}{x}}{1 - \frac{2}{x}} = 1$$

Polynomial division gives a helpful form:

$$f(x) = \frac{(x - 2) + 3}{x - 2} = 1 + \frac{3}{x - 2}$$

Since $\frac{3}{x-2} \neq 0$ for every $x$, the graph never crosses $y = 1$. For $x > 2$ it approaches the asymptote from above, and for $x < 2$ from below. There is no oblique asymptote, because the horizontal one already exists.

4. First Derivative and Monotonicity

Using the Quotient Rule with $u = x + 1$ and $v = x - 2$:

$$f'(x) = \frac{(1)(x - 2) - (x + 1)(1)}{(x - 2)^2} = \frac{-3}{(x - 2)^2}, \qquad x \neq 2$$

(Check with $f(x) = 1 + \frac{3}{x-2}$: $f'(x) = -\frac{3}{(x-2)^2}$ ✓.)

Since $(x - 2)^2 > 0$ for all $x \neq 2$, we have $f'(x) < 0$ on the whole domain:

Interval	$f'(x)$	Behavior of $f$
$(-\infty, 2)$	$-$	decreasing
$(2, +\infty)$	$-$	decreasing

$f'(x) = 0$ has no solution, so there are no critical points and no local extrema.

(Note: $f$ is decreasing on each interval separately, but not on the whole domain, because of the jump at $x = 2$. For example, $f(1) = -2 < f(3) = 4$ even though $1 < 3$.)

5. Second Derivative and Convexity
$$f''(x) = \frac{d}{dx}\left[-3(x - 2)^{-2}\right] = \frac{6}{(x - 2)^3}$$
For $x < 2$: $f''(x) < 0$, so $f$ is concave down.
For $x > 2$: $f''(x) > 0$, so $f$ is concave up.

The sign changes at $x = 2$, but $2 \notin D_f$, so there is no inflection point.

6. Sketching the Graph

Summary of the key information:

Feature	Value
Domain	$\mathbb{R} \setminus \{2\}$
Zero	$(-1, 0)$
y-intercept	$(0, -\tfrac{1}{2})$
Vertical asymptote	$x = 2$
Horizontal asymptote	$y = 1$
Monotonicity	decreasing on $(-\infty, 2)$ and $(2, +\infty)$
Extrema	none
Range	$\mathbb{R} \setminus \{1\}$

Left branch ($x < 2$): starts just below $y = 1$ at the far left, decreases through $(-1, 0)$ and $(0, -\tfrac12)$ (concave down), and plunges to $-\infty$ as $x \to 2^-$.

Right branch ($x > 2$): comes down from $+\infty$ just right of $x = 2$, decreases (concave up), and approaches $y = 1$ from above as $x \to +\infty$.

Graph of f(x) = (x+1)/(x-2)
7. Simple Verification
At $x = -1$: $f(-1) = \frac{0}{-3} = 0$ ✓
At $x = 3$: $f(3) = \frac{4}{1} = 4$, which is above $y = 1$ (right branch) ✓
At $x = 1$: $f(1) = \frac{2}{-1} = -2$, which is below $y = 1$ (left branch) ✓
Slope check: $f'(0) = -\frac{3}{4}$ and $f'(3) = -3$, both negative, matching the decreasing behavior

<img width="892" height="684" alt="image" src="https://github.com/user-attachments/assets/decf840c-49ba-4a8d-b70e-96a616daa376" />
