## Question

Exercise 9. Distances
Compute:
1. the distance from $P = (2, 3)$ to the line $3x + 4y - 10 = 0$,
2. the distance from $Q = (2, -1, 3)$ to the plane $2x - 2y + z - 4 = 0$.

Compare the two formulas and explain their common connection with the normal direction.

## Solution

### 1. Distance from $P = (2, 3)$ to the Line $3x + 4y - 10 = 0$

**Mechanism Used:** 2D point-to-line perpendicular distance formula derived by projecting the displacement vector from any base point on the line onto the unit normal vector $\hat{\mathbf{n}} = \frac{\mathbf{n}}{\Vert{}\mathbf{n}\Vert{}}$:

$$d(P, L) = \frac{\vert{}ax_0 + by_0 + c\vert{}}{\sqrt{a^2 + b^2}}$$

Identify the normal vector $\mathbf{n} = (a, b) = (3, 4)$, constant $c = -10$, and point coordinates $(x_0, y_0) = (2, 3)$:

* **Numerator (signed residual):**

$$\vert{}3(2) + 4(3) - 10\vert{} = \vert{}6 + 12 - 10\vert{} = \vert{}8\vert{} = 8$$

* **Denominator (norm of the 2D normal vector):**

$$\Vert{}\mathbf{n}\Vert{} = \sqrt{3^2 + 4^2} = \sqrt{9 + 16} = \sqrt{25} = 5$$

Divide the numerator by the norm:

$$d(P, L) = \frac{8}{5} = 1.6$$

**Verification Check (Using Orthogonal Projection):**

Pick a known point on the line $3x + 4y - 10 = 0$, such as $P_0 = (2, 1)$ (since $3(2) + 4(1) - 10 = 0$). Construct $\overrightarrow{P_0 P} = P - P_0 = (0, 2)$ and project its length onto $\mathbf{n} = (3, 4)$:

$$d(P, L) = \frac{\vert{}\overrightarrow{P_0 P} \cdot \mathbf{n}\vert{}}{\Vert{}\mathbf{n}\Vert{}} = \frac{\vert{}(0)(3) + (2)(4)\vert{}}{5} = \frac{8}{5} = 1.6$$

### 2. Distance from $Q = (2, -1, 3)$ to the Plane $2x - 2y + z - 4 = 0$

**Mechanism Used:** 3D point-to-plane perpendicular distance formula derived by projecting the displacement vector from any base point on the plane onto the 3D unit normal vector $\hat{\mathbf{n}} = \frac{\mathbf{n}}{\Vert{}\mathbf{n}\Vert{}}$:

$$d(Q, \Pi) = \frac{\vert{}ax_0 + by_0 + cz_0 + d\vert{}}{\sqrt{a^2 + b^2 + c^2}}$$

Identify the normal vector $\mathbf{n} = (a, b, c) = (2, -2, 1)$, constant $d = -4$, and point coordinates $(x_0, y_0, z_0) = (2, -1, 3)$:

*

<img width="1408" height="768" alt="image" src="https://github.com/user-attachments/assets/0fac51ed-3be9-4d5f-b448-df2ef927fb99" />
