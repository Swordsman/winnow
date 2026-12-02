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
