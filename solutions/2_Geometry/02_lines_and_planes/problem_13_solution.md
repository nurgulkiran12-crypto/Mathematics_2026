## Question

Exercise 13. Closest Point on a Plane
Find the point on the plane $x + 2y + 2z = 4$ closest to $P = (3, 0, 0)$. Give the distance and check that the segment joining the two points is perpendicular to the plane.

## Solution

### 1. Finding the Closest Point $Q$ on the Plane

**Mechanism Used:** Normal-line intersection method. The closest point $Q$ on the plane $x + 2y + 2z = 4$ to $P = (3, 0, 0)$ is the point where the line through $P$ in the direction of the plane's normal vector $\mathbf{n} = (1, 2, 2)$ intersects the plane.

Write the parametric equations of the normal line passing through $P = (3, 0, 0)$ with direction $\mathbf{n} = (1, 2, 2)$:

$$x = 3 + t, \quad y = 2t, \quad z = 2t$$

Substitute these expressions into the plane equation $x + 2y + 2z = 4$ to solve for $t$:

$$(3 + t) + 2(2t) + 2(2t) = 4$$

$$3 + t + 4t + 4t = 4$$

$$3 + 9t = 4 \implies 9t = 1 \implies t = \frac{1}{9}$$

Substitute $t = \frac{1}{9}$ back into the parametric line equations to find the coordinates of $Q$:

$$x = 3 + \frac{1}{9} = \frac{28}{9}$$

$$y = 2\left(\frac{1}{9}\right) = \frac{2}{9}$$

$$z = 2\left(\frac{1}{9}\right) = \frac{2}{9}$$

So the closest point on the plane is:

$$Q = \left(\frac{28}{9}, \frac{2}{9}, \frac{2}{9}\right)$$

### 2. Computing the Distance from $P$ to the Plane

**Mechanism Used:** Euclidean distance formula $d(P, Q) = \Vert{}\overrightarrow{PQ}\Vert{}$ between $P = (3, 0, 0)$ and $Q = \left(\frac{28}{9}, \frac{2}{9}, \frac{2}{9}\right)$.

First form the displacement vector $\overrightarrow{PQ} = Q - P$:

<img width="1408" height="768" alt="image" src="https://github.com/user-attachments/assets/10c6d234-8da2-4d40-a65a-4d227e5d6a94" />
