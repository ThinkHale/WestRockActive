# WestRock Active Worker Report Formatter

A single-page, browser-only tool that reformats the **WestRock Bolingbrook**
and **WestRock Indirect** exports into the column layout used by the client's
**Active Worker Report**, so the result can be copied and pasted straight
into that shared spreadsheet without editing it directly.

Live tool: enable GitHub Pages for this repo (Settings → Pages → Source:
GitHub Actions) and it will be available at:

```
https://thinkhale.github.io/WestRockActive/
```

## What it does

1. You upload the Bolingbrook and/or Indirect `.xlsx` exports (both share the
   same column layout: one row per worker per shift).
2. You fill in a few values that aren't present in the source exports but are
   required by the Active Worker Report (Supervisor Name, Division, Job
   Category per job title, the reporting period's Start/End Date). Supervisor
   Name, Department, and Division are pre-filled from a previously completed
   report for this client (Robert Clifton / General Labor / Consumer:
   Merchandising Displays) since those don't tend to change month to month —
   double check them and adjust if they have.
3. The tool groups every shift row by **worker + job title + shift** and sums
   hours and cost across the whole export, producing one row per associate
   assignment with:
   - Regular/Overtime/Double-Time **pay rate**, **bill rate**, and **markup**
     (pay rate for OT/DT is derived as base wage × a configurable multiplier,
     since the source files don't report it directly — bill rates are taken
     straight from the source "Cost per Hour" columns).
   - Summed Regular/Overtime/Double-Time bill hours for the period.
   - Total Monthly Billable Amount (sum of the source "Cost" column).
   - Plant Address/City/State parsed out of the source "Job Address" field
     (state is expanded to its full name, e.g. "IL" → "Illinois", to match
     how the client's own reports fill it in).
4. Every cell in the resulting table is editable in the browser before you
   copy it, so you can fix anything the automatic mapping got wrong (e.g. an
   address that didn't split cleanly, or a job category).
5. The client's Active Worker Report is protected and rejects a paste into
   columns P, S, V, and Z (Regular/Overtime/Double Time Markup and Monthly
   Billable Amount) — those are almost certainly calculated automatically on
   their end. So instead of one big copy, the tool gives you four small
   **paste blocks** (A–O, Q–R, T–U, W–Y) that skip the locked columns
   entirely. Copy each block and paste it starting at the column named on its
   button (e.g. "Copy → paste at Q") — since each block's width exactly
   matches its target range, it lands correctly without ever touching a
   locked cell. A **Download full table as .xlsx** button is also available,
   with all 26 columns, for keeping a local record.

Everything runs client-side in the browser (via
[SheetJS](https://sheetjs.com/) loaded from a CDN) — uploaded files are never
sent to a server.

## Assumptions worth double-checking

- **Multiple shifts.** If a worker appears under the same job title on both a
  morning and an afternoon/evening shift (common for titles like "Warehouse
  Associate" that don't spell out the shift), those are split into separate
  line items. The shift is inferred from each shift's clock-in time
  (before noon = "A Shift", after = "B Shift") when the source job title
  doesn't already say which shift it is (e.g. "Production Associate - A
  Shift"). Either way, the **Job Title column itself is shown without the
  shift qualifier** (just "Production Associate", not "Production Associate
  - A Shift") to match how the client's own completed reports list it — the
  shift only affects which rows get combined, not what the title text says.
- **Regular/Overtime/Double Time Markup** (locked columns P/S/V) are shown as
  `(Bill Rate − Pay Rate) / Pay Rate` — e.g. 0.29 for a 29% markup — matching
  the format used in the client's own completed reports, not a bill/pay
  ratio.
- **Assignment ID** isn't present in the source data, so it defaults to the
  worker's "Crew Member External ID" (with a numeric suffix if the same
  person appears under more than one job title). Edit if your client expects
  a different ID scheme.
- **Start Date / End Date** represent the reporting period, not necessarily
  each associate's actual assignment start date, since the source exports
  only cover the shifts within that period.
- When a worker's pay rate changed mid-period (e.g. a raise), the **most
  recent** rate in the export is used as their current rate; all hours for
  that worker/title are still summed across the full period.
