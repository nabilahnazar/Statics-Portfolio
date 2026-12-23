---
layout: default
title: Structural Analysis
permalink: /bridge/structural-analysis/
---

## 1. Truss Assumptions

The following assumptions were made:

- All structural members are straight two-force members.
- All members are connected by idealized pin joints.
- External loads are applied at the joints.
- Members experience axial tension or compression.
- Individual members do not experience bending moments or shear forces under the idealized truss model.

## 2. Support Reaction Calculations

The total pedestrian load is distributed equally between the two longitudinal trusses.

$$P=\frac{30}{2}=15\text{ kN}$$

The uniformly distributed load per truss is:

$$w=\frac{15}{12}=1.25\text{ kN/m}$$

Each interior joint receives a load of 2.5 kN, while each end joint receives 1.25 kN.

![alt text](../../assets/bridge/fbd.png)


### Horizontal Equilibrium (x)

$$\sum F_x=0$$

$$\boxed{B_x=0\text{ kN}}$$

### Moment Equilibrium About A

Taking counterclockwise moments as positive:

$$\sum M_A=0$$

$$12B_y-2.5(2)-2.5(4)-2.5(6)-2.5(8)-2.5(10)-1.25(12)=0$$

$$12B_y-90=0$$

$$\boxed{B_y=7.5\text{ kN}}$$

### Vertical Equilibrium (y)

$$\sum F_y=0$$

$$A_y+B_y-15=0$$

$$A_y+7.5-15=0$$

$$\boxed{A_y=7.5\text{ kN}}$$

| Reaction | Magnitude |
|---|---:|
| Ay | 7.5 kN |
| By | 7.5 kN |
| Bx | 0 kN |

These support reactions do not include the member's self-weight, which will be incorporated during final design verification.

## 3. Internal Member Force Analysis
The method of joints was used to determine the axial force in each structural member. All unknown member forces were initially assumed to be in tension.

A positive result indicates tension, while a negative result indicates compression.

Using the previously determined diagonal angle:

![alt text](../../assets/bridge/trusses.png)



### Complete Internal Member Force Analysis Table

| Members | Axial Force (kN) | Nature |
|---|---:|---|
| AC, GB | 3.125 | Tension |
| CD, FG | 8.125 | Tension |
| DE, EF | 10.625 | Tension |
| HI, LM | -6.250 | Compression |
| IJ, KL | -10.000 | Compression |
| JK | -11.250 | Compression |
| AH, MB | -6.988 | Compression |
| HC, GM | 6.988 | Tension |
| CI, LG | -4.193 | Compression |
| ID, FL | 4.193 | Tension |
| DJ, KF | -1.398 | Compression |
| JE, EK | 1.398 | Tension |

### Maximum Tensile and Compressive Forces

Based on the member force analysis, the maximum tensile force occurs in members DE and EF:

$$F_{T,\max}=10.625\text{ kN}$$

The maximum compressive force occurs in member JK:

$$F_{C,\max}=11.250\text{ kN}$$

These forces will be used to determine the required cross sectional area and help calculate resistance to yielding and buckling. The member forces will be updated to account for self-weight during final design verification.