## Question

Exercise 12. Recognizing a Surface from Cross-Sections
A certain surface has the following properties:
- the cross-section z = 0 is a point,
- for z greater than 0, the cross-sections z = const are circles with increasing radius,
- vertical cross-sections through the Oz axis are parabolas.

Propose a simple equation for such a surface and justify your choice.

## Solution

### 1. Proposed Equation

**Mechanism Used:** Reconstructing a quadric surface equation from its horizontal level curves (circles centered on the z-axis) and vertical axial traces (upward-opening parabolas with vertex at the origin).

The simplest equation describing this surface—a **circular paraboloid** opening upward along the positive z-axis—is:

$$z = x^2 + y^2$$

*(More generally, any scaled circular paraboloid of the form z = a(x^2 + y^2) with a strictly positive constant a satisfies all three conditions.)*

### 2. Justification of Each Property

Check each of the three given geometric properties directly from the proposed equation z = x^2 + y^2:

* **Property 1 — The cross-section z = 0 is a single point:**
  Set z = 0 in the equation:

$$x^2 + y^2 = 0$$

  Because x^2 and y^2 are non-negative for all real numbers, their sum equals 0 if and only if x = 0 and y = 0. Thus, the cross-section in the plane z = 0 is the **single origin point (0, 0, 0)**. (Moreover, for z strictly less than 0, x^2 + y^2 = z has no real solutions, so the surface begins right at z = 0.)

* **Property 2 — For z greater than 0, horizontal cross-sections z = const are circles with increasing radius:**
  Set z = c for any positive constant c:

$$x^2 + y^2 = c$$

  This is the canonical equation of a **circle** centered on the Oz axis at (0, 0, c) with radius:

$$r = \sqrt{c}$$

  As c increases upward along the positive z-axis, the radius sqrt(c) grows strictly larger (for example, r = 1 at z = 1, r = 2 at z = 4, and r = 3 at z = 9).

* **Property 3 — Vertical cross-sections through the Oz axis are parabolas:**
  Any vertical plane containing the Oz axis can be written in cylindrical coordinates by fixing the angle theta (or, in particular, taking the coordinate planes y = 0 and x = 0):
  * In the xz-plane (set y = 0):

$$z = x^2$$

  * In the yz-plane (set x = 0):

$$z = y^2$$

  * In any general vertical plane through the Oz axis parameterized by x = u cos(theta) and y = u sin(theta) (where u is the signed radial distance from the Oz axis):

$$z = u^2 \cos^2(\theta) + u^2 \sin^2(\theta) = u^2$$

  Every vertical slice through the Oz axis produces the exact same **upward-opening parabola** z = u^2 with vertex at (0, 0, 0).

### 3. Verification Check and Geometric Interpretation

* **Verification Check at Sample Coordinates:**
  * At z = 0: (0, 0, 0) gives 0 = 0^2 + 0^2 (single point).
  * At z = 1: (1, 0, 1) and (0, -1, 1) both give 1 = 1^2 + 0^2 (circle of radius
