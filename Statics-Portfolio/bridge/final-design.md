---
layout: default
title: Final Design and Engineering Recommendations
permalink: /bridge/final-design/
---

## 1. Final Bridge Design

After evaluating different truss configurations, materials,
crosssectional dimensions, factors of safety, and vertical
deflections, I selected a six-panel Warren truss constructed
from aluminum 6061-T6.

The final bridge consists of two identical longitudinal
trusses, each containing 23 straight structural members
connected by idealized pin joints.

All members use a uniform square hollow cross section of
55 mm × 55 mm × 1.5 mm.

## 2. Final Engineering Drawings

### Side Elevation

![alt text](../../assets/bridge/finalf.png)


### Member Cross Section

![alt text](../../assets/bridge/finalh.png)

## 3. Final Design Specifications

| Parameter | Final Design |
|---|---:|
| Truss configuration | Warren |
| Number of longitudinal trusses | 2 |
| Number of panels per truss | 6 |
| Bridge span | 12 m |
| Bridge width | 2 m |
| Truss height | 2 m |
| Panel length | 2 m |
| Diagonal length | 2.236 m |
| Diagonal angle | 63.435° |
| Members per truss | 23 |
| Total structural members | 46 |
| Joints per truss | 13 |
| Material | Aluminum 6061-T6 |
| Cross-sectional geometry | Square hollow section |
| Outer cross-sectional dimensions | 55 × 55 mm |
| Wall thickness | 1.5 mm |
| Cross-sectional area | 321 mm² |
| Moment of inertia | 153250.75 mm⁴ |
| Total structural member mass | 84.65 kg |

## 4. Final Design Requirement Verification

The final design was evaluated under the specified pedestrian
loading of 30 kN and the calculated structural member
self-weight of 0.8304 kN.

| Parameter | Design Requirement | Final Result | Result |
|---|---|---|---|
| Bridge span | 12 m | 12 m | Pass |
| Truss height | 2–3 m | 2 m | Pass |
| Bridge width | 2 m | 2 m | Pass |
| Pedestrian loading | 30 kN | 30 kN | Pass |
| Yield factor of safety | At least 2.0 | 6.659 | Pass |
| Euler buckling factor of safety | At least 2.0 | 2.255 | Pass |
| Vertical deflection | At most 25 mm | 10.672 mm | Pass |
| Support conditions | Pin and roller | Pin and roller | Pass |
| Structural configuration | Planar, pin-jointed truss | Warren truss | Pass |
| Structural symmetry | Required | Symmetric | Pass |
| Member self-weight | Included | 0.8304 kN | Pass |

The final design satisfies the specified requirements within
the idealized planar truss model.

## 5. Engineering Recommendations

I recommend the six-panel Warren truss configuration because
it provides a balance between structural mass, member length,
buckling resistance, and geometric simplicity.

Although the initial 20 mm × 20 mm × 1.5 mm cross section
satisfied the yielding requirement, it failed the buckling
and deflection requirements. Increasing the outer dimensions
while maintaining the wall thickness allowed the moment of
inertia to increase without requiring the members to be solid.

The selected 55 mm × 55 mm × 1.5 mm cross section provides
the lowest structural mass among the tested uniform
cross sections that satisfy the requirements.

The use of identical cross sectional dimensions throughout
the truss also simplifies the bridge for production.





Through an iterative design process, I developed a six-panel
Warren truss pedestrian bridge constructed from aluminum
6061-T6 with a combined longitudinal truss member mass of
84.65 kg.

The final design achieves a minimum Euler buckling factor
of safety of 2.255 and a maximum vertical deflection of
10.672 mm after accounting for structural member self-weight.

The proposed design satisfies the  project requirements
while minimizing material usage among the uniform cross
sections.
