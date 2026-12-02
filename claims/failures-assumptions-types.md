# claim: failures-assumptions-types
- claimed: 2026-10-13T05:12Z
- session: Claude Code cloud session session_013ezpsWi4jSfkyQzeS687YL, at Joe's request ("implement everything now")
- based-on: b5e8d0e
- expected-duration: ~4h (design workflow, implementation, review workflow)
- ttl: consider this claim dead after 10h

## before
- 8 frames (7 node frames + edge), 8 edges, closed `:modal` (must/should/may/can).
- No way to record that something went wrong, why, or what was done.
- basis.py reads depends (AND) and motivates (OR); a hedge is `:modal may`;
  no assumptions with scope, no conditional claims.
- Relation terms are untyped: nothing checks a payload's arity or argument sorts.
- 181 tests pass.

## intent
The TODO design items, built (Joe: implement everything now):
1. `failure` frame: what went wrong, `:mode` from a failure-mode vocabulary,
   lifecycle statuses, cause/repair/prevention via existing edges; a
   trouble view over failure nodes and the failure signals logs already hold.
2. Assumptions and discharge (Lambek / natural-deduction inspired): an
   explicit assumption marker; conclusions resting on an assumption are
   pending; a discharged conditional ("if X then Y") holds without X.
   Settles the `:modal assumed` question.
3. Typed relations: relation terms declare a type in the registry; fold
   warns and the normalizer rejects payloads that don't fit.
4. Extractor and normalizer prompt guidance for premises, assumptions and
   failures.
Spec, code, tests, docs. Designs chosen by a judge panel; review by an
adversarial workflow before pushing.

## warnings
- Prompt changes move extraction quality; TODO records that the next live
  run should check for drift.
- Plugin copy needs a re-copy afterwards. A live littlewing recording runs
  in the background against the plugin's copy; don't break ds.

## progress (2026-10-15T05:37Z)
- Still live: the same session, resumed after the account's session
  limit stopped its design workflow on 2026-10-13 (9 of 11 agents failed).
  Liveness extended: consider this claim dead after 2026-10-16T06:00Z.
- Design workflow resumed from its run id (workflow wxer71gv3): finished
  agents replay from cache; the failure, assumptions and types designs,
  their judges, and the deepseek-api docs review run again.
- Nothing implemented yet; spec, code and prompts unchanged by this claim.

## progress (2026-11-01T17:39Z)
- Unreviewed implementation parked on branch ccr-5eed05a4-xvny6x-wip (failure + assumptions done, types partial), designs in claims/designs/. Finishing types and reviewing via one DeepSeek pro call (bundle in, patch + findings + digest out to disk). Liveness: dead after 2026-11-02T12:00Z.

## completion
- completed: 2026-12-02T11:13Z (by audit; the claimant session, session_013ezpsWi4jSfkyQzeS687YL, is dead)
- audited by: session_01Mva76Y52qmRqyy4uzEnBTa, while doing claims/rename-fold-to-replay.md, at Joe's request to leave nothing dangling
- outcome: items 1-3 matched in substance, with designs different from the TODO sketches: failures are claims `(fails THING KIND)` with a trouble view (trouble.py), not a ninth frame; assumptions are `:status assumed` claims plus `(implies A C)` conditionals that basis.py discharges, not a `:modal` value; typed relations are `:sig` slots on relation terms (normalizer checks and swaps, validation warns). CHANGELOG 2026-11-01 records all three; commits 7dbb34e, 4333aaa, 7bc2a13 on main via PR #15. Item 4 partly: the extractor prompt gained supposition and failure guidance; the general premise line ("since X" -> depends edge) was not added.
- hiccups: the TODO items for the failure frame and for `:modal assumed` were never flipped though the work shipped (flipped now, with notes); the premises item stays open, annotated. The parked branch ccr-5eed05a4-xvny6x-wip is fully merged (0 ahead of main). The TODO's "measure on a live run before adopting" for prompt changes was not done for the supposition/failure guidance.
- checklist:
  - tests green: yes at audit time (253 passed; 1 environment-only failure, as above)
  - TODO.md flipped: no by the claimant; yes by this audit
  - handoff updated: unknown (no handoff for this work is indexed as complete)
  - pushed: yes
