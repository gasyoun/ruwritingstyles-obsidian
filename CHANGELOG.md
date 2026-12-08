_Created: 08-12-2026 · Last updated: 08-12-2026_

# Changelog — ruwritingstyles-obsidian

All notable changes to this repository. Versions follow `manifest.json`; releases are bare `x.y.z` tags.

## [Unreleased]

### Fixed

- **Tier-2 audit diff no longer OOMs on long notes** — `diffLines` built an unbounded O(n·m) LCS table; a
  16 000-line note measured 2.28 GB RSS and a 3.1 s blocking pass (renderer crash territory). Diffs above
  `LCS_CELL_LIMIT` now use a prefix/suffix-trimmed coarse hunk that keeps accept-all/accept-none exact
  (16 000 lines: 1 ms, 38 MB). Rebuilds `main.js`.
- **In-place apply no longer overwrites edits made during a Council run** — the revision was written back
  over the note from the snapshot POSTed at command time, silently discarding anything typed during the (up to
  ~15 min) run. The note's live text is now compared with the submitted text first; on mismatch the revision
  goes to the sibling note and a Notice explains why.
- Bug-hunt report: [BUGHUNT-FINDINGS-ruwritingstyles-obsidian-08.12.2026.md](https://github.com/gasyoun/ruwritingstyles-obsidian/blob/main/BUGHUNT-FINDINGS-ruwritingstyles-obsidian-08.12.2026.md)
  — 2 HIGH fixed, 5 MEDIUM + 4 LOW reported (first-mention quick-fix placed on headings, two orphaned journal
  profiles, WS token in the query string, CodeMirror lockstep invariant drift, per-keystroke URL validation).

_Dr. Mārcis Gasūns_
