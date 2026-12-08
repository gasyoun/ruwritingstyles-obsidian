_Created: 08-12-2026 · Last updated: 08-12-2026_

# Bug hunt — ruwritingstyles-obsidian (08.12.2026)

Nightly bug hunt (MG ruling 26-09-2026: one repo a night, auto-fix HIGH). Repo:
[gasyoun/ruwritingstyles-obsidian](https://github.com/gasyoun/ruwritingstyles-obsidian) — the Obsidian
community-plugin mirror of the RuWritingStyles engine (inline IAST transliteration lint + journal compliance
check + Tier-2 Council audit client). Base commit: `633fca7` (`origin/main`, "secret-gate: upgrade to canon
v1.11.0 (#37)").

**Elapsed:** ~7 min wall-clock from session start (≈03:00 MSK) through hunt, both HIGH fixes, tests, this report
and the PR.

**Tooling:** DeepSeek V4.1 Flash (`deepseek-flash`) worker lane in OpenCode, one claimed git worktree off
`origin/main` (`~/Documents/GitHub-worktrees/ruwritingstyles-obsidian/ruwritingstyles-obsidian-bughunt-96506`),
branch `bughunt-2026-12-08`. Not `main`'s working tree: no edits touched a shared tree.

## Scope

`src/` (2 317 lines: 5 lint modules, 2 Tier-2 modules, settings, UI extension, main), `test/` (1 230 lines),
`.github/workflows/`, `package.json` / `tsconfig.json` / `esbuild.config.mjs`, plus the committed bundle
`main.js`. Vendored code, lockfiles and JSON data giants are out of scope. Every finding below was produced
by running code (probe scripts against the repo's own modules + the repo's suite), never by reading alone.

## Ranked findings

| # | Sev | Where | Status |
|---|---|---|---|
| H-1 | HIGH (crash) | `src/tier2/audit-core.ts` `diffLines` | **fixed in this PR** |
| H-2 | HIGH (data loss) | `src/tier2/audit.ts` `applyToNote` | **fixed in this PR** |
| M-1 | MEDIUM | `src/lint/locate.ts` first-mention relacer | reported |
| M-2 | MEDIUM | `src/assets.ts` journal registry | reported |
| M-3 | MEDIUM (security) | `src/tier2/audit-core.ts` `wsUrl` | reported |
| M-4 | MEDIUM | `package.json` CodeMirror invariant | reported |
| M-5 | MEDIUM (UX/writes) | `src/settings.ts` engine-URL field | reported |
| L-1 | LOW | `src/main.ts` `relintAll` | reported |
| L-2 | LOW | `src/tier2/audit.ts` no-op ternary | reported |
| L-3 | LOW | `src/assets.ts` `JOURNAL_IDS` | reported |
| L-4 | LOW | `src/tier2/audit-core.ts` `validateRunDetails` | reported |

### H-1 — `diffLines` allocates an O(n·m) LCS table: a book-length note OOMs the renderer (FIXED)

[src/tier2/audit-core.ts#L254](https://github.com/gasyoun/ruwritingstyles-obsidian/blob/main/src/tier2/audit-core.ts#L254)
built a `(n+1)×(m+1)` number table for every audit-result diff, with no size guard. The audit modal is opened
on whatever note the user ran the Council on — for this estate that includes monograph chapters.

Live measurement (probe importing the module directly, before the fix):

```
n=500:  5ms    rss=32MB   hunks=51
n=1000: 17ms   rss=45MB   hunks=101
n=2000: 55ms   rss=95MB   hunks=201
n=4000: 235ms  rss=192MB  hunks=401
n=8000: 1056ms rss=609MB  hunks=801
n=16000: 3104ms rss=2280MB hunks=1601
```

2.28 GB and a 3.1 s synchronous block on a 16 000-line note — in Electron that is a frozen UI followed by an
`Out of memory` renderer crash, i.e. the findings modal never opens and the run's result is unreachable.

Fix: `LCS_CELL_LIMIT = 16_000_000`
([audit-core.ts#L219](https://github.com/gasyoun/ruwritingstyles-obsidian/blob/main/src/tier2/audit-core.ts#L219))
plus a `coarseDiff` fallback
([audit-core.ts#L224](https://github.com/gasyoun/ruwritingstyles-obsidian/blob/main/src/tier2/audit-core.ts#L224))
that trims the common prefix/suffix in O(n) and emits the middle as one change hunk, dispatched from
[audit-core.ts#L251](https://github.com/gasyoun/ruwritingstyles-obsidian/blob/main/src/tier2/audit-core.ts#L251).
Exact per-hunk diffs survive up to ≈4 000×4 000 lines (measured 235 ms / 192 MB); beyond that the diff stays
loss-free (accept-all ⇒ revised, accept-none ⇒ original) but coarser. After the fix, same probe:

```
exact-path n=2000:  61ms  rss=81MB  hunks=201  all=true none=true
coarse-path n=16000: 1ms  rss=83MB  hunks=1    all=true none=true
identical-16k:       1ms  hunks=0
```

Regression tests: `test/audit.test.ts` — the coarse-fallback test fails on the old algorithm (which returns one
change hunk per edited run — 401 of them at 4 000 lines) and passes now; the below-cap test pins that small
notes still get exact per-change hunks.

### H-2 — in-place apply writes a stale snapshot over the live note: edits made during the run are lost (FIXED)

[src/tier2/audit.ts#L290](https://github.com/gasyoun/ruwritingstyles-obsidian/blob/main/src/tier2/audit.ts#L290)
`applyToNote` called `vault.modify(file, revised)` unconditionally. Both paths into it — "Применить выбранные"
(reconstruction from `details.original_text`) and "Применить к заметке (полностью)" (`details.revised_text`) —
write text derived from the snapshot POSTed to `/runs/execute`, while the poll loop may run up to
`MAX_POLL_ATTEMPTS × POLL_INTERVAL_MS` = 300 × 3 s ≈ 15 min. Obsidian autosaves the whole time, so every edit
made during the Council run is silently overwritten by an older document. Only the file-recovery plugin could
rescue it, and nothing warned the user.

Reduction (run): `reconstruct(diffLines(submitted, revised), …)` is a pure function of the submitted snapshot —
it can never contain a line the user added after submission. Confirmed by the property probe below: the
accepted text is exactly `revised`/`submitted`-shaped, with no path for live content.

Fix: an EOL-insensitive `sameDocument`
([audit-core.ts#L328](https://github.com/gasyoun/ruwritingstyles-obsidian/blob/main/src/tier2/audit-core.ts#L328))
guard at
[audit.ts#L296-308](https://github.com/gasyoun/ruwritingstyles-obsidian/blob/main/src/tier2/audit.ts#L296):
when the note no longer matches the submitted text, the revision is written to the sibling note instead and a
Notice says why. When the engine returned no `original_text` there is no baseline to compare against, so the
previous behaviour is kept. Unit test: `sameDocument ignores line endings, detects real edits`.

### M-1 — first-mention highlight and quick-fix land on a heading, not the flagged prose mention

[src/lint/locate.ts#L34-43](https://github.com/gasyoun/ruwritingstyles-obsidian/blob/main/src/lint/locate.ts#L34):
the linter deliberately excludes headings from first-mention detection
([translit.ts#L146](https://github.com/gasyoun/ruwritingstyles-obsidian/blob/main/src/lint/translit.ts#L146),
`isHeading → continue`), but `locateFinding` re-scans the raw text from offset 0 and takes the first Cyrillic
word that inflects the term — including a heading. Probe:

```
--- headingThenProse: findings=missing_iast_on_first_mention@p002
   -> line 1 "# Сутра как жанр" heading=true fix=" (sūtra)"
   quick-fixed doc: "# Сутра (sūtra) как жанр"      ← heading mutated
--- proseOnly: (same finding, correct anchor)
   -> line 3 "Сутра — это краткое изречение." heading=false fix=" (sūtra)"
```

Consequence: the "Вставить IAST" quick-fix inserts a parenthetical into a heading (changing document
structure), and the wavy underline points at the table of contents rather than the prose. MEDIUM: reversible,
but it edits the note in the wrong place.

### M-2 — two of the five journal profiles are unreachable dead data

[src/assets.ts#L17-21](https://github.com/gasyoun/ruwritingstyles-obsidian/blob/main/src/assets.ts#L17) wires
`vya`, `ppv`, `vestnik-spbu`. `src/assets/journals/iyakf.json` (1 965 B, full ИЛИ РАН profile) and
`src/assets/journals/vostok-oriens.json` (1 355 B, Восток/Oriens) are committed, valid, and imported by
nothing (`grep -rn "iyakf\|vostok-oriens" src/` returns only the JSON files themselves), so esbuild
tree-shakes them out of `main.js` and no user can select them. Either the registry is missing two entries or
the assets are vestigial; the assets.ts comment ("synced from the engine's knowledge/") suggests registry
drift.

### M-3 — API token travels in the WebSocket query string

[src/tier2/audit-core.ts#L184](https://github.com/gasyoun/ruwritingstyles-obsidian/blob/main/src/tier2/audit-core.ts#L184)
appends `?token=…` to `ws://…/ws/{id}`. Justified in the comment (Electron WebSockets cannot set headers) and
the engine accepts it, but query strings are the first thing reverse proxies, uvicorn/nginx access logs and
crash reports record. The token is a local-engine secret, so this is MEDIUM, not HIGH: no committed secret, no
external exposure proven. A first-party fix would be a subprotocol or a short-lived trace ticket.

### M-4 — the documented CodeMirror lockstep invariant is no longer true

[package.json#L21](https://github.com/gasyoun/ruwritingstyles-obsidian/blob/main/package.json#L21) states the
hard rule: keep `@codemirror/state|view|lint` in lockstep with the installed `obsidian`'s exact peers, because
Obsidian provides them at runtime. Live state:

```
node_modules/obsidian/package.json (1.16.0) peerDependencies:
  @codemirror/state: 6.7.6      @codemirror/view: 6.43.13
npm ls @codemirror/view:
  obsidian@1.16.0 → @codemirror/view@6.44.2 deduped      ← overrides force a newer copy into the host's slot
```

The comment also still names obsidian 1.13.1 / lint 6.9.0 / view 6.38.6. No runtime break was demonstrated —
every `@codemirror/*` is `external` in the bundle and the plugin only uses stable APIs (`linter`,
`forEachDiagnostic`, `lintKeymap`, `keymap`, `updateListener`) — but the override now silently defeats the
guard the comment describes, and no tool will report the drift. Fix is a decision (re-pin view to 6.43.13 vs
relax the comment), i.e. a human call, not a mechanical edit.

### M-5 — engine-URL field validates on every keystroke

[src/settings.ts#L70-79](https://github.com/gasyoun/ruwritingstyles-obsidian/blob/main/src/settings.ts#L70):
`onChange` fires per character. Typing `http://127.0.0.1:8000` from empty passes through ~8 invalid states,
each raising a `Notice` and each calling `saveSettings()` (a `data.json` write). The rejected text also stays
in the field while the stored value silently reverts to the default — the user sees one thing and gets another.
Should validate on blur/`onClose`, not per keystroke.

### L-1 — status bar refreshed before the async re-lint lands

[src/main.ts#L167-173](https://github.com/gasyoun/ruwritingstyles-obsidian/blob/main/src/main.ts#L167):
`relintAll` calls `forceLinting(cm)` (schedules a debounced/async lint) and immediately `refreshStatus()`,
which counts the *old* diagnostics. Counts converge only when the linter dispatches and the `updateListener`
fires — visible lag after toggling a check.

### L-2 — no-op ternary in the command callback

[src/tier2/audit.ts#L98](https://github.com/gasyoun/ruwritingstyles-obsidian/blob/main/src/tier2/audit.ts#L98):
`ctx instanceof MarkdownView ? ctx.file : ctx.file ?? null` — both branches read `ctx.file`; the type check
buys nothing and misleads the reader into thinking two shapes are handled.

### L-3 — `JOURNAL_IDS` exported and never consumed

[src/assets.ts#L24](https://github.com/gasyoun/ruwritingstyles-obsidian/blob/main/src/assets.ts#L24) — the
settings tab builds its dropdown from `Object.entries(JOURNALS)` directly. Dead export (same family as M-2).

### L-4 — `validateRunDetails` validates `status` but not the payload fields

[src/tier2/audit-core.ts#L88-97](https://github.com/gasyoun/ruwritingstyles-obsidian/blob/main/src/tier2/audit-core.ts#L88):
`revised_text`/`original_text`/`council`/`verification` are accepted untyped, and
[main.ts#L99](https://github.com/gasyoun/ruwritingstyles-obsidian/blob/main/src/main.ts#L99) drops the promise
(`void runCouncilAudit(…)`) with no `.catch`. A conforming-but-odd engine response (`revised_text: {}`) would
surface as an unhandled rejection in the console instead of a Notice.

## Verified green (checks actually run)

- **Test suite: 62/62 pass** (`npm test`, Node 26.14.0) — the 59 pre-existing parity/journal/locate/audit tests
  plus 3 new ones. No pre-existing test was weakened or skipped.
- **Build: clean** (`npm run build` = `tsc -noEmit -skipLibCheck` under `strict` + production esbuild).
- **Committed bundle was in sync before this PR**: on a clean worktree at `633fca7`, `npm ci` + rebuild
  produced a `main.js` byte-identical to the committed one (`diff` exit 0), so users were not running stale
  code. `main.js` is rebuilt in this PR because `src/` changed (63 539 → 64 914 B).
- **Diff/reconstruct property holds** over 12 shapes (simple, insert, delete, CRLF, CRLF↔LF mixed, no trailing
  newline, empty original, empty revised, duplicate lines, full reorder, Cyrillic, trailing blank): accept-all
  ⇒ revised, accept-none ⇒ original in every case.
- **Linter is crash-free** on 11 adversarial inputs: empty, only-fence, unclosed fence, BOM, CRLF, nested
  fence markers, `#Heading` without a space, `<!-- rws: … -->`, Devanagari-only, NFC/NFD pairs, orphan matra.
- **No committed secrets**: pattern scan for `api_key|secret|token|password|bearer = "<12+ chars>"` over the
  tree (excluding `node_modules`/lockfile) returned nothing, and `git log --all -S"sk-"` returned nothing.
- **CSS wiring complete**: every `rws-*` class used in `src/` (`rws-statusbar`, `rws-diff-list`,
  `rws-diff-hunk`, `rws-diff-pre`, `rws-diff-del`, `rws-diff-add`) exists in `styles.css`.
- **Version surfaces aligned**: `manifest.json` 0.1.0 = `package.json` 0.1.0; `versions.json` maps `0.1.0` →
  minApp `1.4.0` = `manifest.minAppVersion`; git tag `0.1.0` and release `0.1.0` both exist.

## Residuals

- The merged fixes reach BRAT/community-directory users only at the next bare tag (`0.1.1`); this PR does not
  bump the version or cut a release.
- M-1…M-5 / L-1…L-4 are report-only by ruling; M-4 needs a human pin decision, not a code edit.
- No HIGH credential/infra finding was found, so no GTD `@DO` row was minted for one; the recurring MEDIUM set
  is tracked by the dated GTD row linked to this report.

## Method

Read-only static pass over the code paths, then executable probes: the pure modules (`audit-core.ts`,
`translit.ts`, `locate.ts`, `journal.ts`, `segment.ts`) were imported directly with Node 26's native TypeScript
stripping and driven with synthetic inputs; the Obsidian-bound orchestration (`audit.ts`, `settings.ts`,
`main.ts`) was verified by `tsc` plus a source-level trace of the failing path, since it needs a live vault.
No file under any `stenogrammy/` path was read, referenced or exported.

_Dr. Mārcis Gasūns_
