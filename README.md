# GEMINI.md

The canonical global rules for Gemini CLI sessions, versioned. This repo is the
only source of truth for `~/.gemini/GEMINI.md`. OpenCode loads the same file
via `~/.config/opencode/AGENTS.md` (a symlink to it).

## Roles

- `GEMINI.md` — the Artisan-MTS mandate that loads in every Gemini session.
- `CHANGELOG.md` — what changed and when.
- `archive/` — dated full snapshots of device-specific forks
  (`GEMINI.<device>-<YYYY-MM-DD>.md`). Created on the first device whose copy
  deviates hard enough to need a whole file of its own. The common case stays
  one canonical `GEMINI.md` — don't fork it for a paragraph.

## Device wiring

```bash
# each device once:
gh repo clone stussysenik/GEMINI.md ~/Desktop/gemini-md
ln -sf ~/Desktop/gemini-md/GEMINI.md ~/.gemini/GEMINI.md   # the load path

# update to the latest rules:
git -C ~/Desktop/gemini-md pull
```

`~/.config/opencode/AGENTS.md` keeps symlinking to `~/.gemini/GEMINI.md`, so
OpenCode rides the same file with no extra wiring.

This machine (seniks-MacBook-Air) was rewired on 2026-11-15:
`~/.gemini/GEMINI.md` now symlinks into this clone.

## Change protocol

Owner-controlled. Propose, quote the exact diff, wait for yes, edit, commit.
Every rule change is a commit here — an uncommitted change is stale, not
saved. Project `GEMINI.md`/`AGENTS.md` files outrank this one; they hold only
project deltas and say so in their headers.

## Status — seeded 2026-11-15

Seeded byte-for-byte from the long-running `~/.gemini/GEMINI.md` (6,829 bytes,
dated 2026-08-05) that has been loading on seniks-MacBook-Air since August.
Content carried as-is; known omissions vs the sibling bases
(`stussysenik/opencode-setup`, `stussysenik/CLAUDE.md`) are listed in the
CHANGELOG and await owner-gated diffs.

Predecessor: `stussysenik/AGENTS.md` (April 2026 ancestor, archival).
`~/.gemini/DESIGN.md` remains the global design doc; GEMINI.md §0 still points
at it.

## Lineage & archive policy (2026-11-15)

- **Keep every copy.** Nothing is deleted. Any version that ever loaded, or any
  pre-merge root replaced by a merge, is preserved as a whole dated file in
  `archive/`, named `<ROOT>.<device>-<YYYY-MM-DD>.md`
  (e.g. `GEMINI.seniks-MacBook-Air-2026-11-15.md`).
- **The root file is the frontier.** It is always the most recent maintained
  version for this lineage — the one the wiring loads. Frontiers move forward;
  `archive/` never does.
- **Provenance is deterministic.** Any merged or adapted section carries a
  grep-able source tag on its heading line: `← <repo> §<section>` (ported
  unchanged) or `↔ <repo> §<section>` (adapted). Original sections carry no
  tag. A legend at the top of the file defines the tags; nothing is
  "inspired by" — every borrowed rule names its source. `grep -E '^## .* [←↔] '`
  lists every borrowed rule and where it came from.
- **Merges are owner-gated and snapshot-first.** Propose → quote the diff →
  yes → snapshot the pre-merge root into `archive/` → edit → commit. A merge
  never erases the lineages it draws from; each lineage keeps loading for its
  own harness until the owner rewires it.
