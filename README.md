# US State Statutory Custody Holiday Dates & 2027 Overnight Math

Open reference dataset of **77 statutory custody holiday intervals for 2027** across six US jurisdictions, plus **2027 overnight counts** for common parenting-time rotations.

Computed directly from official published statutes and local court guidelines by [Custody Year](https://custodyyear.com). Every row includes the local start/end timestamp, 2027 parent assignment, statutory citation, and verification date.

> **Planning draft only:** This dataset is a reference draft computed from published state guidelines. Always check your signed court order and local school calendar before relying on any date.

## Jurisdictions Included (2027)

| State / Jurisdiction | Official Source | Interactive Calendar |
|---|---|---|
| **Texas** | Texas Family Code Ch. 153 (Standard Possession Order, ≤50 mi) | [custodyyear.com/texas](https://custodyyear.com/texas) |
| **Utah** | Utah Code § 81-9-302 (effective Jan 1, 2027) | [custodyyear.com/utah](https://custodyyear.com/utah) |
| **Indiana** | Indiana Parenting Time Guidelines (Age 5+) | [custodyyear.com/indiana](https://custodyyear.com/indiana) |
| **Oklahoma** | Oklahoma Standard Visitation Schedule | [custodyyear.com/oklahoma](https://custodyyear.com/oklahoma) |
| **South Dakota** | South Dakota Parenting Guidelines (effective Jul 1, 2026) | [custodyyear.com/south-dakota](https://custodyyear.com/south-dakota) |
| **Ohio (Franklin County)** | Franklin County Local Rule 27.1 (Option A) | [custodyyear.com/ohio](https://custodyyear.com/ohio) |

## 2027 Overnight Rotation Math (Jan 1 – Dec 31, 2027)

Starting `2027-01-01` (Friday), without holiday overrides (365 nights total):

| Rotation | Nominal Split | Parent A Nights | Parent B Nights | Calculator |
|---|---|---|---|---|
| **2-2-3** | 50/50 | 183 (50.14%) | 182 (49.86%) | [2-2-3 Schedule](https://custodyyear.com/2-2-3-custody-schedule) |
| **2-2-5-5** | 50/50 | 183 (50.14%) | 182 (49.86%) | [2-2-5-5 Schedule](https://custodyyear.com/2-2-5-5-custody-schedule) |
| **Alternating Weeks (7-7)** | 50/50 | 183 (50.14%) | 182 (49.86%) | [Alternating Weeks](https://custodyyear.com/alternating-weeks-custody-schedule) |
| **3-4-4-3** | 50/50 | 183 (50.14%) | 182 (49.86%) | [3-4-4-3 Schedule](https://custodyyear.com/3-4-4-3-custody-schedule) |
| **Every Other Weekend (Base)** | Standard | 53 (14.52%) | 312 (85.48%) | [Every Other Weekend](https://custodyyear.com/every-other-weekend-custody-schedule) |

Need exact overnight counts with holidays included? Use the free [2027 Overnight Calculator](https://custodyyear.com/overnight-calculator) or [Printable 2027 Custody Calendar](https://custodyyear.com/printable-custody-calendar-2027).

## Files

- `data/holidays-2027.csv` — Flat table of all 77 statutory holiday intervals for 2027.
- `data/holidays-2027.json` — Structured JSON with state metadata, statute URLs, and holiday intervals.
- `data/overnights-2027.csv` — Exact 2027 overnight counts for the 5 core rotations.

## License

Data files are released under [CC0 1.0 Universal (Public Domain)](./LICENSE). Attribution to [custodyyear.com](https://custodyyear.com) is appreciated when reusing the tables.
