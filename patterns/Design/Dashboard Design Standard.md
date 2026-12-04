---
title: Enterprise Dashboard Design and Architecture
tags: patterns, frontend, ui, dashboard, kpi, widgets, layout, responsive
when: designing, implementing, or reviewing dashboard screens, KPI widgets, or action queues
---

# Enterprise Dashboard Design and Architecture

Standards for designing and implementing actionable, operational enterprise dashboards answering "what requires my attention right now".

## 1. Discovery and Objective Formulation

1. **WAJIB** establish five facts before writing code:
   - Target user personas (roles, module access, scope: company / site / team).
   - 3 to 6 explicit questions the dashboard answers (e.g. "Which approval requests are pending past SLA?").
   - Existing data sources (tables, statuses, dates, API endpoints).
   - Downstream user actions (what does the user do upon seeing an item, and on which page).
   - Permission requirements for every metric and section.
2. **WAJIB** every widget must answer one explicit question. Widgets providing no actionable insight are omitted.
3. **JANGAN** invent synthetic data, fake statuses, or mock features solely to populate dashboard widgets.

## 2. Standard Three-Tier Layout

```text
┌──────────┬──────────┬──────────┬──────────┐
│ KPI 1    │ KPI 2    │ KPI 3    │ KPI 4    │
├──────────┴──────────┴──────────┼──────────┤
│ Action Items List A (2/3 width)│ Sidebar 1│
├────────────────────────────────┼──────────┤
│ Action Items List B (2/3 width)│ Sidebar 2│
└────────────────────────────────┴──────────┘
```

1. **WAJIB** layout hierarchy:
   - **Tier 1 (Top Row)**: KPI Tiles (maximum 4 tiles, most critical metrics on the far left).
   - **Tier 2 (Main Left Column, ~2/3 width)**: "Requires Action" queues (3–5 items per card, sorted by longest waiting or highest urgency first, with a "View all" link to the fully filtered resource table).
   - **Tier 3 (Sidebar Right Column, ~1/3 width)**: Supporting operational context (up to 3 blocks: today's schedule, upcoming deadlines, summary breakdowns).
2. **WAJIB** the primary operational layout must fit a 1440x900 viewport above the fold without vertical scrolling.
3. **SEBAIKNYA** limit total elements to 5–9 per screen. Modules with small operational volume should feature fewer, focused widgets rather than decorative filler.
4. **WAJIB** reuse identical tile, list, and chip components across all modules for UI cohesion.

## 3. Widget Selection Matrix

| Operational Question | Preferred Widget | Structure / Content |
|---|---|---|
| "What is the total / is it within safe limits?" | KPI Tile | Number, label, context line (period, threshold comparison), clickable link |
| "What requires my immediate action?" | Action List Card | Identity/Subject, one-line detail, timestamp, value badge ("5 days") |
| "What is happening now or next?" | Sidebar Queue | 3–5 compact clickable rows |
| "How is volume distributed?" | Horizontal Bar Chart | Sorted descending, max ~7 categories, rest in "Others" |
| "What is the historical trend?" | Sparkline / Mini Line Chart | **Must** include comparative baseline (prior period / target) |
| "How much of the limit is consumed?" | Progress Bar | Linear percentage bar + "X of Y" count |

### Visual Badges & Status Signals
1. **WAJIB** value badges must follow uniform threshold coloring:
   - **Waiting Time** (days elapsed since submission): >= 7 days RED, >= 3 days ORANGE, otherwise neutral.
   - **Remaining Time** (days until deadline): <= 7 days RED, <= 30 days ORANGE, past deadline RED ("Overdue X days").
   - **Monetary Values**: Neutral badge, uniform currency formatting.
2. **JANGAN** use pie/donut charts with multiple slices, 3D charts, dual-axis graphs, or tables exceeding 4 columns in dashboards.

## 4. Interaction, Error Isolation, and Responsive Breakpoints

1. **WAJIB** every KPI tile and list item must be clickable, linking directly to the filtered source screen.
2. **WAJIB** each section loads its data independently: a failure in one section must not blank out the entire dashboard.
   - **Loading**: Skeleton layout matching widget dimensions.
   - **Error**: Inline error card with a retry button (no global error toasts).
   - **404 / Unreleased API**: Gracefully hide the section so frontend releases can precede backend deployments.
3. **WAJIB** responsive behavior:
   - **Desktop**: KPI row -> Two columns (Main 2/3, Sidebar 1/3).
   - **Tablet**: KPI 2x2 grid -> Sidebar moves below Main section.
   - **Mobile**: KPI 2-column grid -> Action lists stacked vertically -> Sidebar blocks last.

## 5. API Payload Contract

1. **SEBAIKNYA** provide a dedicated endpoint per dashboard section returning named widget structures:
   ```json
   {
     "section": "BUSINESS_TRIP",
     "widgets": [
       {
         "key": "trips_pending",
         "count": 12,
         "items": [
           { "id": "5", "label": "Ani", "detail": "Surabaya", "date": "2026-11-12", "value": 5 }
         ]
       }
     ]
   }
   ```
2. **WAJIB** `count` indicates the true total; `items` is capped (e.g. top 5 urgent items). Widgets showing only aggregate counts return `items: []`.
3. **WAJIB** API returns raw timestamps, numbers, and keys; formatting, localization, and relative time calculation are handled on the client.
