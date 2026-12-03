## Question

Exercise 9. Ellipsoid and Its Cross-Sections
Consider

$$
\frac{x^2}{9} + \frac{y^2}{4} + \frac{z^2}{16} = 1.
$$

Give the semiaxis lengths, describe the cross-section z = 0, and explain how the cross-sections z = c change for |c| less than 4.

## Solution

### 1. Semiaxis Lengths of the Ellipsoid

Compare the given equation with the standard canonical ellipsoid equation centered at the origin (0, 0, 0):

$$
\frac{x^2}{a^2} + \frac{y^2}{b^2} + \frac{z^2}{c_0^2} = 1
$$

Matching the denominators gives the three semiaxis lengths:

* **x-semiaxis length:**

$$
a^2 = 9 \implies a = 3
$$

* **y-semiaxis length:**

$$
b^2 = 4 \implies b = 2
$$

* **z-semiaxis length:**

$$
c_0^2 = 16 \implies c_0 = 4
$$

### 2. Cross-Section at z = 0

Set z = 0 in the ellipsoid equation to find the trace in the horizontal xy-plane:

$$
\frac{x^2}{9} + \frac{y^2}{4} + \frac{0^2}{16} = 1
$$

$$
\frac{x^2}{9} + \frac{y^2}{4} = 1
$$

* **Shape:** A horizontal **ellipse** in the plane z = 0 centered at (0, 0, 0).
* **Semiaxes and intercepts:** Its x-semiaxis is 3 (vertices at (3, 0, 0) and (-3, 0, 0)), and its y-semiaxis is 2 (co-vertices at (0, 2, 0) and (0, -2, 0)). This equator slice is the largest horizontal cross-section of the ellipsoid.

### 3. Complete Derivation of the Cross-Sections z = c for |c| Less Than 4

Substitute z = c into the ellipsoid equation:

$$
\frac{x^2}{9} + \frac{y^2}{4} + \frac{c^2}{16} = 1
$$

Subtract c^2 / 16 from both sides:

$$
\frac{x^2}{9} + \frac{y^2}{4} = 1 - \frac{c^2}{16}
$$

When |c| is strictly less than 4, we have c^2 strictly less than 16, so the right-hand side is strictly positive:

$$
1 - \frac{c^2}{16} > 0
$$

Divide both sides by 1 - c^2 / 16 to write the slice in canonical 2D ellipse form:

$$
\frac{x^2}{9\left(1 - \frac{c^2}{16}\right)} + \frac{y^2}{4\left(1 - \frac{c^2}{16}\right)} = 1
$$

Taking the square roots of the new denominators gives the exact semiaxes of the horizontal cross-section at height z = c:

* **x-semiaxis at height z = c:**

$$
a(c) = \sqrt{9\left(1 - \frac{c^2}{16}\right)} = 3\sqrt{1 - \frac{c^2}{16}}
$$

* **y-semiaxis at height z = c:**

$$
b(c) = \sqrt{4\left(1 - \frac{c^2}{16}\right)} = 2\sqrt{1 - \frac{c^2}{16}}
$$

### 4. How the Cross-Sections Change as c Varies

* **Ellipse family with constant aspect ratio:** For every c strictly between -4 and 4, the cross-section in the plane z = c is an **ellipse** centered at (0, 0, c) with semiaxes 3 sqrt(1 - c^2 / 16) and 2 sqrt(1 - c^2 / 16). The ratio of the x-semiaxis to the y-semiaxis remains constant at 3 to 2 at every height.
* **Largest at c = 0:** At c = 0, the factor sqrt(1 - c^2 / 16) equals 1, giving the maximum semiaxes 3 and 2.
* **Symmetric shrinking as |c| increases:** As |c| increases from 0 toward 4 (moving either upward toward z = 4 or downward toward z = -4), the term 1 - c^2 / 16 decreases smoothly from 1 toward 0, so both semiaxes shrink continuously while remaining symmetric above and below the xy-plane.
* **Endpoints at |c| = 4:** At c = 4 and c = -4, the factor 1 - c^2 / 16 equals 0, and the ellipse collapses into the single north pole (0, 0, 4) and south pole (0, 0, -4). For |c| greater than 4, 1 - c^2 / 16 is negative and the plane does not intersect the ellipsoid.
