# Gemini Sync & Gemini CLI

Trip Sitter works with **Gemini Web, Gems, NotebookLM, Google Drive, and Gemini CLI** without requiring a Model Context Protocol (MCP) server.

---

## 1. Gemini Web, Gems, NotebookLM & Google Drive (Zero-MCP Sync Folder)

The flat [`gemini-sync/`](https://github.com/JimKrider/trip-sitter/tree/main/gemini-sync) folder exports every Trip Sitter agent, skill, standard, optional domain pack, `GEMINI.md` context, and architecture document as standalone `.md` files where:

- Every relative link is automatically rewritten to a live clickable `https://github.com/JimKrider/trip-sitter/blob/main/...` URL.
- Every file opens with a provenance banner containing its canonical GitHub `blob` URL, `raw` URL, `Source SHA-256` (16-char), and a link to `SYNC_MANIFEST.md`.
- `SYNC_MANIFEST.md` and `sync_manifest.json` publish a single deterministic `bundle_tree_sha256` fingerprint across all synced sources.

> **Browser-Mode Scope**: Gemini Web, Gems, and NotebookLM run in **single-context 5-lens advisory mode** (`Key 1` and isolated `Key 2` subagents = `NOT_RUN`). Pair with local/CI `grounding_check.py` before granting `GROUNDED -- TWO-KEY GO`. At the end of each review, `00_TRIP_SITTER_GEM_INSTRUCTIONS.md` prompts Gemini to emit a ready-to-run `telemetry_ledger.py --append-run --environment gemini-web` command so browser reviews stream into your linked Google Sheet too.

### Setup Steps
1. Download [`gemini-sync/`](https://github.com/JimKrider/trip-sitter/tree/main/gemini-sync) from GitHub, or download the `trip-sitter-gemini-sync` `.zip` artifact attached to the latest green run in [Key 1 CI](https://github.com/JimKrider/trip-sitter/actions/workflows/trip-sitter-ci.yml) (which also bundles standalone `sync_gemini_bundle.py`).
2. Upload the `.md` files into a **Gemini Gem**, **NotebookLM** notebook, or a **Google Drive** folder connected to Gemini.
3. Paste [`00_TRIP_SITTER_GEM_INSTRUCTIONS.md`](https://github.com/JimKrider/trip-sitter/blob/main/gemini-sync/00_TRIP_SITTER_GEM_INSTRUCTIONS.md) into the Gem's system instructions.

### How to Check Whether Your Copy Is Out of Sync
- **Inside Gemini / NotebookLM**: Ask Gemini for the `Bundle Tree SHA-256` in its attached `SYNC_MANIFEST.md` and compare it with the live `bundle_tree_sha256` at https://raw.githubusercontent.com/JimKrider/trip-sitter/main/gemini-sync/sync_manifest.json.
- **From any terminal** (using the `sync_gemini_bundle.py` bundled in the CI zip, or from a local clone):

```bash
python3 sync_gemini_bundle.py --check-remote --bundle-dir /path/to/gemini-sync
```

If any upstream `.md` file changed on GitHub `main`, `--check-remote` prints `SYNC: OUT_OF_SYNC` along with the exact stale filenames, local vs. remote SHA-256 digests, and direct GitHub URLs.

---

## 2. Gemini CLI Extension

Trip Sitter ships native Gemini CLI extension files at the repository root:

- `gemini-extension.json` — Extension manifest (`v0.3.0`) pointing to `GEMINI.md`
- `GEMINI.md` — Compact persistent Two-Key Grounding + Key 1 AST categorization context
- `skills/` — Progressive on-demand skills (`SKILL.md <= 8,192 B`)
- `commands/*.toml` — Native `/trip-check`, `/trip-brief`, `/trip-draft`, `/trip-resolve`, `/trip-build`, `/trip-drift`, and `/trip-map` slash commands (with automatic telemetry logging via `--log-run` / `telemetry_ledger.py`)

```bash
# Install directly from GitHub:
gemini extensions install https://github.com/JimKrider/trip-sitter

# Pull upstream updates later:
gemini extensions update trip-sitter
```

---

## 3. Contributor Workflow (Zero-Drift CI Enforcement)

Whenever you edit any file under `agents/`, `skills/`, `resources/standards/`, `docs/ARCHITECTURE.md`, or `GEMINI.md`, regenerate and verify `.agents/skills/` and `gemini-sync/` before opening a PR:

```bash
python3 scripts/sync_gemini_bundle.py --build --verify
```

Key 1 CI runs `python3 scripts/sync_gemini_bundle.py --verify` on every push and PR to `main` so `gemini-sync/` never silently drifts from canonical source files.
