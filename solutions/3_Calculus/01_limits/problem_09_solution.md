## Question

Exercise 9. One-Sided Limits and an Asymptote
Analyze the left-hand and right-hand limits of

$$
f(x) = \frac{1}{x - 2}
$$

as x approaches 2. Does the two-sided limit exist? Interpret the result on a sketch of the graph and identify the vertical asymptote.

## Solution

### 1. Analysis of the One-Sided Limits

The function $f(x) = \frac{1}{x - 2}$ has numerator $1$ (a positive constant) and denominator $x - 2$, which approaches $0$ as $x$ approaches $2$. The sign of the denominator determines the sign of the quotient on each side of $x = 2$:

#### Left-Hand Limit ($x \to 2^-$)

* When $x$ approaches $2$ from the left ($x$ is strictly less than $2$), the difference $x - 2$ is negative and approaches $0$ through negative values ($x - 2 \to 0^-$).
* Dividing the positive constant $1$ by a tiny negative number produces a negative number of arbitrarily large magnitude:

$$
\lim_{x \to 2^-} \frac{1}{x - 2} = -\infty
$$

#### Right-Hand Limit ($x \to 2^+$)

* When $x$ approaches $2$ from the right ($x$ is strictly greater than $2$), the difference $x - 2$ is positive and approaches $0$ through positive values ($x - 2 \to 0^+$).
* Dividing the positive constant $1$ by a tiny positive number produces a positive number of arbitrarily large magnitude:

$$
\lim_{x \to 2^+} \frac{1}{x - 2} = +\infty
$$

### 2. Existence of the Two-Sided Limit

**No, the two-sided limit does not exist.**

* A two-sided limit $\lim_{x \to 2} f(x)$ exists only if both one-sided limits exist as the **same finite real number**.
* Here, neither one-sided limit is finite, and moreover the two sides diverge in opposite directions ($-\infty$ on the left versus $+\infty$ on the right). Therefore:

$$
\lim_{x \to 2} \frac{1}{x - 2} \text{ does not exist.}
$$

### 3. Vertical Asymptote and Graphical Interpretation

* **Vertical Asymptote:** Because at least one (here both) of the one-sided limits at $x = 2$ is infinite, the vertical line **$x = 2$** is a vertical asymptote of the graph of $f(x) = \frac{1}{x - 2}$.
* **Graphical Interpretation:**
  * The graph is a rectangular hyperbola shifted $2$ units to the right from $y = \frac{1}{x}$.
  * To the left of $x = 2$ ($x$ strictly less than $2$), the curve lies below the x-axis ($y$ strictly less than $0$) and plunges steeply downward along the left side of the dashed line $x = 2$.
  * To the right of $x = 2$ ($x$ strictly greater than $2$), the curve lies above the x-axis ($y$ strictly greater than $0$) and shoots steeply upward along the right side of the dashed line $x = 2$.
  * As $x \to \pm\infty$, $f(x) \to 0$, so the x-axis ($y = 0$) acts as a horizontal asymptote, and the y-intercept occurs at $f(0) = -\frac{1}{2}$.

### 4. Task-Specific Sketch (`exercise9_asymptote.svg`)

```svg
<svg xmlns="[http://www.w3.org/2000/svg](http://www.w3.org/2000/svg)" viewBox="0 0 640 460" width="640" height="460" style="background-color: #ffffff; font-family: Arial, Helvetica, sans-serif;">
  <!-- Grid lines (1 unit = 45px, origin at 230, 230) -->
  <g stroke="#e5e7eb" stroke-width="1">
    <!-- Vertical grid lines (x from -4 to 8) -->
    <line x1="50" y1="35" x2="50" y2="425" />
    <line x1="95" y1="35" x2="95" y2="425" />
    <line x1="140" y1="35" x2="140" y2="425" />
    <line x1="185" y1="35" x2="185" y2="425" />
    <line x1="275" y1="35" x2="275" y2="425" />
    <line x1="320" y1="35" x2="320" y2="425" />
    <line x1="365" y1="35" x2="365" y2="425" />
    <line x1="410" y1="35" x2="410" y2="425" />
    <line x1="455" y1="35" x2="455" y2="425" />
    <line x1="500" y1="35" x2="500" y2="425" />
    <line x1="545" y1="35" x2="545" y2="425" />
    <line x1="590" y1="35" x2="590" y2="425" />
    <!-- Horizontal grid lines (y from -4 to 4) -->
    <line x1="50" y1="50" x2="590" y2="50" />
    <line x1="50" y1="95" x2="590" y2="95" />
    <line x1="50" y1="140" x2="590" y2="140" />
    <line x1="50" y1="185" x2="590" y2="185" />
    <line x1="50" y1="275" x2="590" y2="275" />
    <line x1="50" y1="320" x2="590" y2="320" />
    <line x1="50" y1="365" x2="590" y2="365" />
    <line x1="50" y1="410" x2="590" y2="410" />
  </g>

  <!-- Title -->
  <text x="320" y="24" text-anchor="middle" font-size="17" font-weight="bold" fill="#111827">
    Graph of f(x) = 1 / (x − 2) and Vertical Asymptote x = 2
  </text>

  <!-- Coordinate Axes (Origin at 230, 230) -->
  <g stroke="#374151" stroke-width="2">
    <!-- x-axis -->
    <line x1="45" y1="230" x2="600" y2="230" />
    <polygon points="600,230 590,225 590,235" fill="#374151" />
    <!-- y-axis -->
    <line x1="230" y1="430" x2="230" y2="40" />
    <polygon points="230,40 225,50 235,50" fill="#374151" />
  </g>
  <text x="608" y="235" font-size="16" font-weight="bold" font-style="italic" fill="#111827">x</text>
  <text x="238" y="48" font-size="16" font-weight="bold" font-style="italic" fill="#111827">y</text>
  <text x="222" y="246" text-anchor="end" font-size="12" fill="#4b5563">0</text>

  <!-- Vertical Asymptote x = 2 -> px x = 230 + 2*45 = 320 -->
  <line x1="320" y1="42" x2="320" y2="425" stroke="#dc2626" stroke-width="2.5" stroke-dasharray="7,5" />
  <text x="328" y="64" font-size="14" font-weight="bold" fill="#dc2626">Vertical Asymptote: x = 2</text>

  <!-- Right Branch (x > 2): exact points (2+t, 1/t) mapped to (320 + 45t, 230 - 45/t) -->
  <!-- t = 0.25 -> (331.25, 50); t = 0.5 -> (342.5, 140); t = 1 -> (365, 185); t = 2 -> (410, 207.5); t = 4 -> (500, 218.75); t = 6 -> (590, 222.5) -->
  <path d="M 331.25 50 L 333.5 80 L 338.0 117.5 L 342.5 140 L 350.0 162.5 L 365.0 185 L 387.5 200 L 410.0 207.5 L 455.0 215 L 500.0 218.75 L 545.0 221 L 590.0 222.5"
        fill="none" stroke="#1d4ed8" stroke-width="3.2" stroke-linejoin="round" />

  <!-- Left Branch (x < 2): exact points (2-t, -1/t) mapped to (320 - 45t, 230 + 45/t) -->
  <!-- t = 0.25 -> (308.75, 410); t = 0.5 -> (297.5, 320); t = 1 -> (275, 275); t = 2 -> (230, 252.5); t = 4 -> (140, 241.25); t = 6 -> (50, 237.5) -->
  <path d="M 308.75 410 L 306.5 380 L 302.0 342.5 L 297.5 320 L 290.0 297.5 L 275.0 275 L 252.5 260 L 230.0 252.5 L 185.0 245 L 140.0 241.25 L 95.0 239 L 50.0 237.5"
        fill="none" stroke="#1d4ed8" stroke-width="3.2" stroke-linejoin="round" />

  <!-- Guide Points -->
  <!-- (3, 1) -> (365, 185) -->
  <circle cx="365" cy="185" r="5" fill="#059669" />
  <text x="373" y="180" font-size="12.5" font-weight="bold" fill="#059669">(3, 1)</text>

  <!-- (1, -1) -> (275, 275) -->
  <circle cx="275" cy="275" r="5" fill="#059669" />
  <text x="267" y="290" text-anchor="end" font-size="12.5" font-weight="bold" fill="#059669">(1, −1)</text>

  <!-- y-intercept (0, -0.5) -> (230, 252.5) -->
  <circle cx="230" cy="252.5" r="4.5" fill="#7c3aed" />
  <text x="222" y="268" text-anchor="end" font-size="12" font-weight="bold" fill="#7c3aed">(0, −1/2)</text>

  <!-- One-Sided Limit Labels -->
  <text x="342" y="96" font-size="13" font-weight="bold" fill="#1d4ed8">x → 2⁺ : f(x) → +∞</text>
  <text x="298" y="395" text-anchor="end" font-size="13" font-weight="bold" fill="#1d4ed8">x → 2⁻ : f(x) → −∞</text>
  <text x="585" y="212" text-anchor="end" font-size="12" fill="#4b5563">Horizontal asymptote: y = 0</text>
</svg>
