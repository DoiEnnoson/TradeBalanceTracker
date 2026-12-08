# Data Quality Notes

## china_trade_freight.csv

**Source:** GACC Sheet 6 — "Freight Supervision Business Statistical Express Report" (监管货运量, 海关监管货运量统计快报).
Original unit 万吨, converted ÷ 100 = Mio. t. Not Ministry of Transport data.

**Important:** This series covers customs-supervised freight including transit cargo and transshipment goods. It is NOT identical to export weight. The inclusion of transit/transshipment explains why month-on-month tonnage swings cannot be reconciled with individual commodity categories from Tabelle 5/6. Value-per-unit (VpU) MoM comparisons derived from this series are not reliable.

**YoY discrepancy (November 2026):** Sheet 6 directly reports +6.7% YoY for total freight. The November 2026 RECH initially derived +8.5% YoY; corrected to +6.7% (261208_RECH_China-Trade-Balance-Nov2026.md).

**Verification:** Jul–Nov values confirmed against RECH files:
- Jul 2026 RECH (260808): export 186.23 Mio. t = CSV 186.2 ✓

**Data quality issue — 2026-01 and 2026-02:**
Both months show identical values (export 145.723, import 299.681, total 445.404).
This is a copy error: February data was not available at time of initial CSV entry and January values were duplicated.

The combined Jan+Feb total (export ~291.4 Mio. t) is approximately consistent with the GACC cumulative Jan–Jul figure from the July RECH (1,251.61 Mio. t cumulative, sum of CSV Jan–Jul = 1,251.69 Mio. t, Δ 0.08 rounding).

Consequence: VpU calculations for January and February 2026 are unreliable. All other months are verified.

Correction requires: GACC Sheet 6 data from the January 2026 or February 2026 monthly data package.

## china_trade_commodities.csv

**IC import October 2026 (ic_import_mln_usd):**
Original entry was 67102 (67,102 Mio. USD = 67.1 Mrd. USD) — transcription error.
Corrected to 67353 (67,353 Mio. USD = 67.35 Mrd. USD) in commit 70a11e1 on 2026-12-08.
Source: GACC Sheet 7 Tabelle 6 via NLM notebook 879bacf0 (authoritative value: 67,352.7 Mio. USD).
