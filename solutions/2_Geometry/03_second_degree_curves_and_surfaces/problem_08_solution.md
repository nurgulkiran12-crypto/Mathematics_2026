## Question

Exercise 8. Sphere
Reduce

$$
x^2 + y^2 + z^2 - 4x + 2y - 6z - 2 = 0
$$

to canonical form. Find the center and radius. Give two points on the sphere and check them in the equation.

## Solution

### 1. Reducing to Canonical Form by Completing the Square

**Mechanism Used:** Group x-terms, y-terms, and z-terms separately and complete the square in each variable using the identity u^2 + bu = (u + b/2)^2 - (b/2)^2 to obtain the canonical sphere equation:

$$
(x - h)^2 + (y - k)^2 + (z - l)^2 = r^2
$$

Start with the given equation and move the constant term -2 to the right-hand side:

$$
(x^2 - 4x) + (y^2 + 2y) + (z^2 - 6z) = 2
$$

Compute the half-coefficient square for each variable:

* For x^2 - 4x: half of -4 is -2, and (-2)^2 = 4.
* For y^2 + 2y: half of 2 is 1, and 1^2 = 1.
* For z^2 - 6z: half of -6 is -3, and (-3)^2 = 9.

Add 4, 1, and 9 to both sides of the equation:

$$
(x^2 - 4x + 4) + (y^2 + 2y + 1) + (z^2 - 6z + 9) = 2 + 4 + 1 + 9
$$

Factor each quadratic trinomial into a squared binomial and sum the constants on the right-hand side:

$$
(x - 2)^2 + (y + 1)^2 + (z - 3)^2 = 16
$$

Written explicitly in center-radius form:

$$
(x - 2)^2 + (y - (-1))^2 + (z - 3)^2 = 4^2
$$

### 2. Center and Radius

**Mechanism Used:** Read the center coordinates (h, k, l) and radius r directly from the canonical equation.

* **Center:**

$$
C = (h, k, l) = (2, -1, 3)
$$

* **Radius:**

$$
r = \sqrt{16} = 4
$$

### 3. Two Points on the Sphere and Verification Check

Choose two simple points located at distance r = 4 from the center C = (2, -1, 3) along coordinate directions:

* **Point 1 (move 4 units in the positive x-direction):** P_1 = (2 + 4, -1, 3) = (6, -1, 3)
* **Point 2 (move 4 units in the positive z-direction):** P_2 = (2, -1, 3 + 4) = (2, -1, 7)

**Check 1 — Canonical Form (x - 2)^2 + (y + 1)^2 + (z - 3)^2 = 16:**

* For P_1 = (6, -1, 3):

$$
(6 - 2)^2 + (-1 + 1)^2 + (3 - 3)^2 = 4^2 + 0^2 + 0^2 = 16
$$

* For P_2 = (2, -1, 7):

$$
(2 - 2)^2 + (-1 + 1)^2 + (7 - 3)^2 = 0^2 + 0^2 + 4^2 = 16
$$

**Check 2 — Original General Form x^2 + y^2 + z^2 - 4x + 2y - 6z - 2 = 0:**

* For P_1 = (6, -1, 3):

$$
6^2 + (-1)^2 + 3^2 - 4(6) + 2(-1) - 6(3) - 2 = 36 + 1 + 9 - 24 - 2 - 18 - 2 = 46 - 46 = 0
$$

* For P_2 = (2, -1, 7):

$$
2^2 + (-1)^2 + 7^2 - 4(2) + 2(-1) - 6(7) - 2 = 4 + 1 + 49 - 8 - 2 - 42 - 2 = 54 - 54 = 0
$$

Both points satisfy both forms of the equation identically.

### 4. Geometric Interpretation

Completing the square translates the origin of 3D space to the sphere's center C = (2, -1, 3). The canonical equation (x - 2)^2 + (y + 1)^2 + (z - 3)^2 = 4^2 expresses the 3D Euclidean distance condition: the sphere is the surface of all points (x, y, z) whose distance from (2, -1, 3) equals 4.


<img width="2816" height="1536" alt="image" src="https://github.com/user-attachments/assets/1ff2a5b6-a77d-44ec-9eb9-aafb263ff134" />
