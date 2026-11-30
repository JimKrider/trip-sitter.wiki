# Optional Telemetry & User-Linked Google Sheet

Trip Sitter ships with **zero hardcoded spreadsheet IDs** and **zero mandatory tracking**. Any user or team can optionally link their own Google Sheet URL to record `/trip-check` verdicts, pass rates, and per-channel catch rates across both Cloud Remote Projects and local workstations.

## 1. Link Any Google Sheet URL

Create a blank Google Sheet (or pick an existing one) and link it once via `scripts/telemetry_ledger.py`:

```bash
# Global setting (tracks your runs across all projects on this machine/account):
python3 scripts/telemetry_ledger.py \
  --link-sheet "https://docs.google.com/spreadsheets/d/<YOUR_SHEET_ID>/edit" \
  --scope global \
  --bootstrap-tabs

# Or per-repository override (writes .tripsitter.json in the repo root):
python3 scripts/telemetry_ledger.py \
  --link-sheet "https://docs.google.com/spreadsheets/d/<YOUR_SHEET_ID>/edit" \
  --scope repo \
  --bootstrap-tabs
```

`--bootstrap-tabs` automatically creates three tabs on a blank sheet:

| Tab | Role |
| :--- | :--- |
| **`00_Summary_Dashboard`** | Live KPI formulas (`Total Audit Runs`, `GO Runs`, `NO-GO Runs`, `Overall Pass Rate`, `Blockers/Majors/Nits Caught`, `Unique Docs Audited`, `Latest Final Verdict`). |
| **`Trip_Sitter_Runs`** | Append-only ledger (`16` columns: `Run_ID`, `Timestamp_UTC`, `Environment`, `Repo`, `Target_Doc`, `Doc_SHA256`, `Git_Commit`, `Final_Verdict`, `Key1_Status`, `Channels_Reported`, `Blockers`, `Majors`, `Nits`, `Summary_Notes`, `PR_or_Issue`, `Report_Path`). |
| **`Channel_Breakdown`** | Per-channel rows (`KEY 1`, `QUANT`, `PROOF`, `DOCS`, `OPS`, `SYNC`) for every logged audit run. |

## 2. Config Resolution Precedence

`scripts/telemetry_ledger.py` resolves settings in strict order:

1. Explicit CLI flag `--sheet <URL_OR_ID>`
2. Environment variable `TRIP_SITTER_SHEET_ID` (accepts full URL or raw ID)
3. Repository config `.tripsitter.json`
4. Global user config `~/.config/trip-sitter/config.json`
5. Unlinked — skips Google Sheets writes cleanly with zero errors

## 3. Inspect or Disable Anytime

```bash
python3 scripts/telemetry_ledger.py --show-config
python3 scripts/telemetry_ledger.py --summary
python3 scripts/telemetry_ledger.py --unlink-sheet --scope global
```
