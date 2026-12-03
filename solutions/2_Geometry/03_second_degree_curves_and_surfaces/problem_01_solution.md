## Question

Exercise 1. Recognizing Curves from Canonical Form
Recognize the curves

$$
x^2 + y^2 = 9, \quad \frac{x^2}{16} + \frac{y^2}{9} = 1, \quad y^2 = 8x, \quad \frac{x^2}{9} - \frac{y^2}{4} = 1.
$$

For each one, identify the most important features and make a sketch. Explain which parts of the equation let you recognize the type of curve.

## Solution

### 1. Curve 1: Circle

$$
x^2 + y^2 = 9
$$

**How to Recognize It:** Both $x^2$ and $y^2$ appear with a **plus sign** between them and **equal coefficients** ($1$ and $1$), matching the canonical circle equation $x^2 + y^2 = r^2$ with $r^2 = 9$.

**Important Features:**

* **Center:** $(0, 0)$
* **Radius:** $r = \sqrt{9} = 3$
* **Axis intercepts:** $(\pm 3, 0)$ and $(0, \pm 3)$

**Verification Check:** Substitute $(3, 0)$ and $(0, -3)$ into $x^2 + y^2 = 9$: $3^2 + 0^2 = 9$ and $0^2 + (-3)^2 = 9$.

**Sketch Description:** Draw a round closed loop centered at the origin $(0, 0)$ passing cleanly through $(3, 0)$, $(0, 3)$, $(-3, 0)$, and $(0, -3)$.

### 2. Curve 2: Ellipse

$$
\frac{x^2}{16} + \frac{y^2}{9} = 1
$$

**How to Recognize It:** Both $x^2$ and $y^2$ appear with a **plus sign** between them, but they have **different positive denominators** ($a^2 = 16$ and $b^2 = 9$), matching the canonical horizontal ellipse equation $\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1$ with $a > b > 0$.

**Important Features:**

* **Center:** $(0, 0)$
* **Semi-major axis (along the x-axis):** $a = \sqrt{16} = 4$, giving vertices at $(\pm 4, 0)$
* **Semi-minor axis (along the y-axis):** $b = \sqrt{9} = 3$, giving co-vertices at $(0, \pm 3)$
* **Focal distance and foci:** $c = \sqrt{a^2 - b^2} = \sqrt{16 - 9} = \sqrt{7}$, giving foci at $(\pm \sqrt{7}, 0)$

**Verification Check:** At vertex $(4, 0)$, $\frac{4^2}{16} + \frac{0^2}{9} = 1$; at co-vertex $(0, 3)$, $\frac{0^2}{16} + \frac{3^2}{9} = 1$.

**Sketch Description:** Draw a smooth oval centered at $(0, 0)$ that is wider horizontally than vertically, crossing the x-axis at $(-4, 0)$ and $(4, 0)$ and the y-axis at $(0, -3)$ and $(0, 3)$, with the two foci inside on the x-axis at $(-\sqrt{7}, 0)$ and $(\sqrt{7}, 0)$.

### 3. Curve 3: Parabola

$$
y^2 = 8x
$$

**How to Recognize It:** **Only one variable is squared** ($y^2$) while the other variable is linear ($x$), matching the canonical horizontal parabola equation $y^2 = 4px$ with $4p = 8$.

**Important Features:**

* **Vertex:** $(0, 0)$
* **Axis of symmetry:** The x-axis ($y = 0$)
* **Focal parameter:** $4p = 8 \implies p = 2 > 0$ (opens to the right)
* **Focus:** $(p, 0) = (2, 0)$
* **Directrix:** $x = -p \implies x = -2$

**Verification Check:** When $x = 2$, $y^2 = 8(2) = 16 \implies y = \pm 4$, so the points $(2, 4)$ and $(2, -4)$ lie on the curve.

**Sketch Description:** Draw a U-shaped curve opening to the right with its turning point (vertex) at $(0, 0)$, passing through $(2, 4)$ and $(2, -4)$, wrapping around the focus at $(2, 0)$, with the vertical directrix line $x = -2$ drawn behind the vertex.

### 4. Curve 4: Hyperbola

$$
\frac{x^2}{9} - \frac{y^2}{4} = 1
$$

**How to Recognize It:** Both $x^2$ and $y^2$ appear, separated by a **minus sign**, matching the canonical horizontal hyperbola equation $\frac{x^2}{a^2} - \frac{y^2}{b^2} = 1$ with $a^2 = 9$ and $b^2 = 4$.

**Important Features:**

* **Center:** $(0, 0)$
* **Transverse axis and vertices:** Since the $x^2$ term is positive, the branches open left and right along the x-axis with $a = \sqrt{9} = 3$, giving vertices at $(\pm 3, 0)$
* **Conjugate parameter:** $b = \sqrt{4} = 2$
* **Focal distance and foci:** $c = \sqrt{a^2 + b^2} = \sqrt{9 + 4} = \sqrt{13}$, giving foci at $(\pm \sqrt{13}, 0)$
* **Asymptotes:** $y = \pm \frac{b}{a}x = \pm \frac{2}{3}x$

**Verification Check:** At vertices $(\pm 3, 0)$, $\frac{(\pm 3)^2}{9} - \frac{0^2}{4} = 1 - 0 = 1$.

**Sketch Description:** Draw two dashed diagonal asymptote lines $y = \frac{2}{3}x$ and $y = -\frac{2}{3}x$ crossing at $(0, 0)$. Then draw two separate open branches facing left and right: the right branch turns at vertex $(3, 0)$ and approaches the asymptotes as $x$ grows, while the left branch turns at vertex $(-3, 0)$ and approaches the asymptotes as $x$ decreases, with foci at $(-\sqrt{13}, 0)$ and $(\sqrt{13}, 0)$.

### 5. Summary Comparison of Quadratic Terms

* **Same sign, equal coefficients ($x^2 + y^2$):** Circle (constant distance $r$ from the center).
* **Same sign, unequal coefficients ($\frac{x^2}{a^2} + \frac{y^2}{b^2}$):** Ellipse (stretched circle along the coordinate axes).
* **One squared term, one linear term ($y^2 = 4px$):** Parabola (single open U-shape symmetric about one axis).
* **Opposite signs ($\frac{x^2}{a^2} - \frac{y^2}{b^2}$):** Hyperbola (two separate branches bounded by straight asymptotes).


* <img width="2048" height="1165" alt="image" src="https://github.com/user-attachments/assets/a99484fb-3041-4994-ab0b-a102f77f7789" />
