# atajo: what carries over from winnow

Status: inventory for Joe's review, 2026-12-04. Nothing has been moved or changed.

**Superseded for atajo's own design by the atajo repo** (docs/premises.md,
concepts.md, decisions.md; built 2026-12-04, pending push to Swordsman/atajo).
Joe: atajo is a new project; winnow conversion and winnow's future are not now.
This file stays as winnow-side history.
Covers the spec, every script, the tests, the data, the open TODO items, the
findings, the process, and everything outside this repo that depends on winnow.

## atajo's premises (from the 2026-12-04 agent-web session)

| # | Premise | Source |
|---|---|---|
| A1 | When we control the generator, the LLM writes only the deconstructed form; the text the user sees is rendered from it by code. No extraction of assistant text; the text can't drift from the structure. | Joe |
| A2 | User messages (text we don't generate) are decoded by Jev plus code. No separate LLM extractor; the replier's own reading, made in the call it's already making, is kept as a second opinion (decision 12). Jev can't write, so a decoded user node is the user's own text plus Jev-typed values (frame, stance, links), not a canonical proposition. | Joe; the consequence is mine |
| A3 | A conversation is a code file compiled incrementally: message 1 alone, each later message against the compiled state, never against earlier raw text. | Joe |
| A4 | Needs graph (problem-solving navigation): Need tuple, moves, terminal outcomes, expected and proposed paths, a frontier of open Needs. | Joe |
| A5 | Raw text stays the source; the compiled state is a cache, rebuilt from source when it conflicts. Unknown names in message 1 are imports. | my proposal (also the K3 design's L0 archive) |
| A6 | Jev translates language into values with single-step closed questions; code does all the reasoning. | Joe |
| A7 | Context selection is a dependency and scope walk in code; scope and shadowing replace superseding judgments. | my proposal; to be tested, not ruled on (Joe); test in TODO.md |

Legend: **carry** as is, **adapt** (keep the idea, change the form), **decide**
(a real choice for Joe), **deferred** (Joe chose to decide later), **drop**. Every verdict is my recommendation, not a
decision. Rows resting on A5 fall with it if Joe rejects it; rows resting on A7
fall if its test fails (TODO.md).

## 1. Spec concepts

| Winnow element | Verdict | Why |
|---|---|---|
| Event-sourced log; graph = replay(log); any prefix is a valid earlier state; snapshot = compaction (§7) | carry | This is incremental compilation's storage: one delta per message. |
| s-expressions + `sexpr.py` (zero dependencies) | carry | Lighter than JSON; one-shot runs show models write it, with repair. |
| Delta ops: add, update, supersede, merge, del, term (§7) | carry | |
| Meta header: version, `:log-id`, `:receives`, `:profile`, `:semantic-rep` | carry | `:receives` is A5's imports. |
| Annotations `:src :by :status :strength :time :modal :neg` (§3) | carry | |
| `:conf` | adapt | Means "faithfully captures speaker meaning". On assistant-authored nodes the text is the structure, so it is 1 for the text; whether the frame type is right is a separate question (T5). On Jev-decoded user nodes it is Jev's probability for the typing, which fits naturally. |
| Seven content frames: claim, def, question, decision, constraint, action, artifact (§2) | carry | They hold the Need fields (question, constraints, inputs). |
| A Need unit (A4) | **decide** (decision 1) | Winnow has none. Either a ninth frame `need`, which breaks "closed at eight", or a convention: a central action or question plus edges and open relations (`produces`, `done-when`, `assigned-to`). The convention keeps winnow's closed sets; section 2b makes it a library macro. |
| Eight edges (§5) | adapt | Four become trit-pair links (2b): `depends` (every premise needed) is support links under the default AND gate; `motivates` (one reason enough) is support links under an OR gate; `supports` and `contradicts` (evidence that never cascades) wait on decisions 15 and 16. `answers`, `refines`, `supersedes` and `about` carry. |
| Expected paths (A4) | **decide** (decision 2) | Expressible as todo actions chained by `depends`. But `depends` means prerequisite, and planned order is weaker ("then" isn't "needs"). Either accept the conflation or add an ordering relation as an open relation. A new edge would break the closed set. Section 2b replaces `depends` with support links, and order isn't support, so the ordering relation is the consistent choice. |
| Statuses per frame (§2) | carry | They map onto the framework's terminal outcomes. return(result): done or answered. suspend(wake_when): blocked plus `depends` on an assumed claim; when the claim turns live, basis reads the action as holding, and code must then flip it from blocked and surface it (nothing does that today; in 2b, `wake_when` is a subscription that propagation fires). recurse: everything else. return(routed) has no status; see Route below. |
| Route (hand off to whoever has it) | adapt | Weak in winnow: `:by` or an `assigned-to` relation. |
| Failures `(fails THING KIND)`, seven kinds, trouble view (§4) | carry | Overlaps the framework's Revise move (a Need field missing or wrong). Four kinds map to fields: false-belief and outdated-state (inputs wrong), miscommunication (question wrong), omission (field missing). Three don't: instruction-violation, tool-failure and regression are execution failures, which the framework handles as a failed Verify. |
| Suppositions, conditionals, basis view (holds / pending / undermined) | carry | Matches what the framework's Connections section calls the evidence graph inside Verify (what supports or refutes each claim). |
| Partial resolution patterns A and B (§9) | carry | The framework's recursion: partial answers, with the residual as a refining Need. |
| Term registry, aliases, `:canon`, `:sig`, kebab ids (§4) | carry | The compiler's symbol table. A3 name resolution runs on it. |
| Normalization rules R1–R14 (§6) | adapt | Under A1 the author writes canonical form directly, so the rules become checks in code on what it wrote (alias lookup, slot order, ids, sigs, the `fails` shape, conditional arity), and the judgment parts (nearest term, nearest kind) become the author's job. R10 (drop rhetoric) and R11 (drop restatements) conflict with A1; see tension T1. |
| Signal policy: "noise never gets extracted" (§9) | **decide** (decision 4) | Opposite of A1 for assistant messages: everything shown must be in the structure. For user messages it survives as typing: a filler unit gets typed as filler and stays out of the graph, while the raw text keeps it. |
| Stance as first-class, "verdict outranks summary" (§9) | carry | A good Jev atom for user messages: adopt, reject, defer or suspect, as a Choice. |
| "Unsure? keep it with low confidence rather than drop" | carry | For Jev decoding. |
| Graduation principle: scalars are map, structure is territory; no per-node relevance scores (§6, §10.4) | carry | Constrains A6: Jev probabilities stay map-side (`:conf`, code thresholds), never relevance scores in the graph. |
| Equivalence test: replayed graphs isomorphic modulo ids (§6) | adapt | Tests whether two runs authored the same structure. With text literals in nodes (T1), compare propositions, frames and edges only; wording will differ. |
| Tiers: fire, hot, warm, cold; demotion invariant; cooling profiles; promotion P1–P3 (§10) | carry | The pruning that the frontier needs, since abandoned Needs cool. Under A1 the replier is also the author of the structure, so the digest's job is largely winnow's own: the registry and node ids to write against (see T3). |
| Push / pull / handshake verifier: procedural first, cheap model only on lexical miss (§10) | carry | Matches atajo's loop: push = the reply's structure touches nodes; pull = decoding the user message; Jev is the "cheap inference model". |
| Resolution ladder, rung 5 honest miss: an unresolvable reference becomes an open question to the human (§10.5) | carry | Load-bearing. Never fabricate a referent. |
| Side-effect state: registry, profile, live hard constraints, always resident (§10.6) | adapt | This is global scope. A7 generalizes it: a constraint `about` a Need is scoped to that Need. |
| Goals: complete, balanced, lean (§9) | **decide** (decision 5) | Meaningful for extraction; unclear for authoring under A1. Probably importer-only. |
| Trigger cadence; bulk ingestion checkpointed per document (§9) | adapt | Cadence is per message by construction. Bulk ingestion still matters: a pasted document inside a user message is neither user-authored nor ours. **Gap:** atajo needs a path for pastes; deferred (decision 10, TODO.md). |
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
- **T3. The digest serves two jobs at once.** Under A1 the replier writes
  deltas, so it needs what winnow's extractor needed: the registry and the node
  ids it may update or supersede. It also needs the selected context to answer
  well, which is the selection problem (A7). Winnow's digest does the first.
  Whether one rendering serves both, or the context is the digest plus the
  dependency walk's results, has to be settled (decision 11: three options,
  measured in the A7 run).
- **T4. Decoding user messages is the weakest link.** It's the only place where
  structure is inferred rather than authored. The atoms run (agent-web
  `notes/jev-atoms.md`) showed what single-step decoding can and can't do today.
  Pastes have no path yet (deferred, decision 10). One option eases it a lot:
  the replier reads the user's message before answering, so its deltas also
  type and link that message (supersede an old rule, answer a question). That
  rides on a call already being made, so it isn't a separate extractor. Joe
  ruled yes (decision 12): Jev's reading drives pre-reply selection, the
  replier's is a second opinion, both are kept, and a clash is a judgment
  conflict.
- **T5. The quality of authored structure.** A1 removes drift between text and
  structure, but not bad structure. The authoring model can pick the wrong
  frame, skip edges, or put a whole reply in one node; all of it renders fine
  and checks fine. Winnow's findings show the same failure in extractors (flash
  wrote only questions and claims). Needs prompt guidance plus checks in code,
  for example flagging nodes whose text mixes frames, or a reply with no edges
  to anything it answers.

## 2b. Design direction from the 2026-12-04 discussion (Joe)

- **Recovered intent: homoiconic logs.** Winnow was meant to be runnable: the
  s-expression log as a small, token-cheap Lisp-like language, optionally
  compiled (to Hy, for example) as needed, with the s-expression source kept as
  the master copy. No winnow document states this (checked: spec, README,
  sessions, claims). atajo should state it in its spec.
- **Links as Belnap values.** Each incoming link carries two bits: "acts as a
  foundation for this" and "counters this". 1 = foundation, not counter;
  −1 = counter, not foundation; 0 = no statement; ± = both. Code stores the
  bits, never a number (IEEE −0 == 0 would silently equate ± with 0). (Superseded by
  the trit pairs below, where "established neither" has its own value.) This
  replaces `depends`, `motivates`, `supports` and `contradicts`. Open: whether
  non-foundational evidence (winnow's non-cascading `supports`) needs its own
  value (decided: yes, decision 16).
- **Extended (Joe, same day): each bit becomes a balanced trit.** A link is a
  pair `(support counter)`. Each axis is a Kleene truth value of one
  proposition ("X is a foundation of Y", "X counters Y"): +1 established yes,
  −1 established no, 0 not established. That's nine values, plus a state that is not
  a value: **no link (∅)**, which is not `(0 0)` (Joe). `(0 0)` means "we are
  actively tracking this, and have no evidence yet" (Joe); ∅ is no link at all. The difference
  is structural, not a value: by the graduation principle, whether an edge
  exists is territory (§6: two extractors either both emit an edge or they
  don't). It changes evaluation: a `(0 0)` input to an AND caps its support at
  0, while ∅ isn't an input at all. It changes what to do next: ∅ means nothing is
  watching this pair; `(0 0)` is a watch, an open item on the frontier that
  updates when evidence arrives (a later message, a check, a judge). Creating
  one spends attention, so dropping it is an explicit act, recorded on the link
  as "dropped" (see "A 0 is an open question" below): "stopped tracking", not
  "ruled out", and not silently ∅. A 0 on one axis is the same thing
  for that axis: `(+ 0)` is established support with the counter axis
  still watched.
  And it is the framework's Revise table: ∅ is "missing", a −1 or a counter is
  "wrong", `(0 0)` is present but unsettled. Jev landing in its unsure band
  produces no evidence, so the link stays `(0 0)`; the attempt is provenance. Per axis, −1 is established: support −1 means X is not a
  foundation of Y. `(- -)` is "shown to have no bearing"
  (see below). Notes from my
  analysis (corrected after Joe's review):
  - **Reading the nine states (Joe's reading, then revised together).**
    - `(+ -)`, `(- +)`: resolved bearing, clean support or clean counter.
    - `(- -)`: resolved, shown to have no bearing. A legitimate negative result
      (Joe's original reason for trits: knowing when something is ruled out).
      It differs from ∅ ("never considered") and stops re-asking. An earlier
      draft called it an anomaly; that was wrong.
    - `(+ +)`: the notable state. From one judge, usually a granularity problem:
      X or Y holds two things (winnow R2, one proposition per node), so the
      remedy is to decompose. From two judges, each settling one axis, a
      disagreement to investigate through each judgment's `:by` (two judges on
      the same axis is a judgment conflict instead; see below).
    - `(0 0)`: a bookmark, an active watch with no evidence yet.
    - A single 0 is a lean, and an open axis leans to −1: something that
      supports rarely also counters, and "not a foundation" suggests no bearing
      rather than a counter. So `(+ 0)` leans to `(+ -)`, `(0 +)` to `(- +)`,
      and `(- 0)` and `(0 -)` weakly to `(- -)`. Caveat: this assumes most
      tracked pairs turn out unrelated. If links are created only when bearing
      is already suspected, the odds shift toward bearing, so the lean rule is
      a setting tied to the link-creation policy, not a law.
    - Acting now or later is priority, a separate thing from the state. It can
      come from the tiers: a glut or bookmark on a fire or hot node is now,
      on a warm or cold node later.
    ```python
    def implied(s, c):            # an open axis leans to "not"
        return (s if s else -1, c if c else -1) if (s or c) else (0, 0)
    def kind(s, c):
        if (s, c) == (1, 1):   return "glut"      # split the node, or axes from different judges
        if (s, c) == (-1, -1): return "no-bearing"
        if s == c == 0:        return "bookmark"
        if 0 in (s, c):        return "lean"
        return "resolved"
    ```
    **∅ is a presumed `(- -)`; an explicit `(- -)` is the verified form**
    (Joe, 2026-12-04). This is the closed-world assumption, kept defeasible.
    It unifies the states: every pair is presumed −1 on both axes; a 0
    suspends the presumption and opens a question; ±1 is evidence. Notes:
    - Same value, different standing: new evidence overturning a presumption
      is just learning; overturning an explicit `(- -)` is a revision worth
      recording (a judge was wrong, or something changed).
    - Acting on the presumption is where it fails: pruning an unlinked turn
      from context is exactly a selection miss when the link was never
      considered. The safeguards are winnow's honest miss and reach telemetry;
      a turn found needed with no link is a closed-world failure, and the fix
      is to link it.
    - An explicit `(- -)` on a declared gate input means the declared
      structure was wrong: the framework's "remove false dependencies" leaf.
    - The −1 presumption is the base rate over all pairs. Tracked links are
      selected because a bearing was suspected, so within them the prior
      shifts; the lean rule above stays a setting.
    **A 0 is an open question about bearing** (Joe's question, 2026-12-04).
    The link is the question, so no separate question node is needed; the
    frontier lists open link axes next to open question nodes. Every 0 axis is
    a question, but not every question is a link ("what do we name it?").
    The question is addressed to evidence: who answers (Jev, the author, a
    check, the human) and when is routing and priority. Its lifecycle is
    winnow's question lifecycle: it closes by becoming ±1 (answered) or by being
    dropped. Dropped must be recorded on the link, not silently turned into ∅,
    or "we tried and gave up" reads as "never considered" and gets asked again.
    A dropped link evaluates like ∅ (presumed `(- -)`, not a gate input); the
    record only stops it being re-asked.
    A lean's implied value is an expectation, not an assumption, until
    something reasons from it. Gates evaluate the actual 0; if code ever uses
    the implied value, whatever rests on it reads pending, the way winnow's
    basis treats an assumed claim.
    A lean also says which question to ask next and what answer to expect: for
    `(+ 0)`, ask the counter axis and expect −1; a +1 makes it a glut.
  - **The logic is the same construction one level up.** Belnap's four values
    are the twist product of the booleans; these nine are the twist product of
    Kleene's three values (Kalman, Vakarelov). On −1 < 0 < +1: AND = (min of
    supports, max of counters); OR = (max of supports, min of counters); NOT
    swaps the axes. NOT is not unary minus: −(+1, 0) = (−1, 0) would turn
    "supports" into "established not a foundation", which is a different claim
    from "counters".
  - **Belnap is a projection:** map +1 to 1 and anything else to 0, per axis.
    Lossy; the ternary keeps what the projection drops.
  - **Jev:** a Noul probability maps to a trit with two thresholds (above hi
    gives +1, below lo gives −1, between gives 0), so the uncertainty band is
    stored as structure (graduation principle holds). The thresholds need
    fitting: the atoms run showed many moderate probabilities.
  - **Link values aren't selection relevance.** These axes describe how one node
    bears on another. A turn can be needed for a new message (it defines a term
    the message uses, say) with every link it has at `(- -)`. Ruling out
    foundations doesn't rule out turns.
  - **Disagreeing judges are a different thing from `(+ +)`.** `(+ +)` says X
    both supports and counters Y. The author saying +1 and Jev saying −1 on the
    same axis is a conflict between judgments, which one trit can't hold. Store
    each judgment with its `:by` and let the combining function decide and flag
    it (decision 17; a per-axis "both" value was considered there and
    eliminated).
  - **Notation:** `(+ -)`, `(0 +)` and so on, compact in s-expressions.
- **Base values are declared; everything else is computed (Joe, 2026-12-04).**
  Base values (assumptions, observations, judgments) are the only explicitly
  set `(x x)` values; every other
  value flows downhill through relationships and functions, recomputed when
  anything it rests on changes (eagerly, below), so a stale derived value
  can't exist inside the graph. Winnow already
  does this for basis labels ("a view, never logged"). The same family as truth
  maintenance systems (Doyle's JTMS 1979; de Kleer's ATMS 1986), evaluated like
  a spreadsheet. Notes from my analysis, revised after review:
  - **Declarations are their own nodes.** Assumptions, observations and judgments (including
    each judge's verdict on a link, with its `:by`) are base nodes; every other
    node is derived. No node is both, so "never assign a value to a derived
    node" holds by construction. Direct evidence about a derived node enters as
    a link, so "the reasoning says yes, the evidence says no" shows up as a glut
    instead of an overwrite.
  - **Staleness moves to the boundaries; it doesn't vanish.** At the leaves:
    propagation keeps derived values consistent with base values, not base
    values true. A base value is stale-proof only if everything it was judged
    from is fixed and recorded (a judgment on two immutable passages, with the
    judge's inputs hashed). Values about the world ("the tests pass") go out of
    date (winnow's `outdated-state`) and need a time and a re-check rule. A
    judgment made against the compiled state (A3: Jev decoding message n
    against what came before) read that state, so it records its read set
    like a render does; if a value it read later changes, the judgment is
    flagged and may be re-asked (a model call, so on demand, not eagerly);
    the change report lists what rests on a flagged judgment.
    At the exits, a render is just another derived value (Joe): record what it read,
    cache it, and mark it dirty when any of those parents changes. That's finer
    than a whole-graph version stamp (the K3 design's `graph_commit`): only
    renders whose own inputs changed go dirty. Two kinds of render:
    re-renderable ones (views, digests, a handoff doc we write) get
    regenerated when next read; consumed ones (a prompt already sent, a reply
    already shown, a decision someone made from it) can't be undone, so for
    them the dirty mark is a flag, for example "the answer at turn 40 rested on
    a decision you just reversed".
  - **Propagate on change, not on read, and report what changed (Joe).**
    When a base value changes, push the change downstream right away, so every
    query is a lookup. Then the propagation itself produces a change report:
    every node whose value actually changed, old → new, and the base change
    that caused it. Rules that keep this sound and small:
    - *One transaction per input.* A message may set several base values;
      propagate once, after all of them, and report the net diff (a value that
      flips and flips back isn't reported).
    - *Topological order.* Update a node only after all its changed parents,
      so no node is ever seen half-updated (FRP's glitch freedom). Inside a
      cycle, iterate to the fixpoint and report only the final values.
    - *Retractions re-ground cycles.* Iterating from the previous values
      instead of from `(0 0)` is only safe when information grows. When a
      change removes information (a value moves back toward 0, or flips), a
      loop can keep supporting itself after its real support is gone (the
      classic JTMS failure). So for such a change, reset each affected cycle
      (strongly connected component) to `(0 0)` and re-iterate it; acyclic
      parts just recompute.
    - *Early cutoff.* If a node recomputes to the same value, stop there: its
      children aren't touched and nothing below it is reported (as in Salsa
      and build systems).
    - *Eager for code, lazy for models.* Gate and function values are pure
      code and cheap, so they're pushed eagerly. Renders that cost a model
      call (a reply, an LLM summary) are only marked dirty and redone on read;
      the report lists them as dirty, and consumed ones as flags.
    - *Report transitions, not just values.* What the reader cares about is a
      change of kind: something became a glut (contradiction alert), a
      bookmark got evidence, a lean was resolved or reversed, a Need's
      acceptance test now passes or fails, a plan step became unblocked or
      blocked, a consumed render lost its basis.
    - *Watches are subscriptions.* A `(0 0)` bookmark already means "tell me
      when evidence arrives", and a suspended Need's `wake_when` is a
      condition on graph values: both become subscriptions that the
      propagation fires. The report is then filtered per subscriber (agent or
      user) instead of dumped whole.
    The report is derived (replaying the base deltas reproduces it), so it's
    an output, not a second source of truth; logging it is optional.
  - **The core rule: how a link's bearing combines with its
    source's standing** (settled in decisions 15 and 16). A refuted foundation withdraws its support; it doesn't
    counter. Winnow's basis rules become this rule, and the open question about
    non-foundational evidence (earlier in this section) is decided in 16. The
    rule must itself be knowledge-monotone (below): a source moving from 0 to
    refuted may move its contribution from 0 to −1 support, never back.
  - **Cycles are fine with knowledge-monotone functions.** Evaluation runs in
    the knowledge order, where each axis is a flat domain: 0 below −1 and +1.
    That's a finite pointed CPO, not a lattice, but iterating from `(0 0)` still
    reaches the least fixpoint: each axis changes at most once, so at most two
    rounds of change per node. Ungrounded loops stay 0 (Fitting). Any boolean
    function lifted by supervaluation (output defined only when every
    completion of the 0 inputs agrees) is knowledge-monotone, parity and
    "not the same" included, so no Datalog-style stratification is needed.
    Lifting by truth table costs 2^(open inputs); wide functions need closed
    forms (AND and OR have them: min and max). A function defined directly on
    trits can be checked for monotonicity by its truth table.
  - **Structure changes don't break this.** Adding a link adds a gate input and
    can move a value any way, but there is no stored state to go stale: the
    affected node is recomputed and propagation runs as for a value change. A
    removed link or a superseded definition can remove information, so it
    follows the retraction rule (re-ground the cycles it touches).
  - **Caching is allowed only keyed on its inputs:** the input values *and* the
    hashes of the function definitions used (definitions are supersedable
    nodes). A cache missing either key brings staleness back.
  - **The ATMS bonus.** Carry with each derived value the set of base
    declarations it rests on (ATMS calls them "assumptions"; here that word is
    the *assumed* role only); a glut then traces to the minimal sets of
    declarations that produce it ("nogoods"), which is "find out how this happened" done by
    code. Worst case exponential in the number of declarations, so compute it on
    demand (a glut or judgment conflict appears, a what-if or diagnosis asks)
    and for exported values (composition needs their basis ids), not for every
    value.
  - **What-if and explain (Joe).** Base values (node standings and link
    bearings alike) get a provenance: *assumed* (beliefs, a domain's axioms;
    retractable), *observed* (evidence; dated, re-checkable), or
    *hypothetical* (a "suppose" asked as a what-if query; lives only in an
    overlay, never in the committed graph, and never fires a consumed-render
    flag). A supposition made in the conversation itself is different: it's
    content, so it's a committed node, and what rests on it reads pending
    (winnow's suppositions and basis, section 1). The free
    variables are the open axes on base values: a `(0 0)` has two, a lean one.
    - *Latent factors are explicit.* An in-between node that isn't fully
      determined by its declared parents gets an explicit latent parent
      ("something else", a base value at `(0 0)`), as causal models do.
      Otherwise "derived" would silently claim the parents are the whole story.
    - *Evidence on a derived node enters as a link.* A node is either declared
      or derived, never both, so measuring an in-between node adds an observed
      node whose link bears on it; a mismatch with the computed value then
      shows up as a glut, natively, in either direction (decision 16).
    - *"Suppose Y = v" is two different questions* (Pearl's distinction).
      Intervening, do(Y = v): cut Y from its parents, set it, propagate
      downstream only; upstream doesn't move. That's a transaction in an
      overlay, and its change report is the answer. Observing, "suppose we saw
      Y = v": the explanation goes upstream first, which is abduction (next).
      Mixing them up gives wrong answers, so the query names which one.
    - *Abduction: "what could produce Z = v?"* Target only definite axes
      (wanting Z to stay 0 isn't monotone). Search partial assignments of the
      free axes in Z's ancestor cone (nothing outside it can matter) such that
      Z gets v and no new glut appears. Knowledge-monotone functions make
      partial assignments enough: if setting some axes yields v, every
      completion of the rest does too. So report the minimal explanations
      (by inclusion), each a short list of "these axes would have to be
      these", ranked by cost: an axis set with its lean is cheap, set against
      it is dear, a `(0 0)` axis is in between. The raw space is 3^n for n free
      axes in the cone. Doubt about structure fits as one more choice:
      alternative function definitions for a node. New links aren't proposed
      by default (∅ is presumed `(- -)`, and every pair is a candidate);
      only links someone has declared as candidates are searched.
    - *Diagnosis: conflict is a glut, not a failure.* The logic is
      paraconsistent, so contradicting evidence produces a glut, not "no
      solution". Diagnosis is the ATMS nogoods above, plus the minimal hitting
      sets of those nogoods: the smallest sets of declarations whose dropping
      clears every glut (Reiter; de Kleer and Williams' GDE). Observations are
      retractable too, at a higher cost, so "the measurement was wrong" is
      among the answers. Dropping declarations isn't the only response to a
      glut: splitting the node (two senses fused into one) stays available,
      and diagnosis should offer it alongside. Judgment conflicts (two
      judges, same axis) get diagnosed the same way, one level down: which
      judgment to retract, weighed by basis and channel.
    - *Bedrock: its own graph (Joe, 2026-12-04).* One true axiom, cogito.
      Beside it, pragmatic ones: maybe not necessarily true, but denying them
      leaves no toolset to reason with at all (logic and arithmetic,
      rationality, common sense as a faculty, the world is real, more exists
      than this moment). They are nodes in the **bedrock graph**, which every
      graph imports, pinned (decision 14), so all graphs share one set of ids
      and need no alignment. Named "bedrock" so the word "axiom" stays free
      for ordinary use (a domain's axioms are assumptions). Each is a base
      declaration, role *bedrock*, value `(+ -)`, with its basis in the
      provenance record: self-evident (cogito) or "denying it removes the
      toolset" (the rest).
      - *Membership test (Joe's wording):* would denying it leave no toolset
        to reason about anything at all? A specific common-sense fact
        ("water is wet") fails: it comes from a judge and is retractable like
        any judgment. The test keeps bedrock from accreting facts.
      - *Links out, never in.* A claim that rests on one specifically (an
        arithmetic step, an appeal to common sense) links to it. Nothing
        bears on a bedrock node: check refuses a support, counter or evidence
        link into one. A conversation that questions one gets an ordinary
        node about it (`about`), judged like any other.
      - *Never a candidate, never set.* Diagnosis removes bedrock nodes from
        nogoods before computing hitting sets; a what-if may not set them.
        Retracting logic would need logic to carry the retraction, and
        retracting any of the others removes the toolset the retraction
        would be judged with. A candidate always remains: every derivation
        of a glut also uses declared link bearings or declared values, which
        are retractable. The report still lists the bedrock nodes a nogood
        used, as a pointer ("this conflict runs through arithmetic": look at
        the arithmetic steps).
      - *Implicit rest is said once.* Everything rests on bedrock; that is
        stated by the import, not by a link from every node (fan-in noise
        on every graph). The code implements them (gates and fixpoint are
        logic and arithmetic; the log and raw archive, A5, are the past
        existing; the observed role means the world is real); the nodes name
        what the code presupposes, as s-expressions that drop into a model's
        context beside a graph like everything else.
      - *Updates:* adding one is a logged import update; replay reproduces
        old diagnoses at the old pin. Removing one (it was a fact after all)
        is logged the same way, and links that pointed at it are flagged to
        re-point at an ordinary node. Graphs pinned to different versions
        merge with an ordinary import conflict, flagged.
      - *Retraction cost of everything else:* hypotheticals are cheapest;
        observations cost more than assumptions (above); judgments are
        weighed by judge and channel (decision 17's ranking), not by role,
        since a judgment can be Jev's quick reading or Joe's ruling.
    - *What to measure next.* Any node, base or derived, whose value differs
      across the surviving explanations can be measured (GDE probes in-between
      points). Without probabilities, "splits the explanations most evenly" is
      a heuristic (explanations aren't equally likely); weigh it by
      measurement cost. This is how `(0 0)` bookmarks get ranked within a
      priority tier (the tiers decide now or later).
    - *Limits.* This says what's possible, not how likely; likelihoods need
      probabilities on base values (a Bayes net; maybe from Jev Scores), a
      separate design. Search is NP-hard in general; the ancestor cone keeps n
      small in the cases seen so far, though that's unmeasured. Brute force
      with propagation pruning first; a solver (answer set programming via
      clingo, or CP-SAT) only if a real graph needs it.
  - **How each declared thing was decided: a side store (Joe).** Auditability
    needs the full account (method, reasoning, URLs, who said it), but that's
    prose and would bloat the graph. Split by one rule:
    *what code reasons on lives in the graph; what only gets read on demand
    lives in the store.*
    - *Only declared things need records:* declared values and declared
      structure (why a link exists, why a gate uses this function). A derived
      value's account is the graph itself (its parents plus the function
      hash), so the store grows with what was declared, not with the graph.
    - *In the graph, per declared thing:* four short fields and a pointer.
      Role: assumed / observed / hypothetical / bedrock (how reasoning
      treats it; bedrock only in the bedrock graph, see "Bedrock" above).
      Basis: how the claim was established (stated, measured, test run,
      cited, judged; the record's source id says by whom, person or model).
      Channel: how it entered the graph (written by the replier, decoded by
      Jev, typed by hand, produced by a tool, imported).
      Basis and channel are separate because they fail separately: the user
      can be wrong, and Jev can misread a user who was right; diagnosis needs
      "misread" as its own candidate to retract. Time: when it was observed
      or adopted, not when it was recorded (re-check rules need that).
      Pointer: a short hash prefix into the store (as in `docs/hash-ids.md`). Diagnosis and
      staleness run on these fields alone. To stay light, the fields default
      per turn (a turn's declarations mostly share role, basis, channel and
      time) and items override only what differs; one record per turn can
      cover all its declarations, so most items carry just the pointer or
      inherit it.
    - *The store is s-expressions too (Joe).* Provenance records are forms in
      the same language as the graph, so the provenance file can be dropped in
      beside the graph's log (handed to an LLM together, or replayed
      together) and the result is still a valid, homoiconic log. That needs:
      record forms whose ids live in their own namespace, so they can't
      collide with graph ids; record forms that are inert at evaluation
      (data that pointers resolve to, never changing a value); and a graph
      that's valid without them (a pointer is an external reference until
      the store is present; the check that pointers resolve runs when it
      is). Records may sit anywhere in the combined file, before or after
      what points at them: they're inert, so pointers resolve after loading,
      not during replay. Record forms are part of the language spec, so the
      check knows them. Content hashes are taken over the canonical printed
      form (`sexpr.py`'s printer) with the id field left out, so the same
      record always gets the same id.
      Prose sits in string literals, as winnow's text literals already do.
    - *In the store:* everything else, as records named by content hash.
      Corrections are new records that supersede, never edits, so the trail
      holds. A person or model fetches a record only when the fields aren't
      enough to decide: someone asks "why", or a retraction needs judging.
    - *Records must outlive caches.* A Jev-judged value's record copies the
      question, criteria, answer, the resolved model version (not just the
      `jev-latest` alias), and the hash of the exact prompt plus the
      renderer version that built it. The cache file is disposable; the
      record isn't. The prompt itself is rebuilt by replaying the log to that
      turn; the hash shows whether the rebuild matches. A value decoded from a
      user message also points at its turn and span in the raw archive (A5;
      the K3 design's L0), which is the same kind of store. Prose is only
      needed for what a person decided off-record.
    - *Sources get ids from day one.* Every record names its source by id.
      When a source's reliability becomes a question ("this person was wrong
      before", "this page was retracted"), it's promoted to a graph node and
      its evidence links from it, mechanically, by that id; discrediting it
      then propagates. Its details stay in the store.
    - *Store contents are data, not instructions.* Records quote outside text,
      so when fetched into a model's context they go in as quoted data.
    - *Check:* every pointer resolves, and every declared
      thing has one, its own or its turn's. Hypothetical values point at a record of who supposed
      them and why. Imported legacy declarations (old `.wno` logs) get an
      explicit "unrecorded, imported" record instead of failing the check.
- **Many graphs, plugged together (Joe).** Graphs are modules: each has
  exports (the nodes it offers) and imports (names it needs from elsewhere;
  A5's "unknown names in message 1 are imports" is the first case). Winnow's
  hash ids, `merge`, mega-replay and global KB are the starting point.
  - *Two ways to combine.* **Import:** A uses B's exported values without
    copying B; inside A they're declared values with channel "imported" and a
    pointer to B's version. Each export carries a summary of its own
    provenance (role and basis of what it rests on) and its basis ids (the
    ids of B's base declarations behind it, not their content; the ATMS
    label), and comes only from B's committed state, never from an overlay.
    Basis ids are pointers, not content; a private graph can salt them,
    giving up dedupe against it.
    B's internals otherwise stay opaque, so abduction and diagnosis in A
    stop at the interface. **Merge:** union the graphs into
    one, aligned nodes identified (below); everything becomes searchable, at the cost of size. Import is the
    default; merge is for when the reasoning has to cross the boundary.
  - *Pinned, with live updates logged.* An import is pinned to a version of B,
    so A's replay stays reproducible. B's change report (above) is the
    update feed: A subscribes to its imports, and taking an update is itself
    a declared change in A's log (new version, new values), which then
    propagates in A with its own change report. Live behaviour without
    breaking replay. Early cutoff ends update chains: an update that changes
    no exported value sends nothing on.
  - *Alignment is the hard part, and it's the same logic.* Deciding that A's
    `x` and B's `y` are the same thing is a declared relation (not a support
    link) using the same pair values, here evidence for and against
    sameness: `(+ -)` same, `(- +)` different, `(0 0)` a candidate worth
    checking. A glut `(+ +)` is often polysemy, one name with two senses, so
    split it (winnow's sense-qualified terms, `tap/faucet`). If its two axes
    came from different judges, it's also a disagreement to investigate by
    `:by`; two judges clashing on the same axis is a judgment conflict
    instead. The alignment's value gates the flow: by
    default only a `(+ -)` alignment lets y's value reach x, so retracting an
    alignment retracts its consequences by ordinary propagation.
  - *Alignment never rewrites.* Ids are computed from each graph's own form;
    alignment is a relation over ids, so aligned nodes are identified, not
    destructively merged. Ids stay stable and a retracted alignment separates
    the nodes again. Aligning terms (the symbol table: `:canon`, canon-map)
    is a level below aligning claims and carries over to every claim that
    uses the term.
  - *Where alignments come from.* Identical content hashes are strong
    candidates, not automatic matches: "the tests pass" in two graphs is the
    same text about different tests. Only nodes whose referents are explicit
    align by hash alone; everything else is judged, which suits Jev (one
    question: "do these two describe the same thing?"), and every alignment
    gets a provenance record like any declaration. Alignments live in the
    importing graph, or in a bridge graph when many graphs share them.
  - *Conflicts are fine, and come in two kinds.* Under merge, an identified
    node's value is computed from both graphs' links, so opposing evidence
    shows as a glut, and diagnosis traces it down to each graph's
    declarations. Under import, A's own value for x and B's exported value
    for the aligned y are two judgments of one thing, so a clash on the same
    axis is a judgment conflict (flagged, each side's `:by` kept), not a
    glut; diagnosis stops at the imported values (their basis ids say where
    in B to look, if B can be opened). A whole graph can be a source node, so discrediting it propagates.
  - *Watch for double counting.* If A and B both rest on the same evidence,
    combining them must not count it twice. AND and OR are min and max, so
    they're immune (x AND x = x), but at-least-N counts the same evidence
    twice and parity flips on a duplicate. Content hashes only catch literal
    copies; the same observation recorded independently in A and B gets two
    different records. So "same evidence?" is an alignment question too,
    asked of evidence records. Under import A can't see what B's exports
    rest on except through their basis ids, which is what makes the check
    possible; gates that count dedupe by the aligned identity.
  - *Functions are namespaced, compared by truth table.* Two graphs can define
    `majority` differently; a call names its graph, and definitions of small
    arity with the same truth table are interchangeable (9^k rows: fine for
    small k, impractical for large).
  - *Conventions travel with exports.* Values only mean the same thing under
    the same conventions: the lean policy (which way an open axis leans), the
    ∅ presumption, the function library. An export states the conventions it
    was computed under; a mismatch is converted where a rule exists and
    flagged where not.
  - *Different kinds of graph plug together the same way.* A Need's
    acceptance test can be an imported node from an evidence graph; a plan
    graph imports what a knowledge graph exports. The want-ads board
    (arc-agents) is the registry: a graph's open imports and `(0 0)`
    bookmarks are its wants, its exports are its offers, and Jev matches
    them by alignment.
  - *Imported graphs are untrusted.* Evaluation is already pure and total, so
    a foreign graph can't run code, but a total function can still be huge,
    so imported definitions get size and step limits; its text is data.
  - *Cycles across graphs* (A imports B imports A) break the re-grounding
    rule: neither side can see the whole loop, so after a retraction the two
    pinned copies can keep supporting each other. Two fixes: evaluate each
    cyclic group merged (at least the loop's nodes), or, where a graph can't
    be opened, use the basis ids: each graph treats its imports as bases, so
    expand imported ids through their exporters' labels; a value whose
    expansion never reaches a non-imported base is ungrounded and drops to
    0. Acyclic imports stay as imports.
    Basis ids are ATMS labels, worst case exponential, so they're computed
    for exported values, not for every value.
- **Logic lives in function nodes.** AND, OR, all, any, at-least-N, parity, and
  arbitrary positional conditions are functions over the nine values. Each
  function is declared once in the graph and applied by gate nodes that hold no
  content. Code evaluates; leaves come from declarations (Jev, the replier, tools,
  people), and no model ever evaluates a gate (A6). Default when a
  node has several foundations and no gate: AND, the safer error.
- **Macros for recurring structure.** Winnow's spec patterns (partial
  resolution A and B; failure with diagnosis, repair and guard; a Need) become
  library macros that expand at replay, with the call kept in the source.
- **Constraints this implies (my analysis):**
  - **Evaluation must be pure and total:** no I/O, bounded recursion, always
    terminates. Logs hold text from pastes and other people, so a log must never
    be able to run arbitrary code. A compiled backend (Hy) is optional, and its
    results must match the interpreter's on the same truth tables.
  - **Equivalence stays decidable.** The domain is finite (nine trit-pair values),
    so two functions of small arity are equal when their truth tables match
    (9^k rows).
    The §6 equivalence test can expand macros and compare tables.
  - **Cycles need a fixpoint rule:** see "Cycles are fine with
    knowledge-monotone functions" and "Retractions re-ground cycles" above.
  - **Textbook Belnap AND gives one surprising result:** "no statement" AND
    "both" yields false. With trit pairs the same AND gives `(0 +)`, a lean
    toward counter, which is less surprising. Either way it's a choice of
    library function, not a property of the format.
  - **Definitions are nodes:** with provenance, supersedable. Changing one
    re-evaluates everything downstream, like a spreadsheet.

## 3. Code

| Script | Lines | Verdict | Notes |
|---|---|---|---|
| `sexpr.py` | 92 | carry | |
| `replay.py` | 577 | carry, then adapt to the new frames, edges and literals | |
| `check.py` | 61 | carry | Becomes the validator for LLM-authored deltas, the first step of validate-and-repair. Syntax and vocabulary only; T5's quality checks are new. |
| `render.py` | 593 | **rewrite** | Becomes the display renderer (A1). Today it turns propositions into mechanical English; atajo must assemble the model's own text literals in order, with formatting. `--speak` (no ids or symbols) is the TTS mode to keep. |
| `frontier.py`, `digest.py` | 58 + 120 | carry, adapt | Frontier = open Needs plus open link axes (every 0 is a question, 2b). |
| `basis.py`, `trouble.py` | 328 + 321 | basis: adapt; trouble: carry | basis's rules become the core rule (bearing × standing) inside the propagation engine (2b). |
| `query.py` | 115 | carry | |
| `merge.py`, `mega-replay.py`, `term-table.py` | 313 + 226 + 72 | carry | term-table has no tests (TODO). |
| `split.py`, `cbtdag/arc-split/` (`detect_arcs.py`, `cut_corpus.py`, fixtures) | 196 + 424 | **deferred** (decision 6) | Arcs come back as connected Needs and, per Joe, the "same subject" signal. Keep it as prior art, or carry it; TODO.md tracks it. |
| `winnow.py` orchestrator | 1536 | salvage | The live loop changes completely. Worth salvaging: `Resolver` (ladder rungs 0–5, sense-qualified matching), the reach telemetry writer, and the normalizer's procedural enforcement. The backends and the extractor loop become the importer, if kept. |
| `wno.py` front door | 71 | adapt | New name and command. |
| `fold.py`, `mega-fold.py` shims | 88 + 14 | drop | Don't bring the retired word into a new project. |
| `ds`, `ds-guide.md` | 2154 + 152 | move | Provider tooling; belongs with the plugin's provider library, not atajo core. |
| `canon-map.json` (63), `junk-terms.json` (90) | — | carry with the global KB | Data built by mega-fold. |
| `dist/winnow-v0.2.aimpack` | — | drop | Rebuild for atajo. |
| `tests/` (18 files) | 3,389 | carry with their modules | Rewrite where frames or literals change. |

**New, with no winnow ancestor** (all from section 2b): the trit-pair value
type and `kind()`; function nodes, gates and macros; the propagation engine
(eager push, transactions, early cutoff, re-grounding, change reports,
subscriptions); render and judgment dirty-tracking; overlays and the what-if,
abduction and diagnosis queries; ATMS labels; the s-expression provenance store;
import, merge and alignment between graphs.

## 4. Corpora, findings, designs

| Item | Verdict | Notes |
|---|---|---|
| §11 demo corpus, `demo-deltas.wno`, metrics and noise ledger | carry | The noise ledger flips meaning under A1 for assistant text. |
| `transcripts/` | carry | Test corpora. |
| `runs/comparison-notes.md`, findings 1–13 | carry as authoring lessons | "Prompt version, not model, caused term explosion and edge collapse"; flash's frame-diversity failures; off-spec statuses. These apply directly to prompting an LLM to write structure. |
| `sessions/kimi-k3-frontend-design.md` | carry | Already adopted the compiler thesis, "winnow as compiler from NL instructions to structured work orders". Also: **L0 raw archive = source of truth** (A5); the handoff table (graph → cbtdag); the dispatch gate's three queries (open questions, proposed decisions, **actions lacking acceptance criteria** = Needs missing an acceptance test); reconciliation as deltas. |
| `sessions/eni-winnow-design-verbatim-20260719.md` | carry the open proposals | Polysemy, universal foundation. |
| `docs/hash-ids.md` | carry | |
| `README.md`, `CHANGELOG.md`, `CLAUDE.md` | history; CLAUDE.md's process carries (section 7) | atajo gets its own. |
| `claims/` (13 files plus designs), `runs/` logs and notes | history | Stay in winnow; carry only conclusions already in the spec or CHANGELOG. |

## 5. Open TODO items

| Item | Verdict |
|---|---|
| Side-payload variant: "the responding frontier model emits .wno ops alongside its reply" (Next up, ENI section) | superseded by A1, which goes further: ops only, text rendered. Carry its companion lesson: keep the lightweight model's role recognition-only (node c29 in that handoff), which is Jev's role in A2. |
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
usable) or converts once (decision 7).

## 7. Process (from winnow's CLAUDE.md)

| Item | Verdict |
|---|---|
| Staleness rule: state lives in git log, TODO.md, handoffs and claims; verify before acting; update at completion | carry |
| Boot sequence; `/task-ownership` claims | carry |
| TODO flips and CHANGELOG lines ride with the work | carry |
| "Write the remainder down while waiting" | carry |
| Session handoffs uploaded to Session Records, never committed | carry; decide the format (`.wno` or atajo's; decision 19). |
| Vocabulary discipline: one meaning per word (the "fold" lesson) | carry, with a glossary from day one. Words at risk: need, move, path, frontier, scope, decode, render, compile. Added by 2b: value vs standing vs bearing, glut vs judgment conflict, lean, bookmark, ∅, dropped, judgment, role / basis / channel, overlay, import vs merge, alignment; bedrock (the bedrock graph's nodes) vs assumption (a domain's axioms are assumptions) vs foundation (the support axis of a link). "Render" already means two things (the visible reply; any derived output such as a digest or prompt): pick one word for each. |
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
| agent-web selective-context design suite (taskdagger v0.1.0, v0.2.0 revision queued) | not a dependent but an overlap: it designs the same selection problem winnow §10 states. If atajo becomes the engine under agent-web, the v0.2.0 revision should be written against atajo, not beside it. |

**Decide:** whether winnow stays as a maintained format beside atajo, or is
frozen (read-only, imported by atajo) once atajo replaces it (decision 8).

## 9. Decisions for Joe, collected

0. A5 (raw text is the source, state is a cache): agree, or not? A7 (selection by dependency and scope walk) is **a test, not a decision** (Joe, 2026-12-04); see TODO.md. **Proposed (obvious):** agree to A5: replay, the raw archive, provenance pointers and judgment rebuilds all rest on it.
1. A Need: a ninth frame, or a convention over open relations (T2)? 2b's macros make the convention a library macro. **Proposed (obvious):** a macro, given 2.
2. Planned order: `depends`, or a new ordering relation (T2)? 2b replaces `depends` with support links, and order isn't support. **Proposed (obvious):** a separate ordering relation.
3. Two layers per node, proposition plus text literal, for rendering (T1)? **Proposed (obvious):** yes; A1 renders the reply from the structure, so the wording has to be in it.
4. Signal policy: total capture for authored text, lossy for decoded text? **Proposed (obvious):** yes; A1 forces the first, and the raw text keeps what decoding drops (A5).
5. Goals (complete, balanced, lean): importer-only? **Proposed (obvious):** yes; they tune extraction, and only the importer extracts.
6. Arc-split: carry or leave as prior art? **Deferred** (Joe, 2026-12-04: can wait); tracked in TODO.md so it isn't lost.
7. `.wno` compatibility: read directly or convert once? **Proposed (obvious):** convert once and keep the originals as source; with 8, the converter never chases format changes.
8. Winnow's future: maintained beside atajo, or frozen? **Proposed (obvious):** frozen once atajo replaces it; outside dependents keep working (section 8).
9. Repo: a new `atajo` repo (winnow archived with a pointer), or rename winnow? **Proposed (obvious):** a new repo; renaming breaks littlewing, session-map and the plugin copy.
10. Pastes (a block the user pastes into a message but didn't write: a log, an email, a doc, code, error output): how do they get into the graph? **Deferred** (Joe, 2026-12-04: cross that bridge when we come to it); the idea on record is in TODO.md.
11. The digest's two jobs (T3): the replier needs (a) the names and ids it may link to, so its deltas connect, and (b) the content relevant to this message. One rendering, or two parts? Candidate: one rendering at two densities, selected nodes in full and a bounded set of other linkable nodes as id plus short label (winnow's tiers). The linkable list can't be the whole graph, which grows without bound; a name the replier uses that isn't shown is resolved by name (A3, winnow's resolution ladder, ending in an honest miss). **Nothing eliminated.** (An earlier pass eliminated "no id list" because "winnow showed name explosion without the registry"; that reason was false. runs/comparison-notes.md finding 7: the explosion was a prompt artifact, 102 → 26 terms after the prompt fix.) **Remaining, all three measurable in the A7 run:** (1) names only, selected nodes carry their ids and anything else is resolved by name; (2) one view at two densities; (3) two parts, a slowly changing id list as a cached prompt prefix plus selected content. Score each by resolution misses, mislinks and duplicate nodes per reply, and by prompt tokens.
12. May the replier's deltas also type and link the user's message (T4)? **Yes** (Joe, 2026-12-04): it takes load off Jev and can act as a second opinion on Jev's reading. Both readings are kept as separate judgments of the same links, each with its `:by` and channel. Agreement changes nothing. Disagreement on the same axis (one says +1, the other −1) is a judgment conflict, not a glut (see "Disagreeing judges are a different thing from `(+ +)`" above): the combining function decides the working value and flags the conflict, and diagnosis can name "misread" by channel. Timing: Jev's reading exists before the reply and drives selection; the replier's lands with the reply. If it disagrees in a way that changes what selection would have picked, the reply's own context is a consumed render on a changed basis, and gets flagged.
13. Provenance format: **s-expressions** (Joe, 2026-12-04), droppable in beside the graph and still valid and homoiconic (see the provenance bullet). **Eliminated:** an artifact database as the primary store (dropping it in beside the graph would need an export step, against Joe's requirement). So: files beside the log. Still open: whether the field sets (role, basis, channel, time) are right; settle on a prototype.
14. Combining graphs: import pinned with logged updates by default, merge on demand? And where shared alignments live (importing graph or bridge graph)? **Proposed (obvious):** pinned by default (replay must reproduce); alignments in the importing graph, a bridge graph only when several graphs share them.
15. The core rule: how a link's bearing combines with its source's standing (2b). Must be knowledge-monotone. A source contributes by its value: established `(+ -)` contributes the link's bearing; refuted `(- +)` and no-bearing `(- -)` contribute `(- -)` (the axes the bearing supplied go to −1, so a `depends` target reads undermined, support definitively withdrawn, as in winnow; refuting a premise never counters the conclusion); bookmark or lean contributes `(0 0)` (pending); glut `(+ +)` contributes `(0 0)` (contained). **Eliminated** for the glut: spreading it (one bad node floods the frontier with knock-on alarms that share one cause); plain containment with no mark is dominated. **Chosen:** contain in the value and mark the targets "rests on a contradiction". The mark is a derived view, queryable like the basis labels (computed from the cone, never logged), and its appearing or clearing goes in the change report. Monotonicity check: only total source values `(± ±)` give anything above `(0 0)`, so refining a source can only raise its contribution from `(0 0)`; it holds because "established" means exactly `(+ -)`. Counting a lean `(+ 0)` as established would make its contribution drop when the counter axis turns +1, breaking the fixpoint guarantee. So leans never propagate, consistent with "gates evaluate the actual 0".
16. Does non-foundational evidence (winnow's non-cascading `supports`) need its own value (2b)? **Eliminated:** one link kind (weak evidence becomes load-bearing, the bug winnow's split fixed); evidence through an OR gate (a single counter is ignored unless every input counters, so contradicting evidence goes silent); full accumulation into the node, gate OR evidence on both axes (evidence alone could then establish an undermined node, and when that evidence is refuted the node drops and its dependents with it: load-bearing again); evidence on the counter axis only (then "the grounds say no, the measurement says yes" makes no glut, and diagnosis, which works on gluts, never sees it). **Chosen:** a second link kind, evidence. Evidence items accumulate by Kleene OR on each axis, E = (max of supports, max of counters), monotone in the knowledge order; with no items, E = `(- -)`. (An earlier pass called this "the knowledge join"; it isn't: the knowledge join of −1 and +1 has no trit value.) At the node, with G the gate result and Kleene operations on each axis: **node = (Gs OR Es, Gc OR Ec OR (Es AND NOT Gs))**. Rule in words: **evidence can contest or withhold standing, never grant it.** Checked by brute force over all 81 (G, E) pairs: monotone in the knowledge order (0 violations), and the node is established `(+ -)` exactly when G is `(+ -)` and no evidence counters (Ec = −1). Cases: grounds yes + evidence against → glut (alert; decision 15 contains it, so dependents read pending with "rests on a contradiction", matching winnow's "a node under a live `contradicts` reads pending"); grounds no (refuted or undermined) + evidence for → glut, so a measurement that disagrees with the computed value reaches diagnosis either way; grounds yes + evidence unresolved → lean `(+ 0)`, contributes `(0 0)`, so nothing builds on contested ground before it settles (this is what keeps it monotone); grounds pending + evidence for → lean, pending; a refuted evidence item contributes `(- -)`, so the alert clears and nothing cascades. A hypothesis becomes established through a ground: a judgment (a person or a judge rules it established given the evidence), with its own provenance. Weighing evidence is a judgment, so nothing is lost. Convention this needs: a derived node with no foundation links has G = `(0 0)` (an AND over no inputs would be vacuously `(+ -)`, establishing every ungrounded claim).
17. The combining function for judgment conflicts: when two judgments clash on one axis, what working value does the axis take? **Eliminated:** "both" as a new axis value (the judgments are already stored separately with `:by`, so skipping it loses nothing, and it would spread a bigger value type through every function); latest wins (the winner is set by timing, not reliability: on the first pass the replier's reading lands after Jev's, and after that whichever judge was re-asked last wins); plain 0-until-resolved everywhere (decision 12 makes clashes routine, so every one would stall work and ask Joe). **Remaining:** the higher-ranked judge wins and the clash is flagged. Open: the ranking (fixed or learned), and whether a clash that blocks something load-bearing escalates to a question.
18. The lean policy. **Moved to tuning** (decision made, Joe can veto): a lean never changes a computed value, only question order and explanation cost; default −1, fit from history later, like Jev's thresholds. It still travels with exports.
19. Session handoff format (section 7): `.wno` until atajo exists, atajo's own format after. **Proposed (obvious):** that; it follows from 7 and 8.
20. Carried from winnow: the ENI proposals (canonical-form reduction, universal foundation, polysemy) and the polysemy ruling on two canon-map entries (section 5). **Eliminated:** canonical form as identity (silently fuses senses; atajo treats matching forms as candidates, judged); keeping the two canon-map folds (they erase specializations; revert and relate by `refines`). **Remaining:** the universal concept layer now or later (later blocks nothing: term alignment is where it plugs in).
