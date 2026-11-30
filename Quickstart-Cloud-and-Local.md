# Quickstart: Cloud Remote Projects & Local Installs

Trip Sitter uses a **dual-manifest layout** (`plugin.json` + `.agents/skills.json` + `.agents/agents.json`) so the exact same GitHub repository works in both Cloud Remote Projects and local workstations without duplicating files.

## 1. Antigravity Cloud / Remote Projects

1. Open your Remote Project in the Antigravity App or at `antigravity.google.com`.
2. Navigate to **Project Settings > Resources > Add Resource > GitHub**.
3. Attach **`JimKrider/trip-sitter`** alongside your working repository.
4. Start a new remote conversation — all 7 `/trip-*` commands and 8 subagents auto-discover immediately.

*(In Antigravity CLI with `--remote-agent`, run `/projects` -> select project -> **Edit** -> **GitHub** -> add `JimKrider/trip-sitter` -> `Ctrl+S`.)*

## 2. Local Antigravity CLI & App

```bash
agy plugin install https://github.com/JimKrider/trip-sitter
```

Or clone and symlink locally for active plugin development:

```bash
git clone https://github.com/JimKrider/trip-sitter.git
ln -s "$(pwd)/trip-sitter" ~/.gemini/config/plugins/trip-sitter
```

## 3. Excluding Untracked Runtime Files (`.tripsitterignore`)

If your documentation cites runtime-generated state or cursor files that are intentionally excluded from Git, add a `.tripsitterignore` file at your repository root (one glob pattern per line):

```text
# Untracked runtime state files
workspace/staging/*
tmp/*.json
```

Alternatively, pass repeatable `--ignore-glob "<pattern>"` flags directly to `scripts/grounding_check.py --audit-doc`.

## 4. Recommended Workflow Sequence

1. `/trip-brief` — Stress-test a raw idea (`QUANT`, `OPS`, `DOCS`, `PARADOX`) -> `concepts_brief.md`
2. `/trip-draft` — Draft a standards-compliant spec -> `design_spec.md`
3. `/trip-check design_spec.md` — Run Key 1 + 5 blind channels (`quick`, `full`, `quorum`, or `--only quant,proof`) -> `trip_check_report.md`
4. `/trip-resolve` — Remediate blockers and seal a SHA-256 block into `GROUNDING_LEDGER.md`
5. `/trip-build` — Execute the approved plan in `0%` file-overlap isolated Git worktrees
6. `/trip-drift` — Audit checked-in docs and manifests against live code
