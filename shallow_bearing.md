# Shallow foundations: bearing capacity (`shallow_bearing`)

134 items, sorted by problem id.

---
### GT-001

- Template: `GT-001`; family: `gt_cited.fhwa_ex_8_1`
- Source: FHWA NHI-06-089 (2006), Example 8-1, p. 8-21

**Problem**

Determine the ultimate bearing capacity for a rigid strip footing with a rough base having a width Bf = 6 ft and founded at a depth Df = 5 ft. Assume that the footing is concentrically loaded and that the total unit weight below the base of the footing is equal to the total unit weight above the base of the footing, i.e., γ = γa = 125 pcf. The soil has a friction angle φ = 20° and a cohesion c = 500 psf. Assume a general shear condition. First assume that the ground water table is well below the base of the footing and therefore it has no effect on the bearing capacity. Determine the ultimate bearing capacity q_ult in psf.

Use the bearing capacity factors N_c = 14.8, N_q = 6.4 and N_γ = 5.4.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_ult_psf` | 13425 | psf | ±0.5 % |

---
### GT-002

- Template: `GT-002`; family: `gt_cited.fhwa_ex_8_1`
- Source: FHWA NHI-06-089 (2006), Example 8-1, p. 8-21

**Problem**

Determine the ultimate bearing capacity for a rigid strip footing with a rough base having a width Bf = 6 ft and founded at a depth Df = 5 ft. Assume that the footing is concentrically loaded and that the total unit weight below the base of the footing is equal to the total unit weight above the base of the footing, i.e., γ = γa = 125 pcf. The soil has a friction angle φ = 20° and a cohesion c = 500 psf. Assume a general shear condition. Assume that the groundwater table is at the base of the footing, i.e., at a depth of 5 ft from the ground surface, so that the effective unit weight (unit weight of water = 62.4 pcf) should be used in the weight term. Determine the ultimate bearing capacity q_ult in psf.

Use the bearing capacity factors N_c = 14.8, N_q = 6.4 and N_γ = 5.4.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_ult_psf` | 12414 | psf | ±0.5 % |

---
### M4P-011

- Template: `fhwa-gec-06__ex-b-4`; family: `manual_v04.fhwa-gec-06`
- Source: Geotechnical Engineering Circular No. 6 - Shallow Foundations (FHWA-IF-02-054) (2002), Ex B-4, p. B-63, B-64, B-65, B-66, B-67, B-68, B-69, B-70, B-71, B-72, B-73, B-74, B-75, B-76, B-77, B-78, B-79, B-80, B-81

**Problem**

Given: Subsurface profile at the abutment is shown in Figure B4-1. Geometry of the abutment is shown in Figure B4-2. Abutment stem is located Bf/3 from the footing toe. Tstem = 1.0 m, TGS = 0.5 m, and Tf = 0.9 m. The height of the abutment, Habut, is 8.5 m, and the length is 25 m. There is no scour potential at this site. Frost penetration depth is 0.6 m (2 ft). Tolerable settlement is 25 mm (1.0 in). Find: Size the footing based on Service Load Design, Group I loads (allowable stress design method), considering both the settlement and bearing capacity. Check for overturning and sliding. [Figure B4-1, Boring B-1: Unit 1a, well-graded sand, 4.5 m thick from the ground surface, γ = 19.6 kN/m³, SPT N-values 14, 18, 25, 28, 25; Unit 1b, well-graded sand (saturated), 1.5 m thick, γ = 19.6 kN/m³, N-values 37, 33; the groundwater table at the top of Unit 1b; Unit 2, shale, 1.5 m shown, γ = 23.5 kN/m³, RQD = 80%, N-values >50. Figure B4-2: abutment of height Habut on a footing of width Bf and thickness Tf; stem of thickness Tstem with the stem and girder seat (width TGS) at its top carrying the superstructure; backfill behind the stem; toe length Dtoe in front.] Loads at the superstructure base per m of wall (Table B4-1), applied through the bearings at the girder seat: dead load D, axial 227 kN/m and shear 41.9 kN/m; live load L, axial 61.6 kN/m and shear 0. Group I factors γ = 1.0 and βD = βL = 1.0; the dead-load shear V = 41.9 kN/m is carried in the loading stages with the superstructure. Initial vertical effective stresses at layer midpoints are measured from the ground surface (Unit 1a midpoint at 2.25 m, Unit 1b midpoint at 5.25 m). Bearing: footing 0.9 m thick with 0.6 m cover, Df = 1.5 m; γw = 9.8 kN/m³; design friction angle φ' = 38° for Unit 1a (from Figures 4-1 and 4-2); Eqn. 5-14 with c = 0, strip footing (sγ = sq = 1.0), level base (bγ = bq = 1.0), dq = 1.0, q = γ Df with γ = 19.6 kN/m³; Nq = 48.9 and Nγ = 78.0 (Table 5-1, φ' = 38°); CWγ = 0.5 + 0.5 Dw/(1.5 Bf + Df) ≤ 1.0 (Eqn. 5-9) and CWq = 0.5 + 0.5 Dw/Df ≤ 1.0 (Eqn. 5-10), with Dw = 4.5 m and the upper-bound width Bf = 6 m for the correction factors; factor of safety 3.0; qult and qall written as a constant plus a coefficient times Bf. Settlement of the sand (shale settlement negligible): 2-on-1 strip distribution Δσv/q = Bf/(Bf + Z) (Figure 5-12) with Z from the footing base to the layer midpoint: Layer 1a from the footing base at 1.5 m to 4.5 m depth (Z = 1.5 m), Layer 1b from 4.5 to 6.0 m depth (Z = 3.75 m); σ'vo at each layer midpoint; Hough method (Eqn. 5-24), ΔH = Ho (1/C′) log[(σ'vo + Δσv)/σ'vo], with C′ = 108 for Layer 1a and C′ = 115 for Layer 1b (Figure 5-19). Footing stability, trial Bf = 5.2 m, per m of wall, moments about the toe: stem centreline at Bf/3 from the toe; the girder seat is 1.8 m high, the stem above it being a 0.5 m thick back wall on the rear half of the stem (centroid at Bf/3 + 0.25 m) and the superstructure load acting on the front half at Bf/3 − 0.25 m; γconcrete = 23.5 kN/m³ and backfill γ = 19.6 kN/m³; soil over the toe (Bf/3 − 0.5 m) wide and 0.6 m deep at its mid-length; soil over the heel (2Bf/3 − 0.5 m) wide with its centroid at 0.5[Bf + (Bf/3 + 0.5 m)]; active pressure PA = ½ Ka γ H² at H/3 with Rankine Ka = tan²(45° − φ′/2), φ' = 38°, taken as 0.24 for design. Stage 1 (abutment built and backfilled, before the superstructure): backfill top at the base of the girder seat, H = 8.5 − 1.8 m; stem weight of the part below the seat, 1.0 m × (8.5 − 1.8 − 0.9) m, at Bf/3; heel soil height 8.5 − 1.8 − 0.9 m. Stage 2 (superstructure erected, before live load): H = 8.5 m; stem area (1.0)(8.5 − 0.9) − (0.5)(1.8) m²; heel soil height 8.5 − 0.9 m; dead load 227 kN/m and shear 41.9 kN/m acting 8.5 − 1.8 = 6.7 m above the footing base. Stage 3 (final): stage 2 plus the live load 61.6 kN/m and the live-load surcharge thrust PLS = Ka γ HLS Habut with HLS = 0.6 m at Habut/2; the surcharge adds only this thrust, no vertical load on the heel. Eccentricity e = Bf/2 − Mtoe/PR, B′f = Bf − 2e (Eqn. 6-6), qapplied = PR/B′f. Sliding: FR = (W + Pv) tan δ (Eqn. 5-38), where W + Pv = PR, the total vertical load used for the eccentricity (stem, footing, soil over the toe and heel, plus the superstructure dead load in stages 2 and 3 and the live load in stage 3) with δ = φ = 38° (footing cast against Unit 1a), passive pressure ignored; the sliding force is PA in stage 1 and PA + V in stages 2 and 3 (the surcharge thrust is not added); FS = FR/Fsliding (Eqn. 5-40). Determine the initial vertical effective stress at the midpoint of the full thickness of Unit 1a (ground surface to 4.5 m depth) and of Unit 1b (4.5 to 6.0 m depth), in kPa.

For the settlement calculation, take σ′vo at the midpoint of each settlement layer, not of each soil unit: layer 1a (1.5 to 4.5 m) at 3.0 m depth, where σ′vo = 58.8 kPa, and layer 1b (4.5 to 6.0 m) at 5.25 m depth.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `sigma_vo_unit1a_kpa` | 44.1 | kPa | ±0.5 % |
| `sigma_vo_unit1b_kpa` | 95.6 | kPa | ±0.5 % |

---
### M4P-012

- Template: `fhwa-gec-06__ex-b-4`; family: `manual_v04.fhwa-gec-06`
- Source: Geotechnical Engineering Circular No. 6 - Shallow Foundations (FHWA-IF-02-054) (2002), Ex B-4, p. B-63, B-64, B-65, B-66, B-67, B-68, B-69, B-70, B-71, B-72, B-73, B-74, B-75, B-76, B-77, B-78, B-79, B-80, B-81

**Problem**

Given: Subsurface profile at the abutment is shown in Figure B4-1. Geometry of the abutment is shown in Figure B4-2. Abutment stem is located Bf/3 from the footing toe. Tstem = 1.0 m, TGS = 0.5 m, and Tf = 0.9 m. The height of the abutment, Habut, is 8.5 m, and the length is 25 m. There is no scour potential at this site. Frost penetration depth is 0.6 m (2 ft). Tolerable settlement is 25 mm (1.0 in). Find: Size the footing based on Service Load Design, Group I loads (allowable stress design method), considering both the settlement and bearing capacity. Check for overturning and sliding. [Figure B4-1, Boring B-1: Unit 1a, well-graded sand, 4.5 m thick from the ground surface, γ = 19.6 kN/m³, SPT N-values 14, 18, 25, 28, 25; Unit 1b, well-graded sand (saturated), 1.5 m thick, γ = 19.6 kN/m³, N-values 37, 33; the groundwater table at the top of Unit 1b; Unit 2, shale, 1.5 m shown, γ = 23.5 kN/m³, RQD = 80%, N-values >50. Figure B4-2: abutment of height Habut on a footing of width Bf and thickness Tf; stem of thickness Tstem with the stem and girder seat (width TGS) at its top carrying the superstructure; backfill behind the stem; toe length Dtoe in front.] Loads at the superstructure base per m of wall (Table B4-1), applied through the bearings at the girder seat: dead load D, axial 227 kN/m and shear 41.9 kN/m; live load L, axial 61.6 kN/m and shear 0. Group I factors γ = 1.0 and βD = βL = 1.0; the dead-load shear V = 41.9 kN/m is carried in the loading stages with the superstructure. Initial vertical effective stresses at layer midpoints are measured from the ground surface (Unit 1a midpoint at 2.25 m, Unit 1b midpoint at 5.25 m). Bearing: footing 0.9 m thick with 0.6 m cover, Df = 1.5 m; γw = 9.8 kN/m³; design friction angle φ' = 38° for Unit 1a (from Figures 4-1 and 4-2); Eqn. 5-14 with c = 0, strip footing (sγ = sq = 1.0), level base (bγ = bq = 1.0), dq = 1.0, q = γ Df with γ = 19.6 kN/m³; Nq = 48.9 and Nγ = 78.0 (Table 5-1, φ' = 38°); CWγ = 0.5 + 0.5 Dw/(1.5 Bf + Df) ≤ 1.0 (Eqn. 5-9) and CWq = 0.5 + 0.5 Dw/Df ≤ 1.0 (Eqn. 5-10), with Dw = 4.5 m and the upper-bound width Bf = 6 m for the correction factors; factor of safety 3.0; qult and qall written as a constant plus a coefficient times Bf. Settlement of the sand (shale settlement negligible): 2-on-1 strip distribution Δσv/q = Bf/(Bf + Z) (Figure 5-12) with Z from the footing base to the layer midpoint: Layer 1a from the footing base at 1.5 m to 4.5 m depth (Z = 1.5 m), Layer 1b from 4.5 to 6.0 m depth (Z = 3.75 m); σ'vo at each layer midpoint; Hough method (Eqn. 5-24), ΔH = Ho (1/C′) log[(σ'vo + Δσv)/σ'vo], with C′ = 108 for Layer 1a and C′ = 115 for Layer 1b (Figure 5-19). Footing stability, trial Bf = 5.2 m, per m of wall, moments about the toe: stem centreline at Bf/3 from the toe; the girder seat is 1.8 m high, the stem above it being a 0.5 m thick back wall on the rear half of the stem (centroid at Bf/3 + 0.25 m) and the superstructure load acting on the front half at Bf/3 − 0.25 m; γconcrete = 23.5 kN/m³ and backfill γ = 19.6 kN/m³; soil over the toe (Bf/3 − 0.5 m) wide and 0.6 m deep at its mid-length; soil over the heel (2Bf/3 − 0.5 m) wide with its centroid at 0.5[Bf + (Bf/3 + 0.5 m)]; active pressure PA = ½ Ka γ H² at H/3 with Rankine Ka = tan²(45° − φ′/2), φ' = 38°, taken as 0.24 for design. Stage 1 (abutment built and backfilled, before the superstructure): backfill top at the base of the girder seat, H = 8.5 − 1.8 m; stem weight of the part below the seat, 1.0 m × (8.5 − 1.8 − 0.9) m, at Bf/3; heel soil height 8.5 − 1.8 − 0.9 m. Stage 2 (superstructure erected, before live load): H = 8.5 m; stem area (1.0)(8.5 − 0.9) − (0.5)(1.8) m²; heel soil height 8.5 − 0.9 m; dead load 227 kN/m and shear 41.9 kN/m acting 8.5 − 1.8 = 6.7 m above the footing base. Stage 3 (final): stage 2 plus the live load 61.6 kN/m and the live-load surcharge thrust PLS = Ka γ HLS Habut with HLS = 0.6 m at Habut/2; the surcharge adds only this thrust, no vertical load on the heel. Eccentricity e = Bf/2 − Mtoe/PR, B′f = Bf − 2e (Eqn. 6-6), qapplied = PR/B′f. Sliding: FR = (W + Pv) tan δ (Eqn. 5-38), where W + Pv = PR, the total vertical load used for the eccentricity (stem, footing, soil over the toe and heel, plus the superstructure dead load in stages 2 and 3 and the live load in stage 3) with δ = φ = 38° (footing cast against Unit 1a), passive pressure ignored; the sliding force is PA in stage 1 and PA + V in stages 2 and 3 (the surcharge thrust is not added); FS = FR/Fsliding (Eqn. 5-40). Determine the groundwater correction factor CWγ (dimensionless).

For the settlement calculation, take σ′vo at the midpoint of each settlement layer, not of each soil unit: layer 1a (1.5 to 4.5 m) at 3.0 m depth, where σ′vo = 58.8 kPa, and layer 1b (4.5 to 6.0 m) at 5.25 m depth.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `c_w_gamma` | 0.7 | dimensionless | ±7.15 % |

---
### M4P-013

- Template: `fhwa-gec-06__ex-b-4`; family: `manual_v04.fhwa-gec-06`
- Source: Geotechnical Engineering Circular No. 6 - Shallow Foundations (FHWA-IF-02-054) (2002), Ex B-4, p. B-63, B-64, B-65, B-66, B-67, B-68, B-69, B-70, B-71, B-72, B-73, B-74, B-75, B-76, B-77, B-78, B-79, B-80, B-81

**Problem**

Given: Subsurface profile at the abutment is shown in Figure B4-1. Geometry of the abutment is shown in Figure B4-2. Abutment stem is located Bf/3 from the footing toe. Tstem = 1.0 m, TGS = 0.5 m, and Tf = 0.9 m. The height of the abutment, Habut, is 8.5 m, and the length is 25 m. There is no scour potential at this site. Frost penetration depth is 0.6 m (2 ft). Tolerable settlement is 25 mm (1.0 in). Find: Size the footing based on Service Load Design, Group I loads (allowable stress design method), considering both the settlement and bearing capacity. Check for overturning and sliding. [Figure B4-1, Boring B-1: Unit 1a, well-graded sand, 4.5 m thick from the ground surface, γ = 19.6 kN/m³, SPT N-values 14, 18, 25, 28, 25; Unit 1b, well-graded sand (saturated), 1.5 m thick, γ = 19.6 kN/m³, N-values 37, 33; the groundwater table at the top of Unit 1b; Unit 2, shale, 1.5 m shown, γ = 23.5 kN/m³, RQD = 80%, N-values >50. Figure B4-2: abutment of height Habut on a footing of width Bf and thickness Tf; stem of thickness Tstem with the stem and girder seat (width TGS) at its top carrying the superstructure; backfill behind the stem; toe length Dtoe in front.] Loads at the superstructure base per m of wall (Table B4-1), applied through the bearings at the girder seat: dead load D, axial 227 kN/m and shear 41.9 kN/m; live load L, axial 61.6 kN/m and shear 0. Group I factors γ = 1.0 and βD = βL = 1.0; the dead-load shear V = 41.9 kN/m is carried in the loading stages with the superstructure. Initial vertical effective stresses at layer midpoints are measured from the ground surface (Unit 1a midpoint at 2.25 m, Unit 1b midpoint at 5.25 m). Bearing: footing 0.9 m thick with 0.6 m cover, Df = 1.5 m; γw = 9.8 kN/m³; design friction angle φ' = 38° for Unit 1a (from Figures 4-1 and 4-2); Eqn. 5-14 with c = 0, strip footing (sγ = sq = 1.0), level base (bγ = bq = 1.0), dq = 1.0, q = γ Df with γ = 19.6 kN/m³; Nq = 48.9 and Nγ = 78.0 (Table 5-1, φ' = 38°); CWγ = 0.5 + 0.5 Dw/(1.5 Bf + Df) ≤ 1.0 (Eqn. 5-9) and CWq = 0.5 + 0.5 Dw/Df ≤ 1.0 (Eqn. 5-10), with Dw = 4.5 m and the upper-bound width Bf = 6 m for the correction factors; factor of safety 3.0; qult and qall written as a constant plus a coefficient times Bf. Settlement of the sand (shale settlement negligible): 2-on-1 strip distribution Δσv/q = Bf/(Bf + Z) (Figure 5-12) with Z from the footing base to the layer midpoint: Layer 1a from the footing base at 1.5 m to 4.5 m depth (Z = 1.5 m), Layer 1b from 4.5 to 6.0 m depth (Z = 3.75 m); σ'vo at each layer midpoint; Hough method (Eqn. 5-24), ΔH = Ho (1/C′) log[(σ'vo + Δσv)/σ'vo], with C′ = 108 for Layer 1a and C′ = 115 for Layer 1b (Figure 5-19). Footing stability, trial Bf = 5.2 m, per m of wall, moments about the toe: stem centreline at Bf/3 from the toe; the girder seat is 1.8 m high, the stem above it being a 0.5 m thick back wall on the rear half of the stem (centroid at Bf/3 + 0.25 m) and the superstructure load acting on the front half at Bf/3 − 0.25 m; γconcrete = 23.5 kN/m³ and backfill γ = 19.6 kN/m³; soil over the toe (Bf/3 − 0.5 m) wide and 0.6 m deep at its mid-length; soil over the heel (2Bf/3 − 0.5 m) wide with its centroid at 0.5[Bf + (Bf/3 + 0.5 m)]; active pressure PA = ½ Ka γ H² at H/3 with Rankine Ka = tan²(45° − φ′/2), φ' = 38°, taken as 0.24 for design. Stage 1 (abutment built and backfilled, before the superstructure): backfill top at the base of the girder seat, H = 8.5 − 1.8 m; stem weight of the part below the seat, 1.0 m × (8.5 − 1.8 − 0.9) m, at Bf/3; heel soil height 8.5 − 1.8 − 0.9 m. Stage 2 (superstructure erected, before live load): H = 8.5 m; stem area (1.0)(8.5 − 0.9) − (0.5)(1.8) m²; heel soil height 8.5 − 0.9 m; dead load 227 kN/m and shear 41.9 kN/m acting 8.5 − 1.8 = 6.7 m above the footing base. Stage 3 (final): stage 2 plus the live load 61.6 kN/m and the live-load surcharge thrust PLS = Ka γ HLS Habut with HLS = 0.6 m at Habut/2; the surcharge adds only this thrust, no vertical load on the heel. Eccentricity e = Bf/2 − Mtoe/PR, B′f = Bf − 2e (Eqn. 6-6), qapplied = PR/B′f. Sliding: FR = (W + Pv) tan δ (Eqn. 5-38), where W + Pv = PR, the total vertical load used for the eccentricity (stem, footing, soil over the toe and heel, plus the superstructure dead load in stages 2 and 3 and the live load in stage 3) with δ = φ = 38° (footing cast against Unit 1a), passive pressure ignored; the sliding force is PA in stage 1 and PA + V in stages 2 and 3 (the surcharge thrust is not added); FS = FR/Fsliding (Eqn. 5-40). Express the ultimate bearing capacity as qult = A + C Bf: determine the constant A, in kPa, and the coefficient C, in kPa per m of footing width.

For the settlement calculation, take σ′vo at the midpoint of each settlement layer, not of each soil unit: layer 1a (1.5 to 4.5 m) at 3.0 m depth, where σ′vo = 58.8 kPa, and layer 1b (4.5 to 6.0 m) at 5.25 m depth.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_ult_constant_kpa` | 1438 | kPa | ±0.5 % |
| `q_ult_coefficient_kpa_per_m` | 535 | kPa/m | ±2.6 % |

---
### M4P-014

- Template: `fhwa-gec-06__ex-b-4`; family: `manual_v04.fhwa-gec-06`
- Source: Geotechnical Engineering Circular No. 6 - Shallow Foundations (FHWA-IF-02-054) (2002), Ex B-4, p. B-63, B-64, B-65, B-66, B-67, B-68, B-69, B-70, B-71, B-72, B-73, B-74, B-75, B-76, B-77, B-78, B-79, B-80, B-81

**Problem**

Given: Subsurface profile at the abutment is shown in Figure B4-1. Geometry of the abutment is shown in Figure B4-2. Abutment stem is located Bf/3 from the footing toe. Tstem = 1.0 m, TGS = 0.5 m, and Tf = 0.9 m. The height of the abutment, Habut, is 8.5 m, and the length is 25 m. There is no scour potential at this site. Frost penetration depth is 0.6 m (2 ft). Tolerable settlement is 25 mm (1.0 in). Find: Size the footing based on Service Load Design, Group I loads (allowable stress design method), considering both the settlement and bearing capacity. Check for overturning and sliding. [Figure B4-1, Boring B-1: Unit 1a, well-graded sand, 4.5 m thick from the ground surface, γ = 19.6 kN/m³, SPT N-values 14, 18, 25, 28, 25; Unit 1b, well-graded sand (saturated), 1.5 m thick, γ = 19.6 kN/m³, N-values 37, 33; the groundwater table at the top of Unit 1b; Unit 2, shale, 1.5 m shown, γ = 23.5 kN/m³, RQD = 80%, N-values >50. Figure B4-2: abutment of height Habut on a footing of width Bf and thickness Tf; stem of thickness Tstem with the stem and girder seat (width TGS) at its top carrying the superstructure; backfill behind the stem; toe length Dtoe in front.] Loads at the superstructure base per m of wall (Table B4-1), applied through the bearings at the girder seat: dead load D, axial 227 kN/m and shear 41.9 kN/m; live load L, axial 61.6 kN/m and shear 0. Group I factors γ = 1.0 and βD = βL = 1.0; the dead-load shear V = 41.9 kN/m is carried in the loading stages with the superstructure. Initial vertical effective stresses at layer midpoints are measured from the ground surface (Unit 1a midpoint at 2.25 m, Unit 1b midpoint at 5.25 m). Bearing: footing 0.9 m thick with 0.6 m cover, Df = 1.5 m; γw = 9.8 kN/m³; design friction angle φ' = 38° for Unit 1a (from Figures 4-1 and 4-2); Eqn. 5-14 with c = 0, strip footing (sγ = sq = 1.0), level base (bγ = bq = 1.0), dq = 1.0, q = γ Df with γ = 19.6 kN/m³; Nq = 48.9 and Nγ = 78.0 (Table 5-1, φ' = 38°); CWγ = 0.5 + 0.5 Dw/(1.5 Bf + Df) ≤ 1.0 (Eqn. 5-9) and CWq = 0.5 + 0.5 Dw/Df ≤ 1.0 (Eqn. 5-10), with Dw = 4.5 m and the upper-bound width Bf = 6 m for the correction factors; factor of safety 3.0; qult and qall written as a constant plus a coefficient times Bf. Settlement of the sand (shale settlement negligible): 2-on-1 strip distribution Δσv/q = Bf/(Bf + Z) (Figure 5-12) with Z from the footing base to the layer midpoint: Layer 1a from the footing base at 1.5 m to 4.5 m depth (Z = 1.5 m), Layer 1b from 4.5 to 6.0 m depth (Z = 3.75 m); σ'vo at each layer midpoint; Hough method (Eqn. 5-24), ΔH = Ho (1/C′) log[(σ'vo + Δσv)/σ'vo], with C′ = 108 for Layer 1a and C′ = 115 for Layer 1b (Figure 5-19). Footing stability, trial Bf = 5.2 m, per m of wall, moments about the toe: stem centreline at Bf/3 from the toe; the girder seat is 1.8 m high, the stem above it being a 0.5 m thick back wall on the rear half of the stem (centroid at Bf/3 + 0.25 m) and the superstructure load acting on the front half at Bf/3 − 0.25 m; γconcrete = 23.5 kN/m³ and backfill γ = 19.6 kN/m³; soil over the toe (Bf/3 − 0.5 m) wide and 0.6 m deep at its mid-length; soil over the heel (2Bf/3 − 0.5 m) wide with its centroid at 0.5[Bf + (Bf/3 + 0.5 m)]; active pressure PA = ½ Ka γ H² at H/3 with Rankine Ka = tan²(45° − φ′/2), φ' = 38°, taken as 0.24 for design. Stage 1 (abutment built and backfilled, before the superstructure): backfill top at the base of the girder seat, H = 8.5 − 1.8 m; stem weight of the part below the seat, 1.0 m × (8.5 − 1.8 − 0.9) m, at Bf/3; heel soil height 8.5 − 1.8 − 0.9 m. Stage 2 (superstructure erected, before live load): H = 8.5 m; stem area (1.0)(8.5 − 0.9) − (0.5)(1.8) m²; heel soil height 8.5 − 0.9 m; dead load 227 kN/m and shear 41.9 kN/m acting 8.5 − 1.8 = 6.7 m above the footing base. Stage 3 (final): stage 2 plus the live load 61.6 kN/m and the live-load surcharge thrust PLS = Ka γ HLS Habut with HLS = 0.6 m at Habut/2; the surcharge adds only this thrust, no vertical load on the heel. Eccentricity e = Bf/2 − Mtoe/PR, B′f = Bf − 2e (Eqn. 6-6), qapplied = PR/B′f. Sliding: FR = (W + Pv) tan δ (Eqn. 5-38), where W + Pv = PR, the total vertical load used for the eccentricity (stem, footing, soil over the toe and heel, plus the superstructure dead load in stages 2 and 3 and the live load in stage 3) with δ = φ = 38° (footing cast against Unit 1a), passive pressure ignored; the sliding force is PA in stage 1 and PA + V in stages 2 and 3 (the surcharge thrust is not added); FS = FR/Fsliding (Eqn. 5-40). Express the allowable bearing capacity as qall = A + C Bf: determine the constant A, in kPa, and the coefficient C, in kPa per m of footing width.

For the settlement calculation, take σ′vo at the midpoint of each settlement layer, not of each soil unit: layer 1a (1.5 to 4.5 m) at 3.0 m depth, where σ′vo = 58.8 kPa, and layer 1b (4.5 to 6.0 m) at 5.25 m depth.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_all_constant_kpa` | 479 | kPa | ±0.5 % |
| `q_all_coefficient_kpa_per_m` | 178 | kPa/m | ±2.9 % |

---
### M4P-015

- Template: `fhwa-gec-06__ex-b-4`; family: `manual_v04.fhwa-gec-06`
- Source: Geotechnical Engineering Circular No. 6 - Shallow Foundations (FHWA-IF-02-054) (2002), Ex B-4, p. B-63, B-64, B-65, B-66, B-67, B-68, B-69, B-70, B-71, B-72, B-73, B-74, B-75, B-76, B-77, B-78, B-79, B-80, B-81

**Problem**

Given: Subsurface profile at the abutment is shown in Figure B4-1. Geometry of the abutment is shown in Figure B4-2. Abutment stem is located Bf/3 from the footing toe. Tstem = 1.0 m, TGS = 0.5 m, and Tf = 0.9 m. The height of the abutment, Habut, is 8.5 m, and the length is 25 m. There is no scour potential at this site. Frost penetration depth is 0.6 m (2 ft). Tolerable settlement is 25 mm (1.0 in). Find: Size the footing based on Service Load Design, Group I loads (allowable stress design method), considering both the settlement and bearing capacity. Check for overturning and sliding. [Figure B4-1, Boring B-1: Unit 1a, well-graded sand, 4.5 m thick from the ground surface, γ = 19.6 kN/m³, SPT N-values 14, 18, 25, 28, 25; Unit 1b, well-graded sand (saturated), 1.5 m thick, γ = 19.6 kN/m³, N-values 37, 33; the groundwater table at the top of Unit 1b; Unit 2, shale, 1.5 m shown, γ = 23.5 kN/m³, RQD = 80%, N-values >50. Figure B4-2: abutment of height Habut on a footing of width Bf and thickness Tf; stem of thickness Tstem with the stem and girder seat (width TGS) at its top carrying the superstructure; backfill behind the stem; toe length Dtoe in front.] Loads at the superstructure base per m of wall (Table B4-1), applied through the bearings at the girder seat: dead load D, axial 227 kN/m and shear 41.9 kN/m; live load L, axial 61.6 kN/m and shear 0. Group I factors γ = 1.0 and βD = βL = 1.0; the dead-load shear V = 41.9 kN/m is carried in the loading stages with the superstructure. Initial vertical effective stresses at layer midpoints are measured from the ground surface (Unit 1a midpoint at 2.25 m, Unit 1b midpoint at 5.25 m). Bearing: footing 0.9 m thick with 0.6 m cover, Df = 1.5 m; γw = 9.8 kN/m³; design friction angle φ' = 38° for Unit 1a (from Figures 4-1 and 4-2); Eqn. 5-14 with c = 0, strip footing (sγ = sq = 1.0), level base (bγ = bq = 1.0), dq = 1.0, q = γ Df with γ = 19.6 kN/m³; Nq = 48.9 and Nγ = 78.0 (Table 5-1, φ' = 38°); CWγ = 0.5 + 0.5 Dw/(1.5 Bf + Df) ≤ 1.0 (Eqn. 5-9) and CWq = 0.5 + 0.5 Dw/Df ≤ 1.0 (Eqn. 5-10), with Dw = 4.5 m and the upper-bound width Bf = 6 m for the correction factors; factor of safety 3.0; qult and qall written as a constant plus a coefficient times Bf. Settlement of the sand (shale settlement negligible): 2-on-1 strip distribution Δσv/q = Bf/(Bf + Z) (Figure 5-12) with Z from the footing base to the layer midpoint: Layer 1a from the footing base at 1.5 m to 4.5 m depth (Z = 1.5 m), Layer 1b from 4.5 to 6.0 m depth (Z = 3.75 m); σ'vo at each layer midpoint; Hough method (Eqn. 5-24), ΔH = Ho (1/C′) log[(σ'vo + Δσv)/σ'vo], with C′ = 108 for Layer 1a and C′ = 115 for Layer 1b (Figure 5-19). Footing stability, trial Bf = 5.2 m, per m of wall, moments about the toe: stem centreline at Bf/3 from the toe; the girder seat is 1.8 m high, the stem above it being a 0.5 m thick back wall on the rear half of the stem (centroid at Bf/3 + 0.25 m) and the superstructure load acting on the front half at Bf/3 − 0.25 m; γconcrete = 23.5 kN/m³ and backfill γ = 19.6 kN/m³; soil over the toe (Bf/3 − 0.5 m) wide and 0.6 m deep at its mid-length; soil over the heel (2Bf/3 − 0.5 m) wide with its centroid at 0.5[Bf + (Bf/3 + 0.5 m)]; active pressure PA = ½ Ka γ H² at H/3 with Rankine Ka = tan²(45° − φ′/2), φ' = 38°, taken as 0.24 for design. Stage 1 (abutment built and backfilled, before the superstructure): backfill top at the base of the girder seat, H = 8.5 − 1.8 m; stem weight of the part below the seat, 1.0 m × (8.5 − 1.8 − 0.9) m, at Bf/3; heel soil height 8.5 − 1.8 − 0.9 m. Stage 2 (superstructure erected, before live load): H = 8.5 m; stem area (1.0)(8.5 − 0.9) − (0.5)(1.8) m²; heel soil height 8.5 − 0.9 m; dead load 227 kN/m and shear 41.9 kN/m acting 8.5 − 1.8 = 6.7 m above the footing base. Stage 3 (final): stage 2 plus the live load 61.6 kN/m and the live-load surcharge thrust PLS = Ka γ HLS Habut with HLS = 0.6 m at Habut/2; the surcharge adds only this thrust, no vertical load on the heel. Eccentricity e = Bf/2 − Mtoe/PR, B′f = Bf − 2e (Eqn. 6-6), qapplied = PR/B′f. Sliding: FR = (W + Pv) tan δ (Eqn. 5-38), where W + Pv = PR, the total vertical load used for the eccentricity (stem, footing, soil over the toe and heel, plus the superstructure dead load in stages 2 and 3 and the live load in stage 3) with δ = φ = 38° (footing cast against Unit 1a), passive pressure ignored; the sliding force is PA in stage 1 and PA + V in stages 2 and 3 (the surcharge thrust is not added); FS = FR/Fsliding (Eqn. 5-40). For an applied stress of 240 kPa on a footing of width Bf = 3.0 m, determine the settlement of Layer 1a and of Layer 1b and the total settlement, in mm.

For the settlement calculation, take σ′vo at the midpoint of each settlement layer, not of each soil unit: layer 1a (1.5 to 4.5 m) at 3.0 m depth, where σ′vo = 58.8 kPa, and layer 1b (4.5 to 6.0 m) at 5.25 m depth.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `settlement_unit1a_mm` | 16 | mm | ±3.13 % |
| `settlement_unit1b_mm` | 4 | mm | ±12.5 % |
| `settlement_total_mm` | 20 | mm | ±25 % |

---
### M4P-016

- Template: `fhwa-gec-06__ex-b-4`; family: `manual_v04.fhwa-gec-06`
- Source: Geotechnical Engineering Circular No. 6 - Shallow Foundations (FHWA-IF-02-054) (2002), Ex B-4, p. B-63, B-64, B-65, B-66, B-67, B-68, B-69, B-70, B-71, B-72, B-73, B-74, B-75, B-76, B-77, B-78, B-79, B-80, B-81

**Problem**

Given: Subsurface profile at the abutment is shown in Figure B4-1. Geometry of the abutment is shown in Figure B4-2. Abutment stem is located Bf/3 from the footing toe. Tstem = 1.0 m, TGS = 0.5 m, and Tf = 0.9 m. The height of the abutment, Habut, is 8.5 m, and the length is 25 m. There is no scour potential at this site. Frost penetration depth is 0.6 m (2 ft). Tolerable settlement is 25 mm (1.0 in). Find: Size the footing based on Service Load Design, Group I loads (allowable stress design method), considering both the settlement and bearing capacity. Check for overturning and sliding. [Figure B4-1, Boring B-1: Unit 1a, well-graded sand, 4.5 m thick from the ground surface, γ = 19.6 kN/m³, SPT N-values 14, 18, 25, 28, 25; Unit 1b, well-graded sand (saturated), 1.5 m thick, γ = 19.6 kN/m³, N-values 37, 33; the groundwater table at the top of Unit 1b; Unit 2, shale, 1.5 m shown, γ = 23.5 kN/m³, RQD = 80%, N-values >50. Figure B4-2: abutment of height Habut on a footing of width Bf and thickness Tf; stem of thickness Tstem with the stem and girder seat (width TGS) at its top carrying the superstructure; backfill behind the stem; toe length Dtoe in front.] Loads at the superstructure base per m of wall (Table B4-1), applied through the bearings at the girder seat: dead load D, axial 227 kN/m and shear 41.9 kN/m; live load L, axial 61.6 kN/m and shear 0. Group I factors γ = 1.0 and βD = βL = 1.0; the dead-load shear V = 41.9 kN/m is carried in the loading stages with the superstructure. Initial vertical effective stresses at layer midpoints are measured from the ground surface (Unit 1a midpoint at 2.25 m, Unit 1b midpoint at 5.25 m). Bearing: footing 0.9 m thick with 0.6 m cover, Df = 1.5 m; γw = 9.8 kN/m³; design friction angle φ' = 38° for Unit 1a (from Figures 4-1 and 4-2); Eqn. 5-14 with c = 0, strip footing (sγ = sq = 1.0), level base (bγ = bq = 1.0), dq = 1.0, q = γ Df with γ = 19.6 kN/m³; Nq = 48.9 and Nγ = 78.0 (Table 5-1, φ' = 38°); CWγ = 0.5 + 0.5 Dw/(1.5 Bf + Df) ≤ 1.0 (Eqn. 5-9) and CWq = 0.5 + 0.5 Dw/Df ≤ 1.0 (Eqn. 5-10), with Dw = 4.5 m and the upper-bound width Bf = 6 m for the correction factors; factor of safety 3.0; qult and qall written as a constant plus a coefficient times Bf. Settlement of the sand (shale settlement negligible): 2-on-1 strip distribution Δσv/q = Bf/(Bf + Z) (Figure 5-12) with Z from the footing base to the layer midpoint: Layer 1a from the footing base at 1.5 m to 4.5 m depth (Z = 1.5 m), Layer 1b from 4.5 to 6.0 m depth (Z = 3.75 m); σ'vo at each layer midpoint; Hough method (Eqn. 5-24), ΔH = Ho (1/C′) log[(σ'vo + Δσv)/σ'vo], with C′ = 108 for Layer 1a and C′ = 115 for Layer 1b (Figure 5-19). Footing stability, trial Bf = 5.2 m, per m of wall, moments about the toe: stem centreline at Bf/3 from the toe; the girder seat is 1.8 m high, the stem above it being a 0.5 m thick back wall on the rear half of the stem (centroid at Bf/3 + 0.25 m) and the superstructure load acting on the front half at Bf/3 − 0.25 m; γconcrete = 23.5 kN/m³ and backfill γ = 19.6 kN/m³; soil over the toe (Bf/3 − 0.5 m) wide and 0.6 m deep at its mid-length; soil over the heel (2Bf/3 − 0.5 m) wide with its centroid at 0.5[Bf + (Bf/3 + 0.5 m)]; active pressure PA = ½ Ka γ H² at H/3 with Rankine Ka = tan²(45° − φ′/2), φ' = 38°, taken as 0.24 for design. Stage 1 (abutment built and backfilled, before the superstructure): backfill top at the base of the girder seat, H = 8.5 − 1.8 m; stem weight of the part below the seat, 1.0 m × (8.5 − 1.8 − 0.9) m, at Bf/3; heel soil height 8.5 − 1.8 − 0.9 m. Stage 2 (superstructure erected, before live load): H = 8.5 m; stem area (1.0)(8.5 − 0.9) − (0.5)(1.8) m²; heel soil height 8.5 − 0.9 m; dead load 227 kN/m and shear 41.9 kN/m acting 8.5 − 1.8 = 6.7 m above the footing base. Stage 3 (final): stage 2 plus the live load 61.6 kN/m and the live-load surcharge thrust PLS = Ka γ HLS Habut with HLS = 0.6 m at Habut/2; the surcharge adds only this thrust, no vertical load on the heel. Eccentricity e = Bf/2 − Mtoe/PR, B′f = Bf − 2e (Eqn. 6-6), qapplied = PR/B′f. Sliding: FR = (W + Pv) tan δ (Eqn. 5-38), where W + Pv = PR, the total vertical load used for the eccentricity (stem, footing, soil over the toe and heel, plus the superstructure dead load in stages 2 and 3 and the live load in stage 3) with δ = φ = 38° (footing cast against Unit 1a), passive pressure ignored; the sliding force is PA in stage 1 and PA + V in stages 2 and 3 (the surcharge thrust is not added); FS = FR/Fsliding (Eqn. 5-40). For loading stage 1 (intermediate construction step 1) with Bf = 5.2 m, determine the active earth pressure load PA, in kN/m, the total vertical load PR, in kN/m, the applied bearing stress on the effective width, in kPa, and the factor of safety against sliding (dimensionless).

For the settlement calculation, take σ′vo at the midpoint of each settlement layer, not of each soil unit: layer 1a (1.5 to 4.5 m) at 3.0 m depth, where σ′vo = 58.8 kPa, and layer 1b (4.5 to 6.0 m) at 5.25 m depth.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `p_a_kn_per_m` | 106 | kN/m | ±0.5 % |
| `p_r_kn_per_m` | 599 | kN/m | ±0.5 % |
| `q_applied_kpa` | 116 | kPa | ±0.5 % |
| `fs_sliding` | 4.4 | dimensionless | ±1.14 % |

---
### M4P-017

- Template: `fhwa-gec-06__ex-b-4`; family: `manual_v04.fhwa-gec-06`
- Source: Geotechnical Engineering Circular No. 6 - Shallow Foundations (FHWA-IF-02-054) (2002), Ex B-4, p. B-63, B-64, B-65, B-66, B-67, B-68, B-69, B-70, B-71, B-72, B-73, B-74, B-75, B-76, B-77, B-78, B-79, B-80, B-81

**Problem**

Given: Subsurface profile at the abutment is shown in Figure B4-1. Geometry of the abutment is shown in Figure B4-2. Abutment stem is located Bf/3 from the footing toe. Tstem = 1.0 m, TGS = 0.5 m, and Tf = 0.9 m. The height of the abutment, Habut, is 8.5 m, and the length is 25 m. There is no scour potential at this site. Frost penetration depth is 0.6 m (2 ft). Tolerable settlement is 25 mm (1.0 in). Find: Size the footing based on Service Load Design, Group I loads (allowable stress design method), considering both the settlement and bearing capacity. Check for overturning and sliding. [Figure B4-1, Boring B-1: Unit 1a, well-graded sand, 4.5 m thick from the ground surface, γ = 19.6 kN/m³, SPT N-values 14, 18, 25, 28, 25; Unit 1b, well-graded sand (saturated), 1.5 m thick, γ = 19.6 kN/m³, N-values 37, 33; the groundwater table at the top of Unit 1b; Unit 2, shale, 1.5 m shown, γ = 23.5 kN/m³, RQD = 80%, N-values >50. Figure B4-2: abutment of height Habut on a footing of width Bf and thickness Tf; stem of thickness Tstem with the stem and girder seat (width TGS) at its top carrying the superstructure; backfill behind the stem; toe length Dtoe in front.] Loads at the superstructure base per m of wall (Table B4-1), applied through the bearings at the girder seat: dead load D, axial 227 kN/m and shear 41.9 kN/m; live load L, axial 61.6 kN/m and shear 0. Group I factors γ = 1.0 and βD = βL = 1.0; the dead-load shear V = 41.9 kN/m is carried in the loading stages with the superstructure. Initial vertical effective stresses at layer midpoints are measured from the ground surface (Unit 1a midpoint at 2.25 m, Unit 1b midpoint at 5.25 m). Bearing: footing 0.9 m thick with 0.6 m cover, Df = 1.5 m; γw = 9.8 kN/m³; design friction angle φ' = 38° for Unit 1a (from Figures 4-1 and 4-2); Eqn. 5-14 with c = 0, strip footing (sγ = sq = 1.0), level base (bγ = bq = 1.0), dq = 1.0, q = γ Df with γ = 19.6 kN/m³; Nq = 48.9 and Nγ = 78.0 (Table 5-1, φ' = 38°); CWγ = 0.5 + 0.5 Dw/(1.5 Bf + Df) ≤ 1.0 (Eqn. 5-9) and CWq = 0.5 + 0.5 Dw/Df ≤ 1.0 (Eqn. 5-10), with Dw = 4.5 m and the upper-bound width Bf = 6 m for the correction factors; factor of safety 3.0; qult and qall written as a constant plus a coefficient times Bf. Settlement of the sand (shale settlement negligible): 2-on-1 strip distribution Δσv/q = Bf/(Bf + Z) (Figure 5-12) with Z from the footing base to the layer midpoint: Layer 1a from the footing base at 1.5 m to 4.5 m depth (Z = 1.5 m), Layer 1b from 4.5 to 6.0 m depth (Z = 3.75 m); σ'vo at each layer midpoint; Hough method (Eqn. 5-24), ΔH = Ho (1/C′) log[(σ'vo + Δσv)/σ'vo], with C′ = 108 for Layer 1a and C′ = 115 for Layer 1b (Figure 5-19). Footing stability, trial Bf = 5.2 m, per m of wall, moments about the toe: stem centreline at Bf/3 from the toe; the girder seat is 1.8 m high, the stem above it being a 0.5 m thick back wall on the rear half of the stem (centroid at Bf/3 + 0.25 m) and the superstructure load acting on the front half at Bf/3 − 0.25 m; γconcrete = 23.5 kN/m³ and backfill γ = 19.6 kN/m³; soil over the toe (Bf/3 − 0.5 m) wide and 0.6 m deep at its mid-length; soil over the heel (2Bf/3 − 0.5 m) wide with its centroid at 0.5[Bf + (Bf/3 + 0.5 m)]; active pressure PA = ½ Ka γ H² at H/3 with Rankine Ka = tan²(45° − φ′/2), φ' = 38°, taken as 0.24 for design. Stage 1 (abutment built and backfilled, before the superstructure): backfill top at the base of the girder seat, H = 8.5 − 1.8 m; stem weight of the part below the seat, 1.0 m × (8.5 − 1.8 − 0.9) m, at Bf/3; heel soil height 8.5 − 1.8 − 0.9 m. Stage 2 (superstructure erected, before live load): H = 8.5 m; stem area (1.0)(8.5 − 0.9) − (0.5)(1.8) m²; heel soil height 8.5 − 0.9 m; dead load 227 kN/m and shear 41.9 kN/m acting 8.5 − 1.8 = 6.7 m above the footing base. Stage 3 (final): stage 2 plus the live load 61.6 kN/m and the live-load surcharge thrust PLS = Ka γ HLS Habut with HLS = 0.6 m at Habut/2; the surcharge adds only this thrust, no vertical load on the heel. Eccentricity e = Bf/2 − Mtoe/PR, B′f = Bf − 2e (Eqn. 6-6), qapplied = PR/B′f. Sliding: FR = (W + Pv) tan δ (Eqn. 5-38), where W + Pv = PR, the total vertical load used for the eccentricity (stem, footing, soil over the toe and heel, plus the superstructure dead load in stages 2 and 3 and the live load in stage 3) with δ = φ = 38° (footing cast against Unit 1a), passive pressure ignored; the sliding force is PA in stage 1 and PA + V in stages 2 and 3 (the surcharge thrust is not added); FS = FR/Fsliding (Eqn. 5-40). For loading stage 2 (intermediate construction step 2) with Bf = 5.2 m, determine the active earth pressure load PA, in kN/m, the total vertical load PR, in kN/m, the eccentricity e, in m, the applied bearing stress on the effective width, in kPa, and the factor of safety against sliding (dimensionless).

For the settlement calculation, take σ′vo at the midpoint of each settlement layer, not of each soil unit: layer 1a (1.5 to 4.5 m) at 3.0 m depth, where σ′vo = 58.8 kPa, and layer 1b (4.5 to 6.0 m) at 5.25 m depth.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `p_a_kn_per_m` | 170 | kN/m | ±2.95 % |
| `p_r_kn_per_m` | 951 | kN/m | ±0.5 % |
| `e_m` | 0.72 | m | ±1 % |
| `q_applied_kpa` | 253 | kPa | ±0.5 % |
| `fs_sliding` | 3.5 | dimensionless | ±1.43 % |

---
### M4P-018

- Template: `fhwa-gec-06__ex-b-4`; family: `manual_v04.fhwa-gec-06`
- Source: Geotechnical Engineering Circular No. 6 - Shallow Foundations (FHWA-IF-02-054) (2002), Ex B-4, p. B-63, B-64, B-65, B-66, B-67, B-68, B-69, B-70, B-71, B-72, B-73, B-74, B-75, B-76, B-77, B-78, B-79, B-80, B-81

**Problem**

Given: Subsurface profile at the abutment is shown in Figure B4-1. Geometry of the abutment is shown in Figure B4-2. Abutment stem is located Bf/3 from the footing toe. Tstem = 1.0 m, TGS = 0.5 m, and Tf = 0.9 m. The height of the abutment, Habut, is 8.5 m, and the length is 25 m. There is no scour potential at this site. Frost penetration depth is 0.6 m (2 ft). Tolerable settlement is 25 mm (1.0 in). Find: Size the footing based on Service Load Design, Group I loads (allowable stress design method), considering both the settlement and bearing capacity. Check for overturning and sliding. [Figure B4-1, Boring B-1: Unit 1a, well-graded sand, 4.5 m thick from the ground surface, γ = 19.6 kN/m³, SPT N-values 14, 18, 25, 28, 25; Unit 1b, well-graded sand (saturated), 1.5 m thick, γ = 19.6 kN/m³, N-values 37, 33; the groundwater table at the top of Unit 1b; Unit 2, shale, 1.5 m shown, γ = 23.5 kN/m³, RQD = 80%, N-values >50. Figure B4-2: abutment of height Habut on a footing of width Bf and thickness Tf; stem of thickness Tstem with the stem and girder seat (width TGS) at its top carrying the superstructure; backfill behind the stem; toe length Dtoe in front.] Loads at the superstructure base per m of wall (Table B4-1), applied through the bearings at the girder seat: dead load D, axial 227 kN/m and shear 41.9 kN/m; live load L, axial 61.6 kN/m and shear 0. Group I factors γ = 1.0 and βD = βL = 1.0; the dead-load shear V = 41.9 kN/m is carried in the loading stages with the superstructure. Initial vertical effective stresses at layer midpoints are measured from the ground surface (Unit 1a midpoint at 2.25 m, Unit 1b midpoint at 5.25 m). Bearing: footing 0.9 m thick with 0.6 m cover, Df = 1.5 m; γw = 9.8 kN/m³; design friction angle φ' = 38° for Unit 1a (from Figures 4-1 and 4-2); Eqn. 5-14 with c = 0, strip footing (sγ = sq = 1.0), level base (bγ = bq = 1.0), dq = 1.0, q = γ Df with γ = 19.6 kN/m³; Nq = 48.9 and Nγ = 78.0 (Table 5-1, φ' = 38°); CWγ = 0.5 + 0.5 Dw/(1.5 Bf + Df) ≤ 1.0 (Eqn. 5-9) and CWq = 0.5 + 0.5 Dw/Df ≤ 1.0 (Eqn. 5-10), with Dw = 4.5 m and the upper-bound width Bf = 6 m for the correction factors; factor of safety 3.0; qult and qall written as a constant plus a coefficient times Bf. Settlement of the sand (shale settlement negligible): 2-on-1 strip distribution Δσv/q = Bf/(Bf + Z) (Figure 5-12) with Z from the footing base to the layer midpoint: Layer 1a from the footing base at 1.5 m to 4.5 m depth (Z = 1.5 m), Layer 1b from 4.5 to 6.0 m depth (Z = 3.75 m); σ'vo at each layer midpoint; Hough method (Eqn. 5-24), ΔH = Ho (1/C′) log[(σ'vo + Δσv)/σ'vo], with C′ = 108 for Layer 1a and C′ = 115 for Layer 1b (Figure 5-19). Footing stability, trial Bf = 5.2 m, per m of wall, moments about the toe: stem centreline at Bf/3 from the toe; the girder seat is 1.8 m high, the stem above it being a 0.5 m thick back wall on the rear half of the stem (centroid at Bf/3 + 0.25 m) and the superstructure load acting on the front half at Bf/3 − 0.25 m; γconcrete = 23.5 kN/m³ and backfill γ = 19.6 kN/m³; soil over the toe (Bf/3 − 0.5 m) wide and 0.6 m deep at its mid-length; soil over the heel (2Bf/3 − 0.5 m) wide with its centroid at 0.5[Bf + (Bf/3 + 0.5 m)]; active pressure PA = ½ Ka γ H² at H/3 with Rankine Ka = tan²(45° − φ′/2), φ' = 38°, taken as 0.24 for design. Stage 1 (abutment built and backfilled, before the superstructure): backfill top at the base of the girder seat, H = 8.5 − 1.8 m; stem weight of the part below the seat, 1.0 m × (8.5 − 1.8 − 0.9) m, at Bf/3; heel soil height 8.5 − 1.8 − 0.9 m. Stage 2 (superstructure erected, before live load): H = 8.5 m; stem area (1.0)(8.5 − 0.9) − (0.5)(1.8) m²; heel soil height 8.5 − 0.9 m; dead load 227 kN/m and shear 41.9 kN/m acting 8.5 − 1.8 = 6.7 m above the footing base. Stage 3 (final): stage 2 plus the live load 61.6 kN/m and the live-load surcharge thrust PLS = Ka γ HLS Habut with HLS = 0.6 m at Habut/2; the surcharge adds only this thrust, no vertical load on the heel. Eccentricity e = Bf/2 − Mtoe/PR, B′f = Bf − 2e (Eqn. 6-6), qapplied = PR/B′f. Sliding: FR = (W + Pv) tan δ (Eqn. 5-38), where W + Pv = PR, the total vertical load used for the eccentricity (stem, footing, soil over the toe and heel, plus the superstructure dead load in stages 2 and 3 and the live load in stage 3) with δ = φ = 38° (footing cast against Unit 1a), passive pressure ignored; the sliding force is PA in stage 1 and PA + V in stages 2 and 3 (the surcharge thrust is not added); FS = FR/Fsliding (Eqn. 5-40). For the final loading stage 3 with Bf = 5.2 m, determine the live-load surcharge thrust PLS, in kN/m, the total vertical load PR, in kN/m, the eccentricity e, in m, the applied bearing stress on the effective width, in kPa, and the factor of safety against sliding (dimensionless).

For the settlement calculation, take σ′vo at the midpoint of each settlement layer, not of each soil unit: layer 1a (1.5 to 4.5 m) at 3.0 m depth, where σ′vo = 58.8 kPa, and layer 1b (4.5 to 6.0 m) at 5.25 m depth.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `p_ls_kn_per_m` | 24 | kN/m | ±0.5 % |
| `p_r_kn_per_m` | 1013 | kN/m | ±0.5 % |
| `e_m` | 0.84 | m | ±1 % |
| `q_applied_kpa` | 288 | kPa | ±0.5 % |
| `fs_sliding` | 3.7 | dimensionless | ±1.36 % |

---
### M4P-061

- Template: `fhwa-gec-11-vol2__e2`; family: `manual_v04.fhwa-gec-11-vol2`
- Source: Geotechnical Engineering Circular No. 11 - Design and Construction of MSE Walls and Reinforced Soil Slopes, Vol. II (FHWA-NHI-10-025) (2010), E2, p. E2-1, E2-2, E2-3, E2-4, E2-5, E2-6, E2-7, E2-8, E2-9, E2-10

**Problem**

This example problem demonstrates the strength limit state bearing resistance analyses of an MSE wall with various foundation conditions. A flat bearing surface with and without a high groundwater condition, and a sloping toe without groundwater are examined. The MSE wall configuration to be analyzed is shown in Figure E.2-1 (and in Figure E.1-1). [Figure E.2-1: reinforced zone of height H = 20 ft and reinforcement length L = 18 ft; above the wall face a 2H:1V (1 vertical on 2 horizontal) backslope rises 9 ft to a level surface carrying the traffic surcharge q.] This MSE wall is (assumed to be) a "simple" structure and, therefore, is analyzed with the load factors that typically control external stability analyses (see Figure 4-1). See Example E1 for Steps 1 – 11. However, for these computations, bearing resistances are computed (for several cases) in lieu of defined bearing resistances. Step 2. Establish Project Parameters: Foundation soil, φ'f = 30°, γf = 125 pcf. Factored bearing resistance of foundation soil: for service limit consideration, qnf-ser = 7.5 ksf for 1-inch of total settlement; for strength limit consideration, qnf-str is to be determined. Reinforced wall fill, φ'r = 34°, γr = 125 pcf, pH = 7.3, maximum size ¾-inch. Retained backfill, φ'b = 30°, γb = 125 pcf. Traffic Load: The traffic load is on the level surface of the retained backfill. For external stability, traffic load for walls parallel to traffic and more than 1-ft behind the backface of the MSE wall is represented by an equivalent height of soil, heq equal to 2.0 ft. E2-1: It is not obvious whether the strength or the service (i.e., settlement) limit state controls. Therefore, check both. E2-2 Calculations with groundwater near surface: Compute Strength I (max) limit state bearing resistance and CDR assuming groundwater is 12 ft below the ground surface, as illustrated in Figure E.2-2 (Note: Bf = L′ for MSE wall design). E2-3 Calculations with toe slope and without groundwater: Compute Strength I (max) limit state bearing resistance and CDR assuming with sloping toe and no groundwater, as illustrated in Figure E.2-3, and with the following geometry: B = L − 2 eB = 12.46 ft; b = 4 ft (distance from the wall toe to the slope crest); Df = assume = 0; I = 18.4° (3H:1V). Unfactored loads per lineal foot of wall, from Example E1: FH1 = 18.46 k/lft and FV1 = 4.16 k/lft (thrust of the retained backfill, F1 = ½ γb h² Kab with h = 29 ft, Kab = 0.360, inclined at I = 12.7°); FH2 = 2.55 k/lft and FV2 = 0.57 k/lft (traffic surcharge q = 250 psf); V1 = 45.0 k/lft (reinforced zone, γr H L) and V2 = 10.12 k/lft (sloping fill over the reinforced zone, ½ γr L (h − H)). Moment arms about the centre of the wall base: FH1 at 9.67 ft, FH2 at 14.5 ft, V1 at 0, V2 at 3 ft and FV1 and FV2 at 9 ft (the back of the reinforced zone); FH1 and FH2 overturn, V2, FV1 and FV2 resist. Service limit state: load factors 1.00 on all loads; eccentricity eb-ser = (overturning moments − resisting moments about the base centre)/(V1 + V2 + FV1 + FV2); service bearing stress qv-service = (V1 + V2 + FV1 + FV2)/(L − 2 eb-ser), Meyerhof-type distribution, L = 18 ft. Strength I (max), from Example E1: the factored vertical load on the base is 81.65 k/lft and its eccentricity is eB = 2.77 ft; the factored bearing stress is σV-F = ΣV/(L − 2 eB). Bearing resistance factor φb = 0.65 (Table E2-5.2); factored bearing resistance qR = φb qn (Eq. 4-23); capacity to demand ratio CDR = qR/σV-F. Nominal bearing resistance of the flat base without groundwater by Eq. 4-22 with no embedment term: qn = cf Nc + 0.5 L' γf Nγ, with cf = 0, L' = L − 2 eB and Nγ = 22.4 (Table 4-6, φ'f = 30°). With groundwater (Eq. 4-22 and AASHTO 10.6.3.1.2a-1, no cohesion): qn = 0.5 L' γf Nγ Cwγ, using the moist unit weight γf = 125 pcf; Cwγ from AASHTO Table 10.6.3.1.2a-2: Cwγ = 0.5 at Dw = 0.0 and at Dw = Df, Cwγ = 1.0 at Dw > 1.5 L' + Df (Dw measured from the ground surface in front of the wall), interpolated linearly for intermediate positions of the groundwater table; wall embedment Df = 2 ft. With the sloping toe, Nγ is replaced by Nγq (AASHTO 10.6.3.1.2c): qn = 0.5 L' γf Nγq, with Nγq = 18 read from AASHTO Figure 10.6.3.1.2c-2 for φ'f = 30°, b/B = 0.32 and β = 18.4°. For the service limit state, determine the eccentricity eb-ser at the wall base, in ft, and the service bearing stress qv-service, in ksf.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `e_b_ser_ft` | 2.38 | ft | ±0.5 % |
| `q_v_service_ksf` | 4.52 | ksf | ±0.5 % |

---
### M4P-063

- Template: `fhwa-gec-11-vol2__e2`; family: `manual_v04.fhwa-gec-11-vol2`
- Source: Geotechnical Engineering Circular No. 11 - Design and Construction of MSE Walls and Reinforced Soil Slopes, Vol. II (FHWA-NHI-10-025) (2010), E2, p. E2-1, E2-2, E2-3, E2-4, E2-5, E2-6, E2-7, E2-8, E2-9, E2-10

**Problem**

This example problem demonstrates the strength limit state bearing resistance analyses of an MSE wall with various foundation conditions. A flat bearing surface with and without a high groundwater condition, and a sloping toe without groundwater are examined. The MSE wall configuration to be analyzed is shown in Figure E.2-1 (and in Figure E.1-1). [Figure E.2-1: reinforced zone of height H = 20 ft and reinforcement length L = 18 ft; above the wall face a 2H:1V (1 vertical on 2 horizontal) backslope rises 9 ft to a level surface carrying the traffic surcharge q.] This MSE wall is (assumed to be) a "simple" structure and, therefore, is analyzed with the load factors that typically control external stability analyses (see Figure 4-1). See Example E1 for Steps 1 – 11. However, for these computations, bearing resistances are computed (for several cases) in lieu of defined bearing resistances. Step 2. Establish Project Parameters: Foundation soil, φ'f = 30°, γf = 125 pcf. Factored bearing resistance of foundation soil: for service limit consideration, qnf-ser = 7.5 ksf for 1-inch of total settlement; for strength limit consideration, qnf-str is to be determined. Reinforced wall fill, φ'r = 34°, γr = 125 pcf, pH = 7.3, maximum size ¾-inch. Retained backfill, φ'b = 30°, γb = 125 pcf. Traffic Load: The traffic load is on the level surface of the retained backfill. For external stability, traffic load for walls parallel to traffic and more than 1-ft behind the backface of the MSE wall is represented by an equivalent height of soil, heq equal to 2.0 ft. E2-1: It is not obvious whether the strength or the service (i.e., settlement) limit state controls. Therefore, check both. E2-2 Calculations with groundwater near surface: Compute Strength I (max) limit state bearing resistance and CDR assuming groundwater is 12 ft below the ground surface, as illustrated in Figure E.2-2 (Note: Bf = L′ for MSE wall design). E2-3 Calculations with toe slope and without groundwater: Compute Strength I (max) limit state bearing resistance and CDR assuming with sloping toe and no groundwater, as illustrated in Figure E.2-3, and with the following geometry: B = L − 2 eB = 12.46 ft; b = 4 ft (distance from the wall toe to the slope crest); Df = assume = 0; I = 18.4° (3H:1V). Unfactored loads per lineal foot of wall, from Example E1: FH1 = 18.46 k/lft and FV1 = 4.16 k/lft (thrust of the retained backfill, F1 = ½ γb h² Kab with h = 29 ft, Kab = 0.360, inclined at I = 12.7°); FH2 = 2.55 k/lft and FV2 = 0.57 k/lft (traffic surcharge q = 250 psf); V1 = 45.0 k/lft (reinforced zone, γr H L) and V2 = 10.12 k/lft (sloping fill over the reinforced zone, ½ γr L (h − H)). Moment arms about the centre of the wall base: FH1 at 9.67 ft, FH2 at 14.5 ft, V1 at 0, V2 at 3 ft and FV1 and FV2 at 9 ft (the back of the reinforced zone); FH1 and FH2 overturn, V2, FV1 and FV2 resist. Service limit state: load factors 1.00 on all loads; eccentricity eb-ser = (overturning moments − resisting moments about the base centre)/(V1 + V2 + FV1 + FV2); service bearing stress qv-service = (V1 + V2 + FV1 + FV2)/(L − 2 eb-ser), Meyerhof-type distribution, L = 18 ft. Strength I (max), from Example E1: the factored vertical load on the base is 81.65 k/lft and its eccentricity is eB = 2.77 ft; the factored bearing stress is σV-F = ΣV/(L − 2 eB). Bearing resistance factor φb = 0.65 (Table E2-5.2); factored bearing resistance qR = φb qn (Eq. 4-23); capacity to demand ratio CDR = qR/σV-F. Nominal bearing resistance of the flat base without groundwater by Eq. 4-22 with no embedment term: qn = cf Nc + 0.5 L' γf Nγ, with cf = 0, L' = L − 2 eB and Nγ = 22.4 (Table 4-6, φ'f = 30°). With groundwater (Eq. 4-22 and AASHTO 10.6.3.1.2a-1, no cohesion): qn = 0.5 L' γf Nγ Cwγ, using the moist unit weight γf = 125 pcf; Cwγ from AASHTO Table 10.6.3.1.2a-2: Cwγ = 0.5 at Dw = 0.0 and at Dw = Df, Cwγ = 1.0 at Dw > 1.5 L' + Df (Dw measured from the ground surface in front of the wall), interpolated linearly for intermediate positions of the groundwater table; wall embedment Df = 2 ft. With the sloping toe, Nγ is replaced by Nγq (AASHTO 10.6.3.1.2c): qn = 0.5 L' γf Nγq, with Nγq = 18 read from AASHTO Figure 10.6.3.1.2c-2 for φ'f = 30°, b/B = 0.32 and β = 18.4°. For the flat base without groundwater (E2-1), determine the nominal bearing resistance qn, in ksf.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_n_ksf` | 17.44 | ksf | ±0.5 % |

---
### M4P-064

- Template: `fhwa-gec-11-vol2__e2`; family: `manual_v04.fhwa-gec-11-vol2`
- Source: Geotechnical Engineering Circular No. 11 - Design and Construction of MSE Walls and Reinforced Soil Slopes, Vol. II (FHWA-NHI-10-025) (2010), E2, p. E2-1, E2-2, E2-3, E2-4, E2-5, E2-6, E2-7, E2-8, E2-9, E2-10

**Problem**

This example problem demonstrates the strength limit state bearing resistance analyses of an MSE wall with various foundation conditions. A flat bearing surface with and without a high groundwater condition, and a sloping toe without groundwater are examined. The MSE wall configuration to be analyzed is shown in Figure E.2-1 (and in Figure E.1-1). [Figure E.2-1: reinforced zone of height H = 20 ft and reinforcement length L = 18 ft; above the wall face a 2H:1V (1 vertical on 2 horizontal) backslope rises 9 ft to a level surface carrying the traffic surcharge q.] This MSE wall is (assumed to be) a "simple" structure and, therefore, is analyzed with the load factors that typically control external stability analyses (see Figure 4-1). See Example E1 for Steps 1 – 11. However, for these computations, bearing resistances are computed (for several cases) in lieu of defined bearing resistances. Step 2. Establish Project Parameters: Foundation soil, φ'f = 30°, γf = 125 pcf. Factored bearing resistance of foundation soil: for service limit consideration, qnf-ser = 7.5 ksf for 1-inch of total settlement; for strength limit consideration, qnf-str is to be determined. Reinforced wall fill, φ'r = 34°, γr = 125 pcf, pH = 7.3, maximum size ¾-inch. Retained backfill, φ'b = 30°, γb = 125 pcf. Traffic Load: The traffic load is on the level surface of the retained backfill. For external stability, traffic load for walls parallel to traffic and more than 1-ft behind the backface of the MSE wall is represented by an equivalent height of soil, heq equal to 2.0 ft. E2-1: It is not obvious whether the strength or the service (i.e., settlement) limit state controls. Therefore, check both. E2-2 Calculations with groundwater near surface: Compute Strength I (max) limit state bearing resistance and CDR assuming groundwater is 12 ft below the ground surface, as illustrated in Figure E.2-2 (Note: Bf = L′ for MSE wall design). E2-3 Calculations with toe slope and without groundwater: Compute Strength I (max) limit state bearing resistance and CDR assuming with sloping toe and no groundwater, as illustrated in Figure E.2-3, and with the following geometry: B = L − 2 eB = 12.46 ft; b = 4 ft (distance from the wall toe to the slope crest); Df = assume = 0; I = 18.4° (3H:1V). Unfactored loads per lineal foot of wall, from Example E1: FH1 = 18.46 k/lft and FV1 = 4.16 k/lft (thrust of the retained backfill, F1 = ½ γb h² Kab with h = 29 ft, Kab = 0.360, inclined at I = 12.7°); FH2 = 2.55 k/lft and FV2 = 0.57 k/lft (traffic surcharge q = 250 psf); V1 = 45.0 k/lft (reinforced zone, γr H L) and V2 = 10.12 k/lft (sloping fill over the reinforced zone, ½ γr L (h − H)). Moment arms about the centre of the wall base: FH1 at 9.67 ft, FH2 at 14.5 ft, V1 at 0, V2 at 3 ft and FV1 and FV2 at 9 ft (the back of the reinforced zone); FH1 and FH2 overturn, V2, FV1 and FV2 resist. Service limit state: load factors 1.00 on all loads; eccentricity eb-ser = (overturning moments − resisting moments about the base centre)/(V1 + V2 + FV1 + FV2); service bearing stress qv-service = (V1 + V2 + FV1 + FV2)/(L − 2 eb-ser), Meyerhof-type distribution, L = 18 ft. Strength I (max), from Example E1: the factored vertical load on the base is 81.65 k/lft and its eccentricity is eB = 2.77 ft; the factored bearing stress is σV-F = ΣV/(L − 2 eB). Bearing resistance factor φb = 0.65 (Table E2-5.2); factored bearing resistance qR = φb qn (Eq. 4-23); capacity to demand ratio CDR = qR/σV-F. Nominal bearing resistance of the flat base without groundwater by Eq. 4-22 with no embedment term: qn = cf Nc + 0.5 L' γf Nγ, with cf = 0, L' = L − 2 eB and Nγ = 22.4 (Table 4-6, φ'f = 30°). With groundwater (Eq. 4-22 and AASHTO 10.6.3.1.2a-1, no cohesion): qn = 0.5 L' γf Nγ Cwγ, using the moist unit weight γf = 125 pcf; Cwγ from AASHTO Table 10.6.3.1.2a-2: Cwγ = 0.5 at Dw = 0.0 and at Dw = Df, Cwγ = 1.0 at Dw > 1.5 L' + Df (Dw measured from the ground surface in front of the wall), interpolated linearly for intermediate positions of the groundwater table; wall embedment Df = 2 ft. With the sloping toe, Nγ is replaced by Nγq (AASHTO 10.6.3.1.2c): qn = 0.5 L' γf Nγq, with Nγq = 18 read from AASHTO Figure 10.6.3.1.2c-2 for φ'f = 30°, b/B = 0.32 and β = 18.4°. For the flat base without groundwater (E2-1), determine the factored bearing resistance qR, in ksf, and the capacity to demand ratio CDR (dimensionless).

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_r_ksf` | 11.34 | ksf | ±0.5 % |
| `cdr` | 1.73 | dimensionless | ±0.5 % |

---
### M4P-065

- Template: `fhwa-gec-11-vol2__e2`; family: `manual_v04.fhwa-gec-11-vol2`
- Source: Geotechnical Engineering Circular No. 11 - Design and Construction of MSE Walls and Reinforced Soil Slopes, Vol. II (FHWA-NHI-10-025) (2010), E2, p. E2-1, E2-2, E2-3, E2-4, E2-5, E2-6, E2-7, E2-8, E2-9, E2-10

**Problem**

This example problem demonstrates the strength limit state bearing resistance analyses of an MSE wall with various foundation conditions. A flat bearing surface with and without a high groundwater condition, and a sloping toe without groundwater are examined. The MSE wall configuration to be analyzed is shown in Figure E.2-1 (and in Figure E.1-1). [Figure E.2-1: reinforced zone of height H = 20 ft and reinforcement length L = 18 ft; above the wall face a 2H:1V (1 vertical on 2 horizontal) backslope rises 9 ft to a level surface carrying the traffic surcharge q.] This MSE wall is (assumed to be) a "simple" structure and, therefore, is analyzed with the load factors that typically control external stability analyses (see Figure 4-1). See Example E1 for Steps 1 – 11. However, for these computations, bearing resistances are computed (for several cases) in lieu of defined bearing resistances. Step 2. Establish Project Parameters: Foundation soil, φ'f = 30°, γf = 125 pcf. Factored bearing resistance of foundation soil: for service limit consideration, qnf-ser = 7.5 ksf for 1-inch of total settlement; for strength limit consideration, qnf-str is to be determined. Reinforced wall fill, φ'r = 34°, γr = 125 pcf, pH = 7.3, maximum size ¾-inch. Retained backfill, φ'b = 30°, γb = 125 pcf. Traffic Load: The traffic load is on the level surface of the retained backfill. For external stability, traffic load for walls parallel to traffic and more than 1-ft behind the backface of the MSE wall is represented by an equivalent height of soil, heq equal to 2.0 ft. E2-1: It is not obvious whether the strength or the service (i.e., settlement) limit state controls. Therefore, check both. E2-2 Calculations with groundwater near surface: Compute Strength I (max) limit state bearing resistance and CDR assuming groundwater is 12 ft below the ground surface, as illustrated in Figure E.2-2 (Note: Bf = L′ for MSE wall design). E2-3 Calculations with toe slope and without groundwater: Compute Strength I (max) limit state bearing resistance and CDR assuming with sloping toe and no groundwater, as illustrated in Figure E.2-3, and with the following geometry: B = L − 2 eB = 12.46 ft; b = 4 ft (distance from the wall toe to the slope crest); Df = assume = 0; I = 18.4° (3H:1V). Unfactored loads per lineal foot of wall, from Example E1: FH1 = 18.46 k/lft and FV1 = 4.16 k/lft (thrust of the retained backfill, F1 = ½ γb h² Kab with h = 29 ft, Kab = 0.360, inclined at I = 12.7°); FH2 = 2.55 k/lft and FV2 = 0.57 k/lft (traffic surcharge q = 250 psf); V1 = 45.0 k/lft (reinforced zone, γr H L) and V2 = 10.12 k/lft (sloping fill over the reinforced zone, ½ γr L (h − H)). Moment arms about the centre of the wall base: FH1 at 9.67 ft, FH2 at 14.5 ft, V1 at 0, V2 at 3 ft and FV1 and FV2 at 9 ft (the back of the reinforced zone); FH1 and FH2 overturn, V2, FV1 and FV2 resist. Service limit state: load factors 1.00 on all loads; eccentricity eb-ser = (overturning moments − resisting moments about the base centre)/(V1 + V2 + FV1 + FV2); service bearing stress qv-service = (V1 + V2 + FV1 + FV2)/(L − 2 eb-ser), Meyerhof-type distribution, L = 18 ft. Strength I (max), from Example E1: the factored vertical load on the base is 81.65 k/lft and its eccentricity is eB = 2.77 ft; the factored bearing stress is σV-F = ΣV/(L − 2 eB). Bearing resistance factor φb = 0.65 (Table E2-5.2); factored bearing resistance qR = φb qn (Eq. 4-23); capacity to demand ratio CDR = qR/σV-F. Nominal bearing resistance of the flat base without groundwater by Eq. 4-22 with no embedment term: qn = cf Nc + 0.5 L' γf Nγ, with cf = 0, L' = L − 2 eB and Nγ = 22.4 (Table 4-6, φ'f = 30°). With groundwater (Eq. 4-22 and AASHTO 10.6.3.1.2a-1, no cohesion): qn = 0.5 L' γf Nγ Cwγ, using the moist unit weight γf = 125 pcf; Cwγ from AASHTO Table 10.6.3.1.2a-2: Cwγ = 0.5 at Dw = 0.0 and at Dw = Df, Cwγ = 1.0 at Dw > 1.5 L' + Df (Dw measured from the ground surface in front of the wall), interpolated linearly for intermediate positions of the groundwater table; wall embedment Df = 2 ft. With the sloping toe, Nγ is replaced by Nγq (AASHTO 10.6.3.1.2c): qn = 0.5 L' γf Nγq, with Nγq = 18 read from AASHTO Figure 10.6.3.1.2c-2 for φ'f = 30°, b/B = 0.32 and β = 18.4°. For groundwater 12 ft below the ground surface (E2-2), determine the groundwater coefficient Cwγ (dimensionless).

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `c_w_gamma` | 0.77 | dimensionless | ±1 % |

---
### M4P-066

- Template: `fhwa-gec-11-vol2__e2`; family: `manual_v04.fhwa-gec-11-vol2`
- Source: Geotechnical Engineering Circular No. 11 - Design and Construction of MSE Walls and Reinforced Soil Slopes, Vol. II (FHWA-NHI-10-025) (2010), E2, p. E2-1, E2-2, E2-3, E2-4, E2-5, E2-6, E2-7, E2-8, E2-9, E2-10

**Problem**

This example problem demonstrates the strength limit state bearing resistance analyses of an MSE wall with various foundation conditions. A flat bearing surface with and without a high groundwater condition, and a sloping toe without groundwater are examined. The MSE wall configuration to be analyzed is shown in Figure E.2-1 (and in Figure E.1-1). [Figure E.2-1: reinforced zone of height H = 20 ft and reinforcement length L = 18 ft; above the wall face a 2H:1V (1 vertical on 2 horizontal) backslope rises 9 ft to a level surface carrying the traffic surcharge q.] This MSE wall is (assumed to be) a "simple" structure and, therefore, is analyzed with the load factors that typically control external stability analyses (see Figure 4-1). See Example E1 for Steps 1 – 11. However, for these computations, bearing resistances are computed (for several cases) in lieu of defined bearing resistances. Step 2. Establish Project Parameters: Foundation soil, φ'f = 30°, γf = 125 pcf. Factored bearing resistance of foundation soil: for service limit consideration, qnf-ser = 7.5 ksf for 1-inch of total settlement; for strength limit consideration, qnf-str is to be determined. Reinforced wall fill, φ'r = 34°, γr = 125 pcf, pH = 7.3, maximum size ¾-inch. Retained backfill, φ'b = 30°, γb = 125 pcf. Traffic Load: The traffic load is on the level surface of the retained backfill. For external stability, traffic load for walls parallel to traffic and more than 1-ft behind the backface of the MSE wall is represented by an equivalent height of soil, heq equal to 2.0 ft. E2-1: It is not obvious whether the strength or the service (i.e., settlement) limit state controls. Therefore, check both. E2-2 Calculations with groundwater near surface: Compute Strength I (max) limit state bearing resistance and CDR assuming groundwater is 12 ft below the ground surface, as illustrated in Figure E.2-2 (Note: Bf = L′ for MSE wall design). E2-3 Calculations with toe slope and without groundwater: Compute Strength I (max) limit state bearing resistance and CDR assuming with sloping toe and no groundwater, as illustrated in Figure E.2-3, and with the following geometry: B = L − 2 eB = 12.46 ft; b = 4 ft (distance from the wall toe to the slope crest); Df = assume = 0; I = 18.4° (3H:1V). Unfactored loads per lineal foot of wall, from Example E1: FH1 = 18.46 k/lft and FV1 = 4.16 k/lft (thrust of the retained backfill, F1 = ½ γb h² Kab with h = 29 ft, Kab = 0.360, inclined at I = 12.7°); FH2 = 2.55 k/lft and FV2 = 0.57 k/lft (traffic surcharge q = 250 psf); V1 = 45.0 k/lft (reinforced zone, γr H L) and V2 = 10.12 k/lft (sloping fill over the reinforced zone, ½ γr L (h − H)). Moment arms about the centre of the wall base: FH1 at 9.67 ft, FH2 at 14.5 ft, V1 at 0, V2 at 3 ft and FV1 and FV2 at 9 ft (the back of the reinforced zone); FH1 and FH2 overturn, V2, FV1 and FV2 resist. Service limit state: load factors 1.00 on all loads; eccentricity eb-ser = (overturning moments − resisting moments about the base centre)/(V1 + V2 + FV1 + FV2); service bearing stress qv-service = (V1 + V2 + FV1 + FV2)/(L − 2 eb-ser), Meyerhof-type distribution, L = 18 ft. Strength I (max), from Example E1: the factored vertical load on the base is 81.65 k/lft and its eccentricity is eB = 2.77 ft; the factored bearing stress is σV-F = ΣV/(L − 2 eB). Bearing resistance factor φb = 0.65 (Table E2-5.2); factored bearing resistance qR = φb qn (Eq. 4-23); capacity to demand ratio CDR = qR/σV-F. Nominal bearing resistance of the flat base without groundwater by Eq. 4-22 with no embedment term: qn = cf Nc + 0.5 L' γf Nγ, with cf = 0, L' = L − 2 eB and Nγ = 22.4 (Table 4-6, φ'f = 30°). With groundwater (Eq. 4-22 and AASHTO 10.6.3.1.2a-1, no cohesion): qn = 0.5 L' γf Nγ Cwγ, using the moist unit weight γf = 125 pcf; Cwγ from AASHTO Table 10.6.3.1.2a-2: Cwγ = 0.5 at Dw = 0.0 and at Dw = Df, Cwγ = 1.0 at Dw > 1.5 L' + Df (Dw measured from the ground surface in front of the wall), interpolated linearly for intermediate positions of the groundwater table; wall embedment Df = 2 ft. With the sloping toe, Nγ is replaced by Nγq (AASHTO 10.6.3.1.2c): qn = 0.5 L' γf Nγq, with Nγq = 18 read from AASHTO Figure 10.6.3.1.2c-2 for φ'f = 30°, b/B = 0.32 and β = 18.4°. For groundwater 12 ft below the ground surface (E2-2), determine the nominal bearing resistance qn, in ksf.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_n_groundwater_ksf` | 13.43 | ksf | ±0.5 % |

---
### M4P-067

- Template: `fhwa-gec-11-vol2__e2`; family: `manual_v04.fhwa-gec-11-vol2`
- Source: Geotechnical Engineering Circular No. 11 - Design and Construction of MSE Walls and Reinforced Soil Slopes, Vol. II (FHWA-NHI-10-025) (2010), E2, p. E2-1, E2-2, E2-3, E2-4, E2-5, E2-6, E2-7, E2-8, E2-9, E2-10

**Problem**

This example problem demonstrates the strength limit state bearing resistance analyses of an MSE wall with various foundation conditions. A flat bearing surface with and without a high groundwater condition, and a sloping toe without groundwater are examined. The MSE wall configuration to be analyzed is shown in Figure E.2-1 (and in Figure E.1-1). [Figure E.2-1: reinforced zone of height H = 20 ft and reinforcement length L = 18 ft; above the wall face a 2H:1V (1 vertical on 2 horizontal) backslope rises 9 ft to a level surface carrying the traffic surcharge q.] This MSE wall is (assumed to be) a "simple" structure and, therefore, is analyzed with the load factors that typically control external stability analyses (see Figure 4-1). See Example E1 for Steps 1 – 11. However, for these computations, bearing resistances are computed (for several cases) in lieu of defined bearing resistances. Step 2. Establish Project Parameters: Foundation soil, φ'f = 30°, γf = 125 pcf. Factored bearing resistance of foundation soil: for service limit consideration, qnf-ser = 7.5 ksf for 1-inch of total settlement; for strength limit consideration, qnf-str is to be determined. Reinforced wall fill, φ'r = 34°, γr = 125 pcf, pH = 7.3, maximum size ¾-inch. Retained backfill, φ'b = 30°, γb = 125 pcf. Traffic Load: The traffic load is on the level surface of the retained backfill. For external stability, traffic load for walls parallel to traffic and more than 1-ft behind the backface of the MSE wall is represented by an equivalent height of soil, heq equal to 2.0 ft. E2-1: It is not obvious whether the strength or the service (i.e., settlement) limit state controls. Therefore, check both. E2-2 Calculations with groundwater near surface: Compute Strength I (max) limit state bearing resistance and CDR assuming groundwater is 12 ft below the ground surface, as illustrated in Figure E.2-2 (Note: Bf = L′ for MSE wall design). E2-3 Calculations with toe slope and without groundwater: Compute Strength I (max) limit state bearing resistance and CDR assuming with sloping toe and no groundwater, as illustrated in Figure E.2-3, and with the following geometry: B = L − 2 eB = 12.46 ft; b = 4 ft (distance from the wall toe to the slope crest); Df = assume = 0; I = 18.4° (3H:1V). Unfactored loads per lineal foot of wall, from Example E1: FH1 = 18.46 k/lft and FV1 = 4.16 k/lft (thrust of the retained backfill, F1 = ½ γb h² Kab with h = 29 ft, Kab = 0.360, inclined at I = 12.7°); FH2 = 2.55 k/lft and FV2 = 0.57 k/lft (traffic surcharge q = 250 psf); V1 = 45.0 k/lft (reinforced zone, γr H L) and V2 = 10.12 k/lft (sloping fill over the reinforced zone, ½ γr L (h − H)). Moment arms about the centre of the wall base: FH1 at 9.67 ft, FH2 at 14.5 ft, V1 at 0, V2 at 3 ft and FV1 and FV2 at 9 ft (the back of the reinforced zone); FH1 and FH2 overturn, V2, FV1 and FV2 resist. Service limit state: load factors 1.00 on all loads; eccentricity eb-ser = (overturning moments − resisting moments about the base centre)/(V1 + V2 + FV1 + FV2); service bearing stress qv-service = (V1 + V2 + FV1 + FV2)/(L − 2 eb-ser), Meyerhof-type distribution, L = 18 ft. Strength I (max), from Example E1: the factored vertical load on the base is 81.65 k/lft and its eccentricity is eB = 2.77 ft; the factored bearing stress is σV-F = ΣV/(L − 2 eB). Bearing resistance factor φb = 0.65 (Table E2-5.2); factored bearing resistance qR = φb qn (Eq. 4-23); capacity to demand ratio CDR = qR/σV-F. Nominal bearing resistance of the flat base without groundwater by Eq. 4-22 with no embedment term: qn = cf Nc + 0.5 L' γf Nγ, with cf = 0, L' = L − 2 eB and Nγ = 22.4 (Table 4-6, φ'f = 30°). With groundwater (Eq. 4-22 and AASHTO 10.6.3.1.2a-1, no cohesion): qn = 0.5 L' γf Nγ Cwγ, using the moist unit weight γf = 125 pcf; Cwγ from AASHTO Table 10.6.3.1.2a-2: Cwγ = 0.5 at Dw = 0.0 and at Dw = Df, Cwγ = 1.0 at Dw > 1.5 L' + Df (Dw measured from the ground surface in front of the wall), interpolated linearly for intermediate positions of the groundwater table; wall embedment Df = 2 ft. With the sloping toe, Nγ is replaced by Nγq (AASHTO 10.6.3.1.2c): qn = 0.5 L' γf Nγq, with Nγq = 18 read from AASHTO Figure 10.6.3.1.2c-2 for φ'f = 30°, b/B = 0.32 and β = 18.4°. For groundwater 12 ft below the ground surface (E2-2), determine the factored bearing resistance qR, in ksf, and the capacity to demand ratio CDR (dimensionless).

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_r_groundwater_ksf` | 8.73 | ksf | ±0.5 % |
| `cdr_groundwater` | 1.33 | dimensionless | ±0.5 % |

---
### M4P-068

- Template: `fhwa-gec-11-vol2__e2`; family: `manual_v04.fhwa-gec-11-vol2`
- Source: Geotechnical Engineering Circular No. 11 - Design and Construction of MSE Walls and Reinforced Soil Slopes, Vol. II (FHWA-NHI-10-025) (2010), E2, p. E2-1, E2-2, E2-3, E2-4, E2-5, E2-6, E2-7, E2-8, E2-9, E2-10

**Problem**

This example problem demonstrates the strength limit state bearing resistance analyses of an MSE wall with various foundation conditions. A flat bearing surface with and without a high groundwater condition, and a sloping toe without groundwater are examined. The MSE wall configuration to be analyzed is shown in Figure E.2-1 (and in Figure E.1-1). [Figure E.2-1: reinforced zone of height H = 20 ft and reinforcement length L = 18 ft; above the wall face a 2H:1V (1 vertical on 2 horizontal) backslope rises 9 ft to a level surface carrying the traffic surcharge q.] This MSE wall is (assumed to be) a "simple" structure and, therefore, is analyzed with the load factors that typically control external stability analyses (see Figure 4-1). See Example E1 for Steps 1 – 11. However, for these computations, bearing resistances are computed (for several cases) in lieu of defined bearing resistances. Step 2. Establish Project Parameters: Foundation soil, φ'f = 30°, γf = 125 pcf. Factored bearing resistance of foundation soil: for service limit consideration, qnf-ser = 7.5 ksf for 1-inch of total settlement; for strength limit consideration, qnf-str is to be determined. Reinforced wall fill, φ'r = 34°, γr = 125 pcf, pH = 7.3, maximum size ¾-inch. Retained backfill, φ'b = 30°, γb = 125 pcf. Traffic Load: The traffic load is on the level surface of the retained backfill. For external stability, traffic load for walls parallel to traffic and more than 1-ft behind the backface of the MSE wall is represented by an equivalent height of soil, heq equal to 2.0 ft. E2-1: It is not obvious whether the strength or the service (i.e., settlement) limit state controls. Therefore, check both. E2-2 Calculations with groundwater near surface: Compute Strength I (max) limit state bearing resistance and CDR assuming groundwater is 12 ft below the ground surface, as illustrated in Figure E.2-2 (Note: Bf = L′ for MSE wall design). E2-3 Calculations with toe slope and without groundwater: Compute Strength I (max) limit state bearing resistance and CDR assuming with sloping toe and no groundwater, as illustrated in Figure E.2-3, and with the following geometry: B = L − 2 eB = 12.46 ft; b = 4 ft (distance from the wall toe to the slope crest); Df = assume = 0; I = 18.4° (3H:1V). Unfactored loads per lineal foot of wall, from Example E1: FH1 = 18.46 k/lft and FV1 = 4.16 k/lft (thrust of the retained backfill, F1 = ½ γb h² Kab with h = 29 ft, Kab = 0.360, inclined at I = 12.7°); FH2 = 2.55 k/lft and FV2 = 0.57 k/lft (traffic surcharge q = 250 psf); V1 = 45.0 k/lft (reinforced zone, γr H L) and V2 = 10.12 k/lft (sloping fill over the reinforced zone, ½ γr L (h − H)). Moment arms about the centre of the wall base: FH1 at 9.67 ft, FH2 at 14.5 ft, V1 at 0, V2 at 3 ft and FV1 and FV2 at 9 ft (the back of the reinforced zone); FH1 and FH2 overturn, V2, FV1 and FV2 resist. Service limit state: load factors 1.00 on all loads; eccentricity eb-ser = (overturning moments − resisting moments about the base centre)/(V1 + V2 + FV1 + FV2); service bearing stress qv-service = (V1 + V2 + FV1 + FV2)/(L − 2 eb-ser), Meyerhof-type distribution, L = 18 ft. Strength I (max), from Example E1: the factored vertical load on the base is 81.65 k/lft and its eccentricity is eB = 2.77 ft; the factored bearing stress is σV-F = ΣV/(L − 2 eB). Bearing resistance factor φb = 0.65 (Table E2-5.2); factored bearing resistance qR = φb qn (Eq. 4-23); capacity to demand ratio CDR = qR/σV-F. Nominal bearing resistance of the flat base without groundwater by Eq. 4-22 with no embedment term: qn = cf Nc + 0.5 L' γf Nγ, with cf = 0, L' = L − 2 eB and Nγ = 22.4 (Table 4-6, φ'f = 30°). With groundwater (Eq. 4-22 and AASHTO 10.6.3.1.2a-1, no cohesion): qn = 0.5 L' γf Nγ Cwγ, using the moist unit weight γf = 125 pcf; Cwγ from AASHTO Table 10.6.3.1.2a-2: Cwγ = 0.5 at Dw = 0.0 and at Dw = Df, Cwγ = 1.0 at Dw > 1.5 L' + Df (Dw measured from the ground surface in front of the wall), interpolated linearly for intermediate positions of the groundwater table; wall embedment Df = 2 ft. With the sloping toe, Nγ is replaced by Nγq (AASHTO 10.6.3.1.2c): qn = 0.5 L' γf Nγq, with Nγq = 18 read from AASHTO Figure 10.6.3.1.2c-2 for φ'f = 30°, b/B = 0.32 and β = 18.4°. For the sloping toe without groundwater (E2-3), determine the nominal bearing resistance qn, in ksf.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_n_slope_ksf` | 14.02 | ksf | ±0.5 % |

---
### M4P-069

- Template: `fhwa-gec-11-vol2__e2`; family: `manual_v04.fhwa-gec-11-vol2`
- Source: Geotechnical Engineering Circular No. 11 - Design and Construction of MSE Walls and Reinforced Soil Slopes, Vol. II (FHWA-NHI-10-025) (2010), E2, p. E2-1, E2-2, E2-3, E2-4, E2-5, E2-6, E2-7, E2-8, E2-9, E2-10

**Problem**

This example problem demonstrates the strength limit state bearing resistance analyses of an MSE wall with various foundation conditions. A flat bearing surface with and without a high groundwater condition, and a sloping toe without groundwater are examined. The MSE wall configuration to be analyzed is shown in Figure E.2-1 (and in Figure E.1-1). [Figure E.2-1: reinforced zone of height H = 20 ft and reinforcement length L = 18 ft; above the wall face a 2H:1V (1 vertical on 2 horizontal) backslope rises 9 ft to a level surface carrying the traffic surcharge q.] This MSE wall is (assumed to be) a "simple" structure and, therefore, is analyzed with the load factors that typically control external stability analyses (see Figure 4-1). See Example E1 for Steps 1 – 11. However, for these computations, bearing resistances are computed (for several cases) in lieu of defined bearing resistances. Step 2. Establish Project Parameters: Foundation soil, φ'f = 30°, γf = 125 pcf. Factored bearing resistance of foundation soil: for service limit consideration, qnf-ser = 7.5 ksf for 1-inch of total settlement; for strength limit consideration, qnf-str is to be determined. Reinforced wall fill, φ'r = 34°, γr = 125 pcf, pH = 7.3, maximum size ¾-inch. Retained backfill, φ'b = 30°, γb = 125 pcf. Traffic Load: The traffic load is on the level surface of the retained backfill. For external stability, traffic load for walls parallel to traffic and more than 1-ft behind the backface of the MSE wall is represented by an equivalent height of soil, heq equal to 2.0 ft. E2-1: It is not obvious whether the strength or the service (i.e., settlement) limit state controls. Therefore, check both. E2-2 Calculations with groundwater near surface: Compute Strength I (max) limit state bearing resistance and CDR assuming groundwater is 12 ft below the ground surface, as illustrated in Figure E.2-2 (Note: Bf = L′ for MSE wall design). E2-3 Calculations with toe slope and without groundwater: Compute Strength I (max) limit state bearing resistance and CDR assuming with sloping toe and no groundwater, as illustrated in Figure E.2-3, and with the following geometry: B = L − 2 eB = 12.46 ft; b = 4 ft (distance from the wall toe to the slope crest); Df = assume = 0; I = 18.4° (3H:1V). Unfactored loads per lineal foot of wall, from Example E1: FH1 = 18.46 k/lft and FV1 = 4.16 k/lft (thrust of the retained backfill, F1 = ½ γb h² Kab with h = 29 ft, Kab = 0.360, inclined at I = 12.7°); FH2 = 2.55 k/lft and FV2 = 0.57 k/lft (traffic surcharge q = 250 psf); V1 = 45.0 k/lft (reinforced zone, γr H L) and V2 = 10.12 k/lft (sloping fill over the reinforced zone, ½ γr L (h − H)). Moment arms about the centre of the wall base: FH1 at 9.67 ft, FH2 at 14.5 ft, V1 at 0, V2 at 3 ft and FV1 and FV2 at 9 ft (the back of the reinforced zone); FH1 and FH2 overturn, V2, FV1 and FV2 resist. Service limit state: load factors 1.00 on all loads; eccentricity eb-ser = (overturning moments − resisting moments about the base centre)/(V1 + V2 + FV1 + FV2); service bearing stress qv-service = (V1 + V2 + FV1 + FV2)/(L − 2 eb-ser), Meyerhof-type distribution, L = 18 ft. Strength I (max), from Example E1: the factored vertical load on the base is 81.65 k/lft and its eccentricity is eB = 2.77 ft; the factored bearing stress is σV-F = ΣV/(L − 2 eB). Bearing resistance factor φb = 0.65 (Table E2-5.2); factored bearing resistance qR = φb qn (Eq. 4-23); capacity to demand ratio CDR = qR/σV-F. Nominal bearing resistance of the flat base without groundwater by Eq. 4-22 with no embedment term: qn = cf Nc + 0.5 L' γf Nγ, with cf = 0, L' = L − 2 eB and Nγ = 22.4 (Table 4-6, φ'f = 30°). With groundwater (Eq. 4-22 and AASHTO 10.6.3.1.2a-1, no cohesion): qn = 0.5 L' γf Nγ Cwγ, using the moist unit weight γf = 125 pcf; Cwγ from AASHTO Table 10.6.3.1.2a-2: Cwγ = 0.5 at Dw = 0.0 and at Dw = Df, Cwγ = 1.0 at Dw > 1.5 L' + Df (Dw measured from the ground surface in front of the wall), interpolated linearly for intermediate positions of the groundwater table; wall embedment Df = 2 ft. With the sloping toe, Nγ is replaced by Nγq (AASHTO 10.6.3.1.2c): qn = 0.5 L' γf Nγq, with Nγq = 18 read from AASHTO Figure 10.6.3.1.2c-2 for φ'f = 30°, b/B = 0.32 and β = 18.4°. For the sloping toe without groundwater (E2-3), determine the factored bearing resistance qR, in ksf, and the capacity to demand ratio CDR (dimensionless).

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_r_slope_ksf` | 9.11 | ksf | ±0.5 % |
| `cdr_slope` | 1.39 | dimensionless | ±0.5 % |

---
### M4P-191

- Template: `fhwa-nhi-06-089__ex-a.7-apple-freeway`; family: `manual_v04.fhwa-nhi-06-089`
- Source: Soils and Foundations Reference Manual, Volume II (FHWA NHI-06-089) (2006), Ex A.7 (Apple Freeway), p. A.7-2, A.7-3, A.7-4, A.7-5, A.7-6, A.7-7

**Problem**

Given: The footing geometry and subsurface conditions shown in Figure A.7-2 for the center pier of the Apple Freeway Bridge. The results of Standard Penetration tests (SPT-N blow counts) performed in Boring BAF – 2 as shown in Figure A.7-2. The footing geometry and subsurface conditions shown in Figure A.6-2 for the east embankment of the Apple Freeway Bridge. Values of relevant soil as provided in the previous example (Refer to Section A.6). Required: Compute the ultimate bearing capacity of a rectangular footing at the pier location and apply an appropriate factor of safety to obtain the allowable bearing pressure. Compute the pressure transmitted to the underlying clay layer by the footing and compare that pressure to the allowable clay bearing capacity. Compute the magnitudes of the anticipated immediate and consolidation settlement due to the rectangular footing at the pier location. Compute the ultimate bearing capacity of a rectangular footing founded within the embankment at the East Abutment and apply an appropriate factor of safety to obtain the allowable bearing pressure. Compute the magnitudes of the anticipated immediate and consolidation settlement due to the rectangular footing founded within the embankment at the East Abutment. Taking into account pretreatment by wick drains (Refer to Section A.6-5). Compute the time required for the settlement of the footing to occur. Take into account pretreatment by wick drains and continuing consolidation due to the embankment fill. Plot settlement-time curves for both the pier and embankment footings. Figure A7-2 (Footing geometry and subsurface conditions for center pier of the Apple Freeway Bridge including SPT-N blow counts from Boring BAF-2): a 7 ft wide pier footing with its base 4 ft below the ground surface, in sand; the water table is 10 ft below the ground surface; the sand extends to 15 ft below the ground surface, over clay; SPT-N blow counts in BAF-2, from the top down: 4, 6, 11, 21, 22, 40, 37, 33. Pier footing geometry: embedment below final grade Df = 4 ft; width Bf = 7 ft; length Lf = 100 ft; depth to ground water below the base of the footing Dw = 6 ft. Since Lf/Bf > 10 the footing is treated as continuous. Sand: γt = 110 pcf, internal friction angle φ ≈ 36° (estimated from the average corrected blow count N160 = 36 with Table 8-3), c = 0. Use Equation 8-6 with c = 0: qult = q Nq CWq sq bq dq + 0.5 γ Bf Nγ CWγ sγ bγ, with surcharge q = γt Df and the factors as applied in the example: Nq = 37.8, Nγ = 56.3 (Table 8-1, φ = 36°); sq = 1.05, sγ = 0.97 (Table 8-4); bq = bγ = 1.0 (horizontal base); CWq = 1.0, CWγ = 0.786 (Table 8-5, water table within 1.5Bf below the base); dq ≈ 1.15 (Table 8-6, Df/Bf = 0.57). Allowable bearing capacity qall = qult / FS with FS = 3. Pressure transmitted to the clay: spread the allowable footing pressure qall at 2:1 across the footing width only (strip), down to the top of the clay 11 ft below the footing base: pclay = qall Bf / (Bf + 11 ft). Determine the surcharge term and the unit-weight term of the bearing capacity equation and the ultimate bearing capacity qult of the pier footing, in psf.

Apply the stated shape factors although the footing is treated as continuous.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_term_psf` | 20083 | psf | ±0.5 % |
| `gamma_term_psf` | 16526 | psf | ±0.5 % |
| `q_ult_psf` | 36609 | psf | ±0.5 % |

---
### M4P-192

- Template: `fhwa-nhi-06-089__ex-a.7-apple-freeway`; family: `manual_v04.fhwa-nhi-06-089`
- Source: Soils and Foundations Reference Manual, Volume II (FHWA NHI-06-089) (2006), Ex A.7 (Apple Freeway), p. A.7-2, A.7-3, A.7-4, A.7-5, A.7-6, A.7-7

**Problem**

Given: The footing geometry and subsurface conditions shown in Figure A.7-2 for the center pier of the Apple Freeway Bridge. The results of Standard Penetration tests (SPT-N blow counts) performed in Boring BAF – 2 as shown in Figure A.7-2. The footing geometry and subsurface conditions shown in Figure A.6-2 for the east embankment of the Apple Freeway Bridge. Values of relevant soil as provided in the previous example (Refer to Section A.6). Required: Compute the ultimate bearing capacity of a rectangular footing at the pier location and apply an appropriate factor of safety to obtain the allowable bearing pressure. Compute the pressure transmitted to the underlying clay layer by the footing and compare that pressure to the allowable clay bearing capacity. Compute the magnitudes of the anticipated immediate and consolidation settlement due to the rectangular footing at the pier location. Compute the ultimate bearing capacity of a rectangular footing founded within the embankment at the East Abutment and apply an appropriate factor of safety to obtain the allowable bearing pressure. Compute the magnitudes of the anticipated immediate and consolidation settlement due to the rectangular footing founded within the embankment at the East Abutment. Taking into account pretreatment by wick drains (Refer to Section A.6-5). Compute the time required for the settlement of the footing to occur. Take into account pretreatment by wick drains and continuing consolidation due to the embankment fill. Plot settlement-time curves for both the pier and embankment footings. Figure A7-2 (Footing geometry and subsurface conditions for center pier of the Apple Freeway Bridge including SPT-N blow counts from Boring BAF-2): a 7 ft wide pier footing with its base 4 ft below the ground surface, in sand; the water table is 10 ft below the ground surface; the sand extends to 15 ft below the ground surface, over clay; SPT-N blow counts in BAF-2, from the top down: 4, 6, 11, 21, 22, 40, 37, 33. Pier footing geometry: embedment below final grade Df = 4 ft; width Bf = 7 ft; length Lf = 100 ft; depth to ground water below the base of the footing Dw = 6 ft. Since Lf/Bf > 10 the footing is treated as continuous. Sand: γt = 110 pcf, internal friction angle φ ≈ 36° (estimated from the average corrected blow count N160 = 36 with Table 8-3), c = 0. Use Equation 8-6 with c = 0: qult = q Nq CWq sq bq dq + 0.5 γ Bf Nγ CWγ sγ bγ, with surcharge q = γt Df and the factors as applied in the example: Nq = 37.8, Nγ = 56.3 (Table 8-1, φ = 36°); sq = 1.05, sγ = 0.97 (Table 8-4); bq = bγ = 1.0 (horizontal base); CWq = 1.0, CWγ = 0.786 (Table 8-5, water table within 1.5Bf below the base); dq ≈ 1.15 (Table 8-6, Df/Bf = 0.57). Allowable bearing capacity qall = qult / FS with FS = 3. Pressure transmitted to the clay: spread the allowable footing pressure qall at 2:1 across the footing width only (strip), down to the top of the clay 11 ft below the footing base: pclay = qall Bf / (Bf + 11 ft). Determine the allowable bearing capacity qall of the pier footing (FS = 3), in psf.

Apply the stated shape factors although the footing is treated as continuous.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_all_psf` | 12203 | psf | ±0.5 % |

---
### M4P-193

- Template: `fhwa-nhi-06-089__ex-a.7-apple-freeway`; family: `manual_v04.fhwa-nhi-06-089`
- Source: Soils and Foundations Reference Manual, Volume II (FHWA NHI-06-089) (2006), Ex A.7 (Apple Freeway), p. A.7-2, A.7-3, A.7-4, A.7-5, A.7-6, A.7-7

**Problem**

Given: The footing geometry and subsurface conditions shown in Figure A.7-2 for the center pier of the Apple Freeway Bridge. The results of Standard Penetration tests (SPT-N blow counts) performed in Boring BAF – 2 as shown in Figure A.7-2. The footing geometry and subsurface conditions shown in Figure A.6-2 for the east embankment of the Apple Freeway Bridge. Values of relevant soil as provided in the previous example (Refer to Section A.6). Required: Compute the ultimate bearing capacity of a rectangular footing at the pier location and apply an appropriate factor of safety to obtain the allowable bearing pressure. Compute the pressure transmitted to the underlying clay layer by the footing and compare that pressure to the allowable clay bearing capacity. Compute the magnitudes of the anticipated immediate and consolidation settlement due to the rectangular footing at the pier location. Compute the ultimate bearing capacity of a rectangular footing founded within the embankment at the East Abutment and apply an appropriate factor of safety to obtain the allowable bearing pressure. Compute the magnitudes of the anticipated immediate and consolidation settlement due to the rectangular footing founded within the embankment at the East Abutment. Taking into account pretreatment by wick drains (Refer to Section A.6-5). Compute the time required for the settlement of the footing to occur. Take into account pretreatment by wick drains and continuing consolidation due to the embankment fill. Plot settlement-time curves for both the pier and embankment footings. Figure A7-2 (Footing geometry and subsurface conditions for center pier of the Apple Freeway Bridge including SPT-N blow counts from Boring BAF-2): a 7 ft wide pier footing with its base 4 ft below the ground surface, in sand; the water table is 10 ft below the ground surface; the sand extends to 15 ft below the ground surface, over clay; SPT-N blow counts in BAF-2, from the top down: 4, 6, 11, 21, 22, 40, 37, 33. Pier footing geometry: embedment below final grade Df = 4 ft; width Bf = 7 ft; length Lf = 100 ft; depth to ground water below the base of the footing Dw = 6 ft. Since Lf/Bf > 10 the footing is treated as continuous. Sand: γt = 110 pcf, internal friction angle φ ≈ 36° (estimated from the average corrected blow count N160 = 36 with Table 8-3), c = 0. Use Equation 8-6 with c = 0: qult = q Nq CWq sq bq dq + 0.5 γ Bf Nγ CWγ sγ bγ, with surcharge q = γt Df and the factors as applied in the example: Nq = 37.8, Nγ = 56.3 (Table 8-1, φ = 36°); sq = 1.05, sγ = 0.97 (Table 8-4); bq = bγ = 1.0 (horizontal base); CWq = 1.0, CWγ = 0.786 (Table 8-5, water table within 1.5Bf below the base); dq ≈ 1.15 (Table 8-6, Df/Bf = 0.57). Allowable bearing capacity qall = qult / FS with FS = 3. Pressure transmitted to the clay: spread the allowable footing pressure qall at 2:1 across the footing width only (strip), down to the top of the clay 11 ft below the footing base: pclay = qall Bf / (Bf + 11 ft). Determine the footing pressure pclay transmitted to the clay surface, in psf.

Apply the stated shape factors although the footing is treated as continuous.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `p_clay_psf` | 4746 | psf | ±0.5 % |

---
### M4P-231

- Template: `navfac-dm7-02__ch4-fig-6-example`; family: `manual_v04.navfac-dm7-02`
- Source: Foundations and Earth Structures, Design Manual 7.02 (NAVFAC DM-7.02) (1986), Ch4 Fig 6 example, p. 7.2-139

**Problem**

Figure 6, Examples of Computation of Allowable Bearing Capacity, Shallow Footings on Cohesive Soils. In each case a continuous footing 6' wide has its base 3.5' below the ground surface, in clay with C = 2.0 KSF, φ = 0, γT = 130 PCF; use a factor of safety Fs = 3.0. (A) Continuous footing with vertical load; ground water 1' below the ground surface. (B) Continuous footing with inclined load, the load inclined at 20° from the vertical; ground water 1' below the ground surface. (C) Continuous footing placed on slope: the footing is at the top of a 10° slope of height H = 8', with its base 3.5' below the top of the slope. (D) Continuous footing on two-layer foundation strata: upper clay C1 = 2.0 KSF, φ1 = 0, γT = 130 PCF; lower clay C2 = 4.0 KSF, φ2 = 0, γT = 130 PCF, beginning T = 3' below the footing base; D = 3.5'; ground water 1' below the ground surface. Values read in the example: (A) Nc = 5.53 (Figure 1); (B) Ncq = 3.8 and Nγq = 0 (Figure 3, D/B = 0.58); (C) Ncq = 6.75 for D/B = 1 and Ncq = 4.3 for D/B = 0 (Figure 4, stability number No = γH/c = 0.52); (D) Nc = 5.8 and Ncd/Nc = 1.15 (Figure 5, c2/c1 = 2, T/B = 0.5, D/B taken as 0.5). qult = cNc + γD, where γD is the effective surcharge pressure at the level of the base of the footing (γw = 62.5 PCF below the ground water); in (B) qult = cNcq + (γB/2)Nγq; in (C) qult = cNcq + γD with the total unit weight and D = 3.5 ft in γD at both end points, computed with the Ncq for D/B = 1 and for D/B = 0 and interpolated linearly to D/B = 3.5/6; in (D) qult = c1 Ncd + γD with Ncd = Nc × (Ncd/Nc). qall = qult/Fs. Determine the ultimate bearing capacity qult for case (A), in ksf.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_ult_ksf` | 11.4 | ksf | ±0.5 % |

---
### M4P-232

- Template: `navfac-dm7-02__ch4-fig-6-example`; family: `manual_v04.navfac-dm7-02`
- Source: Foundations and Earth Structures, Design Manual 7.02 (NAVFAC DM-7.02) (1986), Ch4 Fig 6 example, p. 7.2-139

**Problem**

Figure 6, Examples of Computation of Allowable Bearing Capacity, Shallow Footings on Cohesive Soils. In each case a continuous footing 6' wide has its base 3.5' below the ground surface, in clay with C = 2.0 KSF, φ = 0, γT = 130 PCF; use a factor of safety Fs = 3.0. (A) Continuous footing with vertical load; ground water 1' below the ground surface. (B) Continuous footing with inclined load, the load inclined at 20° from the vertical; ground water 1' below the ground surface. (C) Continuous footing placed on slope: the footing is at the top of a 10° slope of height H = 8', with its base 3.5' below the top of the slope. (D) Continuous footing on two-layer foundation strata: upper clay C1 = 2.0 KSF, φ1 = 0, γT = 130 PCF; lower clay C2 = 4.0 KSF, φ2 = 0, γT = 130 PCF, beginning T = 3' below the footing base; D = 3.5'; ground water 1' below the ground surface. Values read in the example: (A) Nc = 5.53 (Figure 1); (B) Ncq = 3.8 and Nγq = 0 (Figure 3, D/B = 0.58); (C) Ncq = 6.75 for D/B = 1 and Ncq = 4.3 for D/B = 0 (Figure 4, stability number No = γH/c = 0.52); (D) Nc = 5.8 and Ncd/Nc = 1.15 (Figure 5, c2/c1 = 2, T/B = 0.5, D/B taken as 0.5). qult = cNc + γD, where γD is the effective surcharge pressure at the level of the base of the footing (γw = 62.5 PCF below the ground water); in (B) qult = cNcq + (γB/2)Nγq; in (C) qult = cNcq + γD with the total unit weight and D = 3.5 ft in γD at both end points, computed with the Ncq for D/B = 1 and for D/B = 0 and interpolated linearly to D/B = 3.5/6; in (D) qult = c1 Ncd + γD with Ncd = Nc × (Ncd/Nc). qall = qult/Fs. Determine the allowable bearing capacity qall for case (A), in ksf.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_all_ksf` | 3.8 | ksf | ±1.32 % |

---
### M4P-233

- Template: `navfac-dm7-02__ch4-fig-6-example`; family: `manual_v04.navfac-dm7-02`
- Source: Foundations and Earth Structures, Design Manual 7.02 (NAVFAC DM-7.02) (1986), Ch4 Fig 6 example, p. 7.2-139

**Problem**

Figure 6, Examples of Computation of Allowable Bearing Capacity, Shallow Footings on Cohesive Soils. In each case a continuous footing 6' wide has its base 3.5' below the ground surface, in clay with C = 2.0 KSF, φ = 0, γT = 130 PCF; use a factor of safety Fs = 3.0. (A) Continuous footing with vertical load; ground water 1' below the ground surface. (B) Continuous footing with inclined load, the load inclined at 20° from the vertical; ground water 1' below the ground surface. (C) Continuous footing placed on slope: the footing is at the top of a 10° slope of height H = 8', with its base 3.5' below the top of the slope. (D) Continuous footing on two-layer foundation strata: upper clay C1 = 2.0 KSF, φ1 = 0, γT = 130 PCF; lower clay C2 = 4.0 KSF, φ2 = 0, γT = 130 PCF, beginning T = 3' below the footing base; D = 3.5'; ground water 1' below the ground surface. Values read in the example: (A) Nc = 5.53 (Figure 1); (B) Ncq = 3.8 and Nγq = 0 (Figure 3, D/B = 0.58); (C) Ncq = 6.75 for D/B = 1 and Ncq = 4.3 for D/B = 0 (Figure 4, stability number No = γH/c = 0.52); (D) Nc = 5.8 and Ncd/Nc = 1.15 (Figure 5, c2/c1 = 2, T/B = 0.5, D/B taken as 0.5). qult = cNc + γD, where γD is the effective surcharge pressure at the level of the base of the footing (γw = 62.5 PCF below the ground water); in (B) qult = cNcq + (γB/2)Nγq; in (C) qult = cNcq + γD with the total unit weight and D = 3.5 ft in γD at both end points, computed with the Ncq for D/B = 1 and for D/B = 0 and interpolated linearly to D/B = 3.5/6; in (D) qult = c1 Ncd + γD with Ncd = Nc × (Ncd/Nc). qall = qult/Fs. Determine the ultimate bearing capacity qult for case (B), in ksf.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_ult_ksf` | 7.6 | ksf | ±1 % |

---
### M4P-234

- Template: `navfac-dm7-02__ch4-fig-6-example`; family: `manual_v04.navfac-dm7-02`
- Source: Foundations and Earth Structures, Design Manual 7.02 (NAVFAC DM-7.02) (1986), Ch4 Fig 6 example, p. 7.2-139

**Problem**

Figure 6, Examples of Computation of Allowable Bearing Capacity, Shallow Footings on Cohesive Soils. In each case a continuous footing 6' wide has its base 3.5' below the ground surface, in clay with C = 2.0 KSF, φ = 0, γT = 130 PCF; use a factor of safety Fs = 3.0. (A) Continuous footing with vertical load; ground water 1' below the ground surface. (B) Continuous footing with inclined load, the load inclined at 20° from the vertical; ground water 1' below the ground surface. (C) Continuous footing placed on slope: the footing is at the top of a 10° slope of height H = 8', with its base 3.5' below the top of the slope. (D) Continuous footing on two-layer foundation strata: upper clay C1 = 2.0 KSF, φ1 = 0, γT = 130 PCF; lower clay C2 = 4.0 KSF, φ2 = 0, γT = 130 PCF, beginning T = 3' below the footing base; D = 3.5'; ground water 1' below the ground surface. Values read in the example: (A) Nc = 5.53 (Figure 1); (B) Ncq = 3.8 and Nγq = 0 (Figure 3, D/B = 0.58); (C) Ncq = 6.75 for D/B = 1 and Ncq = 4.3 for D/B = 0 (Figure 4, stability number No = γH/c = 0.52); (D) Nc = 5.8 and Ncd/Nc = 1.15 (Figure 5, c2/c1 = 2, T/B = 0.5, D/B taken as 0.5). qult = cNc + γD, where γD is the effective surcharge pressure at the level of the base of the footing (γw = 62.5 PCF below the ground water); in (B) qult = cNcq + (γB/2)Nγq; in (C) qult = cNcq + γD with the total unit weight and D = 3.5 ft in γD at both end points, computed with the Ncq for D/B = 1 and for D/B = 0 and interpolated linearly to D/B = 3.5/6; in (D) qult = c1 Ncd + γD with Ncd = Nc × (Ncd/Nc). qall = qult/Fs. Determine the allowable bearing capacity qall for case (B), in ksf.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_all_ksf` | 2.5 | ksf | ±2 % |

---
### M4P-235

- Template: `navfac-dm7-02__ch4-fig-6-example`; family: `manual_v04.navfac-dm7-02`
- Source: Foundations and Earth Structures, Design Manual 7.02 (NAVFAC DM-7.02) (1986), Ch4 Fig 6 example, p. 7.2-139

**Problem**

Figure 6, Examples of Computation of Allowable Bearing Capacity, Shallow Footings on Cohesive Soils. In each case a continuous footing 6' wide has its base 3.5' below the ground surface, in clay with C = 2.0 KSF, φ = 0, γT = 130 PCF; use a factor of safety Fs = 3.0. (A) Continuous footing with vertical load; ground water 1' below the ground surface. (B) Continuous footing with inclined load, the load inclined at 20° from the vertical; ground water 1' below the ground surface. (C) Continuous footing placed on slope: the footing is at the top of a 10° slope of height H = 8', with its base 3.5' below the top of the slope. (D) Continuous footing on two-layer foundation strata: upper clay C1 = 2.0 KSF, φ1 = 0, γT = 130 PCF; lower clay C2 = 4.0 KSF, φ2 = 0, γT = 130 PCF, beginning T = 3' below the footing base; D = 3.5'; ground water 1' below the ground surface. Values read in the example: (A) Nc = 5.53 (Figure 1); (B) Ncq = 3.8 and Nγq = 0 (Figure 3, D/B = 0.58); (C) Ncq = 6.75 for D/B = 1 and Ncq = 4.3 for D/B = 0 (Figure 4, stability number No = γH/c = 0.52); (D) Nc = 5.8 and Ncd/Nc = 1.15 (Figure 5, c2/c1 = 2, T/B = 0.5, D/B taken as 0.5). qult = cNc + γD, where γD is the effective surcharge pressure at the level of the base of the footing (γw = 62.5 PCF below the ground water); in (B) qult = cNcq + (γB/2)Nγq; in (C) qult = cNcq + γD with the total unit weight and D = 3.5 ft in γD at both end points, computed with the Ncq for D/B = 1 and for D/B = 0 and interpolated linearly to D/B = 3.5/6; in (D) qult = c1 Ncd + γD with Ncd = Nc × (Ncd/Nc). qall = qult/Fs. Determine the ultimate bearing capacity qult for case (C) at D/B = 1, at D/B = 0, and interpolated at D/B = 0.58, in ksf.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_ult_db1_ksf` | 14 | ksf | ±0.5 % |
| `q_ult_db0_ksf` | 9.1 | ksf | ±1 % |
| `q_ult_ksf` | 11.9 | ksf | ±0.5 % |

---
### M4P-236

- Template: `navfac-dm7-02__ch4-fig-6-example`; family: `manual_v04.navfac-dm7-02`
- Source: Foundations and Earth Structures, Design Manual 7.02 (NAVFAC DM-7.02) (1986), Ch4 Fig 6 example, p. 7.2-139

**Problem**

Figure 6, Examples of Computation of Allowable Bearing Capacity, Shallow Footings on Cohesive Soils. In each case a continuous footing 6' wide has its base 3.5' below the ground surface, in clay with C = 2.0 KSF, φ = 0, γT = 130 PCF; use a factor of safety Fs = 3.0. (A) Continuous footing with vertical load; ground water 1' below the ground surface. (B) Continuous footing with inclined load, the load inclined at 20° from the vertical; ground water 1' below the ground surface. (C) Continuous footing placed on slope: the footing is at the top of a 10° slope of height H = 8', with its base 3.5' below the top of the slope. (D) Continuous footing on two-layer foundation strata: upper clay C1 = 2.0 KSF, φ1 = 0, γT = 130 PCF; lower clay C2 = 4.0 KSF, φ2 = 0, γT = 130 PCF, beginning T = 3' below the footing base; D = 3.5'; ground water 1' below the ground surface. Values read in the example: (A) Nc = 5.53 (Figure 1); (B) Ncq = 3.8 and Nγq = 0 (Figure 3, D/B = 0.58); (C) Ncq = 6.75 for D/B = 1 and Ncq = 4.3 for D/B = 0 (Figure 4, stability number No = γH/c = 0.52); (D) Nc = 5.8 and Ncd/Nc = 1.15 (Figure 5, c2/c1 = 2, T/B = 0.5, D/B taken as 0.5). qult = cNc + γD, where γD is the effective surcharge pressure at the level of the base of the footing (γw = 62.5 PCF below the ground water); in (B) qult = cNcq + (γB/2)Nγq; in (C) qult = cNcq + γD with the total unit weight and D = 3.5 ft in γD at both end points, computed with the Ncq for D/B = 1 and for D/B = 0 and interpolated linearly to D/B = 3.5/6; in (D) qult = c1 Ncd + γD with Ncd = Nc × (Ncd/Nc). qall = qult/Fs. Determine the allowable bearing capacity qall for case (C), in ksf.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_all_ksf` | 4 | ksf | ±1.25 % |

---
### M4P-237

- Template: `navfac-dm7-02__ch4-fig-6-example`; family: `manual_v04.navfac-dm7-02`
- Source: Foundations and Earth Structures, Design Manual 7.02 (NAVFAC DM-7.02) (1986), Ch4 Fig 6 example, p. 7.2-139

**Problem**

Figure 6, Examples of Computation of Allowable Bearing Capacity, Shallow Footings on Cohesive Soils. In each case a continuous footing 6' wide has its base 3.5' below the ground surface, in clay with C = 2.0 KSF, φ = 0, γT = 130 PCF; use a factor of safety Fs = 3.0. (A) Continuous footing with vertical load; ground water 1' below the ground surface. (B) Continuous footing with inclined load, the load inclined at 20° from the vertical; ground water 1' below the ground surface. (C) Continuous footing placed on slope: the footing is at the top of a 10° slope of height H = 8', with its base 3.5' below the top of the slope. (D) Continuous footing on two-layer foundation strata: upper clay C1 = 2.0 KSF, φ1 = 0, γT = 130 PCF; lower clay C2 = 4.0 KSF, φ2 = 0, γT = 130 PCF, beginning T = 3' below the footing base; D = 3.5'; ground water 1' below the ground surface. Values read in the example: (A) Nc = 5.53 (Figure 1); (B) Ncq = 3.8 and Nγq = 0 (Figure 3, D/B = 0.58); (C) Ncq = 6.75 for D/B = 1 and Ncq = 4.3 for D/B = 0 (Figure 4, stability number No = γH/c = 0.52); (D) Nc = 5.8 and Ncd/Nc = 1.15 (Figure 5, c2/c1 = 2, T/B = 0.5, D/B taken as 0.5). qult = cNc + γD, where γD is the effective surcharge pressure at the level of the base of the footing (γw = 62.5 PCF below the ground water); in (B) qult = cNcq + (γB/2)Nγq; in (C) qult = cNcq + γD with the total unit weight and D = 3.5 ft in γD at both end points, computed with the Ncq for D/B = 1 and for D/B = 0 and interpolated linearly to D/B = 3.5/6; in (D) qult = c1 Ncd + γD with Ncd = Nc × (Ncd/Nc). qall = qult/Fs. Determine the ultimate bearing capacity qult for case (D), in ksf.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_ult_ksf` | 13.6 | ksf | ±0.5 % |

---
### M4P-238

- Template: `navfac-dm7-02__ch4-fig-6-example`; family: `manual_v04.navfac-dm7-02`
- Source: Foundations and Earth Structures, Design Manual 7.02 (NAVFAC DM-7.02) (1986), Ch4 Fig 6 example, p. 7.2-139

**Problem**

Figure 6, Examples of Computation of Allowable Bearing Capacity, Shallow Footings on Cohesive Soils. In each case a continuous footing 6' wide has its base 3.5' below the ground surface, in clay with C = 2.0 KSF, φ = 0, γT = 130 PCF; use a factor of safety Fs = 3.0. (A) Continuous footing with vertical load; ground water 1' below the ground surface. (B) Continuous footing with inclined load, the load inclined at 20° from the vertical; ground water 1' below the ground surface. (C) Continuous footing placed on slope: the footing is at the top of a 10° slope of height H = 8', with its base 3.5' below the top of the slope. (D) Continuous footing on two-layer foundation strata: upper clay C1 = 2.0 KSF, φ1 = 0, γT = 130 PCF; lower clay C2 = 4.0 KSF, φ2 = 0, γT = 130 PCF, beginning T = 3' below the footing base; D = 3.5'; ground water 1' below the ground surface. Values read in the example: (A) Nc = 5.53 (Figure 1); (B) Ncq = 3.8 and Nγq = 0 (Figure 3, D/B = 0.58); (C) Ncq = 6.75 for D/B = 1 and Ncq = 4.3 for D/B = 0 (Figure 4, stability number No = γH/c = 0.52); (D) Nc = 5.8 and Ncd/Nc = 1.15 (Figure 5, c2/c1 = 2, T/B = 0.5, D/B taken as 0.5). qult = cNc + γD, where γD is the effective surcharge pressure at the level of the base of the footing (γw = 62.5 PCF below the ground water); in (B) qult = cNcq + (γB/2)Nγq; in (C) qult = cNcq + γD with the total unit weight and D = 3.5 ft in γD at both end points, computed with the Ncq for D/B = 1 and for D/B = 0 and interpolated linearly to D/B = 3.5/6; in (D) qult = c1 Ncd + γD with Ncd = Nc × (Ncd/Nc). qall = qult/Fs. Determine the allowable bearing capacity qall for case (D), in ksf.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_all_ksf` | 4.5 | ksf | ±1.12 % |

---
### M4P-241

- Template: `navfac-dm7-02__ch4-fig-7-example`; family: `manual_v04.navfac-dm7-02`
- Source: Foundations and Earth Structures, Design Manual 7.02 (NAVFAC DM-7.02) (1986), Ch4 Fig 7 example, p. 7.2-140

**Problem**

Figure 7, Examples of Computation of Allowable Bearing Capacity, Shallow Footings on Granular Soils. In each case a continuous footing 6' wide rests on sand with φ = 35°, C = 0, γT = 130 PCF; use Fs = 3.0. (A) Continuous footing with vertical load: base 3.5' below the ground surface; ground water 1' below the ground surface. (B) Inclined continuous footing with inclined load: base inclined at α = 20°, 3.5' deep at its lower edge. Assume ground water table is located at great depth below base of footing. (C) Continuous footing placed back of slope: a 30° slope (β = 30°) 5' high; the footing edge is 6' back from the crest (b = 6') and its base is 3.5' below the top of the slope. Assume ground water table is located at great depth below base of footing. Values read in the example: (A) Nq = 34 and Nγ = 40 (approx.) (Figure 1); (B) Nγq = 60 (Figure 3, D/B = 0.58); (C) Nγq = 26 (Figure 4, b/B = 1.0, D/B = 0.58; the example averages its Figure 4 readings as (10 + 40 + 38 + 120)/8). (A) From Figure 2 with D ≤ B: qult = cNc + [γSUB D + (γT − γSUB) d] Nq + 0.5 γSUB B Nγ, with γSUB = .068 KCF and d = 1.0 ft (depth of the ground water); (B) and (C) qult = cNcq + γ(B/2)Nγq. qall = qult/Fs. Determine the ultimate bearing capacity qult for case (A), in ksf.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_ult_ksf` | 18.5 | ksf | ±1 % |

---
### M4P-242

- Template: `navfac-dm7-02__ch4-fig-7-example`; family: `manual_v04.navfac-dm7-02`
- Source: Foundations and Earth Structures, Design Manual 7.02 (NAVFAC DM-7.02) (1986), Ch4 Fig 7 example, p. 7.2-140

**Problem**

Figure 7, Examples of Computation of Allowable Bearing Capacity, Shallow Footings on Granular Soils. In each case a continuous footing 6' wide rests on sand with φ = 35°, C = 0, γT = 130 PCF; use Fs = 3.0. (A) Continuous footing with vertical load: base 3.5' below the ground surface; ground water 1' below the ground surface. (B) Inclined continuous footing with inclined load: base inclined at α = 20°, 3.5' deep at its lower edge. Assume ground water table is located at great depth below base of footing. (C) Continuous footing placed back of slope: a 30° slope (β = 30°) 5' high; the footing edge is 6' back from the crest (b = 6') and its base is 3.5' below the top of the slope. Assume ground water table is located at great depth below base of footing. Values read in the example: (A) Nq = 34 and Nγ = 40 (approx.) (Figure 1); (B) Nγq = 60 (Figure 3, D/B = 0.58); (C) Nγq = 26 (Figure 4, b/B = 1.0, D/B = 0.58; the example averages its Figure 4 readings as (10 + 40 + 38 + 120)/8). (A) From Figure 2 with D ≤ B: qult = cNc + [γSUB D + (γT − γSUB) d] Nq + 0.5 γSUB B Nγ, with γSUB = .068 KCF and d = 1.0 ft (depth of the ground water); (B) and (C) qult = cNcq + γ(B/2)Nγq. qall = qult/Fs. Determine the allowable bearing capacity qall for case (A), in ksf.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_all_ksf` | 6.2 | ksf | ±1.7 % |

---
### M4P-243

- Template: `navfac-dm7-02__ch4-fig-7-example`; family: `manual_v04.navfac-dm7-02`
- Source: Foundations and Earth Structures, Design Manual 7.02 (NAVFAC DM-7.02) (1986), Ch4 Fig 7 example, p. 7.2-140

**Problem**

Figure 7, Examples of Computation of Allowable Bearing Capacity, Shallow Footings on Granular Soils. In each case a continuous footing 6' wide rests on sand with φ = 35°, C = 0, γT = 130 PCF; use Fs = 3.0. (A) Continuous footing with vertical load: base 3.5' below the ground surface; ground water 1' below the ground surface. (B) Inclined continuous footing with inclined load: base inclined at α = 20°, 3.5' deep at its lower edge. Assume ground water table is located at great depth below base of footing. (C) Continuous footing placed back of slope: a 30° slope (β = 30°) 5' high; the footing edge is 6' back from the crest (b = 6') and its base is 3.5' below the top of the slope. Assume ground water table is located at great depth below base of footing. Values read in the example: (A) Nq = 34 and Nγ = 40 (approx.) (Figure 1); (B) Nγq = 60 (Figure 3, D/B = 0.58); (C) Nγq = 26 (Figure 4, b/B = 1.0, D/B = 0.58; the example averages its Figure 4 readings as (10 + 40 + 38 + 120)/8). (A) From Figure 2 with D ≤ B: qult = cNc + [γSUB D + (γT − γSUB) d] Nq + 0.5 γSUB B Nγ, with γSUB = .068 KCF and d = 1.0 ft (depth of the ground water); (B) and (C) qult = cNcq + γ(B/2)Nγq. qall = qult/Fs. Determine the ultimate bearing capacity qult for case (B), in ksf.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_ult_ksf` | 23.4 | ksf | ±0.5 % |

---
### M4P-244

- Template: `navfac-dm7-02__ch4-fig-7-example`; family: `manual_v04.navfac-dm7-02`
- Source: Foundations and Earth Structures, Design Manual 7.02 (NAVFAC DM-7.02) (1986), Ch4 Fig 7 example, p. 7.2-140

**Problem**

Figure 7, Examples of Computation of Allowable Bearing Capacity, Shallow Footings on Granular Soils. In each case a continuous footing 6' wide rests on sand with φ = 35°, C = 0, γT = 130 PCF; use Fs = 3.0. (A) Continuous footing with vertical load: base 3.5' below the ground surface; ground water 1' below the ground surface. (B) Inclined continuous footing with inclined load: base inclined at α = 20°, 3.5' deep at its lower edge. Assume ground water table is located at great depth below base of footing. (C) Continuous footing placed back of slope: a 30° slope (β = 30°) 5' high; the footing edge is 6' back from the crest (b = 6') and its base is 3.5' below the top of the slope. Assume ground water table is located at great depth below base of footing. Values read in the example: (A) Nq = 34 and Nγ = 40 (approx.) (Figure 1); (B) Nγq = 60 (Figure 3, D/B = 0.58); (C) Nγq = 26 (Figure 4, b/B = 1.0, D/B = 0.58; the example averages its Figure 4 readings as (10 + 40 + 38 + 120)/8). (A) From Figure 2 with D ≤ B: qult = cNc + [γSUB D + (γT − γSUB) d] Nq + 0.5 γSUB B Nγ, with γSUB = .068 KCF and d = 1.0 ft (depth of the ground water); (B) and (C) qult = cNcq + γ(B/2)Nγq. qall = qult/Fs. Determine the allowable bearing capacity qall for case (B), in ksf.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_all_ksf` | 7.8 | ksf | ±1 % |

---
### M4P-245

- Template: `navfac-dm7-02__ch4-fig-7-example`; family: `manual_v04.navfac-dm7-02`
- Source: Foundations and Earth Structures, Design Manual 7.02 (NAVFAC DM-7.02) (1986), Ch4 Fig 7 example, p. 7.2-140

**Problem**

Figure 7, Examples of Computation of Allowable Bearing Capacity, Shallow Footings on Granular Soils. In each case a continuous footing 6' wide rests on sand with φ = 35°, C = 0, γT = 130 PCF; use Fs = 3.0. (A) Continuous footing with vertical load: base 3.5' below the ground surface; ground water 1' below the ground surface. (B) Inclined continuous footing with inclined load: base inclined at α = 20°, 3.5' deep at its lower edge. Assume ground water table is located at great depth below base of footing. (C) Continuous footing placed back of slope: a 30° slope (β = 30°) 5' high; the footing edge is 6' back from the crest (b = 6') and its base is 3.5' below the top of the slope. Assume ground water table is located at great depth below base of footing. Values read in the example: (A) Nq = 34 and Nγ = 40 (approx.) (Figure 1); (B) Nγq = 60 (Figure 3, D/B = 0.58); (C) Nγq = 26 (Figure 4, b/B = 1.0, D/B = 0.58; the example averages its Figure 4 readings as (10 + 40 + 38 + 120)/8). (A) From Figure 2 with D ≤ B: qult = cNc + [γSUB D + (γT − γSUB) d] Nq + 0.5 γSUB B Nγ, with γSUB = .068 KCF and d = 1.0 ft (depth of the ground water); (B) and (C) qult = cNcq + γ(B/2)Nγq. qall = qult/Fs. Determine the ultimate bearing capacity qult for case (C), in ksf.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_ult_ksf` | 10.2 | ksf | ±0.8 % |

---
### M4P-246

- Template: `navfac-dm7-02__ch4-fig-7-example`; family: `manual_v04.navfac-dm7-02`
- Source: Foundations and Earth Structures, Design Manual 7.02 (NAVFAC DM-7.02) (1986), Ch4 Fig 7 example, p. 7.2-140

**Problem**

Figure 7, Examples of Computation of Allowable Bearing Capacity, Shallow Footings on Granular Soils. In each case a continuous footing 6' wide rests on sand with φ = 35°, C = 0, γT = 130 PCF; use Fs = 3.0. (A) Continuous footing with vertical load: base 3.5' below the ground surface; ground water 1' below the ground surface. (B) Inclined continuous footing with inclined load: base inclined at α = 20°, 3.5' deep at its lower edge. Assume ground water table is located at great depth below base of footing. (C) Continuous footing placed back of slope: a 30° slope (β = 30°) 5' high; the footing edge is 6' back from the crest (b = 6') and its base is 3.5' below the top of the slope. Assume ground water table is located at great depth below base of footing. Values read in the example: (A) Nq = 34 and Nγ = 40 (approx.) (Figure 1); (B) Nγq = 60 (Figure 3, D/B = 0.58); (C) Nγq = 26 (Figure 4, b/B = 1.0, D/B = 0.58; the example averages its Figure 4 readings as (10 + 40 + 38 + 120)/8). (A) From Figure 2 with D ≤ B: qult = cNc + [γSUB D + (γT − γSUB) d] Nq + 0.5 γSUB B Nγ, with γSUB = .068 KCF and d = 1.0 ft (depth of the ground water); (B) and (C) qult = cNcq + γ(B/2)Nγq. qall = qult/Fs. Determine the allowable bearing capacity qall for case (C), in ksf.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_all_ksf` | 3.4 | ksf | ±1.48 % |

---
### SB-106-08d9a286f5ff

- Template: `SB-106`; family: `shallow_v02.adequacy_verdict_sand`
- Source: published_example

**Problem**

The 1.9 m by 3.8 m footing rests 1.5 m below finished grade.

The sand tests 38 degrees in friction and 18.5 kN/m3 in weight, with c = 0. Groundwater levels off 3.5 m beneath the surface. The structure applies a uniform bearing pressure of 562.38 kPa; the required factor of safety is 3.

Evaluate the allowable bearing value q_all in kPa and a pass-or-fail verdict against the applied pressure. Neglect depth and inclination factors.

Use Vesić's bearing capacity factors, with N_γ = 2(N_q + 1) tan φ, and the shape factors s_q = 1 + (B/L) tan φ and s_γ = 1 − 0.4 B/L. With the water table below the base, use in the N_γ term γ = γ′ + (d/1.5B)·γ_w, where d is the depth of the water table below the base, and the full γ where d ≥ 1.5B.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_all` | 937.292 | kPa | ±2 % |
| `verdict` | `adequate` | - | exact match |

---
### SB-106-0a2fca2f6176

- Template: `SB-106`; family: `shallow_v02.adequacy_verdict_sand`
- Source: published_example

**Problem**

Establish the footing verdict — adequate or not — plus q_all, the allowable capacity (kPa) for the conditions below. Neglect depth and inclination factors.

The footing plan is 1.5 m across by 2.25 m long, the base 0.75 m down. The sand below the base is clean: 19.5 kN/m3 unit weight, 34 degree friction angle, c = 0. A water table sits 2.5 m under the surface. Service loading works out to 467.06 kPa on the base, and the design calls for a safety factor of 2.5.

Use Vesić's bearing capacity factors, with N_γ = 2(N_q + 1) tan φ, and the shape factors s_q = 1 + (B/L) tan φ and s_γ = 1 − 0.4 B/L. With the water table below the base, use in the N_γ term γ = γ′ + (d/1.5B)·γ_w, where d is the depth of the water table below the base, and the full γ where d ≥ 1.5B.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_all` | 406.136 | kPa | ±2 % |
| `verdict` | `not adequate` | - | exact match |

---
### SB-106-1fa7dd54a5d8

- Template: `SB-106`; family: `shallow_v02.adequacy_verdict_sand`
- Source: published_example

**Problem**

The sand tests 36 degrees in friction and 19.5 kN/m3 in weight, with c = 0. 529.24 kPa acts on the base under service conditions, at a 2.5 factor of safety. Groundwater was struck 2.5 m down. Plan: 2 m by 2 m; founding level 1 m down.

Find the allowable capacity q_all (kPa) and whether the footing passes under the applied pressure — the verdict. Neglect depth and inclination factors.

Use Vesić's bearing capacity factors, with N_γ = 2(N_q + 1) tan φ, and the shape factors s_q = 1 + (B/L) tan φ and s_γ = 1 − 0.4 B/L. With the water table below the base, use in the N_γ term γ = γ′ + (d/1.5B)·γ_w, where d is the depth of the water table below the base, and the full γ where d ≥ 1.5B.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_all` | 705.659 | kPa | ±2 % |
| `verdict` | `adequate` | - | exact match |

---
### SB-106-5a90634ce635

- Template: `SB-106`; family: `shallow_v02.adequacy_verdict_sand`
- Source: published_example

**Problem**

A spread footing, 1.7 m by 2.55 m in plan, sits 1.75 m deep. Saturation starts 3.5 m beneath the surface.

Friction angle 34 degrees; unit weight 19.5 kN/m3; cohesion zero. Under service conditions the footing must carry 781.98 kPa at FS = 3.

Quantify the allowable bearing capacity q_all in kPa and the verdict for the footing under the applied pressure. Neglect depth and inclination factors.

Use Vesić's bearing capacity factors, with N_γ = 2(N_q + 1) tan φ, and the shape factors s_q = 1 + (B/L) tan φ and s_γ = 1 − 0.4 B/L. With the water table below the base, use in the N_γ term γ = γ′ + (d/1.5B)·γ_w, where d is the depth of the water table below the base, and the full γ where d ≥ 1.5B.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_all` | 625.581 | kPa | ±2 % |
| `verdict` | `not adequate` | - | exact match |

---
### SB-106-792e9a0c1d7e

- Template: `SB-106`; family: `shallow_v02.adequacy_verdict_sand`
- Source: published_example

**Problem**

The base, 1.8 m by 2.7 m, is buried 1.5 m.

Investigation logs a clean sand whose friction angle is 37 degrees at 19 kN/m3. Monitoring wells read 3.5 m to water. Service pressure comes to 724.39 kPa; design demands FS = 3.

Evaluate the footing verdict — adequate or not — plus q_all, the allowable capacity (kPa). Neglect depth and inclination factors.

Use Vesić's bearing capacity factors, with N_γ = 2(N_q + 1) tan φ, and the shape factors s_q = 1 + (B/L) tan φ and s_γ = 1 − 0.4 B/L. With the water table below the base, use in the N_γ term γ = γ′ + (d/1.5B)·γ_w, where d is the depth of the water table below the base, and the full γ where d ≥ 1.5B.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_all` | 852.221 | kPa | ±2 % |
| `verdict` | `adequate` | - | exact match |

---
### SB-106-7b9940f5d3bd

- Template: `SB-106`; family: `shallow_v02.adequacy_verdict_sand`
- Source: published_example

**Problem**

A 1.9 m wide, 2.38 m long footing is founded at 0.75 m depth.

The sand tests 38 degrees in friction and 19.5 kN/m3 in weight, with c = 0. A water table sits 2.5 m under the surface. The check pairs a 1094.7 kPa working pressure with FS 2.5.

Evaluate the allowable bearing capacity q_all in kPa, and the verdict — whether the footing is adequate for the applied pressure. Neglect depth and inclination factors.

Use Vesić's bearing capacity factors, with N_γ = 2(N_q + 1) tan φ, and the shape factors s_q = 1 + (B/L) tan φ and s_γ = 1 − 0.4 B/L. With the water table below the base, use in the N_γ term γ = γ′ + (d/1.5B)·γ_w, where d is the depth of the water table below the base, and the full γ where d ≥ 1.5B.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_all` | 781.928 | kPa | ±2 % |
| `verdict` | `not adequate` | - | exact match |

---
### SB-106-7f0a2833b8de

- Template: `SB-106`; family: `shallow_v02.adequacy_verdict_sand`
- Source: published_example

**Problem**

A spread footing 2.9 m square is placed with its base 1.75 m deep.

The sand tests 35 degrees in friction and 20 kN/m3 in weight, with c = 0. The phreatic surface lies 4 m down. 628.6 kPa acts on the base under service conditions, at a 2.5 factor of safety.

Evaluate the allowable capacity q_all, kPa, and an adequacy call against the applied pressure. Neglect depth and inclination factors.

Use Vesić's bearing capacity factors, with N_γ = 2(N_q + 1) tan φ, and the shape factors s_q = 1 + (B/L) tan φ and s_γ = 1 − 0.4 B/L. With the water table below the base, use in the N_γ term γ = γ′ + (d/1.5B)·γ_w, where d is the depth of the water table below the base, and the full γ where d ≥ 1.5B.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_all` | 1047.67 | kPa | ±2 % |
| `verdict` | `adequate` | - | exact match |

---
### SB-106-8ed49645bd28

- Template: `SB-106`; family: `shallow_v02.adequacy_verdict_sand`
- Source: published_example

**Problem**

The 2.4 m by 4.8 m footing rests 0.75 m below finished grade. A water table sits 2 m under the surface.

Cohesionless bearing sand: phi 35 degrees, gamma 19 kN/m3. Under service conditions the footing must carry 561.83 kPa at FS = 2.5.

Quantify the allowable capacity q_all, kPa, and an adequacy call against the applied pressure. Neglect depth and inclination factors.

Use Vesić's bearing capacity factors, with N_γ = 2(N_q + 1) tan φ, and the shape factors s_q = 1 + (B/L) tan φ and s_γ = 1 − 0.4 B/L. With the water table below the base, use in the N_γ term γ = γ′ + (d/1.5B)·γ_w, where d is the depth of the water table below the base, and the full γ where d ≥ 1.5B.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_all` | 488.546 | kPa | ±2 % |
| `verdict` | `not adequate` | - | exact match |

---
### SB-106-d2a697776185

- Template: `SB-106`; family: `shallow_v02.adequacy_verdict_sand`
- Source: published_example

**Problem**

Plan: 2.6 m by 3.25 m; founding level 1.5 m down. Monitoring wells read 1 m to water.

Investigation logs a clean sand whose friction angle is 34 degrees at 19.5 kN/m3. Under service conditions the footing must carry 363.8 kPa at FS = 3.

Quantify the allowable bearing capacity q_all in kPa, and the verdict — whether the footing is adequate for the applied pressure. Neglect depth and inclination factors.

Use Vesić's bearing capacity factors, with N_γ = 2(N_q + 1) tan φ, and the shape factors s_q = 1 + (B/L) tan φ and s_γ = 1 − 0.4 B/L. With the water table below the base, use in the N_γ term γ = γ′ + (d/1.5B)·γ_w, where d is the depth of the water table below the base, and the full γ where d ≥ 1.5B.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_all` | 485.068 | kPa | ±2 % |
| `verdict` | `adequate` | - | exact match |

---
### SB-107-327ba5205ddd

- Template: `SB-107`; family: `shallow_v02.governing_case_c_phi`
- Source: published_example

**Problem**

A footing of 1.7 m width and 2.55 m length bears at 0.75 m depth.

At 19 kN/m3 unit weight, the stratum holds c = 15 kPa and a 28 degree friction angle. Groundwater was not encountered near founding depth. Under service load the resultant is central; under the storm combination it moves to an eccentricity of 0.102 m along the width (0.06 B). The safety factor is 3 for both. The fines classify at LL 41 and PI 18 with 26 percent moisture.

Evaluate three pressures: q_all_concentric, q_all_eccentric, and q_all_governing, kPa each. Neglect depth and inclination factors.

Use Vesić's bearing capacity factors with s_c = 1 + (B/L)(N_q/N_c), s_q = 1 + (B/L) tan φ and s_γ = 1 − 0.4 B/L. In the eccentric case B′ = B − 2e replaces B in the N_γ term only; the shape factors keep the full B/L.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_all_concentric` | 338.781 | kPa | ±2 % |
| `q_all_eccentric` | 330.862 | kPa | ±2 % |
| `q_all_governing` | 330.862 | kPa | ±2 % |

---
### SB-107-3cefe95a4045

- Template: `SB-107`; family: `shallow_v02.governing_case_c_phi`
- Source: published_example

**Problem**

Plan: 2.1 m by 3.15 m; founding level 1.75 m down. Borings encountered no water table to their full depth.

The founding soil carries a cohesion of 20 kPa, a friction angle of 28 degrees, and a unit weight of 19.5 kN/m3. Two conditions — centred, and 0.252 m eccentric across the width (0.12 B) — are compared at FS 2.5. With LL 62 and PI 32, the deposit holds 40 percent moisture.

Quantify in kPa: q_all_concentric, q_all_eccentric, and whichever governs as q_all_governing. Neglect depth and inclination factors.

Use Vesić's bearing capacity factors with s_c = 1 + (B/L)(N_q/N_c), s_q = 1 + (B/L) tan φ and s_γ = 1 − 0.4 B/L. In the eccentric case B′ = B − 2e replaces B in the N_γ term only; the shape factors keep the full B/L.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_all_concentric` | 657.483 | kPa | ±2 % |
| `q_all_eccentric` | 633.387 | kPa | ±2 % |
| `q_all_governing` | 633.387 | kPa | ±2 % |

---
### SB-107-5814ea2a8309

- Template: `SB-107`; family: `shallow_v02.governing_case_c_phi`
- Source: published_example

**Problem**

Establish for each case the allowable bearing pressure (q_all_concentric, q_all_eccentric) and the governing q_all_governing, in kPa for the conditions below. Neglect depth and inclination factors.

A 1.9 m wide, 2.28 m long footing is founded at 1.75 m depth. The soil parameters run 10 kPa of cohesion, 32 degrees of friction, and 20.5 kN/m3 of unit weight. The water table, if any, lies below exploration depth. Storm loading moves the resultant 0.114 m off-centre along the width; service loading keeps it central. Use FS = 3. Water content of 28 percent pairs with a 44 liquid limit and 20 plasticity index.

Use Vesić's bearing capacity factors with s_c = 1 + (B/L)(N_q/N_c), s_q = 1 + (B/L) tan φ and s_γ = 1 − 0.4 B/L. In the eccentric case B′ = B − 2e replaces B in the N_γ term only; the shape factors keep the full B/L.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_all_concentric` | 734.92 | kPa | ±2 % |
| `q_all_eccentric` | 719.229 | kPa | ±2 % |
| `q_all_governing` | 719.229 | kPa | ±2 % |

---
### SB-107-6090deba0200

- Template: `SB-107`; family: `shallow_v02.governing_case_c_phi`
- Source: published_example

**Problem**

The founding stratum shows 10 kPa cohesion alongside 30 degrees at 19.5 kN/m3. The comparison runs concentric against 0.152 m off-centre, both under a 3 safety factor. LL 41, PI 18, moisture 26 percent round out the lab card. The water table, if any, lies below exploration depth. A 1.9 m by 2.85 m bearing area lies 0.75 m beneath grade.

Find the allowable bearing pressure of each case — q_all_concentric and q_all_eccentric — and the governing value q_all_governing, all in kPa. Neglect depth and inclination factors.

Use Vesić's bearing capacity factors with s_c = 1 + (B/L)(N_q/N_c), s_q = 1 + (B/L) tan φ and s_γ = 1 − 0.4 B/L. In the eccentric case B′ = B − 2e replaces B in the N_γ term only; the shape factors keep the full B/L.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_all_concentric` | 367.036 | kPa | ±2 % |
| `q_all_eccentric` | 350.805 | kPa | ±2 % |
| `q_all_governing` | 350.805 | kPa | ±2 % |

---
### SB-107-6f01ba03f6b7

- Template: `SB-107`; family: `shallow_v02.governing_case_c_phi`
- Source: published_example

**Problem**

Establish for each case the allowable bearing pressure (q_all_concentric, q_all_eccentric) and the governing q_all_governing, in kPa for the conditions below. Neglect depth and inclination factors.

The footing plan is 1.9 m across by 2.28 m long, the base 0.75 m down. The founding stratum shows 20 kPa cohesion alongside 29 degrees at 19 kN/m3. All exploratory holes finished dry. Case one is concentric; case two puts the resultant 0.152 m off-centre along the width. FS = 3 governs both. Atterberg results: 41 liquid limit, 18 plasticity index, 26 percent water.

Use Vesić's bearing capacity factors with s_c = 1 + (B/L)(N_q/N_c), s_q = 1 + (B/L) tan φ and s_γ = 1 − 0.4 B/L. In the eccentric case B′ = B − 2e replaces B in the N_γ term only; the shape factors keep the full B/L.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_all_concentric` | 468.84 | kPa | ±2 % |
| `q_all_eccentric` | 456.429 | kPa | ±2 % |
| `q_all_governing` | 456.429 | kPa | ±2 % |

---
### SB-107-787a1a00f086

- Template: `SB-107`; family: `shallow_v02.governing_case_c_phi`
- Source: published_example

**Problem**

c = 15 kPa, phi = 31 degrees, gamma = 19 kN/m3 for the founding soil. The governing check is wanted across two cases at FS = 2.5: concentric service load, and a storm case with the resultant 0.12 m off-centre across the width. Index properties: LL 53 percent, PI 26 percent, natural moisture 34 percent. Groundwater is absent from the depth range of interest. The base, 2 m by 2.4 m, is buried 1 m.

Find in kPa: q_all_concentric, q_all_eccentric, and whichever governs as q_all_governing. Neglect depth and inclination factors.

Use Vesić's bearing capacity factors with s_c = 1 + (B/L)(N_q/N_c), s_q = 1 + (B/L) tan φ and s_γ = 1 − 0.4 B/L. In the eccentric case B′ = B − 2e replaces B in the N_γ term only; the shape factors keep the full B/L.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_all_concentric` | 666.188 | kPa | ±2 % |
| `q_all_eccentric` | 650.384 | kPa | ±2 % |
| `q_all_governing` | 650.384 | kPa | ±2 % |

---
### SB-107-925a190bae0a

- Template: `SB-107`; family: `shallow_v02.governing_case_c_phi`
- Source: published_example

**Problem**

Establish kPa allowables for both cases — q_all_concentric, q_all_eccentric — and the governing figure q_all_governing for the conditions below. Neglect depth and inclination factors.

A spread footing, 2.3 m by 2.76 m in plan, sits 1 m deep. The founding soil carries a cohesion of 10 kPa, a friction angle of 27 degrees, and a unit weight of 19 kN/m3. Borings encountered no water table to their full depth. Two checks at a 3 safety factor: one concentric, one with 0.23 m of eccentricity along the width. LL 53, PI 26, moisture 34 percent round out the lab card.

Use Vesić's bearing capacity factors with s_c = 1 + (B/L)(N_q/N_c), s_q = 1 + (B/L) tan φ and s_γ = 1 − 0.4 B/L. In the eccentric case B′ = B − 2e replaces B in the N_γ term only; the shape factors keep the full B/L.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_all_concentric` | 305.819 | kPa | ±2 % |
| `q_all_eccentric` | 291.767 | kPa | ±2 % |
| `q_all_governing` | 291.767 | kPa | ±2 % |

---
### SB-107-d466386e35ad

- Template: `SB-107`; family: `shallow_v02.governing_case_c_phi`
- Source: published_example

**Problem**

Laboratory results give c = 10 kPa, phi = 28 degrees, and a total unit weight of 20 kN/m3. The governing check is wanted across two cases at FS = 3: concentric service load, and a storm case with the resultant 0.108 m off-centre across the width. Plasticity data run LL = 56, PI = 28, w = 36 percent. The water table, if any, lies below exploration depth. Plan: 1.8 m by 2.16 m; founding level 2 m down.

Find the allowable pressures q_all_concentric and q_all_eccentric in kPa, with q_all_governing marking the governing case. Neglect depth and inclination factors.

Use Vesić's bearing capacity factors with s_c = 1 + (B/L)(N_q/N_c), s_q = 1 + (B/L) tan φ and s_γ = 1 − 0.4 B/L. In the eccentric case B′ = B − 2e replaces B in the N_γ term only; the shape factors keep the full B/L.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_all_concentric` | 476.995 | kPa | ±2 % |
| `q_all_eccentric` | 468.971 | kPa | ±2 % |
| `q_all_governing` | 468.971 | kPa | ±2 % |

---
### SB-107-e76670e3760f

- Template: `SB-107`; family: `shallow_v02.governing_case_c_phi`
- Source: published_example

**Problem**

A 3 m wide, 5.4 m long footing is founded at 1.25 m depth.

Strength runs c 5 kPa with phi 29 degrees; weight is 19 kN/m3. The profile stayed dry through the depth explored. The comparison runs concentric against 0.3 m off-centre, both under a 2.5 safety factor. LL 50, PI 24, moisture 32 percent round out the lab card.

Evaluate the allowable pressures q_all_concentric and q_all_eccentric in kPa, with q_all_governing marking the governing case. Neglect depth and inclination factors.

Use Vesić's bearing capacity factors with s_c = 1 + (B/L)(N_q/N_c), s_q = 1 + (B/L) tan φ and s_γ = 1 − 0.4 B/L. In the eccentric case B′ = B − 2e replaces B in the N_γ term only; the shape factors keep the full B/L.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_all_concentric` | 449.771 | kPa | ±2 % |
| `q_all_eccentric` | 415.479 | kPa | ±2 % |
| `q_all_governing` | 415.479 | kPa | ±2 % |

---
### SB-108-02e723a202e3

- Template: `SB-108`; family: `shallow_v02.required_width_us`
- Source: published_example

**Problem**

Size a square footing, embedded 5 ft, for a 150 kip axial load with FS = 2.

Clean bearing sand tests at phi = 34 degrees and weighs 125 pcf. All exploratory holes finished dry.

Evaluate the necessary footing width b_req_ft in ft. Neglect depth and inclination factors.

Use Vesić's factors, N_q = e^(π tan φ)·tan²(45° + φ/2) and N_γ = 2(N_q + 1) tan φ, with the square-footing shape factors s_q = 1 + tan φ and s_γ = 0.6, and size the footing on the gross pressure: q_ult/FS = Q/B².

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `b_req_ft` | 2.91524 | ft | ±2 % |

---
### SB-108-490a9e55cd15

- Template: `SB-108`; family: `shallow_v02.required_width_us`
- Source: published_example

**Problem**

Choose the width: 475 kips arrive 8 ft below grade, and the safety factor is 2.5. The water table, if any, lies below exploration depth.

The supporting sand carries phi = 32 degrees at a total unit weight of 122.5 pcf, with no cohesion.

Quantify the footing width that suffices, b_req_ft, in ft. Neglect depth and inclination factors.

Use Vesić's factors, N_q = e^(π tan φ)·tan²(45° + φ/2) and N_γ = 2(N_q + 1) tan φ, with the square-footing shape factors s_q = 1 + tan φ and s_γ = 0.6, and size the footing on the gross pressure: q_ult/FS = Q/B².

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `b_req_ft` | 5.26999 | ft | ±2 % |

---
### SB-108-91702dd11857

- Template: `SB-108`; family: `shallow_v02.required_width_us`
- Source: published_example

**Problem**

Choose the width: 250 kips arrive 2 ft below grade, and the safety factor is 3. The boring log records no groundwater.

The sand runs 120 pcf in unit weight with a 32 degree friction angle, cohesionless throughout.

Quantify in ft, the required width b_req_ft of the footing. Neglect depth and inclination factors.

Use Vesić's factors, N_q = e^(π tan φ)·tan²(45° + φ/2) and N_γ = 2(N_q + 1) tan φ, with the square-footing shape factors s_q = 1 + tan φ and s_γ = 0.6, and size the footing on the gross pressure: q_ult/FS = Q/B².

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `b_req_ft` | 6.76354 | ft | ±2 % |

---
### SB-108-93c592692c31

- Template: `SB-108`; family: `shallow_v02.required_width_us`
- Source: published_example

**Problem**

The bearing sand is clean, with a friction angle of 36 degrees and a unit weight of 120 pcf. The influence zone is dry; no water table was found. Proportion a square footing, base 4 ft down, to a 250 kip column load and FS 2.5.

Find a single dimension: the required width b_req_ft in feet. Neglect depth and inclination factors.

Use Vesić's factors, N_q = e^(π tan φ)·tan²(45° + φ/2) and N_γ = 2(N_q + 1) tan φ, with the square-footing shape factors s_q = 1 + tan φ and s_γ = 0.6, and size the footing on the gross pressure: q_ult/FS = Q/B².

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `b_req_ft` | 3.98463 | ft | ±2 % |

---
### SB-108-9bad6077dcca

- Template: `SB-108`; family: `shallow_v02.required_width_us`
- Source: published_example

**Problem**

A column delivers 275 kips to a square footing 7 ft deep, designed at a safety factor of 2.5.

Site data give 32 degrees of friction at 127.5 pcf for the cohesionless sand. No water table was met within the depth of interest.

Evaluate the necessary footing width b_req_ft in ft. Neglect depth and inclination factors.

Use Vesić's factors, N_q = e^(π tan φ)·tan²(45° + φ/2) and N_γ = 2(N_q + 1) tan φ, with the square-footing shape factors s_q = 1 + tan φ and s_γ = 0.6, and size the footing on the gross pressure: q_ult/FS = Q/B².

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `b_req_ft` | 4.22605 | ft | ±2 % |

---
### SB-108-a933280fb27d

- Template: `SB-108`; family: `shallow_v02.required_width_us`
- Source: published_example

**Problem**

A square footing founded 2 ft below grade must carry a column load of 200 kips; the factor of safety is 2.5 and the width is to be sized.

phi = 35 degrees at 125 pcf characterises the clean sand. The influence zone is dry; no water table was found.

Evaluate the necessary footing width b_req_ft in ft. Neglect depth and inclination factors.

Use Vesić's factors, N_q = e^(π tan φ)·tan²(45° + φ/2) and N_γ = 2(N_q + 1) tan φ, with the square-footing shape factors s_q = 1 + tan φ and s_γ = 0.6, and size the footing on the gross pressure: q_ult/FS = Q/B².

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `b_req_ft` | 4.7015 | ft | ±2 % |

---
### SB-108-b4e7924a5de5

- Template: `SB-108`; family: `shallow_v02.required_width_us`
- Source: published_example

**Problem**

Borings log cohesionless sand at 127.5 pcf whose friction angle is 36 degrees. No groundwater appeared in any of the holes. A square footing founded 4 ft below grade must carry a column load of 500 kips; the factor of safety is 2.5 and the width is to be sized.

Find b_req_ft — the footing width needed, ft units. Neglect depth and inclination factors.

Use Vesić's factors, N_q = e^(π tan φ)·tan²(45° + φ/2) and N_γ = 2(N_q + 1) tan φ, with the square-footing shape factors s_q = 1 + tan φ and s_γ = 0.6, and size the footing on the gross pressure: q_ult/FS = Q/B².

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `b_req_ft` | 5.29167 | ft | ±2 % |

---
### SB-108-cb3c406715b8

- Template: `SB-108`; family: `shallow_v02.required_width_us`
- Source: published_example

**Problem**

A column delivers 300 kips to a square footing 3 ft deep, designed at a safety factor of 2.5. The profile stayed dry through the depth explored.

Site data give 35 degrees of friction at 125 pcf for the cohesionless sand.

Quantify the width required of the footing, b_req_ft (ft). Neglect depth and inclination factors.

Use Vesić's factors, N_q = e^(π tan φ)·tan²(45° + φ/2) and N_γ = 2(N_q + 1) tan φ, with the square-footing shape factors s_q = 1 + tan φ and s_γ = 0.6, and size the footing on the gross pressure: q_ult/FS = Q/B².

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `b_req_ft` | 4.98311 | ft | ±2 % |

---
### SB-108-ee152f2cd2a0

- Template: `SB-108`; family: `shallow_v02.required_width_us`
- Source: published_example

**Problem**

The width is open for a square footing 5 ft deep carrying 375 kips at FS = 2. No water table was met within the depth of interest.

phi = 38 degrees at 130 pcf characterises the clean sand.

Quantify b_req_ft — the footing width needed, ft units. Neglect depth and inclination factors.

Use Vesić's factors, N_q = e^(π tan φ)·tan²(45° + φ/2) and N_γ = 2(N_q + 1) tan φ, with the square-footing shape factors s_q = 1 + tan φ and s_γ = 0.6, and size the footing on the gross pressure: q_ult/FS = Q/B².

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `b_req_ft` | 3.34953 | ft | ±2 % |

---
### T4P-SB-01-02c652f8b488

- Template: `T4P-SB-01`; family: `v04_public.shallow_bearing.two_factor_sets`
- Source: dual_implementation

**Problem**

Each side of the square footing is 1.1 m; it bears 0.9 m below the surface. The ground is a medium dense clean sand (c′ = 0) with φ′ = 36° and γ = 20 kN/m³. Treat the sand as dry: the water table sits well beneath the bearing mechanism. The column delivers 510 kN to the footing.

Use Brinch Hansen N_γ with each set: apply the Meyerhof (1963) shape and depth factors (q_ult_meyerhof), then apply the Brinch Hansen (1970) shape and depth factors (q_ult_hansen). Report q_ult_meyerhof and q_ult_hansen, the gross limit unit bearing capacity in kPa by each set. Neglect inclination factors.

Meyerhof (1963): s_q = s_γ = 1 + 0.1·N·(B/L) and d_q = d_γ = 1 + 0.1·√N·(D/B), with N = (1 + sin φ)/(1 − sin φ). Brinch Hansen (1970): s_q = 1 + (B/L) sin φ, s_γ = 1 − 0.4 B/L, not less than 0.6; d_q = 1 + 2 tan φ (1 − sin φ)²·(D/B) for D/B ≤ 1, with arctan(D/B) in radians in place of D/B for D/B > 1; d_γ = 1.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_ult_meyerhof` | 1800.74 | kPa | ±2 % |
| `q_ult_hansen` | 1561.29 | kPa | ±2 % |

---
### T4P-SB-01-0d27bb98e78a

- Template: `T4P-SB-01`; family: `v04_public.shallow_bearing.two_factor_sets`
- Source: dual_implementation

**Problem**

Required: two values in kPa, the gross limit unit bearing capacity by the first set (q_ult_meyerhof) and by the second (q_ult_hansen). Two answers are wanted: apply the Meyerhof (1963) shape and depth factors for one and apply the Brinch Hansen (1970) shape and depth factors for the other, each with Brinch Hansen N_γ.

The footing sits in medium dense clean sand weighing 19.8 kN/m³, φ′ = 35°, c′ = 0. Groundwater stays far below the failure zone throughout the year. Each side of the square footing is 2.4 m; it bears 1.2 m below the surface. Service load from the column: 880 kN. Neglect inclination factors.

Meyerhof (1963): s_q = s_γ = 1 + 0.1·N·(B/L) and d_q = d_γ = 1 + 0.1·√N·(D/B), with N = (1 + sin φ)/(1 − sin φ). Brinch Hansen (1970): s_q = 1 + (B/L) sin φ, s_γ = 1 − 0.4 B/L, not less than 0.6; d_q = 1 + 2 tan φ (1 − sin φ)²·(D/B) for D/B ≤ 1, with arctan(D/B) in radians in place of D/B for D/B > 1; d_γ = 1.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_ult_meyerhof` | 2396.43 | kPa | ±2 % |
| `q_ult_hansen` | 1886.96 | kPa | ±2 % |

---
### T4P-SB-01-29b7a4976fb9

- Template: `T4P-SB-01`; family: `v04_public.shallow_bearing.two_factor_sets`
- Source: dual_implementation

**Problem**

Each side of the square footing is 2.6 m; it bears 1.6 m below the surface. Cohesionless dense sand with friction angle 39° and unit weight 18.5 kN/m³ surrounds the base. The sand is dry; groundwater lies far below the zone the footing stresses. Column load planned for this base: 520 kN.

Two answers are wanted: apply the Meyerhof (1963) shape and depth factors for one and apply the Brinch Hansen (1970) shape and depth factors for the other, each with Brinch Hansen N_γ. Report the gross limit unit bearing capacity by each set, in kPa, as q_ult_meyerhof and q_ult_hansen. Neglect inclination factors.

Meyerhof (1963): s_q = s_γ = 1 + 0.1·N·(B/L) and d_q = d_γ = 1 + 0.1·√N·(D/B), with N = (1 + sin φ)/(1 − sin φ). Brinch Hansen (1970): s_q = 1 + (B/L) sin φ, s_γ = 1 − 0.4 B/L, not less than 0.6; d_q = 1 + 2 tan φ (1 − sin φ)²·(D/B) for D/B ≤ 1, with arctan(D/B) in radians in place of D/B for D/B > 1; d_γ = 1.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_ult_meyerhof` | 5301.35 | kPa | ±2 % |
| `q_ult_hansen` | 4031.56 | kPa | ±2 % |

---
### T4P-SB-01-b4d8fdedd194

- Template: `T4P-SB-01`; family: `v04_public.shallow_bearing.two_factor_sets`
- Source: dual_implementation

**Problem**

Required: q_ult_meyerhof and q_ult_hansen, the gross limit unit bearing capacity in kPa by each set. Use Brinch Hansen N_γ with each set: apply the Meyerhof (1963) shape and depth factors (q_ult_meyerhof), then apply the Brinch Hansen (1970) shape and depth factors (q_ult_hansen).

Soil: medium dense sand throughout, γ = 20.1 kN/m³, effective friction angle 36°, cohesionless. The sand is dry; groundwater lies far below the zone the footing stresses. Each side of the square footing is 2.6 m; it bears 0.8 m below the surface. Column load planned for this base: 850 kN. Neglect inclination factors.

Meyerhof (1963): s_q = s_γ = 1 + 0.1·N·(B/L) and d_q = d_γ = 1 + 0.1·√N·(D/B), with N = (1 + sin φ)/(1 − sin φ). Brinch Hansen (1970): s_q = 1 + (B/L) sin φ, s_γ = 1 − 0.4 B/L, not less than 0.6; d_q = 1 + 2 tan φ (1 − sin φ)²·(D/B) for D/B ≤ 1, with arctan(D/B) in radians in place of D/B for D/B > 1; d_γ = 1.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_ult_meyerhof` | 2428.94 | kPa | ±2 % |
| `q_ult_hansen` | 1665.07 | kPa | ±2 % |

---
### T4P-SB-01-c3ee8d0ebba0

- Template: `T4P-SB-01`; family: `v04_public.shallow_bearing.two_factor_sets`
- Source: dual_implementation

**Problem**

A square spread footing, 3 m by 3 m, has its base 0.8 m below grade. Laboratory shear tests on the dense sand give φ′ = 39° with zero cohesion; its unit weight is 19.6 kN/m³. The water table is deep enough to leave the whole failure zone dry. The column delivers 680 kN to the footing.

Two answers are wanted: apply the Meyerhof (1963) shape and depth factors for one and apply the Brinch Hansen (1970) shape and depth factors for the other, each with Brinch Hansen N_γ. Report two values in kPa, the gross limit unit bearing capacity by the first set (q_ult_meyerhof) and by the second (q_ult_hansen). Neglect inclination factors.

Meyerhof (1963): s_q = s_γ = 1 + 0.1·N·(B/L) and d_q = d_γ = 1 + 0.1·√N·(D/B), with N = (1 + sin φ)/(1 − sin φ). Brinch Hansen (1970): s_q = 1 + (B/L) sin φ, s_γ = 1 − 0.4 B/L, not less than 0.6; d_q = 1 + 2 tan φ (1 − sin φ)²·(D/B) for D/B ≤ 1, with arctan(D/B) in radians in place of D/B for D/B > 1; d_γ = 1.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_ult_meyerhof` | 4316.93 | kPa | ±2 % |
| `q_ult_hansen` | 2691.99 | kPa | ±2 % |

---
### T4P-SB-01-d26b22df74ef

- Template: `T4P-SB-01`; family: `v04_public.shallow_bearing.two_factor_sets`
- Source: dual_implementation

**Problem**

Embedment is 1.3 m for a square footing whose sides are 1.6 m long. Above and below the base the ground is medium dense sand of unit weight 20.1 kN/m³ and friction angle 34°, cohesionless. Groundwater stays far below the failure zone throughout the year. Service load from the column: 500 kN.

Work it twice: apply the Meyerhof (1963) shape and depth factors for q_ult_meyerhof, then apply the Brinch Hansen (1970) shape and depth factors for q_ult_hansen; take Brinch Hansen N_γ in both. Report the footing's gross limit unit bearing capacity under each set, q_ult_meyerhof and q_ult_hansen (kPa). Neglect inclination factors.

Meyerhof (1963): s_q = s_γ = 1 + 0.1·N·(B/L) and d_q = d_γ = 1 + 0.1·√N·(D/B), with N = (1 + sin φ)/(1 − sin φ). Brinch Hansen (1970): s_q = 1 + (B/L) sin φ, s_γ = 1 − 0.4 B/L, not less than 0.6; d_q = 1 + 2 tan φ (1 − sin φ)²·(D/B) for D/B ≤ 1, with arctan(D/B) in radians in place of D/B for D/B > 1; d_γ = 1.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_ult_meyerhof` | 1922.55 | kPa | ±2 % |
| `q_ult_hansen` | 1732.5 | kPa | ±2 % |

---
### T4P-SB-01-d82a2fb9a964

- Template: `T4P-SB-01`; family: `v04_public.shallow_bearing.two_factor_sets`
- Source: dual_implementation

**Problem**

The column is carried by a square pad, 2.9 m per side, founded at a depth of 1.4 m. The footing sits in medium dense clean sand weighing 20.4 kN/m³, φ′ = 35°, c′ = 0. Groundwater stays far below the failure zone throughout the year. Column load planned for this base: 700 kN.

Use Brinch Hansen N_γ with each set: apply the Meyerhof (1963) shape and depth factors (q_ult_meyerhof), then apply the Brinch Hansen (1970) shape and depth factors (q_ult_hansen). Report the footing's gross limit unit bearing capacity under each set, q_ult_meyerhof and q_ult_hansen (kPa). Neglect inclination factors.

Meyerhof (1963): s_q = s_γ = 1 + 0.1·N·(B/L) and d_q = d_γ = 1 + 0.1·√N·(D/B), with N = (1 + sin φ)/(1 − sin φ). Brinch Hansen (1970): s_q = 1 + (B/L) sin φ, s_γ = 1 − 0.4 B/L, not less than 0.6; d_q = 1 + 2 tan φ (1 − sin φ)²·(D/B) for D/B ≤ 1, with arctan(D/B) in radians in place of D/B for D/B > 1; d_γ = 1.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_ult_meyerhof` | 2923.61 | kPa | ±2 % |
| `q_ult_hansen` | 2282.35 | kPa | ±2 % |

---
### T4P-SB-01-dc6c0f3b9ba6

- Template: `T4P-SB-01`; family: `v04_public.shallow_bearing.two_factor_sets`
- Source: dual_implementation

**Problem**

Required: q_ult_meyerhof and q_ult_hansen, the gross limit unit bearing capacity in kPa by each set. Use Brinch Hansen N_γ with each set: apply the Meyerhof (1963) shape and depth factors (q_ult_meyerhof), then apply the Brinch Hansen (1970) shape and depth factors (q_ult_hansen).

Above and below the base the ground is dense sand of unit weight 21.1 kN/m³ and friction angle 39°, cohesionless. Treat the sand as dry: the water table sits well beneath the bearing mechanism. The column is carried by a square pad, 1.6 m per side, founded at a depth of 1.6 m. The footing will carry the column's 730 kN. Neglect inclination factors.

Meyerhof (1963): s_q = s_γ = 1 + 0.1·N·(B/L) and d_q = d_γ = 1 + 0.1·√N·(D/B), with N = (1 + sin φ)/(1 − sin φ). Brinch Hansen (1970): s_q = 1 + (B/L) sin φ, s_γ = 1 − 0.4 B/L, not less than 0.6; d_q = 1 + 2 tan φ (1 − sin φ)²·(D/B) for D/B ≤ 1, with arctan(D/B) in radians in place of D/B for D/B > 1; d_γ = 1.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_ult_meyerhof` | 5251.86 | kPa | ±2 % |
| `q_ult_hansen` | 4439.05 | kPa | ±2 % |

---
### T4P-SB-01-eb73cca7df35

- Template: `T4P-SB-01`; family: `v04_public.shallow_bearing.two_factor_sets`
- Source: dual_implementation

**Problem**

Each side of the square footing is 2.8 m; it bears 1.1 m below the surface. Site investigation logs medium dense clean sand: γ = 17.7 kN/m³, φ′ = 31°, no cohesion. The sand is dry; groundwater lies far below the zone the footing stresses. The structural engineer quotes a column load of 450 kN.

Use Brinch Hansen N_γ with each set: apply the Meyerhof (1963) shape and depth factors (q_ult_meyerhof), then apply the Brinch Hansen (1970) shape and depth factors (q_ult_hansen). Report q_ult_meyerhof and q_ult_hansen, the gross limit unit bearing capacity in kPa by each set. Neglect inclination factors.

Meyerhof (1963): s_q = s_γ = 1 + 0.1·N·(B/L) and d_q = d_γ = 1 + 0.1·√N·(D/B), with N = (1 + sin φ)/(1 − sin φ). Brinch Hansen (1970): s_q = 1 + (B/L) sin φ, s_γ = 1 − 0.4 B/L, not less than 0.6; d_q = 1 + 2 tan φ (1 − sin φ)²·(D/B) for D/B ≤ 1, with arctan(D/B) in radians in place of D/B for D/B > 1; d_γ = 1.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_ult_meyerhof` | 1179.13 | kPa | ±2 % |
| `q_ult_hansen` | 939.194 | kPa | ±2 % |

---
### T4P-SB-02-0557c6297615

- Template: `T4P-SB-02`; family: `v04_public.shallow_bearing.peak_angle_water`
- Source: dual_implementation

**Problem**

Seasonal readings keep the water table 2.3 m under the finished grade. Soil: medium dense quartz sand with c′ = 0; its unit weight is 19.7 kN/m³ above the water and 20.3 kN/m³ in it.

A rectangular footing 2.7 m wide and 5.4 m long is cast with its base at 1.1 m. Relative density, from the CPT records, is 62 %; its φ_c is 31.5°.

Neglect inclination factors. Below the base γ_eff is, by case: for z_w > D + B, the moist γ; γ_b = γ_sat − 9.81 kN/m³ if z_w < D; for D ≤ z_w ≤ D + B, the straight-line γ_b + (γ − γ_b)(z_w − D)/B; the surcharge uses the moist γ. Work out σ′_mp, twenty times p_A times (B γ_eff/p_A)^0.7 times (1 − 0.32 B/L), with p_A set at 100 kPa. A_ψ = 8/3 + L/(3B). The peak angle exceeds φ_c by A_ψ I_R. I_R = I_D[Q − ln(100 σ′_mp/p_A)] − R_Q with Q = 10 and R_Q = 1. Shape and depth: apply the Lyamin et al. (2007) shape and depth factors, s_q of 1 plus (0.098φ′_p − 1.64)(B/L)^(1 − 0.16 D/B)(D/B)^(0.7 − 0.01φ′_p); s_γ − 1 = (0.0336φ′_p − 1) B/L; d_q = 1 + (B/D)^0.27 (0.0036φ′_p + 0.393) with d_γ = 1, (φ′_p in °), and N_γ = tan(1.33 φ′_p) (N_q − 0.6). Determine first gamma_eff in kN/m³, then q_ult, the gross limit unit bearing capacity in kPa, and the load Q_ult = q_ult B L in kN.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `gamma_eff` | 14.5833 | kN/m3 | ±2 % |
| `q_ult` | 2684.26 | kPa | ±2 % |
| `Q_ult` | 39136.5 | kN | ±2 % |

---
### T4P-SB-02-0c19f821177a

- Template: `T4P-SB-02`; family: `v04_public.shallow_bearing.peak_angle_water`
- Source: dual_implementation

**Problem**

Groundwater stands at depth 2.2 m below grade. The founding stratum, medium dense sand, has c′ = 0; moist unit weight 17.9 kN/m³, saturated 19.7 kN/m³.

The planned footing measures 2 m x 4 m and has its underside 1 m down. The fill was compacted to 42 % relative density and its critical-state friction angle φ_c = 27°.

Neglect inclination factors. Start from a mean effective stress of 20 p_A [γ_eff B/p_A]^0.7 [1 − 0.32 B/L] for σ′_mp, p_A being 100 kPa. A_ψ = 8/3 + L/(3B). φ′_p − φ_c = A_ψ I_R. I_R = I_D (10 − ln(100σ′_mp/p_A)) − 1. Weight the γ term with γ_eff: for z_w < D, γ_b = γ_sat − 9.81 kN/m³; the moist γ (water deeper than the mechanism, z_w > D + B); γ_b + [(z_w − D)/B](γ − γ_b) when D ≤ z_w ≤ D + B; the surcharge is the moist γ times D. Next apply the Lyamin et al. (2007) shape and depth factors; s_γ = (0.0336 φ′_p − 1)(B/L) + 1; s_q = 1 + (0.098 φ′_p − 1.64) × (D/B)^(0.7 − 0.01 φ′_p) × (B/L)^(1 − 0.16D/B); d_γ = 1 on the γ term and d_q = (0.0036 φ′_p + 0.393)/(D/B)^0.27 + 1, with φ′_p in degrees and N_γ, the product of (N_q − 0.6) and tan(1.33φ′_p). Determine gamma_eff (kN/m³), q_ult (the gross limit unit bearing capacity, kPa) and the load Q_ult = q_ult B L in kN.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `gamma_eff` | 14.696 | kN/m3 | ±2 % |
| `q_ult` | 811.865 | kPa | ±2 % |
| `Q_ult` | 6494.92 | kN | ±2 % |

---
### T4P-SB-02-1c52144a4d0f

- Template: `T4P-SB-02`; family: `v04_public.shallow_bearing.peak_angle_water`
- Source: dual_implementation

**Problem**

With B = 1.7 m and L = 2.55 m, the footing is embedded 1.1 m. The ground is medium dense clean sand (c′ = 0); moist unit weight 19.9 kN/m³, saturated 20.5 kN/m³. Cone soundings give I_D = 40 % and its critical-state friction angle φ_c = 32.5°. The water table is steady at 3.6 m depth.

Find first σ′_mp = 20 p_A (1 − 0.32 B/L)(γ_eff B / p_A)^0.7, with p_A set at 100 kPa. A_ψ is one third of (L/B + 8). I_R = I_D[Q − ln(100 σ′_mp/p_A)] − R_Q with Q = 10 and R_Q = 1. φ′_p = φ_c + A_ψ I_R. The soil below the base enters as γ_eff: γ_b = γ_sat − 9.81 kN/m³ if z_w < D; for z_w > D + B, the moist γ; γ_b + (z_w − D)(γ − γ_b)/B if D ≤ z_w ≤ D + B; q0 = γD with the moist γ. With φ′_p known, apply the Lyamin et al. (2007) shape and depth factors: d_q = 1 + (B/D)^0.27 (0.0036φ′_p + 0.393) with d_γ = 1; s_q = 1 + (0.098φ′_p − 1.64)(D/B)^(0.7 − 0.01φ′_p)(B/L)^(1 − 0.16 D/B); s_γ − 1 = (0.0336φ′_p − 1) B/L, φ′_p entering in degrees, and the self-weight factor N_γ = (−0.6 + N_q) tan(1.33 φ′_p). Neglect inclination factors.

What are gamma_eff (kN/m³), the gross limit unit bearing capacity q_ult in kPa with the limit load Q_ult = B L q_ult (kN)?

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `gamma_eff` | 19.9 | kN/m3 | ±2 % |
| `q_ult` | 2432.11 | kPa | ±2 % |
| `Q_ult` | 10543.2 | kN | ±2 % |

---
### T4P-SB-02-20cc4e5a1c06

- Template: `T4P-SB-02`; family: `v04_public.shallow_bearing.peak_angle_water`
- Source: dual_implementation

**Problem**

Relative density, from the CPT records, is 66 %; its φ_c is 32°. Rectangular pad, width 1.4 m and length 2.1 m, bears at 1.4 m beneath the surface.
Soil: dense quartz sand with c′ = 0; its unit weight is 18.6 kN/m³ above the water and 20.9 kN/m³ in it. Piezometers put the water table 3.5 m down.

Neglect inclination factors. Begin with σ′_mp, 20 p_A times (1 − 0.32 B/L) times (γ_eff B/p_A) to the power 0.7 (p_A = 100 kPa). φ′_p − φ_c = A_ψ I_R. The dilatancy index I_R = −1 + I_D [10 − ln(100 σ′_mp / p_A)]. A_ψ = (L/B + 8)/3. For the soil under the footing γ_eff is: for D ≤ z_w ≤ D + B, the straight-line γ_b + (γ − γ_b)(z_w − D)/B; γ_sat − 9.81 kN/m³ (water above the base, z_w < D); the moist γ (water deeper than the mechanism, z_w > D + B); the surcharge is the moist γ times D. Shape and depth: apply the Lyamin et al. (2007) shape and depth factors, d_γ = 1 on the γ term and d_q = (0.0036 φ′_p + 0.393)/(D/B)^0.27 + 1; s_γ − 1 = (0.0336φ′_p − 1) B/L; s_q = 1 + (0.098φ′_p − 1.64)(D/B)^(0.7 − 0.01φ′_p)(B/L)^(1 − 0.16 D/B), (φ′_p in °), and N_γ = (N_q − 0.6) tan(1.33φ′_p). Give the unit weight gamma_eff in kN/m³, q_ult as the gross limit unit bearing capacity (kPa) and Q_ult (kN).

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `gamma_eff` | 18.6 | kN/m3 | ±2 % |
| `q_ult` | 4337.87 | kPa | ±2 % |
| `Q_ult` | 12753.3 | kN | ±2 % |

---
### T4P-SB-02-2599813278b5

- Template: `T4P-SB-02`; family: `v04_public.shallow_bearing.peak_angle_water`
- Source: dual_implementation

**Problem**

Required: gamma_eff (kN/m³), then q_ult, the gross limit unit bearing capacity in kPa, and its total over the base, Q_ult, in kN. Use σ′_mp = 20 p_A (γ_eff B/p_A)^0.7 (1 − 0.32 B/L), p_A being 100 kPa. A_ψ = (8 + L/B)/3. The dilatancy index I_R = −1 + I_D [10 − ln(100 σ′_mp / p_A)]. φ′_p − φ_c = A_ψ I_R. The soil below the base enters as γ_eff: the buoyant γ_sat − 9.81 kN/m³ when z_w < D; γ_b + [(z_w − D)/B](γ − γ_b) when D ≤ z_w ≤ D + B; the moist γ if z_w > D + B; q0 = γD with the moist γ. Apply the Lyamin et al. (2007) shape and depth factors at φ′_p: s_q = (B/L)^(1 − 0.16 D/B) (D/B)^(0.7 − 0.01φ′_p) (0.098φ′_p − 1.64) + 1; s_γ = 1 + (0.0336φ′_p − 1) B/L; d_γ = 1 and d_q − 1 = (0.0036φ′_p + 0.393) × (D/B)^−0.27, φ′_p entering in degrees, and N_γ = tan(1.33 φ′_p) (N_q − 0.6).

Below the site lies dense clean sand: its unit weight is 19.3 kN/m³ above the water and 21.8 kN/m³ in it. The groundwater level is 2.5 m below the ground surface. The base, 1.8 m by 3.6 m in plan, is founded 1.2 m below level ground. The sand was placed at 73 % relative density; its φ_c is 31.5°. Neglect inclination factors.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `gamma_eff` | 17.2694 | kN/m3 | ±2 % |
| `q_ult` | 3550.83 | kPa | ±2 % |
| `Q_ult` | 23009.4 | kN | ±2 % |

---
### T4P-SB-02-2aaf27744f5a

- Template: `T4P-SB-02`; family: `v04_public.shallow_bearing.peak_angle_water`
- Source: dual_implementation

**Problem**

Rectangular pad, width 1.9 m and length 4.75 m, is founded 1.1 m below level ground. Soil: medium dense quartz sand with c′ = 0; saturated it weighs 19.5 kN/m³, moist 17.5 kN/m³. Groundwater stands steady at 3.4 m depth. The sand was placed at 50 % relative density; ring-shear tests give φ_c = 29°.

Start from σ′_mp, 20 p_A times (1 − 0.32 B/L) times (γ_eff B/p_A) to the power 0.7, with p_A set at 100 kPa. I_R = I_D [10 − ln(100 σ′_mp/p_A)] − 1. The peak angle exceeds φ_c by A_ψ I_R. A_ψ = (L/B + 8)/3. The γ in the weight term, γ_eff, is: the buoyant γ_sat − 9.81 kN/m³ when z_w < D; the moist γ if z_w > D + B; the interpolation γ_b + (z_w − D)(γ − γ_b)/B (D ≤ z_w ≤ D + B); q0 = γD with the moist γ. Then apply the Lyamin et al. (2007) shape and depth factors: d_q = 1 + (0.393 + 0.0036 φ′_p)(B/D)^0.27, d_γ = 1; s_q = (B/L)^(1 − 0.16 D/B) (D/B)^(0.7 − 0.01φ′_p) (0.098φ′_p − 1.64) + 1; s_γ = 1 − (1 − 0.0336φ′_p) B/L, every angle in degrees; then N_γ from the fit (N_q − 0.6) × tan(1.33φ′_p). Report the unit weight gamma_eff in kN/m³, the base's gross limit unit bearing capacity q_ult in kPa and the limit load Q_ult in kN. Neglect inclination factors.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `gamma_eff` | 17.5 | kN/m3 | ±2 % |
| `q_ult` | 1290.71 | kPa | ±2 % |
| `Q_ult` | 11648.6 | kN | ±2 % |

---
### T4P-SB-02-7a48661a1876

- Template: `T4P-SB-02`; family: `v04_public.shallow_bearing.peak_angle_water`
- Source: dual_implementation

**Problem**

The phreatic surface lies steady at 1.8 m depth. Soil: dense quartz sand with c′ = 0; moist unit weight 19.9 kN/m³, saturated 21.8 kN/m³.

With B = 1.9 m and L = 4.75 m, the footing is founded 1.1 m below level ground. CPT correlations put I_D at 71 %; ring-shear tests give φ_c = 31.5°.

Neglect inclination factors. The weight term uses γ_eff, case by case: the moist γ if z_w > D + B; γ_b + [(z_w − D)/B](γ − γ_b) when D ≤ z_w ≤ D + B; for z_w < D, γ_b = γ_sat − 9.81 kN/m³; the surcharge is the moist γ times D. Find first a mean effective stress of 20 p_A [γ_eff B/p_A]^0.7 [1 − 0.32 B/L] for σ′_mp, with p_A set at 100 kPa. The peak angle φ′_p is φ_c plus A_ψ I_R. I_R = I_D[Q − ln(100 σ′_mp/p_A)] − R_Q with Q = 10 and R_Q = 1. A_ψ = 8/3 + L/(3B). With φ′_p known, apply the Lyamin et al. (2007) shape and depth factors: d_γ = 1 on the γ term and d_q = (0.0036 φ′_p + 0.393)/(D/B)^0.27 + 1; s_γ = (0.0336 φ′_p − 1)(B/L) + 1; s_q = 1 + (0.098 φ′_p − 1.64) × (D/B)^(0.7 − 0.01 φ′_p) × (B/L)^(1 − 0.16D/B), with φ′_p in degrees and N_γ = (N_q − 0.6) tan(1.33φ′_p). Determine the unit weight gamma_eff in kN/m³, q_ult as the gross limit unit bearing capacity (kPa) and its total over the base, Q_ult, in kN.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `gamma_eff` | 14.9042 | kN/m3 | ±2 % |
| `q_ult` | 3102.16 | kPa | ±2 % |
| `Q_ult` | 27997 | kN | ±2 % |

---
### T4P-SB-02-821ed7966108

- Template: `T4P-SB-02`; family: `v04_public.shallow_bearing.peak_angle_water`
- Source: dual_implementation

**Problem**

The base, 1.6 m by 3.2 m in plan, rests 1.1 m below grade. Borings found uniform dense sand without fines; γ = 19.4 kN/m³ moist and γ_sat = 21.3 kN/m³ below the water table. Take I_D = 70 %; ring-shear tests give φ_c = 32.5°. Groundwater stands 1.5 m below ground level.

Start from σ′_mp = 20 p_A (γ_eff B/p_A)^0.7 (1 − 0.32 B/L); the reference stress p_A is 100 kPa. The peak angle φ′_p is φ_c plus A_ψ I_R. A_ψ = 8/3 + L/(3B). The dilatancy index I_R = −1 + I_D [10 − ln(100 σ′_mp / p_A)]. Under the base, take γ_eff as follows: for z_w < D, γ_b = γ_sat − 9.81 kN/m³; γ_b + (z_w − D)(γ − γ_b)/B if D ≤ z_w ≤ D + B; the moist γ (water deeper than the mechanism, z_w > D + B); the surcharge uses the moist γ. Next apply the Lyamin et al. (2007) shape and depth factors; d_γ = 1 and d_q − 1 = (0.0036φ′_p + 0.393) × (D/B)^−0.27; s_q = 1 + (0.098 φ′_p − 1.64) × (D/B)^(0.7 − 0.01 φ′_p) × (B/L)^(1 − 0.16D/B); s_γ − 1 = (0.0336φ′_p − 1) B/L, φ′_p in degrees; and N_γ = (N_q − 0.6) tan(1.33φ′_p). Neglect inclination factors.

What are the unit weight gamma_eff in kN/m³, then q_ult, the gross limit unit bearing capacity in kPa, and Q_ult (kN)?

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `gamma_eff` | 13.4675 | kN/m3 | ±2 % |
| `q_ult` | 3818.77 | kPa | ±2 % |
| `Q_ult` | 19552.1 | kN | ±2 % |

---
### T4P-SB-02-b2e2e84e977c

- Template: `T4P-SB-02`; family: `v04_public.shallow_bearing.peak_angle_water`
- Source: dual_implementation

**Problem**

A rectangular footing 2.2 m wide and 3.3 m long has its underside 1.1 m down. Clean medium dense silica sand, cohesionless: γ = 17.9 kN/m³ moist and γ_sat = 19.6 kN/m³ below the water table. CPT correlations put I_D at 53 % and its critical-state friction angle φ_c = 29°. Seasonal readings keep the water table 2.2 m below ground level.

Below the base γ_eff is, by case: for D ≤ z_w ≤ D + B, the straight-line γ_b + (γ − γ_b)(z_w − D)/B; the moist γ if z_w > D + B; γ_b = γ_sat − 9.81 kN/m³ if z_w < D; q0 = γD with the moist γ. Begin with σ′_mp, 20 p_A times (1 − 0.32 B/L) times (γ_eff B/p_A) to the power 0.7, with p_A set at 100 kPa. I_R = I_D (10 − ln(100σ′_mp/p_A)) − 1. Bolton's φ′_p = φ_c + A_ψ × I_R. A_ψ = (8 + L/B)/3. Apply the Lyamin et al. (2007) shape and depth factors at φ′_p: s_q of 1 plus (0.098φ′_p − 1.64)(B/L)^(1 − 0.16 D/B)(D/B)^(0.7 − 0.01φ′_p); d_γ = 1 and d_q − 1 = (0.0036φ′_p + 0.393) × (D/B)^−0.27; s_γ, one plus B/L times (0.0336φ′_p − 1), with φ′_p in degrees and N_γ from the fit (N_q − 0.6) × tan(1.33φ′_p). Neglect inclination factors.

What are the γ-term weight gamma_eff (kN/m³), q_ult as the gross limit unit bearing capacity (kPa) and its total over the base, Q_ult, in kN?

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `gamma_eff` | 13.845 | kN/m3 | ±2 % |
| `q_ult` | 1563.1 | kPa | ±2 % |
| `Q_ult` | 11348.1 | kN | ±2 % |

---
### T4P-SB-03-079a5860ce58

- Template: `T4P-SB-03`; family: `v04_public.shallow_bearing.undrained_two_sets`
- Source: dual_implementation

**Problem**

Each side of the square footing is 2.25 m; it bears 2.05 m below the surface. The ground is a saturated medium stiff clay (undrained strength 42 kPa, unit weight 17.6 kN/m³). Loading is rapid compared with drainage of the clay; assess the footing in total stress. For later long-term checks the laboratory also reports an effective angle of 29°.

Take the clay undrained (φ = 0; take N_c = 5.14), total-stress surcharge γD. First apply the Meyerhof (1963) shape and depth factors, shape 1 + 0.2 B/L times depth 1 + 0.2 D/B. Then apply the Salgado et al. (2004) shape and depth factors (s_c = 1 + 0.125 B/L + 0.219 √(D/B), d_c = 1 + 0.27 √(D/B)). Report the two estimates q_ult_classic, q_ult_modern of the gross limit unit bearing capacity in kPa and Q_ult, q_ult_modern times the plan area, in kN. Neglect inclination factors.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_ult_classic` | 342.342 | kPa | ±2 % |
| `q_ult_modern` | 398.294 | kPa | ±2 % |
| `Q_ult` | 2016.36 | kN | ±2 % |

---
### T4P-SB-03-3082ea79f932

- Template: `T4P-SB-03`; family: `v04_public.shallow_bearing.undrained_two_sets`
- Source: dual_implementation

**Problem**

A uniform soft clay extends well below the base (undrained strength 23 kPa, unit weight 16.2 kN/m³). Loading is rapid compared with drainage of the clay; the check is at the end of construction, in total stress.

A square spread footing, 1.75 m by 1.75 m, has its base 1.6 m below grade. Slow shear-box tests found φ′ 33° (c′ ≈ 0). Treat the clay as undrained, so φ = 0 and N_c = 5.14, total-stress surcharge γD. For the second value apply the Salgado et al. (2004) shape and depth factors (s_c = 1.125 + 0.219 √(D/B) for B = L, d_c = 1 + 0.27 √(D/B)). q_ult_classic: apply the Meyerhof (1963) shape and depth factors (s_c = 1 + 0.2 B/L, d_c = 1 + 0.2 D/B).

Find q_ult_classic and q_ult_modern, the gross limit unit bearing capacity by each set in kPa, and Q_ult, q_ult_modern times the plan area, in kN. Neglect inclination factors.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_ult_classic` | 193.725 | kPa | ±2 % |
| `q_ult_modern` | 224.4 | kPa | ±2 % |
| `Q_ult` | 687.226 | kN | ±2 % |

---
### T4P-SB-03-4357ac1f5fce

- Template: `T4P-SB-03`; family: `v04_public.shallow_bearing.undrained_two_sets`
- Source: dual_implementation

**Problem**

A pad footing 1.2 m square is cast with its founding level 1.6 m deep. The geotechnical report adds 34° for φ′.
The bearing stratum is a soft clay of unit weight 16.6 kN/m³; vane tests give s_u = 21 kPa. No drainage occurs during loading; the check is short term.

Everything here is undrained (φ = 0, N_c = 5.14) with surcharge γD. For the first value apply the Meyerhof (1963) shape and depth factors (s_c = 1 + 0.2 B/L, d_c = 1 + 0.2 D/B). q_ult_modern: apply the Salgado et al. (2004) shape and depth factors (d_c = 1 + 0.27 √(D/B) and, for a square, s_c = 1 + 0.125 B/L + 0.219 √(D/B)). Wanted: the two estimates q_ult_classic, q_ult_modern of the gross limit unit bearing capacity in kPa and the limit load Q_ult (kN) from q_ult_modern. Neglect inclination factors.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_ult_classic` | 190.629 | kPa | ±2 % |
| `q_ult_modern` | 221.657 | kPa | ±2 % |
| `Q_ult` | 319.186 | kN | ±2 % |

---
### T4P-SB-03-51645e4e71c5

- Template: `T4P-SB-03`; family: `v04_public.shallow_bearing.undrained_two_sets`
- Source: dual_implementation

**Problem**

With its base set 0.95 m down, the square footing measures 2.35 m per side. For later long-term checks the laboratory also reports φ′ 33° (c′ ≈ 0).
The bearing stratum is a medium stiff clay of bulk unit weight 18.8 kN/m³ and undrained strength 43 kPa. The column load arrives within weeks; assess the footing in total stress.

Treat the clay as undrained (φ = 0, N_c = 5.14), total-stress surcharge γD. For the first value apply the Meyerhof (1963) shape and depth factors (s_c = 1.2 for the square and d_c = 1 + D/(5B)). Then apply the Salgado et al. (2004) shape and depth factors, d_c = 1 + 0.27 √(D/B) and, for a square, s_c = 1 + 0.125 B/L + 0.219 √(D/B). Wanted: the gross limit unit bearing capacity by each set (q_ult_classic, q_ult_modern, kPa) and Q_ult = q_ult_modern B² in kN. Neglect inclination factors.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_ult_classic` | 304.528 | kPa | ±2 % |
| `q_ult_modern` | 345.251 | kPa | ±2 % |
| `Q_ult` | 1906.65 | kN | ±2 % |

---
### T4P-SB-03-64da0e8eabd4

- Template: `T4P-SB-03`; family: `v04_public.shallow_bearing.undrained_two_sets`
- Source: dual_implementation

**Problem**

Slow shear-box tests found 34° for φ′. With its base set 0.75 m down, the square footing measures 2.55 m per side.
Beneath the footing lies soft clay weighing 16.6 kN/m³, with s_u 23 kPa. The load goes on quickly; work in total stress at the end of construction.

Neglect inclination factors. Treat the clay as undrained with φ = 0 and N_c = 5.14; q0 = γD in total stress. For the first value apply the Meyerhof (1963) shape and depth factors (s_c = 1 + 0.2(B/L) with d_c = 1 + 0.2(D/B)). For q_ult_modern apply the Salgado et al. (2004) shape and depth factors, s_c = 1 + C_1 B/L + C_2 √(D/B) with C_1 = 0.125, C_2 = 0.219 (square) and d_c = 1 + 0.27 √(D/B). Give the gross limit unit bearing capacity by each set (q_ult_classic, q_ult_modern, kPa) and the limit load Q_ult (kN) from q_ult_modern.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_ult_classic` | 162.659 | kPa | ±2 % |
| `q_ult_modern` | 181.019 | kPa | ±2 % |
| `Q_ult` | 1177.08 | kN | ±2 % |

---
### T4P-SB-03-699f093be536

- Template: `T4P-SB-03`; family: `v04_public.shallow_bearing.undrained_two_sets`
- Source: dual_implementation

**Problem**

The geotechnical report adds 29° for φ′. The column is carried by a square pad, 2.85 m per side, founded at a depth of 2 m.
Under the site the borings logged medium stiff clay (undrained strength 37 kPa, unit weight 18 kN/m³). Construction outpaces consolidation; assess the footing in total stress.

Neglect inclination factors. Treat the clay as undrained, so φ = 0 and N_c = 5.14, total-stress surcharge γD. Then apply the Salgado et al. (2004) shape and depth factors, d_c = 1 + 0.27 √(D/B) and, for a square, s_c = 1 + 0.125 B/L + 0.219 √(D/B). First apply the Meyerhof (1963) shape and depth factors, s_c = 1 + 0.2 B/L, d_c = 1 + 0.2 D/B. Give the gross limit unit bearing capacity by each set (q_ult_classic, q_ult_modern, kPa) with Q_ult (kN) taken from q_ult_modern.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_ult_classic` | 296.246 | kPa | ±2 % |
| `q_ult_modern` | 341.126 | kPa | ±2 % |
| `Q_ult` | 2770.8 | kN | ±2 % |

---
### T4P-SB-03-7f07ee43bc45

- Template: `T4P-SB-03`; family: `v04_public.shallow_bearing.undrained_two_sets`
- Source: dual_implementation

**Problem**

Required: both values of the gross limit unit bearing capacity, q_ult_classic and q_ult_modern (kPa), and the limit load Q_ult (kN) from q_ult_modern. Take the clay undrained (φ = 0, N_c = 5.14), total-stress surcharge γD. For q_ult_classic apply the Meyerhof (1963) shape and depth factors, d_c = 1 + 0.2 D/B and s_c = 1 + 0.2 B/L. For the second value apply the Salgado et al. (2004) shape and depth factors (s_c = 1 + 0.125 B/L + 0.219 √(D/B), d_c = 1 + 0.27 √(D/B)).

Beneath the footing lies soft clay of unit weight 17 kN/m³; vane tests give s_u = 22 kPa. Construction outpaces consolidation; the check is short term. Each side of the square footing is 2.55 m; it bears 0.75 m below the surface. Slow shear-box tests found φ′ 32° (c′ ≈ 0). Neglect inclination factors.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_ult_classic` | 156.428 | kPa | ±2 % |
| `q_ult_modern` | 173.99 | kPa | ±2 % |
| `Q_ult` | 1131.37 | kN | ±2 % |

---
### T4P-SB-03-dc9ecb988451

- Template: `T4P-SB-03`; family: `v04_public.shallow_bearing.undrained_two_sets`
- Source: dual_implementation

**Problem**

The geotechnical report adds φ′ = 33°. Embedment is 0.8 m for a square footing whose sides are 1.6 m long.
The ground is a saturated soft clay whose undrained shear strength is 23 kPa and γ 16.8 kN/m³. Construction outpaces consolidation; the check is short term.

Neglect inclination factors. Treat the clay as undrained, so φ = 0 and N_c = 5.14; q0 = γD in total stress. Then apply the Salgado et al. (2004) shape and depth factors (s_c = 1 + 0.125 B/L + 0.219 √(D/B), d_c = 1 + 0.27 √(D/B)). First apply the Meyerhof (1963) shape and depth factors, s_c = 1 + 0.2(B/L) with d_c = 1 + 0.2(D/B). Give the two estimates q_ult_classic, q_ult_modern of the gross limit unit bearing capacity in kPa with Q_ult (kN) taken from q_ult_modern.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_ult_classic` | 169.49 | kPa | ±2 % |
| `q_ult_modern` | 193.632 | kPa | ±2 % |
| `Q_ult` | 495.697 | kN | ±2 % |

---
### T4P-SB-03-ff0646f1b227

- Template: `T4P-SB-03`; family: `v04_public.shallow_bearing.undrained_two_sets`
- Source: dual_implementation

**Problem**

The base rests on saturated soft clay of unit weight 16.1 kN/m³; vane tests give s_u = 22 kPa. Loading is rapid compared with drainage of the clay; the check is short term.

A square spread footing, 2.85 m by 2.85 m, has its base 1.35 m below grade. Slow shear-box tests found an effective angle of 32°. Take the clay undrained (N_c = 5.14 at φ = 0); q0 = γD in total stress. For q_ult_classic apply the Meyerhof (1963) shape and depth factors, s_c = 1 + 0.2(B/L) with d_c = 1 + 0.2(D/B). For q_ult_modern apply the Salgado et al. (2004) shape and depth factors, s_c = 1.125 + 0.219 √(D/B) for B = L, d_c = 1 + 0.27 √(D/B).

Find the two estimates q_ult_classic, q_ult_modern of the gross limit unit bearing capacity in kPa plus the footing's limit load Q_ult in kN, from the second set. Neglect inclination factors.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_ult_classic` | 170.286 | kPa | ±2 % |
| `q_ult_modern` | 192.801 | kPa | ±2 % |
| `Q_ult` | 1566.03 | kN | ±2 % |

---
### T4P-SB-04-07831c16aa4e

- Template: `T4P-SB-04`; family: `v04_public.shallow_bearing.strip_structural`
- Source: dual_implementation

**Problem**

The continuous footing, 2.6 m wide, is founded 1.1 m below grade. The base rests on saturated soft clay — γ 17.6 kN/m³, s_u 22 kPa. The slab is 0.35 m of concrete weighing 24 kN/m³; it is covered to the surface with the dug-out clay. The phreatic surface lies steady at 2.6 m depth.

Analyse it undrained with φ = 0 and N_c = 5.14, total stress, with surcharge γD; work per metre run of wall. Neglect depth and inclination factors.

What are three values: q_ult (gross limit unit bearing capacity, kPa), the limit base load Q_base (kN/m) and the structural load at failure Q_structural, Q_base less the footing and backfill weight (kN/m)?

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_ult` | 132.44 | kPa | ±2 % |
| `Q_base` | 344.344 | kN/m | ±2 % |
| `Q_structural` | 288.184 | kN/m | ±2 % |

---
### T4P-SB-04-4fe99e1c0836

- Template: `T4P-SB-04`; family: `v04_public.shallow_bearing.strip_structural`
- Source: dual_implementation

**Problem**

Under the wall a strip base 2.3 m across is set 1.7 m deep. The bearing stratum is a medium stiff clay whose undrained shear strength is 37 kPa and γ 17.3 kN/m³. The water table is 4.2 m below ground level. Thickness of the concrete footing: 0.95 m (γ_c = 24 kN/m³); it is covered to the surface with the dug-out clay.

The check is undrained with φ = 0 and N_c = 5.14 with total stresses, surcharge γD; loads are per metre run of wall. Report the gross limit unit bearing capacity q_ult in kPa, the limit base load Q_base (kN/m) and the wall load Q_structural = Q_base − W_footing − W_backfill in kN/m. Neglect depth and inclination factors.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_ult` | 219.59 | kPa | ±2 % |
| `Q_base` | 505.057 | kN/m | ±2 % |
| `Q_structural` | 422.774 | kN/m | ±2 % |

---
### T4P-SB-04-577382bc3ac2

- Template: `T4P-SB-04`; family: `v04_public.shallow_bearing.strip_structural`
- Source: dual_implementation

**Problem**

The wall footing (width 2 m) is cast at a depth of 1 m. The base rests on saturated soft clay (s_u 22 kPa in quick tests; γ 16.9 kN/m³). Piezometers put the water table 3.2 m below the ground surface. Thickness of the concrete footing: 0.4 m (γ_c = 24 kN/m³); the clay is replaced over it up to ground level.

Work the problem undrained (φ = 0; take N_c = 5.14), total stress, the surcharge being γD; work per metre run of wall. Report three values: q_ult (gross limit unit bearing capacity, kPa), the limit base load Q_base (kN/m) and Q_structural (kN/m), the base load minus the footing and the soil above it. Neglect depth and inclination factors.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_ult` | 129.98 | kPa | ±2 % |
| `Q_base` | 259.96 | kN/m | ±2 % |
| `Q_structural` | 220.48 | kN/m | ±2 % |

---
### T4P-SB-04-838c3bc81099

- Template: `T4P-SB-04`; family: `v04_public.shallow_bearing.strip_structural`
- Source: dual_implementation

**Problem**

Analyse it undrained, φ = 0, with N_c = 5.14 with total stresses, the surcharge being γD; all loads per metre run of wall. Neglect depth and inclination factors.

A long strip footing 1.5 m wide is set 1.5 m deep. Monitoring wells place the water 1.9 m beneath the surface, all year. A uniform soft clay extends well below the base with s_u = 21 kPa and γ = 16.3 kN/m³. Thickness of the concrete footing: 0.85 m (γ_c = 24 kN/m³); the clay is replaced over it up to ground level.

Compute q_ult, the gross limit unit bearing capacity (kPa), Q_base in kN/m and the structural load at failure Q_structural, Q_base less the footing and backfill weight (kN/m).

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_ult` | 132.39 | kPa | ±2 % |
| `Q_base` | 198.585 | kN/m | ±2 % |
| `Q_structural` | 152.092 | kN/m | ±2 % |

---
### T4P-SB-04-a853f027bfaf

- Template: `T4P-SB-04`; family: `v04_public.shallow_bearing.strip_structural`
- Source: dual_implementation

**Problem**

The strip footing, B = 2 m, is cast at a depth of 1.7 m. Under the site the borings logged soft clay weighing 16.3 kN/m³, with s_u 23 kPa. The slab is 0.85 m of concrete weighing 24 kN/m³; above it the trench is backfilled with the clay. The phreatic surface lies 3.5 m down.

The check is undrained (φ = 0; take N_c = 5.14) in total stress, with surcharge γD; loads are per metre run of wall. Neglect depth and inclination factors.

What are three values: q_ult (gross limit unit bearing capacity, kPa), the base load Q_base = q_ult B (kN/m) and the wall load Q_structural = Q_base − W_footing − W_backfill in kN/m?

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_ult` | 145.93 | kPa | ±2 % |
| `Q_base` | 291.86 | kN/m | ±2 % |
| `Q_structural` | 223.35 | kN/m | ±2 % |

---
### T4P-SB-04-b99c370220f7

- Template: `T4P-SB-04`; family: `v04_public.shallow_bearing.strip_structural`
- Source: dual_implementation

**Problem**

Thickness of the concrete footing: 0.7 m (γ_c = 24 kN/m³); the excavated clay is put back above it. Under the wall a strip base 1.2 m across is set 1.4 m deep.
A uniform medium stiff clay extends well below the base with s_u = 41 kPa and γ = 18.1 kN/m³. Seasonal readings keep the water table steady at 2.2 m depth.

Neglect depth and inclination factors. Analyse it undrained, φ = 0, with N_c = 5.14 with total stresses, surcharge γD; work per metre run of wall. Give q_ult in kPa (the gross limit unit bearing capacity), Q_base, the load the base takes at failure (kN/m) and Q_structural (kN/m), the base load minus the footing and the soil above it.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_ult` | 236.08 | kPa | ±2 % |
| `Q_base` | 283.296 | kN/m | ±2 % |
| `Q_structural` | 247.932 | kN/m | ±2 % |

---
### T4P-SB-04-cb6c314911db

- Template: `T4P-SB-04`; family: `v04_public.shallow_bearing.strip_structural`
- Source: dual_implementation

**Problem**

The slab is 0.55 m of concrete weighing 24 kN/m³; the clay is replaced over it up to ground level. The continuous footing, 1.5 m wide, is founded 1.2 m below grade.
Soil: soft clay, saturated, (s_u 23 kPa in quick tests; γ 17.7 kN/m³). Monitoring wells place the water steady at 2.2 m depth.

Neglect depth and inclination factors. Work the problem undrained (N_c = 5.14 at φ = 0) in total stress, with surcharge γD; loads are per metre run of wall. Give three values: q_ult (gross limit unit bearing capacity, kPa), Q_base in kN/m and the wall load Q_structural = Q_base − W_footing − W_backfill in kN/m.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_ult` | 139.46 | kPa | ±2 % |
| `Q_base` | 209.19 | kN/m | ±2 % |
| `Q_structural` | 172.132 | kN/m | ±2 % |

---
### T4P-SB-04-e758a38c771e

- Template: `T4P-SB-04`; family: `v04_public.shallow_bearing.strip_structural`
- Source: dual_implementation

**Problem**

Its concrete slab is 0.8 m deep, at 24 kN/m³; the clay is replaced over it up to ground level. The strip footing, B = 2.2 m, is founded 1.7 m below grade.
Beneath the footing lies soft clay with s_u = 23 kPa and γ = 17.3 kN/m³. Groundwater stands at depth 2.7 m below grade.

Neglect depth and inclination factors. The check is undrained with φ = 0 and N_c = 5.14 with total stresses, q0 = γD; loads are per metre run of wall. Give three values: q_ult (gross limit unit bearing capacity, kPa), Q_base, the load the base takes at failure (kN/m) and Q_structural, the wall load at failure once the concrete and backfill are taken off (kN/m).

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_ult` | 147.63 | kPa | ±2 % |
| `Q_base` | 324.786 | kN/m | ±2 % |
| `Q_structural` | 248.292 | kN/m | ±2 % |

---
### T4P-SB-04-edd107bb9856

- Template: `T4P-SB-04`; family: `v04_public.shallow_bearing.strip_structural`
- Source: dual_implementation

**Problem**

Soil: medium stiff clay, saturated, whose undrained shear strength is 38 kPa and γ 18.1 kN/m³. Monitoring wells place the water at depth 2.5 m below grade.

The strip footing, B = 2 m, sits at 0.8 m below the ground surface. The footing is concrete (24 kN/m³) 0.45 m thick; above it the trench is backfilled with the clay. Analyse it undrained with φ = 0 and N_c = 5.14 in total stress, with surcharge γD; all loads per metre run of wall.

Find three values: q_ult (gross limit unit bearing capacity, kPa), the limit base load Q_base (kN/m) and the structural load at failure Q_structural, Q_base less the footing and backfill weight (kN/m). Neglect depth and inclination factors.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_ult` | 209.8 | kPa | ±2 % |
| `Q_base` | 419.6 | kN/m | ±2 % |
| `Q_structural` | 385.33 | kN/m | ±2 % |

---
### T4P-SB-05-0563aea5122c

- Template: `T4P-SB-05`; family: `v04_public.shallow_bearing.width_for_fs`
- Source: dual_implementation

**Problem**

The surcharge uses the moist γ, and the γ term takes γ_b + (z_w − D)(γ − γ_b)/B with γ_b = γ_sat − 9.81 kN/m³ while z_w ≤ D + B, and the moist γ deeper. Size it so that q_ult B² / P = FS exactly, self-weight of the footing neglected. Apply the Brinch Hansen (1970) shape and depth factors at the trial B and N_γ = 1.5 tan φ′ (N_q − 1). Neglect inclination factors.

Column load 680 kN, square footing; it goes 1 m down. The groundwater level is at depth 2 m below grade. Soil: medium dense sand, effective φ′ 32° and no cohesion; γ = 18.1 kN/m³ above the water table and γ_sat = 19.8 kN/m³ below it. The client's criterion is FS 3 on bearing.

Compute the square's side B_required (m) and q_ult (kPa), the gross limit unit bearing capacity at B_required.

Brinch Hansen (1970): s_q = 1 + (B/L) sin φ, s_γ = 1 − 0.4 B/L, not less than 0.6; d_q = 1 + 2 tan φ (1 − sin φ)²·(D/B) for D/B ≤ 1, with arctan(D/B) in radians in place of D/B for D/B > 1; d_γ = 1.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_ult` | 903.943 | kPa | ±2 % |
| `B_required` | 1.50226 | m | ±2 % |

---
### T4P-SB-05-2b3e3a50e33b

- Template: `T4P-SB-05`; family: `v04_public.shallow_bearing.width_for_fs`
- Source: dual_implementation

**Problem**

Required: the side B_required (m) and the gross limit unit bearing capacity q_ult (kPa) of the footing so sized. Surcharge from the moist γ; the weight term uses (γ_sat − 9.81) + (z_w − D)/B × [γ − (γ_sat − 9.81)] up to z_w = D + B and the moist γ beyond. B follows from FS × P = q_ult B², the footing's weight ignored. Factors: apply the Brinch Hansen (1970) shape and depth factors with N_γ = 1.5(N_q − 1) tan φ′.

The footing bears on medium dense sand with c′ = 0 and φ′ = 31°; it weighs 17.7 kN/m³ moist and 19.3 kN/m³ saturated. The phreatic surface lies 1.7 m below ground level. A column carrying 800 kN needs a square footing; it goes 1.4 m down. The bearing check needs a factor of safety of 3. Neglect inclination factors.

Brinch Hansen (1970): s_q = 1 + (B/L) sin φ, s_γ = 1 − 0.4 B/L, not less than 0.6; d_q = 1 + 2 tan φ (1 − sin φ)²·(D/B) for D/B ≤ 1, with arctan(D/B) in radians in place of D/B for D/B > 1; d_γ = 1.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_ult` | 1067.53 | kPa | ±2 % |
| `B_required` | 1.49939 | m | ±2 % |

---
### T4P-SB-05-48084815f7dc

- Template: `T4P-SB-05`; family: `v04_public.shallow_bearing.width_for_fs`
- Source: dual_implementation

**Problem**

A column carrying 820 kN needs a square footing; it is founded 0.8 m below grade. Clean medium dense sand lies throughout (c′ = 0, φ′ 34°); moist γ 19.1 kN/m³, saturated γ_sat 20.2 kN/m³. The water table is at depth 1.4 m below grade. Bearing failure must be 2.5 times the service load away.

Size it so that FS × P = q_ult B², the footing's weight ignored. Surcharge from the moist γ; the γ term takes γ_b + (z_w − D)(γ − γ_b)/B with γ_b = γ_sat − 9.81 kN/m³ while z_w ≤ D + B, and the moist γ deeper. Throughout, apply the Brinch Hansen (1970) shape and depth factors, N_γ equal to 1.5 times (N_q − 1) times tan φ′. Report the required side B_required, in m, and the gross limit unit bearing capacity q_ult (kPa) of the footing so sized. Neglect inclination factors.

Brinch Hansen (1970): s_q = 1 + (B/L) sin φ, s_γ = 1 − 0.4 B/L, not less than 0.6; d_q = 1 + 2 tan φ (1 − sin φ)²·(D/B) for D/B ≤ 1, with arctan(D/B) in radians in place of D/B for D/B > 1; d_γ = 1.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_ult` | 977.944 | kPa | ±2 % |
| `B_required` | 1.44784 | m | ±2 % |

---
### T4P-SB-05-66246c1e991c

- Template: `T4P-SB-05`; family: `v04_public.shallow_bearing.width_for_fs`
- Source: dual_implementation

**Problem**

Required: the required side B_required, in m, and q_ult, the gross limit unit bearing capacity at that width (kPa). Apply the Brinch Hansen (1970) shape and depth factors with N_γ equal to 1.5 times (N_q − 1) times tan φ′. The surcharge uses the moist γ, and a γ-term unit weight interpolated on (z_w − D)/B between the buoyant γ_sat − 9.81 kN/m³ and the moist γ, capped at the moist γ. The width satisfies q_ult / FS = P / B², neglecting the footing's own weight.

The ground is medium dense clean sand (c′ = 0, φ′ 35°); unit weights 19.5 kN/m³ (moist) and 20.6 kN/m³ (saturated). Seasonal readings keep the water table 2.1 m below ground level. A column carrying 610 kN needs a square footing; its founding level is 0.9 m beneath the surface. Bearing failure must be 2.5 times the service load away. Neglect inclination factors.

Brinch Hansen (1970): s_q = 1 + (B/L) sin φ, s_γ = 1 − 0.4 B/L, not less than 0.6; d_q = 1 + 2 tan φ (1 − sin φ)²·(D/B) for D/B ≤ 1, with arctan(D/B) in radians in place of D/B for D/B > 1; d_γ = 1.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_ult` | 1328.81 | kPa | ±2 % |
| `B_required` | 1.07128 | m | ±2 % |

---
### T4P-SB-05-692fd1a5b883

- Template: `T4P-SB-05`; family: `v04_public.shallow_bearing.width_for_fs`
- Source: dual_implementation

**Problem**

q0 = γD with the moist γ; for the γ term use γ_sat − 9.81 kN/m³ if the water table is at the base, the moist γ if it is more than B below the base, and linear interpolation on depth between. Apply the Brinch Hansen (1970) shape and depth factors at the trial B and the self-weight factor 1.5 (N_q − 1) tan φ′. B follows from P / B² = q_ult / FS, with the footing's weight left out. Neglect inclination factors.

A column carrying 850 kN needs a square footing; the base sits at 0.9 m. Seasonal readings keep the water table 1.3 m below ground level. Clean medium dense sand lies throughout (c′ = 0, φ′ 34°); moist γ 19.3 kN/m³, saturated γ_sat 20 kN/m³. The bearing check needs a factor of safety of 2.5.

Compute the side B_required (m) and q_ult (kPa), the gross limit unit bearing capacity at B_required.

Brinch Hansen (1970): s_q = 1 + (B/L) sin φ, s_γ = 1 − 0.4 B/L, not less than 0.6; d_q = 1 + 2 tan φ (1 − sin φ)²·(D/B) for D/B ≤ 1, with arctan(D/B) in radians in place of D/B for D/B > 1; d_γ = 1.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_ult` | 1086.3 | kPa | ±2 % |
| `B_required` | 1.39864 | m | ±2 % |

---
### T4P-SB-05-7fac48948438

- Template: `T4P-SB-05`; family: `v04_public.shallow_bearing.width_for_fs`
- Source: dual_implementation

**Problem**

The square footing must carry the column's 780 kN; its base will be 1.1 m deep. The site is underlain by medium dense sand without cohesion with φ′ = 32°; moist γ 18.1 kN/m³, saturated γ_sat 19.6 kN/m³. Bearing failure must be 2.5 times the service load away. Seasonal readings keep the water table 2.3 m down.

B follows from P / B² = q_ult / FS, with the footing's weight left out. Throughout, apply the Brinch Hansen (1970) shape and depth factors and N_γ equal to 1.5 times (N_q − 1) times tan φ′. Unit weights: moist γ above the base; the weight term uses (γ_sat − 9.81) + (z_w − D)/B × [γ − (γ_sat − 9.81)] up to z_w = D + B and the moist γ beyond. Neglect inclination factors.

What are the square's side B_required (m) and q_ult (kPa), the gross limit unit bearing capacity at B_required?

Brinch Hansen (1970): s_q = 1 + (B/L) sin φ, s_γ = 1 − 0.4 B/L, not less than 0.6; d_q = 1 + 2 tan φ (1 − sin φ)²·(D/B) for D/B ≤ 1, with arctan(D/B) in radians in place of D/B for D/B > 1; d_γ = 1.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_ult` | 1007.24 | kPa | ±2 % |
| `B_required` | 1.39139 | m | ±2 % |

---
### T4P-SB-05-9e03a790b9ba

- Template: `T4P-SB-05`; family: `v04_public.shallow_bearing.width_for_fs`
- Source: dual_implementation

**Problem**

Water was met 2.7 m below ground level. The ground is dense clean sand, effective φ′ 38° and no cohesion; γ_sat = 20.7 kN/m³ under water, γ = 18.1 kN/m³ above.

The 840 kN column gets a square base; the underside is 1.4 m below grade. The client's criterion is FS 3 on bearing.

Neglect inclination factors. Choose B so that q_ult / FS = P / B², neglecting the footing's own weight. Apply the Brinch Hansen (1970) shape and depth factors, N_γ equal to 1.5 times (N_q − 1) times tan φ′. The surcharge uses the moist γ, and under the base γ runs linearly from γ_sat − 9.81 kN/m³ (water at the base) to the moist γ (water one width B or more below it). Determine the side B_required (m) and the gross limit unit bearing capacity q_ult (kPa) of the footing so sized.

Brinch Hansen (1970): s_q = 1 + (B/L) sin φ, s_γ = 1 − 0.4 B/L, not less than 0.6; d_q = 1 + 2 tan φ (1 − sin φ)²·(D/B) for D/B ≤ 1, with arctan(D/B) in radians in place of D/B for D/B > 1; d_γ = 1.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_ult` | 2744.46 | kPa | ±2 % |
| `B_required` | 0.958234 | m | ±2 % |

---
### T4P-SB-05-b09d5a6b9cf0

- Template: `T4P-SB-05`; family: `v04_public.shallow_bearing.width_for_fs`
- Source: dual_implementation

**Problem**

Apply the Brinch Hansen (1970) shape and depth factors, N_γ equal to 1.5 times (N_q − 1) times tan φ′. Surcharge from the moist γ; the weight term uses (γ_sat − 9.81) + (z_w − D)/B × [γ − (γ_sat − 9.81)] up to z_w = D + B and the moist γ beyond. Criterion: P / B² = q_ult / FS, with the footing's weight left out. Neglect inclination factors.

Under 860 kN of column load a square pad is planned; its base will be 0.9 m deep. Water was met 1.5 m under the finished grade. The ground is medium dense clean sand with φ′ = 32°; it weighs 17.8 kN/m³ moist and 19.6 kN/m³ saturated. The client's criterion is FS 2.5 on bearing.

Compute the square's side B_required (m) and q_ult, the gross limit unit bearing capacity at that width (kPa).

Brinch Hansen (1970): s_q = 1 + (B/L) sin φ, s_γ = 1 − 0.4 B/L, not less than 0.6; d_q = 1 + 2 tan φ (1 − sin φ)²·(D/B) for D/B ≤ 1, with arctan(D/B) in radians in place of D/B for D/B > 1; d_γ = 1.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_ult` | 784.368 | kPa | ±2 % |
| `B_required` | 1.65561 | m | ±2 % |

---
### T4P-SB-05-d94485f85a7d

- Template: `T4P-SB-05`; family: `v04_public.shallow_bearing.width_for_fs`
- Source: dual_implementation

**Problem**

Under 720 kN of column load a square pad is planned; the base sits at 1.2 m. Use a bearing safety factor of 2.5.
Soil: medium dense sand (c′ = 0, φ′ 33°); γ = 18.1 kN/m³ above the water table and γ_sat = 19.8 kN/m³ below it. Piezometers put the water table 1.8 m under the finished grade.

Criterion: q_ult / FS = P / B², neglecting the footing's own weight. Apply the Brinch Hansen (1970) shape and depth factors at the trial B, N_γ equal to 1.5 times (N_q − 1) times tan φ′. The surcharge uses the moist γ, and under the base γ runs linearly from γ_sat − 9.81 kN/m³ (water at the base) to the moist γ (water one width B or more below it). Wanted: two values: B_required (m), plus the matching gross limit unit bearing capacity q_ult in kPa. Neglect inclination factors.

Brinch Hansen (1970): s_q = 1 + (B/L) sin φ, s_γ = 1 − 0.4 B/L, not less than 0.6; d_q = 1 + 2 tan φ (1 − sin φ)²·(D/B) for D/B ≤ 1, with arctan(D/B) in radians in place of D/B for D/B > 1; d_γ = 1.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_ult` | 1233.75 | kPa | ±2 % |
| `B_required` | 1.20788 | m | ±2 % |

---
### T4P-SB-06-074130c0466e

- Template: `T4P-SB-06`; family: `v04_public.shallow_bearing.strip_load_case`
- Source: dual_implementation

**Problem**

The check is for the end of construction: the wall goes up in weeks. Before drainage the check is undrained (s_u, φ = 0, N_c = 5.14). Long-term: a drained c′–φ′ analysis with N_c = (N_q − 1) cot φ′ and Vesic's N_γ = 2 (N_q + 1) tan φ′. Surcharge γD; FS as the ratio of q_ult B to the line load. Neglect depth and inclination factors.

The strip footing, B = 1.4 m, is founded 1 m below grade. Wall load: 105 kN per metre. Borings stayed dry to well below the base. Unit weight of the stiff clay: 18.6 kN/m³. Unconsolidated-undrained triaxials give s_u = 68 kPa; in effective stress c′ 16 kPa, φ′ 29°. The boring log also records C_c 0.24 from the oedometer and N60 14.

Compute the stated case's gross limit unit bearing capacity q_ult (kPa) plus the safety factor FS.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_ult` | 368.12 | kPa | ±2 % |
| `FS` | 4.90827 | - | ±2 % |

---
### T4P-SB-06-16dcf766111b

- Template: `T4P-SB-06`; family: `v04_public.shallow_bearing.strip_load_case`
- Source: dual_implementation

**Problem**

Groundwater lies far below the zone the footing stresses. Below the footing is stiff clay, γ 20 kN/m³. s_u = 84 kPa from vane tests; slow shear gives φ′ = 33° with c′ = 21.5 kPa.

The continuous footing, 1.2 m wide, is cast at a depth of 1.1 m. Per metre of wall, 130 kN reaches the footing. The site report adds 17 blows per 0.3 m and C_c = 0.11.

Neglect depth and inclination factors. Judge the footing on the day the wall is completed. A long-term check is drained on c′, φ′, with N_c = cot φ′ (N_q − 1) and N_γ = 2 tan φ′ (N_q + 1) (Vesic). At the end of construction the analysis is undrained with φ = 0 and N_c = 5.14. Take surcharge γD and FS = q_ult B / (line load). Determine q_ult in kPa as the gross limit unit bearing capacity of the stated case plus the safety factor FS.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_ult` | 453.76 | kPa | ±2 % |
| `FS` | 4.18855 | - | ±2 % |

---
### T4P-SB-06-179feeec7bd5

- Template: `T4P-SB-06`; family: `v04_public.shallow_bearing.strip_load_case`
- Source: dual_implementation

**Problem**

The wall footing (width 1.5 m) is set 1.1 m deep. It carries 150 kN/m from the wall. Below the footing is stiff clay, γ 20 kN/m³. Unconsolidated-undrained triaxials give s_u = 93 kPa; drained, c′ = 20 kPa and φ′ = 33°. Borings stayed dry to well below the base. Also on file: an SPT count of 19 and a compression index of 0.12.

The check is for the end of construction: the wall goes up in weeks. Short-term: undrained (φ = 0; take N_c = 5.14). Take surcharge γD and FS = B q_ult over the load per metre. After drainage the analysis is a drained c′–φ′ analysis with N_c = (N_q − 1) cot φ′ and Vesic's N_γ = 2 (N_q + 1) tan φ′. Report the gross limit unit bearing capacity q_ult in kPa and the factor of safety FS. Neglect depth and inclination factors.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_ult` | 500.02 | kPa | ±2 % |
| `FS` | 5.0002 | - | ±2 % |

---
### T4P-SB-06-551cd5ad549a

- Template: `T4P-SB-06`; family: `v04_public.shallow_bearing.strip_load_case`
- Source: dual_implementation

**Problem**

The wall footing (width 1 m) is founded 0.9 m below grade. The wall puts 125 kN per metre run on it. Unit weight of the stiff clay: 18.3 kN/m³. The short-term strength s_u is 66 kPa; drained tests give c′ = 14.5 kPa and φ′ = 27°. For completeness the log gives 13 blows per 0.3 m and C_c = 0.39. Borings stayed dry to well below the base.

The check is the long-term one, after full drainage of the clay. Use q0 = γD and FS = q_ult B / (line load). Once drained, the check is drained on c′, φ′, with N_c = cot φ′ (N_q − 1) and N_γ = 2 tan φ′ (N_q + 1) (Vesic). A short-term check is undrained (s_u, φ = 0, N_c = 5.14). Neglect depth and inclination factors.

What are q_ult, the gross limit unit bearing capacity for that case (kPa), plus the safety factor FS?

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_ult` | 696.949 | kPa | ±2 % |
| `FS` | 5.57559 | - | ±2 % |

---
### T4P-SB-06-746c206df909

- Template: `T4P-SB-06`; family: `v04_public.shallow_bearing.strip_load_case`
- Source: dual_implementation

**Problem**

The continuous footing, 1.1 m wide, sits at 1.1 m below the ground surface. Wall load: 150 kN per metre. The stiff clay weighs 18.5 kN/m³. The short-term strength s_u is 77 kPa; drained, c′ = 17.5 kPa and φ′ = 31°. Also on file: C_c 0.32 from the oedometer and N60 15. The water table is deep enough to play no part in the check.

Only the short-term condition, right after the wall is built, is checked here. A long-term check is drained, c′ and φ′, Vesic N_γ = 2(N_q + 1) tan φ′ and N_c = (N_q − 1) cot φ′. Before drainage the check is undrained (s_u, φ = 0, N_c = 5.14). The surcharge is γD; FS equal to q_ult B divided by the wall load per metre. Neglect depth and inclination factors.

What are q_ult, the gross limit unit bearing capacity for that case (kPa), plus the safety factor FS?

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_ult` | 416.13 | kPa | ±2 % |
| `FS` | 3.05162 | - | ±2 % |

---
### T4P-SB-06-a124cf086aff

- Template: `T4P-SB-06`; family: `v04_public.shallow_bearing.strip_load_case`
- Source: dual_implementation

**Problem**

The wall footing (width 1.15 m) is set 0.9 m deep. The wall puts 165 kN per metre run on it. For completeness the log gives 12 blows per 0.3 m and C_c = 0.38.
The clay is stiff and weighs 18.5 kN/m³. The short-term strength s_u is 60 kPa; drained tests give c′ = 15.5 kPa and φ′ = 24°. No water table was found within several widths of the base.

Check the footing at the end of construction, before the clay has drained. Long term means drained, c′ and φ′, Vesic N_γ = 2(N_q + 1) tan φ′ and N_c = (N_q − 1) cot φ′. Use q0 = γD and FS = q_ult B / (line load). At the end of construction the analysis is undrained, φ = 0, with N_c = 5.14. Wanted: q_ult, the gross limit unit bearing capacity for that case (kPa), with its FS. Neglect depth and inclination factors.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_ult` | 325.05 | kPa | ±2 % |
| `FS` | 2.2655 | - | ±2 % |

---
### T4P-SB-06-b3b92729750c

- Template: `T4P-SB-06`; family: `v04_public.shallow_bearing.strip_load_case`
- Source: dual_implementation

**Problem**

Judge the footing once the clay has had decades to drain. Long term means drained with c′ and φ′ and the Vesic factors N_c = (N_q − 1) cot φ′, N_γ = 2(N_q + 1) tan φ′. A short-term check is undrained, φ = 0, with N_c = 5.14. The surcharge is γD; FS = q_ult B / (line load). Neglect depth and inclination factors.

The continuous footing, 1.35 m wide, is founded 0.9 m below grade. Per metre of wall, 160 kN reaches the footing. No water table was found within several widths of the base. A stiff overconsolidated clay of γ = 18.4 kN/m³ underlies the site. Unconsolidated-undrained triaxials give s_u = 67 kPa; drained tests give c′ = 13.5 kPa and φ′ = 25°. The site report adds N60 = 13 blows and C_c = 0.45.

Compute the gross limit unit bearing capacity q_ult in kPa and the factor of safety FS.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_ult` | 591.376 | kPa | ±2 % |
| `FS` | 4.98973 | - | ±2 % |

---
### T4P-SB-06-caf5aa2737d2

- Template: `T4P-SB-06`; family: `v04_public.shallow_bearing.strip_load_case`
- Source: dual_implementation

**Problem**

The wall footing (width 1 m) sits at 1.1 m below the ground surface. The masonry wall above delivers 170 kN/m. The stiff clay weighs 19.2 kN/m³. s_u = 70 kPa from vane tests; in effective stress c′ 17.5 kPa, φ′ 29°. Other data: 14 blows per 0.3 m and C_c = 0.31. The water table is deep enough to play no part in the check.

Judge the footing once the clay has had decades to drain. A long-term check is drained with c′ and φ′ and the Vesic factors N_c = (N_q − 1) cot φ′, N_γ = 2(N_q + 1) tan φ′. Before drainage the check is undrained (φ = 0, N_c = 5.14). Take surcharge γD and FS as the ratio of q_ult B to the line load. Neglect depth and inclination factors.

What are q_ult, the gross limit unit bearing capacity for that case (kPa), with its FS?

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_ult` | 1020.49 | kPa | ±2 % |
| `FS` | 6.00285 | - | ±2 % |

---
### T4P-SB-06-e1542ed476fa

- Template: `T4P-SB-06`; family: `v04_public.shallow_bearing.strip_load_case`
- Source: dual_implementation

**Problem**

The strip footing, B = 1.1 m, has its underside 0.7 m down. Per metre of wall, 160 kN reaches the footing. Unit weight of the stiff clay: 18.5 kN/m³. The short-term strength s_u is 86 kPa; slow shear gives φ′ = 28° with c′ = 17.5 kPa. Groundwater lies far below the zone the footing stresses. Also on file: an SPT count of 17 and a compression index of 0.27.

The check is the long-term one, after full drainage of the clay. Before drainage the check is undrained (φ = 0, N_c = 5.14). Surcharge γD; FS = B q_ult over the load per metre. Long-term: drained (c′, φ′): Vesic's N_γ = 2(1 + N_q) tan φ′, N_c = (N_q − 1)/tan φ′. Report the gross limit unit bearing capacity q_ult in kPa plus the safety factor FS. Neglect depth and inclination factors.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_ult` | 812.275 | kPa | ±2 % |
| `FS` | 5.58439 | - | ±2 % |

---
### T4P-SB-07-2f8dcbff58bf

- Template: `T4P-SB-07`; family: `v04_public.shallow_bearing.eccentric_us`
- Source: dual_implementation

**Problem**

The base, 5.5 ft by 11 ft in plan, sits at depth 3 ft. Axial load 133 kips and a moment of 102 kip-ft about the footing's long axis, tilting the resultant across B.
Tests were run on the medium dense clean sand, effective φ′ 36° and no cohesion; it weighs 129 pcf moist and 131 pcf saturated. The phreatic surface lies 5.4 ft down.

Effective area first: the width less twice the eccentricity, B′ = B − 2M/P, L untouched. Surcharge from the moist γ; the γ term takes γ_b + [(z_w − D)/B′](γ − γ_b) with γ_b = γ_sat − 62.4 pcf, used only for D ≤ z_w ≤ D + B′ (γ_b itself if z_w < D, the moist γ if z_w > D + B′). Take Brinch Hansen's shape factors, s_q = 1 + (B′/L) sin φ′; s_γ = 1 − 0.4 × (B′/L), with N_γ = (N_q − 1) × 1.5 tan φ′. Wanted: three values: B_eff (ft), the gross limit unit bearing capacity q_ult in ksf plus the load Q_ult = q_ult B′ L in kips. Neglect depth and inclination factors.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `B_eff` | 3.96617 | ft | ±2 % |
| `q_ult` | 24.854 | ksf | ±2 % |
| `Q_ult` | 1084.32 | kips | ±2 % |

---
### T4P-SB-07-9238265c75a6

- Template: `T4P-SB-07`; family: `v04_public.shallow_bearing.eccentric_us`
- Source: dual_implementation

**Problem**

The ground is medium dense clean sand with φ′ = 32°; γ_sat = 123 pcf under water, γ = 110 pcf above. The groundwater level is 12.9 ft below ground level.

The footing, with plan dimensions B = 9.5 ft by L = 14.25 ft, rests 5 ft below grade. Loads at the base: 189 kips vertical together with M = 233 kip-ft bending the footing about its long axis. For the eccentric load take e = M/P and B′ = B − 2e, L as built. Surcharge from the moist γ; under the base γ is a three-case value: buoyant γ_sat − 62.4 pcf (z_w < D), linear in (z_w − D)/B′ (D ≤ z_w ≤ D + B′), moist γ (z_w > D + B′). Take Brinch Hansen's shape factors, s_γ = 1 − 0.4 B′/L; s_q = 1 + sin φ′ × B′/L, with N_γ = (3/2)(N_q − 1) tan φ′.

Find the reduced width B_eff (ft), q_ult as the gross limit unit bearing capacity (ksf) and the limit load Q_ult in kips on the effective area. Neglect depth and inclination factors.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `B_eff` | 7.03439 | ft | ±2 % |
| `q_ult` | 22.5359 | ksf | ±2 % |
| `Q_ult` | 2259 | kips | ±2 % |

---
### T4P-SB-07-a0b08b46c55d

- Template: `T4P-SB-07`; family: `v04_public.shallow_bearing.eccentric_us`
- Source: dual_implementation

**Problem**

The groundwater level is at depth 7.1 ft below grade. Clean medium dense sand lies throughout (c′ = 0, φ′ 35°); γ = 126 pcf above the water table and γ_sat = 131 pcf below it.

A rectangular footing 9 ft wide and 13.5 ft long has its underside 2.5 ft down. The column brings P = 144 kips with 143 kip-ft of moment in the direction of B.

Neglect depth and inclination factors. Use effective dimensions, B′ = B − 2e with e = M/P, L unchanged. Use the Brinch Hansen shape set on B′/L, s_q = (B′ sin φ′)/L + 1; s_γ = −0.4 B′/L + 1, and N_γ = (N_q − 1) × 1.5 tan φ′. Above the base the moist γ applies; the γ term takes γ_sat − 62.4 pcf for water above the base (z_w < D), the moist γ for water deeper than D + B′, and the straight line γ_b + (z_w − D)(γ − γ_b)/B′ between. Determine the reduced width B_eff (ft), the gross limit unit bearing capacity q_ult in ksf and Q_ult over B′ L, in kips.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `B_eff` | 7.01389 | ft | ±2 % |
| `q_ult` | 23.626 | ksf | ±2 % |
| `Q_ult` | 2237.09 | kips | ±2 % |

---
### T4P-SB-07-c57f2c9be7e8

- Template: `T4P-SB-07`; family: `v04_public.shallow_bearing.eccentric_us`
- Source: dual_implementation

**Problem**

The site is underlain by medium dense sand without cohesion, effective φ′ 34° and no cohesion; unit weights 120 pcf (moist) and 129 pcf (saturated). The groundwater level is at depth 6.4 ft below grade.

A rectangular footing 6 ft wide and 9 ft long sits at depth 4.5 ft. Loads at the base: 103 kips vertical and a moment M = 87 kip-ft that acts across the width B (about the long axis). Carry the moment through e = M/P, B′ = B − 2e and L′ = L. Use the Brinch Hansen shape set on B′/L, s_γ = 1 − 0.4 B′/L; s_q = 1 + B′ sin φ′ / L, with N_γ = 1.5(N_q − 1) tan φ′. The surcharge uses the moist γ; under the base γ is by z_w: if z_w < D the buoyant γ_sat − 62.4 pcf; if D ≤ z_w ≤ D + B′ linear interpolation to the moist γ at D + B′; if deeper, the moist γ.

Find B_eff in feet, q_ult, the gross limit unit bearing capacity of the effective area (ksf), plus the load Q_ult = q_ult B′ L in kips. Neglect depth and inclination factors.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `B_eff` | 4.31068 | ft | ±2 % |
| `q_ult` | 24.6745 | ksf | ±2 % |
| `Q_ult` | 957.276 | kips | ±2 % |

---
### T4P-SB-07-c5e47237d6f0

- Template: `T4P-SB-07`; family: `v04_public.shallow_bearing.eccentric_us`
- Source: dual_implementation

**Problem**

With B = 8.5 ft and L = 12.75 ft, the footing sits at depth 3.5 ft. The site is underlain by medium dense sand without cohesion (c′ = 0, φ′ 35°); γ_sat = 131 pcf under water, γ = 129 pcf above. Standpipes show groundwater 5 ft down. From the column come 92 kips and a moment of 47 kip-ft about the footing's long axis, tilting the resultant across B.

Effective area first: B′ = B − 2e with e = M/P, L unchanged. Use the Brinch Hansen shape set on B′/L, s_q equal to one plus (B′/L) sin φ′; s_γ = 1 − 0.4 × (B′/L), together with N_γ = (3/2)(N_q − 1) tan φ′. Above the base the moist γ applies; below the base take γ as γ_b + [(z_w − D)/B′](γ − γ_b) with γ_b = γ_sat − 62.4 pcf, used only for D ≤ z_w ≤ D + B′ (γ_b itself if z_w < D, the moist γ if z_w > D + B′). Report three values: B_eff (ft), q_ult as the gross limit unit bearing capacity (ksf) and the limit load Q_ult in kips on the effective area. Neglect depth and inclination factors.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `B_eff` | 7.47826 | ft | ±2 % |
| `q_ult` | 27.9263 | ksf | ±2 % |
| `Q_ult` | 2662.71 | kips | ±2 % |

---
### T4P-SB-07-cef15c50c0f9

- Template: `T4P-SB-07`; family: `v04_public.shallow_bearing.eccentric_us`
- Source: dual_implementation

**Problem**

Water was met 8.7 ft beneath the surface, all year. The footing bears on medium dense sand, friction angle 34°; γ_sat = 127 pcf under water, γ = 120 pcf above.

With B = 8 ft and L = 16 ft, the footing sits at depth 4.5 ft. The base receives 85 kips of vertical load and a moment of 41 kip-ft about the footing's long axis, tilting the resultant across B.

Neglect depth and inclination factors. Meyerhof's effective footing applies: B′ = B − 2M/P (L is not reduced). Shape factors are Brinch Hansen's on the effective plan, s_q = 1 + (B′/L) sin φ′; s_γ = 1 − 0.4 B′/L, with N_γ = 1.5(N_q − 1) tan φ′. The surcharge uses the moist γ; under the base γ is γ_sat − 62.4 pcf for water above the base (z_w < D), the moist γ for water deeper than D + B′, and the straight line γ_b + (z_w − D)(γ − γ_b)/B′ between. Determine the reduced width B_eff (ft), q_ult as the gross limit unit bearing capacity (ksf) and Q_ult = q_ult B′ L (kips).

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `B_eff` | 7.03529 | ft | ±2 % |
| `q_ult` | 27.9538 | ksf | ±2 % |
| `Q_ult` | 3146.61 | kips | ±2 % |

---
### T4P-SB-07-de0ad6576731

- Template: `T4P-SB-07`; family: `v04_public.shallow_bearing.eccentric_us`
- Source: dual_implementation

**Problem**

Required: B_eff in feet, the effective area's gross limit unit bearing capacity q_ult (ksf) and the limit load Q_ult in kips on the effective area. Replace the footing by its effective rectangle: e = M/P, B′ = B − 2e and L′ = L. The surcharge uses the moist γ; for the weight term use by z_w: if z_w < D the buoyant γ_sat − 62.4 pcf; if D ≤ z_w ≤ D + B′ linear interpolation to the moist γ at D + B′; if deeper, the moist γ. Shape factors are Brinch Hansen's on the effective plan, s_γ = 1 − 2B′/(5L); s_q = 1 + sin φ′ × B′/L, together with N_γ = 1.5 tan φ′ (N_q − 1).

The footing bears on medium dense sand (c′ = 0, φ′ 34°); unit weights 117 pcf (moist) and 127 pcf (saturated). Seasonal readings keep the water table 12.6 ft below the ground surface. The base, 9 ft by 13.5 ft in plan, rests 4.5 ft below grade. Loads at the base: 110 kips vertical with 109 kip-ft of moment in the direction of B. Neglect depth and inclination factors.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `B_eff` | 7.01818 | ft | ±2 % |
| `q_ult` | 29.3631 | ksf | ±2 % |
| `Q_ult` | 2782.02 | kips | ±2 % |

---
### T4P-SB-07-e573d8efe57a

- Template: `T4P-SB-07`; family: `v04_public.shallow_bearing.eccentric_us`
- Source: dual_implementation

**Problem**

Tests were run on the medium dense clean sand with φ′ = 36°; unit weights 128 pcf (moist) and 131 pcf (saturated). Monitoring wells place the water 11.9 ft below the ground surface.

The planned footing measures 10 ft x 15 ft and bears at 3.5 ft beneath the surface. The column brings P = 72 kips and a moment M = 86 kip-ft that acts across the width B (about the long axis). Carry the moment through B′ = B − 2e with e = M/P, L unchanged. Take Brinch Hansen's shape factors, s_γ equal to one less 0.4 B′/L; s_q = (B′ sin φ′)/L + 1, together with N_γ = 1.5 × tan φ′ × (N_q − 1). The surcharge uses the moist γ; under the base γ is the moist γ when z_w > D + B′, γ_b + (γ − γ_b)(z_w − D)/B′ when D ≤ z_w ≤ D + B′, and γ_b = γ_sat − 62.4 pcf when z_w < D.

Find three values: B_eff (ft), the effective area's gross limit unit bearing capacity q_ult (ksf) and the limit load Q_ult in kips on the effective area. Neglect depth and inclination factors.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `B_eff` | 7.61111 | ft | ±2 % |
| `q_ult` | 37.5079 | ksf | ±2 % |
| `Q_ult` | 4282.16 | kips | ±2 % |

---
### T4P-SB-07-ea806b138610

- Template: `T4P-SB-07`; family: `v04_public.shallow_bearing.eccentric_us`
- Source: dual_implementation

**Problem**

The base, 6.5 ft by 9.75 ft in plan, has its underside 4.5 ft down. Tests were run on the medium dense clean sand with φ′ = 32°; it weighs 115 pcf moist and 123 pcf saturated. Loads at the base: 108 kips vertical and a moment M = 91 kip-ft that acts across the width B (about the long axis). Piezometers put the water table 10.4 ft below ground level.

Carry the moment through e = M/P, B′ = B − 2e and L′ = L. The surcharge uses the moist γ; below the base take γ as γ_b = γ_sat − 62.4 pcf if z_w < D, γ_b + (z_w − D)(γ − γ_b)/B′ if D ≤ z_w ≤ D + B′, and the moist γ if z_w > D + B′. Use the Brinch Hansen shape set on B′/L, s_q = (B′ sin φ′)/L + 1; s_γ = 1 − 0.4 × (B′/L), together with N_γ = (N_q − 1) × 1.5 tan φ′. Neglect depth and inclination factors.

What are the reduced width B_eff (ft), q_ult as the gross limit unit bearing capacity (ksf) and Q_ult = q_ult B′ L (kips)?

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `B_eff` | 4.81481 | ft | ±2 % |
| `q_ult` | 19.7507 | ksf | ±2 % |
| `Q_ult` | 927.185 | kips | ±2 % |

---
### T4P-SB-08-117411ad7d5f

- Template: `T4P-SB-08`; family: `v04_public.shallow_bearing.depth_for_net_fs`
- Source: dual_implementation

**Problem**

The ground is a saturated medium stiff clay weighing 18.8 kN/m³, with s_u 940 psf. The clay cannot drain while the load goes on.

Column load 590 kN. Its square footing is 2.4 m on a side. Required net FS: 3. A trial design founds it at 1.1 m. The block of concrete, 24 kN/m³, rises from the base to grade. The net FS is the net capacity over the net applied pressure P/B² + D(24 − γ), the concrete replacing the clay (kPa). Undrained, φ = 0: the net capacity q_ult − γD = 5.14 s_c d_c s_u with a Meyerhof s_c of 1 + 0.2(B/L); apply the Brinch Hansen (1970) depth factors: d_c: 1 + 0.4 (D/B) if D/B ≤ 1, otherwise 1 + 0.4 × tan⁻¹(D/B).

Find the smallest depth D_required (m) that meets the required net FS, and FS_at_D for the depth on the drawings. Neglect inclination factors.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `D_required` | 0.967974 | m | ±5 % |
| `FS_at_D` | 3.03744 | - | ±2 % |

---
### T4P-SB-08-1d1596d6fec6

- Template: `T4P-SB-08`; family: `v04_public.shallow_bearing.depth_for_net_fs`
- Source: dual_implementation

**Problem**

Treat the clay as undrained during loading. The ground is a saturated medium stiff clay (s_u 980 psf in quick tests; γ 18.9 kN/m³).

Design load from the column: 530 kN. Its square footing is 1.9 m on a side. Bearing must give FS_net ≥ 2.5. A trial design founds it at 2.2 m. Concrete at 24 kN/m³ is poured from the base up to the surface.

Neglect inclination factors. Short-term (φ = 0): use the net capacity 5.14 s_c d_c s_u, s_c = 1.2 for the square (1 + 0.2 B/L); apply the Brinch Hansen (1970) depth factors, d_c of 1 + 0.4 D/B (D ≤ B), switching to 1 + 0.4 tan⁻¹(D/B) (D > B). Net FS = net capacity divided by the net applied pressure, P over B² plus D times (24 − γ), both in kPa. Determine the smallest depth D_required (m) that meets the required net FS, together with FS_at_D, the net FS of the drawn design.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `D_required` | 1.61096 | m | ±5 % |
| `FS_at_D` | 2.46022 | - | ±2 % |

---
### T4P-SB-08-30859652e5a4

- Template: `T4P-SB-08`; family: `v04_public.shallow_bearing.depth_for_net_fs`
- Source: dual_implementation

**Problem**

The structural engineer quotes 360 kN for this column. It stands on a square base of side 1.8 m. A uniform medium stiff clay extends well below the base whose undrained shear strength is 900 psf and γ 18.3 kN/m³. Required net FS: 3. The tender drawings give 1.3 m of embedment. The block of concrete, 24 kN/m³, rises from the base to grade. The column is loaded before any consolidation can occur.

Net FS = net capacity divided by the net applied pressure (column load / B²) + (24 − γ) × D (kPa). With φ = 0 the net capacity, 5.14 × s_c × d_c × s_u governs, s_c = 1 + 0.2 × B/L = 1.2; apply the Brinch Hansen (1970) depth factors, d_c = 1 + 2D/(5B) for D/B up to 1, else 1 + 0.4 arctan(D/B). Neglect inclination factors.

What are D_required, the smallest embedment in m at which the net FS reaches the requirement, and the net FS_at_D of the trial depth?

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `D_required` | 1.60944 | m | ±5 % |
| `FS_at_D` | 2.89044 | - | ±2 % |

---
### T4P-SB-08-44da93ddc6fb

- Template: `T4P-SB-08`; family: `v04_public.shallow_bearing.depth_for_net_fs`
- Source: dual_implementation

**Problem**

Required: D_required, the shallowest depth meeting the net FS (m), together with FS_at_D, the net FS of the drawn design. Net FS = net capacity divided by the net applied pressure P/B² + D(24 − γ), the concrete replacing the clay. With φ = 0 the net capacity, the gross value less γD, which is 5.14 s_u s_c d_c governs and s_c = 1 + 0.2 B/L, i.e. 1.2 here; apply the Brinch Hansen (1970) depth factors, d_c = 1 + 2D/(5B) for D/B up to 1, else 1 + 0.4 arctan(D/B).

Beneath the footing lies medium stiff clay (s_u 810 psf in quick tests; γ 18 kN/m³). Loading is quick; the check is undrained. Column load 550 kN. Plan size is fixed at 2.2 m square. The owner asks for a net safety factor of 2.5. So far the base is detailed at 1.7 m depth. The block of concrete, 24 kN/m³, rises from the base to grade. Neglect inclination factors.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `D_required` | 1.575 | m | ±5 % |
| `FS_at_D` | 2.52876 | - | ±2 % |

---
### T4P-SB-08-84e3a7d83bf8

- Template: `T4P-SB-08`; family: `v04_public.shallow_bearing.depth_for_net_fs`
- Source: dual_implementation

**Problem**

Divide it by the net applied pressure P/B² + D(24 − γ), the concrete replacing the clay (kPa). Undrained, φ = 0: use the net capacity, 5.14 × s_c × d_c × s_u with Meyerhof's s_c = 1 + 0.2(B/L); apply the Brinch Hansen (1970) depth factors: d_c = 1 + 0.4 D/B up to D/B = 1, then 1 + 0.4 tan⁻¹(D/B). Neglect inclination factors.

Design load from the column: 460 kN. It stands on a square base of side 2.1 m. Construction is fast compared with consolidation, so the short-term check governs. The bearing stratum is a medium stiff clay of unit weight 19.1 kN/m³; vane tests give s_u = 860 psf. The criterion is a net FS of 3. The drawings currently show the base 0.8 m deep. The excavation is filled with concrete (24 kN/m³) right up to grade.

Compute the least founding depth D_required in m that gives the required net FS, together with FS_at_D, the net FS of the drawn design.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `D_required` | 1.7503 | m | ±5 % |
| `FS_at_D` | 2.7043 | - | ±2 % |

---
### T4P-SB-08-96a6844b2e25

- Template: `T4P-SB-08`; family: `v04_public.shallow_bearing.depth_for_net_fs`
- Source: dual_implementation

**Problem**

Required: D_required, the smallest embedment in m at which the net FS reaches the requirement, together with FS_at_D, the net FS of the drawn design. To get FS_net, scale it by the inverse of the net applied pressure, that is the column load over B² plus (24 − γ) D (kPa). With φ = 0 take the net capacity q_ult − γD = 5.14 s_c d_c s_u where s_c = 1.2 for the square (1 + 0.2 B/L); apply the Brinch Hansen (1970) depth factors: d_c equal to 1 + 0.4(D/B) when D/B ≤ 1 and to 1 + 0.4 arctan(D/B) when D/B > 1.

The ground is a saturated medium stiff clay of bulk unit weight 19.2 kN/m³ and undrained strength 920 psf. The clay cannot drain while the load goes on. The column above carries 670 kN to the footing. It stands on a square base of side 2.2 m. The criterion is a net FS of 2.5. Proposed founding depth: 1.7 m. The block of concrete, 24 kN/m³, rises from the base to grade. Neglect inclination factors.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `D_required` | 1.98863 | m | ±5 % |
| `FS_at_D` | 2.42636 | - | ±2 % |

---
### T4P-SB-08-98805ee14d86

- Template: `T4P-SB-08`; family: `v04_public.shallow_bearing.depth_for_net_fs`
- Source: dual_implementation

**Problem**

Required: D_required (m), the first depth at which FS_net reaches its target, together with FS_at_D, the net FS of the drawn design. Undrained, φ = 0: the net capacity 5.14 × s_u × s_c × d_c (no surcharge term) with s_c = 1.2 for the square (1 + 0.2 B/L); apply the Brinch Hansen (1970) depth factors: d_c: 1 + 0.4 (D/B) if D/B ≤ 1, otherwise 1 + 0.4 × tan⁻¹(D/B). To get FS_net, scale it by the inverse of the net applied pressure (P/B² + (24 − γ)D), both in kPa.

The ground is a saturated medium stiff clay with s_u = 810 psf and γ = 17.4 kN/m³. Only the end-of-construction case is asked for. Column load 310 kN. Its square footing is 1.8 m on a side. Required net FS: 3. Proposed founding depth: 2.2 m. Concrete (24 kN/m³) fills the excavation from the base to the surface. Neglect inclination factors.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `D_required` | 1.43361 | m | ±5 % |
| `FS_at_D` | 2.93924 | - | ±2 % |

---
### T4P-SB-08-ea27eeecebb3

- Template: `T4P-SB-08`; family: `v04_public.shallow_bearing.depth_for_net_fs`
- Source: dual_implementation

**Problem**

The base rests on saturated medium stiff clay of unit weight 18 kN/m³; vane tests give s_u = 880 psf. Only the end-of-construction case is asked for.

Design load from the column: 470 kN. The pad is 1.9 m by 1.9 m in plan. Required net FS: 2.5. The first layout puts the underside at 1.7 m. The footing is a concrete block (24 kN/m³) from base to grade. With φ = 0 take the net capacity 5.14 s_c d_c s_u with s_c = 1 + 0.2 B/L, i.e. 1.2 here; apply the Brinch Hansen (1970) depth factors, d_c = 1 + 0.4 × (D/B) while the base is no deeper than B, and 1 + 0.4 × arctan(D/B) once D > B. The safety factor compares it with the net applied pressure (P/B² + (24 − γ)D), both in kPa.

Find D_required (m), the first depth at which FS_net reaches its target, plus FS_at_D at the depth now shown. Neglect inclination factors.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `D_required` | 1.65181 | m | ±5 % |
| `FS_at_D` | 2.51363 | - | ±2 % |

---
### T4P-SB-08-ec15f9d63ca8

- Template: `T4P-SB-08`; family: `v04_public.shallow_bearing.depth_for_net_fs`
- Source: dual_implementation

**Problem**

Pore pressures cannot dissipate in the time the load takes to arrive. A uniform medium stiff clay extends well below the base (s_u 940 psf in quick tests; γ 18.6 kN/m³).

630 kN comes down the column. Its square footing is 2.2 m on a side. Bearing must give FS_net ≥ 2.5. The drawings currently show the base 1.2 m deep. Concrete at 24 kN/m³ is poured from the base up to the surface.

Neglect inclination factors. The net FS is the net capacity over the net applied pressure (column load / B²) + (24 − γ) × D, both in kPa. In total stress with φ = 0, use the net capacity N_c s_c d_c s_u with N_c = 5.14 with a Meyerhof s_c of 1 + 0.2(B/L); apply the Brinch Hansen (1970) depth factors, d_c equal to 1 + 0.4(D/B) when D/B ≤ 1 and to 1 + 0.4 arctan(D/B) when D/B > 1. Determine D_required, the smallest embedment in m at which the net FS reaches the requirement, and FS_at_D, the net FS at the proposed depth.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `D_required` | 1.293 | m | ±5 % |
| `FS_at_D` | 2.47484 | - | ±2 % |

---
