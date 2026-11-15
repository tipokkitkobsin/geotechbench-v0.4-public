# Slope stability (`slope_stability`)

137 items, sorted by problem id.

---
### M4P-091

- Template: `fhwa-nhi-06-088__ex-6-1`; family: `manual_v04.fhwa-nhi-06-088`; dataset version 0.4.0
- Source: tier `manual_v04`; Soils and Foundations Reference Manual, Volume I (FHWA NHI-06-088) (2006), Ex 6-1, p. 6-30, 6-31, 6-32

**Problem**

Determine the factor of safety for a 30 ft high fill slope. The slope angle is 30º. The fill is constructed with soil having the following properties: Total unit weight, γ = 120 pcf; Effective cohesion, c′ = 500 psf; Effective friction angle, φ′ = 20º Use Taylor's chart (Figure 6-14) with the condition FS = Fc = Fφ: for an assumed common factor of safety, compute the developed friction angle by Eq. 6-21, φd = arctan(tan φ′ / Fφ), read Ns for β and φd, and compute the slope height from the inverted Eq. 6-26, H = c′ / (Fc γ Ns). The factor of safety is the common value at which this H equals the actual height. Figure 6-14 readings of the stability number Ns for a slope angle β = 30°, as printed in Examples 6-1 and 6-1a: φd = 20° gives Ns = 0.026; φd = 14°, Ns = 0.055; φd = 12.8°, Ns = 0.065; φd = 10.8°, Ns = 0.073; φd = 10°, Ns = 0.075; φd = 8°, Ns = 0.087. Interpolate linearly between these readings. For an assumed common factor of safety Fc = Fφ = 1.6, determine the slope height H given by Eq. 6-26, in ft.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `h_trial_1_ft` | 40.1 | ft | ±0.5 % |

---

### M4P-092

- Template: `fhwa-nhi-06-088__ex-6-1`; family: `manual_v04.fhwa-nhi-06-088`; dataset version 0.4.0
- Source: tier `manual_v04`; Soils and Foundations Reference Manual, Volume I (FHWA NHI-06-088) (2006), Ex 6-1, p. 6-30, 6-31, 6-32

**Problem**

Determine the factor of safety for a 30 ft high fill slope. The slope angle is 30º. The fill is constructed with soil having the following properties: Total unit weight, γ = 120 pcf; Effective cohesion, c′ = 500 psf; Effective friction angle, φ′ = 20º Use Taylor's chart (Figure 6-14) with the condition FS = Fc = Fφ: for an assumed common factor of safety, compute the developed friction angle by Eq. 6-21, φd = arctan(tan φ′ / Fφ), read Ns for β and φd, and compute the slope height from the inverted Eq. 6-26, H = c′ / (Fc γ Ns). The factor of safety is the common value at which this H equals the actual height. Figure 6-14 readings of the stability number Ns for a slope angle β = 30°, as printed in Examples 6-1 and 6-1a: φd = 20° gives Ns = 0.026; φd = 14°, Ns = 0.055; φd = 12.8°, Ns = 0.065; φd = 10.8°, Ns = 0.073; φd = 10°, Ns = 0.075; φd = 8°, Ns = 0.087. Interpolate linearly between these readings. For an assumed common factor of safety Fc = Fφ = 1.9, determine the slope height H given by Eq. 6-26, in ft.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `h_trial_2_ft` | 30.04 | ft | ±0.5 % |

---

### M4P-093

- Template: `fhwa-nhi-06-088__ex-6-1`; family: `manual_v04.fhwa-nhi-06-088`; dataset version 0.4.0
- Source: tier `manual_v04`; Soils and Foundations Reference Manual, Volume I (FHWA NHI-06-088) (2006), Ex 6-1, p. 6-30, 6-31, 6-32

**Problem**

Determine the factor of safety for a 30 ft high fill slope. The slope angle is 30º. The fill is constructed with soil having the following properties: Total unit weight, γ = 120 pcf; Effective cohesion, c′ = 500 psf; Effective friction angle, φ′ = 20º Use Taylor's chart (Figure 6-14) with the condition FS = Fc = Fφ: for an assumed common factor of safety, compute the developed friction angle by Eq. 6-21, φd = arctan(tan φ′ / Fφ), read Ns for β and φd, and compute the slope height from the inverted Eq. 6-26, H = c′ / (Fc γ Ns). The factor of safety is the common value at which this H equals the actual height. Figure 6-14 readings of the stability number Ns for a slope angle β = 30°, as printed in Examples 6-1 and 6-1a: φd = 20° gives Ns = 0.026; φd = 14°, Ns = 0.055; φd = 12.8°, Ns = 0.065; φd = 10.8°, Ns = 0.073; φd = 10°, Ns = 0.075; φd = 8°, Ns = 0.087. Interpolate linearly between these readings. Determine the minimum factor of safety FS of the slope with respect to shearing strength (dimensionless).

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `fs` | 1.9 | dimensionless | ±2.64 % |

---

### M4P-101

- Template: `fhwa-nhi-06-088__ex-6-2`; family: `manual_v04.fhwa-nhi-06-088`; dataset version 0.4.0
- Source: tier `manual_v04`; Soils and Foundations Reference Manual, Volume I (FHWA NHI-06-088) (2006), Ex 6-2, p. 6-40, 6-41, 6-42

**Problem**

Figure 6-20 shows a 35 ft high slope with a grade of 1.5H:1V. The soil properties within the slope and under it are shown on the figure. Groundwater is immediately under the slope. Calculate the factor of safety for a toe circle by using total stress analysis based on the soil properties shown. (Note: The circle in Figure 6-20 is plotted in Step 5 of the solution.) Figure 6-20 (Data for Example 6-2): within the 35 ft slope, γt = 120 pcf, φu = 20º, cu = 500 psf; the foundation layer below the toe, 25 ft thick, γt = 120 pcf, φu = 0º, cu = 1,000 psf; the water table is at the level of the toe. The plotted toe circle subtends δ1 = 54º within the slope and δ2 = 29º within the foundation. Use Janbu's charts (Figure 6-19) for a toe circle. There is no tension crack, no surcharge on the slope, no water above the toe and no seepage out of the slope, so the correction factors μt, μq, μw and μ′w are all 1.0. Pd = (γH + q − γwHw)/(μt μq μw) by Eq. 6-27 and Pe = (γH + q − γwH′w)/(μq μ′w) by Eq. 6-29. λCφ = Pe tanφ / c by Eq. 6-30; for the first estimate take the strength of the soil within the slope height. Then average the strength along the circle in proportion to the subtended angles, cav = (δ1 c1 + δ2 c2)/(δ1 + δ2) and tan φav = (δ1 tan φ1 + δ2 tan φ2)/(δ1 + δ2), recompute λCφ with cav and tan φav, and compute FS = Ncf cav / Pd (Eq. 6-31). From Figure 6-19, the critical stability number is Ncf = 10.0 for b = 1.5 and λCφ = 1.5. Determine the driving pressure Pd, in psf.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `p_d_psf` | 4200 | psf | ±1.2 % |

---

### M4P-102

- Template: `fhwa-nhi-06-088__ex-6-2`; family: `manual_v04.fhwa-nhi-06-088`; dataset version 0.4.0
- Source: tier `manual_v04`; Soils and Foundations Reference Manual, Volume I (FHWA NHI-06-088) (2006), Ex 6-2, p. 6-40, 6-41, 6-42

**Problem**

Figure 6-20 shows a 35 ft high slope with a grade of 1.5H:1V. The soil properties within the slope and under it are shown on the figure. Groundwater is immediately under the slope. Calculate the factor of safety for a toe circle by using total stress analysis based on the soil properties shown. (Note: The circle in Figure 6-20 is plotted in Step 5 of the solution.) Figure 6-20 (Data for Example 6-2): within the 35 ft slope, γt = 120 pcf, φu = 20º, cu = 500 psf; the foundation layer below the toe, 25 ft thick, γt = 120 pcf, φu = 0º, cu = 1,000 psf; the water table is at the level of the toe. The plotted toe circle subtends δ1 = 54º within the slope and δ2 = 29º within the foundation. Use Janbu's charts (Figure 6-19) for a toe circle. There is no tension crack, no surcharge on the slope, no water above the toe and no seepage out of the slope, so the correction factors μt, μq, μw and μ′w are all 1.0. Pd = (γH + q − γwHw)/(μt μq μw) by Eq. 6-27 and Pe = (γH + q − γwH′w)/(μq μ′w) by Eq. 6-29. λCφ = Pe tanφ / c by Eq. 6-30; for the first estimate take the strength of the soil within the slope height. Then average the strength along the circle in proportion to the subtended angles, cav = (δ1 c1 + δ2 c2)/(δ1 + δ2) and tan φav = (δ1 tan φ1 + δ2 tan φ2)/(δ1 + δ2), recompute λCφ with cav and tan φav, and compute FS = Ncf cav / Pd (Eq. 6-31). From Figure 6-19, the critical stability number is Ncf = 10.0 for b = 1.5 and λCφ = 1.5. Determine the first estimate of the parameter λCφ, using the strength of the soil within the slope height (dimensionless).

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `lambda_c_phi_trial_1` | 3.06 | dimensionless | ±0.5 % |

---

### M4P-104

- Template: `fhwa-nhi-06-088__ex-6-2`; family: `manual_v04.fhwa-nhi-06-088`; dataset version 0.4.0
- Source: tier `manual_v04`; Soils and Foundations Reference Manual, Volume I (FHWA NHI-06-088) (2006), Ex 6-2, p. 6-40, 6-41, 6-42

**Problem**

Figure 6-20 shows a 35 ft high slope with a grade of 1.5H:1V. The soil properties within the slope and under it are shown on the figure. Groundwater is immediately under the slope. Calculate the factor of safety for a toe circle by using total stress analysis based on the soil properties shown. (Note: The circle in Figure 6-20 is plotted in Step 5 of the solution.) Figure 6-20 (Data for Example 6-2): within the 35 ft slope, γt = 120 pcf, φu = 20º, cu = 500 psf; the foundation layer below the toe, 25 ft thick, γt = 120 pcf, φu = 0º, cu = 1,000 psf; the water table is at the level of the toe. The plotted toe circle subtends δ1 = 54º within the slope and δ2 = 29º within the foundation. Use Janbu's charts (Figure 6-19) for a toe circle. There is no tension crack, no surcharge on the slope, no water above the toe and no seepage out of the slope, so the correction factors μt, μq, μw and μ′w are all 1.0. Pd = (γH + q − γwHw)/(μt μq μw) by Eq. 6-27 and Pe = (γH + q − γwH′w)/(μq μ′w) by Eq. 6-29. λCφ = Pe tanφ / c by Eq. 6-30; for the first estimate take the strength of the soil within the slope height. Then average the strength along the circle in proportion to the subtended angles, cav = (δ1 c1 + δ2 c2)/(δ1 + δ2) and tan φav = (δ1 tan φ1 + δ2 tan φ2)/(δ1 + δ2), recompute λCφ with cav and tan φav, and compute FS = Ncf cav / Pd (Eq. 6-31). From Figure 6-19, the critical stability number is Ncf = 10.0 for b = 1.5 and λCφ = 1.5. Determine the angle-weighted average cohesion cav along the circle, in psf.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `c_av_psf` | 674.7 | psf | ±0.5 % |

---

### M4P-105

- Template: `fhwa-nhi-06-088__ex-6-2`; family: `manual_v04.fhwa-nhi-06-088`; dataset version 0.4.0
- Source: tier `manual_v04`; Soils and Foundations Reference Manual, Volume I (FHWA NHI-06-088) (2006), Ex 6-2, p. 6-40, 6-41, 6-42

**Problem**

Figure 6-20 shows a 35 ft high slope with a grade of 1.5H:1V. The soil properties within the slope and under it are shown on the figure. Groundwater is immediately under the slope. Calculate the factor of safety for a toe circle by using total stress analysis based on the soil properties shown. (Note: The circle in Figure 6-20 is plotted in Step 5 of the solution.) Figure 6-20 (Data for Example 6-2): within the 35 ft slope, γt = 120 pcf, φu = 20º, cu = 500 psf; the foundation layer below the toe, 25 ft thick, γt = 120 pcf, φu = 0º, cu = 1,000 psf; the water table is at the level of the toe. The plotted toe circle subtends δ1 = 54º within the slope and δ2 = 29º within the foundation. Use Janbu's charts (Figure 6-19) for a toe circle. There is no tension crack, no surcharge on the slope, no water above the toe and no seepage out of the slope, so the correction factors μt, μq, μw and μ′w are all 1.0. Pd = (γH + q − γwHw)/(μt μq μw) by Eq. 6-27 and Pe = (γH + q − γwH′w)/(μq μ′w) by Eq. 6-29. λCφ = Pe tanφ / c by Eq. 6-30; for the first estimate take the strength of the soil within the slope height. Then average the strength along the circle in proportion to the subtended angles, cav = (δ1 c1 + δ2 c2)/(δ1 + δ2) and tan φav = (δ1 tan φ1 + δ2 tan φ2)/(δ1 + δ2), recompute λCφ with cav and tan φav, and compute FS = Ncf cav / Pd (Eq. 6-31). From Figure 6-19, the critical stability number is Ncf = 10.0 for b = 1.5 and λCφ = 1.5. Determine the angle-weighted average tan φav along the circle (dimensionless) and the corresponding φav, in degrees.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `tan_phi_av` | 0.236 | dimensionless | ±0.5 % |
| `phi_av_deg` | 13.3 | deg | ±0.5 % |

---

### M4P-106

- Template: `fhwa-nhi-06-088__ex-6-2`; family: `manual_v04.fhwa-nhi-06-088`; dataset version 0.4.0
- Source: tier `manual_v04`; Soils and Foundations Reference Manual, Volume I (FHWA NHI-06-088) (2006), Ex 6-2, p. 6-40, 6-41, 6-42

**Problem**

Figure 6-20 shows a 35 ft high slope with a grade of 1.5H:1V. The soil properties within the slope and under it are shown on the figure. Groundwater is immediately under the slope. Calculate the factor of safety for a toe circle by using total stress analysis based on the soil properties shown. (Note: The circle in Figure 6-20 is plotted in Step 5 of the solution.) Figure 6-20 (Data for Example 6-2): within the 35 ft slope, γt = 120 pcf, φu = 20º, cu = 500 psf; the foundation layer below the toe, 25 ft thick, γt = 120 pcf, φu = 0º, cu = 1,000 psf; the water table is at the level of the toe. The plotted toe circle subtends δ1 = 54º within the slope and δ2 = 29º within the foundation. Use Janbu's charts (Figure 6-19) for a toe circle. There is no tension crack, no surcharge on the slope, no water above the toe and no seepage out of the slope, so the correction factors μt, μq, μw and μ′w are all 1.0. Pd = (γH + q − γwHw)/(μt μq μw) by Eq. 6-27 and Pe = (γH + q − γwH′w)/(μq μ′w) by Eq. 6-29. λCφ = Pe tanφ / c by Eq. 6-30; for the first estimate take the strength of the soil within the slope height. Then average the strength along the circle in proportion to the subtended angles, cav = (δ1 c1 + δ2 c2)/(δ1 + δ2) and tan φav = (δ1 tan φ1 + δ2 tan φ2)/(δ1 + δ2), recompute λCφ with cav and tan φav, and compute FS = Ncf cav / Pd (Eq. 6-31). From Figure 6-19, the critical stability number is Ncf = 10.0 for b = 1.5 and λCφ = 1.5. Determine the recomputed parameter λCφ using cav and tan φav (dimensionless).

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `lambda_c_phi_trial_2` | 1.47 | dimensionless | ±0.5 % |

---

### M4P-108

- Template: `fhwa-nhi-06-088__ex-6-2`; family: `manual_v04.fhwa-nhi-06-088`; dataset version 0.4.0
- Source: tier `manual_v04`; Soils and Foundations Reference Manual, Volume I (FHWA NHI-06-088) (2006), Ex 6-2, p. 6-40, 6-41, 6-42

**Problem**

Figure 6-20 shows a 35 ft high slope with a grade of 1.5H:1V. The soil properties within the slope and under it are shown on the figure. Groundwater is immediately under the slope. Calculate the factor of safety for a toe circle by using total stress analysis based on the soil properties shown. (Note: The circle in Figure 6-20 is plotted in Step 5 of the solution.) Figure 6-20 (Data for Example 6-2): within the 35 ft slope, γt = 120 pcf, φu = 20º, cu = 500 psf; the foundation layer below the toe, 25 ft thick, γt = 120 pcf, φu = 0º, cu = 1,000 psf; the water table is at the level of the toe. The plotted toe circle subtends δ1 = 54º within the slope and δ2 = 29º within the foundation. Use Janbu's charts (Figure 6-19) for a toe circle. There is no tension crack, no surcharge on the slope, no water above the toe and no seepage out of the slope, so the correction factors μt, μq, μw and μ′w are all 1.0. Pd = (γH + q − γwHw)/(μt μq μw) by Eq. 6-27 and Pe = (γH + q − γwH′w)/(μq μ′w) by Eq. 6-29. λCφ = Pe tanφ / c by Eq. 6-30; for the first estimate take the strength of the soil within the slope height. Then average the strength along the circle in proportion to the subtended angles, cav = (δ1 c1 + δ2 c2)/(δ1 + δ2) and tan φav = (δ1 tan φ1 + δ2 tan φ2)/(δ1 + δ2), recompute λCφ with cav and tan φav, and compute FS = Ncf cav / Pd (Eq. 6-31). From Figure 6-19, the critical stability number is Ncf = 10.0 for b = 1.5 and λCφ = 1.5. Determine the factor of safety FS of the toe circle (dimensionless).

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `fs` | 1.61 | dimensionless | ±0.5 % |

---

### M4P-111

- Template: `fhwa-nhi-06-088__ex-6-3`; family: `manual_v04.fhwa-nhi-06-088`; dataset version 0.4.0
- Source: tier `manual_v04`; Soils and Foundations Reference Manual, Volume I (FHWA NHI-06-088) (2006), Ex 6-3, p. 6-46, 6-47

**Problem**

Find the safety factor for the 20 ft high embankment illustrated in Figure 6-23 by using the simple sliding block method and Rankine earth pressure coefficients. Consider a 1 ft wide strip of the embankment into the plane of the paper. Figure 6-23: a 20′ embankment with a 2H:1V slope, γt = 110 pcf, φ = 30°, on a 10′ layer with γt = 110 pcf, φ = 30°, over a 1′ soft clay layer c = 400 psf on firm material; the water table is at the top of the soft clay layer. The active wedge extends from the embankment top down to the clay (dashed lines), the central block lies between the vertical lines through the crest and the toe of the slope, and the passive wedge extends from the ground surface at the toe down to the clay. Use the simple sliding block method with Rankine coefficients: Ka = tan²(45 − φ/2), Kp = tan²(45 + φ/2); active driving force Pa = ½ γt H² Ka over the full height from the embankment top to the top of the clay (Eq. 6-34), using γt as the water table is below the failure plane; central block resistance cl = cohesion of the clay times the base length of the central block between the verticals through crest and toe; passive resisting force Pp = ½ γt H² Kp over the height from the toe ground surface to the top of the clay (Eq. 6-35); safety factor = (cl + Pp)/Pa (Eq. 6-33). Determine the Rankine active earth pressure coefficient Ka (dimensionless).

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `k_a` | 0.33 | dimensionless | ±1.52 % |

---

### M4P-112

- Template: `fhwa-nhi-06-088__ex-6-3`; family: `manual_v04.fhwa-nhi-06-088`; dataset version 0.4.0
- Source: tier `manual_v04`; Soils and Foundations Reference Manual, Volume I (FHWA NHI-06-088) (2006), Ex 6-3, p. 6-46, 6-47

**Problem**

Find the safety factor for the 20 ft high embankment illustrated in Figure 6-23 by using the simple sliding block method and Rankine earth pressure coefficients. Consider a 1 ft wide strip of the embankment into the plane of the paper. Figure 6-23: a 20′ embankment with a 2H:1V slope, γt = 110 pcf, φ = 30°, on a 10′ layer with γt = 110 pcf, φ = 30°, over a 1′ soft clay layer c = 400 psf on firm material; the water table is at the top of the soft clay layer. The active wedge extends from the embankment top down to the clay (dashed lines), the central block lies between the vertical lines through the crest and the toe of the slope, and the passive wedge extends from the ground surface at the toe down to the clay. Use the simple sliding block method with Rankine coefficients: Ka = tan²(45 − φ/2), Kp = tan²(45 + φ/2); active driving force Pa = ½ γt H² Ka over the full height from the embankment top to the top of the clay (Eq. 6-34), using γt as the water table is below the failure plane; central block resistance cl = cohesion of the clay times the base length of the central block between the verticals through crest and toe; passive resisting force Pp = ½ γt H² Kp over the height from the toe ground surface to the top of the clay (Eq. 6-35); safety factor = (cl + Pp)/Pa (Eq. 6-33). Determine the active driving force Pa on the 1 ft strip, in kips.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `p_a_kips` | 16.5 | kips | ±0.5 % |

---

### M4P-113

- Template: `fhwa-nhi-06-088__ex-6-3`; family: `manual_v04.fhwa-nhi-06-088`; dataset version 0.4.0
- Source: tier `manual_v04`; Soils and Foundations Reference Manual, Volume I (FHWA NHI-06-088) (2006), Ex 6-3, p. 6-46, 6-47

**Problem**

Find the safety factor for the 20 ft high embankment illustrated in Figure 6-23 by using the simple sliding block method and Rankine earth pressure coefficients. Consider a 1 ft wide strip of the embankment into the plane of the paper. Figure 6-23: a 20′ embankment with a 2H:1V slope, γt = 110 pcf, φ = 30°, on a 10′ layer with γt = 110 pcf, φ = 30°, over a 1′ soft clay layer c = 400 psf on firm material; the water table is at the top of the soft clay layer. The active wedge extends from the embankment top down to the clay (dashed lines), the central block lies between the vertical lines through the crest and the toe of the slope, and the passive wedge extends from the ground surface at the toe down to the clay. Use the simple sliding block method with Rankine coefficients: Ka = tan²(45 − φ/2), Kp = tan²(45 + φ/2); active driving force Pa = ½ γt H² Ka over the full height from the embankment top to the top of the clay (Eq. 6-34), using γt as the water table is below the failure plane; central block resistance cl = cohesion of the clay times the base length of the central block between the verticals through crest and toe; passive resisting force Pp = ½ γt H² Kp over the height from the toe ground surface to the top of the clay (Eq. 6-35); safety factor = (cl + Pp)/Pa (Eq. 6-33). Determine the central block resistance cl on the 1 ft strip, in kips.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `cl_kips` | 16 | kips | ±0.5 % |

---

### M4P-114

- Template: `fhwa-nhi-06-088__ex-6-3`; family: `manual_v04.fhwa-nhi-06-088`; dataset version 0.4.0
- Source: tier `manual_v04`; Soils and Foundations Reference Manual, Volume I (FHWA NHI-06-088) (2006), Ex 6-3, p. 6-46, 6-47

**Problem**

Find the safety factor for the 20 ft high embankment illustrated in Figure 6-23 by using the simple sliding block method and Rankine earth pressure coefficients. Consider a 1 ft wide strip of the embankment into the plane of the paper. Figure 6-23: a 20′ embankment with a 2H:1V slope, γt = 110 pcf, φ = 30°, on a 10′ layer with γt = 110 pcf, φ = 30°, over a 1′ soft clay layer c = 400 psf on firm material; the water table is at the top of the soft clay layer. The active wedge extends from the embankment top down to the clay (dashed lines), the central block lies between the vertical lines through the crest and the toe of the slope, and the passive wedge extends from the ground surface at the toe down to the clay. Use the simple sliding block method with Rankine coefficients: Ka = tan²(45 − φ/2), Kp = tan²(45 + φ/2); active driving force Pa = ½ γt H² Ka over the full height from the embankment top to the top of the clay (Eq. 6-34), using γt as the water table is below the failure plane; central block resistance cl = cohesion of the clay times the base length of the central block between the verticals through crest and toe; passive resisting force Pp = ½ γt H² Kp over the height from the toe ground surface to the top of the clay (Eq. 6-35); safety factor = (cl + Pp)/Pa (Eq. 6-33). Determine the Rankine passive earth pressure coefficient Kp (dimensionless).

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `k_p` | 3 | dimensionless | ±1.67 % |

---

### M4P-115

- Template: `fhwa-nhi-06-088__ex-6-3`; family: `manual_v04.fhwa-nhi-06-088`; dataset version 0.4.0
- Source: tier `manual_v04`; Soils and Foundations Reference Manual, Volume I (FHWA NHI-06-088) (2006), Ex 6-3, p. 6-46, 6-47

**Problem**

Find the safety factor for the 20 ft high embankment illustrated in Figure 6-23 by using the simple sliding block method and Rankine earth pressure coefficients. Consider a 1 ft wide strip of the embankment into the plane of the paper. Figure 6-23: a 20′ embankment with a 2H:1V slope, γt = 110 pcf, φ = 30°, on a 10′ layer with γt = 110 pcf, φ = 30°, over a 1′ soft clay layer c = 400 psf on firm material; the water table is at the top of the soft clay layer. The active wedge extends from the embankment top down to the clay (dashed lines), the central block lies between the vertical lines through the crest and the toe of the slope, and the passive wedge extends from the ground surface at the toe down to the clay. Use the simple sliding block method with Rankine coefficients: Ka = tan²(45 − φ/2), Kp = tan²(45 + φ/2); active driving force Pa = ½ γt H² Ka over the full height from the embankment top to the top of the clay (Eq. 6-34), using γt as the water table is below the failure plane; central block resistance cl = cohesion of the clay times the base length of the central block between the verticals through crest and toe; passive resisting force Pp = ½ γt H² Kp over the height from the toe ground surface to the top of the clay (Eq. 6-35); safety factor = (cl + Pp)/Pa (Eq. 6-33). Determine the passive resisting force Pp on the 1 ft strip, in kips.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `p_p_kips` | 16.5 | kips | ±0.5 % |

---

### M4P-116

- Template: `fhwa-nhi-06-088__ex-6-3`; family: `manual_v04.fhwa-nhi-06-088`; dataset version 0.4.0
- Source: tier `manual_v04`; Soils and Foundations Reference Manual, Volume I (FHWA NHI-06-088) (2006), Ex 6-3, p. 6-46, 6-47

**Problem**

Find the safety factor for the 20 ft high embankment illustrated in Figure 6-23 by using the simple sliding block method and Rankine earth pressure coefficients. Consider a 1 ft wide strip of the embankment into the plane of the paper. Figure 6-23: a 20′ embankment with a 2H:1V slope, γt = 110 pcf, φ = 30°, on a 10′ layer with γt = 110 pcf, φ = 30°, over a 1′ soft clay layer c = 400 psf on firm material; the water table is at the top of the soft clay layer. The active wedge extends from the embankment top down to the clay (dashed lines), the central block lies between the vertical lines through the crest and the toe of the slope, and the passive wedge extends from the ground surface at the toe down to the clay. Use the simple sliding block method with Rankine coefficients: Ka = tan²(45 − φ/2), Kp = tan²(45 + φ/2); active driving force Pa = ½ γt H² Ka over the full height from the embankment top to the top of the clay (Eq. 6-34), using γt as the water table is below the failure plane; central block resistance cl = cohesion of the clay times the base length of the central block between the verticals through crest and toe; passive resisting force Pp = ½ γt H² Kp over the height from the toe ground surface to the top of the clay (Eq. 6-35); safety factor = (cl + Pp)/Pa (Eq. 6-33). Determine the safety factor of the embankment against sliding (dimensionless).

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `fs` | 1.97 | dimensionless | ±0.5 % |

---

### M4P-141

- Template: `fhwa-nhi-06-088__fig-6-6-example`; family: `manual_v04.fhwa-nhi-06-088`; dataset version 0.4.0
- Source: tier `manual_v04`; Soils and Foundations Reference Manual, Volume I (FHWA NHI-06-088) (2006), Fig 6-6 example, p. 6-10

**Problem**

For example, the factor of safety for the proposed embankment illustrated in Figure 6-6 can be computed as follows: Figure 6-6 (Example proposed embankment): a fill 30 ft high, γFill = 130 pcf, placed on soft clay with C = 1100 psf, underlain by a firm base. Use the simple rule of thumb of Eq. 6-13 for a preliminary factor of safety against circular arc failure of an embankment on a clay foundation without free water: FS ≅ 6 c / (γFill × HFill), where c is the unit cohesion of the clay foundation soil (psf), γFill the unit weight of the fill (pcf) and HFill the height of the fill (ft). Determine the rule-of-thumb factor of safety FS of the embankment against circular arc failure (dimensionless).

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `fs` | 1.69 | dimensionless | ±0.5 % |

---

### M4P-183

- Template: `fhwa-nhi-06-089__ex-a.5-apple-freeway`; family: `manual_v04.fhwa-nhi-06-089`; dataset version 0.4.0
- Source: tier `manual_v04`; Soils and Foundations Reference Manual, Volume II (FHWA NHI-06-089) (2006), Ex A.5 (Apple Freeway), p. A.5-2, A.5-3, A.5-4, A.5-5, A.5-6, A.5-7, A.5-8, A.5-9, A.5-11, A.5-14, A.5-15, A.5-16

**Problem**

Given: The proposed embankment geometry as shown in Figure A.5-2 and the embankment and foundation soil properties at the east approach as provided in Table A.5-1. Assume that the shallow (≈ 3′) surface layer of organic material shown in the idealized soil profile (Figure A.4-2) has been removed and replaced with select material having the same properties as the embankment fill. Required: Perform hand calculations based on the Ordinary Method of Slices to compute the minimum factor of safety of the I-0 approach embankment at the east abutment. Compare the minimum factor of safety obtained from the hand calculations with the minimum factors of safety obtained from computer analyses based on the Ordinary Method of Slices and Bishop's Method. Perform hand calculations based on the sliding (Rankine) block method to compute the minimum factor of safety of the I-0 approach embankment at the east abutment and compare the result with the results obtained from the two circular arc type failure analyses. Determine critical failure mode. Perform hand calculations to assess the potential for lateral squeeze of the embankment foundation soils at this location. Table A.5-1, Geotechnical engineering properties of embankment and foundation soils, East Abutment (Boring BAF-4): Embankment fill: c = 0 psf, φ′ = 40°, γt = 130 pcf. Sand: c = 0 psf, φ′ = 36°, γt = 110 pcf, γsat = 110 pcf, γb = 50 pcf. Silty clay: c = 1,100 psf, φ′ = 0, γt = 125 pcf, γsat = 125 pcf, γb = 65 pcf. Gravel: c = 0 psf, φ′ = 43°, γt = 130 pcf, γsat = 130 pcf, γb = 70 pcf. Figure A.5-2 (Idealized design soil profile, East Abutment): a 33 ft high fill embankment with a 2:1 side slope rests on a 7 ft sand layer, underlain by 35 ft of clay over dense gravel; beyond the toe of the slope the ground surface is 10 ft above the top of the clay, and the clay thins to 25 ft at the left edge of the section; the water table lies within the sand layer. Trial failure circle for the hand solution (the center and radius are those of the minimum-FS circle of the computer solution by Bishop's Method). The soil mass above the arc is divided into 16 vertical slices, numbered from the embankment crest (Slice 1) to the toe side (Slice 16). For each slice the thickness of each stratum is given at the two vertical sides of the slice (one value when equal at both sides); the slice weight per foot of length uses the mean of the two side heights times the width. α is the angle at the circle center between the vertical and the radius to the middle of the slice base (positive on the crest side); l is the chord length of the slice base used in place of the arc length. Slice 1: width 15 ft; fill (130 pcf) 33 ft at one side tapering to 0 ft; α = +60°, chord length l = 36 ft; base in fill, c = 0, φ = 40°, pore water pressure u = 0 psf. Slice 2: width 2 ft; fill (130 pcf) 33 ft; sand (110 pcf) 2 ft tapering to 0 ft; α = +54°, chord length l = 3 ft; base in sand, c = 0, φ = 36°, pore water pressure u = 0 psf. Slice 3: width 4 ft; fill (130 pcf) 33 ft; sand (110 pcf) 7 ft and 2 ft at the two sides; α = +51°, chord length l = 7 ft; base in sand, c = 0, φ = 36°, pore water pressure u = 150 psf. Slice 4: width 12 ft; fill (130 pcf) 33 ft; sand (110 pcf) 7 ft; clay (125 pcf) 12 ft tapering to 0 ft; α = +43°, chord length l = 17 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 5: width 12 ft; fill (130 pcf) 33 ft; sand (110 pcf) 7 ft; clay (125 pcf) 19 ft and 12 ft; α = +34°, chord length l = 15 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 6: width 12 ft; fill (130 pcf) 33 ft; sand (110 pcf) 7 ft; clay (125 pcf) 25 ft and 19 ft; α = +25°, chord length l = 15 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 7: width 12 ft; fill (130 pcf) 27 ft and 33 ft; sand (110 pcf) 7 ft; clay (125 pcf) 25 ft and 28 ft; α = +16°, chord length l = 13 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 8: width 12 ft; fill (130 pcf) 20 ft and 27 ft; sand (110 pcf) 7 ft; clay (125 pcf) 30 ft and 28 ft; α = +9°, chord length l = 13 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 9: width 12 ft; fill (130 pcf) 14 ft and 20 ft; sand (110 pcf) 7 ft; clay (125 pcf) 30 ft; α = +1°, chord length l = 12 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 10: width 12 ft; fill (130 pcf) 9 ft and 14 ft; sand (110 pcf) 7 ft; clay (125 pcf) 28 ft and 30 ft; α = −7°, chord length l = 12 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 11: width 12 ft; fill (130 pcf) 9 ft and 3 ft; sand (110 pcf) 7 ft; clay (125 pcf) 25 ft and 28 ft; α = −15°, chord length l = 13 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 12: width 13 ft; soil at 110 pcf 10 ft; clay (125 pcf) 19 ft and 25 ft; α = −24°, chord length l = 14 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 13: width 12 ft; soil at 110 pcf 10 ft; clay (125 pcf) 12 ft and 19 ft; α = −32°, chord length l = 14 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 14: width 12 ft; soil at 110 pcf 10 ft; clay (125 pcf) 12 ft tapering to 0 ft; α = −42°, chord length l = 16 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 15: width 4 ft; sand (110 pcf) 10 ft and 5 ft at the two sides; α = −49°, chord length l = 6.5 ft; base in sand, c = 0, φ = 36°, pore water pressure u = 150 psf. Slice 16: width 4 ft; sand (110 pcf) 5 ft tapering to 0 ft; α = −53°, chord length l = 6.5 ft; base in sand, c = 0, φ = 36°, pore water pressure u = 0 psf. Use the Ordinary Method of Slices (hand solution) for a unit thickness into the plane of the paper: T = WT sin α (driving), N′ = WT cos α − u l, frictional resistance N′ tan φ, cohesive resistance c l, and FS = [Σ N′ tan φ + Σ c l] / Σ WT sin α (Equations 6-14 to 6-20). Sliding block trial (Figure A.5-11): Rankine active wedge behind the embankment crest through the 33 ft of fill (γt = 130 pcf, φ = 40°) and the 7 ft of sand (γt = 110 pcf, φ = 36°) down to the top of the clay; under the embankment the water table is 2 ft below the top of the sand, so 2 ft of sand lies above it and 5 ft below it. Rankine passive wedge beyond the toe in 10 ft of sand (γt = 110 pcf, φ = 36°), with the water table 5 ft below the ground surface (5 ft above, 5 ft below). Below the water table use the buoyant unit weight of the sand, γb = 50 pcf. The central block slides on the top of the clay (c = 1,100 psf) over a length L = 60 ft. Use Rankine coefficients Ka = tan²(45° − φ/2) and Kp = tan²(45° + φ/2); compute pressures and forces in kips (1 kip = 1,000 lbs) for a unit thickness; FS = (Pp + cL) / Pa. For Slice 15, determine the total weight WT, the tangential driving force T, the effective normal force N′ = WT cos α − u l and the frictional resistance N′ tan φ, in lbs.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `w_t_slice15_lb` | 3300 | lbs | ±1.52 % |
| `t_slice15_lb` | -2491 | lbs | ±0.5 % |
| `n_eff_slice15_lb` | 1190 | lbs | ±0.5 % |
| `n_tan_phi_slice15_lb` | 865 | lbs | ±0.5 % |

---

### M4P-184

- Template: `fhwa-nhi-06-089__ex-a.5-apple-freeway`; family: `manual_v04.fhwa-nhi-06-089`; dataset version 0.4.0
- Source: tier `manual_v04`; Soils and Foundations Reference Manual, Volume II (FHWA NHI-06-089) (2006), Ex A.5 (Apple Freeway), p. A.5-2, A.5-3, A.5-4, A.5-5, A.5-6, A.5-7, A.5-8, A.5-9, A.5-11, A.5-14, A.5-15, A.5-16

**Problem**

Given: The proposed embankment geometry as shown in Figure A.5-2 and the embankment and foundation soil properties at the east approach as provided in Table A.5-1. Assume that the shallow (≈ 3′) surface layer of organic material shown in the idealized soil profile (Figure A.4-2) has been removed and replaced with select material having the same properties as the embankment fill. Required: Perform hand calculations based on the Ordinary Method of Slices to compute the minimum factor of safety of the I-0 approach embankment at the east abutment. Compare the minimum factor of safety obtained from the hand calculations with the minimum factors of safety obtained from computer analyses based on the Ordinary Method of Slices and Bishop's Method. Perform hand calculations based on the sliding (Rankine) block method to compute the minimum factor of safety of the I-0 approach embankment at the east abutment and compare the result with the results obtained from the two circular arc type failure analyses. Determine critical failure mode. Perform hand calculations to assess the potential for lateral squeeze of the embankment foundation soils at this location. Table A.5-1, Geotechnical engineering properties of embankment and foundation soils, East Abutment (Boring BAF-4): Embankment fill: c = 0 psf, φ′ = 40°, γt = 130 pcf. Sand: c = 0 psf, φ′ = 36°, γt = 110 pcf, γsat = 110 pcf, γb = 50 pcf. Silty clay: c = 1,100 psf, φ′ = 0, γt = 125 pcf, γsat = 125 pcf, γb = 65 pcf. Gravel: c = 0 psf, φ′ = 43°, γt = 130 pcf, γsat = 130 pcf, γb = 70 pcf. Figure A.5-2 (Idealized design soil profile, East Abutment): a 33 ft high fill embankment with a 2:1 side slope rests on a 7 ft sand layer, underlain by 35 ft of clay over dense gravel; beyond the toe of the slope the ground surface is 10 ft above the top of the clay, and the clay thins to 25 ft at the left edge of the section; the water table lies within the sand layer. Trial failure circle for the hand solution (the center and radius are those of the minimum-FS circle of the computer solution by Bishop's Method). The soil mass above the arc is divided into 16 vertical slices, numbered from the embankment crest (Slice 1) to the toe side (Slice 16). For each slice the thickness of each stratum is given at the two vertical sides of the slice (one value when equal at both sides); the slice weight per foot of length uses the mean of the two side heights times the width. α is the angle at the circle center between the vertical and the radius to the middle of the slice base (positive on the crest side); l is the chord length of the slice base used in place of the arc length. Slice 1: width 15 ft; fill (130 pcf) 33 ft at one side tapering to 0 ft; α = +60°, chord length l = 36 ft; base in fill, c = 0, φ = 40°, pore water pressure u = 0 psf. Slice 2: width 2 ft; fill (130 pcf) 33 ft; sand (110 pcf) 2 ft tapering to 0 ft; α = +54°, chord length l = 3 ft; base in sand, c = 0, φ = 36°, pore water pressure u = 0 psf. Slice 3: width 4 ft; fill (130 pcf) 33 ft; sand (110 pcf) 7 ft and 2 ft at the two sides; α = +51°, chord length l = 7 ft; base in sand, c = 0, φ = 36°, pore water pressure u = 150 psf. Slice 4: width 12 ft; fill (130 pcf) 33 ft; sand (110 pcf) 7 ft; clay (125 pcf) 12 ft tapering to 0 ft; α = +43°, chord length l = 17 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 5: width 12 ft; fill (130 pcf) 33 ft; sand (110 pcf) 7 ft; clay (125 pcf) 19 ft and 12 ft; α = +34°, chord length l = 15 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 6: width 12 ft; fill (130 pcf) 33 ft; sand (110 pcf) 7 ft; clay (125 pcf) 25 ft and 19 ft; α = +25°, chord length l = 15 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 7: width 12 ft; fill (130 pcf) 27 ft and 33 ft; sand (110 pcf) 7 ft; clay (125 pcf) 25 ft and 28 ft; α = +16°, chord length l = 13 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 8: width 12 ft; fill (130 pcf) 20 ft and 27 ft; sand (110 pcf) 7 ft; clay (125 pcf) 30 ft and 28 ft; α = +9°, chord length l = 13 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 9: width 12 ft; fill (130 pcf) 14 ft and 20 ft; sand (110 pcf) 7 ft; clay (125 pcf) 30 ft; α = +1°, chord length l = 12 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 10: width 12 ft; fill (130 pcf) 9 ft and 14 ft; sand (110 pcf) 7 ft; clay (125 pcf) 28 ft and 30 ft; α = −7°, chord length l = 12 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 11: width 12 ft; fill (130 pcf) 9 ft and 3 ft; sand (110 pcf) 7 ft; clay (125 pcf) 25 ft and 28 ft; α = −15°, chord length l = 13 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 12: width 13 ft; soil at 110 pcf 10 ft; clay (125 pcf) 19 ft and 25 ft; α = −24°, chord length l = 14 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 13: width 12 ft; soil at 110 pcf 10 ft; clay (125 pcf) 12 ft and 19 ft; α = −32°, chord length l = 14 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 14: width 12 ft; soil at 110 pcf 10 ft; clay (125 pcf) 12 ft tapering to 0 ft; α = −42°, chord length l = 16 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 15: width 4 ft; sand (110 pcf) 10 ft and 5 ft at the two sides; α = −49°, chord length l = 6.5 ft; base in sand, c = 0, φ = 36°, pore water pressure u = 150 psf. Slice 16: width 4 ft; sand (110 pcf) 5 ft tapering to 0 ft; α = −53°, chord length l = 6.5 ft; base in sand, c = 0, φ = 36°, pore water pressure u = 0 psf. Use the Ordinary Method of Slices (hand solution) for a unit thickness into the plane of the paper: T = WT sin α (driving), N′ = WT cos α − u l, frictional resistance N′ tan φ, cohesive resistance c l, and FS = [Σ N′ tan φ + Σ c l] / Σ WT sin α (Equations 6-14 to 6-20). Sliding block trial (Figure A.5-11): Rankine active wedge behind the embankment crest through the 33 ft of fill (γt = 130 pcf, φ = 40°) and the 7 ft of sand (γt = 110 pcf, φ = 36°) down to the top of the clay; under the embankment the water table is 2 ft below the top of the sand, so 2 ft of sand lies above it and 5 ft below it. Rankine passive wedge beyond the toe in 10 ft of sand (γt = 110 pcf, φ = 36°), with the water table 5 ft below the ground surface (5 ft above, 5 ft below). Below the water table use the buoyant unit weight of the sand, γb = 50 pcf. The central block slides on the top of the clay (c = 1,100 psf) over a length L = 60 ft. Use Rankine coefficients Ka = tan²(45° − φ/2) and Kp = tan²(45° + φ/2); compute pressures and forces in kips (1 kip = 1,000 lbs) for a unit thickness; FS = (Pp + cL) / Pa. Over all 16 slices, determine Σ N′ tan φ, Σ c l and Σ WT sin α (in lbs) and the factor of safety FS of the trial circle by the Ordinary Method of Slices (dimensionless).

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `sum_n_tan_phi_lb` | 26591 | lbs | ±0.5 % |
| `sum_cl_lb` | 169400 | lbs | ±0.5 % |
| `sum_t_lb` | 144154 | lbs | ±0.5 % |
| `fs_oms` | 1.36 | dimensionless | ±0.5 % |

---

### M4P-187

- Template: `fhwa-nhi-06-089__ex-a.5-apple-freeway`; family: `manual_v04.fhwa-nhi-06-089`; dataset version 0.4.0
- Source: tier `manual_v04`; Soils and Foundations Reference Manual, Volume II (FHWA NHI-06-089) (2006), Ex A.5 (Apple Freeway), p. A.5-2, A.5-3, A.5-4, A.5-5, A.5-6, A.5-7, A.5-8, A.5-9, A.5-11, A.5-14, A.5-15, A.5-16

**Problem**

Given: The proposed embankment geometry as shown in Figure A.5-2 and the embankment and foundation soil properties at the east approach as provided in Table A.5-1. Assume that the shallow (≈ 3′) surface layer of organic material shown in the idealized soil profile (Figure A.4-2) has been removed and replaced with select material having the same properties as the embankment fill. Required: Perform hand calculations based on the Ordinary Method of Slices to compute the minimum factor of safety of the I-0 approach embankment at the east abutment. Compare the minimum factor of safety obtained from the hand calculations with the minimum factors of safety obtained from computer analyses based on the Ordinary Method of Slices and Bishop's Method. Perform hand calculations based on the sliding (Rankine) block method to compute the minimum factor of safety of the I-0 approach embankment at the east abutment and compare the result with the results obtained from the two circular arc type failure analyses. Determine critical failure mode. Perform hand calculations to assess the potential for lateral squeeze of the embankment foundation soils at this location. Table A.5-1, Geotechnical engineering properties of embankment and foundation soils, East Abutment (Boring BAF-4): Embankment fill: c = 0 psf, φ′ = 40°, γt = 130 pcf. Sand: c = 0 psf, φ′ = 36°, γt = 110 pcf, γsat = 110 pcf, γb = 50 pcf. Silty clay: c = 1,100 psf, φ′ = 0, γt = 125 pcf, γsat = 125 pcf, γb = 65 pcf. Gravel: c = 0 psf, φ′ = 43°, γt = 130 pcf, γsat = 130 pcf, γb = 70 pcf. Figure A.5-2 (Idealized design soil profile, East Abutment): a 33 ft high fill embankment with a 2:1 side slope rests on a 7 ft sand layer, underlain by 35 ft of clay over dense gravel; beyond the toe of the slope the ground surface is 10 ft above the top of the clay, and the clay thins to 25 ft at the left edge of the section; the water table lies within the sand layer. Trial failure circle for the hand solution (the center and radius are those of the minimum-FS circle of the computer solution by Bishop's Method). The soil mass above the arc is divided into 16 vertical slices, numbered from the embankment crest (Slice 1) to the toe side (Slice 16). For each slice the thickness of each stratum is given at the two vertical sides of the slice (one value when equal at both sides); the slice weight per foot of length uses the mean of the two side heights times the width. α is the angle at the circle center between the vertical and the radius to the middle of the slice base (positive on the crest side); l is the chord length of the slice base used in place of the arc length. Slice 1: width 15 ft; fill (130 pcf) 33 ft at one side tapering to 0 ft; α = +60°, chord length l = 36 ft; base in fill, c = 0, φ = 40°, pore water pressure u = 0 psf. Slice 2: width 2 ft; fill (130 pcf) 33 ft; sand (110 pcf) 2 ft tapering to 0 ft; α = +54°, chord length l = 3 ft; base in sand, c = 0, φ = 36°, pore water pressure u = 0 psf. Slice 3: width 4 ft; fill (130 pcf) 33 ft; sand (110 pcf) 7 ft and 2 ft at the two sides; α = +51°, chord length l = 7 ft; base in sand, c = 0, φ = 36°, pore water pressure u = 150 psf. Slice 4: width 12 ft; fill (130 pcf) 33 ft; sand (110 pcf) 7 ft; clay (125 pcf) 12 ft tapering to 0 ft; α = +43°, chord length l = 17 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 5: width 12 ft; fill (130 pcf) 33 ft; sand (110 pcf) 7 ft; clay (125 pcf) 19 ft and 12 ft; α = +34°, chord length l = 15 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 6: width 12 ft; fill (130 pcf) 33 ft; sand (110 pcf) 7 ft; clay (125 pcf) 25 ft and 19 ft; α = +25°, chord length l = 15 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 7: width 12 ft; fill (130 pcf) 27 ft and 33 ft; sand (110 pcf) 7 ft; clay (125 pcf) 25 ft and 28 ft; α = +16°, chord length l = 13 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 8: width 12 ft; fill (130 pcf) 20 ft and 27 ft; sand (110 pcf) 7 ft; clay (125 pcf) 30 ft and 28 ft; α = +9°, chord length l = 13 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 9: width 12 ft; fill (130 pcf) 14 ft and 20 ft; sand (110 pcf) 7 ft; clay (125 pcf) 30 ft; α = +1°, chord length l = 12 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 10: width 12 ft; fill (130 pcf) 9 ft and 14 ft; sand (110 pcf) 7 ft; clay (125 pcf) 28 ft and 30 ft; α = −7°, chord length l = 12 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 11: width 12 ft; fill (130 pcf) 9 ft and 3 ft; sand (110 pcf) 7 ft; clay (125 pcf) 25 ft and 28 ft; α = −15°, chord length l = 13 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 12: width 13 ft; soil at 110 pcf 10 ft; clay (125 pcf) 19 ft and 25 ft; α = −24°, chord length l = 14 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 13: width 12 ft; soil at 110 pcf 10 ft; clay (125 pcf) 12 ft and 19 ft; α = −32°, chord length l = 14 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 14: width 12 ft; soil at 110 pcf 10 ft; clay (125 pcf) 12 ft tapering to 0 ft; α = −42°, chord length l = 16 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 15: width 4 ft; sand (110 pcf) 10 ft and 5 ft at the two sides; α = −49°, chord length l = 6.5 ft; base in sand, c = 0, φ = 36°, pore water pressure u = 150 psf. Slice 16: width 4 ft; sand (110 pcf) 5 ft tapering to 0 ft; α = −53°, chord length l = 6.5 ft; base in sand, c = 0, φ = 36°, pore water pressure u = 0 psf. Use the Ordinary Method of Slices (hand solution) for a unit thickness into the plane of the paper: T = WT sin α (driving), N′ = WT cos α − u l, frictional resistance N′ tan φ, cohesive resistance c l, and FS = [Σ N′ tan φ + Σ c l] / Σ WT sin α (Equations 6-14 to 6-20). Sliding block trial (Figure A.5-11): Rankine active wedge behind the embankment crest through the 33 ft of fill (γt = 130 pcf, φ = 40°) and the 7 ft of sand (γt = 110 pcf, φ = 36°) down to the top of the clay; under the embankment the water table is 2 ft below the top of the sand, so 2 ft of sand lies above it and 5 ft below it. Rankine passive wedge beyond the toe in 10 ft of sand (γt = 110 pcf, φ = 36°), with the water table 5 ft below the ground surface (5 ft above, 5 ft below). Below the water table use the buoyant unit weight of the sand, γb = 50 pcf. The central block slides on the top of the clay (c = 1,100 psf) over a length L = 60 ft. Use Rankine coefficients Ka = tan²(45° − φ/2) and Kp = tan²(45° + φ/2); compute pressures and forces in kips (1 kip = 1,000 lbs) for a unit thickness; FS = (Pp + cL) / Pa. Determine the Rankine passive coefficient Kp of the sand (dimensionless) and the passive lateral earth pressures pp1 at the water table and pp2 at the base of the sand, in ksf.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `kp` | 3.85 | dimensionless | ±0.5 % |
| `pp1_ksf` | 2.1 | ksf | ±2.39 % |
| `pp2_ksf` | 3.1 | ksf | ±1.62 % |

---

### M4P-188

- Template: `fhwa-nhi-06-089__ex-a.5-apple-freeway`; family: `manual_v04.fhwa-nhi-06-089`; dataset version 0.4.0
- Source: tier `manual_v04`; Soils and Foundations Reference Manual, Volume II (FHWA NHI-06-089) (2006), Ex A.5 (Apple Freeway), p. A.5-2, A.5-3, A.5-4, A.5-5, A.5-6, A.5-7, A.5-8, A.5-9, A.5-11, A.5-14, A.5-15, A.5-16

**Problem**

Given: The proposed embankment geometry as shown in Figure A.5-2 and the embankment and foundation soil properties at the east approach as provided in Table A.5-1. Assume that the shallow (≈ 3′) surface layer of organic material shown in the idealized soil profile (Figure A.4-2) has been removed and replaced with select material having the same properties as the embankment fill. Required: Perform hand calculations based on the Ordinary Method of Slices to compute the minimum factor of safety of the I-0 approach embankment at the east abutment. Compare the minimum factor of safety obtained from the hand calculations with the minimum factors of safety obtained from computer analyses based on the Ordinary Method of Slices and Bishop's Method. Perform hand calculations based on the sliding (Rankine) block method to compute the minimum factor of safety of the I-0 approach embankment at the east abutment and compare the result with the results obtained from the two circular arc type failure analyses. Determine critical failure mode. Perform hand calculations to assess the potential for lateral squeeze of the embankment foundation soils at this location. Table A.5-1, Geotechnical engineering properties of embankment and foundation soils, East Abutment (Boring BAF-4): Embankment fill: c = 0 psf, φ′ = 40°, γt = 130 pcf. Sand: c = 0 psf, φ′ = 36°, γt = 110 pcf, γsat = 110 pcf, γb = 50 pcf. Silty clay: c = 1,100 psf, φ′ = 0, γt = 125 pcf, γsat = 125 pcf, γb = 65 pcf. Gravel: c = 0 psf, φ′ = 43°, γt = 130 pcf, γsat = 130 pcf, γb = 70 pcf. Figure A.5-2 (Idealized design soil profile, East Abutment): a 33 ft high fill embankment with a 2:1 side slope rests on a 7 ft sand layer, underlain by 35 ft of clay over dense gravel; beyond the toe of the slope the ground surface is 10 ft above the top of the clay, and the clay thins to 25 ft at the left edge of the section; the water table lies within the sand layer. Trial failure circle for the hand solution (the center and radius are those of the minimum-FS circle of the computer solution by Bishop's Method). The soil mass above the arc is divided into 16 vertical slices, numbered from the embankment crest (Slice 1) to the toe side (Slice 16). For each slice the thickness of each stratum is given at the two vertical sides of the slice (one value when equal at both sides); the slice weight per foot of length uses the mean of the two side heights times the width. α is the angle at the circle center between the vertical and the radius to the middle of the slice base (positive on the crest side); l is the chord length of the slice base used in place of the arc length. Slice 1: width 15 ft; fill (130 pcf) 33 ft at one side tapering to 0 ft; α = +60°, chord length l = 36 ft; base in fill, c = 0, φ = 40°, pore water pressure u = 0 psf. Slice 2: width 2 ft; fill (130 pcf) 33 ft; sand (110 pcf) 2 ft tapering to 0 ft; α = +54°, chord length l = 3 ft; base in sand, c = 0, φ = 36°, pore water pressure u = 0 psf. Slice 3: width 4 ft; fill (130 pcf) 33 ft; sand (110 pcf) 7 ft and 2 ft at the two sides; α = +51°, chord length l = 7 ft; base in sand, c = 0, φ = 36°, pore water pressure u = 150 psf. Slice 4: width 12 ft; fill (130 pcf) 33 ft; sand (110 pcf) 7 ft; clay (125 pcf) 12 ft tapering to 0 ft; α = +43°, chord length l = 17 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 5: width 12 ft; fill (130 pcf) 33 ft; sand (110 pcf) 7 ft; clay (125 pcf) 19 ft and 12 ft; α = +34°, chord length l = 15 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 6: width 12 ft; fill (130 pcf) 33 ft; sand (110 pcf) 7 ft; clay (125 pcf) 25 ft and 19 ft; α = +25°, chord length l = 15 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 7: width 12 ft; fill (130 pcf) 27 ft and 33 ft; sand (110 pcf) 7 ft; clay (125 pcf) 25 ft and 28 ft; α = +16°, chord length l = 13 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 8: width 12 ft; fill (130 pcf) 20 ft and 27 ft; sand (110 pcf) 7 ft; clay (125 pcf) 30 ft and 28 ft; α = +9°, chord length l = 13 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 9: width 12 ft; fill (130 pcf) 14 ft and 20 ft; sand (110 pcf) 7 ft; clay (125 pcf) 30 ft; α = +1°, chord length l = 12 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 10: width 12 ft; fill (130 pcf) 9 ft and 14 ft; sand (110 pcf) 7 ft; clay (125 pcf) 28 ft and 30 ft; α = −7°, chord length l = 12 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 11: width 12 ft; fill (130 pcf) 9 ft and 3 ft; sand (110 pcf) 7 ft; clay (125 pcf) 25 ft and 28 ft; α = −15°, chord length l = 13 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 12: width 13 ft; soil at 110 pcf 10 ft; clay (125 pcf) 19 ft and 25 ft; α = −24°, chord length l = 14 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 13: width 12 ft; soil at 110 pcf 10 ft; clay (125 pcf) 12 ft and 19 ft; α = −32°, chord length l = 14 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 14: width 12 ft; soil at 110 pcf 10 ft; clay (125 pcf) 12 ft tapering to 0 ft; α = −42°, chord length l = 16 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 15: width 4 ft; sand (110 pcf) 10 ft and 5 ft at the two sides; α = −49°, chord length l = 6.5 ft; base in sand, c = 0, φ = 36°, pore water pressure u = 150 psf. Slice 16: width 4 ft; sand (110 pcf) 5 ft tapering to 0 ft; α = −53°, chord length l = 6.5 ft; base in sand, c = 0, φ = 36°, pore water pressure u = 0 psf. Use the Ordinary Method of Slices (hand solution) for a unit thickness into the plane of the paper: T = WT sin α (driving), N′ = WT cos α − u l, frictional resistance N′ tan φ, cohesive resistance c l, and FS = [Σ N′ tan φ + Σ c l] / Σ WT sin α (Equations 6-14 to 6-20). Sliding block trial (Figure A.5-11): Rankine active wedge behind the embankment crest through the 33 ft of fill (γt = 130 pcf, φ = 40°) and the 7 ft of sand (γt = 110 pcf, φ = 36°) down to the top of the clay; under the embankment the water table is 2 ft below the top of the sand, so 2 ft of sand lies above it and 5 ft below it. Rankine passive wedge beyond the toe in 10 ft of sand (γt = 110 pcf, φ = 36°), with the water table 5 ft below the ground surface (5 ft above, 5 ft below). Below the water table use the buoyant unit weight of the sand, γb = 50 pcf. The central block slides on the top of the clay (c = 1,100 psf) over a length L = 60 ft. Use Rankine coefficients Ka = tan²(45° − φ/2) and Kp = tan²(45° + φ/2); compute pressures and forces in kips (1 kip = 1,000 lbs) for a unit thickness; FS = (Pp + cL) / Pa. Determine the passive Rankine force Pp and the resisting force cL of the central block, in kips.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `pp_kips` | 18 | kips | ±2.78 % |
| `cl_kips` | 66 | kips | ±1 % |

---

### M4P-401

- Template: `usace-em-1110-2-1902__app-e-ex-e-5`; family: `manual_v04.usace-em-1110-2-1902`; dataset version 0.4.0
- Source: tier `manual_v04`; Slope Stability (EM 1110-2-1902) (2003), App E Ex E-5, p. E-13, E-24, E-25, E-26

**Problem**

Figure E-13 shows a slope where a relatively thin layer of soil overlies firm soil. The critical failure mechanism for this example is sliding along a plane parallel to the slope, at the top of the firm layer. This slope can be analyzed using the infinite slope stability chart shown in Figure E-7. Calculate the factor of safety for seepage parallel to the slope and for horizontal seepage emerging from the slope. Figure E-13 (example of an infinite slope analysis): γ = 120 pcf, c′ = 300 psf, φ′ = 30°, tan φ′ = 0.577; β = 20°, tan β = 0.364, cot β = 2.75. The soil layer above the firm layer is 12 ft deep measured vertically and 11.3 ft thick measured perpendicular to the slope; the surface of seepage, parallel to the slope, lies 8 ft above the top of the firm layer measured perpendicular to the slope. Use the infinite slope charts of Figure E-7 (after Duncan, Buchianani, and DeWet 1987): for seepage parallel to the slope r_u = (X/T)(γw/γ) cos²β with X = 8 ft and T = 11.3 ft; for seepage emerging from the slope r_u = (γw/γ)/(1 + tan β tan θ), with θ = 0° for horizontal seepage; factor of safety F = A tan φ′/tan β + B c′/(γH) with H = 12 ft, the depth measured vertically; γw = 62.4 pcf; cos β taken as 0.94. Chart readings of the example from Figure E-7 with cot β = 2.75: A = 0.62 and B = 3.1 for the r_u of seepage parallel to the slope; A = 0.41 and B = 3.1 for the r_u of horizontal seepage. Determine the pore pressure ratio r_u for seepage parallel to the slope (dimensionless).

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `r_u` | 0.325 | dimensionless | ±0.5 % |

---

### M4P-402

- Template: `usace-em-1110-2-1902__app-e-ex-e-5`; family: `manual_v04.usace-em-1110-2-1902`; dataset version 0.4.0
- Source: tier `manual_v04`; Slope Stability (EM 1110-2-1902) (2003), App E Ex E-5, p. E-13, E-24, E-25, E-26

**Problem**

Figure E-13 shows a slope where a relatively thin layer of soil overlies firm soil. The critical failure mechanism for this example is sliding along a plane parallel to the slope, at the top of the firm layer. This slope can be analyzed using the infinite slope stability chart shown in Figure E-7. Calculate the factor of safety for seepage parallel to the slope and for horizontal seepage emerging from the slope. Figure E-13 (example of an infinite slope analysis): γ = 120 pcf, c′ = 300 psf, φ′ = 30°, tan φ′ = 0.577; β = 20°, tan β = 0.364, cot β = 2.75. The soil layer above the firm layer is 12 ft deep measured vertically and 11.3 ft thick measured perpendicular to the slope; the surface of seepage, parallel to the slope, lies 8 ft above the top of the firm layer measured perpendicular to the slope. Use the infinite slope charts of Figure E-7 (after Duncan, Buchianani, and DeWet 1987): for seepage parallel to the slope r_u = (X/T)(γw/γ) cos²β with X = 8 ft and T = 11.3 ft; for seepage emerging from the slope r_u = (γw/γ)/(1 + tan β tan θ), with θ = 0° for horizontal seepage; factor of safety F = A tan φ′/tan β + B c′/(γH) with H = 12 ft, the depth measured vertically; γw = 62.4 pcf; cos β taken as 0.94. Chart readings of the example from Figure E-7 with cot β = 2.75: A = 0.62 and B = 3.1 for the r_u of seepage parallel to the slope; A = 0.41 and B = 3.1 for the r_u of horizontal seepage. Determine the factor of safety F for seepage parallel to the slope (dimensionless).

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `fs` | 1.63 | dimensionless | ±1.6 % |

---

### M4P-403

- Template: `usace-em-1110-2-1902__app-e-ex-e-5`; family: `manual_v04.usace-em-1110-2-1902`; dataset version 0.4.0
- Source: tier `manual_v04`; Slope Stability (EM 1110-2-1902) (2003), App E Ex E-5, p. E-13, E-24, E-25, E-26

**Problem**

Figure E-13 shows a slope where a relatively thin layer of soil overlies firm soil. The critical failure mechanism for this example is sliding along a plane parallel to the slope, at the top of the firm layer. This slope can be analyzed using the infinite slope stability chart shown in Figure E-7. Calculate the factor of safety for seepage parallel to the slope and for horizontal seepage emerging from the slope. Figure E-13 (example of an infinite slope analysis): γ = 120 pcf, c′ = 300 psf, φ′ = 30°, tan φ′ = 0.577; β = 20°, tan β = 0.364, cot β = 2.75. The soil layer above the firm layer is 12 ft deep measured vertically and 11.3 ft thick measured perpendicular to the slope; the surface of seepage, parallel to the slope, lies 8 ft above the top of the firm layer measured perpendicular to the slope. Use the infinite slope charts of Figure E-7 (after Duncan, Buchianani, and DeWet 1987): for seepage parallel to the slope r_u = (X/T)(γw/γ) cos²β with X = 8 ft and T = 11.3 ft; for seepage emerging from the slope r_u = (γw/γ)/(1 + tan β tan θ), with θ = 0° for horizontal seepage; factor of safety F = A tan φ′/tan β + B c′/(γH) with H = 12 ft, the depth measured vertically; γw = 62.4 pcf; cos β taken as 0.94. Chart readings of the example from Figure E-7 with cot β = 2.75: A = 0.62 and B = 3.1 for the r_u of seepage parallel to the slope; A = 0.41 and B = 3.1 for the r_u of horizontal seepage. Determine the pore pressure ratio r_u for horizontal seepage emerging from the slope (dimensionless).

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `r_u` | 0.52 | dimensionless | ±1 % |

---

### M4P-404

- Template: `usace-em-1110-2-1902__app-e-ex-e-5`; family: `manual_v04.usace-em-1110-2-1902`; dataset version 0.4.0
- Source: tier `manual_v04`; Slope Stability (EM 1110-2-1902) (2003), App E Ex E-5, p. E-13, E-24, E-25, E-26

**Problem**

Figure E-13 shows a slope where a relatively thin layer of soil overlies firm soil. The critical failure mechanism for this example is sliding along a plane parallel to the slope, at the top of the firm layer. This slope can be analyzed using the infinite slope stability chart shown in Figure E-7. Calculate the factor of safety for seepage parallel to the slope and for horizontal seepage emerging from the slope. Figure E-13 (example of an infinite slope analysis): γ = 120 pcf, c′ = 300 psf, φ′ = 30°, tan φ′ = 0.577; β = 20°, tan β = 0.364, cot β = 2.75. The soil layer above the firm layer is 12 ft deep measured vertically and 11.3 ft thick measured perpendicular to the slope; the surface of seepage, parallel to the slope, lies 8 ft above the top of the firm layer measured perpendicular to the slope. Use the infinite slope charts of Figure E-7 (after Duncan, Buchianani, and DeWet 1987): for seepage parallel to the slope r_u = (X/T)(γw/γ) cos²β with X = 8 ft and T = 11.3 ft; for seepage emerging from the slope r_u = (γw/γ)/(1 + tan β tan θ), with θ = 0° for horizontal seepage; factor of safety F = A tan φ′/tan β + B c′/(γH) with H = 12 ft, the depth measured vertically; γw = 62.4 pcf; cos β taken as 0.94. Chart readings of the example from Figure E-7 with cot β = 2.75: A = 0.62 and B = 3.1 for the r_u of seepage parallel to the slope; A = 0.41 and B = 3.1 for the r_u of horizontal seepage. Determine the factor of safety F for horizontal seepage emerging from the slope (dimensionless).

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `fs` | 1.3 | dimensionless | ±0.5 % |

---

### M4P-411

- Template: `usace-em-1110-2-1902__app-f-sec-f-5`; family: `manual_v04.usace-em-1110-2-1902`; dataset version 0.4.0
- Source: tier `manual_v04`; Slope Stability (EM 1110-2-1902) (2003), App F Sec F-5, p. F-19, F-20, F-21, F-22, F-23, F-24, F-25

**Problem**

Example calculations are presented for stability at the end of construction of the embankment shown in Figure F-10. The embankment cross section contains two materials -- the embankment soil and the foundation soil. Both soils are fine-grained and undrained during construction. For the example problem illustrated in Figure F-10, all water pressures are zero, because there is no external water. Total unit weights are used for all soils. Figure F-10: the slope rises from the toe at EL. 0 on a 3:1 slope to EL. 58 ft and then on a 2.5:1 slope to the crest at EL. 91 ft. The center of the circle is 101 ft horizontally from the toe and 259 ft above it; R = 278 ft. Material properties: embankment, total unit weight γ = 135 pcf, c = 1780 psf, φ = 5°; foundation, γ = 127 pcf, c = 1600 psf, φ = 2°. The soil above the circle is divided into ten slices numbered 1 (at the crest) to 10 (at the toe). Slice data of the example (Figure F-11c, all slices): slice: horizontal width b (ft), total weight W (kips), base inclination α (degrees), base length Δℓ (ft), c (ksf), φ (degrees). 1: 17, 30, 48, 25.8, 1.78, 5. 2: 22, 108, 43, 29.9, 1.78, 5. 3: 22, 158, 37, 26.8, 1.78, 5. 4: 29, 251, 31, 33.1, 1.78, 5. 5: 26, 241, 24, 28.5, 1.78, 5. 6: 28, 257, 18, 29.5, 1.60, 2. 7: 37, 320, 11, 37.7, 1.60, 2. 8: 36, 275, 4, 36.1, 1.60, 2. 9: 44, 253, −5, 44.1, 1.60, 2. 10: 57, 129, −15, 59.1, 1.60, 2. The bottoms of slices 1 through 5 are in the embankment and slices 6 through 10 in the foundation; slices are numbered from the crest toward the toe. Use the Simplified Bishop Method: F = Σ[(cΔx + W tan φ)/mα] / Σ W sin α with Δx = b and mα = cos α + sin α tan φ / F, iterated until the assumed and computed F agree; slice strengths are those of the soil at the bottom of the slice. Use the Modified Swedish Method, numerical solution, with the interslice force inclination equal to the average embankment slope, 2.8 (horizontal) to 1 (vertical): θ = arctan(1/2.8) = 19.7 degrees. For a trial F, set Z1 = 0 for the first slice and compute the interslice force on the downslope side of each slice by Equation F-7, Z(i+1) = Zi + {W[sin α − tan φ cos α / F] − c Δℓ / F} / [cos(α − θ) + tan φ sin(α − θ)/F]; a negative interslice force is set to zero for the next slice. The force on the downslope side of the last slice is the force imbalance; the factor of safety is the trial F that makes it zero. For the Simplified Bishop Method, determine the sum Σ W sin α over all slices, in kips.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `sum_w_sin_alpha_kips` | 524 | kips | ±0.5 % |

---

### M4P-412

- Template: `usace-em-1110-2-1902__app-f-sec-f-5`; family: `manual_v04.usace-em-1110-2-1902`; dataset version 0.4.0
- Source: tier `manual_v04`; Slope Stability (EM 1110-2-1902) (2003), App F Sec F-5, p. F-19, F-20, F-21, F-22, F-23, F-24, F-25

**Problem**

Example calculations are presented for stability at the end of construction of the embankment shown in Figure F-10. The embankment cross section contains two materials -- the embankment soil and the foundation soil. Both soils are fine-grained and undrained during construction. For the example problem illustrated in Figure F-10, all water pressures are zero, because there is no external water. Total unit weights are used for all soils. Figure F-10: the slope rises from the toe at EL. 0 on a 3:1 slope to EL. 58 ft and then on a 2.5:1 slope to the crest at EL. 91 ft. The center of the circle is 101 ft horizontally from the toe and 259 ft above it; R = 278 ft. Material properties: embankment, total unit weight γ = 135 pcf, c = 1780 psf, φ = 5°; foundation, γ = 127 pcf, c = 1600 psf, φ = 2°. The soil above the circle is divided into ten slices numbered 1 (at the crest) to 10 (at the toe). Slice data of the example (Figure F-11c, all slices): slice: horizontal width b (ft), total weight W (kips), base inclination α (degrees), base length Δℓ (ft), c (ksf), φ (degrees). 1: 17, 30, 48, 25.8, 1.78, 5. 2: 22, 108, 43, 29.9, 1.78, 5. 3: 22, 158, 37, 26.8, 1.78, 5. 4: 29, 251, 31, 33.1, 1.78, 5. 5: 26, 241, 24, 28.5, 1.78, 5. 6: 28, 257, 18, 29.5, 1.60, 2. 7: 37, 320, 11, 37.7, 1.60, 2. 8: 36, 275, 4, 36.1, 1.60, 2. 9: 44, 253, −5, 44.1, 1.60, 2. 10: 57, 129, −15, 59.1, 1.60, 2. The bottoms of slices 1 through 5 are in the embankment and slices 6 through 10 in the foundation; slices are numbered from the crest toward the toe. Use the Simplified Bishop Method: F = Σ[(cΔx + W tan φ)/mα] / Σ W sin α with Δx = b and mα = cos α + sin α tan φ / F, iterated until the assumed and computed F agree; slice strengths are those of the soil at the bottom of the slice. Use the Modified Swedish Method, numerical solution, with the interslice force inclination equal to the average embankment slope, 2.8 (horizontal) to 1 (vertical): θ = arctan(1/2.8) = 19.7 degrees. For a trial F, set Z1 = 0 for the first slice and compute the interslice force on the downslope side of each slice by Equation F-7, Z(i+1) = Zi + {W[sin α − tan φ cos α / F] − c Δℓ / F} / [cos(α − θ) + tan φ sin(α − θ)/F]; a negative interslice force is set to zero for the next slice. The force on the downslope side of the last slice is the force imbalance; the factor of safety is the trial F that makes it zero. For the Simplified Bishop Method, determine the sum Σ[(cΔx + W tan φ)/mα] over all slices, with mα evaluated at the final factor of safety, in kips.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `sum_resisting_kips` | 698 | kips | ±0.5 % |

---

### M4P-413

- Template: `usace-em-1110-2-1902__app-f-sec-f-5`; family: `manual_v04.usace-em-1110-2-1902`; dataset version 0.4.0
- Source: tier `manual_v04`; Slope Stability (EM 1110-2-1902) (2003), App F Sec F-5, p. F-19, F-20, F-21, F-22, F-23, F-24, F-25

**Problem**

Example calculations are presented for stability at the end of construction of the embankment shown in Figure F-10. The embankment cross section contains two materials -- the embankment soil and the foundation soil. Both soils are fine-grained and undrained during construction. For the example problem illustrated in Figure F-10, all water pressures are zero, because there is no external water. Total unit weights are used for all soils. Figure F-10: the slope rises from the toe at EL. 0 on a 3:1 slope to EL. 58 ft and then on a 2.5:1 slope to the crest at EL. 91 ft. The center of the circle is 101 ft horizontally from the toe and 259 ft above it; R = 278 ft. Material properties: embankment, total unit weight γ = 135 pcf, c = 1780 psf, φ = 5°; foundation, γ = 127 pcf, c = 1600 psf, φ = 2°. The soil above the circle is divided into ten slices numbered 1 (at the crest) to 10 (at the toe). Slice data of the example (Figure F-11c, all slices): slice: horizontal width b (ft), total weight W (kips), base inclination α (degrees), base length Δℓ (ft), c (ksf), φ (degrees). 1: 17, 30, 48, 25.8, 1.78, 5. 2: 22, 108, 43, 29.9, 1.78, 5. 3: 22, 158, 37, 26.8, 1.78, 5. 4: 29, 251, 31, 33.1, 1.78, 5. 5: 26, 241, 24, 28.5, 1.78, 5. 6: 28, 257, 18, 29.5, 1.60, 2. 7: 37, 320, 11, 37.7, 1.60, 2. 8: 36, 275, 4, 36.1, 1.60, 2. 9: 44, 253, −5, 44.1, 1.60, 2. 10: 57, 129, −15, 59.1, 1.60, 2. The bottoms of slices 1 through 5 are in the embankment and slices 6 through 10 in the foundation; slices are numbered from the crest toward the toe. Use the Simplified Bishop Method: F = Σ[(cΔx + W tan φ)/mα] / Σ W sin α with Δx = b and mα = cos α + sin α tan φ / F, iterated until the assumed and computed F agree; slice strengths are those of the soil at the bottom of the slice. Use the Modified Swedish Method, numerical solution, with the interslice force inclination equal to the average embankment slope, 2.8 (horizontal) to 1 (vertical): θ = arctan(1/2.8) = 19.7 degrees. For a trial F, set Z1 = 0 for the first slice and compute the interslice force on the downslope side of each slice by Equation F-7, Z(i+1) = Zi + {W[sin α − tan φ cos α / F] − c Δℓ / F} / [cos(α − θ) + tan φ sin(α − θ)/F]; a negative interslice force is set to zero for the next slice. The force on the downslope side of the last slice is the force imbalance; the factor of safety is the trial F that makes it zero. Determine the factor of safety F by the Simplified Bishop Method (dimensionless).

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `fs` | 1.33 | dimensionless | ±1 % |

---

### M4P-414

- Template: `usace-em-1110-2-1902__app-f-sec-f-5`; family: `manual_v04.usace-em-1110-2-1902`; dataset version 0.4.0
- Source: tier `manual_v04`; Slope Stability (EM 1110-2-1902) (2003), App F Sec F-5, p. F-19, F-20, F-21, F-22, F-23, F-24, F-25

**Problem**

Example calculations are presented for stability at the end of construction of the embankment shown in Figure F-10. The embankment cross section contains two materials -- the embankment soil and the foundation soil. Both soils are fine-grained and undrained during construction. For the example problem illustrated in Figure F-10, all water pressures are zero, because there is no external water. Total unit weights are used for all soils. Figure F-10: the slope rises from the toe at EL. 0 on a 3:1 slope to EL. 58 ft and then on a 2.5:1 slope to the crest at EL. 91 ft. The center of the circle is 101 ft horizontally from the toe and 259 ft above it; R = 278 ft. Material properties: embankment, total unit weight γ = 135 pcf, c = 1780 psf, φ = 5°; foundation, γ = 127 pcf, c = 1600 psf, φ = 2°. The soil above the circle is divided into ten slices numbered 1 (at the crest) to 10 (at the toe). Slice data of the example (Figure F-11c, all slices): slice: horizontal width b (ft), total weight W (kips), base inclination α (degrees), base length Δℓ (ft), c (ksf), φ (degrees). 1: 17, 30, 48, 25.8, 1.78, 5. 2: 22, 108, 43, 29.9, 1.78, 5. 3: 22, 158, 37, 26.8, 1.78, 5. 4: 29, 251, 31, 33.1, 1.78, 5. 5: 26, 241, 24, 28.5, 1.78, 5. 6: 28, 257, 18, 29.5, 1.60, 2. 7: 37, 320, 11, 37.7, 1.60, 2. 8: 36, 275, 4, 36.1, 1.60, 2. 9: 44, 253, −5, 44.1, 1.60, 2. 10: 57, 129, −15, 59.1, 1.60, 2. The bottoms of slices 1 through 5 are in the embankment and slices 6 through 10 in the foundation; slices are numbered from the crest toward the toe. Use the Simplified Bishop Method: F = Σ[(cΔx + W tan φ)/mα] / Σ W sin α with Δx = b and mα = cos α + sin α tan φ / F, iterated until the assumed and computed F agree; slice strengths are those of the soil at the bottom of the slice. Use the Modified Swedish Method, numerical solution, with the interslice force inclination equal to the average embankment slope, 2.8 (horizontal) to 1 (vertical): θ = arctan(1/2.8) = 19.7 degrees. For a trial F, set Z1 = 0 for the first slice and compute the interslice force on the downslope side of each slice by Equation F-7, Z(i+1) = Zi + {W[sin α − tan φ cos α / F] − c Δℓ / F} / [cos(α − θ) + tan φ sin(α − θ)/F]; a negative interslice force is set to zero for the next slice. The force on the downslope side of the last slice is the force imbalance; the factor of safety is the trial F that makes it zero. For the Modified Swedish Method with an assumed factor of safety of 1.6, determine the force imbalance Z(i+1) on the downslope side of the last slice, in kips.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `z_last_kips` | 75 | kips | ±1.2 % |

---

### M4P-415

- Template: `usace-em-1110-2-1902__app-f-sec-f-5`; family: `manual_v04.usace-em-1110-2-1902`; dataset version 0.4.0
- Source: tier `manual_v04`; Slope Stability (EM 1110-2-1902) (2003), App F Sec F-5, p. F-19, F-20, F-21, F-22, F-23, F-24, F-25

**Problem**

Example calculations are presented for stability at the end of construction of the embankment shown in Figure F-10. The embankment cross section contains two materials -- the embankment soil and the foundation soil. Both soils are fine-grained and undrained during construction. For the example problem illustrated in Figure F-10, all water pressures are zero, because there is no external water. Total unit weights are used for all soils. Figure F-10: the slope rises from the toe at EL. 0 on a 3:1 slope to EL. 58 ft and then on a 2.5:1 slope to the crest at EL. 91 ft. The center of the circle is 101 ft horizontally from the toe and 259 ft above it; R = 278 ft. Material properties: embankment, total unit weight γ = 135 pcf, c = 1780 psf, φ = 5°; foundation, γ = 127 pcf, c = 1600 psf, φ = 2°. The soil above the circle is divided into ten slices numbered 1 (at the crest) to 10 (at the toe). Slice data of the example (Figure F-11c, all slices): slice: horizontal width b (ft), total weight W (kips), base inclination α (degrees), base length Δℓ (ft), c (ksf), φ (degrees). 1: 17, 30, 48, 25.8, 1.78, 5. 2: 22, 108, 43, 29.9, 1.78, 5. 3: 22, 158, 37, 26.8, 1.78, 5. 4: 29, 251, 31, 33.1, 1.78, 5. 5: 26, 241, 24, 28.5, 1.78, 5. 6: 28, 257, 18, 29.5, 1.60, 2. 7: 37, 320, 11, 37.7, 1.60, 2. 8: 36, 275, 4, 36.1, 1.60, 2. 9: 44, 253, −5, 44.1, 1.60, 2. 10: 57, 129, −15, 59.1, 1.60, 2. The bottoms of slices 1 through 5 are in the embankment and slices 6 through 10 in the foundation; slices are numbered from the crest toward the toe. Use the Simplified Bishop Method: F = Σ[(cΔx + W tan φ)/mα] / Σ W sin α with Δx = b and mα = cos α + sin α tan φ / F, iterated until the assumed and computed F agree; slice strengths are those of the soil at the bottom of the slice. Use the Modified Swedish Method, numerical solution, with the interslice force inclination equal to the average embankment slope, 2.8 (horizontal) to 1 (vertical): θ = arctan(1/2.8) = 19.7 degrees. For a trial F, set Z1 = 0 for the first slice and compute the interslice force on the downslope side of each slice by Equation F-7, Z(i+1) = Zi + {W[sin α − tan φ cos α / F] − c Δℓ / F} / [cos(α − θ) + tan φ sin(α − θ)/F]; a negative interslice force is set to zero for the next slice. The force on the downslope side of the last slice is the force imbalance; the factor of safety is the trial F that makes it zero. Determine the factor of safety F by the Modified Swedish Method, numerical solution (dimensionless).

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `fs` | 1.36 | dimensionless | ±5 % |

---

### M4P-421

- Template: `usace-em-1110-2-1902__app-f-sec-f-6`; family: `manual_v04.usace-em-1110-2-1902`; dataset version 0.4.0
- Source: tier `manual_v04`; Slope Stability (EM 1110-2-1902) (2003), App F Sec F-6, p. F-23, F-24, F-25, F-26, F-27, F-28, F-29, F-30, F-31, F-32

**Problem**

Figure F-15 shows an embankment with steady seepage. The cross section contains two principal zones -- the embankment fill and the foundation. There are also three smaller zones of material in the embankment: an upstream layer of rip-rap, an internal chimney drain and a horizontal drainage blanket. For these example stability calculations, all of these smaller zones were treated as being the same as the embankment. The trial slip surface used for the computations does not intersect any of the smaller zones, and their strength properties therefore do not influence the results of the analyses. Figure F-15: embankment, total unit weight γ = 130 lbs./cu.ft., c′ = 0, φ′ = 34°; foundation, γ = 125 lbs./cu.ft., c′ = 0, φ′ = 35°. Crest at El. 112, reservoir at El. 99.5, downstream slope through El. 73.5 to the toe at El. 0, tailwater at El. 22.5, foundation from El. 0 to El. -32. Figure F-16: circular slip surface of radius R = 280 ft with its centre 131 ft horizontally and 248 ft vertically from the downstream toe, divided into nine slices; there is water on the external surface of the slope above the last slice, Slice 9. Slice data of the example (Figure F-17a, and base length and side water forces from Figure F-18a): slice: horizontal width b (ft), total weight W (kips), base inclination α (degrees), pore water pressure u (ksf), φ′ (degrees), base length Δℓ (ft), water force on the upslope side Ui and on the downslope side Ui+1 (kips). 1: 31, 108, 53, 1.00, 34, 51, 0, 21. 2: 21, 174, 44, 2.03, 34, 29, 21, 47. 3: 56, 591, 34, 2.84, 34, 67, 47, 63. 4: 23, 267, 25, 2.44, 35, 25, 63, 34. 5: 35, 405, 19, 2.43, 35, 36, 34, 63. 6: 35, 396, 11, 3.02, 35, 36, 63, 84. 7: 38, 393, 4, 3.32, 35, 38, 84, 93. 8: 64, 498, −7, 3.17, 35, 64, 93, 70. 9: 68, 203, −20, 2.18, 35, 72, 70, 0. c′ = 0 for every slice. External water on the top of slice 9 only: height of surface water 11 ft, average surface pressure 0.70 ksf, surface inclination β = 18°, surface load P = 50 kips, horizontal and vertical moment arms dh = 97 ft and dv = 238 ft, moment Mp = 8363 kip-ft. Use the Simplified Bishop Method with external water loads: F = Σ[(c′b + (W + P cos β − ub) tan φ′)/mα] / (Σ W sin α − (1/R) Σ Mp) (Equation F-6), mα = cos α + tan φ′ sin α / F (Equation F-5), R = 280 ft, iterated until the assumed and computed F agree. The bottoms of slices 1 through 3 are in the embankment and slices 4 through 9 in the foundation. Use the Modified Swedish Method, numerical solution, with the interslice force inclination equal to the average embankment slope, 2.8 (horizontal) to 1 (vertical): θ = arctan (1/2.8) = 19.7 degrees. The interslice forces Z are effective forces and the water forces on the sides of the slices are taken separately: for a trial F, set Z1 = 0 and compute Z(i+1) slice by slice by Equation F-10, Z(i+1) = Zi + {W[sin α − tan φ′ cos α / F] + (Ui − Ui+1)[cos α + tan φ′ sin α / F] + P[sin(α − β) − (tan φ′/F) cos(α − β)] − (c′ − u tan φ′) Δℓ / F} / [cos(α − θ) + tan φ′ sin(α − θ)/F]. The factor of safety is the trial F that makes the force on the downslope side of the last slice zero. For the Simplified Bishop Method, determine the sum Σ W sin α over all slices, in kips.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `sum_w_sin_alpha_kips` | 764 | kips | ±1.5 % |

---

### M4P-422

- Template: `usace-em-1110-2-1902__app-f-sec-f-6`; family: `manual_v04.usace-em-1110-2-1902`; dataset version 0.4.0
- Source: tier `manual_v04`; Slope Stability (EM 1110-2-1902) (2003), App F Sec F-6, p. F-23, F-24, F-25, F-26, F-27, F-28, F-29, F-30, F-31, F-32

**Problem**

Figure F-15 shows an embankment with steady seepage. The cross section contains two principal zones -- the embankment fill and the foundation. There are also three smaller zones of material in the embankment: an upstream layer of rip-rap, an internal chimney drain and a horizontal drainage blanket. For these example stability calculations, all of these smaller zones were treated as being the same as the embankment. The trial slip surface used for the computations does not intersect any of the smaller zones, and their strength properties therefore do not influence the results of the analyses. Figure F-15: embankment, total unit weight γ = 130 lbs./cu.ft., c′ = 0, φ′ = 34°; foundation, γ = 125 lbs./cu.ft., c′ = 0, φ′ = 35°. Crest at El. 112, reservoir at El. 99.5, downstream slope through El. 73.5 to the toe at El. 0, tailwater at El. 22.5, foundation from El. 0 to El. -32. Figure F-16: circular slip surface of radius R = 280 ft with its centre 131 ft horizontally and 248 ft vertically from the downstream toe, divided into nine slices; there is water on the external surface of the slope above the last slice, Slice 9. Slice data of the example (Figure F-17a, and base length and side water forces from Figure F-18a): slice: horizontal width b (ft), total weight W (kips), base inclination α (degrees), pore water pressure u (ksf), φ′ (degrees), base length Δℓ (ft), water force on the upslope side Ui and on the downslope side Ui+1 (kips). 1: 31, 108, 53, 1.00, 34, 51, 0, 21. 2: 21, 174, 44, 2.03, 34, 29, 21, 47. 3: 56, 591, 34, 2.84, 34, 67, 47, 63. 4: 23, 267, 25, 2.44, 35, 25, 63, 34. 5: 35, 405, 19, 2.43, 35, 36, 34, 63. 6: 35, 396, 11, 3.02, 35, 36, 63, 84. 7: 38, 393, 4, 3.32, 35, 38, 84, 93. 8: 64, 498, −7, 3.17, 35, 64, 93, 70. 9: 68, 203, −20, 2.18, 35, 72, 70, 0. c′ = 0 for every slice. External water on the top of slice 9 only: height of surface water 11 ft, average surface pressure 0.70 ksf, surface inclination β = 18°, surface load P = 50 kips, horizontal and vertical moment arms dh = 97 ft and dv = 238 ft, moment Mp = 8363 kip-ft. Use the Simplified Bishop Method with external water loads: F = Σ[(c′b + (W + P cos β − ub) tan φ′)/mα] / (Σ W sin α − (1/R) Σ Mp) (Equation F-6), mα = cos α + tan φ′ sin α / F (Equation F-5), R = 280 ft, iterated until the assumed and computed F agree. The bottoms of slices 1 through 3 are in the embankment and slices 4 through 9 in the foundation. Use the Modified Swedish Method, numerical solution, with the interslice force inclination equal to the average embankment slope, 2.8 (horizontal) to 1 (vertical): θ = arctan (1/2.8) = 19.7 degrees. The interslice forces Z are effective forces and the water forces on the sides of the slices are taken separately: for a trial F, set Z1 = 0 and compute Z(i+1) slice by slice by Equation F-10, Z(i+1) = Zi + {W[sin α − tan φ′ cos α / F] + (Ui − Ui+1)[cos α + tan φ′ sin α / F] + P[sin(α − β) − (tan φ′/F) cos(α − β)] − (c′ − u tan φ′) Δℓ / F} / [cos(α − θ) + tan φ′ sin(α − θ)/F]. The factor of safety is the trial F that makes the force on the downslope side of the last slice zero. For the Simplified Bishop Method, determine the sum Σ[(c′b + (W + P cos β − ub) tan φ′)/mα] over all slices, with mα evaluated at the final factor of safety, in kips.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `sum_resisting_kips` | 1476 | kips | ±0.5 % |

---

### M4P-423

- Template: `usace-em-1110-2-1902__app-f-sec-f-6`; family: `manual_v04.usace-em-1110-2-1902`; dataset version 0.4.0
- Source: tier `manual_v04`; Slope Stability (EM 1110-2-1902) (2003), App F Sec F-6, p. F-23, F-24, F-25, F-26, F-27, F-28, F-29, F-30, F-31, F-32

**Problem**

Figure F-15 shows an embankment with steady seepage. The cross section contains two principal zones -- the embankment fill and the foundation. There are also three smaller zones of material in the embankment: an upstream layer of rip-rap, an internal chimney drain and a horizontal drainage blanket. For these example stability calculations, all of these smaller zones were treated as being the same as the embankment. The trial slip surface used for the computations does not intersect any of the smaller zones, and their strength properties therefore do not influence the results of the analyses. Figure F-15: embankment, total unit weight γ = 130 lbs./cu.ft., c′ = 0, φ′ = 34°; foundation, γ = 125 lbs./cu.ft., c′ = 0, φ′ = 35°. Crest at El. 112, reservoir at El. 99.5, downstream slope through El. 73.5 to the toe at El. 0, tailwater at El. 22.5, foundation from El. 0 to El. -32. Figure F-16: circular slip surface of radius R = 280 ft with its centre 131 ft horizontally and 248 ft vertically from the downstream toe, divided into nine slices; there is water on the external surface of the slope above the last slice, Slice 9. Slice data of the example (Figure F-17a, and base length and side water forces from Figure F-18a): slice: horizontal width b (ft), total weight W (kips), base inclination α (degrees), pore water pressure u (ksf), φ′ (degrees), base length Δℓ (ft), water force on the upslope side Ui and on the downslope side Ui+1 (kips). 1: 31, 108, 53, 1.00, 34, 51, 0, 21. 2: 21, 174, 44, 2.03, 34, 29, 21, 47. 3: 56, 591, 34, 2.84, 34, 67, 47, 63. 4: 23, 267, 25, 2.44, 35, 25, 63, 34. 5: 35, 405, 19, 2.43, 35, 36, 34, 63. 6: 35, 396, 11, 3.02, 35, 36, 63, 84. 7: 38, 393, 4, 3.32, 35, 38, 84, 93. 8: 64, 498, −7, 3.17, 35, 64, 93, 70. 9: 68, 203, −20, 2.18, 35, 72, 70, 0. c′ = 0 for every slice. External water on the top of slice 9 only: height of surface water 11 ft, average surface pressure 0.70 ksf, surface inclination β = 18°, surface load P = 50 kips, horizontal and vertical moment arms dh = 97 ft and dv = 238 ft, moment Mp = 8363 kip-ft. Use the Simplified Bishop Method with external water loads: F = Σ[(c′b + (W + P cos β − ub) tan φ′)/mα] / (Σ W sin α − (1/R) Σ Mp) (Equation F-6), mα = cos α + tan φ′ sin α / F (Equation F-5), R = 280 ft, iterated until the assumed and computed F agree. The bottoms of slices 1 through 3 are in the embankment and slices 4 through 9 in the foundation. Use the Modified Swedish Method, numerical solution, with the interslice force inclination equal to the average embankment slope, 2.8 (horizontal) to 1 (vertical): θ = arctan (1/2.8) = 19.7 degrees. The interslice forces Z are effective forces and the water forces on the sides of the slices are taken separately: for a trial F, set Z1 = 0 and compute Z(i+1) slice by slice by Equation F-10, Z(i+1) = Zi + {W[sin α − tan φ′ cos α / F] + (Ui − Ui+1)[cos α + tan φ′ sin α / F] + P[sin(α − β) − (tan φ′/F) cos(α − β)] − (c′ − u tan φ′) Δℓ / F} / [cos(α − θ) + tan φ′ sin(α − θ)/F]. The factor of safety is the trial F that makes the force on the downslope side of the last slice zero. Determine the factor of safety F by the Simplified Bishop Method (dimensionless).

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `fs` | 2.01 | dimensionless | ±1.4 % |

---

### M4P-424

- Template: `usace-em-1110-2-1902__app-f-sec-f-6`; family: `manual_v04.usace-em-1110-2-1902`; dataset version 0.4.0
- Source: tier `manual_v04`; Slope Stability (EM 1110-2-1902) (2003), App F Sec F-6, p. F-23, F-24, F-25, F-26, F-27, F-28, F-29, F-30, F-31, F-32

**Problem**

Figure F-15 shows an embankment with steady seepage. The cross section contains two principal zones -- the embankment fill and the foundation. There are also three smaller zones of material in the embankment: an upstream layer of rip-rap, an internal chimney drain and a horizontal drainage blanket. For these example stability calculations, all of these smaller zones were treated as being the same as the embankment. The trial slip surface used for the computations does not intersect any of the smaller zones, and their strength properties therefore do not influence the results of the analyses. Figure F-15: embankment, total unit weight γ = 130 lbs./cu.ft., c′ = 0, φ′ = 34°; foundation, γ = 125 lbs./cu.ft., c′ = 0, φ′ = 35°. Crest at El. 112, reservoir at El. 99.5, downstream slope through El. 73.5 to the toe at El. 0, tailwater at El. 22.5, foundation from El. 0 to El. -32. Figure F-16: circular slip surface of radius R = 280 ft with its centre 131 ft horizontally and 248 ft vertically from the downstream toe, divided into nine slices; there is water on the external surface of the slope above the last slice, Slice 9. Slice data of the example (Figure F-17a, and base length and side water forces from Figure F-18a): slice: horizontal width b (ft), total weight W (kips), base inclination α (degrees), pore water pressure u (ksf), φ′ (degrees), base length Δℓ (ft), water force on the upslope side Ui and on the downslope side Ui+1 (kips). 1: 31, 108, 53, 1.00, 34, 51, 0, 21. 2: 21, 174, 44, 2.03, 34, 29, 21, 47. 3: 56, 591, 34, 2.84, 34, 67, 47, 63. 4: 23, 267, 25, 2.44, 35, 25, 63, 34. 5: 35, 405, 19, 2.43, 35, 36, 34, 63. 6: 35, 396, 11, 3.02, 35, 36, 63, 84. 7: 38, 393, 4, 3.32, 35, 38, 84, 93. 8: 64, 498, −7, 3.17, 35, 64, 93, 70. 9: 68, 203, −20, 2.18, 35, 72, 70, 0. c′ = 0 for every slice. External water on the top of slice 9 only: height of surface water 11 ft, average surface pressure 0.70 ksf, surface inclination β = 18°, surface load P = 50 kips, horizontal and vertical moment arms dh = 97 ft and dv = 238 ft, moment Mp = 8363 kip-ft. Use the Simplified Bishop Method with external water loads: F = Σ[(c′b + (W + P cos β − ub) tan φ′)/mα] / (Σ W sin α − (1/R) Σ Mp) (Equation F-6), mα = cos α + tan φ′ sin α / F (Equation F-5), R = 280 ft, iterated until the assumed and computed F agree. The bottoms of slices 1 through 3 are in the embankment and slices 4 through 9 in the foundation. Use the Modified Swedish Method, numerical solution, with the interslice force inclination equal to the average embankment slope, 2.8 (horizontal) to 1 (vertical): θ = arctan (1/2.8) = 19.7 degrees. The interslice forces Z are effective forces and the water forces on the sides of the slices are taken separately: for a trial F, set Z1 = 0 and compute Z(i+1) slice by slice by Equation F-10, Z(i+1) = Zi + {W[sin α − tan φ′ cos α / F] + (Ui − Ui+1)[cos α + tan φ′ sin α / F] + P[sin(α − β) − (tan φ′/F) cos(α − β)] − (c′ − u tan φ′) Δℓ / F} / [cos(α − θ) + tan φ′ sin(α − θ)/F]. The factor of safety is the trial F that makes the force on the downslope side of the last slice zero. Determine the factor of safety F by the Modified Swedish Method, numerical solution (dimensionless).

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `fs` | 2.07 | dimensionless | ±5 % |

---

### M4P-614

- Template: `fhwa-nhi-06-089__ex-a.5-apple-freeway`; family: `manual_v04.fhwa-nhi-06-089`; dataset version 0.4.0
- Source: tier `manual_v04`; Soils and Foundations Reference Manual, Volume II (FHWA NHI-06-089) (2006), Ex A.5 (Apple Freeway), p. A.5-2, A.5-3, A.5-4, A.5-5, A.5-6, A.5-7, A.5-8, A.5-9, A.5-11, A.5-14, A.5-15, A.5-16

**Problem**

Given: The proposed embankment geometry as shown in Figure A.5-2 and the embankment and foundation soil properties at the east approach as provided in Table A.5-1. Assume that the shallow (≈ 3′) surface layer of organic material shown in the idealized soil profile (Figure A.4-2) has been removed and replaced with select material having the same properties as the embankment fill. Required: Perform hand calculations based on the Ordinary Method of Slices to compute the minimum factor of safety of the I-0 approach embankment at the east abutment. Compare the minimum factor of safety obtained from the hand calculations with the minimum factors of safety obtained from computer analyses based on the Ordinary Method of Slices and Bishop's Method. Perform hand calculations based on the sliding (Rankine) block method to compute the minimum factor of safety of the I-0 approach embankment at the east abutment and compare the result with the results obtained from the two circular arc type failure analyses. Determine critical failure mode. Perform hand calculations to assess the potential for lateral squeeze of the embankment foundation soils at this location. Table A.5-1, Geotechnical engineering properties of embankment and foundation soils, East Abutment (Boring BAF-4): Embankment fill: c = 0 psf, φ′ = 40°, γt = 130 pcf. Sand: c = 0 psf, φ′ = 36°, γt = 110 pcf, γsat = 110 pcf, γb = 50 pcf. Silty clay: c = 1,100 psf, φ′ = 0, γt = 125 pcf, γsat = 125 pcf, γb = 65 pcf. Gravel: c = 0 psf, φ′ = 43°, γt = 130 pcf, γsat = 130 pcf, γb = 70 pcf. Figure A.5-2 (Idealized design soil profile, East Abutment): a 33 ft high fill embankment with a 2:1 side slope rests on a 7 ft sand layer, underlain by 35 ft of clay over dense gravel; beyond the toe of the slope the ground surface is 10 ft above the top of the clay, and the clay thins to 25 ft at the left edge of the section; the water table lies within the sand layer. Trial failure circle for the hand solution (the center and radius are those of the minimum-FS circle of the computer solution by Bishop's Method). The soil mass above the arc is divided into 16 vertical slices, numbered from the embankment crest (Slice 1) to the toe side (Slice 16). For each slice the thickness of each stratum is given at the two vertical sides of the slice (one value when equal at both sides); the slice weight per foot of length uses the mean of the two side heights times the width. α is the angle at the circle center between the vertical and the radius to the middle of the slice base (positive on the crest side); l is the chord length of the slice base used in place of the arc length. Slice 1: width 15 ft; fill (130 pcf) 33 ft at one side tapering to 0 ft; α = +60°, chord length l = 36 ft; base in fill, c = 0, φ = 40°, pore water pressure u = 0 psf. Slice 2: width 2 ft; fill (130 pcf) 33 ft; sand (110 pcf) 2 ft tapering to 0 ft; α = +54°, chord length l = 3 ft; base in sand, c = 0, φ = 36°, pore water pressure u = 0 psf. Slice 3: width 4 ft; fill (130 pcf) 33 ft; sand (110 pcf) 7 ft and 2 ft at the two sides; α = +51°, chord length l = 7 ft; base in sand, c = 0, φ = 36°, pore water pressure u = 150 psf. Slice 4: width 12 ft; fill (130 pcf) 33 ft; sand (110 pcf) 7 ft; clay (125 pcf) 12 ft tapering to 0 ft; α = +43°, chord length l = 17 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 5: width 12 ft; fill (130 pcf) 33 ft; sand (110 pcf) 7 ft; clay (125 pcf) 19 ft and 12 ft; α = +34°, chord length l = 15 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 6: width 12 ft; fill (130 pcf) 33 ft; sand (110 pcf) 7 ft; clay (125 pcf) 25 ft and 19 ft; α = +25°, chord length l = 15 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 7: width 12 ft; fill (130 pcf) 27 ft and 33 ft; sand (110 pcf) 7 ft; clay (125 pcf) 25 ft and 28 ft; α = +16°, chord length l = 13 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 8: width 12 ft; fill (130 pcf) 20 ft and 27 ft; sand (110 pcf) 7 ft; clay (125 pcf) 30 ft and 28 ft; α = +9°, chord length l = 13 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 9: width 12 ft; fill (130 pcf) 14 ft and 20 ft; sand (110 pcf) 7 ft; clay (125 pcf) 30 ft; α = +1°, chord length l = 12 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 10: width 12 ft; fill (130 pcf) 9 ft and 14 ft; sand (110 pcf) 7 ft; clay (125 pcf) 28 ft and 30 ft; α = −7°, chord length l = 12 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 11: width 12 ft; fill (130 pcf) 9 ft and 3 ft; sand (110 pcf) 7 ft; clay (125 pcf) 25 ft and 28 ft; α = −15°, chord length l = 13 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 12: width 13 ft; soil at 110 pcf 10 ft; clay (125 pcf) 19 ft and 25 ft; α = −24°, chord length l = 14 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 13: width 12 ft; soil at 110 pcf 10 ft; clay (125 pcf) 12 ft and 19 ft; α = −32°, chord length l = 14 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 14: width 12 ft; soil at 110 pcf 10 ft; clay (125 pcf) 12 ft tapering to 0 ft; α = −42°, chord length l = 16 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 15: width 4 ft; sand (110 pcf) 10 ft and 5 ft at the two sides; α = −49°, chord length l = 6.5 ft; base in sand, c = 0, φ = 36°, pore water pressure u = 150 psf. Slice 16: width 4 ft; sand (110 pcf) 5 ft tapering to 0 ft; α = −53°, chord length l = 6.5 ft; base in sand, c = 0, φ = 36°, pore water pressure u = 0 psf. Use the Ordinary Method of Slices (hand solution) for a unit thickness into the plane of the paper: T = WT sin α (driving), N′ = WT cos α − u l, frictional resistance N′ tan φ, cohesive resistance c l, and FS = [Σ N′ tan φ + Σ c l] / Σ WT sin α (Equations 6-14 to 6-20). Sliding block trial (Figure A.5-11): Rankine active wedge behind the embankment crest through the 33 ft of fill (γt = 130 pcf, φ = 40°) and the 7 ft of sand (γt = 110 pcf, φ = 36°) down to the top of the clay; under the embankment the water table is 2 ft below the top of the sand, so 2 ft of sand lies above it and 5 ft below it. Rankine passive wedge beyond the toe in 10 ft of sand (γt = 110 pcf, φ = 36°), with the water table 5 ft below the ground surface (5 ft above, 5 ft below). Below the water table use the buoyant unit weight of the sand, γb = 50 pcf. The central block slides on the top of the clay (c = 1,100 psf) over a length L = 60 ft. Use Rankine coefficients Ka = tan²(45° − φ/2) and Kp = tan²(45° + φ/2); compute pressures and forces in kips (1 kip = 1,000 lbs) for a unit thickness; FS = (Pp + cL) / Pa. For Slice 2, determine the total weight WT, the tangential driving force T = WT sin α, the effective normal force N′ = WT cos α − u l and the frictional resistance N′ tan φ, in lbs.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `w_t_slice2_lb` | 8800 | lbs | ±1 % |
| `t_slice2_lb` | 7119 | lbs | ±0.5 % |
| `n_eff_slice2_lb` | 5173 | lbs | ±0.5 % |
| `n_tan_phi_slice2_lb` | 3758 | lbs | ±0.5 % |

---

### M4P-618

- Template: `fhwa-nhi-06-089__ex-a.5-apple-freeway`; family: `manual_v04.fhwa-nhi-06-089`; dataset version 0.4.0
- Source: tier `manual_v04`; Soils and Foundations Reference Manual, Volume II (FHWA NHI-06-089) (2006), Ex A.5 (Apple Freeway), p. A.5-2, A.5-3, A.5-4, A.5-5, A.5-6, A.5-7, A.5-8, A.5-9, A.5-11, A.5-14, A.5-15, A.5-16

**Problem**

Given: The proposed embankment geometry as shown in Figure A.5-2 and the embankment and foundation soil properties at the east approach as provided in Table A.5-1. Assume that the shallow (≈ 3′) surface layer of organic material shown in the idealized soil profile (Figure A.4-2) has been removed and replaced with select material having the same properties as the embankment fill. Required: Perform hand calculations based on the Ordinary Method of Slices to compute the minimum factor of safety of the I-0 approach embankment at the east abutment. Compare the minimum factor of safety obtained from the hand calculations with the minimum factors of safety obtained from computer analyses based on the Ordinary Method of Slices and Bishop's Method. Perform hand calculations based on the sliding (Rankine) block method to compute the minimum factor of safety of the I-0 approach embankment at the east abutment and compare the result with the results obtained from the two circular arc type failure analyses. Determine critical failure mode. Perform hand calculations to assess the potential for lateral squeeze of the embankment foundation soils at this location. Table A.5-1, Geotechnical engineering properties of embankment and foundation soils, East Abutment (Boring BAF-4): Embankment fill: c = 0 psf, φ′ = 40°, γt = 130 pcf. Sand: c = 0 psf, φ′ = 36°, γt = 110 pcf, γsat = 110 pcf, γb = 50 pcf. Silty clay: c = 1,100 psf, φ′ = 0, γt = 125 pcf, γsat = 125 pcf, γb = 65 pcf. Gravel: c = 0 psf, φ′ = 43°, γt = 130 pcf, γsat = 130 pcf, γb = 70 pcf. Figure A.5-2 (Idealized design soil profile, East Abutment): a 33 ft high fill embankment with a 2:1 side slope rests on a 7 ft sand layer, underlain by 35 ft of clay over dense gravel; beyond the toe of the slope the ground surface is 10 ft above the top of the clay, and the clay thins to 25 ft at the left edge of the section; the water table lies within the sand layer. Trial failure circle for the hand solution (the center and radius are those of the minimum-FS circle of the computer solution by Bishop's Method). The soil mass above the arc is divided into 16 vertical slices, numbered from the embankment crest (Slice 1) to the toe side (Slice 16). For each slice the thickness of each stratum is given at the two vertical sides of the slice (one value when equal at both sides); the slice weight per foot of length uses the mean of the two side heights times the width. α is the angle at the circle center between the vertical and the radius to the middle of the slice base (positive on the crest side); l is the chord length of the slice base used in place of the arc length. Slice 1: width 15 ft; fill (130 pcf) 33 ft at one side tapering to 0 ft; α = +60°, chord length l = 36 ft; base in fill, c = 0, φ = 40°, pore water pressure u = 0 psf. Slice 2: width 2 ft; fill (130 pcf) 33 ft; sand (110 pcf) 2 ft tapering to 0 ft; α = +54°, chord length l = 3 ft; base in sand, c = 0, φ = 36°, pore water pressure u = 0 psf. Slice 3: width 4 ft; fill (130 pcf) 33 ft; sand (110 pcf) 7 ft and 2 ft at the two sides; α = +51°, chord length l = 7 ft; base in sand, c = 0, φ = 36°, pore water pressure u = 150 psf. Slice 4: width 12 ft; fill (130 pcf) 33 ft; sand (110 pcf) 7 ft; clay (125 pcf) 12 ft tapering to 0 ft; α = +43°, chord length l = 17 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 5: width 12 ft; fill (130 pcf) 33 ft; sand (110 pcf) 7 ft; clay (125 pcf) 19 ft and 12 ft; α = +34°, chord length l = 15 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 6: width 12 ft; fill (130 pcf) 33 ft; sand (110 pcf) 7 ft; clay (125 pcf) 25 ft and 19 ft; α = +25°, chord length l = 15 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 7: width 12 ft; fill (130 pcf) 27 ft and 33 ft; sand (110 pcf) 7 ft; clay (125 pcf) 25 ft and 28 ft; α = +16°, chord length l = 13 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 8: width 12 ft; fill (130 pcf) 20 ft and 27 ft; sand (110 pcf) 7 ft; clay (125 pcf) 30 ft and 28 ft; α = +9°, chord length l = 13 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 9: width 12 ft; fill (130 pcf) 14 ft and 20 ft; sand (110 pcf) 7 ft; clay (125 pcf) 30 ft; α = +1°, chord length l = 12 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 10: width 12 ft; fill (130 pcf) 9 ft and 14 ft; sand (110 pcf) 7 ft; clay (125 pcf) 28 ft and 30 ft; α = −7°, chord length l = 12 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 11: width 12 ft; fill (130 pcf) 9 ft and 3 ft; sand (110 pcf) 7 ft; clay (125 pcf) 25 ft and 28 ft; α = −15°, chord length l = 13 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 12: width 13 ft; soil at 110 pcf 10 ft; clay (125 pcf) 19 ft and 25 ft; α = −24°, chord length l = 14 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 13: width 12 ft; soil at 110 pcf 10 ft; clay (125 pcf) 12 ft and 19 ft; α = −32°, chord length l = 14 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 14: width 12 ft; soil at 110 pcf 10 ft; clay (125 pcf) 12 ft tapering to 0 ft; α = −42°, chord length l = 16 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 15: width 4 ft; sand (110 pcf) 10 ft and 5 ft at the two sides; α = −49°, chord length l = 6.5 ft; base in sand, c = 0, φ = 36°, pore water pressure u = 150 psf. Slice 16: width 4 ft; sand (110 pcf) 5 ft tapering to 0 ft; α = −53°, chord length l = 6.5 ft; base in sand, c = 0, φ = 36°, pore water pressure u = 0 psf. Use the Ordinary Method of Slices (hand solution) for a unit thickness into the plane of the paper: T = WT sin α (driving), N′ = WT cos α − u l, frictional resistance N′ tan φ, cohesive resistance c l, and FS = [Σ N′ tan φ + Σ c l] / Σ WT sin α (Equations 6-14 to 6-20). Sliding block trial (Figure A.5-11): Rankine active wedge behind the embankment crest through the 33 ft of fill (γt = 130 pcf, φ = 40°) and the 7 ft of sand (γt = 110 pcf, φ = 36°) down to the top of the clay; under the embankment the water table is 2 ft below the top of the sand, so 2 ft of sand lies above it and 5 ft below it. Rankine passive wedge beyond the toe in 10 ft of sand (γt = 110 pcf, φ = 36°), with the water table 5 ft below the ground surface (5 ft above, 5 ft below). Below the water table use the buoyant unit weight of the sand, γb = 50 pcf. The central block slides on the top of the clay (c = 1,100 psf) over a length L = 60 ft. Use Rankine coefficients Ka = tan²(45° − φ/2) and Kp = tan²(45° + φ/2); compute pressures and forces in kips (1 kip = 1,000 lbs) for a unit thickness; FS = (Pp + cL) / Pa. For Slice 6, determine the total weight WT, the tangential driving force T = WT sin α and the resisting force c l, in lbs.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `w_t_slice6_lb` | 93720 | lbs | ±0.5 % |
| `t_slice6_lb` | 39608 | lbs | ±0.5 % |
| `cl_slice6_lb` | 16500 | lbs | ±0.5 % |

---

### M4P-620

- Template: `fhwa-nhi-06-089__ex-a.5-apple-freeway`; family: `manual_v04.fhwa-nhi-06-089`; dataset version 0.4.0
- Source: tier `manual_v04`; Soils and Foundations Reference Manual, Volume II (FHWA NHI-06-089) (2006), Ex A.5 (Apple Freeway), p. A.5-2, A.5-3, A.5-4, A.5-5, A.5-6, A.5-7, A.5-8, A.5-9, A.5-11, A.5-14, A.5-15, A.5-16

**Problem**

Given: The proposed embankment geometry as shown in Figure A.5-2 and the embankment and foundation soil properties at the east approach as provided in Table A.5-1. Assume that the shallow (≈ 3′) surface layer of organic material shown in the idealized soil profile (Figure A.4-2) has been removed and replaced with select material having the same properties as the embankment fill. Required: Perform hand calculations based on the Ordinary Method of Slices to compute the minimum factor of safety of the I-0 approach embankment at the east abutment. Compare the minimum factor of safety obtained from the hand calculations with the minimum factors of safety obtained from computer analyses based on the Ordinary Method of Slices and Bishop's Method. Perform hand calculations based on the sliding (Rankine) block method to compute the minimum factor of safety of the I-0 approach embankment at the east abutment and compare the result with the results obtained from the two circular arc type failure analyses. Determine critical failure mode. Perform hand calculations to assess the potential for lateral squeeze of the embankment foundation soils at this location. Table A.5-1, Geotechnical engineering properties of embankment and foundation soils, East Abutment (Boring BAF-4): Embankment fill: c = 0 psf, φ′ = 40°, γt = 130 pcf. Sand: c = 0 psf, φ′ = 36°, γt = 110 pcf, γsat = 110 pcf, γb = 50 pcf. Silty clay: c = 1,100 psf, φ′ = 0, γt = 125 pcf, γsat = 125 pcf, γb = 65 pcf. Gravel: c = 0 psf, φ′ = 43°, γt = 130 pcf, γsat = 130 pcf, γb = 70 pcf. Figure A.5-2 (Idealized design soil profile, East Abutment): a 33 ft high fill embankment with a 2:1 side slope rests on a 7 ft sand layer, underlain by 35 ft of clay over dense gravel; beyond the toe of the slope the ground surface is 10 ft above the top of the clay, and the clay thins to 25 ft at the left edge of the section; the water table lies within the sand layer. Trial failure circle for the hand solution (the center and radius are those of the minimum-FS circle of the computer solution by Bishop's Method). The soil mass above the arc is divided into 16 vertical slices, numbered from the embankment crest (Slice 1) to the toe side (Slice 16). For each slice the thickness of each stratum is given at the two vertical sides of the slice (one value when equal at both sides); the slice weight per foot of length uses the mean of the two side heights times the width. α is the angle at the circle center between the vertical and the radius to the middle of the slice base (positive on the crest side); l is the chord length of the slice base used in place of the arc length. Slice 1: width 15 ft; fill (130 pcf) 33 ft at one side tapering to 0 ft; α = +60°, chord length l = 36 ft; base in fill, c = 0, φ = 40°, pore water pressure u = 0 psf. Slice 2: width 2 ft; fill (130 pcf) 33 ft; sand (110 pcf) 2 ft tapering to 0 ft; α = +54°, chord length l = 3 ft; base in sand, c = 0, φ = 36°, pore water pressure u = 0 psf. Slice 3: width 4 ft; fill (130 pcf) 33 ft; sand (110 pcf) 7 ft and 2 ft at the two sides; α = +51°, chord length l = 7 ft; base in sand, c = 0, φ = 36°, pore water pressure u = 150 psf. Slice 4: width 12 ft; fill (130 pcf) 33 ft; sand (110 pcf) 7 ft; clay (125 pcf) 12 ft tapering to 0 ft; α = +43°, chord length l = 17 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 5: width 12 ft; fill (130 pcf) 33 ft; sand (110 pcf) 7 ft; clay (125 pcf) 19 ft and 12 ft; α = +34°, chord length l = 15 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 6: width 12 ft; fill (130 pcf) 33 ft; sand (110 pcf) 7 ft; clay (125 pcf) 25 ft and 19 ft; α = +25°, chord length l = 15 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 7: width 12 ft; fill (130 pcf) 27 ft and 33 ft; sand (110 pcf) 7 ft; clay (125 pcf) 25 ft and 28 ft; α = +16°, chord length l = 13 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 8: width 12 ft; fill (130 pcf) 20 ft and 27 ft; sand (110 pcf) 7 ft; clay (125 pcf) 30 ft and 28 ft; α = +9°, chord length l = 13 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 9: width 12 ft; fill (130 pcf) 14 ft and 20 ft; sand (110 pcf) 7 ft; clay (125 pcf) 30 ft; α = +1°, chord length l = 12 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 10: width 12 ft; fill (130 pcf) 9 ft and 14 ft; sand (110 pcf) 7 ft; clay (125 pcf) 28 ft and 30 ft; α = −7°, chord length l = 12 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 11: width 12 ft; fill (130 pcf) 9 ft and 3 ft; sand (110 pcf) 7 ft; clay (125 pcf) 25 ft and 28 ft; α = −15°, chord length l = 13 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 12: width 13 ft; soil at 110 pcf 10 ft; clay (125 pcf) 19 ft and 25 ft; α = −24°, chord length l = 14 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 13: width 12 ft; soil at 110 pcf 10 ft; clay (125 pcf) 12 ft and 19 ft; α = −32°, chord length l = 14 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 14: width 12 ft; soil at 110 pcf 10 ft; clay (125 pcf) 12 ft tapering to 0 ft; α = −42°, chord length l = 16 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 15: width 4 ft; sand (110 pcf) 10 ft and 5 ft at the two sides; α = −49°, chord length l = 6.5 ft; base in sand, c = 0, φ = 36°, pore water pressure u = 150 psf. Slice 16: width 4 ft; sand (110 pcf) 5 ft tapering to 0 ft; α = −53°, chord length l = 6.5 ft; base in sand, c = 0, φ = 36°, pore water pressure u = 0 psf. Use the Ordinary Method of Slices (hand solution) for a unit thickness into the plane of the paper: T = WT sin α (driving), N′ = WT cos α − u l, frictional resistance N′ tan φ, cohesive resistance c l, and FS = [Σ N′ tan φ + Σ c l] / Σ WT sin α (Equations 6-14 to 6-20). Sliding block trial (Figure A.5-11): Rankine active wedge behind the embankment crest through the 33 ft of fill (γt = 130 pcf, φ = 40°) and the 7 ft of sand (γt = 110 pcf, φ = 36°) down to the top of the clay; under the embankment the water table is 2 ft below the top of the sand, so 2 ft of sand lies above it and 5 ft below it. Rankine passive wedge beyond the toe in 10 ft of sand (γt = 110 pcf, φ = 36°), with the water table 5 ft below the ground surface (5 ft above, 5 ft below). Below the water table use the buoyant unit weight of the sand, γb = 50 pcf. The central block slides on the top of the clay (c = 1,100 psf) over a length L = 60 ft. Use Rankine coefficients Ka = tan²(45° − φ/2) and Kp = tan²(45° + φ/2); compute pressures and forces in kips (1 kip = 1,000 lbs) for a unit thickness; FS = (Pp + cL) / Pa. For Slice 9, determine the total weight WT, the tangential driving force T = WT sin α and the resisting force c l, in lbs.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `w_t_slice9_lb` | 80760 | lbs | ±0.5 % |
| `t_slice9_lb` | 1409 | lbs | ±0.5 % |
| `cl_slice9_lb` | 13200 | lbs | ±0.5 % |

---

### M4P-621

- Template: `fhwa-nhi-06-089__ex-a.5-apple-freeway`; family: `manual_v04.fhwa-nhi-06-089`; dataset version 0.4.0
- Source: tier `manual_v04`; Soils and Foundations Reference Manual, Volume II (FHWA NHI-06-089) (2006), Ex A.5 (Apple Freeway), p. A.5-2, A.5-3, A.5-4, A.5-5, A.5-6, A.5-7, A.5-8, A.5-9, A.5-11, A.5-14, A.5-15, A.5-16

**Problem**

Given: The proposed embankment geometry as shown in Figure A.5-2 and the embankment and foundation soil properties at the east approach as provided in Table A.5-1. Assume that the shallow (≈ 3′) surface layer of organic material shown in the idealized soil profile (Figure A.4-2) has been removed and replaced with select material having the same properties as the embankment fill. Required: Perform hand calculations based on the Ordinary Method of Slices to compute the minimum factor of safety of the I-0 approach embankment at the east abutment. Compare the minimum factor of safety obtained from the hand calculations with the minimum factors of safety obtained from computer analyses based on the Ordinary Method of Slices and Bishop's Method. Perform hand calculations based on the sliding (Rankine) block method to compute the minimum factor of safety of the I-0 approach embankment at the east abutment and compare the result with the results obtained from the two circular arc type failure analyses. Determine critical failure mode. Perform hand calculations to assess the potential for lateral squeeze of the embankment foundation soils at this location. Table A.5-1, Geotechnical engineering properties of embankment and foundation soils, East Abutment (Boring BAF-4): Embankment fill: c = 0 psf, φ′ = 40°, γt = 130 pcf. Sand: c = 0 psf, φ′ = 36°, γt = 110 pcf, γsat = 110 pcf, γb = 50 pcf. Silty clay: c = 1,100 psf, φ′ = 0, γt = 125 pcf, γsat = 125 pcf, γb = 65 pcf. Gravel: c = 0 psf, φ′ = 43°, γt = 130 pcf, γsat = 130 pcf, γb = 70 pcf. Figure A.5-2 (Idealized design soil profile, East Abutment): a 33 ft high fill embankment with a 2:1 side slope rests on a 7 ft sand layer, underlain by 35 ft of clay over dense gravel; beyond the toe of the slope the ground surface is 10 ft above the top of the clay, and the clay thins to 25 ft at the left edge of the section; the water table lies within the sand layer. Trial failure circle for the hand solution (the center and radius are those of the minimum-FS circle of the computer solution by Bishop's Method). The soil mass above the arc is divided into 16 vertical slices, numbered from the embankment crest (Slice 1) to the toe side (Slice 16). For each slice the thickness of each stratum is given at the two vertical sides of the slice (one value when equal at both sides); the slice weight per foot of length uses the mean of the two side heights times the width. α is the angle at the circle center between the vertical and the radius to the middle of the slice base (positive on the crest side); l is the chord length of the slice base used in place of the arc length. Slice 1: width 15 ft; fill (130 pcf) 33 ft at one side tapering to 0 ft; α = +60°, chord length l = 36 ft; base in fill, c = 0, φ = 40°, pore water pressure u = 0 psf. Slice 2: width 2 ft; fill (130 pcf) 33 ft; sand (110 pcf) 2 ft tapering to 0 ft; α = +54°, chord length l = 3 ft; base in sand, c = 0, φ = 36°, pore water pressure u = 0 psf. Slice 3: width 4 ft; fill (130 pcf) 33 ft; sand (110 pcf) 7 ft and 2 ft at the two sides; α = +51°, chord length l = 7 ft; base in sand, c = 0, φ = 36°, pore water pressure u = 150 psf. Slice 4: width 12 ft; fill (130 pcf) 33 ft; sand (110 pcf) 7 ft; clay (125 pcf) 12 ft tapering to 0 ft; α = +43°, chord length l = 17 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 5: width 12 ft; fill (130 pcf) 33 ft; sand (110 pcf) 7 ft; clay (125 pcf) 19 ft and 12 ft; α = +34°, chord length l = 15 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 6: width 12 ft; fill (130 pcf) 33 ft; sand (110 pcf) 7 ft; clay (125 pcf) 25 ft and 19 ft; α = +25°, chord length l = 15 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 7: width 12 ft; fill (130 pcf) 27 ft and 33 ft; sand (110 pcf) 7 ft; clay (125 pcf) 25 ft and 28 ft; α = +16°, chord length l = 13 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 8: width 12 ft; fill (130 pcf) 20 ft and 27 ft; sand (110 pcf) 7 ft; clay (125 pcf) 30 ft and 28 ft; α = +9°, chord length l = 13 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 9: width 12 ft; fill (130 pcf) 14 ft and 20 ft; sand (110 pcf) 7 ft; clay (125 pcf) 30 ft; α = +1°, chord length l = 12 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 10: width 12 ft; fill (130 pcf) 9 ft and 14 ft; sand (110 pcf) 7 ft; clay (125 pcf) 28 ft and 30 ft; α = −7°, chord length l = 12 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 11: width 12 ft; fill (130 pcf) 9 ft and 3 ft; sand (110 pcf) 7 ft; clay (125 pcf) 25 ft and 28 ft; α = −15°, chord length l = 13 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 12: width 13 ft; soil at 110 pcf 10 ft; clay (125 pcf) 19 ft and 25 ft; α = −24°, chord length l = 14 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 13: width 12 ft; soil at 110 pcf 10 ft; clay (125 pcf) 12 ft and 19 ft; α = −32°, chord length l = 14 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 14: width 12 ft; soil at 110 pcf 10 ft; clay (125 pcf) 12 ft tapering to 0 ft; α = −42°, chord length l = 16 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 15: width 4 ft; sand (110 pcf) 10 ft and 5 ft at the two sides; α = −49°, chord length l = 6.5 ft; base in sand, c = 0, φ = 36°, pore water pressure u = 150 psf. Slice 16: width 4 ft; sand (110 pcf) 5 ft tapering to 0 ft; α = −53°, chord length l = 6.5 ft; base in sand, c = 0, φ = 36°, pore water pressure u = 0 psf. Use the Ordinary Method of Slices (hand solution) for a unit thickness into the plane of the paper: T = WT sin α (driving), N′ = WT cos α − u l, frictional resistance N′ tan φ, cohesive resistance c l, and FS = [Σ N′ tan φ + Σ c l] / Σ WT sin α (Equations 6-14 to 6-20). Sliding block trial (Figure A.5-11): Rankine active wedge behind the embankment crest through the 33 ft of fill (γt = 130 pcf, φ = 40°) and the 7 ft of sand (γt = 110 pcf, φ = 36°) down to the top of the clay; under the embankment the water table is 2 ft below the top of the sand, so 2 ft of sand lies above it and 5 ft below it. Rankine passive wedge beyond the toe in 10 ft of sand (γt = 110 pcf, φ = 36°), with the water table 5 ft below the ground surface (5 ft above, 5 ft below). Below the water table use the buoyant unit weight of the sand, γb = 50 pcf. The central block slides on the top of the clay (c = 1,100 psf) over a length L = 60 ft. Use Rankine coefficients Ka = tan²(45° − φ/2) and Kp = tan²(45° + φ/2); compute pressures and forces in kips (1 kip = 1,000 lbs) for a unit thickness; FS = (Pp + cL) / Pa. For Slice 10, determine the total weight WT, the tangential driving force T = WT sin α and the resisting force c l, in lbs.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `w_t_slice10_lb` | 70680 | lbs | ±0.5 % |
| `t_slice10_lb` | -8614 | lbs | ±0.5 % |
| `cl_slice10_lb` | 13200 | lbs | ±0.5 % |

---

### M4P-623

- Template: `fhwa-nhi-06-089__ex-a.5-apple-freeway`; family: `manual_v04.fhwa-nhi-06-089`; dataset version 0.4.0
- Source: tier `manual_v04`; Soils and Foundations Reference Manual, Volume II (FHWA NHI-06-089) (2006), Ex A.5 (Apple Freeway), p. A.5-2, A.5-3, A.5-4, A.5-5, A.5-6, A.5-7, A.5-8, A.5-9, A.5-11, A.5-14, A.5-15, A.5-16

**Problem**

Given: The proposed embankment geometry as shown in Figure A.5-2 and the embankment and foundation soil properties at the east approach as provided in Table A.5-1. Assume that the shallow (≈ 3′) surface layer of organic material shown in the idealized soil profile (Figure A.4-2) has been removed and replaced with select material having the same properties as the embankment fill. Required: Perform hand calculations based on the Ordinary Method of Slices to compute the minimum factor of safety of the I-0 approach embankment at the east abutment. Compare the minimum factor of safety obtained from the hand calculations with the minimum factors of safety obtained from computer analyses based on the Ordinary Method of Slices and Bishop's Method. Perform hand calculations based on the sliding (Rankine) block method to compute the minimum factor of safety of the I-0 approach embankment at the east abutment and compare the result with the results obtained from the two circular arc type failure analyses. Determine critical failure mode. Perform hand calculations to assess the potential for lateral squeeze of the embankment foundation soils at this location. Table A.5-1, Geotechnical engineering properties of embankment and foundation soils, East Abutment (Boring BAF-4): Embankment fill: c = 0 psf, φ′ = 40°, γt = 130 pcf. Sand: c = 0 psf, φ′ = 36°, γt = 110 pcf, γsat = 110 pcf, γb = 50 pcf. Silty clay: c = 1,100 psf, φ′ = 0, γt = 125 pcf, γsat = 125 pcf, γb = 65 pcf. Gravel: c = 0 psf, φ′ = 43°, γt = 130 pcf, γsat = 130 pcf, γb = 70 pcf. Figure A.5-2 (Idealized design soil profile, East Abutment): a 33 ft high fill embankment with a 2:1 side slope rests on a 7 ft sand layer, underlain by 35 ft of clay over dense gravel; beyond the toe of the slope the ground surface is 10 ft above the top of the clay, and the clay thins to 25 ft at the left edge of the section; the water table lies within the sand layer. Trial failure circle for the hand solution (the center and radius are those of the minimum-FS circle of the computer solution by Bishop's Method). The soil mass above the arc is divided into 16 vertical slices, numbered from the embankment crest (Slice 1) to the toe side (Slice 16). For each slice the thickness of each stratum is given at the two vertical sides of the slice (one value when equal at both sides); the slice weight per foot of length uses the mean of the two side heights times the width. α is the angle at the circle center between the vertical and the radius to the middle of the slice base (positive on the crest side); l is the chord length of the slice base used in place of the arc length. Slice 1: width 15 ft; fill (130 pcf) 33 ft at one side tapering to 0 ft; α = +60°, chord length l = 36 ft; base in fill, c = 0, φ = 40°, pore water pressure u = 0 psf. Slice 2: width 2 ft; fill (130 pcf) 33 ft; sand (110 pcf) 2 ft tapering to 0 ft; α = +54°, chord length l = 3 ft; base in sand, c = 0, φ = 36°, pore water pressure u = 0 psf. Slice 3: width 4 ft; fill (130 pcf) 33 ft; sand (110 pcf) 7 ft and 2 ft at the two sides; α = +51°, chord length l = 7 ft; base in sand, c = 0, φ = 36°, pore water pressure u = 150 psf. Slice 4: width 12 ft; fill (130 pcf) 33 ft; sand (110 pcf) 7 ft; clay (125 pcf) 12 ft tapering to 0 ft; α = +43°, chord length l = 17 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 5: width 12 ft; fill (130 pcf) 33 ft; sand (110 pcf) 7 ft; clay (125 pcf) 19 ft and 12 ft; α = +34°, chord length l = 15 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 6: width 12 ft; fill (130 pcf) 33 ft; sand (110 pcf) 7 ft; clay (125 pcf) 25 ft and 19 ft; α = +25°, chord length l = 15 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 7: width 12 ft; fill (130 pcf) 27 ft and 33 ft; sand (110 pcf) 7 ft; clay (125 pcf) 25 ft and 28 ft; α = +16°, chord length l = 13 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 8: width 12 ft; fill (130 pcf) 20 ft and 27 ft; sand (110 pcf) 7 ft; clay (125 pcf) 30 ft and 28 ft; α = +9°, chord length l = 13 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 9: width 12 ft; fill (130 pcf) 14 ft and 20 ft; sand (110 pcf) 7 ft; clay (125 pcf) 30 ft; α = +1°, chord length l = 12 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 10: width 12 ft; fill (130 pcf) 9 ft and 14 ft; sand (110 pcf) 7 ft; clay (125 pcf) 28 ft and 30 ft; α = −7°, chord length l = 12 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 11: width 12 ft; fill (130 pcf) 9 ft and 3 ft; sand (110 pcf) 7 ft; clay (125 pcf) 25 ft and 28 ft; α = −15°, chord length l = 13 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 12: width 13 ft; soil at 110 pcf 10 ft; clay (125 pcf) 19 ft and 25 ft; α = −24°, chord length l = 14 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 13: width 12 ft; soil at 110 pcf 10 ft; clay (125 pcf) 12 ft and 19 ft; α = −32°, chord length l = 14 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 14: width 12 ft; soil at 110 pcf 10 ft; clay (125 pcf) 12 ft tapering to 0 ft; α = −42°, chord length l = 16 ft; base in clay (c = 1,100 psf, φ = 0; total stress, pore pressure not used). Slice 15: width 4 ft; sand (110 pcf) 10 ft and 5 ft at the two sides; α = −49°, chord length l = 6.5 ft; base in sand, c = 0, φ = 36°, pore water pressure u = 150 psf. Slice 16: width 4 ft; sand (110 pcf) 5 ft tapering to 0 ft; α = −53°, chord length l = 6.5 ft; base in sand, c = 0, φ = 36°, pore water pressure u = 0 psf. Use the Ordinary Method of Slices (hand solution) for a unit thickness into the plane of the paper: T = WT sin α (driving), N′ = WT cos α − u l, frictional resistance N′ tan φ, cohesive resistance c l, and FS = [Σ N′ tan φ + Σ c l] / Σ WT sin α (Equations 6-14 to 6-20). Sliding block trial (Figure A.5-11): Rankine active wedge behind the embankment crest through the 33 ft of fill (γt = 130 pcf, φ = 40°) and the 7 ft of sand (γt = 110 pcf, φ = 36°) down to the top of the clay; under the embankment the water table is 2 ft below the top of the sand, so 2 ft of sand lies above it and 5 ft below it. Rankine passive wedge beyond the toe in 10 ft of sand (γt = 110 pcf, φ = 36°), with the water table 5 ft below the ground surface (5 ft above, 5 ft below). Below the water table use the buoyant unit weight of the sand, γb = 50 pcf. The central block slides on the top of the clay (c = 1,100 psf) over a length L = 60 ft. Use Rankine coefficients Ka = tan²(45° − φ/2) and Kp = tan²(45° + φ/2); compute pressures and forces in kips (1 kip = 1,000 lbs) for a unit thickness; FS = (Pp + cL) / Pa. For Slice 12, determine the total weight WT, the tangential driving force T = WT sin α and the resisting force c l, in lbs.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `w_t_slice12_lb` | 50050 | lbs | ±0.5 % |
| `t_slice12_lb` | -20357 | lbs | ±0.5 % |
| `cl_slice12_lb` | 15400 | lbs | ±0.5 % |

---

### SL-506-0cc48491d50f

- Template: `SL-506`; family: `slope_v03.required_slope_angle`; dataset version 0.3.4
- Source: tier `v0.3 (tier not recorded)`; anchor `published_example`

**Problem**

Establish the largest slope angle beta_max_deg, in degrees, for which FS equals the target for the conditions below. Neglect tension cracks and seismic loading.

A slip surface 2 m below and parallel to the ground surface bounds a potential infinite-slope failure; the slope angle itself is open. The slope is a clean, cohesionless sand with an effective friction angle of 35 degrees. Density testing puts the total unit weight at 18.5 kN/m3. 25% of the depth above the slip plane is saturated, with seepage parallel to the face. Design calls for FS = 1.45.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `beta_max_deg` | 22.7281 | deg | ±2 % |

---

### SL-506-1c954390819a

- Template: `SL-506`; family: `slope_v03.required_slope_angle`; dataset version 0.3.4
- Source: tier `v0.3 (tier not recorded)`; anchor `published_example`

**Problem**

A slip surface 6 m below and parallel to the ground surface bounds a potential infinite-slope failure; the slope angle itself is open. Seepage runs parallel to the slope, with water filling the lower 40% of the depth above the slip surface.

Site testing gives an effective friction angle of 41 degrees for the cohesionless slope material. Density testing puts the total unit weight at 19.5 kN/m3. A factor of safety of exactly 1.2 governs the design.

Quantify a single angle, beta_max_deg, in degrees: the steepest slope at the target factor of safety. Neglect tension cracks and seismic loading.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `beta_max_deg` | 30.0551 | deg | ±2 % |

---

### SL-506-2241cdc626a1

- Template: `SL-506`; family: `slope_v03.required_slope_angle`; dataset version 0.3.4
- Source: tier `v0.3 (tier not recorded)`; anchor `published_example`

**Problem**

A slip surface 3 m below and parallel to the ground surface bounds a potential infinite-slope failure; the slope angle itself is open.

No cohesion is present; the sand's friction angle measures 39 degrees. Its total unit weight measures 19 kN/m3. Water fills 75% of the depth to the slip plane, flowing parallel to the slope. A factor of safety of 1.4 is wanted.

Evaluate beta_max_deg — the maximum slope angle in degrees that still meets the target factor of safety. Neglect tension cracks and seismic loading.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `beta_max_deg` | 19.516 | deg | ±2 % |

---

### SL-506-3e2a82275878

- Template: `SL-506`; family: `slope_v03.required_slope_angle`; dataset version 0.3.4
- Source: tier `v0.3 (tier not recorded)`; anchor `published_example`

**Problem**

A slip surface 4 m below and parallel to the ground surface bounds a potential infinite-slope failure; the slope angle itself is open.

Borings show cohesionless sand, phi = 41 degrees, throughout the slope mass. The soil's total unit weight is 19 kN/m3. Piezometer readings put 35% of the depth above the slip plane in the saturated zone, seepage running parallel to the face. A factor of safety of 1.4 is wanted.

Evaluate beta_max_deg, the slope angle at which the target factor of safety is just met. Neglect tension cracks and seismic loading.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `beta_max_deg` | 26.963 | deg | ±2 % |

---

### SL-506-4af1248e59b0

- Template: `SL-506`; family: `slope_v03.required_slope_angle`; dataset version 0.3.4
- Source: tier `v0.3 (tier not recorded)`; anchor `published_example`

**Problem**

Borings show cohesionless sand, phi = 33 degrees, throughout the slope mass. Unit weight for the slope material is 19 kN/m3. A factor of safety of exactly 1.25 governs the design. Parallel seepage saturates the lower 80% of the profile above the failure surface. A slip surface 4.5 m below and parallel to the ground surface bounds a potential infinite-slope failure; the slope angle itself is open.

Find a single angle, beta_max_deg, in degrees: the steepest slope at the target factor of safety. Neglect tension cracks and seismic loading.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `beta_max_deg` | 16.9583 | deg | ±2 % |

---

### SL-506-99e9bf71a0a8

- Template: `SL-506`; family: `slope_v03.required_slope_angle`; dataset version 0.3.4
- Source: tier `v0.3 (tier not recorded)`; anchor `published_example`

**Problem**

Establish the largest slope angle beta_max_deg, in degrees, for which FS equals the target for the conditions below. Neglect tension cracks and seismic loading.

A slip surface 3 m below and parallel to the ground surface bounds a potential infinite-slope failure; the slope angle itself is open. Investigation confirms a cohesionless sand, phi′ = 40 degrees, throughout the section. The material's total unit weight comes to 19 kN/m3. The wetted fraction reaches 80% of the depth to the failure plane, seepage parallel to the face. A factor of safety of 1.5 is wanted.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `beta_max_deg` | 18.177 | deg | ±2 % |

---

### SL-506-adbcfc1ff81b

- Template: `SL-506`; family: `slope_v03.required_slope_angle`; dataset version 0.3.4
- Source: tier `v0.3 (tier not recorded)`; anchor `published_example`

**Problem**

Establish beta_max_deg, the slope angle at which the target factor of safety is just met for the conditions below. Neglect tension cracks and seismic loading.

A slip surface 5 m below and parallel to the ground surface bounds a potential infinite-slope failure; the slope angle itself is open. Site testing gives an effective friction angle of 32 degrees for the cohesionless slope material. The soil's total unit weight is 19 kN/m3. A water table parallel to the face saturates the lower 45% of the soil above the failure plane. Design calls for FS = 1.35.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `beta_max_deg` | 19.5613 | deg | ±2 % |

---

### SL-506-bf7dde99e6a8

- Template: `SL-506`; family: `slope_v03.required_slope_angle`; dataset version 0.3.4
- Source: tier `v0.3 (tier not recorded)`; anchor `published_example`

**Problem**

The soil forming the slope is granular, friction angle 35 degrees, with no effective cohesion. Density testing puts the total unit weight at 20 kN/m3. A factor of safety of 1.3 is wanted. Parallel seepage saturates the lower 50% of the profile above the failure surface. A slip surface 4 m below and parallel to the ground surface bounds a potential infinite-slope failure; the slope angle itself is open.

Find beta_max_deg — the maximum slope angle in degrees that still meets the target factor of safety. Neglect tension cracks and seismic loading.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `beta_max_deg` | 22.1229 | deg | ±2 % |

---

### SL-506-c3efcd1d8426

- Template: `SL-506`; family: `slope_v03.required_slope_angle`; dataset version 0.3.4
- Source: tier `v0.3 (tier not recorded)`; anchor `published_example`

**Problem**

Establish beta_max_deg — the maximum slope angle in degrees that still meets the target factor of safety for the conditions below. Neglect tension cracks and seismic loading.

A slip surface 5.5 m below and parallel to the ground surface bounds a potential infinite-slope failure; the slope angle itself is open. Clean granular sand, 42 degrees of friction, makes up the slope mass. A total unit weight of 18.5 kN/m3 applies throughout. The wetted fraction reaches 20% of the depth to the failure plane, seepage parallel to the face. Design calls for FS = 1.5.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `beta_max_deg` | 28.2184 | deg | ±2 % |

---

### SL-507-0469f65919d0

- Template: `SL-507`; family: `slope_v03.oms_us_units`; dataset version 0.3.4
- Source: tier `v0.3 (tier not recorded)`; anchor `published_example`

**Problem**

The governing criterion is FS ≥ 1.5. Base strength is uniform across the 5 stated slices (7.8 ft wide each), c′ = 637.49 psf, phi′ = 21 degrees: Slice 1: W = 14040 lb/ft, α = 30°, l = 9.00666 ft, u = 90 psf; Slice 2: W = 11700 lb/ft, α = 24.5°, l = 8.57179 ft, u = 75 psf; Slice 3: W = 9360 lb/ft, α = 19°, l = 8.24944 ft, u = 60 psf; Slice 4: W = 7020 lb/ft, α = 13.5°, l = 8.02164 ft, u = 45 psf; Slice 5: W = 4680 lb/ft, α = 8°, l = 7.87666 ft, u = 30 psf.

Find FS by the Ordinary Method of Slices, plus a verdict on the slope's adequacy. Neglect tension cracks and seismic loading.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `fs` | 2.45062 | - | ±2 % |
| `verdict` | `adequate` | - | exact match |

---

### SL-507-509f6e1118ed

- Template: `SL-507`; family: `slope_v03.oms_us_units`; dataset version 0.3.4
- Source: tier `v0.3 (tier not recorded)`; anchor `published_example`

**Problem**

A factor of safety of 1.5 or more is required for adequacy. The slip surface is discretised into 5 slices of 7.4 ft width; c′ = 681.09 psf and phi′ = 24 degrees apply along every base: Slice 1: W = 14208 lb/ft, α = 33°, l = 8.82349 ft, u = 192 psf; Slice 2: W = 11544 lb/ft, α = 27°, l = 8.30521 ft, u = 156 psf; Slice 3: W = 8880 lb/ft, α = 21°, l = 7.92647 ft, u = 120 psf; Slice 4: W = 6216 lb/ft, α = 15°, l = 7.66104 ft, u = 84 psf; Slice 5: W = 3552 lb/ft, α = 9°, l = 7.49224 ft, u = 48 psf.

Find the slope's Ordinary-Method-of-Slices FS together with the adequacy verdict. Neglect tension cracks and seismic loading.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `fs` | 2.34616 | - | ±2 % |
| `verdict` | `adequate` | - | exact match |

---

### SL-507-5b72e562c639

- Template: `SL-507`; family: `slope_v03.oms_us_units`; dataset version 0.3.4
- Source: tier `v0.3 (tier not recorded)`; anchor `published_example`

**Problem**

An FS of at least 1.5 is demanded for adequacy. Every one of the 5 slices below is 8 ft wide and shares c′ = 628.78 psf and phi′ = 26 degrees along its base: Slice 1: W = 14592 lb/ft, α = 30°, l = 9.2376 ft, u = 182.4 psf; Slice 2: W = 12312 lb/ft, α = 25.25°, l = 8.8451 ft, u = 153.9 psf; Slice 3: W = 10032 lb/ft, α = 20.5°, l = 8.54087 ft, u = 125.4 psf; Slice 4: W = 7752 lb/ft, α = 15.75°, l = 8.31207 ft, u = 96.9 psf; Slice 5: W = 5472 lb/ft, α = 11°, l = 8.14973 ft, u = 68.4 psf.

Find the factor of safety FS by the Ordinary Method of Slices, and the verdict — whether the slope is adequate. Neglect tension cracks and seismic loading.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `fs` | 2.43916 | - | ±2 % |
| `verdict` | `adequate` | - | exact match |

---

### SL-507-6a4e425ae462

- Template: `SL-507`; family: `slope_v03.oms_us_units`; dataset version 0.3.4
- Source: tier `v0.3 (tier not recorded)`; anchor `published_example`

**Problem**

Every one of the 5 slices below is 8.2 ft wide and shares c′ = 64.83 psf and phi′ = 26 degrees along its base: Slice 1: W = 16646 lb/ft, α = 34°, l = 9.89099 ft, u = 203 psf; Slice 2: W = 13792.4 lb/ft, α = 27.75°, l = 9.26567 ft, u = 168.2 psf; Slice 3: W = 10938.8 lb/ft, α = 21.5°, l = 8.81325 ft, u = 133.4 psf; Slice 4: W = 8085.2 lb/ft, α = 15.25°, l = 8.49928 ft, u = 98.6 psf; Slice 5: W = 5231.6 lb/ft, α = 9°, l = 8.30221 ft, u = 63.8 psf.

For the design to pass, FS must reach 1.5 or higher.

Quantify FS by the Ordinary Method of Slices, plus a verdict on the slope's adequacy. Neglect tension cracks and seismic loading.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `fs` | 1.05339 | - | ±2 % |
| `verdict` | `not adequate` | - | exact match |

---

### SL-507-7d2c3fb35e02

- Template: `SL-507`; family: `slope_v03.oms_us_units`; dataset version 0.3.4
- Source: tier `v0.3 (tier not recorded)`; anchor `published_example`

**Problem**

Establish the factor of safety FS by the Ordinary Method of Slices, and the verdict — whether the slope is adequate for the conditions below. Neglect tension cracks and seismic loading.

The failure mass is divided into 5 slices, crest to toe, each 8 ft wide, carrying an effective cohesion of 629.68 psf and a friction angle of 22 degrees along its base: Slice 1: W = 14592 lb/ft, α = 35°, l = 9.7662 ft, u = 273.6 psf; Slice 2: W = 11970 lb/ft, α = 28.5°, l = 9.10315 ft, u = 224.437 psf; Slice 3: W = 9348 lb/ft, α = 22°, l = 8.62828 ft, u = 175.275 psf; Slice 4: W = 6726 lb/ft, α = 15.5°, l = 8.30194 ft, u = 126.112 psf; Slice 5: W = 4104 lb/ft, α = 9°, l = 8.09972 ft, u = 76.95 psf. The design must reach a factor of safety of 1.5 or better.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `fs` | 2.06215 | - | ±2 % |
| `verdict` | `adequate` | - | exact match |

---

### SL-507-90e5bd4d09af

- Template: `SL-507`; family: `slope_v03.oms_us_units`; dataset version 0.3.4
- Source: tier `v0.3 (tier not recorded)`; anchor `published_example`

**Problem**

Establish FS by the Ordinary Method of Slices, and the verdict: adequate or not for the conditions below. Neglect tension cracks and seismic loading.

The stated geometry gives 5 slices, 8.8 ft wide each, base strength c′ = 619.33 psf, phi′ = 21 degrees throughout: Slice 1: W = 15276.8 lb/ft, α = 34°, l = 10.6147 ft, u = 173.6 psf; Slice 2: W = 12566.4 lb/ft, α = 27.75°, l = 9.94364 ft, u = 142.8 psf; Slice 3: W = 9856 lb/ft, α = 21.5°, l = 9.45812 ft, u = 112 psf; Slice 4: W = 7145.6 lb/ft, α = 15.25°, l = 9.12118 ft, u = 81.2 psf; Slice 5: W = 4435.2 lb/ft, α = 9°, l = 8.90969 ft, u = 50.4 psf. The required factor of safety is 1.5.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `fs` | 2.1682 | - | ±2 % |
| `verdict` | `adequate` | - | exact match |

---

### SL-507-d2e7deb4a59e

- Template: `SL-507`; family: `slope_v03.oms_us_units`; dataset version 0.3.4
- Source: tier `v0.3 (tier not recorded)`; anchor `published_example`

**Problem**

The stated geometry gives 5 slices, 7.6 ft wide each, base strength c′ = 61.43 psf, phi′ = 20 degrees throughout: Slice 1: W = 15694 lb/ft, α = 32°, l = 8.96176 ft, u = 309.75 psf; Slice 2: W = 12779.4 lb/ft, α = 26.5°, l = 8.49224 ft, u = 252.225 psf; Slice 3: W = 9864.8 lb/ft, α = 21°, l = 8.1407 ft, u = 194.7 psf; Slice 4: W = 6950.2 lb/ft, α = 15.5°, l = 7.88684 ft, u = 137.175 psf; Slice 5: W = 4035.6 lb/ft, α = 10°, l = 7.71724 ft, u = 79.65 psf.

The stability criterion calls for FS ≥ 1.5.

Quantify FS together with the verdict — adequate or not — for the slope. Neglect tension cracks and seismic loading.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `fs` | 0.785077 | - | ±2 % |
| `verdict` | `not adequate` | - | exact match |

---

### SL-507-e3629334b950

- Template: `SL-507`; family: `slope_v03.oms_us_units`; dataset version 0.3.4
- Source: tier `v0.3 (tier not recorded)`; anchor `published_example`

**Problem**

Adequacy is judged against a required factor of safety of 1.5. The stated geometry gives 5 slices, 8 ft wide each, base strength c′ = 65.48 psf, phi′ = 23 degrees throughout: Slice 1: W = 14592 lb/ft, α = 35°, l = 9.7662 ft, u = 182.4 psf; Slice 2: W = 12312 lb/ft, α = 28.5°, l = 9.10315 ft, u = 153.9 psf; Slice 3: W = 10032 lb/ft, α = 22°, l = 8.62828 ft, u = 125.4 psf; Slice 4: W = 7752 lb/ft, α = 15.5°, l = 8.30194 ft, u = 96.9 psf; Slice 5: W = 5472 lb/ft, α = 9°, l = 8.09972 ft, u = 68.4 psf.

Find the computed factor of safety FS and the adequacy verdict for the slope. Neglect tension cracks and seismic loading.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `fs` | 0.934903 | - | ±2 % |
| `verdict` | `not adequate` | - | exact match |

---

### SL-507-e5955ed30dce

- Template: `SL-507`; family: `slope_v03.oms_us_units`; dataset version 0.3.4
- Source: tier `v0.3 (tier not recorded)`; anchor `published_example`

**Problem**

Establish FS by the Ordinary Method of Slices, and the verdict: adequate or not for the conditions below. Neglect tension cracks and seismic loading.

The slip surface is discretised into 5 slices of 8.8 ft width; c′ = 54.36 psf and phi′ = 26 degrees apply along every base: Slice 1: W = 17556 lb/ft, α = 35°, l = 10.7428 ft, u = 199.5 psf; Slice 2: W = 14546.4 lb/ft, α = 28.25°, l = 9.98989 ft, u = 165.3 psf; Slice 3: W = 11536.8 lb/ft, α = 21.5°, l = 9.45812 ft, u = 131.1 psf; Slice 4: W = 8527.2 lb/ft, α = 14.75°, l = 9.09988 ft, u = 96.9 psf; Slice 5: W = 5517.6 lb/ft, α = 8°, l = 8.88648 ft, u = 62.7 psf. An FS of at least 1.5 is demanded for adequacy.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `fs` | 1.02179 | - | ±2 % |
| `verdict` | `not adequate` | - | exact match |

---

### SL-508-0303f58329dd

- Template: `SL-508`; family: `slope_v03.governing_distractor_layer`; dataset version 0.3.4
- Source: tier `v0.3 (tier not recorded)`; anchor `published_example`

**Problem**

Base strength is uniform across the 5 stated slices (2.25 m wide each), c′ = 13 kPa, phi′ = 26 degrees: Slice 1: W = 241.312 kN/m, α = 35°, l = 2.74674 m, u = 16.0875 kPa; Slice 2: W = 191.953 kN/m, α = 28.5°, l = 2.56026 m, u = 12.7969 kPa; Slice 3: W = 142.594 kN/m, α = 22°, l = 2.4267 m, u = 9.50625 kPa; Slice 4: W = 93.2344 kN/m, α = 15.5°, l = 2.33492 m, u = 6.21562 kPa; Slice 5: W = 43.875 kN/m, α = 9°, l = 2.27805 m, u = 2.925 kPa.

A lower, stiffer layer — c′ = 35 kPa, phi′ = 37.5 degrees, 21.7 kN/m3 — underlies the slip surface without reaching it.

Evaluate fs_oms and fs_bishop — the two methods' factors of safety — with fs_governing marking whichever is lower. Neglect tension cracks and seismic loading.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `fs_oms` | 1.29925 | - | ±2 % |
| `fs_bishop` | 1.33746 | - | ±2 % |
| `fs_governing` | 1.29925 | - | ±2 % |

---

### SL-508-18a079c1e311

- Template: `SL-508`; family: `slope_v03.governing_distractor_layer`; dataset version 0.3.4
- Source: tier `v0.3 (tier not recorded)`; anchor `published_example`

**Problem**

Establish fs_oms, fs_bishop, and fs_governing: the two methods and whichever governs, the lower for the conditions below. Neglect tension cracks and seismic loading.

5 slices, each 2.75 m wide, describe the sliding mass, every base sharing c′ = 14 kPa and phi′ = 24 degrees: Slice 1: W = 240.625 kN/m, α = 30°, l = 3.17543 m, u = 13.125 kPa; Slice 2: W = 204.531 kN/m, α = 25.25°, l = 3.0405 m, u = 11.1562 kPa; Slice 3: W = 168.438 kN/m, α = 20.5°, l = 2.93593 m, u = 9.1875 kPa; Slice 4: W = 132.344 kN/m, α = 15.75°, l = 2.85728 m, u = 7.21875 kPa; Slice 5: W = 96.25 kN/m, α = 11°, l = 2.80147 m, u = 5.25 kPa. Beneath the sliding mass lies a stronger soil: c′ 39 kPa, phi′ 37 degrees, 20 kN/m3 unit weight.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `fs_oms` | 1.52761 | - | ±2 % |
| `fs_bishop` | 1.54963 | - | ±2 % |
| `fs_governing` | 1.52761 | - | ±2 % |

---

### SL-508-4dd81de4bfbd

- Template: `SL-508`; family: `slope_v03.governing_distractor_layer`; dataset version 0.3.4
- Source: tier `v0.3 (tier not recorded)`; anchor `published_example`

**Problem**

Establish the governing value fs_governing — the lower — together with fs_oms and fs_bishop, the values behind it for the conditions below. Neglect tension cracks and seismic loading.

The failure mass is divided into 5 slices, crest to toe, each 2.75 m wide, carrying an effective cohesion of 11 kPa and a friction angle of 28 degrees along its base: Slice 1: W = 235.125 kN/m, α = 38°, l = 3.4898 m, u = 21.375 kPa; Slice 2: W = 209 kN/m, α = 31°, l = 3.20824 m, u = 19 kPa; Slice 3: W = 182.875 kN/m, α = 24°, l = 3.01025 m, u = 16.625 kPa; Slice 4: W = 156.75 kN/m, α = 17°, l = 2.87565 m, u = 14.25 kPa; Slice 5: W = 130.625 kN/m, α = 10°, l = 2.79242 m, u = 11.875 kPa. A lower, stiffer layer — c′ = 32 kPa, phi′ = 39 degrees, 21.1 kN/m3 — underlies the slip surface without reaching it.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `fs_oms` | 1.16809 | - | ±2 % |
| `fs_bishop` | 1.21385 | - | ±2 % |
| `fs_governing` | 1.16809 | - | ±2 % |

---

### SL-508-5e4e3f2fc954

- Template: `SL-508`; family: `slope_v03.governing_distractor_layer`; dataset version 0.3.4
- Source: tier `v0.3 (tier not recorded)`; anchor `published_example`

**Problem**

Establish the Ordinary Method of Slices value fs_oms, the Bishop Simplified value fs_bishop, and the governing one, fs_governing, the lower of the two for the conditions below. Neglect tension cracks and seismic loading.

5 slices, each 2.5 m wide, describe the sliding mass, every base sharing c′ = 19 kPa and phi′ = 24 degrees: Slice 1: W = 218.75 kN/m, α = 35°, l = 3.05194 m, u = 0 kPa; Slice 2: W = 188.672 kN/m, α = 28.75°, l = 2.85152 m, u = 0 kPa; Slice 3: W = 158.594 kN/m, α = 22.5°, l = 2.70598 m, u = 0 kPa; Slice 4: W = 128.516 kN/m, α = 16.25°, l = 2.60403 m, u = 0 kPa; Slice 5: W = 98.4375 kN/m, α = 10°, l = 2.53857 m, u = 0 kPa. The stratum below the failure surface carries 43 kPa cohesion and 36.5 degrees of friction at 19.9 kN/m3.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `fs_oms` | 1.75183 | - | ±2 % |
| `fs_bishop` | 1.78471 | - | ±2 % |
| `fs_governing` | 1.75183 | - | ±2 % |

---

### SL-508-82258fc8a6fb

- Template: `SL-508`; family: `slope_v03.governing_distractor_layer`; dataset version 0.3.4
- Source: tier `v0.3 (tier not recorded)`; anchor `published_example`

**Problem**

Underlying the failure surface, unreached by any slice, is a layer of 28 kPa cohesion and 33.5 degrees friction, 19.8 kN/m3. 5 slices, 2.5 m wide apiece, make up the sliding mass, each base tested at c′ = 10 kPa and phi′ = 24 degrees: Slice 1: W = 270 kN/m, α = 29°, l = 2.85839 m, u = 21.6 kPa; Slice 2: W = 216.562 kN/m, α = 24°, l = 2.73659 m, u = 17.325 kPa; Slice 3: W = 163.125 kN/m, α = 19°, l = 2.64405 m, u = 13.05 kPa; Slice 4: W = 109.688 kN/m, α = 14°, l = 2.57653 m, u = 8.775 kPa; Slice 5: W = 56.25 kN/m, α = 9°, l = 2.53116 m, u = 4.5 kPa.

Find fs_oms, fs_bishop, and fs_governing: the two methods and whichever governs, the lower. Neglect tension cracks and seismic loading.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `fs_oms` | 1.26334 | - | ±2 % |
| `fs_bishop` | 1.28708 | - | ±2 % |
| `fs_governing` | 1.26334 | - | ±2 % |

---

### SL-508-8553ec997405

- Template: `SL-508`; family: `slope_v03.governing_distractor_layer`; dataset version 0.3.4
- Source: tier `v0.3 (tier not recorded)`; anchor `published_example`

**Problem**

The slip surface is discretised into 5 slices of 2.5 m width; c′ = 16 kPa and phi′ = 26 degrees apply along every base: Slice 1: W = 332.5 kN/m, α = 37°, l = 3.13034 m, u = 13.3 kPa; Slice 2: W = 276.094 kN/m, α = 29.75°, l = 2.87952 m, u = 11.0438 kPa; Slice 3: W = 219.688 kN/m, α = 22.5°, l = 2.70598 m, u = 8.7875 kPa; Slice 4: W = 163.281 kN/m, α = 15.25°, l = 2.59124 m, u = 6.53125 kPa; Slice 5: W = 106.875 kN/m, α = 8°, l = 2.52457 m, u = 4.275 kPa.

Beneath the sliding mass lies a stronger soil: c′ 36 kPa, phi′ 36.5 degrees, 21 kN/m3 unit weight.

Quantify the governing value fs_governing — the lower — together with fs_oms and fs_bishop, the values behind it. Neglect tension cracks and seismic loading.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `fs_oms` | 1.32411 | - | ±2 % |
| `fs_bishop` | 1.3686 | - | ±2 % |
| `fs_governing` | 1.32411 | - | ±2 % |

---

### SL-508-92fc00b0987a

- Template: `SL-508`; family: `slope_v03.governing_distractor_layer`; dataset version 0.3.4
- Source: tier `v0.3 (tier not recorded)`; anchor `published_example`

**Problem**

5 slices, each 2.75 m wide, describe the sliding mass, every base sharing c′ = 10 kPa and phi′ = 29 degrees: Slice 1: W = 247.5 kN/m, α = 34°, l = 3.3171 m, u = 4.5 kPa; Slice 2: W = 209.688 kN/m, α = 27.25°, l = 3.0933 m, u = 3.8125 kPa; Slice 3: W = 171.875 kN/m, α = 20.5°, l = 2.93593 m, u = 3.125 kPa; Slice 4: W = 134.062 kN/m, α = 13.75°, l = 2.83113 m, u = 2.4375 kPa; Slice 5: W = 96.25 kN/m, α = 7°, l = 2.77065 m, u = 1.75 kPa.

Beneath the sliding mass lies a stronger soil: c′ 35 kPa, phi′ 42 degrees, 22.5 kN/m3 unit weight.

Quantify fs_oms, fs_bishop, and fs_governing: the two methods and whichever governs, the lower. Neglect tension cracks and seismic loading.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `fs_oms` | 1.63962 | - | ±2 % |
| `fs_bishop` | 1.68491 | - | ±2 % |
| `fs_governing` | 1.63962 | - | ±2 % |

---

### SL-508-93b2996fee83

- Template: `SL-508`; family: `slope_v03.governing_distractor_layer`; dataset version 0.3.4
- Source: tier `v0.3 (tier not recorded)`; anchor `published_example`

**Problem**

Boring logs show a deeper stratum at 43 kPa, 39 degrees, 21.8 kN/m3, well below the sliding mass. 5 slices, 2.25 m wide apiece, make up the sliding mass, each base tested at c′ = 20 kPa and phi′ = 27 degrees: Slice 1: W = 241.312 kN/m, α = 37°, l = 2.81731 m, u = 10.725 kPa; Slice 2: W = 205.664 kN/m, α = 30.5°, l = 2.61133 m, u = 9.14062 kPa; Slice 3: W = 170.016 kN/m, α = 24°, l = 2.46293 m, u = 7.55625 kPa; Slice 4: W = 134.367 kN/m, α = 17.5°, l = 2.35919 m, u = 5.97188 kPa; Slice 5: W = 98.7188 kN/m, α = 11°, l = 2.29211 m, u = 4.3875 kPa.

Find three factors of safety: fs_oms (Ordinary Method of Slices), fs_bishop (Bishop Simplified), and fs_governing, the smaller. Neglect tension cracks and seismic loading.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `fs_oms` | 1.54447 | - | ±2 % |
| `fs_bishop` | 1.58351 | - | ±2 % |
| `fs_governing` | 1.54447 | - | ±2 % |

---

### SL-508-bfc345453266

- Template: `SL-508`; family: `slope_v03.governing_distractor_layer`; dataset version 0.3.4
- Source: tier `v0.3 (tier not recorded)`; anchor `published_example`

**Problem**

The failure mass is divided into 5 slices, crest to toe, each 2.5 m wide, carrying an effective cohesion of 9 kPa and a friction angle of 25 degrees along its base: Slice 1: W = 231.25 kN/m, α = 32°, l = 2.94795 m, u = 4.625 kPa; Slice 2: W = 187.891 kN/m, α = 26.5°, l = 2.7935 m, u = 3.75781 kPa; Slice 3: W = 144.531 kN/m, α = 21°, l = 2.67786 m, u = 2.89062 kPa; Slice 4: W = 101.172 kN/m, α = 15.5°, l = 2.59436 m, u = 2.02344 kPa; Slice 5: W = 57.8125 kN/m, α = 10°, l = 2.53857 m, u = 1.15625 kPa.

Below the failure surface, a stiffer stratum carries c′ = 26 kPa, phi′ = 34 degrees, and a unit weight of 20.2 kN/m3.

Evaluate fs_oms and fs_bishop — the two methods' factors of safety — with fs_governing marking whichever is lower. Neglect tension cracks and seismic loading.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `fs_oms` | 1.38214 | - | ±2 % |
| `fs_bishop` | 1.40848 | - | ±2 % |
| `fs_governing` | 1.38214 | - | ±2 % |

---

### T4P-SL-01-0bd2d99bb14d

- Template: `T4P-SL-01`; family: `v04_public.slope_stability.firm_layer_seepage`; dataset version 0.4.0
- Source: tier `template_v04`; anchor `dual_implementation`

**Problem**

The firm stratum is dense sand with φ′ = 37° and γ = 18.4 kN/m³. Over a long reach the ground slopes at 19.5°, and a firm bed parallel to the slope lies 7 m below it.
Case one has the cover dry. In case two it is saturated to grade, water flowing down the hill. For the medium stiff clay take γ = 18.6 kN/m³ (dry case) or γ_sat = 18.7 kN/m³ (saturated), with c′ = 11 kPa and φ′ = 33°.

Neglect tension cracks and seismic loading. Apply infinite-slope analysis along the top of the firm stratum. For the wet season assume seepage parallel to the slope and γ_w = 9.81 kN/m³; depths and water heights measured vertically. Give FS_dry and FS_seepage, the factors of safety for the two conditions.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `FS_dry` | 2.10237 | - | ±2 % |
| `FS_seepage` | 1.13889 | - | ±2 % |

---

### T4P-SL-01-3be3aade9c8f

- Template: `T4P-SL-01`; family: `v04_public.slope_stability.firm_layer_seepage`; dataset version 0.4.0
- Source: tier `template_v04`; anchor `dual_implementation`

**Problem**

Beneath the clay lies dense sand: friction angle 37°, unit weight 17.7 kN/m³. A hillside of great length falls at 20.5° to the horizontal; 3.5 m down, a firm stratum runs parallel to its surface.
The design looks at the cover dry and again with water standing at the surface. Strength of the medium stiff clay layer in effective stress: 11 kPa and 33°. Its γ is 19.3 kN/m³, rising to 19.6 kN/m³ once saturated.

Neglect tension cracks and seismic loading. Treat it by infinite-slope analysis, the slip plane at the firm stratum; wet case: seepage parallel to the slope, γ_w = 9.81 kN/m³; depths and water heights measured vertically. Give the factor of safety dry (FS_dry) and with the water at the surface (FS_seepage).

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `FS_dry` | 2.23335 | - | ±2 % |
| `FS_seepage` | 1.3564 | - | ±2 % |

---

### T4P-SL-01-410797209bd4

- Template: `T4P-SL-01`; family: `v04_public.slope_stability.firm_layer_seepage`; dataset version 0.4.0
- Source: tier `template_v04`; anchor `dual_implementation`

**Problem**

Over a long reach the ground slopes at 17.5°, and a firm bed parallel to the slope lies 3 m below it. Drained tests on the medium stiff clay give c′ 7 kPa, φ′ 31°; unit weight 17.4 kN/m³ above any water table, 17.5 kN/m³ below. Groundwater ranges from absent within the clay to flush with the slope surface. Logs describe the firm bed as dense sand (38°, 18.9 kN/m³).

Treat it by infinite-slope analysis, the slip plane at the firm stratum; wet case: seepage parallel to the slope, γ_w = 9.81 kN/m³; depths and water heights measured vertically. Report two factors of safety, FS_dry for the drained cover and FS_seepage for the saturated one. Neglect tension cracks and seismic loading.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `FS_dry` | 2.37328 | - | ±2 % |
| `FS_seepage` | 1.30233 | - | ±2 % |

---

### T4P-SL-01-412c88736fb8

- Template: `T4P-SL-01`; family: `v04_public.slope_stability.firm_layer_seepage`; dataset version 0.4.0
- Source: tier `template_v04`; anchor `dual_implementation`

**Problem**

The firm layer, a dense sand, tested at φ′ = 40°; γ = 19.3 kN/m³. A hillside of great length falls at 15° to the horizontal; 5.5 m down, a firm stratum runs parallel to its surface.
Two conditions are checked: a dry season with no water above the firm stratum, and a wet season when the water table reaches the ground surface. Strength of the stiff clay layer in effective stress: 15.5 kPa and 24°. Its γ is 18.4 kN/m³, rising to 18.5 kN/m³ once saturated.

Neglect tension cracks and seismic loading. Slip is taken along the firm stratum in an infinite-slope analysis; when wet, seepage parallel to the slope (γ_w = 9.81 kN/m³; depths and water heights measured vertically). Give two factors of safety, FS_dry for the drained cover and FS_seepage for the saturated one.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `FS_dry` | 2.27426 | - | ±2 % |
| `FS_seepage` | 1.38985 | - | ±2 % |

---

### T4P-SL-01-44f58bb014a3

- Template: `T4P-SL-01`; family: `v04_public.slope_stability.firm_layer_seepage`; dataset version 0.4.0
- Source: tier `template_v04`; anchor `dual_implementation`

**Problem**

Wanted: FS_dry, then FS_seepage once water reaches grade.

Laboratory values for the overlying stiff clay: φ′ = 31°, c′ = 18 kPa, moist 18.4 kN/m³, saturated 18.5 kN/m³. Mapping shows a long natural slope inclined at 19.5°, with firm ground 7.5 m beneath it and parallel to it. Case one has the cover dry. In case two it is saturated to grade, water flowing down the hill. Its base material, dense sand, has 40° of friction and γ 21.9 kN/m³.

Slip is taken along the firm stratum in an infinite-slope analysis; when wet, seepage parallel to the slope (γ_w = 9.81 kN/m³; depths and water heights measured vertically). Neglect tension cracks and seismic loading.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `FS_dry` | 2.1113 | - | ±2 % |
| `FS_seepage` | 1.20931 | - | ±2 % |

---

### T4P-SL-01-67066f2c504b

- Template: `T4P-SL-01`; family: `v04_public.slope_stability.firm_layer_seepage`; dataset version 0.4.0
- Source: tier `template_v04`; anchor `dual_implementation`

**Problem**

Wanted: FS_dry and FS_seepage, the factors of safety for the two conditions.

Drained tests on the stiff clay give c′ 18 kPa, φ′ 30°; unit weight 19.2 kN/m³ above any water table, 19.9 kN/m³ below. A hillside of great length falls at 20° to the horizontal; 7.5 m down, a firm stratum runs parallel to its surface. Case one has the cover dry. In case two it is saturated to grade, water flowing down the hill. Its base material, sandy gravel, has 39° of friction and γ 17.6 kN/m³.

Slip is taken along the firm stratum in an infinite-slope analysis; when wet, seepage parallel to the slope (γ_w = 9.81 kN/m³; depths and water heights measured vertically). Neglect tension cracks and seismic loading.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `FS_dry` | 1.97519 | - | ±2 % |
| `FS_seepage` | 1.17954 | - | ±2 % |

---

### T4P-SL-01-a5f1bdf0b586

- Template: `T4P-SL-01`; family: `v04_public.slope_stability.firm_layer_seepage`; dataset version 0.4.0
- Source: tier `template_v04`; anchor `dual_implementation`

**Problem**

Slip is taken along the firm stratum in an infinite-slope analysis; when wet, seepage parallel to the slope (γ_w = 9.81 kN/m³; depths and water heights measured vertically). Neglect tension cracks and seismic loading.

The valley side is uniform for hundreds of metres at β = 25°; borings meet a firm stratum at 4 m depth, measured vertically, lying parallel to grade. In summer the slope drains fully; after prolonged rain the water table rises to the surface itself. The cover is stiff clay with c′ = 22 kPa and φ′ = 33°; it weighs 19 kN/m³ when drained and 19.1 kN/m³ saturated. For the record, the sandy gravel below has φ′ 42° and weighs 19.3 kN/m³.

Compute FS_dry, then FS_seepage once water reaches grade.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `FS_dry` | 2.14842 | - | ±2 % |
| `FS_seepage` | 1.42918 | - | ±2 % |

---

### T4P-SL-01-a7c3d04ecd35

- Template: `T4P-SL-01`; family: `v04_public.slope_stability.firm_layer_seepage`; dataset version 0.4.0
- Source: tier `template_v04`; anchor `dual_implementation`

**Problem**

Use an infinite-slope analysis with slip on top of the firm stratum; in the wet case take seepage parallel to the slope, with γ_w = 9.81 kN/m³; depths and water heights measured vertically. Neglect tension cracks and seismic loading.

Mapping shows a long natural slope inclined at 15°, with firm ground 8 m beneath it and parallel to it. Two conditions are checked: a dry season with no water above the firm stratum, and a wet season when the water table reaches the ground surface. Clay (medium stiff): effective cohesion 10 kPa, effective friction angle 32°, γ = 19.1 kN/m³, γ_sat = 19.2 kN/m³. The firm stratum is sandy gravel with φ′ = 46° and γ = 20.9 kN/m³.

Compute the factor of safety dry (FS_dry) and with the water at the surface (FS_seepage).

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `FS_dry` | 2.59382 | - | ±2 % |
| `FS_seepage` | 1.40093 | - | ±2 % |

---

### T4P-SL-01-ff10929a3633

- Template: `T4P-SL-01`; family: `v04_public.slope_stability.firm_layer_seepage`; dataset version 0.4.0
- Source: tier `template_v04`; anchor `dual_implementation`

**Problem**

The firm stratum is sandy gravel with φ′ = 42° and γ = 18.8 kN/m³. Mapping shows a long natural slope inclined at 22.5°, with firm ground 4 m beneath it and parallel to it.
Piezometers read nothing in the dry months but show water up to ground level in winter. Laboratory values for the overlying medium stiff clay: φ′ = 31°, c′ = 10.5 kPa, moist 17.5 kN/m³, saturated 17.6 kN/m³.

Neglect tension cracks and seismic loading. Use an infinite-slope analysis with slip on top of the firm stratum; in the wet case take seepage parallel to the slope, with γ_w = 9.81 kN/m³; depths and water heights measured vertically. Give FS_dry, then FS_seepage once water reaches grade.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `FS_dry` | 1.87487 | - | ±2 % |
| `FS_seepage` | 1.06391 | - | ±2 % |

---

### T4P-SL-02-207a9313c025

- Template: `T4P-SL-02`; family: `v04_public.slope_stability.oms_slice_table`; dataset version 0.4.0
- Source: tier `template_v04`; anchor `dual_implementation`

**Problem**

For this 11.9 m, 38° slope the designer has tabulated six slices of a toe circle, with horizontal positions in feet and vertical ones in metres:
S1 | x 0 to 10.8 ft | surface 0, 2.57 m | arc 0, -0.65 m
S2 | x 10.8 to 21.5 ft | surface 2.57, 5.12 m | arc -0.65, -0.58 m
S3 | x 21.5 to 32.2 ft | surface 5.12, 7.67 m | arc -0.58, 0.21 m
S4 | x 32.2 to 43 ft | surface 7.67, 10.24 m | arc 0.21, 1.87 m
S5 | x 43 to 53.8 ft | surface 10.24, 11.9 m | arc 1.87, 4.85 m
S6 | x 53.8 to 64.5 ft | surface 11.9, 11.9 m | arc 4.85, 11.9 m
Its medium stiff clay has effective cohesion 7 kPa, friction angle 30°, unit weight 17.4 kN/m³. Borings found no water above the toe level. k = 3.4e-11 m/s was measured on the clay.

Apply the ordinary method of slices, taking each slice's weight from the trapezoid between its ground and slip-surface elevations and each base as the straight chord between its two slip-surface points; 1 ft = 0.3048 m. Report three values: sum_resisting = Σ[c′l + W cos α tan φ′], sum_driving = Σ W sin α (kN/m each) and FS_OMS. Neglect tension cracks and seismic loading.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `sum_resisting` | 1060.14 | kN/m | ±2 % |
| `sum_driving` | 757.53 | kN/m | ±2 % |
| `FS_OMS` | 1.39947 | - | ±2 % |

---

### T4P-SL-02-4b0d839950a6

- Template: `T4P-SL-02`; family: `v04_public.slope_stability.oms_slice_table`; dataset version 0.4.0
- Source: tier `template_v04`; anchor `dual_implementation`

**Problem**

Six vertical slices span the trial slip mass of the 30° slope rising 10.1 m. Positions (ft, from the toe) and levels (m, above the toe) at each slice boundary:
1) from 0 ft to 11.7 ft, top at 0 m and 2.06 m, base at 0 m and 0.65 m
2) from 11.7 ft to 23.4 ft, top at 2.06 m and 4.12 m, base at 0.65 m and 1.65 m
3) from 23.4 ft to 35.1 ft, top at 4.12 m and 6.18 m, base at 1.65 m and 3.04 m
4) from 35.1 ft to 46.8 ft, top at 6.18 m and 8.24 m, base at 3.04 m and 4.85 m
5) from 46.8 ft to 58.5 ft, top at 8.24 m and 10.1 m, base at 4.85 m and 7.17 m
6) from 58.5 ft to 70.2 ft, top at 10.1 m and 10.1 m, base at 7.17 m and 10.1 m
Material: stiff clay, γ 19.3 kN/m³, c′ 19.5 kPa, φ′ 30°. Borings found no water above the toe level. Its hydraulic conductivity is reported as 3.1e-11 m/s.

Work by the ordinary method of slices with each slice's weight from the trapezoid between its ground and slip-surface elevations, and each base as the straight chord between its two slip-surface points (1 ft = 0.3048 m). Report sum_resisting (kN/m) = Σ(c′l + W cos α tan φ′), sum_driving (kN/m) = Σ W sin α, and their ratio FS_OMS. Neglect tension cracks and seismic loading.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `sum_resisting` | 940.061 | kN/m | ±2 % |
| `sum_driving` | 399.184 | kN/m | ±2 % |
| `FS_OMS` | 2.35496 | - | ±2 % |

---

### T4P-SL-02-60e17da1d41b

- Template: `T4P-SL-02`; family: `v04_public.slope_stability.oms_slice_table`; dataset version 0.4.0
- Source: tier `template_v04`; anchor `dual_implementation`

**Problem**

Work by the ordinary method of slices with each slice's weight from the trapezoid between its ground and slip-surface elevations, and each base as the straight chord between its two slip-surface points (1 ft = 0.3048 m). Neglect tension cracks and seismic loading.

One trial circle, entering at the toe of the 34° face, 11.8 m high, gives the six slices below. Boundaries are chainages in ft; ground and slip levels in m:
slice 1: 0-11.7 ft; ground 0 / 2.41 m; slip surface 0 / 0.01 m
slice 2: 11.7-23.5 ft; ground 2.41 / 4.83 m; slip surface 0.01 / 0.61 m
slice 3: 23.5-35.2 ft; ground 4.83 / 7.24 m; slip surface 0.61 / 1.84 m
slice 4: 35.2-46.9 ft; ground 7.24 / 9.64 m; slip surface 1.84 / 3.82 m
slice 5: 46.9-58.7 ft; ground 9.64 / 11.8 m; slip surface 3.82 / 6.87 m
slice 6: 58.7-70.4 ft; ground 11.8 / 11.8 m; slip surface 6.87 / 11.8 m
Borings found no water above the toe level. The slope is stiff clay: c′ = 19.5 kPa, φ′ = 28°, γ = 19.8 kN/m³. The report also lists k of 7.2e-11 m/s.

Compute the resisting sum Σ[c′l + W cos α tan φ′] (sum_resisting), the driving sum Σ W sin α (sum_driving), in kN/m, and FS_OMS.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `sum_resisting` | 1237.35 | kN/m | ±2 % |
| `sum_driving` | 730.641 | kN/m | ±2 % |
| `FS_OMS` | 1.69352 | - | ±2 % |

---

### T4P-SL-02-6d7d0c0fba8d

- Template: `T4P-SL-02`; family: `v04_public.slope_stability.oms_slice_table`; dataset version 0.4.0
- Source: tier `template_v04`; anchor `dual_implementation`

**Problem**

Apply the ordinary method of slices, taking each slice's weight from the trapezoid between its ground and slip-surface elevations and each base as the straight chord between its two slip-surface points; 1 ft = 0.3048 m. Neglect tension cracks and seismic loading.

Slice table for the trial toe circle of an embankment side 7.4 m tall at 38° (left and right boundary of each slice, feet from the toe; heights in m above the toe):
slice 1: 0-7.4 ft; ground 0 / 1.76 m; slip surface 0 / -0.65 m
slice 2: 7.4-14.7 ft; ground 1.76 / 3.5 m; slip surface -0.65 / -0.75 m
slice 3: 14.7-22.1 ft; ground 3.5 / 5.26 m; slip surface -0.75 / -0.32 m
slice 4: 22.1-29.4 ft; ground 5.26 / 7 m; slip surface -0.32 / 0.71 m
slice 5: 29.4-36.8 ft; ground 7 / 7.4 m; slip surface 0.71 / 2.64 m
slice 6: 36.8-44.1 ft; ground 7.4 / 7.4 m; slip surface 2.64 / 7.4 m
No pore pressure acts on the slip surface; groundwater is deep. Material: stiff clay, γ 19.4 kN/m³, c′ 20.5 kPa, φ′ 30°. The report also lists k of 5.1e-11 m/s.

Compute the resisting sum Σ[c′l + W cos α tan φ′] (sum_resisting), the driving sum Σ W sin α (sum_driving), in kN/m, and FS_OMS.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `sum_resisting` | 859.21 | kN/m | ±2 % |
| `sum_driving` | 377.09 | kN/m | ±2 % |
| `FS_OMS` | 2.27853 | - | ±2 % |

---

### T4P-SL-02-90a8fa0dce5e

- Template: `T4P-SL-02`; family: `v04_public.slope_stability.oms_slice_table`; dataset version 0.4.0
- Source: tier `template_v04`; anchor `dual_implementation`

**Problem**

Apply the ordinary method of slices, taking each slice's weight from the trapezoid between its ground and slip-surface elevations and each base as the straight chord between its two slip-surface points; 1 ft = 0.3048 m. Neglect tension cracks and seismic loading.

One trial circle, entering at the toe of the 32° face, 8.1 m high, gives the six slices below. Boundaries are chainages in ft; ground and slip levels in m:
slice 1: 0-9.9 ft; ground 0 / 1.89 m; slip surface 0 / 0.03 m
slice 2: 9.9-19.8 ft; ground 1.89 / 3.77 m; slip surface 0.03 / 0.49 m
slice 3: 19.8-29.6 ft; ground 3.77 / 5.64 m; slip surface 0.49 / 1.41 m
slice 4: 29.6-39.5 ft; ground 5.64 / 7.52 m; slip surface 1.41 / 2.86 m
slice 5: 39.5-49.4 ft; ground 7.52 / 8.1 m; slip surface 2.86 / 4.99 m
slice 6: 49.4-59.3 ft; ground 8.1 / 8.1 m; slip surface 4.99 / 8.1 m
No pore pressure acts on the slip surface; groundwater is deep. Its stiff clay has effective cohesion 17.5 kPa, friction angle 29°, unit weight 18.9 kN/m³. Its hydraulic conductivity is reported as 7.8e-11 m/s.

Compute the resisting sum Σ[c′l + W cos α tan φ′] (sum_resisting), the driving sum Σ W sin α (sum_driving), in kN/m, and FS_OMS.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `sum_resisting` | 843.22 | kN/m | ±2 % |
| `sum_driving` | 386.232 | kN/m | ±2 % |
| `FS_OMS` | 2.18319 | - | ±2 % |

---

### T4P-SL-02-9e5131b639db

- Template: `T4P-SL-02`; family: `v04_public.slope_stability.oms_slice_table`; dataset version 0.4.0
- Source: tier `template_v04`; anchor `dual_implementation`

**Problem**

Wanted: three values: sum_resisting = Σ[c′l + W cos α tan φ′], sum_driving = Σ W sin α (kN/m each) and FS_OMS.

Drained parameters of the stiff clay are 22 kPa and 34°; it weighs 19.7 kN/m³. Slice table for the trial toe circle of an embankment side 7.4 m tall at 38° (left and right boundary of each slice, feet from the toe; heights in m above the toe):
slice 1: 0-8 ft; ground 0 / 1.91 m; slip surface 0 / 0.42 m
slice 2: 8-16 ft; ground 1.91 / 3.81 m; slip surface 0.42 / 1.11 m
slice 3: 16-23.9 ft; ground 3.81 / 5.69 m; slip surface 1.11 / 2.08 m
slice 4: 23.9-31.9 ft; ground 5.69 / 7.4 m; slip surface 2.08 / 3.4 m
slice 5: 31.9-39.9 ft; ground 7.4 / 7.4 m; slip surface 3.4 / 5.14 m
slice 6: 39.9-47.9 ft; ground 7.4 / 7.4 m; slip surface 5.14 / 7.4 m
No pore pressure acts on the slip surface; groundwater is deep. The report also lists k of 2.6e-11 m/s.

Apply the ordinary method of slices, taking each slice's weight from the trapezoid between its ground and slip-surface elevations and each base as the straight chord between its two slip-surface points; 1 ft = 0.3048 m. Neglect tension cracks and seismic loading.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `sum_resisting` | 767.907 | kN/m | ±2 % |
| `sum_driving` | 300.645 | kN/m | ±2 % |
| `FS_OMS` | 2.5542 | - | ±2 % |

---

### T4P-SL-02-b1338ff612be

- Template: `T4P-SL-02`; family: `v04_public.slope_stability.oms_slice_table`; dataset version 0.4.0
- Source: tier `template_v04`; anchor `dual_implementation`

**Problem**

The 8 m high slope, face at 25°, is checked on one trial circle through its toe. The sliding mass has been divided into six slices; chainages are in feet from the toe, elevations in metres above the toe:
slice 1: 0-12.5 ft; ground 0 / 1.78 m; slip surface 0 / 0.02 m
slice 2: 12.5-25.1 ft; ground 1.78 / 3.57 m; slip surface 0.02 / 0.51 m
slice 3: 25.1-37.6 ft; ground 3.57 / 5.34 m; slip surface 0.51 / 1.48 m
slice 4: 37.6-50.1 ft; ground 5.34 / 7.12 m; slip surface 1.48 / 2.97 m
slice 5: 50.1-62.7 ft; ground 7.12 / 8 m; slip surface 2.97 / 5.1 m
slice 6: 62.7-75.2 ft; ground 8 / 8 m; slip surface 5.1 / 8 m
Use γ = 19.3 kN/m³ with c′ = 18.5 kPa and φ′ = 30° for the stiff clay. Groundwater stays well beneath the circle. k = 1.1e-10 m/s was measured on the clay.

In the ordinary method of slices, take each slice's weight from the trapezoid between its ground and slip-surface elevations; take each base as the straight chord between its two slip-surface points. Convert with 1 ft = 0.3048 m. Report the resisting sum Σ[c′l + W cos α tan φ′] (sum_resisting), the driving sum Σ W sin α (sum_driving), in kN/m, and FS_OMS. Neglect tension cracks and seismic loading.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `sum_resisting` | 1081.62 | kN/m | ±2 % |
| `sum_driving` | 384.283 | kN/m | ±2 % |
| `FS_OMS` | 2.81464 | - | ±2 % |

---

### T4P-SL-02-f0bfe1d1dbf2

- Template: `T4P-SL-02`; family: `v04_public.slope_stability.oms_slice_table`; dataset version 0.4.0
- Source: tier `template_v04`; anchor `dual_implementation`

**Problem**

Wanted: three values: sum_resisting = Σ[c′l + W cos α tan φ′], sum_driving = Σ W sin α (kN/m each) and FS_OMS.

Tests on the medium stiff clay: φ′ 34°, c′ 9.5 kPa; bulk unit weight 18.4 kN/m³. The old survey of this 32° slope (height 6.5 m) measures horizontal distance in feet from the toe and levels in metres. A toe circle cuts the mass into six slices:
slice 1: 0-7.9 ft; ground 0 / 1.5 m; slip surface 0 / 0.4 m
slice 2: 7.9-15.7 ft; ground 1.5 / 2.99 m; slip surface 0.4 / 1.03 m
slice 3: 15.7-23.6 ft; ground 2.99 / 4.49 m; slip surface 1.03 / 1.92 m
slice 4: 23.6-31.5 ft; ground 4.49 / 6 m; slip surface 1.92 / 3.1 m
slice 5: 31.5-39.3 ft; ground 6 / 6.5 m; slip surface 3.1 / 4.59 m
slice 6: 39.3-47.2 ft; ground 6.5 / 6.5 m; slip surface 4.59 / 6.5 m
The water table lies far below the slip surface. Permeability tests gave 1.6e-11 m/s.

Work by the ordinary method of slices with each slice's weight from the trapezoid between its ground and slip-surface elevations, and each base as the straight chord between its two slip-surface points (1 ft = 0.3048 m). Neglect tension cracks and seismic loading.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `sum_resisting` | 431.496 | kN/m | ±2 % |
| `sum_driving` | 191.417 | kN/m | ±2 % |
| `FS_OMS` | 2.25422 | - | ±2 % |

---

### T4P-SL-02-fd6ddaace1f6

- Template: `T4P-SL-02`; family: `v04_public.slope_stability.oms_slice_table`; dataset version 0.4.0
- Source: tier `template_v04`; anchor `dual_implementation`

**Problem**

One trial circle, entering at the toe of the 30° face, 10.5 m high, gives the six slices below. Boundaries are chainages in ft; ground and slip levels in m:
slice 1: 0-12.2 ft; ground 0 / 2.15 m; slip surface 0 / -0.77 m
slice 2: 12.2-24.3 ft; ground 2.15 / 4.28 m; slip surface -0.77 / -0.76 m
slice 3: 24.3-36.5 ft; ground 4.28 / 6.42 m; slip surface -0.76 / 0.04 m
slice 4: 36.5-48.6 ft; ground 6.42 / 8.55 m; slip surface 0.04 / 1.74 m
slice 5: 48.6-60.8 ft; ground 8.55 / 10.5 m; slip surface 1.74 / 4.74 m
slice 6: 60.8-72.9 ft; ground 10.5 / 10.5 m; slip surface 4.74 / 10.5 m
Drained parameters of the medium stiff clay are 11 kPa and 34°; it weighs 18.6 kN/m³. Borings found no water above the toe level. Its hydraulic conductivity is reported as 2.2e-11 m/s.

Use the ordinary method of slices: each slice's weight from the trapezoid between its ground and slip-surface elevations, each base as the straight chord between its two slip-surface points; 0.3048 m per ft. Report sum_resisting = Σ[c′l + W cos α tan φ′] and sum_driving = Σ W sin α, both in kN/m, and FS_OMS. Neglect tension cracks and seismic loading.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `sum_resisting` | 1385.11 | kN/m | ±2 % |
| `sum_driving` | 692.042 | kN/m | ±2 % |
| `FS_OMS` | 2.00149 | - | ±2 % |

---

### T4P-SL-03-1cd3fc97c55d

- Template: `T4P-SL-03`; family: `v04_public.slope_stability.toe_circle_clay`; dataset version 0.4.0
- Source: tier `template_v04`; anchor `dual_implementation`

**Problem**

Wanted: for this one circle: A_xc (m³), arc_angle (radians) and FS.

Soil: medium stiff clay, s_u 43 kPa, γ 17.5 kN/m³, the same from crest to toe, over a much stronger base. Geometry: H = 6.7 m, β = 42°. Circle: radius 13.1 m, through the toe, with the toe directly beneath the centre. Stability is wanted immediately after the cut is opened, with no water in it. A drained φ′ of 30° is also on file.

Use the φ = 0 circle method; A_xc is the first moment of the sliding area about the vertical through the circle centre, and arc_angle the angle the arc subtends at the centre from the toe to where it meets the crest. Neglect tension cracks and seismic loading.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `A_xc` | 182.072 | m3 | ±2 % |
| `arc_angle` | 1.06037 | rad | ±2 % |
| `FS` | 2.45576 | - | ±2 % |

---

### T4P-SL-03-7531022812e5

- Template: `T4P-SL-03`; family: `v04_public.slope_stability.toe_circle_clay`; dataset version 0.4.0
- Source: tier `template_v04`; anchor `dual_implementation`

**Problem**

The cut is in homogeneous medium stiff clay, s_u = 47 kPa and γ = 17.8 kN/m³, much stronger below the toe level. Digging to 7.3 m takes a few weeks, too quickly for the clay to drain.

Cut face: height 7.3 m, inclination 47°, level ground above and below. Trial circle: through the toe, R = 10.3 m, centre on the vertical through the toe, 10.3 m up. Long-term strength tests report φ′ 34°. Analyse with the φ = 0 circle method. Here A_xc means the first moment of the sliding area about the vertical through the circle centre, while arc_angle is measured at the centre between the radii to the toe and to the arc's upper end.

Find A_xc (m³) and arc_angle (rad), then FS for this circle. Neglect tension cracks and seismic loading.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `A_xc` | 153.227 | m3 | ±2 % |
| `arc_angle` | 1.27525 | rad | ±2 % |
| `FS` | 2.33138 | - | ±2 % |

---

### T4P-SL-03-759d34990c27

- Template: `T4P-SL-03`; family: `v04_public.slope_stability.toe_circle_clay`; dataset version 0.4.0
- Source: tier `template_v04`; anchor `dual_implementation`

**Problem**

Unconsolidated-undrained tests on the medium stiff clay give s_u = 36 kPa; its bulk unit weight is 17.4 kN/m³. The ground below the toe is far stronger. No seepage reaches the face; only the undrained case is wanted.

Geometry: H = 7.2 m, β = 48°. Circle: radius 10.7 m, through the toe, with the toe directly beneath the centre. A drained φ′ of 27° is also on file. Work by the φ = 0 circle method. Report A_xc as the first moment of the sliding area about the vertical through the circle centre; arc_angle is the central angle of the arc between the toe and the crest level.

Find three results: A_xc (m³), arc_angle (rad), FS. Neglect tension cracks and seismic loading.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `A_xc` | 164.702 | m3 | ±2 % |
| `arc_angle` | 1.23756 | rad | ±2 % |
| `FS` | 1.77987 | - | ±2 % |

---

### T4P-SL-03-ba9517c9d377

- Template: `T4P-SL-03`; family: `v04_public.slope_stability.toe_circle_clay`; dataset version 0.4.0
- Source: tier `template_v04`; anchor `dual_implementation`

**Problem**

Its effective friction angle is 25°. An excavation 9.2 m deep is made with a face at 48°. The trial slip circle passes through the toe; its radius is 13.6 m and its centre is 13.6 m vertically above the toe.
No seepage reaches the face; only the undrained case is wanted. Vane tests in the stiff clay give an average s_u of 62 kPa with γ of 18.8 kN/m³; below the toe the ground stiffens markedly.

Neglect tension cracks and seismic loading. By the φ = 0 circle method: A_xc = first moment of the sliding area about the vertical through the circle centre; arc_angle = angle at the centre from toe to crest-level end. Give three results: A_xc (m³), arc_angle (rad), FS.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `A_xc` | 340.553 | m3 | ±2 % |
| `arc_angle` | 1.24134 | rad | ±2 % |
| `FS` | 2.2234 | - | ±2 % |

---

### T4P-SL-03-d009d7840d5b

- Template: `T4P-SL-03`; family: `v04_public.slope_stability.toe_circle_clay`; dataset version 0.4.0
- Source: tier `template_v04`; anchor `dual_implementation`

**Problem**

Engineers propose 37° side slopes for a trench 11.5 m deep and test it on an arc of radius 25.4 m hinged 25.4 m above the toe, plumb over it. Soil: stiff clay, s_u 79 kPa, γ 19.1 kN/m³, the same from crest to toe, over a much stronger base. Consider the cut at the end of construction, groundwater well below the toe. The site report adds φ′ = 28° from consolidated-drained tests.

Apply the φ = 0 circle method, with A_xc the first moment of the sliding area about the vertical through the circle centre and arc_angle the angle at the centre spanned by the arc up to the crest. Report FS together with its two ingredients, A_xc in m³ and arc_angle in rad. Neglect tension cracks and seismic loading.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `A_xc` | 979.707 | m3 | ±2 % |
| `arc_angle` | 0.991728 | rad | ±2 % |
| `FS` | 2.70121 | - | ±2 % |

---

### T4P-SL-03-e1cbd35fcaa5

- Template: `T4P-SL-03`; family: `v04_public.slope_stability.toe_circle_clay`; dataset version 0.4.0
- Source: tier `template_v04`; anchor `dual_implementation`

**Problem**

Drained triaxial tests on the clay gave φ′ = 28°. Engineers propose 48° side slopes for a trench 9.4 m deep and test it on an arc of radius 12.5 m hinged 12.5 m above the toe, plumb over it.
Digging to 9.4 m takes a few weeks, too quickly for the clay to drain. Uniform stiff clay throughout the cut: undrained strength 77 kPa, unit weight 19.3 kN/m³; a strong stratum starts at toe level.

Neglect tension cracks and seismic loading. By the φ = 0 circle method: A_xc = first moment of the sliding area about the vertical through the circle centre; arc_angle = angle at the centre from toe to crest-level end. Give FS together with its two ingredients, A_xc in m³ and arc_angle in rad.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `A_xc` | 301.59 | m3 | ±2 % |
| `arc_angle` | 1.32018 | rad | ±2 % |
| `FS` | 2.72879 | - | ±2 % |

---

### T4P-SL-03-ee57a08a2782

- Template: `T4P-SL-03`; family: `v04_public.slope_stability.toe_circle_clay`; dataset version 0.4.0
- Source: tier `template_v04`; anchor `dual_implementation`

**Problem**

Engineers propose 42° side slopes for a trench 8.2 m deep and test it on an arc of radius 13 m hinged 13 m above the toe, plumb over it. For the stiff clay above toe level use s_u = 67 kPa, γ = 18.6 kN/m³. Digging to 8.2 m takes a few weeks, too quickly for the clay to drain. Drained triaxial tests on the clay gave φ′ = 25°.

By the φ = 0 circle method: A_xc = first moment of the sliding area about the vertical through the circle centre; arc_angle = angle at the centre from toe to crest-level end. Report the moment term A_xc in m³, the arc_angle in radians, and FS. Neglect tension cracks and seismic loading.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `A_xc` | 231.817 | m3 | ±2 % |
| `arc_angle` | 1.19262 | rad | ±2 % |
| `FS` | 3.13187 | - | ±2 % |

---

### T4P-SL-03-eeb16861e0d7

- Template: `T4P-SL-03`; family: `v04_public.slope_stability.toe_circle_clay`; dataset version 0.4.0
- Source: tier `template_v04`; anchor `dual_implementation`

**Problem**

For long-term work the clay's φ′ would be 33°. Engineers propose 48° side slopes for a trench 11.4 m deep and test it on an arc of radius 17.2 m hinged 17.2 m above the toe, plumb over it.
Short-term conditions govern; the 11.4 m face stands dry. Uniform medium stiff clay throughout the cut: undrained strength 45 kPa, unit weight 18.9 kN/m³; a strong stratum starts at toe level.

Neglect tension cracks and seismic loading. By the φ = 0 circle method: A_xc = first moment of the sliding area about the vertical through the circle centre; arc_angle = angle at the centre from toe to crest-level end. Give FS together with its two ingredients, A_xc in m³ and arc_angle in rad.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `A_xc` | 670.544 | m3 | ±2 % |
| `arc_angle` | 1.22685 | rad | ±2 % |
| `FS` | 1.28875 | - | ±2 % |

---

### T4P-SL-03-f361d2f7e352

- Template: `T4P-SL-03`; family: `v04_public.slope_stability.toe_circle_clay`; dataset version 0.4.0
- Source: tier `template_v04`; anchor `dual_implementation`

**Problem**

Engineers propose 34° side slopes for a trench 9.9 m deep and test it on an arc of radius 20.9 m hinged 20.9 m above the toe, plumb over it. Vane tests in the medium stiff clay give an average s_u of 47 kPa with γ of 17.9 kN/m³; below the toe the ground stiffens markedly. Consider the cut at the end of construction, groundwater well below the toe. The site report adds φ′ = 31° from consolidated-drained tests.

Apply the φ = 0 circle method, with A_xc the first moment of the sliding area about the vertical through the circle centre and arc_angle the angle at the centre spanned by the arc up to the crest. Report FS together with its two ingredients, A_xc in m³ and arc_angle in rad. Neglect tension cracks and seismic loading.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `A_xc` | 507.037 | m3 | ±2 % |
| `arc_angle` | 1.01653 | rad | ±2 % |
| `FS` | 2.29943 | - | ±2 % |

---

### T4P-SL-04-5b82a6cb2ce0

- Template: `T4P-SL-04`; family: `v04_public.slope_stability.critical_water_level`; dataset version 0.4.0
- Source: tier `template_v04`; anchor `dual_implementation`

**Problem**

Wanted: the safety factor FS_current now and the water-level ratio m_critical for limiting equilibrium.

Take 18.2 kN/m³ for the stiff clay above the water and 18.3 kN/m³ below it, with c′ = 12 kPa and φ′ = 22°. Monitoring of a long 21° slope shows movement on a plane 5 m below and parallel to grade. The water table now stands 1.5 m above the slip plane (m = 0.3). Field permeability tests averaged 4e-10 m/s.

The flow is seepage parallel to the slope. Water level is expressed as m = h_w/z, h_w being its height above the slip plane; use γ_w = 9.81 kN/m³; depths and water heights measured vertically. Neglect tension cracks and seismic loading.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `FS_current` | 1.27611 | - | ±2 % |
| `m_critical` | 0.787735 | - | ±5 % |

---

### T4P-SL-04-606646a8f8aa

- Template: `T4P-SL-04`; family: `v04_public.slope_stability.critical_water_level`; dataset version 0.4.0
- Source: tier `template_v04`; anchor `dual_implementation`

**Problem**

Treat the flow as seepage parallel to the slope; m = h_w/z, h_w above the slip plane, and γ_w = 9.81 kN/m³; depths and water heights measured vertically. Neglect tension cracks and seismic loading.

Monitoring of a long 31.5° slope shows movement on a plane 2.5 m below and parallel to grade. Today's readings put the water 1.875 m over the slip plane, giving m = 0.75. Material in the slide is a medium stiff clay, γ 17.7 and γ_sat 17.8 kN/m³, with drained parameters c′ 9 kPa, φ′ 32°. Its permeability, from oedometer back-analysis, is 2.9e-11 m/s.

Compute FS_current for the measured level and the limiting ratio m_critical at which the slope just fails.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `FS_current` | 1.05223 | - | ±2 % |
| `m_critical` | 0.84283 | - | ±5 % |

---

### T4P-SL-04-6db254afcd86

- Template: `T4P-SL-04`; family: `v04_public.slope_stability.critical_water_level`; dataset version 0.4.0
- Source: tier `template_v04`; anchor `dual_implementation`

**Problem**

Clay properties (stiff): φ′ 31°, c′ 19 kPa, γ 19.2 kN/m³, γ_sat 19.3 kN/m³. At present the saturated zone above the slip plane is 0.675 m thick (m = 0.15).

A cutting through weathered clay leaves a long, even slope of 33°; a shear surface parallel to it has been located 4.5 m below the face. Its permeability, from oedometer back-analysis, is 3.5e-11 m/s. With seepage parallel to the slope, write the water level as m = h_w/z (h_w measured up from the slip plane) and take γ_w = 9.81 kN/m³; depths and water heights measured vertically.

Find first FS_current; then, raising the water table, the ratio m_critical that leaves FS = 1. Neglect tension cracks and seismic loading.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `FS_current` | 1.33545 | - | ±2 % |
| `m_critical` | 0.859553 | - | ±5 % |

---

### T4P-SL-04-8a1cf4b35ed9

- Template: `T4P-SL-04`; family: `v04_public.slope_stability.critical_water_level`; dataset version 0.4.0
- Source: tier `template_v04`; anchor `dual_implementation`

**Problem**

With seepage parallel to the slope, write the water level as m = h_w/z (h_w measured up from the slip plane) and take γ_w = 9.81 kN/m³; depths and water heights measured vertically. Neglect tension cracks and seismic loading.

Slip depth z = 5 m, slope inclination 28.5°, and the slope is long enough to treat as infinite. The water table now stands 0.5 m above the slip plane (m = 0.1). Take 19 kN/m³ for the stiff clay above the water and 19.1 kN/m³ below it, with c′ = 18 kPa and φ′ = 30°. A permeability of 4.6e-11 m/s was reported for the clay.

Compute the present factor of safety (FS_current) and the ratio m_critical that brings FS down to 1.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `FS_current` | 1.46008 | - | ±2 % |
| `m_critical` | 0.938946 | - | ±5 % |

---

### T4P-SL-04-9c5e4b287a8b

- Template: `T4P-SL-04`; family: `v04_public.slope_stability.critical_water_level`; dataset version 0.4.0
- Source: tier `template_v04`; anchor `dual_implementation`

**Problem**

Slip depth z = 2 m, slope inclination 33°, and the slope is long enough to treat as infinite. The medium stiff clay mass: effective strength 8 kPa and 31°; unit weight 17.6 kN/m³ (unsaturated), 17.7 kN/m³ (saturated). The water table now stands 0.3 m above the slip plane (m = 0.15). A permeability of 3.7e-11 m/s was reported for the clay.

Assume seepage parallel to the slope and describe the water level by m = h_w/z, where h_w is the water table's height above the slip plane; γ_w = 9.81 kN/m³; depths and water heights measured vertically. Report FS_current now and m_critical, the water level ratio for FS = 1. Neglect tension cracks and seismic loading.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `FS_current` | 1.34509 | - | ±2 % |
| `m_critical` | 0.819164 | - | ±5 % |

---

### T4P-SL-04-cafbcb7fea09

- Template: `T4P-SL-04`; family: `v04_public.slope_stability.critical_water_level`; dataset version 0.4.0
- Source: tier `template_v04`; anchor `dual_implementation`

**Problem**

Monitoring of a long 28° slope shows movement on a plane 3 m below and parallel to grade. Shear box results for the medium stiff clay are c′ = 7 kPa with φ′ = 30°; it weighs 18.2 kN/m³ dry of the water table and 18.3 kN/m³ in it. Water currently rises 1.65 m above the sliding surface, a ratio m of 0.55. Field permeability tests averaged 4.5e-11 m/s.

Assume seepage parallel to the slope and describe the water level by m = h_w/z, where h_w is the water table's height above the slip plane; γ_w = 9.81 kN/m³; depths and water heights measured vertically. Report the safety factor FS_current now and the water-level ratio m_critical for limiting equilibrium. Neglect tension cracks and seismic loading.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `FS_current` | 1.07326 | - | ±2 % |
| `m_critical` | 0.67565 | - | ±5 % |

---

### T4P-SL-04-d4740e11cae7

- Template: `T4P-SL-04`; family: `v04_public.slope_stability.critical_water_level`; dataset version 0.4.0
- Source: tier `template_v04`; anchor `dual_implementation`

**Problem**

Wanted: the safety factor FS_current now and the water-level ratio m_critical for limiting equilibrium.

Shear box results for the medium stiff clay are c′ = 7.5 kPa with φ′ = 33°; it weighs 17.9 kN/m³ dry of the water table and 18 kN/m³ in it. Inclinometers on the 29° hillside place the sliding surface 2.5 m deep (vertically), parallel to the ground. The water table now stands 0.5 m above the slip plane (m = 0.2). The clay's hydraulic conductivity is about 2.1e-11 m/s.

Assume seepage parallel to the slope and describe the water level by m = h_w/z, where h_w is the water table's height above the slip plane; γ_w = 9.81 kN/m³; depths and water heights measured vertically. Neglect tension cracks and seismic loading.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `FS_current` | 1.43811 | - | ±2 % |
| `m_critical` | 0.884119 | - | ±5 % |

---

### T4P-SL-04-e9c548a93f58

- Template: `T4P-SL-04`; family: `v04_public.slope_stability.critical_water_level`; dataset version 0.4.0
- Source: tier `template_v04`; anchor `dual_implementation`

**Problem**

A cutting through weathered clay leaves a long, even slope of 33°; a shear surface parallel to it has been located 4.5 m below the face. Clay properties (stiff): φ′ 32°, c′ 18.5 kPa, γ 19.6 kN/m³, γ_sat 19.7 kN/m³. The water table now stands 0.45 m above the slip plane (m = 0.1). Falling-head tests gave k = 1.8e-11 m/s for the clay.

Assume seepage parallel to the slope and describe the water level by m = h_w/z, where h_w is the water table's height above the slip plane; γ_w = 9.81 kN/m³; depths and water heights measured vertically. Report FS_current, the factor of safety at the present water level, and m_critical, the value of m at which FS falls to 1. Neglect tension cracks and seismic loading.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `FS_current` | 1.37305 | - | ±2 % |
| `m_critical` | 0.874686 | - | ±5 % |

---

### T4P-SL-04-ff7b778a872b

- Template: `T4P-SL-04`; family: `v04_public.slope_stability.critical_water_level`; dataset version 0.4.0
- Source: tier `template_v04`; anchor `dual_implementation`

**Problem**

A cutting through weathered clay leaves a long, even slope of 27.5°; a shear surface parallel to it has been located 4.5 m below the face. Above the slip plane the stiff clay has c′ = 15 kPa, φ′ = 25°, γ = 18.7 kN/m³ above the water table and γ_sat = 18.8 kN/m³ beneath it. Present piezometric level: 2.025 m above the shear surface, so m = 0.45. The clay's hydraulic conductivity is about 2.1e-10 m/s.

Assume seepage parallel to the slope and describe the water level by m = h_w/z, where h_w is the water table's height above the slip plane; γ_w = 9.81 kN/m³; depths and water heights measured vertically. Report two values: FS_current at today's level, and m_critical where FS reaches 1. Neglect tension cracks and seismic loading.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `FS_current` | 1.11898 | - | ±2 % |
| `m_critical` | 0.703504 | - | ±5 % |

---

### T4P-SL-05-6124e1ecd1e5

- Template: `T4P-SL-05`; family: `v04_public.slope_stability.crack_circles`; dataset version 0.4.0
- Source: tier `template_v04`; anchor `dual_implementation`

**Problem**

Vane strength in the medium stiff clay averages 940 psf, and the bulk unit weight is 18.2 kN/m³. Behind the crest one vertical crack 3.3 m deep, empty of water, bounds each mass at the point where its arc is 3.3 m below the crest.

For the cut slope (height 9.4 m, inclination 29°) the circles to search, each through the toe, have centres centre 1 (0 m, 37.6 m), centre 2 (-1.7 m, 37.6 m), centre 3 (6.8 m, 13.4 m), coordinates in metres from the toe with x running into the slope. Apply the φ = 0 circle method (γ_w = 9.81 kN/m³); if there is a crack, the soil upslope of a crack carries no load and the arc stops at the crack base.

Find FS_circle_1 and FS_min, the minimum over the stated circles. Neglect seismic loading, and neglect tension cracks other than the crack described.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `FS_circle_1` | 2.22729 | - | ±2 % |
| `FS_min` | 1.67442 | - | ±2 % |

---

### T4P-SL-05-7d2e3e32a5de

- Template: `T4P-SL-05`; family: `v04_public.slope_stability.crack_circles`; dataset version 0.4.0
- Source: tier `template_v04`; anchor `dual_implementation`

**Problem**

Wanted: two values: FS for the first circle (FS_circle_1) and the minimum FS_min.

Vane strength in the medium stiff clay averages 900 psf, and the bulk unit weight is 17.5 kN/m³. Trial surfaces for the 38° face of the 6.9 m cutting all pass through its toe. Origin at the toe, x into the cut, y vertical: C1 at x = 0.9 m, y = 17.3 m, C2 at x = -0.9 m, y = 27.6 m, C3 at x = 3.5 m, y = 8.2 m. A vertical crack 2.4 m deep has opened where each circle reaches that depth, and rain has filled it with water (full hydrostatic pressure).

The φ = 0 circle method applies; for any crack described, the soil upslope of a crack carries no load and the arc stops at the crack base (γ_w = 9.81 kN/m³). Neglect seismic loading, and neglect tension cracks other than the crack described.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `FS_circle_1` | 2.09142 | - | ±2 % |
| `FS_min` | 1.96887 | - | ±2 % |

---

### T4P-SL-05-84c2fd4c4453

- Template: `T4P-SL-05`; family: `v04_public.slope_stability.crack_circles`; dataset version 0.4.0
- Source: tier `template_v04`; anchor `dual_implementation`

**Problem**

Wanted: two values: FS for the first circle (FS_circle_1) and the minimum FS_min.

Vane strength in the medium stiff clay averages 840 psf, and the bulk unit weight is 17.9 kN/m³. Trial surfaces for the 30° face of the 9.4 m cutting all pass through its toe. Origin at the toe, x into the cut, y vertical: the first about (3.3; 23.8) m, the second about (-3.3; 37.6) m, the third about (6.5; 16.1) m. There is no crack at the crest.

Work each circle by the φ = 0 circle method. With a crack, the soil upslope of a crack carries no load and the arc stops at the crack base; γ_w = 9.81 kN/m³. Neglect tension cracks and seismic loading.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `FS_circle_1` | 1.84295 | - | ±2 % |
| `FS_min` | 1.61159 | - | ±2 % |

---

### T4P-SL-05-9cd46cfc3173

- Template: `T4P-SL-05`; family: `v04_public.slope_stability.crack_circles`; dataset version 0.4.0
- Source: tier `template_v04`; anchor `dual_implementation`

**Problem**

Work each circle by the φ = 0 circle method. With a crack, the soil upslope of a crack carries no load and the arc stops at the crack base; γ_w = 9.81 kN/m³. Neglect seismic loading, and neglect tension cracks other than the crack described.

The excavation side is 8.4 m high at 40°. Check three toe circles, centres given from the toe (x inward, y up) as centre 1 (3 m, 10.3 m), centre 2 (1 m, 21.1 m), centre 3 (4 m, 14.1 m). Each circle meets a vertical crack 2.9 m deep where the arc reaches that depth; it is filled with water, giving full hydrostatic pressure on the mass. Clay: medium stiff, γ 17.6 kN/m³, s_u 920 psf, the same at every depth reached by the circles.

Compute FS_circle_1, the factor of safety of the first circle listed, and FS_min over the three.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `FS_circle_1` | 1.64606 | - | ±2 % |
| `FS_min` | 1.59092 | - | ±2 % |

---

### T4P-SL-05-c393d04bc11b

- Template: `T4P-SL-05`; family: `v04_public.slope_stability.crack_circles`; dataset version 0.4.0
- Source: tier `template_v04`; anchor `dual_implementation`

**Problem**

Work each circle by the φ = 0 circle method. With a crack, the soil upslope of a crack carries no load and the arc stops at the crack base; γ_w = 9.81 kN/m³. Neglect seismic loading, and neglect tension cracks other than the crack described.

Trial surfaces for the 29° face of the 7.1 m cutting all pass through its toe. Origin at the toe, x into the cut, y vertical: centre 1 (2.6 m, 19.3 m), centre 2 (-1.3 m, 28.4 m), centre 3 (-2.6 m, 28.4 m). Behind the crest one vertical crack 2.5 m deep, empty of water, bounds each mass at the point where its arc is 2.5 m below the crest. The contractor's lab reports s_u = 440 psf for the soft clay; take γ = 16.2 kN/m³.

Compute FS_circle_1, the factor of safety of the first circle listed, and FS_min over the three.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `FS_circle_1` | 1.36194 | - | ±2 % |
| `FS_min` | 1.36194 | - | ±2 % |

---

### T4P-SL-05-e5ee55c8ca93

- Template: `T4P-SL-05`; family: `v04_public.slope_stability.crack_circles`; dataset version 0.4.0
- Source: tier `template_v04`; anchor `dual_implementation`

**Problem**

Vane strength in the medium stiff clay averages 750 psf, and the bulk unit weight is 17.6 kN/m³. Behind the crest one vertical crack 2.7 m deep, empty of water, bounds each mass at the point where its arc is 2.7 m below the crest.

Short-term check of the 7.6 m deep, 36° trench face on three toe circles: centre 1 (4.2 m, 15.8 m), centre 2 (0 m, 19.4 m), centre 3 (-2.1 m, 30.4 m) (x horizontal into the face, y up, both from the toe). Use the φ = 0 circle method; where a crack is described, the soil upslope of a crack carries no load and the arc stops at the crack base. Take γ_w = 9.81 kN/m³.

Find two values: FS for the first circle (FS_circle_1) and the minimum FS_min. Neglect seismic loading, and neglect tension cracks other than the crack described.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `FS_circle_1` | 1.60069 | - | ±2 % |
| `FS_min` | 1.60069 | - | ±2 % |

---

### T4P-SL-05-e94aaa217496

- Template: `T4P-SL-05`; family: `v04_public.slope_stability.crack_circles`; dataset version 0.4.0
- Source: tier `template_v04`; anchor `dual_implementation`

**Problem**

Wanted: FS_circle_1, the factor of safety of the first circle listed, and FS_min over the three.

Clay: soft, γ 16.5 kN/m³, s_u 460 psf, the same at every depth reached by the circles. Short-term check of the 7.7 m deep, 36° trench face on three toe circles: C1 at x = 4.2 m, y = 12.5 m, C2 at x = 3.2 m, y = 10.4 m, C3 at x = -2.1 m, y = 30.8 m (x horizontal into the face, y up, both from the toe). Each circle is cut by a vertical crack 2.7 m deep, located where the arc reaches that depth; no water is in it.

Apply the φ = 0 circle method (γ_w = 9.81 kN/m³); if there is a crack, the soil upslope of a crack carries no load and the arc stops at the crack base. Neglect seismic loading, and neglect tension cracks other than the crack described.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `FS_circle_1` | 1.00596 | - | ±2 % |
| `FS_min` | 1.00596 | - | ±2 % |

---

### T4P-SL-05-ec357f72ae8d

- Template: `T4P-SL-05`; family: `v04_public.slope_stability.crack_circles`; dataset version 0.4.0
- Source: tier `template_v04`; anchor `dual_implementation`

**Problem**

Wanted: two values: FS for the first circle (FS_circle_1) and the minimum FS_min.

The contractor's lab reports s_u = 860 psf for the medium stiff clay; take γ = 17.6 kN/m³. A temporary cut 6.8 m deep stands at 31° with level ground above and below. Three slip circles through the toe are proposed; measuring x horizontally into the slope and y upward from the toe, their centres are centre 1 (0 m, 22 m), centre 2 (1.1 m, 25.7 m), centre 3 (4.5 m, 15.2 m). A vertical crack 2.4 m deep has opened where each circle reaches that depth, and rain has filled it with water (full hydrostatic pressure).

Work each circle by the φ = 0 circle method. With a crack, the soil upslope of a crack carries no load and the arc stops at the crack base; γ_w = 9.81 kN/m³. Neglect seismic loading, and neglect tension cracks other than the crack described.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `FS_circle_1` | 2.51559 | - | ±2 % |
| `FS_min` | 2.07484 | - | ±2 % |

---

### T4P-SL-05-efe42048f424

- Template: `T4P-SL-05`; family: `v04_public.slope_stability.crack_circles`; dataset version 0.4.0
- Source: tier `template_v04`; anchor `dual_implementation`

**Problem**

A temporary cut 9.3 m deep stands at 30° with level ground above and below. Three slip circles through the toe are proposed; measuring x horizontally into the slope and y upward from the toe, their centres are C1 at x = 4.8 m, y = 30.9 m, C2 at x = 0 m, y = 37.2 m, C3 at x = -3.2 m, y = 37.2 m. The clay is medium stiff, s_u = 960 psf, γ = 17.9 kN/m³, uniform to well below the toe. Each circle meets a vertical crack 3.3 m deep where the arc reaches that depth; it is filled with water, giving full hydrostatic pressure on the mass.

Apply the φ = 0 circle method (γ_w = 9.81 kN/m³); if there is a crack, the soil upslope of a crack carries no load and the arc stops at the crack base. Report FS_circle_1 and FS_min, the minimum over the stated circles. Neglect seismic loading, and neglect tension cracks other than the crack described.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `FS_circle_1` | 1.83318 | - | ±2 % |
| `FS_min` | 1.83318 | - | ±2 % |

---

### T4P-SL-06-1f7c8e9d1ac4

- Template: `T4P-SL-06`; family: `v04_public.slope_stability.oms_trial_circles`; dataset version 0.4.0
- Source: tier `template_v04`; anchor `dual_implementation`

**Problem**

Each trial is worked by the ordinary method of slices on six vertical slices of equal width between the toe and the point where the circle meets the crest, each slice's height, base angle and base length taken at its centre line. Neglect tension cracks and seismic loading.

Coordinates are measured from the toe of the 34° fill slope of height 6.7 m, x horizontal into the fill and y vertical. Every trial circle passes through the toe; their centres are circle 1 centred at (5, 13.9) m; circle 2 centred at (1, 15.5) m; circle 3 centred at (2, 10.8) m. Groundwater lies far below; take u = 0. Tests on the stiff clay used for the fill and found beneath it: φ′ 31°, c′ 20.5 kPa, γ 19.1 kN/m³. A falling-head test on the fill returned k = 4.4e-11 m/s.

Compute the first circle's factor of safety (FS_trial_1) and the minimum over the three circles (FS_min).

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `FS_trial_1` | 2.83387 | - | ±2 % |
| `FS_min` | 2.32724 | - | ±2 % |

---

### T4P-SL-06-20a410b8cee4

- Template: `T4P-SL-06`; family: `v04_public.slope_stability.oms_trial_circles`; dataset version 0.4.0
- Source: tier `template_v04`; anchor `dual_implementation`

**Problem**

Use c′ 5.5 kPa, φ′ 29° and γ 17.6 kN/m³ for the medium stiff clay of fill and base. No phreatic surface cuts the trial circles.

Search grid for the 11.2 m, 25° embankment: three toe circles, trial 1: x = 12 m, y = 12.7 m; trial 2: x = 0 m, y = 44.8 m; trial 3: x = 12 m, y = 18.1 m (origin at the toe, x horizontal toward the crest, y vertical). A falling-head test on the fill returned k = 5.3e-11 m/s. Each trial is worked by the ordinary method of slices on six vertical slices of equal width between the toe and the point where the circle meets the crest, each slice's height, base angle and base length taken at its centre line.

Find FS_trial_1, the factor of safety of the first circle listed, and FS_min, the lowest of the three. Neglect tension cracks and seismic loading.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `FS_trial_1` | 2.07132 | - | ±2 % |
| `FS_min` | 1.71206 | - | ±2 % |

---

### T4P-SL-06-4af7bb7dddb7

- Template: `T4P-SL-06`; family: `v04_public.slope_stability.oms_trial_circles`; dataset version 0.4.0
- Source: tier `template_v04`; anchor `dual_implementation`

**Problem**

Permeability: 2.3e-11 m/s. Consider circles through the toe of the 11.5 m embankment sloping at 33°; the centres to test, with x measured horizontally into the slope and y up from the toe, are trial 1: x = 7.1 m, y = 22.8 m; trial 2: x = 5.3 m, y = 15.5 m; trial 3: x = 7.1 m, y = 17.8 m.
The section is drained throughout, so pore pressures are zero. Tests on the medium stiff clay used for the fill and found beneath it: φ′ 34°, c′ 9.5 kPa, γ 18 kN/m³.

Neglect tension cracks and seismic loading. Use the ordinary method of slices; slice every mass into six vertical slices of equal width between the toe and the point where the circle meets the crest, each slice's height, base angle and base length taken at its centre line. Give two numbers, FS_trial_1 and FS_min (the smallest of the three factors of safety).

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `FS_trial_1` | 2.10773 | - | ±2 % |
| `FS_min` | 1.72649 | - | ±2 % |

---

### T4P-SL-06-7016e9386433

- Template: `T4P-SL-06`; family: `v04_public.slope_stability.oms_trial_circles`; dataset version 0.4.0
- Source: tier `template_v04`; anchor `dual_implementation`

**Problem**

Permeability: 4.6e-11 m/s. Consider circles through the toe of the 9 m embankment sloping at 38°; the centres to test, with x measured horizontally into the slope and y up from the toe, are trial 1: x = 3.5 m, y = 14.7 m; trial 2: x = 0 m, y = 26.4 m; trial 3: x = 5.8 m, y = 10.6 m.
There is no water in the fill or below the toe within reach of the circles. The fill is a compacted stiff clay with c′ = 17 kPa, φ′ = 29° and γ = 18.5 kN/m³, the same in the foundation.

Neglect tension cracks and seismic loading. Apply the ordinary method of slices to each circle with six vertical slices of equal width between the toe and the point where the circle meets the crest, each slice's height, base angle and base length taken at its centre line. Give two numbers, FS_trial_1 and FS_min (the smallest of the three factors of safety).

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `FS_trial_1` | 1.83722 | - | ±2 % |
| `FS_min` | 1.83722 | - | ±2 % |

---

### T4P-SL-06-830e8265d409

- Template: `T4P-SL-06`; family: `v04_public.slope_stability.oms_trial_circles`; dataset version 0.4.0
- Source: tier `template_v04`; anchor `dual_implementation`

**Problem**

Permeability: 1.6e-10 m/s. The fill slope rises 11.7 m at 29°, with level ground at toe and crest. With the origin at the toe (x into the slope, y upward) the circles to try, each through the toe, are circle 1 centred at (10.6, 18.7) m; circle 2 centred at (6.3, 20) m; circle 3 centred at (0, 46.8) m.
Groundwater lies far below; take u = 0. Embankment and foundation are one stiff clay: γ 18.8 kN/m³, c′ 16.5 kPa, φ′ 30°.

Neglect tension cracks and seismic loading. Apply the ordinary method of slices to each circle with six vertical slices of equal width between the toe and the point where the circle meets the crest, each slice's height, base angle and base length taken at its centre line. Give FS_trial_1, the factor of safety of the first circle listed, and FS_min, the lowest of the three.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `FS_trial_1` | 2.23699 | - | ±2 % |
| `FS_min` | 1.89667 | - | ±2 % |

---

### T4P-SL-06-846433ccd105

- Template: `T4P-SL-06`; family: `v04_public.slope_stability.oms_trial_circles`; dataset version 0.4.0
- Source: tier `template_v04`; anchor `dual_implementation`

**Problem**

Drained strength of the stiff clay fill: 19 kPa cohesion, 30° friction; unit weight 19.3 kN/m³, foundation alike. No phreatic surface cuts the trial circles.

Consider circles through the toe of the 7 m embankment sloping at 28°; the centres to test, with x measured horizontally into the slope and y up from the toe, are trial 1: x = 6.6 m, y = 14.7 m; trial 2: x = 1.3 m, y = 22.2 m; trial 3: x = 3.9 m, y = 12.4 m. The clay fill's k is 2.7e-11 m/s. Each trial is worked by the ordinary method of slices on six vertical slices of equal width between the toe and the point where the circle meets the crest, each slice's height, base angle and base length taken at its centre line.

Find FS_trial_1, the factor of safety of the first circle listed, and FS_min, the lowest of the three. Neglect tension cracks and seismic loading.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `FS_trial_1` | 2.8101 | - | ±2 % |
| `FS_min` | 2.42397 | - | ±2 % |

---

### T4P-SL-06-95b4dba21ab8

- Template: `T4P-SL-06`; family: `v04_public.slope_stability.oms_trial_circles`; dataset version 0.4.0
- Source: tier `template_v04`; anchor `dual_implementation`

**Problem**

Permeability: 2e-11 m/s. The fill slope rises 11.8 m at 38°, with level ground at toe and crest. With the origin at the toe (x into the slope, y upward) the circles to try, each through the toe, are trial 1: x = 6 m, y = 22.3 m; trial 2: x = 0 m, y = 20.8 m; trial 3: x = 7.6 m, y = 19 m.
The section is drained throughout, so pore pressures are zero. Use c′ 20.5 kPa, φ′ 32° and γ 19.8 kN/m³ for the stiff clay of fill and base.

Neglect tension cracks and seismic loading. Each trial is worked by the ordinary method of slices on six vertical slices of equal width between the toe and the point where the circle meets the crest, each slice's height, base angle and base length taken at its centre line. Give FS_trial_1, the factor of safety of the first circle listed, and FS_min, the lowest of the three.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `FS_trial_1` | 2.12865 | - | ±2 % |
| `FS_min` | 1.70552 | - | ±2 % |

---

### T4P-SL-06-9dcf20000163

- Template: `T4P-SL-06`; family: `v04_public.slope_stability.oms_trial_circles`; dataset version 0.4.0
- Source: tier `template_v04`; anchor `dual_implementation`

**Problem**

Wanted: FS_trial_1 for circle 1 and FS_min across all three.

Drained strength of the stiff clay fill: 21 kPa cohesion, 33° friction; unit weight 19.9 kN/m³, foundation alike. The 39° face carries the embankment up 11.7 m. Check the three trial circles through its toe whose centres, in metres from the toe (x inward, y upward), are trial 1: x = 0 m, y = 18.3 m; trial 2: x = 0 m, y = 33.4 m; trial 3: x = 5.8 m, y = 17.3 m. Long dry weather: the fill holds no free water. Permeability: 1.2e-11 m/s.

Use the ordinary method of slices; slice every mass into six vertical slices of equal width between the toe and the point where the circle meets the crest, each slice's height, base angle and base length taken at its centre line. Neglect tension cracks and seismic loading.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `FS_trial_1` | 1.71276 | - | ±2 % |
| `FS_min` | 1.71276 | - | ±2 % |

---

### T4P-SL-06-bd29679f0794

- Template: `T4P-SL-06`; family: `v04_public.slope_stability.oms_trial_circles`; dataset version 0.4.0
- Source: tier `template_v04`; anchor `dual_implementation`

**Problem**

Apply the ordinary method of slices to each circle with six vertical slices of equal width between the toe and the point where the circle meets the crest, each slice's height, base angle and base length taken at its centre line. Neglect tension cracks and seismic loading.

The 29° face carries the embankment up 7.5 m. Check the three trial circles through its toe whose centres, in metres from the toe (x inward, y upward), are trial 1: x = 2.7 m, y = 15.3 m; trial 2: x = 0 m, y = 28.6 m; trial 3: x = 2.7 m, y = 24.3 m. There is no water in the fill or below the toe within reach of the circles. Embankment and foundation are one medium stiff clay: γ 18.1 kN/m³, c′ 10.5 kPa, φ′ 33°. Permeability: 2e-11 m/s.

Compute FS_trial_1, the factor of safety of the first circle listed, and FS_min, the lowest of the three.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `FS_trial_1` | 2.05866 | - | ±2 % |
| `FS_min` | 2.05866 | - | ±2 % |

---

### T4P-SL-07-0ecf91e38bb3

- Template: `T4P-SL-07`; family: `v04_public.slope_stability.seam_wedge`; dataset version 0.4.0
- Source: tier `template_v04`; anchor `dual_implementation`

**Problem**

This is the long-term case, the excess pore pressures in the seam long gone. The fill slope rises 9.4 m at 40°; within it a weak clay seam leaves the toe and climbs into the fill at 11°, offering a plane for a sliding wedge.
Behind the crest a vertical crack 2.8 m deep meets the seam and bounds the wedge; water stands 2.8 m deep in it. Fill: compacted stiff clay, effective cohesion 21.5 kPa, friction angle 33°. Unit weight of the clay fill: 19.4 kN/m³. Seam strength: undrained 23 kPa; drained 9 kPa and 32°.

Neglect seismic loading, and neglect tension cracks other than the crack described. Use uplift on the seam falling linearly from the crack-base water pressure to zero at the toe and full hydrostatic thrust from the water in the crack (γ_w = 9.81 kN/m³); loading faster than the seam can drain takes the seam's undrained strength (φ = 0); slow loading takes its drained c′ and φ′. Give FS_wedge, the factor of safety of the wedge against sliding on the seam.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `FS_wedge` | 3.03179 | - | ±2 % |

---

### T4P-SL-07-178e10fb08ef

- Template: `T4P-SL-07`; family: `v04_public.slope_stability.seam_wedge`; dataset version 0.4.0
- Source: tier `template_v04`; anchor `dual_implementation`

**Problem**

For the seam, loading faster than the seam can drain takes the seam's undrained strength (φ = 0); slow loading takes its drained c′ and φ′. Water: full hydrostatic thrust from the water in the crack; uplift on the seam falling linearly from the crack-base water pressure to zero at the toe; γ_w = 9.81 kN/m³. Neglect seismic loading, and neglect tension cracks other than the crack described.

Height of fill 9.2 m, face inclination 28°. Exploration found a clay seam that passes through the toe and dips out of the slope at 15°; the wedge above it is the mechanism to check. Behind the crest a vertical crack 2.8 m deep meets the seam and bounds the wedge; water stands 2.3 m deep in it. Compaction records give the clay fill c′ 16 kPa and φ′ 27°. Fill γ 18.3 kN/m³; seam clay s_u 23 kPa (total stress), c′ 9 kPa with φ′ 34° (effective stress). This is the long-term case, the excess pore pressures in the seam long gone.

Compute FS_wedge, the factor of safety of the wedge against sliding on the seam.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `FS_wedge` | 2.41561 | - | ±2 % |

---

### T4P-SL-07-1f53091fc486

- Template: `T4P-SL-07`; family: `v04_public.slope_stability.seam_wedge`; dataset version 0.4.0
- Source: tier `template_v04`; anchor `dual_implementation`

**Problem**

Its material is stiff clay borrow, compacted, with drained strength 14.5 kPa and 25°. Seam: soft clay, s_u = 23 kPa, c′ = 8 kPa, φ′ = 32°. Fill: γ = 18.4 kN/m³. One vertical crack, 2.5 m deep behind the crest, reaches down to the seam; 2 m of water fills its lower part.

Over a weak seam inclined at 12° and outcropping at the toe, clay fill has been placed to a height of 9.8 m with a face at 33°. The fill is being placed now, in a few days, much faster than the seam can drain. For the seam, loading faster than the seam can drain takes the seam's undrained strength (φ = 0); slow loading takes its drained c′ and φ′. Water: full hydrostatic thrust from the water in the crack; uplift on the seam falling linearly from the crack-base water pressure to zero at the toe; γ_w = 9.81 kN/m³.

Find FS_wedge for sliding on the clay seam. Neglect seismic loading, and neglect tension cracks other than the crack described.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `FS_wedge` | 1.48358 | - | ±2 % |

---

### T4P-SL-07-6cb01052f622

- Template: `T4P-SL-07`; family: `v04_public.slope_stability.seam_wedge`; dataset version 0.4.0
- Source: tier `template_v04`; anchor `dual_implementation`

**Problem**

Assume full hydrostatic thrust from the water in the crack and uplift on the seam falling linearly from the crack-base water pressure to zero at the toe; γ_w = 9.81 kN/m³. For the seam, loading faster than the seam can drain takes the seam's undrained strength (φ = 0); slow loading takes its drained c′ and φ′. Neglect seismic loading, and neglect tension cracks other than the crack described.

Compacted clay fill forms a slope 6.3 m high with its face at 38°. A thin weak clay seam runs from the toe into the fill, rising at 8° to the horizontal, and the fill can slide on it as one rigid wedge. The wedge is cut off upslope by a vertical crack, 1.9 m deep to the seam, holding 1.6 m of water. Its material is stiff clay borrow, compacted, with drained strength 18 kPa and 32°. Fill γ 19.1 kN/m³; seam clay s_u 23 kPa (total stress), c′ 11 kPa with φ′ 34° (effective stress). The case is end of construction after rapid placement of the fill.

Compute FS_wedge, the ratio of available seam resistance to the driving force.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `FS_wedge` | 2.54137 | - | ±2 % |

---

### T4P-SL-07-8321a51ead36

- Template: `T4P-SL-07`; family: `v04_public.slope_stability.seam_wedge`; dataset version 0.4.0
- Source: tier `template_v04`; anchor `dual_implementation`

**Problem**

For the seam, loading faster than the seam can drain takes the seam's undrained strength (φ = 0); slow loading takes its drained c′ and φ′. Water: full hydrostatic thrust from the water in the crack; uplift on the seam falling linearly from the crack-base water pressure to zero at the toe; γ_w = 9.81 kN/m³. Neglect seismic loading, and neglect tension cracks other than the crack described.

One 9.5° clay seam daylights at the toe of the 8.1 m fill slope (face 30°), so the fill above it may slide as a single planar wedge. One vertical crack, 2.4 m deep behind the crest, reaches down to the seam; 1.3 m of water fills its lower part. Fill: compacted stiff clay, effective cohesion 18 kPa, friction angle 30°. Seam: soft clay, s_u = 22 kPa, c′ = 9.5 kPa, φ′ = 33°. Fill: γ = 18.3 kN/m³. Construction is fast: the check is at the end of filling, with no time for the clay to drain.

Compute FS_wedge, the factor of safety of the wedge against sliding on the seam.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `FS_wedge` | 2.01707 | - | ±2 % |

---

### T4P-SL-07-ab3fbe6c32ce

- Template: `T4P-SL-07`; family: `v04_public.slope_stability.seam_wedge`; dataset version 0.4.0
- Source: tier `template_v04`; anchor `dual_implementation`

**Problem**

Strength rule: loading faster than the seam can drain takes the seam's undrained strength (φ = 0); slow loading takes its drained c′ and φ′. Take uplift on the seam falling linearly from the crack-base water pressure to zero at the toe, full hydrostatic thrust from the water in the crack, and γ_w = 9.81 kN/m³. Neglect seismic loading, and neglect tension cracks other than the crack described.

Compacted clay fill forms a slope 8.7 m high with its face at 34°. A thin weak clay seam runs from the toe into the fill, rising at 11° to the horizontal, and the fill can slide on it as one rigid wedge. One vertical crack, 2.6 m deep behind the crest, reaches down to the seam; 1.6 m of water fills its lower part. Its material is stiff clay borrow, compacted, with drained strength 15.5 kPa and 28°. Unit weight of the clay fill: 19.2 kN/m³. Seam strength: undrained 22 kPa; drained 9 kPa and 32°. Construction is fast: the check is at the end of filling, with no time for the clay to drain.

Compute how safe the wedge is against sliding on the seam, as FS_wedge.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `FS_wedge` | 1.54121 | - | ±2 % |

---

### T4P-SL-07-b83b55c55ae4

- Template: `T4P-SL-07`; family: `v04_public.slope_stability.seam_wedge`; dataset version 0.4.0
- Source: tier `template_v04`; anchor `dual_implementation`

**Problem**

For the seam, loading faster than the seam can drain takes the seam's undrained strength (φ = 0); slow loading takes its drained c′ and φ′. Water: full hydrostatic thrust from the water in the crack; uplift on the seam falling linearly from the crack-base water pressure to zero at the toe; γ_w = 9.81 kN/m³. Neglect seismic loading, and neglect tension cracks other than the crack described.

Compacted clay fill forms a slope 9.1 m high with its face at 31°. A thin weak clay seam runs from the toe into the fill, rising at 11.5° to the horizontal, and the fill can slide on it as one rigid wedge. Behind the crest a vertical crack 2.3 m deep meets the seam and bounds the wedge; water stands 1.6 m deep in it. Its material is stiff clay borrow, compacted, with drained strength 13.5 kPa and 26°. Seam: soft clay, s_u = 19 kPa, c′ = 7 kPa, φ′ = 31°. Fill: γ = 18.4 kN/m³. Filling went up slowly over two seasons, letting the seam drain throughout.

Compute the safety factor FS_wedge of the block of fill on its clay seam.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `FS_wedge` | 3.04075 | - | ±2 % |

---

### T4P-SL-07-ca244d1ba030

- Template: `T4P-SL-07`; family: `v04_public.slope_stability.seam_wedge`; dataset version 0.4.0
- Source: tier `template_v04`; anchor `dual_implementation`

**Problem**

Fill: compacted stiff clay, effective cohesion 18.5 kPa, friction angle 29°. Unit weight of the clay fill: 19.5 kN/m³. Seam strength: undrained 23 kPa; drained 7.5 kPa and 33°. Behind the crest a vertical crack 2.4 m deep meets the seam and bounds the wedge; water stands 1.9 m deep in it.

The fill slope rises 7.9 m at 35°; within it a weak clay seam leaves the toe and climbs into the fill at 8.5°, offering a plane for a sliding wedge. The fill is being placed now, in a few days, much faster than the seam can drain. For the seam, loading faster than the seam can drain takes the seam's undrained strength (φ = 0); slow loading takes its drained c′ and φ′. Water: full hydrostatic thrust from the water in the crack; uplift on the seam falling linearly from the crack-base water pressure to zero at the toe; γ_w = 9.81 kN/m³.

Find how safe the wedge is against sliding on the seam, as FS_wedge. Neglect seismic loading, and neglect tension cracks other than the crack described.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `FS_wedge` | 1.96592 | - | ±2 % |

---

### T4P-SL-07-d5899cbba953

- Template: `T4P-SL-07`; family: `v04_public.slope_stability.seam_wedge`; dataset version 0.4.0
- Source: tier `template_v04`; anchor `dual_implementation`

**Problem**

One 9.5° clay seam daylights at the toe of the 9.8 m fill slope (face 39°), so the fill above it may slide as a single planar wedge. Fill: compacted stiff clay, effective cohesion 19.5 kPa, friction angle 32°. Seam: soft clay, s_u = 23 kPa, c′ = 11 kPa, φ′ = 34°. Fill: γ = 18.6 kN/m³. The wedge is cut off upslope by a vertical crack, 2.9 m deep to the seam, holding 1.4 m of water. The fill is being placed now, in a few days, much faster than the seam can drain.

Use uplift on the seam falling linearly from the crack-base water pressure to zero at the toe and full hydrostatic thrust from the water in the crack (γ_w = 9.81 kN/m³); loading faster than the seam can drain takes the seam's undrained strength (φ = 0); slow loading takes its drained c′ and φ′. Report the factor of safety FS_wedge (resisting over driving force along the seam). Neglect seismic loading, and neglect tension cracks other than the crack described.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `FS_wedge` | 1.5233 | - | ±2 % |

---

### T4P-SL-08-21013df6886d

- Template: `T4P-SL-08`; family: `v04_public.slope_stability.bishop_pore_ratio`; dataset version 0.4.0
- Source: tier `template_v04`; anchor `dual_implementation`

**Problem**

The circle meets the crest 4.6 m behind the crest edge; a strip footing pressing 110 kPa begins 11.6 m behind that edge. Toe circle, slope 9.6 m at 25°. Slices from toe to crest, α counted positive where the base slopes down toward the toe:
slice 1: b = 4.19 m, h = 1.21 m, α = -4.2°
slice 2: b = 4.19 m, h = 3.15 m, α = 4.6°
slice 3: b = 4.19 m, h = 4.44 m, α = 13.5°
slice 4: b = 4.19 m, h = 5.02 m, α = 22.8°
slice 5: b = 4.19 m, h = 4.77 m, α = 32.7°
slice 6: b = 4.19 m, h = 2.26 m, α = 43.9°

The design pore water condition is r_u = 0.2. Triaxial tests on the stiff clay gave φ′ 32° with c′ 21 kPa; it weighs 19.5 kN/m³.

Neglect tension cracks and seismic loading. Solve by Bishop's simplified method (W = γ·b·h, u = r_u·γ·h), repeating until FS converges. Give the factor of safety FS_bishop after convergence.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `FS_bishop` | 2.32448 | - | ±2 % |

---

### T4P-SL-08-44b639faf8aa

- Template: `T4P-SL-08`; family: `v04_public.slope_stability.bishop_pore_ratio`; dataset version 0.4.0
- Source: tier `template_v04`; anchor `dual_implementation`

**Problem**

Apply Bishop's simplified method; each slice has W = γ·b·h and u = r_u·γ·h; iterate FS to convergence. Neglect tension cracks and seismic loading.

The check of the 24° slope (7.6 m high) uses one circle through the toe, divided as follows (b = width, h = height at the slice centre, α = base angle, negative where the base rises toward the toe):
#1 (3.79 m wide, 1.19 m high at its centre line, base at -8°)
#2 (3.79 m wide, 3.09 m high at its centre line, base at 1.4°)
#3 (3.79 m wide, 4.37 m high at its centre line, base at 10.9°)
#4 (3.79 m wide, 4.98 m high at its centre line, base at 20.7°)
#5 (3.79 m wide, 4.83 m high at its centre line, base at 31.2°)
#6 (3.79 m wide, 1.99 m high at its centre line, base at 43°)
Pore pressures follow an r_u of 0.45 throughout the mass. Soil: stiff clay, effective cohesion 18.5 kPa, effective friction angle 30°, unit weight 18.8 kN/m³. The circle meets the crest 5.6 m behind the crest edge; a strip footing pressing 125 kPa begins 10.6 m behind that edge.

Compute the converged Bishop factor of safety FS_bishop.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `FS_bishop` | 1.94516 | - | ±2 % |

---

### T4P-SL-08-4565260dd23d

- Template: `T4P-SL-08`; family: `v04_public.slope_stability.bishop_pore_ratio`; dataset version 0.4.0
- Source: tier `template_v04`; anchor `dual_implementation`

**Problem**

Solve by Bishop's simplified method (W = γ·b·h, u = r_u·γ·h), repeating until FS converges. Neglect tension cracks and seismic loading.

Toe circle, slope 11.1 m at 29°. Slices from toe to crest, α counted positive where the base slopes down toward the toe:
slice 1: b = 4.67 m, h = 1.51 m, α = -3.1°
slice 2: b = 4.67 m, h = 3.99 m, α = 5.5°
slice 3: b = 4.67 m, h = 5.77 m, α = 14.3°
slice 4: b = 4.67 m, h = 6.76 m, α = 23.4°
slice 5: b = 4.67 m, h = 6.29 m, α = 33.2°
slice 6: b = 4.67 m, h = 2.54 m, α = 44.3°
Use a uniform pore pressure ratio of 0.2. Triaxial tests on the stiff clay gave φ′ 28° with c′ 16.5 kPa; it weighs 19.4 kN/m³. Beyond the circle's exit (8 m behind the crest edge) a footing starting 14 m behind the edge applies 65 kPa.

Compute the converged Bishop factor of safety FS_bishop.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `FS_bishop` | 1.69256 | - | ±2 % |

---

### T4P-SL-08-5247304e6956

- Template: `T4P-SL-08`; family: `v04_public.slope_stability.bishop_pore_ratio`; dataset version 0.4.0
- Source: tier `template_v04`; anchor `dual_implementation`

**Problem**

For the trial circle of this 11.9 m, 25° clay slope the designer has prepared six slices (width b, mid-height h, base angle α measured from horizontal, positive under the upper slope):
#1 (5.25 m wide, 1.51 m high at its centre line, base at -4.1°)
#2 (5.25 m wide, 3.94 m high at its centre line, base at 4.6°)
#3 (5.25 m wide, 5.55 m high at its centre line, base at 13.4°)
#4 (5.25 m wide, 6.29 m high at its centre line, base at 22.6°)
#5 (5.25 m wide, 6 m high at its centre line, base at 32.5°)
#6 (5.25 m wide, 2.79 m high at its centre line, base at 43.6°)
Take γ = 18.1 kN/m³, c′ = 9 kPa, φ′ = 30° for the medium stiff clay. Use a uniform pore pressure ratio of 0.2. The circle's crest exit is 6 m from the edge; footing load 80 kPa lies from 10 m onward.

Use Bishop's simplified method with W = γ·b·h and u = r_u·γ·h, iterating until FS stops changing. Report FS_bishop, the converged factor of safety. Neglect tension cracks and seismic loading.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `FS_bishop` | 1.61022 | - | ±2 % |

---

### T4P-SL-08-770cfede458a

- Template: `T4P-SL-08`; family: `v04_public.slope_stability.bishop_pore_ratio`; dataset version 0.4.0
- Source: tier `template_v04`; anchor `dual_implementation`

**Problem**

Wanted: FS_bishop, the converged factor of safety.

Soil: stiff clay, effective cohesion 14 kPa, effective friction angle 28°, unit weight 18.6 kN/m³. Six slices describe the trial slip mass of the 24° cutting, 8.8 m deep (b, h at mid-width, α positive where the base slopes down toward the toe):
#1 (4.14 m wide, 1.14 m high at its centre line, base at -3.9°)
#2 (4.14 m wide, 2.96 m high at its centre line, base at 4.5°)
#3 (4.14 m wide, 4.17 m high at its centre line, base at 12.9°)
#4 (4.14 m wide, 4.73 m high at its centre line, base at 21.6°)
#5 (4.14 m wide, 4.53 m high at its centre line, base at 30.9°)
#6 (4.14 m wide, 2.01 m high at its centre line, base at 41.3°)
After the wet season the pore pressure ratio is taken as 0.1. Crest loads: a strip footing of 50 kPa from 8.1 m behind the edge; the slip circle exits at 5.1 m.

Use Bishop's simplified method with W = γ·b·h and u = r_u·γ·h, iterating until FS stops changing. Neglect tension cracks and seismic loading.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `FS_bishop` | 2.14811 | - | ±2 % |

---

### T4P-SL-08-aa97c831234b

- Template: `T4P-SL-08`; family: `v04_public.slope_stability.bishop_pore_ratio`; dataset version 0.4.0
- Source: tier `template_v04`; anchor `dual_implementation`

**Problem**

Toe circle, slope 11 m at 31°. Slices from toe to crest, α counted positive where the base slopes down toward the toe:
slice 1: b = 3.99 m, h = 0.96 m, α = 8.2°
slice 2: b = 3.99 m, h = 2.57 m, α = 14.1°
slice 3: b = 3.99 m, h = 3.74 m, α = 20.1°
slice 4: b = 3.99 m, h = 4.43 m, α = 26.4°
slice 5: b = 3.99 m, h = 4.55 m, α = 33°
slice 6: b = 3.99 m, h = 1.8 m, α = 40.1°
Drained parameters of the medium stiff clay: 7.5 kPa and 31°; γ 18.1 kN/m³. Use a uniform pore pressure ratio of 0.4. Crest loads: a strip footing of 150 kPa from 8.6 m behind the edge; the slip circle exits at 5.6 m.

Iterate Bishop's simplified method to convergence, taking W = γ·b·h and u = r_u·γ·h for every slice. Report FS_bishop, the converged factor of safety. Neglect tension cracks and seismic loading.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `FS_bishop` | 1.03439 | - | ±2 % |

---

### T4P-SL-08-eff013c1ee9a

- Template: `T4P-SL-08`; family: `v04_public.slope_stability.bishop_pore_ratio`; dataset version 0.4.0
- Source: tier `template_v04`; anchor `dual_implementation`

**Problem**

A warehouse footing (80 kPa) starts 12.6 m behind the crest edge, while the circle reaches the crest at 7.6 m. Slice data for a toe circle in the 34° slope of height 11.6 m; α is positive where the base dips toward the toe side, negative where it climbs:
1. width 4.13 m | mid-height 1.24 m | base angle 6°
2. width 4.13 m | mid-height 3.34 m | base angle 12.7°
3. width 4.13 m | mid-height 4.93 m | base angle 19.5°
4. width 4.13 m | mid-height 5.95 m | base angle 26.7°
5. width 4.13 m | mid-height 5.37 m | base angle 34.4°
6. width 4.13 m | mid-height 2.07 m | base angle 42.8°

After the wet season the pore pressure ratio is taken as 0.4. Drained parameters of the stiff clay: 19 kPa and 31°; γ 19.4 kN/m³.

Neglect tension cracks and seismic loading. Use Bishop's simplified method with W = γ·b·h and u = r_u·γ·h, iterating until FS stops changing. Give FS_bishop for this circle.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `FS_bishop` | 1.37132 | - | ±2 % |

---

### T4P-SL-08-f6967c3d30c6

- Template: `T4P-SL-08`; family: `v04_public.slope_stability.bishop_pore_ratio`; dataset version 0.4.0
- Source: tier `template_v04`; anchor `dual_implementation`

**Problem**

The stiff clay has c′ = 16 kPa, φ′ = 27° and γ = 18.5 kN/m³. Use a uniform pore pressure ratio of 0.15.

The check of the 22° slope (7.3 m high) uses one circle through the toe, divided as follows (b = width, h = height at the slice centre, α = base angle, negative where the base rises toward the toe):
#1 (3.91 m wide, 1.15 m high at its centre line, base at -8°)
#2 (3.91 m wide, 2.97 m high at its centre line, base at 1.1°)
#3 (3.91 m wide, 4.16 m high at its centre line, base at 10.2°)
#4 (3.91 m wide, 4.69 m high at its centre line, base at 19.7°)
#5 (3.91 m wide, 4.47 m high at its centre line, base at 29.7°)
#6 (3.91 m wide, 1.89 m high at its centre line, base at 40.9°)
The circle's crest exit is 5.4 m from the edge; footing load 110 kPa lies from 8.4 m onward. Solve by Bishop's simplified method (W = γ·b·h, u = r_u·γ·h), repeating until FS converges.

Find FS_bishop for this circle. Neglect tension cracks and seismic loading.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `FS_bishop` | 2.43522 | - | ±2 % |

---

### T4P-SL-08-fc68ecabba12

- Template: `T4P-SL-08`; family: `v04_public.slope_stability.bishop_pore_ratio`; dataset version 0.4.0
- Source: tier `template_v04`; anchor `dual_implementation`

**Problem**

Apply Bishop's simplified method; each slice has W = γ·b·h and u = r_u·γ·h; iterate FS to convergence. Neglect tension cracks and seismic loading.

Toe circle, slope 9.7 m at 21°. Slices from toe to crest, α counted positive where the base slopes down toward the toe:
#1 (5.7 m wide, 1.55 m high at its centre line, base at -7°)
#2 (5.7 m wide, 4.02 m high at its centre line, base at 1.4°)
#3 (5.7 m wide, 5.65 m high at its centre line, base at 9.8°)
#4 (5.7 m wide, 6.4 m high at its centre line, base at 18.4°)
#5 (5.7 m wide, 6.03 m high at its centre line, base at 27.5°)
#6 (5.7 m wide, 2.4 m high at its centre line, base at 37.4°)
Groundwater is modelled with r_u = 0.4 on every slice base. The stiff clay has c′ = 19.5 kPa, φ′ = 32° and γ = 19.2 kN/m³. The circle's crest exit is 9 m from the edge; footing load 110 kPa lies from 13 m onward.

Compute the factor of safety FS_bishop after convergence.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `FS_bishop` | 2.19984 | - | ±2 % |

---
