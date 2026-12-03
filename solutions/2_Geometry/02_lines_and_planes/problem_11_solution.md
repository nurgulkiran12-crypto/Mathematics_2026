## Question

Exercise 11. Plane Containing a Line and a Point
Find the equation of the plane containing

$$
(x, y, z) = (1, 0, 2) + t(1, 1, -1)
$$

and the point $P = (0, 2, 1)$. Check that both the entire line and the point lie in the plane you obtain.

## Solution

### 1. Two Vectors in the Plane

**Mechanism Used:** Take the direction vector $\mathbf{d}$ of the line and form a second vector $\mathbf{u}$ from a point on the line to $P$.

From the line equation, a point on the line is $A = (1, 0, 2)$ and a direction vector is:

$$
\mathbf{d} = (1, 1, -1)
$$

Compute $\mathbf{u} = P - A$ for $P = (0, 2, 1)$ and $A = (1, 0, 2)$:

$$
\mathbf{u} = (0 - 1, 2 - 0, 1 - 2) = (-1, 2, -1)
$$

### 2. Normal Vector Using Cross Product

**Mechanism Used:** Compute $\mathbf{n} = \mathbf{d} \times \mathbf{u}$ perpendicular to both $\mathbf{d} = (1, 1, -1)$ and $\mathbf{u} = (-1, 2, -1)$.

Compute each component of $\mathbf{d} \times \mathbf{u}$:

$$
n_x = (1)(-1) - (-1)(2) = -1 + 2 = 1
$$

$$
n_y = (-1)(-1) - (1)(-1) = 1 + 1 = 2
$$

$$
n_z = (1)(2) - (1)(-1) = 2 + 1 = 3
$$

So a normal vector to the plane is:

$$
\mathbf{n} = (1, 2, 3)
$$

Check perpendicularity with dot products:

$$
\mathbf{n} \cdot \mathbf{d} = (1)(1) + (2)(1) + (3)(-1) = 1 + 2 - 3 = 0
$$

$$
\mathbf{n} \cdot \mathbf{u} = (1)(-1) + (2)(2) + (3)(-1) = -1 + 4 - 3 = 0
$$

### 3. Equation of the Plane

**Mechanism Used:** Point-normal form $\mathbf{n} \cdot (X - A) = 0$ with $\mathbf{n} = (1, 2, 3)$ and $A = (1, 0, 2)$.

$$
1(x - 1) + 2(y - 0) + 3(z - 2) = 0
$$

$$
x - 1 + 2y + 3z - 6 = 0
$$

$$
x + 2y + 3z - 7 = 0
$$

### 4. Checking the Point and the Entire Line

Check point $P = (0, 2, 1)$:

$$
0 + 2(2) + 3(1) - 7 = 0 + 4 + 3 - 7 = 0
$$

Write the parametric coordinates of the line:

$$
x = 1 + t, \quad y = t, \quad z = 2 - t
$$

Substitute them into $x + 2y + 3z - 7 = 0$:

$$
(1 + t) + 2(t) + 3(2 - t) - 7 = 0
$$

$$
1 + t + 2t + 6 - 3t - 7 = 0
$$

$$
0 = 0
$$

Since $0 = 0$ holds for every $t$, the entire line lies in the plane.

### 5. Geometric Interpretation

The line gives one direction in the plane, and the point $P$ outside the line gives a second independent direction. Their cross product $\mathbf{n} = (1, 2, 3)$ gives the perpendicular direction that fixes the flat plane containing both the line and $P$.


<img width="1408" height="768" alt="image" src="https://github.com/user-attachments/assets/12e64f14-5663-4509-ba7c-03ac42d3faf8" />
