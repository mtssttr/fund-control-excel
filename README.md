# Equity Fund Reconciliation in Excel

An Excel workbook for calculating net asset value (NAV) and reconciling trades, positions, and cash against simulated custodian records. The example covers five stocks and 25 transactions over ten trading days, from 14 to 25 September 2026.

[Workbook](Controle_fonds_actions.xlsx) · [Source data](Sources_projet/) · [Bilingual guide](Guide_du_projet.md) · [Verification report](Rapport_verification.md)

![Fund reconciliation dashboard](images/Pilotage.png)

## What the workbook covers

The model distinguishes trade date from settlement date. It tracks economic holdings, settled cash, outstanding receivables and payables, accrued charges, and NAV per unit.

Six deliberately introduced discrepancies are investigated: a missing trade, a duplicate, an incorrect quantity, a missing bank fee, a stale price, and an overdue settlement. The investigation log records each issue and its correction.

All numerical data, including prices and custodian statements, are fictional. Company names are used only to identify the example holdings. This is an AI-assisted educational simulation.

## Explore the example

1. Download the repository and open `Controle_fonds_actions.xlsx` in Microsoft Excel. Keep the workbook and `Sources_projet` folder together.
2. The saved workbook shows the corrected position on 25 September. To see the six cases, select 24 September in `Pilotage!C6` and set the five correction switches in `Anomalies` to `NON`.
3. Trace the differences in `Rapprochements` back to the source transactions. Apply the five corrections, then move to 25 September to see the delayed settlement of TR-017.

The preloaded example can be explored without refreshing external data. Worksheet names and controls are in French; the guide includes an English walkthrough.

## Refresh source data

Set `Pilotage!B57` to the absolute path of `Sources_projet/investigation`. Set `Pilotage!C13` to `NON`, then use **Data > Refresh All**. Check the queries for errors before returning `C13` to `OUI`. Refresh the PivotTable separately after changing dates or corrections.

Native Power Query and PivotTable refresh still need verification in desktop Excel. A failed refresh can leave cached values in place, so the existing results do not establish that a refresh succeeded.

## Files and verification

- `Controle_fonds_actions.xlsx`: eight worksheets, nine Power Query queries, a PivotTable, and a chart.
- `Sources_projet/`: clean, investigation, and extended-date CSV scenarios, plus [data provenance](Sources_projet/provenance.json).
- `Guide_du_projet.md`: accounting conventions, worked examples, refresh instructions, and capacity limits.
- `Rapport_verification.md`: the 18 reported calculation tests and the remaining Excel verification limits.

The calculation checks cover the six discrepancies, corrections, missing prices, duplicate identifiers, and an additional trading day. They do not replace testing the native refresh workflow in Excel.
