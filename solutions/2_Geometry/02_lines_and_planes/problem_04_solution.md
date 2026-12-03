## Question

Exercise 4. Plane Through Three Points
Find the equation of the plane through:

$$
A = (1, 0, 0), \quad B = (0, 1, 0), \quad C = (0, 0, 1)
$$

First construct two vectors lying in the plane, and then use the cross product. Check the resulting equation on all three points.

## Solution

### 1. Constructing Two Vectors Lying in the Plane

**Mechanism Used:** Displacement vector construction ($\overrightarrow{PQ} = Q - P$) anchored at vertex $A = (1, 0, 0)$ so both vectors lie completely inside the plane passing through $A$, $B$, and $C$.

* **First in-plane vector ($\mathbf{u} = \overrightarrow{AB}$):**

$$
\mathbf{u} = B - A = (0 - 1, 1 - 0, 0 - 0) = (-1, 1, 0)
$$

* **Second in-plane vector ($\mathbf{v} = \overrightarrow{AC}$):**

$$
\mathbf{v} = C - A = (0 - 1, 0 - 0, 1 - 0) = (-1, 0, 1)
$$

### 2. Finding a Normal Vector via the Cross Product

**Mechanism Used:** 3D cross product $\mathbf{n} = \mathbf{u} \times \mathbf{v}$ via cofactor expansion of the symbolic $3 \times 3$ determinant formed by $(\mathbf{i}, \mathbf{j}, \mathbf{k})$, $\mathbf{u} = (-1, 1, 0)$, and $\mathbf{v} = (-1, 0, 1)$:

$$
\begin{vmatrix}
\mathbf{i} & \mathbf{j} & \mathbf{k} \\
-1 & 1 & 0 \\
-1 & 0 & 1
\end{vmatrix}
$$

Evaluate each $2 \times 2$ minor determinant:

* **$\mathbf{i}$-component:**

$$
\begin{vmatrix}
1 & 0 \\
0 & 1
\end{vmatrix}
= (1)(1) - (0)(0) = 1
$$

* **$\mathbf{j}$-component (with alternating minus sign):**

$$
-\begin{vmatrix}
-1 & 0 \\
-1 & 1
\end{vmatrix}
= -\big((-1)(1) - (0)(-1)\big) = -(-1) = 1
$$

* **$\mathbf{k}$-component:**

$$
\begin{vmatrix}
-1 & 1 \\
-1 & 0
\end{vmatrix}
= (-1)(0) - (1)(-1) = 0 - (-1) = 1
$$

Combining all three components gives the normal vector:

$$
\mathbf{n} = \mathbf{u} \times \mathbf{v} = (1, 1, 1)
$$

**Orthogonality Check:** Verify that $\mathbf{n} = (1, 1, 1)$ is perpendicular to both $\mathbf{u}$ and $\mathbf{v}$:

$$
\mathbf{n} \cdot \mathbf{u} = (1)(-1) + (1)(1) + (1)(0) = -1 + 1 + 0 = 0
$$

$$
\mathbf{n} \cdot \mathbf{v} = (1)(-1) + (1)(0) + (1)(1) = -1 + 0 + 1 = 0
$$

### 3. Writing the Equation of the Plane

**Mechanism Used:** Point-normal equation $\mathbf{n} \cdot (X - A) = 0$ using normal vector $\mathbf{n} = (1, 1, 1)$ and point $A = (1, 0, 0)$:

$$
1(x - 1) + 1(y - 0) + 1(z - 0) = 0
$$

$$
x - 1 + y + z = 0
$$

$$
x + y + z - 1 = 0
$$

*(Equivalently, $x + y + z = 1$.)*

### 4. Checking the Resulting Equation on All Three Points

Substitute each given point into $x + y + z - 1 = 0$:

* **For $A = (1, 0, 0)$:**

$$
1 + 0 + 0 - 1 = 0
$$

* **For $B = (0, 1, 0)$:**

$$
0 + 1 + 0 - 1 = 0
$$

* **For $C = (0, 0, 1)$:**

$$
0 + 0 + 1 - 1 = 0
$$

All three points satisfy the equation identically.

### 5. Geometric Interpretation

* **Intercept Form of a Plane:** The points $A = (1, 0, 0)$, $B = (0, 1, 0)$, and $C = (0, 0, 1)$ are the unit intercepts along the positive $x$-, $y$-, and $z$-axes, forming an equilateral triangle in the first octant.
* **Symmetric Normal Direction:** Because the plane cuts all three coordinate axes at equal distance $1$ from the origin, it tilts equally toward all three axes, which is why its normal vector $\mathbf{n} = (1, 1, 1)$ points directly along the main diagonal of the first octant.

* <img width="1408" height="768" alt="image" src="https://github.com/user-attachments/assets/81a3984a-a495-4799-8ec8-f38420e2b0ae" />
