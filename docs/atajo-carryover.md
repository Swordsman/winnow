# atajo: what carries over from winnow

Status: inventory for Joe's review, 2026-12-04. Nothing has been moved or changed.
Covers the spec, every script, the tests, the data, the open TODO items, the
findings, the process, and everything outside this repo that depends on winnow.

## atajo's premises (from the 2026-12-04 agent-web session)

| # | Premise |
|---|---|
| A1 | When we control the generator, the LLM writes only the deconstructed form; the text the user sees is rendered from it by code. No extraction of assistant text, nothing to check for fidelity. |
| A2 | User messages (text we don't generate) are decoded by Jev plus code into the same form. No LLM extractor. |
| A3 | A conversation is a code file compiled incrementally: message 1 alone, each later message against the compiled state, never against earlier raw text. Unknown names in message 1 are imports. |
| A4 | Needs graph (problem-solving navigation): Need tuple, moves, terminal outcomes, expected and proposed paths, a frontier of open Needs. |
| A5 | Raw text stays the source; the compiled state is a cache, rebuilt from source when it conflicts. |
| A6 | Jev translates language into values with single-step closed questions; code does all the reasoning. |
| A7 | Context selection is a dependency and scope walk in code; scope and shadowing replace superseding judgments. |

Legend: **carry** as is, **adapt** (keep the idea, change the form), **decide**
(a real choice for Joe), **drop**.

## 1. Spec concepts

| Winnow element | Verdict | Why |
|---|---|---|
| Event-sourced log; graph = replay(log); any prefix is a valid earlier state; snapshot = compaction (§7) | carry | This is incremental compilation's storage: one delta per message. |
| s-expressions + `sexpr.py` (zero dependencies) | carry | Lighter than JSON; one-shot runs show models write it, with repair. |
| Delta ops: add, update, supersede, merge, del, term (§7) | carry | |
| Meta header: version, `:log-id`, `:receives`, `:profile`, `:semantic-rep` | carry | `:receives` is A3's imports. |
| Annotations `:src :by :status :strength :time :modal :neg` (§3) | carry | |
| `:conf` | adapt | Means "faithfully captures speaker meaning". On assistant-authored nodes it is 1 by construction (A1). On Jev-decoded user nodes it is Jev's probability, which fits naturally. |
| Seven content frames: claim, def, question, decision, constraint, action, artifact (§2) | carry | They hold the Need fields (question, constraints, inputs). |
| A Need unit (A4) | **decide** | Winnow has none. Either a ninth frame `need`, which breaks "closed at eight", or a convention: a central action or question plus edges and open relations (`produces`, `done-when`, `assigned-to`). The convention keeps winnow's closed sets. |
| Eight edges (§5) | carry | |
| Expected paths (A4) | **decide** | Expressible as todo actions chained by `depends`. But `depends` means prerequisite, and planned order is weaker ("then" isn't "needs"). Either accept the conflation or add an ordering relation as an open relation. A new edge would break the closed set. |
| Statuses per frame (§2) | carry | They map onto the framework's terminal outcomes. return(result): done or answered. suspend(wake_when): blocked plus `depends` on an assumed claim; basis wakes it when the claim turns live. recurse: everything else. return(routed) has no status; see Route below. |
| Route (hand off to whoever has it) | adapt | Weak in winnow: `:by` or an `assigned-to` relation. |
| Failures `(fails THING KIND)`, seven kinds, trouble view (§4) | carry | The framework's Revise move, missing or wrong field. The kinds roughly map to which field was wrong. |
| Suppositions, conditionals, basis view (holds / pending / undermined) | carry | The framework's own Connections section calls this the evidence graph inside Verify. |
| Partial resolution patterns A and B (§9) | carry | The framework's recursion: partial answers, with the residual as a refining Need. |
| Term registry, aliases, `:canon`, `:sig`, kebab ids (§4) | carry | The compiler's symbol table. A3 name resolution runs on it. |
| Normalization rules R1–R14 (§6) | adapt | The mechanical ones (R1, R3, R5, R7, R8, R12, R13, R14) become code. R10 (drop rhetoric) and R11 (drop restatements) conflict with A1; see tension T1. |
| Signal policy: "noise never gets extracted" (§9) | **decide** | Opposite of A1 for assistant messages: everything shown must be in the structure. Keep it for user decoding only, where the raw text remains the source. |
| Stance as first-class, "verdict outranks summary" (§9) | carry | A good Jev atom for user messages: adopt, reject, defer or suspect, as a Choice. |
| "Unsure? keep it with low confidence rather than drop" | carry | For Jev decoding. |
| Graduation principle: scalars are map, structure is territory; no per-node relevance scores (§6, §10.4) | carry | Constrains A6: Jev probabilities stay map-side (`:conf`, code thresholds), never relevance scores in the graph. |
| Equivalence test: replayed graphs isomorphic modulo ids (§6) | carry | Tests whether two runs authored the same structure. |
| Tiers: fire, hot, warm, cold; demotion invariant; cooling profiles; promotion P1–P3 (§10) | adapt | The pruning that the frontier needs, since abandoned Needs cool. In winnow the digest feeds the extractor; in atajo it feeds the replier and Jev's decoding. |
| Push / pull / handshake verifier: procedural first, cheap model only on lexical miss (§10) | carry | Already atajo's loop: push = the reply's structure touches nodes; pull = decoding the user message; Jev is the "cheap inference model". |
| Resolution ladder, rung 5 honest miss: an unresolvable reference becomes an open question to the human (§10.5) | carry | Load-bearing. Never fabricate a referent. |
| Side-effect state: registry, profile, live hard constraints, always resident (§10.6) | adapt | This is global scope. A7 generalizes it: a constraint `about` a Need is scoped to that Need. |
| Goals: complete, balanced, lean (§9) | **decide** | Meaningful for extraction; unclear for authoring under A1. Probably importer-only. |
| Trigger cadence; bulk ingestion checkpointed per document (§9) | adapt | Cadence is per message by construction. Bulk ingestion still matters: a pasted document inside a user message is neither user-authored nor ours. **Gap:** atajo needs a path for pastes (one-shot extraction, or chunked Jev). |
| Two-stage extractor, normalizer prompt, checker, the haiku rule (§9) | drop from the live path | A1 and A2 remove the extractor. Keep them for the importer (section 6). |
| One-shot handoff: spec plus whole conversation, then check plus fix pass | carry as the importer | "Batch is a special case": compiling old conversations into atajo. |
| Representation-mode seam (registry-v0.1, UEL later) | carry | |
| Hash ids, `merge`, mega-replay, global KB at rung 4, canon anchors (§12, docs/hash-ids.md) | carry | Cross-session work is cross-file linking. |
| Polysemy, sense-qualified terms (`tap/faucet`) | carry | Still open: the ENI proposals and the canon-map ruling (section 5). |
| Reach telemetry sidecar; profile learning loop, update rule unspecified | carry | |
| Query layer; concepts, stale and hashes views | carry | |
| USG bridge (§12) | carry as a note | |

## 2. Tensions to resolve before atajo's spec

- **T1. Lossy canonical form vs rendering.** Winnow nodes are canonical
  propositions: rhetoric is unwrapped, restatements are dropped, wording is lost.
  A1 renders the visible reply from the structure, so the structure must hold
  everything shown, wording included. Likely answer: two layers per node, a
  proposition for reasoning plus a text literal for rendering, with code blocks,
  tables and other prose held as literal nodes. This is the largest change from
  winnow.
- **T2. Closed sets vs the Needs graph.** Need units and planned order either
  enter as conventions over open relations, keeping eight frames and eight edges,
  or as new frames and edges.
- **T3. Whom the digest serves.** Winnow's digest is built for an extractor
  writing deltas. atajo's consumers are the replier and Jev, so the tier
  rendering and the resolution ladder need re-checking against those consumers.
- **T4. Decoding quality is the bottleneck.** With A1, every error in the state
  comes from Jev-decoded user messages or pastes. The atoms run (agent-web
  `notes/jev-atoms.md`) showed what single-step decoding can and can't do today.

## 3. Code

| Script | Lines | Verdict | Notes |
|---|---|---|---|
| `sexpr.py` | 92 | carry | |
| `replay.py` | 577 | carry, then adapt to the new frames, edges and literals | |
| `check.py` | — | carry | Becomes the validator for LLM-authored deltas, the first step of validate-and-repair. |
| `render.py` | 593 | **rewrite** | Becomes the display renderer (A1). Today it turns propositions into mechanical English; atajo must assemble the model's own text literals in order, with formatting. `--speak` (no ids or symbols) is the TTS mode to keep. |
| `frontier.py`, `digest.py` | 120+ | carry, adapt | Frontier = open Needs. |
| `basis.py`, `trouble.py` | 328 + 321 | carry | |
| `query.py` | 115 | carry | |
| `merge.py`, `mega-replay.py`, `term-table.py` | 313 + 226 + 72 | carry | term-table has no tests (TODO). |
| `split.py`, `cbtdag/arc-split/` (`detect_arcs.py`, `cut_corpus.py`, fixtures) | 196 + 424 | **decide** | Arcs come back as connected Needs and, per Joe, the "same subject" signal. Keep it as prior art, or carry it. |
| `winnow.py` orchestrator | 1536 | salvage | The live loop changes completely. Worth salvaging: `Resolver` (ladder rungs 0–5, sense-qualified matching), the reach telemetry writer, and the normalizer's procedural enforcement. The backends and the extractor loop become the importer, if kept. |
| `wno.py` front door | 71 | adapt | New name and command. |
| `fold.py`, `mega-fold.py` shims | 88 + — | drop | Don't bring the retired word into a new project. |
| `ds`, `ds-guide.md` | 2154 + 152 | move | Provider tooling; belongs with the plugin's provider library, not atajo core. |
| `canon-map.json` (63), `junk-terms.json` (90) | — | carry with the global KB | Data built by mega-fold. |
| `dist/winnow-v0.2.aimpack` | — | drop | Rebuild for atajo. |
| `tests/` (17 files) | ~3.3k | carry with their modules | Rewrite where frames or literals change. |

## 4. Corpora, findings, designs

| Item | Verdict | Notes |
|---|---|---|
| §11 demo corpus, `demo-deltas.wno`, metrics and noise ledger | carry | The noise ledger flips meaning under A1 for assistant text. |
| `transcripts/` | carry | Test corpora. |
| `runs/comparison-notes.md`, findings 1–13 | carry as authoring lessons | "Prompt version, not model, caused term explosion and edge collapse"; flash's frame-diversity failures; off-spec statuses. These apply directly to prompting an LLM to write structure. |
| `sessions/kimi-k3-frontend-design.md` | carry | Already adopted the compiler thesis, "winnow as compiler from NL instructions to structured work orders". Also: **L0 raw archive = source of truth** (A5); the handoff table (graph → cbtdag); the dispatch gate's three queries (open questions, proposed decisions, **actions lacking acceptance criteria** = Needs missing an acceptance test); reconciliation as deltas. |
| `sessions/eni-winnow-design-verbatim-20260719.md` | carry the open proposals | Polysemy, universal foundation. |
| `docs/hash-ids.md` | carry | |
| `claims/` (13 files plus designs) | history | Stay in winnow; carry only conclusions already in the spec or CHANGELOG. |

## 5. Open TODO items

| Item | Verdict |
|---|---|
| Side-payload variant: "the responding frontier model emits .wno ops alongside its reply" (Next up, ENI section) | superseded by A1, which goes further: ops only, text rendered. Carry its companion lesson: keep the lightweight model's role recognition-only (c29), which is Jev's role in A2. |
| Winnow front-end WO-0 validation (K3 design) | carry as atajo's downstream (Needs → work orders → cbtdag). |
| ENI proposals: canonical-form reduction, universal foundation, polysemy | carry; still need Joe's ruling. |
| Polysemy ruling on two canon-map entries | carry with the global KB. |
| Mega-fold follow-ons (c)–(f) | carry with the global KB. |
| Extractor premise guidance; extractor prompt rewording; neutral-wording changes | drop for the live path (no extractor); apply to the importer if kept. Neutral wording is plugin-wide and stays a plugin item. |
| DeepSeek doc audit; questions for Hermes | stay with winnow (history). |
| Profile learning loop; UEL mode; global KB construction | carry. |

## 6. The importer (legacy text into atajo)

Text atajo never generated still has to come in: old conversations, the 17+
winnow handoffs, pastes, other people's transcripts. Winnow's one-shot path
(spec plus conversation, then check plus fix pass) is that importer. **Decide:**
whether atajo reads `.wno` directly (backward compatible, every handoff stays
usable) or converts once.

## 7. Process (from winnow's CLAUDE.md)

| Item | Verdict |
|---|---|
| Staleness rule: state lives in git log, TODO.md, handoffs and claims; verify before acting; update at completion | carry |
| Boot sequence; `/task-ownership` claims | carry |
| TODO flips and CHANGELOG lines ride with the work | carry |
| "Write the remainder down while waiting" | carry |
| Session handoffs uploaded to Session Records, never committed | carry; decide the format (`.wno` or atajo's). |
| Vocabulary discipline: one meaning per word (the "fold" lesson) | carry, with a glossary from day one. Words at risk: need, move, path, frontier, scope, decode, render, compile. |
| `DEEPSEEK_API_KEY` env-only; live runs at max thinking; never set max_tokens low | carry (provider rules) |

## 8. Things outside this repo that depend on winnow

| Dependent | What it uses |
|---|---|
| plugin `scripts/winnow/` + `skills/winnow/` | full copy of code, spec and docs; re-copied on change |
| plugin `scripts/littlewing/` (`formats/winnow.py`, recorder, lsdb_sink, tests) | writes session records as `.wno` |
| plugin `skills/session-map/` (pipeline.py, stage2.py, paths.py) | builds winnow logs per compaction segment; runs check.py |
| plugin `skills/arc-agents/` | design notes reference session winnows on the want-ads board |
| plugin `scripts/hearthphoenix/bootstrap.py`, README, CLAUDE.md, plugin.json, marketplace.json | mentions and skill listing |
| Session Records doc | 17+ handoffs and 10 runs as `.wno.txt` |
| agent-web sim (`run_jev_units.py winnow_by_turn`, `wn_oneshot_pro.fixed.wno`) | reads winnow logs |

**Decide:** whether winnow stays as a maintained format beside atajo, or is
frozen (read-only, imported by atajo) once atajo replaces it.

## 9. Decisions for Joe, collected

1. A Need: a ninth frame, or a convention over open relations (T2)?
2. Planned order: `depends`, or a new ordering relation (T2)?
3. Two layers per node, proposition plus text literal, for rendering (T1)?
4. Signal policy: total capture for authored text, lossy for decoded text?
5. Goals (complete, balanced, lean): importer-only?
6. Arc-split: carry or leave as prior art?
7. `.wno` compatibility: read directly or convert once?
8. Winnow's future: maintained beside atajo, or frozen?
9. Repo: a new `atajo` repo (winnow archived with a pointer), or rename winnow?
10. Paste handling: one-shot extraction or chunked Jev?
