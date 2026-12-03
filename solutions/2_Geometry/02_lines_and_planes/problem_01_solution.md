## Question

Exercise 1. Line Through Two Points
Find the equation of the line through $A = (1, 2)$ and $B = (4, -1)$ in parametric and general form. Identify a direction vector and an example of a normal vector. Check that both points satisfy the equation you obtain.

## Solution

### 1. Identifying a Direction Vector $\mathbf{d}$

**Mechanism Used:** Displacement vector construction (head-minus-tail rule, $\mathbf{d} = \overrightarrow{AB} = B - A$) to determine the straight-line direction connecting $A = (1, 2)$ to $B = (4, -1)$:

$$
\mathbf{d} = \overrightarrow{AB} = (4 - 1, \ -1 - 2) = (3, -3)
$$

*(Note: Any non-zero scalar multiple of $(3, -3)$, such as $\mathbf{d}_{\mathrm{unit-step}} = (1, -1)$, points along the exact same line and is also a valid direction vector.)*

### 2. Writing the Parametric Form of the Line

**Mechanism Used:** Vector-parametric line equation $\mathbf{r}(t) = P_0 + t\mathbf{d}$, anchoring the line at starting point $P_0 = A = (1, 2)$ and scaling the direction vector $\mathbf{d} = (3, -3)$ by a real parameter $t \in \mathbb{R}$:

$$
(x, y) = (1, 2) + t(3, -3)
$$

Separating into individual coordinate equations gives the **parametric form**:

$$
\begin{cases}
x = 1 + 3t \\
y = 2 - 3t
\end{cases}
\quad (t \in \mathbb{R})
$$

### 3. Identifying a Normal Vector $\mathbf{n}$ and Writing the General Form

**Mechanism Used:** 2D perpendicular rotation rule—for any direction vector $\mathbf{d} = (d_1, d_2)$, rotating by $90^\circ$ produces a normal vector $\mathbf{n} = (-d_2, d_1)$ or $\mathbf{n} = (d_2, -d_1)$ satisfying $\mathbf{n} \cdot \mathbf{d} = 0$.

Using $\mathbf{d} = (3, -3)$:

$$
\mathbf{n} = (3, 3)
$$

*(Dividing by $3$ gives the simplified normal vector $\mathbf{n} = (1, 1)$.)*

**Orthogonality Check ($\mathbf{n} \cdot \mathbf{d} = 0$):**

$$
\mathbf{n} \cdot \mathbf{d} = (1)(3) + (1)(-3) = 3 - 3 = 0
$$

**General (Cartesian) Form:** A point $P = (x, y)$ lies on the line through $A = (1, 2)$ if and only if $\overrightarrow{AP} \perp \mathbf{n}$, i.e., $\mathbf{n} \cdot (P - A) = 0$:

$$
1(x - 1) + 1(y - 2) = 0
$$

$$
x - 1 + y - 2 = 0
$$

$$
x + y - 3 = 0
$$

*(Equivalently, using $\mathbf{n} = (3, 3)$ yields $3x + 3y - 9 = 0$, which divides by $3$ to the exact same canonical general equation $x + y - 3 = 0$.)*

### 4. Verification Check: Both Points Satisfy Both Forms

**Check 1 — General Equation ($x + y - 3 = 0$):**

* **For $A = (1, 2)$:**

$$
1 + 2 - 3 = 0 \quad (\text{True})
$$

* **For $B = (4, -1)$:**

$$
4 + (-1) - 3 = 0 \quad (\text{True})
$$

**Check 2 — Parametric Equations ($x = 1 + 3t, \ y = 2 - 3t$):**

* **At $t = 0$:** $(x, y) = (1 + 3(0), \ 2 - 3(0)) = (1, 2) = A$.
* **At $t = 1$:** $(x, y) = (1 + 3(1), \ 2 - 3(1)) = (4, -1) = B$.

### 5. Geometric Interpretation

* **Parametric Form as Motion:** Geometrically, the parametric form describes a particle starting at $A = (1, 2)$ at time $t = 0$ and moving with constant velocity $\mathbf{d} = (3, -3)$ (moving $3$ units right and $3$ units down per unit of $t$, i.e., along a $-45^\circ$ diagonal), passing directly through $B = (4, -1)$ at $t = 1$.
* **General Form as Orthogonality Constraint:** The general equation $x + y - 3 = 0$ defines the exact same line as the set of all points $(x, y)$ whose position vector has a constant projection onto the perpendicular normal direction $\mathbf{n} = (1, 1)$.

* <img width="1408" height="768" alt="image" src="https://github.com/user-attachments/assets/4bb87d4d-a799-404a-93d4-74ab20dce844" />
