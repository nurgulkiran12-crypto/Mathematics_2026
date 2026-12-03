## Question

Exercise 2. A Line in Space
Given:

$$
L: (x, y, z) = (2, -1, 3) + t(1, 2, -2)
$$

State a point on the line and its direction vector, check whether $P = (4, 3, -1)$ lies on $L$, and find the point corresponding to $t = -1$.

## Solution

### 1. Point on the Line and Direction Vector

**Mechanism Used:** Reading the anchor point and direction vector directly from the vector-parametric form $\mathbf{r}(t) = \mathbf{p}_0 + t\mathbf{d}$, where $\mathbf{p}_0$ is a base point on the line (at $t = 0$) and $\mathbf{d}$ is the direction vector along which the line extends.

* **Point on the line ($P_0$):**

$$
P_0 = (2, -1, 3)
$$

* **Direction vector ($\mathbf{d}$):**

$$
\mathbf{d} = (1, 2, -2)
$$

### 2. Checking Whether $P = (4, 3, -1)$ Lies on $L$

**Mechanism Used:** Substitution into the parametric coordinate equations and checking for a consistent parameter value $t \in \mathbb{R}$ across all three coordinates:

$$
\begin{cases}
x = 2 + t \\
y = -1 + 2t \\
z = 3 - 2t
\end{cases}
$$

Set $(x, y, z) = (4, 3, -1)$ and solve for $t$ in each equation:

* **From $x = 4$:**

$$
2 + t = 4 \implies t = 2
$$

* **From $y = 3$:**

$$
-1 + 2t = 3 \implies 2t = 4 \implies t = 2
$$

* **From $z = -1$:**

$$
3 - 2t = -1 \implies -2t = -4 \implies t = 2
$$

**Verification Check:** Since all three coordinates give the exact same value $t = 2$, we substitute $t = 2$ back into the line equation:

$$
(2, -1, 3) + 2(1, 2, -2) = (2 + 2, -1 + 4, 3 - 4) = (4, 3, -1)
$$

Thus, **$P = (4, 3, -1)$ lies on $L$** (at parameter $t = 2$).

### 3. Finding the Point Corresponding to $t = -1$

**Mechanism Used:** Evaluating the parametric vector equation at a specific scalar value of $t$.

Substitute $t = -1$ into $(x, y, z) = (2, -1, 3) + t(1, 2, -2)$:

$$
(x, y, z) = (2, -1, 3) + (-1)(1, 2, -2)
$$

$$
(x, y, z) = (2 - 1, -1 - 2, 3 + 2) = (1, -3, 5)
$$

Thus, the point corresponding to $t = -1$ is **$(1, -3, 5)$**.

### 4. Geometric Interpretation

* **Point + Direction:** The equation treats the line $L$ as a straight path starting at base point $P_0 = (2, -1, 3)$ and stepping in the direction $\mathbf{d} = (1, 2, -2)$ by $t$ units.
* **Positive vs. Negative $t$:** Positive values like $t = 2$ move forward along the direction of $\mathbf{d}$ from $(2, -1, 3)$ to $(4, 3, -1)$, whereas a negative value like $t = -1$ steps backward in the opposite direction $-\mathbf{d} = (-1, -2, 2)$ to $(1, -3, 5)$, while staying on the exact same straight line in 3D space.

## Question

Exercise 2. A Line in Space
Given:

$$
L: (x, y, z) = (2, -1, 3) + t(1, 2, -2)
$$

State a point on the line and its direction vector, check whether $P = (4, 3, -1)$ lies on $L$, and find the point corresponding to $t = -1$.

## Solution

### 1. Point on the Line and Direction Vector

**Mechanism Used:** Reading the anchor point and direction vector directly from the vector-parametric form $\mathbf{r}(t) = \mathbf{p}_0 + t\mathbf{d}$, where $\mathbf{p}_0$ is a base point on the line (at $t = 0$) and $\mathbf{d}$ is the direction vector along which the line extends.

* **Point on the line ($P_0$):**

$$
P_0 = (2, -1, 3)
$$

* **Direction vector ($\mathbf{d}$):**

$$
\mathbf{d} = (1, 2, -2)
$$

### 2. Checking Whether $P = (4, 3, -1)$ Lies on $L$

**Mechanism Used:** Substitution into the parametric coordinate equations and checking for a consistent parameter value $t \in \mathbb{R}$ across all three coordinates:

$$
\begin{cases}
x = 2 + t \\
y = -1 + 2t \\
z = 3 - 2t
\end{cases}
$$

Set $(x, y, z) = (4, 3, -1)$ and solve for $t$ in each equation:

* **From $x = 4$:**

$$
2 + t = 4 \implies t = 2
$$

* **From $y = 3$:**

$$
-1 + 2t = 3 \implies 2t = 4 \implies t = 2
$$

* **From $z = -1$:**

$$
3 - 2t = -1 \implies -2t = -4 \implies t = 2
$$

**Verification Check:** Since all three coordinates give the exact same value $t = 2$, we substitute $t = 2$ back into the line equation:

$$
(2, -1, 3) + 2(1, 2, -2) = (2 + 2, -1 + 4, 3 - 4) = (4, 3, -1)
$$

Thus, **$P = (4, 3, -1)$ lies on $L$** (at parameter $t = 2$).

### 3. Finding the Point Corresponding to $t = -1$

**Mechanism Used:** Evaluating the parametric vector equation at a specific scalar value of $t$.

Substitute $t = -1$ into $(x, y, z) = (2, -1, 3) + t(1, 2, -2)$:

$$
(x, y, z) = (2, -1, 3) + (-1)(1, 2, -2)
$$

$$
(x, y, z) = (2 - 1, -1 - 2, 3 + 2) = (1, -3, 5)
$$

Thus, the point corresponding to $t = -1$ is **$(1, -3, 5)$**.

### 4. Geometric Interpretation

* **Point + Direction:** The equation treats the line $L$ as a straight path starting at base point $P_0 = (2, -1, 3)$ and stepping in the direction $\mathbf{d} = (1, 2, -2)$ by $t$ units.
* **Positive vs. Negative $t$:** Positive values like $t = 2$ move forward along the direction of $\mathbf{d}$ from $(2, -1, 3)$ to $(4, 3, -1)$, whereas a negative value like $t = -1$ steps backward in the opposite direction $-\mathbf{d} = (-1, -2, 2)$ to $(1, -3, 5)$, while staying on the exact same straight line in 3D space.
<img width="1408" height="768" alt="image" src="https://github.com/user-attachments/assets/6882579a-9623-4d5a-89c3-6622895a07f5" />
