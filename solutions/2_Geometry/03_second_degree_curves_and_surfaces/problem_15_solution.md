## Question

Exercise 15. Recognition and Sketch Without a Given Name
Consider the two equations:

$$
4x^2 + 9y^2 - 8x + 36y + 4 = 0,
$$

$$
4x^2 + y^2 = z^2.
$$

For the first equation, reduce it to canonical form, recognize the curve, give its most important features, and make a sketch.

For the second equation, do not begin by using a ready-made name for the surface. First describe the cross-sections z = c and the cross-sections by the planes x = 0 and y = 0, paying attention to the different scales along the axes. Only then identify the surface and make a sketch.

## Solution

### Part A: First Equation — Reduction to Canonical Form and Recognition

$$
4x^2 + 9y^2 - 8x + 36y + 4 = 0
$$

#### 1. Completing the Square

**Mechanism Used:** Group x-terms and y-terms separately, factor out the leading quadratic coefficients (4 and 9), complete the square in each variable, and divide by the right-hand constant to match the canonical form.

Move the constant term +4 to the right-hand side and group variables:

$$
(4x^2 - 8x) + (9y^2 + 36y) = -4
$$

Factor 4 out of the x-group and 9 out of the y-group:

$$
4(x^2 - 2x) + 9(y^2 + 4y) = -4
$$

Complete the square inside each group:

* For x^2 - 2x: half of -2 is -1, and (-1)^2 = 1.
* For y^2 + 4y: half of 4 is 2, and 2^2 = 4.

Add 4 times 1 = 4 and 9 times 4 = 36 to both sides:

$$
4(x^2 - 2x + 1) + 9(y^2 + 4y + 4) = -4 + 4 + 36
$$

Write as squared binomials and simplify the right-hand side:

$$
4(x - 1)^2 + 9(y + 2)^2 = 36
$$

Divide both sides by 36:

$$
\frac{(x - 1)^2}{9} + \frac{(y + 2)^2}{4} = 1
$$

#### 2. Curve Recognition and Most Important Features

* **Curve type:** **Shifted horizontal ellipse** (both squared terms appear with a plus sign and unequal positive denominators a^2 = 9 and b^2 = 4).
* **Center:**

$$
C = (h, k) = (1, -2)
$$

* **Semiaxis lengths:**
  * Horizontal semi-major axis (parallel to the x-axis): a = sqrt(9) = 3.
  * Vertical semi-minor axis (parallel to the y-axis): b = sqrt(4) = 2.
* **Vertices (endpoints of the major axis):** Move 3 units left and right from (1, -2):

$$
V_1 = (1 - 3, -2) = (-2, -2), \quad V_2 = (1 + 3, -2) = (4, -2)
$$

* **Co-vertices (endpoints of the minor axis):** Move 2 units down and up from (1, -2):

$$
B_1 = (1, -2 - 2) = (1, -4), \quad B_2 = (1, -2 + 2) = (1, 0)
$$

* **Foci:** Focal distance c_f = sqrt(a^2 - b^2) = sqrt(9 - 4) = sqrt(5), giving foci at:

$$
F_1 = (1 - \sqrt{5}, -2), \quad F_2 = (1 + \sqrt{5}, -2)
$$

#### 3. Verification Check and Sketch Description for Equation 1

* **Verification Check:** Substitute top co-vertex (1, 0) into the original equation:

$$
4(1)^2 + 9(0)^2 - 8(1) + 36(0) + 4 = 4 + 0 - 8 + 0 + 4 = 0
$$

  Substitute right vertex (4, -2) into the original equation:

$$
4(4)^2 + 9(-2)^2 - 8(4) + 36(-2) + 4 = 64 + 36 - 32 - 72 + 4 = 104 - 104 = 0
$$

* **Sketch Description:** Draw a horizontal oval in the fourth quadrant centered at (1, -2). It extends horizontally from x = -2 to x = 4 (total width 6) and vertically from y = -4 to y = 0 (total height 4), touching the x-axis tangentially at the top co-vertex (1, 0).

* <img width="1320" height="949" alt="image" src="https://github.com/user-attachments/assets/c50020d1-7e03-4791-a6e5-75c67fcea97c" />


---

### Part B: Second Equation — Cross-Section Analysis Before Naming

$$
4x^2 + y^2 = z^2
$$

#### 1. Horizontal Cross-Sections z = c

**Mechanism Used:** Set z = c for a constant c and rewrite the resulting equation in standard 2D form to determine the shape and axis scales at height z = c.

Substitute z = c into 4x^2 + y^2 = z^2:

$$
4x^2 + y^2 = c^2
$$

* **When c = 0:** The equation becomes 4x^2 + y^2 = 0. Since 4x^2 and y^2 are both non-negative, the only real solution is x = 0 and y = 0. Thus, the cross-section in the xy-plane is the **single origin point (0, 0, 0)**.
* **When c is not 0:** Divide both sides by c^2 (which is strictly positive) to obtain canonical form:

$$
\frac{x^2}{(c/2)^2} + \frac{y^2}{c^2} = 1 \quad \text{or} \quad \frac{x^2}{c^2 / 4} + \frac{y^2}{c^2} = 1
$$

  * **Shape:** Every non-zero horizontal slice at height z = c is an **ellipse** centered on the z-axis at (0, 0, c).
  * **Axis scales and stretching:** The x-semiaxis is |c| / 2, while the y-semiaxis is |c|. Because the y-semiaxis is twice as large as the x-semiaxis at every height, each horizontal ellipse is **stretched twice as wide along the y-direction as along the x-direction** (a 1-to-2 aspect ratio).
  * **Linear growth with |c|:** As |c| increases away from 0 (either upward above z = 0 or downward below z = 0), both semiaxes grow linearly in direct proportion to |c|, with identical ellipses at z = c and z = -c.

#### 2. Vertical Cross-Sections by the Planes x = 0 and y = 0

**Mechanism Used:** Set x = 0 and y = 0 separately to inspect the slopes of the boundary lines in the two vertical coordinate planes.

* **Cross-section by the plane x = 0 (yz-plane trace):** Setting x = 0 gives:

$$
y^2 = z^2 \implies z = y \quad \text{or} \quad z = -y
$$

  This consists of **two straight lines** intersecting at the origin (0, 0, 0) in the yz-plane with slopes +1 and -1 (a 45-degree angle with both the y-axis and the z-axis).

* **Cross-section by the plane y = 0 (xz-plane trace):** Setting y = 0 gives:

$$
4x^2 = z^2 \implies z = 2x \quad \text{or} \quad z = -2x
$$

  This consists of **two straight lines** intersecting at the origin (0, 0, 0) in the xz-plane with steeper slopes +2 and -2.

* **Comparison of Vertical Scales:** Because the lines in the xz-plane have slopes +2 and -2 (rising 2 units vertically for every 1 unit along x) whereas the lines in the yz-plane have slopes +1 and -1 (rising 1 unit vertically for every 1 unit along y), the surface rises **twice as steeply along the x-axis as along the y-axis**, making it narrower in the x-direction and wider in the y-direction.

#### 3. Identification of the Surface and Qualitative Sketch

* **Surface Identification:** Because the surface consists of straight generator lines passing through a single apex at (0, 0, 0) and has elliptical horizontal cross-sections whose semiaxes scale linearly with |z|, this surface is an **elliptic double cone** (or **right elliptic cone**) aligned along the z-axis with vertex at (0, 0, 0).
* **Sketch Description:** Draw an **hourglass-shaped double cone** pinched to a sharp point at the origin (0, 0, 0) and opening symmetrically both upward (z greater than 0) and downward (z less than 0). Instead of circular cross-sections, draw oval horizontal cross-sections that are narrow from left to right (x-axis) and twice as wide from front to back (y-axis). For instance, at heights z = 2 and z = -2, the horizontal slice is an ellipse with x-semiaxis 1 (reaching x = 1 and -1) and y-semiaxis 2 (reaching y = 2 and -2).


<img width="1320" height="951" alt="image" src="https://github.com/user-attachments/assets/c6547f6d-69fa-48d9-b3ea-c95688af0a54" />

