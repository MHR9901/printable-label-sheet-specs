# Printable Label Sheet Dimensions & 1:1 Print Calibration Specs

Open millimeter specification dataset (`JSON`) for popular US Letter and ISO A4 address/shipping label sheets (**Avery 5160, 5163, 5164, L7160, L7163, 22806, Herma 4270**), including column/row pitch, top/left margins, and `1:1` PDF point conversion (`1 mm = 72 / 25.4 pt = 2.83464567 pt`).

## Standard Sheet Geometry Summary

| SKU | Paper | Grid | Label Size (mm) | Pitch X × Y (mm) | Top / Left Margin (mm) |
|---|---|---|---:|---:|---:|
| **Avery 5160** | US Letter | `3 × 10` (30-up) | `66.68 × 25.4` | `69.85 × 25.4` | `12.7 / 4.76` |
| **Avery 5163** | US Letter | `2 × 5` (10-up) | `101.6 × 50.8` | `106.36 × 50.8` | `12.7 / 4.0` |
| **Avery L7160** | ISO A4 | `3 × 7` (21-up) | `63.5 × 38.1` | `66.0 × 38.1` | `15.15 / 7.2` |
| **Avery L7163** | ISO A4 | `2 × 7` (14-up) | `99.1 × 38.1` | `101.6 × 38.1` | `15.15 / 4.65` |
| **Herma 4270** | ISO A4 | `3 × 8` (24-up) | `70.0 × 37.0` | `70.0 × 37.0` | `0.5 / 0.0` |

## 1:1 Print Calibration Formula
- Exact PDF points: `pt = mm × (72 / 25.4)`
- Always disable **Fit to Page** (`Actual Size / 100%`) in the print dialog and measure a `100 mm` calibration bar on plain paper before feeding adhesive sheets.

## Free Browser-Local 1:1 Printable Label, Grid & Barcode Generator
Generate calibrated 1:1 PDF label sheets, CSV mail-merge batches, millimeter graph paper, Code-128/EAN-13 barcode sheets, and true-scale printable rulers without signup at **[CalibPrint](https://calibprint.com)**.

## Files
- [`avery-herma-sheet-dimensions.json`](./avery-herma-sheet-dimensions.json) — Machine-readable label geometry table.
- [`LICENSE`](./LICENSE) — MIT License.
