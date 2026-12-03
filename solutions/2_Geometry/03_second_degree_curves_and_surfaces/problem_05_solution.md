## Question

Exercise 5. Hyperbola and Asymptotes
For

$$
\frac{x^2}{16} - \frac{y^2}{9} = 1,
$$

find the intercepts with the x-axis, the asymptotes, and make a sketch. Explain why the asymptotes describe the behavior of the curve far from the center.

## Solution

### 1. Identifying the Parameters from Canonical Form

**Mechanism Used:** Compare the given equation with the standard horizontal hyperbola equation centered at the origin (0, 0):

$$
\frac{x^2}{a^2} - \frac{y^2}{b^2} = 1
$$

Match the positive denominators:

$$
a^2 = 16 \implies a = 4
$$

$$
b^2 = 9 \implies b = 3
$$

### 2. Intercepts with the x-Axis (Vertices)

**Mechanism Used:** Set y = 0 in the hyperbola equation to find where the branches cross the x-axis.

$$
\frac{x^2}{16} - \frac{0^2}{9} = 1
$$

$$
\frac{x^2}{16} = 1 \implies x^2 = 16 \implies x = 4 \text{ or } x = -4
$$

The x-intercepts (vertices) are **(4, 0)** and **(-4, 0)**.

*(Note on y-intercepts: setting x = 0 gives -y^2 / 9 = 1, which has no real solutions, confirming the curve never crosses the y-axis.)*

### 3. Finding the Asymptotes

**Mechanism Used:** Replace the constant 1 on the right-hand side of the canonical equation with 0 and solve for y in terms of x (equivalently, use the standard formula y = (b/a)x and y = -(b/a)x).

$$
\frac{x^2}{16} - \frac{y^2}{9} = 0
$$

$$
\frac{y^2}{9} = \frac{x^2}{16} \implies y^2 = \frac{9}{16}x^2
$$

Taking square roots gives the two diagonal asymptote lines:

$$
y = \frac{3}{4}x \quad \text{and} \quad y = -\frac{3}{4}x
$$

### 4. Verification Check

* **Vertex check:** Substitute (4, 0) and (-4, 0) into the original equation:

$$
\frac{4^2}{16} - \frac{0^2}{9} = 1 - 0 = 1, \quad \frac{(-4)^2}{16} - \frac{0^2}{9} = 1 - 0 = 1
$$

* **Far-field comparison check:** Pick a point on the hyperbola far from the origin, such as x = 40:

$$
\frac{40^2}{16} - \frac{y^2}{9} = 1 \implies 100 - \frac{y^2}{9} = 1 \implies y^2 = 891 \implies y \approx 29.85 \text{ or } -29.85
$$

At x = 40, the asymptotes give y = (3/4)(40) = 30 and -30. The curve sits just 0.15 units inside the asymptote lines.

### 5. Sketch Description

Draw the hyperbola centered at (0, 0) using a central guide rectangle:

* Draw the two dashed diagonal asymptotes y = (3/4)x and y = -(3/4)x crossing through the origin (0, 0) and the corners of the box bounded by x = -4, x = 4, y = -3, and y = 3.
* Plot the right vertex at (4, 0) and the left vertex at (-4, 0).
* Draw the right branch starting at vertex (4, 0) and opening rightward, curving smoothly toward the lines y = (3/4)x (above) and y = -(3/4)x (below) without ever touching or crossing them.
* Draw the symmetric left branch starting at vertex (-4, 0) and opening leftward between the same two asymptotes.

### 6. Why the Asymptotes Describe Behavior Far from the Center

Rewrite the hyperbola equation by solving explicitly for y:

$$
\frac{y^2}{9} = \frac{x^2}{16} - 1 \implies y^2 = \frac{9}{16}x^2 - 9 = \frac{9}{16}x^2\left(1 - \frac{16}{x^2}\right)
$$

Taking square roots gives:

$$
y = \frac{3}{4}x\sqrt{1 - \frac{16}{x^2}} \quad \text{or} \quad y = -\frac{3}{4}x\sqrt{1 - \frac{16}{x^2}}
$$

When the point on the curve moves far from the center, x becomes very large, so the fraction 16 / x^2 shrinks toward 0. As a result, the square-root factor approaches 1, and the curve's height y becomes nearly indistinguishable from the straight lines y = (3/4)x and y = -(3/4)x. Geometrically, the constant term 1 in the hyperbola equation becomes negligible compared to the huge quadratic terms x^2 / 16 and y^2 / 9.

<img width="1320" height="920" alt="image" src="https://github.com/user-attachments/assets/df797306-b408-48fa-b50f-c9a5aa25378e" />

