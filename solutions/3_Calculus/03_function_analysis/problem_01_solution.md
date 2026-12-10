## Question

Problem 1. A Cubic Polynomial
Analyze the monotonicity and extrema of

$$
f(x) = x^3 - 3x^2 + 2.
$$

Sketch the graph based on the results and mark the critical points.

## Solution

### 1. Domain and First Derivative

Because $f(x) = x^3 - 3x^2 + 2$ is a polynomial, it is defined, continuous, and infinitely differentiable across the entire real line $\mathbb{R}$.

Differentiate $f(x)$ term-by-term using the **Sum/Difference Rule**, **Constant Multiple Rule**, **Power Rule**, and **Constant Rule**:

$$
f'(x) = \frac{d}{dx}(x^3) - 3\frac{d}{dx}(x^2) + \frac{d}{dx}(2) = 3x^2 - 6x
$$

Factor out the common factor $3x$ to analyze the roots and sign of $f'(x)$ cleanly:

$$
f'(x) = 3x(x - 2)
$$

---

### 2. Critical Points

Critical points occur where $f'(x) = 0$ or $f'(x)$ is undefined. Since $f'(x)$ is a polynomial, it is defined everywhere, so we solve $f'(x) = 0$:

$$
3x(x - 2) = 0 \implies x = 0 \quad \text{or} \quad x = 2
$$

Evaluate $f(x)$ at each critical number to find the corresponding points on the graph:

* **At $x = 0$:**
  $$f(0) = (0)^3 - 3(0)^2 + 2 = 2 \implies \text{Critical point } (0, 2)$$
* **At $x = 2$:**
  $$f(2) = (2)^3 - 3(2)^2 + 2 = 8 - 12 + 2 = -2 \implies \text{Critical point } (2, -2)$$

---

### 3. Monotonicity and First Derivative Sign Analysis

The critical numbers $x = 0$ and $x = 2$ partition $\mathbb{R}$ into three open intervals: $(-\infty, 0)$, $(0, 2)$, and $(2, +\infty)$. Because $f'(x) = 3x(x - 2)$ is an upward-opening parabola with roots at $0$ and $2$, we determine its sign on each interval:

| Interval | Test Point $x_0$ | Sign of $3x$ | Sign of $(x - 2)$ | Sign of $f'(x) = 3x(x - 2)$ | Monotonicity of $f(x)$ |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **$(-\infty, 0)$** | $x_0 = -1$ | Negative ($-3$) | Negative ($-3$) | **Positive ($f'(x) > 0$)** | **Strictly increasing** |
| **$(0, 2)$** | $x_0 = 1$ | Positive ($+3$) | Negative ($-1$) | **Negative ($f'(x) < 0$)** | **Strictly decreasing** |
| **$(2, +\infty)$** | $x_0 = 3$ | Positive ($+9$) | Positive ($+1$) | **Positive ($f'(x) > 0$)** | **Strictly increasing** |

* **Summary of Monotonicity:**
  * $f(x)$ is **strictly increasing** on $(-\infty, 0]$ and on $[2, +\infty)$.
  * $f(x)$ is **strictly decreasing** on $[0, 2]$.

---

### 4. Local and Global Extrema

Apply the **First Derivative Test** at each critical point (and verify with the **Second Derivative Test**, $f''(x) = 6x - 6$):

1. **Local Maximum at $(0, 2)$:**
   * **First Derivative Test:** $f'(x)$ changes sign from **positive** on $(-\infty, 0)$ to **negative** on $(0, 2)$, so $f$ rises up to $(0, 2)$ and falls immediately afterward.
   * **Second Derivative Check:** $f''(0) = 6(0) - 6 = -6 < 0$ (concave down), confirming a **local maximum** of $f_{\text{max}} = 2$ at $x = 0$.
2. **Local Minimum at $(2, -2)$:**
   * **First Derivative Test:** $f'(x)$ changes sign from **negative** on $(0, 2)$ to **positive** on $(2, +\infty)$, so $f$ falls down to $(2, -2)$ and rises immediately afterward.
   * **Second Derivative Check:** $f''(2) = 6(2) - 6 = +6 > 0$ (concave up), confirming a **local minimum** of $f_{\text{min}} = -2$ at $x = 2$.
3. **Global Extrema:** Because $\lim_{x \to +\infty} (x^3 - 3x^2 + 2) = +\infty$ and $\lim_{x \to -\infty} (x^3 - 3x^2 + 2) = -\infty$, the function $f(x)$ has **no global maximum** and **no global minimum** on $\mathbb{R}$.

*(Note: Setting $f''(x) = 6x - 6 = 0$ also locates the inflection point at $x = 1$, $f(1) = 0$, where the curve switches from concave down to concave up.)*

---

### 5. Additional Key Intercepts and End Behavior for the Sketch

* **y-intercept:** $(0, 2)$ (also the local maximum).
* **x-intercepts ($f(x) = 0$):** Factoring $x^3 - 3x^2 + 2 = (x - 1)(x^2 - 2x - 2) = 0$ gives three exact roots:
  * $x = 1 \implies (1, 0)$ (also the inflection point),
  * $x = 1 - \sqrt{3} \approx -0.732 \implies (1 - \sqrt{3}, 0)$,
  * $x = 1 + \sqrt{3} \approx 2.732 \implies (1 + \sqrt{3}, 0)$.
* **End behavior:** $\lim_{x \to -\infty} f(x) = -\infty$ and $\lim_{x \to +\infty} f(x) = +\infty$.

---

### 6. Sketch of the Graph (`problem01_cubic_extrema.svg`)

Save the following valid SVG file as `problem01_cubic_extrema.svg` in the same folder as your Markdown file and embed it via `![Graph of f(x) = x^3 - 3x^2 + 2](problem01_cubic_extrema.svg)`:

```xml
<svg xmlns="[http://www.w3.org/2000/svg](http://www.w3.org/2000/svg)" viewBox="0 0 760 440" width="760" height="440" style="background-color: #ffffff; font-family: Arial, Helvetica, sans-serif;">
  <!-- Title -->
  <text x="380" y="28" text-anchor="middle" font-size="16.5" font-weight="bold" fill="#111827">
    Graph of f(x) = x³ − 3x² + 2 with Critical Points and Monotonicity
  </text>

  <!-- Coordinate System: Origin at (330, 225), x-scale: 1 unit = 75px, y-scale: 1 unit = 45px -->
  <!-- Light Grid Lines -->
  <g stroke="#e5e7eb" stroke-width="1">
    <!-- Vertical grid lines: x = -2..4 -->
    <line x1="180" y1="55" x2="180" y2="395" />
    <line x1="255" y1="55" x2="255" y2="395" />
    <line x1="405" y1="55" x2="405" y2="395" />
    <line x1="480" y1="55" x2="480" y2="395" />
    <line x1="555" y1="55" x2="555" y2="395" />
    <line x1="630" y1="55" x2="630" y2="395" />
    <!-- Horizontal grid lines: y = -3..3 -->
    <line x1="120" y1="90" x2="675" y2="90" />
    <line x1="120" y1="135" x2="675" y2="135" />
    <line x1="120" y1="180" x2="675" y2="180" />
    <line x1="120" y1="270" x2="675" y2="270" />
    <line x1="120" y1="315" x2="675" y2="315" />
    <line x1="120" y1="360" x2="675" y2="360" />
  </g>

  <!-- Monotonicity Region Shading / Top Strip -->
  <rect x="130" y="44" width="200" height="22" rx="4" fill="#dcfce7" />
  <text x="230" y="59" text-anchor="middle" font-size="11.5" font-weight="bold" fill="#166534">f'(x) &gt; 0 (Increasing)</text>

  <rect x="330" y="44" width="150" height="22" rx="4" fill="#fee2e2" />
  <text x="405" y="59" text-anchor="middle" font-size="11.5" font-weight="bold" fill="#991b1b">f'(x) &lt; 0 (Decreasing)</text>

  <rect x="480" y="44" width="190" height="22" rx="4" fill="#dcfce7" />
  <text x="575" y="59" text-anchor="middle" font-size="11.5" font-weight="bold" fill="#166534">f'(x) &gt; 0 (Increasing)</text>

  <!-- Vertical Dashed Guides at Critical Numbers x = 0 and x = 2 -->
  <line x1="480" y1="70" x2="480" y2="315" stroke="#9ca3af" stroke-width="1.4" stroke-dasharray="5,4" />

  <!-- Axes -->
  <g stroke="#374151" stroke-width="1.8">
    <line x1="115" y1="225" x2="682" y2="225" />
    <polygon points="682,225 673,221 673,229" fill="#374151" />
    <line x1="330" y1="402" x2="330" y2="70" />
    <polygon points="330,70 326,79 334,79" fill="#374151" />
  </g>
  <text x="690" y="229" font-size="14" font-weight="bold" font-style="italic" fill="#111827">x</text>
  <text x="338" y="78" font-size="14" font-weight="bold" font-style="italic" fill="#111827">y</text>

  <!-- Axis Tick Labels -->
  <text x="180" y="242" text-anchor="middle" font-size="11.5" fill="#4b5563">−2</text>
  <text x="255" y="242" text-anchor="middle" font-size="11.5" fill="#4b5563">−1</text>
  <text x="320" y="242" text-anchor="end" font-size="11.5" fill="#4b5563">0</text>
  <text x="405" y="242" text-anchor="middle" font-size="11.5" fill="#4b5563">1</text>
  <text x="480" y="242" text-anchor="middle" font-size="11.5" font-weight="bold" fill="#dc2626">2</text>
  <text x="555" y="242" text-anchor="middle" font-size="11.5" fill="#4b5563">3</text>
  <text x="630" y="242" text-anchor="middle" font-size="11.5" fill="#4b5563">4</text>

  <text x="321" y="94" text-anchor="end" font-size="11.5" fill="#4b5563">3</text>
  <text x="321" y="139" text-anchor="end" font-size="11.5" font-weight="bold" fill="#dc2626">2</text>
  <text x="321" y="184" text-anchor="end" font-size="11.5" fill="#4b5563">1</text>
  <text x="321" y="274" text-anchor="end" font-size="11.5" fill="#4b5563">−1</text>
  <text x="321" y="319" text-anchor="end" font-size="11.5" font-weight="bold" fill="#dc2626">−2</text>
  <text x="321" y="364" text-anchor="end" font-size="11.5" fill="#4b5563">−3</text>

  <!-- Horizontal Tangent Segments at Critical Points -->
  <!-- At (0, 2) -> px = 330, py = 135 -->
  <line x1="275" y1="135" x2="385" y2="135" stroke="#dc2626" stroke-width="2" stroke-dasharray="5,3" />
  <!-- At (2, -2) -> px = 480, py = 315 -->
  <line x1="425" y1="315" x2="535" y2="315" stroke="#dc2626" stroke-width="2" stroke-dasharray="5,3" />

  <!-- Cubic Curve f(x) = x^3 - 3x^2 + 2 -->
  <!-- Sampled points (x, y) -> (330 + 75x, 225 - 45y):
       x=-1.15 -> y=-3.49 -> (243.75, 382.0)
       x=-1.0  -> y=-2.00 -> (255.0, 315.0)
       x=-0.732-> y=0.00  -> (275.1, 225.0)
       x=-0.5  -> y=1.125 -> (292.5, 174.4)
       x=0.0   -> y=2.00  -> (330.0, 135.0)
       x=0.5   -> y=1.375 -> (367.5, 163.1)
       x=1.0   -> y=0.00  -> (405.0, 225.0)
       x=1.5   -> y=-1.375-> (442.5, 286.9)
       x=2.0   -> y=-2.00 -> (480.0, 315.0)
       x=2.5   -> y=-1.125-> (517.5, 275.6)
       x=2.732 -> y=0.00  -> (534.9, 225.0)
       x=3.0   -> y=2.00  -> (555.0, 135.0)
       x=3.15  -> y=3.49  -> (566.25, 68.0)
  -->
  <polyline
    fill="none"
    stroke="#1d4ed8"
    stroke-width="3"
    stroke-linecap="round"
    stroke-linejoin="round"
    points="243.8,382.0 255.0,315.0 265.0,265.6 275.1,225.0 292.5,174.4 311.25,145.5 330.0,135.0 348.75,145.5 367.5,163.1 386.25,192.0 405.0,225.0 423.75,258.0 442.5,286.9 461.25,304.5 480.0,315.0 498.75,304.5 517.5,275.6 534.9,225.0 545.0,184.4 555.0,135.0 566.3,68.0"
  />

  <!-- x-intercepts and Inflection Point -->
  <circle cx="275.1" cy="225" r="4" fill="#6b7280" />
  <text x="267" y="216" text-anchor="end" font-size="11" fill="#4b5563">(1 − √3, 0)</text>

  <circle cx="405" cy="225" r="4.5" fill="#059669" />
  <text x="413" y="216" font-size="11" font-weight="bold" fill="#059669">Inflection (1, 0)</text>

  <circle cx="534.9" cy="225" r="4" fill="#6b7280" />
  <text x="543" y="216" font-size="11" fill="#4b5563">(1 + √3, 0)</text>

  <!-- Marked Critical Points -->
  <!-- Local Maximum (0, 2) -->
  <circle cx="330" cy="135" r="6" fill="#dc2626" stroke="#ffffff" stroke-width="2" />
  <text x="330" y="114" text-anchor="middle" font-size="12.5" font-weight="bold" fill="#dc2626">
    Local Max: (0, 2), f'(0) = 0
  </text>

  <!-- Local Minimum (2, -2) -->
  <circle cx="480" cy="315" r="6" fill="#dc2626" stroke="#ffffff" stroke-width="2" />
  <text x="480" y="342" text-anchor="middle" font-size="12.5" font-weight="bold" fill="#dc2626">
    Local Min: (2, −2), f'(2) = 0
  </text>

  <!-- Bottom Caption -->
  <text x="380" y="424" text-anchor="middle" font-size="11.5" fill="#374151">
    Dashed red segments show horizontal tangents (slope 0) at the two critical points (0, 2) and (2, −2).
  </text>
</svg>
