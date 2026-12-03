## Question

Exercise 10. Projection of a Point onto a Plane
Find the orthogonal projection of $P = (2, 1, 3)$ onto the plane $x + y + z = 3$, and then find the reflection of $P$ across this plane. Check that the midpoint of the segment joining the point and its reflection lies on the plane.

## Solution

### 1. Finding the Orthogonal Projection $P_{\mathrm{proj}}$ onto the Plane

**Mechanism Used:** Normal-line intersection method. The orthogonal projection $P_{\mathrm{proj}}$ of $P = (2, 1, 3)$ onto the plane $\Pi: x + y + z = 3$ is the unique point where the line passing through $P$ in the direction of the plane's normal vector $\mathbf{n} = (1, 1, 1)$ pierces $\Pi$.

**Step 1 — Write the parametric equation of the normal line through $P$:**

$$
\begin{cases}
x = 2 + t \\
y = 1 + t \\
z = 3 + t
\end{cases}
$$

**Step 2 — Substitute into the plane equation $x + y + z = 3$ to find $t$:**

$$
(2 + t) + (1 + t) + (3 + t) = 3
$$

$$
6 + 3t = 3 \implies 3t = -3 \implies t = -1
$$

**Step 3 — Evaluate the line at $t = -1$ to obtain $P_{\mathrm{proj}}$:**

$$
P_{\mathrm{proj}} = (2, 1, 3) + (-1)(1, 1, 1) = (1, 0, 2)
$$

**Verification Check (Point-in-Plane & Orthogonality):**

* **On the plane:** Substitute $P_{\mathrm{proj}} = (1, 0, 2)$ into $x + y + z = 3$:

$$
1 + 0 + 2 = 3
$$

* **Perpendicular offset:** The displacement vector $\overrightarrow{P_{\mathrm{proj}} P} = (2 - 1, 1 - 0, 3 - 2) = (1, 1, 1)$ is directly parallel to $\mathbf{n} = (1, 1, 1)$, confirming a $90^\circ$ orthogonal drop onto the plane.

### 2. Finding the Reflection $P'$ Across the Plane

**Mechanism Used:** Double-step normal displacement (or midpoint mirror symmetry $P_{\mathrm{proj}} = \frac{P + P'}{2}$). Moving from $P$ to $P_{\mathrm{proj}}$ requires parameter step $t = -1$ along $\mathbf{n}$; continuing the exact same step past the plane ($t = -2$) reaches the mirror image $P'$.

$$
P' = P + 2(P_{\mathrm{proj}} - P) = 2P_{\mathrm{proj}} - P
$$

Substitute $P_{\mathrm{proj}} = (1, 0, 2)$ and $P = (2, 1, 3)$:

$$
P' = 2(1, 0, 2) - (2, 1, 3) = (2 - 2, 0 - 1, 4 - 3) = (0, -1, 1)
$$

Thus, the reflection of $P$ across the plane is **$P' = (0, -1, 1)$**.

### 3. Checking That the Midpoint Lies on the Plane

**Mechanism Used:** 3D midpoint formula $M = \left(\frac{x_1 + x_2}{2}, \frac{y_1 + y_2}{2}, \frac{z_1 + z_2}{2}\right)$ applied to $P = (2, 1, 3)$ and $P' = (0, -1, 1)$.

**Step 1 — Compute the midpoint $M$ of segment $PP'$:**

$$
M = \left(\frac{2 + 0}{2}, \frac{1 + (-1)}{2}, \frac{3 + 1}{2}\right) = \left(\frac{2}{2}, \frac{0}{2}, \frac{4}{2}\right) = (1, 0, 2)
$$

Notice that $M = (1, 0, 2) = P_{\mathrm{proj}}$, which matches the orthogonal projection found in Step 1.

**Step 2 — Substitute $M = (1, 0, 2)$ into the plane equation $x + y + z = 3$:**

$$
1 + 0 + 2 = 3
$$

Since $3 = 3$, the midpoint $M$ lies directly on the plane.

### 4. Geometric Interpretation

* **Mirror Symmetry in $\mathbb{R}^3$:** The plane $x + y + z = 3$ acts as a flat two-sided mirror separating $P = (2, 1, 3)$ (on the side where $x + y + z = 6 > 3$) from its reflection $P' = (0, -1, 1)$ (at an equal perpendicular distance $\sqrt{3}$ on the opposite side, where $x + y + z = 0 < 3$).
* **Perpendicular Bisector:** The line segment $PP'$ cuts straight through the plane along the normal direction $\mathbf{n} = (1, 1, 1)$ at a $90^\circ$ right angle, and the plane bisects $PP'$ precisely at its foot $P_{\mathrm{proj}} = M = (1, 0, 2)$.

* <img width="1408" height="768" alt="image" src="https://github.com/user-attachments/assets/01cc4d45-81e0-4558-9c25-1242c1adaf30" />
