## Question

Exercise 5. Relative Position of Two Lines
Analyze the position of:

$$
L_1: (x, y, z) = (1, 1, 0) + t(1, 2, 1)
$$

$$
L_2: (x, y, z) = (2, 0, 1) + s(0, 1, -1)
$$

If they intersect, give the intersection point. If not, determine whether they are parallel or skew. Justify the classification.

## Solution

### 1. Checking Whether the Lines Are Parallel

**Mechanism Used:** Direction vector comparison. Two lines in $\mathbb{R}^3$ are parallel (or coincident) if and only if their direction vectors $\mathbf{d}_1$ and $\mathbf{d}_2$ are scalar multiples of each other ($\mathbf{d}_1 = k\mathbf{d}_2$ for some non-zero scalar $k$).

From the given equations:

* **Direction vector of $L_1$:** $\mathbf{d}_1 = (1, 2, 1)$
* **Direction vector of $L_2$:** $\mathbf{d}_2 = (0, 1, -1)$

Compare the first component: $\mathbf{d}_2$ has $0$ in the $x$-coordinate, whereas $\mathbf{d}_1$ has $1$. No scalar multiple $k$ can satisfy $k \cdot 0 = 1$, and $\mathbf{d}_1 \times \mathbf{d}_2 = (-3, 1, 1) \neq (0, 0, 0)$.

Therefore, **$L_1$ and $L_2$ are not parallel**.

### 2. Testing for Intersection

**Mechanism Used:** Equating the coordinate expressions of $L_1$ and $L_2$ to see if there exist parameters $t, s \in \mathbb{R}$ giving the exact same point $(x, y, z)$.

Write the coordinate equations for $L_1$ and $L_2$:

$$
L_1: \quad x = 1 + t, \quad y = 1 + 2t, \quad z = t
$$

$$
L_2: \quad x = 2, \quad y = s, \quad z = 1 - s
$$

Set the corresponding coordinates equal to form a system of three equations in two unknowns ($t$ and $s$):

$$
\begin{cases}
1 + t = 2 \\
1 + 2t = s \\
t = 1 - s
\end{cases}
$$

**Step 1 — Solve for $t$ from the first equation:**

$$
1 + t = 2 \implies t = 1
$$

**Step 2 — Substitute $t = 1$ into the second equation to find $s$:**

$$
1 + 2(1) = s \implies s = 3
$$

**Step 3 — Check consistency in the third equation ($t = 1 - s$):**

Substitute $t = 1$ and $s = 3$ into the third equation:

* **Left-hand side:** $t = 1$
* **Right-hand side:** $1 - s = 1 - 3 = -2$

Since $1 \neq -2$, the third equation is **contradictory** (inconsistent). No pair $(t, s)$ satisfies all three equations simultaneously.

Therefore, **$L_1$ and $L_2$ do not intersect**.

### 3. Verification Check (Evaluating at the Candidate Parameters)

Even at the parameter values that match the first two coordinates ($t = 1$ and $s = 3$), the resulting points in $\mathbb{R}^3$ differ:

* **Point on $L_1$ at $t = 1$:**

$$
(1, 1, 0) + 1(1, 2, 1) = (2, 3, 1)
$$

* **Point on $L_2$ at $s = 3$:**

$$
(2, 0, 1) + 3(0, 1, -1) = (2, 3, -2)
$$

Both points share $(x, y) = (2, 3)$ but lie at different heights ($z = 1$ versus $z = -2$), confirming there is no intersection point.

### 4. Classification and Justification

**Classification:** The lines $L_1$ and $L_2$ are **skew**.

**Justification (Algebraic & Geometric Interpretation):**

* **Non-Parallel + Non-Intersecting:** In 3D geometry, two non-coincident lines are either coplanar (intersecting or parallel) or **skew** (neither parallel nor intersecting). Because $\mathbf{d}_1$ and $\mathbf{d}_2$ are not parallel and no common point $(x, y, z)$ exists, the lines are skew.
* **Non-Zero Scalar Triple Product (No Shared Plane):** Let $P_1 = (1, 1, 0)$ on $L_1$ and $P_2 = (2, 0, 1)$ on $L_2$, so $\overrightarrow{P_1 P_2} = (1, -1, 1)$. Compute the scalar triple product $\overrightarrow{P_1 P_2} \cdot (\mathbf{d}_1 \times \mathbf{d}_2)$ with $\mathbf{d}_1 \times \mathbf{d}_2 = (-3, 1, 1)$:

$$
(1, -1, 1) \cdot (-3, 1, 1) = (1)(-3) + (-1)(1) + (1)(1) = -3 - 1 + 1 = -3 \neq 0
$$

Because this triple product is non-zero, the vectors $\overrightarrow{P_1 P_2}$, $\mathbf{d}_1$, and $\mathbf{d}_2$ span a non-zero volume ($3$) rather than lying in a single plane. Geometrically, $L_1$ and $L_2$ pass past each other on **different parallel planes** at distinct heights without ever meeting.

<img width="1408" height="768" alt="image" src="https://github.com/user-attachments/assets/96b79e47-a618-42c8-9044-85cbe80721c7" />
