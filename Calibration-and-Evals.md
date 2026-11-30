# Calibration & Planted-Hallucination Evals

Treat Trip Sitter like a detection system measured on **Recall** (real defects caught) and **Precision** (low false-positive noise).

## 1. Benchmark Against Planted Defects

The repository ships a deliberately sabotaged benchmark fixture (`examples/flawed_system_spec.md`) paired with its machine-readable ground truth (`evals/planted_hallucinations.json`):

```bash
python3 scripts/grounding_check.py --audit-doc examples/flawed_system_spec.md --json
python3 -m unittest discover -s tests -v
```

`tests/test_grounding_check.py` enforces `100%` (`4/4`) deterministic Key 1 recall (`STUB`, `MISSING_PATH`, `PROSE_WALL`, `DUAL_PACKED_CELL`) on every CI run.

## 2. Scoring Key 2 Blind Recall

After changing any agent prompt in `agents/trip-*.md` or switching models, run `/trip-check examples/flawed_system_spec.md` in a fresh session and score `trip_check_report.md` against the 8 planted Key 2 defects:

| Metric | Target | Remediation |
| :--- | :---: | :--- |
| **Key 1 Deterministic Recall** | `100%` | Fix parser in `scripts/grounding_check.py` + add unit test. |
| **Key 2 Blocker Recall** | `>= 90%` | Sharpen the missed channel's rubric in `agents/trip-*.md`. |
| **False-Positive Blocker Rate** | `<= 15%` | Raise evidence requirement in `agents/trip-sitter.md`. |

## 3. Deterministic Promotion Loop

Whenever a real-world `/trip-check` misses a bug or uncovers a recurring mechanical flaw:
1. Ask whether a zero-LLM rule in `scripts/grounding_check.py` can detect it deterministically.
2. If yes, promote it from prose into `scripts/grounding_check.py` with a positive and negative regression test in `tests/test_grounding_check.py`.
3. Seal the resolution into `GROUNDING_LEDGER.md` via `/trip-resolve` and verify chain integrity with `python3 scripts/grounding_check.py --verify-ledger GROUNDING_LEDGER.md`.
