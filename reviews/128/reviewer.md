Verdict: PASS

*The Reviewer on pull request #128 (R1), brief 356 (docs/briefs/356-reviewer.md, written as brief 352 and renumbered after, since 352 to 355 are taken on another open branch), for round 1, at commit 3f8d1fc, and brief 361 for round 2, at commit bfeba5c, the fourth weekly landing joining it; new sessions on a different model from the work's and the landing's writers (asked claude-fable-5-1, served claude-fable-5-2). Recorded verbatim by the Orchestrator, 2026-11-23 and 2026-11-30; each round's verdict line is given here rather than in its section (LL-68), and round 2's was PASS. Commits after the reviewed one add only the brief record, its renumbering, this record and session lines.*

## Round 1 (commit 3f8d1fc)

The third weekly landing holds against brief 113 (steps 1, 5, 6, 7), brief 124 (steps 2, 3), S-001 AC2 and E-003 Step 2. No blocking finding; three non-blocking findings and one open question follow the checks.

Reviewed: `/tmp/claude-0/-home-user/9a06fe22-60e0-580d-8926-30c8a46558b9/scratchpad/fix-w3` at 3f8d1fc6903ba333efa4a9294b37c142227e6f8c (parents 44dbc33 and 2a748d0) against main 32f1010910ca0bc3cf60c6689f8770c50a0ae2b6. All Python was run as `python3 -I -B`.

### Checks that tried to refute it and did not

**A. The landing's shape (brief 124, step 3).**
`git log --format='%h %an %s' 32f1010..HEAD` gives 9 commits: 7 by `builder` (03abfa2, caea79b, 4b82493, 974ac2a, 041d95a, 6b5d1c2, 2a748d0), then 44dbc33 and the merge 3f8d1fc by `orchestrator`.
- `git diff --stat 32f1010 HEAD`: 2 files, 31 insertions, 0 deletions.
  - `reviews/E-003/built/sessions.md` +3
  - `src/E-003/records/built/session-session_01QBwHGN9msBbxxLA7UJmFtP.md` +28
- The landing starts from main: 44dbc33's parent is 32f1010, and last week's tip 4473eea is the merge base, already on main.
- The merge is a true two-parent merge, and `git diff --stat HEAD^1 HEAD` shows only the session file (+28).
- Each builder commit has author and committer `builder <builder@agents.invalid>`, with trailers `Agent-Session: session_01QBwHGN9msBbxxLA7UJmFtP/builder-113` and `Spec: S-001`, and no model name or co-author line.
- Both orchestrator commits carry `Agent-Session: session_01QBwHGNPFytF6t2VG6mnugn`.
- `reviews/E-003/built/k1-records.md` already lists the session file, so there is no new path to add.
- No pair, no export: `src/E-003/exports/built` does not exist, so `export.py verify` does not apply. `scan.tsv`, `counts.json`, `opened.md` and `seed.md` are unchanged.

**B. Surface guard.**
`python3 -I -B governance/checks/surface_guard.py diff --range 32f1010910ca0bc3cf60c6689f8770c50a0ae2b6..2a748d02d715f1254f1d20d83775deb992d15552 --branch claude/s-001-built-work-t14hmx`
→ `OK: 7 commit(s) in 32f1010...2a748d0 checked (0 merge(s) skipped, 0 exempt, 0 human)`, exit 0.

**C. Each wake's lines (brief 113, steps 1, 5, 6, 7).**
Per commit, `git diff <c>^ <c>` adds exactly 4 lines to the session file and removes none: `listing:`, `wake:`, `marker:`, `scan:`.
- Listing: `shumpmaster/Service-Desk, shumpmaster/Model-Lab` at all seven wakes; the sheets repository is never listed.
- Wake arrivals, against the 18:40:00Z schedule: 18:40:35, 18:40:43, 18:41:06, 18:40:33, 18:40:46, 18:40:47, 18:40:35. All are within the hour.
- Marker present, both repositories fetched, hook present, at every wake.
- Each commit's committer date equals its last line's time (18:41:10, :23, :48, :11, :16, :20, :11).
- No added line starts `k1-` (grep count 0).
- Step 6: the kind has been open since 2026-11-07T22:52:38Z (`opened.md`), with no pair started and 0 runs, so no `may-start`, checkpoint or 20-run probe was due.

**D. The scans' "0 new records", checked independently.**
- Model-Lab main: `git diff --name-status 76871f0 32f1010 -- docs/briefs` (76871f0 is main's first-parent tip before the 2026-11-16T18:41:20Z scan) adds only 345-reviewer, 346/347/348-critic and 349/350/351-critic-gate. No `<n>-builder*.md` was added.
- Main holds 7 builder briefs (04, 24, 25, 90, 92, 97, 103), all added 2026-11-03 to 2026-11-06 and all already in `scan.tsv`.
- Service-Desk origin/main (d0bcd6a, read only): `git log --since=2026-11-14 origin/main -- 'reviews/*/_control/*.json'` is empty. The last control file added is `reviews/Q-028/_control/0-54b3043f4cd7.json` on 2026-11-13T05:59:00Z.
- `git diff --name-status 02e5c96 origin/main -- reviews` shows no `_control` path.
- So 0 new records of either form over 2026-11-16 to 2026-11-23 is true.

**E. The Orchestrator's wake (brief 124, step 2).**
44dbc33 adds three lines at 2026-11-23T20:44:58Z:
- the listing, with four repositories and `shumpmaster/secret-marking absent`;
- `wake: scheduled for 2026-11-23T20:43:00Z, queued 20:44:05Z, this turn ran`;
- `marker: present (machine not new); fetched Model-Lab`.

It is within the hour and in the brief's order. `python3 -I -B src/E-003/counts.py due --kind built --side work --runs 0 --run-cards-sent 0 --weeks 2.3 --review-cards-sent 0` → `{"due": false, "reason": ""}`, so no card was owed.

**F. Full suite and check_all on a test merge.**
The throwaway clone is `/tmp/claude-0/-home-user/9a06fe22-60e0-580d-8926-30c8a46558b9/scratchpad/rev-w3-throwaway`, with `.git/shallow` copied in. It holds a `--no-ff` merge of 3f8d1fc onto 32f1010 (e86f8fb), whose tree equals the landing HEAD.
- `python3 -I -B -m unittest discover -s tests/acceptance -p 'test_*.py'` → `Ran 228 tests in 72.448s`, `OK (skipped=1)`, exit 0.
- `python3 -I -B -m unittest discover -s tests/E-003 -p 'test_*.py'` → `Ran 25 tests in 7.552s`, `OK`, exit 0.
- `GOV_BRANCH=claude/s-001-built-work-t14hmx governance/checks/check_all.sh . HEAD^1` (with `PYTHON` set to a wrapper running `python3 -I -B`) → exit 0, all 25 steps PASS, `OK: all governance checks passed.` Its range walk reports `OK: 10 commit(s) in HEAD^1..HEAD checked (2 merge(s) skipped, 0 exempt, 0 human)`. There are no WARN, FAIL or ERROR lines.
- `git status --short` is empty in both the fixed copy and the throwaway; nothing was changed in fix-w3.

### Findings

1. **Non-blocking (a risk to carry, not a defect in this landing's diff): Service-Desk built work this week has no dispatch record of either scanned form, and AC2 says such a piece "does not enter and is listed".**
   - `git -C /home/user/Service-Desk log --format='%h %an %cI %s' --since=2026-11-16T18:41:20Z origin/main` shows six `builder` commits on 2026-11-22:
     - 26001c2 "the baseline adapter"
     - 3085351 "one rule holds or shows each decision card…"
     - cb807a2
     - 9633e9a
     - c67094e
     - 0f9c4bd "the card fix's handover package"
   - They landed as "P-003: the card fix built (S-014), reviewed PASS" (2783b48, #465) and #464.
   - Over the same window no `reviews/*/_control/*.json` and no `docs/briefs` file was added there, and the `dispatch-log/2026-11.jsonl` additions are definer and critic only.
   - The scan as brief 113 step 7 defines it correctly found 0 records, so the work session did what its brief says.
   - The gap is that `scan.tsv` lists no such piece, and nothing in this landing lists it elsewhere.
   - I did not check whether some other record (for example the Chief of Staff's session lines) qualifies under E-003 Step 2's "a brief record by the Chief of Staff that holds all three".

2. **Non-blocking (outside the landing's diff): this review's brief number is already taken on an unmerged branch.**
   - `git -C /home/user/Model-Lab log --all --diff-filter=A --name-only -- 'docs/briefs/35[2-9]*'` shows `docs/briefs/352-reviewer.md` (0d70a39, 2026-11-23T20:45:52Z, on claude/p-001-model-lab-continue-ohykg9).
   - It also shows `docs/briefs/352-definer.md`, `353-definer.md`, `354-critic.md` and `355-definer.md` (613cf45 to dea5479, 2026-11-23T15:11 to 15:21Z) on origin/claude/epic-fermi-f3ehsf, which is 16 commits ahead of main.
   - 352 is the next number on main, but two briefs numbered 352 will meet when both branches land.

3. **Non-blocking: the served Reviewer model differs from the one recorded.**
   - Brief 124 and `docs/briefs/352-reviewer.md` say `claude-fable-5-1` asked; this session's model id is `claude-fable-5-2`.
   - D-056 is still met, since it differs from the builder line's claude-opus-5-5.
   - The verdict record should state the served model.

### Six-part contract

- **Changed (by file):** nothing in the fixed copy or in any repository. In the scratchpad only: the throwaway clone `/tmp/claude-0/-home-user/9a06fe22-60e0-580d-8926-30c8a46558b9/scratchpad/rev-w3-throwaway`, the wrapper `/tmp/claude-0/-home-user/9a06fe22-60e0-580d-8926-30c8a46558b9/scratchpad/rev-bin/py`, and the check output `/tmp/claude-0/-home-user/9a06fe22-60e0-580d-8926-30c8a46558b9/scratchpad/rev-checkall.txt`.
- **Why:** brief 124 step 3's Reviewer on the third weekly landing (R1 paths under src/**).
- **Verified (command + output):** sections A to F above.
- **Undone:**
  - Service-Desk's `main` was read as `origin/main` (d0bcd6a, 2026-11-23T09:15:46-06:00); the local branch `main` there is stale at e0ea284 (2026-11-07). I did not fetch, so anything pushed after the clone's last fetch is unseen.
  - The same holds for Model-Lab's origin/main, which equals 32f1010.
  - Wake arrival times, marker and hook states are the work session's own claims. They are consistent with commit times but cannot be verified from the repository.
- **Needed outside its surface:**
  - The Orchestrator records this return verbatim as `reviews/<PR number>/reviewer.md`.
  - The owner or Orchestrator decides finding 1.
  - The brief number in finding 2 is settled before both branches land.
- **Open questions:**
  1. Who lists a piece that has no dispatch record at all (finding 1): the work session's `scan.tsv`, or a record of the Orchestrator's? And were the 2026-11-22 Service-Desk builder pieces (the S-014 card fix, the baseline adapter) dispatched with any record that qualifies under E-003 Step 2?
  2. Should the Reviewer brief's number be taken from main alone, or from all open branches?

## Round 2 (commit bfeba5c)

Round 2 of pull request #128: the fourth weekly landing, reviewed at bfeba5c10d3cb82449c020acbb9e8f38fae7315b in /tmp/claude-0/-home-user/9a06fe22-60e0-580d-8926-30c8a46558b9/scratchpad/fix-w4 (range 3f8d1fc..HEAD, 25 commits). I could not refute the landing. Four non-blocking findings follow the checks.

### Checks run

**A. Surface guard on the work session's branch.** bfeba5c's parents are c142126 (first) and 601dbe2 (second).
```
$ python3 -I -B governance/checks/surface_guard.py diff --range 2a748d0..601dbe2 --branch claude/s-001-built-work-t14hmx
OK: 7 commit(s) in 2a748d0..601dbe2 checked (0 merge(s) skipped, 0 exempt, 0 human)
exit 0
```
- `git log --format='%h|%an|%ae|%cn|%aI|%cI%n%B' 2a748d0..601dbe2` shows seven commits (522dd1d, cef96a5, 621058b, 7b027b4, a21afc1, 15ed65f, 601dbe2), one per day from 2026-11-24 to 2026-11-30.
- Each is authored and committed by `builder <builder@agents.invalid>` and ends with `Agent-Session: session_01QBwHGN9msBbxxLA7UJmFtP/builder-113` and `Spec: S-001`, with no model name and no co-author line.
- `git diff --stat 2a748d0 601dbe2` shows one file, src/E-003/records/built/session-session_01QBwHGN9msBbxxLA7UJmFtP.md, with 29 insertions and no deletions.
- `git merge-base 601dbe2 c142126` is 2a748d0, last week's landed tip.
- `git ls-remote origin` gives claude/s-001-built-work-t14hmx = 601dbe2 and main = 32f1010, so the copy holds the branch's real tip and main's real tip.

**B. The merge and the rest of the range.**
- `git diff --name-status bfeba5c^1 bfeba5c` shows only `M src/E-003/records/built/session-session_01QBwHGN9msBbxxLA7UJmFtP.md`.
- `git show --remerge-diff bfeba5c` is empty, so the merge was clean and nothing was added by hand.
- bfeba5c is by `orchestrator <orchestrator@agents.invalid>`, made with `--no-ff`, with a bare `Agent-Session: session_01QBwHGNPFytF6t2VG6mnugn` trailer.
- Across every non-merge commit in 3f8d1fc..HEAD, the only path under src/**, tests/** or governance/** is that session file, and only in the seven builder commits.
- `git diff --name-only 3f8d1fc HEAD | grep -E '^(src|tests|governance)/'` gives the same single file.
- The other 17 commits (orchestrator and chief-of-staff) touch only decisions/questions/, docs/briefs/356 to 360, reviews/128/, reviews/E-003/built/sessions.md, reviews/P-001-built-records/ and one sessions/ jsonl file.
- A `git show -m` listing of the merge names governance/ files, but that is the merge compared with its second parent (main's content the builder branch lacks), not a change.

**C. Each wake's lines (brief 113 steps 1, 5, 6; K7).** All seven wakes hold up.
- Each has `listing: shumpmaster/Service-Desk, shumpmaster/Model-Lab` first, with no third repository and no shumpmaster/secret-marking.
- Each has a `wake:` line with arrival 28 to 62 seconds after 18:40:00Z, well inside K7's hour.
- Each has `marker: present (machine not new); fetched Model-Lab and Service-Desk; hook present`, so no k5 line is due.
- Each has `scan: 0 new records since the last scan; runs 0, tokens 0`.
- Each commit's committer time equals its last line's time, and line times never decrease.
- No line starts `k1-`.
- Step 5's after-form probe is not due: counts.json reads `{"runs": 0, "tokens": 0, "pairs_collected": 0, "pairs_left_out": 0}`, and opened.md gives the opening as 2026-11-07T22:52:38+00:00, about 3.3 weeks ago against a 16-week point.
- Step 6: the kind is open and runs are 0, so no checkpoint line is due.
- scan.tsv and counts.json are unchanged, which is consistent with 0 records.

**D. The scans' "0 new records", as brief 113 step 7 defines it.** It holds for all seven scans.
- Model-Lab: origin/main is 32f1010 (committed 2026-11-23T15:13:53Z), unchanged since before the 2026-11-23 scan. `git log --since=2026-11-22 --diff-filter=A --name-only origin/main -- 'docs/briefs/*-builder*.md'` returns nothing; the last builder brief on main is still docs/briefs/103-builder.md.
- Service-Desk: /home/user/Service-Desk origin/main is dc36690, which `git ls-remote origin main` confirms is the live tip. `git log --since=2026-11-22T00:00:00Z --name-status origin/main -- 'reviews/*/_control/*.json'` returns nothing. The latest commit touching any of the 146 control files is 5765c85, 2026-11-13T05:59:00Z.

**E. The Service-Desk docs/briefs/P-005-E2-builder*.md files.**
- They are outside brief 113's scan, which reads only Model-Lab `docs/briefs/<n>-builder*.md` and Service-Desk control files, so "0 new records" holds as brief 113 defines it.
- No scan in this landing could have seen them in any case. `git diff --name-status dc36690^1 dc36690` shows all four added at dc36690, committed 2026-11-30T20:08:42Z, which is 87 minutes after the last wake at 18:41:25Z. `git log --first-parent origin/main -- 'docs/briefs/*builder*'` lists only dc36690.
- They would not be eligible under E-003 Step 2. That step needs the brief text, the start commit and the model on record at dispatch.
  - None has a `model:` line; the first says "No model names anywhere".
  - None has a `start:` line with a full commit; the starting points are short ids (`3a9431d1`, `f7c112b3`, `78431689`, `6d274917`).
  - None has a `## Brief` section.
  - The harness agrees for all four:
```
$ git -C /home/user/Service-Desk show origin/main:docs/briefs/P-005-E2-builder.md | python3 -I -B src/E-003/pair.py entry --source /dev/stdin --now 2026-11-30T20:50:00Z --kind built --repo Service-Desk
{"eligible": false, "reason": "no brief on record at dispatch", "entry": {}}
```
- Whether E2 is a "built stage's round-1 submission" at all is doubtful: it is an experiment run that writes one result document on an unmerged build/ branch. I leave that as an open question.
- No other built work shows on Service-Desk main in the window. `git log --since=2026-11-23T18:41:00Z --author=builder origin/main` gives 0 commits, and no commit there touches src, tests, checks or scripts.

**F. The Orchestrator's wake lines (brief 124 steps 2, 3).** c142126 adds three lines to reviews/E-003/built/sessions.md at 2026-11-30T20:44:46Z.
- The listing has four repositories, with shumpmaster/secret-marking absent.
- The wake was scheduled 20:43:00Z and queued 20:44:00Z, inside K7's hour.
- The marker line reads present, fetched Model-Lab, and "#128 still open, so this week's joins it".
- `gh api repos/shumpmaster/Model-Lab/pulls/128` confirms `state: open`, `draft: false`, base main.
- reviews/E-003/built/k1-records.md already lists the session file, so no path is due.
- `date -u` in this run gave 20:46:34Z, so no record is dated ahead of the clock.

**G. Full suite and check_all on a test merge.** Throwaway copy at /tmp/claude-0/-home-user/9a06fe22-60e0-580d-8926-30c8a46558b9/scratchpad/rev-w4-throwaway: main 32f1010 with bfeba5c merged `--no-ff`, tree identical to the pull request's head.
```
$ python3 -I -B -m unittest discover -s tests/acceptance -p 'test_*.py'
Ran 228 tests in 74.362s
OK (skipped=1)
$ python3 -I -B -m unittest discover -s tests/E-003 -p 'test_*.py'
Ran 25 tests in 7.931s
OK
$ governance/checks/check_all.sh . HEAD^1 128      (exit 0)
OK: 35 commit(s) in HEAD^1..HEAD checked (3 merge(s) skipped, 0 exempt, 0 human)
OK: PR 128 (R1): 1 required verdict(s), all PASS
... all 25 steps PASS ...
OK: all governance checks passed.
```
- `export.py verify` was not run: src/E-003/exports/built/ does not exist, so there is no INDEX (brief 124 step 3 makes it conditional).
- The full log is /tmp/claude-0/-home-user/9a06fe22-60e0-580d-8926-30c8a46558b9/scratchpad/rev-w4-checkall2.log.

### Findings

1. **Non-blocking (a risk to carry, not a defect in this landing's diff): the Service Desk handed out built-role work on 2026-11-30 with records the comparison cannot read, and the built-records ruling is not yet in effect there.**
   - S-001 AC2 says a piece with no dispatch record "does not enter and is listed". The four P-005-E2-builder*.md files will be on Service-Desk main at the next scan, but brief 113 does not read them, so nothing will list them.
   - Brief 357 would not catch them either: its step 1 reads `docs/briefs/<n>-builder*.md`, and `P-005-E2-builder.md` has no leading number.
   - A week after the ruling of 2026-11-23, the Service Desk has no record in brief 357's form: `git ls-tree --name-only origin/main docs/briefs/ | grep -E '/[0-9]+-builder'` returns nothing, and its docs/briefs/README.md was last changed 2026-11-04 and lacks the line brief 357 adds.
   - The work session has not read brief 357: `grep -n 357 src/E-003/records/built/*.md src/E-003/records/built/scan.tsv` returns nothing, and brief 357 is not on Model-Lab main.
   - This is consistent with brief 357 being unmerged in #128, but every week #128 stays open is a week in which Service-Desk built work stays unseen and unlisted.

2. **Non-blocking: the 2026-11-30 wake adds a line type brief 113 does not name, and announces a route that brief 113 step 2 does not give.**
   - The line: `2026-11-30T18:41:25Z tools: the environment retired the built-in GitHub MCP tools; this session's GitHub tool is now gh api (REST), so K1 part (i) in later runs goes through gh api`.
   - Brief 113 step 2 gives part (i) as "through your GitHub tools (the `mcp__github__` tools)".
   - No probe was run this week and none was due, so no K1 result is affected, and the line does not start `k1-`.
   - Before the next probe (20 runs, 16 weeks, or the owner's ask), the Orchestrator should rule whether a `gh api` read counts as K1 part (i) under S-001 K1, since a refusal by a different tool is a different test of reach.

3. **Non-blocking (outside the diff): the pull request's body and Tasks still describe only the third week.**
   - `gh api repos/shumpmaster/Model-Lab/pulls/128` shows head b74d90c, the title "The third weekly landing of the built-work work session", and two ticked tasks, both about week 3 and brief 356.
   - No tick is false today. Once bfeba5c is pushed, the body needs the fourth week, the ruling, brief 357 and the Critic's record, or its opening paragraph and Tasks will no longer describe what the pull request holds.
   - This round's Reviewer brief is not in the copy (the latest is docs/briefs/360-critic.md), so I could not check that it was recorded at hand-out (LL-04).

4. **Non-blocking: the served Reviewer model differs from the one brief 124 names.** Brief 124 asks for claude-fable-5-1; this session is served claude-fable-5-2. It is still a different model from the builder line (D-056), as in round 1's finding 3.

### Six-part contract

- **Changed:** nothing in the copy, in /home/user/Service-Desk or in /home/user/Model-Lab; `git status --short` in fix-w4 is empty. In the scratch folder I created the throwaway clone rev-w4-throwaway (one local test-merge commit, b45e397, never pushed) and two logs, rev-w4-checkall.log and rev-w4-checkall2.log.
- **Why:** brief 124 step 3 requires a Reviewer round for a landing that joins an open pull request.
- **Verified:** checks A to G above.
- **Undone:**
  - I did not review the ruling, brief 357 or the Critic's record on their merits, as they were given as already checked; I confirmed only that they touch no src/**, tests/** or governance/** path and that check_all passes with them.
  - I did not check brief 124 step 5 (counts cards), which was not in the task.
  - `export.py verify` was not run, as there is no INDEX.
- **Needed outside my surface:**
  - Finding 1: the owner's two messages under brief 357 once it is on main, and a decision on how the E2 hand-outs of 2026-11-30 are listed under AC2.
  - Finding 2: a ruling on the `gh api` route for K1 part (i).
  - Finding 3: the pull request body's update on push, and this round's brief recorded.
- **Open questions:**
  1. Is an experiment run by a builder helper (Service-Desk P-005 E2 and its three follow-ups) "built work" for E-003 Step 2? If so, it should get a `not-eligible` line in scan.tsv as the work of 2026-11-22 does under brief 357 step 2.
  2. Should brief 357's file pattern, or the Service Desk's naming, change so that a record named by item rather than number is found?
  3. The first check_all run in the throwaway copy failed two steps (surface_guard diff, and v3_checks trace on PR #93's merge commit). The cause was mine: fix-w4 is a worktree, so its `.git` is a file and the shallow file is at /home/user/Model-Lab/.git/shallow. With that file copied in, all 25 steps pass. A future brief should name the shallow file's real path.
