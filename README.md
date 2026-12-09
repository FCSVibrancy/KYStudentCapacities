# Kentucky Student Capacities: Vibrant Learning Library

A public, mobile-friendly searchable library built from the **FCS Student Capacities** Google Sheet.

## Browse
Filter by grade (K–12), one of eight capacities, leading indicator title, available assignments, or free-text search. Open any indicator to examine its leading learning experience, vibrant evidence expectations, and available assignment pathways. Print or copy a direct link to an indicator.

## Current data
- 832 grade-level leading indicators (8 capacities × 13 grade levels × 8 indicators)
- 832 corresponding readiness evidence expectations
- 416 student assignment options for Communication only (4 per indicator)
- Assignment options for other capacities are not yet authored and are not represented as available

## Source and updating
The library is a **snapshot** of the source workbook, not a live Google Sheets connection. Data is stored at `data/library.json`. To update content, re-export validated workbook data into the same schema and commit the result. Never put Google account credentials or service account private keys in client-side JavaScript.

Source workbook: https://docs.google.com/spreadsheets/d/1rXUTR9zHw8yooidMTPjmXi9GISkTsoIZuyYdTWkyZak/edit

## Deployment
This repository is a static site. Import into Vercel with framework preset **Other**, build command blank, and output directory `.`. Alternatively, enable GitHub Pages from the main branch at the repository root.

Run locally with `python3 -m http.server 8000`, then open http://localhost:8000. A local HTTP server is required for `fetch` of the JSON dataset.

## Measurement note
Leading indicators describe access to learning experiences; readiness evidence is a separate claim requiring evaluation of student work. No student-level information is collected by this site.
