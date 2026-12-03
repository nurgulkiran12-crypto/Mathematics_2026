## Question

Exercise 15. Complete Classification of a Line Relative to a Plane
Let

$$
L: \mathbf{p} + t\mathbf{v}, \quad \Pi: \mathbf{n} \cdot \mathbf{x} = d.
$$

State the conditions distinguishing the three cases: one intersection point, parallel with no common points, and the line contained in the plane. Then illustrate each case with your own simple numerical example.

## Solution

### 1. Deriving the Classification Conditions

**Mechanism Used:** Substitute the parametric point $\mathbf{x}(t) = \mathbf{p} + t\mathbf{v}$ on line $L$ into the normal-form plane equation $\mathbf{n} \cdot \mathbf{x} = d$ and use linearity of the dot product:

$$
\mathbf{n} \cdot (\mathbf{p} + t\mathbf{v}) = d
$$

$$
\mathbf{n} \cdot \mathbf{p} + t(\mathbf{n} \cdot \mathbf{v}) = d
$$

$$
t(\mathbf{n} \cdot \mathbf{v}) = d - \mathbf{n} \cdot \mathbf{p}
$$

This single linear equation in $t$ splits into three mutually exclusive cases:

* **Case 1 — One intersection point:** The coefficient of $t$ is non-zero:

$$
\mathbf{n} \cdot \mathbf{v} \neq 0
$$

Then there is a unique parameter value $t = \frac{d - \mathbf{n} \cdot \mathbf{p}}{\mathbf{n} \cdot \mathbf{v}}$, giving one intersection point.

* **Case 2 — Parallel with no common points:** The direction vector is perpendicular to the normal vector, and the starting point $\mathbf{p}$ is not on the plane:

$$
\mathbf{n} \cdot \mathbf{v} = 0 \quad \text{and} \quad \mathbf{n} \cdot \mathbf{p} \neq d
$$

The left-hand side $t(\mathbf{n} \cdot \mathbf{v}) = 0$ never equals the non-zero right-hand side $d - \mathbf{n} \cdot \mathbf{p}$, so there are zero solutions.

* **Case 3 — Line contained in the plane:** The direction vector is perpendicular to the normal vector, and the starting point $\mathbf{p}$ lies on the plane:

$$
\mathbf{n} \cdot \mathbf{v} = 0 \quad \text{and} \quad \mathbf{n} \cdot \mathbf{p} = d
$$

Both sides equal $0$ for every $t \in \mathbb{R}$, so every point of $L$ lies in $\Pi$.

### 2. Case 1 Example: One Intersection Point

Let the plane be $\Pi: z = 0$, so $\mathbf{n} = (0, 0, 1)$ and $d = 0$. Let the line pass through $\mathbf{p} = (0, 0, 2)$ with direction $\mathbf{v} = (1, 0, -1)$:

$$
\mathbf{x}(t) = (0, 0, 2) + t(1, 0, -1) = (t, 0, 2 - t)
$$

Check the condition:

$$
\mathbf{n} \cdot \mathbf{v} = (0, 0, 1) \cdot (1, 0, -1) = -1 \neq 0
$$

Solve for $t$ in $z = 2 - t = 0$:

$$
2 - t = 0 \implies t = 2
$$

**Verification:** At $t = 2$, the intersection point is $(2, 0, 0)$. Its $z$-coordinate is $0$, so it lies on $z = 0$, and it is the unique point where the line crosses the plane.

### 3. Case 2 Example: Parallel with No Common Points

Keep the same plane $\Pi: z = 0$, so $\mathbf{n} = (0, 0, 1)$ and $d = 0$. Choose $\mathbf{p} = (0, 0, 2)$ and horizontal direction $\mathbf{v} = (1, 0, 0)$:

$$
\mathbf{x}(t) = (0, 0, 2) + t(1, 0, 0) = (t, 0, 2)
$$

Check the conditions:

$$
\mathbf{n} \cdot \mathbf{v} = (0, 0, 1) \cdot (1, 0, 0) = 0
$$

$$
\mathbf{n} \cdot \mathbf{p} = (0, 0, 1) \cdot (0, 0, 2) = 2 \neq 0
$$

**Verification:** For every $t \in \mathbb{R}$, the point $(t, 0, 2)$ has height $z = 2 \neq 0$, so the line never touches the plane $z = 0$.

### 4. Case 3 Example: Line Contained in the Plane

Keep the plane $\Pi: z = 0$, so $\mathbf{n} = (0, 0, 1)$ and $d = 0$. Choose a point already on the plane, $\mathbf{p} = (0, 0, 0)$, with direction $\mathbf{v} = (1, 0, 0)$:

$$
\mathbf{x}(t) = (0, 0, 0) + t(1, 0, 0) = (t, 0, 0)
$$

Check the conditions:

$$
\mathbf{n} \cdot \mathbf{v} = (0, 0, 1) \cdot (1, 0, 0) = 0
$$

$$
\mathbf{n} \cdot \mathbf{p} = (0, 0, 1) \cdot (0, 0, 0) = 0 = d
$$

**Verification:** Every point $(t, 0, 0)$ has $z = 0$, so the entire line lies inside the plane $z = 0$.

### 5. Geometric Interpretation

The normal vector $\mathbf{n}$ tests whether the line's direction $\mathbf{v}$ has a component perpendicular to the plane ($\mathbf{n} \cdot \mathbf{v} \neq 0$ means the line tilts toward or away from the plane and pierces it once; $\mathbf{n} \cdot \mathbf{v} = 0$ means the line runs parallel to the surface). When the line runs parallel to the surface, checking $\mathbf{n} \cdot \mathbf{p}$ against $d$ simply tells us whether the line sits off the plane at a constant distance or right on top of the plane.
