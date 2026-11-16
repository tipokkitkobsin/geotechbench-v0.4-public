# Pile groups (`pile_group`)

99 items, sorted by problem id.

---
### PG-706-11dfc56a9a71

- Template: `PG-706`; family: `pilegroup_v03.capacity_verdict`
- Source: dual_implementation

**Problem**

Layout: 4 rows, 3 columns, 0.45 m diameter, 2.5 m spacing — a driven-pile group.

The stated single-pile capacity is Q_u = 750 kN. The piles are embedded 12 m below the cap. Design undrained strengths: 100 kPa along the perimeter, 145 kPa below the toe. Apply a factor of safety of 2.5 to the group's ultimate capacity. The cap must carry 3475.04 kN. su = 100 kPa accompanies LL 49 and PI 24.

Quantify q_all_kn, the allowable group capacity in kN, plus a verdict on adequacy under the applied load. Neglect negative skin friction and cap bearing.

Group capacity: apply the Converse–Labarre efficiency η = 1 − θ[(n − 1)m + (m − 1)n]/(90mn), with θ = arctan(d/s) in degrees, m rows and n columns, to the sum of the single-pile capacities; compare it with block failure, L_g·B_g·9·s_u,tip + 2(L_g + B_g)·L·s_u,side, and take the smaller.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_all_kn` | 3021.77 | kN | ±2 % |
| `verdict` | `not adequate` | - | exact match |

---
### PG-706-1cbf16bed847

- Template: `PG-706`; family: `pilegroup_v03.capacity_verdict`
- Source: dual_implementation

**Problem**

A rectangular group — 4 rows, 4 columns, 0.45 m diameter piles — is set out at 2.5 m centers.

A single pile's ultimate capacity Q_u is 650 kN. The piles are embedded 10.5 m below the cap. The clay tests at 115 kPa (along the perimeter) and 105 kPa (below the toe). Take FS = 3 on the ultimate group capacity. The cap must carry 3308.67 kN. Alongside su = 115 kPa, the lab card shows 22 percent moisture.

Evaluate the group verdict — adequate or not — plus q_all_kn, the allowable capacity (kN). Neglect negative skin friction and cap bearing.

Group capacity: apply the Converse–Labarre efficiency η = 1 − θ[(n − 1)m + (m − 1)n]/(90mn), with θ = arctan(d/s) in degrees, m rows and n columns, to the sum of the single-pile capacities; compare it with block failure, L_g·B_g·9·s_u,tip + 2(L_g + B_g)·L·s_u,side, and take the smaller.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_all_kn` | 2877.1 | kN | ±2 % |
| `verdict` | `not adequate` | - | exact match |

---
### PG-706-4ddc28798542

- Template: `PG-706`; family: `pilegroup_v03.capacity_verdict`
- Source: dual_implementation

**Problem**

Report the allowable group capacity q_all_kn in kN, and the verdict — whether the group is adequate for the applied load for the group below.

The foundation uses 3 rows and 3 columns of 0.4 m diameter piles, spaced 1.3 m apart. Away from the group, a lone pile's ultimate capacity comes to 800 kN. The piles are embedded 12.5 m below the cap. Design undrained strengths: 40 kPa along the perimeter, 90 kPa below the toe. The required factor of safety is 3. The cap must carry 1523.12 kN. With LL 40 and PI 18, the deposit holds 26 percent moisture. Neglect negative skin friction and cap bearing.

Group capacity: apply the Converse–Labarre efficiency η = 1 − θ[(n − 1)m + (m − 1)n]/(90mn), with θ = arctan(d/s) in degrees, m rows and n columns, to the sum of the single-pile capacities; compare it with block failure, L_g·B_g·9·s_u,tip + 2(L_g + B_g)·L·s_u,side, and take the smaller.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_all_kn` | 1791.9 | kN | ±2 % |
| `verdict` | `adequate` | - | exact match |

---
### PG-706-5ccf3ee99e19

- Template: `PG-706`; family: `pilegroup_v03.capacity_verdict`
- Source: dual_implementation

**Problem**

Piles of 0.45 m diameter are driven in a 3-by-3 pattern, 2.4 m apart center to center.

A single pile's ultimate capacity Q_u is 900 kN. The piles are embedded 12.5 m below the cap. Undrained strength runs 70 kPa along the perimeter, then 45 kPa below the toe. FS = 2.5 governs the allowable group capacity. The cap must carry 1638.15 kN. Atterberg tests give a liquid limit of 37 and a plasticity index of 16; water content is 24 percent.

Evaluate the allowable group capacity q_all_kn (kN) with the verdict: adequate or not for the applied load. Neglect negative skin friction and cap bearing.

Group capacity: apply the Converse–Labarre efficiency η = 1 − θ[(n − 1)m + (m − 1)n]/(90mn), with θ = arctan(d/s) in degrees, m rows and n columns, to the sum of the single-pile capacities; compare it with block failure, L_g·B_g·9·s_u,tip + 2(L_g + B_g)·L·s_u,side, and take the smaller.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_all_kn` | 2730.26 | kN | ±2 % |
| `verdict` | `adequate` | - | exact match |

---
### PG-706-c64fcbee26b2

- Template: `PG-706`; family: `pilegroup_v03.capacity_verdict`
- Source: dual_implementation

**Problem**

Driven piles, 0.5 m in diameter and 1 m on centers, fill out a 4-row by 5-column pattern under the cap.

Q_u for one pile, isolated from the group, is 1550 kN. The piles are embedded 16 m below the cap. Undrained strength runs 60 kPa along the perimeter, then 185 kPa below the toe. Apply a factor of safety of 2 to the group's ultimate capacity. The cap must carry 11772 kN. The clay classifies at LL = 52 with PI = 26, at 34 percent moisture.

Quantify the allowable capacity q_all_kn in kN and the verdict for the group under its applied load. Neglect negative skin friction and cap bearing.

Group capacity: apply the Converse–Labarre efficiency η = 1 − θ[(n − 1)m + (m − 1)n]/(90mn), with θ = arctan(d/s) in degrees, m rows and n columns, to the sum of the single-pile capacities; compare it with block failure, L_g·B_g·9·s_u,tip + 2(L_g + B_g)·L·s_u,side, and take the smaller.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_all_kn` | 8408.61 | kN | ±2 % |
| `verdict` | `not adequate` | - | exact match |

---
### PG-706-c6b5dcf36120

- Template: `PG-706`; family: `pilegroup_v03.capacity_verdict`
- Source: dual_implementation

**Problem**

Each pile, tested alone, carries an ultimate axial capacity Q_u of 850 kN. The piles are embedded 18 m below the cap. For the shaft the undrained strength is 95 kPa along the perimeter; at the base it rises to 100 kPa below the toe. Group capacity is assessed at FS = 2. The cap must carry 6303.75 kN. Moisture content runs 38 percent against a liquid limit of 58 and PI of 30. 1.7 m spacing governs a 4x4 group of 0.35 m diameter driven piles.

Find the allowable group capacity q_all_kn (kN) with the verdict: adequate or not for the applied load. Neglect negative skin friction and cap bearing.

Group capacity: apply the Converse–Labarre efficiency η = 1 − θ[(n − 1)m + (m − 1)n]/(90mn), with θ = arctan(d/s) in degrees, m rows and n columns, to the sum of the single-pile capacities; compare it with block failure, L_g·B_g·9·s_u,tip + 2(L_g + B_g)·L·s_u,side, and take the smaller.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_all_kn` | 5481.52 | kN | ±2 % |
| `verdict` | `not adequate` | - | exact match |

---
### PG-706-c6b6efca2288

- Template: `PG-706`; family: `pilegroup_v03.capacity_verdict`
- Source: dual_implementation

**Problem**

Q_u for one pile, isolated from the group, is 1050 kN. The piles are embedded 14.5 m below the cap. Design undrained strengths: 35 kPa along the perimeter, 105 kPa below the toe. Group capacity is assessed at FS = 2.5. The cap must carry 3499.51 kN. Atterberg tests give a liquid limit of 37 and a plasticity index of 16; water content is 24 percent. Grid spacing of 1.7 m center to center sets out 4 rows and 3 columns of 0.35 m piles.

Find the allowable capacity q_all_kn in kN and the verdict for the group under its applied load. Neglect negative skin friction and cap bearing.

Group capacity: apply the Converse–Labarre efficiency η = 1 − θ[(n − 1)m + (m − 1)n]/(90mn), with θ = arctan(d/s) in degrees, m rows and n columns, to the sum of the single-pile capacities; compare it with block failure, L_g·B_g·9·s_u,tip + 2(L_g + B_g)·L·s_u,side, and take the smaller.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_all_kn` | 4117.07 | kN | ±2 % |
| `verdict` | `adequate` | - | exact match |

---
### PG-706-d56bd38d9847

- Template: `PG-706`; family: `pilegroup_v03.capacity_verdict`
- Source: dual_implementation

**Problem**

Q_u for one pile, isolated from the group, is 750 kN. The piles are embedded 14.5 m below the cap. Undrained strength runs 25 kPa along the perimeter, then 90 kPa below the toe. Group capacity is assessed at FS = 2.5. The cap must carry 2418.2 kN. With LL 34 and PI 14, the deposit holds 22 percent moisture. Piles of 0.45 m diameter are driven in a 3-by-4 pattern, 1.9 m apart center to center.

Find the group verdict — adequate or not — plus q_all_kn, the allowable capacity (kN). Neglect negative skin friction and cap bearing.

Group capacity: apply the Converse–Labarre efficiency η = 1 − θ[(n − 1)m + (m − 1)n]/(90mn), with θ = arctan(d/s) in degrees, m rows and n columns, to the sum of the single-pile capacities; compare it with block failure, L_g·B_g·9·s_u,tip + 2(L_g + B_g)·L·s_u,side, and take the smaller.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_all_kn` | 2844.94 | kN | ±2 % |
| `verdict` | `adequate` | - | exact match |

---
### PG-706-ec094c91567d

- Template: `PG-706`; family: `pilegroup_v03.capacity_verdict`
- Source: dual_implementation

**Problem**

Report the group verdict — adequate or not — plus q_all_kn, the allowable capacity (kN) for the group below.

Driven piles, 0.5 m in diameter and 2 m on centers, fill out a 4-row by 5-column pattern under the cap. 700 kN is the ultimate capacity a pile develops on its own. The piles are embedded 12 m below the cap. su = 60 kPa along the perimeter, su = 55 kPa below the toe — the two design strengths for the block check. A safety factor of 3 converts ultimate to allowable. The cap must carry 4069.35 kN. su = 60 kPa accompanies LL 55 and PI 28. Neglect negative skin friction and cap bearing.

Group capacity: apply the Converse–Labarre efficiency η = 1 − θ[(n − 1)m + (m − 1)n]/(90mn), with θ = arctan(d/s) in degrees, m rows and n columns, to the sum of the single-pile capacities; compare it with block failure, L_g·B_g·9·s_u,tip + 2(L_g + B_g)·L·s_u,side, and take the smaller.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_all_kn` | 3538.57 | kN | ±2 % |
| `verdict` | `not adequate` | - | exact match |

---
### PG-707-1272850fa321

- Template: `PG-707`; family: `pilegroup_v03.required_spacing`
- Source: dual_implementation

**Problem**

Spacing is the unknown for a 4x3 group of 0.35 m diameter piles.

Spacing is to be set so η comes to exactly 0.72.

Evaluate in m, the required spacing s_req_m. Neglect negative skin friction and cap bearing.

Group efficiency: Converse–Labarre, η = 1 − θ[(n − 1)m + (m − 1)n]/(90mn), with θ = arctan(d/s) in degrees, m rows and n columns.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_req_m` | 1.09089 | m | ±2 % |

---
### PG-707-269f428ca473

- Template: `PG-707`; family: `pilegroup_v03.required_spacing`
- Source: dual_implementation

**Problem**

Spacing is to be set so η comes to exactly 0.8. 4 by 3 piles, 0.45 m across, need a center-to-center spacing that hits a stated efficiency.

Find in m, the required spacing s_req_m. Neglect negative skin friction and cap bearing.

Group efficiency: Converse–Labarre, η = 1 − θ[(n − 1)m + (m − 1)n]/(90mn), with θ = arctan(d/s) in degrees, m rows and n columns.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_req_m` | 1.99585 | m | ±2 % |

---
### PG-707-28bf16afe1ad

- Template: `PG-707`; family: `pilegroup_v03.required_spacing`
- Source: dual_implementation

**Problem**

A 3-by-2 group of 0.4 m diameter piles has its spacing left to be set by the target efficiency below.

The target Converse-Labarre efficiency is 0.79.

Evaluate the necessary pile spacing s_req_m in m. Neglect negative skin friction and cap bearing.

Group efficiency: Converse–Labarre, η = 1 − θ[(n − 1)m + (m − 1)n]/(90mn), with θ = arctan(d/s) in degrees, m rows and n columns.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_req_m` | 1.37681 | m | ±2 % |

---
### PG-707-2f3e1ac4b3cb

- Template: `PG-707`; family: `pilegroup_v03.required_spacing`
- Source: dual_implementation

**Problem**

Piles 0.55 m in diameter, laid out 4 rows by 2 columns, need their spacing fixed to a target efficiency.

A group efficiency of 0.85 is required.

Evaluate the required center-to-center spacing s_req_m, in m. Neglect negative skin friction and cap bearing.

Group efficiency: Converse–Labarre, η = 1 − θ[(n − 1)m + (m − 1)n]/(90mn), with θ = arctan(d/s) in degrees, m rows and n columns.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_req_m` | 2.8832 | m | ±2 % |

---
### PG-707-4cef9870460c

- Template: `PG-707`; family: `pilegroup_v03.required_spacing`
- Source: dual_implementation

**Problem**

Report in m, the required spacing s_req_m for the group below.

Spacing is the unknown for a 2x3 group of 0.5 m diameter piles. The target Converse-Labarre efficiency is 0.8. Neglect negative skin friction and cap bearing.

Group efficiency: Converse–Labarre, η = 1 − θ[(n − 1)m + (m − 1)n]/(90mn), with θ = arctan(d/s) in degrees, m rows and n columns.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_req_m` | 1.81171 | m | ±2 % |

---
### PG-707-8c994e0e27c6

- Template: `PG-707`; family: `pilegroup_v03.required_spacing`
- Source: dual_implementation

**Problem**

Spacing is to be set so η comes to exactly 0.76. A 3-by-2 group of 0.4 m diameter piles has its spacing left to be set by the target efficiency below.

Find the necessary pile spacing s_req_m in m. Neglect negative skin friction and cap bearing.

Group efficiency: Converse–Labarre, η = 1 − θ[(n − 1)m + (m − 1)n]/(90mn), with θ = arctan(d/s) in degrees, m rows and n columns.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_req_m` | 1.19448 | m | ±2 % |

---
### PG-707-c75f5d5d873a

- Template: `PG-707`; family: `pilegroup_v03.required_spacing`
- Source: dual_implementation

**Problem**

Report the required center-to-center spacing s_req_m, in m for the group below.

The cap will carry 2 rows and 3 columns of 0.4 m diameter piles; the spacing is still open. The required efficiency, η, is 0.83. Neglect negative skin friction and cap bearing.

Group efficiency: Converse–Labarre, η = 1 − θ[(n − 1)m + (m − 1)n]/(90mn), with θ = arctan(d/s) in degrees, m rows and n columns.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_req_m` | 1.71696 | m | ±2 % |

---
### PG-707-d8d20daca78a

- Template: `PG-707`; family: `pilegroup_v03.required_spacing`
- Source: dual_implementation

**Problem**

The target Converse-Labarre efficiency is 0.79. The cap will carry 3 rows and 2 columns of 0.45 m diameter piles; the spacing is still open.

Find in m, the required spacing s_req_m. Neglect negative skin friction and cap bearing.

Group efficiency: Converse–Labarre, η = 1 − θ[(n − 1)m + (m − 1)n]/(90mn), with θ = arctan(d/s) in degrees, m rows and n columns.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_req_m` | 1.54891 | m | ±2 % |

---
### PG-707-fa6bb5609de8

- Template: `PG-707`; family: `pilegroup_v03.required_spacing`
- Source: dual_implementation

**Problem**

Report the required center-to-center spacing s_req_m, in m for the group below.

A group of 4 rows by 4 columns of piles, each 0.45 m in diameter, is to be spaced for a target efficiency. Spacing is to be set so η comes to exactly 0.73. Neglect negative skin friction and cap bearing.

Group efficiency: Converse–Labarre, η = 1 − θ[(n − 1)m + (m − 1)n]/(90mn), with θ = arctan(d/s) in degrees, m rows and n columns.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_req_m` | 1.54891 | m | ±2 % |

---
### PG-708-0d951d7211a4

- Template: `PG-708`; family: `pilegroup_v03.meyerhof_verdict`
- Source: dual_implementation

**Problem**

The sand is silty sand, corrected blow count N' = 28. The allowable settlement is 0.6 in. Dimensions: 11 ft width, 29 ft embedment; loading: 5 ksf net pressure.

Find s_in, the settlement in inches, and the pass-or-fail verdict for the allowable. Neglect negative skin friction and cap bearing.

Take the group settlement from Meyerhof's (1976) relation for sand: s = c·p_f·√B·I/N′, with s in inches, p_f the net pressure in ksf, B the group width in ft, c = 1 for clean sand and 2 for silty sand, and I = 1 − D/(8B), not less than 0.5, where D is the full embedment depth.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_in` | 0.794159 | in | ±2 % |
| `verdict` | `not adequate` | - | exact match |

---
### PG-708-37d7bbe9578d

- Template: `PG-708`; family: `pilegroup_v03.meyerhof_verdict`
- Source: dual_implementation

**Problem**

The group's footprint measures 19.5 ft across and its piles reach 20 ft below grade, loaded to 5.25 ksf net.

The clean sand bearing the group shows N' = 18. The allowable settlement is 0.95 in.

Quantify the group settlement s_in (in), and the verdict — whether it stays within the allowable. Neglect negative skin friction and cap bearing.

Take the group settlement from Meyerhof's (1976) relation for sand: s = c·p_f·√B·I/N′, with s in inches, p_f the net pressure in ksf, B the group width in ft, c = 1 for clean sand and 2 for silty sand, and I = 1 − D/(8B), not less than 0.5, where D is the full embedment depth.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_in` | 1.12284 | in | ±2 % |
| `verdict` | `not adequate` | - | exact match |

---
### PG-708-4849dcbd4583

- Template: `PG-708`; family: `pilegroup_v03.meyerhof_verdict`
- Source: dual_implementation

**Problem**

Report the settlement verdict — adequate or not — plus s_in, in inches for the group below.

The group's footprint measures 12 ft across and its piles reach 21 ft below grade, loaded to 4.25 ksf net. Average corrected SPT N' is 15 in the silty sand below the group. The tolerable settlement is 1.76 in. Neglect negative skin friction and cap bearing.

Take the group settlement from Meyerhof's (1976) relation for sand: s = c·p_f·√B·I/N′, with s in inches, p_f the net pressure in ksf, B the group width in ft, c = 1 for clean sand and 2 for silty sand, and I = 1 − D/(8B), not less than 0.5, where D is the full embedment depth.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_in` | 1.53359 | in | ±2 % |
| `verdict` | `adequate` | - | exact match |

---
### PG-708-5c819ef13cc1

- Template: `PG-708`; family: `pilegroup_v03.meyerhof_verdict`
- Source: dual_implementation

**Problem**

Report s_in, the settlement in inches, and the pass-or-fail verdict for the allowable for the group below.

Dimensions: 16 ft width, 38 ft embedment; loading: 3.25 ksf net pressure. The sand is silty sand, corrected blow count N' = 30. 0.52 in is the allowable settlement. Neglect negative skin friction and cap bearing.

Take the group settlement from Meyerhof's (1976) relation for sand: s = c·p_f·√B·I/N′, with s in inches, p_f the net pressure in ksf, B the group width in ft, c = 1 for clean sand and 2 for silty sand, and I = 1 − D/(8B), not less than 0.5, where D is the full embedment depth.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_in` | 0.609375 | in | ±2 % |
| `verdict` | `not adequate` | - | exact match |

---
### PG-708-5e032d459e54

- Template: `PG-708`; family: `pilegroup_v03.meyerhof_verdict`
- Source: dual_implementation

**Problem**

The group's footprint measures 16 ft across and its piles reach 28 ft below grade, loaded to 5 ksf net.

The clean sand bearing the group shows N' = 19. A settlement limit of 0.95 in applies.

Quantify a settlement s_in (in units of inches) and the verdict it produces. Neglect negative skin friction and cap bearing.

Take the group settlement from Meyerhof's (1976) relation for sand: s = c·p_f·√B·I/N′, with s in inches, p_f the net pressure in ksf, B the group width in ft, c = 1 for clean sand and 2 for silty sand, and I = 1 − D/(8B), not less than 0.5, where D is the full embedment depth.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_in` | 0.822368 | in | ±2 % |
| `verdict` | `adequate` | - | exact match |

---
### PG-708-9399271502df

- Template: `PG-708`; family: `pilegroup_v03.meyerhof_verdict`
- Source: dual_implementation

**Problem**

Report a settlement s_in (in units of inches) and the verdict it produces for the group below.

Dimensions: 12.5 ft width, 47 ft embedment; loading: 3.75 ksf net pressure. Below the toes the deposit is clean sand, with N' averaging 15. The allowable settlement is 0.59 in. Neglect negative skin friction and cap bearing.

Take the group settlement from Meyerhof's (1976) relation for sand: s = c·p_f·√B·I/N′, with s in inches, p_f the net pressure in ksf, B the group width in ft, c = 1 for clean sand and 2 for silty sand, and I = 1 − D/(8B), not less than 0.5, where D is the full embedment depth.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_in` | 0.468458 | in | ±2 % |
| `verdict` | `adequate` | - | exact match |

---
### PG-708-97d7283c5e48

- Template: `PG-708`; family: `pilegroup_v03.meyerhof_verdict`
- Source: dual_implementation

**Problem**

Below the toes the deposit is clean sand, with N' averaging 26. The allowable settlement is 0.51 in. The pile group's plan width is 13.5 ft, embedded 21 ft, under a net design pressure of 5.25 ksf.

Find the settlement verdict — adequate or not — plus s_in, in inches. Neglect negative skin friction and cap bearing.

Take the group settlement from Meyerhof's (1976) relation for sand: s = c·p_f·√B·I/N′, with s in inches, p_f the net pressure in ksf, B the group width in ft, c = 1 for clean sand and 2 for silty sand, and I = 1 − D/(8B), not less than 0.5, where D is the full embedment depth.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_in` | 0.597652 | in | ±2 % |
| `verdict` | `not adequate` | - | exact match |

---
### PG-708-9eed2c3d73b8

- Template: `PG-708`; family: `pilegroup_v03.meyerhof_verdict`
- Source: dual_implementation

**Problem**

Below the toes the deposit is clean sand, with N' averaging 18. Settlement must not exceed 0.62 in. Net pressure on the group is 2.5 ksf; width is 20 ft and embedment is 21 ft.

Find the settlement verdict — adequate or not — plus s_in, in inches. Neglect negative skin friction and cap bearing.

Take the group settlement from Meyerhof's (1976) relation for sand: s = c·p_f·√B·I/N′, with s in inches, p_f the net pressure in ksf, B the group width in ft, c = 1 for clean sand and 2 for silty sand, and I = 1 − D/(8B), not less than 0.5, where D is the full embedment depth.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_in` | 0.539607 | in | ±2 % |
| `verdict` | `adequate` | - | exact match |

---
### PG-708-dc4898502f19

- Template: `PG-708`; family: `pilegroup_v03.meyerhof_verdict`
- Source: dual_implementation

**Problem**

Group width B = 9 ft, embedment D = 40 ft, net pressure p_f = 6 ksf.

N' averages 38 in the clean sand bearing stratum. A settlement limit of 0.33 in applies.

Evaluate in inches, the settlement s_in, and whether it passes the allowable — the verdict. Neglect negative skin friction and cap bearing.

Take the group settlement from Meyerhof's (1976) relation for sand: s = c·p_f·√B·I/N′, with s in inches, p_f the net pressure in ksf, B the group width in ft, c = 1 for clean sand and 2 for silty sand, and I = 1 − D/(8B), not less than 0.5, where D is the full embedment depth.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_in` | 0.236842 | in | ±2 % |
| `verdict` | `adequate` | - | exact match |

---
### T4P-PG-01-02418a05284c

- Template: `T4P-PG-01`; family: `v04_public.pile_group.block_two_spacings`
- Source: dual_implementation

**Problem**

Under the cap stand 3 rows of 3 piles, 18 m in length and 0.3 m wide. The designer weighs a centre-to-centre spacing of 0.75 m (2.5 d) against 1.05 m (3.5 d), the same both ways. The deposit is soft normally consolidated clay (γ_sat = 17.6 kN/m³) with s_u equal to 0.25 times the vertical effective stress. Pore water is hydrostatic from the surface downward; γ_w = 9.81 kN/m³. The cap underside and the pile heads are at ground level. The cap is 0.9 m thick, cast in concrete of unit weight 25 kN/m³. Report a gross capacity, with no deduction for the weight of the cap.

Block analysis rules for this office. Plan: block plan B_g = L_g measured across the outer faces of the piles. Sides: unit side resistance equal to the average s_u over the pile length. Base: q_bL = 5 s_u (1 + 0.2 B_g/L_g)(1 + L/(12 B_g)) with no upper limit, where L is the pile length, and the base s_u at a depth B_g/3 below the pile toes. Water: γ_w = 9.81 kN/m³. Report Q_block_s2 (tighter grid) and Q_block_s3 (looser grid): the limit load of the pile block, kN. Neglect negative skin friction and cap bearing.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `Q_block_s2` | 3562.57 | kN | ±2 % |
| `Q_block_s3` | 5084.94 | kN | ±2 % |

---
### T4P-PG-01-0df48f3e61a2

- Template: `T4P-PG-01`; family: `v04_public.pile_group.block_two_spacings`
- Source: dual_implementation

**Problem**

Drawings show the cap 0.9 m thick in concrete weighing 25 kN/m³. Quote it as a gross capacity, with no deduction for the weight of the cap. Square pattern, 3 x 3 piles; every pile is 17 m long with diameter 0.45 m. Option one puts neighbouring piles 1.125 m apart (2.5 diameters); option two opens that to 1.8 m (4 diameters), in each case on a square grid.
The deposit is medium stiff normally consolidated clay (γ_sat = 19.2 kN/m³) with s_u equal to 0.25 times the vertical effective stress. The site is flat and the groundwater level coincides with it (γ_w = 9.81 kN/m³). The heads finish at ground level, so the full length is embedded.

Neglect negative skin friction and cap bearing. Treat the group as a block: block plan B_g = L_g measured across the outer faces of the piles, unit side resistance equal to the average s_u over the pile length, and q_bL = 5 s_u (1 + 0.2 B_g/L_g)(1 + L/(12 B_g)) with no upper limit, with the base s_u at a depth B_g/3 below the pile toes and L the pile length; γ_w = 9.81 kN/m³. Compute the two block capacities, in kN, labelled Q_block_s2 (smaller spacing) and Q_block_s3 (larger spacing).

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `Q_block_s2` | 6465.84 | kN | ±2 % |
| `Q_block_s3` | 11217.6 | kN | ±2 % |

---
### T4P-PG-01-1f65d33b567c

- Template: `T4P-PG-01`; family: `v04_public.pile_group.block_two_spacings`
- Source: dual_implementation

**Problem**

Piles 0.5 m in diameter and 8 m long are set out 3 to a side in a square. Check the group twice: once with the piles 1.25 m apart (2.5 diameters), once 2 m apart (4 diameters). Floating piles: the soft clay (normally consolidated, 16.2 kN/m³ saturated) continues far below them, its s_u being 0.28 of the effective overburden. Water rises to the ground surface in every borehole; γ_w = 9.81 kN/m³. No part of any pile stands above the ground. The reinforced concrete cap (24 kN/m³) will be 0.9 m deep. What is wanted is the gross capacity, with no deduction for the weight of the cap.

Treat the group as a block: block plan B_g = L_g measured across the outer faces of the piles, unit side resistance equal to the average s_u over the pile length, and q_bL = 5 s_u (1 + 0.2 B_g/L_g)(1 + L/(12 B_g)) with no upper limit, with the base s_u at a depth B_g/3 below the pile toes and L the pile length; γ_w = 9.81 kN/m³. Report Q_block_s2 and Q_block_s3, the block limit capacity in kN at the closer and at the wider spacing. Neglect negative skin friction and cap bearing.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `Q_block_s2` | 1749.84 | kN | ±2 % |
| `Q_block_s3` | 3401.72 | kN | ±2 % |

---
### T4P-PG-01-5720cfc11a09

- Template: `T4P-PG-01`; family: `v04_public.pile_group.block_two_spacings`
- Source: dual_implementation

**Problem**

Ground conditions: a thick soft clay with γ_sat 17 kN/m³, never preloaded, whose strength grows with depth as 0.25 σ'_v. Water rises to the ground surface in every borehole; γ_w = 9.81 kN/m³. The cap underside and the pile heads are at ground level.

Pile length 11 m, pile diameter 0.55 m, layout 4 x 4 in plan. Spacing, both directions: either 2.5 d = 1.375 m or 4 d = 2.2 m. Drawings show the cap 1.4 m thick in concrete weighing 25 kN/m³. What is wanted is the gross capacity, with no deduction for the weight of the cap. Block analysis rules for this office. Plan: block plan B_g = L_g measured across the outer faces of the piles. Sides: unit side resistance equal to the average s_u over the pile length. Base: q_bL = 5 s_u (1 + 0.2 B_g/L_g)(1 + L/(12 B_g)) with no upper limit, where L is the pile length, and the base s_u at a depth B_g/3 below the pile toes. Water: γ_w = 9.81 kN/m³.

Determine Q_block_s2 and Q_block_s3, the block limit capacity in kN at the closer and at the wider spacing. Neglect negative skin friction and cap bearing.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `Q_block_s2` | 5574.19 | kN | ±2 % |
| `Q_block_s3` | 11435.2 | kN | ±2 % |

---
### T4P-PG-01-909a8e0ac944

- Template: `T4P-PG-01`; family: `v04_public.pile_group.block_two_spacings`
- Source: dual_implementation

**Problem**

Piles 0.4 m in diameter and 11 m long are set out 4 to a side in a square. Two layouts are compared, the piles at 3 diameters (1.2 m) or at 4 diameters (1.6 m) centre to centre in both directions. Soil: medium stiff clay, normally consolidated, γ_sat 19.6 kN/m³, strength ratio s_u/σ'_v = 0.32; the piles do not reach a firmer layer. Water rises to the ground surface in every borehole; γ_w = 9.81 kN/m³. The piles start at the ground surface. Drawings show the cap 1 m thick in concrete weighing 23.5 kN/m³. Give the gross capacity, with no deduction for the weight of the cap.

q_bL = 5 s_u (1 + 0.2 B_g/L_g)(1 + L/(12 B_g)) with no upper limit gives the base term (L is the pile length), read with the base s_u at a depth B_g/3 below the pile toes; the sides carry a unit side resistance equal to the average s_u over the pile length; the block plan B_g = L_g measured across the outer faces of the piles. γ_w = 9.81 kN/m³. Report how much the block can carry at its limit under each layout: Q_block_s2 when the piles are closer, Q_block_s3 when they are wider apart, both in kN. Neglect negative skin friction and cap bearing.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `Q_block_s2` | 7591.82 | kN | ±2 % |
| `Q_block_s3` | 11555.1 | kN | ±2 % |

---
### T4P-PG-01-be4b2ee3d60e

- Template: `T4P-PG-01`; family: `v04_public.pile_group.block_two_spacings`
- Source: dual_implementation

**Problem**

No firm stratum lies within reach: the toes end in the same medium stiff clay, normally consolidated, saturated unit weight 17.4 kN/m³, s_u/σ'_v of 0.26. The clay is saturated from the surface down, the phreatic level being at grade; use γ_w = 9.81 kN/m³. The cap underside and the pile heads are at ground level.

The foundation uses 4 x 4 piles of diameter 0.55 m, each 18 m long. Spacing, both directions: either 3 d = 1.65 m or 4 d = 2.2 m. Cap thickness 1.3 m; concrete unit weight 24 kN/m³. The capacity asked for is the gross capacity, with no deduction for the weight of the cap. Block analysis rules for this office. Plan: block plan B_g = L_g measured across the outer faces of the piles. Sides: unit side resistance equal to the average s_u over the pile length. Base: q_bL = 5 s_u (1 + 0.2 B_g/L_g)(1 + L/(12 B_g)) with no upper limit, where L is the pile length, and the base s_u at a depth B_g/3 below the pile toes. Water: γ_w = 9.81 kN/m³.

Determine Q_block_s2 (tighter grid) and Q_block_s3 (looser grid): the limit load of the pile block, kN. Neglect negative skin friction and cap bearing.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `Q_block_s2` | 16074.3 | kN | ±2 % |
| `Q_block_s3` | 24069.9 | kN | ±2 % |

---
### T4P-PG-01-c0e1455c0143

- Template: `T4P-PG-01`; family: `v04_public.pile_group.block_two_spacings`
- Source: dual_implementation

**Problem**

The piles float in medium stiff normally consolidated clay, γ_sat = 18.5 kN/m³, whose undrained strength is s_u = 0.26 σ'_v at every depth. The site is flat and the groundwater level coincides with it (γ_w = 9.81 kN/m³). The cap underside and the pile heads are at ground level.

Square pattern, 4 x 4 piles; every pile is 12 m long with diameter 0.4 m. Option one puts neighbouring piles 1 m apart (2.5 diameters); option two opens that to 1.6 m (4 diameters), in each case on a square grid. Cap thickness 1.1 m; concrete unit weight 25 kN/m³. Report a gross capacity, with no deduction for the weight of the cap. For the block take the block plan B_g = L_g measured across the outer faces of the piles; take a unit side resistance equal to the average s_u over the pile length; for the base use q_bL = 5 s_u (1 + 0.2 B_g/L_g)(1 + L/(12 B_g)) with no upper limit, L being the pile length, with the base s_u at a depth B_g/3 below the pile toes. Take γ_w = 9.81 kN/m³.

Determine the block limit capacity (kN) at each spacing, Q_block_s2 for the closer and Q_block_s3 for the wider. Neglect negative skin friction and cap bearing.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `Q_block_s2` | 4875.89 | kN | ±2 % |
| `Q_block_s3` | 9385.95 | kN | ±2 % |

---
### T4P-PG-01-cc8912055974

- Template: `T4P-PG-01`; family: `v04_public.pile_group.block_two_spacings`
- Source: dual_implementation

**Problem**

Wanted: the limit resistance of the group acting as a block, Q_block_s2 and Q_block_s3 in kN for the first and second spacing.

The deposit is soft normally consolidated clay (γ_sat = 15.9 kN/m³) with s_u equal to 0.24 times the vertical effective stress. Pore water is hydrostatic from the surface downward; γ_w = 9.81 kN/m³. Treat the pile heads as level with the ground surface. 9 bored piles, arranged 3 by 3, measure 0.35 m across and reach 13 m down. Check the group twice: once with the piles 1.05 m apart (3 diameters), once 1.225 m apart (3.5 diameters). Drawings show the cap 0.9 m thick in concrete weighing 24 kN/m³. Quote it as a gross capacity, with no deduction for the weight of the cap.

Assume the whole group fails as one block. Its block plan B_g = L_g measured across the outer faces of the piles; its unit side resistance equal to the average s_u over the pile length; q_bL = 5 s_u (1 + 0.2 B_g/L_g)(1 + L/(12 B_g)) with no upper limit (pile length L) governs the base, using the base s_u at a depth B_g/3 below the pile toes; γ_w = 9.81 kN/m³. Neglect negative skin friction and cap bearing.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `Q_block_s2` | 2259.25 | kN | ±2 % |
| `Q_block_s3` | 2711.87 | kN | ±2 % |

---
### T4P-PG-01-d2cde12a15a1

- Template: `T4P-PG-01`; family: `v04_public.pile_group.block_two_spacings`
- Source: dual_implementation

**Problem**

For the record, the cap depth is 1.3 m and the concrete 25 kN/m³. Quote it as a gross capacity, with no deduction for the weight of the cap. The foundation uses 4 x 4 piles of diameter 0.5 m, each 18 m long. Spacing, both directions: either 2.5 d = 1.25 m or 4 d = 2 m.
Floating piles: the soft clay (normally consolidated, 16.3 kN/m³ saturated) continues far below them, its s_u being 0.25 of the effective overburden. Groundwater stands at ground level (γ_w = 9.81 kN/m³). The heads finish at ground level, so the full length is embedded.

Neglect negative skin friction and cap bearing. Treat the group as a block: block plan B_g = L_g measured across the outer faces of the piles, unit side resistance equal to the average s_u over the pile length, and q_bL = 5 s_u (1 + 0.2 B_g/L_g)(1 + L/(12 B_g)) with no upper limit, with the base s_u at a depth B_g/3 below the pile toes and L the pile length; γ_w = 9.81 kN/m³. Compute two capacities in kN: Q_block_s2 (closer spacing) and Q_block_s3 (wider spacing), each the limit capacity of the block.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `Q_block_s2` | 9087.57 | kN | ±2 % |
| `Q_block_s3` | 17042.7 | kN | ±2 % |

---
### T4P-PG-02-17693b0d015c

- Template: `T4P-PG-02`; family: `v04_public.pile_group.rigid_cap_layouts`
- Source: dual_implementation

**Problem**

Wanted: for the 2 x 2 group the worst pile load Q_max_layout_a, for the 3 x 3 group Q_max_layout_b (both kN), and the pile count n_piles_required of the first trial that passes.

Through its rigid cap the group must resist 17160 kN of vertical load while 11330 kN·m of moment acts about one axis. With piles of 1.1 m diameter and 26 m length set 4.4 m apart (4 d) both ways, the allowable load per pile is 950 kN and tension is not permitted.

Assume a rigid cap, pile load Q_i = V/n + M x_i/Σx_j², with x_i measured from the group centroid in the direction the moment acts; the trial layouts are square, 2 x 2, 3 x 3, 4 x 4 or 5 x 5, all at the stated spacing, and a layout works when no pile exceeds the allowable load and none is in tension. Neglect negative skin friction and cap bearing.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `Q_max_layout_a` | 5577.5 | kN | ±1 % |
| `Q_max_layout_b` | 2335.83 | kN | ±1 % |
| `n_piles_required` | 25 | piles | ±1 % |

---
### T4P-PG-02-1d057deb8fc4

- Template: `T4P-PG-02`; family: `v04_public.pile_group.rigid_cap_layouts`
- Source: dual_implementation

**Problem**



Through its rigid cap the group must resist 3930 kN of vertical load while 4400 kN·m of moment acts about one axis. Drilled shafts 0.8 m wide reach 22 m deep. None may be pulled, and none may be pushed beyond 1150 kN; centres sit 2.8 m apart, 3.5 shaft diameters. Take a rigid cap, pile load Q_i = V/n + M x_i/Σx_j², x_i measured from the group centroid in the direction the moment acts. The trial layouts are square, 2 x 2, 3 x 3, 4 x 4 or 5 x 5, all at the stated spacing; a layout works when no pile exceeds the allowable load and none is in tension.

Determine the largest pile load (kN) for the 2 x 2 layout (Q_max_layout_a) and for the 3 x 3 layout (Q_max_layout_b), then n_piles_required, the pile count of the smallest working trial layout. Neglect negative skin friction and cap bearing.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `Q_max_layout_a` | 1768.21 | kN | ±1 % |
| `Q_max_layout_b` | 698.571 | kN | ±1 % |
| `n_piles_required` | 9 | piles | ±1 % |

---
### T4P-PG-02-644b9c70bc6f

- Template: `T4P-PG-02`; family: `v04_public.pile_group.rigid_cap_layouts`
- Source: dual_implementation

**Problem**



Through its rigid cap the group must resist 970 kN of vertical load while 1280 kN·m of moment acts about one axis. The bored piles are 1.1 m in diameter and 18 m long; each may carry at most 600 kN in compression and none may be in tension. Every layout spaces them at 3 diameters (3.3 m) both ways. The trial layouts are square, 2 x 2, 3 x 3, 4 x 4 or 5 x 5, all at the stated spacing. Use a rigid cap, pile load Q_i = V/n + M x_i/Σx_j² (x_i measured from the group centroid in the direction the moment acts); a layout works when no pile exceeds the allowable load and none is in tension.

Determine for the 2 x 2 group the worst pile load Q_max_layout_a, for the 3 x 3 group Q_max_layout_b (both kN), and the pile count n_piles_required of the first trial that passes. Neglect negative skin friction and cap bearing.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `Q_max_layout_a` | 436.439 | kN | ±1 % |
| `Q_max_layout_b` | 172.424 | kN | ±1 % |
| `n_piles_required` | 4 | piles | ±1 % |

---
### T4P-PG-02-9a5646f5ba00

- Template: `T4P-PG-02`; family: `v04_public.pile_group.rigid_cap_layouts`
- Source: dual_implementation

**Problem**

Through its rigid cap the group must resist 5530 kN of vertical load while 4150 kN·m of moment acts about one axis. Drilled shafts 1.2 m wide reach 30 m deep. None may be pulled, and none may be pushed beyond 1200 kN; centres sit 3 m apart, 2.5 shaft diameters.

Here a layout works when no pile exceeds the allowable load and none is in tension. Model a rigid cap, pile load Q_i = V/n + M x_i/Σx_j², with x_i measured from the group centroid in the direction the moment acts; the trial layouts are square, 2 x 2, 3 x 3, 4 x 4 or 5 x 5, all at the stated spacing. Report three values: Q_max_layout_a (kN, 2 x 2), Q_max_layout_b (kN, 3 x 3), each the most heavily loaded pile, and n_piles_required for the smallest square trial layout that works. Neglect negative skin friction and cap bearing.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `Q_max_layout_a` | 2074.17 | kN | ±1 % |
| `Q_max_layout_b` | 845 | kN | ±1 % |
| `n_piles_required` | 9 | piles | ±1 % |

---
### T4P-PG-02-9d6fa6ed9be2

- Template: `T4P-PG-02`; family: `v04_public.pile_group.rigid_cap_layouts`
- Source: dual_implementation

**Problem**

Wind on the tower adds 2280 kN·m of moment, never in two directions at once, to the 3800 kN that the rigid cap carries vertically. Each pile (35 m long, 0.6 m across) is good for 900 kN in compression and cannot take tension; the spacing is 2.4 m, that is 4 diameters, each way.

Take a rigid cap, pile load Q_i = V/n + M x_i/Σx_j², x_i measured from the group centroid in the direction the moment acts. The trial layouts are square, 2 x 2, 3 x 3, 4 x 4 or 5 x 5, all at the stated spacing; a layout works when no pile exceeds the allowable load and none is in tension. Report the peak pile force under the four-pile option, Q_max_layout_a, and under the nine-pile option, Q_max_layout_b, in kN, plus n_piles_required, how many piles the leanest acceptable square layout uses. Neglect negative skin friction and cap bearing.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `Q_max_layout_a` | 1425 | kN | ±1 % |
| `Q_max_layout_b` | 580.556 | kN | ±1 % |
| `n_piles_required` | 9 | piles | ±1 % |

---
### T4P-PG-02-aa63c5bf68cd

- Template: `T4P-PG-02`; family: `v04_public.pile_group.rigid_cap_layouts`
- Source: dual_implementation

**Problem**

Each pile (32 m long, 0.8 m across) is good for 950 kN in compression and cannot take tension; the spacing is 2 m, that is 2.5 diameters, each way. Wind on the tower adds 3680 kN·m of moment, never in two directions at once, to the 18380 kN that the rigid cap carries vertically.


Neglect negative skin friction and cap bearing. Distribute the loads as for a rigid cap, pile load Q_i = V/n + M x_i/Σx_j², x_i measured from the group centroid in the direction the moment acts. Note that a layout works when no pile exceeds the allowable load and none is in tension. The trial layouts are square, 2 x 2, 3 x 3, 4 x 4 or 5 x 5, all at the stated spacing. Compute the peak pile force under the four-pile option, Q_max_layout_a, and under the nine-pile option, Q_max_layout_b, in kN, plus n_piles_required, how many piles the leanest acceptable square layout uses.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `Q_max_layout_a` | 5515 | kN | ±1 % |
| `Q_max_layout_b` | 2348.89 | kN | ±1 % |
| `n_piles_required` | 25 | piles | ±1 % |

---
### T4P-PG-02-ce310d99e6ea

- Template: `T4P-PG-02`; family: `v04_public.pile_group.rigid_cap_layouts`
- Source: dual_implementation

**Problem**

Wanted: for the 2 x 2 group the worst pile load Q_max_layout_a, for the 3 x 3 group Q_max_layout_b (both kN), and the pile count n_piles_required of the first trial that passes.

Through its rigid cap the group must resist 21600 kN of vertical load while 10370 kN·m of moment acts about one axis. Each pile (28 m long, 0.8 m across) is good for 1950 kN in compression and cannot take tension; the spacing is 3.2 m, that is 4 diameters, each way.

The trial layouts are square, 2 x 2, 3 x 3, 4 x 4 or 5 x 5, all at the stated spacing. Use a rigid cap, pile load Q_i = V/n + M x_i/Σx_j² (x_i measured from the group centroid in the direction the moment acts); a layout works when no pile exceeds the allowable load and none is in tension. Neglect negative skin friction and cap bearing.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `Q_max_layout_a` | 7020.31 | kN | ±1 % |
| `Q_max_layout_b` | 2940.1 | kN | ±1 % |
| `n_piles_required` | 16 | piles | ±1 % |

---
### T4P-PG-02-e6eb29d05f89

- Template: `T4P-PG-02`; family: `v04_public.pile_group.rigid_cap_layouts`
- Source: dual_implementation

**Problem**

Whatever the layout, adjacent piles stand 4.2 m apart (3.5 d); each pile, 1.2 m in diameter and 24 m long, is rated 750 kN in compression and nothing in tension. Load case for the pier footing: 12350 kN axial, 10370 kN·m bending about one horizontal axis; the thick cap behaves rigidly.


Neglect negative skin friction and cap bearing. The trial layouts are square, 2 x 2, 3 x 3, 4 x 4 or 5 x 5, all at the stated spacing. Use a rigid cap, pile load Q_i = V/n + M x_i/Σx_j² (x_i measured from the group centroid in the direction the moment acts); a layout works when no pile exceeds the allowable load and none is in tension. Compute which square layout to build, as n_piles_required, after the maximum pile loads in kN of the four-pile and nine-pile trials, Q_max_layout_a and Q_max_layout_b.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `Q_max_layout_a` | 4322.02 | kN | ±1 % |
| `Q_max_layout_b` | 1783.73 | kN | ±1 % |
| `n_piles_required` | 25 | piles | ±1 % |

---
### T4P-PG-02-fcee86dec881

- Template: `T4P-PG-02`; family: `v04_public.pile_group.rigid_cap_layouts`
- Source: dual_implementation

**Problem**

Wanted: three values: Q_max_layout_a (kN, 2 x 2), Q_max_layout_b (kN, 3 x 3), each the most heavily loaded pile, and n_piles_required for the smallest square trial layout that works.

Through its rigid cap the group must resist 2910 kN of vertical load while 2140 kN·m of moment acts about one axis. Piles: diameter 0.7 m, length 27 m, allowable compressive load 650 kN, no tension allowed, centre-to-centre spacing 2.1 m (3 d) in both directions.

Rules: rigid cap, pile load Q_i = V/n + M x_i/Σx_j²; x_i measured from the group centroid in the direction the moment acts. Of the candidates, trial layouts are square, 2 x 2, 3 x 3, 4 x 4 or 5 x 5, all at the stated spacing. Finally, a layout works when no pile exceeds the allowable load and none is in tension. Neglect negative skin friction and cap bearing.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `Q_max_layout_a` | 1237.02 | kN | ±1 % |
| `Q_max_layout_b` | 493.175 | kN | ±1 % |
| `n_piles_required` | 9 | piles | ±1 % |

---
### T4P-PG-03-383320765260

- Template: `T4P-PG-03`; family: `v04_public.pile_group.piled_raft`
- Source: dual_implementation

**Problem**

Take I = 0.8 for the cap. The single-pile ultimate capacity is 2250 kN. An apartment block of 78 MN stands on a concrete raft, 17 m wide and 25.5 m long, poured onto the clay. k_p = 2750 kN/mm describes the 0.75 m piles, 13 m long, placed 2.175 m apart each way below the entire cap; use r_m = 21.5 m for them.
Stiff clay: s_u = 79 kPa at foundation level plus 4.8 kPa/m with depth, G = 240 s_u, ν = 0.15.

Neglect negative skin friction. Combine cap and piles by the Randolph (1983) piled-raft relations with α_rp = ln(2r_m/d_r)/ln(2r_m/d), d the pile diameter (the same as ln(r_m/r_r)/ln(r_m/r_0) with r_0 = d/2 and r_r = d_r/2). First, the cap acting alone has stiffness k_r = 2G√(BL)/(I(1 − ν)) (G read at the depth B(1 − 0.5 B/L) below the cap underside; G = (G/s_u) × s_u at that depth). Then each pile is given an s × s element of cap, of equal-area diameter d_r. Quote stiffnesses in kN/mm and settlement in mm. Note that k_p is the stiffness of the whole pile group without the cap, not of one pile. Compute the cap stiffness k_raft, the interaction factor alpha_rp, the combined stiffness k_piled_raft, the cap's load fraction cap_share and the average settlement w_avg.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `k_raft` | 1960.57 | kN/mm | ±2 % |
| `alpha_rp` | 0.707205 | - | ±2 % |
| `k_piled_raft` | 3011.22 | kN/mm | ±2 % |
| `cap_share` | 0.296279 | - | ±2 % |
| `w_avg` | 25.9031 | mm | ±2 % |

---
### T4P-PG-03-5cada111ac63

- Template: `T4P-PG-03`; family: `v04_public.pile_group.piled_raft`
- Source: dual_implementation

**Problem**

Below the raft the stiff clay starts at s_u = 70 kPa and strengthens at 7.4 kPa/m. Its modulus ratio G/s_u is 260; Poisson's ratio is 0.2.

Foundation plan 12 m x 18 m: a cap in full contact with the clay, total load 17.3 MN. k_p = 2750 kN/mm describes the 0.55 m piles, 11 m long, placed 2.145 m apart each way below the entire cap; use r_m = 16.1 m for them. Use I = 0.85. Static load testing showed 1380 kN as the ultimate load of a single pile. Use the Randolph (1983) piled-raft relations with α_rp = ln(2r_m/d_r)/ln(2r_m/d), d the pile diameter (the same as ln(r_m/r_r)/ln(r_m/r_0) with r_0 = d/2 and r_r = d_r/2): the cap acting alone has stiffness k_r = 2G√(BL)/(I(1 − ν)), with G read at the depth B(1 − 0.5 B/L) below the cap underside and G = (G/s_u) × s_u at that depth; each pile is given an s × s element of cap, of equal-area diameter d_r. Give stiffnesses in kN/mm and settlement in mm. Note that k_p is the stiffness of the whole pile group without the cap, not of one pile.

Determine five values: k_raft, alpha_rp, k_piled_raft, cap_share (share of the total load on the cap) and w_avg (average settlement). Neglect negative skin friction.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `k_raft` | 1452.06 | kN/mm | ±2 % |
| `alpha_rp` | 0.635914 | - | ±2 % |
| `k_piled_raft` | 2994.74 | kN/mm | ±2 % |
| `cap_share` | 0.224462 | - | ±2 % |
| `w_avg` | 5.77679 | mm | ±2 % |

---
### T4P-PG-03-791c3e7a84c2

- Template: `T4P-PG-03`; family: `v04_public.pile_group.piled_raft`
- Source: dual_implementation

**Problem**

A raft 29 m by 72.5 m in plan, cast directly on the ground, carries 210.2 MN in total. Under it, bored piles 0.45 m in diameter and 24 m long sit on a square grid at 1.44 m over the whole plan; a group analysis gives the piles alone a stiffness k_p = 12800 kN/mm, and their radius of influence is r_m = 34.4 m. Undrained strength rises linearly from 69 kPa at the cap underside by 7.6 kPa per metre of depth; the clay's G/s_u is 290 and its Poisson's ratio 0.1. The rectangle's influence factor is 0.85, and a lone pile would carry 3080 kN at failure.

Combine cap and piles by the Randolph (1983) piled-raft relations with α_rp = ln(2r_m/d_r)/ln(2r_m/d), d the pile diameter (the same as ln(r_m/r_r)/ln(r_m/r_0) with r_0 = d/2 and r_r = d_r/2). First, the cap acting alone has stiffness k_r = 2G√(BL)/(I(1 − ν)) (G read at the depth B(1 − 0.5 B/L) below the cap underside; G = (G/s_u) × s_u at that depth). Then each pile is given an s × s element of cap, of equal-area diameter d_r. Quote stiffnesses in kN/mm and settlement in mm. Note that k_p is the stiffness of the whole pile group without the cap, not of one pile. Report five values: k_raft, alpha_rp, k_piled_raft, cap_share (share of the total load on the cap) and w_avg (average settlement). Neglect negative skin friction.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `k_raft` | 8528.4 | kN/mm | ±2 % |
| `alpha_rp` | 0.74473 | - | ±2 % |
| `k_piled_raft` | 13681.5 | kN/mm | ±2 % |
| `cap_share` | 0.252391 | - | ±2 % |
| `w_avg` | 15.3639 | mm | ±2 % |

---
### T4P-PG-03-9d3ccb07a6cc

- Template: `T4P-PG-03`; family: `v04_public.pile_group.piled_raft`
- Source: dual_implementation

**Problem**

Preliminary pile tests reached 1900 kN at failure. For the cap's shape, I is 0.85. Load 174.6 MN, raft 23 m (breadth) by 34.5 m (length), cap bearing on the clay surface. Piles of diameter 0.45 m, length 20 m, fill the plan on a square grid, 1.62 m each way. The pile group by itself has k_p = 3550 kN/mm; take r_m = 33.2 m.
Stiff clay: s_u = 76 kPa at foundation level plus 4.2 kPa/m with depth, G = 180 s_u, ν = 0.1.

Neglect negative skin friction. Use the Randolph (1983) piled-raft relations with α_rp = ln(2r_m/d_r)/ln(2r_m/d), d the pile diameter (the same as ln(r_m/r_r)/ln(r_m/r_0) with r_0 = d/2 and r_r = d_r/2): the cap acting alone has stiffness k_r = 2G√(BL)/(I(1 − ν)), with G read at the depth B(1 − 0.5 B/L) below the cap underside and G = (G/s_u) × s_u at that depth; each pile is given an s × s element of cap, of equal-area diameter d_r. Give stiffnesses in kN/mm and settlement in mm. Note that k_p is the stiffness of the whole pile group without the cap, not of one pile. Compute how stiff the cap is alone (k_raft), the raft-pile interaction factor alpha_rp, how stiff the combined foundation is (k_piled_raft), what fraction of the load the cap takes (cap_share), and the mean settlement w_avg.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `k_raft` | 1861.15 | kN/mm | ±2 % |
| `alpha_rp` | 0.719331 | - | ±2 % |
| `k_piled_raft` | 3751.19 | kN/mm | ±2 % |
| `cap_share` | 0.191092 | - | ±2 % |
| `w_avg` | 46.5452 | mm | ±2 % |

---
### T4P-PG-03-c03549a595e1

- Template: `T4P-PG-03`; family: `v04_public.pile_group.piled_raft`
- Source: dual_implementation

**Problem**

A raft 21 m by 31.5 m in plan, cast directly on the ground, carries 99.2 MN in total. Pile support: diameter 0.45 m, length 13 m, spacing 1.62 m on a square grid under the whole raft, with k_p = 3750 kN/mm for the group on its own and r_m = 24 m. Soil model: s_u(z) = 78 + 3.4 z kPa from the cap down, shear modulus 210 s_u, ν = 0.1. The rectangle's influence factor is 0.88, and a lone pile would carry 1090 kN at failure.

Use the Randolph (1983) piled-raft relations with α_rp = ln(2r_m/d_r)/ln(2r_m/d), d the pile diameter (the same as ln(r_m/r_r)/ln(r_m/r_0) with r_0 = d/2 and r_r = d_r/2): the cap acting alone has stiffness k_r = 2G√(BL)/(I(1 − ν)), with G read at the depth B(1 − 0.5 B/L) below the cap underside and G = (G/s_u) × s_u at that depth; each pile is given an s × s element of cap, of equal-area diameter d_r. Give stiffnesses in kN/mm and settlement in mm. Note that k_p is the stiffness of the whole pile group without the cap, not of one pile. Report k_raft (the cap alone), alpha_rp, k_piled_raft, cap_share (the fraction of load on the cap) and w_avg, the average settlement. Neglect negative skin friction.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `k_raft` | 1713.08 | kN/mm | ±2 % |
| `alpha_rp` | 0.699828 | - | ±2 % |
| `k_piled_raft` | 3948.84 | kN/mm | ±2 % |
| `cap_share` | 0.167752 | - | ±2 % |
| `w_avg` | 25.1213 | mm | ±2 % |

---
### T4P-PG-03-c32eb17702d3

- Template: `T4P-PG-03`; family: `v04_public.pile_group.piled_raft`
- Source: dual_implementation

**Problem**

The raft footprint is 25 m x 37.5 m; it touches the ground over its whole underside and takes 215.6 MN. Beneath the raft runs a uniform grid of piles (0.7 m diameter, 24 m length, 2.24 m pitch). Group stiffness without the cap: 8450 kN/mm. Radius of influence: 39 m. Undrained strength rises linearly from 87 kPa at the cap underside by 3.2 kPa per metre of depth; the clay's G/s_u is 290 and its Poisson's ratio 0.15. Ultimate single-pile load from the test programme: 3880 kN; shape influence factor 0.8.

Work with G read at the depth B(1 − 0.5 B/L) below the cap underside, G = (G/s_u) × s_u at that depth, and the cap acting alone has stiffness k_r = 2G√(BL)/(I(1 − ν)). For the interaction, each pile is given an s × s element of cap, of equal-area diameter d_r; apply the Randolph (1983) piled-raft relations with α_rp = ln(2r_m/d_r)/ln(2r_m/d), d the pile diameter (the same as ln(r_m/r_r)/ln(r_m/r_0) with r_0 = d/2 and r_r = d_r/2). Give stiffnesses in kN/mm and settlement in mm. Note that k_p is the stiffness of the whole pile group without the cap, not of one pile. Report w_avg, the average settlement, after k_raft, alpha_rp, k_piled_raft and cap_share (portion of the load carried by the raft). Neglect negative skin friction.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `k_raft` | 3664.93 | kN/mm | ±2 % |
| `alpha_rp` | 0.727598 | - | ±2 % |
| `k_piled_raft` | 8803 | kN/mm | ±2 % |
| `cap_share` | 0.147209 | - | ±2 % |
| `w_avg` | 24.4917 | mm | ±2 % |

---
### T4P-PG-03-ca1e756daa2a

- Template: `T4P-PG-03`; family: `v04_public.pile_group.piled_raft`
- Source: dual_implementation

**Problem**

Ultimate single-pile load from the test programme: 1420 kN; shape influence factor 0.85. An apartment block of 72 MN stands on a concrete raft, 20 m wide and 40 m long, poured onto the clay. Beneath the raft runs a uniform grid of piles (0.35 m diameter, 25 m length, 1.015 m pitch). Group stiffness without the cap: 2850 kN/mm. Radius of influence: 41.2 m.
With ν = 0.15 and G = 200 s_u, the clay's strength profile is 68 kPa at the cap rising by 2.2 kPa each metre deeper.

Neglect negative skin friction. Apply the Randolph (1983) piled-raft relations with α_rp = ln(2r_m/d_r)/ln(2r_m/d), d the pile diameter (the same as ln(r_m/r_r)/ln(r_m/r_0) with r_0 = d/2 and r_r = d_r/2); each pile is given an s × s element of cap, of equal-area diameter d_r. For the cap, the cap acting alone has stiffness k_r = 2G√(BL)/(I(1 − ν)), G read at the depth B(1 − 0.5 B/L) below the cap underside, G = (G/s_u) × s_u at that depth. Give stiffnesses in kN/mm and settlement in mm. Note that k_p is the stiffness of the whole pile group without the cap, not of one pile. Compute the cap stiffness k_raft, the interaction factor alpha_rp, the combined stiffness k_piled_raft, the cap's load fraction cap_share and the average settlement w_avg.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `k_raft` | 1581.57 | kN/mm | ±2 % |
| `alpha_rp` | 0.782933 | - | ±2 % |
| `k_piled_raft` | 2962.94 | kN/mm | ±2 % |
| `cap_share` | 0.175601 | - | ±2 % |
| `w_avg` | 24.3002 | mm | ±2 % |

---
### T4P-PG-03-e1412a90ce58

- Template: `T4P-PG-03`; family: `v04_public.pile_group.piled_raft`
- Source: dual_implementation

**Problem**

An apartment block of 233.2 MN stands on a concrete raft, 26 m wide and 39 m long, poured onto the clay. Piles of diameter 0.35 m, length 24 m, fill the plan on a square grid, 1.4 m each way. The pile group by itself has k_p = 6650 kN/mm; take r_m = 37.7 m. Stiff clay: s_u = 76 kPa at foundation level plus 4.8 kPa/m with depth, G = 260 s_u, ν = 0.1. Ultimate single-pile load from the test programme: 1930 kN; shape influence factor 0.88.

Method: the Randolph (1983) piled-raft relations with α_rp = ln(2r_m/d_r)/ln(2r_m/d), d the pile diameter (the same as ln(r_m/r_r)/ln(r_m/r_0) with r_0 = d/2 and r_r = d_r/2). Here the cap acting alone has stiffness k_r = 2G√(BL)/(I(1 − ν)), G read at the depth B(1 − 0.5 B/L) below the cap underside, G = (G/s_u) × s_u at that depth. Also each pile is given an s × s element of cap, of equal-area diameter d_r. Present stiffnesses in kN/mm and settlement in mm. Note that k_p is the stiffness of the whole pile group without the cap, not of one pile. Report the stiffness of the raft by itself, k_raft; alpha_rp; the overall stiffness k_piled_raft; the load proportion on the raft, cap_share; the settlement w_avg. Neglect negative skin friction.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `k_raft` | 3328.44 | kN/mm | ±2 % |
| `alpha_rp` | 0.71949 | - | ±2 % |
| `k_piled_raft` | 7003.49 | kN/mm | ±2 % |
| `cap_share` | 0.179935 | - | ±2 % |
| `w_avg` | 33.2977 | mm | ±2 % |

---
### T4P-PG-03-ec416a608091

- Template: `T4P-PG-03`; family: `v04_public.pile_group.piled_raft`
- Source: dual_implementation

**Problem**

Wanted: w_avg, the average settlement, after k_raft, alpha_rp, k_piled_raft and cap_share (portion of the load carried by the raft).

With ν = 0.15 and G = 200 s_u, the clay's strength profile is 82 kPa at the cap rising by 7.2 kPa each metre deeper. Total load 180.3 MN goes onto a raft measuring 28 m by 28 m that bears on the clay. k_p = 4650 kN/mm describes the 0.55 m piles, 23 m long, placed 2.035 m apart each way below the entire cap; use r_m = 32.5 m for them. Ultimate single-pile load from the test programme: 3800 kN; shape influence factor 0.88.

Method: the Randolph (1983) piled-raft relations with α_rp = ln(2r_m/d_r)/ln(2r_m/d), d the pile diameter (the same as ln(r_m/r_r)/ln(r_m/r_0) with r_0 = d/2 and r_r = d_r/2). Here the cap acting alone has stiffness k_r = 2G√(BL)/(I(1 − ν)), G read at the depth B(1 − 0.5 B/L) below the cap underside, G = (G/s_u) × s_u at that depth. Also each pile is given an s × s element of cap, of equal-area diameter d_r. Present stiffnesses in kN/mm and settlement in mm. Note that k_p is the stiffness of the whole pile group without the cap, not of one pile. Neglect negative skin friction.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `k_raft` | 2737.11 | kN/mm | ±2 % |
| `alpha_rp` | 0.700535 | - | ±2 % |
| `k_piled_raft` | 4995.17 | kN/mm | ±2 % |
| `cap_share` | 0.230748 | - | ±2 % |
| `w_avg` | 36.0949 | mm | ±2 % |

---
### T4P-PG-04-13fdcafdcfe6

- Template: `T4P-PG-04`; family: `v04_public.pile_group.efficiency_spacing_rule`
- Source: dual_implementation

**Problem**

Self-weight of the cap: 610 kN. Treat the answer as a gross capacity, with no deduction for the weight of the cap. Friction piles 0.5 m in diameter and 21 m long stand in 3 rows of 4, at 1.875 m (3.75 diameters) centre to centre both ways.
All the piles sit in medium stiff clay, s_u 43 kPa from top to well below the toes, adhesion α = 0.65. The cap underside and the pile heads are at ground level.

Neglect negative skin friction and cap bearing. The client's standard says to check block failure only when the spacing is less than three pile diameters. Where it applies, the block capacity 2L(B + Z)s_u + B Z s_u N_c with N_c = 5(1 + L/(5B))(1 + B/(5Z)), at most 9 is used, B and Z measured across the outer faces of the piles, B the shorter side. Individual piles follow the single-pile ultimate capacity α s_u π d L on the shaft plus 9 s_u π d²/4 at the toe, reduced by the Converse-Labarre efficiency; the group capacity is η n Q_u, or the lesser of that and the block capacity when the block is checked. Compute the value of efficiency and the ultimate group resistance Q_group in kN.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `efficiency` | 0.764968 | - | ±2 % |
| `Q_group` | 9160.95 | kN | ±2 % |

---
### T4P-PG-04-213de833d47e

- Template: `T4P-PG-04`; family: `v04_public.pile_group.efficiency_spacing_rule`
- Source: dual_implementation

**Problem**

Dead load of the cap alone is 760 kN. Quote it as a gross capacity, with no deduction for the weight of the cap. In plan the piles form 4 lines of 4; their centres are 1.1 m apart, which is 2.75 times the 0.4 m diameter, and each is driven 21 m.
All the piles sit in stiff clay, s_u 95 kPa from top to well below the toes, adhesion α = 0.55. Pile heads are flush with the ground surface.

Neglect negative skin friction and cap bearing. Follow the specification: check block failure only when the spacing is less than three pile diameters. Capacities come from the single-pile ultimate capacity α s_u π d L on the shaft plus 9 s_u π d²/4 at the toe, the Converse-Labarre efficiency and, when required, the block capacity 2L(B + Z)s_u + B Z s_u N_c with N_c = 5(1 + L/(5B))(1 + B/(5Z)), at most 9 with B and Z measured across the outer faces of the piles, B the shorter side; the group capacity is η n Q_u, or the lesser of that and the block capacity when the block is checked. Compute two values: efficiency and Q_group (kN), the ultimate capacity of the group.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `efficiency` | 0.666948 | - | ±2 % |
| `Q_group` | 15860.4 | kN | ±2 % |

---
### T4P-PG-04-229c68e0f102

- Template: `T4P-PG-04`; family: `v04_public.pile_group.efficiency_spacing_rule`
- Source: dual_implementation

**Problem**

Wanted: two values: efficiency and Q_group (kN), the ultimate capacity of the group.

Beneath the site lies medium stiff clay of constant strength 47 kPa, thick enough to contain the whole pile length; α is 0.85. Embedment is counted from grade, where the heads are cut off. In plan the piles form 4 lines of 4; their centres are 1.25 m apart, which is 2.5 times the 0.5 m diameter, and each is driven 21 m. The quantity surveyor puts the cap at 810 kN of concrete. Report a gross capacity, with no deduction for the weight of the cap.

Follow the specification: check block failure only when the spacing is less than three pile diameters. Capacities come from the single-pile ultimate capacity α s_u π d L on the shaft plus 9 s_u π d²/4 at the toe, the Converse-Labarre efficiency and, when required, the block capacity 2L(B + Z)s_u + B Z s_u N_c with N_c = 5(1 + L/(5B))(1 + B/(5Z)), at most 9 with B and Z measured across the outer faces of the piles, B the shorter side; the group capacity is η n Q_u, or the lesser of that and the block capacity when the block is checked. Neglect negative skin friction and cap bearing.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `efficiency` | 0.636643 | - | ±2 % |
| `Q_group` | 14269.7 | kN | ±2 % |

---
### T4P-PG-04-2a4c57585e79

- Template: `T4P-PG-04`; family: `v04_public.pile_group.efficiency_spacing_rule`
- Source: dual_implementation

**Problem**

Self-weight of the cap: 560 kN. Quote it as a gross capacity, with no deduction for the weight of the cap. The group is 3 x 5 driven piles, diameter 0.4 m, length 17 m, spaced 1.5 m apart in each direction (3.75 d).
The piles are driven into a uniform stiff clay with s_u = 74 kPa, deeper than the pile toes; take the adhesion factor α = 0.65. The cap underside and the pile heads are at ground level.

Neglect negative skin friction and cap bearing. Design rule: check block failure only when the spacing is less than three pile diameters. Single pile: the single-pile ultimate capacity α s_u π d L on the shaft plus 9 s_u π d²/4 at the toe. Efficiency: the Converse-Labarre efficiency. Block: the block capacity 2L(B + Z)s_u + B Z s_u N_c with N_c = 5(1 + L/(5B))(1 + B/(5Z)), at most 9, B and Z measured across the outer faces of the piles, B the shorter side. As the rule says, the group capacity is η n Q_u, or the lesser of that and the block capacity when the block is checked. Compute two values: efficiency and Q_group (kN), the ultimate capacity of the group.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `efficiency` | 0.756673 | - | ±2 % |
| `Q_group` | 12612.7 | kN | ±2 % |

---
### T4P-PG-04-4812f989f1e2

- Template: `T4P-PG-04`; family: `v04_public.pile_group.efficiency_spacing_rule`
- Source: dual_implementation

**Problem**

Soil: medium stiff clay throughout, undrained strength 45 kPa; adhesion factor 0.85. Pile heads are flush with the ground surface.

Friction piles 0.35 m in diameter and 16 m long stand in 4 rows of 4, at 0.875 m (2.5 diameters) centre to centre both ways. The cap weighs 790 kN. Treat the answer as a gross capacity, with no deduction for the weight of the cap. Design rule: check block failure only when the spacing is less than three pile diameters. Single pile: the single-pile ultimate capacity α s_u π d L on the shaft plus 9 s_u π d²/4 at the toe. Efficiency: the Converse-Labarre efficiency. Block: the block capacity 2L(B + Z)s_u + B Z s_u N_c with N_c = 5(1 + L/(5B))(1 + B/(5Z)), at most 9, B and Z measured across the outer faces of the piles, B the shorter side. As the rule says, the group capacity is η n Q_u, or the lesser of that and the block capacity when the block is checked.

Determine the group efficiency (efficiency) and the ultimate group capacity Q_group in kN. Neglect negative skin friction and cap bearing.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `efficiency` | 0.636643 | - | ±2 % |
| `Q_group` | 7251.57 | kN | ±2 % |

---
### T4P-PG-04-487884a47533

- Template: `T4P-PG-04`; family: `v04_public.pile_group.efficiency_spacing_rule`
- Source: dual_implementation

**Problem**

The stiff clay is uniform to well below the toes, s_u = 81 kPa, with α = 0.55. Pile heads are flush with the ground surface.

Each of 3 rows holds 5 friction piles of diameter 0.55 m and length 13 m; rows and piles are both 2.0625 m (3.75 diameters) apart. Self-weight of the cap: 420 kN. What is wanted is the gross capacity, with no deduction for the weight of the cap. The client's standard says to check block failure only when the spacing is less than three pile diameters. Where it applies, the block capacity 2L(B + Z)s_u + B Z s_u N_c with N_c = 5(1 + L/(5B))(1 + B/(5Z)), at most 9 is used, B and Z measured across the outer faces of the piles, B the shorter side. Individual piles follow the single-pile ultimate capacity α s_u π d L on the shaft plus 9 s_u π d²/4 at the toe, reduced by the Converse-Labarre efficiency; the group capacity is η n Q_u, or the lesser of that and the block capacity when the block is checked.

Determine the group efficiency (efficiency) and the ultimate group capacity Q_group in kN. Neglect negative skin friction and cap bearing.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `efficiency` | 0.756673 | - | ±2 % |
| `Q_group` | 13323.8 | kN | ±2 % |

---
### T4P-PG-04-709122505d92

- Template: `T4P-PG-04`; family: `v04_public.pile_group.efficiency_spacing_rule`
- Source: dual_implementation

**Problem**

Concrete in the cap amounts to 360 kN. Treat the answer as a gross capacity, with no deduction for the weight of the cap. The group is 4 x 4 driven piles, diameter 0.45 m, length 24 m, spaced 1.2375 m apart in each direction (2.75 d).
Soil: stiff clay throughout, undrained strength 89 kPa; adhesion factor 0.85. Pile heads are flush with the ground surface.

Neglect negative skin friction and cap bearing. Follow the specification: check block failure only when the spacing is less than three pile diameters. Capacities come from the single-pile ultimate capacity α s_u π d L on the shaft plus 9 s_u π d²/4 at the toe, the Converse-Labarre efficiency and, when required, the block capacity 2L(B + Z)s_u + B Z s_u N_c with N_c = 5(1 + L/(5B))(1 + B/(5Z)), at most 9 with B and Z measured across the outer faces of the piles, B the shorter side; the group capacity is η n Q_u, or the lesser of that and the block capacity when the block is checked. Compute Q_group, the ultimate load of the whole group in kN, and its efficiency.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `efficiency` | 0.666948 | - | ±2 % |
| `Q_group` | 28749.6 | kN | ±2 % |

---
### T4P-PG-04-89783d235cc2

- Template: `T4P-PG-04`; family: `v04_public.pile_group.efficiency_spacing_rule`
- Source: dual_implementation

**Problem**

The cap weighs 490 kN. The capacity asked for is the gross capacity, with no deduction for the weight of the cap. Each of 3 rows holds 4 friction piles of diameter 0.5 m and length 26 m; rows and piles are both 1.875 m (3.75 diameters) apart.
Beneath the site lies medium stiff clay of constant strength 47 kPa, thick enough to contain the whole pile length; α is 0.6. Pile heads are flush with the ground surface.

Neglect negative skin friction and cap bearing. Follow the specification: check block failure only when the spacing is less than three pile diameters. Capacities come from the single-pile ultimate capacity α s_u π d L on the shaft plus 9 s_u π d²/4 at the toe, the Converse-Labarre efficiency and, when required, the block capacity 2L(B + Z)s_u + B Z s_u N_c with N_c = 5(1 + L/(5B))(1 + B/(5Z)), at most 9 with B and Z measured across the outer faces of the piles, B the shorter side; the group capacity is η n Q_u, or the lesser of that and the block capacity when the block is checked. Compute efficiency, the Converse-Labarre value for this layout, and Q_group, the group's ultimate capacity (kN).

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `efficiency` | 0.764968 | - | ±2 % |
| `Q_group` | 11334.7 | kN | ±2 % |

---
### T4P-PG-04-b80c89e40440

- Template: `T4P-PG-04`; family: `v04_public.pile_group.efficiency_spacing_rule`
- Source: dual_implementation

**Problem**

The group is 4 x 4 driven piles, diameter 0.35 m, length 29 m, spaced 0.9625 m apart in each direction (2.75 d). The piles are driven into a uniform medium stiff clay with s_u = 35 kPa, deeper than the pile toes; take the adhesion factor α = 0.65. The heads finish at ground level, so the full length is embedded. Cap weight is estimated at 460 kN. Report a gross capacity, with no deduction for the weight of the cap.

Take the single-pile ultimate capacity α s_u π d L on the shaft plus 9 s_u π d²/4 at the toe and the Converse-Labarre efficiency. The design rule is to check block failure only when the spacing is less than three pile diameters; then use the block capacity 2L(B + Z)s_u + B Z s_u N_c with N_c = 5(1 + L/(5B))(1 + B/(5Z)), at most 9, with B and Z measured across the outer faces of the piles, B the shorter side. By the same rule, the group capacity is η n Q_u, or the lesser of that and the block capacity when the block is checked. Report the efficiency of this layout and the group's ultimate capacity Q_group, kN. Neglect negative skin friction and cap bearing.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `efficiency` | 0.666948 | - | ±2 % |
| `Q_group` | 8064.63 | kN | ±2 % |

---
### T4P-PG-05-285397468cbb

- Template: `T4P-PG-05`; family: `v04_public.pile_group.layout_search_us`
- Source: dual_implementation

**Problem**

Pile embedment 75 ft below ground level, pile diameter 16 in., spacing 3 diameters both ways. Required: group capacity at least 2.5 times the 623 kips delivered by the column.
Uniform stiff clay with undrained strength 1670 psf extends beyond the pile toes; take the adhesion factor as 0.55.

Neglect negative skin friction and cap bearing. Take the group capacity equal to the lesser of η n Q_u and the block capacity, from the Converse-Labarre efficiency with the single-pile ultimate capacity α s_u π d L on the shaft plus 9 s_u π d²/4 at the toe, and the block capacity 2L(B + Z)s_u + B Z s_u N_c with N_c = 5(1 + L/(5B))(1 + B/(5Z)), at most 9 (B = Z measured across the outer faces of the piles). Try square trial layouts 2 x 2, 3 x 3 and so on, all at the stated spacing; a layout works when its group capacity divided by the factor of safety is at least the column load. Compute the least number of piles n_piles in a square group that works, then that group's ultimate capacity Q_group, kips.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `n_piles` | 9 | piles | ±2 % |
| `Q_group` | 2025.02 | kips | ±2 % |

---
### T4P-PG-05-3b0b30fb2ef3

- Template: `T4P-PG-05`; family: `v04_public.pile_group.layout_search_us`
- Source: dual_implementation

**Problem**

Wanted: the least number of piles n_piles in a square group that works, then that group's ultimate capacity Q_group, kips.

The site is uniform stiff clay, s_u = 1980 psf, to well below the toes; α = 0.8. Size a pile group for 2124 kips of column load at FS 3. Available piles measure 24 in. in diameter; they go 65 ft into the ground from the surface and are placed 3.5 d apart, centre to centre, in x and y.

Use the single-pile ultimate capacity α s_u π d L on the shaft plus 9 s_u π d²/4 at the toe, the Converse-Labarre efficiency, the block capacity 2L(B + Z)s_u + B Z s_u N_c with N_c = 5(1 + L/(5B))(1 + B/(5Z)), at most 9 (B = Z measured across the outer faces of the piles) and the group capacity equal to the lesser of η n Q_u and the block capacity. Try square trial layouts 2 x 2, 3 x 3 and so on, all at the stated spacing; a layout works when its group capacity divided by the factor of safety is at least the column load. Neglect negative skin friction and cap bearing.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `n_piles` | 16 | piles | ±2 % |
| `Q_group` | 8257.59 | kips | ±2 % |

---
### T4P-PG-05-7bf37c8b130e

- Template: `T4P-PG-05`; family: `v04_public.pile_group.layout_search_us`
- Source: dual_implementation

**Problem**

Wanted: n_piles, the number of piles in the smallest square layout that works, and Q_group, that layout's ultimate group capacity in kips.

Soil is medium stiff clay throughout (s_u = 980 psf, α = 0.5). A column brings 1612 kips onto a pile cap, and the group must carry it with a factor of safety of 3. Piles: 24 in. diameter, 75 ft embedded length from the surface, spacing 2.5 d each way.

Search over square trial layouts 2 x 2, 3 x 3 and so on, all at the stated spacing, where a layout works when its group capacity divided by the factor of safety is at least the column load. Capacities: the single-pile ultimate capacity α s_u π d L on the shaft plus 9 s_u π d²/4 at the toe; the Converse-Labarre efficiency; the block capacity 2L(B + Z)s_u + B Z s_u N_c with N_c = 5(1 + L/(5B))(1 + B/(5Z)), at most 9, B = Z measured across the outer faces of the piles; the group capacity equal to the lesser of η n Q_u and the block capacity. Neglect negative skin friction and cap bearing.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `n_piles` | 36 | piles | ±2 % |
| `Q_group` | 5551.38 | kips | ±2 % |

---
### T4P-PG-05-99ce00b4a911

- Template: `T4P-PG-05`; family: `v04_public.pile_group.layout_search_us`
- Source: dual_implementation

**Problem**

Pile embedment 90 ft below ground level, pile diameter 12 in., spacing 3 diameters both ways. Column load 742 kips; required factor of safety on the pile group 2.5.
Laboratory tests on the medium stiff clay give s_u = 880 psf, constant with depth; the shafts develop α = 0.8.

Neglect negative skin friction and cap bearing. Search over square trial layouts 2 x 2, 3 x 3 and so on, all at the stated spacing, where a layout works when its group capacity divided by the factor of safety is at least the column load. Capacities: the single-pile ultimate capacity α s_u π d L on the shaft plus 9 s_u π d²/4 at the toe; the Converse-Labarre efficiency; the block capacity 2L(B + Z)s_u + B Z s_u N_c with N_c = 5(1 + L/(5B))(1 + B/(5Z)), at most 9, B = Z measured across the outer faces of the piles; the group capacity equal to the lesser of η n Q_u and the block capacity. Compute the pile count n_piles of the smallest working square layout and its ultimate group capacity Q_group (kips).

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `n_piles` | 16 | piles | ±2 % |
| `Q_group` | 2275.23 | kips | ±2 % |

---
### T4P-PG-05-a0c62d08aacf

- Template: `T4P-PG-05`; family: `v04_public.pile_group.layout_search_us`
- Source: dual_implementation

**Problem**

With FS = 2.5 required, a pile group is to support a column load of 309 kips. Uniform medium stiff clay with undrained strength 810 psf extends beyond the pile toes; take the adhesion factor as 0.65. Driven friction piles of 16 in. diameter and 70 ft length (from grade) are set at 3 pile diameters centre to centre.

Recall that a layout works when its group capacity divided by the factor of safety is at least the column load. Check square trial layouts 2 x 2, 3 x 3 and so on, all at the stated spacing in turn with the group capacity equal to the lesser of η n Q_u and the block capacity, the Converse-Labarre efficiency, the single-pile ultimate capacity α s_u π d L on the shaft plus 9 s_u π d²/4 at the toe and the block capacity 2L(B + Z)s_u + B Z s_u N_c with N_c = 5(1 + L/(5B))(1 + B/(5Z)), at most 9 (B = Z measured across the outer faces of the piles). Report the least number of piles n_piles in a square group that works, then that group's ultimate capacity Q_group, kips. Neglect negative skin friction and cap bearing.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `n_piles` | 9 | piles | ±2 % |
| `Q_group` | 1076.53 | kips | ±2 % |

---
### T4P-PG-05-b3e838633f2a

- Template: `T4P-PG-05`; family: `v04_public.pile_group.layout_search_us`
- Source: dual_implementation

**Problem**

The cap will receive 463 kips from one column; design the group for FS = 3. Adopt α = 0.6 for the medium stiff clay, whose undrained strength is 940 psf at every depth. Each pile is 40 ft long and 14 in. across, driven from the ground surface; centres are 3.5 diameters apart in both directions.

Take the group capacity equal to the lesser of η n Q_u and the block capacity, from the Converse-Labarre efficiency with the single-pile ultimate capacity α s_u π d L on the shaft plus 9 s_u π d²/4 at the toe, and the block capacity 2L(B + Z)s_u + B Z s_u N_c with N_c = 5(1 + L/(5B))(1 + B/(5Z)), at most 9 (B = Z measured across the outer faces of the piles). Try square trial layouts 2 x 2, 3 x 3 and so on, all at the stated spacing; a layout works when its group capacity divided by the factor of safety is at least the column load. Report the pile count n_piles of the smallest working square layout and its ultimate group capacity Q_group (kips). Neglect negative skin friction and cap bearing.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `n_piles` | 25 | piles | ±2 % |
| `Q_group` | 1643.18 | kips | ±2 % |

---
### T4P-PG-05-cbb6a5c00037

- Template: `T4P-PG-05`; family: `v04_public.pile_group.layout_search_us`
- Source: dual_implementation

**Problem**

The clay is medium stiff, homogeneous, s_u 840 psf, and continues past the toes; adhesion 0.55.

Size a pile group for 280 kips of column load at FS 2.5. Pile embedment 60 ft below ground level, pile diameter 18 in., spacing 3 diameters both ways. Take the group capacity equal to the lesser of η n Q_u and the block capacity, from the Converse-Labarre efficiency with the single-pile ultimate capacity α s_u π d L on the shaft plus 9 s_u π d²/4 at the toe, and the block capacity 2L(B + Z)s_u + B Z s_u N_c with N_c = 5(1 + L/(5B))(1 + B/(5Z)), at most 9 (B = Z measured across the outer faces of the piles). Try square trial layouts 2 x 2, 3 x 3 and so on, all at the stated spacing; a layout works when its group capacity divided by the factor of safety is at least the column load.

Determine n_piles and the ultimate group capacity Q_group (kips, not divided by FS) of the most economical square layout. Neglect negative skin friction and cap bearing.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `n_piles` | 9 | piles | ±2 % |
| `Q_group` | 941.964 | kips | ±2 % |

---
### T4P-PG-05-e217d72131fc

- Template: `T4P-PG-05`; family: `v04_public.pile_group.layout_search_us`
- Source: dual_implementation

**Problem**

For the warehouse's heaviest column, 495 kips, the owner asks for a factor of safety of 3 against group failure. Uniform stiff clay with undrained strength 1460 psf extends beyond the pile toes; take the adhesion factor as 0.8. Use 14 in. piles, 65 ft long with heads at grade, laid out at 3.5 diameters between centres in each direction.

Use the single-pile ultimate capacity α s_u π d L on the shaft plus 9 s_u π d²/4 at the toe, the Converse-Labarre efficiency, the block capacity 2L(B + Z)s_u + B Z s_u N_c with N_c = 5(1 + L/(5B))(1 + B/(5Z)), at most 9 (B = Z measured across the outer faces of the piles) and the group capacity equal to the lesser of η n Q_u and the block capacity. Try square trial layouts 2 x 2, 3 x 3 and so on, all at the stated spacing; a layout works when its group capacity divided by the factor of safety is at least the column load. Report the selected layout's size n_piles and its ultimate capacity Q_group in kips. Neglect negative skin friction and cap bearing.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `n_piles` | 9 | piles | ±2 % |
| `Q_group` | 2009.31 | kips | ±2 % |

---
### T4P-PG-05-f843e626f007

- Template: `T4P-PG-05`; family: `v04_public.pile_group.layout_search_us`
- Source: dual_implementation

**Problem**

Adopt α = 0.75 for the medium stiff clay, whose undrained strength is 920 psf at every depth.

A column brings 2061 kips onto a pile cap, and the group must carry it with a factor of safety of 2.5. Use 14 in. piles, 65 ft long with heads at grade, laid out at 3.5 diameters between centres in each direction. Try square trial layouts 2 x 2, 3 x 3 and so on, all at the stated spacing. For each: the single-pile ultimate capacity α s_u π d L on the shaft plus 9 s_u π d²/4 at the toe, the Converse-Labarre efficiency, the block capacity 2L(B + Z)s_u + B Z s_u N_c with N_c = 5(1 + L/(5B))(1 + B/(5Z)), at most 9 with B = Z measured across the outer faces of the piles, and the group capacity equal to the lesser of η n Q_u and the block capacity; a layout works when its group capacity divided by the factor of safety is at least the column load.

Determine two values: n_piles (smallest square layout that works) and Q_group, its ultimate group capacity in kips. Neglect negative skin friction and cap bearing.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `n_piles` | 49 | piles | ±2 % |
| `Q_group` | 5910.38 | kips | ±2 % |

---
### T4P-PG-06-0779ec7b72fb

- Template: `T4P-PG-06`; family: `v04_public.pile_group.equivalent_raft_two_layers`
- Source: dual_implementation

**Problem**

The group carries 30000 kN in total, heads at the ground surface. The cap sits on 5 x 5 piles, 0.6 m in diameter and 12 m long, at 3 diameters (1.8 m) centre to centre both ways.
Oedometer results for clay A, the medium stiff stratum from the surface to 15.5 m depth: e0 1.06, C_c 0.48, C_r 0.072, σ'_p 300 kPa at the mid-depth of its part below the raft; γ_sat 18.3 kN/m³. Clay B (from 15.5 m to 18.5 m, on incompressible ground, soft): saturated unit weight 15.9 kN/m³; void ratio 1.77; indices C_c = 0.7, C_r = 0.105; σ'_p = 212 kPa at its mid-depth. Assume the phreatic surface at grade, γ_w = 9.81 kN/m³.

Neglect negative skin friction and cap bearing. Follow the classical route: an equivalent raft at two-thirds of the pile length below the surface, its plan that of the group measured across the outer pile faces, then the 2:1 load spread below the raft. Take each clay below the raft taken as one layer with its stresses at mid-depth, clay A counted from the raft level down, and use C_r up to σ'_p and C_c beyond it, with the layer's e0 in both terms. Compute settlement, the group's consolidation settlement from both clays (mm).

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `settlement` | 255.833 | mm | ±4 % |

---
### T4P-PG-06-2d5de3260f57

- Template: `T4P-PG-06`; family: `v04_public.pile_group.equivalent_raft_two_layers`
- Source: dual_implementation

**Problem**

The group carries 33750 kN in total, heads at the ground surface. Plan: 5 by 5 piles on a grid of 3 diameters, i.e. 1.35 m; each one is 23 m long and 0.45 m in diameter.
Clay A, medium stiff, from the surface to 25 m depth, has γ_sat 18.5 kN/m³, e0 0.93, compression index 0.31, recompression index 0.0589 and a preconsolidation stress of 579 kPa at the mid-depth of its part below the raft. For clay B (soft, from 25 m to 27 m, on incompressible ground) take γ_sat = 16.8 kN/m³, e0 = 1.6, C_c = 0.97 and C_r = 0.1746; σ'_p is 314 kPa at its mid-depth. The water table is at the ground surface; take γ_w = 9.81 kN/m³.

Neglect negative skin friction and cap bearing. Model the group as an equivalent raft at two-thirds of the pile length below the surface, its plan that of the group measured across the outer pile faces. Take the 2:1 load spread below the raft and each clay below the raft taken as one layer with its stresses at mid-depth, clay A counted from the raft level down; use C_r up to σ'_p and C_c beyond it, with the layer's e0 in both terms. Compute settlement (mm), the sum of the compressions of the two clays under the group.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `settlement` | 179.568 | mm | ±4 % |

---
### T4P-PG-06-359de9021f64

- Template: `T4P-PG-06`; family: `v04_public.pile_group.equivalent_raft_two_layers`
- Source: dual_implementation

**Problem**

Wanted: the consolidation settlement of the group, settlement, in mm.

Oedometer results for clay A, the medium stiff stratum from the surface to 24.5 m depth: e0 0.94, C_c 0.25, C_r 0.0475, σ'_p 564 kPa at the mid-depth of its part below the raft; γ_sat 18.8 kN/m³. The soft clay B lies from 24.5 m to 27 m, on incompressible ground. Its preconsolidation stress at its mid-depth is 343 kPa, with C_c = 1.02, C_r = 0.1836, e0 = 1.53 and a saturated unit weight of 16.4 kN/m³. Assume the phreatic surface at grade, γ_w = 9.81 kN/m³. The square group has 25 piles (5 x 5), diameter 0.3 m, embedded length 22 m, spacing 0.9 m = 3 diameters both ways. Total load on the group: 16250 kN; the pile heads are at ground level.

Model the group as an equivalent raft at two-thirds of the pile length below the surface, its plan that of the group measured across the outer pile faces. Take the 2:1 load spread below the raft and each clay below the raft taken as one layer with its stresses at mid-depth, clay A counted from the raft level down; use C_r up to σ'_p and C_c beyond it, with the layer's e0 in both terms. Neglect negative skin friction and cap bearing.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `settlement` | 103.526 | mm | ±4 % |

---
### T4P-PG-06-674e93b557df

- Template: `T4P-PG-06`; family: `v04_public.pile_group.equivalent_raft_two_layers`
- Source: dual_implementation

**Problem**

Wanted: the long-term settlement of the pile group in millimetres, reported as settlement.

Oedometer results for clay A, the medium stiff stratum from the surface to 25.5 m depth: e0 0.83, C_c 0.25, C_r 0.05, σ'_p 579 kPa at the mid-depth of its part below the raft; γ_sat 18.4 kN/m³. The soft clay B lies from 25.5 m to 28.5 m, on incompressible ground. Its preconsolidation stress at its mid-depth is 321 kPa, with C_c = 1.03, C_r = 0.1854, e0 = 1.54 and a saturated unit weight of 16.3 kN/m³. Groundwater stands at ground level (γ_w = 9.81 kN/m³). 4 rows of 4 piles, each 23 m long and 0.6 m across, are spaced 2.1 m apart (3.5 d) both ways. A long-term load of 14400 kN reaches the group through a cap at ground level.

Use an equivalent raft at two-thirds of the pile length below the surface, its plan that of the group measured across the outer pile faces, the 2:1 load spread below the raft, each clay below the raft taken as one layer with its stresses at mid-depth, clay A counted from the raft level down, and C_r up to σ'_p and C_c beyond it, with the layer's e0 in both terms. Neglect negative skin friction and cap bearing.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `settlement` | 70.5022 | mm | ±4 % |

---
### T4P-PG-06-694cfddd2e1c

- Template: `T4P-PG-06`; family: `v04_public.pile_group.equivalent_raft_two_layers`
- Source: dual_implementation

**Problem**

Wanted: settlement (mm), the sum of the compressions of the two clays under the group.

The medium stiff clay A lies from the surface to 25.5 m depth. Its preconsolidation stress at the mid-depth of its part below the raft is 512 kPa, with C_c = 0.45, C_r = 0.081, e0 = 1.08 and a saturated unit weight of 18.6 kN/m³. Clay B (soft) from 25.5 m to 31.5 m, on incompressible ground: γ_sat = 17 kN/m³, C_c = 0.51, C_r = 0.0918, e0 = 1.3, σ'_p = 394 kPa at its mid-depth. Assume the phreatic surface at grade, γ_w = 9.81 kN/m³. Plan: 3 by 3 piles on a grid of 3.25 diameters, i.e. 1.4625 m; each one is 22 m long and 0.45 m in diameter. A long-term load of 10350 kN reaches the group through a cap at ground level.

Model the group as an equivalent raft at two-thirds of the pile length below the surface, its plan that of the group measured across the outer pile faces. Take the 2:1 load spread below the raft and each clay below the raft taken as one layer with its stresses at mid-depth, clay A counted from the raft level down; use C_r up to σ'_p and C_c beyond it, with the layer's e0 in both terms. Neglect negative skin friction and cap bearing.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `settlement` | 117.255 | mm | ±4 % |

---
### T4P-PG-06-77e6c401d786

- Template: `T4P-PG-06`; family: `v04_public.pile_group.equivalent_raft_two_layers`
- Source: dual_implementation

**Problem**

Sustained load for the settlement check is 9600 kN on the whole group, applied at grade. 4 rows of 4 piles, each 17 m long and 0.5 m across, are spaced 1.5 m apart (3 d) both ways.
Clay A, medium stiff, from the surface to 21 m depth, has γ_sat 17.7 kN/m³, e0 1.22, compression index 0.45, recompression index 0.0585 and a preconsolidation stress of 396 kPa at the mid-depth of its part below the raft. Clay B, soft, from 21 m to 25.5 m, on incompressible ground, has γ_sat 15.9 kN/m³, e0 1.72, compression index 1.4, recompression index 0.168 and a preconsolidation stress of 252 kPa at its mid-depth. Assume the phreatic surface at grade, γ_w = 9.81 kN/m³.

Neglect negative skin friction and cap bearing. Assumptions: equivalent raft at two-thirds of the pile length below the surface, its plan that of the group measured across the outer pile faces. Stress: the 2:1 load spread below the raft. Layers: each clay below the raft taken as one layer with its stresses at mid-depth, clay A counted from the raft level down. Strain: C_r up to σ'_p and C_c beyond it, with the layer's e0 in both terms. Compute the total consolidation settlement in mm (settlement).

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `settlement` | 84.3793 | mm | ±4 % |

---
### T4P-PG-06-a8fab7fa8df2

- Template: `T4P-PG-06`; family: `v04_public.pile_group.equivalent_raft_two_layers`
- Source: dual_implementation

**Problem**

Plan: 3 by 3 piles on a grid of 3.5 diameters, i.e. 1.575 m; each one is 22 m long and 0.45 m in diameter. Clay A (from the surface to 24.5 m depth, medium stiff): saturated unit weight 18 kN/m³; void ratio 1; indices C_c = 0.34, C_r = 0.0544; σ'_p = 498 kPa at the mid-depth of its part below the raft. Clay B, soft, from 24.5 m to 27.5 m, on incompressible ground, has γ_sat 16.3 kN/m³, e0 1.42, compression index 0.74, recompression index 0.148 and a preconsolidation stress of 337 kPa at its mid-depth. Piezometers put the water table at the surface; γ_w = 9.81 kN/m³. A long-term load of 7200 kN reaches the group through a cap at ground level.

For the compression of each clay use C_r up to σ'_p and C_c beyond it, with the layer's e0 in both terms, with each clay below the raft taken as one layer with its stresses at mid-depth, clay A counted from the raft level down; stresses come from the 2:1 load spread below the raft under an equivalent raft at two-thirds of the pile length below the surface, its plan that of the group measured across the outer pile faces. Report the long-term settlement of the pile group in millimetres, reported as settlement. Neglect negative skin friction and cap bearing.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `settlement` | 67.3352 | mm | ±4 % |

---
### T4P-PG-06-c982500bab53

- Template: `T4P-PG-06`; family: `v04_public.pile_group.equivalent_raft_two_layers`
- Source: dual_implementation

**Problem**

Wanted: settlement, the group's consolidation settlement from both clays (mm).

Oedometer results for clay A, the medium stiff stratum from the surface to 23 m depth: e0 0.9, C_c 0.34, C_r 0.0612, σ'_p 380 kPa at the mid-depth of its part below the raft; γ_sat 17.7 kN/m³. Oedometer results for clay B, the soft stratum from 23 m to 26 m, on incompressible ground: e0 1.57, C_c 0.72, C_r 0.0936, σ'_p 268 kPa at its mid-depth; γ_sat 16 kN/m³. The site is flat and the groundwater level coincides with it (γ_w = 9.81 kN/m³). The cap sits on 3 x 3 piles, 0.35 m in diameter and 19 m long, at 3.75 diameters (1.3125 m) centre to centre both ways. From the cap at the surface the piles receive 8550 kN altogether.

For the compression of each clay use C_r up to σ'_p and C_c beyond it, with the layer's e0 in both terms, with each clay below the raft taken as one layer with its stresses at mid-depth, clay A counted from the raft level down; stresses come from the 2:1 load spread below the raft under an equivalent raft at two-thirds of the pile length below the surface, its plan that of the group measured across the outer pile faces. Neglect negative skin friction and cap bearing.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `settlement` | 102.871 | mm | ±4 % |

---
### T4P-PG-06-f780ada64ce8

- Template: `T4P-PG-06`; family: `v04_public.pile_group.equivalent_raft_two_layers`
- Source: dual_implementation

**Problem**

From the cap at the surface the piles receive 35000 kN altogether. 25 piles of length 22 m and diameter 0.55 m are laid out 5 x 5; adjacent centres lie 3 diameters, that is 1.65 m, apart.
Clay A (from the surface to 25.5 m depth, medium stiff): saturated unit weight 17.8 kN/m³; void ratio 1.24; indices C_c = 0.43, C_r = 0.0645; σ'_p = 434 kPa at the mid-depth of its part below the raft. Clay B (from 25.5 m to 29 m, on incompressible ground, soft): saturated unit weight 16.4 kN/m³; void ratio 1.58; indices C_c = 0.8, C_r = 0.128; σ'_p = 302 kPa at its mid-depth. Water rises to the ground surface in every borehole; γ_w = 9.81 kN/m³.

Neglect negative skin friction and cap bearing. Model the group as an equivalent raft at two-thirds of the pile length below the surface, its plan that of the group measured across the outer pile faces. Take the 2:1 load spread below the raft and each clay below the raft taken as one layer with its stresses at mid-depth, clay A counted from the raft level down; use C_r up to σ'_p and C_c beyond it, with the layer's e0 in both terms. Compute the consolidation settlement of the group, settlement, in mm.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `settlement` | 147.967 | mm | ±4 % |

---
### T4P-PG-07-0e99112d07e1

- Template: `T4P-PG-07`; family: `v04_public.pile_group.unit_efficiency_spacing`
- Source: dual_implementation

**Problem**

There are 16 piles in the square, 19 m long, diameter 0.35 m, with 1.225 m (3.5 pile diameters) between neighbouring centres.
Shaft adhesion is 1 in the upper clay (medium stiff, 44 kPa, 9.5 m thick) and 0.8 in the lower clay (stiff, 76 kPa), which also carries the toes. Nothing of the piles projects above grade.

Neglect negative skin friction and cap bearing. Use the block capacity 2L(B + Z)c̄_u + B Z s_u N_c, s_u that of the clay at the toe, N_c = 5(1 + L/(5B))(1 + B/(5Z)) at most 9 (c̄_u the thickness-weighted average s_u along the piles; B = Z measured across the outer faces of the piles) and the single-pile ultimate capacity Σ α_i s_ui π d h_i over the layers plus 9 s_u π d²/4 at the toe, with the s_u of the clay at the toe. There is unit efficiency where the block capacity equals the sum of the single-pile capacities; the group capacity equal to the lesser of the block capacity and the sum of the single-pile capacities. Compute at what multiple of the diameter the spacing gives unit efficiency, s_over_d_unit_efficiency, and the group's capacity Q_group_at_s in kN as actually spaced.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_over_d_unit_efficiency` | 2.38283 | - | ±2 % |
| `Q_group_at_s` | 18568.4 | kN | ±2 % |

---
### T4P-PG-07-18c89a0fca66

- Template: `T4P-PG-07`; family: `v04_public.pile_group.unit_efficiency_spacing`
- Source: dual_implementation

**Problem**

There are 16 piles in the square, 29 m long, diameter 0.4 m, with 1.5 m (3.75 pile diameters) between neighbouring centres.
Layering along the piles: medium stiff clay to a depth of 20.3 m with s_u = 42 kPa, then medium stiff clay with s_u = 45 kPa; α equals 0.85 and 0.65 respectively. The pile heads are at the ground surface.

Neglect negative skin friction and cap bearing. Take the single-pile ultimate capacity Σ α_i s_ui π d h_i over the layers plus 9 s_u π d²/4 at the toe, with the s_u of the clay at the toe; the block capacity 2L(B + Z)c̄_u + B Z s_u N_c, s_u that of the clay at the toe, N_c = 5(1 + L/(5B))(1 + B/(5Z)) at most 9, c̄_u the thickness-weighted average s_u along the piles and B = Z measured across the outer faces of the piles. The spacing sought gives unit efficiency where the block capacity equals the sum of the single-pile capacities; take the group capacity equal to the lesser of the block capacity and the sum of the single-pile capacities. Compute where efficiency reaches one, as s_over_d_unit_efficiency, plus Q_group_at_s in kN.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_over_d_unit_efficiency` | 2.38057 | - | ±2 % |
| `Q_group_at_s` | 20502 | kN | ±2 % |

---
### T4P-PG-07-43362d6ce123

- Template: `T4P-PG-07`; family: `v04_public.pile_group.unit_efficiency_spacing`
- Source: dual_implementation

**Problem**

Wanted: the break-even spacing ratio s_over_d_unit_efficiency and the present group capacity Q_group_at_s, kN.

Investigation shows soft clay running from grade to 4.9 m (s_u 23 kPa, α 0.9), and medium stiff clay (s_u 42 kPa, α 0.5) fills the rest of the pile length and more. Heads are cut off at the existing ground level. Centres 1.3125 m apart (3.75 d) in both directions carry 5 x 5 piles of 0.35 m diameter, driven 14 m.

Definitions: unit efficiency where the block capacity equals the sum of the single-pile capacities; group capacity equal to the lesser of the block capacity and the sum of the single-pile capacities. Methods: the single-pile ultimate capacity Σ α_i s_ui π d h_i over the layers plus 9 s_u π d²/4 at the toe, with the s_u of the clay at the toe, and the block capacity 2L(B + Z)c̄_u + B Z s_u N_c, s_u that of the clay at the toe, N_c = 5(1 + L/(5B))(1 + B/(5Z)) at most 9 with c̄_u the thickness-weighted average s_u along the piles and B = Z measured across the outer faces of the piles. Neglect negative skin friction and cap bearing.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_over_d_unit_efficiency` | 1.82668 | - | ±2 % |
| `Q_group_at_s` | 8950.53 | kN | ±2 % |

---
### T4P-PG-07-58aeced1dab9

- Template: `T4P-PG-07`; family: `v04_public.pile_group.unit_efficiency_spacing`
- Source: dual_implementation

**Problem**

Wanted: s_over_d_unit_efficiency (dimensionless) and Q_group_at_s (kN) for the layout as designed.

Two clays: medium stiff, s_u = 45 kPa, α = 0.85, over the top 7.8 m, then stiff, s_u = 64 kPa, α = 0.75, to beyond the toe level. Pile embedment is measured from the ground surface, where the heads are. Plan: 4 by 4 piles on a grid of 2.75 diameters, i.e. 1.1 m; each one is 13 m long and 0.4 m in diameter.

Compare the block capacity 2L(B + Z)c̄_u + B Z s_u N_c, s_u that of the clay at the toe, N_c = 5(1 + L/(5B))(1 + B/(5Z)) at most 9 (B = Z measured across the outer faces of the piles, c̄_u the thickness-weighted average s_u along the piles) with the sum of the single-pile ultimate capacity Σ α_i s_ui π d h_i over the layers plus 9 s_u π d²/4 at the toe, with the s_u of the clay at the toe. One speaks of unit efficiency where the block capacity equals the sum of the single-pile capacities; at the stated spacing take the group capacity equal to the lesser of the block capacity and the sum of the single-pile capacities. Neglect negative skin friction and cap bearing.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_over_d_unit_efficiency` | 2.00013 | - | ±2 % |
| `Q_group_at_s` | 12175.3 | kN | ±2 % |

---
### T4P-PG-07-902cd38899b5

- Template: `T4P-PG-07`; family: `v04_public.pile_group.unit_efficiency_spacing`
- Source: dual_implementation

**Problem**

Piles of diameter 0.6 m, 24 m long, form a square of 4 x 4 at a centre-to-centre spacing of 2.1 m (3.5 diameters) in each direction.
Layering along the piles: medium stiff clay to a depth of 15.6 m with s_u = 47 kPa, then medium stiff clay with s_u = 44 kPa; α equals 1 and 0.55 respectively. The pile heads are at the ground surface.

Neglect negative skin friction and cap bearing. Here c̄_u the thickness-weighted average s_u along the piles, B = Z measured across the outer faces of the piles. Single piles follow the single-pile ultimate capacity Σ α_i s_ui π d h_i over the layers plus 9 s_u π d²/4 at the toe, with the s_u of the clay at the toe; the block follows the block capacity 2L(B + Z)c̄_u + B Z s_u N_c, s_u that of the clay at the toe, N_c = 5(1 + L/(5B))(1 + B/(5Z)) at most 9. We have unit efficiency where the block capacity equals the sum of the single-pile capacities, and the group capacity equal to the lesser of the block capacity and the sum of the single-pile capacities. Compute s_over_d_unit_efficiency, the spacing-to-diameter ratio at unit efficiency, and Q_group_at_s, the group capacity in kN at the stated spacing.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_over_d_unit_efficiency` | 2.31554 | - | ±2 % |
| `Q_group_at_s` | 30035 | kN | ±2 % |

---
### T4P-PG-07-a2a8c362fbaa

- Template: `T4P-PG-07`; family: `v04_public.pile_group.unit_efficiency_spacing`
- Source: dual_implementation

**Problem**

The cap sits on 4 x 4 piles, 0.4 m in diameter and 28 m long, at 3 diameters (1.2 m) centre to centre both ways.
Investigation shows medium stiff clay running from grade to 14 m (s_u 44 kPa, α 0.9), and medium stiff clay (s_u 47 kPa, α 0.65) fills the rest of the pile length and more. Pile embedment is measured from the ground surface, where the heads are.

Neglect negative skin friction and cap bearing. Definitions: unit efficiency where the block capacity equals the sum of the single-pile capacities; group capacity equal to the lesser of the block capacity and the sum of the single-pile capacities. Methods: the single-pile ultimate capacity Σ α_i s_ui π d h_i over the layers plus 9 s_u π d²/4 at the toe, with the s_u of the clay at the toe, and the block capacity 2L(B + Z)c̄_u + B Z s_u N_c, s_u that of the clay at the toe, N_c = 5(1 + L/(5B))(1 + B/(5Z)) at most 9 with c̄_u the thickness-weighted average s_u along the piles and B = Z measured across the outer faces of the piles. Compute the break-even spacing ratio s_over_d_unit_efficiency and the present group capacity Q_group_at_s, kN.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_over_d_unit_efficiency` | 2.32885 | - | ±2 % |
| `Q_group_at_s` | 20596.8 | kN | ±2 % |

---
### T4P-PG-07-b6856ae0c2b7

- Template: `T4P-PG-07`; family: `v04_public.pile_group.unit_efficiency_spacing`
- Source: dual_implementation

**Problem**

Soil profile: 0 to 8 m medium stiff clay (s_u 47 kPa, α 0.95); below 8 m medium stiff clay (s_u 44 kPa, α 0.7), deep. Heads are cut off at the existing ground level.

There are 16 piles in the square, 20 m long, diameter 0.5 m, with 1.625 m (3.25 pile diameters) between neighbouring centres. With the single-pile ultimate capacity Σ α_i s_ui π d h_i over the layers plus 9 s_u π d²/4 at the toe, with the s_u of the clay at the toe and the block capacity 2L(B + Z)c̄_u + B Z s_u N_c, s_u that of the clay at the toe, N_c = 5(1 + L/(5B))(1 + B/(5Z)) at most 9, where c̄_u the thickness-weighted average s_u along the piles and B = Z measured across the outer faces of the piles: unit efficiency where the block capacity equals the sum of the single-pile capacities, and the group capacity equal to the lesser of the block capacity and the sum of the single-pile capacities.

Determine s_over_d_unit_efficiency (dimensionless) and Q_group_at_s (kN) for the layout as designed. Neglect negative skin friction and cap bearing.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_over_d_unit_efficiency` | 2.20518 | - | ±2 % |
| `Q_group_at_s` | 19510.5 | kN | ±2 % |

---
### T4P-PG-07-eb5816e11afe

- Template: `T4P-PG-07`; family: `v04_public.pile_group.unit_efficiency_spacing`
- Source: dual_implementation

**Problem**

The cap sits on 5 x 5 piles, 0.4 m in diameter and 24 m long, at 3 diameters (1.2 m) centre to centre both ways.
The upper 9.6 m is medium stiff clay with s_u 44 kPa and adhesion factor 0.85; under it, stiff clay of s_u 88 kPa (adhesion factor 0.65) continues below the toes. Heads are cut off at the existing ground level.

Neglect negative skin friction and cap bearing. Compare the block capacity 2L(B + Z)c̄_u + B Z s_u N_c, s_u that of the clay at the toe, N_c = 5(1 + L/(5B))(1 + B/(5Z)) at most 9 (B = Z measured across the outer faces of the piles, c̄_u the thickness-weighted average s_u along the piles) with the sum of the single-pile ultimate capacity Σ α_i s_ui π d h_i over the layers plus 9 s_u π d²/4 at the toe, with the s_u of the clay at the toe. One speaks of unit efficiency where the block capacity equals the sum of the single-pile capacities; at the stated spacing take the group capacity equal to the lesser of the block capacity and the sum of the single-pile capacities. Compute s_over_d_unit_efficiency (dimensionless) and Q_group_at_s (kN) for the layout as designed.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_over_d_unit_efficiency` | 2.24708 | - | ±2 % |
| `Q_group_at_s` | 39644.4 | kN | ±2 % |

---
### T4P-PG-07-edc1d0117e8b

- Template: `T4P-PG-07`; family: `v04_public.pile_group.unit_efficiency_spacing`
- Source: dual_implementation

**Problem**

The square group has 25 piles (5 x 5), diameter 0.55 m, embedded length 27 m, spacing 1.65 m = 3 diameters both ways. From the surface, soft clay (s_u = 23 kPa, α = 0.9) extends to 9.4 m; below it lies medium stiff clay (s_u = 41 kPa, α = 0.55) well past the pile toes. Piles start at ground level.

With the single-pile ultimate capacity Σ α_i s_ui π d h_i over the layers plus 9 s_u π d²/4 at the toe, with the s_u of the clay at the toe and the block capacity 2L(B + Z)c̄_u + B Z s_u N_c, s_u that of the clay at the toe, N_c = 5(1 + L/(5B))(1 + B/(5Z)) at most 9, where c̄_u the thickness-weighted average s_u along the piles and B = Z measured across the outer faces of the piles: unit efficiency where the block capacity equals the sum of the single-pile capacities, and the group capacity equal to the lesser of the block capacity and the sum of the single-pile capacities. Report s_over_d_unit_efficiency (dimensionless) and Q_group_at_s (kN) for the layout as designed. Neglect negative skin friction and cap bearing.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s_over_d_unit_efficiency` | 2.00804 | - | ±2 % |
| `Q_group_at_s` | 27740.9 | kN | ±2 % |

---
### T4P-PG-08-37e3eade99a1

- Template: `T4P-PG-08`; family: `v04_public.pile_group.neutral_plane`
- Source: dual_implementation

**Problem**

Layer by layer: fill 3 m (γ = 18.1 kN/m³, β = 0.29); soft clay 17 m, consolidating (γ_sat = 16.2 kN/m³, β = 0.3); bearing sand, penetrated 7 m (γ_sat = 20.3 kN/m³, β = 0.3); toe bearing factor N_t = 25. The water table is at the top of the clay, the original ground surface; the fill is above it. Take γ_w = 9.81 kN/m³.

16 closed-end piles of 0.5 m diameter, length 27 m, hold up a viaduct pier; the sustained load is 1090 kN on each pile. Conventions: depths measured from the pile head at the top of the fill; each pile treated on its own, without group interaction; a unit shaft resistance f_s = β σ'_v, acting down above the neutral plane and up below it; a toe resistance N_t σ'_v A_toe with σ'_v at the toe. Solve for the neutral plane at the depth where the permanent load plus the negative shaft resistance above it equals the positive shaft resistance below it plus the toe resistance, then the dragload equal to the negative shaft resistance accumulated from the pile head to the neutral plane.

Determine two values: z_neutral (m below the pile head) and dragload (kN per pile). Neglect cap bearing.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `z_neutral` | 18.8103 | m | ±2 % |
| `dragload` | 818.009 | kN | ±2 % |

---
### T4P-PG-08-53e86cfd21ef

- Template: `T4P-PG-08`; family: `v04_public.pile_group.neutral_plane`
- Source: dual_implementation

**Problem**

An abutment is founded on 16 steel pipe piles (4 x 4), closed at the toe, 0.55 m wide and 23.5 m long; dead load gives each one 1150 kN.
From the pile head down: fill, 3 m, γ 19.1 kN/m³, β 0.29; soft clay still settling under the fill, 15 m, γ_sat 17.2 kN/m³, β 0.3; then sand to the toe, 5.5 m, γ_sat 20.2 kN/m³, β 0.3, with toe factor N_t = 20. The fill is dry, and the phreatic surface sits where the clay begins; γ_w = 9.81 kN/m³.

Neglect cap bearing. Conventions: depths measured from the pile head at the top of the fill; each pile treated on its own, without group interaction; a unit shaft resistance f_s = β σ'_v, acting down above the neutral plane and up below it; a toe resistance N_t σ'_v A_toe with σ'_v at the toe. Solve for the neutral plane at the depth where the permanent load plus the negative shaft resistance above it equals the positive shaft resistance below it plus the toe resistance, then the dragload equal to the negative shaft resistance accumulated from the pile head to the neutral plane. Compute the depth z_neutral (m) of the maximum axial load and the force dragload (kN) on a single pile.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `z_neutral` | 15.3298 | m | ±2 % |
| `dragload` | 700.467 | kN | ±2 % |

---
### T4P-PG-08-76f6536c8770

- Template: `T4P-PG-08`; family: `v04_public.pile_group.neutral_plane`
- Source: dual_implementation

**Problem**

An abutment is founded on 16 steel pipe piles (4 x 4), closed at the toe, 0.4 m wide and 14.5 m long; dead load gives each one 410 kN. Layer by layer: fill 4.5 m (γ = 18.7 kN/m³, β = 0.29); soft clay 6 m, consolidating (γ_sat = 15.9 kN/m³, β = 0.29); bearing sand, penetrated 4 m (γ_sat = 20.4 kN/m³, β = 0.3); toe bearing factor N_t = 25. The water table is at the top of the clay, the original ground surface; the fill is above it. Take γ_w = 9.81 kN/m³.

Conventions: depths measured from the pile head at the top of the fill; each pile treated on its own, without group interaction; a unit shaft resistance f_s = β σ'_v, acting down above the neutral plane and up below it; a toe resistance N_t σ'_v A_toe with σ'_v at the toe. Solve for the neutral plane at the depth where the permanent load plus the negative shaft resistance above it equals the positive shaft resistance below it plus the toe resistance, then the dragload equal to the negative shaft resistance accumulated from the pile head to the neutral plane. Report how deep the balance point lies, as z_neutral in metres, and the downward force the settling soil puts on each pile, as dragload in kN. Neglect cap bearing.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `z_neutral` | 10.7524 | m | ±2 % |
| `dragload` | 304.559 | kN | ±2 % |

---
### T4P-PG-08-8906384be393

- Template: `T4P-PG-08`; family: `v04_public.pile_group.neutral_plane`
- Source: dual_implementation

**Problem**

The pier rests on 3 x 3 driven piles of diameter 0.6 m and length 27.5 m, with 1270 kN of permanent load per pile.
From the pile head down: fill, 3.5 m, γ 17.7 kN/m³, β 0.3; soft clay still settling under the fill, 19 m, γ_sat 15.9 kN/m³, β 0.3; then sand to the toe, 5 m, γ_sat 19.4 kN/m³, β 0.29, with toe factor N_t = 20. The water table is at the top of the clay, the original ground surface; the fill is above it. Take γ_w = 9.81 kN/m³.

Neglect cap bearing. Analyse by the unified approach. Find the neutral plane at the depth where the permanent load plus the negative shaft resistance above it equals the positive shaft resistance below it plus the toe resistance. Assume a unit shaft resistance f_s = β σ'_v, acting down above the neutral plane and up below it, a toe resistance N_t σ'_v A_toe with σ'_v at the toe; report the dragload equal to the negative shaft resistance accumulated from the pile head to the neutral plane; depths measured from the pile head at the top of the fill, each pile treated on its own, without group interaction. Compute two values: z_neutral (m below the pile head) and dragload (kN per pile).

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `z_neutral` | 18.2507 | m | ±2 % |
| `dragload` | 952.71 | kN | ±2 % |

---
### T4P-PG-08-89d85e3ec06d

- Template: `T4P-PG-08`; family: `v04_public.pile_group.neutral_plane`
- Source: dual_implementation

**Problem**

Each pile of the 3 x 3 group (18.5 m long, 0.55 m in diameter, closed-ended) takes a sustained load of 840 kN.
From the pile head down: fill, 4.5 m, γ 17.5 kN/m³, β 0.29; soft clay still settling under the fill, 6 m, γ_sat 17.3 kN/m³, β 0.3; then sand to the toe, 8 m, γ_sat 21.3 kN/m³, β 0.3, with toe factor N_t = 25. Water level: at the fill-clay contact. Use γ_w = 9.81 kN/m³.

Neglect cap bearing. Locate the neutral plane at the depth where the permanent load plus the negative shaft resistance above it equals the positive shaft resistance below it plus the toe resistance. Take a unit shaft resistance f_s = β σ'_v, acting down above the neutral plane and up below it, a toe resistance N_t σ'_v A_toe with σ'_v at the toe, and the dragload equal to the negative shaft resistance accumulated from the pile head to the neutral plane; depths measured from the pile head at the top of the fill; each pile treated on its own, without group interaction. Compute two values: z_neutral (m below the pile head) and dragload (kN per pile).

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `z_neutral` | 15.2341 | m | ±2 % |
| `dragload` | 773.876 | kN | ±2 % |

---
### T4P-PG-08-8f6b4e577cbe

- Template: `T4P-PG-08`; family: `v04_public.pile_group.neutral_plane`
- Source: dual_implementation

**Problem**

Wanted: two values: z_neutral (m below the pile head) and dragload (kN per pile).

The sand that bears the toes (penetration 3 m, γ_sat = 20.4 kN/m³, β = 0.3, N_t = 30) lies under 7 m of soft clay (γ_sat = 16.2 kN/m³, β = 0.29) that is settling beneath 3.5 m of fresh fill (γ = 18.7 kN/m³, β = 0.3). Below the fill everything is submerged: the water table is at the clay surface; use γ_w = 9.81 kN/m³. The pier rests on 3 x 3 driven piles of diameter 0.5 m and length 13.5 m, with 670 kN of permanent load per pile.

With each pile treated on its own, without group interaction and depths measured from the pile head at the top of the fill: a unit shaft resistance f_s = β σ'_v, acting down above the neutral plane and up below it; a toe resistance N_t σ'_v A_toe with σ'_v at the toe; the neutral plane at the depth where the permanent load plus the negative shaft resistance above it equals the positive shaft resistance below it plus the toe resistance; the dragload equal to the negative shaft resistance accumulated from the pile head to the neutral plane. Neglect cap bearing.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `z_neutral` | 10.5995 | m | ±2 % |
| `dragload` | 339.183 | kN | ±2 % |

---
### T4P-PG-08-a10a7f3c3305

- Template: `T4P-PG-08`; family: `v04_public.pile_group.neutral_plane`
- Source: dual_implementation

**Problem**

The pier rests on 4 x 4 driven piles of diameter 0.55 m and length 16.5 m, with 520 kN of permanent load per pile.
An embankment of granular fill, 2 m high, unit weight 15 kN/m³ and β 0.28, now loads 8 m of soft clay (γ_sat 15.9 kN/m³, β 0.3) that will keep settling. The pile toes are 6.5 m into the sand beneath (γ_sat 19.3 kN/m³, β 0.29, N_t 30). Pore pressures are hydrostatic from the old ground surface, under the fill; take γ_w = 9.81 kN/m³.

Neglect cap bearing. Conventions: depths measured from the pile head at the top of the fill; each pile treated on its own, without group interaction; a unit shaft resistance f_s = β σ'_v, acting down above the neutral plane and up below it; a toe resistance N_t σ'_v A_toe with σ'_v at the toe. Solve for the neutral plane at the depth where the permanent load plus the negative shaft resistance above it equals the positive shaft resistance below it plus the toe resistance, then the dragload equal to the negative shaft resistance accumulated from the pile head to the neutral plane. Compute two values: z_neutral (m below the pile head) and dragload (kN per pile).

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `z_neutral` | 15.6508 | m | ±2 % |
| `dragload` | 538.762 | kN | ±2 % |

---
### T4P-PG-08-bd6067d56b6f

- Template: `T4P-PG-08`; family: `v04_public.pile_group.neutral_plane`
- Source: dual_implementation

**Problem**

9 closed-end piles of 0.35 m diameter, length 30 m, hold up a viaduct pier; the sustained load is 890 kN on each pile. An embankment of granular fill, 4 m high, unit weight 17.9 kN/m³ and β 0.3, now loads 18 m of soft clay (γ_sat 16.3 kN/m³, β 0.29) that will keep settling. The pile toes are 8 m into the sand beneath (γ_sat 22.4 kN/m³, β 0.3, N_t 20). Below the fill everything is submerged: the water table is at the clay surface; use γ_w = 9.81 kN/m³.

Use the neutral plane at the depth where the permanent load plus the negative shaft resistance above it equals the positive shaft resistance below it plus the toe resistance, with a unit shaft resistance f_s = β σ'_v, acting down above the neutral plane and up below it and a toe resistance N_t σ'_v A_toe with σ'_v at the toe; the dragload equal to the negative shaft resistance accumulated from the pile head to the neutral plane. Take depths measured from the pile head at the top of the fill, each pile treated on its own, without group interaction. Report dragload in kN per pile and the depth z_neutral, in m, at which the pile load is largest. Neglect cap bearing.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `z_neutral` | 17.5184 | m | ±2 % |
| `dragload` | 544.975 | kN | ±2 % |

---
### T4P-PG-08-c8436d687b97

- Template: `T4P-PG-08`; family: `v04_public.pile_group.neutral_plane`
- Source: dual_implementation

**Problem**

Permanent load per pile: 950 kN, on 3 x 3 piles 0.5 m across driven 23 m from the top of the fill.
Layer by layer: fill 5 m (γ = 20.3 kN/m³, β = 0.3); soft clay 11 m, consolidating (γ_sat = 16.2 kN/m³, β = 0.29); bearing sand, penetrated 7 m (γ_sat = 20.5 kN/m³, β = 0.3); toe bearing factor N_t = 25. Water level: at the fill-clay contact. Use γ_w = 9.81 kN/m³.

Neglect cap bearing. Conventions: depths measured from the pile head at the top of the fill; each pile treated on its own, without group interaction; a unit shaft resistance f_s = β σ'_v, acting down above the neutral plane and up below it; a toe resistance N_t σ'_v A_toe with σ'_v at the toe. Solve for the neutral plane at the depth where the permanent load plus the negative shaft resistance above it equals the positive shaft resistance below it plus the toe resistance, then the dragload equal to the negative shaft resistance accumulated from the pile head to the neutral plane. Compute the depth z_neutral (m) of the maximum axial load and the force dragload (kN) on a single pile.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `z_neutral` | 16.8802 | m | ±2 % |
| `dragload` | 877.487 | kN | ±2 % |

---
