---
title: Excel Risk Check
page: full
status: retired
shipped: 2025-12-29
summary: "Scored an Excel workbook for formula errors, broken references and hidden risk before it went to someone who would trust it. Free, for finance teams and analysts. Taken offline in December 2026."
stack: Python analysis engine and API (FastAPI), Next.js app, Astro marketing site, Postgres, Stripe, Cloud Run
featured: false
image:
  src: /projects/excel-risk-check.jpg
  alt: The Excel Risk Check home page with its upload box
metric:
  value: "58"
  label: clicks from Google search in October 2026
  as_of: 2026-10
---

Spreadsheets carry real money and almost nobody checks them before sending.
Excel Risk Check ran a fixed, auditable rule set over a workbook and returned
a 0–100 risk score with the cell location of every finding. No model guessed
at your numbers; every result traced back to a rule.

It was taken offline in December 2026. The app, the API and its listing are
gone, and excelriskcheck.com no longer exists.

## Ship log

- 2026-11-18: Moved the app and API to dedicated, least-privilege runtime accounts and added uptime alerts.
- 2026-08-28: Detector audit: 28 findings closed, engine 2.2.0.
- 2026-01-23: API keys with self-serve subscription checkout and a key dashboard.
- 2026-01-09: Replaced the Streamlit prototype with a Next.js app.
- 2025-12-29: Launched: marketing site live with links into the app.
