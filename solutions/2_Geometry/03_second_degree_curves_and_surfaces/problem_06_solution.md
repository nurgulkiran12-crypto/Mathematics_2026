## Question

Exercise 6. Shifted Ellipse
Reduce

$$4x^2 + 9y^2 - 16x + 18y - 11 = 0$$

to canonical form. Give the center and semiaxis lengths. Check that substituting the coordinates of the center into the left-hand side gives a value consistent with the form you obtained.

## Solution

### 1. Reducing to Canonical Form by Completing the Square

**Mechanism Used:** Group x-terms and y-terms separately, factor out the leading quadratic coefficients (4 and 9), complete the square inside each group, and divide both sides by the resulting right-hand constant to match the canonical shifted ellipse equation:

$$\frac{(x - h)^2}{a^2} + \frac{(y - k)^2}{b^2} = 1$$

Start with the given equation and move the constant term -11 to the right-hand side:

$$(4x^2 - 16x) + (9y^2 + 18y) = 11$$

Factor 4 out of the x-terms and 9 out of the y-terms:

$$4(x^2 - 4x) + 9(y^2 + 2y) = 11$$

Complete the square inside each set of parentheses:

* For x^2 - 4x: half of -4 is -2, and (-2)^2 = 4.
* For y^2 + 2y: half of 2 is 1, and 1^2 = 1.

Add 4 inside the first group (which adds 4 times 4 = 16 to the equation) and add 1 inside the second group (which adds 9 times 1 = 9 to the equation):

$$4(x^2 - 4x + 4) + 9(y^2 + 2y + 1) = 11 + 16 + 9$$

Rewrite each trinomial as a squared binomial and simplify the right-hand side:

$$4(x - 2)^2 + 9(y + 1)^2 = 36$$

Divide both sides by 36 so the right-hand side equals 1:

$$\frac{4(x - 2)^2}{36} + \frac{9(y + 1)^2}{36} = 1$$

Simplify the fractions:

$$\frac{(x - 2)^2}{9} + \frac{(y + 1)^2}{4} = 1$$

### 2. Center and Semiaxis Lengths

**Mechanism Used:** Read the shift coordinates (h, k) and semiaxis denominators a^2 and b^2 directly from the canonical equation.

* **Center:** Matching (x - 2)^2 and (y - (-1))^2 gives:

$$C = (h, k) = (2, -1)$$

* **Horizontal semiaxis length (semi-major axis along the x-direction):**

$$a^2 = 9 \implies a = 3$$

* **Vertical semiaxis length (semi-minor axis along the y-direction):**

$$b^2 = 4 \implies b = 2$$

*(This gives vertices at (2 - 3, -1) = (-1, -1) and (2 + 3, -1


<img width="404" height="247" alt="image" src="https://github.com/user-attachments/assets/102c51c3-fabe-4b48-a45a-a97de3f20c99" />
