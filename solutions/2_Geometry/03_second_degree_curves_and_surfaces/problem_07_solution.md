## Question

Exercise 7. Classifying a Second-Degree Equation
Determine the type of object described by:
1. 4x^2 + 9y^2 = 36,
2. x^2 - y^2 = 1,
3. x^2 - 4y = 0,
4. x^2 + y^2 + 1 = 0.

In the last case, explain why there are no real points.

## Solution

### 1. Equation 1: Ellipse

$$
4x^2 + 9y^2 = 36
$$

**Mechanism Used:** Divide both sides by the constant 36 to reduce the equation to canonical form:

$$
\frac{4x^2}{36} + \frac{9y^2}{36} = 1 \implies \frac{x^2}{9} + \frac{y^2}{4} = 1
$$

**Classification and Key Features:**

* **Type of object:** **Ellipse** centered at the origin (0, 0).
* **Reason:** Both variables are squared with the same positive sign, and their denominators are unequal (a^2 = 9 and b^2 = 4).
* **Semiaxes:** Horizontal semi-major axis a = 3 (vertices at (3, 0) and (-3, 0)) and vertical semi-minor axis b = 2 (co-vertices at (0, 2) and (0, -2)).

### 2. Equation 2: Hyperbola

$$
x^2 - y^2 = 1
$$

**Mechanism Used:** Compare directly with the canonical hyperbola form:

$$
\frac{x^2}{1^2} - \frac{y^2}{1^2} = 1
$$

**Classification and Key Features:**

* **Type of object:** **Rectangular (equilateral) hyperbola** centered at the origin (0, 0).
* **Reason:** Both variables are squared, separated by a minus sign (opposite signs on the quadratic terms).
* **Vertices and asymptotes:** Opens left and right along the x-axis with vertices at (1, 0) and (-1, 0), and perpendicular asymptotes y = x and y = -x.

### 3. Equation 3: Parabola

$$
x^2 - 4y = 0
$$

**Mechanism Used:** Isolate the squared variable x^2 to match the canonical vertical parabola form x^2 = 4py:

$$
x^2 = 4y
$$

**Classification and Key Features:**

* **Type of object:** **Parabola** with vertex at the origin (0, 0).
* **Reason:** Only one variable (x) is squared while the other variable (y) appears linearly to the first power.
* **Orientation:** Symmetric across the y-axis (x = 0) and opens upward along the positive y-axis with focal parameter p = 1 (focus at (0, 1) and directrix y = -1).

### 4. Equation 4: Empty Set (No Real Points / Imaginary Circle)

$$
x^2 + y^2 + 1 = 0
$$

**Mechanism Used:** Move the constant term +1 to the right-hand side and test real-number non-negativity:

$$
x^2 + y^2 = -1
$$

**Classification and Explanation Why There Are No Real Points:**

* **Type of object:** **Empty set** in the real coordinate plane (often called an imaginary circle).
* **Algebraic explanation:** For any real numbers x and y, the square of a real number is always greater than or equal to zero (x^2 is at least 0, and y^2 is at least 0). Therefore, their sum x^2 + y^2 must always be greater than or equal to 0:

$$
x^2 + y^2 \ge 0 \quad \text{for all real } (x, y)
$$

Because a non-negative number can never equal -1, no pair of real coordinates (x, y) can satisfy x^2 + y^2 = -1.
* **Geometric interpretation:** A standard circle equation x^2 + y^2 = r^2 represents all points at distance r from the origin (0, 0). Here r^2 = -1 would require a negative squared radius, which corresponds to no real points in the Euclidean plane.

### 5. Verification Check

* **Equation 1:** At (3, 0), 4(3)^2 + 9(0)^2 = 36; at (0, 2), 4(0)^2 + 9(2)^2 = 36.
* **Equation 2:** At (1, 0), 1^2 - 0^2 = 1; at (-1, 0), (-1)^2 - 0^2 = 1.
* **Equation 3:** At (0, 0), 0^2 - 4(0) = 0; at (2, 1) and (-2, 1), 4 - 4(1) = 0.
* **Equation 4:** Even at the point where x^2 + y^2 takes its smallest possible real value—namely (0, 0)—the left-hand side evaluates to 0^2 + 0^2 + 1 = 1, which is strictly positive and never 0.


* <img width="2048" height="1165" alt="image" src="https://github.com/user-attachments/assets/24e4f585-b4c0-48dc-9ee4-fc2c1862cb74" />
