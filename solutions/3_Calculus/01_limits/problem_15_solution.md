## Question

Exercise 15. Observation Versus Proof
Choose one sequence and one function from this set. For the sequence, compute several values for increasingly large n. For the function, prepare a table of values with arguments approaching the limit point from the left and right. Sketch the behavior of both objects.

Compare the observation with the analytical result and explain why a finite number of calculations or a sketch does not constitute a proof that the limit exists.

## Solution

### 1. Chosen Sequence and Numerical Observation (From Exercise 1)

Choose the rational sequence from Exercise 1:

$$
a_n = \frac{4n^2 - 3n + 1}{2n^2 + 5n - 7}
$$

#### Table of Values for Increasingly Large n

| $n$ | Exact Fraction | Decimal Approximation | Distance to Analytical Limit $|a_n - 2|$ |
| :--- | :--- | :--- | :--- |
| $5$ | $\frac{100 - 15 + 1}{50 + 25 - 7} = \frac{86}{68}$ | $1.264706$ | $0.735294$ |
| $10$ | $\frac{400 - 30 + 1}{200 + 50 - 7} = \frac{371}{243}$ | $1.526749$ | $0.473251$ |
| $100$ | $\frac{39\,701}{20\,493}$ | $1.937296$ | $0.062704$ |
| $1\,000$ | $\frac{3\,997\,001}{2\,004\,993}$ | $1.993524$ | $0.006476$ |
| $10\,000$ | $\frac{399\,970\,001}{200\,049\,993}$ | $1.999350$ | $0.000650$ |

* **Numerical Observation:** As $n$ grows by powers of $10$, the sequence values $a_n$ climb steadily toward $2$ from below, and the error $|a_n - 2|$ shrinks roughly by a factor of $10$ at each step (behaving like $\frac{6.5}{n}$).

---

### 2. Chosen Function and Numerical Observation (From Exercise 7)

Choose the rational function with a removable discontinuity at $x = 3$ from Exercise 7:

$$
f(x) = \frac{x^2 - 4x + 3}{x - 3} \quad (x \neq 3)
$$

#### Table of Values Approaching $x = 3$ from the Left and Right

| Approach Side | $x$ | Numerator $x^2 - 4x + 3$ | Denominator $x - 3$ | $f(x)$ |
| :--- | :--- | :--- | :--- | :--- |
| **Left ($x \to 3^-$)** | $2.9$ | $-0.19$ | $-0.1$ | $1.9000$ |
| **Left ($x \to 3^-$)** | $2.99$ | $-0.0199$ | $-0.01$ | $1.9900$ |
| **Left ($x \to 3^-$)** | $2.999$ | $-0.001999$ | $-0.001$ | $1.9990$ |
| **Left ($x \to 3^-$)** | $2.9999$ | $-0.00019999$ | $-0.0001$ | $1.9999$ |
| **Limit Point** | **$3$** | **$0$** | **$0$** | **Undefined** |
| **Right ($x \to 3^+$)** | $3.0001$ | $0.00020001$ | $0.0001$ | $2.0001$ |
| **Right ($x \to 3^+$)** | $3.001$ | $0.002001$ | $0.001$ | $2.0010$ |
| **Right ($x \to 3^+$)** | $3.01$ | $0.0201$ | $0.01$ | $2.0100$ |
| **Right ($x \to 3^+$)** | $3.1$ | $0.21$ | $0.1$ | $2.1000$ |

* **Numerical Observation:** Both from the left ($1.9 \to 1.99 \to 1.999 \to 1.9999$) and from the right ($2.1 \to 2.01 \to 2.001 \to 2.0001$), the outputs cluster tightly around $y = 2$, even though $f(3)$ itself is undefined.

---

### 3. Comparison with the Analytical Results

1. **Sequence Comparison (Exercise 1):**
   * **Analytical Result:** Factoring out $n^2$ proved $\lim_{n \to \infty} \frac{4n^2 - 3n + 1}{2n^2 + 5n - 7} = \frac{4}{2} = 2$.
   * **Comparison:** The table confirms this exact limit visually and numerically: $a_n$ approaches the horizontal line $y = 2$ asymptotically from below without ever crossing it for large $n$.
2. **Function Comparison (Exercise 7):**
   * **Analytical Result:** Factoring $(x^2 - 4x + 3) = (x - 1)(x - 3)$ and canceling $(x - 3)$ for $x \neq 3$ proved $\lim_{x \to 3} f(x) = \lim_{x \to 3} (x - 1) = 2$.
   * **Comparison:** The table matches the line $y = x - 1$ punctured at $(3, 2)$: for every $x \neq 3$, $f(x)$ equals $x - 1$, so inputs at distance $\delta$ from $3$ produce outputs at exact distance $\delta$ from $2$.

---

### 4. Why Finite Calculations or a Sketch Do Not Constitute a Proof

1. **Infinitely Many Unchecked Inputs Remain:**
   * A limit statement ($\lim_{n \to \infty} a_n = L$ or $\lim_{x \to c} f(x) = L$) is a universal claim about **all** $n \ge N$ or **all** real numbers $x$ in an entire punctured interval $0 < |x - c| < \delta$.
   * Evaluating $5$, $10$, or even $1\,000\,000$ points leaves infinitely many indices $n$ (or infinitely many real numbers $x$ between the sampled points and the target $c$) completely unverified.
2. **Deceptive Delayed Divergence or Hidden Oscillation:**
   * **For sequences:** A sequence can appear to converge for millions of terms before diverging. For instance, $b_n = a_n + \frac{n}{10^{50}}$ matches $a_n$ to more than $40$ decimal places across the entire table above, yet $\lim_{n \to \infty} b_n = +\infty$.
   * **For functions:** Sampling a grid of points such as $x = 3 \pm 10^{-k}$ ($k = 1, 2, 3, 4$) can miss rapid oscillations occurring between sample points. For example, $g(x) = (x - 1) + \sin\left(\frac{\pi}{x - 3}\right)$ evaluates to $x - 1$ at every point $x = 3 \pm 10^{-k}$ (because $\sin(\pm 10^k \pi) = 0$), producing the **exact same table** as above while actually oscillating between $1$ and $3$ and having **no limit** at $x = 3$.
3. **Finite Resolution of Graphs and Floating-Point Arithmetic:**
   * Any hand-drawn or computer-generated sketch has finite pixel or ink thickness; it cannot resolve behavior inside arbitrarily tiny neighborhoods around $x = 3$ or beyond the right edge of the axes as $n \to \infty$, nor can it visually distinguish a single missing point (open circle at $(3, 2)$) from a filled point without symbolic proof.
   * Similarly, finite-precision calculators suffer from catastrophic cancellation near $0/0$ (as $x \to 3$, both $x^2 - 4x + 3$ and $x - 3$ lose significant digits). Only an algebraic transformation and limit laws guarantee that the limit exists and equals $2$.

---

### 5. Task-Specific Sketches (`exercise15_observation_vs_proof.svg`)

```svg
<svg xmlns="[http://www.w3.org/2000/svg](http://www.w3.org/2000/svg)" viewBox="0 0 880 420" width="880" height="420" style="background-color: #ffffff; font-family: Arial, Helvetica, sans-serif;">
  <!-- Outer Title -->
  <text x="440" y="26" text-anchor="middle" font-size="17" font-weight="bold" fill="#111827">
    Exercise 15: Graphical Behavior of Chosen Sequence and Function
  </text>

  <!-- Center Divider -->
  <line x1="440" y1="42" x2="440" y2="405" stroke="#d1d5db" stroke-width="2" />

  <!-- ===================================================================== -->
  <!-- LEFT PANEL: SEQUENCE a_n = (4n^2 - 3n + 1) / (2n^2 + 5n - 7)          -->
  <!-- Origin at (75, 345), x-scale: 1 unit of n = 16px, y-scale: 1 unit = 95px -->
  <!-- ===================================================================== -->
  <text x="225" y="58" text-anchor="middle" font-size="14.5" font-weight="bold" fill="#111827">
    1. Sequence: aₙ = (4n² − 3n + 1) / (2n² + 5n − 7)
  </text>

  <!-- Horizontal Limit Line y = 2 -> py = 345 - 2*95 = 155 -->
  <line x1="75" y1="155" x2="405" y2="155" stroke="#dc2626" stroke-width="2.2" stroke-dasharray="6,4" />
  <text x="402" y="146" text-anchor="end" font-size="12.5" font-weight="bold" fill="#dc2626">Limit: L = 2</text>

  <!-- y = 1 reference line -> py = 345 - 95 = 250 -->
  <line x1="75" y1="250" x2="405" y2="250" stroke="#e5e7eb" stroke-width="1.2" />

  <!-- Axes -->
  <g stroke="#374151" stroke-width="1.8">
    <line x1="65" y1="345" x2="412" y2="345" />
    <polygon points="412,345 403,341 403,349" fill="#374151" />
    <line x1="75" y1="355" x2="75" y2="85" />
    <polygon points="75,85 71,94 79,94" fill="#374151" />
  </g>
  <text x="418" y="349" font-size="13.5" font-weight="bold" font-style="italic" fill="#111827">n</text>
  <text x="82" y="92" font-size="13.5" font-weight="bold" font-style="italic" fill="#111827">aₙ</text>

  <!-- Y-axis ticks -->
  <text x="67" y="349" text-anchor="end" font-size="11.5" fill="#4b5563">0</text>
  <text x="67" y="254" text-anchor="end" font-size="11.5" fill="#4b5563">1</text>
  <text x="67" y="159" text-anchor="end" font-size="11.5" font-weight="bold" fill="#dc2626">2</text>

  <!-- Discrete points for n = 2..20: -->
  <!-- n=2: a_2 = 11/11 = 1.00 -> (107, 250) -->
  <!-- n=3: a_3 = 28/26 = 1.077 -> (123, 242.7) -->
  <!-- n=4: a_4 = 53/45 = 1.178 -> (139, 233.1) -->
  <!-- n=5: a_5 = 86/68 = 1.265 -> (155, 224.8) -->
  <!-- n=6: a_6 = 127/95 = 1.337 -> (171, 218.0) -->
  <!-- n=8: a_8 = 233/161 = 1.447 -> (203, 207.5) -->
  <!-- n=10: a_10 = 371/243 = 1.527 -> (235, 199.9) -->
  <!-- n=12: a_12 = 541/341 = 1.587 -> (267, 194.2) -->
  <!-- n=15: a_15 = 856/518 = 1.653 -> (315, 188.0) -->
  <!-- n=18: a_18 = 1243/731 = 1.700 -> (363, 183.5) -->
  <!-- n=20: a_20 = 1541/893 = 1.726 -> (395, 181.0) -->
  <g fill="#1d4ed8">
    <circle cx="107" cy="250.0" r="4" />
    <circle cx="123" cy="242.7" r="4" />
    <circle cx="139" cy="233.1" r="4" />
    <circle cx="155" cy="224.8" r="4.5" fill="#059669" />
    <circle cx="171" cy="218.0" r="4" />
    <circle cx="203" cy="207.5" r="4" />
    <circle cx="235" cy="199.9" r="4.5" fill="#059669" />
    <circle cx="267" cy="194.2" r="4" />
    <circle cx="315" cy="188.0" r="4" />
    <circle cx="363" cy="183.5" r="4" />
    <circle cx="395" cy="181.0" r="4" />
  </g>

  <!-- Point Annotations -->
  <text x="155" y="213" text-anchor="middle" font-size="11" font-weight="bold" fill="#059669">(5, 1.26)</text>
  <text x="235" y="188" text-anchor="middle" font-size="11" font-weight="bold" fill="#059669">(10, 1.53)</text>
  <text x="395" y="172" text-anchor="end" font-size="11" fill="#1d4ed8">(20, 1.73) → 2</text>

  <!-- X-axis ticks -->
  <text x="155" y="361" text-anchor="middle" font-size="11" fill="#4b5563">5</text>
  <text x="235" y="361" text-anchor="middle" font-size="11" fill="#4b5563">10</text>
  <text x="315" y="361" text-anchor="middle" font-size="11" fill="#4b5563">15</text>
  <text x="395" y="361" text-anchor="middle" font-size="11" fill="#4b5563">20</text>
  <text x="240" y="386" text-anchor="middle" font-size="11.5" fill="#374151">Discrete dots climb monotonically toward y = 2</text>

  <!-- ===================================================================== -->
  <!-- RIGHT PANEL: FUNCTION f(x) = (x^2 - 4x + 3) / (x - 3)                 -->
  <!-- Origin at (520, 295), 1 unit = 52px                                   -->
  <!-- ===================================================================== -->
  <text x="665" y="58" text-anchor="middle" font-size="14.5" font-weight="bold" fill="#111827">
    2. Function: f(x) = (x² − 4x + 3) / (x − 3), x ≠ 3
  </text>

  <!-- Grid reference lines -->
  <g stroke="#e5e7eb" stroke-width="1">
    <line x1="572" y1="85" x2="572" y2="355" />
    <line x1="624" y1="85" x2="624" y2="355" />
    <line x1="676" y1="85" x2="676" y2="355" />
    <line x1="728" y1="85" x2="728" y2="355" />
    <line x1="480" y1="243" x2="825" y2="243" />
    <line x1="480" y1="191" x2="825" y2="191" />
    <line x1="480" y1="139" x2="825" y2="139" />
  </g>

  <!-- Axes -->
  <g stroke="#374151" stroke-width="1.8">
    <line x1="475" y1="295" x2="832" y2="295" />
    <polygon points="832,295 823,291 823,299" fill="#374151" />
    <line x1="520" y1="358" x2="520" y2="82" />
    <polygon points="520,82 516,91 524,91" fill="#374151" />
  </g>
  <text x="838" y="299" font-size="13.5" font-weight="bold" font-style="italic" fill="#111827">x</text>
  <text x="527" y="89" font-size="13.5" font-weight="bold" font-style="italic" fill="#111827">y</text>

  <!-- Dashed guides to hole (3, 2) -> (520 + 3*52, 295 - 2*52) = (676, 191) -->
  <line x1="676" y1="295" x2="676" y2="191" stroke="#dc2626" stroke-width="1.8" stroke-dasharray="5,4" />
  <line x1="520" y1="191" x2="676" y2="191" stroke="#dc2626" stroke-width="1.8" stroke-dasharray="5,4" />

  <!-- Line y = x - 1 broken at hole (676, 191): -->
  <!-- Left segment: x = 0.2 -> (530.4, 336.6) up to just before (676, 191) -> (671.5, 195.5) -->
  <line x1="530.4" y1="336.6" x2="671.5" y2="195.5" stroke="#1d4ed8" stroke-width="3" />
  <!-- Right segment: just after (676, 191) -> (680.5, 186.5) up to x = 4.8 -> (769.6, 97.4) -->
  <line x1="680.5" y1="186.5" x2="769.6" y2="97.4" stroke="#1d4ed8" stroke-width="3" />

  <!-- Open circle (hole) at (3, 2) -> (676, 191) -->
  <circle cx="676" cy="191" r="6" fill="#ffffff" stroke="#dc2626" stroke-width="2.6" />
  <text x="686" y="196" font-size="12.5" font-weight="bold" fill="#dc2626">Hole at (3, 2)</text>

  <!-- Sample points approaching from left (2.5, 1.5) -> (650, 217) and right (3.5, 2.5) -> (702, 165) -->
  <circle cx="650" cy="217" r="4" fill="#059669" />
  <text x="644" y="213" text-anchor="end" font-size="11" font-weight="bold" fill="#059669">x → 3⁻</text>

  <circle cx="702" cy="165" r="4" fill="#059669" />
  <text x="708" y="162" font-size="11" font-weight="bold" fill="#059669">x → 3⁺</text>

  <!-- Axis labels -->
  <text x="572" y="311" text-anchor="middle" font-size="11" fill="#4b5563">1</text>
  <text x="624" y="311" text-anchor="middle" font-size="11" fill="#4b5563">2</text>
  <text x="676" y="311" text-anchor="middle" font-size="11.5" font-weight="bold" fill="#dc2626">3</text>
  <text x="728" y="311" text-anchor="middle" font-size="11" fill="#4b5563">4</text>

  <text x="512" y="247" text-anchor="end" font-size="11" fill="#4b5563">1</text>
  <text x="512" y="195" text-anchor="end" font-size="11.5" font-weight="bold" fill="#dc2626">2</text>
  <text x="512" y="143" text-anchor="end" font-size="11" fill="#4b5563">3</text>
  <text x="665" y="386" text-anchor="middle" font-size="11.5" fill="#374151">Both sides approach height y = 2 despite f(3) being undefined</text>
</svg>
