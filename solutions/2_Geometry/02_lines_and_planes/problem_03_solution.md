## Question

Exercise 3. Plane Through a Point with a Given Normal Vector
Find the equation of the plane through $P = (1, -2, 3)$ and perpendicular to $\mathbf{n} = (2, 1, -1)$. Check the result by substituting the point $P$ and explain the role of the normal vector.

## Solution

### 1. Finding the Equation of the Plane

**Mechanism Used:** Point-normal equation of a plane in $\mathbb{R}^3$. A point $X = (x, y, z)$ lies on the plane through $P = (x_0, y_0, z_0)$ with normal vector $\mathbf{n} = (a, b, c)$ if and only if the displacement vector $\overrightarrow{PX} = X - P$ is perpendicular to $\mathbf{n}$:

$$
\mathbf{n} \cdot (X - P) = 0
$$

$$
a(x - x_0) + b(y - y_0) + c(z - z_0) = 0
$$

Substitute $P = (1, -2, 3)$ and $\mathbf{n} = (2, 1, -1)$:

$$
2(x - 1) + 1(y - (-2)) - 1(z - 3) = 0
$$

Expand the terms:

$$
2(x - 1) + (y + 2) - (z - 3) = 0
$$

$$
2x - 2 + y + 2 - z + 3 = 0
$$

Combine the constant terms to obtain the general Cartesian equation of the plane:

$$
2x + y - z + 3 = 0
$$

### 2. Checking the Result by Substituting Point $P$

Substitute the coordinates of $P = (1, -2, 3)$ into the left-hand side of $2x + y - z + 3 = 0$:

$$
2(1) + (-2) - (3) + 3 = 2 - 2 - 3 + 3 = 0
$$

Since the left-hand side evaluates to $0$, the point $P = (1, -2, 3)$ lies on the plane.

**Additional Orthogonality Check:** Pick a second point on the plane, such as $Q = (0, 0, 3)$ (since $2(0) + 0 - 3 + 3 = 0$), construct the in-plane vector $\overrightarrow{PQ} = Q - P = (-1, 2, 0)$, and take its dot product with $\mathbf{n} = (2, 1, -1)$:

$$
\mathbf{n} \cdot \overrightarrow{PQ} = (2)(-1) + (1)(2) + (-1)(0) = -2 + 2 + 0 = 0
$$

This confirms that $\mathbf{n}$ is perpendicular to vectors lying inside the plane.

### 3. Role of the Normal Vector $\mathbf{n}$ (Geometric Interpretation)

* **Fixes the Tilt (Orientation) in 3D Space:** Infinitely many planes pass through the single point $P = (1, -2, 3)$. Specifying the normal vector $\mathbf{n} = (2, 1, -1)$ locks the exact tilt of the plane because there is only one flat surface through $P$ that meets $\mathbf{n}$ at a $90^\circ$ angle in every direction.
* **Determines the Coefficients $(a, b, c)$:** The components of $\mathbf{n} = (2, 1, -1)$ appear directly as the coefficients of $x$, $y$, and $z$ in the general equation $2x + y - z + 3 = 0$, while the point $P$ determines the constant shift $d = 3$ (since $d = -\mathbf{n} \cdot P = -(2(1) + 1(-2) - 1(3)) = 3$).

* <img width="1408" height="768" alt="image" src="https://github.com/user-attachments/assets/d480de94-c0a9-4794-b273-afcaad5648de" />
