## Question

Exercise 13. Closest Point on a Plane
Find the point on the plane x + 2y + 2z = 4 closest to P = (3, 0, 0). Give the distance and check that the segment joining the two points is perpendicular to the plane.

## Solution

### 1. Finding the Closest Point Q on the Plane

From the plane equation x + 2y + 2z = 4, read off the normal vector perpendicular to the plane:

$$
\mathbf{n} = (1, 2, 2)
$$

The shortest path from P = (3, 0, 0) to the plane moves straight along the normal line passing through P in the direction of **n**:

$$
x(t) = 3 + t, \quad y(t) = 0 + 2t = 2t, \quad z(t) = 0 + 2t = 2t
$$

Substitute these parametric coordinates into the plane equation x + 2y + 2z = 4 to find the parameter t at the intersection point Q:

$$
(3 + t) + 2(2t) + 2(2t) = 4
$$

$$
3 + t + 4t + 4t = 4
$$

$$
3 + 9t = 4 \implies 9t = 1 \implies t = \frac{1}{9}
$$

Substitute t = 1/9 back into the parametric equations to obtain the coordinates of the closest point Q:

$$
x = 3 + \frac{1}{9} = \frac{28}{9}, \quad y = 2\left(\frac{1}{9}\right) = \frac{2}{9}, \quad z = 2\left(\frac{1}{9}\right) = \frac{2}{9}
$$

Thus, the closest point on the plane is:

$$
Q = \left(\frac{28}{9}, \frac{2}{9}, \frac{2}{9}\right)
$$

**Plane Membership Check:** Substitute Q into x + 2y + 2z:

$$
\frac{28}{9} + 2\left(\frac{2}{9}\right) + 2\left(\frac{2}{9}\right) = \frac{28 + 4 + 4}{9} = \frac{36}{9} = 4
$$

So Q lies on the plane.

### 2. Distance Between P and Q

#### Method A: Euclidean Distance Between P = (3, 0, 0) and Q = (28/9, 2/9, 2/9)

Compute the displacement vector from P to Q:

$$
\overrightarrow{PQ} = Q - P = \left(\frac{28}{9} - 3,\ \frac{2}{9} - 0,\ \frac{2}{9} - 0\right) = \left(\frac{1}{9}, \frac{2}{9}, \frac{2}{9}\right)
$$

Take the Euclidean norm (length) of this displacement vector:

$$
d(P, Q) = \|\overrightarrow{PQ}\| = \sqrt{\left(\frac{1}{9}\right)^2 + \left(\frac{2}{9}\right)^2 + \left(\frac{2}{9}\right)^2}
$$

$$
d(P, Q) = \sqrt{\frac{1}{81} + \frac{4}{81} + \frac{4}{81}} = \sqrt{\frac{9}{81}} = \frac{3}{9} = \frac{1}{3}
$$

#### Method B: Direct Point-to-Plane Distance Formula Check

Using d = |Ax_0 + By_0 + Cz_0 + D| / sqrt(A^2 + B^2 + C^2) for P = (3, 0, 0) and x + 2y + 2z - 4 = 0:

$$
d = \frac{|1(3) + 2(0) + 2(0) - 4|}{\sqrt{1^2 + 2^2 + 2^2}} = \frac{|3 - 4|}{\sqrt{1 + 4 + 4}} = \frac{|-1|}{\sqrt{9}} = \frac{1}{3}
$$

Both methods confirm that the distance is **1/3**.

### 3. Perpendicularity Check

A line segment joining P and Q is perpendicular to the plane if and only if the displacement vector is a nonzero scalar multiple of the plane's normal vector **n = (1, 2, 2)**.

Factor 1/9 out of the displacement vector from Step 2:

$$
\overrightarrow{PQ} = \left(\frac{1}{9}, \frac{2}{9}, \frac{2}{9}\right) = \frac{1}{9}(1, 2, 2) = \frac{1}{9}\mathbf{n}
$$

* Because the displacement vector equals (1/9)**n**, it is **strictly parallel to the normal vector n = (1, 2, 2)**.
* Moreover, for any vector **u = (u_1, u_2, u_3)** lying parallel to the plane (which satisfies u_1 + 2u_2 + 2u_3 = 0), the dot product with the segment vector is:

$$
\overrightarrow{PQ} \cdot \mathbf{u} = \frac{1}{9}(1 \cdot u_1 + 2 \cdot u_2 + 2 \cdot u_3) = \frac{1}{9}(0) = 0
$$

Therefore, the segment joining P = (3, 0, 0) and Q = (28/9, 2/9, 2/9) is perpendicular to the plane.
