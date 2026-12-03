## Question

Exercise 12. Intersection Line of Two Planes
Find a parametric equation of the line that is the intersection of

$$
x + y + z = 3, \quad x - y + z = 1.
$$

Find its direction vector in two ways: from the system of equations and from the cross product of the normal vectors. Compare the results.

## Solution

### 1. Parametric Equation and Direction Vector from the System of Equations

**Mechanism Used:** Solving the linear system of the two plane equations by choosing a free parameter $t$ to express $(x, y, z)$ in parametric form.

Write the system of equations:

$$
x + y + z = 3
$$

$$
x - y + z = 1
$$

Add the two equations together to eliminate $y$:

$$
(x + y + z) + (x - y + z) = 3 + 1
$$

$$
2x + 2z = 4 \implies x + z = 2
$$

Subtract the second equation from the first equation to eliminate $x$ and $z$:

$$
(x + y + z) - (x - y + z) = 3 - 1
$$

$$
2y = 2 \implies y = 1
$$

Let $z = t$ be the free parameter ($t \in \mathbb{R}$). Then $x = 2 - t$ and $y = 1$, which gives the parametric equations:

$$
x = 2 - t, \quad y = 1, \quad z = t
$$

Writing this in vector-parametric form:

$$
(x, y, z) = (2, 1, 0) + t(-1, 0, 1)
$$

From this parametric form, the direction vector is:

$$
\mathbf{d}_1 = (-1, 0, 1)
$$

### 2. Direction Vector from the Cross Product of the Normal Vectors

**Mechanism Used:** Computing $\mathbf{d}_2 = \mathbf{n}_1 \times \mathbf{n}_2$, since the intersection line lies in both planes and must be perpendicular to both normal vectors.

Read the normal vectors from the two plane equations:

$$
\mathbf{n}_1 = (1, 1, 1), \quad \mathbf{n}_2 = (1, -1, 1)
$$

Compute each component of $\mathbf{d}_2 = \mathbf{n}_1 \times \mathbf{n}_2$:

$$
d_x = (1)(1) - (1)(-1) = 1 + 1 = 2
$$

$$
d_y = (1)(1) - (1)(1) = 1 - 1 = 0
$$

$$
d_z = (1)(-1) - (1)(1) = -1 - 1 = -2
$$

So the direction vector from the cross product is:

$$
\mathbf{d}_2 = (2, 0, -2)
$$

### 3. Comparison of the Two Direction Vectors and Verification Check

**Comparison:** Both methods produce collinear vectors pointing along the exact same line:

$$
\mathbf{d}_2 = (2, 0, -2) = -2(-1, 0, 1) = -2\mathbf{d}_1
$$

Because a direction vector only defines the orientation of a line, any non-zero scalar multiple represents the same line; $\mathbf{d}_2$ simply points in the opposite direction and has twice the length of $\mathbf{d}_1$.

**Verification Check:** Substitute $(x, y, z) = (2 - t, 1, t)$ into both plane equations to verify that every point on the line lies on both planes:

* First plane ($x + y + z = 3$):

$$
(2 - t) + 1 + t = 3
$$

* Second plane ($x - y + z = 1$):

$$
(2 - t) - 1 + t = 1
$$

Both equations hold for every $t \in \mathbb{R}$.

### 4. Geometric Interpretation

Two non-parallel planes in $\mathbb{R}^3$ intersect along a single straight line. Since that line lies inside both planes simultaneously, its direction must be perpendicular to $\mathbf{n}_1$ and $\mathbf{n}_2$ at the same time—which is the exact geometric definition of the cross product $\mathbf{n}_1 \times \mathbf{n}_2$.
