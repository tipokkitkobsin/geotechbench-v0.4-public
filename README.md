# GeoTechBench v0.4: public tier

ชุดโจทย์ public ทั้งหมด 1,018 ข้อ พร้อมคำตอบอ้างอิง แยกไฟล์ตาม method

This folder holds every public item of GeoTechBench v0.4 (1018 items, 2227 graded quantities) with its reference answer. These are the items of the P2 headline run. The sealed tier (368 items) is held back to keep the contamination guarantee and is not included.

- Item-list SHA-256 (pinned in the runner): `364d5b75a6ab87756425f5cae47d8ef0dcd25807bf992e0bf91bcb1e93169c43`
- Items by dataset version: 0.2.0: 22, 0.3.4: 198, 0.4.0: 798
- Machine-readable copy: [`items.jsonl`](items.jsonl), one item per line, values at full precision

## Files by method

| File | Method | Items |
|---|---|---|
| [Piles: axial capacity](pile_axial.md) | `pile_axial` | 179 |
| [Pile groups](pile_group.md) | `pile_group` | 99 |
| [Retaining walls and earth pressure](retaining_wall.md) | `retaining_wall` | 233 |
| [Seepage](seepage.md) | `seepage` | 122 |
| [Shallow foundations: bearing capacity](shallow_bearing.md) | `shallow_bearing` | 134 |
| [Shallow foundations: settlement and consolidation](shallow_settlement.md) | `shallow_settlement` | 114 |
| [Slope stability](slope_stability.md) | `slope_stability` | 137 |

## Items by source tier

| Tier | Items |
|---|---|
| `gt_cited` | 22 |
| `manual_v04` | 294 |
| `template_v04` | 504 |
| `v0.3 (tier not recorded)` | 198 |

## How an answer is graded

Each item names one or more quantities. A response is correct only when every quantity passes:

- numeric: |given − reference| ≤ |reference| × tolerance / 100, in the stated unit;
- verdict (text): exact match after normalisation.

Values in the Markdown files are rounded to 6 significant digits; `items.jsonl` keeps the full value used for grading.
