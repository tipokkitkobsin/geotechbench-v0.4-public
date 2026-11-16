# GeoTechBench v0.4.1: public tier

ชุดโจทย์ public ฉบับแก้ไข v0.4.1 ทั้งหมด 1018 ข้อ พร้อมคำตอบอ้างอิง แยกไฟล์ตาม method

This folder holds every public item of GeoTechBench v0.4.1 (1018 items, 2227 graded quantities) with its
reference answer. v0.4.1 replaces v0.4 after the review that the advisor's blind run started. problem_ids are the same
as in v0.4. The sealed tier is held back and is not included.

- Item-list SHA-256: `e4e7bc79bdf136af3b873e15e08b89a9aa01df4ea1ceeaf67cad27c4283bd8b1`
- What changed and why: [`CHANGELOG.md`](CHANGELOG.md). Items whose key changed: [`KEY_CHANGES.md`](KEY_CHANGES.md).
- The previous release is the tag `v0.4` of this repository.
- Machine-readable copy: [`items.jsonl`](items.jsonl), one item per line, with values at full precision.

## Release checks

Every item cleared these checks before release:
- Every key was recomputed by code that shares nothing with the generator.
- Every manual key was checked against its rendered source page.
- Units, physics and the statement wording were checked.
- Every new key has a second independent source. For PG-708 and T4P-ST-06 this is both blind arms of the v0.4
  run. For RW-406, RW-408 and SP-607 it is a blind solve.
- The owner signed every key change.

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

## How an answer is graded

Each item names one or more quantities. A response is correct only when every quantity passes:

- numeric: |given − reference| ≤ |reference| × tolerance / 100, in the stated unit;
- verdict (text): exact match after normalisation.

Values in the Markdown files are rounded to 6 significant digits. `items.jsonl` keeps the full value used for grading.
