## Question

Exercise 14. Contrast: Intersection and Parallelism
From the point $P = (0, 0, 1)$, two lines are drawn with direction vectors

$$
\mathbf{v}_1 = (2, 1, -1), \quad \mathbf{v}_2 = (2, 1, 0).
$$

For each line, analyze its position relative to the plane $z = 0$.

For the line that intersects the plane, find the intersection point. For the other line, explain how you can recognize parallelism without solving an equation.

## Solution

### 1. Extracting Parametric Equations and the Plane's Normal Vector

**Mechanism Used:** Writing each line in vector-parametric form $\mathbf{r}(t) = P + t\mathbf{v}$ anchored at $P = (0, 0, 1)$, and identifying the normal vector $\mathbf{n} = (a, b, c)$ from the plane equation $0x + 0y + 1z = 0$.

* **First line ($L_1$):**

$$
(x, y, z) = (0, 0, 1) + t(2, 1, -1) = (2t, t, 1 - t)
$$

* **Second line ($L_2$):**

$$
(x, y, z) = (0, 0, 1) + s(2, 1, 0) = (2s, s, 1)
$$

* **Normal vector of the plane $z = 0$:**

$$
\mathbf{n} = (0, 0, 1)
$$

### 2. Position Analysis Using the Dot Product $\mathbf{v} \cdot \mathbf{n}$

**Mechanism Used:** Orthogonality test between each line's direction vector $\mathbf{v}_i$ and the plane's normal vector $\mathbf{n} = (0, 0, 1)$.

* **For line $L_1$ ($\mathbf{v}_1 = (2, 1, -1)$):**

$$
\mathbf{v}_1 \cdot \mathbf{n} = (2)(0) + (1)(0) + (-1)(1) = -1 \neq 0
$$

Because $\mathbf{v}_1 \cdot \mathbf{n} \neq 0$, line $L_1$ is not parallel to the plane $z = 0$ and **intersects the plane at exactly one point**.

* **For line $L_2$ ($\mathbf{v}_2 = (2, 1, 0)$):**

$$
\mathbf{v}_2 \cdot \mathbf{n} = (2)(0) + (1)(0) + (0)(1) = 0
$$

Because $\mathbf{v}_2 \cdot \mathbf{n} = 0$ and the anchor point $P = (0, 0, 1)$ does not satisfy $z = 0$ (since $1 \neq 0$), line $L_2$ is **strictly parallel to the plane $z = 0$** and never intersects it.

### 3. Finding the Intersection Point for $L_1$ and Verification Check

**Mechanism Used:** Substituting the $z$-coordinate of $L_1$ ($z = 1 - t$) into the plane equation $z = 0$.

Solve for the parameter $t$:

$$
1 - t = 0 \implies t = 1
$$

Substitute $t = 1$ back into the parametric equation of $L_1$:

$$
Q = (2(1), 1, 1 - 1) = (2, 1, 0)
$$

**Verification Check:**

* **Plane equation ($z = 0$):** At $Q = (2, 1, 0)$, the third coordinate is $z = 0$, so $Q$ lies on the plane.
* **Line equation ($L_1$):** Evaluating $(0, 0, 1) + t(2, 1, -1)$ at $t = 1$ gives $(2, 1, 0) = Q$.
* **Parallel line check ($L_2$):** Every point on $L_2$ has coordinates $(2s, s, 1)$, so $z = 1 \neq 0$ for all $s \in \mathbb{R}$, confirming zero intersections.

### 4. Recognizing Parallelism of $L_2$ Without Solving an Equation (Geometric Explanation)

* **Zero Vertical Component ($\mathbf{v}_2 \cdot \mathbf{n} = 0$):** The plane $z = 0$ is the horizontal $xy$-plane, whose normal vector $\mathbf{n} = (0, 0, 1)$ points straight up along the $z$-axis. Because the third component of $\mathbf{v}_2 = (2, 1, 0)$ is $0$, moving along $L_2$ changes only $x$ and $y$ while causing zero vertical change in $z$.
* **Constant Height Above the Plane:** Starting at $P = (0, 0, 1)$ at height $z = 1$ and moving purely horizontally keeps the entire line $L_2$ locked in the horizontal plane $z = 1$, maintaining a constant perpendicular distance of $1$ unit above $z = 0$ forever. By contrast, $\mathbf{v}_1 = (2, 1, -1)$ has $z$-component $-1$, so each unit step drops the height by $1$ and hits $z = 0$ at $t = 1$.
