---
layout: default
title: Design Iterations and Truss Selection
permalink: /bridge/design-iterations/
---

## 1. Truss Configuration: Warren Truss

During the initial design process, I considered three different truss configurations (Warren, Pratt and Howe), however, I decided on using Warren trusses. Given the project's emphasis on minimizing structural mass, reducing the number of members and connections was an important consideration for me, which Warren trusses fullfield. 

Furthermore, for a uniform distributed load, its repeating equilateral or isosceles triangles spread forces evenly across all members and does not need the extra vertical members that Pratt and Howe trusses need. It achieves the same goal with lower weight, using the fewest parts and joints, and simpler geometry than other truss configurations. 



## 2. Warren Truss Design Iterations

After selecting the Warren truss, I had three design iterations, consisting of four, six, and eight panels. The bridge span and initial truss height were kept constant at 12 m and 2 m, respectively, for a consistent comparison.

### Iteration 1: Four-Panel Warren Truss

![alt text](../../assets/bridge/4panel.png)

**Advantages:**

- Requires the fewest structural members and connections.
- Requires the least total member length.
- Relatively simple to build.

**Disadvantages:**

- Longer unsupported members.
- Greater susceptibility to buckling.
- Larger spacing between deck support joints (3m).

### Iteration 2: Six-Panel Warren Truss

![alt text](../../assets/bridge/6panel.png)

**Advantages:**

- Shorter unsupported members compared to Iteration 1.
- Fewer structural members and connections compared to Iteration 3.
- Decent spacing between deck support joints (2m).

**Disadvantages:**

- Requires additional members compared to Iteration 1.
- Compression members still need to be checked for buckling.

### Iteration 3: Eight-Panel Warren Truss

![alt text](../../assets/bridge/8panel.png)

**Advantages:**

- Shortest unsupported member lengths.
- Better with resistence for buckling.
- Smaller spacing between deck support joints (1.5m).

**Disadvantages:**

- Requires the greatest number of structural members and connections.
- Requires greater total member length.
- More complex to build.

### Comparison of Design Iterations

| Parameter | Iteration 1 | Iteration 2 | Iteration 3 |
|---|---:|---:|---:|
| Number of panels | 4 | 6 | 8 |
| Bridge span (m) | 12 | 12 | 12 |
| Truss height (m) | 2 | 2 | 2 |
| Panel length (m) | 3.0 | 2.0 | 1.5 |
| Diagonal length (m) | 2.500 | 2.236 | 2.136 |
| Members per truss | 15 | 23 | 31 |
| Joints per truss | 9 | 13 | 17 |

### Justification for Selecting Iteration 2

I selected the six-panel Warren truss for my final bridge design because it provides a balance between member length, potential buckling resistance, and the amount of structural material required.

Compared to the four-panel configuration, the six-panel configuration reduces the member length from 3 m to 2 m,  approximately 33.3% reduction. Shorter compression members are better for buckling resistance.

Although the eight-panel configuration further reduces the member lengths, it also introduces eight additional members per truss (more material used, more mass) and increases the total member length by approximately 16%.

Therefore, the six-panel configuration was selected for the final bridge design.

## 3. Proposed Truss Geometry


The proposed bridge consists of two identical and symmetric six-panel Warren trusses.

| Geometric Parameter | Dimension |
|---|---:|
| Bridge span | 12 m |
| Bridge width | 2 m |
| Truss height | 2 m |
| Panel length | 2 m |
| Diagonal length | 2.236 m |
| Diagonal angle | 63.435° |
| Members per truss | 23 |
| Joints per truss | 13 |

### Diagonal Member Length

Using the Pythagorean theorem:

$$L_d=\sqrt{1^2+2^2}$$
$${L_d=2.236\text{ m}}$$

### Diagonal Member Angle

$$\theta=\tan^{-1}\left(\frac{2}{1}\right)$$
$${\theta=63.435^\circ}$$

## 4.Free-Body Diagram

![alt text](../../assets/bridge/fbd.png)

The total pedestrian load of 30 kN is distributed equally between the two longitudinal trusses. Therefore, each truss supports a pedestrian load of 15 kN.

The uniformly distributed load are represented by yellow loads concentrated at the bottom joints. Hence, each of the joints receives 2.5 kN, while the two end joints receive 1.25 kN each.

A roller support at A and a pin support at B provide three unknown reaction components: $A_y$, $B_x$, and $B_y$.

The support reactions and internal member forces will be discussed in the structural analysis section. Member self-weight will be incorporated during final design verification.
