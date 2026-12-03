## Question

Exercise 10. Paraboloids
Compare

$$z = x^2 + y^2$$

and

$$z = x^2 - y^2.$$

For each surface, describe the cross-sections x = 0, y = 0, and z = c, then make a qualitative sketch.

## Solution

### 1. Surface 1: Circular (Elliptic) Paraboloid

$$z = x^2 + y^2$$

**Mechanism Used:** Set one coordinate equal to a constant at a time (x = 0, y = 0, and z = c) to inspect the 2D trace curves in the coordinate planes and horizontal slices.

* **Cross-section x = 0 (yz-plane trace):** Setting x = 0 gives:

$$z = y^2$$

This is an **upward-opening parabola** in the yz-plane with its vertex at the origin (0, 0, 0).

* **Cross-section y = 0 (xz-plane trace):** Setting y = 0 gives:

$$z = x^2$$

This is also an **upward-opening parabola** in the xz-plane with its vertex at the origin (0, 0, 0).

* **Horizontal cross-sections z = c (level curves):** Setting z = c gives:

$$x^2 + y^2 = c$$

Depending on the sign of c:
  * **When c is greater than 0:** The slice is a **circle** of radius sqrt(c) centered at (0, 0, c). As c increases upward, the circles grow wider.
  * **When c = 0:** The equation x^2 + y^2 = 0 collapses to the **single vertex point** (0, 0, 0) at the bottom of the surface.
  * **When c is less than 0:** Since x^2 + y^2 is never negative, there are **no real points** below the xy-plane (the entire surface sits on or above z = 0).

**Qualitative Sketch Description for z = x^2 + y^2:**

Draw a smooth, upward-opening **bowl (cup) shape** resting at its lowest point (vertex) at the origin (0, 0, 0). Every vertical slice through the z-axis looks like an upward U-shaped parabola, and every horizontal slice at height z = c above the xy-plane is a clean circular ring whose radius grows as you move higher up the z-axis.

### 2. Surface 2: Hyperbolic Paraboloid (Saddle Surface)

$$z = x^2 - y^2$$

**Mechanism Used:** Set x = 0, y = 0, and z = c to inspect how opposite signs on x^2 and y^2 create opposing curvatures along the two horizontal axes.

* **Cross-section x = 0 (yz-plane trace):** Setting x = 0 gives:

$$z = -y^2$$

This is a **downward-opening parabola** in the yz-plane with its vertex at (0, 0, 0). Moving away from the origin along the y-axis curves the surface downward.

* **Cross-section y = 0 (xz-plane trace):** Setting y = 0 gives:

$$z = x^2$$

This is an **upward-opening parabola** in the xz-plane with its vertex at (0, 0, 0). Moving away from the origin along the x-axis curves the surface upward.

* **Horizontal cross-sections z = c (level curves):** Setting z = c gives:

$$x^2 - y^2 = c$$

Depending on the sign of c:
  * **When c is greater than 0:** The equation x^2 / c - y^2 / c = 1 describes a **hyperbola opening left and right along the x-direction** with vertices at (sqrt(c), 0, c) and (-sqrt(c), 0, c).
  * **When c = 0:** The equation x^2 - y^2 = 0 factors as (x - y)(x + y) = 0, giving **two intersecting straight lines** y = x and y = -x crossing at the origin (0, 0, 0).
  * **When c is less than 0:** Writing c = -k (with k positive) gives y^2 / k - x^2 / k = 1, which is a **hyperbola opening forward and backward along the y-direction** with vertices at (0, sqrt(k), c) and (0, -sqrt(k), c).

**Qualitative Sketch Description for z = x^2 - y^2:**

Draw a **3D horse-saddle (or Pringles chip) shape** centered at the saddle point (0, 0, 0). Along the x-direction, the surface rises upward like a U-shaped trough; along the y-direction, the surface arches downward like an inverted U. At height z = 0, two straight diagonal lines y = x and y = -x lie flat on the surface, separating the upward-opening hyperbolas above z = 0 from the rotated downward-opening hyperbolas below z = 0.

### 3. Direct Comparison and Verification Check

* **Sign Structure and Extreme Behavior:** In z = x^2 + y^2, both quadratic terms have a **plus sign**, so both vertical traces bend upward and the origin (0, 0, 0) is a **global minimum** (bottom of a bowl). In z = x^2 - y^2, the quadratic terms have **opposite signs**, so one vertical trace bends upward while the other bends downward, making the origin (0, 0, 0) a **saddle point** (neither a minimum nor a maximum).
* **Horizontal Slices:** Slicing z = x^2 + y^2 horizontally produces closed **circles** (only for z at least 0), whereas slicing z = x^2 - y^2 horizontally produces open **hyperbolas** at every non-zero height (both above and below z = 0), switching orientation across the two crossing lines at z = 0.
* **Verification Check at Sample Points:**
  * On z = x^2 + y^2: at (1, 0),
 

  * <img width="2816" height="1536" alt="image" src="https://github.com/user-attachments/assets/f627d618-fc46-4aa4-bfd5-e4513b50a973" />
