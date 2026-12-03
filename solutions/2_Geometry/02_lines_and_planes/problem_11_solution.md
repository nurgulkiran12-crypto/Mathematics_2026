## Question

Exercise 11. Plane Containing a Line and a Point
Find the equation of the plane containing:

$$(x, y, z) = (1, 0, 2) + t(1, 1, -1)$$

and the point $P = (0, 2, 1)$. Check that both the entire line and the point lie in the plane you obtain.

## Solution

### 1. Constructing Two In-Plane Vectors

**Mechanism Used:** Extracting the anchor point $P_0$ and direction vector $\mathbf{d}$ from the given parametric line, then forming a second in-plane displacement vector $\overrightarrow{P_0 P} = P - P_0$ connecting the line to the external point $P$.

* **First in-plane vector (the line's direction vector $\mathbf{d}$):**

$$\mathbf{d} = (1, 1, -1)$$

* **Anchor point on the line ($P_0$):**

$$P_0 = (1, 0, 2)$$

* **Second in-plane vector ($\mathbf{u} = \overrightarrow{P_0 P}$):**

$$\mathbf{u} = P - P_0 = (0 - 1, 2 - 0, 1 - 2) = (-1, 2, -1)$$

*(Note: Because $\mathbf{u} = (-1, 2, -1)$ is not a scalar multiple of $\mathbf{d} = (1, 1, -1)$, the point $P$ does not lie on the line, so the line and point uniquely determine a single plane.)*

###

<img width="1408" height="768" alt="image" src="https://github.com/user-attachments/assets/12e64f14-5663-4509-ba7c-03ac42d3faf8" />
