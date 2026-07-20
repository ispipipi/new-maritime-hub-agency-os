# New Maritime Mockup Review Notes

## Scope Included

This review branch includes the approved functional changes implemented directly in the HTML mockup:

- Operations:
  - `Terminal` column added to the operations board
  - pre-funding urgency now based on `ETA`
- History:
  - month filter
  - `All` includes operating vessels
- Database:
  - `Terminal` added to shared case tables
  - `FDA Readiness` KPI added to local agents
- PDA / FDA:
  - billing currency support
  - bank filtering by currency
  - editable line currency for multi-currency cases
  - PDA gross margin by entity and total
  - FDA variance vs PDA
  - voucher support and missing voucher alerts
  - PDF / Excel export actions
- Port Information:
  - `Port Restrictions` multi-port selection
  - `Port Restrictions` export to PDF / Word
  - `Port Clearance` export to PDF / Word
- Market Intelligence:
  - `Terminal` reflected in report output
  - PDF / Excel export actions
  - missing-port alert before weekly send
  - workbook-style tracker with received timestamp and source
- BL Generator:
  - dual-source flow (`Base Instructions Email` + `Final Figures Email`)
  - editable split rules
  - automatic BL draft generation
  - PDF / Word export actions

## Suggested Review Path

1. Open `Operations` and confirm `Terminal` and ETA-based funding urgency.
2. Open `History` and test `All` plus the month filter.
3. Check a multi-currency case like `NM-2026-0010 / CAPE ALGIERS` in `PDA` and `FDA`.
4. Review `Database > Port Information` exports for `Restrictions` and `Clearance`.
5. Review `Market Intelligence` export buttons, missing-port alert, and workbook tracker.
6. Review `Documents > BL Generator` on:
   - `NM-2026-0007` for split BL flow
   - `NM-2026-0010` for single BL flow

## Known Mockup Constraints

- Exports are frontend-only and use browser print / compatibility formats.
- There is no backend persistence or real OCR.
- `PDF` depends on the browser print flow.
- `Excel` and `Word` exports are compatibility-format outputs, not native office files.
