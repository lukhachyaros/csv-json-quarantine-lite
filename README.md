# CSV & JSON Quarantine Lite

Zero-dependency RFC-4180 CSV/TSV/Semicolon browser cleaner and quarantine auditor — runs 100% locally in your browser with no server uploads.

- **Live Free Browser Tool:** https://lukhachyaros.github.io/csv-json-quarantine-lite/
- **Full Unlimited Node.js Batch CLI + SQL INSERT Generator + Offline Kit (`$4.20` with code `LAUNCH40`, 40% off `$7`):** https://lukhachyaros.gumroad.com/l/wbrrrz/LAUNCH40
- **Done-For-You 24h Data Cleaning Service (`$60` Contra 0%-fee Escrow / `$30` Kwork):** https://contra.com/s/7YesRQL2-messy-csv-excel-and-json-data-cleaning-script

## What It Solves
1. Strips leading UTF-8 BOM (`\uFEFF`) and repairs Windows/Mac CRLF mismatches.
2. Detects commas (`,`), European semicolons (`;`), and tabs (`\t`) safely outside quotes.
3. Preserves embedded multiline cells and escaped quotes (`""`).
4. Rejects impossible calendar dates (`2026-02-30`) into `quarantine_rows.jsonl` instead of silently dropping records.
5. Neutralizes leading Excel CSV-injection formula characters (`=`, `+`, `-`, `@`).
