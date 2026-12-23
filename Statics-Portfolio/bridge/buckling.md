---
layout: default
title: Buckling Analysis
permalink: /bridge/buckling/
---

## 1. Buckling of Compression Members

Even though the initial cross section satisfied the factor of safety requirement against yielding, compression members must also be evaluated for buckling.

| Compression Member | Maximum Force (kN) | Length (mm) |
|---|---:|---:|
| Top member JK | 11.250 | 2000 |
| Diagonals AH and MB | 6.988 | 2236.068 |

## 2. Moment of Inertia of Initial Cross Section

The moment of inertia of the initial 20 × 20 × 1.5 mm square hollow cross section was calculated by subtracting the moment of inertia of the inner square from that of the outer square.

$$I=I_{\text{outer}}-I_{\text{inner}}$$

$$I=\frac{20(20)^3}{12}-\frac{17(17)^3}{12}$$

$$\boxed{I=6373.25\text{ mm}^4}$$

## 3. Euler Buckling Analysis

Since the truss members are assumed to have pin connections at both ends, that males the effective length factor K = 1.

The critical buckling load is:

$$P_{cr}=\frac{\pi^2EI}{(KL)^2}$$

For member JK:

$$P_{cr}=\frac{\pi^2(69000)(6373.25)}{(2000)^2}$$

$$P_{cr}=1.085\text{ kN}$$

The factor of safety against buckling is:

$$FOS_B=\frac{P_{cr}}{|F|}$$

$$FOS_B=\frac{1.085}{11.250}$$

$$\boxed{FOS_B=0.0964}$$

Although the initial cross section satisfies the yielding requirement, it fails the buckling requirement. Therefore, its cross ectional dimensions needs to be changed.

## 4. Minimum Required Moment of Inertia

Rearranging the buckling equation to get I:

$$I_{\min}=\frac{FOS_B|F|(KL)^2}{\pi^2E}$$

### Top  Members

$$I_{\min}=\frac{2(11250)(2000)^2}{\pi^2(69000)}$$

$$\boxed{I_{\min}=132158\text{ mm}^4}$$

### Diagonal Compression Members

$$I_{\min}=\frac{2(6988)(2236.068)^2}{\pi^2(69000)}$$

$$\boxed{I_{\min}=102613\text{ mm}^4}$$

Therefore, the minimum required moment of inertia is given by the central top member JK.

$$\boxed{I_{\min}=132158\text{ mm}^4}$$


## 5. Getting the New Cross Sectional Dimensions

The minimum required moment of inertia determined from the buckling analysis is:

$$I_{\min}=132158\text{ mm}^4$$

To improve buckling while also limiting how much material is used, the outer width of the square hollow cross section was increased while wall thickness of 1.5 mm was kept.

Letting b represent the unknown outer width of the square hollow cross section.

The inner width is:

$$b_{\text{inner}}=b-2(1.5)=b-3$$

![alt text](../../assets/bridge/bcs.png)

Using the moment of inertia equation:

$$I=I_{\text{outer}}-I_{\text{inner}}$$

$$I=\frac{b^4}{12}-\frac{(b-3)^4}{12}$$

Substituting the minimum required moment of inertia:

$$132158=\frac{b^4-(b-3)^4}{12}$$

$$b^4-(b-3)^4=1585896$$

Solving for the minimum outer width:

$$\boxed{b_{\min}=52.422\text{ mm}}$$

The calculated minimum outer width was rounded up to provide an easier calculation.

$$\boxed{b=55\text{ mm}}$$

Therefore, the revised cross sectional dimensions are 55 mm × 55 mm × 1.5 mm.

These dimensions will be verified against the yielding, buckling, and deflection requirements.


## 6. Revised Cross Sectional Verification

![alt text](../../assets/bridge/newcs.png)

### Cross-Sectional Area

$$A=(55)(55)-(52)(52)$$

$$\boxed{A=321\text{ mm}^2}$$

### Moment of Inertia

$$I=\frac{55(55)^3}{12}-\frac{52(52)^3}{12}$$

$$\boxed{I=153250.75\text{ mm}^4}$$

### Top Buckling

$$P_{cr}=\frac{\pi^2(69000)(153250.75)}{2000^2}$$

$$P_{cr}=26.091\text{ kN}$$

$$\boxed{FOS_B=\frac{26.091}{11.250}=2.319}$$

### Diagonal Member Buckling

$$P_{cr}=\frac{\pi^2(69000)(153250.75)}{2236.068^2}$$

$$P_{cr}=20.873\text{ kN}$$

$$\boxed{FOS_B=\frac{20.873}{6.988}=2.987}$$

### Revised Yield Verification

$$FOS_Y=\frac{240(321)}{11250}=6.848$$

## 7. Summary of Results

| Parameter | Initial Design | Revised Design |
|---|---:|---:|
| Outer width (mm) | 20 | 55 |
| Wall thickness (mm) | 1.5 | 1.5 |
| Cross-sectional area (mm²) | 111 | 321 |
| Moment of inertia (mm⁴) | 6373.25 | 153250.75 |
| Minimum yield FOS | 2.37 | 6.848 |
| Minimum Euler buckling FOS | 0.096 | 2.319 |
| Result | Fail | Pass |

The revised cross section satisfies both the yielding and Euler buckling requirements under the pedestrian loading. The failure was because of Euler buckling on the central top member.

The revised dimensions will be used in the deflection analysis, followed by final verification including member self-weight.
