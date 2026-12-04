---
title: Enterprise Report Design and Export Standard
tags: patterns, backend, frontend, report, excel, pdf, export, pagination
when: designing, implementing, or reviewing enterprise reports, data export, or tabular summaries
---

# Enterprise Report Design and Export Standard

Standards for designing, rendering, querying, and exporting enterprise reports (answering "what occurred during this period/scope").

## 1. Report Categories and Discovery

1. **WAJIB** establish report parameters before construction:
   - Target personas and organizational scope (Company / Site / Team).
   - Single-sentence business question answered (e.g. "Which facility tickets exceeded SLA this month, grouped by technician?").
   - Source data entities, statuses, and permissions of the underlying records.
2. **WAJIB** classify into one of two report types:
   - **Detailed List (Daftar)**: One row per source transaction/record, for itemized inspection.
   - **Summary / Recap (Rekap)**: One row per analytical grouping (Department, Technician, Category) with aggregate metrics (sums, averages, counts).
   - When both are required, present the Recap as a top summary card or first tab, followed by the Detailed List.
3. **JANGAN** invent unrecorded data fields or attributes for reports; uncaptured requirements must be noted as enhancement proposals.

## 2. Standard Filter Bar Hierarchy

1. **WAJIB** filter controls follow a fixed left-to-right order:
   `[Date Range: From - To] -> [Company] -> [Site] -> [Report-Specific Filters: Status, Category, Employee]`
2. **WAJIB** actionable defaults:
   - Transaction reports: Start of current month through today.
   - Point-in-time reports (e.g. Asset Inventory): No date range filter; report header displays generated timestamp.
   - Company: Current active user company; Site: "All Accessible Sites".
3. **WAJIB** active filter state must be clearly displayed on screen and embedded into export document headers (e.g. "Filters: Site Jakarta | Status Completed").
4. **SEBAIKNYA** heavy analytical reports should not load automatically on mount; require users to click "Generate / Apply".

## 3. Data Presentation and Summaries

1. **WAJIB** summary metrics (total count, grand totals, averages, SLA compliance rate) appear above the detail table.
2. **WAJIB** numeric summary columns must include a bold **Total** row; grouped recaps include subtotals per group and a grand total.
3. **WAJIB** summary figures must be derived from the exact same dataset and filters as the detail table to ensure mathematical consistency.
4. **WAJIB** table column alignment:
   - Key identifiers (document numbers, codes, names): Left-aligned.
   - Text descriptions and dates: Left-aligned.
   - Numeric quantities, amounts, hours: Right-aligned with unit in column header or cell (`Rp`, `Hours`, `x Days`).
5. **WAJIB** human-readable status labels: render badges with user-friendly text ("Completed", "Pending"), never raw database codes (`RESOLVED`, `1`).

## 4. Export Standards (Excel and PDF)

1. **WAJIB** Excel exports (`/excel` endpoint) must receive the exact same query parameters and filters as the web view.
2. **WAJIB** Excel data types:
   - Export numbers as numeric cells (not string literals) so spreadsheet formulas (`SUM`) work out of the box.
   - Export dates with native date formatting.
3. **WAJIB** Excel workbook structure:
   - Metadata header: Report Title, Execution Date, Executed By, Active Filter Summary.
   - Data sheet with column headers and Total rows.
   - Grouped recaps placed on a dedicated "Summary" sheet.
4. **SEBAIKNYA** reserve PDF export for legally binding, printable, or official audit documents (e.g. pay slips, official monthly balance sheets). PDF reports must include "Page X of Y" and repeat table headers across pages.
5. **WAJIB** file naming convention: `{report-slug}-{startDate}_{endDate}.xlsx` (e.g. `laporan-tiket-fasilitas-2026-11-01_2026-11-30.xlsx`).

## 5. Performance, Pagination, and Security

1. **WAJIB** validate query date ranges on the server (enforce maximum span, e.g. 366 days, `from <= to`).
2. **WAJIB** detailed reports with large potential row counts must use server-side pagination (`element_total`, `values` per page).
3. **WAJIB** report queries must leverage database indexes on filter columns (company, site, transaction date) and eliminate N+1 queries via JOINs or batched IN queries.
4. **JANGAN** fetch full unpaginated datasets to filter or paginate on the client.
5. **WAJIB** report endpoints enforce the exact same authorization and tenant isolation (`company_id`) as the source domain module.
