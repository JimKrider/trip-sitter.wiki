# Writing Optional Domain Packs

Trip Sitter keeps its 5 core channels (`QUANT`, `PROOF`, `DOCS`, `OPS`, `SYNC`) universal so every engineering team gets high-signal grounding with minimal token cost. Domain-specific invariants and custom token patterns live in optional packs under `resources/standards/packs/`.

## Reference Example

Inspect `resources/standards/packs/finance-crypto.md` for the canonical pack layout covering regulatory unit-scale breaks, look-through double-counting, base-unit precision, and custody/wallet-rail integrity.

## Automatic Key 1 Token Indexing (`v0.3.0+`)

When you pass `--standard resources/standards/packs/<domain>.md` to `scripts/grounding_check.py` (or `/trip-check`), Key 1 automatically extracts backticked domain identifiers from the pack and surfaces any matched tokens inside the `Domain Pack Matched Tokens` section of each emitted `.tripsitter/slices/slice__<channel>.md` file — just like adding a domain query layer on top of `tree-sitter`.

## How to Author a New Pack

1. **Create a focused Markdown file** under `resources/standards/packs/<domain>.md` (e.g., `packs/security-appsec.md`, `packs/sql-data-lake.md`, `packs/ml-evals.md`).
2. **Wrap key domain identifiers in inline backticks** (e.g., `` `CIK` ``, `` `CUSIP_9` ``, `` `As_Of_Date` ``, `` `GOOGLEFINANCE` ``) so Key 1's typed node categorizer indexes them automatically.
3. **State testable invariants, not vague advice**: Every bullet should specify an observable failure condition and an objective verification check (e.g., *"Verify every SQL window join declares an explicit partition key and deterministic tie-breaker"*).
4. **Keep core skills within byte budgets**: Do not paste pack rules into `skills/*/SKILL.md` (which are hard-capped at `<= 8,192 B` each in CI). Reference packs on demand via `/trip-check <doc> --standard resources/standards/packs/<domain>.md`.
5. **Rebuild `gemini-sync/` and validate before opening a PR**:
   ```bash
   python3 scripts/sync_gemini_bundle.py --build --verify
   python3 scripts/grounding_check.py --strict
   python3 scripts/grounding_check.py --audit-doc resources/standards/packs/<domain>.md
   python3 -m unittest discover -s tests -v
   ```
