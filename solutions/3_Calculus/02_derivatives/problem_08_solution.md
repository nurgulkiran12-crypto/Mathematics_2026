## Question

Problem 8. Two Exponential Functions
For

$$
f(x) = e^{2x - 3} + 5^x
$$

compute the derivative. Explain why the factor $2$ appears in the first term and why $\ln 5$ appears in the second.

## Solution

### 1. Computing the Derivative $f'(x)$

The function $f(x) = e^{2x - 3} + 5^x$ is the sum of two exponential terms with different bases and exponents. By the **Sum Rule**, we differentiate each term separately:

$$
f'(x) = \frac{d}{dx}\left(e^{2x - 3}\right) + \frac{d}{dx}\left(5^x\right)
$$

#### First Term: $\frac{d}{dx}\left(e^{2x - 3}\right)$

This is a composite function with outer function $g(u) = e^u$ (where $g'(u) = e^u$) and inner function $u(x) = 2x - 3$ (where $u'(x) = 2$). Applying the **Chain Rule**:

$$
\frac{d}{dx}\left(e^{2x - 3}\right) = e^{2x - 3} \cdot \frac{d}{dx}(2x - 3) = 2e^{2x - 3}
$$

#### Second Term: $\frac{d}{dx}\left(5^x\right)$

This is an exponential function with constant base $a = 5 > 0$ ($a \neq 1$). Applying the **General Exponential Rule** $\frac{d}{dx}(a^x) = a^x \ln a$:

$$
\frac{d}{dx}\left(5^x\right) = 5^x \ln 5
$$

#### Combined Derivative

Adding the two results gives:

$$
f'(x) = 2e^{2x - 3} + 5^x \ln 5
$$

---

### 2. Why the Factor $2$ Appears in the First Term

* **Chain Rule (Inner Derivative Factor):** In $e^{2x - 3}$, the exponent is not simply $x$, but the linear function $u(x) = 2x - 3$, which increases twice as fast as $x$ ($\frac{du}{dx} = 2$). By the Chain Rule, $\frac{d}{dx}[e^{u(x)}] = e^{u(x)} \cdot u'(x)$, so multiplying by $u'(x) = 2$ brings out the factor $2$.
* **Alternative Algebraic View (Constant Multiple Rule):** Using exponent laws, $e^{2x - 3} = e^{-3} \cdot (e^2)^x$. Differentiating with respect to $x$ gives $e^{-3} \cdot (e^2)^x \ln(e^2) = e^{2x - 3} \cdot 2 = 2e^{2x - 3}$, which independently confirms the factor of $2$.

---

### 3. Why the Factor $\ln 5$ Appears in the Second Term

* **Rewriting Base $5$ in Natural Base $e$:** Only the natural exponential $e^x$ has itself as its derivative ($\frac{d}{dx}(e^x) = e^x$). To differentiate $5^x$, rewrite $5$ as $e^{\ln 5}$:

$$
5^x = \left(e^{\ln 5}\right)^x = e^{(\ln 5)x}
$$

Now $5^x$ is a natural exponential with inner linear function $v(x) = (\ln 5)x$, whose derivative is $v'(x) = \ln 5$. Applying the **Chain Rule** yields:

$$
\frac{d}{dx}\left(5^x\right) = \frac{d}{dx}\left(e^{(\ln 5)x}\right) = e^{(\ln 5)x} \cdot \ln 5 = 5^x \ln 5
$$

* **Rate-of-Change Meaning (Scaling Factor):** At $x = 0$, the slope of $y = 5^x$ is $5^0 \ln 5 = \ln 5 \approx 1.6094$. Because base $5$ is larger than $e \approx 2.7183$, $5^x$ grows steeper than $e^x$ at $x = 0$, and $\ln 5 > 1$ is the exact conversion constant that scales the growth rate from base $e$ to base $5$.

---

### 4. Sign and Simple Verification at $x = 0$

Since $e^{2x - 3} > 0$, $5^x > 0$, and $\ln 5 \approx 1.6094 > 0$ for all $x \in \mathbb{R}$, we have $f'(x) > 0$ everywhere—so $f(x)$ is strictly increasing on all of $\mathbb{R}$. At $x = 0$:

$$
f'(0) = 2e^{-3} + 5^0 \ln 5 = \frac{2}{e^3} + \ln 5 \approx 0.0996 + 1.6094 = 1.7090
$$

Checking with the symmetric difference quotient at $h = 0.001$:

$$
\frac{f(0.001) - f(-0.001)}{0.002} = \frac{(e^{-2.998} + 5^{0.001}) - (e^{-3.002} + 5^{-0.001})}{0.002} \approx \frac{0.003418}{0.002} = 1.7090
$$
