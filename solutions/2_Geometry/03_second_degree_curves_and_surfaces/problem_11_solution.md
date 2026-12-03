## Question

Exercise 11. Two Similar Surfaces
Compare

$$x^2 + y^2 - z^2 = 1$$

and

$$x^2 + y^2 - z^2 = -1.$$

For several values z = c, check whether the cross-section exists and what its radius is. Based on this, describe qualitatively the difference between the surfaces and make sketches.

## Solution

### 1. Horizontal Cross-Section Formulas at Height z = c

**Mechanism Used:** Substitute z = c into each equation and isolate x^2 + y^2 to test whether the right-hand side is non-negative (so a real circle exists) and determine its radius r.

* **Surface 1 (Hyperboloid of One Sheet):**

$$x^2 + y^2 - c^2 = 1 \implies x^2 + y^2 = 1 + c^2$$

Because 1 + c^2 is always at least 1 for every real number c, a circular cross-section **always exists** at every height z = c, with radius:

$$r_1 = \sqrt{1 + c^2}$$

* **Surface 2 (Hyperboloid of Two Sheets):**

$$x^2 + y^2 - c^2 = -1 \implies x^2 + y^2 = c^2 - 1$$

Because x^2 + y^2 cannot be negative, a real cross-section exists **only when c^2 - 1 is at least 0** (meaning |c| is at least 1). Whenever |c| is at least 1, the cross-section is a circle (or single point at |c| = 1) with radius:

$$r_2 = \sqrt{c^2 - 1}$$

### 2. Checking Specific Values of z = c

Evaluate both surfaces at representative heights c = 0, c = 1 (and -1), and c = 2 (and -2):

* **At c = 0 (the xy-plane):**
  * **Surface 1:** x^2 + y^2 = 1 + 0^2 = 1. **Exists:** a circle of **radius r_1 = 1** (the narrowest waist of the surface).
  * **Surface 2:** x^2 + y^2 = 0^2 - 1 = -1. **Does not exist** (no real points satisfy x^2 + y^2 = -1).

* **At c = 1 and c = -1:**
  * **Surface 1:** x^2 + y^2 = 1 + 1^2 = 2. **Exists:** a circle of **radius r_1 = sqrt(2)**.
  * **Surface 2:** x^2 + y^2 = 1^2 - 1 = 0. **Exists as a single point:** a degenerate circle of **radius r_2 = 0** at the two vertices (0, 0, 1) and (0, 0, -1).

* **At c = 2 and c = -2:**
  * **Surface 1:** x^2 + y^2 = 1 + 2^2 = 5. **Exists:** a circle of **radius r_1 = sqrt(5)**.
  * **Surface 2:** x^2 + y^2 = 2^2 - 1 = 3. **Exists:** a circle of **radius r_2 = sqrt(3)**.

*(At any intermediate height strictly between -1 and 1, such as c = 0.5, Surface 1 has a circle of radius sqrt(1.25), whereas Surface 2 has x^2 + y^2 = -0.75 and has no points at all.)*

### 3. Qualitative Difference Between the Surfaces and Sketches

* **Connectivity (One Connected Piece vs. Two Separate Pieces):**
  * **x^2 + y^2 - z^2 = 1** is a **hyperboloid of one sheet**. Because its cross-section exists at every height z = c with radius sqrt(1 + c^2) never dropping below 1, the surface forms **one single, connected, continuous tube** passing smoothly through the xy-plane.
  * **x^2 + y^2 - z^2 = -1** is a **hyperboloid of two sheets**. Because no real points exist in the horizontal gap strictly between z = -1 and z = 1, the surface splits into **two completely disconnected, bowl-like sheets**—one opening upward from its bottom vertex (0, 0, 1) and one opening downward from its top vertex (0, 0, -1).

* **Asymptotic Cone Behavior Far from the Origin:**
  * For large values of |c|, both radii sqrt(1 + c^2) and sqrt(c^2 - 1) approach |c|. Thus, far above and below the xy-plane, both surfaces hug the same asymptotic double cone x^2 + y^2 = z^2—Surface 1 from the outside (since sqrt(1 + c^2) is slightly greater than |c|) and Surface 2 from the inside (since sqrt(c^2 - 1) is
 

  * <img width="2816" height="1536" alt="image" src="https://github.com/user-attachments/assets/3f9fd3ad-09f7-4c65-9c25-e180d7cd3505" />
