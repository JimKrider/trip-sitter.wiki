# Trip Sitter Wiki

Welcome to the **Trip Sitter** wiki (`v0.3.0`) — the operational handbook for running Two-Key deterministic AST/claim grounding and five blind zero-history checks across specs, codebases, documentation, and quantitative models.

## Wiki Contents

- **[Quickstart: Cloud & Local](Quickstart-Cloud-and-Local)** — Install in Claude Code, Cursor, Antigravity (Cloud Remote Projects or local `agy` plugin), or Gemini CLI, and configure `.tripsitterignore`.
- **[Gemini Sync & Gemini CLI](Gemini-Sync-and-CLI)** — Install the native Gemini CLI extension or download the zero-MCP `gemini-sync/` folder with GitHub backlinks and SHA-256 drift checks for Gemini Web, Gems, NotebookLM, and Google Drive.
- **[Writing Optional Domain Packs](Writing-Domain-Packs)** — Extend the universal 5-channel core (`QUANT`, `PROOF`, `DOCS`, `OPS`, `SYNC`) with domain-specific standards and automatic Key 1 token indexing under `resources/standards/packs/`.
- **[Calibration & Planted-Hallucination Evals](Calibration-and-Evals)** — Measure Key 1 + Key 2 recall and false-positive rates, and promote recurring LLM catches into deterministic Python `ast`/regex checks.
- **[Telemetry & Sheet Linking](Telemetry-and-Sheet-Linking)** — Link your own Google Sheet URL or Apps Script Webhook (`0` hardcoded IDs) to log all `/trip-check`, `/trip-drift`, `/trip-build`, and `--log-run` Key 1 audits automatically.

## Core Two-Key Contract (`v0.3.0`)

| Key | Engine | Responsibility & Failure Behavior |
| :--- | :--- | :--- |
| **Key 1** | `scripts/grounding_check.py` (`Python 3.9+` stdlib + `ast`) | Verifies paths, links, stubs, YAML 1.2 colons, dual-packed cells, SHA-256 ledgers, and Python `ast` CLI flags (`UNKNOWN_CLI_FLAG`) & `file.py::Symbol` refs (`MISSING_SYMBOL`); aborts on `NO-GO` (`SKIPPED_KEY1_FAIL`, `0` tokens) and parses `tree-sitter`-style typed category node queues (`--extract-nodes`, `--emit-slices`). |
| **Key 2** | `trip-sitter` + 5 blind tiered channels (`QUANT`, `PROOF`, `DOCS`, `OPS`, `SYNC`) | Audits Key 1's pre-parsed node queues **plus** negative-space architectural omissions (missing locks, unstated auth checks, or absent rollbacks) in fresh zero-history contexts (`flash`/`haiku` for `DOCS`+`SYNC`; `pro`/`sonnet` for `QUANT`+`PROOF`+`OPS`). Any `BLOCKER` or required `NOT_RUN` blocks approval. |

Only when **Key 1 = GO** and **Key 2 = ALL REQUIRED CHANNELS GO** (`0` Blockers, `0` Majors, `0` required `NOT_RUN`) does Trip Sitter emit `GROUNDED -- TWO-KEY GO` and clear `/trip-build` for `0%` file-overlap isolated Git worktree execution.
