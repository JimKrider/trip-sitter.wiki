# Trip Sitter Wiki

Welcome to the **Trip Sitter** wiki — the operational handbook for running Two-Key deterministic grounding and five blind zero-history checks across specs, codebases, documentation, and quantitative models.

## Wiki Contents

- **[Quickstart: Cloud & Local](Quickstart-Cloud-and-Local)** — Attach `JimKrider/trip-sitter` to Antigravity Cloud Remote Projects, install locally via `agy plugin install`, and configure `.tripsitterignore`.
- **[Gemini Sync & Gemini CLI](Gemini-Sync-and-CLI)** — Install the native Gemini CLI extension or download the zero-MCP `gemini-sync/` folder with GitHub backlinks and SHA-256 drift checks for Gemini Web, Gems, NotebookLM, and Google Drive.
- **[Writing Optional Domain Packs](Writing-Domain-Packs)** — Extend the universal 5-channel core (`QUANT`, `PROOF`, `DOCS`, `OPS`, `SYNC`) with domain-specific standards under `resources/standards/packs/`.
- **[Calibration & Planted-Hallucination Evals](Calibration-and-Evals)** — Measure Key 1 + Key 2 recall and false-positive rates, and promote recurring LLM catches into deterministic Python checks.
- **[Optional Telemetry & Sheet Linking](Telemetry-and-Sheet-Linking)** — Link your own Google Sheet URL (global or per-repo, zero hardcoded IDs) to track `/trip-check` verdicts, pass rates, and per-channel catches.

## Core Two-Key Contract

| Key | Engine | Failure Behavior |
| :--- | :--- | :--- |
| **Key 1** | `scripts/grounding_check.py` (zero-dependency Python) | Non-zero exit blocks approval regardless of LLM prose. |
| **Key 2** | `trip-sitter` + 5 blind zero-history channels (`QUANT`, `PROOF`, `DOCS`, `OPS`, `SYNC`) | Any `BLOCKER` or required `NOT_RUN` channel blocks approval. |

Only when **Key 1 = GO** and **Key 2 = ALL CHANNELS GO** (`0` Blockers, `0` Majors, `0` required `NOT_RUN`) does Trip Sitter emit `GROUNDED -- TWO-KEY GO` and clear `/trip-build` for `0%` file-overlap isolated Git worktree execution. Runs with `Key 1 = GO`, `0` Blockers, and `>= 1` Majors emit `DRIFTING -- REVISE`; any Key 1 failure, `>= 1` Blocker, or required `NOT_RUN` emits `HALLUCINATING -- NO-GO`.
