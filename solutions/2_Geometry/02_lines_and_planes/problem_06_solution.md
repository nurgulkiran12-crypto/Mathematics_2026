## Question

Exercise 6. Angle Between Planes
Given:

$$\Pi_1: x + y + z = 1, \quad \Pi_2: x - y = 2$$

First use the normal vectors to decide whether the planes are parallel. If not, compute the angle between them and explain why the normal vectors alone are enough for this calculation.

## Solution

### 1. Extracting Normal Vectors and Checking for Parallelism

**Mechanism Used:** Normal vector extraction from the general Cartesian equation $ax + by + cz = d$ (where $\mathbf{n} = (a, b, c)$) combined with the collinearity criterion ($\mathbf{n}_1 = k\mathbf{n}_2 \iff \Pi_1 \parallel \Pi_2$).

Read the coefficients of $x$, $y$, and $z$ from each plane equation:

* **Normal vector of $\Pi_1$ ($x + y + z = 1$):**

$$\mathbf{n}_1 = (1, 1, 1)$$

* **Normal vector of $\Pi_2$ ($x - y + 0z = 2$):**

$$\mathbf{n}_2 = (1, -1, 0)$$

Compare the components of $\mathbf{n}_1$ and $\mathbf{n}_2$:

* In the $z$-component, $\mathbf{n}_2$ has $0$ while $\mathbf{n}_1$ has $1$, so no scalar $k$ satisfies $\mathbf{n}_1 = k\mathbf{n}_2$.
* Checking the cross product confirms they are not collinear:

$$\mathbf{n}_1 \times \mathbf{n}_2 = (1, 1, -2) \neq (0, 0, 0)$$

Therefore, **$\Pi_1$ and $\Pi_2$ are not parallel**; they intersect along a straight line in $\mathbb{R}^3$.

### 2. Computing the Angle Between the Two Planes

**Mechanism Used:** Acute dihedral angle formula between two planes via the normalized dot product of their normal vectors:

$$\cos\theta = \frac{\vert{}\mathbf{n}_1 \cdot \mathbf{n}_2\vert{}}{\Vert{}\mathbf{n}_1\Vert{}\Vert{}\mathbf{n}_2\Vert{}}$$

**Step 1: Compute the dot product $\mathbf{n}_1 \cdot \mathbf{n}_2$.**

$$\mathbf{n}_1 \cdot \mathbf{n}_2 = (1)(1) + (1)(-1) + (1)(0) = 1 - 1 + 0 = 0$$

**Step 2: Compute the Euclidean norms $\Vert{}\mathbf{n}_1\Vert{}$ and $\Vert{}\mathbf{n}_2\Vert{}$.**

$$\Vert{}\mathbf{n}_1\Vert{} = \sqrt{1^2 + 1^2 + 1^2} = \sqrt{3}$$

$$\Vert{}\mathbf{n}_2\Vert{} = \sqrt{1^2 + (-1)^2 + 0^2} = \sqrt{2}$$

**Step 3: Substitute into the cosine formula and solve for $\theta$.**

$$\cos\theta = \frac{\vert{}0\vert{}}{\sqrt{3}\sqrt{2}} = \frac{0}{\sqrt{6}} = 0$$

$$\theta = \arccos(0) = \frac{\pi}{2} \text{ radians} = 90^\circ$$

Thus, the angle between $\Pi_1$ and $\Pi_2$ is **$90^\circ$ ($\frac{\pi}{2}$ radians)**—the two planes are **perpendicular (orthogonal)**.

### 3. Verification Check

* **Orthogonality Check:** Since $\mathbf{n}_1 \cdot \mathbf{n}_2 = 0$, the normal vector $\mathbf{n}_2 = (1, -1, 0)$ satisfies the homogeneous equation of $\Pi_1$ ($1 + (-1) + 0 = 0$), which means **$\mathbf{n}_2$ lies completely parallel to plane $\Pi_1$**, and likewise **$\mathbf{n}_1$ lies completely parallel to plane $\Pi_2$** ($1 - 1 = 0$).
* **Explicit Cross-Section Check:** Both planes pass through the point $P = (2, 0, -1)$ (since $2 + 0 - 1 = 1$ and $2 - 0 = 2$). Moving from $P$ along $\mathbf{n}_2 = (1, -1, 0)$ stays inside $\Pi_1$, while moving from $P$ along $\mathbf{n}_1 = (1, 1, 1)$ stays inside $\Pi_2$. Because these two in-plane directions meet at $(1, -1, 0) \cdot (1, 1, 1) = 0$ ($90^\circ$), the planes meet at a right angle.

### 4. Why the Normal Vectors Alone Are Enough (Geometric Explanation)

* **Translation Does Not Change Angles:** In the plane equation $ax + by + cz = d$, the constant $d$ only shifts the plane parallel to itself without rotating it. Parallel shifts leave the angle between two planes completely unchanged, so $d_1 = 1$ and $d_2 = 2$ play no role in computing $\theta$.
* **Perpendicular Rigid Rotation ($90^\circ$ Shift):** View the two planes edge-on along their line of intersection (forming a 2D cross-section). Each normal vector $\mathbf{n}_i$

* <img width="2816" height="1536" alt="image" src="https://github.com/user-attachments/assets/18b3226e-7e74-4755-9b02-80d59fb344b3" />
