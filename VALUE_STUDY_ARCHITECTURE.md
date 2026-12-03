# AnkSetu — Value Study, Live WPI & Auto-Patch Code Documentation

This document records the architecture, data structures, and maintenance workflow for the **MoSPI Business Value Study**, **Live WPI Block**, and **Auto-Apply Patch Pipeline** added to `rana2hin/mospi`.

---

## 1. Added Capabilities & File Map

| File | Responsibility |
| :--- | :--- |
| `api/data.js` | Added `wpiBlock()` fetching live monthly Wholesale Price Index (`All Commodities`, `Primary Articles`, `Fuel & Power`, `Manufactured Products`) from `api.mospi.gov.in/api/wpi/getWpiData` with independent `Promise.allSettled` isolation. |
| `index.html` | Added `DATA.wpi` snapshot, `BUILDERS.wpi` validator, `Home` WPI tile, `ansWpi()` / `ansValueStudy()` bilingual Q&A, `Check` WPI verification, `VALUE_STUDY` 4-sector / 20-company 2014–2026 research payload, and `screenValue()` with inline SVG charts + interactive CFO Simulator + CSV audit export. |
| `fetch.html` | Added live API health rows for `WPI` headline and 3 major groups. |
| `.github/workflows/auto-apply-patches.yml` | GitHub Actions workflow that automatically applies any `.patch` file uploaded to `patches_by_rana2hin/`, archives it into `patches_by_rana2hin/applied/`, and commits with `[skip ci]`. |
| `patches_by_rana2hin/` | Drop-in folder for unified `.patch` files (`README.md` + `applied/.gitkeep`). |

---

## 2. `VALUE_STUDY` Embedded Schema (`index.html`)

All numbers in `VALUE_STUDY` are compiled deterministically from the 4 finalized 2014–2026 Master Packages (`FMCG`, `Consumer Durables`, `Automobile`, `Banking`):

- `VALUE_STUDY.meta`: Study-wide metadata (`20` firms, `12` sector-goal models, `11/12` statistically significant on Clark–West `p < 0.05`, Layer 1 error cut `₹12,923.48 Cr/yr` + `₹8,546.53 Cr` GNPA volume, Layer 2 deterministic potential value `₹340.29 Cr/yr` / `₹1,020.89 Cr` 3-year holdout, Monte Carlo 90% band `₹288.21–₹432.24 Cr/yr`, zero MoSPI project-grant cost in CBA).
- `VALUE_STUDY.sectors[]`: Array of 4 sector objects (`fmcg`, `cd`, `auto`, `bank`), each containing `goals[]` (5-stage progression, 3-tier VIFs, Clark–West `t`/`p`, per-company RMSE/MAE/MAPE, live `Q1 FY2026-27` actual vs `M1`/`M2`, and 12-quarter rolling holdout trajectories) and `val[]` (Layer 1 & Layer 2 valuation + Monte Carlo bounds).

---

## 3. UI & Visualization Functions (`index.html`)

| Function | Purpose |
| :--- | :--- |
| `screenValue()` | Renders the bilingual `Value Study` (`मूल्य अध्ययन`) screen with KPI cards, 4-sector scorecard, sector/goal/company selectors, charts, diagnostics, and interactive CFO simulator. |
| `vsSvgStages(goal)` | Zero-dependency inline SVG horizontal bar chart comparing all 5 econometric stages (`M1` → `FWL Partial Ridge`). |
| `vsSvgHoldout(ent, unit)` | Zero-dependency inline SVG multi-line chart plotting 12-quarter rolling holdout `Actual` vs. `M1 Baseline` vs. `M2 FWL Partial Ridge`. |
| `vsSvgMonteCarlo(sec, simYr)` | Inline SVG range plot showing the 5,000-draw Monte Carlo `P5–P50–P95` probability band alongside the live simulated CFO value. |
| `vsSimCalc(sec, kArr)` | Recomputes Layer 2 potential financial value in real time from fixed Layer 1 error cuts and user-adjusted `k₁/k₂/k₃` sliders. |
| `buildWpi(b)` | Strict client-side validator for the live `wpi` block from `/data.json`. |
| `ansWpi()` / `ansValueStudy(q)` | Bilingual Q&A handlers wired into `detect()` and `answerForD()` for the `Ask` screen. |
