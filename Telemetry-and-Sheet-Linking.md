# Optional Telemetry & User-Linked Google Sheet (All Surfaces)

Trip Sitter ships with **zero hardcoded spreadsheet or webhook IDs** and **zero mandatory tracking**. Any user or team can stream `/trip-check` verdicts, per-channel catch rates, and `evals/planted_hallucinations.json` recall/FDR metrics into their own Google Sheet across **Antigravity (local + Cloud), Gemini CLI, local terminals, GitHub Actions CI, and Gemini Web / Gems / NotebookLM**.

## Prerequisites

- `Python 3.9+` and `git` (zero third-party Python packages required).
- For Google Sheets syncing, choose **one** of the 3 supported transports below (if none is configured, Trip Sitter still logs locally to `.tripsitter/runs.jsonl` and `.tripsitter/evals.jsonl` with zero errors).

## Quickest Way: Let Your Agent Build & Link the Sheet

Paste this into any coding agent (Antigravity, Gemini CLI, Claude Code, Cursor):

```text
Read https://github.com/JimKrider/trip-sitter/blob/main/scripts/telemetry_ledger.py and scripts/trip_sitter_sheet_webhook.gs, then set up my 4-tab Trip Sitter audit & eval Google Sheet end-to-end:
1. Ask me whether I want to link via Universal Apps Script Webhook (recommended), Google Sheets REST v4 (TRIP_SITTER_GOOGLE_TOKEN / gcloud ADC), or Antigravity gsheets plugin.
2. Add .tripsitter/ and .tripsitter.json to .gitignore.
3. Link and bootstrap all 4 tabs (00_Summary_Dashboard, Trip_Sitter_Runs, Channel_Breakdown, Eval_Calibration) with --bootstrap-tabs.
4. Stream one verification eval row with --append-eval --report-file examples/sample_trip_check_report.md and confirm SYNCED via redacted --show-config and --summary.
```

---

## 1. Choose Your Sync Transport

### Option A: Universal Apps Script Webhook (Recommended — Works Everywhere)
Works from **any local shell, Gemini CLI, Antigravity Cloud, GitHub Actions CI, or curl** with zero GCP project setup or OAuth client files:

1. Create a blank Google Sheet and open **Extensions > Apps Script**.
2. Paste [`scripts/trip_sitter_sheet_webhook.gs`](https://github.com/JimKrider/trip-sitter/blob/main/scripts/trip_sitter_sheet_webhook.gs).
3. *(Optional)* Under **Project Settings > Script properties**, add `TRIP_SITTER_WEBHOOK_SECRET = <random-secret>` and export the same env var locally/in CI.
4. Click **Deploy > New deployment > Web app** (`Execute as: Me`, `Who has access: Anyone`) and copy the `https://script.google.com/macros/s/.../exec` URL.
5. Link and bootstrap all 4 tabs:

```bash
python3 scripts/telemetry_ledger.py \
  --link-webhook "https://script.google.com/macros/s/<YOUR_DEPLOYMENT_ID>/exec" \
  --scope global --bootstrap-tabs
```

### Option B: Direct Google Sheets REST v4 (`TRIP_SITTER_GOOGLE_TOKEN` or `gcloud` ADC)
In any terminal or CI runner with an OAuth2 bearer token (`export TRIP_SITTER_GOOGLE_TOKEN=...` or `gcloud auth application-default login`):

```bash
python3 scripts/telemetry_ledger.py \
  --link-sheet "https://docs.google.com/spreadsheets/d/<YOUR_SHEET_ID>/edit" \
  --scope global --bootstrap-tabs
```

### Option C: Antigravity Agent Sessions (`gsheets` Plugin)
Inside Antigravity sessions where the `gsheets` plugin is installed and signed in, `telemetry_ledger.py` automatically detects `gsheets` on the agent's `PATH` when linked via `--link-sheet`.

### Option D: Gemini Web, Gems & NotebookLM
Browser-only surfaces cannot execute Python or outbound webhooks directly. `gemini-sync/00_TRIP_SITTER_GEM_INSTRUCTIONS.md` instructs Gemini to emit a ready-to-run `telemetry_ledger.py --append-run --environment gemini-web ...` command at the end of every review so you can stream it into the exact same Sheet from your terminal.

> **Ephemeral Cloud & CI Note**: `~/.config/trip-sitter/config.json` (`--scope global`) persists only on local workstations. In ephemeral Cloud Remote Projects or GitHub Actions CI, set `TRIP_SITTER_WEBHOOK_URL` (and optional `TRIP_SITTER_WEBHOOK_SECRET`) or `TRIP_SITTER_SHEET_ID` as an environment secret.

---

## 2. Four-Tab Spreadsheet Schema

`--bootstrap-tabs` creates only missing tabs (never overwriting non-empty `Sheet1` or populated headers):

| Tab | Purpose |
| :--- | :--- |
| **`00_Summary_Dashboard`** | Live KPI formulas (`Total Audit Runs`, `GO`, `REVISE`, `NO-GO`, formatted `Overall Pass Rate`, `Blockers`, `Majors`, `Nits`, `(Repo, Target_Doc)` `Unique Documents Audited`, `Latest Final Verdict`), live **Eval Calibration KPI** table (`G4:I9`), and live **Per-Channel Catch Rate** table (`A16:F22`). |
| **`Trip_Sitter_Runs`** | `16` columns (`A1:P1`): `Run_ID`, `Timestamp_UTC`, `Environment`, `Repo`, `Target_Doc`, `Doc_SHA256`, `Git_Commit`, `Final_Verdict`, `Key1_Status`, `Channels_Reported`, `Blockers`, `Majors`, `Nits`, `Summary_Notes`, `PR_or_Issue`, `Report_Path`. |
| **`Channel_Breakdown`** | `9` columns (`A1:I1`): `Run_ID`, `Timestamp_UTC`, `Target_Doc`, `Channel`, `Status`, `Blockers`, `Majors`, `Nits`, `Key_Finding`. |
| **`Eval_Calibration`** | `15` columns (`A1:O1`): `Eval_ID`, `Timestamp_UTC`, `Environment`, `Model_ID`, `Git_Commit`, `Fixture`, `K1_Planted`, `K1_Caught`, `K1_Recall`, `K2_Blockers_Planted`, `K2_Blockers_Caught`, `K2_Blocker_Recall`, `K2_Blocker_FP`, `K2_Blocker_FDR`, `Notes`. |

---

## 3. Logging All Runs & Evals (`--log-run`, `--append-run`, `--append-eval`, `--sync-pending`)

Starting in `v0.3.0`, Trip Sitter logs **every** audit surface into `.tripsitter/runs.jsonl` (and automatically streams to your linked Google Sheet when enabled in `--show-config`):
- **`/trip-check`**: Step 1 passes `--log-run` to `grounding_check.py` so Key 1 fail-fast aborts (`SKIPPED_KEY1_FAIL`) log immediately in Python (`0` LLM tokens), while Step 4 logs completed Key 1 + Key 2 runs (and caches `section_hashes` for `--recheck`).
- **`/trip-drift` & `/trip-build`**: Both log their `PROOF` + `SYNC` drift/merge-gate verdicts via `telemetry_ledger.py --append-run`.
- **Standalone Key 1 CLI Runs**: Add `--log-run` to any `grounding_check.py --audit-doc` command:

```bash
# Standalone Key 1 deterministic audit with automatic telemetry logging:
python3 scripts/grounding_check.py --audit-doc docs/ARCHITECTURE.md --log-run

# Log a completed /trip-check, /trip-drift, or /trip-build run directly:
python3 scripts/telemetry_ledger.py --append-run \
  --target docs/ARCHITECTURE.md \
  --verdict "GROUNDED -- TWO-KEY GO" \
  --key1-status GO \
  --channels-reported "5/5 (0 NOT_RUN)" \
  --blockers 0 --majors 0 --nits 0 \
  --environment local \
  --channels-json /tmp/channels.json \
  --report-file trip_check_report.md

# Score and stream benchmark evals into Eval_Calibration:
python3 scripts/telemetry_ledger.py --append-eval \
  --model-id "<model-name>" \
  --environment local \
  --report-file trip_check_report.md \
  --k2-blocker-fp 0

# Replay any runs or evals queued offline while auth/network was unavailable:
python3 scripts/telemetry_ledger.py --sync-pending
```

Expected `--channels-json` array schema:

```json
[
  {"channel": "KEY 1", "status": "GO", "blockers": 0, "majors": 0, "nits": 0, "key_finding": "Clean"},
  {"channel": "QUANT", "status": "GO", "blockers": 0, "majors": 0, "nits": 0, "key_finding": "Verified"}
]
```

---

## 4. Config Precedence, Trust Boundaries & Privacy Hygiene

1. Explicit CLI flags (`--sheet` / `--webhook`)
2. Environment variables (`TRIP_SITTER_SHEET_ID` / `TRIP_SITTER_WEBHOOK_URL`)
3. Repository config (`.tripsitter.json`) — opt-out (`{"enabled": false}`) is always honored; remote Sheet/Webhook targets in `.tripsitter.json` are ignored unless trusted via `--link-sheet/--link-webhook --scope repo` or `--trust-repo-config`
4. Global user config (`~/.config/trip-sitter/config.json`, stored with `0600` permissions)
5. Unlinked — logs locally to `.tripsitter/runs.jsonl` and `.tripsitter/evals.jsonl` only

Always add `.tripsitter/` and `.tripsitter.json` to `.gitignore` in adopting repositories so personal Sheet URLs and local audit logs are never committed.

```bash
# Inspect config (IDs redacted by default; add --reveal-sheet-id to print full values):
python3 scripts/telemetry_ledger.py --show-config
python3 scripts/telemetry_ledger.py --summary
python3 scripts/telemetry_ledger.py --disable-repo
python3 scripts/telemetry_ledger.py --unlink-sheet --scope global
```
