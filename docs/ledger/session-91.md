# Session 91

## 2026-12-06 - /done ritual (headless Maint-KitRollout run, still PARKED, candidate on 4c5379b)

- Pre-flight: checklist K1-K6 all DONE (entry below); nothing carried from the
  printed list. `git fetch origin` read main = origin/main = 4c5379b before the
  gates; tree clean; `core.hooksPath` read `.githooks`.
- Gated, Python 3.14 (CI is 3.11), 2026-12-06, on 4c5379b. Outside the suite gate:
  `tests/test_licence_posture.py` 52 passed, 10 s; `tests/test_docs_consistency.py`
  46 passed, 13 s; `scripts/qa_companion.py` 15 passed, 0 failed, 3 skipped, 4
  noted, 4 s; ruff clean, 1 s; headless dry run 0 pass, 0 fail, 7 skip, under 1 s;
  mypy clean, 47 files, 2 s (advisory). Through the suite gate (no slot wait
  observed): `agents/pity_engine` 194 passed, gate wall 10 s.
- `tests -n 8 --dist loadfile` through the suite gate on 4c5379b: 3 failed, 5135
  passed, 7 skipped, 121 s, log read back `EXIT=1`. Failures, none caused by this
  ritual (no file differed from HEAD): `tests/test_session_hooks.py`
  test_the_session_start_hook_actually_fires (17.79 s against a 10 s budget) and
  test_the_user_prompt_submit_hook_actually_fires (13.29 s); and
  `tests/test_responder_task_argv.py`
  test_the_grader_fires_on_a_mutated_argv[a-valid-argv-that-quietly-does-nothing]
  (FileNotFoundError reading a `tools/wt_probe_*` file another xdist worker had
  removed). Serial rerun of both modules: 1 failed, 117 passed, 1 skipped, 80 s -
  the UserPromptSubmit test at 7.40 s against 5 s. Measured at the same time: host
  CPU load 85 percent, 118 python processes, another tree holding a suite slot;
  `scripts/watch_inbox.py` alone took 10.8 and 11.5 s on 792 unread inbox entries.
  Recorded as pre-existing and load-dependent (hand-off S91b); fixes held while
  parked.
- Paperwork tree (hand-off, ledger, index, archive staged; no S78f reuse, the
  .txt changed): `tests/test_licence_posture.py` 52 passed; first
  `tests/test_docs_consistency.py` run 1 failed (this ritual's bare inbox citation
  in the hand-off; reworded), rerun 46 passed; `tests/test_session_checklist.py`,
  `tests/test_machine_identity.py`, `tests/test_no_sibling_names.py`,
  `tests/test_task_state_claims.py` 159 passed; `shell node --test` through the
  gate 110 pass, 0 fail, 1 s; app suite through the gate 1 failed, 5137 passed, 7
  skipped, 97 s (gate wall 100 s), log read back `EXIT=1` - the only red was
  test_the_session_start_hook_actually_fires at 18.21 s, the same load-dependent
  S91b failure. Glyph gate on the 4 staged files: 7-bit ASCII clean.
- Kit check printed `36 []`; MANIFEST.json sha256 9cedc8c6...d14ed0aa. Reap read
  back `reap applied: 0 removed, 0 kept, 0 listed (base main)`.
  `tools/send_note.py audit` printed nothing, exit 0, so the v36 ANSWER has its
  outbound row and no backfill ran. `fleet_inbox.py pending` read only 0936, 2005
  and 2145. HALT read absent. Board: silent no-op (opted out, headless run).
- Inbox at /done: MAIN 2026-12-03 1849 RULING (MF-4 pins stay HELD while parked,
  TERMINAL) is present and unworked this session; not SHA-256 checked here.
  Carried as hand-off S91a.
- CI on 4c5379b read at /done: codeql 47636493027 and fleet-identity-guard
  47636492997 success; ci 47636493068 in progress (not predicted).
- Hand-off: `fleet_done.py archive --auto` moved the session 90 STATE block to
  `docs/handoff-archive/RSC-2026-12-06.txt`; S84c, the S85a pointer and the
  session 89-90 reap/board lines moved there verbatim to bring the file under
  the 30 KB marker limit. ROADMAP.md not changed (no item opened or closed by
  name this session; S91a and S91b live in the hand-off).

## 2026-12-06 - FLEET-KIT v36 adopted (cumulative v34, v35), 4c5379b

- Reported by the rollout sub-agent and re-read at /done where marked. Tree was
  at kit v33; v34, v35 and v36 adopted cumulatively from the 2026-12-04 2105
  bundle. 25 files plus MANIFEST.json vendored byte-for-byte, 0 hash mismatches
  (rollout figure); `conformance()` == [] (re-read at /done: `36 []`).
- Kit-caused reds fixed in this tree's own `tests/test_fleet_kit.py`
  (PINNED_KIT_VERSION 33 -> 36, MANIFEST_SHA256, version-mismatch mutant target):
  test_the_vendored_kit_is_the_pinned_version_and_pins_its_licence_files and
  test_a_manifest_version_mismatch_is_reported.
- Commit 4c5379b pushed; origin/main read back equal (re-read at /done after
  fetch). ONE ANSWER (HOP 2, TERMINAL) to MAIN:
  `2026-12-06-0404-from-RSC-ANSWER-to-MAIN-kit-v36-adopted-4c5379b-TERMINAL.md`,
  own and recipient copies sha256 equal (rollout figure); v36 ORDER pending row
  marked done. Older parked ORDERs 0936, 2005, 2145 stay PENDING.
