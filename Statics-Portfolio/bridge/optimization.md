---
layout: default
title: Weight Optimization and Final Design Verification
permalink: /bridge/optimization/
---

## 1. Total Structural Mass Calculation

The selected bridge design consists of two identical six-panel Warren trusses, each containing 23 members.

The total length of the structural members was determined using the dimensions established in the previous sections.

### Total Member Length

| Member Type | Quantity per Truss | Individual Length (m) | Total Length (m) |
|---|---:|---:|---:|
| Bottom part | 6 | 2.000 | 12.000 |
| Top part | 5 | 2.000 | 10.000 |
| Diagonal members | 12 | 2.236068 | 26.8328 |
| **Total** | **23** | | **48.8328** |

Therefore, the total member length for both longitudinal trusses is:

$$L_{\text{total}}=2(48.8328)$$

$$\boxed{L_{\text{total}}=97.6656\text{ m}}$$

### Total Material Volume

The cross sectional area of each structural member is:

$$A=321\text{ mm}^2=0.000321\text{ m}^2$$

The total material volume is:

$$V=AL_{\text{total}}$$

$$V=(0.000321)(97.6656)$$

$$\boxed{V=0.031351\text{ m}^3}$$

### Total Mass

The density of aluminum 6061-T6 is:

$$\rho=2700\text{ kg/m}^3$$

Using the density equation:

$$\rho=\frac{m}{V}$$

$$m=\rho V$$

$$m=(2700)(0.031351)$$

$$\boxed{m=84.65\text{ kg}}$$

### Structural Mass Summary

| Parameter | One Truss | Both Trusses |
|---|---:|---:|
| Number of members | 23 | 46 |
| Total member length (m) | 48.833 | 97.666 |
| Material volume (m³) | 0.015675 | 0.031351 |
| Structural member mass (kg) | 42.32 | 84.65 |



## 2. Cross Sectional Weight Optimization

To determine whether the structural mass could be reduced further, different uniform square hollow cross sections were compared while maintaining a constant wall thickness of 1.5 mm.

The bridge geometry and material were kept unchanged to provide a consistent comparison.

The cross sectional area and moment of inertia were calculated using:

$$A=b^2-(b-3)^2$$

$$I=\frac{b^4-(b-3)^4}{12}$$

The yielding, buckling and deflection equations established in the previous sections were then calculated for different cross sections.

### Comparison of Cross Sectional Dimensions

| Parameter | 20 × 20 | 50 × 50 | 55 × 55 | 60 × 60 |
|---|---:|---:|---:|---:|
| Wall thickness (mm) | 1.5 | 1.5 | 1.5 | 1.5 |
| Area (mm²) | 111 | 291 | 321 | 351 |
| Moment of inertia (mm⁴) | 6373.25 | 114193.25 | 153250.75 | 200333.25 |
| Minimum yield FOS | 2.37 | 6.21 | 6.85 | 7.49 |
| Minimum Euler buckling FOS | 0.096 | 1.728 | 2.319 | 3.032 |
| Maximum deflection (mm) | 30.00 | 11.443 | 10.374 | 9.487 |
| Total mass (kg) | 29.27 | 76.74 | 84.65 | 92.56 |
| Result | Fail | Fail | Pass | Pass |

These results were calculated under pedestrian loading before including member self-weight.

### Justification for Final Cross Sectional Dimensions

Although the 50 mm × 50 mm × 1.5 mm cross section provides a lower structural mass, it fails the minimum factor of safety requirement against buckling.

The 60 mm × 60 mm × 1.5 mm cross section satisfies the design requirements but requires additional material, hence, adds more weight to the bridge. 

The percentage of mass saved by selecting the 55 mm cross section instead of the 60 mm cross section is:

$$\text{Mass saved}=\frac{92.56-84.65}{92.56}\times100$$

$$\boxed{\text{Mass saved}=8.55\%}$$

Therefore, the 55 mm × 55 mm × 1.5 mm cross section was selected because it provides the lowest mass among the tested uniform cross sections that satisfy the design requirements.

## 3. Structural Self-Weight Calculation

The structural self-weight was calculated using:

$$W=mg$$

$$W=(84.65)(9.81)$$

$$\boxed{W=830.39\text{ N}=0.8304\text{ kN}}$$

Since the bridge consists of two identical longitudinal trusses, the self-weight of one truss is:

$$W_{\text{truss}}=\frac{0.8304}{2}$$

$$\boxed{W_{\text{truss}}=0.4152\text{ kN}}$$

The total vertical load, including pedestrian loading and structural member self-weight, is:

$$P_{\text{total}}=30+0.8304$$

$$\boxed{P_{\text{total}}=30.8304\text{ kN}}$$

Therefore, the total vertical load acting on each longitudinal truss is:

$$P_{\text{truss}}=\frac{30.8304}{2}$$

$$\boxed{P_{\text{truss}}=15.4152\text{ kN}}$$


## 4. Distribution of Member Self-Weight

To incorporate structural self-weight into the member force analysis, the individual weight of each structural member was first calculated.

Since all members have the same crosssectional area and are made from aluminum 6061-T6, their individual weights depend on their lengths.

There are two different member lengths in the selected Warren truss:

- Horizontal members: 2 m
- Diagonal members: 2.236068 m

### 4.1 Weight of a Horizontal Member

First, the volume of an individual horizontal member was calculated.

$$V_h=AL_h$$

$$V_h=(0.000321)(2)$$

$$\boxed{V_h=0.000642\text{ m}^3}$$

Using density, the mass of one horizontal member was calculated.

$$\rho=\frac{m}{V}$$



$$m_h=\rho V_h$$

$$m_h=(2700)(0.000642)$$

$$\boxed{m_h=1.7334\text{ kg}}$$

The weight of one horizontal member is therefore:

$$W_h=m_hg$$

$$W_h=(1.7334)(9.81)$$

$$\boxed{W_h=17.005\text{ N}}$$

### 4.2 Weight of a Diagonal Member

The same procedure was used for diagonal member.

First, calculating the volume:

$$V_d=AL_d$$

$$V_d=(0.000321)(2.236068)$$

$$\boxed{V_d=0.000717778\text{ m}^3}$$

Calculating the mass:

$$m_d=\rho V_d$$

$$m_d=(2700)(0.000717778)$$

$$\boxed{m_d=1.9380\text{ kg}}$$

Calculating the weight:

$$W_d=m_dg$$

$$W_d=(1.9380)(9.81)$$

$$\boxed{W_d=19.012\text{ N}}$$



### 4.3 Distribution of Weight to Connecting Joints

In the  pin-jointed truss model, all external loads are assumed to act at the joints. However, the self-weight of each structural member is distributed throughout its length. To incorporate this weight, half of the weight of each member was applied as a downward force at each of its two connecting joints.



For each horizontal member, the weight applied to each connecting joint is:

$$\frac{W_h}{2}=\frac{17.005}{2}$$

$$\boxed{\frac{W_h}{2}=8.5023\text{ N}}$$

For each diagonal member, the weight applied to each connecting joint is:

$$\frac{W_d}{2}=\frac{19.012}{2}$$

$$\boxed{\frac{W_d}{2}=9.5059\text{ N}}$$

Therefore, the total self-weight applied at a joint depends on the number of horizontal and diagonal members connected to it.

### 4.4 Self-Weight at Individual Joints

Because of the geometry of the Warren truss, there are four different types of joints I had to analyze.

![alt text](../../assets/bridge/diag.png)

### 4.5 Summary of Final Joint Loads

| Joints | Horizontal Members Connected | Diagonal Members Connected | Self-Weight per Joint (N) |
|---|---:|---:|---:|
| A, B | 1 | 1 | 18.008 |
| C, D, E, F, G | 2 | 2 | 36.016 |
| H, M | 1 | 2 | 27.514 |
| I, J, K, L | 2 | 2 | 36.016 |

Combining the calculated self-weight with the original pedestrian loading:

| Joints | Number of Joints | Pedestrian Load per Joint (kN) | Self-Weight per Joint (kN) | Total Load per Joint (kN) |
|---|---:|---:|---:|---:|
| A, B | 2 | 1.250 | 0.0180 | 1.2680 |
| C, D, E, F, G | 5 | 2.500 | 0.0360 | 2.5360 |
| H, M | 2 | 0 | 0.0275 | 0.0275 |
| I, J, K, L | 4 | 0 | 0.0360 | 0.0360 |

### 4.6 Verification of Total Applied Load

To verify the distribution of self-weight, the combined loads at all 13 joints were added together.

$$P_{\text{truss}}=2(1.2680)+5(2.5360)+2(0.0275)+4(0.0360)$$

$$P_{\text{truss}}\approx15.415\text{ kN}$$

This is the same as the calculated pedestrian load and member self-weight for one truss:

$$P_{\text{truss}}=15+0.4152$$

$$\boxed{P_{\text{truss}}=15.4152\text{ kN}}$$

Therefore, the distribution of self-weight to the joints is consistent with the total weight calculated previously.

### Final Free-Body Diagram

![alt text](../../assets/bridge/comp.png)

The revised joint loads will be used to recalculate the support reactions, internal member forces, factors of safety, and vertical deflection.


## 5. Revised Structural Analysis

Due to symmetry:

$$A_y=B_y$$

Using vertical equilibrium:

$$\sum F_y=0$$

$$A_y+B_y-15.4152=0$$

$$2A_y=15.4152$$

$$\boxed{A_y=B_y=7.7076\text{ kN}}$$

Since there are no horizontal external loads:

$$\boxed{B_x=0}$$

### Example: Revised Member Forces at Joint A

Vertical equilibrium:

$$\sum F_y=0$$

$$7.7076-1.2680+F_{AH}\sin(63.435^\circ)=0$$

$$\boxed{F_{AH}=-7.200\text{ kN}}$$

Horizontal equilibrium:

$$\sum F_x=0$$

$$F_{AC}+F_{AH}\cos(63.435^\circ)=0$$

$$\boxed{F_{AC}=3.220\text{ kN}}$$

The same method of joints was repeated for the remaining joints.

### Final Internal Member Forces

| Members | Pedestrian Loading Only (kN) | Including Self-Weight (kN) |
|---|---:|---:|
| AC, GB | 3.125 | 3.220 |
| CD, FG | 8.125 | 8.364 |
| DE, EF | 10.625 | 10.936 |
| HI, LM | -6.250 | -6.426 |
| IJ, KL | -10.000 | -10.284 |
| JK | -11.250 | -11.570 |
| AH, MB | -6.988 | -7.200 |
| HC, GM | 6.988 | 7.169 |
| CI, LG | -4.193 | -4.334 |
| ID, FL | 4.193 | 4.293 |
| DJ, KF | -1.398 | -1.458 |
| JE, EK | 1.398 | 1.418 |

Positive values indicate tension, while negative values indicate compression.

## 6. Final Design Verification

### Yielding

The maximum axial force magnitude occurs in member JK.

$$|F_{\max}|=11569.90\text{ N}$$

$$|\sigma_{\max}|=\frac{|F_{\max}|}{A}$$

$$|\sigma_{\max}|=\frac{11569.90}{321}$$

$$\boxed{|\sigma_{\max}|=36.04\text{ MPa}}$$

The minimum factor of safety against yielding is:

$$FOS_Y=\frac{\sigma_Y}{|\sigma_{\max}|}$$

$$FOS_Y=\frac{240}{36.04}$$

$$\boxed{FOS_Y=6.659}$$

### Euler Buckling

The critical buckling load of the central top chord member JK was previously calculated as:

$$P_{cr}=26.091\text{ kN}$$

Using the revised compression force:

$$FOS_B=\frac{26.091}{11.570}$$

$$\boxed{FOS_B=2.255}$$

For the most heavily loaded compression diagonals:

$$FOS_{B,\text{diagonal}}=\frac{20.873}{7.200}$$

$$\boxed{FOS_{B,\text{diagonal}}=2.899}$$

Therefore, member JK remains the governing member for Euler buckling.

### Vertical Deflection

Using the unit-load method established in the deflection analysis section, the actual member forces were replaced with the updated member forces including self-weight.

### Vertical Deflection

Using the unit-load method established in the deflection
analysis section, the original member forces were replaced
with the updated member forces including self-weight.

The virtual member force coefficients remain unchanged
because the truss geometry and the location of the virtual
unit load remain the same.

$$\delta_E=\frac{1}{AE}\sum_{i=1}^{23}N_i n_i L_i$$

For example, the contribution of member AC becomes:

$$\delta_{AC}=\frac{(3219.794)(0.25)(2000)}{(321)(69000)}$$

$$\delta_{AC}=0.0727\text{ mm}$$

The same calculation was performed for all 23 members.

$$\sum_{i=1}^{23}N_i n_i L_i=236365399\text{ N}\cdot\text{mm}$$

$$\delta_E=\frac{236365399}{(321)(69000)}$$

$$\boxed{\delta_E=10.672\text{ mm downward}}$$

The maximum calculated vertical deflection remains at
joint E and satisfies the allowable deflection requirement
of 25 mm.



## 7. Final Results

| Parameter | Without Self-Weight | Including Self-Weight | Requirement | Result |
|---|---:|---:|---:|---|
| Vertical load supported (kN) | 30.000 | 30.830 | 30 + self-weight | Pass |
| Minimum yield FOS | 6.848 | 6.659 | At least 2.0 | Pass |
| Minimum Euler buckling FOS | 2.319 | 2.255 | At least 2.0 | Pass |
| Maximum deflection (mm) | 10.374 | 10.672 | At most 25 | Pass |
| Structural member mass (kg) | 84.65 | 84.65 | Minimize | -- |

The selected cross sectional dimensions of 55 mm × 55 mm × 1.5 mm satisfy the yielding, buckling and deflection requirements after incorporating member self-weight.

The final design consists of two identical six-panel Warren trusses constructed from aluminum 6061-T6, with a combined structural member mass of 84.65 kg.

