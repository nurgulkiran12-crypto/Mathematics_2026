## Question

Exercise 14. A 0/0 Limit with Trigonometry
Compute

$$
\lim_{x \to 0} \frac{1 - \cos x}{x^2}.
$$

Justify the result without using l'Hôpital's rule, using a trigonometric identity and the fundamental limit.

## Solution

### 1. Indeterminate Form Check

Direct substitution at $x = 0$ gives:

* Numerator: $1 - \cos 0 = 1 - 1 = 0$
* Denominator: $0^2 = 0$

This yields the indeterminate form $\frac{0}{0}$.

### 2. Applying a Trigonometric Identity (Without l'Hôpital's Rule)

Use the half-angle (power-reduction) trigonometric identity:

$$
1 - \cos x = 2\sin^2\left(\frac{x}{2}\right)
$$

*(Alternatively, one can multiply numerator and denominator by the conjugate $1 + \cos x$ to obtain $1 - \cos^2 x = \sin^2 x$, which leads to the exact same result.)*

Substitute $1 - \cos x = 2\sin^2\left(\frac{x}{2}\right)$ into the limit expression:

$$
\lim_{x \to 0} \frac{1 - \cos x}{x^2} = \lim_{x \to 0} \frac{2\sin^2\left(\frac{x}{2}\right)}{x^2}
$$

### 3. Reducing to the Fundamental Trigonometric Limit

Rewrite the denominator $x^2$ so that each factor of $\sin\left(\frac{x}{2}\right)$ is paired with its matching argument $\frac{x}{2}$:

$$
x^2 = 4 \cdot \left(\frac{x}{2}\right)^2
$$

Substitute $x^2 = 4\left(\frac{x}{2}\right)^2$ into the denominator and simplify the numerical constant $\frac{2}{4} = \frac{1}{2}$:

$$
\lim_{x \to 0} \frac{2\sin^2\left(\frac{x}{2}\right)}{4\left(\frac{x}{2}\right)^2} = \frac{1}{2} \cdot \lim_{x \to 0} \left(\frac{\sin\left(\frac{x}{2}\right)}{\frac{x}{2}}\right)^2
$$

Introduce the substitution $u = \frac{x}{2}$. As $x$ approaches $0$, $u = \frac{x}{2}$ also approaches $0$ (with $u \neq 0$ whenever $x \neq 0$). Since the squaring function $g(z) = z^2$ is continuous, pass the limit inside the square:

$$
= \frac{1}{2} \cdot \left(\lim_{u \to 0} \frac{\sin u}{u}\right)^2
$$

Apply the fundamental trigonometric limit $\lim_{u \to 0} \frac{\sin u}{u} = 1$:

$$
= \frac{1}{2} \cdot 1^2 = \frac{1}{2}
$$

### 4. Summary of the Justification

* Replacing $1 - \cos x$ with $2\sin^2\left(\frac{x}{2}\right)$ reveals that $1 - \cos x$ vanishes quadratically as $x \to 0$ (behaving asymptotically like $2\left(\frac{x}{2}\right)^2 = \frac{x^2}{2}$).
* Dividing by $x^2$ and applying the fundamental sine limit $\lim_{u \to 0} \frac{\sin u}{u} = 1$ proves rigorously that the limit equals **$\frac{1}{2}$** without relying on differentiation or l'Hôpital's rule.
