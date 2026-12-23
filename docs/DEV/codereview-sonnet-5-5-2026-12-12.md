# Codebase Review: concept-book

*Reviewer: Claude Sonnet 5.5, in an OpenSpec explore session. Review of the `main` branch at commit 19ddd5e.
Method: static read of the layout, API, roadmap docs, and a catalog-vs-disk consistency check. The app was not run.*

## Shape of the system

```
 graph.yaml (curated)            SPL workflow (LLM "flesh")
        |                                |
        v                                v
  concept_graph.py  ------>  spl3 run build_concept_book.spl
  (BFS, validate, vis.js)       (cache by domain+lvl+model+lang)
        |                                |
        +---------> public/domains/{id}/output/{lvl}.{lang}/{model}/html
                                         |
              catalog.json (flock'd) <---+
                     |
   Vite SPA (hash router) + iframe graph.html  <-- FastAPI :8200 (SSE)
                     |
              GitHub Pages (static; the API is local-only)
```

## Strengths

- **The bone/flesh split is a real architectural principle.** The LLM never touches structure, and structure can be rebuilt from cached content without a model call. The 2026-07-04 repair of 405 broken books without regenerating any prose shows it works.
- **The catalog and the disk agree.** 53 domains. Every book and concept file in `catalog.json` exists, and every domain has a `graph.yaml` and at least one book.
- **The variant keying is open.** Content is keyed on (model, level, language) as configuration, which makes Compare mode possible across any axis.
- **Writes to `catalog.json` go through one locked path** (`catalog_lock.py`), shared by the API and the batch scripts.
- **The static deploy is cheap and robust.** The API is needed only for generation.
- **The frontend is small and has no framework** (about 1.2k lines of JS).

## Weaknesses

1. **No tests.** `playwright` is installed but unused. The most important code is untested: `concept_graph.py` (1.5k lines), `tools.py` (917 lines), and the `catalog_svc` merge logic. The roadmap says bone should be QA'd with assertions, but there are no automated checks beyond one-off repair scripts.
2. **The generation API is unauthenticated and unvalidated.** `/api/generate` and `/api/compare` take `domain`, `target`, `level`, `language` and `model` from the query string, with CORS `allow_origins=["*"]`.
   - `domain_id` goes into a filesystem path with only `unquote`, so `../` can write outside `public/domains`.
   - Any web page visited while the API runs could trigger `claude_cli` runs that spend money.
   - The subprocess uses an argument list, so there is no shell injection. The path traversal and the cost exposure are real.
3. **Binary and state files are committed.** `.spl/*.db` (caches and memory) is tracked, so every run dirties the repo. 1,733 generated files under `public/domains` bloat `.git` (36M).
4. **The docs have drifted from the code.**
   - CLAUDE.md describes `output/{level}.{lang}/html/`. The executor writes `output/{level}.{lang}/{model}/html/`.
   - CLAUDE.md lists the default LLM as `claude_cli:claude-sonnet-4-6`. The executor defaults to `gemma4` and has its own model map.
   - `build_concept_book.spl` still defaults its target to `spectral_theorem` (acknowledged in the roadmap).
5. **Orphan and duplicate domains.** `college_physics_ch1` and `college_physics_ch2` exist on disk but not in the catalog, likely leftovers from the zero-padded `ch01` and `ch02` naming. Chapters 01 to 24 are also 24 separate domains, which may be better modeled as one domain with chapters.
6. **The graph viewer bridge is brittle.** `GraphViewer.js` uses `contentWindow.eval()` to reach script-scoped `RAW` and `nodeIndex` in `graph.html` and patches `handleSelect`. A template change silently breaks it. An explicit `postMessage` API, or a module the template exports, would be sturdier.
7. **The model map is duplicated.** `executor.py` hard-codes model IDs, `settings.py` has `CB_LLM`, and the batch scripts have their own. One ID (`claude-opus-4-8`) could not be verified. Configuration should come from one source.
8. **No generation queue.** SSE runs one subprocess per request, with no concurrency limit or job identity. Two clicks start two `spl3` processes that write the same catalog.

## Gaps against the roadmap

- **The `verifier` node field is in the schema but unused.** `verify_content` in `graph_lib.py` is a stub. Chemistry and physics content is falsifiable, unlike hanzi etymology, so the 24 physics chapters and the calculus and chemistry domains are exposed.
- **Nothing measures flesh quality.** Compare mode is human-in-the-loop only. There is no regression set, no rubric score, and no check that a section covers its node's `needs`.
- **No cross-domain links.** Concepts such as `vector` or `eigenpair` recur across linalg, mechanics and physics, but each domain is an island.
- **The second vertical is not extracted.** This is deliberate per the roadmap, but the seams are not yet recorded.
- **The learner has no state.** Notes exist, but there is no progress tracking, spaced review, or "what do I know" overlay on the graph.
- **The `zh` UI locale is still planned.** Content ships in `zh`, but the shell is English-only.

## Candidate features

```
  value to the product
     ^
     |  [D verifier        [C learner overlay
     |     pipeline]          (progress on graph)]
     |
     |  [B quality         [E cross-domain
     |     harness]           concept links]
     |
     |  [A API hardening
     |     + job queue]    <- cheap, protects spend
     +------------------------------------------> effort
```

| ID | Feature | Addresses | Notes |
|---|---|---|---|
| A | API hardening plus a generate job queue | Weaknesses 2, 7, 8 | Allow-list `domain`, `level`, `lang` and `model` against the catalog and a config map. Reject path traversal. Restrict CORS to dev origins. Add a job table with one worker per domain and idempotent resume. |
| B | Bone test harness | Weakness 1 | Pytest for `graph_lib`, `concept_graph`, `catalog_svc`. A deterministic book-audit script (TOC, links, symlinks vs catalog). A Playwright smoke test of the iframe bridge. |
| C | Learner progress overlay | Gap: learner state | Seen, shaky and mastered marks in localStorage, shown as colors on the vis.js graph. Suggest the next node whose prerequisites are all mastered. |
| D | Verifier pipeline for scientific domains | Gap: `verifier` unused | Unit and dimension checks for physics, formula validation for chemistry. Flag failed sections in the book and in Compare. Needs a decision on the first domain. |
| E | Cross-domain concept links | Gap: islands | A `same_as: other_domain/node` field on nodes and an "also appears in" panel. |

**Suggested order:** A, then B, then C. A and B are hygiene that makes later features safe. C is the user-visible feature that best uses the existing graph. D is the long-term differentiator for non-hanzi verticals.

## Open questions

1. Will the generation API ever be exposed beyond the author's own machine? That decides whether A is nice-to-have or urgent.
2. Over the next few months, is the priority polishing the Chinese vertical or standing up a credible second vertical such as chemistry? That points toward C or D.

## Next steps

No OpenSpec change has been created from this review. When a feature is chosen, capture it as a change in the `concept-book` graph-store.
