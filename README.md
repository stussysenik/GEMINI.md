# GEMINI.md

Versioned source repo for the global rules file that loads into every session.

**Reviewed 2026-11-27** · 2026-11-15 → 2026-11-15 · 3 commits

- **What it is** — Git home for the canonical `GEMINI.md`, its changelog, and dated snapshots of device-specific forks
- **Focus** — Keep one mandate authoritative across Gemini CLI and OpenCode on several machines
- **Learning outcome** — Wire a dotfile to a repo through symlinks and trace every borrowed rule to its origin
- **Innovation** — Merges are snapshot-first: the pre-merge root is archived whole before editing, so no lineage gets erased
- **Build** — one-day build, 3 commits

## Screenshots / evidence

No captured visual surface — a rules repo with no runtime UI

## Run

```bash
gh repo clone stussysenik/GEMINI.md ~/Desktop/gemini-md
ln -sf ~/Desktop/gemini-md/GEMINI.md ~/.gemini/GEMINI.md
git -C ~/Desktop/gemini-md pull
```

## Details

Project `GEMINI.md` / `AGENTS.md` files outrank this file; borrowed sections carry `←` or `↔` source tags on their headings
