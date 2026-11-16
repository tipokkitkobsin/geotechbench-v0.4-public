# Shallow foundations: settlement and consolidation (`shallow_settlement`)

114 items, sorted by problem id.

---
### GT-003

- Template: `GT-003`; family: `gt_cited.fhwa_ex_8_3_consolidation`
- Source: FHWA NHI-06-089 (2006), Example 8-3 (consolidation settlement), pp. 8-54 to 8-55

**Problem**

A 10 ft × 10 ft square footing carries a 130 kip axial load. The footing is founded 4 ft below the ground surface in a gravel layer (γt = 130 pcf) that extends 10 ft below the base of the footing. Beneath the gravel is a 10 ft thick layer of normally consolidated clay (γ′ = 65 pcf, eo = 0.75, Cc = 0.4), underlain by rock. Assume the gravel layer is incompressible. Using the approximate 2:1 stress distribution method, determine the change in pressure Δp at the center of the clay layer due to the applied load, in psf.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `delta_p_psf` | 208 | psf | ±0.5 % |

---
### GT-004

- Template: `GT-004`; family: `gt_cited.fhwa_ex_8_3_consolidation`
- Source: FHWA NHI-06-089 (2006), Example 8-3 (consolidation settlement), pp. 8-54 to 8-55

**Problem**

A 10 ft × 10 ft square footing carries a 130 kip axial load. The footing is founded 4 ft below the ground surface in a gravel layer (γt = 130 pcf) that extends 10 ft below the base of the footing. Beneath the gravel is a 10 ft thick layer of normally consolidated clay (γ′ = 65 pcf, eo = 0.75, Cc = 0.4), underlain by rock. Assume the gravel layer is incompressible. Using the approximate 2:1 stress distribution method for the change in pressure at the center of the clay layer, determine the consolidation settlement ΔH of the footing, in inches.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `delta_h_in` | 1.1 | in | ±1 % |

---
### GT-005

- Template: `GT-005`; family: `gt_cited.fhwa_ex_8_3_consolidation`
- Source: FHWA NHI-06-089 (2006), Example 8-3 (consolidation settlement), pp. 8-54 to 8-55

**Problem**

A 10 ft × 10 ft square footing carries a 130 kip axial load. The footing is founded 4 ft below the ground surface in a gravel layer (γt = 130 pcf) that extends 10 ft below the base of the footing. Beneath the gravel is a 10 ft thick layer of normally consolidated clay (γ′ = 65 pcf, eo = 0.75, Cc = 0.4), underlain by rock. Assume the gravel layer is incompressible. Determine the effective overburden pressure po at the center of the clay layer, in psf.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `p_o_psf` | 2145 | psf | ±0.5 % |

---
### GT-006

- Template: `GT-006`; family: `gt_cited.fhwa_ex_8_2`
- Source: FHWA NHI-06-089 (2006), Example 8-2, p. 8-52

**Problem**

A 6 ft × 24 ft footing is founded at a depth of 3 ft below ground elevation with the soil profile and average N160 values as follows: 0 to 3 ft, clayey silt, γt = 115 pcf, N160 = 8; 3 to 6 ft, sandy silt, γt = 125 pcf, N160 = 25; 6 to 11 ft, coarse sand, γt = 120 pcf, N160 = 30; 11 to 36 ft, sandy gravel, γt = 128 pcf, N160 = 68. There is no groundwater. The footing is subjected to an applied stress of 2,000 psf. Use Schmertmann's modified method. The strain influence factor at the base of the footing is IZB = 0.1 for the axisymmetric case (Lf/Bf = 1) and 0.2 for the plane strain case (Lf/Bf ≥ 10); the maximum depth of influence below the base is DI = 2Bf for Lf/Bf = 1 and 4Bf for Lf/Bf > 10; the depth to the peak strain influence factor is DIP = Bf/2 for Lf/Bf = 1 and Bf for Lf/Bf > 10; use linear interpolation between these cases. The peak strain influence factor is IZP = 0.5 + 0.1 (Δp/pop)^0.5, where Δp is the net applied stress at the base of the footing and pop is the effective overburden pressure at the depth of the peak strain influence factor. Take the elastic modulus from the Table 5-16 correlations — sandy silt Es = 4·N160 tsf, coarse sand Es = 10·N160 tsf, sandy gravel Es = 12·N160 tsf — and, because Es is correlated from N160, apply the multiplication factor X (X = 1.25 for Lf/Bf = 1 and 1.75 for Lf/Bf ≥ 10, interpolated linearly) to Es. Divide the influence depth into four layers of thickness 36, 12, 48 and 96 inches with centers at 1.5, 3.5, 6 and 12 ft below the base of the footing. The embedment factor is C1 = 1 − 0.5 (po/Δp), where po is the effective overburden pressure at the base of the footing, and the creep factor is C2 = 1 + 0.2 log10(t/0.1) with t in years. Determine the settlement Si in inches at the end of construction (t = 0.1 yr).

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_i_in` | 0.13 | in | ±1 % |

---
### GT-007

- Template: `GT-007`; family: `gt_cited.fhwa_ex_8_2`
- Source: FHWA NHI-06-089 (2006), Example 8-2, p. 8-52

**Problem**

A 6 ft × 24 ft footing is founded at a depth of 3 ft below ground elevation with the soil profile and average N160 values as follows: 0 to 3 ft, clayey silt, γt = 115 pcf, N160 = 8; 3 to 6 ft, sandy silt, γt = 125 pcf, N160 = 25; 6 to 11 ft, coarse sand, γt = 120 pcf, N160 = 30; 11 to 36 ft, sandy gravel, γt = 128 pcf, N160 = 68. There is no groundwater. The footing is subjected to an applied stress of 2,000 psf. Use Schmertmann's modified method. The strain influence factor at the base of the footing is IZB = 0.1 for the axisymmetric case (Lf/Bf = 1) and 0.2 for the plane strain case (Lf/Bf ≥ 10); the maximum depth of influence below the base is DI = 2Bf for Lf/Bf = 1 and 4Bf for Lf/Bf > 10; the depth to the peak strain influence factor is DIP = Bf/2 for Lf/Bf = 1 and Bf for Lf/Bf > 10; use linear interpolation between these cases. The peak strain influence factor is IZP = 0.5 + 0.1 (Δp/pop)^0.5, where Δp is the net applied stress at the base of the footing and pop is the effective overburden pressure at the depth of the peak strain influence factor. Take the elastic modulus from the Table 5-16 correlations — sandy silt Es = 4·N160 tsf, coarse sand Es = 10·N160 tsf, sandy gravel Es = 12·N160 tsf — and, because Es is correlated from N160, apply the multiplication factor X (X = 1.25 for Lf/Bf = 1 and 1.75 for Lf/Bf ≥ 10, interpolated linearly) to Es. Divide the influence depth into four layers of thickness 36, 12, 48 and 96 inches with centers at 1.5, 3.5, 6 and 12 ft below the base of the footing. The embedment factor is C1 = 1 − 0.5 (po/Δp), where po is the effective overburden pressure at the base of the footing, and the creep factor is C2 = 1 + 0.2 log10(t/0.1) with t in years. Determine the settlement Si in inches 1 year after construction.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_i_in` | 0.156 | in | ±1 % |

---
### GT-008

- Template: `GT-008`; family: `gt_cited.fhwa_ex_8_2`
- Source: FHWA NHI-06-089 (2006), Example 8-2, p. 8-48

**Problem**

A 6 ft × 24 ft footing is founded at a depth of 3 ft below ground elevation with the soil profile and average N160 values as follows: 0 to 3 ft, clayey silt, γt = 115 pcf, N160 = 8; 3 to 6 ft, sandy silt, γt = 125 pcf, N160 = 25; 6 to 11 ft, coarse sand, γt = 120 pcf, N160 = 30; 11 to 36 ft, sandy gravel, γt = 128 pcf, N160 = 68. There is no groundwater. The footing is subjected to an applied stress of 2,000 psf. In Schmertmann's modified method, the strain influence factor at the base of the footing is IZB = 0.1 for the axisymmetric case (Lf/Bf = 1) and IZB = 0.2 for the plane strain case (Lf/Bf ≥ 10), with linear interpolation between. Determine IZB for this footing.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `i_zb` | 0.133 | - | ±0.5 % |

---
### GT-009

- Template: `GT-009`; family: `gt_cited.fhwa_ex_8_2`
- Source: FHWA NHI-06-089 (2006), Example 8-2, p. 8-49

**Problem**

A 6 ft × 24 ft footing is founded at a depth of 3 ft below ground elevation with the soil profile and average N160 values as follows: 0 to 3 ft, clayey silt, γt = 115 pcf, N160 = 8; 3 to 6 ft, sandy silt, γt = 125 pcf, N160 = 25; 6 to 11 ft, coarse sand, γt = 120 pcf, N160 = 30; 11 to 36 ft, sandy gravel, γt = 128 pcf, N160 = 68. There is no groundwater. The footing is subjected to an applied stress of 2,000 psf. In Schmertmann's modified method, the maximum depth of influence below the base of the footing is DI = 2Bf for the axisymmetric case (Lf/Bf = 1) and DI = 4Bf for the plane strain case (Lf/Bf > 10), with linear interpolation between. Determine DI for this footing, in ft.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `d_i_ft` | 16 | ft | ±1 % |

---
### GT-010

- Template: `GT-010`; family: `gt_cited.fhwa_ex_8_2`
- Source: FHWA NHI-06-089 (2006), Example 8-2, pp. 8-49 to 8-50

**Problem**

A 6 ft × 24 ft footing is founded at a depth of 3 ft below ground elevation with the soil profile and average N160 values as follows: 0 to 3 ft, clayey silt, γt = 115 pcf, N160 = 8; 3 to 6 ft, sandy silt, γt = 125 pcf, N160 = 25; 6 to 11 ft, coarse sand, γt = 120 pcf, N160 = 30; 11 to 36 ft, sandy gravel, γt = 128 pcf, N160 = 68. There is no groundwater. The footing is subjected to an applied stress of 2,000 psf. In Schmertmann's modified method, the depth to the peak strain influence factor below the base of the footing is DIP = Bf/2 for the axisymmetric case (Lf/Bf = 1) and DIP = Bf for the plane strain case (Lf/Bf > 10), with linear interpolation between; the peak strain influence factor is IZP = 0.5 + 0.1 (Δp/pop)^0.5, where Δp is the net applied stress at the base of the footing and pop is the effective overburden pressure at the depth of the peak strain influence factor. Determine IZP for this footing.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `i_zp` | 0.64 | - | ±1 % |

---
### GT-011

- Template: `GT-011`; family: `gt_cited.fhwa_ex_8_2`
- Source: FHWA NHI-06-089 (2006), Example 8-2, p. 8-52

**Problem**

A 6 ft × 24 ft footing is founded at a depth of 3 ft below ground elevation with the soil profile and average N160 values as follows: 0 to 3 ft, clayey silt, γt = 115 pcf, N160 = 8; 3 to 6 ft, sandy silt, γt = 125 pcf, N160 = 25; 6 to 11 ft, coarse sand, γt = 120 pcf, N160 = 30; 11 to 36 ft, sandy gravel, γt = 128 pcf, N160 = 68. There is no groundwater. The footing is subjected to an applied stress of 2,000 psf. In Schmertmann's modified method, the embedment factor is C1 = 1 − 0.5 (po/Δp), where po is the effective overburden pressure at the base of the footing and Δp is the net applied stress at the base of the footing. Determine C1 for this footing.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `c_1` | 0.896 | - | ±0.5 % |

---
### GT-012

- Template: `GT-012`; family: `gt_cited.fhwa_ex_8_2`
- Source: FHWA NHI-06-089 (2006), Example 8-2, p. 8-51

**Problem**

A 6 ft × 24 ft footing is founded at a depth of 3 ft below ground elevation with the soil profile and average N160 values as follows: 0 to 3 ft, clayey silt, γt = 115 pcf, N160 = 8; 3 to 6 ft, sandy silt, γt = 125 pcf, N160 = 25; 6 to 11 ft, coarse sand, γt = 120 pcf, N160 = 30; 11 to 36 ft, sandy gravel, γt = 128 pcf, N160 = 68. There is no groundwater. The footing is subjected to an applied stress of 2,000 psf. In Schmertmann's modified method, because the elastic modulus Es is based on correlations with N160-values from Table 5-16, an X multiplication factor is applied to Es: X = 1.25 for the axisymmetric case (Lf/Bf = 1) and X = 1.75 for the plane strain case (Lf/Bf ≥ 10), with linear interpolation between. Determine X for this footing.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `x_factor` | 1.42 | - | ±0.5 % |

---
### M4P-121

- Template: `fhwa-nhi-06-088__ex-7-2`; family: `manual_v04.fhwa-nhi-06-088`
- Source: Soils and Foundations Reference Manual, Volume I (FHWA NHI-06-088) (2006), Ex 7-2, p. 7-18

**Problem**

For the geometry shown in the following figure, determine the settlement at the center of a wide embankment placed on a silty sand layer by using Modified Hough method and the po diagram. Figure: an embankment 20 ft high with γt = 120 pcf on a 10 ft layer of silty sand with γt = 120 pcf and N160 = 20. Use the Modified Hough method, Eq. 7-1: ΔH = H (1/C′) log10[(po + Δp)/po], with the silty sand layer taken as one layer of thickness H = 10 ft and po and Δp evaluated at its center. The embankment is wide, so the stress increase does not dissipate with depth (Δp equals the embankment pressure γt × height). No groundwater is shown; use total unit weights. From Figure 7-7, the bearing capacity index for the silty sand curve at N160 = 20 is C′ ≈ 58. Determine the original overburden pressure po at the center of the silty sand layer, in psf.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `p_o_psf` | 600 | psf | ±8.34 % |

---
### M4P-122

- Template: `fhwa-nhi-06-088__ex-7-2`; family: `manual_v04.fhwa-nhi-06-088`
- Source: Soils and Foundations Reference Manual, Volume I (FHWA NHI-06-088) (2006), Ex 7-2, p. 7-18

**Problem**

For the geometry shown in the following figure, determine the settlement at the center of a wide embankment placed on a silty sand layer by using Modified Hough method and the po diagram. Figure: an embankment 20 ft high with γt = 120 pcf on a 10 ft layer of silty sand with γt = 120 pcf and N160 = 20. Use the Modified Hough method, Eq. 7-1: ΔH = H (1/C′) log10[(po + Δp)/po], with the silty sand layer taken as one layer of thickness H = 10 ft and po and Δp evaluated at its center. The embankment is wide, so the stress increase does not dissipate with depth (Δp equals the embankment pressure γt × height). No groundwater is shown; use total unit weights. From Figure 7-7, the bearing capacity index for the silty sand curve at N160 = 20 is C′ ≈ 58. Determine the stress increase Δp at the center of the silty sand layer due to the embankment, in psf.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `delta_p_psf` | 2400 | psf | ±2.09 % |

---
### M4P-123

- Template: `fhwa-nhi-06-088__ex-7-2`; family: `manual_v04.fhwa-nhi-06-088`
- Source: Soils and Foundations Reference Manual, Volume I (FHWA NHI-06-088) (2006), Ex 7-2, p. 7-18

**Problem**

For the geometry shown in the following figure, determine the settlement at the center of a wide embankment placed on a silty sand layer by using Modified Hough method and the po diagram. Figure: an embankment 20 ft high with γt = 120 pcf on a 10 ft layer of silty sand with γt = 120 pcf and N160 = 20. Use the Modified Hough method, Eq. 7-1: ΔH = H (1/C′) log10[(po + Δp)/po], with the silty sand layer taken as one layer of thickness H = 10 ft and po and Δp evaluated at its center. The embankment is wide, so the stress increase does not dissipate with depth (Δp equals the embankment pressure γt × height). No groundwater is shown; use total unit weights. From Figure 7-7, the bearing capacity index for the silty sand curve at N160 = 20 is C′ ≈ 58. Determine the immediate settlement ΔH at the center of the embankment, in ft.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `settlement_ft` | 0.12 | ft | ±4.17 % |

---
### M4P-131

- Template: `fhwa-nhi-06-088__ex-7-3`; family: `manual_v04.fhwa-nhi-06-088`
- Source: Soils and Foundations Reference Manual, Volume I (FHWA NHI-06-088) (2006), Ex 7-3, p. 7-37, 7-38

**Problem**

Determine the magnitude of and the time for 90% consolidation for the primary settlement of a “wide” embankment by using the po diagram. Figure: an embankment 20′ high with γt = 120 pcf on a 10′ layer of clay (normally consolidated), γt = 120 pcf, Cc = 0.5, eo = 1.0, cv = 0.2 ft²/day, underlain by rock. The po diagram shows po = 600 psf and Δp = 2,400 (pf = 3,000) at a depth of 5 ft, the center of the clay. Since the embankment is wide, the vertical stress at its base is the same within the 10 ft clay layer. Use Eq. 7-2 for the normally consolidated clay, ΔH = H [Cc/(1 + eo)] log10[(po + Δp)/po], with the layer taken as one layer at its center. For the time, use Eq. 7-8, t = T Hd²/cv, with Tv = 0.848 for 90 % consolidation from Table 7-4 and single vertical drainage, because the rock under the clay is impervious (drainage path Hd = full clay thickness). Determine the primary consolidation settlement ΔH of the clay layer, in ft.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `settlement_ft` | 1.75 | ft | ±0.5 % |

---
### M4P-132

- Template: `fhwa-nhi-06-088__ex-7-3`; family: `manual_v04.fhwa-nhi-06-088`
- Source: Soils and Foundations Reference Manual, Volume I (FHWA NHI-06-088) (2006), Ex 7-3, p. 7-37, 7-38

**Problem**

Determine the magnitude of and the time for 90% consolidation for the primary settlement of a “wide” embankment by using the po diagram. Figure: an embankment 20′ high with γt = 120 pcf on a 10′ layer of clay (normally consolidated), γt = 120 pcf, Cc = 0.5, eo = 1.0, cv = 0.2 ft²/day, underlain by rock. The po diagram shows po = 600 psf and Δp = 2,400 (pf = 3,000) at a depth of 5 ft, the center of the clay. Since the embankment is wide, the vertical stress at its base is the same within the 10 ft clay layer. Use Eq. 7-2 for the normally consolidated clay, ΔH = H [Cc/(1 + eo)] log10[(po + Δp)/po], with the layer taken as one layer at its center. For the time, use Eq. 7-8, t = T Hd²/cv, with Tv = 0.848 for 90 % consolidation from Table 7-4 and single vertical drainage, because the rock under the clay is impervious (drainage path Hd = full clay thickness). Determine the time t90 for 90 % consolidation, in days.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `t90_days` | 424 | days | ±0.5 % |

---
### ST-206-1d6f8b39f3be

- Template: `ST-206`; family: `settlement_v02.two_duration_schmertmann`
- Source: published_example

**Problem**

The sand body logs a unit weight of 20 kN/m3. In the sand below founding level, the correlated Es reads 14.5 MPa through the upper 1.32 m, then 10 MPa over the subsequent 1.32 m, then 24 MPa across the subsequent 1.32 m, then 16 MPa through the subsequent 1.32 m. Net pressure on the base works out at 250 kPa. One estimate applies at completion, another a year beyond it. Groundwater rests 1.2 m under the ground surface. A 2.2 m by 6.16 m rectangular pad bears 1.2 m down.

Determine s_immediate_mm and s_1yr_mm in mm, for construction end and one year on. Neglect secondary compression.

Compute the sand's immediate settlement by Schmertmann's method as FHWA gives it: S = C1·C2·Δp·Σ[I_z·h/(X·E_s)], with I_z taken at the mid-depth of each stated sublayer. The I_z diagram rises from I_zb at the base to I_zp at depth D_p below it and falls to zero at depth D_I; I_zb = 0.1, D_p = B/2 and D_I = 2B for a square (L/B = 1), and 0.2, B and 4B at L/B = 10, each linear in L/B between. I_zp = 0.5 + 0.1√(Δp/σ′_vp), with σ′_vp the effective overburden at depth D_p below the base. C1 = 1 − 0.5σ′_v0/Δp, not less than 0.5, with σ′_v0 the effective overburden at the base; C2 = 1 + 0.2·log10(t/0.1), t in years, so C2 = 1 at the end of construction. The E_s values are correlated moduli: multiply each by the FHWA factor X, 1.25 for a square footing, interpolated linearly in L/B to 1.75 at L/B = 10, so that the strain sum uses X·E_s. Take γ_w = 9.81 kN/m³.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_immediate_mm` | 27.2702 | mm | ±2 % |
| `s_1yr_mm` | 32.7243 | mm | ±2 % |

---
### ST-206-3461f8120074

- Template: `ST-206`; family: `settlement_v02.two_duration_schmertmann`
- Source: published_example

**Problem**

Embedded 1 m, the footing covers 2.8 by 7.84 m in plan.

The founding sand weighs 19.5 kN/m3 from grade down. The moduli stack up below the base as the first 1.68 m at Es = 20.5 MPa, the next 1.68 m at 25 MPa, the next 1.68 m at 8.5 MPa, and the final 1.68 m at 10 MPa. Groundwater was encountered 1.5 m below the surface. Service loading places a net 190 kPa on the bearing plane. The schedule calls for values at handover and twelve months on.

Assess two settlements in mm: s_immediate_mm at construction completion, s_1yr_mm at one year. Neglect secondary compression.

Compute the sand's immediate settlement by Schmertmann's method as FHWA gives it: S = C1·C2·Δp·Σ[I_z·h/(X·E_s)], with I_z taken at the mid-depth of each stated sublayer. The I_z diagram rises from I_zb at the base to I_zp at depth D_p below it and falls to zero at depth D_I; I_zb = 0.1, D_p = B/2 and D_I = 2B for a square (L/B = 1), and 0.2, B and 4B at L/B = 10, each linear in L/B between. I_zp = 0.5 + 0.1√(Δp/σ′_vp), with σ′_vp the effective overburden at depth D_p below the base. C1 = 1 − 0.5σ′_v0/Δp, not less than 0.5, with σ′_v0 the effective overburden at the base; C2 = 1 + 0.2·log10(t/0.1), t in years, so C2 = 1 at the end of construction. The E_s values are correlated moduli: multiply each by the FHWA factor X, 1.25 for a square footing, interpolated linearly in L/B to 1.75 at L/B = 10, so that the strain sum uses X·E_s. Take γ_w = 9.81 kN/m³.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_immediate_mm` | 22.0547 | mm | ±2 % |
| `s_1yr_mm` | 26.4656 | mm | ±2 % |

---
### ST-206-3caab25e31f9

- Template: `ST-206`; family: `settlement_v02.two_duration_schmertmann`
- Source: published_example

**Problem**

The 3 by 8.4 m footing rests 0.8 m below finished grade.

Ground conditions: sand at 19 kN/m3 beneath the base. Es varies with depth below the base — 9 MPa for the top 1.8 m; 24.5 MPa for the following 1.8 m; 20.5 MPa for the following 1.8 m; 18 MPa for the last 1.8 m. Water stands in the standpipe at 1.1 m. Service loading places a net 190 kPa on the bearing plane. Two timestamps apply: works complete, and a year afterwards.

Assess the settlement pair s_immediate_mm (end of construction) and s_1yr_mm (one year on), mm. Neglect secondary compression.

Compute the sand's immediate settlement by Schmertmann's method as FHWA gives it: S = C1·C2·Δp·Σ[I_z·h/(X·E_s)], with I_z taken at the mid-depth of each stated sublayer. The I_z diagram rises from I_zb at the base to I_zp at depth D_p below it and falls to zero at depth D_I; I_zb = 0.1, D_p = B/2 and D_I = 2B for a square (L/B = 1), and 0.2, B and 4B at L/B = 10, each linear in L/B between. I_zp = 0.5 + 0.1√(Δp/σ′_vp), with σ′_vp the effective overburden at depth D_p below the base. C1 = 1 − 0.5σ′_v0/Δp, not less than 0.5, with σ′_v0 the effective overburden at the base; C2 = 1 + 0.2·log10(t/0.1), t in years, so C2 = 1 at the end of construction. The E_s values are correlated moduli: multiply each by the FHWA factor X, 1.25 for a square footing, interpolated linearly in L/B to 1.75 at L/B = 10, so that the strain sum uses X·E_s. Take γ_w = 9.81 kN/m³.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_immediate_mm` | 23.6184 | mm | ±2 % |
| `s_1yr_mm` | 28.3421 | mm | ±2 % |

---
### ST-206-4386b728025e

- Template: `ST-206`; family: `settlement_v02.two_duration_schmertmann`
- Source: published_example

**Problem**

Estimate the settlement pair s_immediate_mm (end of construction) and s_1yr_mm (one year on), mm for the case described below.

Bearing at 1.2 m depth, the square footing spans 2.6 m per side. Uniform sand at 19.5 kN/m3 lies beneath the footing. Sub-layer moduli under the base run the upper 1.3 m at Es = 12.5 MPa, the subsequent 1.3 m at 11 MPa, the subsequent 1.3 m at 20.5 MPa, and the bottom 1.3 m at 15 MPa. The phreatic surface reads 1.2 m below grade. Net of the excavated overburden, the base pressure is 170 kPa. The schedule calls for values at handover and twelve months on. Neglect secondary compression.

Compute the sand's immediate settlement by Schmertmann's method as FHWA gives it: S = C1·C2·Δp·Σ[I_z·h/(X·E_s)], with I_z taken at the mid-depth of each stated sublayer. The I_z diagram rises from I_zb at the base to I_zp at depth D_p below it and falls to zero at depth D_I; I_zb = 0.1, D_p = B/2 and D_I = 2B for a square (L/B = 1), and 0.2, B and 4B at L/B = 10, each linear in L/B between. I_zp = 0.5 + 0.1√(Δp/σ′_vp), with σ′_vp the effective overburden at depth D_p below the base. C1 = 1 − 0.5σ′_v0/Δp, not less than 0.5, with σ′_v0 the effective overburden at the base; C2 = 1 + 0.2·log10(t/0.1), t in years, so C2 = 1 at the end of construction. The E_s values are correlated moduli: multiply each by the FHWA factor X, 1.25 for a square footing, interpolated linearly in L/B to 1.75 at L/B = 10, so that the strain sum uses X·E_s. Take γ_w = 9.81 kN/m³.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_immediate_mm` | 18.5212 | mm | ±2 % |
| `s_1yr_mm` | 22.2254 | mm | ±2 % |

---
### ST-206-724e945f3299

- Template: `ST-206`; family: `settlement_v02.two_duration_schmertmann`
- Source: published_example

**Problem**

The sand body logs a unit weight of 18.5 kN/m3. Es with depth below the base: 19 MPa through the upper 1 m, then 23.5 MPa over the subsequent 1 m, then 15.5 MPa across the subsequent 1 m, then 15 MPa through the subsequent 1 m. The footing transmits a net bearing pressure of 250 kPa. Completion and the first anniversary both need settlement figures. Piezometers put the water table at 1.1 m depth. Set 1.6 m into the ground, the footing measures 2 m square.

Determine the settlement s_immediate_mm at the end of construction and s_1yr_mm one year after it, both in mm. Neglect secondary compression.

Compute the sand's immediate settlement by Schmertmann's method as FHWA gives it: S = C1·C2·Δp·Σ[I_z·h/(X·E_s)], with I_z taken at the mid-depth of each stated sublayer. The I_z diagram rises from I_zb at the base to I_zp at depth D_p below it and falls to zero at depth D_I; I_zb = 0.1, D_p = B/2 and D_I = 2B for a square (L/B = 1), and 0.2, B and 4B at L/B = 10, each linear in L/B between. I_zp = 0.5 + 0.1√(Δp/σ′_vp), with σ′_vp the effective overburden at depth D_p below the base. C1 = 1 − 0.5σ′_v0/Δp, not less than 0.5, with σ′_v0 the effective overburden at the base; C2 = 1 + 0.2·log10(t/0.1), t in years, so C2 = 1 at the end of construction. The E_s values are correlated moduli: multiply each by the FHWA factor X, 1.25 for a square footing, interpolated linearly in L/B to 1.75 at L/B = 10, so that the strain sum uses X·E_s. Take γ_w = 9.81 kN/m³.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_immediate_mm` | 15.966 | mm | ±2 % |
| `s_1yr_mm` | 19.1592 | mm | ±2 % |

---
### ST-206-a1b97d1e44dd

- Template: `ST-206`; family: `settlement_v02.two_duration_schmertmann`
- Source: published_example

**Problem**

The granular deposit weighs 18 kN/m3. The moduli stack up below the base as the upper 1.08 m at Es = 16 MPa, the subsequent 1.08 m at 24 MPa, the subsequent 1.08 m at 8 MPa, and the bottom 1.08 m at 20.5 MPa. The base carries 210 kPa net. Estimates are wanted when construction finishes and again at one year. At 1.2 m down, the borings met water. Founding depth 1 m; plan 1.8 by 5.04 m.

Determine the settlement pair s_immediate_mm (end of construction) and s_1yr_mm (one year on), mm. Neglect secondary compression.

Compute the sand's immediate settlement by Schmertmann's method as FHWA gives it: S = C1·C2·Δp·Σ[I_z·h/(X·E_s)], with I_z taken at the mid-depth of each stated sublayer. The I_z diagram rises from I_zb at the base to I_zp at depth D_p below it and falls to zero at depth D_I; I_zb = 0.1, D_p = B/2 and D_I = 2B for a square (L/B = 1), and 0.2, B and 4B at L/B = 10, each linear in L/B between. I_zp = 0.5 + 0.1√(Δp/σ′_vp), with σ′_vp the effective overburden at depth D_p below the base. C1 = 1 − 0.5σ′_v0/Δp, not less than 0.5, with σ′_v0 the effective overburden at the base; C2 = 1 + 0.2·log10(t/0.1), t in years, so C2 = 1 at the end of construction. The E_s values are correlated moduli: multiply each by the FHWA factor X, 1.25 for a square footing, interpolated linearly in L/B to 1.75 at L/B = 10, so that the strain sum uses X·E_s. Take γ_w = 9.81 kN/m³.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_immediate_mm` | 17.5165 | mm | ±2 % |
| `s_1yr_mm` | 21.0198 | mm | ±2 % |

---
### ST-206-dd42f0f0eca0

- Template: `ST-206`; family: `settlement_v02.two_duration_schmertmann`
- Source: published_example

**Problem**

Sand at 18.5 kN/m3 extends well below the footing. Es varies with depth below the base — 10.5 MPa for the upper 1.2 m; 13.5 MPa for the subsequent 1.2 m; 17.5 MPa for the subsequent 1.2 m; 13 MPa for the bottom 1.2 m. 170 kPa of net bearing pressure reaches the soil. Two epochs govern — the end of construction, then one year after. Site monitoring shows water at 1.2 m depth. The footing is square — 2.4 m each way — with its base 1.2 m down.

Determine s_immediate_mm and s_1yr_mm in mm, for construction end and one year on. Neglect secondary compression.

Compute the sand's immediate settlement by Schmertmann's method as FHWA gives it: S = C1·C2·Δp·Σ[I_z·h/(X·E_s)], with I_z taken at the mid-depth of each stated sublayer. The I_z diagram rises from I_zb at the base to I_zp at depth D_p below it and falls to zero at depth D_I; I_zb = 0.1, D_p = B/2 and D_I = 2B for a square (L/B = 1), and 0.2, B and 4B at L/B = 10, each linear in L/B between. I_zp = 0.5 + 0.1√(Δp/σ′_vp), with σ′_vp the effective overburden at depth D_p below the base. C1 = 1 − 0.5σ′_v0/Δp, not less than 0.5, with σ′_v0 the effective overburden at the base; C2 = 1 + 0.2·log10(t/0.1), t in years, so C2 = 1 at the end of construction. The E_s values are correlated moduli: multiply each by the FHWA factor X, 1.25 for a square footing, interpolated linearly in L/B to 1.75 at L/B = 10, so that the strain sum uses X·E_s. Take γ_w = 9.81 kN/m³.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_immediate_mm` | 17.4723 | mm | ±2 % |
| `s_1yr_mm` | 20.9667 | mm | ±2 % |

---
### ST-206-fb3046d2dba5

- Template: `ST-206`; family: `settlement_v02.two_duration_schmertmann`
- Source: published_example

**Problem**

Borings log a uniform sand of total unit weight 19 kN/m3. Beneath the base the sand grades as the first 1.1 m at Es = 9.5 MPa, the next 1.1 m at 15 MPa, the next 1.1 m at 14.5 MPa, and the final 1.1 m at 12.5 MPa. The bearing surface sees 200 kPa net. Two timestamps apply: works complete, and a year afterwards. Groundwater settles at 1.3 m beneath the surface. A spread footing 2.2 m square carries its base 1 m deep.

Determine the settlement s_immediate_mm at the end of construction and s_1yr_mm one year after it, both in mm. Neglect secondary compression.

Compute the sand's immediate settlement by Schmertmann's method as FHWA gives it: S = C1·C2·Δp·Σ[I_z·h/(X·E_s)], with I_z taken at the mid-depth of each stated sublayer. The I_z diagram rises from I_zb at the base to I_zp at depth D_p below it and falls to zero at depth D_I; I_zb = 0.1, D_p = B/2 and D_I = 2B for a square (L/B = 1), and 0.2, B and 4B at L/B = 10, each linear in L/B between. I_zp = 0.5 + 0.1√(Δp/σ′_vp), with σ′_vp the effective overburden at depth D_p below the base. C1 = 1 − 0.5σ′_v0/Δp, not less than 0.5, with σ′_v0 the effective overburden at the base; C2 = 1 + 0.2·log10(t/0.1), t in years, so C2 = 1 at the end of construction. The E_s values are correlated moduli: multiply each by the FHWA factor X, 1.25 for a square footing, interpolated linearly in L/B to 1.75 at L/B = 10, so that the strain sum uses X·E_s. Take γ_w = 9.81 kN/m³.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_immediate_mm` | 20.4913 | mm | ±2 % |
| `s_1yr_mm` | 24.5896 | mm | ±2 % |

---
### ST-206-fbfa0e0e7507

- Template: `ST-206`; family: `settlement_v02.two_duration_schmertmann`
- Source: published_example

**Problem**

A base 2 m on each edge sits 0.8 m under the surface.

The sand body logs a unit weight of 19.5 kN/m3. Modulus profiling gives 4 sub-layers beneath the base: Es of 11.5 MPa across the upper 1 m, then 24 MPa through the subsequent 1 m, then 21 MPa over the subsequent 1 m, then 11 MPa across the subsequent 1 m. The groundwater level is 1.5 m below ground. The bearing surface sees 190 kPa net. Two epochs govern — the end of construction, then one year after.

Assess the mm values s_immediate_mm (at completion) and s_1yr_mm (a year later). Neglect secondary compression.

Compute the sand's immediate settlement by Schmertmann's method as FHWA gives it: S = C1·C2·Δp·Σ[I_z·h/(X·E_s)], with I_z taken at the mid-depth of each stated sublayer. The I_z diagram rises from I_zb at the base to I_zp at depth D_p below it and falls to zero at depth D_I; I_zb = 0.1, D_p = B/2 and D_I = 2B for a square (L/B = 1), and 0.2, B and 4B at L/B = 10, each linear in L/B between. I_zp = 0.5 + 0.1√(Δp/σ′_vp), with σ′_vp the effective overburden at depth D_p below the base. C1 = 1 − 0.5σ′_v0/Δp, not less than 0.5, with σ′_v0 the effective overburden at the base; C2 = 1 + 0.2·log10(t/0.1), t in years, so C2 = 1 at the end of construction. The E_s values are correlated moduli: multiply each by the FHWA factor X, 1.25 for a square footing, interpolated linearly in L/B to 1.75 at L/B = 10, so that the strain sum uses X·E_s. Take γ_w = 9.81 kN/m³.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_immediate_mm` | 13.3236 | mm | ±2 % |
| `s_1yr_mm` | 15.9883 | mm | ±2 % |

---
### ST-207-1f96040fc998

- Template: `ST-207`; family: `settlement_v02.us_combined_chain`
- Source: published_example

**Problem**

A 4 ft square pad carries its load from 3 ft below the finished surface. Net of excavation relief, 96 kips bears on the footing. The phreatic surface meets the clay at its upper boundary.

Sand of total unit weight 105 pcf sits directly under the footing. Sub-layer moduli under the base run the top 24 in at Es = 110 tsf, the following 36 in at 140 tsf, and the last 36 in at 200 tsf. At 11 ft the sand gives way to NC clay 6 ft thick, of unit weight 100 pcf with Cc = 0.35 and e0 = 1.1, bedrock below. Component-by-component values apply at the close of building work.

Provide in inches, the total settlement s_total_in summing immediate and consolidation parts. Neglect secondary compression.

Compute the sand's immediate settlement by Schmertmann's method as FHWA gives it: S = C1·C2·Δp·Σ[I_z·h/(X·E_s)], with I_z taken at the mid-depth of each stated sublayer. The I_z diagram rises from I_zb at the base to I_zp at depth D_p below it and falls to zero at depth D_I; I_zb = 0.1, D_p = B/2 and D_I = 2B for a square (L/B = 1), and 0.2, B and 4B at L/B = 10, each linear in L/B between. I_zp = 0.5 + 0.1√(Δp/σ′_vp), with σ′_vp the effective overburden at depth D_p below the base. C1 = 1 − 0.5σ′_v0/Δp, not less than 0.5, with σ′_v0 the effective overburden at the base; C2 = 1 + 0.2·log10(t/0.1), t in years, so C2 = 1 at the end of construction. The E_s values are correlated moduli: multiply each by the FHWA factor X, 1.25 for a square footing, interpolated linearly in L/B to 1.75 at L/B = 10, so that the strain sum uses X·E_s. For the consolidation part, treat the clay as one layer, find its stress increase by a 2:1 spread to the clay's mid-depth, and take the ultimate primary consolidation settlement. Take γ_w = 62.4 pcf.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_total_in` | 2.2168 | in | ±2 % |

---
### ST-207-33ab038a6233

- Template: `ST-207`; family: `settlement_v02.us_combined_chain`
- Source: published_example

**Problem**

Estimate the footing's combined settlement s_total_in, immediate and consolidation together, in inches for the case described below.

The square pad (5 ft by 5 ft) is founded 2 ft below the surface. Column action delivers 112 kips net at the base. The boreholes log the founding sand at 105 pcf. Modulus profiling gives 3 sub-layers beneath the base: Es of 120 tsf over the top 30 in, then 90 tsf across the following 45 in, then 160 tsf through the following 45 in. Drilling proves clay from 12 ft: normally consolidated, 5 ft thick, 100 pcf, Cc = 0.5, e0 = 0.95, bedrock beneath. Groundwater coincides with the top of the clay. Each contribution is reported on its own, timed to construction completion. Neglect secondary compression.

Compute the sand's immediate settlement by Schmertmann's method as FHWA gives it: S = C1·C2·Δp·Σ[I_z·h/(X·E_s)], with I_z taken at the mid-depth of each stated sublayer. The I_z diagram rises from I_zb at the base to I_zp at depth D_p below it and falls to zero at depth D_I; I_zb = 0.1, D_p = B/2 and D_I = 2B for a square (L/B = 1), and 0.2, B and 4B at L/B = 10, each linear in L/B between. I_zp = 0.5 + 0.1√(Δp/σ′_vp), with σ′_vp the effective overburden at depth D_p below the base. C1 = 1 − 0.5σ′_v0/Δp, not less than 0.5, with σ′_v0 the effective overburden at the base; C2 = 1 + 0.2·log10(t/0.1), t in years, so C2 = 1 at the end of construction. The E_s values are correlated moduli: multiply each by the FHWA factor X, 1.25 for a square footing, interpolated linearly in L/B to 1.75 at L/B = 10, so that the strain sum uses X·E_s. For the consolidation part, treat the clay as one layer, find its stress increase by a 2:1 spread to the clay's mid-depth, and take the ultimate primary consolidation settlement. Take γ_w = 62.4 pcf.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_total_in` | 2.42572 | in | ±2 % |

---
### ST-207-387d84d9da84

- Template: `ST-207`; family: `settlement_v02.us_combined_chain`
- Source: published_example

**Problem**

The square pad (5 ft by 5 ft) is founded 2 ft below the surface. Column action delivers 125 kips net at the base. Water stands level with the top of the clay bed.

Ground conditions: sand at 110 pcf beneath the base. Modulus profiling gives 3 sub-layers beneath the base: Es of 170 tsf across the top 30 in, then 200 tsf through the following 45 in, then 90 tsf over the following 45 in. Drilling proves clay from 12 ft: normally consolidated, 5 ft thick, 105 pcf, Cc = 0.7, e0 = 0.95, bedrock beneath. Separate values are needed for each component at construction completion.

Provide s_total_in — immediate and consolidation combined — in inch units. Neglect secondary compression.

Compute the sand's immediate settlement by Schmertmann's method as FHWA gives it: S = C1·C2·Δp·Σ[I_z·h/(X·E_s)], with I_z taken at the mid-depth of each stated sublayer. The I_z diagram rises from I_zb at the base to I_zp at depth D_p below it and falls to zero at depth D_I; I_zb = 0.1, D_p = B/2 and D_I = 2B for a square (L/B = 1), and 0.2, B and 4B at L/B = 10, each linear in L/B between. I_zp = 0.5 + 0.1√(Δp/σ′_vp), with σ′_vp the effective overburden at depth D_p below the base. C1 = 1 − 0.5σ′_v0/Δp, not less than 0.5, with σ′_v0 the effective overburden at the base; C2 = 1 + 0.2·log10(t/0.1), t in years, so C2 = 1 at the end of construction. The E_s values are correlated moduli: multiply each by the FHWA factor X, 1.25 for a square footing, interpolated linearly in L/B to 1.75 at L/B = 10, so that the strain sum uses X·E_s. For the consolidation part, treat the clay as one layer, find its stress increase by a 2:1 spread to the clay's mid-depth, and take the ultimate primary consolidation settlement. Take γ_w = 62.4 pcf.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_total_in` | 2.98213 | in | ±2 % |

---
### ST-207-6aad0044e0cf

- Template: `ST-207`; family: `settlement_v02.us_combined_chain`
- Source: published_example

**Problem**

Founding depth 3 ft; plan 5 ft square. 125 kips net arrives from the supported column.

The sand body logs a unit weight of 105 pcf. Working down from the base, the sand's modulus reads 100 tsf across the first 30 in, then 200 tsf through the next 45 in, then 110 tsf over the next 45 in. The sand ends at 13 ft on normally consolidated clay (6 ft thick, 105 pcf, compression index 0.35, e0 1.4) over rock. Water level and clay top share the same elevation. Completion-stage values are wanted for each part.

Assess the footing's overall settlement s_total_in (inches). Neglect secondary compression.

Compute the sand's immediate settlement by Schmertmann's method as FHWA gives it: S = C1·C2·Δp·Σ[I_z·h/(X·E_s)], with I_z taken at the mid-depth of each stated sublayer. The I_z diagram rises from I_zb at the base to I_zp at depth D_p below it and falls to zero at depth D_I; I_zb = 0.1, D_p = B/2 and D_I = 2B for a square (L/B = 1), and 0.2, B and 4B at L/B = 10, each linear in L/B between. I_zp = 0.5 + 0.1√(Δp/σ′_vp), with σ′_vp the effective overburden at depth D_p below the base. C1 = 1 − 0.5σ′_v0/Δp, not less than 0.5, with σ′_v0 the effective overburden at the base; C2 = 1 + 0.2·log10(t/0.1), t in years, so C2 = 1 at the end of construction. The E_s values are correlated moduli: multiply each by the FHWA factor X, 1.25 for a square footing, interpolated linearly in L/B to 1.75 at L/B = 10, so that the strain sum uses X·E_s. For the consolidation part, treat the clay as one layer, find its stress increase by a 2:1 spread to the clay's mid-depth, and take the ultimate primary consolidation settlement. Take γ_w = 62.4 pcf.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_total_in` | 1.72503 | in | ±2 % |

---
### ST-207-72653601d524

- Template: `ST-207`; family: `settlement_v02.us_combined_chain`
- Source: published_example

**Problem**

Embedded 3 ft, the footing runs 5 ft square in plan. The supported column carries 112 kips net of the excavated soil. Water level and clay top share the same elevation.

Sand at 100 pcf extends well below the footing. Modulus profiling gives 3 sub-layers beneath the base: Es of 120 tsf through the first 30 in, then 140 tsf over the next 45 in, then 140 tsf across the next 45 in. Under the sand, from 13 ft to rock, sits 5 ft of NC clay at 110 pcf (Cc 0.8, void ratio 1). Separate values are needed for each component at construction completion.

Provide one total: s_total_in, the summed settlement in inches. Neglect secondary compression.

Compute the sand's immediate settlement by Schmertmann's method as FHWA gives it: S = C1·C2·Δp·Σ[I_z·h/(X·E_s)], with I_z taken at the mid-depth of each stated sublayer. The I_z diagram rises from I_zb at the base to I_zp at depth D_p below it and falls to zero at depth D_I; I_zb = 0.1, D_p = B/2 and D_I = 2B for a square (L/B = 1), and 0.2, B and 4B at L/B = 10, each linear in L/B between. I_zp = 0.5 + 0.1√(Δp/σ′_vp), with σ′_vp the effective overburden at depth D_p below the base. C1 = 1 − 0.5σ′_v0/Δp, not less than 0.5, with σ′_v0 the effective overburden at the base; C2 = 1 + 0.2·log10(t/0.1), t in years, so C2 = 1 at the end of construction. The E_s values are correlated moduli: multiply each by the FHWA factor X, 1.25 for a square footing, interpolated linearly in L/B to 1.75 at L/B = 10, so that the strain sum uses X·E_s. For the consolidation part, treat the clay as one layer, find its stress increase by a 2:1 spread to the clay's mid-depth, and take the ultimate primary consolidation settlement. Take γ_w = 62.4 pcf.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_total_in` | 3.01901 | in | ±2 % |

---
### ST-207-c20db89d3d16

- Template: `ST-207`; family: `settlement_v02.us_combined_chain`
- Source: published_example

**Problem**

Estimate the sum of immediate and consolidation settlement, s_total_in, in inches for the case described below.

Embedded 2 ft, the footing runs 5 ft square in plan. Loading tallies to 125 kips net at column base. The profile is sand weighing 100 pcf throughout. Sub-layer moduli under the base run the upper 30 in at Es = 90 tsf, the subsequent 45 in at 200 tsf, and the bottom 45 in at 170 tsf. The sand ends at 12 ft on normally consolidated clay (5 ft thick, 105 pcf, compression index 0.25, e0 1.3) over rock. The water table lies precisely at the sand-clay contact. Completion-stage values are wanted for each part. Neglect secondary compression.

Compute the sand's immediate settlement by Schmertmann's method as FHWA gives it: S = C1·C2·Δp·Σ[I_z·h/(X·E_s)], with I_z taken at the mid-depth of each stated sublayer. The I_z diagram rises from I_zb at the base to I_zp at depth D_p below it and falls to zero at depth D_I; I_zb = 0.1, D_p = B/2 and D_I = 2B for a square (L/B = 1), and 0.2, B and 4B at L/B = 10, each linear in L/B between. I_zp = 0.5 + 0.1√(Δp/σ′_vp), with σ′_vp the effective overburden at depth D_p below the base. C1 = 1 − 0.5σ′_v0/Δp, not less than 0.5, with σ′_v0 the effective overburden at the base; C2 = 1 + 0.2·log10(t/0.1), t in years, so C2 = 1 at the end of construction. The E_s values are correlated moduli: multiply each by the FHWA factor X, 1.25 for a square footing, interpolated linearly in L/B to 1.75 at L/B = 10, so that the strain sum uses X·E_s. For the consolidation part, treat the clay as one layer, find its stress increase by a 2:1 spread to the clay's mid-depth, and take the ultimate primary consolidation settlement. Take γ_w = 62.4 pcf.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_total_in` | 1.45862 | in | ±2 % |

---
### ST-207-e42a8c0360e5

- Template: `ST-207`; family: `settlement_v02.us_combined_chain`
- Source: published_example

**Problem**

A base 5 ft on each edge sits 2 ft under the surface. The supported column carries 125 kips net of the excavated soil. Below the sand, the clay is fully submerged; the water table is at its top.

The granular deposit weighs 105 pcf. CPT interpretation assigns the first 30 in at Es = 150 tsf, the next 45 in at 130 tsf, and the final 45 in at 90 tsf, counting down from the base. From the 12 ft mark down to bedrock, NC clay persists for 6 ft at 100 pcf, Cc 0.7, e0 1.3. Completion-stage values are wanted for each part.

Provide the footing's combined settlement s_total_in, immediate and consolidation together, in inches. Neglect secondary compression.

Compute the sand's immediate settlement by Schmertmann's method as FHWA gives it: S = C1·C2·Δp·Σ[I_z·h/(X·E_s)], with I_z taken at the mid-depth of each stated sublayer. The I_z diagram rises from I_zb at the base to I_zp at depth D_p below it and falls to zero at depth D_I; I_zb = 0.1, D_p = B/2 and D_I = 2B for a square (L/B = 1), and 0.2, B and 4B at L/B = 10, each linear in L/B between. I_zp = 0.5 + 0.1√(Δp/σ′_vp), with σ′_vp the effective overburden at depth D_p below the base. C1 = 1 − 0.5σ′_v0/Δp, not less than 0.5, with σ′_v0 the effective overburden at the base; C2 = 1 + 0.2·log10(t/0.1), t in years, so C2 = 1 at the end of construction. The E_s values are correlated moduli: multiply each by the FHWA factor X, 1.25 for a square footing, interpolated linearly in L/B to 1.75 at L/B = 10, so that the strain sum uses X·E_s. For the consolidation part, treat the clay as one layer, find its stress increase by a 2:1 spread to the clay's mid-depth, and take the ultimate primary consolidation settlement. Take γ_w = 62.4 pcf.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_total_in` | 3.15966 | in | ±2 % |

---
### ST-207-e70badaf2d04

- Template: `ST-207`; family: `settlement_v02.us_combined_chain`
- Source: published_example

**Problem**

The site is sand throughout, weighing 105 pcf. In the sand below founding level, the correlated Es reads 170 tsf across the first 30 in, then 110 tsf through the next 45 in, then 90 tsf over the next 45 in. Rock underlies 6 ft of NC clay (100 pcf, compression index 0.25, void ratio 1.4) whose top is 12 ft deep. Component-by-component values apply at the close of building work. The sand-clay interface marks the water table. Set 2 ft into the ground, the footing measures 5 ft square. A net axial load of 150 kips reaches the base of the footing.

Determine s_total_in — immediate and consolidation combined — in inch units. Neglect secondary compression.

Compute the sand's immediate settlement by Schmertmann's method as FHWA gives it: S = C1·C2·Δp·Σ[I_z·h/(X·E_s)], with I_z taken at the mid-depth of each stated sublayer. The I_z diagram rises from I_zb at the base to I_zp at depth D_p below it and falls to zero at depth D_I; I_zb = 0.1, D_p = B/2 and D_I = 2B for a square (L/B = 1), and 0.2, B and 4B at L/B = 10, each linear in L/B between. I_zp = 0.5 + 0.1√(Δp/σ′_vp), with σ′_vp the effective overburden at depth D_p below the base. C1 = 1 − 0.5σ′_v0/Δp, not less than 0.5, with σ′_v0 the effective overburden at the base; C2 = 1 + 0.2·log10(t/0.1), t in years, so C2 = 1 at the end of construction. The E_s values are correlated moduli: multiply each by the FHWA factor X, 1.25 for a square footing, interpolated linearly in L/B to 1.75 at L/B = 10, so that the strain sum uses X·E_s. For the consolidation part, treat the clay as one layer, find its stress increase by a 2:1 spread to the clay's mid-depth, and take the ultimate primary consolidation settlement. Take γ_w = 62.4 pcf.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_total_in` | 2.0175 | in | ±2 % |

---
### ST-207-e77a5f9aa25b

- Template: `ST-207`; family: `settlement_v02.us_combined_chain`
- Source: published_example

**Problem**

A spread footing 4 ft square carries its base 2 ft deep. Net column load on the footing: 96 kips.

The sand body logs a unit weight of 105 pcf. Working down from the base, the sand's modulus reads 180 tsf through the upper 24 in, then 130 tsf over the subsequent 36 in, then 170 tsf across the subsequent 36 in. NC clay — 5 ft of it, 105 pcf, Cc 0.4, e0 1.15 — begins 10 ft down and ends on rock. Water level and clay top share the same elevation. Evaluate each component at the close of construction.

Assess the sum of immediate and consolidation settlement, s_total_in, in inches. Neglect secondary compression.

Compute the sand's immediate settlement by Schmertmann's method as FHWA gives it: S = C1·C2·Δp·Σ[I_z·h/(X·E_s)], with I_z taken at the mid-depth of each stated sublayer. The I_z diagram rises from I_zb at the base to I_zp at depth D_p below it and falls to zero at depth D_I; I_zb = 0.1, D_p = B/2 and D_I = 2B for a square (L/B = 1), and 0.2, B and 4B at L/B = 10, each linear in L/B between. I_zp = 0.5 + 0.1√(Δp/σ′_vp), with σ′_vp the effective overburden at depth D_p below the base. C1 = 1 − 0.5σ′_v0/Δp, not less than 0.5, with σ′_v0 the effective overburden at the base; C2 = 1 + 0.2·log10(t/0.1), t in years, so C2 = 1 at the end of construction. The E_s values are correlated moduli: multiply each by the FHWA factor X, 1.25 for a square footing, interpolated linearly in L/B to 1.75 at L/B = 10, so that the strain sum uses X·E_s. For the consolidation part, treat the clay as one layer, find its stress increase by a 2:1 spread to the clay's mid-depth, and take the ultimate primary consolidation settlement. Take γ_w = 62.4 pcf.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_total_in` | 2.30651 | in | ±2 % |

---
### ST-208-00a8fb5e7084

- Template: `ST-208`; family: `settlement_v02.two_criteria_verdict`
- Source: published_example

**Problem**

Estimate the settlement figure s_immediate_mm (mm) and a verdict covering both limits for the case described below.

Founding depth 1 m; plan 2.4 m square. Loading imposes 170.46 kPa of net pressure. Sand at 18.5 kN/m3 extends well below the footing. Cone soundings resolve the sand below the base into 3 bands: Es = 9 MPa across the first 1.2 m, then 7 MPa through the next 1.8 m, then 11.5 MPa over the next 1.8 m. The explored profile is dry. 40 mm marks the settlement ceiling. Next door the footing reads 17.5 mm of settlement; the frame limit is 15 mm differential. Gradations centre on D50 = 0.28 mm at a relative density near 53 percent. The relevant instant is construction handover. Neglect secondary compression.

Compute the sand's immediate settlement by Schmertmann's method as FHWA gives it: S = C1·C2·Δp·Σ[I_z·h/(X·E_s)], with I_z taken at the mid-depth of each stated sublayer. The I_z diagram rises from I_zb at the base to I_zp at depth D_p below it and falls to zero at depth D_I; I_zb = 0.1, D_p = B/2 and D_I = 2B for a square (L/B = 1), and 0.2, B and 4B at L/B = 10, each linear in L/B between. I_zp = 0.5 + 0.1√(Δp/σ′_vp), with σ′_vp the effective overburden at depth D_p below the base. C1 = 1 − 0.5σ′_v0/Δp, not less than 0.5, with σ′_v0 the effective overburden at the base; C2 = 1 + 0.2·log10(t/0.1), t in years, so C2 = 1 at the end of construction. The E_s values are correlated moduli: multiply each by the FHWA factor X, 1.25 for a square footing, interpolated linearly in L/B to 1.75 at L/B = 10, so that the strain sum uses X·E_s.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_immediate_mm` | 28.0007 | mm | ±2 % |
| `verdict` | `adequate` | - | exact match |

---
### ST-208-2c59c32d14d7

- Template: `ST-208`; family: `settlement_v02.two_criteria_verdict`
- Source: published_example

**Problem**

A base 2 m on each edge sits 1.4 m under the surface. Base loading nets out at 345.41 kPa. No water table appears in the explored depth.

Borings log a uniform sand of total unit weight 19.5 kN/m3. Es with depth below the base: 9 MPa over the first 1 m, then 14 MPa across the next 1.5 m, then 13.5 MPa through the next 1.5 m. Serviceability allows 50 mm of settlement, no more. With 28 mm measured next door, the allowable differential is 10 mm. Sieve curves put D50 at 0.64 mm with relative density around 66 percent. Only the end-of-construction settlement is of interest.

Provide the immediate settlement s_immediate_mm (mm) with a verdict across the two stated criteria. Neglect secondary compression.

Compute the sand's immediate settlement by Schmertmann's method as FHWA gives it: S = C1·C2·Δp·Σ[I_z·h/(X·E_s)], with I_z taken at the mid-depth of each stated sublayer. The I_z diagram rises from I_zb at the base to I_zp at depth D_p below it and falls to zero at depth D_I; I_zb = 0.1, D_p = B/2 and D_I = 2B for a square (L/B = 1), and 0.2, B and 4B at L/B = 10, each linear in L/B between. I_zp = 0.5 + 0.1√(Δp/σ′_vp), with σ′_vp the effective overburden at depth D_p below the base. C1 = 1 − 0.5σ′_v0/Δp, not less than 0.5, with σ′_v0 the effective overburden at the base; C2 = 1 + 0.2·log10(t/0.1), t in years, so C2 = 1 at the end of construction. The E_s values are correlated moduli: multiply each by the FHWA factor X, 1.25 for a square footing, interpolated linearly in L/B to 1.75 at L/B = 10, so that the strain sum uses X·E_s.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_immediate_mm` | 34.9996 | mm | ±2 % |
| `verdict` | `adequate` | - | exact match |

---
### ST-208-48fa9d3c2b04

- Template: `ST-208`; family: `settlement_v02.two_criteria_verdict`
- Source: published_example

**Problem**

A 2 m by 2 m footing sits 1.2 m beneath grade. Loading imposes 352.97 kPa of net pressure. The borings stayed dry to the bottom of the profile.

The founding sand weighs 18 kN/m3 from grade down. Modulus profiling gives 3 sub-layers beneath the base: Es of 15 MPa across the top 1 m, then 12.5 MPa through the following 1.5 m, then 11.5 MPa over the following 1.5 m. The serviceability criterion caps settlement at 50 mm. Relative to the adjacent footing at 14 mm, no more than 15 mm of differential settlement is permitted. The gradation midpoint is 0.28 mm; density sits at 62 percent. The reckoning point is the end of construction.

Provide the computed immediate settlement s_immediate_mm in mm and a pass-or-fail verdict on both criteria. Neglect secondary compression.

Compute the sand's immediate settlement by Schmertmann's method as FHWA gives it: S = C1·C2·Δp·Σ[I_z·h/(X·E_s)], with I_z taken at the mid-depth of each stated sublayer. The I_z diagram rises from I_zb at the base to I_zp at depth D_p below it and falls to zero at depth D_I; I_zb = 0.1, D_p = B/2 and D_I = 2B for a square (L/B = 1), and 0.2, B and 4B at L/B = 10, each linear in L/B between. I_zp = 0.5 + 0.1√(Δp/σ′_vp), with σ′_vp the effective overburden at depth D_p below the base. C1 = 1 − 0.5σ′_v0/Δp, not less than 0.5, with σ′_v0 the effective overburden at the base; C2 = 1 + 0.2·log10(t/0.1), t in years, so C2 = 1 at the end of construction. The E_s values are correlated moduli: multiply each by the FHWA factor X, 1.25 for a square footing, interpolated linearly in L/B to 1.75 at L/B = 10, so that the strain sum uses X·E_s.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_immediate_mm` | 35.0002 | mm | ±2 % |
| `verdict` | `not adequate` | - | exact match |

---
### ST-208-6e41cf8e88ce

- Template: `ST-208`; family: `settlement_v02.two_criteria_verdict`
- Source: published_example

**Problem**

The footing is square — 2.2 m each way — with its base 1.2 m down. Service loading places a net 310.25 kPa on the bearing plane.

The site is sand throughout, weighing 20 kN/m3. Sub-layer moduli under the base run the upper 1.1 m at Es = 6 MPa, the subsequent 1.65 m at 12.5 MPa, and the bottom 1.65 m at 13 MPa. No phreatic surface was recorded by the borings. Total settlement must not exceed 50 mm. Differential movement against the neighbouring footing (28.5 mm recorded) is limited to 10 mm. A 0.46 mm median grain size accompanies roughly 59 percent relative density. Only the end-of-construction settlement is of interest.

Assess the immediate settlement s_immediate_mm (mm) with a verdict across the two stated criteria. Neglect secondary compression.

Compute the sand's immediate settlement by Schmertmann's method as FHWA gives it: S = C1·C2·Δp·Σ[I_z·h/(X·E_s)], with I_z taken at the mid-depth of each stated sublayer. The I_z diagram rises from I_zb at the base to I_zp at depth D_p below it and falls to zero at depth D_I; I_zb = 0.1, D_p = B/2 and D_I = 2B for a square (L/B = 1), and 0.2, B and 4B at L/B = 10, each linear in L/B between. I_zp = 0.5 + 0.1√(Δp/σ′_vp), with σ′_vp the effective overburden at depth D_p below the base. C1 = 1 − 0.5σ′_v0/Δp, not less than 0.5, with σ′_v0 the effective overburden at the base; C2 = 1 + 0.2·log10(t/0.1), t in years, so C2 = 1 at the end of construction. The E_s values are correlated moduli: multiply each by the FHWA factor X, 1.25 for a square footing, interpolated linearly in L/B to 1.75 at L/B = 10, so that the strain sum uses X·E_s.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_immediate_mm` | 42.5001 | mm | ±2 % |
| `verdict` | `not adequate` | - | exact match |

---
### ST-208-808860031a21

- Template: `ST-208`; family: `settlement_v02.two_criteria_verdict`
- Source: published_example

**Problem**

The footing is square — 2.6 m each way — with its base 1 m down. Loading imposes 278.82 kPa of net pressure.

The founding sand weighs 19 kN/m3 from grade down. CPT interpretation assigns the upper 1.3 m at Es = 6.5 MPa, the subsequent 1.95 m at 15 MPa, and the bottom 1.95 m at 9.5 MPa, counting down from the base. The water table lies beyond the depth of interest. The project brief limits settlement to 50 mm. With 18.5 mm measured next door, the allowable differential is 15 mm. Grain-size testing places D50 at 0.28 mm and Dr close to 56 percent. Settlement is checked as of construction completion.

Assess mm of immediate settlement as s_immediate_mm, then the dual-criteria verdict. Neglect secondary compression.

Compute the sand's immediate settlement by Schmertmann's method as FHWA gives it: S = C1·C2·Δp·Σ[I_z·h/(X·E_s)], with I_z taken at the mid-depth of each stated sublayer. The I_z diagram rises from I_zb at the base to I_zp at depth D_p below it and falls to zero at depth D_I; I_zb = 0.1, D_p = B/2 and D_I = 2B for a square (L/B = 1), and 0.2, B and 4B at L/B = 10, each linear in L/B between. I_zp = 0.5 + 0.1√(Δp/σ′_vp), with σ′_vp the effective overburden at depth D_p below the base. C1 = 1 − 0.5σ′_v0/Δp, not less than 0.5, with σ′_v0 the effective overburden at the base; C2 = 1 + 0.2·log10(t/0.1), t in years, so C2 = 1 at the end of construction. The E_s values are correlated moduli: multiply each by the FHWA factor X, 1.25 for a square footing, interpolated linearly in L/B to 1.75 at L/B = 10, so that the strain sum uses X·E_s.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_immediate_mm` | 42.5002 | mm | ±2 % |
| `verdict` | `not adequate` | - | exact match |

---
### ST-208-a3da776defdb

- Template: `ST-208`; family: `settlement_v02.two_criteria_verdict`
- Source: published_example

**Problem**

The pad is square at 2.6 m and rests 1.4 m below ground. A net pressure of 280.51 kPa acts at base level. The holes were dry at completion.

The granular deposit weighs 18.5 kN/m3. Working down from the base, the sand's modulus reads 11 MPa over the upper 1.3 m, then 13.5 MPa across the subsequent 1.95 m, then 10.5 MPa through the subsequent 1.95 m. Movement beyond 50 mm is unacceptable to the structure. With 24.5 mm measured next door, the allowable differential is 15 mm. Grain-size testing places D50 at 0.28 mm and Dr close to 59 percent. Settlement is checked as of construction completion.

Provide s_immediate_mm, the immediate settlement in mm, plus a verdict spanning both criteria. Neglect secondary compression.

Compute the sand's immediate settlement by Schmertmann's method as FHWA gives it: S = C1·C2·Δp·Σ[I_z·h/(X·E_s)], with I_z taken at the mid-depth of each stated sublayer. The I_z diagram rises from I_zb at the base to I_zp at depth D_p below it and falls to zero at depth D_I; I_zb = 0.1, D_p = B/2 and D_I = 2B for a square (L/B = 1), and 0.2, B and 4B at L/B = 10, each linear in L/B between. I_zp = 0.5 + 0.1√(Δp/σ′_vp), with σ′_vp the effective overburden at depth D_p below the base. C1 = 1 − 0.5σ′_v0/Δp, not less than 0.5, with σ′_v0 the effective overburden at the base; C2 = 1 + 0.2·log10(t/0.1), t in years, so C2 = 1 at the end of construction. The E_s values are correlated moduli: multiply each by the FHWA factor X, 1.25 for a square footing, interpolated linearly in L/B to 1.75 at L/B = 10, so that the strain sum uses X·E_s.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_immediate_mm` | 34.9998 | mm | ±2 % |
| `verdict` | `adequate` | - | exact match |

---
### ST-208-c01ca9b9f102

- Template: `ST-208`; family: `settlement_v02.two_criteria_verdict`
- Source: published_example

**Problem**

Estimate the computed immediate settlement s_immediate_mm in mm and a pass-or-fail verdict on both criteria for the case described below.

Embedded 0.8 m, the footing runs 2.2 m square in plan. A net pressure of 245.99 kPa acts at base level. Ground conditions: sand at 18 kN/m3 beneath the base. In the sand below founding level, the correlated Es reads 6.5 MPa through the upper 1.1 m, then 11.5 MPa over the subsequent 1.65 m, then 14.5 MPa across the subsequent 1.65 m. Water was not met before exploration stopped. The structure tolerates a total settlement of 40 mm. The neighbour's settlement is 18 mm, and 10 mm is the differential ceiling. Sieve curves put D50 at 0.64 mm with relative density around 63 percent. Timing: the end of construction. Neglect secondary compression.

Compute the sand's immediate settlement by Schmertmann's method as FHWA gives it: S = C1·C2·Δp·Σ[I_z·h/(X·E_s)], with I_z taken at the mid-depth of each stated sublayer. The I_z diagram rises from I_zb at the base to I_zp at depth D_p below it and falls to zero at depth D_I; I_zb = 0.1, D_p = B/2 and D_I = 2B for a square (L/B = 1), and 0.2, B and 4B at L/B = 10, each linear in L/B between. I_zp = 0.5 + 0.1√(Δp/σ′_vp), with σ′_vp the effective overburden at depth D_p below the base. C1 = 1 − 0.5σ′_v0/Δp, not less than 0.5, with σ′_v0 the effective overburden at the base; C2 = 1 + 0.2·log10(t/0.1), t in years, so C2 = 1 at the end of construction. The E_s values are correlated moduli: multiply each by the FHWA factor X, 1.25 for a square footing, interpolated linearly in L/B to 1.75 at L/B = 10, so that the strain sum uses X·E_s.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_immediate_mm` | 33.9999 | mm | ±2 % |
| `verdict` | `not adequate` | - | exact match |

---
### ST-208-ef1fbedab838

- Template: `ST-208`; family: `settlement_v02.two_criteria_verdict`
- Source: published_example

**Problem**

The site is sand throughout, weighing 18.5 kN/m3. Sub-layer moduli under the base run the first 1.1 m at Es = 9.5 MPa, the next 1.65 m at 11 MPa, and the final 1.65 m at 13.5 MPa. The structure tolerates a total settlement of 40 mm. Relative to the adjacent footing at 42 mm, no more than 15 mm of differential settlement is permitted. Sieve curves put D50 at 0.58 mm with relative density around 63 percent. Construction completion defines the evaluation time. No groundwater was met within the depth of exploration. The footing is square — 2.2 m each way — with its base 1.2 m down. The base carries 373.06 kPa net.

Determine the settlement figure s_immediate_mm (mm) and a verdict covering both limits. Neglect secondary compression.

Compute the sand's immediate settlement by Schmertmann's method as FHWA gives it: S = C1·C2·Δp·Σ[I_z·h/(X·E_s)], with I_z taken at the mid-depth of each stated sublayer. The I_z diagram rises from I_zb at the base to I_zp at depth D_p below it and falls to zero at depth D_I; I_zb = 0.1, D_p = B/2 and D_I = 2B for a square (L/B = 1), and 0.2, B and 4B at L/B = 10, each linear in L/B between. I_zp = 0.5 + 0.1√(Δp/σ′_vp), with σ′_vp the effective overburden at depth D_p below the base. C1 = 1 − 0.5σ′_v0/Δp, not less than 0.5, with σ′_v0 the effective overburden at the base; C2 = 1 + 0.2·log10(t/0.1), t in years, so C2 = 1 at the end of construction. The E_s values are correlated moduli: multiply each by the FHWA factor X, 1.25 for a square footing, interpolated linearly in L/B to 1.75 at L/B = 10, so that the strain sum uses X·E_s.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_immediate_mm` | 48.0006 | mm | ±2 % |
| `verdict` | `not adequate` | - | exact match |

---
### ST-208-f4995ae34fcf

- Template: `ST-208`; family: `settlement_v02.two_criteria_verdict`
- Source: published_example

**Problem**

The site is sand throughout, weighing 18.5 kN/m3. Es varies with depth below the base — 8 MPa for the top 1 m; 10 MPa for the following 1.5 m; 14 MPa for the last 1.5 m. The project brief limits settlement to 50 mm. Next door the footing reads 32 mm of settlement; the frame limit is 15 mm differential. Sieve curves put D50 at 0.28 mm with relative density around 57 percent. Evaluation occurs once the works are complete. No water table appears in the explored depth. The pad is square at 2 m and rests 1.6 m below ground. The base carries 344.48 kPa net.

Determine s_immediate_mm in mm alongside the two-criteria verdict. Neglect secondary compression.

Compute the sand's immediate settlement by Schmertmann's method as FHWA gives it: S = C1·C2·Δp·Σ[I_z·h/(X·E_s)], with I_z taken at the mid-depth of each stated sublayer. The I_z diagram rises from I_zb at the base to I_zp at depth D_p below it and falls to zero at depth D_I; I_zb = 0.1, D_p = B/2 and D_I = 2B for a square (L/B = 1), and 0.2, B and 4B at L/B = 10, each linear in L/B between. I_zp = 0.5 + 0.1√(Δp/σ′_vp), with σ′_vp the effective overburden at depth D_p below the base. C1 = 1 − 0.5σ′_v0/Δp, not less than 0.5, with σ′_v0 the effective overburden at the base; C2 = 1 + 0.2·log10(t/0.1), t in years, so C2 = 1 at the end of construction. The E_s values are correlated moduli: multiply each by the FHWA factor X, 1.25 for a square footing, interpolated linearly in L/B to 1.75 at L/B = 10, so that the strain sum uses X·E_s.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_immediate_mm` | 42.5007 | mm | ±2 % |
| `verdict` | `adequate` | - | exact match |

---
### T4P-ST-01-058126ae0dc2

- Template: `T4P-ST-01`; family: `v04_public.shallow_settlement.clay_footing_width`
- Source: dual_implementation

**Problem**

Column reaction 430 kN. Footing: square, founded at 1.7 m, first sized at 2.2 m per side, backfill replaced above it once poured. The clay (normally consolidated) reaches 10.5 m depth before very firm sand. Its properties: unit weight 17.6 kN/m³ regardless of the water table, C_c of 0.41, e0 of 1.2 in each sublayer, undrained strength ratio 0.27, modulus ratio 290. The phreatic surface lies 1.7 m down, level with the base. The structure tolerates 99 mm of total settlement. Use I0 = 0.86, I1 = 0.6 (held for every width) and A = 0.7.

Use Christian and Carrier's immediate settlement w_i = I0·I1·q_net·B/E_u, q_net = Q/B² (backfill and footing weigh what was dug out) and E_u = K·s_u, with s_u the mean of its values at the base and at depth B below the base. For consolidation take the 2:1 spread of Q to the centres of four equal clay sublayers between the base and the sand, then the Skempton-Bjerrum factor μ = A + α(1 − A) with α at H/B (H the clay below the base, B the width): 0.50 at 0.5, 0.38 at 1, 0.30 at 2, 0.28 at 4 and 0.26 at 10 or more, linear in between; γ_w = 9.81 kN/m³. Neglect secondary compression. Determine B_required, the side length in m that settles 99 mm in total, after w_immediate, w_consolidation and w_total in mm for B = 2.2 m.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `w_immediate` | 33.4655 | mm | ±2 % |
| `w_consolidation` | 150.242 | mm | ±2 % |
| `w_total` | 183.707 | mm | ±2 % |
| `B_required` | 3.98564 | m | ±2 % |

---
### T4P-ST-01-2a1cb5b51dc1

- Template: `T4P-ST-01`; family: `v04_public.shallow_settlement.clay_footing_width`
- Source: dual_implementation

**Problem**

An isolated pad, square in plan, will take 370 kN at a founding depth of 1.5 m. Begin with sides of 3.5 m. After casting, the hole is backfilled. Site investigation: normally consolidated clay to 12 m, then very firm sand. For the clay take γ 18 kN/m³ everywhere, compression index 0.42, void ratio 1.13 uniform with depth, s_u/σ′_v 0.23, and E_u/s_u (K) 450. The water level sits 1.5 m below ground, flush with the founding plane. With A = 0.65, I0 = 0.88 and I1 = 0.56 (unchanged as B varies), the frame can accept 98 mm of total movement.

Take γ_w = 9.81 kN/m³. Compute Christian and Carrier's immediate settlement w_i = I0·I1·q_net·B/E_u, where q_net = Q/B² since the backfill replaces the excavated soil, and E_u = K·s_u, with s_u the mean of its values at the base and at depth B below the base; compress the 2:1 spread of Q to the centres of four equal clay sublayers between the base and the sand and correct by the Skempton-Bjerrum factor μ = A + α(1 − A), α at H/B (H the clay below the base, B the width): 0.50 at 0.5, 0.38 at 1, 0.30 at 2, 0.28 at 4 and 0.26 at 10 or more, linear in between. Neglect secondary compression. Determine the trial width's immediate, consolidation and total settlements (w_immediate, w_consolidation, w_total, mm) and the width B_required (m) whose total settlement is exactly the tolerable value.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `w_immediate` | 12.1779 | mm | ±2 % |
| `w_consolidation` | 88.9204 | mm | ±2 % |
| `w_total` | 101.098 | mm | ±2 % |
| `B_required` | 3.59958 | m | ±2 % |

---
### T4P-ST-01-2d08ea63aca3

- Template: `T4P-ST-01`; family: `v04_public.shallow_settlement.clay_footing_width`
- Source: dual_implementation

**Problem**

Sketch scheme: 380 kN reaches a square spread footing whose base lies 1.9 m beneath the surface. Width to try first, 3.9 m; backfill goes back on top. The ground is a normally consolidated clay from the surface to 7.5 m, resting on very firm sand. Clay: γ = 18.3 kN/m³ above and below the water table, C_c = 0.39, e0 = 1.16 throughout, s_u/σ′_v = 0.24, K = E_u/s_u = 370. Water was struck at 1.9 m, so the clay under the base is submerged. Influence factors I0 = 0.86 and I1 = 0.55 apply to all trial widths; the pore-pressure parameter is A = 0.55; at most 98 mm of total settlement is acceptable.

Method: Christian and Carrier's immediate settlement w_i = I0·I1·q_net·B/E_u; q_net = Q/B², as refill and concrete match the soil taken out; E_u = K·s_u, with s_u the mean of its values at the base and at depth B below the base. The long-term part comes from the 2:1 spread of Q to the centres of four equal clay sublayers between the base and the sand, scaled by the Skempton-Bjerrum factor μ = A + α(1 − A) (α at H/B (H the clay below the base, B the width): 0.50 at 0.5, 0.38 at 1, 0.30 at 2, 0.28 at 4 and 0.26 at 10 or more, linear in between). γ_w = 9.81 kN/m³. Neglect secondary compression. Determine at B = 3.9 m the settlements w_immediate, w_consolidation and w_total, in mm, and then B_required, the width in metres giving exactly 98 mm in total.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `w_immediate` | 10.1119 | mm | ±2 % |
| `w_consolidation` | 55.189 | mm | ±2 % |
| `w_total` | 65.3009 | mm | ±2 % |
| `B_required` | 2.70346 | m | ±2 % |

---
### T4P-ST-01-4ab838e72646

- Template: `T4P-ST-01`; family: `v04_public.shallow_settlement.clay_footing_width`
- Source: dual_implementation

**Problem**

Column reaction 380 kN. Footing: square, founded at 1.5 m, first sized at 3.1 m per side, backfill replaced above it once poured. The ground is a normally consolidated clay from the surface to 10.5 m, resting on very firm sand. Clay: γ = 17.9 kN/m³ above and below the water table, C_c = 0.51, e0 = 1.22 throughout, s_u/σ′_v = 0.28, K = E_u/s_u = 390. The water table stands at founding level, 1.5 m below grade. Settlement limit 117 mm in total. Constants for all widths: I0 0.88, I1 0.53; A = 0.75.

Use Christian and Carrier's immediate settlement w_i = I0·I1·q_net·B/E_u, q_net = Q/B² (backfill and footing weigh what was dug out) and E_u = K·s_u, with s_u the mean of its values at the base and at depth B below the base. For consolidation take the 2:1 spread of Q to the centres of four equal clay sublayers between the base and the sand, then the Skempton-Bjerrum factor μ = A + α(1 − A) with α at H/B (H the clay below the base, B the width): 0.50 at 0.5, 0.38 at 1, 0.30 at 2, 0.28 at 4 and 0.26 at 10 or more, linear in between; γ_w = 9.81 kN/m³. Neglect secondary compression. Determine for the trial width w_immediate, w_consolidation and w_total in mm; then B_required in m, the width that brings w_total to the tolerable settlement.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `w_immediate` | 13.2916 | mm | ±2 % |
| `w_consolidation` | 133.122 | mm | ±2 % |
| `w_total` | 146.414 | mm | ±2 % |
| `B_required` | 3.79723 | m | ±2 % |

---
### T4P-ST-01-5ee77928ee94

- Template: `T4P-ST-01`; family: `v04_public.shallow_settlement.clay_footing_width`
- Source: dual_implementation

**Problem**

The structure tolerates 90 mm of total settlement. Use I0 = 0.86, I1 = 0.74 (held for every width) and A = 0.65. The designer tries a square footing 3.9 m wide at 1.3 m depth under 270 kN; backfill is placed over it.
The water table stands at founding level, 1.3 m below grade. Site investigation: normally consolidated clay to 11 m, then very firm sand. For the clay take γ 18.6 kN/m³ everywhere, compression index 0.33, void ratio 0.97 uniform with depth, s_u/σ′_v 0.26, and E_u/s_u (K) 350.

Immediate part: Christian and Carrier's immediate settlement w_i = I0·I1·q_net·B/E_u with q_net = Q/B², the backfill balancing the soil removed, and E_u = K·s_u, with s_u the mean of its values at the base and at depth B below the base. Consolidation part: the 2:1 spread of Q to the centres of four equal clay sublayers between the base and the sand, multiplied by the Skempton-Bjerrum factor μ = A + α(1 − A), α at H/B (H the clay below the base, B the width): 0.50 at 0.5, 0.38 at 1, 0.30 at 2, 0.28 at 4 and 0.26 at 10 or more, linear in between. Take γ_w = 9.81 kN/m³. Report for the trial width w_immediate, w_consolidation and w_total in mm; then B_required in m, the width that brings w_total to the tolerable settlement. Neglect secondary compression.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `w_immediate` | 11.7172 | mm | ±2 % |
| `w_consolidation` | 52.2393 | mm | ±2 % |
| `w_total` | 63.9565 | mm | ±2 % |
| `B_required` | 2.9018 | m | ±2 % |

---
### T4P-ST-01-814f62afcf1a

- Template: `T4P-ST-01`; family: `v04_public.shallow_settlement.clay_footing_width`
- Source: dual_implementation

**Problem**

Wanted: at B = 3 m the settlements w_immediate, w_consolidation and w_total, in mm, and then B_required, the width in metres giving exactly 103 mm in total.

Preliminary sizing gives a square footing of 3 m for the 300 kN column, set 1.9 m deep, with the excavation backfilled afterwards. The water level sits 1.9 m below ground, flush with the founding plane. Laboratory data for the normally consolidated clay, which ends on very firm sand at 10 m: γ = 17.6 kN/m³ (single value), C_c = 0.5, e0 = 1.02 held constant, s_u/σ′_v = 0.26; E_u/s_u is taken as K = 440. The structure tolerates 103 mm of total settlement. Use I0 = 0.91, I1 = 0.74 (held for every width) and A = 0.6.

Immediate part: Christian and Carrier's immediate settlement w_i = I0·I1·q_net·B/E_u with q_net = Q/B², the backfill balancing the soil removed, and E_u = K·s_u, with s_u the mean of its values at the base and at depth B below the base. Consolidation part: the 2:1 spread of Q to the centres of four equal clay sublayers between the base and the sand, multiplied by the Skempton-Bjerrum factor μ = A + α(1 − A), α at H/B (H the clay below the base, B the width): 0.50 at 0.5, 0.38 at 1, 0.30 at 2, 0.28 at 4 and 0.26 at 10 or more, linear in between. Take γ_w = 9.81 kN/m³. Neglect secondary compression.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `w_immediate` | 13.0446 | mm | ±2 % |
| `w_consolidation` | 93.8189 | mm | ±2 % |
| `w_total` | 106.863 | mm | ±2 % |
| `B_required` | 3.10186 | m | ±2 % |

---
### T4P-ST-01-bd6de1851519

- Template: `T4P-ST-01`; family: `v04_public.shallow_settlement.clay_footing_width`
- Source: dual_implementation

**Problem**

With A = 0.7, I0 = 0.92 and I1 = 0.71 (unchanged as B varies), the frame can accept 111 mm of total movement. Trial design: square pad 2.4 m wide, base at 1.1 m depth, column load 310 kN, backfilled to grade.
The water table stands at founding level, 1.1 m below grade. Borings find normally consolidated clay down to 9 m over very firm sand. Its unit weight is 17.9 kN/m³ (one value above and below the water table), C_c 0.38, e0 0.98 in every sublayer, strength ratio s_u/σ′_v 0.32 and modulus ratio K = E_u/s_u 460.

Immediate part: Christian and Carrier's immediate settlement w_i = I0·I1·q_net·B/E_u with q_net = Q/B², the backfill balancing the soil removed, and E_u = K·s_u, with s_u the mean of its values at the base and at depth B below the base. Consolidation part: the 2:1 spread of Q to the centres of four equal clay sublayers between the base and the sand, multiplied by the Skempton-Bjerrum factor μ = A + α(1 − A), α at H/B (H the clay below the base, B the width): 0.50 at 0.5, 0.38 at 1, 0.30 at 2, 0.28 at 4 and 0.26 at 10 or more, linear in between. Take γ_w = 9.81 kN/m³. Report the trial width's immediate, consolidation and total settlements (w_immediate, w_consolidation, w_total, mm) and the width B_required (m) whose total settlement is exactly the tolerable value. Neglect secondary compression.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `w_immediate` | 19.4971 | mm | ±2 % |
| `w_consolidation` | 134.601 | mm | ±2 % |
| `w_total` | 154.098 | mm | ±2 % |
| `B_required` | 3.28933 | m | ±2 % |

---
### T4P-ST-01-ebe8e7ace9c0

- Template: `T4P-ST-01`; family: `v04_public.shallow_settlement.clay_footing_width`
- Source: dual_implementation

**Problem**

Wanted: the trial width's immediate, consolidation and total settlements (w_immediate, w_consolidation, w_total, mm) and the width B_required (m) whose total settlement is exactly the tolerable value.

For a warehouse column of 350 kN, a square base is proposed 1.7 m down. Start the check with B = 3.5 m; the pit will be refilled with soil. The water table stands at founding level, 1.7 m below grade. Very firm sand lies at 8 m; everything above it is normally consolidated clay with γ = 18.1 kN/m³ on both sides of the water table. Tests give C_c = 0.47, e0 = 0.87 (use it for all sublayers), s_u/σ′_v = 0.3 and K = E_u/s_u = 460. Allowable total settlement: 118 mm. Hold I0 at 0.86 and I1 at 0.59 whatever the width; A = 0.75.

Method: Christian and Carrier's immediate settlement w_i = I0·I1·q_net·B/E_u; q_net = Q/B², as refill and concrete match the soil taken out; E_u = K·s_u, with s_u the mean of its values at the base and at depth B below the base. The long-term part comes from the 2:1 spread of Q to the centres of four equal clay sublayers between the base and the sand, scaled by the Skempton-Bjerrum factor μ = A + α(1 − A) (α at H/B (H the clay below the base, B the width): 0.50 at 0.5, 0.38 at 1, 0.30 at 2, 0.28 at 4 and 0.26 at 10 or more, linear in between). γ_w = 9.81 kN/m³. Neglect secondary compression.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `w_immediate` | 8.12062 | mm | ±2 % |
| `w_consolidation` | 106.396 | mm | ±2 % |
| `w_total` | 114.517 | mm | ±2 % |
| `B_required` | 3.40925 | m | ±2 % |

---
### T4P-ST-01-f9e0dddc2c6f

- Template: `T4P-ST-01`; family: `v04_public.shallow_settlement.clay_footing_width`
- Source: dual_implementation

**Problem**

Borings find normally consolidated clay down to 11.5 m over very firm sand. Its unit weight is 18 kN/m³ (one value above and below the water table), C_c 0.41, e0 1.09 in every sublayer, strength ratio s_u/σ′_v 0.26 and modulus ratio K = E_u/s_u 450. Below 1.3 m, the base level, the clay is under water.

The designer tries a square footing 2.5 m wide at 1.3 m depth under 450 kN; backfill is placed over it. Influence factors I0 = 0.9 and I1 = 0.6 apply to all trial widths; the pore-pressure parameter is A = 0.6; at most 109 mm of total settlement is acceptable.

Neglect secondary compression. Immediate part: Christian and Carrier's immediate settlement w_i = I0·I1·q_net·B/E_u with q_net = Q/B², the backfill balancing the soil removed, and E_u = K·s_u, with s_u the mean of its values at the base and at depth B below the base. Consolidation part: the 2:1 spread of Q to the centres of four equal clay sublayers between the base and the sand, multiplied by the Skempton-Bjerrum factor μ = A + α(1 − A), α at H/B (H the clay below the base, B the width): 0.50 at 0.5, 0.38 at 1, 0.30 at 2, 0.28 at 4 and 0.26 at 10 or more, linear in between. Take γ_w = 9.81 kN/m³. Compute B_required, the side length in m that settles 109 mm in total, after w_immediate, w_consolidation and w_total in mm for B = 2.5 m.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `w_immediate` | 24.6977 | mm | ±2 % |
| `w_consolidation` | 147.543 | mm | ±2 % |
| `w_total` | 172.241 | mm | ±2 % |
| `B_required` | 3.91267 | m | ±2 % |

---
### T4P-ST-02-23e26a4ae3a0

- Template: `T4P-ST-02`; family: `v04_public.shallow_settlement.spt_burland_burbidge`
- Source: dual_implementation

**Problem**

The footing is square, 8.5 ft by 8.5 ft, embedded 2.5 ft and backfilled; it supports 96 tons. Below grade lies 40 ft of loose sand (unit weight 99 pcf) on shale; the SPT log gives N60 = 2.5 ft: 3; 5 ft: 8; 7.5 ft: 8; 10 ft: 7; 12.5 ft: 4; 15 ft: 5; 17.5 ft: 3; 20 ft: 5; 22.5 ft: 10; 25 ft: 7; 27.5 ft: 7; 30 ft: 9; 32.5 ft: 7; 35 ft: 6; 37.5 ft: 8. In the wet season water reaches 2.5 ft, the base level; use that position.

Settlement by Burland and Burbidge's method, w = 0.10·I_c·(q_b − 2σ′_vp/3)/p_A·(B/L_R)^0.7·L_R, I_c = 1.71/N̄^1.4 and z_f0 = L_R·(B/L_R)^0.79, with L_R = 3.281 ft and p_A = 1 tsf; shape, layer-thickness and time factors all equal to 1. Here q_b = Q/B² + γD (backfill and footing weigh γ per unit volume) and σ′_vp = γD. N̄ is the mean of the N60 values recorded from base level down to z_f0 below the base, both ends included. Apply no further blow-count correction; 1 ton = 2000 lb. Neglect secondary compression. Determine settlement in inches of the 8.5 ft base, with the z_influence measured down from the footing base (ft) and N_avg used to get it.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `z_influence` | 6.95989 | ft | ±2 % |
| `N_avg` | 6.33333 | blows/ft | ±2 % |
| `settlement` | 1.35518 | in. | ±2 % |

---
### T4P-ST-02-75690b58e08a

- Template: `T4P-ST-02`; family: `v04_public.shallow_settlement.spt_burland_burbidge`
- Source: dual_implementation

**Problem**

A backfilled square footing (8 ft wide, base 5 ft deep) will receive 80 tons from the column above. Shale is met at 42.5 ft under medium dense sand weighing 120 pcf. SPT results (N60): 2.5 ft: 26; 5 ft: 23; 7.5 ft: 25; 10 ft: 29; 12.5 ft: 28; 15 ft: 30; 17.5 ft: 27; 20 ft: 32; 22.5 ft: 33; 25 ft: 36; 27.5 ft: 36; 30 ft: 32; 32.5 ft: 34; 35 ft: 36; 37.5 ft: 37; 40 ft: 36. Water is taken at the bearing level, 5 ft below grade.

Use Burland and Burbidge's method: w = 0.10·I_c·(q_b − 2σ′_vp/3)/p_A·(B/L_R)^0.7·L_R, I_c = 1.71/N̄^1.4 and z_f0 = L_R·(B/L_R)^0.79, with L_R = 3.281 ft and p_A = 1 tsf, with shape, layer-thickness and time factors all equal to 1. N̄ is the mean of the N60 values recorded from base level down to z_f0 below the base, both ends included. The N60 values are already corrected; use them as listed. Take q_b = Q/B² + γD and σ′_vp = γD; 1 ton = 2000 lb. Neglect secondary compression. Determine how deep the 8 ft footing's influence reaches as z_influence measured down from the footing base (ft), the mean count N_avg over it, and the settlement (in.).

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `z_influence` | 6.63441 | ft | ±2 % |
| `N_avg` | 25.6667 | blows/ft | ±2 % |
| `settlement` | 0.180451 | in. | ±2 % |

---
### T4P-ST-02-855b3ba7f6e4

- Template: `T4P-ST-02`; family: `v04_public.shallow_settlement.spt_burland_burbidge`
- Source: dual_implementation

**Problem**

Wanted: N_avg, z_influence measured down from the footing base in feet, and the predicted settlement of the 11.5 ft footing in inches.

Design data: Q = 56 tons, square base B = 11.5 ft, embedment 5 ft; soil is replaced over the footing after casting. The design water table is at base level. Shale is met at 30 ft under loose sand weighing 111 pcf. SPT results (N60): 2.5 ft: 6; 5 ft: 6; 7.5 ft: 12; 10 ft: 6; 12.5 ft: 7; 15 ft: 7; 17.5 ft: 11; 20 ft: 8; 22.5 ft: 13; 25 ft: 10; 27.5 ft: 13.

Use Burland and Burbidge's method: w = 0.10·I_c·(q_b − 2σ′_vp/3)/p_A·(B/L_R)^0.7·L_R, I_c = 1.71/N̄^1.4 and z_f0 = L_R·(B/L_R)^0.79, with L_R = 3.281 ft and p_A = 1 tsf, with shape, layer-thickness and time factors all equal to 1. N̄ is the mean of the N60 values recorded from base level down to z_f0 below the base, both ends included. The N60 values are already corrected; use them as listed. Take q_b = Q/B² + γD and σ′_vp = γD; 1 ton = 2000 lb. Neglect secondary compression.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `z_influence` | 8.83716 | ft | ±2 % |
| `N_avg` | 7.75 | blows/ft | ±2 % |
| `settlement` | 0.475384 | in. | ±2 % |

---
### T4P-ST-02-8c72d922ca4c

- Template: `T4P-ST-02`; family: `v04_public.shallow_settlement.spt_burland_burbidge`
- Source: dual_implementation

**Problem**

Wanted: the depth of influence, z_influence measured down from the footing base, in ft; the average blow count N_avg; and the footing settlement in inches.

Loads of 64 tons come down one column onto a square pad 8 ft wide founded at 7.5 ft. The pit is backfilled. In the wet season water reaches 7.5 ft, the base level; use that position. Shale is met at 32.5 ft under loose sand weighing 116 pcf. SPT results (N60): 2.5 ft: 12; 5 ft: 10; 7.5 ft: 14; 10 ft: 8; 12.5 ft: 15; 15 ft: 11; 17.5 ft: 9; 20 ft: 11; 22.5 ft: 14; 25 ft: 15; 27.5 ft: 11; 30 ft: 11.

Use Burland and Burbidge's method: w = 0.10·I_c·(q_b − 2σ′_vp/3)/p_A·(B/L_R)^0.7·L_R, I_c = 1.71/N̄^1.4 and z_f0 = L_R·(B/L_R)^0.79, with L_R = 3.281 ft and p_A = 1 tsf, with shape, layer-thickness and time factors all equal to 1. N̄ is the mean of the N60 values recorded from base level down to z_f0 below the base, both ends included. The N60 values are already corrected; use them as listed. Take q_b = Q/B² + γD and σ′_vp = γD; 1 ton = 2000 lb. Neglect secondary compression.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `z_influence` | 6.63441 | ft | ±2 % |
| `N_avg` | 12.3333 | blows/ft | ±2 % |
| `settlement` | 0.427007 | in. | ±2 % |

---
### T4P-ST-02-9d24d411f44c

- Template: `T4P-ST-02`; family: `v04_public.shallow_settlement.spt_burland_burbidge`
- Source: dual_implementation

**Problem**

A boring through 37.5 ft of medium dense sand (124 pcf) ended on shale. Its standard penetration record, depth then N60, reads 2.5 ft: 29; 5 ft: 31; 7.5 ft: 30; 10 ft: 31; 12.5 ft: 30; 15 ft: 35; 17.5 ft: 36; 20 ft: 38; 22.5 ft: 38; 25 ft: 34; 27.5 ft: 41; 30 ft: 38; 32.5 ft: 38; 35 ft: 43. In the wet season water reaches 7.5 ft, the base level; use that position.

The 6.5 ft square footing sits 7.5 ft below finished grade under a column delivering 48 tons; backfill covers it.

Neglect secondary compression. 1 ton = 2000 lb. Apply Burland and Burbidge's method (w = 0.10·I_c·(q_b − 2σ′_vp/3)/p_A·(B/L_R)^0.7·L_R, I_c = 1.71/N̄^1.4 and z_f0 = L_R·(B/L_R)^0.79, with L_R = 3.281 ft and p_A = 1 tsf) with shape, layer-thickness and time factors all equal to 1, q_b = Q/B² + γD and σ′_vp = γD. N̄ is the mean of the N60 values recorded from base level down to z_f0 below the base, both ends included; the listed N60 values are final. Compute settlement in inches of the 6.5 ft base, with the z_influence measured down from the footing base (ft) and N_avg used to get it.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `z_influence` | 5.63071 | ft | ±2 % |
| `N_avg` | 30.3333 | blows/ft | ±2 % |
| `settlement` | 0.11811 | in. | ±2 % |

---
### T4P-ST-02-dbbe52540694

- Template: `T4P-ST-02`; family: `v04_public.shallow_settlement.spt_burland_burbidge`
- Source: dual_implementation

**Problem**

Wanted: z_influence measured down from the footing base (ft), N_avg (blows/ft) and the settlement in inches.

A backfilled square footing (10.5 ft wide, base 5 ft deep) will receive 96 tons from the column above. The design water table is at base level. The site is medium dense sand, γ = 124 pcf, 35 ft thick over shale. N60 by depth: 2.5 ft: 25; 5 ft: 24; 7.5 ft: 29; 10 ft: 27; 12.5 ft: 29; 15 ft: 31; 17.5 ft: 35; 20 ft: 34; 22.5 ft: 37; 25 ft: 33; 27.5 ft: 39; 30 ft: 36; 32.5 ft: 40.

Settlement by Burland and Burbidge's method, w = 0.10·I_c·(q_b − 2σ′_vp/3)/p_A·(B/L_R)^0.7·L_R, I_c = 1.71/N̄^1.4 and z_f0 = L_R·(B/L_R)^0.79, with L_R = 3.281 ft and p_A = 1 tsf; shape, layer-thickness and time factors all equal to 1. Here q_b = Q/B² + γD (backfill and footing weigh γ per unit volume) and σ′_vp = γD. N̄ is the mean of the N60 values recorded from base level down to z_f0 below the base, both ends included. Apply no further blow-count correction; 1 ton = 2000 lb. Neglect secondary compression.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `z_influence` | 8.22434 | ft | ±2 % |
| `N_avg` | 27.25 | blows/ft | ±2 % |
| `settlement` | 0.144842 | in. | ±2 % |

---
### T4P-ST-02-dc534341eff5

- Template: `T4P-ST-02`; family: `v04_public.shallow_settlement.spt_burland_burbidge`
- Source: dual_implementation

**Problem**

The medium dense sand is 30 ft deep, unit weight 113 pcf, with shale beneath. Energy-corrected counts were logged as 2.5 ft: 15; 5 ft: 18; 7.5 ft: 22; 10 ft: 21; 12.5 ft: 19; 15 ft: 19; 17.5 ft: 24; 20 ft: 21; 22.5 ft: 27; 25 ft: 22; 27.5 ft: 25. Assume groundwater stands 2.5 ft down, level with the underside of the footing.

Column load 60 tons, square footing 6.5 ft on a side, founded 2.5 ft down and backfilled.

Neglect secondary compression. Work with Burland and Burbidge's method. w = 0.10·I_c·(q_b − 2σ′_vp/3)/p_A·(B/L_R)^0.7·L_R, I_c = 1.71/N̄^1.4 and z_f0 = L_R·(B/L_R)^0.79, with L_R = 3.281 ft and p_A = 1 tsf. Take shape, layer-thickness and time factors all equal to 1; q_b = Q/B² + γD; σ′_vp = γD; 1 ton = 2000 lb. N̄ is the mean of the N60 values recorded from base level down to z_f0 below the base, both ends included. Do not adjust the counts: they are corrected already. Compute settlement in inches of the 6.5 ft base, with the z_influence measured down from the footing base (ft) and N_avg used to get it.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `z_influence` | 5.63071 | ft | ±2 % |
| `N_avg` | 18.3333 | blows/ft | ±2 % |
| `settlement` | 0.271625 | in. | ±2 % |

---
### T4P-ST-02-ea9d10f5df99

- Template: `T4P-ST-02`; family: `v04_public.shallow_settlement.spt_burland_burbidge`
- Source: dual_implementation

**Problem**

Wanted: z_influence measured down from the footing base (ft), N_avg (blows/ft) and the settlement in inches.

For the column of 100 tons the engineer proposes a square spread footing, 8 ft on each edge, bearing 5 ft below the surface, with backfill above. Water is taken at the bearing level, 5 ft below grade. Subsurface: 42.5 ft of loose sand, γ 115 pcf, then shale. Recorded N60 values — 2.5 ft: 7; 5 ft: 11; 7.5 ft: 10; 10 ft: 8; 12.5 ft: 7; 15 ft: 14; 17.5 ft: 14; 20 ft: 12; 22.5 ft: 11; 25 ft: 9; 27.5 ft: 10; 30 ft: 10; 32.5 ft: 12; 35 ft: 15; 37.5 ft: 13; 40 ft: 14.

Work with Burland and Burbidge's method. w = 0.10·I_c·(q_b − 2σ′_vp/3)/p_A·(B/L_R)^0.7·L_R, I_c = 1.71/N̄^1.4 and z_f0 = L_R·(B/L_R)^0.79, with L_R = 3.281 ft and p_A = 1 tsf. Take shape, layer-thickness and time factors all equal to 1; q_b = Q/B² + γD; σ′_vp = γD; 1 ton = 2000 lb. N̄ is the mean of the N60 values recorded from base level down to z_f0 below the base, both ends included. Do not adjust the counts: they are corrected already. Neglect secondary compression.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `z_influence` | 6.63441 | ft | ±2 % |
| `N_avg` | 9.66667 | blows/ft | ±2 % |
| `settlement` | 0.869814 | in. | ±2 % |

---
### T4P-ST-02-ff94494c0fe7

- Template: `T4P-ST-02`; family: `v04_public.shallow_settlement.spt_burland_burbidge`
- Source: dual_implementation

**Problem**

The footing is square, 7 ft by 7 ft, embedded 2.5 ft and backfilled; it supports 42 tons. Subsurface: 37.5 ft of medium dense sand, γ 122 pcf, then shale. Recorded N60 values — 2.5 ft: 28; 5 ft: 29; 7.5 ft: 25; 10 ft: 30; 12.5 ft: 30; 15 ft: 33; 17.5 ft: 33; 20 ft: 31; 22.5 ft: 34; 25 ft: 37; 27.5 ft: 34; 30 ft: 34; 32.5 ft: 37; 35 ft: 41. The highest expected water table is at 2.5 ft, the founding depth.

Use Burland and Burbidge's method: w = 0.10·I_c·(q_b − 2σ′_vp/3)/p_A·(B/L_R)^0.7·L_R, I_c = 1.71/N̄^1.4 and z_f0 = L_R·(B/L_R)^0.79, with L_R = 3.281 ft and p_A = 1 tsf, with shape, layer-thickness and time factors all equal to 1. N̄ is the mean of the N60 values recorded from base level down to z_f0 below the base, both ends included. The N60 values are already corrected; use them as listed. Take q_b = Q/B² + γD and σ′_vp = γD; 1 ton = 2000 lb. Neglect secondary compression. Determine settlement in inches of the 7 ft base, with the z_influence measured down from the footing base (ft) and N_avg used to get it.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `z_influence` | 5.9702 | ft | ±2 % |
| `N_avg` | 27.3333 | blows/ft | ±2 % |
| `settlement` | 0.101217 | in. | ±2 % |

---
### T4P-ST-03-2793dc3bf5b6

- Template: `T4P-ST-03`; family: `v04_public.shallow_settlement.fill_sublayers_times`
- Source: dual_implementation

**Problem**

The clay below the old ground surface is firm, normally consolidated and 8 m thick, with ρ_sat 1.89 Mg/m³, C_c 0.3 and e0 0.84; dense sand that drains freely lies under it. Free water lies at the base of the fill, on top of the clay.

An industrial platform is built up with 2 m of sandy gravel (ρ 2.1 Mg/m³) over a very wide area. Water passes through it freely. For the clay, c_v = 2.6 m²/yr from the oedometer's root-time fits.

Neglect secondary compression. Take ρ_w = 1.00 Mg/m³ and g = 9.81 m/s². For s_single_layer, the one-layer value takes the overburden at the clay's mid-depth; for s_sublayers use 4 equal sublayers, and each sublayer takes the overburden at its own mid-depth and the same e0 and C_c. Time factors: T = 0.197 at 50 % and T = 0.848 at 90 % average consolidation. Compute s_single_layer and s_sublayers for the 8 m layer, in mm; the years t_50 and t_90 to half and nine-tenths of the consolidation.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_single_layer` | 441.407 | mm | ±2 % |
| `s_sublayers` | 547.9 | mm | ±2 % |
| `t_50` | 1.21231 | yr | ±2 % |
| `t_90` | 5.21846 | yr | ±2 % |

---
### T4P-ST-03-34d8d85aba0a

- Template: `T4P-ST-03`; family: `v04_public.shallow_settlement.fill_sublayers_times`
- Source: dual_implementation

**Problem**

Wanted: s_single_layer and s_sublayers in mm, and the times t_50 and t_90 in years to 50 % and 90 % consolidation.

The level of a large site is lifted 3.5 m with free-draining fill whose density is 2.1 Mg/m³. Piezometers put groundwater at the old surface, under the new fill. Profile: 10 m of normally consolidated soft clay, saturated density 1.69 Mg/m³, compression index 0.62, void ratio 1.51, over dense, free-draining sand. The clay's coefficient of consolidation is 1.1 m²/yr.

Use ρ_w = 1.00 Mg/m³ and g = 9.81 m/s² for unit weights. Then the one-layer value takes the overburden at the clay's mid-depth, and, dividing the clay into 5 slices of equal thickness, each sublayer takes the overburden at its own mid-depth and the same e0 and C_c. Time factors: T = 0.197 at 50 % and T = 0.848 at 90 % average consolidation. Neglect secondary compression.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_single_layer` | 1224.2 | mm | ±2 % |
| `s_sublayers` | 1462.79 | mm | ±2 % |
| `t_50` | 4.47727 | yr | ±2 % |
| `t_90` | 19.2727 | yr | ±2 % |

---
### T4P-ST-03-37da78cad404

- Template: `T4P-ST-03`; family: `v04_public.shallow_settlement.fill_sublayers_times`
- Source: dual_implementation

**Problem**

Original ground: firm normally consolidated clay (1.92 Mg/m³ saturated, C_c 0.31, e0 0.99) for 11 m, then clean dense sand, highly permeable. Groundwater stands at the top of the clay, the original ground level.

The level of a large site is lifted 3.5 m with free-draining fill whose density is 2.05 Mg/m³. The clay's coefficient of consolidation is 2.6 m²/yr.

Neglect secondary compression. Two estimates are needed. In the first, the one-layer value takes the overburden at the clay's mid-depth. In the second the clay is cut into 6 equal parts and each sublayer takes the overburden at its own mid-depth and the same e0 and C_c. Assume ρ_w = 1.00 Mg/m³ and g = 9.81 m/s². Time factors: T = 0.197 at 50 % and T = 0.848 at 90 % average consolidation. Compute the final settlement of the 11 m clay treated whole (s_single_layer, mm) and as 6 slices (s_sublayers, mm), with t_50 and t_90 in years.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_single_layer` | 657.074 | mm | ±2 % |
| `s_sublayers` | 821.611 | mm | ±2 % |
| `t_50` | 2.29202 | yr | ±2 % |
| `t_90` | 9.86615 | yr | ±2 % |

---
### T4P-ST-03-579b72d5e94b

- Template: `T4P-ST-03`; family: `v04_public.shallow_settlement.fill_sublayers_times`
- Source: dual_implementation

**Problem**

For the clay, c_v = 2.6 m²/yr from the oedometer's root-time fits. The level of a large site is lifted 3 m with free-draining fill whose density is 2.05 Mg/m³.
Before filling, water stood at the ground surface, and it stays there. Profile: 9 m of normally consolidated firm clay, saturated density 1.79 Mg/m³, compression index 0.43, void ratio 1.27, over dense, free-draining sand.

Work the settlement twice: the one-layer value takes the overburden at the clay's mid-depth; then split the clay into 6 equal sublayers, where each sublayer takes the overburden at its own mid-depth and the same e0 and C_c. Use ρ_w = 1.00 Mg/m³ and g = 9.81 m/s². Take T = 0.197 at 50 % and T = 0.848 at 90 % average consolidation. Report s_single_layer and s_sublayers for the 9 m layer, in mm; the years t_50 and t_90 to half and nine-tenths of the consolidation. Neglect secondary compression.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_single_layer` | 743.579 | mm | ±2 % |
| `s_sublayers` | 912.121 | mm | ±2 % |
| `t_50` | 1.53433 | yr | ±2 % |
| `t_90` | 6.60462 | yr | ±2 % |

---
### T4P-ST-03-5a29e0d0f02c

- Template: `T4P-ST-03`; family: `v04_public.shallow_settlement.fill_sublayers_times`
- Source: dual_implementation

**Problem**

Consolidation tests on the clay report c_v = 1 m²/yr. Over a large area the ground is raised by 2 m of granular fill (ρ = 2.05 Mg/m³), which drains freely.
Free water lies at the base of the fill, on top of the clay. Below 10 m of soft clay the boring met dense sand that drains freely. The clay is normally consolidated, with C_c = 0.86, e0 = 1.78 and ρ_sat = 1.63 Mg/m³.

Use ρ_w = 1.00 Mg/m³ and g = 9.81 m/s² for unit weights. Then the one-layer value takes the overburden at the clay's mid-depth, and, dividing the clay into 5 slices of equal thickness, each sublayer takes the overburden at its own mid-depth and the same e0 and C_c. Time factors: T = 0.197 at 50 % and T = 0.848 at 90 % average consolidation. Report the final settlement of the 10 m clay treated whole (s_single_layer, mm) and as 5 slices (s_sublayers, mm), with t_50 and t_90 in years. Neglect secondary compression.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_single_layer` | 1119.94 | mm | ±2 % |
| `s_sublayers` | 1398.47 | mm | ±2 % |
| `t_50` | 4.925 | yr | ±2 % |
| `t_90` | 21.2 | yr | ±2 % |

---
### T4P-ST-03-7b2b03df9ce3

- Template: `T4P-ST-03`; family: `v04_public.shallow_settlement.fill_sublayers_times`
- Source: dual_implementation

**Problem**

Its coefficient of consolidation, measured on undisturbed samples, is 1.1 m²/yr. Over a large area the ground is raised by 2 m of granular fill (ρ = 2.05 Mg/m³), which drains freely.
Piezometers put groundwater at the old surface, under the new fill. Under the fill the soft clay is normally consolidated, 10 m deep, and sits on unfissured, impervious shale; oedometer results give C_c = 0.85 and e0 = 1.7, and its saturated density is 1.68 Mg/m³.

Two estimates are needed. In the first, the one-layer value takes the overburden at the clay's mid-depth. In the second the clay is cut into 6 equal parts and each sublayer takes the overburden at its own mid-depth and the same e0 and C_c. Assume ρ_w = 1.00 Mg/m³ and g = 9.81 m/s². In the time calculation, T = 0.197 at 50 % and T = 0.848 at 90 % average consolidation. Report four values: s_single_layer and s_sublayers (mm), then t_50 and t_90 (yr) for 50 % and 90 % consolidation. Neglect secondary compression.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_single_layer` | 1081.65 | mm | ±2 % |
| `s_sublayers` | 1375.38 | mm | ±2 % |
| `t_50` | 17.9091 | yr | ±2 % |
| `t_90` | 77.0909 | yr | ±2 % |

---
### T4P-ST-03-a29a86df437e

- Template: `T4P-ST-03`; family: `v04_public.shallow_settlement.fill_sublayers_times`
- Source: dual_implementation

**Problem**

c_v of the clay, from laboratory tests: 1.1 m²/yr. A broad layer of pervious fill, 2.15 Mg/m³ and 3.5 m thick, is tipped onto the flat site.
The clay is saturated up to its top; the water table is at the original grade. Beneath the original surface is 8 m of soft normally consolidated clay (ρ_sat = 1.73 Mg/m³, C_c = 0.87, e0 = 1.56) lying on massive, watertight shale.

Work the settlement twice: the one-layer value takes the overburden at the clay's mid-depth; then split the clay into 4 equal sublayers, where each sublayer takes the overburden at its own mid-depth and the same e0 and C_c. Use ρ_w = 1.00 Mg/m³ and g = 9.81 m/s². Use the tabulated time factors, T = 0.197 at 50 % and T = 0.848 at 90 % average consolidation. Report how much the 8 m of clay settles by one layer and by 4 sublayers (mm), and how long it takes to reach 50 % and 90 % consolidation (t_50, t_90, yr). Neglect secondary compression.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_single_layer` | 1504.9 | mm | ±2 % |
| `s_sublayers` | 1753.26 | mm | ±2 % |
| `t_50` | 11.4618 | yr | ±2 % |
| `t_90` | 49.3382 | yr | ±2 % |

---
### T4P-ST-03-b67d5f80a622

- Template: `T4P-ST-03`; family: `v04_public.shallow_settlement.fill_sublayers_times`
- Source: dual_implementation

**Problem**

For a new port yard, 3.5 m of crushed-rock fill of density 2 Mg/m³ is spread far beyond the area of interest; it is free-draining. Beneath the original surface is 8 m of firm normally consolidated clay (ρ_sat = 1.83 Mg/m³, C_c = 0.29, e0 = 1.03) lying on unfissured, impervious shale. Before filling, water stood at the ground surface, and it stays there. Time-settlement readings in the laboratory gave c_v of 2.6 m²/yr.

Use ρ_w = 1.00 Mg/m³ and g = 9.81 m/s² for unit weights. Then the one-layer value takes the overburden at the clay's mid-depth, and, dividing the clay into 5 slices of equal thickness, each sublayer takes the overburden at its own mid-depth and the same e0 and C_c. Time factors: T = 0.197 at 50 % and T = 0.848 at 90 % average consolidation. Neglect secondary compression. Determine s_single_layer and s_sublayers in mm, and the times t_50 and t_90 in years to 50 % and 90 % consolidation.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_single_layer` | 562.905 | mm | ±2 % |
| `s_sublayers` | 673.168 | mm | ±2 % |
| `t_50` | 4.84923 | yr | ±2 % |
| `t_90` | 20.8738 | yr | ±2 % |

---
### T4P-ST-03-cbec09850287

- Template: `T4P-ST-03`; family: `v04_public.shallow_settlement.fill_sublayers_times`
- Source: dual_implementation

**Problem**

The clay's coefficient of consolidation is 1 m²/yr. Over a large area the ground is raised by 2 m of granular fill (ρ = 1.9 Mg/m³), which drains freely.
Before filling, water stood at the ground surface, and it stays there. Profile: 7 m of normally consolidated soft clay, saturated density 1.63 Mg/m³, compression index 1.4, void ratio 1.94, over massive, watertight shale.

Work the settlement twice: the one-layer value takes the overburden at the clay's mid-depth; then split the clay into 5 equal sublayers, where each sublayer takes the overburden at its own mid-depth and the same e0 and C_c. Use ρ_w = 1.00 Mg/m³ and g = 9.81 m/s². Use the tabulated time factors, T = 0.197 at 50 % and T = 0.848 at 90 % average consolidation. Report t_50 and t_90 in years, after the settlements s_single_layer and s_sublayers in mm. Neglect secondary compression.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_single_layer` | 1450.35 | mm | ±2 % |
| `s_sublayers` | 1764.18 | mm | ±2 % |
| `t_50` | 9.653 | yr | ±2 % |
| `t_90` | 41.552 | yr | ±2 % |

---
### T4P-ST-04-04e286906e0e

- Template: `T4P-ST-04`; family: `v04_public.shallow_settlement.circular_tank`
- Source: dual_implementation

**Problem**

The top 5.5 m is medium dense sand (γ = 17.6 kN/m³ above the water table, 19.4 kN/m³ below, φ′ = 31°). Under it lies 14 m of soft normally consolidated clay, γ_sat = 16.4 kN/m³, C_c = 0.51, e0 = 1.49, then incompressible rock. The phreatic surface is found at a depth of 2.5 m.

A grain silo pad, circular, 13 m wide and flexible, transfers 55 kPa evenly when loaded.

Neglect secondary compression. Use γ_w = 9.81 kN/m³, the exact Boussinesq stress beneath a uniformly loaded flexible circle (no influence chart), and 10 equal clay sublayers, each taking its stress increase and overburden at its mid-depth; the tank bears directly on the ground surface. Compute two settlements in mm: s_centre at the middle of the tank and s_edge at its perimeter.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_centre` | 207.533 | mm | ±2 % |
| `s_edge` | 131.686 | mm | ±2 % |

---
### T4P-ST-04-15fcad2c6f65

- Template: `T4P-ST-04`; family: `v04_public.shallow_settlement.circular_tank`
- Source: dual_implementation

**Problem**

Full of product, the circular tank (16 m across, flexible base) presses 50 kPa onto the soil. Profile: medium dense sand to 4.5 m with moist unit weight 17.9 kN/m³, saturated 19.4 kN/m³ and friction angle 32°; soft normally consolidated clay 18 m thick (γ_sat 16.1 kN/m³, C_c 1.14, e0 1.9); unyielding rock beneath. Below 2 m the sand is submerged.

Split the clay into 8 equal clay sublayers, each taking its stress increase and overburden at its mid-depth. Stresses: the exact Boussinesq stress beneath a uniformly loaded flexible circle (no influence chart); the tank bears directly on the ground surface. Unit weight of water: γ_w = 9.81 kN/m³. Neglect secondary compression. Determine the consolidation settlement of the clay beneath the tank centre (s_centre) and beneath its rim (s_edge), both in mm.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_centre` | 599.079 | mm | ±2 % |
| `s_edge` | 357.324 | mm | ±2 % |

---
### T4P-ST-04-1a1e0dd64514

- Template: `T4P-ST-04`; family: `v04_public.shallow_settlement.circular_tank`
- Source: dual_implementation

**Problem**

Planned: a flexible-bottomed tank of 16 m diameter whose contents exert 90 kPa uniformly.
Seepage into the boreholes settled at 1.5 m below ground. Soft normally consolidated clay, 16 m thick with γ_sat = 16.9 kN/m³, C_c = 0.75 and e0 = 1.61, rests on rock and is covered by 9.5 m of medium dense sand: γ = 19.3 kN/m³ dry side, 20.2 kN/m³ saturated, φ′ = 34°.

Split the clay into 8 equal clay sublayers, each taking its stress increase and overburden at its mid-depth. Stresses: the exact Boussinesq stress beneath a uniformly loaded flexible circle (no influence chart); the tank bears directly on the ground surface. Unit weight of water: γ_w = 9.81 kN/m³. Report s_centre and s_edge, the clay's consolidation settlement in mm under the centre and under the edge of the tank. Neglect secondary compression.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_centre` | 300.772 | mm | ±2 % |
| `s_edge` | 205.44 | mm | ±2 % |

---
### T4P-ST-04-1ee4d2e189b9

- Template: `T4P-ST-04`; family: `v04_public.shallow_settlement.circular_tank`
- Source: dual_implementation

**Problem**

An oil tank with a flexible floor, 34 m in diameter, applies a uniform 65 kPa when full.
Piezometers put the water table 1.5 m down. The top 8 m is medium dense sand (γ = 19.8 kN/m³ above the water table, 20.6 kN/m³ below, φ′ = 35°). Under it lies 12 m of soft normally consolidated clay, γ_sat = 16 kN/m³, C_c = 0.84, e0 = 1.84, then incompressible rock.

Use γ_w = 9.81 kN/m³, the exact Boussinesq stress beneath a uniformly loaded flexible circle (no influence chart), and 6 equal clay sublayers, each taking its stress increase and overburden at its mid-depth; the tank bears directly on the ground surface. Report the dish of the 34 m floor: consolidation settlement at its centre, s_centre, and at its edge, s_edge (mm). Neglect secondary compression.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_centre` | 479.589 | mm | ±2 % |
| `s_edge` | 252.45 | mm | ±2 % |

---
### T4P-ST-04-354544b419ee

- Template: `T4P-ST-04`; family: `v04_public.shallow_settlement.circular_tank`
- Source: dual_implementation

**Problem**

Profile: medium dense sand to 6.5 m with moist unit weight 20.1 kN/m³, saturated 20.6 kN/m³ and friction angle 36°; soft normally consolidated clay 16 m thick (γ_sat 16.5 kN/m³, C_c 0.84, e0 1.56); unyielding rock beneath. Seepage into the boreholes settled at 3 m below ground.

A flexible-based storage tank of diameter 37 m loads the ground uniformly with 75 kPa.

Neglect secondary compression. Split the clay into 5 equal clay sublayers, each taking its stress increase and overburden at its mid-depth. Stresses: the exact Boussinesq stress beneath a uniformly loaded flexible circle (no influence chart); the tank bears directly on the ground surface. Unit weight of water: γ_w = 9.81 kN/m³. Compute in mm, the clay's final settlement at the tank axis (s_centre) and at its circumference (s_edge).

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_centre` | 764.971 | mm | ±2 % |
| `s_edge` | 402.892 | mm | ±2 % |

---
### T4P-ST-04-5abce4ef2bc5

- Template: `T4P-ST-04`; family: `v04_public.shallow_settlement.circular_tank`
- Source: dual_implementation

**Problem**

Planned: a flexible-bottomed tank of 20 m diameter whose contents exert 100 kPa uniformly. Medium dense sand forms the first 8.5 m (17.4 kN/m³ when moist, 19.6 kN/m³ when saturated; friction angle 31°). The soft clay beneath, normally consolidated and 16 m thick, has C_c = 0.96, e0 = 1.92, γ_sat = 16.1 kN/m³. Unyielding rock follows. Piezometers put the water table 2.5 m down.

Take the exact Boussinesq stress beneath a uniformly loaded flexible circle (no influence chart); the tank bears directly on the ground surface. Divide the clay into 6 equal clay sublayers, each taking its stress increase and overburden at its mid-depth. Use γ_w = 9.81 kN/m³. Neglect secondary compression. Determine two settlements in mm: s_centre at the middle of the tank and s_edge at its perimeter.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_centre` | 573.971 | mm | ±2 % |
| `s_edge` | 359.993 | mm | ±2 % |

---
### T4P-ST-04-7af6b45641e6

- Template: `T4P-ST-04`; family: `v04_public.shallow_settlement.circular_tank`
- Source: dual_implementation

**Problem**

A grain silo pad, circular, 14 m wide and flexible, transfers 85 kPa evenly when loaded. Medium dense sand forms the first 9.5 m (17.9 kN/m³ when moist, 19.6 kN/m³ when saturated; friction angle 32°). The soft clay beneath, normally consolidated and 24 m thick, has C_c = 0.68, e0 = 1.63, γ_sat = 15.9 kN/m³. Unyielding rock follows. Water stands 1 m beneath grade all year.

Assume the tank bears directly on the ground surface and γ_w = 9.81 kN/m³. For each of 8 equal clay sublayers, each taking its stress increase and overburden at its mid-depth, use the exact Boussinesq stress beneath a uniformly loaded flexible circle (no influence chart). Neglect secondary compression. Determine in mm, the clay's final settlement at the tank axis (s_centre) and at its circumference (s_edge).

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_centre` | 264.851 | mm | ±2 % |
| `s_edge` | 194.403 | mm | ±2 % |

---
### T4P-ST-04-819f734d9c6b

- Template: `T4P-ST-04`; family: `v04_public.shallow_settlement.circular_tank`
- Source: dual_implementation

**Problem**

An oil tank with a flexible floor, 37 m in diameter, applies a uniform 95 kPa when full. Medium dense sand forms the first 9.5 m (19.8 kN/m³ when moist, 20.7 kN/m³ when saturated; friction angle 36°). The soft clay beneath, normally consolidated and 12 m thick, has C_c = 0.87, e0 = 1.56, γ_sat = 15.9 kN/m³. Unyielding rock follows. The phreatic surface is found at a depth of 2 m.

Since the tank bears directly on the ground surface, apply the exact Boussinesq stress beneath a uniformly loaded flexible circle (no influence chart) under each point, over 6 equal clay sublayers, each taking its stress increase and overburden at its mid-depth; γ_w = 9.81 kN/m³. Neglect secondary compression. Determine in mm, the clay's final settlement at the tank axis (s_centre) and at its circumference (s_edge).

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_centre` | 662.479 | mm | ±2 % |
| `s_edge` | 355.174 | mm | ±2 % |

---
### T4P-ST-04-8270b59fb42f

- Template: `T4P-ST-04`; family: `v04_public.shallow_settlement.circular_tank`
- Source: dual_implementation

**Problem**

Uniform contact pressure 65 kPa acts over a circle 37 m in diameter beneath a flexible steel tank. Rock lies 27 m down. Above it: 20 m of soft clay (normally consolidated; γ_sat 15.9 kN/m³, C_c 0.86, e0 1.59), and on top 7 m of medium dense sand with φ′ 35°, weighing 19.1 kN/m³ moist and 20.1 kN/m³ saturated. Water stands 2 m beneath grade all year.

Use γ_w = 9.81 kN/m³, the exact Boussinesq stress beneath a uniformly loaded flexible circle (no influence chart), and 8 equal clay sublayers, each taking its stress increase and overburden at its mid-depth; the tank bears directly on the ground surface. Neglect secondary compression. Determine two settlements in mm: s_centre at the middle of the tank and s_edge at its perimeter.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_centre` | 814.884 | mm | ±2 % |
| `s_edge` | 434.853 | mm | ±2 % |

---
### T4P-ST-05-01f4e5be7ab4

- Template: `T4P-ST-05`; family: `v04_public.shallow_settlement.fill_degree_time`
- Source: dual_implementation

**Problem**

Buildings go up after 137 mm of the settlement has happened. c_v of the clay, from laboratory tests: 0.000793 cm²/s. Over many hectares, 2 m of fill with unit weight 20.5 kN/m³ is to be laid in one stage.
Groundwater stands at the old ground level, under the fill. Beneath the site lie three strata: 3.5 m of cemented silt, dense, incompressible and practically watertight at 19.5 kN/m³, firm clay 3 m thick (normally consolidated; C_c 0.53, e0 1.25, γ_sat 17.9 kN/m³), and coarse gravel that drains freely.

Use a year of 365 days and γ_w = 9.81 kN/m³; treat the clay as one layer with its overburden at mid-depth. Take Casagrande and Taylor's approximations to the degree-time relation (U < 60 %: T = π/4 U²; U > 60 %: T = 1.781 − 0.933 log10 of 100 − U%). Report how long (t_target, yr) the ground takes to settle 137 mm, after s_ult in mm and the degree U_target as a fraction. Neglect secondary compression.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_ult` | 195.421 | mm | ±2 % |
| `U_target` | 0.701051 | - | ±2 % |
| `t_target` | 1.45489 | yr | ±2 % |

---
### T4P-ST-05-2a44912a0456

- Template: `T4P-ST-05`; family: `v04_public.shallow_settlement.fill_degree_time`
- Source: dual_implementation

**Problem**

The owner may build once the ground has settled 73 mm. For the clay, c_v = 0.000793 cm²/s from the oedometer's root-time fits. The landscaping scheme raises the ground 3 m using fill of 20.5 kN/m³ over a wide plot.
The whole profile is saturated, with the water table at the original surface. Beneath the site lie three strata: 5.5 m of free-draining, dense clean sand at 19.5 kN/m³, firm clay 3.5 m thick (normally consolidated; C_c 0.36, e0 1.18, γ_sat 18.3 kN/m³), and massive impervious granite.

Here treat the clay as one layer with its overburden at mid-depth, with γ_w = 9.81 kN/m³ and a year of 365 days. Time factor from Casagrande and Taylor's approximations to the degree-time relation; below 60 % T = πU²/4, and above it T = 1.781 − 0.933·log10(100 − U%). Report the ultimate consolidation settlement s_ult in mm, the degree U_target (fraction) it has reached at the target settlement and the time t_target in years. Neglect secondary compression.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_ult` | 161.43 | mm | ±2 % |
| `U_target` | 0.452209 | - | ±2 % |
| `t_target` | 0.786728 | yr | ±2 % |

---
### T4P-ST-05-545f8731e060

- Template: `T4P-ST-05`; family: `v04_public.shallow_settlement.fill_degree_time`
- Source: dual_implementation

**Problem**

Under 4 m of dense cemented silt, practically impermeable and incompressible, saturated unit weight 20 kN/m³, the clay is normally consolidated, 5 m thick, γ_sat 19.6 kN/m³, C_c 0.34, e0 0.84; beneath it is open, water-bearing gravel. The water table is at the original ground surface.

Earthworks will place 2 m of compacted fill, 20 kN/m³, over the whole development. The owner may build once the ground has settled 48 mm. Oedometer tests give c_v = 0.000856 cm²/s for the clay.

Neglect secondary compression. Use a year of 365 days and γ_w = 9.81 kN/m³; treat the clay as one layer with its overburden at mid-depth. Take Casagrande and Taylor's approximations to the degree-time relation (U < 60 %: T = π/4 U²; U > 60 %: T = 1.781 − 0.933 log10 of 100 − U%). Compute s_ult (mm), U_target, the average degree of consolidation at the target settlement as a fraction, and t_target, the years to reach it.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_ult` | 191.878 | mm | ±2 % |
| `U_target` | 0.250159 | - | ±2 % |
| `t_target` | 0.455179 | yr | ±2 % |

---
### T4P-ST-05-76894eeabada

- Template: `T4P-ST-05`; family: `v04_public.shallow_settlement.fill_degree_time`
- Source: dual_implementation

**Problem**

Beneath the site lie three strata: 6 m of dense cemented silt, practically impermeable and incompressible at 20.5 kN/m³, firm clay 2.5 m thick (normally consolidated; C_c 0.38, e0 0.83, γ_sat 17.9 kN/m³), and coarse gravel that drains freely. The ground is saturated from the original surface downward.

A wide fill 1.5 m high (γ = 20 kN/m³) is spread over the site. Buildings go up after 15 mm of the settlement has happened. c_v of the clay, from laboratory tests: 0.000856 cm²/s.

Neglect secondary compression. For the arithmetic, γ_w = 9.81 kN/m³ and a year of 365 days; also treat the clay as one layer with its overburden at mid-depth. Relate T and U by Casagrande and Taylor's approximations to the degree-time relation: T = (π/4)U² for U below 60 %, T = 1.781 − 0.933 log10(100 − U%) above. Compute s_ult (mm), U_target, the average degree of consolidation at the target settlement as a fraction, and t_target, the years to reach it.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_ult` | 76.5064 | mm | ±2 % |
| `U_target` | 0.196062 | - | ±2 % |
| `t_target` | 0.0699 | yr | ±2 % |

---
### T4P-ST-05-7e29f3470b27

- Template: `T4P-ST-05`; family: `v04_public.shallow_settlement.fill_degree_time`
- Source: dual_implementation

**Problem**

The ground is 5.5 m of clean dense sand, highly permeable (γ_sat = 20 kN/m³), then 6 m of firm normally consolidated clay (γ_sat = 18.4 kN/m³, C_c = 0.39, e0 = 0.95) on open, water-bearing gravel. Groundwater is at grade, so all strata below are submerged.

A uniform layer of fill, 1.5 m deep and 19 kN/m³ in unit weight, covers the entire area. Paving can start when the settlement reaches 55 mm. Consolidation tests on the clay report c_v = 0.000824 cm²/s.

Neglect secondary compression. Take γ_w = 9.81 kN/m³, a year of 365 days, and treat the clay as one layer with its overburden at mid-depth. Relate T and U by Casagrande and Taylor's approximations to the degree-time relation: T = (π/4)U² for U below 60 %, T = 1.781 − 0.933 log10(100 − U%) above. Compute the final settlement s_ult (mm), the fraction U_target of it that 55 mm represents, and t_target, the years until 55 mm is reached.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_ult` | 155.762 | mm | ±2 % |
| `U_target` | 0.353103 | - | ±2 % |
| `t_target` | 0.339157 | yr | ±2 % |

---
### T4P-ST-05-ac996de13d97

- Template: `T4P-ST-05`; family: `v04_public.shallow_settlement.fill_degree_time`
- Source: dual_implementation

**Problem**

The owner may build once the ground has settled 62 mm. For the clay, c_v = 0.000761 cm²/s from the oedometer's root-time fits. A uniform layer of fill, 1.5 m deep and 19.5 kN/m³ in unit weight, covers the entire area.
Groundwater is at grade, so all strata below are submerged. Profile: hard cemented silt that neither drains nor compresses, 4 m thick with γ_sat 19 kN/m³; firm normally consolidated clay, 4 m thick, γ_sat 18.4 kN/m³, C_c = 0.4, e0 = 0.94; then a permeable gravel aquifer.

For the arithmetic, γ_w = 9.81 kN/m³ and a year of 365 days; also treat the clay as one layer with its overburden at mid-depth. For T(U) apply Casagrande and Taylor's approximations to the degree-time relation; the small-U branch is T = πU²/4, the large-U branch 1.781 − 0.933 log10(100 − U%), with 60 % the switch. Report s_ult (mm), U_target, the average degree of consolidation at the target settlement as a fraction, and t_target, the years to reach it. Neglect secondary compression.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_ult` | 155.184 | mm | ±2 % |
| `U_target` | 0.399527 | - | ±2 % |
| `t_target` | 0.835815 | yr | ±2 % |

---
### T4P-ST-05-d910f706a5bf

- Template: `T4P-ST-05`; family: `v04_public.shallow_settlement.fill_degree_time`
- Source: dual_implementation

**Problem**

Profile: dense cemented silt, practically impermeable and incompressible, 6 m thick with γ_sat 20 kN/m³; firm normally consolidated clay, 3 m thick, γ_sat 19.5 kN/m³, C_c = 0.26, e0 = 0.85; then coarse gravel that drains freely. The water table is at the original ground surface.

Placed across a broad area: 3 m of fill weighing 20.5 kN/m³. Buildings go up after 60 mm of the settlement has happened. For the clay, c_v = 0.000824 cm²/s from the oedometer's root-time fits.

Neglect secondary compression. Here treat the clay as one layer with its overburden at mid-depth, with γ_w = 9.81 kN/m³ and a year of 365 days. Take Casagrande and Taylor's approximations to the degree-time relation (U < 60 %: T = π/4 U²; U > 60 %: T = 1.781 − 0.933 log10 of 100 − U%). Compute the final settlement s_ult (mm), the fraction U_target of it that 60 mm represents, and t_target, the years until 60 mm is reached.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_ult` | 108.914 | mm | ±2 % |
| `U_target` | 0.550892 | - | ±2 % |
| `t_target` | 0.825526 | yr | ±2 % |

---
### T4P-ST-05-e39610f08347

- Template: `T4P-ST-05`; family: `v04_public.shallow_settlement.fill_degree_time`
- Source: dual_implementation

**Problem**

Wanted: s_ult in mm; U_target, the average degree at 111 mm of settlement as a fraction; and the elapsed time t_target in years.

Over many hectares, 1.5 m of fill with unit weight 20 kN/m³ is to be laid in one stage. Groundwater stands at the old ground level, under the fill. The ground is 5 m of dense cemented silt, practically impermeable and incompressible (γ_sat = 20.5 kN/m³), then 4 m of firm normally consolidated clay (γ_sat = 18.1 kN/m³, C_c = 0.54, e0 = 1.1) on coarse gravel that drains freely. Buildings go up after 111 mm of the settlement has happened. For the clay, c_v = 0.000729 cm²/s from the oedometer's root-time fits.

Here treat the clay as one layer with its overburden at mid-depth, with γ_w = 9.81 kN/m³ and a year of 365 days. Time factor from Casagrande and Taylor's approximations to the degree-time relation; below 60 % T = πU²/4, and above it T = 1.781 − 0.933·log10(100 − U%). Neglect secondary compression.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_ult` | 159.27 | mm | ±2 % |
| `U_target` | 0.696928 | - | ±2 % |
| `t_target` | 2.77493 | yr | ±2 % |

---
### T4P-ST-05-f0b8a64e27f6

- Template: `T4P-ST-05`; family: `v04_public.shallow_settlement.fill_degree_time`
- Source: dual_implementation

**Problem**

Survey plates must show 114 mm before slabs are cast. Time-settlement readings in the laboratory gave c_v of 0.000793 cm²/s. Placed across a broad area: 2.5 m of fill weighing 20 kN/m³.
Before and after filling, the phreatic level stays at the old surface. Profile: dense cemented silt, practically impermeable and incompressible, 4.5 m thick with γ_sat 20.5 kN/m³; firm normally consolidated clay, 3 m thick, γ_sat 18.8 kN/m³, C_c = 0.34, e0 = 0.85; then a permeable gravel aquifer.

For the arithmetic, γ_w = 9.81 kN/m³ and a year of 365 days; also treat the clay as one layer with its overburden at mid-depth. Use Casagrande and Taylor's approximations to the degree-time relation, namely T = (π/4)·U² up to U = 60 % and T = 1.781 − 0.933 log10(100 − U%) beyond. Report s_ult in mm; U_target, the average degree at 114 mm of settlement as a fraction; and the elapsed time t_target in years. Neglect secondary compression.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_ult` | 142.312 | mm | ±2 % |
| `U_target` | 0.801056 | - | ±2 % |
| `t_target` | 2.04877 | yr | ±2 % |

---
### T4P-ST-06-1e1e0146010a

- Template: `T4P-ST-06`; family: `v04_public.shallow_settlement.two_sand_pressure`
- Source: dual_implementation

**Problem**

Finishes tolerate 23 mm of settlement at most. Square spread footing: B = 3.2 m, base at 0.9 m depth; one trial net pressure of 290 kPa is to be checked.
Borings stayed dry to well past the influence depth. Two sands: an upper loose one, γ = 17 kN/m³ and E_s = 21 MPa, ending 4 m below the base, and a dense one under it with E_s = 54.5 MPa. The same loose sand lies between grade and the base.

Apply Schmertmann's modified method with the stated E_s values with no further multiplier and eight sublayers B/4 thick from the base to 2B, I_z taken at each centre. Here I_z rises from 0.1 at the base to I_zp at depth B/2 below it and falls to zero at 2B, I_zp = 0.5 + 0.1√(Δp/σ′_vp), σ′_vp the effective overburden at depth B/2 below the base, C1 = 1 − 0.5σ′_v0/Δp, not less than 0.5 and C2 = 1. Report settlement_at_q (mm) for 290 kPa, then q_allow_settlement (kPa) for the 23 mm limit. Neglect secondary compression.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_allow_settlement` | 231.62 | kPa | ±2 % |
| `settlement_at_q` | 30.0522 | mm | ±2 % |

---
### T4P-ST-06-79e92f4e4197

- Template: `T4P-ST-06`; family: `v04_public.shallow_settlement.two_sand_pressure`
- Source: dual_implementation

**Problem**

Finishes tolerate 22 mm of settlement at most. Footing geometry: width 2.2 m (square), founding depth 0.8 m. Initial net loading to test: 120 kPa.
The sands are dry throughout the zone that matters. CPT soundings show loose sand (16.8 kN/m³; E_s about 15.5 MPa) to 2.75 m beneath the founding level and dense sand (E_s 54.5 MPa) deeper. Above the founding level the ground is that loose sand too.

Discretise into eight sublayers B/4 thick from the base to 2B, I_z taken at each centre and apply Schmertmann's modified method, with the stated E_s values with no further multiplier; C2 = 1, C1 = 1 − 0.5σ′_v0/Δp, not less than 0.5; I_zp = 0.5 + 0.1√(Δp/σ′_vp), σ′_vp the effective overburden at depth B/2 below the base; the shape: I_z rises from 0.1 at the base to I_zp at depth B/2 below it and falls to zero at 2B. Report q_allow_settlement in kPa, the net pressure giving 22 mm, and settlement_at_q, the mm of settlement under 120 kPa. Neglect secondary compression.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_allow_settlement` | 231.075 | kPa | ±2 % |
| `settlement_at_q` | 10.0617 | mm | ±2 % |

---
### T4P-ST-06-92e31d573d6c

- Template: `T4P-ST-06`; family: `v04_public.shallow_settlement.two_sand_pressure`
- Source: dual_implementation

**Problem**

Wanted: q_allow_settlement in kPa, the net pressure giving 17 mm, and settlement_at_q, the mm of settlement under 270 kPa.

A square footing 3 m wide is founded 1.1 m below grade. The first loading checked is a net pressure Δp = 270 kPa. The water table is far below the zone of influence. Dense sand, E_s 52.5 MPa, starts 3 m under the footing base; above it is loose sand with E_s 28 MPa and γ 19.6 kN/m³. The embedment is in the loose sand as well. Settlement is limited to 17 mm.

Discretise into eight sublayers B/4 thick from the base to 2B, I_z taken at each centre and apply Schmertmann's modified method, with the stated E_s values with no further multiplier; C2 = 1, C1 = 1 − 0.5σ′_v0/Δp, not less than 0.5; I_zp = 0.5 + 0.1√(Δp/σ′_vp), σ′_vp the effective overburden at depth B/2 below the base; the shape: I_z rises from 0.1 at the base to I_zp at depth B/2 below it and falls to zero at 2B. Neglect secondary compression.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_allow_settlement` | 259.552 | kPa | ±2 % |
| `settlement_at_q` | 17.8194 | mm | ±2 % |

---
### T4P-ST-06-b282015bd42d

- Template: `T4P-ST-06`; family: `v04_public.shallow_settlement.two_sand_pressure`
- Source: dual_implementation

**Problem**

A pad of 2.9 m square bears at 2 m. Its net applied pressure is first taken as 150 kPa. Two sands: an upper loose one, γ = 15.2 kN/m³ and E_s = 12.5 MPa, ending 2.175 m below the base, and a dense one under it with E_s = 76.5 MPa. Above the founding level the ground is that loose sand too. Borings stayed dry to well past the influence depth. The allowable settlement is 21 mm.

By Schmertmann's modified method (C2 = 1; C1 = 1 − 0.5σ′_v0/Δp, not less than 0.5): I_z rises from 0.1 at the base to I_zp at depth B/2 below it and falls to zero at 2B, and I_zp = 0.5 + 0.1√(Δp/σ′_vp), σ′_vp the effective overburden at depth B/2 below the base. Sum over eight sublayers B/4 thick from the base to 2B, I_z taken at each centre, taking the stated E_s values with no further multiplier. Neglect secondary compression. Determine q_allow_settlement in kPa, the net pressure giving 21 mm, and settlement_at_q, the mm of settlement under 150 kPa.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_allow_settlement` | 228.253 | kPa | ±2 % |
| `settlement_at_q` | 12.5898 | mm | ±2 % |

---
### T4P-ST-06-b2d3e6ca9955

- Template: `T4P-ST-06`; family: `v04_public.shallow_settlement.two_sand_pressure`
- Source: dual_implementation

**Problem**

Wanted: settlement_at_q, the settlement in mm under the trial pressure, and q_allow_settlement, the largest net pressure in kPa that keeps the settlement to the limit.

Under a net pressure of 110 kPa, a square footing 3.1 m wide founded at 1.7 m is examined first. Water lies deep enough to be ignored. Dense sand, E_s 60.5 MPa, starts 2.325 m under the footing base; above it is loose sand with E_s 23.5 MPa and γ 19.1 kN/m³. Loose sand also forms the soil from the surface down to the base. Specification: settlement of 17 mm or less.

Discretise into eight sublayers B/4 thick from the base to 2B, I_z taken at each centre and apply Schmertmann's modified method, with the stated E_s values with no further multiplier; C2 = 1, C1 = 1 − 0.5σ′_v0/Δp, not less than 0.5; I_zp = 0.5 + 0.1√(Δp/σ′_vp), σ′_vp the effective overburden at depth B/2 below the base; the shape: I_z rises from 0.1 at the base to I_zp at depth B/2 below it and falls to zero at 2B. Neglect secondary compression.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_allow_settlement` | 269.988 | kPa | ±2 % |
| `settlement_at_q` | 5.64587 | mm | ±2 % |

---
### T4P-ST-06-ccbd8ead3baa

- Template: `T4P-ST-06`; family: `v04_public.shallow_settlement.two_sand_pressure`
- Source: dual_implementation

**Problem**

Wanted: q_allow_settlement in kPa, the net pressure giving 20 mm, and settlement_at_q, the mm of settlement under 300 kPa.

A pad of 2.5 m square bears at 0.9 m. Its net applied pressure is first taken as 300 kPa. There is no water table within reach of the footing's influence. The footing bears on loose sand (modulus 24 MPa, unit weight 18.2 kN/m³). At 3.75 m below the base the deposit turns dense, modulus 62 MPa. Loose sand also forms the soil from the surface down to the base. No more than 20 mm of settlement is acceptable.

Apply Schmertmann's modified method with the stated E_s values with no further multiplier and eight sublayers B/4 thick from the base to 2B, I_z taken at each centre. Here I_z rises from 0.1 at the base to I_zp at depth B/2 below it and falls to zero at 2B, I_zp = 0.5 + 0.1√(Δp/σ′_vp), σ′_vp the effective overburden at depth B/2 below the base, C1 = 1 − 0.5σ′_v0/Δp, not less than 0.5 and C2 = 1. Neglect secondary compression.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_allow_settlement` | 265.364 | kPa | ±2 % |
| `settlement_at_q` | 23.1688 | mm | ±2 % |

---
### T4P-ST-06-d1c5bda531e6

- Template: `T4P-ST-06`; family: `v04_public.shallow_settlement.two_sand_pressure`
- Source: dual_implementation

**Problem**

For an office column, the pad is square with B = 3 m and its underside 1.3 m below ground. Start with a net bearing pressure of 150 kPa. The footing bears on loose sand (modulus 15.5 MPa, unit weight 15.6 kN/m³). At 3.75 m below the base the deposit turns dense, modulus 55 MPa. The same loose sand lies between grade and the base. Groundwater is deep and plays no part. Specification: settlement of 19 mm or less.

Discretise into eight sublayers B/4 thick from the base to 2B, I_z taken at each centre and apply Schmertmann's modified method, with the stated E_s values with no further multiplier; C2 = 1, C1 = 1 − 0.5σ′_v0/Δp, not less than 0.5; I_zp = 0.5 + 0.1√(Δp/σ′_vp), σ′_vp the effective overburden at depth B/2 below the base; the shape: I_z rises from 0.1 at the base to I_zp at depth B/2 below it and falls to zero at 2B. Neglect secondary compression. Determine q_allow_settlement in kPa, the net pressure giving 19 mm, and settlement_at_q, the mm of settlement under 150 kPa.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_allow_settlement` | 166.767 | kPa | ±2 % |
| `settlement_at_q` | 16.7298 | mm | ±2 % |

---
### T4P-ST-06-d3d94872e1bb

- Template: `T4P-ST-06`; family: `v04_public.shallow_settlement.two_sand_pressure`
- Source: dual_implementation

**Problem**

Wanted: the settlement (settlement_at_q, mm) at the trial Δp and the net pressure q_allow_settlement (kPa) at which the settlement just reaches the limit.

Proposed footing: square, 3.1 m by 3.1 m, embedded 1.9 m. The structural engineer suggests Δp = 290 kPa as a first value. Water lies deep enough to be ignored. CPT soundings show loose sand (15.7 kN/m³; E_s about 13 MPa) to 4.65 m beneath the founding level and dense sand (E_s 55 MPa) deeper. The embedment is in the loose sand as well. Specification: settlement of 11 mm or less.

Apply Schmertmann's modified method with the stated E_s values with no further multiplier and eight sublayers B/4 thick from the base to 2B, I_z taken at each centre. Here I_z rises from 0.1 at the base to I_zp at depth B/2 below it and falls to zero at 2B, I_zp = 0.5 + 0.1√(Δp/σ′_vp), σ′_vp the effective overburden at depth B/2 below the base, C1 = 1 − 0.5σ′_v0/Δp, not less than 0.5 and C2 = 1. Neglect secondary compression.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_allow_settlement` | 90.0538 | kPa | ±2 % |
| `settlement_at_q` | 46.5638 | mm | ±2 % |

---
### T4P-ST-06-eccec61ef441

- Template: `T4P-ST-06`; family: `v04_public.shallow_settlement.two_sand_pressure`
- Source: dual_implementation

**Problem**

Ground: loose sand, γ 15.4 kN/m³, E_s 12.5 MPa, down to 2.875 m under the base; below that, dense sand of E_s 59.5 MPa. The same loose sand lies between grade and the base. Water lies deep enough to be ignored.

Footing geometry: width 2.3 m (square), founding depth 0.9 m. Initial net loading to test: 190 kPa. The allowable settlement is 18 mm.

Neglect secondary compression. Settlements follow Schmertmann's modified method. Take the stated E_s values with no further multiplier. Strain influence: I_z rises from 0.1 at the base to I_zp at depth B/2 below it and falls to zero at 2B, where I_zp = 0.5 + 0.1√(Δp/σ′_vp), σ′_vp the effective overburden at depth B/2 below the base. Corrections: C1 = 1 − 0.5σ′_v0/Δp, not less than 0.5, C2 = 1. Discretise into eight sublayers B/4 thick from the base to 2B, I_z taken at each centre. Compute how much the footing settles at 190 kPa (settlement_at_q, mm), and the highest net pressure keeping it to 18 mm (q_allow_settlement, kPa).

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_allow_settlement` | 159.242 | kPa | ±2 % |
| `settlement_at_q` | 22.2298 | mm | ±2 % |

---
### T4P-ST-07-066da65ce45e

- Template: `T4P-ST-07`; family: `v04_public.shallow_settlement.drawdown_oc_clay`
- Source: dual_implementation

**Problem**

Dewatering for a nearby excavation will lower the water table over a wide area by 5.5 m and hold it there.
Today water is met 1.5 m below grade. Rock is reached at 11 m. The lowest 3.5 m above it is soft clay, overconsolidated, with C_c = 1.53, C_r = 0.1683, e0 = 1.89, γ_sat = 16 kN/m³ and σ′_p = 127 kPa at its centre; the 7.5 m above that is medium dense sand of 18.7 kN/m³ moist, 19.6 kN/m³ saturated.

Use C_r up to σ′_p and C_c beyond it, with the stated e0 in both terms, for one clay layer with its stresses taken at mid-depth; γ_w = 9.81 kN/m³; pore pressure hydrostatic below the water table, before and after pumping; the sand left above the lowered water table takes its moist unit weight γ (no capillary saturation). Report the settlement in mm caused by lowering the water 5.5 m, with delta_sigma_eff (kPa) at the clay's centre. Neglect secondary compression.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `delta_sigma_eff` | 49.005 | kPa | ±2 % |
| `settlement` | 138.933 | mm | ±2 % |

---
### T4P-ST-07-24e1edbb74e6

- Template: `T4P-ST-07`; family: `v04_public.shallow_settlement.drawdown_oc_clay`
- Source: dual_implementation

**Problem**

Rock is reached at 8.5 m. The lowest 3.5 m above it is firm clay, overconsolidated, with C_c = 0.54, C_r = 0.081, e0 = 1.03, γ_sat = 17.6 kN/m³ and σ′_p = 189 kPa at its centre; the 5 m above that is medium dense sand of 20.3 kN/m³ moist, 20.7 kN/m³ saturated. Monitoring wells currently read water at 1.5 m.

A drainage scheme will permanently lower groundwater across the site by 3 m.

Neglect secondary compression. Assume pore pressure hydrostatic below the water table, before and after pumping, and the sand left above the lowered water table takes its moist unit weight γ (no capillary saturation). Treat one clay layer with its stresses taken at mid-depth, use γ_w = 9.81 kN/m³, and apply C_r up to σ′_p and C_c beyond it, with the stated e0 in both terms. Compute in kPa and mm respectively: delta_sigma_eff at the middle of the clay and the settlement due to the 3 m fall.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `delta_sigma_eff` | 28.23 | kPa | ±2 % |
| `settlement` | 17.9064 | mm | ±2 % |

---
### T4P-ST-07-3f954456b17d

- Template: `T4P-ST-07`; family: `v04_public.shallow_settlement.drawdown_oc_clay`
- Source: dual_implementation

**Problem**

Profile: sand to 6 m (moist 18.9 kN/m³, saturated 19.9 kN/m³), then firm clay 3 m thick with γ_sat 18.6 kN/m³, compression index 0.52, recompression index 0.0624, e0 1.1; oedometer tests give σ′_p = 243 kPa at its mid-depth. Rock lies below. Before pumping the water table is 1.5 m below the surface.

A drainage scheme will permanently lower groundwater across the site by 2 m.

Neglect secondary compression. With γ_w = 9.81 kN/m³ and pore pressure hydrostatic below the water table, before and after pumping, and since the sand left above the lowered water table takes its moist unit weight γ (no capillary saturation), compute for one clay layer with its stresses taken at mid-depth, using C_r up to σ′_p and C_c beyond it, with the stated e0 in both terms. Compute what the 2 m drawdown adds to the effective stress at mid-clay (delta_sigma_eff, kPa) and how much the clay then settles (settlement, mm).

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `delta_sigma_eff` | 17.62 | kPa | ±2 % |
| `settlement` | 7.14444 | mm | ±2 % |

---
### T4P-ST-07-58d226eea91c

- Template: `T4P-ST-07`; family: `v04_public.shallow_settlement.drawdown_oc_clay`
- Source: dual_implementation

**Problem**

Permanent drains around a basement will hold groundwater 4.5 m lower than today, over a large area.
Today water is met 1 m below grade. The top 6 m is medium dense sand, γ = 20.4 kN/m³ above the water table and 20.7 kN/m³ below it. Beneath is 4 m of soft overconsolidated clay (γ_sat = 15.9 kN/m³, C_c = 1.52, C_r = 0.2128, e0 = 1.97, σ′_p = 113 kPa at mid-depth) on rock.

Take pore pressure hydrostatic below the water table, before and after pumping, γ_w = 9.81 kN/m³, and one clay layer with its stresses taken at mid-depth; the sand left above the lowered water table takes its moist unit weight γ (no capillary saturation); compress on C_r up to σ′_p and C_c beyond it, with the stated e0 in both terms. Report what the 4.5 m drawdown adds to the effective stress at mid-clay (delta_sigma_eff, kPa) and how much the clay then settles (settlement, mm). Neglect secondary compression.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `delta_sigma_eff` | 42.795 | kPa | ±2 % |
| `settlement` | 155.904 | mm | ±2 % |

---
### T4P-ST-07-6e43da2723da

- Template: `T4P-ST-07`; family: `v04_public.shallow_settlement.drawdown_oc_clay`
- Source: dual_implementation

**Problem**

Long-term pumping from wells is expected to draw the regional water table down 4 m. A firm overconsolidated clay layer, 2.5 m thick, lies under 7.5 m of medium dense sand (γ 20 kN/m³ dry side, 20.5 kN/m³ saturated). Clay: γ_sat 19.5 kN/m³, C_c 0.35, C_r 0.07, e0 0.83, preconsolidation stress 377 kPa at mid-depth; rock under it. Groundwater now stands 2 m down.

Take pore pressure hydrostatic below the water table, before and after pumping, γ_w = 9.81 kN/m³, and one clay layer with its stresses taken at mid-depth; the sand left above the lowered water table takes its moist unit weight γ (no capillary saturation); compress on C_r up to σ′_p and C_c beyond it, with the stated e0 in both terms. Neglect secondary compression. Determine delta_sigma_eff, the rise in effective stress at mid-clay in kPa, and the clay's consolidation settlement in mm.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `delta_sigma_eff` | 37.24 | kPa | ±2 % |
| `settlement` | 12.0237 | mm | ±2 % |

---
### T4P-ST-07-a919922a1f3a

- Template: `T4P-ST-07`; family: `v04_public.shallow_settlement.drawdown_oc_clay`
- Source: dual_implementation

**Problem**

Mine dewatering nearby will depress groundwater by 5.5 m across the area and keep it there.
Before pumping the water table is 2 m below the surface. Profile: sand to 8 m (moist 18.7 kN/m³, saturated 20.2 kN/m³), then soft clay 3 m thick with γ_sat 16.1 kN/m³, compression index 1.32, recompression index 0.1848, e0 1.91; oedometer tests give σ′_p = 131 kPa at its mid-depth. Rock lies below.

Use C_r up to σ′_p and C_c beyond it, with the stated e0 in both terms, for one clay layer with its stresses taken at mid-depth; γ_w = 9.81 kN/m³; pore pressure hydrostatic below the water table, before and after pumping; the sand left above the lowered water table takes its moist unit weight γ (no capillary saturation). Report delta_sigma_eff in kPa at mid-depth of the clay after the 5.5 m lowering, and the final settlement in mm. Neglect secondary compression.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `delta_sigma_eff` | 45.705 | kPa | ±2 % |
| `settlement` | 114.044 | mm | ±2 % |

---
### T4P-ST-07-e2d4cd2d8e88

- Template: `T4P-ST-07`; family: `v04_public.shallow_settlement.drawdown_oc_clay`
- Source: dual_implementation

**Problem**

Wanted: the settlement in mm caused by lowering the water 4 m, with delta_sigma_eff (kPa) at the clay's centre.

Dewatering for a nearby excavation will lower the water table over a wide area by 4 m and hold it there. Today water is met 2 m below grade. The top 7 m is medium dense sand, γ = 18.5 kN/m³ above the water table and 19.6 kN/m³ below it. Beneath is 2 m of firm overconsolidated clay (γ_sat = 18 kN/m³, C_c = 0.4, C_r = 0.072, e0 = 0.83, σ′_p = 292 kPa at mid-depth) on rock.

Assume pore pressure hydrostatic below the water table, before and after pumping, and the sand left above the lowered water table takes its moist unit weight γ (no capillary saturation). Treat one clay layer with its stresses taken at mid-depth, use γ_w = 9.81 kN/m³, and apply C_r up to σ′_p and C_c beyond it, with the stated e0 in both terms. Neglect secondary compression.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `delta_sigma_eff` | 34.84 | kPa | ±2 % |
| `settlement` | 10.7605 | mm | ±2 % |

---
### T4P-ST-07-eb479861ebec

- Template: `T4P-ST-07`; family: `v04_public.shallow_settlement.drawdown_oc_clay`
- Source: dual_implementation

**Problem**

Wanted: the settlement in mm caused by lowering the water 3.5 m, with delta_sigma_eff (kPa) at the clay's centre.

Once the pumps start, the water table everywhere around the plant falls 3.5 m and stays down. Groundwater now stands 1 m down. A firm overconsolidated clay layer, 2.5 m thick, lies under 7.5 m of medium dense sand (γ 19.2 kN/m³ dry side, 20.2 kN/m³ saturated). Clay: γ_sat 18 kN/m³, C_c 0.5, C_r 0.06, e0 1.23, preconsolidation stress 262 kPa at mid-depth; rock under it.

Model one clay layer with its stresses taken at mid-depth. Pressures: pore pressure hydrostatic below the water table, before and after pumping, with γ_w = 9.81 kN/m³; the sand left above the lowered water table takes its moist unit weight γ (no capillary saturation). Compression: C_r up to σ′_p and C_c beyond it, with the stated e0 in both terms. Neglect secondary compression.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `delta_sigma_eff` | 30.835 | kPa | ±2 % |
| `settlement` | 8.06554 | mm | ±2 % |

---
### T4P-ST-07-fd1622332ba7

- Template: `T4P-ST-07`; family: `v04_public.shallow_settlement.drawdown_oc_clay`
- Source: dual_implementation

**Problem**

Mine dewatering nearby will depress groundwater by 4 m across the area and keep it there. Rock is reached at 9 m. The lowest 3.5 m above it is soft clay, overconsolidated, with C_c = 1.7, C_r = 0.17, e0 = 2.06, γ_sat = 15.9 kN/m³ and σ′_p = 92 kPa at its centre; the 5.5 m above that is medium dense sand of 17.6 kN/m³ moist, 19.3 kN/m³ saturated. The present water table is at 1 m depth.

Use C_r up to σ′_p and C_c beyond it, with the stated e0 in both terms, for one clay layer with its stresses taken at mid-depth; γ_w = 9.81 kN/m³; pore pressure hydrostatic below the water table, before and after pumping; the sand left above the lowered water table takes its moist unit weight γ (no capillary saturation). Neglect secondary compression. Determine delta_sigma_eff, the rise in effective stress at mid-clay in kPa, and the clay's consolidation settlement in mm.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `delta_sigma_eff` | 32.44 | kPa | ±2 % |
| `settlement` | 120.593 | mm | ±2 % |

---
### T4P-ST-08-079d3e9edb01

- Template: `T4P-ST-08`; family: `v04_public.shallow_settlement.preload_surcharge`
- Source: dual_implementation

**Problem**

Wanted: two values: s_permanent in mm and surcharge_height in m.

To preload the site, a temporary surcharge will be added on top of the 2 m permanent fill (unit weight 19.5 kN/m³) and taken off after 21 months, when construction begins. Every stratum is below the water table, which is at grade. The soft clay (3.5 m thick, normally consolidated, γ_sat 17.1 kN/m³, C_c 0.72, e0 1.44, LL 78 %) is drained above by 4 m of sand (20 kN/m³) and below by dense gravel. For the clay, c_v = 0.000349 cm²/s from the oedometer's root-time fits.

Here the surcharge fill has the unit weight of the permanent fill, and at the stated time the settlement under fill plus surcharge must equal the final settlement under the permanent fill alone. Also treat the clay as one layer with its overburden at mid-depth, with γ_w = 9.81 kN/m³, a year of 365 days, 12 months to the year. Casagrande and Taylor's approximations to the degree-time relation give, inverted, U = √(4T/π) while T stays below (π/4)·0.36, and otherwise U = 1 − 10^((1.781 − T)/0.933)/100. Neglect secondary compression.

The clay drains freely at both its top and its bottom face.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_permanent` | 245.522 | mm | ±2 % |
| `surcharge_height` | 0.570161 | m | ±3 % |

---
### T4P-ST-08-20bab4ae7d2f

- Template: `T4P-ST-08`; family: `v04_public.shallow_settlement.preload_surcharge`
- Source: dual_implementation

**Problem**

Oedometer tests give c_v = 0.000349 cm²/s for the clay. Preloading plan: permanent height 2 m, unit weight 19 kN/m³, temporary surcharge on top, removal after 11 months.
Groundwater stands at grade. Profile: clean sand 5.5 m thick, saturated unit weight 19.5 kN/m³; soft normally consolidated clay 3 m thick with γ_sat 17.6 kN/m³, C_c 0.53, e0 1.31 and liquid limit 63 %; then dense gravel.

Here the surcharge fill has the unit weight of the permanent fill, and at the stated time the settlement under fill plus surcharge must equal the final settlement under the permanent fill alone. Also treat the clay as one layer with its overburden at mid-depth, with γ_w = 9.81 kN/m³, a year of 365 days, 12 months to the year. Turn the time factor into a degree with Casagrande and Taylor's approximations to the degree-time relation solved for U: U = √(4T/π) while T stays below (π/4)·0.36, and otherwise U = 1 − 10^((1.781 − T)/0.933)/100. Report s_permanent, the final settlement in mm under the permanent fill alone, and surcharge_height, the extra fill height in m. Neglect secondary compression.

The clay drains freely at both its top and its bottom face.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_permanent` | 137.644 | mm | ±2 % |
| `surcharge_height` | 0.995814 | m | ±3 % |

---
### T4P-ST-08-39dfc655257d

- Template: `T4P-ST-08`; family: `v04_public.shallow_settlement.preload_surcharge`
- Source: dual_implementation

**Problem**

The soft clay (2.5 m thick, normally consolidated, γ_sat 17 kN/m³, C_c 0.51, e0 1.57, LL 60 %) is drained above by 4.5 m of sand (20.5 kN/m³) and below by dense gravel. The site is low-lying, with groundwater at the surface.

Permanent fill: 2 m at 20 kN/m³, wide in plan. The programme allows 10 months, during which a temporary surcharge of the same fill sits on top. c_v of the clay, from laboratory tests: 0.000349 cm²/s.

Neglect secondary compression. Take a year of 365 days, 12 months to the year and γ_w = 9.81 kN/m³; treat the clay as one layer with its overburden at mid-depth; the surcharge fill has the unit weight of the permanent fill. The requirement: at the stated time the settlement under fill plus surcharge must equal the final settlement under the permanent fill alone. Casagrande and Taylor's approximations to the degree-time relation give, inverted, U = √(4T/π) while T stays below (π/4)·0.36, and otherwise U = 1 − 10^((1.781 − T)/0.933)/100. Compute how much extra fill (surcharge_height, m) gets the 2 m embankment's final settlement (s_permanent, mm) done by month 10.

The clay drains freely at both its top and its bottom face.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_permanent` | 114.406 | mm | ±2 % |
| `surcharge_height` | 0.64588 | m | ±3 % |

---
### T4P-ST-08-5bf86bc6d474

- Template: `T4P-ST-08`; family: `v04_public.shallow_settlement.preload_surcharge`
- Source: dual_implementation

**Problem**

Take the coefficient of consolidation as 0.000349 cm²/s. A road embankment needs 1.5 m of permanent fill (γ = 19.5 kN/m³) over a wide area, and paving starts 4 months after filling. Extra fill is to be placed as a temporary surcharge and removed just before paving.
Groundwater stands at grade. The soft clay (2 m thick, normally consolidated, γ_sat 16.4 kN/m³, C_c 0.63, e0 1.51, LL 74 %) is drained above by 4.5 m of sand (20.5 kN/m³) and below by dense gravel.

Criterion for the surcharge: at the stated time the settlement under fill plus surcharge must equal the final settlement under the permanent fill alone. Further, the surcharge fill has the unit weight of the permanent fill, and treat the clay as one layer with its overburden at mid-depth. Constants: γ_w = 9.81 kN/m³; a year of 365 days; 12 months to the year. Get U from T by Casagrande and Taylor's approximations to the degree-time relation, inverted: U = √(4T/π) while T stays below (π/4)·0.36, and otherwise U = 1 − 10^((1.781 − T)/0.933)/100. Report two values: s_permanent in mm and surcharge_height in m. Neglect secondary compression.

The clay drains freely at both its top and its bottom face.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_permanent` | 93.3942 | mm | ±2 % |
| `surcharge_height` | 1.00042 | m | ±3 % |

---
### T4P-ST-08-cbaeaa26782d

- Template: `T4P-ST-08`; family: `v04_public.shallow_settlement.preload_surcharge`
- Source: dual_implementation

**Problem**

Wanted: s_permanent, the final settlement in mm under the permanent fill alone, and surcharge_height, the extra fill height in m.

An airfield apron needs 1.5 m of fill at 20.5 kN/m³. To finish consolidation in 7 months, a surcharge goes on top and comes off before surfacing. Standing water level coincides with the ground surface. Beneath 5 m of sand (γ_sat 21 kN/m³) that drains freely lies 3 m of soft normally consolidated clay: γ_sat = 16.8 kN/m³, C_c = 0.51, e0 = 1.34, LL 69 %. Dense gravel lies below it. c_v of the clay, from laboratory tests: 0.000381 cm²/s.

Here the surcharge fill has the unit weight of the permanent fill, and at the stated time the settlement under fill plus surcharge must equal the final settlement under the permanent fill alone. Also treat the clay as one layer with its overburden at mid-depth, with γ_w = 9.81 kN/m³, a year of 365 days, 12 months to the year. Casagrande and Taylor's approximations to the degree-time relation give, inverted, U = √(4T/π) while T stays below (π/4)·0.36, and otherwise U = 1 − 10^((1.781 − T)/0.933)/100. Neglect secondary compression.

The clay drains freely at both its top and its bottom face.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_permanent` | 108.017 | mm | ±2 % |
| `surcharge_height` | 1.2204 | m | ±3 % |

---
### T4P-ST-08-e615fda3dbf6

- Template: `T4P-ST-08`; family: `v04_public.shallow_settlement.preload_surcharge`
- Source: dual_implementation

**Problem**

Wanted: how much extra fill (surcharge_height, m) gets the 1.5 m embankment's final settlement (s_permanent, mm) done by month 3.

The contractor has 3 months before the pavement goes down. He will overbuild the 1.5 m embankment (20.5 kN/m³) with temporary fill, then trim it off. The profile is saturated to the surface. The ground is 6 m of free-draining sand (γ_sat = 19.5 kN/m³) over 3 m of soft normally consolidated clay (γ_sat = 17.2 kN/m³, C_c = 0.51, e0 = 1.3, LL = 59 %), on dense gravel. Oedometer tests give c_v = 0.000381 cm²/s for the clay.

Criterion for the surcharge: at the stated time the settlement under fill plus surcharge must equal the final settlement under the permanent fill alone. Further, the surcharge fill has the unit weight of the permanent fill, and treat the clay as one layer with its overburden at mid-depth. Constants: γ_w = 9.81 kN/m³; a year of 365 days; 12 months to the year. Degree of consolidation: from Casagrande and Taylor's approximations to the degree-time relation written for U, U = √(4T/π) while T stays below (π/4)·0.36, and otherwise U = 1 − 10^((1.781 − T)/0.933)/100. Neglect secondary compression.

The clay drains freely at both its top and its bottom face.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_permanent` | 106.188 | mm | ±2 % |
| `surcharge_height` | 3.35862 | m | ±3 % |

---
### T4P-ST-08-e708bc62d314

- Template: `T4P-ST-08`; family: `v04_public.shallow_settlement.preload_surcharge`
- Source: dual_implementation

**Problem**

Time-settlement readings in the laboratory gave c_v of 0.000381 cm²/s. Preloading plan: permanent height 2 m, unit weight 19 kN/m³, temporary surcharge on top, removal after 3 months.
Every stratum is below the water table, which is at grade. Investigation found pervious sand to 7 m (21 kN/m³ saturated), soft normally consolidated clay to 9.5 m with LL = 61 %, C_c = 0.51, e0 = 1.3, γ_sat = 17.2 kN/m³, and dense gravel below.

Design rule: at the stated time the settlement under fill plus surcharge must equal the final settlement under the permanent fill alone. Assume the surcharge fill has the unit weight of the permanent fill; treat the clay as one layer with its overburden at mid-depth; take γ_w = 9.81 kN/m³, a year of 365 days and 12 months to the year. Degree of consolidation: from Casagrande and Taylor's approximations to the degree-time relation written for U, U = √(4T/π) while T stays below (π/4)·0.36, and otherwise U = 1 − 10^((1.781 − T)/0.933)/100. Report s_permanent (mm) of the permanent 2 m fill, then the temporary height surcharge_height (m). Neglect secondary compression.

The clay drains freely at both its top and its bottom face.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_permanent` | 86.7744 | mm | ±2 % |
| `surcharge_height` | 2.94075 | m | ±3 % |

---
### T4P-ST-08-e79ed15103db

- Template: `T4P-ST-08`; family: `v04_public.shallow_settlement.preload_surcharge`
- Source: dual_implementation

**Problem**

Oedometer tests give c_v = 0.000317 cm²/s for the clay. To preload the site, a temporary surcharge will be added on top of the 1.5 m permanent fill (unit weight 20.5 kN/m³) and taken off after 5 months, when construction begins.
Every stratum is below the water table, which is at grade. Investigation found pervious sand to 6.5 m (19.5 kN/m³ saturated), soft normally consolidated clay to 9 m with LL = 89 %, C_c = 0.73, e0 = 1.51, γ_sat = 16.1 kN/m³, and dense gravel below.

Here the surcharge fill has the unit weight of the permanent fill, and at the stated time the settlement under fill plus surcharge must equal the final settlement under the permanent fill alone. Also treat the clay as one layer with its overburden at mid-depth, with γ_w = 9.81 kN/m³, a year of 365 days, 12 months to the year. Turn the time factor into a degree with Casagrande and Taylor's approximations to the degree-time relation solved for U: U = √(4T/π) while T stays below (π/4)·0.36, and otherwise U = 1 − 10^((1.781 − T)/0.933)/100. Report the permanent fill's final consolidation settlement s_permanent (mm) and the surcharge height surcharge_height (m). Neglect secondary compression.

The clay drains freely at both its top and its bottom face.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_permanent` | 113.832 | mm | ±2 % |
| `surcharge_height` | 1.46045 | m | ±3 % |

---
### T4P-ST-08-fb645ea25eca

- Template: `T4P-ST-08`; family: `v04_public.shallow_settlement.preload_surcharge`
- Source: dual_implementation

**Problem**

The soft clay (3 m thick, normally consolidated, γ_sat 16.8 kN/m³, C_c 0.51, e0 1.3, LL 63 %) is drained above by 6.5 m of sand (19.5 kN/m³) and below by dense gravel. The water table is at the ground surface.

A road embankment needs 2 m of permanent fill (γ = 18.5 kN/m³) over a wide area, and paving starts 13 months after filling. Extra fill is to be placed as a temporary surcharge and removed just before paving. Take the coefficient of consolidation as 0.000349 cm²/s.

Neglect secondary compression. Criterion for the surcharge: at the stated time the settlement under fill plus surcharge must equal the final settlement under the permanent fill alone. Further, the surcharge fill has the unit weight of the permanent fill, and treat the clay as one layer with its overburden at mid-depth. Constants: γ_w = 9.81 kN/m³; a year of 365 days; 12 months to the year. Get U from T by Casagrande and Taylor's approximations to the degree-time relation, inverted: U = √(4T/π) while T stays below (π/4)·0.36, and otherwise U = 1 − 10^((1.781 − T)/0.933)/100. Compute surcharge_height in metres for the 13-month programme, and s_permanent in mm.

The clay drains freely at both its top and its bottom face.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_permanent` | 117.833 | mm | ±2 % |
| `surcharge_height` | 0.724604 | m | ±3 % |

---
