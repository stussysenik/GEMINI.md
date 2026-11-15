# Changelog

## 2026-11-15 — v1.1.0

- Added the lineage & archive policy to README (keep every copy; root file =
  lineage frontier; deterministic `←`/`↔` source tags for merged sections;
  merges are owner-gated and snapshot-first). No mandate content changed.

## 2026-11-15 — v1.0.0

- Seeded `GEMINI.md` from the working `~/.gemini/GEMINI.md` (6,829 bytes,
  dated 2026-08-05), byte-for-byte. No content edits.
- Added README (roles, device wiring, change protocol, status) and the
  `archive/` convention for dated device forks
  (`archive/GEMINI.<device>-<YYYY-MM-DD>.md`).
- Rewired seniks-MacBook-Air: `~/.gemini/GEMINI.md` is now a symlink to the
  clone at `~/Desktop/gemini-md/GEMINI.md`. OpenCode's
  `~/.config/opencode/AGENTS.md` symlink unchanged; it now resolves through
  the repo.
- Known omissions vs the sibling bases (owner-gated, not yet merged): skill
  gate + rung ladder + announce line, JOURNAL.md gate, delivery gate
  (numbered PASS/FAIL verdict), docs four-role model, blast-radius ladder +
  tripwires, search restraint / Context7-first order, mocks-first UI
  convention (`docs/mocks/<date>-<slug>/`), banned prose, Maestro E2E hint,
  database-MCP propose-never-install rule.
- Token budget disagreement stands for now: ~150–200k here vs the 200k hard
  ceiling in the Claude files.
