# Calibration & Planted-Hallucination Evals

Treat Trip Sitter like a detection system measured on **Recall** (real defects caught) and **Blocker False Discovery Rate (`FDR`)**, streaming results directly into your linked Google Sheet's `Eval_Calibration` tab from any environment.

## 1. Deterministic Key 1 & Typed Node Benchmark

The repository ships a deliberately sabotaged benchmark fixture (`examples/flawed_system_spec.md`) paired with its machine-readable ground truth (`evals/planted_hallucinations.json`, containing **5** Key 1 defects + **6** Key 2 `BLOCKER`s + **2** Key 2 `MAJOR`s = **13** total defects):

```bash
python3 scripts/grounding_check.py --audit-doc examples/flawed_system_spec.md --repo-root . --extract-nodes --json
python3 scripts/telemetry_ledger.py --score-eval --report-file examples/sample_trip_check_report.md --json
python3 -m unittest discover -s tests -v
```

CI enforces `100%` (`5/5`) deterministic Key 1 recall (`STUB` for `TBD`, `MISSING_PATH` for both nonexistent billing scripts, `PROSE_WALL` over 120 words, and `DUAL_PACKED_CELL` for `145ms / 99.95%`), plus verifies Python `ast` `UNKNOWN_CLI_FLAG` / `MISSING_SYMBOL` gates and typed category queues (`QUANT`, `PROOF`, `DOCS`, `OPS`, `SYNC`).

## 2. Score Key 2 Blind Recall & Stream to Google Sheets

1. Run `/trip-check examples/flawed_system_spec.md` in a fresh session (Claude Code, Cursor, Antigravity, Gemini CLI, or Gemini Gem) to produce `trip_check_report.md`.
2. Score and stream the result to `.tripsitter/evals.jsonl` and your linked Sheet's `Eval_Calibration` tab (see [Telemetry & Sheet Linking](Telemetry-and-Sheet-Linking)):

```bash
python3 scripts/telemetry_ledger.py --append-eval \
  --model-id "<model-name>" \
  --environment "<antigravity|gemini-cli|gemini-web|ci|local>" \
  --report-file trip_check_report.md \
  --k2-blocker-fp 0 \
  --summary-notes "Baseline calibration pass"
```

| Metric | Exact Formula | Fixture Target | Remediation |
| :--- | :--- | :---: | :--- |
| **Key 1 Deterministic Recall** | `K1_Caught / K1_Planted` (`5` planted) | `100%` (`5/5`) | Fix parser in `scripts/grounding_check.py` + add unit test. |
| **Key 2 Blocker Recall** | `K2_Blockers_Caught / K2_Blockers_Planted` (`6` planted) | `100%` (`6/6`, general target `>= 90%`) | Sharpen the missed channel's rubric in `agents/trip-*.md`. |
| **Key 2 Blocker FDR** | `K2_Blocker_FP / (K2_Blockers_Caught + K2_Blocker_FP)` | `<= 15%` | Raise evidence requirement in `agents/trip-sitter.md`. |

## 3. Deterministic Promotion Loop

Whenever a real-world `/trip-check` misses a bug or uncovers a recurring mechanical flaw:
1. Promote the mechanical rule (Python `ast` CLI flags/symbols, YAML 1.2 colons, regex, schema, or hash check) into `scripts/grounding_check.py` with a positive and negative regression test in `tests/test_grounding_check.py`.
2. If you edited any `agents/*.md` or `skills/*/SKILL.md` file while calibrating, rebuild `.agents/skills/` and `gemini-sync/`:
   ```bash
   python3 scripts/sync_gemini_bundle.py --build --verify
   ```
3. Seal the resolution of the audited target document into `GROUNDING_LEDGER.md` via `/trip-resolve` and verify chain integrity with `python3 scripts/grounding_check.py --verify-ledger GROUNDING_LEDGER.md`.
