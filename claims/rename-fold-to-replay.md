# claim: rename-fold-to-replay
- claimed: 2026-12-02T11:08Z
- session: Claude Code cloud session session_01Mva76Y52qmRqyy4uzEnBTa (agent-web work), at Joe's request ("yes, rename: fold is too ambiguous, that word has caused a lot of chaos and mayhem plenty of times in the past, it gets conflated far too easily")
- based-on: 53c3ed1
- expected-duration: ~2h
- ttl: consider this claim dead after 6h

## before
- fold.py replays the log AND validates AND prints stats, snapshot, yield curve; its default output is "stats + validation", so docs say "the fold check", "passed fold.py", "fold.py's report" when they mean validation.
- mega-fold.py; wno.py subcommands fold and mega-fold; 9 modules import from fold (frontier, query, digest, merge, split, trouble, mega-fold, cbtdag/arc-split/detect_arcs, tests).
- 315 uses of fold/folds/folded/folding across .py and .md (outside sessions/, runs/, transcripts/, dist/, claims/).
- Tests: 253 passed, 1 failed (tests/test_ds.py::TestCallSelf::test_prompts_go_in_files: ModuleNotFoundError openai, environment only).
- Three claims without completion, all from session_013ezpsWi4jSfkyQzeS687YL (2026-10-13..11-01): fold-frontier-digest-split, failures-assumptions-types, prompts-as-files. Their commits are on main; no open PRs; all 16 non-main branches are 0 ahead of main.

## intent
- replay.py: the replay (log -> graph) and its stats/snapshot/yield curve; replay() replaces fold(). Graph and the reader re-exports move with it.
- check.py (wno.py check): validation of a log, its own command; nonzero exit on problems.
- fold.py kept one release as a compatibility shim: re-exports everything from replay.py (littlewing loads its reader by path) and keeps the old combined CLI output with a deprecation note on stderr. mega-fold.py -> mega-replay.py, same shim treatment.
- wno.py: replay, check, mega-replay; fold and mega-fold forward with a note.
- All internal imports switched to replay; tests renamed/updated, plus tests for check.py and the shims.
- Spec glossary and every loose use (the "fold check", "passed fold.py", "folded log"), README, CLAUDE.md (vocabulary rule, boot step 6, file table), CHANGELOG, TODO, docs. Extractor/normalizer prompt wording: any "fold" there is flagged to Joe, not changed silently.
- Close the three dead claims with completion sections stating what an audit found.
- One PR, merged; then delete the 16 merged branches (SHAs recorded in the PR body).
- Then re-copy into Swordsman/sync_swords_plugin (scripts/winnow, skills/winnow SKILL.md and spec copy, CLAUDE.md source table, any plugin caller of fold.py).

## warnings
- Keep fold.py importable until the plugin's littlewing and session-map stop loading it; removing it is a later release.
- Historical records (CHANGELOG entries, done TODO items, completed claims, .wno logs) keep their old wording: they describe what happened then.
- Never commit .wno records.

## completion
- completed: 2026-12-02T11:17Z
- outcome: matched the intent, plus one addition. replay.py and check.py replace fold.py's jobs; fold.py and mega-fold.py are one-release shims whose output is byte-identical to before (compared against main's fold.py on the demo log and a 124-node one-shot log, in every mode: default, --snapshot, --frontier, --digest, --upto, --yield-curve, --query, --stale); mega-fold.py is mega-replay.py; wno.py replay|check|mega-replay with fold|mega-fold aliases. Every module, test and living doc switched; history keeps its wording. No extractor or normalizer prompt contained "fold", so no model-facing wording changed. Addition: the plugin copy had four winnow commits that never reached this repo (render.py, --goal, the profile-header fix, wno.py render); they were ported here in the same branch, so the plugin copy and this repo are now identical (sync_swords_plugin PR #52, merged). The three dead claims got audit completions, and TODO items their work had shipped were flipped.
- hiccups: (1) Deleting the 16 fully merged branches was refused by this session's proxy ("Write access to this GitHub API path is not permitted"), so they still exist; each is 0 commits ahead of main (re-checked right before the attempt). Their last SHAs: ccr-05e66749-jwb4ko 5476f29, ccr-5eed05a4-xvny6x 5aecb95, ccr-5eed05a4-xvny6x-wip 5aecb95, claude/claude-md-handoffs-wno-a48tl5 e9216e5, claude/continuation-previous-session-lixfyf 0ab94cc, claude/fable-wno-files-review-3y82sh 93b5724, claude/kimi-coordination-flyoxa f7c5f65, claude/kimi-k3-recommendations-fw2vjl 7b42d13, claude/skills-assessment-knv68x 2e9829e, claude/winnow-completion-status-xi4vkf ebed190, claude/winnow-pluggable-representations-mpe02e 00a5b2f, claude/winnow-roadmap-yk05wc 440aa68, claude/winnow-status-review-c6yg2d 96092fc, claude/winnow-wno-handoff-setup-9i9xmc ed681af, claude/wno-mega-fold-graph-jv8nl6 e440b7d, one-shot-handoff-path 5ae7f19. Joe can delete them from the branches page; enabling "Automatically delete head branches" in Settings > General prevents new ones. (2) A slicing slip while writing replay.py's docstring left the old docstring in place and then an unclosed one; caught by parsing before any commit. (3) README's loop diagram was a column off before this change; realigned with the edit.
- checklist:
  - tests green: yes (282 passed; 1 failure is test_ds needing the openai package, environment only, same as before)
  - TODO.md flipped: yes (Retire "fold" item added as done, with the shim-removal follow-up)
  - handoff updated: not-needed (this session's record lives with its own project, agent-web)
  - pushed: yes
