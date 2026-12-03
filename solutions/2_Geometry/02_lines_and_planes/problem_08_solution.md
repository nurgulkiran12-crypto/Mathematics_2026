## Question

Exercise 8. Intersection Point of a Line and a Plane
Find the intersection point of:

$$
(x, y, z) = (1, 0, 2) + t(1, 2, -1)
$$

with the plane $x + y + z = 4$. Check the result by substituting it into both descriptions.

## Solution

### 1. Checking That a Unique Intersection Exists ($\mathbf{d} \cdot \mathbf{n} \neq 0$)

**Mechanism Used:** Orthogonality test between the line's direction vector $\mathbf{d}$ and the plane's normal vector $\mathbf{n}$.

* **Direction vector of the line:** $\mathbf{d} = (1, 2, -1)$
* **Normal vector of the plane ($x + y + z = 4$):** $\mathbf{n} = (1, 1, 1)$

Compute the dot product $\mathbf{d} \cdot \mathbf{n}$:

$$
\mathbf{d} \cdot \mathbf{n} = (1)(1) + (2)(1) + (-1)(1) = 1 + 2 - 1 = 2 \neq 0
$$

Because $\mathbf{d} \cdot \mathbf{n} \neq 0$, the line is not parallel to the plane and intersects it at **exactly one point**.

### 2. Substituting Parametric Coordinates into the Plane Equation

**Mechanism Used:** Parametric-to-Cartesian substitution to solve for the unique parameter $t \in \mathbb{R}$ where the point on the line satisfies the plane constraint.

Write the parametric equations of the line:

$$
\begin{cases}
x = 1 + t \\
y = 2t \\
z = 2 - t
\end{cases}
$$

Substitute $x$, $y$, and $z$ into the plane equation $x + y + z = 4$:

$$
(1 + t) + (2t) + (2 - t) = 4
$$

Combine like terms:

$$
(1 + 2) + (t + 2t - t) = 4
$$

$$
3 + 2t = 4
$$

Solve for $t$:

$$
2t = 1 \implies t = \frac{1}{2}
$$

### 3. Finding the Intersection Point

Substitute $t = \frac{1}{2}$ back into the parametric equations of the line:

$$
x = 1 + \frac{1}{2} = \frac{3}{2}
$$

$$
y = 2\left(\frac{1}{2}\right) = 1
$$

$$
z = 2 - \frac{1}{2} = \frac{3}{2}
$$

Thus, the intersection point is:

$$
P = \left(\frac{3}{2}, 1, \frac{3}{2}\right)
$$

### 4. Checking the Result in Both Descriptions

**Check 1 — Plane Equation ($x + y + z = 4$):**

Substitute $P = \left(\frac{3}{2}, 1, \frac{3}{2}\right)$ into the left-hand side of the plane equation:

$$
\frac{3}{2} + 1 + \frac{3}{2} = 3 + 1 = 4
$$

Since $4 = 4$, the point $P$ lies on the plane.

**Check 2 — Line Description ($(x, y, z) = (1, 0, 2) + t(1, 2, -1)$):**

Evaluate the line equation at $t = \frac{1}{2}$:

$$
(1, 0, 2) + \frac{1}{2}(1, 2, -1) = \left(1 + \frac{1}{2}, 0 + 1, 2 - \frac{1}{2}\right) = \left(\frac{3}{2}, 1, \frac{3}{2}\right) = P
$$

Both descriptions produce the exact same point $P = \left(\frac{3}{2}, 1, \frac{3}{2}\right)$.

### 5. Geometric Interpretation

* **Piercing Point in $\mathbb{R}^3$:** Starting at anchor point $P_0 = (1, 0, 2)$ (where $1 + 0 + 2 = 3 < 4$, meaning $P_0$ sits slightly below the plane $x + y + z = 4$), moving along the direction $\mathbf{d} = (1, 2, -1)$ increases the sum $x + y + z$ at a rate of $\mathbf{d} \cdot \mathbf{n} = 2$ units per unit of $t$. Consequently, after half a step ($t = \frac{1}{2}$), the line pierces cleanly through the plane at $P = \left(\frac{3}{2}, 1, \frac{3}{2}\right)$.
