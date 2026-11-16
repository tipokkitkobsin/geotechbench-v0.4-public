# Seepage (`seepage`)

122 items, sorted by problem id.

---
### M4P-311

- Template: `usace-em-1110-2-1901__b-5f-example-2`; family: `manual_v04.usace-em-1110-2-1901`
- Source: EM 1110-2-1901 Seepage Analysis and Control for Dams (1986), B-5f Example 2, p. B-21, B-22, B-23, B-24

**Problem**

Example 2. This example will illustrate the method of fragment procedure for unconfined flow problems. The example is obtained from John H. Overton Lock and Dam (U. S. Army Engineer District, St. Louis 1978). The problem is to locate the free surface in the closure dam and to determine the quantity of flow through the dam under steady state conditions. The dimensions of the structure shown in figure B-17 are after the material has been transformed to account for soil anisotropy. This sample problem assumes an impervious boundary at the base of the dam. To account for some flow under the dam, the impervious boundary could be lowered. By lowering the boundary to the lowest possible point, bounds for the problem would be established. There are three fragment types in this earthen embankment. Region 1 is a type VIII fragment while region 2 is a type VII fragment and region 3 is a type IX fragment. Figure B-17 (transformed section of John H. Overton closure dam): impervious base at EL. 26; crest at EL. 63 with crest width b = 133 FT; upstream water surface EL. 58, h1 (32 FT); h0 (37 FT) from the base to the crest; upstream slope angle α = 19.9°; downstream slope angle β = 26.5°; tailwater EL. 40, h2 (14 FT); K = 500 x 10^-4 CM/SEC = 141.7 FT/DAY. In the figure, h is the height of the free surface above the base at the upstream end of region 2 (the vertical through the upstream crest edge), a2 is the height of the seepage exit point on the downstream slope above the tailwater, and L is the length of region 2 between the upstream crest edge and the vertical through the exit point. Use the method of fragments with continuity of flow Q through the three regions. Region 1 (type VIII fragment, Eq. B-18): Q = k (h1 - h)/cot α · ln[hd/(hd - h)] with h1 = 32 ft, hd = 37 ft and cot α = 2.76. Region 2 (type VII fragment, Eq. B-15 with the upstream and downstream heads h and a2 + h2): Q = k [h^2 - (a2 + h2)^2]/(2L). Region 3 (type IX fragment, Eq. B-19): Q = k a2/cot β · [1 + ln((a2 + h2)/a2)] with cot β = 2 and h2 = 14 ft. From the embankment geometry (Eq. B-26), L = b + cot β [hd - (a2 + h2)] with b = 133 ft. ln is the natural logarithm. Solve the equations simultaneously for h, a2, Q/k and L; the flow uses k = 141.7 ft/day. Determine the height h of the free surface at the upstream end of region 2, in ft.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `h_ft` | 28.9 | ft | ±5 % |

---
### M4P-312

- Template: `usace-em-1110-2-1901__b-5f-example-2`; family: `manual_v04.usace-em-1110-2-1901`
- Source: EM 1110-2-1901 Seepage Analysis and Control for Dams (1986), B-5f Example 2, p. B-21, B-22, B-23, B-24

**Problem**

Example 2. This example will illustrate the method of fragment procedure for unconfined flow problems. The example is obtained from John H. Overton Lock and Dam (U. S. Army Engineer District, St. Louis 1978). The problem is to locate the free surface in the closure dam and to determine the quantity of flow through the dam under steady state conditions. The dimensions of the structure shown in figure B-17 are after the material has been transformed to account for soil anisotropy. This sample problem assumes an impervious boundary at the base of the dam. To account for some flow under the dam, the impervious boundary could be lowered. By lowering the boundary to the lowest possible point, bounds for the problem would be established. There are three fragment types in this earthen embankment. Region 1 is a type VIII fragment while region 2 is a type VII fragment and region 3 is a type IX fragment. Figure B-17 (transformed section of John H. Overton closure dam): impervious base at EL. 26; crest at EL. 63 with crest width b = 133 FT; upstream water surface EL. 58, h1 (32 FT); h0 (37 FT) from the base to the crest; upstream slope angle α = 19.9°; downstream slope angle β = 26.5°; tailwater EL. 40, h2 (14 FT); K = 500 x 10^-4 CM/SEC = 141.7 FT/DAY. In the figure, h is the height of the free surface above the base at the upstream end of region 2 (the vertical through the upstream crest edge), a2 is the height of the seepage exit point on the downstream slope above the tailwater, and L is the length of region 2 between the upstream crest edge and the vertical through the exit point. Use the method of fragments with continuity of flow Q through the three regions. Region 1 (type VIII fragment, Eq. B-18): Q = k (h1 - h)/cot α · ln[hd/(hd - h)] with h1 = 32 ft, hd = 37 ft and cot α = 2.76. Region 2 (type VII fragment, Eq. B-15 with the upstream and downstream heads h and a2 + h2): Q = k [h^2 - (a2 + h2)^2]/(2L). Region 3 (type IX fragment, Eq. B-19): Q = k a2/cot β · [1 + ln((a2 + h2)/a2)] with cot β = 2 and h2 = 14 ft. From the embankment geometry (Eq. B-26), L = b + cot β [hd - (a2 + h2)] with b = 133 ft. ln is the natural logarithm. Solve the equations simultaneously for h, a2, Q/k and L; the flow uses k = 141.7 ft/day. Determine the height a2 of the seepage exit point above the tailwater on the downstream slope, in ft.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `a2_ft` | 0.9 | ft | ±5.56 % |

---
### M4P-313

- Template: `usace-em-1110-2-1901__b-5f-example-2`; family: `manual_v04.usace-em-1110-2-1901`
- Source: EM 1110-2-1901 Seepage Analysis and Control for Dams (1986), B-5f Example 2, p. B-21, B-22, B-23, B-24

**Problem**

Example 2. This example will illustrate the method of fragment procedure for unconfined flow problems. The example is obtained from John H. Overton Lock and Dam (U. S. Army Engineer District, St. Louis 1978). The problem is to locate the free surface in the closure dam and to determine the quantity of flow through the dam under steady state conditions. The dimensions of the structure shown in figure B-17 are after the material has been transformed to account for soil anisotropy. This sample problem assumes an impervious boundary at the base of the dam. To account for some flow under the dam, the impervious boundary could be lowered. By lowering the boundary to the lowest possible point, bounds for the problem would be established. There are three fragment types in this earthen embankment. Region 1 is a type VIII fragment while region 2 is a type VII fragment and region 3 is a type IX fragment. Figure B-17 (transformed section of John H. Overton closure dam): impervious base at EL. 26; crest at EL. 63 with crest width b = 133 FT; upstream water surface EL. 58, h1 (32 FT); h0 (37 FT) from the base to the crest; upstream slope angle α = 19.9°; downstream slope angle β = 26.5°; tailwater EL. 40, h2 (14 FT); K = 500 x 10^-4 CM/SEC = 141.7 FT/DAY. In the figure, h is the height of the free surface above the base at the upstream end of region 2 (the vertical through the upstream crest edge), a2 is the height of the seepage exit point on the downstream slope above the tailwater, and L is the length of region 2 between the upstream crest edge and the vertical through the exit point. Use the method of fragments with continuity of flow Q through the three regions. Region 1 (type VIII fragment, Eq. B-18): Q = k (h1 - h)/cot α · ln[hd/(hd - h)] with h1 = 32 ft, hd = 37 ft and cot α = 2.76. Region 2 (type VII fragment, Eq. B-15 with the upstream and downstream heads h and a2 + h2): Q = k [h^2 - (a2 + h2)^2]/(2L). Region 3 (type IX fragment, Eq. B-19): Q = k a2/cot β · [1 + ln((a2 + h2)/a2)] with cot β = 2 and h2 = 14 ft. From the embankment geometry (Eq. B-26), L = b + cot β [hd - (a2 + h2)] with b = 133 ft. ln is the natural logarithm. Solve the equations simultaneously for h, a2, Q/k and L; the flow uses k = 141.7 ft/day. Determine the flow ratio Q/k through the dam, in ft.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_over_k_ft` | 1.71 | ft | ±5 % |

---
### M4P-314

- Template: `usace-em-1110-2-1901__b-5f-example-2`; family: `manual_v04.usace-em-1110-2-1901`
- Source: EM 1110-2-1901 Seepage Analysis and Control for Dams (1986), B-5f Example 2, p. B-21, B-22, B-23, B-24

**Problem**

Example 2. This example will illustrate the method of fragment procedure for unconfined flow problems. The example is obtained from John H. Overton Lock and Dam (U. S. Army Engineer District, St. Louis 1978). The problem is to locate the free surface in the closure dam and to determine the quantity of flow through the dam under steady state conditions. The dimensions of the structure shown in figure B-17 are after the material has been transformed to account for soil anisotropy. This sample problem assumes an impervious boundary at the base of the dam. To account for some flow under the dam, the impervious boundary could be lowered. By lowering the boundary to the lowest possible point, bounds for the problem would be established. There are three fragment types in this earthen embankment. Region 1 is a type VIII fragment while region 2 is a type VII fragment and region 3 is a type IX fragment. Figure B-17 (transformed section of John H. Overton closure dam): impervious base at EL. 26; crest at EL. 63 with crest width b = 133 FT; upstream water surface EL. 58, h1 (32 FT); h0 (37 FT) from the base to the crest; upstream slope angle α = 19.9°; downstream slope angle β = 26.5°; tailwater EL. 40, h2 (14 FT); K = 500 x 10^-4 CM/SEC = 141.7 FT/DAY. In the figure, h is the height of the free surface above the base at the upstream end of region 2 (the vertical through the upstream crest edge), a2 is the height of the seepage exit point on the downstream slope above the tailwater, and L is the length of region 2 between the upstream crest edge and the vertical through the exit point. Use the method of fragments with continuity of flow Q through the three regions. Region 1 (type VIII fragment, Eq. B-18): Q = k (h1 - h)/cot α · ln[hd/(hd - h)] with h1 = 32 ft, hd = 37 ft and cot α = 2.76. Region 2 (type VII fragment, Eq. B-15 with the upstream and downstream heads h and a2 + h2): Q = k [h^2 - (a2 + h2)^2]/(2L). Region 3 (type IX fragment, Eq. B-19): Q = k a2/cot β · [1 + ln((a2 + h2)/a2)] with cot β = 2 and h2 = 14 ft. From the embankment geometry (Eq. B-26), L = b + cot β [hd - (a2 + h2)] with b = 133 ft. ln is the natural logarithm. Solve the equations simultaneously for h, a2, Q/k and L; the flow uses k = 141.7 ft/day. Determine the estimated flow Q through the dam, in ft3/day per ft of dam.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_ft3_per_day_per_ft` | 242.4 | ft3/day/ft | ±5 % |

---
### M4P-321

- Template: `usace-em-1110-2-1901__fig-4-10`; family: `manual_v04.usace-em-1110-2-1901`
- Source: EM 1110-2-1901 Seepage Analysis and Control for Dams (1986), Fig 4-10, p. 4-16

**Problem**

Figure 4-10. Example of technique for developing a flow net for an anisotropic foundation. (a) True cross section of dam: an impervious dam (k → 0) with a 20-ft crest, upstream and downstream slopes of 2½:1 and a base 220 ft wide rests on an anisotropic foundation, kh = 100 kv, 40 ft thick over an impervious boundary. The net head across the dam is h = 36 ft (reservoir level above the tailwater level at the ground surface). (b) A flow net is drawn on the transformed section and (c) transposed to the true scale to obtain the seepage quantity and the exit gradient at the downstream toe. Draw the flow net on a transformed section whose horizontal dimensions are multiplied by the horizontal transformation factor √(kv/kh) (the dam base becomes 22 ft wide; the 40-ft depth is unchanged). Use the transformed permeability k' = √(kv·kh), and the seepage per unit length of dam q = k' h (Nf/Nd). The squared flow net on the transformed section (Figure 4-10(b)) has Nf = 6.65 flow channels (six full channels and a 0.65 flow channel) and Nd = 10 equipotential drops. In the toe area of the flow net transposed to true scale (Figure 4-10(c), toe area enlarged), the last equipotential drop occupies a length ΔL = 3.0 ft along the exit face; the exit gradient is ie = Δh/ΔL with Δh the head lost in one drop. Determine the seepage quantity per unit length of dam expressed as q/k', in ft (q = (q/k')·k').

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_over_k_prime_ft` | 23.9 | ft | ±0.5 % |

---
### M4P-322

- Template: `usace-em-1110-2-1901__fig-4-10`; family: `manual_v04.usace-em-1110-2-1901`
- Source: EM 1110-2-1901 Seepage Analysis and Control for Dams (1986), Fig 4-10, p. 4-16

**Problem**

Figure 4-10. Example of technique for developing a flow net for an anisotropic foundation. (a) True cross section of dam: an impervious dam (k → 0) with a 20-ft crest, upstream and downstream slopes of 2½:1 and a base 220 ft wide rests on an anisotropic foundation, kh = 100 kv, 40 ft thick over an impervious boundary. The net head across the dam is h = 36 ft (reservoir level above the tailwater level at the ground surface). (b) A flow net is drawn on the transformed section and (c) transposed to the true scale to obtain the seepage quantity and the exit gradient at the downstream toe. Draw the flow net on a transformed section whose horizontal dimensions are multiplied by the horizontal transformation factor √(kv/kh) (the dam base becomes 22 ft wide; the 40-ft depth is unchanged). Use the transformed permeability k' = √(kv·kh), and the seepage per unit length of dam q = k' h (Nf/Nd). The squared flow net on the transformed section (Figure 4-10(b)) has Nf = 6.65 flow channels (six full channels and a 0.65 flow channel) and Nd = 10 equipotential drops. In the toe area of the flow net transposed to true scale (Figure 4-10(c), toe area enlarged), the last equipotential drop occupies a length ΔL = 3.0 ft along the exit face; the exit gradient is ie = Δh/ΔL with Δh the head lost in one drop. Determine the exit gradient ie at the downstream toe (dimensionless).

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `i_exit` | 1.2 | dimensionless | ±4.17 % |

---
### M4P-331

- Template: `usace-em-1110-2-1901__fig-6-15`; family: `manual_v04.usace-em-1110-2-1901`
- Source: EM 1110-2-1901 Seepage Analysis and Control for Dams (1986), Fig 6-15, p. 6-14, 6-15, 6-16

**Problem**

A composite embankment section (Figure 6-15) has zone 1 with permeability k1 and zone 2 with permeability k2; the section was assumed to have k2 = 5k1. The head h between the reservoir level and the tailwater level is divided into equal increments Δh, and a trial flow net is drawn with squares in zone 1 and rectangles in zone 2. To check the trial flow net, count the number of full flow channels between any two adjacent equipotential lines in zone 1 (nf-1) and in zone 2 (nf-2). In the first trial flow net (figure 6-15a), nf-1 = 4.0, and nf-2, equal to the width-to-length ratio d/c of the figures in zone 2, is 0.5. In the second trial flow net (figure 6-15b), nf-1 = 3.5 and nf-2 = 0.7. Calculate the actual ratio of k2/k1 for each trial flow net. The actual permeability ratio of a trial composite flow net follows from equal seepage in both zones, q = k1 h (nf-1/nd) = k2 h (nf-2/nd), so k2/k1 = nf-1/nf-2. Determine the actual ratio k2/k1 for the first trial flow net (figure 6-15a) (dimensionless).

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `k2_over_k1_trial1` | 8 | dimensionless | ±1 % |

---
### M4P-341

- Template: `usace-em-1110-2-1901__fig-6-8`; family: `manual_v04.usace-em-1110-2-1901`
- Source: EM 1110-2-1901 Seepage Analysis and Control for Dams (1986), Fig 6-8, p. 6-2, 6-7, 6-8, 6-9

**Problem**

Example: Determine the quantity of seepage, q, a0, and h1, using Pavlovsky's solution for the dam shown above. Compare with Schaffernak-Van Iterson and L. Casagrande Method, figure 6-2. For this case: cot α = cot β = 3 b = 20' hd = 80' hw = 70' h0 = 0 k = 0.002 ft/min. The dam shown (Figure 6-8) is a homogeneous embankment on an impervious foundation: reservoir depth 70 ft, freeboard 10 ft to the crest, crest width 20 ft, upstream and downstream slopes 1 vertical on 3 horizontal, no tailwater. A. Pavlovsky's solution (h0 = 0): a0 and h1 are the intersection of Eq. 6-5, a0 = (cot α/cot β)(hw - h1) ln[hd/(hd - h1)], and Eq. 6-6, a0 = b/cot α + hd - √[(b/cot α + hd)^2 - h1^2]; then q = k a0/cot α (Eq. 6-4). ln is the natural logarithm; a0 is the height of the seepage exit point on the downstream slope and h1 the height of the line of seepage at the upstream crest edge. B. Schaffernak-Van Iterson (Figure 6-2, α < 30°): a = d/cos α - √(d^2/cos^2 α - h^2/sin^2 α) and q = k a sin α tan α, where α is the downstream slope angle (cot α = 3, α = 18°26'), h = hw = 70 ft, and d is the horizontal distance from the point 0.3m upstream of the intersection of the reservoir surface with the upstream slope to the downstream toe, m being the horizontal projection of the wetted upstream slope. C. L. Casagrande (Figure 6-2): a = s0 - √(s0^2 - h^2/sin^2 α) with s0 = √(d^2 + h^2) (α ≤ 60°) and q = k a sin^2 α. Determine a0 by Pavlovsky's solution, in ft.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `a0_ft` | 18.3 | ft | ±5 % |

---
### M4P-342

- Template: `usace-em-1110-2-1901__fig-6-8`; family: `manual_v04.usace-em-1110-2-1901`
- Source: EM 1110-2-1901 Seepage Analysis and Control for Dams (1986), Fig 6-8, p. 6-2, 6-7, 6-8, 6-9

**Problem**

Example: Determine the quantity of seepage, q, a0, and h1, using Pavlovsky's solution for the dam shown above. Compare with Schaffernak-Van Iterson and L. Casagrande Method, figure 6-2. For this case: cot α = cot β = 3 b = 20' hd = 80' hw = 70' h0 = 0 k = 0.002 ft/min. The dam shown (Figure 6-8) is a homogeneous embankment on an impervious foundation: reservoir depth 70 ft, freeboard 10 ft to the crest, crest width 20 ft, upstream and downstream slopes 1 vertical on 3 horizontal, no tailwater. A. Pavlovsky's solution (h0 = 0): a0 and h1 are the intersection of Eq. 6-5, a0 = (cot α/cot β)(hw - h1) ln[hd/(hd - h1)], and Eq. 6-6, a0 = b/cot α + hd - √[(b/cot α + hd)^2 - h1^2]; then q = k a0/cot α (Eq. 6-4). ln is the natural logarithm; a0 is the height of the seepage exit point on the downstream slope and h1 the height of the line of seepage at the upstream crest edge. B. Schaffernak-Van Iterson (Figure 6-2, α < 30°): a = d/cos α - √(d^2/cos^2 α - h^2/sin^2 α) and q = k a sin α tan α, where α is the downstream slope angle (cot α = 3, α = 18°26'), h = hw = 70 ft, and d is the horizontal distance from the point 0.3m upstream of the intersection of the reservoir surface with the upstream slope to the downstream toe, m being the horizontal projection of the wetted upstream slope. C. L. Casagrande (Figure 6-2): a = s0 - √(s0^2 - h^2/sin^2 α) with s0 = √(d^2 + h^2) (α ≤ 60°) and q = k a sin^2 α. Determine h1 by Pavlovsky's solution, in ft.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `h1_ft` | 52.7 | ft | ±5 % |

---
### M4P-343

- Template: `usace-em-1110-2-1901__fig-6-8`; family: `manual_v04.usace-em-1110-2-1901`
- Source: EM 1110-2-1901 Seepage Analysis and Control for Dams (1986), Fig 6-8, p. 6-2, 6-7, 6-8, 6-9

**Problem**

Example: Determine the quantity of seepage, q, a0, and h1, using Pavlovsky's solution for the dam shown above. Compare with Schaffernak-Van Iterson and L. Casagrande Method, figure 6-2. For this case: cot α = cot β = 3 b = 20' hd = 80' hw = 70' h0 = 0 k = 0.002 ft/min. The dam shown (Figure 6-8) is a homogeneous embankment on an impervious foundation: reservoir depth 70 ft, freeboard 10 ft to the crest, crest width 20 ft, upstream and downstream slopes 1 vertical on 3 horizontal, no tailwater. A. Pavlovsky's solution (h0 = 0): a0 and h1 are the intersection of Eq. 6-5, a0 = (cot α/cot β)(hw - h1) ln[hd/(hd - h1)], and Eq. 6-6, a0 = b/cot α + hd - √[(b/cot α + hd)^2 - h1^2]; then q = k a0/cot α (Eq. 6-4). ln is the natural logarithm; a0 is the height of the seepage exit point on the downstream slope and h1 the height of the line of seepage at the upstream crest edge. B. Schaffernak-Van Iterson (Figure 6-2, α < 30°): a = d/cos α - √(d^2/cos^2 α - h^2/sin^2 α) and q = k a sin α tan α, where α is the downstream slope angle (cot α = 3, α = 18°26'), h = hw = 70 ft, and d is the horizontal distance from the point 0.3m upstream of the intersection of the reservoir surface with the upstream slope to the downstream toe, m being the horizontal projection of the wetted upstream slope. C. L. Casagrande (Figure 6-2): a = s0 - √(s0^2 - h^2/sin^2 α) with s0 = √(d^2 + h^2) (α ≤ 60°) and q = k a sin^2 α. Determine the quantity of seepage q by Pavlovsky's solution, in ft3/min per ft of embankment length.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_pavlovsky_ft3_per_min_per_ft` | 0.0122 | ft3/min/ft | ±5 % |

---
### M4P-344

- Template: `usace-em-1110-2-1901__fig-6-8`; family: `manual_v04.usace-em-1110-2-1901`
- Source: EM 1110-2-1901 Seepage Analysis and Control for Dams (1986), Fig 6-8, p. 6-2, 6-7, 6-8, 6-9

**Problem**

Example: Determine the quantity of seepage, q, a0, and h1, using Pavlovsky's solution for the dam shown above. Compare with Schaffernak-Van Iterson and L. Casagrande Method, figure 6-2. For this case: cot α = cot β = 3 b = 20' hd = 80' hw = 70' h0 = 0 k = 0.002 ft/min. The dam shown (Figure 6-8) is a homogeneous embankment on an impervious foundation: reservoir depth 70 ft, freeboard 10 ft to the crest, crest width 20 ft, upstream and downstream slopes 1 vertical on 3 horizontal, no tailwater. A. Pavlovsky's solution (h0 = 0): a0 and h1 are the intersection of Eq. 6-5, a0 = (cot α/cot β)(hw - h1) ln[hd/(hd - h1)], and Eq. 6-6, a0 = b/cot α + hd - √[(b/cot α + hd)^2 - h1^2]; then q = k a0/cot α (Eq. 6-4). ln is the natural logarithm; a0 is the height of the seepage exit point on the downstream slope and h1 the height of the line of seepage at the upstream crest edge. B. Schaffernak-Van Iterson (Figure 6-2, α < 30°): a = d/cos α - √(d^2/cos^2 α - h^2/sin^2 α) and q = k a sin α tan α, where α is the downstream slope angle (cot α = 3, α = 18°26'), h = hw = 70 ft, and d is the horizontal distance from the point 0.3m upstream of the intersection of the reservoir surface with the upstream slope to the downstream toe, m being the horizontal projection of the wetted upstream slope. C. L. Casagrande (Figure 6-2): a = s0 - √(s0^2 - h^2/sin^2 α) with s0 = √(d^2 + h^2) (α ≤ 60°) and q = k a sin^2 α. Determine the distance d for the Schaffernak-Van Iterson and L. Casagrande solutions, in ft.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `d_ft` | 353 | ft | ±0.5 % |

---
### M4P-345

- Template: `usace-em-1110-2-1901__fig-6-8`; family: `manual_v04.usace-em-1110-2-1901`
- Source: EM 1110-2-1901 Seepage Analysis and Control for Dams (1986), Fig 6-8, p. 6-2, 6-7, 6-8, 6-9

**Problem**

Example: Determine the quantity of seepage, q, a0, and h1, using Pavlovsky's solution for the dam shown above. Compare with Schaffernak-Van Iterson and L. Casagrande Method, figure 6-2. For this case: cot α = cot β = 3 b = 20' hd = 80' hw = 70' h0 = 0 k = 0.002 ft/min. The dam shown (Figure 6-8) is a homogeneous embankment on an impervious foundation: reservoir depth 70 ft, freeboard 10 ft to the crest, crest width 20 ft, upstream and downstream slopes 1 vertical on 3 horizontal, no tailwater. A. Pavlovsky's solution (h0 = 0): a0 and h1 are the intersection of Eq. 6-5, a0 = (cot α/cot β)(hw - h1) ln[hd/(hd - h1)], and Eq. 6-6, a0 = b/cot α + hd - √[(b/cot α + hd)^2 - h1^2]; then q = k a0/cot α (Eq. 6-4). ln is the natural logarithm; a0 is the height of the seepage exit point on the downstream slope and h1 the height of the line of seepage at the upstream crest edge. B. Schaffernak-Van Iterson (Figure 6-2, α < 30°): a = d/cos α - √(d^2/cos^2 α - h^2/sin^2 α) and q = k a sin α tan α, where α is the downstream slope angle (cot α = 3, α = 18°26'), h = hw = 70 ft, and d is the horizontal distance from the point 0.3m upstream of the intersection of the reservoir surface with the upstream slope to the downstream toe, m being the horizontal projection of the wetted upstream slope. C. L. Casagrande (Figure 6-2): a = s0 - √(s0^2 - h^2/sin^2 α) with s0 = √(d^2 + h^2) (α ≤ 60°) and q = k a sin^2 α. Determine the length a of the seepage exit face by the Schaffernak-Van Iterson solution, in ft.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `a_schaffernak_ft` | 73 | ft | ±1 % |

---
### M4P-346

- Template: `usace-em-1110-2-1901__fig-6-8`; family: `manual_v04.usace-em-1110-2-1901`
- Source: EM 1110-2-1901 Seepage Analysis and Control for Dams (1986), Fig 6-8, p. 6-2, 6-7, 6-8, 6-9

**Problem**

Example: Determine the quantity of seepage, q, a0, and h1, using Pavlovsky's solution for the dam shown above. Compare with Schaffernak-Van Iterson and L. Casagrande Method, figure 6-2. For this case: cot α = cot β = 3 b = 20' hd = 80' hw = 70' h0 = 0 k = 0.002 ft/min. The dam shown (Figure 6-8) is a homogeneous embankment on an impervious foundation: reservoir depth 70 ft, freeboard 10 ft to the crest, crest width 20 ft, upstream and downstream slopes 1 vertical on 3 horizontal, no tailwater. A. Pavlovsky's solution (h0 = 0): a0 and h1 are the intersection of Eq. 6-5, a0 = (cot α/cot β)(hw - h1) ln[hd/(hd - h1)], and Eq. 6-6, a0 = b/cot α + hd - √[(b/cot α + hd)^2 - h1^2]; then q = k a0/cot α (Eq. 6-4). ln is the natural logarithm; a0 is the height of the seepage exit point on the downstream slope and h1 the height of the line of seepage at the upstream crest edge. B. Schaffernak-Van Iterson (Figure 6-2, α < 30°): a = d/cos α - √(d^2/cos^2 α - h^2/sin^2 α) and q = k a sin α tan α, where α is the downstream slope angle (cot α = 3, α = 18°26'), h = hw = 70 ft, and d is the horizontal distance from the point 0.3m upstream of the intersection of the reservoir surface with the upstream slope to the downstream toe, m being the horizontal projection of the wetted upstream slope. C. L. Casagrande (Figure 6-2): a = s0 - √(s0^2 - h^2/sin^2 α) with s0 = √(d^2 + h^2) (α ≤ 60°) and q = k a sin^2 α. Determine the quantity of seepage q by the Schaffernak-Van Iterson solution, in ft3/min per ft of embankment length.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_schaffernak_ft3_per_min_per_ft` | 0.015 | ft3/min/ft | ±3.34 % |

---
### M4P-347

- Template: `usace-em-1110-2-1901__fig-6-8`; family: `manual_v04.usace-em-1110-2-1901`
- Source: EM 1110-2-1901 Seepage Analysis and Control for Dams (1986), Fig 6-8, p. 6-2, 6-7, 6-8, 6-9

**Problem**

Example: Determine the quantity of seepage, q, a0, and h1, using Pavlovsky's solution for the dam shown above. Compare with Schaffernak-Van Iterson and L. Casagrande Method, figure 6-2. For this case: cot α = cot β = 3 b = 20' hd = 80' hw = 70' h0 = 0 k = 0.002 ft/min. The dam shown (Figure 6-8) is a homogeneous embankment on an impervious foundation: reservoir depth 70 ft, freeboard 10 ft to the crest, crest width 20 ft, upstream and downstream slopes 1 vertical on 3 horizontal, no tailwater. A. Pavlovsky's solution (h0 = 0): a0 and h1 are the intersection of Eq. 6-5, a0 = (cot α/cot β)(hw - h1) ln[hd/(hd - h1)], and Eq. 6-6, a0 = b/cot α + hd - √[(b/cot α + hd)^2 - h1^2]; then q = k a0/cot α (Eq. 6-4). ln is the natural logarithm; a0 is the height of the seepage exit point on the downstream slope and h1 the height of the line of seepage at the upstream crest edge. B. Schaffernak-Van Iterson (Figure 6-2, α < 30°): a = d/cos α - √(d^2/cos^2 α - h^2/sin^2 α) and q = k a sin α tan α, where α is the downstream slope angle (cot α = 3, α = 18°26'), h = hw = 70 ft, and d is the horizontal distance from the point 0.3m upstream of the intersection of the reservoir surface with the upstream slope to the downstream toe, m being the horizontal projection of the wetted upstream slope. C. L. Casagrande (Figure 6-2): a = s0 - √(s0^2 - h^2/sin^2 α) with s0 = √(d^2 + h^2) (α ≤ 60°) and q = k a sin^2 α. Determine s0 for the L. Casagrande solution, in ft.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `s0_ft` | 360 | ft | ±1.39 % |

---
### M4P-348

- Template: `usace-em-1110-2-1901__fig-6-8`; family: `manual_v04.usace-em-1110-2-1901`
- Source: EM 1110-2-1901 Seepage Analysis and Control for Dams (1986), Fig 6-8, p. 6-2, 6-7, 6-8, 6-9

**Problem**

Example: Determine the quantity of seepage, q, a0, and h1, using Pavlovsky's solution for the dam shown above. Compare with Schaffernak-Van Iterson and L. Casagrande Method, figure 6-2. For this case: cot α = cot β = 3 b = 20' hd = 80' hw = 70' h0 = 0 k = 0.002 ft/min. The dam shown (Figure 6-8) is a homogeneous embankment on an impervious foundation: reservoir depth 70 ft, freeboard 10 ft to the crest, crest width 20 ft, upstream and downstream slopes 1 vertical on 3 horizontal, no tailwater. A. Pavlovsky's solution (h0 = 0): a0 and h1 are the intersection of Eq. 6-5, a0 = (cot α/cot β)(hw - h1) ln[hd/(hd - h1)], and Eq. 6-6, a0 = b/cot α + hd - √[(b/cot α + hd)^2 - h1^2]; then q = k a0/cot α (Eq. 6-4). ln is the natural logarithm; a0 is the height of the seepage exit point on the downstream slope and h1 the height of the line of seepage at the upstream crest edge. B. Schaffernak-Van Iterson (Figure 6-2, α < 30°): a = d/cos α - √(d^2/cos^2 α - h^2/sin^2 α) and q = k a sin α tan α, where α is the downstream slope angle (cot α = 3, α = 18°26'), h = hw = 70 ft, and d is the horizontal distance from the point 0.3m upstream of the intersection of the reservoir surface with the upstream slope to the downstream toe, m being the horizontal projection of the wetted upstream slope. C. L. Casagrande (Figure 6-2): a = s0 - √(s0^2 - h^2/sin^2 α) with s0 = √(d^2 + h^2) (α ≤ 60°) and q = k a sin^2 α. Determine the length a of the seepage exit face by the L. Casagrande solution, in ft.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `a_casagrande_ft` | 76 | ft | ±1 % |

---
### M4P-349

- Template: `usace-em-1110-2-1901__fig-6-8`; family: `manual_v04.usace-em-1110-2-1901`
- Source: EM 1110-2-1901 Seepage Analysis and Control for Dams (1986), Fig 6-8, p. 6-2, 6-7, 6-8, 6-9

**Problem**

Example: Determine the quantity of seepage, q, a0, and h1, using Pavlovsky's solution for the dam shown above. Compare with Schaffernak-Van Iterson and L. Casagrande Method, figure 6-2. For this case: cot α = cot β = 3 b = 20' hd = 80' hw = 70' h0 = 0 k = 0.002 ft/min. The dam shown (Figure 6-8) is a homogeneous embankment on an impervious foundation: reservoir depth 70 ft, freeboard 10 ft to the crest, crest width 20 ft, upstream and downstream slopes 1 vertical on 3 horizontal, no tailwater. A. Pavlovsky's solution (h0 = 0): a0 and h1 are the intersection of Eq. 6-5, a0 = (cot α/cot β)(hw - h1) ln[hd/(hd - h1)], and Eq. 6-6, a0 = b/cot α + hd - √[(b/cot α + hd)^2 - h1^2]; then q = k a0/cot α (Eq. 6-4). ln is the natural logarithm; a0 is the height of the seepage exit point on the downstream slope and h1 the height of the line of seepage at the upstream crest edge. B. Schaffernak-Van Iterson (Figure 6-2, α < 30°): a = d/cos α - √(d^2/cos^2 α - h^2/sin^2 α) and q = k a sin α tan α, where α is the downstream slope angle (cot α = 3, α = 18°26'), h = hw = 70 ft, and d is the horizontal distance from the point 0.3m upstream of the intersection of the reservoir surface with the upstream slope to the downstream toe, m being the horizontal projection of the wetted upstream slope. C. L. Casagrande (Figure 6-2): a = s0 - √(s0^2 - h^2/sin^2 α) with s0 = √(d^2 + h^2) (α ≤ 60°) and q = k a sin^2 α. Determine the quantity of seepage q by the L. Casagrande solution, in ft3/min per ft of embankment length.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_casagrande_ft3_per_min_per_ft` | 0.015 | ft3/min/ft | ±3.34 % |

---
### M4P-351

- Template: `usace-em-1110-2-1901__fig-8-9`; family: `manual_v04.usace-em-1110-2-1901`
- Source: EM 1110-2-1901 Seepage Analysis and Control for Dams (1986), Fig 8-9, p. 8-11, 8-12, 8-13, 8-14

**Problem**

Figure 8-9 shows an example of the design procedure for inclined and horizontal drains to assure adequate drain capacity (Cedergren 1977). The probable rate of discharge through the dam and foundation is estimated from composite flow nets (see figures 4-13 and 4-14). For the example shown in figure 8-9, the seepage through the dam Q1 = 2 cu ft/day and the seepage through the foundation Q2 = 10 cu ft/day. Therefore, the inclined drain must be capable of discharging Q1 = 2 cu ft/day and the horizontal drain must be capable to discharging Q1 + Q2 = 12 cu ft/day. These are discharge rates per running foot of dam and drain. Assuming the inclined drain was designed with a width of 12 ft to permit its placement with normal earth-moving equipment, the cross-sectional area normal to the direction of flow within the inclined drain Ac = 11 sq ft (see figure 8-9b) and its required minimum permeability may be found from Darcy's law. Figure 8-9: (a) dam with h = 300 ft, rolled impervious core k = 0.01 ft/day, "chimney" drain and blanket drain on a fractured rock foundation; (b) inclined drain: Tc = 12 ft, hc = 300 ft, Lc = 310 ft, Qc = Q1; (c) horizontal drain: hb = Ab, Lb = 550 ft, Qb = Q1 + Q2. Darcy's law k = Q/(iA) (Eq. 8-2). For the inclined drain i = hc/Lc and A = Ac. Every filter must have a minimum permeability after placement and compaction of at least 20 times that calculated theoretically (kdesign = 20k). For the horizontal drain the allowable maximum head can be no greater than its height, so i = hb/Lb and Ab = hb (width is one running foot of dam and drain); select a drain height hb = 4 ft. Determine the theoretical minimum permeability kc of the inclined drain, in ft/day.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `k_c_ft_per_day` | 0.2 | ft/day | ±25 % |

---
### M4P-352

- Template: `usace-em-1110-2-1901__fig-8-9`; family: `manual_v04.usace-em-1110-2-1901`
- Source: EM 1110-2-1901 Seepage Analysis and Control for Dams (1986), Fig 8-9, p. 8-11, 8-12, 8-13, 8-14

**Problem**

Figure 8-9 shows an example of the design procedure for inclined and horizontal drains to assure adequate drain capacity (Cedergren 1977). The probable rate of discharge through the dam and foundation is estimated from composite flow nets (see figures 4-13 and 4-14). For the example shown in figure 8-9, the seepage through the dam Q1 = 2 cu ft/day and the seepage through the foundation Q2 = 10 cu ft/day. Therefore, the inclined drain must be capable of discharging Q1 = 2 cu ft/day and the horizontal drain must be capable to discharging Q1 + Q2 = 12 cu ft/day. These are discharge rates per running foot of dam and drain. Assuming the inclined drain was designed with a width of 12 ft to permit its placement with normal earth-moving equipment, the cross-sectional area normal to the direction of flow within the inclined drain Ac = 11 sq ft (see figure 8-9b) and its required minimum permeability may be found from Darcy's law. Figure 8-9: (a) dam with h = 300 ft, rolled impervious core k = 0.01 ft/day, "chimney" drain and blanket drain on a fractured rock foundation; (b) inclined drain: Tc = 12 ft, hc = 300 ft, Lc = 310 ft, Qc = Q1; (c) horizontal drain: hb = Ab, Lb = 550 ft, Qb = Q1 + Q2. Darcy's law k = Q/(iA) (Eq. 8-2). For the inclined drain i = hc/Lc and A = Ac. Every filter must have a minimum permeability after placement and compaction of at least 20 times that calculated theoretically (kdesign = 20k). For the horizontal drain the allowable maximum head can be no greater than its height, so i = hb/Lb and Ab = hb (width is one running foot of dam and drain); select a drain height hb = 4 ft. Determine the required design permeability kc,design of the inclined drain, in ft/day.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `k_c_design_ft_per_day` | 4 | ft/day | ±12.5 % |

---
### M4P-353

- Template: `usace-em-1110-2-1901__fig-8-9`; family: `manual_v04.usace-em-1110-2-1901`
- Source: EM 1110-2-1901 Seepage Analysis and Control for Dams (1986), Fig 8-9, p. 8-11, 8-12, 8-13, 8-14

**Problem**

Figure 8-9 shows an example of the design procedure for inclined and horizontal drains to assure adequate drain capacity (Cedergren 1977). The probable rate of discharge through the dam and foundation is estimated from composite flow nets (see figures 4-13 and 4-14). For the example shown in figure 8-9, the seepage through the dam Q1 = 2 cu ft/day and the seepage through the foundation Q2 = 10 cu ft/day. Therefore, the inclined drain must be capable of discharging Q1 = 2 cu ft/day and the horizontal drain must be capable to discharging Q1 + Q2 = 12 cu ft/day. These are discharge rates per running foot of dam and drain. Assuming the inclined drain was designed with a width of 12 ft to permit its placement with normal earth-moving equipment, the cross-sectional area normal to the direction of flow within the inclined drain Ac = 11 sq ft (see figure 8-9b) and its required minimum permeability may be found from Darcy's law. Figure 8-9: (a) dam with h = 300 ft, rolled impervious core k = 0.01 ft/day, "chimney" drain and blanket drain on a fractured rock foundation; (b) inclined drain: Tc = 12 ft, hc = 300 ft, Lc = 310 ft, Qc = Q1; (c) horizontal drain: hb = Ab, Lb = 550 ft, Qb = Q1 + Q2. Darcy's law k = Q/(iA) (Eq. 8-2). For the inclined drain i = hc/Lc and A = Ac. Every filter must have a minimum permeability after placement and compaction of at least 20 times that calculated theoretically (kdesign = 20k). For the horizontal drain the allowable maximum head can be no greater than its height, so i = hb/Lb and Ab = hb (width is one running foot of dam and drain); select a drain height hb = 4 ft. Determine the minimum permeability kb of the horizontal drain for a drain height of 4 ft, in ft/day.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `k_b_ft_per_day` | 412.5 | ft/day | ±0.5 % |

---
### M4P-354

- Template: `usace-em-1110-2-1901__fig-8-9`; family: `manual_v04.usace-em-1110-2-1901`
- Source: EM 1110-2-1901 Seepage Analysis and Control for Dams (1986), Fig 8-9, p. 8-11, 8-12, 8-13, 8-14

**Problem**

Figure 8-9 shows an example of the design procedure for inclined and horizontal drains to assure adequate drain capacity (Cedergren 1977). The probable rate of discharge through the dam and foundation is estimated from composite flow nets (see figures 4-13 and 4-14). For the example shown in figure 8-9, the seepage through the dam Q1 = 2 cu ft/day and the seepage through the foundation Q2 = 10 cu ft/day. Therefore, the inclined drain must be capable of discharging Q1 = 2 cu ft/day and the horizontal drain must be capable to discharging Q1 + Q2 = 12 cu ft/day. These are discharge rates per running foot of dam and drain. Assuming the inclined drain was designed with a width of 12 ft to permit its placement with normal earth-moving equipment, the cross-sectional area normal to the direction of flow within the inclined drain Ac = 11 sq ft (see figure 8-9b) and its required minimum permeability may be found from Darcy's law. Figure 8-9: (a) dam with h = 300 ft, rolled impervious core k = 0.01 ft/day, "chimney" drain and blanket drain on a fractured rock foundation; (b) inclined drain: Tc = 12 ft, hc = 300 ft, Lc = 310 ft, Qc = Q1; (c) horizontal drain: hb = Ab, Lb = 550 ft, Qb = Q1 + Q2. Darcy's law k = Q/(iA) (Eq. 8-2). For the inclined drain i = hc/Lc and A = Ac. Every filter must have a minimum permeability after placement and compaction of at least 20 times that calculated theoretically (kdesign = 20k). For the horizontal drain the allowable maximum head can be no greater than its height, so i = hb/Lb and Ab = hb (width is one running foot of dam and drain); select a drain height hb = 4 ft. Determine the required design permeability kb,design of the horizontal drain, in ft/day.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `k_b_design_ft_per_day` | 8250 | ft/day | ±0.5 % |

---
### M4P-361

- Template: `usace-em-1110-2-1901__fig-9-1`; family: `manual_v04.usace-em-1110-2-1901`
- Source: EM 1110-2-1901 Seepage Analysis and Control for Dams (1986), Fig 9-1, p. 9-3

**Problem**

Figure 9-1. Influence of horizontal drain on uplift pressure. An impervious dam with net head h rests on a pervious foundation over an impervious base, the tailwater at the ground surface downstream; c and d mark the upstream and downstream ends of the base. The flow net is drawn without a drain (W/O DRAIN) and with a drainage blanket under the downstream part of the dam (W/DRAIN). The shape factor is the ratio of number of flow channels to number of flow paths in the flow net. The flow net without a drain has 2 flow channels and 7 equipotential drops; the flow net with the drainage blanket has 2 flow channels and 5 equipotential drops. Shape factor = number of flow channels / number of drops. Determine the shape factor of the flow net without a drain (dimensionless).

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `shape_factor_without_drain` | 0.28 | dimensionless | ±2.6 % |

---
### M4P-362

- Template: `usace-em-1110-2-1901__fig-9-1`; family: `manual_v04.usace-em-1110-2-1901`
- Source: EM 1110-2-1901 Seepage Analysis and Control for Dams (1986), Fig 9-1, p. 9-3

**Problem**

Figure 9-1. Influence of horizontal drain on uplift pressure. An impervious dam with net head h rests on a pervious foundation over an impervious base, the tailwater at the ground surface downstream; c and d mark the upstream and downstream ends of the base. The flow net is drawn without a drain (W/O DRAIN) and with a drainage blanket under the downstream part of the dam (W/DRAIN). The shape factor is the ratio of number of flow channels to number of flow paths in the flow net. The flow net without a drain has 2 flow channels and 7 equipotential drops; the flow net with the drainage blanket has 2 flow channels and 5 equipotential drops. Shape factor = number of flow channels / number of drops. Determine the shape factor of the flow net with the drainage blanket (dimensionless).

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `shape_factor_with_drain` | 0.4 | dimensionless | ±1.25 % |

---
### M4P-371

- Template: `usace-em-1110-2-1901__fig-9-21`; family: `manual_v04.usace-em-1110-2-1901`
- Source: EM 1110-2-1901 Seepage Analysis and Control for Dams (1986), Fig 9-21, p. 9-58

**Problem**

Figure 9-21. Effect of gap in upstream blanket on relative seepage and uplift at toe. (a) Cross section of dam: an impervious dam (k → 0) on pervious formations, with an impervious upstream blanket (k → 0) of length L ending in a gap of length x at its upstream end, and an impervious top stratum downstream; net head h. (b) Flow net with incomplete blanket (X/L = 0.1), from which the shape factor nf/nd and the uplift head ht at the downstream toe are obtained. The flow net with incomplete blanket (Figure 9-21b) has nf = 2 flow channels and nd = 19 equipotential drops (equipotentials numbered 2 to 18 from downstream); shape factor = nf/nd. Determine the shape factor nf/nd of the flow net with incomplete blanket (dimensionless).

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `shape_factor` | 0.105 | dimensionless | ±0.5 % |

---
### SP-606-039b848416f7

- Template: `SP-606`; family: `seepage_v03.excavation_toe_heave`
- Source: published_example

**Problem**

The excavation toe sits 5.1 m into the soil, under 3.6 m of excess head.

Saturated unit weight at the toe: 19 kN/m3.

Evaluate fs_seepage and fs_total for the two forms, with fs_governing marking the governing one, the smaller. Neglect anisotropy unless stated.

Check heave over the embedment depth D, with h the excess head lost across it and γ′ = γ_sat − γ_w: the seepage-force form fs_seepage = γ′·D/(γ_w·h) and the total-stress form fs_total = γ_sat·D/(γ_w·(D + h)); fs_governing is the smaller of the two. Take γ_w = 9.81 kN/m³.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `fs_seepage` | 1.32713 | - | ±2 % |
| `fs_total` | 1.13537 | - | ±2 % |
| `fs_governing` | 1.13537 | - | ±2 % |

---
### SP-606-3783e64db57b

- Template: `SP-606`; family: `seepage_v03.excavation_toe_heave`
- Source: published_example

**Problem**

Establish fs_seepage and fs_total for the two forms, with fs_governing marking the governing one, the smaller for the conditions below. Neglect anisotropy unless stated.

The wall is embedded 5.3 m below formation level, with an excess head of 2.5 m driving flow upward at the toe. The excavation-toe soil tests at 18.9 kN/m3 saturated.

Check heave over the embedment depth D, with h the excess head lost across it and γ′ = γ_sat − γ_w: the seepage-force form fs_seepage = γ′·D/(γ_w·h) and the total-stress form fs_total = γ_sat·D/(γ_w·(D + h)); fs_governing is the smaller of the two. Take γ_w = 9.81 kN/m³.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `fs_seepage` | 1.9644 | - | ±2 % |
| `fs_total` | 1.3091 | - | ±2 % |
| `fs_governing` | 1.3091 | - | ±2 % |

---
### SP-606-3c94b34d16a1

- Template: `SP-606`; family: `seepage_v03.excavation_toe_heave`
- Source: published_example

**Problem**

Establish the seepage-force FS (fs_seepage), the total-stress FS (fs_total), and whichever governs as fs_governing, the smaller of the two for the conditions below. Neglect anisotropy unless stated.

At 2 m of embedment, the toe column carries 1.3 m of excess head. The excavation-toe soil tests at 20.5 kN/m3 saturated.

Check heave over the embedment depth D, with h the excess head lost across it and γ′ = γ_sat − γ_w: the seepage-force form fs_seepage = γ′·D/(γ_w·h) and the total-stress form fs_total = γ_sat·D/(γ_w·(D + h)); fs_governing is the smaller of the two. Take γ_w = 9.81 kN/m³.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `fs_seepage` | 1.67647 | - | ±2 % |
| `fs_total` | 1.26649 | - | ±2 % |
| `fs_governing` | 1.26649 | - | ±2 % |

---
### SP-606-58b32df3fc5c

- Template: `SP-606`; family: `seepage_v03.excavation_toe_heave`
- Source: published_example

**Problem**

Establish both heave FS forms (fs_seepage, fs_total) and the governing fs_governing, the smaller of the two, unitless for the conditions below. Neglect anisotropy unless stated.

The excavation toe sits 2.2 m into the soil, under 2.8 m of excess head. The soil at the toe has a saturated unit weight of 20.9 kN/m3.

Check heave over the embedment depth D, with h the excess head lost across it and γ′ = γ_sat − γ_w: the seepage-force form fs_seepage = γ′·D/(γ_w·h) and the total-stress form fs_total = γ_sat·D/(γ_w·(D + h)); fs_governing is the smaller of the two. Take γ_w = 9.81 kN/m³.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `fs_seepage` | 0.888234 | - | ±2 % |
| `fs_total` | 0.937411 | - | ±2 % |
| `fs_governing` | 0.888234 | - | ±2 % |

---
### SP-606-5ec3b1f4e477

- Template: `SP-606`; family: `seepage_v03.excavation_toe_heave`
- Source: published_example

**Problem**

The excavation toe sits 4.1 m into the soil, under 2.6 m of excess head.

At the toe, the saturated soil weighs 20.3 kN/m3.

Quantify fs_seepage and fs_total for the two forms, with fs_governing marking the governing one, the smaller. Neglect anisotropy unless stated.

Check heave over the embedment depth D, with h the excess head lost across it and γ′ = γ_sat − γ_w: the seepage-force form fs_seepage = γ′·D/(γ_w·h) and the total-stress form fs_total = γ_sat·D/(γ_w·(D + h)); fs_governing is the smaller of the two. Take γ_w = 9.81 kN/m³.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `fs_seepage` | 1.68623 | - | ±2 % |
| `fs_total` | 1.2663 | - | ±2 % |
| `fs_governing` | 1.2663 | - | ±2 % |

---
### SP-606-6291888029f7

- Template: `SP-606`; family: `seepage_v03.excavation_toe_heave`
- Source: published_example

**Problem**

Establish the seepage-force FS (fs_seepage), the total-stress FS (fs_total), and whichever governs as fs_governing, the smaller of the two for the conditions below. Neglect anisotropy unless stated.

The excavation toe sits 5.2 m into the soil, under 1.9 m of excess head. Saturated unit weight at the toe: 19.6 kN/m3.

Check heave over the embedment depth D, with h the excess head lost across it and γ′ = γ_sat − γ_w: the seepage-force form fs_seepage = γ′·D/(γ_w·h) and the total-stress form fs_total = γ_sat·D/(γ_w·(D + h)); fs_governing is the smaller of the two. Take γ_w = 9.81 kN/m³.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `fs_seepage` | 2.73126 | - | ±2 % |
| `fs_total` | 1.4633 | - | ±2 % |
| `fs_governing` | 1.4633 | - | ±2 % |

---
### SP-606-a7b75aa10afa

- Template: `SP-606`; family: `seepage_v03.excavation_toe_heave`
- Source: published_example

**Problem**

Establish the governing heave FS (fs_governing, the smaller of the two) alongside both named forms, fs_seepage and fs_total for the conditions below. Neglect anisotropy unless stated.

The wall is embedded 3.3 m below formation level, with an excess head of 1.1 m driving flow upward at the toe. The soil at the toe has a saturated unit weight of 18 kN/m3.

Check heave over the embedment depth D, with h the excess head lost across it and γ′ = γ_sat − γ_w: the seepage-force form fs_seepage = γ′·D/(γ_w·h) and the total-stress form fs_total = γ_sat·D/(γ_w·(D + h)); fs_governing is the smaller of the two. Take γ_w = 9.81 kN/m³.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `fs_seepage` | 2.50459 | - | ±2 % |
| `fs_total` | 1.37615 | - | ±2 % |
| `fs_governing` | 1.37615 | - | ±2 % |

---
### SP-606-ee243b9e6923

- Template: `SP-606`; family: `seepage_v03.excavation_toe_heave`
- Source: published_example

**Problem**

1.7 m of excess head bears on a column embedded 5.8 m at the toe.

The soil at the toe has a saturated unit weight of 18.8 kN/m3.

Quantify the heave factor of safety in both reporting forms — fs_seepage (seepage-force) and fs_total (total-stress) — plus the governing value fs_governing, the smaller of the two. Neglect anisotropy unless stated.

Check heave over the embedment depth D, with h the excess head lost across it and γ′ = γ_sat − γ_w: the seepage-force form fs_seepage = γ′·D/(γ_w·h) and the total-stress form fs_total = γ_sat·D/(γ_w·(D + h)); fs_governing is the smaller of the two. Take γ_w = 9.81 kN/m³.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `fs_seepage` | 3.12658 | - | ±2 % |
| `fs_total` | 1.48203 | - | ±2 % |
| `fs_governing` | 1.48203 | - | ±2 % |

---
### SP-606-f112b769c49a

- Template: `SP-606`; family: `seepage_v03.excavation_toe_heave`
- Source: published_example

**Problem**

The wall is embedded 5.7 m below formation level, with an excess head of 1.7 m driving flow upward at the toe.

18.9 kN/m3 is the saturated unit weight of the toe soil.

Evaluate the seepage-force FS (fs_seepage), the total-stress FS (fs_total), and whichever governs as fs_governing, the smaller of the two. Neglect anisotropy unless stated.

Check heave over the embedment depth D, with h the excess head lost across it and γ′ = γ_sat − γ_w: the seepage-force form fs_seepage = γ′·D/(γ_w·h) and the total-stress form fs_total = γ_sat·D/(γ_w·(D + h)); fs_governing is the smaller of the two. Take γ_w = 9.81 kN/m³.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `fs_seepage` | 3.10685 | - | ±2 % |
| `fs_total` | 1.48401 | - | ±2 % |
| `fs_governing` | 1.48401 | - | ±2 % |

---
### SP-607-19efe69d28f9

- Template: `SP-607`; family: `seepage_v03.head_and_uplift`
- Source: published_example

**Problem**

A 5 m wide base founded at downstream ground level underlies the dam, upstream pool on one side, that ground on the other.

The soil conducts water at k = 0.2 cm/s, consistent with silty sand to coarse sand. Upstream, the pool sits 10.5 m above the base level. Downstream, the water table stands at the ground surface, and heads are measured from that level. The flow net drawn for the section has 4 flow channels and 12 equipotential drops. The point of interest sits 90% of the way from the heel to the toe, measured in equipotential drops.

Evaluate the head remaining at the stated point (h_point_m) and the base uplift force (uplift_kn_m). Neglect anisotropy unless stated.

Seepage exits at the downstream ground surface; take γ_w = 9.81 kN/m³ and the uplift pressure as varying linearly along the base from the heel to the toe.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `h_point_m` | 1.05 | m | ±2 % |
| `uplift_kn_m` | 257.513 | kN/m | ±2 % |

---
### SP-607-749d9b74b3e0

- Template: `SP-607`; family: `seepage_v03.head_and_uplift`
- Source: published_example

**Problem**

A dam base 5 m wide, founded level with the downstream ground surface, separates that surface from an upstream pool.

The soil conducts water at k = 1.06 cm/s, consistent with silty sand to coarse sand. Above the base, the upstream pool reads 13 m deep. Downstream piezometers read water at the ground surface, and that level is the head datum. The net has 4 channels of flow and 12 drops of head across it. The point in question is 75% of the equipotential drops downstream of the heel.

Evaluate h_point_m (the head at the stated point, m) and uplift_kn_m (the uplift force on the base, kN/m). Neglect anisotropy unless stated.

Seepage exits at the downstream ground surface; take γ_w = 9.81 kN/m³ and the uplift pressure as varying linearly along the base from the heel to the toe.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `h_point_m` | 3.25 | m | ±2 % |
| `uplift_kn_m` | 318.825 | kN/m | ±2 % |

---
### SP-607-7ac2c0abdac7

- Template: `SP-607`; family: `seepage_v03.head_and_uplift`
- Source: published_example

**Problem**

Falling-head tests give a permeability of 0.49 cm/s, typical of silty sand to coarse sand. Counted on the section: 4 flow channels, 12 equipotential drops. Head is wanted 90% along the flow net from the upstream heel. The reservoir stands 10.5 m deep above the base, upstream. On the downstream side groundwater stands at the ground surface; take that level as the head datum. Seepage passes beneath a 7 m wide dam base laid level with the downstream ground, from reservoir to that ground.

Find two figures: h_point_m at the stated point, uplift_kn_m on the base. Neglect anisotropy unless stated.

Seepage exits at the downstream ground surface; take γ_w = 9.81 kN/m³ and the uplift pressure as varying linearly along the base from the heel to the toe.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `h_point_m` | 1.05 | m | ±2 % |
| `uplift_kn_m` | 360.518 | kN/m | ±2 % |

---
### SP-607-982a5d79566f

- Template: `SP-607`; family: `seepage_v03.head_and_uplift`
- Source: published_example

**Problem**

A silty sand to coarse sand stratum here shows k = 1.42 cm/s in the lab. The seepage flow net carries 4 flow channels against 12 equipotential drops. The point in question is 90% of the equipotential drops downstream of the heel. Upstream, the pool sits 8.5 m above the base level. Tailwater stands at the downstream ground surface, which is the datum for all heads here. The structure's base, 5 m across, sits between the reservoir and the downstream ground, level with the latter.

Find the point head h_point_m (m) together with the base uplift force uplift_kn_m (kN/m). Neglect anisotropy unless stated.

Seepage exits at the downstream ground surface; take γ_w = 9.81 kN/m³ and the uplift pressure as varying linearly along the base from the heel to the toe.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `h_point_m` | 0.85 | m | ±2 % |
| `uplift_kn_m` | 208.463 | kN/m | ±2 % |

---
### SP-607-9f68ad9e8874

- Template: `SP-607`; family: `seepage_v03.head_and_uplift`
- Source: published_example

**Problem**

Establish the total head at the stated point, h_point_m, in m, and the uplift force on the base, uplift_kn_m, in kN/m for the conditions below. Neglect anisotropy unless stated.

Beneath a 6 m wide dam base — founded at the downstream ground surface — seepage runs from the pool to that surface. Falling-head tests give a permeability of 0.65 cm/s, typical of silty sand to coarse sand. Above the base, the upstream pool reads 8.5 m deep. Tailwater stands at the downstream ground surface, which is the datum for all heads here. N_f = 3 flow channels and N_d = 8 head drops describe the flow net. Measured in drops from the heel, the point sits at 85% of the way to the toe.

Seepage exits at the downstream ground surface; take γ_w = 9.81 kN/m³ and the uplift pressure as varying linearly along the base from the heel to the toe.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `h_point_m` | 1.275 | m | ±2 % |
| `uplift_kn_m` | 250.155 | kN/m | ±2 % |

---
### SP-607-9fedb22dff06

- Template: `SP-607`; family: `seepage_v03.head_and_uplift`
- Source: published_example

**Problem**

Establish the head remaining at the stated point (h_point_m) and the base uplift force (uplift_kn_m) for the conditions below. Neglect anisotropy unless stated.

Seepage passes beneath a 6 m wide dam base laid level with the downstream ground, from reservoir to that ground. The silty sand to coarse sand tests at a permeability of 1.97 cm/s. The reservoir stands 8.5 m deep above the base, upstream. On the downstream side groundwater stands at the ground surface; take that level as the head datum. The seepage flow net carries 5 flow channels against 12 equipotential drops. The point in question is 75% of the equipotential drops downstream of the heel.

Seepage exits at the downstream ground surface; take γ_w = 9.81 kN/m³ and the uplift pressure as varying linearly along the base from the heel to the toe.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `h_point_m` | 2.125 | m | ±2 % |
| `uplift_kn_m` | 250.155 | kN/m | ±2 % |

---
### SP-607-a457e7f605a9

- Template: `SP-607`; family: `seepage_v03.head_and_uplift`
- Source: published_example

**Problem**

The dam's base, 9.5 m wide, is founded at the downstream ground surface and separates the reservoir from it.

Lab permeameter results: k = 0.97 cm/s, silty sand to coarse sand throughout. Above the base, the upstream pool reads 11 m deep. The phreatic surface downstream lies at the ground surface; heads are referred to it. 3 flow channels and 8 head drops make up the stated flow net. Measured in drops from the heel, the point sits at 90% of the way to the toe.

Evaluate the total head at the stated point, h_point_m, in m, and the uplift force on the base, uplift_kn_m, in kN/m. Neglect anisotropy unless stated.

Seepage exits at the downstream ground surface; take γ_w = 9.81 kN/m³ and the uplift pressure as varying linearly along the base from the heel to the toe.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `h_point_m` | 1.1 | m | ±2 % |
| `uplift_kn_m` | 512.573 | kN/m | ±2 % |

---
### SP-607-b69cd7f12ba6

- Template: `SP-607`; family: `seepage_v03.head_and_uplift`
- Source: published_example

**Problem**

Establish h_point_m (the head at the stated point, m) and uplift_kn_m (the uplift force on the base, kN/m) for the conditions below. Neglect anisotropy unless stated.

A dam base 4.5 m wide, founded level with the downstream ground surface, separates that surface from an upstream pool. The hydraulic conductivity is 0.33 cm/s, the value expected of silty sand to coarse sand. The upstream pool stands 10 m above the base. The downstream water table is at grade, level with the base, and it is the datum for head. 3 flow channels and 10 head drops make up the stated flow net. The point in question is 85% of the equipotential drops downstream of the heel.

Seepage exits at the downstream ground surface; take γ_w = 9.81 kN/m³ and the uplift pressure as varying linearly along the base from the heel to the toe.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `h_point_m` | 1.5 | m | ±2 % |
| `uplift_kn_m` | 220.725 | kN/m | ±2 % |

---
### SP-607-b6d75758af1e

- Template: `SP-607`; family: `seepage_v03.head_and_uplift`
- Source: published_example

**Problem**

The base of the dam spans 8 m between the upstream pool and the downstream surface, and is founded flush with that surface.

The hydraulic conductivity is 0.47 cm/s, the value expected of silty sand to coarse sand. 9.5 m of pool depth stands above the base upstream. On the downstream side groundwater stands at the ground surface; take that level as the head datum. Counted on the section: 3 flow channels, 10 equipotential drops. Head is wanted 80% along the flow net from the upstream heel.

Evaluate the head remaining at the stated point (h_point_m) and the base uplift force (uplift_kn_m). Neglect anisotropy unless stated.

Seepage exits at the downstream ground surface; take γ_w = 9.81 kN/m³ and the uplift pressure as varying linearly along the base from the heel to the toe.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `h_point_m` | 1.9 | m | ±2 % |
| `uplift_kn_m` | 372.78 | kN/m | ±2 % |

---
### SP-608-2719f994f20a

- Template: `SP-608`; family: `seepage_v03.us_piping_verdict`
- Source: published_example

**Problem**

Sheet piling forms a cofferdam for the excavation; 121 pcf is the saturated unit weight of the retained soil.

Laboratory results: k_h = 27 ft/day, k_v = 9 ft/day, silty sand to fine sand throughout. 4 flow channels and 12 head drops make up the net on the transformed section. Seepage into the cut is measured at 50.922 ft3/day per foot of wall. Toe exit length: 1.95 ft, taken from the flow-net mesh. A 0.27 mm D50 and a uniformity coefficient of 3.4 round out the log.

Evaluate fs_piping, the piping factor of safety, plus the adequacy verdict at FS >= 1.34. Neglect anisotropy unless stated.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `fs_piping` | 2.23869 | - | ±2 % |
| `verdict` | `adequate` | - | exact match |

---
### SP-608-27f87de11fba

- Template: `SP-608`; family: `seepage_v03.us_piping_verdict`
- Source: published_example

**Problem**

Permeameter tests give k_h = 38 ft/day and k_v = 9.5 ft/day for this silty sand to fine sand. Toe exit length: 1.8 ft, taken from the flow-net mesh. A 0.21 mm D50 and a uniformity coefficient of 2.7 round out the log. 5 flow channels and 12 head drops make up the net on the transformed section. Inflow to the excavation gauges 88.667 ft3/day per foot of wall. Excavation proceeds behind a sheet-pile cofferdam; the retained soil has a saturated unit weight of 129.5 pcf.

Find the piping factor of safety fs_piping and the verdict at FS >= 2.9. Neglect anisotropy unless stated.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `fs_piping` | 2.07065 | - | ±2 % |
| `verdict` | `not adequate` | - | exact match |

---
### SP-608-3c401e1687d7

- Template: `SP-608`; family: `seepage_v03.us_piping_verdict`
- Source: published_example

**Problem**

Sheet piling forms a cofferdam for the excavation; 120 pcf is the saturated unit weight of the retained soil.

The silty sand to fine sand conducts 13 ft/day horizontally and 6.5 ft/day vertically — bedding makes it anisotropic. 5 flow channels and 12 head drops make up the net on the transformed section. Dewatering meters gauge the seepage at 24.513 ft3/day per foot of wall. At the downstream toe the exit-face element measures 4.2 ft. Sieve results show D50 = 0.15 mm, Cu = 2.

Evaluate fs_piping together with the verdict against a criterion of FS >= 5.44. Neglect anisotropy unless stated.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `fs_piping` | 7.25724 | - | ±2 % |
| `verdict` | `adequate` | - | exact match |

---
### SP-608-4a8fd178a2f6

- Template: `SP-608`; family: `seepage_v03.us_piping_verdict`
- Source: published_example

**Problem**

Establish the piping FS (fs_piping) and whether the cofferdam passes at FS >= 1.16 for the conditions below. Neglect anisotropy unless stated.

Excavation proceeds behind a sheet-pile cofferdam; the retained soil has a saturated unit weight of 128.5 pcf. Permeameter tests give k_h = 78 ft/day and k_v = 6.5 ft/day for this silty sand to fine sand. 4 flow channels and 12 head drops make up the net on the transformed section. Inflow to the excavation gauges 111.082 ft3/day per foot of wall. The flow net's exit element, at the toe, is 2.25 ft in length. Sieve results show D50 = 0.51 mm, Cu = 6.2.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `fs_piping` | 1.92952 | - | ±2 % |
| `verdict` | `adequate` | - | exact match |

---
### SP-608-651df89e5232

- Template: `SP-608`; family: `seepage_v03.us_piping_verdict`
- Source: published_example

**Problem**

A sheet-pile cofferdam retains water on one side while excavation proceeds behind it; the retained soil is saturated at 114 pcf. 4 flow channels and 12 head drops make up the net on the transformed section. The measured inflow into the excavation is 20.742 ft3/day per foot of wall.

Laboratory results: k_h = 8 ft/day, k_v = 4 ft/day, silty sand to fine sand throughout. The exit element at the toe of the sheet piling is 1.65 ft long. The material grades to D50 = 0.63 mm with a uniformity coefficient 7.6.

Quantify the piping FS (fs_piping) and whether the cofferdam passes at FS >= 0.89. Neglect anisotropy unless stated.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `fs_piping` | 1.48584 | - | ±2 % |
| `verdict` | `adequate` | - | exact match |

---
### SP-608-867cc9c5010b

- Template: `SP-608`; family: `seepage_v03.us_piping_verdict`
- Source: published_example

**Problem**

A sheet-pile cofferdam retains water on one side while excavation proceeds behind it; the retained soil is saturated at 123.5 pcf. Drawn on the transformed section: N_f = 5 flow channels, N_d = 12 head drops. Pumping records put the seepage inflow at 5.001 ft3/day per foot of wall.

Horizontal permeability reads 3 ft/day; vertical permeability reads 0.5 ft/day in this silty sand to fine sand. Toe exit length: 1.8 ft, taken from the flow-net mesh. Index testing reports a median grain size of 0.15 mm and Cu = 2.

Quantify the piping FS (fs_piping) and whether the cofferdam passes at FS >= 2.69. Neglect anisotropy unless stated.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `fs_piping` | 2.15473 | - | ±2 % |
| `verdict` | `not adequate` | - | exact match |

---
### SP-608-8a7c3d15eec3

- Template: `SP-608`; family: `seepage_v03.us_piping_verdict`
- Source: published_example

**Problem**

Behind a sheet-pile cofferdam, excavation proceeds against soil saturated at 131 pcf.

The stratum, a silty sand to fine sand, tests at k_h = 30 ft/day and k_v = 5 ft/day. A net sketched on the transformed section shows 4 channels of flow and 12 drops of head. Metered dewatering returns 41.641 ft3/day per foot of wall. At the downstream toe the exit-face element measures 1.65 ft. Index testing reports a median grain size of 0.39 mm and Cu = 4.8.

Evaluate the factor of safety against piping and its verdict, criterion FS >= 2.66. Neglect anisotropy unless stated.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `fs_piping` | 2.13084 | - | ±2 % |
| `verdict` | `not adequate` | - | exact match |

---
### SP-608-e1dc40ffadce

- Template: `SP-608`; family: `seepage_v03.us_piping_verdict`
- Source: published_example

**Problem**

Establish a piping verdict at FS >= 1.51, alongside the computed fs_piping for the conditions below. Neglect anisotropy unless stated.

A sheet-pile cofferdam retains water on one side while excavation proceeds behind it; the retained soil is saturated at 116 pcf. The stratum, a silty sand to fine sand, tests at k_h = 31.5 ft/day and k_v = 10.5 ft/day. The transformed-section flow net carries 5 flow channels against 14 equipotential drops. Metered dewatering returns 55.859 ft3/day per foot of wall. Toe exit length: 1.8 ft, taken from the flow-net mesh. Sieve results show D50 = 0.33 mm, Cu = 4.1.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `fs_piping` | 2.51266 | - | ±2 % |
| `verdict` | `adequate` | - | exact match |

---
### SP-608-fc7105a2c2d2

- Template: `SP-608`; family: `seepage_v03.us_piping_verdict`
- Source: published_example

**Problem**

Laboratory results: k_h = 48 ft/day, k_v = 8 ft/day, silty sand to fine sand throughout. Exit-face length at the toe: 1.8 ft. A 0.21 mm D50 and a uniformity coefficient of 2.7 round out the log. Drawn on the transformed section: N_f = 5 flow channels, N_d = 14 head drops. Dewatering meters gauge the seepage at 79.783 ft3/day per foot of wall. Sheet piling forms a cofferdam for the excavation; 126 pcf is the saturated unit weight of the retained soil.

Find a piping verdict at FS >= 1.35, alongside the computed fs_piping. Neglect anisotropy unless stated.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `fs_piping` | 2.24951 | - | ±2 % |
| `verdict` | `adequate` | - | exact match |

---
### T4P-SP-01-01390d726ae5

- Template: `T4P-SP-01`; family: `v04_public.seepage.sheet_pile_pore_pressures`
- Source: dual_implementation

**Problem**

The upstream water level is 80.7 ft above the impervious layer, which is the datum, while downstream the bed carries 2.5 m of water. The wall's piles stand in sand; the sand layer is 14.5 m thick, bed to impervious shale.
The net counts 8 potential drops across 6 channels. Three points are of interest: point 1 at 3.2 m elevation on equipotential 1, point 2 at 9.2 ft on equipotential 6, point 3 at 6.7 m on equipotential 7, with equipotential 0 the upstream bed. The silty fine sand conducts water with k = 3.2 × 10⁻⁶ m/s.
Water weighs γ_w = 9.81 kN/m³; a foot is 0.3048 m.

Neglect anisotropy unless stated. Compute in kPa the pore pressures at points 1 to 3 (u_point_1, u_point_2, u_point_3).

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `u_point_1` | 200.592 | kPa | ±2 % |
| `u_point_2` | 157.894 | kPa | ±2 % |
| `u_point_3` | 110.359 | kPa | ±2 % |

---
### T4P-SP-01-160b2c1e9c7a

- Template: `T4P-SP-01`; family: `v04_public.seepage.sheet_pile_pore_pressures`
- Source: dual_implementation

**Problem**

Steel sheet piles retain water on one side; the sand they are driven into is 16 m thick between the bed and a clay that passes no water. A conductivity of 3.3 × 10⁻⁹ m/s is reported for the silty sand. With the datum on top of the impervious stratum, the headwater sits at 83 ft and the tailwater 1.2 m over the downstream bed. The net counts 16 potential drops across 6 channels. Three points are of interest: point 1 at 7.8 m elevation on equipotential 1, point 2 at 19.4 ft on equipotential 7, point 3 at 3.6 m on equipotential 10, with equipotential 0 the upstream bed.

Convert feet at 0.3048 m and take γ_w = 9.81 kN/m³. Determine u_point_1, u_point_2 and u_point_3 (kPa), the water pressure at points 1, 2 and 3. Neglect anisotropy unless stated.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `u_point_1` | 166.694 | kPa | ±2 % |
| `u_point_2` | 155.412 | kPa | ±2 % |
| `u_point_3` | 163.208 | kPa | ±2 % |

---
### T4P-SP-01-4a39722c6f6c

- Template: `T4P-SP-01`; family: `v04_public.seepage.sheet_pile_pore_pressures`
- Source: dual_implementation

**Problem**

Relative to the top of the impervious base (datum), water upstream stands at 76.8 ft and the downstream bed lies 1.4 m under the tailwater. Steel sheet piles retain water on one side; the sand they are driven into is 13.5 m thick between the bed and a clay that passes no water.
The wall's flow net: 16 head drops, 5 flow channels. Counting drops from the upstream bed, with elevations above the datum: point 1, 5 drops, 3.7 m; point 2, 6 drops, 11.4 ft; point 3, 7 drops, 3.5 m. The silty fine sand has a hydraulic conductivity of 4.6 × 10⁻⁹ m/s.
Use γ_w = 9.81 kN/m³ and 1 ft = 0.3048 m.

Neglect anisotropy unless stated. Compute the pore water pressures u_point_1, u_point_2 and u_point_3 at the three points, in kPa.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `u_point_1` | 167.257 | kPa | ±2 % |
| `u_point_2` | 164.251 | kPa | ±2 % |
| `u_point_3` | 158.786 | kPa | ±2 % |

---
### T4P-SP-01-4cd9d8ab3685

- Template: `T4P-SP-01`; family: `v04_public.seepage.sheet_pile_pore_pressures`
- Source: dual_implementation

**Problem**

Wanted: in kPa the pore pressures at points 1 to 3 (u_point_1, u_point_2, u_point_3). Convert feet at 0.3048 m and take γ_w = 9.81 kN/m³.

The wall's flow net: 14 head drops, 6 flow channels. Counting drops from the upstream bed, with elevations above the datum: point 1, 1 drops, 6.1 m; point 2, 3 drops, 15.4 ft; point 3, 9 drops, 4.7 m. Water flows under a single row of sheet piles through a sand layer 12.5 m thick from the bed to impermeable ground. With the datum on top of the impervious stratum, the headwater sits at 69.9 ft and the tailwater 1.6 m over the downstream bed. For the sand with silt the site report lists k = 8.5 × 10⁻⁷ m/s. Neglect anisotropy unless stated.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `u_point_1` | 144.117 | kPa | ±2 % |
| `u_point_2` | 147.813 | kPa | ±2 % |
| `u_point_3` | 117.459 | kPa | ±2 % |

---
### T4P-SP-01-8a0303c59615

- Template: `T4P-SP-01`; family: `v04_public.seepage.sheet_pile_pore_pressures`
- Source: dual_implementation

**Problem**

Water flows under a single row of sheet piles through a sand layer 19.5 m thick from the bed to impermeable ground. A conductivity of 3.7 × 10⁻³ m/s is reported for the medium sand. Elevations are measured from the top of the impervious layer. Upstream the water surface is at 96.1 ft; downstream the water stands 2 m above the bed. Flow net: N_f = 5, N_d = 12. Point 1 sits 6 m above datum after 4 drops, point 2 20.4 ft above datum after 8 drops, and point 3 6.8 m above datum after 10 drops, all drops counted from the upstream side.

Work in SI with γ_w = 9.81 kN/m³ (1 ft = 0.3048 m). Determine the pore water pressures u_point_1, u_point_2 and u_point_3 at the three points, in kPa. Neglect anisotropy unless stated.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `u_point_1` | 203.01 | kPa | ±2 % |
| `u_point_2` | 175.395 | kPa | ±2 % |
| `u_point_3` | 156.946 | kPa | ±2 % |

---
### T4P-SP-01-93782617fbb1

- Template: `T4P-SP-01`; family: `v04_public.seepage.sheet_pile_pore_pressures`
- Source: dual_implementation

**Problem**

Under the cut-off wall the sand is 13.5 m thick, from the river bed to an impermeable base. The clean medium sand has a hydraulic conductivity of 3.6 × 10⁻⁴ m/s.
Take the top of the impervious layer as datum: the upstream pool reaches elevation 80.4 ft, and on the downstream side 2.3 m of water covers the sand. The net counts 8 potential drops across 4 channels. Three points are of interest: point 1 at 2 m elevation on equipotential 3, point 2 at 23 ft on equipotential 4, point 3 at 3.3 m on equipotential 7, with equipotential 0 the upstream bed.

Neglect anisotropy unless stated. Water weighs γ_w = 9.81 kN/m³; a foot is 0.3048 m. Report the pore water pressures u_point_1, u_point_2 and u_point_3 at the three points, in kPa.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `u_point_1` | 188.756 | kPa | ±2 % |
| `u_point_2` | 128.929 | kPa | ±2 % |
| `u_point_3` | 133.301 | kPa | ±2 % |

---
### T4P-SP-01-970b1cad5d6e

- Template: `T4P-SP-01`; family: `v04_public.seepage.sheet_pile_pore_pressures`
- Source: dual_implementation

**Problem**

The upstream water level is 86.6 ft above the impervious layer, which is the datum, while downstream the bed carries 2.3 m of water. Under the cut-off wall the sand is 18 m thick, from the river bed to an impermeable base.
The net counts 16 potential drops across 4 channels. Three points are of interest: point 1 at 8.7 m elevation on equipotential 3, point 2 at 32.2 ft on equipotential 4, point 3 at 5.3 m on equipotential 14, with equipotential 0 the upstream bed. Laboratory tests on the silty fine sand gave k = 3.6 × 10⁻⁷ m/s.
Convert feet at 0.3048 m and take γ_w = 9.81 kN/m³.

Neglect anisotropy unless stated. Compute the pore water pressures u_point_1, u_point_2 and u_point_3 at the three points, in kPa.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `u_point_1` | 162.382 | kPa | ±2 % |
| `u_point_2` | 147.711 | kPa | ±2 % |
| `u_point_3` | 154.625 | kPa | ±2 % |

---
### T4P-SP-01-d6cd5c1d7a39

- Template: `T4P-SP-01`; family: `v04_public.seepage.sheet_pile_pore_pressures`
- Source: dual_implementation

**Problem**

Wanted: in kPa the pore pressures at points 1 to 3 (u_point_1, u_point_2, u_point_3). Work in SI with γ_w = 9.81 kN/m³ (1 ft = 0.3048 m).

The wall's flow net: 10 head drops, 6 flow channels. Counting drops from the upstream bed, with elevations above the datum: point 1, 2 drops, 5.3 m; point 2, 6 drops, 9.1 ft; point 3, 8 drops, 9.7 m. A sheet-pile wall is driven into a sand stratum 18 m thick, measured from the river bed down to impervious rock. Datum: the impervious surface. Headwater level 86.3 ft; downstream water depth over the bed 2.7 m. Laboratory tests on the silty fine sand gave k = 3.4 × 10⁻⁹ m/s. Neglect anisotropy unless stated.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `u_point_1` | 195.056 | kPa | ±2 % |
| `u_point_2` | 197.848 | kPa | ±2 % |
| `u_point_3` | 118.906 | kPa | ±2 % |

---
### T4P-SP-01-e436f1cf7a39

- Template: `T4P-SP-01`; family: `v04_public.seepage.sheet_pile_pore_pressures`
- Source: dual_implementation

**Problem**

The wall's piles stand in sand; the sand layer is 15 m thick, bed to impervious shale. The silty fine sand has a hydraulic conductivity of 1 × 10⁻⁵ m/s.
Relative to the top of the impervious base (datum), water upstream stands at 78.7 ft and the downstream bed lies 2.1 m under the tailwater. The wall's flow net: 14 head drops, 3 flow channels. Counting drops from the upstream bed, with elevations above the datum: point 1, 1 drops, 5.6 m; point 2, 3 drops, 27.3 ft; point 3, 4 drops, 5.8 m.

Neglect anisotropy unless stated. Water weighs γ_w = 9.81 kN/m³; a foot is 0.3048 m. Report the pressure in the pore water at each point, as u_point_1, u_point_2, u_point_3 in kPa.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `u_point_1` | 175.558 | kPa | ±2 % |
| `u_point_2` | 139.211 | kPa | ±2 % |
| `u_point_3` | 159.117 | kPa | ±2 % |

---
### T4P-SP-02-25859a68a2ad

- Template: `T4P-SP-02`; family: `v04_public.seepage.flow_line_gradient`
- Source: dual_implementation

**Problem**

Seepage beneath a small weir dissipates a total head of 6.8 m.
From the drawn net (3 channels, 8 drops), take the flow line through G, which has passed 3 drops, and F, which has passed 7; between them the line runs 16 ft. A conductivity of 6.7 × 10⁻⁸ m/s is reported for the sand with silt.
For j use i γ_w (γ_w = 9.81 kN/m³) and convert the ft length with 0.3048 m/ft.

Neglect anisotropy unless stated. Compute both the gradient i_avg along G-F and the corresponding seepage_force per cubic metre, in kN/m³.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `i_avg` | 0.697178 | - | ±2 % |
| `seepage_force` | 6.83932 | kN/m3 | ±2 % |

---
### T4P-SP-02-2ce231cb1aa1

- Template: `T4P-SP-02`; family: `v04_public.seepage.flow_line_gradient`
- Source: dual_implementation

**Problem**

The levels on the two sides of a barrage differ by 5.6 m, and that head drives the seepage.
The net has N_f = 5 and N_d = 14. Following a single flow line, point G lies after 9 drops and point F after 13; the curved path from G to F is 35.9 ft long. For the medium sand the site report lists k = 0.01 m/s.
Seepage force per cubic metre: γ_w times the gradient, γ_w = 9.81 kN/m³; feet to metres at 0.3048.

Neglect anisotropy unless stated. Compute i_avg between the two points and the drag of the water on the soil, seepage_force, per m³ (kN/m³).

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `i_avg` | 0.146221 | - | ±2 % |
| `seepage_force` | 1.43443 | kN/m3 | ±2 % |

---
### T4P-SP-02-3c565ae90c41

- Template: `T4P-SP-02`; family: `v04_public.seepage.flow_line_gradient`
- Source: dual_implementation

**Problem**

The head difference across a cut-off wall is 8.6 m, all of it lost in the soil under the wall. Of the 14 drops in the net (5 channels), 8 lie upstream of G and 11 upstream of F, both points on one flow line 21.3 ft long between them.
A conductivity of 1.9 × 10⁻⁴ m/s is reported for the clean medium sand.

Evaluate how steep the flow is between G and F (i_avg) and how hard it pushes on the grains, seepage_force in kN/m³, given that: Assume γ_w = 9.81 kN/m³; j equals i γ_w; one foot is 0.3048 m. Neglect anisotropy unless stated.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `i_avg` | 0.283855 | - | ±2 % |
| `seepage_force` | 2.78462 | kN/m3 | ±2 % |

---
### T4P-SP-02-4bb9da061b8b

- Template: `T4P-SP-02`; family: `v04_public.seepage.flow_line_gradient`
- Source: dual_implementation

**Problem**

Under a sluice structure the reservoir and tailwater differ by 8.8 m. The net has N_f = 5 and N_d = 8. Following a single flow line, point G lies after 6 drops and point F after 7; the curved path from G to F is 4.4 ft long.
A conductivity of 2.2 × 10⁻⁷ m/s is reported for the sand with silt.

Evaluate i_avg (dimensionless) and seepage_force (kN/m³) for the stretch of flow line between G and F, given that: Use j = γ_w i for the seepage force per cubic metre (γ_w = 9.81 kN/m³; 1 ft = 0.3048 m). Neglect anisotropy unless stated.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `i_avg` | 0.82021 | - | ±2 % |
| `seepage_force` | 8.04626 | kN/m3 | ±2 % |

---
### T4P-SP-02-5442534b852e

- Template: `T4P-SP-02`; family: `v04_public.seepage.flow_line_gradient`
- Source: dual_implementation

**Problem**

A cofferdam wall holds back water 5.6 m above the level on its dry side, and the difference drives seepage through the sand below. Pumping tests in the clean medium sand indicate a permeability near 4.9 × 10⁻⁴ m/s.
The net has N_f = 4 and N_d = 10. Following a single flow line, point G lies after 2 drops and point F after 5; the curved path from G to F is 18.1 ft long.

Neglect anisotropy unless stated. For j use i γ_w (γ_w = 9.81 kN/m³) and convert the ft length with 0.3048 m/ft. Report both the gradient i_avg along G-F and the corresponding seepage_force per cubic metre, in kN/m³.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `i_avg` | 0.30452 | - | ±2 % |
| `seepage_force` | 2.98734 | kN/m3 | ±2 % |

---
### T4P-SP-02-626182094be8

- Template: `T4P-SP-02`; family: `v04_public.seepage.flow_line_gradient`
- Source: dual_implementation

**Problem**

Wanted: i_avg (dimensionless) and seepage_force (kN/m³) for the stretch of flow line between G and F. Use j = γ_w i for the seepage force per cubic metre (γ_w = 9.81 kN/m³; 1 ft = 0.3048 m).

From the drawn net (3 channels, 12 drops), take the flow line through G, which has passed 1 drops, and F, which has passed 5; between them the line runs 15 ft. A cofferdam wall holds back water 8.6 m above the level on its dry side, and the difference drives seepage through the sand below. The silty fine sand conducts water with k = 2.2 × 10⁻⁸ m/s. Neglect anisotropy unless stated.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `i_avg` | 0.627005 | - | ±2 % |
| `seepage_force` | 6.15092 | kN/m3 | ±2 % |

---
### T4P-SP-02-6658d4e8a0a6

- Template: `T4P-SP-02`; family: `v04_public.seepage.flow_line_gradient`
- Source: dual_implementation

**Problem**

Wanted: i_avg, the mean gradient between G and F, and seepage_force (kN/m³) acting on the soil there. With γ_w = 9.81 kN/m³ and 0.3048 m to the foot, the force on the soil per unit volume is i γ_w.

The distance from G to F along their shared flow line is 18.2 ft; the net, with 3 channels and 16 drops, places G after drop 12 and F after drop 14. Seepage beneath a small weir dissipates a total head of 9.6 m. Pumping tests in the silty sand indicate a permeability near 3.7 × 10⁻⁹ m/s. Neglect anisotropy unless stated.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `i_avg` | 0.216319 | - | ±2 % |
| `seepage_force` | 2.12209 | kN/m3 | ±2 % |

---
### T4P-SP-02-b5a34b371cda

- Template: `T4P-SP-02`; family: `v04_public.seepage.flow_line_gradient`
- Source: dual_implementation

**Problem**

Under a sluice structure the reservoir and tailwater differ by 8.7 m. Laboratory tests on the medium sand gave k = 2.4 × 10⁻³ m/s.
A net of 10 potential drops and 4 channels describes the flow. One flow line passes through G (equipotential 3) and later F (equipotential 7), the two separated by 33.8 ft of path.

Neglect anisotropy unless stated. With γ_w = 9.81 kN/m³ and 0.3048 m to the foot, the force on the soil per unit volume is i γ_w. Report both the gradient i_avg along G-F and the corresponding seepage_force per cubic metre, in kN/m³.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `i_avg` | 0.337791 | - | ±2 % |
| `seepage_force` | 3.31373 | kN/m3 | ±2 % |

---
### T4P-SP-02-da828ef025c8

- Template: `T4P-SP-02`; family: `v04_public.seepage.flow_line_gradient`
- Source: dual_implementation

**Problem**

Water crossing under a sheet-pile cut-off loses 7.7 m of head from entry to exit. Of the 14 drops in the net (4 channels), 5 lie upstream of G and 7 upstream of F, both points on one flow line 9.9 ft long between them.
Laboratory tests on the silty fine sand gave k = 2.6 × 10⁻⁶ m/s.

Evaluate the mean gradient i_avg over G-F and seepage_force, the resulting force per unit volume in kN/m³, given that: Take γ_w = 9.81 kN/m³, express the path in metres (0.3048 m per ft), and use j = i γ_w. Neglect anisotropy unless stated.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `i_avg` | 0.364538 | - | ±2 % |
| `seepage_force` | 3.57612 | kN/m3 | ±2 % |

---
### T4P-SP-03-00975eb3412e

- Template: `T4P-SP-03`; family: `v04_public.seepage.dam_piezometers`
- Source: dual_implementation

**Problem**

Reservoir level exceeds tailwater by 27.5 m at this concrete dam. The dam is founded on clean medium sand, pervious down to bedrock. The clean medium sand conducts water with k = 4.7 × 10⁻⁵ m/s.
Tailwater depth over the downstream ground is 2.3 m; the underside of the dam is at ground level. A piezometer through the base has its tip 6 m below the base; water in its standpipe rises to 21.5 m above the base. The flow net has 14 drops and 3 channels, and base point C lies on the equipotential 6 drops from the upstream face.

Neglect anisotropy unless stated. Heads are referred to a datum at the tailwater surface, so points below it have negative elevation; γ_w = 9.81 kN/m³. Report hp_points and h_points, the pressure and total heads at the piezometer tip in m, and u_base, the uplift at C in kPa.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `hp_points` | 27.5 | m | ±2 % |
| `h_points` | 19.2 | m | ±2 % |
| `u_base` | 176.72 | kPa | ±2 % |

---
### T4P-SP-03-0892182eae85

- Template: `T4P-SP-03`; family: `v04_public.seepage.dam_piezometers`
- Source: dual_implementation

**Problem**

Reservoir level exceeds tailwater by 27 m at this concrete dam. Under the dam is clean gravel, a pervious bed that ends on rock which passes no water. The clean gravel conducts water with k = 0.42 m/s.
Downstream, 2.5 m of tailwater stands over the ground surface, and the dam base lies at that ground level. Readings: the piezometer tip is 14.5 m deep below the base and its water column stands 16.5 m over the base. Net: 14 head drops, 5 channels; base point C sits after 2 drops.

Neglect anisotropy unless stated. Adopt a datum at the tailwater surface (elevations negative beneath it) and γ_w = 9.81 kN/m³. Report hp_points, the head of water above the tip (m); h_points, the tip's total head (m); u_base, the uplift under C (kPa).

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `hp_points` | 31 | m | ±2 % |
| `h_points` | 14 | m | ±2 % |
| `u_base` | 251.556 | kPa | ±2 % |

---
### T4P-SP-03-3b7e472d00b3

- Template: `T4P-SP-03`; family: `v04_public.seepage.dam_piezometers`
- Source: dual_implementation

**Problem**

The pool behind this concrete dam is 23 m higher than the tailwater below it. Point C on the base is 12 drops along a net of 14 drops and 4 channels. A piezometer installed through the base ends 8 m below it, and its water stands 11.7 m above the base.
Seepage passes through sandy gravel beneath the base; the rock below it is impervious. Its permeability, measured on samples of the sandy gravel, is 0.2 m/s. Below the toe the ground carries 2.7 m of tailwater, and the base was founded at ground level.

Evaluate three numbers: pressure head hp_points and total head h_points at the tip (m), uplift u_base at C (kPa), given that: Use a datum at the tailwater surface for elevations and total heads, with γ_w = 9.81 kN/m³. Neglect anisotropy unless stated.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `hp_points` | 19.7 | m | ±2 % |
| `h_points` | 9 | m | ±2 % |
| `u_base` | 58.7199 | kPa | ±2 % |

---
### T4P-SP-03-55b51a3422fa

- Template: `T4P-SP-03`; family: `v04_public.seepage.dam_piezometers`
- Source: dual_implementation

**Problem**

Below the toe the ground carries 2.4 m of tailwater, and the base was founded at ground level. A concrete gravity dam holds its reservoir 38 m above the tailwater.
For the net, count 12 drops and 5 channels; C, on the base, follows the 6th drop. The piezometer's tip is 7.5 m below the base and its reading 29.7 m above it. The base was cast on medium sand; below this pervious bed is watertight rock. The medium sand conducts water with k = 3.9 × 10⁻⁵ m/s.
All heads relative to a datum at the tailwater surface; for pressures γ_w = 9.81 kN/m³.

Neglect anisotropy unless stated. Compute the piezometer's pressure head hp_points (m), its total head h_points (m) and the uplift pressure u_base at point C (kPa).

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `hp_points` | 37.2 | m | ±2 % |
| `h_points` | 27.3 | m | ±2 % |
| `u_base` | 209.934 | kPa | ±2 % |

---
### T4P-SP-03-7a60e929ac77

- Template: `T4P-SP-03`; family: `v04_public.seepage.dam_piezometers`
- Source: dual_implementation

**Problem**

Across the concrete dam the water levels differ by 42 m. Under the dam is medium sand, a pervious bed that ends on rock which passes no water. For the medium sand the site report lists k = 6.4 × 10⁻⁴ m/s.
Downstream, 1.5 m of tailwater stands over the ground surface, and the dam base lies at that ground level. Point C on the base is 5 drops along a net of 14 drops and 3 channels. A piezometer installed through the base ends 6 m below it, and its water stands 26.8 m above the base.

Neglect anisotropy unless stated. All heads relative to a datum at the tailwater surface; for pressures γ_w = 9.81 kN/m³. Report at the piezometer tip the pressure head hp_points and total head h_points (m); at C the uplift pressure u_base (kPa).

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `hp_points` | 32.8 | m | ±2 % |
| `h_points` | 25.3 | m | ±2 % |
| `u_base` | 279.585 | kPa | ±2 % |

---
### T4P-SP-03-9d2b474b6a2b

- Template: `T4P-SP-03`; family: `v04_public.seepage.dam_piezometers`
- Source: dual_implementation

**Problem**

The pool behind this concrete dam is 27.5 m higher than the tailwater below it. The base was cast on sandy gravel; below this pervious bed is watertight rock. Its permeability, measured on samples of the sandy gravel, is 0.048 m/s. Ground level downstream, which is also the base level, lies 3.3 m under the tailwater surface. Piezometer P: tip 11.5 m beneath the base, standpipe water level 19.2 m above the base. In the net (5 channels, 8 drops) point C on the base has passed 5 drops.

Use a datum at the tailwater surface for elevations and total heads, with γ_w = 9.81 kN/m³. Determine hp_points and h_points, the pressure and total heads at the piezometer tip in m, and u_base, the uplift at C in kPa. Neglect anisotropy unless stated.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `hp_points` | 30.7 | m | ±2 % |
| `h_points` | 15.9 | m | ±2 % |
| `u_base` | 133.539 | kPa | ±2 % |

---
### T4P-SP-03-c08290d8a1ba

- Template: `T4P-SP-03`; family: `v04_public.seepage.dam_piezometers`
- Source: dual_implementation

**Problem**

A head of 40 m acts across the concrete dam from reservoir to tailwater. Monitoring shows a piezometer, tip 12.5 m below the base, whose water rises 31.4 m above the base. The net counts 12 drops across 5 channels, with point C under the base 8 drops in.
The base was cast on sandy gravel; below this pervious bed is watertight rock. A conductivity of 0.016 m/s is reported for the sandy gravel. Downstream, 2.3 m of tailwater stands over the ground surface, and the dam base lies at that ground level.

Evaluate the piezometer's pressure head hp_points (m), its total head h_points (m) and the uplift pressure u_base at point C (kPa), given that: All heads relative to a datum at the tailwater surface; for pressures γ_w = 9.81 kN/m³. Neglect anisotropy unless stated.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `hp_points` | 43.9 | m | ±2 % |
| `h_points` | 29.1 | m | ±2 % |
| `u_base` | 153.363 | kPa | ±2 % |

---
### T4P-SP-03-f5735920b21a

- Template: `T4P-SP-03`; family: `v04_public.seepage.dam_piezometers`
- Source: dual_implementation

**Problem**

Wanted: at the piezometer tip the pressure head hp_points and total head h_points (m); at C the uplift pressure u_base (kPa). Adopt a datum at the tailwater surface (elevations negative beneath it) and γ_w = 9.81 kN/m³.

The flow net under the dam has N_d = 12 and N_f = 5. A standpipe piezometer with its tip 11.5 m under the base reads a water level 31.1 m above the base; point C on the base is 5 drops downstream of the heel's equipotential 0. Reservoir level exceeds tailwater by 39 m at this concrete dam. The tailwater is 2.1 m deep where it covers the ground on which the base sits. Seepage passes through medium sand beneath the base; the rock below it is impervious. The medium sand has a hydraulic conductivity of 7.2 × 10⁻³ m/s. Neglect anisotropy unless stated.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `hp_points` | 42.6 | m | ±2 % |
| `h_points` | 29 | m | ±2 % |
| `u_base` | 243.778 | kPa | ±2 % |

---
### T4P-SP-03-f870fc3f93c5

- Template: `T4P-SP-03`; family: `v04_public.seepage.dam_piezometers`
- Source: dual_implementation

**Problem**

Headwater behind the concrete dam stands 38.5 m higher than the water downstream. Piezometer P: tip 14 m beneath the base, standpipe water level 14.6 m above the base. In the net (3 channels, 10 drops) point C on the base has passed 8 drops.
Under the dam is sandy gravel, a pervious bed that ends on rock which passes no water. The sandy gravel conducts water with k = 0.098 m/s. Below the toe the ground carries 3.2 m of tailwater, and the base was founded at ground level.

Evaluate the piezometer's pressure head hp_points (m), its total head h_points (m) and the uplift pressure u_base at point C (kPa), given that: Measure every head from the datum at the tailwater surface; take γ_w = 9.81 kN/m³. Neglect anisotropy unless stated.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `hp_points` | 28.6 | m | ±2 % |
| `h_points` | 11.4 | m | ±2 % |
| `u_base` | 106.929 | kPa | ±2 % |

---
### T4P-SP-04-1b4ef58221f4

- Template: `T4P-SP-04`; family: `v04_public.seepage.two_pile_dam`
- Source: dual_implementation

**Problem**

For its full length of 100 m the dam stands on sand with cut-off piles at heel and toe; the headwater and tailwater levels differ by 38.5 m. The net counts 3 channels with 12.4 drops. The exit gradient is the drop's head over the 12 m exit square; along the base, point A is reached after 2 drops.
Foundation soil: sand with silt, γ_sat 19 kN/m³, conductivity 7.6 × 10⁻⁶ cm/s. Downstream the water just covers the ground; the base is embedded 1.1 m below that level.

Evaluate the seepage loss under the whole dam q_total in m³/day, the exit gradient i_exit, the uplift u_base_points at A in kPa, and FS_piping, given that: Refer heads to the datum at the tailwater surface with γ_w = 9.81 kN/m³; judge piping by i_c / i_exit where i_c = (γ_sat − γ_w)/γ_w. Neglect anisotropy unless stated.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_total` | 6.11628 | m3/day | ±2 % |
| `i_exit` | 0.258737 | - | ±2 % |
| `u_base_points` | 327.559 | kPa | ±2 % |
| `FS_piping` | 3.62067 | - | ±2 % |

---
### T4P-SP-04-2349cd0e7dd7

- Template: `T4P-SP-04`; family: `v04_public.seepage.two_pile_dam`
- Source: dual_implementation

**Problem**

A concrete dam 125 m long has a sheet-pile cut-off under its heel and another under its toe; headwater is 41 m above tailwater. Net data: 11.8 drops, 4 channels, exit square length 6.5 m (i_exit = head per drop / that length), and base point A at 5.9 drops from entry.
Tests on the silty sand under the base give k = 1.4 × 10⁻⁵ cm/s; it weighs 18.9 kN/m³ saturated. The tailwater surface is level with the downstream ground, and the dam's base is 1 m below it.

Evaluate q_total in cubic metres per day for the entire dam, i_exit at the toe, u_base_points under A in kPa, and FS_piping, given that: Take i_c = (γ_sat − γ_w)/γ_w; the safety against piping is the ratio of i_c to i_exit; γ_w = 9.81 kN/m³; datum at the tailwater surface. Neglect anisotropy unless stated.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_total` | 21.0142 | m3/day | ±2 % |
| `i_exit` | 0.53455 | - | ±2 % |
| `u_base_points` | 210.915 | kPa | ±2 % |
| `FS_piping` | 1.73343 | - | ±2 % |

---
### T4P-SP-04-465dd52b58d7

- Template: `T4P-SP-04`; family: `v04_public.seepage.two_pile_dam`
- Source: dual_implementation

**Problem**

Wanted: the seepage loss under the whole dam q_total in m³/day, the exit gradient i_exit, the uplift u_base_points at A in kPa, and FS_piping. Take i_c = (γ_sat − γ_w)/γ_w; the safety against piping is the ratio of i_c to i_exit; γ_w = 9.81 kN/m³; datum at the tailwater surface.

A hand-drawn net gives 3 channels and 12.7 drops; its exit element, beside the downstream pile, measures 9.5 m along the flow, so i_exit is Δh over 9.5 m. Point A under the base is 7.4 drops in. Two rows of sheet piles, one at each end of the base, cut into the foundation of a dam that runs 200 m across the valley, its headwater 40 m above tailwater. Base level is 2.2 m beneath the downstream surface, where the tailwater stands. Below the dam lies sand with silt: hydraulic conductivity 3.2 × 10⁻⁴ cm/s, saturated unit weight 18.8 kN/m³. Neglect anisotropy unless stated.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_total` | 522.482 | m3/day | ±2 % |
| `i_exit` | 0.331538 | - | ±2 % |
| `u_base_points` | 185.339 | kPa | ±2 % |
| `FS_piping` | 2.76413 | - | ±2 % |

---
### T4P-SP-04-5e5d0228f22c

- Template: `T4P-SP-04`; family: `v04_public.seepage.two_pile_dam`
- Source: dual_implementation

**Problem**

Wanted: q_total (m³/day for the dam's full length), i_exit, u_base_points at point A (kPa) and the piping factor FS_piping. Take i_c = (γ_sat − γ_w)/γ_w; the safety against piping is the ratio of i_c to i_exit; γ_w = 9.81 kN/m³; datum at the tailwater surface.

A hand-drawn net gives 5 channels and 13.3 drops; its exit element, beside the downstream pile, measures 5.5 m along the flow, so i_exit is Δh over 5.5 m. Point A under the base is 10.6 drops in. Upstream and downstream cut-off piles protect the 125 m dam, across which the water surfaces differ by 31.5 m. Base level is 2.2 m beneath the downstream surface, where the tailwater stands. A permeability of 1 × 10⁻³ cm/s and a saturated unit weight of 18.5 kN/m³ describe the silty sand below. Neglect anisotropy unless stated.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_total` | 1278.95 | m3/day | ±2 % |
| `i_exit` | 0.430622 | - | ±2 % |
| `u_base_points` | 84.3144 | kPa | ±2 % |
| `FS_piping` | 2.0571 | - | ±2 % |

---
### T4P-SP-04-67b7dac041ac

- Template: `T4P-SP-04`; family: `v04_public.seepage.two_pile_dam`
- Source: dual_implementation

**Problem**

The tailwater surface is level with the downstream ground, and the dam's base is 2.1 m below it. Sheet piles at the heel and the toe cut into the sand under a dam 120 m long that is holding headwater 38 m above tailwater (the head difference H).
A hand-drawn net gives 3 channels and 9 drops; its exit element, beside the downstream pile, measures 6 m along the flow, so i_exit is Δh over 6 m. Point A under the base is 5.4 drops in. The sand with silt under the dam has k = 2.1 × 10⁻⁶ cm/s; saturated, it weighs 20 kN/m³.
Take i_c = (γ_sat − γ_w)/γ_w; the safety against piping is the ratio of i_c to i_exit; γ_w = 9.81 kN/m³; datum at the tailwater surface.

Neglect anisotropy unless stated. Compute how much water passes under the dam per day (q_total, m³/day), i_exit, the base pressure u_base_points at A (kPa), and FS_piping.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_total` | 2.75789 | m3/day | ±2 % |
| `i_exit` | 0.703704 | - | ±2 % |
| `u_base_points` | 169.713 | kPa | ±2 % |
| `FS_piping` | 1.4761 | - | ±2 % |

---
### T4P-SP-04-c87259b378f1

- Template: `T4P-SP-04`; family: `v04_public.seepage.two_pile_dam`
- Source: dual_implementation

**Problem**

Two rows of sheet piles, one at each end of the base, cut into the foundation of a dam that runs 70 m across the valley, its headwater 23 m above tailwater. Seepage passes through silty fine sand (k 2.9 × 10⁻⁷ cm/s, γ_sat 20.7 kN/m³). The tailwater surface is level with the downstream ground, and the dam's base is 2.7 m below it. The net under the dam: 3 channels, N_d = 9.2 drops in total (any partial last drop included at its fraction), exit square 7.5 m long, its gradient Δh per drop over that length; A sits at 8.2 drops.

Refer heads to the datum at the tailwater surface with γ_w = 9.81 kN/m³; judge piping by i_c / i_exit where i_c = (γ_sat − γ_w)/γ_w. Determine four results: daily seepage loss q_total (m³/day), exit gradient i_exit, pressure u_base_points under A (kPa), safety FS_piping. Neglect anisotropy unless stated.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_total` | 0.131544 | m3/day | ±2 % |
| `i_exit` | 0.333333 | - | ±2 % |
| `u_base_points` | 51.012 | kPa | ±2 % |
| `FS_piping` | 3.33028 | - | ±2 % |

---
### T4P-SP-04-d3ea8227e4dd

- Template: `T4P-SP-04`; family: `v04_public.seepage.two_pile_dam`
- Source: dual_implementation

**Problem**

For its full length of 155 m the dam stands on sand with cut-off piles at heel and toe; the headwater and tailwater levels differ by 29.5 m. With 13.5 drops in 3 channels, the head per drop over the exit element's 10 m gives i_exit, and base point A lies 6.4 drops downstream of the entry.
A permeability of 1.7 × 10⁻⁶ cm/s and a saturated unit weight of 20.5 kN/m³ describe the silty fine sand below. Base level is 2.7 m beneath the downstream surface, where the tailwater stands.

Evaluate q_total in cubic metres per day for the entire dam, i_exit at the toe, u_base_points under A in kPa, and FS_piping, given that: For piping take i_c = (γ_sat − γ_w)/γ_w and FS = i_c / i_exit; elevations and heads use the datum at the tailwater surface; γ_w = 9.81 kN/m³. Neglect anisotropy unless stated.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_total` | 1.49246 | m3/day | ±2 % |
| `i_exit` | 0.218519 | - | ±2 % |
| `u_base_points` | 178.687 | kPa | ±2 % |
| `FS_piping` | 4.98678 | - | ±2 % |

---
### T4P-SP-04-d482252081e1

- Template: `T4P-SP-04`; family: `v04_public.seepage.two_pile_dam`
- Source: dual_implementation

**Problem**

The dam, 165 m in length, retains a headwater-to-tailwater head difference of 32.5 m and is fitted with upstream and downstream sheet piles. The silty sand under the dam has k = 6 × 10⁻⁶ cm/s; saturated, it weighs 19.7 kN/m³. The tailwater surface is level with the downstream ground, and the dam's base is 1.3 m below it. The flow net has 5 flow channels and N_d = 11 equipotential drops (any partial last drop is already counted as its fraction; use N_d = 11 as stated). The exit square at the toe pile is 11 m long, and the exit gradient is the head per drop over that length. Base point A lies 6.6 drops from the upstream end.

Take i_c = (γ_sat − γ_w)/γ_w; the safety against piping is the ratio of i_c to i_exit; γ_w = 9.81 kN/m³; datum at the tailwater surface. Determine seepage q_total (m³/day, whole length), exit gradient i_exit, uplift u_base_points at point A (kPa), piping safety FS_piping. Neglect anisotropy unless stated.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_total` | 12.636 | m3/day | ±2 % |
| `i_exit` | 0.268595 | - | ±2 % |
| `u_base_points` | 140.283 | kPa | ±2 % |
| `FS_piping` | 3.75344 | - | ±2 % |

---
### T4P-SP-04-d75e82017aaa

- Template: `T4P-SP-04`; family: `v04_public.seepage.two_pile_dam`
- Source: dual_implementation

**Problem**

A concrete dam 60 m long has a sheet-pile cut-off under its heel and another under its toe; headwater is 37.5 m above tailwater. Foundation soil: sand with silt, γ_sat 19.4 kN/m³, conductivity 3.7 × 10⁻⁵ cm/s. Downstream the water just covers the ground; the base is embedded 1.7 m below that level. The flow net has 3 flow channels and N_d = 10.7 equipotential drops (any partial last drop is already counted as its fraction; use N_d = 10.7 as stated). The exit square at the toe pile is 7 m long, and the exit gradient is the head per drop over that length. Base point A lies 2.6 drops from the upstream end.

Heads from the datum at the tailwater surface; γ_w = 9.81 kN/m³; piping safety FS = i_c / i_exit with i_c = (γ_sat − γ_w)/γ_w. Determine the seepage loss under the whole dam q_total in m³/day, the exit gradient i_exit, the uplift u_base_points at A in kPa, and FS_piping. Neglect anisotropy unless stated.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `q_total` | 20.1667 | m3/day | ±2 % |
| `i_exit` | 0.500668 | - | ±2 % |
| `u_base_points` | 295.162 | kPa | ±2 % |
| `FS_piping` | 1.95254 | - | ±2 % |

---
### T4P-SP-05-03989001d409

- Template: `T4P-SP-05`; family: `v04_public.seepage.layered_levee`
- Source: dual_implementation

**Problem**

During a flood the river stands 5.8 m higher than the land behind a levee whose base is 54 m across. Borings under the levee log silty fine sand from its base to 2.5 m depth (k = 1 × 10⁻³ cm/s), clean medium sand from 2.5 to 3.5 m (k = 0.081 cm/s), and firm clay from 3.5 to 9 m (k = 1.2 × 10⁻⁹ cm/s), on impervious rock.

For q, use horizontal flow through all three layers under a gradient of head over base width. Determine k_h_eq and k_v_eq of the layered ground (m/s), and how much water q passes under each metre of levee per day (m³/day/m). Neglect anisotropy unless stated.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `k_h_eq` | 9.27778e-05 | m/s | ±2 % |
| `k_v_eq` | 1.96364e-11 | m/s | ±2 % |
| `q` | 7.7488 | m3/day/m | ±2 % |

---
### T4P-SP-05-321f233f2680

- Template: `T4P-SP-05`; family: `v04_public.seepage.layered_levee`
- Source: dual_implementation

**Problem**

Wanted: the layered foundation's k_h_eq and k_v_eq (m/s) and the seepage q beneath it (m³/day/m). For q, use horizontal flow through all three layers under a gradient of head over base width.

An earth embankment 71 m across its base separates the flooded river from land 6 m lower in water level. Borings under the levee log sand with silt from its base to 4.7 m depth (k = 5.6 × 10⁻⁷ cm/s), medium sand from 4.7 to 5.5 m (k = 0.049 cm/s), and medium clay from 5.5 to 10 m (k = 1.3 × 10⁻⁹ cm/s), on impervious rock. Neglect anisotropy unless stated.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `k_h_eq` | 3.92026e-05 | m/s | ±2 % |
| `k_v_eq` | 2.8819e-11 | m/s | ±2 % |
| `q` | 2.86234 | m3/day/m | ±2 % |

---
### T4P-SP-05-545e84fdb5ba

- Template: `T4P-SP-05`; family: `v04_public.seepage.layered_levee`
- Source: dual_implementation

**Problem**

Water rises 6.1 m above the protected side of an earth levee with a base width of 65 m.
Borings under the levee log silty sand from its base to 3.4 m depth (k = 3.3 × 10⁻⁶ cm/s), medium dense sand from 3.4 to 4 m (k = 0.022 cm/s), and medium stiff clay from 4 to 6.5 m (k = 1.1 × 10⁻⁹ cm/s), on impervious rock.
For q, use horizontal flow through all three layers under a gradient of head over base width.

Neglect anisotropy unless stated. Compute the layered foundation's k_h_eq and k_v_eq (m/s) and the seepage q beneath it (m³/day/m).

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `k_h_eq` | 2.0325e-05 | m/s | ±2 % |
| `k_v_eq` | 2.8587e-11 | m/s | ±2 % |
| `q` | 1.07121 | m3/day/m | ±2 % |

---
### T4P-SP-05-6c2bbe1aa2d7

- Template: `T4P-SP-05`; family: `v04_public.seepage.layered_levee`
- Source: dual_implementation

**Problem**

During a flood the river stands 7.8 m higher than the land behind a levee whose base is 69 m across.
The ground beneath is layered: silty fine sand down to 5.1 m with k = 1.7 × 10⁻⁵ cm/s, then a lens of medium dense sand to 5.7 m with k = 0.44 cm/s, then medium stiff clay to rock at 9.2 m with k = 1 × 10⁻⁹ cm/s.

Evaluate k_h_eq and k_v_eq of the layered ground (m/s), and how much water q passes under each metre of levee per day (m³/day/m), given that: Model the seepage beneath the levee as horizontal flow through all three layers under a gradient of head over base width. Neglect anisotropy unless stated.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `k_h_eq` | 0.000287051 | m/s | ±2 % |
| `k_v_eq` | 2.62835e-11 | m/s | ±2 % |
| `q` | 25.7932 | m3/day/m | ±2 % |

---
### T4P-SP-05-6d494a15c26c

- Template: `T4P-SP-05`; family: `v04_public.seepage.layered_levee`
- Source: dual_implementation

**Problem**

A flood levee 112 m wide at its base holds the river 6.6 m above the landside water level. The ground beneath is layered: sand with silt down to 5.7 m with k = 5.1 × 10⁻⁴ cm/s, then a lens of medium sand to 6.2 m with k = 0.7 cm/s, then medium stiff clay to rock at 9.8 m with k = 1.1 × 10⁻⁹ cm/s.


Neglect anisotropy unless stated. Take horizontal flow through all three layers under a gradient of head over base width, down to rock. Report the layered foundation's k_h_eq and k_v_eq (m/s) and the seepage q beneath it (m³/day/m).

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `k_h_eq` | 0.000360109 | m/s | ±2 % |
| `k_v_eq` | 2.99443e-11 | m/s | ±2 % |
| `q` | 17.968 | m3/day/m | ±2 % |

---
### T4P-SP-05-7a1da25922e5

- Template: `T4P-SP-05`; family: `v04_public.seepage.layered_levee`
- Source: dual_implementation

**Problem**

Flood stage puts 6.7 m of head across the levee, which spans 80 m from toe to toe. The firm clay at 2.5-7.4 m (k = 2.1 × 10⁻⁹ cm/s) lies under a lens of medium sand at 2-2.5 m (k = 0.14 cm/s), itself below sand with silt from the base to 2 m (k = 1.7 × 10⁻⁶ cm/s); rock follows.

Take horizontal flow through all three layers under a gradient of head over base width, down to rock. Determine the two equivalent permeabilities, k_h_eq along and k_v_eq across the layering (m/s), and the underseepage q in m³/day per metre. Neglect anisotropy unless stated.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `k_h_eq` | 9.45992e-05 | m/s | ±2 % |
| `k_v_eq` | 3.16983e-11 | m/s | ±2 % |
| `q` | 5.06545 | m3/day/m | ±2 % |

---
### T4P-SP-05-9004ab5c281d

- Template: `T4P-SP-05`; family: `v04_public.seepage.layered_levee`
- Source: dual_implementation

**Problem**

An earth embankment 102 m across its base separates the flooded river from land 9.4 m lower in water level.
Borings under the levee log silty fine sand from its base to 2.7 m depth (k = 3.3 × 10⁻⁵ cm/s), medium sand from 2.7 to 3.8 m (k = 0.07 cm/s), and firm clay from 3.8 to 7.9 m (k = 5.8 × 10⁻⁹ cm/s), on impervious rock.
Seepage: horizontal flow through all three layers under a gradient of head over base width.

Neglect anisotropy unless stated. Compute k_h_eq (horizontal) and k_v_eq (vertical), both in m/s, then q in m³/day per metre length.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `k_h_eq` | 9.75812e-05 | m/s | ±2 % |
| `k_v_eq` | 1.11743e-10 | m/s | ±2 % |
| `q` | 6.13811 | m3/day/m | ±2 % |

---
### T4P-SP-05-b0f0ed5c1972

- Template: `T4P-SP-05`; family: `v04_public.seepage.layered_levee`
- Source: dual_implementation

**Problem**

Wanted: k_h_eq (horizontal) and k_v_eq (vertical), both in m/s, then q in m³/day per metre length. Consider only horizontal flow through all three layers under a gradient of head over base width.

The levee's footprint is 76 m wide; at design flood the head across it is 6.4 m. The ground beneath is layered: silty sand down to 5.1 m with k = 1.4 × 10⁻⁴ cm/s, then a lens of medium sand to 6.6 m with k = 0.039 cm/s, then firm clay to rock at 10.2 m with k = 1.2 × 10⁻⁸ cm/s. Neglect anisotropy unless stated.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `k_h_eq` | 5.8053e-05 | m/s | ±2 % |
| `k_v_eq` | 3.39959e-10 | m/s | ±2 % |
| `q` | 4.30829 | m3/day/m | ±2 % |

---
### T4P-SP-05-f261667f291d

- Template: `T4P-SP-05`; family: `v04_public.seepage.layered_levee`
- Source: dual_implementation

**Problem**

Flood stage puts 9 m of head across the levee, which spans 118 m from toe to toe.
Three strata separate the levee from bedrock at 10.2 m: silty fine sand reaching 5.1 m deep and conducting 1 × 10⁻⁵ cm/s, medium sand reaching 6.5 m at 0.015 cm/s, and medium clay below at 1.1 × 10⁻⁸ cm/s.
For q, use horizontal flow through all three layers under a gradient of head over base width.

Neglect anisotropy unless stated. Compute the equivalent permeabilities k_h_eq and k_v_eq in m/s, and the flow q under the levee in m³/day per metre of levee.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `k_h_eq` | 2.06383e-05 | m/s | ±2 % |
| `k_v_eq` | 3.02784e-10 | m/s | ±2 % |
| `q` | 1.38723 | m3/day/m | ±2 % |

---
### T4P-SP-06-0588215d6276

- Template: `T4P-SP-06`; family: `v04_public.seepage.cofferdam_embedment`
- Source: dual_implementation

**Problem**

Excavation inside the sheeted enclosure has reached 2.5 m under the original bed, with 5.5 m of river water standing outside. Site data for the medium sand: thickness 23 m from bed to clay, γ_sat = 19.8 kN/m³, φ′ = 33°. Tips of the piles: 3.8 m under the excavated surface. Penetrations and thicknesses count from the bed on the river side and from the floor on the dry side. The design calls for a factor of safety of 2 against heave of the excavation floor.

Pumping is continuous: the water inside the cofferdam is pumped down to the excavation floor. Method: Harr's method of fragments with two type II fragments, exit on the pit side. Criterion: FS = i_c / i_E, i_c = (γ_sat − γ_w)/γ_w. Water: γ_w = 9.81 kN/m³. Determine two values: i_exit now, and the embedment d_required in m below the floor for the required safety. Neglect anisotropy unless stated.

For each type II fragment, m = sin(πs/2T) and Φ = K(m)/K(√(1 − m²)), where K is the complete elliptic integral of the first kind with modulus m; a fragment's head loss is Φ_i·h/ΣΦ, and the exit gradient of the inside fragment is i_E = h_exit·π/(2·K(m)·T·m).

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `i_exit` | 0.610283 | - | ±2 % |
| `d_required` | 4.58683 | m | ±2 % |

---
### T4P-SP-06-091ad024ed3d

- Template: `T4P-SP-06`; family: `v04_public.seepage.cofferdam_embedment`
- Source: dual_implementation

**Problem**

Wanted: the present exit gradient i_exit, then the pile embedment d_required (m below the floor) meeting the heave criterion exactly. Pumping is continuous: the water inside the cofferdam is pumped down to the excavation floor. With γ_w = 9.81 kN/m³, i_c = (γ_sat − γ_w)/γ_w and FS = i_c / i_E, evaluate i_E by Harr's method of fragments with two type II fragments.

The piles now reach 6.9 m below the excavation floor. On the river side a fragment's penetration and layer thickness are measured from the river bed; on the excavation side, from the floor. The cofferdam's sheet piles hold back 7.9 m of river water while the enclosed sand is removed to 1.5 m below bed level and the floor kept free of water. Dense clean sand with saturated unit weight 21.4 kN/m³ and friction angle 39° extends 23.5 m beneath the bed to clay that passes no water. Target: FS 1.5 against boiling of the excavation floor. Neglect anisotropy unless stated.

For each type II fragment, m = sin(πs/2T) and Φ = K(m)/K(√(1 − m²)), where K is the complete elliptic integral of the first kind with modulus m; a fragment's head loss is Φ_i·h/ΣΦ, and the exit gradient of the inside fragment is i_E = h_exit·π/(2·K(m)·T·m).

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `i_exit` | 0.409866 | - | ±2 % |
| `d_required` | 3.56819 | m | ±2 % |

---
### T4P-SP-06-210c9babef9d

- Template: `T4P-SP-06`; family: `v04_public.seepage.cofferdam_embedment`
- Source: dual_implementation

**Problem**

Target: FS 2 against boiling of the excavation floor. Excavation inside the sheeted enclosure has reached 2.5 m under the original bed, with 3.2 m of river water standing outside. Site data for the dense clean sand: thickness 12 m from bed to clay, γ_sat = 20.5 kN/m³, φ′ = 37°.
At present the pile tips are 3 m under the excavation floor. Measure the outside fragment from the river bed and the inside fragment from the floor of the pit.

Neglect anisotropy unless stated. Pumping is continuous: the water inside the cofferdam is pumped down to the excavation floor. With γ_w = 9.81 kN/m³, i_c = (γ_sat − γ_w)/γ_w and FS = i_c / i_E, evaluate i_E by Harr's method of fragments with two type II fragments. Report the exit gradient i_exit at the present embedment and the embedment d_required below the floor (m) that just gives the required factor of safety.

For each type II fragment, m = sin(πs/2T) and Φ = K(m)/K(√(1 − m²)), where K is the complete elliptic integral of the first kind with modulus m; a fragment's head loss is Φ_i·h/ΣΦ, and the exit gradient of the inside fragment is i_E = h_exit·π/(2·K(m)·T·m).

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `i_exit` | 0.528609 | - | ±2 % |
| `d_required` | 2.90732 | m | ±2 % |

---
### T4P-SP-06-517e9e214ca7

- Template: `T4P-SP-06`; family: `v04_public.seepage.cofferdam_embedment`
- Source: dual_implementation

**Problem**

The owner requires FS = 2 for the bottom of the cofferdam pit. Pumps keep the floor of a cofferdam dry after 2 m of bed material is excavated; the river around it runs 4.8 m deep. The piles are driven into clean medium sand weighing 20.1 kN/m³ when saturated, φ′ = 35°, which rests on clay 14 m down from the bed.
The piles now reach 4.9 m below the excavation floor. On the river side a fragment's penetration and layer thickness are measured from the river bed; on the excavation side, from the floor.

Neglect anisotropy unless stated. During the work the water inside the cofferdam is pumped down to the excavation floor. Exit gradients come from Harr's method of fragments with two type II fragments; i_c = (γ_sat − γ_w)/γ_w; FS = i_c / i_E; γ_w = 9.81 kN/m³. Report the present exit gradient i_exit, then the pile embedment d_required (m below the floor) meeting the heave criterion exactly.

For each type II fragment, m = sin(πs/2T) and Φ = K(m)/K(√(1 − m²)), where K is the complete elliptic integral of the first kind with modulus m; a fragment's head loss is Φ_i·h/ΣΦ, and the exit gradient of the inside fragment is i_E = h_exit·π/(2·K(m)·T·m).

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `i_exit` | 0.399183 | - | ±2 % |
| `d_required` | 3.73702 | m | ±2 % |

---
### T4P-SP-06-7c0a5768d19d

- Template: `T4P-SP-06`; family: `v04_public.seepage.cofferdam_embedment`
- Source: dual_implementation

**Problem**

The cofferdam's sheet piles hold back 6.8 m of river water while the enclosed sand is removed to 2.5 m below bed level and the floor kept free of water.
The sheet piles penetrate 2.9 m beneath the pit floor; each fragment takes its depths from its own soil surface, bed outside and floor inside. Site data for the compact sand: thickness 23.5 m from bed to clay, γ_sat = 20.1 kN/m³, φ′ = 37°.
Safety against heave of at least 1.5 is specified. Pumping is continuous: the water inside the cofferdam is pumped down to the excavation floor. Find i_E by Harr's method of fragments with two type II fragments, the inside one being the exit; heave safety is FS = i_c / i_E with i_c = (γ_sat − γ_w)/γ_w; γ_w = 9.81 kN/m³.

Neglect anisotropy unless stated. Compute the present exit gradient i_exit, then the pile embedment d_required (m below the floor) meeting the heave criterion exactly.

For each type II fragment, m = sin(πs/2T) and Φ = K(m)/K(√(1 − m²)), where K is the complete elliptic integral of the first kind with modulus m; a fragment's head loss is Φ_i·h/ΣΦ, and the exit gradient of the inside fragment is i_E = h_exit·π/(2·K(m)·T·m).

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `i_exit` | 0.917781 | - | ±2 % |
| `d_required` | 3.86061 | m | ±2 % |

---
### T4P-SP-06-7d2427295115

- Template: `T4P-SP-06`; family: `v04_public.seepage.cofferdam_embedment`
- Source: dual_implementation

**Problem**

Outside the piles the river is 3.4 m over the bed; inside, the dewatered pit bottoms out 2.5 m into the sand. Below the river bed lies 17.5 m of dense sand over impermeable clay; the sand has γ_sat = 23.1 kN/m³ and φ′ = 41°. The sheet piles penetrate 2.9 m beneath the pit floor; each fragment takes its depths from its own soil surface, bed outside and floor inside. Heave of the cofferdam's excavation floor must be resisted with FS = 1.5.

Take it that the water inside the cofferdam is pumped down to the excavation floor. With γ_w = 9.81 kN/m³, i_c = (γ_sat − γ_w)/γ_w and FS = i_c / i_E, evaluate i_E by Harr's method of fragments with two type II fragments. Determine the exit gradient i_exit at the present embedment and the embedment d_required below the floor (m) that just gives the required factor of safety. Neglect anisotropy unless stated.

For each type II fragment, m = sin(πs/2T) and Φ = K(m)/K(√(1 − m²)), where K is the complete elliptic integral of the first kind with modulus m; a fragment's head loss is Φ_i·h/ΣΦ, and the exit gradient of the inside fragment is i_E = h_exit·π/(2·K(m)·T·m).

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `i_exit` | 0.576339 | - | ±2 % |
| `d_required` | 1.79258 | m | ±2 % |

---
### T4P-SP-06-ae51660b74ef

- Template: `T4P-SP-06`; family: `v04_public.seepage.cofferdam_embedment`
- Source: dual_implementation

**Problem**

Wanted: i_exit for the piles as driven, and d_required, the depth below the excavation floor in m at which the factor of safety equals the requirement. Pumping is continuous: the water inside the cofferdam is pumped down to the excavation floor. Compute the gradient where flow emerges inside by Harr's method of fragments with two type II fragments, then FS = i_c / i_E (i_c = (γ_sat − γ_w)/γ_w, γ_w = 9.81 kN/m³).

Current embedment: 2.7 m below the excavated level. The outer fragment is referred to the river bed, the inner one to the excavation floor. Pumps keep the floor of a cofferdam dry after 2 m of bed material is excavated; the river around it runs 4.3 m deep. Soil: clean medium sand, γ_sat 20.1 kN/m³, φ′ 34°, over a watertight stratum at 24 m depth. Target: FS 1.5 against boiling of the excavation floor. Neglect anisotropy unless stated.

For each type II fragment, m = sin(πs/2T) and Φ = K(m)/K(√(1 − m²)), where K is the complete elliptic integral of the first kind with modulus m; a fragment's head loss is Φ_i·h/ΣΦ, and the exit gradient of the inside fragment is i_E = h_exit·π/(2·K(m)·T·m).

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `i_exit` | 0.677825 | - | ±2 % |
| `d_required` | 2.61279 | m | ±2 % |

---
### T4P-SP-06-e5283f99b978

- Template: `T4P-SP-06`; family: `v04_public.seepage.cofferdam_embedment`
- Source: dual_implementation

**Problem**

Inside the cofferdam the floor is 2 m below the river bed and dewatered; outside, the river is 6.8 m deep over the bed. Below the river bed lies 22 m of clean medium sand over impermeable clay; the sand has γ_sat = 20.4 kN/m³ and φ′ = 36°. The sheeting extends 3.3 m below the bottom of the excavation; outer depths are taken from the bed, inner ones from the excavation bottom. The owner requires FS = 1.5 for the bottom of the cofferdam pit.

Throughout, the water inside the cofferdam is pumped down to the excavation floor. Compute the gradient where flow emerges inside by Harr's method of fragments with two type II fragments, then FS = i_c / i_E (i_c = (γ_sat − γ_w)/γ_w, γ_w = 9.81 kN/m³). Determine how steep the exit gradient is now (i_exit), and how deep below the floor the tips must go (d_required, m). Neglect anisotropy unless stated.

For each type II fragment, m = sin(πs/2T) and Φ = K(m)/K(√(1 − m²)), where K is the complete elliptic integral of the first kind with modulus m; a fragment's head loss is Φ_i·h/ΣΦ, and the exit gradient of the inside fragment is i_E = h_exit·π/(2·K(m)·T·m).

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `i_exit` | 0.779998 | - | ±2 % |
| `d_required` | 3.5884 | m | ±2 % |

---
### T4P-SP-06-f85a930410f6

- Template: `T4P-SP-06`; family: `v04_public.seepage.cofferdam_embedment`
- Source: dual_implementation

**Problem**

Target: FS 2 against boiling of the excavation floor. Work proceeds in the dry inside a cofferdam: the river outside is 7.1 m deep, the excavation floor 1 m beneath the bed. Soil: compact sand, γ_sat 22.8 kN/m³, φ′ 41°, over a watertight stratum at 16 m depth.
Tips of the piles: 3.4 m under the excavated surface. Penetrations and thicknesses count from the bed on the river side and from the floor on the dry side.

Neglect anisotropy unless stated. During the work the water inside the cofferdam is pumped down to the excavation floor. With γ_w = 9.81 kN/m³, i_c = (γ_sat − γ_w)/γ_w and FS = i_c / i_E, evaluate i_E by Harr's method of fragments with two type II fragments. Report the exit gradient i_exit at the present embedment and the embedment d_required below the floor (m) that just gives the required factor of safety.

For each type II fragment, m = sin(πs/2T) and Φ = K(m)/K(√(1 − m²)), where K is the complete elliptic integral of the first kind with modulus m; a fragment's head loss is Φ_i·h/ΣΦ, and the exit gradient of the inside fragment is i_E = h_exit·π/(2·K(m)·T·m).

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `i_exit` | 0.717854 | - | ±2 % |
| `d_required` | 3.68871 | m | ±2 % |

---
### T4P-SP-07-01617c28156a

- Template: `T4P-SP-07`; family: `v04_public.seepage.dam_drain_uplift`
- Source: dual_implementation

**Problem**

Tailwater lies at the downstream ground level, 1.2 m above the underside of the dam. Headwater 31.5 m over tailwater acts on a concrete dam of base width 28.5 m and weight 14610 kN/m.
The flow net has 14 drops and 4 channels; the heel lies 2 drops and the toe 12 drops from the upstream face. A drain line runs 8 m downstream of the heel. Inspection finds the drain clogged; it no longer works. Pervious medium dense sand underlies the base; its porosity is 0.35 and k is 1.1 × 10⁻⁴ m/s.
With the datum at the tailwater surface and γ_w = 9.81 kN/m³: a working drain holds the pressure at the drain line to u_t + (u_heel − u_t)/3, u_t being the tailwater pressure at base level (a blocked drain is ignored); the pressure varies linearly between heel, drain line and toe; FS_uplift = W / U.

Neglect anisotropy unless stated. Compute the pressure under the heel u_heel (kPa), the resultant uplift_force per metre (kN/m), and how safe the dam is against uplift, FS_uplift.

Equipotentials are numbered from 0 at the upstream face, so an equipotential's number is the number of drops between it and that face.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `u_heel` | 276.642 | kPa | ±2 % |
| `uplift_force` | 4738.97 | kN/m | ±2 % |
| `FS_uplift` | 3.08295 | - | ±2 % |

---
### T4P-SP-07-26cb47e6fd11

- Template: `T4P-SP-07`; family: `v04_public.seepage.dam_drain_uplift`
- Source: dual_implementation

**Problem**

The underside of the dam is embedded 3.6 m beneath the downstream ground, which is flush with the tailwater. Headwater 28 m over tailwater acts on a concrete dam of base width 24.5 m and weight 11110 kN/m.
The flow net has 12 drops and 4 channels; the heel lies 1 drops and the toe 11 drops from the upstream face. A drain line runs 7 m downstream of the heel. Inspection finds the drain clear and working. It is founded on pervious clean gravel (porosity 0.33, k = 0.29 m/s).
With the datum at the tailwater surface and γ_w = 9.81 kN/m³: a working drain holds the pressure at the drain line to u_t + (u_heel − u_t)/3, u_t being the tailwater pressure at base level (a blocked drain is ignored); the pressure varies linearly between heel, drain line and toe; FS_uplift = W / U.

Neglect anisotropy unless stated. Compute u_heel, uplift_force and FS_uplift (kPa, kN/m, dimensionless) with the drain in its reported state.

Equipotentials are numbered from 0 at the upstream face, so an equipotential's number is the number of drops between it and that face.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `u_heel` | 287.106 | kPa | ±2 % |
| `uplift_force` | 2974.94 | kN/m | ±2 % |
| `FS_uplift` | 3.73453 | - | ±2 % |

---
### T4P-SP-07-70f52f566732

- Template: `T4P-SP-07`; family: `v04_public.seepage.dam_drain_uplift`
- Source: dual_implementation

**Problem**

Headwater 33.5 m over tailwater acts on a concrete dam of base width 30 m and weight 15440 kN/m. Pervious medium sand underlies the base; its porosity is 0.36 and k is 7.9 × 10⁻⁵ m/s.
The base is 2.8 m below the downstream ground, whose surface the tailwater just reaches. A drain sits under the base 6 m from the heel. The net shows 5 channels and 12 drops, with the heel on equipotential 1 and the toe on equipotential 10. The drain is functioning as designed.

Neglect anisotropy unless stated. Use the datum at the tailwater surface and γ_w = 9.81 kN/m³; a working drain holds the pressure at the drain line to u_t + (u_heel − u_t)/3, u_t being the tailwater pressure at base level, a blocked drain has no effect, and the pressure varies linearly between heel, drain line and toe. Take FS_uplift = W / U. Report the uplift pressure u_heel at the heel (kPa), the uplift force uplift_force on the base (kN/m) and FS_uplift.

Equipotentials are numbered from 0 at the upstream face, so an equipotential's number is the number of drops between it and that face.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `u_heel` | 328.717 | kPa | ±2 % |
| `uplift_force` | 3891.3 | kN/m | ±2 % |
| `FS_uplift` | 3.96783 | - | ±2 % |

---
### T4P-SP-07-8de17d76fab5

- Template: `T4P-SP-07`; family: `v04_public.seepage.dam_drain_uplift`
- Source: dual_implementation

**Problem**

The base is 2.1 m below the downstream ground, whose surface the tailwater just reaches. The dam is concrete, 30.5 m across at the base, 16380 kN/m in weight, retaining a head of 33.5 m.
From the net (N_d = 12, N_f = 6) the heel is reached after 2 drops and the toe after 11. Drains are installed 5.5 m from the heel. The drain is blocked and passes no water. Beneath lies clean gravel, porosity 0.36, conductivity 0.19 m/s.
With the datum at the tailwater surface and γ_w = 9.81 kN/m³: a working drain holds the pressure at the drain line to u_t + (u_heel − u_t)/3, u_t being the tailwater pressure at base level (a blocked drain is ignored); the pressure varies linearly between heel, drain line and toe; FS_uplift = W / U.

Neglect anisotropy unless stated. Compute the uplift pressure u_heel at the heel (kPa), the uplift force uplift_force on the base (kN/m) and FS_uplift.

Equipotentials are numbered from 0 at the upstream face, so an equipotential's number is the number of drops between it and that face.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `u_heel` | 294.464 | kPa | ±2 % |
| `uplift_force` | 5222.37 | kN/m | ±2 % |
| `FS_uplift` | 3.1365 | - | ±2 % |

---
### T4P-SP-07-b27cd31d034c

- Template: `T4P-SP-07`; family: `v04_public.seepage.dam_drain_uplift`
- Source: dual_implementation

**Problem**

Tailwater lies at the downstream ground level, 2.8 m above the underside of the dam. The dam is concrete, 36.5 m across at the base, 21500 kN/m in weight, retaining a head of 39 m.
The drains, 7 m from the heel, cross a net whose 14 drops and 6 channels put the heel at drop 2 and the toe at drop 12. Inspection finds the drain clogged; it no longer works. It is founded on pervious medium dense sand (porosity 0.38, k = 1 × 10⁻⁵ m/s).
FS_uplift = W / U, with the datum at the tailwater surface and γ_w = 9.81 kN/m³. Where it works, a working drain holds the pressure at the drain line to u_t + (u_heel − u_t)/3, u_t being the tailwater pressure at base level; if blocked, ignore it. Between the points the pressure varies linearly between heel, drain line and toe.

Neglect anisotropy unless stated. Compute the pressure under the heel u_heel (kPa), the resultant uplift_force per metre (kN/m), and how safe the dam is against uplift, FS_uplift.

Equipotentials are numbered from 0 at the upstream face, so an equipotential's number is the number of drops between it and that face.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `u_heel` | 355.402 | kPa | ±2 % |
| `uplift_force` | 7984.85 | kN/m | ±2 % |
| `FS_uplift` | 2.6926 | - | ±2 % |

---
### T4P-SP-07-c5ca9f9e73dd

- Template: `T4P-SP-07`; family: `v04_public.seepage.dam_drain_uplift`
- Source: dual_implementation

**Problem**

Headwater 35.5 m over tailwater acts on a concrete dam of base width 31 m and weight 17580 kN/m. The foundation, clean medium sand, has porosity 0.34 and k = 0.01 m/s.
The base is 2.8 m below the downstream ground, whose surface the tailwater just reaches. Equipotentials: 14 drops in 5 channels, the heel on drop 1 and the toe on drop 12. The drain line lies 7 m inside the heel. Silt has sealed the drain, so it is not working.

Neglect anisotropy unless stated. Take: a working drain holds the pressure at the drain line to u_t + (u_heel − u_t)/3, u_t being the tailwater pressure at base level; a blocked drain counts for nothing; pressure varies linearly between heel, drain line and toe; FS_uplift = W / U; datum at the tailwater surface; γ_w = 9.81 kN/m³. Report the heel pressure u_heel (kPa), total uplift uplift_force (kN/m) and safety FS_uplift against uplift.

Equipotentials are numbered from 0 at the upstream face, so an equipotential's number is the number of drops between it and that face.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `u_heel` | 350.848 | kPa | ±2 % |
| `uplift_force` | 6635.03 | kN/m | ±2 % |
| `FS_uplift` | 2.64957 | - | ±2 % |

---
### T4P-SP-07-f30da47c1c3d

- Template: `T4P-SP-07`; family: `v04_public.seepage.dam_drain_uplift`
- Source: dual_implementation

**Problem**

A concrete dam 26.5 m wide at the foundation, weighing 13830 kN per metre, dams water 31 m deeper than the tailwater. Pervious clean gravel underlies the base; its porosity is 0.38 and k is 0.29 m/s.
The underside of the dam is embedded 1.3 m beneath the downstream ground, which is flush with the tailwater. Net: 14 head drops over 6 channels; heel at drop 2, toe at drop 13. The base drain is 8 m from the heel. The drain runs freely.

Neglect anisotropy unless stated. Assume that a working drain holds the pressure at the drain line to u_t + (u_heel − u_t)/3, u_t being the tailwater pressure at base level, that a blocked drain changes nothing, and that the pressure varies linearly between heel, drain line and toe; FS_uplift = W / U; γ_w = 9.81 kN/m³; datum at the tailwater surface. Report the heel uplift u_heel in kPa, then uplift_force in kN/m and FS_uplift.

Equipotentials are numbered from 0 at the upstream face, so an equipotential's number is the number of drops between it and that face.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `u_heel` | 273.419 | kPa | ±2 % |
| `uplift_force` | 2732.82 | kN/m | ±2 % |
| `FS_uplift` | 5.06071 | - | ±2 % |

---
### T4P-SP-07-f66f3af6c9bc

- Template: `T4P-SP-07`; family: `v04_public.seepage.dam_drain_uplift`
- Source: dual_implementation

**Problem**

The dam is concrete, 30.5 m across at the base, 17080 kN/m in weight, retaining a head of 35 m. The drains, 5 m from the heel, cross a net whose 14 drops and 5 channels put the heel at drop 1 and the toe at drop 12. Flow from the drain shows it is working.
Beneath lies sandy gravel, porosity 0.41, conductivity 0.01 m/s. Downstream the water surface meets the ground; the base is set 2.8 m deeper.

Evaluate the heel pressure u_heel (kPa), total uplift uplift_force (kN/m) and safety FS_uplift against uplift, given that: Assume that a working drain holds the pressure at the drain line to u_t + (u_heel − u_t)/3, u_t being the tailwater pressure at base level, that a blocked drain changes nothing, and that the pressure varies linearly between heel, drain line and toe; FS_uplift = W / U; γ_w = 9.81 kN/m³; datum at the tailwater surface. Neglect anisotropy unless stated.

Equipotentials are numbered from 0 at the upstream face, so an equipotential's number is the number of drops between it and that face.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `u_heel` | 346.293 | kPa | ±2 % |
| `uplift_force` | 3880.92 | kN/m | ±2 % |
| `FS_uplift` | 4.40102 | - | ±2 % |

---
### T4P-SP-07-ffc981cde061

- Template: `T4P-SP-07`; family: `v04_public.seepage.dam_drain_uplift`
- Source: dual_implementation

**Problem**

Headwater 36 m over tailwater acts on a concrete dam of base width 30.5 m and weight 17050 kN/m. Beneath lies medium sand, porosity 0.34, conductivity 2.3 × 10⁻⁵ m/s.
Downstream the water surface meets the ground; the base is set 1 m deeper. Net: 16 head drops over 5 channels; heel at drop 2, toe at drop 14. The base drain is 6.5 m from the heel. The drain has failed: it is blocked.

Neglect anisotropy unless stated. Use the datum at the tailwater surface and γ_w = 9.81 kN/m³; a working drain holds the pressure at the drain line to u_t + (u_heel − u_t)/3, u_t being the tailwater pressure at base level, a blocked drain has no effect, and the pressure varies linearly between heel, drain line and toe. Take FS_uplift = W / U. Report u_heel in kPa, the resultant uplift_force per metre (kN/m), and the factor of safety FS_uplift.

Equipotentials are numbered from 0 at the upstream face, so an equipotential's number is the number of drops between it and that face.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `u_heel` | 318.825 | kPa | ±2 % |
| `uplift_force` | 5684.89 | kN/m | ±2 % |
| `FS_uplift` | 2.99918 | - | ±2 % |

---
### T4P-SP-08-1f1a1f949502

- Template: `T4P-SP-08`; family: `v04_public.seepage.lab_test_field_flow`
- Source: dual_implementation

**Problem**

Permeability of the sand with silt is measured on a specimen 7.4 cm across and 18.5 cm in length.
The standpipe (0.5 cm diameter) reads 121 cm at the start and 46.4 cm after 3.52 × 10³ s, heads measured above the outflow level.
The tested sand with silt comes from a layer 3.7 m thick, confined above and below; between two water bodies 32 m apart the head differs by 7.4 m. For q, take horizontal Darcy flow through the full layer thickness, i = head loss / flow length.

Neglect anisotropy unless stated. Compute the specimen's permeability k_test in m/s and the field flow q in m³/day per metre width of the layer.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `k_test` | 2.29982e-07 | m/s | ±2 % |
| `q` | 0.0170016 | m3/day/m | ±2 % |

---
### T4P-SP-08-38f7fc461bf1

- Template: `T4P-SP-08`; family: `v04_public.seepage.lab_test_field_flow`
- Source: dual_implementation

**Problem**

Field conditions for the sampled medium dense sand: confined layer, thickness 2.6 m, flow length 437 m, head loss 6.3 m. From the borehole, 12 cm of medium dense sand with a diameter of 6.1 cm is trimmed for a permeability test.
Under a head held steady at 50 cm the outflow collected over 5.39 × 10³ s totals 1250 mL.

Neglect anisotropy unless stated. The field seepage is horizontal Darcy flow through the full layer thickness, i = head loss / flow length. Report k_test in m/s and the daily flow per metre width q (m³/day/m).

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `k_test` | 1.90451e-05 | m/s | ±2 % |
| `q` | 0.0616778 | m3/day/m | ±2 % |

---
### T4P-SP-08-5052045fea0c

- Template: `T4P-SP-08`; family: `v04_public.seepage.lab_test_field_flow`
- Source: dual_implementation

**Problem**

Wanted: the specimen's permeability k_test in m/s and the field flow q in m³/day per metre width of the layer. The field seepage is horizontal Darcy flow through the full layer thickness, i = head loss / flow length.

The standpipe (0.5 cm diameter) reads 133 cm at the start and 67 cm after 53.5 s, heads measured above the outflow level. From the borehole, 12 cm of silty sand with a diameter of 6.2 cm is trimmed for a permeability test. Field conditions for the sampled silty sand: confined layer, thickness 6 m, flow length 26 m, head loss 9.1 m. Neglect anisotropy unless stated.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `k_test` | 1.00021e-05 | m/s | ±2 % |
| `q` | 1.81478 | m3/day/m | ±2 % |

---
### T4P-SP-08-682375bd767f

- Template: `T4P-SP-08`; family: `v04_public.seepage.lab_test_field_flow`
- Source: dual_implementation

**Problem**

An undisturbed specimen of silty fine sand, 9.2 cm in diameter and 10 cm long, is tested for permeability. During 177 s the head in the 1.3 cm diameter standpipe falls from 148 cm to 61 cm.
On site the silty fine sand stratum is 3.5 m thick, sandwiched between impervious clays, and carries flow over 37 m driven by 5.6 m of head.

Evaluate the specimen's permeability k_test in m/s and the field flow q in m³/day per metre width of the layer, given that: Assume horizontal Darcy flow through the full layer thickness, i = head loss / flow length. Neglect anisotropy unless stated.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `k_test` | 9.99856e-06 | m/s | ±2 % |
| `q` | 0.45762 | m3/day/m | ±2 % |

---
### T4P-SP-08-939a176e70b1

- Template: `T4P-SP-08`; family: `v04_public.seepage.lab_test_field_flow`
- Source: dual_implementation

**Problem**

Wanted: k_test in m/s and the daily flow per metre width q (m³/day/m). Assume horizontal Darcy flow through the full layer thickness, i = head loss / flow length.

The supply reservoir maintains 66 cm of head; 989 mL is caught in the measuring cylinder in 30 s. Permeability of the medium dense sand is measured on a specimen 8.3 cm across and 19.5 cm in length. The tested medium dense sand comes from a layer 1.1 m thick, confined above and below; between two water bodies 447 m apart the head differs by 5.6 m. Neglect anisotropy unless stated.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `k_test` | 0.0018002 | m/s | ±2 % |
| `q` | 2.14342 | m3/day/m | ±2 % |

---
### T4P-SP-08-a472cfa6d77b

- Template: `T4P-SP-08`; family: `v04_public.seepage.lab_test_field_flow`
- Source: dual_implementation

**Problem**

Wanted: the coefficient of permeability k_test in m/s, then the flow q through the field layer (m³/day/m). Use Darcy's law in the form of horizontal Darcy flow through the full layer thickness, i = head loss / flow length.

Under a head held steady at 62 cm the outflow collected over 899 s totals 1350 mL. Permeability of the medium dense sand is measured on a specimen 9.6 cm across and 18.5 cm in length. The tested medium dense sand comes from a layer 2 m thick, confined above and below; between two water bodies 395 m apart the head differs by 7.8 m. Neglect anisotropy unless stated.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `k_test` | 6.19044e-05 | m/s | ±2 % |
| `q` | 0.211234 | m3/day/m | ±2 % |

---
### T4P-SP-08-bec565a0f030

- Template: `T4P-SP-08`; family: `v04_public.seepage.lab_test_field_flow`
- Source: dual_implementation

**Problem**

On site the sand with silt stratum is 4.1 m thick, sandwiched between impervious clays, and carries flow over 35 m driven by 6.4 m of head. Permeability of the sand with silt is measured on a specimen 9 cm across and 14.5 cm in length.
A standpipe of 0.6 cm internal diameter is filled to 83 cm above the outlet, and after 115 s its head has dropped to 53.1 cm.

Neglect anisotropy unless stated. For q, take horizontal Darcy flow through the full layer thickness, i = head loss / flow length. Report k_test in m/s and the daily flow per metre width q (m³/day/m).

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `k_test` | 2.50304e-06 | m/s | ±2 % |
| `q` | 0.162135 | m3/day/m | ±2 % |

---
### T4P-SP-08-da2683b439b6

- Template: `T4P-SP-08`; family: `v04_public.seepage.lab_test_field_flow`
- Source: dual_implementation

**Problem**

An undisturbed specimen of medium dense sand, 8.8 cm in diameter and 19 cm long, is tested for permeability.
Under a head held steady at 37 cm the outflow collected over 2.6 × 10³ s totals 1080 mL.
In the field the medium dense sand forms a confined layer 1.1 m thick through which water flows horizontally 286 m under a head difference of 8.4 m. Assume horizontal Darcy flow through the full layer thickness, i = head loss / flow length.

Neglect anisotropy unless stated. Compute k_test (m/s) from the test, and q, the seepage through the layer in m³/day per metre.

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `k_test` | 3.50709e-05 | m/s | ±2 % |
| `q` | 0.0978964 | m3/day/m | ±2 % |

---
### T4P-SP-08-e1ecfec1ee00

- Template: `T4P-SP-08`; family: `v04_public.seepage.lab_test_field_flow`
- Source: dual_implementation

**Problem**

Field conditions for the sampled clean medium sand: confined layer, thickness 1.3 m, flow length 269 m, head loss 6.8 m. Permeability of the clean medium sand is measured on a specimen 7.4 cm across and 15.5 cm in length.
With the head fixed at 57 cm, the specimen discharges 712 mL during a run of 30 s.

Neglect anisotropy unless stated. For q, take horizontal Darcy flow through the full layer thickness, i = head loss / flow length. Report k_test in m/s and the daily flow per metre width q (m³/day/m).

**Answer**

| Quantity | Value | Unit | Tolerance |
|---|---|---|---|
| `k_test` | 0.00150059 | m/s | ±2 % |
| `q` | 4.26065 | m3/day/m | ±2 % |

---
