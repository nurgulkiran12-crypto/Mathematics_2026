## Question

Exercise 1. Line Through Two Points
Find the equation of the line through $A = (1, 2)$ and $B = (4, -1)$ in parametric and general form. Identify a direction vector and an example of a normal vector. Check that both points satisfy the equation you obtain.

## Solution

### 1. Direction Vector

**Mechanism Used:** Displacement vector from point $A = (1, 2)$ to point $B = (4, -1)$ using $\mathbf{d} = B - A$:

$$
\mathbf{d} = (4 - 1, -1 - 2) = (3, -3)
$$

Any non-zero scalar multiple of $(3, -3)$, such as $(1, -1)$, also gives the direction of the same line.

### 2. Parametric Form

**Mechanism Used:** Parametric line equation $\mathbf{r}(t) = A + t\mathbf{d}$ with starting point $A = (1, 2)$, direction vector $\mathbf{d} = (3, -3)$, and parameter $t \in \mathbb{R}$:

$$
(x, y) = (1, 2) + t(3, -3)
$$

Writing each coordinate separately gives the parametric equations:

$$
\begin{cases}
x = 1 + 3t \\
y = 2 - 3t
\end{cases}
$$

### 3. Normal Vector and General Form

**Mechanism Used:** A normal vector $\mathbf{n}$ is perpendicular to the direction vector $\mathbf{d}$, so $\mathbf{n} \cdot \mathbf{d} = 0$.

For $\mathbf{d} = (3, -3)$, one normal vector is:

$$
\mathbf{n} = (1, 1)
$$

Check that $\mathbf{n}$ and $\mathbf{d}$ are perpendicular:

$$
\mathbf{n} \cdot \mathbf{d} = (1)(3) + (1)(-3) = 3 - 3 = 0
$$

**General Form:** A point $(x, y)$ lies on the line through $A = (1, 2)$ when $(x - 1, y - 2) \cdot \mathbf{n} = 0$:

$$
1(x - 1) + 1(y - 2) = 0
$$

$$
x + y - 3 = 0
$$

### 4. Checking Both Points

Check $x + y - 3 = 0$ for both points:

* For $A = (1, 2)$:

$$
1 + 2 - 3 = 0
$$

* For $B = (4, -1)$:

$$
4 + (-1) - 3 = 0
$$

Check the parametric equations:

* At $t = 0$: $(x, y) = (1, 2) = A$.
* At $t = 1$: $(x, y) = (4, -1) = B$.

### 5. Geometric Interpretation

* **Parametric form:** Represents moving along the line starting at $A = (1, 2)$ in steps of $(3, -3)$ as $t$ changes, reaching $B = (4, -1)$ at $t = 1$.
* **General form:** Describes all points $(x, y)$ whose displacement from $A$ has zero projection onto the normal vector $\mathbf{n} = (1, 1)$.

* <img width="1408" height="768" alt="image" src="https://github.com/user-attachments/assets/4bb87d4d-a799-404a-93d4-74ab20dce844" />
