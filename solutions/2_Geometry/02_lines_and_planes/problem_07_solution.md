## Question

Exercise 7. A Line Relative to a Plane
For:

$$
L: (x, y, z) = (1, 1, 0) + t(1, -1, 0), \quad \Pi: x + y + z = 2
$$

determine whether the line intersects the plane at one point, is parallel to it, or lies in it. Explain the role of the dot product of the direction vector and the normal vector.

## Solution

### 1. Extracting the Direction Vector and Normal Vector

**Mechanism Used:** Reading the anchor point $P_0$ and direction vector $\mathbf{d}$ from the parametric line $L: \mathbf{r}(t) = P_0 + t\mathbf{d}$, and reading the normal vector $\mathbf{n} = (a, b, c)$ from the plane equation $ax + by + cz = d$.

* **Anchor point on $L$:**

$$
P_0 = (1, 1, 0)
$$

* **Direction vector of $L$:**

$$
\mathbf{d} = (1, -1, 0)
$$

* **Normal vector of $\Pi$ ($x + y + z = 2$):**

$$
\mathbf{n} = (1, 1, 1)
$$

### 2. Testing Alignment Using $\mathbf{d} \cdot \mathbf{n}$

**Mechanism Used:** Orthogonality test between the line's direction vector $\mathbf{d}$ and the plane's normal vector $\mathbf{n}$.

Compute the dot product $\mathbf{d} \cdot \mathbf{n}$:

$$
\mathbf{d} \cdot \mathbf{n} = (1)(1) + (-1)(1) + (0)(1) = 1 - 1 + 0 = 0
$$

Because $\mathbf{d} \cdot \mathbf{n} = 0$, the direction vector $\mathbf{d}$ is strictly perpendicular to the plane's normal vector $\mathbf{n}$. This means the line $L$ runs **parallel to the plane** (so it either lies strictly parallel outside $\Pi$, or lies completely inside $\Pi$).

### 3. Testing Whether Anchor Point $P_0$ Lies in Plane $\Pi$

**Mechanism Used:** Point-in-plane substitution to distinguish between a strictly parallel line ($0$ intersection points) and a line contained inside the plane ($\infty$ intersection points).

Substitute $P_0 = (1, 1, 0)$ into $\Pi: x + y + z = 2$:

$$
1 + 1 + 0 = 2
$$

Since $2 = 2$ holds, the anchor point $P_0 = (1, 1, 0)$ lies directly on plane $\Pi$.

Therefore, **the line $L$ lies completely inside the plane $\Pi$**.

### 4. Verification Check (Substituting the Full Parametric Line)

Write the parametric coordinates of $L$:

$$
\begin{cases}
x = 1 + t \\
y = 1 - t \\
z = 0
\end{cases}
$$

Substitute these expressions into the plane equation $x + y + z = 2$:

$$
(1 + t) + (1 - t) + 0 = 2
$$

$$
2 + 0t = 2 \implies 2 = 2
$$

Because the identity $2 = 2$ holds for **every** $t \in \mathbb{R}$ (for example, at $t = 1$ we get $(2, 0, 0)$ with $2 + 0 + 0 = 2$, and at $t = -1$ we get $(0, 2, 0)$ with $0 + 2 + 0 = 2$), every point on $L$ belongs to $\Pi$.

### 5. Role of the Dot Product $\mathbf{d} \cdot \mathbf{n}$ (Geometric Interpretation)

* **Measuring Climb Toward or Away from the Plane:** The normal vector $\mathbf{n}$ points straight out of the plane $\Pi$ at $90^\circ$. The dot product $\mathbf{d} \cdot \mathbf{n}$ measures how fast a point moving along $L$ changes its perpendicular height relative to $\Pi$:
  * **$\mathbf{d} \cdot \mathbf{n} \neq 0$:** The line approaches the plane at a non-zero angle and pierces $\Pi$ at **exactly one intersection point**.
  * **$\mathbf{d} \cdot \mathbf{n} = 0$:** The line moves at $90^\circ$ to $\mathbf{n}$ (flat alongside the plane's surface), maintaining a constant perpendicular distance from $\Pi$. If its starting point $P_0$ is off the plane, the distance stays non-zero forever (strictly parallel); if $P_0$ is on the plane, the distance stays $0$ everywhere (the line lies entirely inside $\Pi$).
