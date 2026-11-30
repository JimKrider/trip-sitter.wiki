# Quickstart: Cloud Remote Projects & Local Installs

**Prerequisites**: `Python 3.9+` and `git` (zero third-party Python packages).

Trip Sitter ships a **multi-surface manifest layout** (`plugin.json` + `.agents/skills.json` + `.agents/agents.json` + `gemini-extension.json` + `gemini-sync/`) so the same repository works across Antigravity Cloud, local workstations, Gemini CLI, and Gemini Web/Gems without duplicating rules.

## 0. One-Prompt Agent Setup (Fastest Path)

Paste this prompt into **Antigravity, Gemini CLI, Claude Code, Cursor, or any coding agent** to install Trip Sitter, configure `.gitignore` / `.tripsitterignore`, bootstrap your 4-tab Google Sheet, and verify end-to-end eval streaming automatically:

```text
Set up Trip Sitter (https://github.com/JimKrider/trip-sitter) for my workspace and connect my audit & eval telemetry spreadsheet.

Before running commands, ask me only for anything not yet specified:
1. Which surface(s) I want configured: Antigravity (local or Cloud Remote Project), Gemini CLI, or Gemini Web / Gems / NotebookLM.
2. My preferred Google Sheet sync transport: Universal Apps Script Webhook (scripts/trip_sitter_sheet_webhook.gs, recommended), Google Sheets REST v4 (TRIP_SITTER_GOOGLE_TOKEN or gcloud ADC), Antigravity gsheets plugin, or local JSONL only.

Then:
1. Install or attach JimKrider/trip-sitter for my chosen surface.
2. Ensure .tripsitter/, .tripsitter.json, trip_check_report.md, trip_drift_report.md, and concepts_brief.md are in .gitignore.
3. If using Apps Script Webhook, give me scripts/trip_sitter_sheet_webhook.gs to deploy as a Web App and wait for my https://script.google.com/macros/s/.../exec URL.
4. Run telemetry_ledger.py with --link-webhook "<URL>" (or --link-sheet "<URL>") --scope global --bootstrap-tabs to create 00_Summary_Dashboard, Trip_Sitter_Runs, Channel_Breakdown, and Eval_Calibration.
5. Verify with grounding_check.py --strict, telemetry_ledger.py --score-eval, and one --append-eval test row against examples/sample_trip_check_report.md, then print redacted --show-config and --summary.
```

## 1. Antigravity Cloud / Remote Projects

1. Open your Remote Project in the Antigravity App or at `antigravity.google.com`.
2. Navigate to **Project Settings > Resources > Add Resource > GitHub**.
3. Attach **`JimKrider/trip-sitter`** alongside your working repository.
4. Start a new remote conversation — all 7 `/trip-*` commands and 8 subagents auto-discover immediately.

*(In the Antigravity CLI `agy --remote-agent`, run `/projects` -> select project -> **Edit** -> **GitHub** -> add `JimKrider/trip-sitter` -> `Ctrl+S`.)*

## 2. Local Antigravity CLI (`agy`) & App

```bash
agy plugin install https://github.com/JimKrider/trip-sitter
```

Or clone and symlink locally for active plugin development:

```bash
git clone https://github.com/JimKrider/trip-sitter.git
mkdir -p ~/.gemini/config/plugins
ln -s "$(pwd)/trip-sitter" ~/.gemini/config/plugins/trip-sitter
```

*(When invoking scripts directly from an external working repository, run `python3 ~/.gemini/config/plugins/trip-sitter/scripts/grounding_check.py --audit-doc <doc>` — `--repo-root` automatically defaults to your current working directory.)*

## 3. Excluding Untracked Runtime Files (`.tripsitterignore`)

If your documentation cites runtime-generated state or cursor files that are intentionally excluded from Git, add a `.tripsitterignore` file at your repository root (one glob pattern per line):

```text
# Untracked runtime state files
workspace/staging/*
tmp/*.json
```

Alternatively, pass repeatable `--ignore-glob "<pattern>"` flags directly to `scripts/grounding_check.py --audit-doc`.

## 4. Recommended Workflow Sequence (All 7 Commands)

1. `/trip-map` — Generate contract-focused directory `README.md` blueprints for undocumented codebases
2. `/trip-brief` — Stress-test a raw idea (`QUANT`, `OPS`, `DOCS`, plus `PARADOX` TRIZ contradiction solver) -> `concepts_brief.md`
3. `/trip-draft` — Draft a standards-compliant spec -> `design_spec.md`
4. `/trip-check design_spec.md` — Run Key 1 + 5 blind channels (`quick`, `full`, `quorum`, `--only quant,proof`, `--standard <path>`) -> `trip_check_report.md`
5. `/trip-resolve` — Remediate blockers and seal a SHA-256 block into `GROUNDING_LEDGER.md`
6. `/trip-build` — Execute the approved plan in `0%` file-overlap isolated Git worktrees
7. `/trip-drift` — Audit checked-in docs and manifests against live code

## Next Steps

- [Gemini Sync & Gemini CLI](Gemini-Sync-and-CLI) — Install in Gemini CLI or upload `gemini-sync/` to Gemini Gems / NotebookLM
- [Telemetry & Sheet Linking](Telemetry-and-Sheet-Linking) — Stream runs and evals into your Google Sheet from any surface
- [Calibration & Evals](Calibration-and-Evals) — Score recall and false discovery rate on `evals/planted_hallucinations.json`
