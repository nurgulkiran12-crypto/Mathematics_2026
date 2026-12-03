## Question

Exercise 9. Distances
Compute:
1. the distance from P = (2, 3) to the line 3x + 4y - 10 = 0,
2. the distance from Q = (2, -1, 3) to the plane 2x - 2y + z - 4 = 0.

Compare the two formulas and explain their common connection with the normal direction.

## Solution

### 1. Distance from P = (2, 3) to the Line 3x + 4y - 10 = 0

Use the canonical point-to-line distance formula in 2D for a point P = (x_0, y_0) and a line Ax + By + C = 0:

$$
d(P, L) = \frac{|Ax_0 + By_0 + C|}{\sqrt{A^2 + B^2}}
$$

Identify the coefficients from 3x + 4y - 10 = 0 and the coordinates from P = (2, 3):

* A = 3, B = 4, C = -10
* x_0 = 2, y_0 = 3

Substitute these values into the formula and simplify step by step:

$$
d(P, L) = \frac{|3(2) + 4(3) - 10|}{\sqrt{3^2 + 4^2}}
$$

$$
d(P, L) = \frac{|6 + 12 - 10|}{\sqrt{9 + 16}} = \frac{|8|}{\sqrt{25}} = \frac{8}{5} = 1.6
$$

### 2. Distance from Q = (2, -1, 3) to the Plane 2x - 2y + z - 4 = 0

Use the canonical point-to-plane distance formula in 3D for a point Q = (x_0, y_0, z_0) and a plane Ax + By + Cz + D = 0:

$$
d(Q, \Pi) = \frac{|Ax_0 + By_0 + Cz_0 + D|}{\sqrt{A^2 + B^2 + C^2}}
$$

Identify the coefficients from 2x - 2y + z - 4 = 0 and the coordinates from Q = (2, -1, 3):

* A = 2, B = -2, C = 1, D = -4
* x_0 = 2, y_0 = -1, z_0 = 3

Substitute these values into the formula and complete the arithmetic:

$$
d(Q, \Pi) = \frac{|2(2) - 2(-1) + 1(3) - 4|}{\sqrt{2^2 + (-2)^2 + 1^2}}
$$

$$
d(Q, \Pi) = \frac{|4 + 2 + 3 - 4|}{\sqrt{4 + 4 + 1}} = \frac{|5|}{\sqrt{9}} = \frac{5}{3}
$$

### 3. Formula Comparison and Common Connection with the Normal Direction

#### Structural Comparison of the Two Formulas

* **2D Line Formula:**

$$
d(P, L) = \frac{|Ax_0 + By_0 + C|}{\sqrt{A^2 + B^2}}
$$

* **3D Plane Formula:**

$$
d(Q, \Pi) = \frac{|Ax_0 + By_0 + Cz_0 + D|}{\sqrt{A^2 + B^2 + C^2}}
$$

Both formulas share the exact same algebraic structure:

1. **Numerator:** The absolute value of the linear equation evaluated at the given point's coordinates.
2. **Denominator:** The Euclidean norm (length) of the coefficient vector from the linear terms.

#### Common Connection with Orthogonal Projection onto the Normal Vector

In both 2D and 3D, the coefficients of the linear variables form the **normal vector** perpendicular to the geometric object:

* For the 2D line 3x + 4y - 10 = 0, the normal vector is **n = (3, 4)** with length sqrt(3^2 + 4^2) = 5.
* For the 3D plane 2x - 2y + z - 4 = 0, the normal vector is **n = (2, -2, 1)** with length sqrt(2^2 + (-2)^2 + 1^2) = 3.

Geometrically, the shortest distance from an external point P_0 to a line or a plane is always measured **perpendicularly along the normal direction**:

* Pick any reference point P_1 lying on the line (so n dot P_1 + C = 0) or on the plane (so n dot P_1 + D = 0).
* Form the displacement vector **v = P_0 - P_1** connecting the point on the surface to the external point.
* Project **v** orthogonally onto the unit normal vector **u = n / ||n||** using the dot product:

$$
d = |\mathbf{v} \cdot \mathbf{u}| = \frac{|(\mathbf{P}_0 - \mathbf{P}_1) \cdot \mathbf{n}|}{\|\mathbf{n}\|} = \frac{|\mathbf{n} \cdot \mathbf{P}_0 - \mathbf{n} \cdot \mathbf{P}_1|}{\|\mathbf{n}\|}
$$

* Substituting -n dot P_1 = C (in 2D) or -n dot P_1 = D (in 3D) directly produces both distance formulas. Therefore, in every dimension, the point-to-hyperplane distance formula computes the exact **length of the orthogonal projection of the displacement vector onto the normal vector**.
