## Question

Exercise 14. Contrast: Intersection and Parallelism
From the point P = (0, 0, 1), two lines are drawn with direction vectors

$$
\mathbf{v}_1 = (2, 1, -1), \quad \mathbf{v}_2 = (2, 1, 0).
$$

For each line, analyze its position relative to the plane z = 0.

For the line that intersects the plane, find the intersection point. For the other line, explain how you can recognize parallelism without solving an equation.

## Solution

### 1. Parametric Equations and Normal Vector

**Mechanism Used:** Vector-parametric line equation starting at P = (0, 0, 1) and reading the normal vector from the plane equation z = 0.

Line L1 with direction vector (2, 1, -1):

$$
(x, y, z) = (0, 0, 1) + t(2, 1, -1) = (2t, t, 1 - t)
$$

Line L2 with direction vector (2, 1, 0):

$$
(x, y, z) = (0, 0, 1) + s(2, 1, 0) = (2s, s, 1)
$$

Normal vector of the plane z = 0:

$$
\mathbf{n} = (0, 0, 1)
$$

### 2. Position Analysis Using the Dot Product

**Mechanism Used:** Dot product between each line direction vector and the plane normal vector (0, 0, 1).

For line L1 with direction (2, 1, -1):

$$
(2, 1, -1) \cdot (0, 0, 1) = (2)(0) + (1)(0) + (-1)(1) = -1
$$

Since the dot product is not zero, line L1 is not parallel to the plane z = 0 and intersects it at one point.

For line L2 with direction (2, 1, 0):

$$
(2, 1, 0) \cdot (0, 0, 1) = (2)(0) + (1)(0) + (0)(1) = 0
$$

Since the dot product is zero and point P = (0, 0, 1) has z = 1 (not 0), line L2 is strictly parallel to the plane z = 0 and does not intersect it.

### 3. Intersection Point for L1 and Verification

**Mechanism Used:** Set the z-coordinate of L1 equal to 0 to find parameter t.

$$
1 - t = 0 \implies t = 1
$$

Substitute t = 1 into the equation of L1:

$$
Q = (2(1), 1, 1 - 1) = (2, 1, 0)
$$

Verification:

* At Q = (2, 1, 0), the z-coordinate is 0, so Q lies on the plane z = 0.
* At t = 1, the point on L1 is (2, 1, 0), matching Q.
* On L2, every point has z = 1, so L2 never meets z = 0.

### 4. Recognizing Parallelism of L2 Without Solving an Equation

The plane z = 0 is the horizontal xy-plane, and its normal vector (0, 0, 1) points straight along the z-axis. The direction vector (2, 1, 0) of L2 has 0 in the z-component, so moving along L2 never changes z. Starting from z = 1 at point P, the line stays at height z = 1 everywhere and remains parallel to the plane z = 0.
