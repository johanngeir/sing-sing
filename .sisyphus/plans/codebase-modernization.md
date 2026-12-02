# Codebase Modernization Plan — Sing Sing

**Created**: 2026-02-08
**Status**: Planning
**Goal**: Transform a working 1835-line vanilla JS monolith into a modular, testable, type-safe codebase — without breaking what works.

---

## Guiding Principles

1. **Never break what ships.** Every phase ends with a working app.
2. **TypeScript first.** Most evaluated libraries (zod, neverthrow, remeda, ts-pattern) only deliver full value with TS. Migrate before adopting.
3. **Extract before you add.** Don't bolt libraries onto a monolith. Extract modules first, then enhance them.
4. **Incremental.** Every task is a standalone commit. No big-bang rewrites.
5. **Test what you extract.** Each new module gets tests immediately.

---

## Phase 0 — Cleanup (1 session, ~30 min)
> Remove dead weight before building new things.

| # | Task | Priority | Effort | Status |
|---|------|----------|--------|--------|
| 0.1 | Fix service worker cache list (stale filenames, missing scores) | P0 | 15 min | ☐ |
| 0.2 | Remove unused deps: opensheetmusicdisplay, osmd-audio-player | P0 | 5 min | ☐ |
| 0.3 | Remove vestigial `state.instrument` (L256, unused) | P0 | 5 min | ☐ |
| 0.4 | Run `npm audit` and update deps if needed | P1 | 10 min | ☐ |

**Done when**: `npm run build` succeeds, SW caches correct files, no unused deps.

---

## Phase 1 — Module Extraction (2-3 sessions, ~4 hours)
> Break the monolith. Each extraction is one commit with zero behavior change.

| # | Task | Extract From | Extract To | Priority | Effort | Status |
|---|------|-------------|-----------|----------|--------|--------|
| 1.1 | Extract MusicXML parser | main.js L295-490 | `src/parser/musicxml.js` | P0 | 45 min | ☐ |
| 1.2 | Extract instrument config | main.js L162-218 | `src/audio/instruments.js` | P1 | 15 min | ☐ |
| 1.3 | Extract audio engine | main.js L1300-1480 | `src/audio/engine.js` | P1 | 60 min | ☐ |
| 1.4 | Extract state + persistence | main.js L46-61, L253-281 | `src/state.js` | P1 | 30 min | ☐ |
| 1.5 | Extract voice logic | main.js L490-700 | `src/ui/voices.js` | P2 | 45 min | ☐ |
| 1.6 | Extract player controls | main.js L1480-1620 | `src/ui/player.js` | P2 | 45 min | ☐ |
| 1.7 | Extract settings modal | main.js L1700-1830 | `src/ui/settings.js` | P2 | 30 min | ☐ |
| 1.8 | Extract timeline | main.js L1100-1300 | `src/ui/timeline.js` | P3 | 30 min | ☐ |

**Target main.js after extraction**: ~200 lines (init, glue, event delegation).

**Done when**: Each module exports clean functions, main.js imports them, `npm run build` + manual smoke test passes.

### Extraction Protocol (for each module)
1. Copy functions to new file
2. Add named exports
3. Replace in main.js with imports
4. Verify: `npm run build`, open in browser, test affected feature
5. Commit

---

## Phase 2 — TypeScript Migration (2 sessions, ~3 hours)
> Vite supports TS natively. Incremental migration via `allowJs: true`.

| # | Task | Priority | Effort | Status |
|---|------|----------|--------|--------|
| 2.1 | Add `tsconfig.json` with `allowJs: true`, `strict: false` | P0 | 15 min | ☐ |
| 2.2 | Define core types: `Voice`, `Score`, `ParsedNote`, `TimelineEvent`, `AppState` | P0 | 30 min | ☐ |
| 2.3 | Migrate `src/parser/musicxml.js` → `.ts` (first module, most value) | P0 | 45 min | ☐ |
| 2.4 | Migrate `src/audio/instruments.js` → `.ts` | P1 | 15 min | ☐ |
| 2.5 | Migrate `src/audio/engine.js` → `.ts` | P1 | 30 min | ☐ |
| 2.6 | Migrate `src/state.js` → `.ts` | P1 | 20 min | ☐ |
| 2.7 | Migrate remaining UI modules → `.ts` | P2 | 45 min | ☐ |
| 2.8 | Migrate `src/main.js` → `src/main.ts` | P2 | 30 min | ☐ |
| 2.9 | Enable `strict: true` in tsconfig, fix all errors | P2 | 60 min | ☐ |

**Done when**: All `.js` → `.ts`, `strict: true`, zero type errors, `npm run build` succeeds.

---

## Phase 3 — Testing (parallel with Phase 2, ongoing)
> vitest is already installed. Just write tests.

| # | Task | Priority | Effort | Status |
|---|------|----------|--------|--------|
| 3.1 | Write parser tests: parse SATB, TTBB, handle ties/chords/grace notes | P0 | 60 min | ☐ |
| 3.2 | Write state tests: localStorage round-trip, init defaults, reset | P1 | 30 min | ☐ |
| 3.3 | Write audio engine tests: schedule building, tempo changes | P1 | 45 min | ☐ |
| 3.4 | Write voice detection tests: chord splitting, median analysis | P1 | 30 min | ☐ |
| 3.5 | Add test CI (GitHub Actions or pre-commit hook) | P2 | 15 min | ☐ |
| 3.6 | Achieve >60% coverage on extracted modules | P2 | ongoing | ☐ |

**Done when**: `npm test` runs real tests, parser has >80% coverage.

---

## Phase 4 — Library Adoption (after TS migration)
> NOW these libraries deliver full value.

### 4A. zod — Schema Validation (P1, Low effort after TS)

| # | Task | Target | Status |
|---|------|--------|--------|
| 4A.1 | Install zod | - | ☐ |
| 4A.2 | Define `ScoreSchema` for parsed MusicXML output | parser/musicxml.ts | ☐ |
| 4A.3 | Define `UserPrefsSchema` for localStorage data | state.ts | ☐ |
| 4A.4 | Validate fetch response before parsing | main.ts | ☐ |
| 4A.5 | Replace ad-hoc Number.isFinite/null checks with schema parse | parser/musicxml.ts | ☐ |

**Value**: Runtime validation at boundaries + inferred types = single source of truth.

### 4B. neverthrow — Result Types (P2, Medium effort)

| # | Task | Target | Status |
|---|------|--------|--------|
| 4B.1 | Install neverthrow | - | ☐ |
| 4B.2 | Wrap `parseMusicXML()` → `Result<ParsedScore, ParseError>` | parser/musicxml.ts | ☐ |
| 4B.3 | Wrap `fetch` call → `Result<string, NetworkError>` | main.ts | ☐ |
| 4B.4 | Wrap `localStorage` reads → `Result<UserPrefs, StorageError>` | state.ts | ☐ |
| 4B.5 | Update UI code to handle Result instead of try/catch | ui/*.ts | ☐ |

**Value**: Explicit error paths, no more swallowed errors, compiler-enforced handling.

### 4C. remeda — Utility Functions (P3, Low effort, optional)

| # | Task | Target | Status |
|---|------|--------|--------|
| 4C.1 | Install remeda | - | ☐ |
| 4C.2 | Replace complex map/filter/sort chains with pipe() | parser/musicxml.ts | ☐ |
| 4C.3 | Replace voice grouping logic with groupBy/sortBy | ui/voices.ts | ☐ |
| 4C.4 | Replace timeline build chains | ui/timeline.ts | ☐ |

**Value**: Readable pipelines, better TS inference in chains. Low priority — native methods work fine.

### 4D. ts-pattern — Pattern Matching (P3, Low effort, optional)

| # | Task | Target | Status |
|---|------|--------|--------|
| 4D.1 | Install ts-pattern | - | ☐ |
| 4D.2 | Replace loopMode if/else chain with match() | ui/player.ts | ☐ |
| 4D.3 | Replace MusicXML tag dispatching with match() | parser/musicxml.ts | ☐ |
| 4D.4 | Replace voice rendering mode branch with match() | ui/voices.ts | ☐ |

**Value**: Exhaustive matching catches missing cases at compile time. Nice-to-have, not critical.

---

## Libraries Evaluated and Skipped

| Library | Reason Skipped |
|---------|---------------|
| tRPC | No API layer. Pure client-side PWA. |
| ky / ofetch | Single fetch() call. Not worth a dependency. |
| date-fns | No date handling in project. |
| jotai | React-specific. No framework here. |
| effect | Massive paradigm shift. Overkill for this project size. |
| zustand | Works without React, but adds complexity for a state object that already works. Reconsider if app grows significantly. |

---

## Recommended Execution Order

```
Phase 0 (cleanup)           ← START HERE
  ↓
Phase 1.1 (extract parser)  ← highest-value extraction
  ↓
Phase 3.1 (test parser)     ← test immediately after extraction
  ↓
Phase 1.2-1.4 (extract audio, instruments, state)
  ↓
Phase 2.1-2.3 (TS setup + migrate parser first)
  ↓
Phase 3.2-3.4 (tests for newly typed modules)
  ↓
Phase 1.5-1.8 (extract remaining UI modules)
  ↓
Phase 2.4-2.9 (complete TS migration)
  ↓
Phase 4A (zod) → 4B (neverthrow) → 4C (remeda) → 4D (ts-pattern)
```

---

## Risk Register

| Risk | Severity | Mitigation |
|------|----------|------------|
| Module extraction introduces subtle bugs | HIGH | Manual smoke test + vitest after each extraction |
| TS migration breaks Vite build | MEDIUM | `allowJs: true` ensures incremental migration |
| Tone.js types are incomplete/wrong | MEDIUM | Use `@types/tone` or declare ambient types |
| Code obfuscation interferes with debugging | LOW | Disable obfuscation in dev (already done via IS_DEV) |
| Scope creep — modernizing beyond what's needed | MEDIUM | Follow this plan. Don't add features during modernization. |

---

## Tracking

Progress tracked via:
1. This document (update Status columns as work completes)
2. Git commits (one per task, message format: `phase/task: description`)
3. In-session todo list (for active work)

**Estimated total effort**: 12-16 hours across 6-8 sessions.
