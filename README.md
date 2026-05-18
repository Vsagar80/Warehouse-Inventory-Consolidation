# Multi-Warehouse Inventory Consolidation & Customer Reporting
### BluBird Industries | Google Sheets | Google Apps Script | Email Automation

---

## Overview

Consolidated live inventory data from **4 warehouses (WD, STL, MN, TIG)** into a single master sheet — replacing manual per-warehouse lookups with a unified SKU-level view. Built automated customer-specific email reporting that attaches the relevant inventory sheet and dispatches it to the corresponding contact automatically.

---

## Problem Statement

- Inventory data was siloed across 4 separate warehouse sheets
- Sales team had to manually check each warehouse for stock availability
- Customer-specific inventory reports required manual preparation and emailing
- No unified SKU status, segment, or coverage view across all locations

---

## Solution Built

### Part 1 — Master Consolidation Sheet

| Feature | Detail |
|---|---|
| 4-Warehouse View | WD, STL, MN, TIG units and value in one row per SKU |
| Total QOH | Summed across all 4 warehouses automatically |
| SKU Status Flags | Active / Inactive / Discontinue per SKU |
| Segment Breakdown | Category and segment-level inventory summary |
| Days of Inventory | Coverage metric per SKU across all locations |
| Sparklines | Per-SKU trend visual in a single cell |

### Part 2 — Automated Customer Email System

| Feature | Detail |
|---|---|
| Customer Filter | Dynamic view filtered by customer name |
| Auto-Attach | Relevant sheet attached automatically per customer |
| Email Dispatch | Google Apps Script sends to correct contact |
| Trigger | Time-based or manual trigger options |
| No Manual Prep | Zero manual report preparation required |

---

## Key Features

- **4-Warehouse Consolidation** — WD, STL, MN, TIG unified into one master view
- **SKU-Level Visibility** — units, value, and coverage per location in one row
- **Customer-Specific Sheets** — filtered dynamically by customer name
- **Automated Email** — Apps Script attaches and sends correct sheet per customer
- **Segment Health** — QOH value, 12M sales, in-transit per category
- **Management Meeting Ready** — SKU coverage buckets and Top 10 revenue leaders

---

## Tools & Skills

| Category | Details |
|---|---|
| Primary Tool | Google Sheets |
| Automation | Google Apps Script |
| Email | GmailApp, Drive export, automated dispatch |
| Concepts | Inventory consolidation, Customer reporting, Stock coverage |
| Business | Supply chain visibility, Customer service, Procurement support |

---

## Impact

| Metric | Result |
|---|---|
| Warehouses consolidated | 4 (WD, STL, MN, TIG) |
| Manual stock checks eliminated | Per-warehouse lookups fully replaced |
| Customer reports | Automated dispatch — zero manual preparation |
| Management visibility | Single sheet for all inventory review meetings |
| Time saved | Hours of weekly manual consolidation eliminated |

---

## Key Learnings

- SUMIF across named ranges is more maintainable than QUERY for multi-warehouse consolidation
- Customer-specific views filtered from a master sheet are faster to maintain than separate files
- Apps Script email automation with Drive export handles XLSX attachment cleanly via UrlFetchApp
- Days of Inventory is more actionable than raw QOH for procurement decisions

---

*Part of the [Vidhya Sagar MIS & BI Portfolio](https://github.com/Vsagar80)*
