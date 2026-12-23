---
layout: default
title: Deflection Analysis
permalink: /bridge/deflection/
---

## 1. Deflection Requirement

The maximum allowable vertical deflection specified in the design requirements is 25 mm.

After determining the revised cross-sectional dimensions of 55 mm × 55 mm × 1.5 mm, the unit-load method was used to evaluate the vertical deflection of the truss.

## 2. Unit-Load Method

The vertical deflection of the truss can be calculated using:

$$\delta=\sum_{i=1}^{23}\frac{N_i n_i L_i}{A_iE}$$

Where:

- $N_i$ = actual axial member force
- $n_i$ = axial member force coefficient under a virtual unit load
- $L_i$ = member length
- $A_i$ = cross-sectional area
- $E$ = modulus of elasticity
- $\delta$ = vertical deflection

From the previous sections:

$$A=321\text{ mm}^2$$

$$E=69000\text{ MPa}$$

$$L_{\text{chord}}=2000\text{ mm}$$

$$L_{\text{diagonal}}=2236.068\text{ mm}$$

## 3. Virtual Free-Body Diagram

The actual pedestrian loads were removed and a downward virtual unit load was applied at joint E, located at the midpoint of the truss.

![alt text](../../assets/bridge/ufbd.png)

### Horizontal Equilibrium

$$\sum F_x=0$$

$$\boxed{B_x=0}$$

### Moment Equilibrium About A

$$\sum M_A=0$$

$$12B_y-1(6)=0$$

$$\boxed{B_y=0.5}$$

### Vertical Equilibrium

$$\sum F_y=0$$

$$A_y+B_y-1=0$$

$$A_y+0.5-1=0$$

$$\boxed{A_y=0.5}$$

## 4. Virtual Member Force Analysis

The method of joints was used to determine the internal member force coefficients under the virtual unit load.


![alt text](../../assets/bridge/unit.png)

### Actual and Virtual Member Forces

| Members | Actual Force N (kN) | Virtual Coefficient n | Length (mm) |
|---|---:|---:|---:|
| AC, GB | 3.125 | 0.2500 | 2000 |
| CD, FG | 8.125 | 0.7500 | 2000 |
| DE, EF | 10.625 | 1.2500 | 2000 |
| HI, LM | -6.250 | -0.5000 | 2000 |
| IJ, KL | -10.000 | -1.0000 | 2000 |
| JK | -11.250 | -1.5000 | 2000 |
| AH, MB | -6.988 | -0.5590 | 2236.068 |
| HC, GM | 6.988 | 0.5590 | 2236.068 |
| CI, LG | -4.193 | -0.5590 | 2236.068 |
| ID, FL | 4.193 | 0.5590 | 2236.068 |
| DJ, KF | -1.398 | -0.5590 | 2236.068 |
| JE, EK | 1.398 | 0.5590 | 2236.068 |



## 5. Vertical Deflection Calculation

Since all members have the same cross-sectional area and modulus of elasticity --> the equation can be simplified to:

$$\delta_E=\frac{1}{AE}\sum_{i=1}^{23}N_i n_i L_i$$

The actual member forces were converted from kN to N.

### An Example Calculation: Member AC

$$\delta_{AC}=\frac{(3125)(0.25)(2000)}{(321)(69000)}$$

$$\boxed{\delta_{AC}=0.0705\text{ mm}}$$

Due to symmetry, members AC and GB have identical contributions.

$$2(0.070545)=0.1411\text{ mm}$$

The same process was applied to all the other members.

### Total Deflection Calculation

| Members | Quantity | Combined Contribution (mm) |
|---|---:|---:|
| AC, GB | 2 | 0.1411 |
| CD, FG | 2 | 1.1005 |
| DE, EF | 2 | 2.3985 |
| HI, LM | 2 | 0.5644 |
| IJ, KL | 2 | 1.8060 |
| JK | 1 | 1.5238 |
| AH, MB | 2 | 0.7887 |
| HC, GM | 2 | 0.7887 |
| CI, LG | 2 | 0.4732 |
| ID, FL | 2 | 0.4732 |
| DJ, KF | 2 | 0.1577 |
| JE, EK | 2 | 0.1577 |
| **Total** | **23** | **10.3736** |

The vertical deflection at joint E is therefore:

$$\boxed{\delta_E=10.374\text{ mm downward}}$$

Checking against the design requirement:

$$10.374\text{ mm}<25\text{ mm}$$

The revised cross section satisfies the allowable vertical deflection requirement under pedestrian loading! Therefore, no further changes to the cross sectional dimensions are needed at this point.

The contribution of member self-weight to the vertical deflection will be calculated during final design verification.