## Question

Exercise 6. Shifted Ellipse
Reduce

$$
4x^2 + 9y^2 - 16x + 18y - 11 = 0
$$

to canonical form. Give the center and semiaxis lengths. Check that substituting the coordinates of the center into the left-hand side gives a value consistent with the form you obtained.

## Solution

### 1. Reducing to Canonical Form by Completing the Square

Move the constant term -11 to the right-hand side and group the x-terms and y-terms separately:

$$
(4x^2 - 16x) + (9y^2 + 18y) = 11
$$

Factor 4 out of the x-terms and 9 out of the y-terms:

$$
4(x^2 - 4x) + 9(y^2 + 2y) = 11
$$

Complete the square inside each group:

* For x^2 - 4x: half of -4 is -2, and (-2)^2 = 4.
* For y^2 + 2y: half of 2 is 1, and 1^2 = 1.

Add 4 times 4 = 16 and 9 times 1 = 9 to both sides of the equation:

$$
4(x^2 - 4x + 4) + 9(y^2 + 2y + 1) = 11 + 16 + 9
$$

Rewrite each trinomial as a squared binomial and simplify the right-hand side:

$$
4(x - 2)^2 + 9(y + 1)^2 = 36
$$

Divide both sides by 36 to get 1 on the right-hand side:

$$
\frac{4(x - 2)^2}{36} + \frac{9(y + 1)^2}{36} = 1
$$

Simplify the fractions:

$$
\frac{(x - 2)^2}{9} + \frac{(y + 1)^2}{4} = 1
$$

### 2. Center and Semiaxis Lengths

Comparing with the canonical equation of a shifted ellipse:

$$
\frac{(x - h)^2}{a^2} + \frac{(y - k)^2}{b^2} = 1
$$

* **Center:**

$$
C = (h, k) = (2, -1)
$$

* **Horizontal semiaxis length (semi-major axis):**

$$
a^2 = 9 \implies a = 3
$$

* **Vertical semiaxis length (semi-minor axis):**

$$
b^2 = 4 \implies b = 2
$$

### 3. Checking the Center Coordinates in the Original Left-Hand Side

Substitute x = 2 and y = -1 directly into the left-hand side of the original equation:

$$
4x^2 + 9y^2 - 16x + 18y - 11
$$

Plug in (2, -1):

$$
4(2)^2 + 9(-1)^2 - 16(2) + 18(-1) - 11 = 4(4) + 9(1) - 32 - 18 - 11
$$

$$
16 + 9 - 32 - 18 - 11 = 25 - 61 = -36
$$

**Why -36 Is Consistent with the Canonical Form:**

From our completed-square rearrangement in Step 1, the original left-hand side expression is algebraically identical to:

$$
4x^2 + 9y^2 - 16x + 18y - 11 = 4(x - 2)^2 + 9(y + 1)^2 - 36
$$

Because the center (2, -1) makes both squared shift terms (x - 2)^2 and (y + 1)^2 equal to 0, evaluating the left-hand side at the center leaves exactly -36:

$$
4(2 - 2)^2 + 9(-1 + 1)^2 - 36 = 0 + 0 - 36 = -36
$$

Dividing this identity by 36 gives:

$$
\frac{(x - 2)^2}{9} + \frac{(y + 1)^2}{4} - 1 = 0 \implies \frac{(x - 2)^2}{9} + \frac{(y + 1)^2}{4} = 1
$$

Thus, obtaining -36 at the center confirms that the normalizing constant on the right-hand side of the completed-square equation is indeed +36.
