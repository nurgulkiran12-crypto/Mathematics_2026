## Question

Exercise 13. Intersection of a Sphere and a Plane
Given the sphere

$$
x^2 + y^2 + z^2 = 25
$$

and the plane z = 3, find the equation of the intersection curve and its radius. Then describe what happens for z = c depending on c.

## Solution

### 1. Equation and Radius of the Intersection Curve at z = 3

**Mechanism Used:** Substitute the plane equation z = 3 into the sphere equation x^2 + y^2 + z^2 = 25 to eliminate z and express the trace in the horizontal plane z = 3 as a 2D circle equation.

Substitute z = 3 into x^2 + y^2 + z^2 = 25:

$$
x^2 + y^2 + 3^2 = 25
$$

$$
x^2 + y^2 + 9 = 25
$$

Subtract 9 from both sides:

$$
x^2 + y^2 = 16
$$

Thus, the intersection curve is a **circle** lying in the horizontal plane z = 3, centered at (0, 0, 3), given by the system:

$$
x^2 + y^2 = 16, \quad z = 3
$$

Comparing x^2 + y^2 = 16 with the standard circle equation x^2 + y^2 = r^2 gives the radius:

$$
r = \sqrt{16} = 4
$$

### 2. Verification Check

Pick two points on the intersection circle in the plane z = 3, such as P_1 = (4, 0, 3) and P_2 = (0, -4, 3), and verify that they satisfy both equations:

* **Sphere equation check (x^2 + y^2 + z^2 = 25):**
  * At P_1 = (4, 0, 3): 4^2 + 0^2 + 3^2 = 16 + 0 + 9 = 25.
  * At P_2 = (0, -4, 3): 0^2 + (-4)^2 + 3^2 = 0 + 16 + 9 = 25.
* **Plane equation check (z = 3):** Both points have third coordinate z = 3.

### 3. Behavior of the Intersection for z = c Depending on c

**Mechanism Used:** Substitute z = c into x^2 + y^2 + z^2 = 25 to analyze the sign of the right-hand side 25 - c^2 across all real values of c:

$$
x^2 + y^2 = 25 - c^2
$$

Because the sphere has center (0, 0, 0) and radius R = 5, the intersection splits into four distinct geometric regimes depending on |c|:

* **Case 1 — Great circle through the center (c = 0):**
  Setting c = 0 gives x^2 + y^2 = 25 in the xy-plane. This is the **largest possible circular cross-section** (the equator of the sphere), centered at (0, 0, 0) with maximum radius r = 5.

* **Case 2 — Circular cross-sections (|c| strictly between 0 and 5, meaning -5 less than c less than 5):**
  When 0 is less than |c| and |c| is less than 5, the quantity 25 - c^2 is strictly positive (between 0 and 25). The intersection is a **circle** in the plane z = c, centered at (0, 0, c), with radius:

$$
r(c) = \sqrt{25 - c^2}
$$

  As |c| increases away from 0 toward 5 (moving either upward toward the north pole or downward toward the south pole), the radius r(c) shrinks smoothly from 5 down toward 0. Symmetric planes z = c and z = -c produce congruent circles of equal radius.

* **Case 3 — Single tangency points at the poles (c = 5 or c = -5):**
  When c = 5 or c = -5, the equation becomes x^2 + y^2 = 25 - 25 = 0, which forces x = 0 and y = 0. The plane is **tangent to the sphere**, touching it at a single point: the north pole **(0, 0, 5)** when c = 5, or the south pole **(0, 0, -5)** when c = -5 (a degenerate circle of radius r = 0).

* **Case 4 — Empty intersection (|c| strictly greater than 5, meaning c greater than 5 or c less than -5):**
  When |c| is greater than 5, 25 - c^2 is strictly negative. Since x^2 + y^2 cannot be negative for real coordinates, **the plane misses the sphere completely** and the intersection is empty.

### 4. Geometric Interpretation

Any point on the intersection circle at height z = c forms a right triangle with the sphere's center (0, 0, 0) and the circle's center (0, 0, c). The hypotenuse is the sphere's radius R = 5, the vertical leg is the plane's distance |c| from the origin, and the horizontal leg is the slice radius r(c). By the Pythagorean theorem, r(c)^2 + c^2 = 5^2 = 25 (for instance, at c = 3, this forms the classic 3-4-5 right triangle with slice radius r = 4).
