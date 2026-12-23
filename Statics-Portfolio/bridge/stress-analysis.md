---
layout: default
title: Material Selection and Stress Analysis
permalink: /bridge/stress-analysis/
---

## 1. Material Selection

Three materials were considered based on their density, yield strength, modulus of elasticity, and suitability for structural applications.

| Material | Density (kg/m³) | Yield Strength (MPa) | Elastic Modulus (GPa) |
|---|---:|---:|---:|
| Structural Steel (ASTM A36) | 7850 | 248 | 200 |
| Aluminum 6061-T6 | 2700 | 240 | 69 |
| Aluminum 7075-T6 | 2800 | 503 | 72 |

These material properties were obtained from the textbook appendix.

### Justification for Material Selection

Although structural steel provides greater stiffness, its density is approximately 2.9 times that of aluminum 6061-T6.

Aluminum 7075-T6 provides greater yield strength but has a similar modulus elasticity to aluminum 6061-T6. Therefore, its higher yield strength does not necessarily provide a better improvement in elastic buckling resistance or deflection.

I selected aluminum 6061-T6 because of its low density and adequate yield strength. Since elastic buckling and deflection are also important considerations, selecting a materiall based on its higher yield strength would not necessarily result in a more efficient design.

The following material properties were used:

$$\rho=2700\text{ kg/m}^3$$

$$E=69\text{ GPa}$$

$$\sigma_Y=240\text{ MPa}$$

## 2. Cross-Sectional Geometry

I selected a square hollow cross sectionfor all members because it distributes material away from the centroid while maintaining flat surfaces for connections.


![alt text](../../assets/bridge/hallow.png)

## 3. Minimum Required Cross-Sectional Area

From the internal member-force analysis:

$$F_{T,\max}=10.625\text{ kN}$$

$$F_{C,\max}=11.250\text{ kN}$$

The normal stress equation is:

$$\sigma=\frac{F}{A}$$

The factor of safety against yielding is:

$$FOS_Y=\frac{\sigma_Y}{|\sigma|}$$

Substituting and rearranging:

$$A_{\min}=\frac{FOS_Y|F|}{\sigma_Y}$$

### Tension Members

$$A_{\min,T}=\frac{2(10625)}{240}$$

$$\boxed{A_{\min,T}=88.54\text{ mm}^2}$$

### Compression Members

$$A_{\min,C}=\frac{2(11250)}{240}$$

$$\boxed{A_{\min,C}=93.75\text{ mm}^2}$$

Therefore, the minimum required cross-sectional area based on yielding is:

$$\boxed{A_{\min}=93.75\text{ mm}^2}$$

## 4. Initial Cross-Sectional Dimensions

From the previous calculations, the minimum required cross sectional area to prevent yielding is 93.75 mm².

Therefore, an initial square hollow cross section with an outer width of 20 mm and a wall thickness of 1.5 mm was considered.

![alt text](../../assets/bridge/hallow3.png)


### Inner Dimensions

$$20-2(1.5)=17\text{ mm}$$

### Cross-Sectional Area

The cross-sectional area was calculated by subtracting the hollow interior area from the outer square area.

$$A=A_{\text{outer}}-A_{\text{inner}}$$

$$A=(20)(20)-(17)(17)$$

$$A=400-289$$

$$\boxed{A=111\text{ mm}^2}$$

Since the calculated area of 111 mm² exceeds the minimum required area of 93.75 mm², the initial cross section satisfies the preliminary area requirement against yielding.

The proposed area exceeds the minimum required area of 93.75 mm².

## 5. Stress Analysis and Factor of Safety

### Maximum Tensile Stress

$$\sigma_T=\frac{10625}{111}$$

$$\boxed{\sigma_T=95.72\text{ MPa}}$$

$$FOS_{Y,T}=\frac{240}{95.72}=2.51$$

### Maximum Compressive Stress

$$\sigma_C=\frac{-11250}{111}$$

$$\boxed{\sigma_C=-101.35\text{ MPa}}$$

$$FOS_{Y,C}=\frac{240}{101.35}=2.37$$

### Summary of Results

| Parameter | Tension | Compression |
|---|---:|---:|
| Maximum force magnitude (kN) | 10.625 | 11.250 |
| Minimum required area (mm²) | 88.54 | 93.75 |
| Trial cross-sectional area (mm²) | 111 | 111 |
| Normal stress (MPa) | 95.72 | -101.35 |
| Yield factor of safety | 2.51 | 2.37 |
| Yield requirement | Pass | Pass |

The initial cross section satisfies the minimum factor of safety of 2.0 against yielding under pedestrian loading.

However, yielding is not the potential failure mechanism. The compression members must also be evaluated for buckling before the cross sectional dimensions can be finalized.

