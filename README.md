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
