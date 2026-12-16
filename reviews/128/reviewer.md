Verdict: PASS

*The Reviewer on pull request #128 (R1), brief 356 (docs/briefs/356-reviewer.md, written as brief 352 and renumbered after, since 352 to 355 are taken on another open branch), for round 1, at commit 3f8d1fc, brief 361 for round 2, at commit bfeba5c, the fourth weekly landing joining it, brief 362 for round 3, at commit 4d64998, the fifth, and brief 363 for round 4, at commit f29f15b, the sixth; new sessions on a different model from the work's and the landing's writers (asked claude-fable-5-1, served claude-fable-5-2). Recorded verbatim by the Orchestrator, 2026-11-23, 2026-11-30, 2026-12-07 and 2026-12-14; each round's verdict line is given here rather than in its section (LL-68), and rounds 2 to 4 were PASS. Commits after the reviewed one add only the brief record, its renumbering, this record and session lines.*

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

## Round 3 (commit 4d64998)

Round 3 on pull request #128: nothing added since cda5236 is refuted, and there is no blocking finding. Reviewed at HEAD 4d64998 in /tmp/claude-0/s/606436533271/scratchpad/fix-w5, against main at 32f1010.

### What I checked

**A. The range and K5's surface guard.**
```
$ python3 -I -B governance/checks/surface_guard.py diff --range 601dbe2..4d64998^2 --branch claude/s-001-built-work-t14hmx
OK: 7 commit(s) in 601dbe2..4d64998^2 checked (0 merge(s) skipped, 0 exempt, 0 human)      (exit 0)
```
- The landing merge's second parent is 4d3beac, and `git merge-base cda5236 4d3beac` is 601dbe2, so those 7 commits are exactly the new week.
- `git ls-remote origin` gives 4d3beac for `claude/s-001-built-work-t14hmx`, so the merge took the pushed tip.
- All seven are by `builder <builder@agents.invalid>` as author and committer, each ending `Agent-Session: session_01QBwHGN9msBbxxLA7UJmFtP/builder-113` and `Spec: S-001`, with no model name or co-author line.
- Each touches only `src/E-003/records/built/session-session_01QBwHGN9msBbxxLA7UJmFtP.md`.

**B. The merge and the Orchestrator's commit.**
- `git diff --name-status 4d64998^1 4d64998` shows only that session file as `M`, and `git show --remerge-diff 4d64998` is empty, so the merge is clean with nothing added by hand.
- 4d64998 (two parents, 6dddfc8 and 4d3beac) and 6dddfc8 are authored `orchestrator <orchestrator@agents.invalid>`, committer `Claude <noreply@anthropic.com>`, with the bare `Agent-Session: session_01QBwHGNPFytF6t2VG6mnugn` trailer and no co-author line.
- 6dddfc8 touches only reviews/E-003/built/sessions.md.
- `git diff --stat cda5236 HEAD` is two files, 33 insertions and 0 deletions; scan.tsv and counts.json are unchanged.

**C. Each work-session wake, 2026-12-01 to 2026-12-07 (brief 113 steps 1, 5, 6).** All seven hold.
- Each opens with `listing: shumpmaster/Service-Desk, shumpmaster/Model-Lab`, with no third repository and no sheets repository.
- Each `wake:` line shows arrival 18 to 58 seconds after 18:40:00Z, inside K7's hour.
- Each has `marker: present (machine not new); fetched Model-Lab and Service-Desk; hook present`, so no `k5:` line is due.
- Each has `scan: 0 new records since the last scan; runs 0, tokens 0`.
- Line times never decrease, and each commit's committer time is its last line's time (within one second on 12-02).
- No line starts `k1-`.
- Step 5's after-form probe is not due: counts.json is `{"runs": 0, "tokens": 0, "pairs_collected": 0, "pairs_left_out": 0}`, and opened.md gives 2026-11-07T22:52:38+00:00, about 4.3 weeks against the 16-week point.
- Step 6: the kind is open with 0 runs, so no checkpoint line is due.

**D. The scans' "0 new records", as brief 113 step 7 defines it.** It holds for all seven scans.
- Model-Lab: `git ls-remote origin main` is 32f1010 (committed 2026-11-23), unchanged all week. The builder briefs on main are still 04, 24, 25, 90, 92, 97 and 103.
- Service-Desk: origin/main is 646b7a9, which `git ls-remote origin main` confirms is live. All 146 control files at the tip parse, and the latest timestamp in any of them is 2026-11-13T05:56:59.
- The /home/user/Service-Desk clone reaches back only to 2026-12-06T14:26Z, where `git log` shows every control file as added. So I made a tree-only scratch clone since 2026-11-29 (574 commits, holds last week's tip dc36690) and checked the whole week there:
```
$ git diff --name-status dc36690 HEAD -- 'reviews/*/_control/*.json'          (empty)
$ git log -m --since=2026-11-30T00:00:00Z --name-status HEAD -- 'reviews/*/_control/*.json'   (empty)
```
- At main's first-parent tip before each of the seven wakes, the control-file count is 146 and the hash of their tree entries is the same (f34c54710b7f...), so no file was added and removed between scans.

**E. The Service Desk's P-005-S-018-builder-*.md and P-005-S-020-builder-*.md records.**
- They are outside brief 113's scan, which reads only control files in Service-Desk, so "0 new records" holds as defined.
- None of the six would be eligible under E-003 Step 2, which needs the brief text, the start commit and the model on record at dispatch.
  - None records a model; four say "No model names anywhere".
  - None has a `start:` line or a full commit id. The starting points are short ids in prose: 0e3c1676 (frame, sizing), 1988e329 (frame-3), 164d19ba (reader), 62549637 (reader-2).
  - The harness agrees for all six:
```
$ git -C /home/user/Service-Desk show origin/main:docs/briefs/P-005-S-018-builder-frame.md | python3 -I -B src/E-003/pair.py entry --source /dev/stdin --now 2026-12-07T18:40:41Z --kind built --repo Service-Desk
{"eligible": false, "reason": "no brief on record at dispatch", "entry": {}}
```
- Three would not be a "new piece" even with a full record: `-sizing` is read-only ("Write nothing, commit nothing"), and `-frame-2`, `-frame-3` are fix rounds, not round-1 submissions.
- `-frame` (S-018 pieces 1 and 3), `-reader` (S-020 piece A) and `-reader-2` (piece B) are built round-1 submissions in substance; they fail on the record alone.
- When each reached main (first-parent): sizing 12-04T13:49Z, frame and frame-2 12-05T00:11Z, frame-3 12-05T14:54Z, reader and reader-2 12-07T03:12Z.
  - `-reader` reached main after its round-1 verdict (reviews/S-020-pieces/_reviewer-reader-round1.md, committed 12-06T23:46Z).
  - `-frame` reached main together with `-frame-2`, which answers its round-1 reviews.
  - So for those two, Step 2's "written at dispatch, before the piece's round-1 verdict" is not shown on main either.

**F. The Orchestrator's wake lines (brief 124 steps 2, 3).** 6dddfc8 adds five lines at 2026-12-07T20:44:23Z.
- The listing names four repositories with the sheets repository absent; `ls /home/user` shows the same four.
- The wake was scheduled 20:43:00Z and queued 20:43:27Z, inside K7's hour.
- `k5: pass` follows `marker: gone (new machine)` and is supported: `gh api repos/shumpmaster/Model-Lab/pulls/128` gives head cda5236 on `claude/p-001-model-lab-continue-ohykg9`, and sessions.md is in that tree.
- "#128 still open" is true: the same call gives `state: open`, `draft: false`, base main.
- k1-records.md already lists the session file, so no path is due.
- `date -u` here gave 20:49:01Z at the start, so no record is dated ahead of the clock.

**G. Full suite and check_all on a test merge.** Throwaway copy /tmp/claude-0/s/606436533271/scratchpad/rev-w5-throwaway: main 32f1010 with 4d64998 merged `--no-ff`; the tree equals the pull request head's (425d43a). f4298cd is present.
```
$ python3 -I -B -m unittest discover -s tests/acceptance -p 'test_*.py'
Ran 228 tests in 78.156s
OK (skipped=1)
$ python3 -I -B -m unittest discover -s tests/E-003 -p 'test_*.py'
Ran 25 tests in 8.215s
OK
$ governance/checks/check_all.sh . HEAD^1 128      (exit 0)
OK: 47 commit(s) in HEAD^1..HEAD checked (4 merge(s) skipped, 0 exempt, 0 human)
OK: PR 128 (R1): 1 required verdict(s), all PASS
... 25 steps PASS ...
OK: all governance checks passed.
```
- That check_all run used a test merge committed as `test-merge <test-merge@example.invalid>`, standing for the owner's merge.
- My first run, with the test merge authored `orchestrator`, failed one step, and the cause was mine:
```
== record_checks merges --base HEAD^1
commit c55323c68289 by orchestrator (no Item: trailer) changes decisions/questions/P-001-built-records.md, docs/briefs/356-reviewer.md, ... outside status/**, dispatch-log/** and queue/**
```
  The rule limits what a first-parent commit by `orchestrator` on main may touch, and the owner merges this pull request, not the Orchestrator.
- `export.py verify` was not run: src/E-003/exports/built/ does not exist, so there is no INDEX (brief 124 step 3 makes it conditional).
- Logs: /tmp/claude-0/s/606436533271/scratchpad/rev-w5-acc.log, /tmp/claude-0/s/606436533271/scratchpad/rev-w5-e003.log, /tmp/claude-0/s/606436533271/scratchpad/rev-w5-checkall.log (the failed first run) and /tmp/claude-0/s/606436533271/scratchpad/rev-w5-checkall2.log.

### Findings

1. **Non-blocking (a risk to carry, larger than last week): real built round-1 work ran on the Service Desk this week, and none of it entered the comparison or was listed.**
   - S-018 pieces 1 and 3 (dispatched 12-04), S-020 reader piece A (12-06) and piece B (12-07) were each built and reviewed; reviews/S-020-pieces/ also holds a shell piece's round 1 with no builder record on main.
   - S-001 AC2 says a piece with no dispatch record "does not enter and is listed". Brief 113 does not read these files, so nothing lists them.
   - Brief 357 would not catch them once merged: its step 1 matches `<n>-builder*.md`, and these are named `P-005-S-0xx-builder-*.md`. `git ls-tree --name-only origin/main docs/briefs/ | grep -cE '/[0-9]+-builder'` on Service-Desk gives 0.
   - Brief 113 lists but never runs a piece first found more than 7 days after dispatch, so the 12-04 pieces are lost to the comparison after 12-11, and the 12-06 and 12-07 ones within the following days.
   - The kind has been open 4.3 weeks with 0 pairs, while eligible-in-substance work passes unseen.

2. **Non-blocking: the Orchestrator's wake lines record no fetch this week.**
   - Brief 124 step 2 puts `git fetch` Model-Lab between the listing and the marker, "recording each result as a line"; earlier weeks' marker line said "fetched Model-Lab", this week's does not.
   - The fetch did happen: the copy's `origin/claude/s-001-built-work-t14hmx` is 4d3beac, committed 18:40:41Z today. Only the record is short.

3. **Non-blocking: this round's Reviewer brief is not in the copy, and the pull request's body does not yet name the fifth week.**
   - `ls docs/briefs | sort -n | tail -1` gives 361-reviewer.md, which is round 2's brief. Brief 124 step 3 asks for a Reviewer brief at the next number, and I could not check it was recorded at hand-out (LL-04).
   - The body's title and Tasks cover the third and fourth weeks; all five ticks are true today. Once 4d64998 is pushed, the body needs the fifth week and this round, or its opening paragraph will not describe what the pull request holds.
   - check_all's `PR 128 (R1): 1 required verdict(s), all PASS` reads reviews/128/reviewer.md as it stands, which covers rounds 1 and 2 only until this return is recorded.

4. **Non-blocking: the served Reviewer model differs from the one brief 124 names.** Brief 124 asks for claude-fable-5-1; this session is served claude-fable-5-2. It is still a different model from the builder line (D-056), as in rounds 1 and 2.

### Six-part contract

- **Changed:** nothing in fix-w5, /home/user/Model-Lab or /home/user/Service-Desk; `git status --short` is empty in both the copy and Service-Desk. In the scratch folder I created:
  - /tmp/claude-0/s/606436533271/scratchpad/rev-w5-throwaway (two local test-merge commits, c55323c and fa79272, never pushed);
  - /tmp/claude-0/s/606436533271/scratchpad/rev-w5-sd.git (a tree-only clone of Service-Desk main since 2026-11-29);
  - /tmp/claude-0/s/606436533271/scratchpad/rev-w5-ctl.txt and the four logs named in G.
- **Why:** brief 124 step 3 requires a Reviewer round when a landing joins an open pull request.
- **Verified:** checks A to G above.
- **Undone:**
  - `export.py verify` was not run, as there is no INDEX.
  - Brief 124 step 5 (counts cards) was not in the task and I did not check it.
  - I did not re-review anything at or before cda5236; I confirmed only that authors and the diff since then are as described.
  - I could not check the work session's marker, hook or listing claims beyond their form; they are that session's own observations.
- **Needed outside my surface:**
  - Finding 1: the owner's merge of #128 and the two messages under brief 357, plus a decision on the Service Desk's record naming or brief 357's pattern, before 12-11 if the 12-04 pieces are to be listed in time.
  - Finding 2: a fetch line in next week's wake record.
  - Finding 3: this round's brief recorded, and the pull request body updated on push.
- **Open questions:**
  1. Should the S-018 and S-020 pieces of 12-04 to 12-07 get `not-eligible` lines in scan.tsv under AC2 once brief 357 is in force, as it provides for the work of 2026-11-22?
  2. Should brief 357 match `*-builder*.md` in Service-Desk, or should the Service Desk rename to `<n>-builder.md`? As written, the two do not meet.
  3. The Service Desk's fix-round records (`-frame-2`, `-frame-3`) share the `builder` name with round-1 hand-outs. Does a wider pattern need a rule to tell them apart, beyond brief 357's "same start commit and same brief" test?

## Round 4 (commit f29f15b)

Round 4 on pull request #128: nothing added since 3969ee8 is refuted, and there is no blocking finding. Reviewed at HEAD f29f15b in /tmp/claude-0/s/606436533271/scratchpad/fix-w6, against main at 32f1010. Six non-blocking findings follow the checks; findings 1 and 4 are the ones to carry as risks.

### What I checked

**A. The range and K5's surface guard.**
```
$ python3 -I -B governance/checks/surface_guard.py diff --range 4d3beac..HEAD^2 --branch claude/s-001-built-work-t14hmx
OK: 13 commit(s) in 4d3beac..HEAD^2 checked (0 merge(s) skipped, 0 exempt, 0 human)      (exit 0)
```
- The landing merge f29f15b has parents 3b41c70 and 55e7e69; `git merge-base 3969ee8 55e7e69` is 4d3beac, so the 13 commits are exactly the new week.
- `git ls-remote origin` gives 55e7e69 for `claude/s-001-built-work-t14hmx`, so the merge took the pushed tip. It gives 3969ee8 for the push branch and 32f1010 for main.
- All 13 are by `builder <builder@agents.invalid>` as author and committer, each ending `Agent-Session: session_01QBwHGN9msBbxxLA7UJmFtP/builder-113` and `Spec: S-001`. No message in 3969ee8..HEAD holds a model name or co-author line (grep count 0).
- Each touches only `src/E-003/records/built/session-session_01QBwHGN9msBbxxLA7UJmFtP.md`.

**B. The merge and the Orchestrator's commit.**
- `git diff --name-status HEAD^1 HEAD` shows only that session file as `M`, and `git show --remerge-diff HEAD` is empty, so the merge is clean with nothing added by hand.
- f29f15b and 3b41c70 are authored `orchestrator <orchestrator@agents.invalid>`, committer `Claude <noreply@anthropic.com>`, with the bare `Agent-Session: session_01QBwHGNPFytF6t2VG6mnugn` trailer.
- 3b41c70 touches only reviews/E-003/built/sessions.md (5 lines added).
- `git diff --stat 3969ee8 HEAD` is two files, 46 insertions and 0 deletions; scan.tsv, counts.json and opened.md are unchanged.

**C. The seven work-session wakes, 2026-12-08 to 2026-12-14 (brief 113 steps 1, 5, 6).**
- Each opens with `listing: shumpmaster/Service-Desk, shumpmaster/Model-Lab`, with no third repository and no sheets repository.
- Each `wake:` line shows arrival 18 to 32 seconds after 18:40:00Z, inside K7's hour.
- The six wakes of 12-09 to 12-14 each have `marker: present (machine not new); fetched Model-Lab and Service-Desk; hook present` and the `scan: 0 new records` line.
- 12-08 is the new machine:
  - Its lines are `marker: gone (machine new); both clones present, Model-Lab on claude/s-001-built-work-t14hmx at 4d3beac, equal to the pushed branch, records intact`, then `k5: pass`, then the hook added again, then the scan.
  - 4d3beac was the pushed tip then (round 3 confirmed it by `ls-remote`), so the K5 line agrees with what I can see.
  - It is the file's first `k5:` line, so it is the check, as step 5 says.
  - What it leaves unrecorded is finding 2.
- All 41 new lines are in the `<UTC time> <word>: ...` form, times never decrease, and each commit's committer time equals its last line's time. No new line starts `k1-`.
- Step 5's after-form probe is not due: counts.json is `{"runs": 0, "tokens": 0, "pairs_collected": 0, "pairs_left_out": 0}`, and opened.md gives 2026-11-07T22:52:38Z, about 5.3 weeks against the 16-week point.
- Step 6: the kind is open with 0 runs, so no checkpoint line is due.

**D. The unscheduled turns, and whether step 5's "every turn" binds them.**
- **My reading: the listing and the marker bind every turn; the fetch and the scan bind wakes only.**
  - Brief 113 step 5 opens "Every turn (every wake), in this order", and step 1's listing is "before anything else".
  - S-001 K5 (specs, line 182) splits it: "each wake starts with the session's listing and a fetch of what it pushed", while the marker is one the session "writes in its scratch folder at each turn".
  - The scan is step 7's, triggered by step 4's wake prompt, and E-003 Step 3 says "At each daily wake".
- On that reading the five turns carrying a `turn: unscheduled` line comply: each has its own `listing:` line, then `marker present (machine not new); hook present; no scan this turn`, and each was committed and pushed.
- On the strictest reading of step 5 (all four items every turn), those five lack a fetch. Nothing depends on it, since no scan ran in them and the next wake fetched.
- The brief's wording should be settled so this is not re-argued weekly (open question 1).

**E. The scans' "0 new records", as brief 113 step 7 defines it.** It holds for all seven scans.
- Model-Lab: origin/main is 32f1010 all week (`ls-remote` confirms). The builder briefs on main are still 04, 24, 25, 90, 92, 97 and 103.
- Service-Desk: origin/main is 131984f (2026-12-11T23:53:54Z), which `git ls-remote origin main` confirms is live. The clone is now at full history (4,680 commits, no shallow file), and last week's tip 646b7a9 is an ancestor.
```
$ git diff --name-status 646b7a9 origin/main -- 'reviews/*/_control/*.json'          (empty)
$ git log -m --since=2026-12-07T00:00:00Z --name-status origin/main -- 'reviews/*/_control/*.json'   (empty)
```
- At main's first-parent tip before each of the seven wakes (646b7a9 through 12-11, 131984f from 12-12), the control-file count is 146 and the hash of their tree entries is the same (f34c54710b7f), so none was added, removed or changed between scans.

**F. The Service Desk's P-005-S-020-builder-home-*.md records under E-003 Step 2.**
- They are outside brief 113's scan, which reads only control files in Service-Desk, so "0 new records" holds as defined.
- **None of the three (`-home`, `-home-2`, `-home-3`) would be eligible.** Step 2 needs the brief text, the start commit and the model on record at dispatch, before the round-1 verdict.
```
$ python3 -I -B src/E-003/pair.py entry --source <origin/main's P-005-S-020-builder-home.md> --now 2026-12-12T18:40:55Z --kind built --repo Service-Desk
{"eligible": false, "reason": "no brief on record at dispatch", "entry": {}}
```
  The same answer comes back for `-home-2` and `-home-3`, and for `-shell`, which arrived with them.
- `-home` (S-020 piece D, the sizing order's piece 9, dated 7 December) is a built round-1 submission in substance. It fails on the record:
  - it has no model (it says "No model names");
  - it has no `start:` line, and its starting point is a short id in prose (`b92d9822`);
  - it reached main's first-parent line at 5a7e175c (2026-12-11T23:47Z), in the same merge as its round-1 verdict (reviews/S-020-pieces/_reviewer-home-round1.md, a FAIL, written 12-07T23:52Z). So "written at dispatch, before the piece's round-1 verdict" is not shown on main, though on its records branch the brief (ef4ec33b, 12-07T15:21Z) does predate the verdict.
- `-home-2` and `-home-3` are not briefs for new pieces: each is a short list headed "Chief of Staff rulings for piece 9 round 2" (and round 3), so they are fix rounds, with no start or model.
- `-shell` (piece C) is in the same position as `-home`: built round 1 in substance, short id `07a461ff`, no model, and its round-1 verdict (12-07T15:01Z) predates its brief record's own commit (12-07T15:21Z).

**G. The Orchestrator's wake lines (brief 124 steps 2, 3).** 3b41c70 adds five lines at 2026-12-14T20:43:54Z.
- The listing names four repositories with the sheets repository absent; `ls /home/user` shows the same four.
- The wake was scheduled 20:43:00Z and queued 20:43:15Z, inside K7's hour.
- The marker line reads `marker: present (machine not new); fetched Model-Lab`, so no `k5:` line is due and the fetch is recorded this week (round 3's finding 2 is answered).
- "#128 still open" is true: `gh api repos/shumpmaster/Model-Lab/pulls/128` gives `state: open`, `draft: false`, base main, head 3969ee8.
- k1-records.md already lists the session file, and the landing brings no new one, so no path is due.
- `date -u` here gave 20:45:13Z at my start, so no record is dated ahead of the clock.
- The correction line is finding 5.

**H. Full suite and check_all on a test merge.** Throwaway copy /tmp/claude-0/s/606436533271/scratchpad/rev-w6-throwaway: main 32f1010 with f29f15b merged `--no-ff` as `test-merge <test-merge@example.invalid>` (433ba5b); its tree equals f29f15b's (cbedc78). f4298cd is present and the clone is not shallow.
```
$ python3 -I -B -m unittest discover -s tests/acceptance -p 'test_*.py'
Ran 228 tests in 60.016s
OK (skipped=1)
$ python3 -I -B -m unittest discover -s tests/E-003 -p 'test_*.py'
Ran 25 tests in 6.080s
OK
$ governance/checks/check_all.sh . HEAD^1 128      (exit 0)
OK: 65 commit(s) in HEAD^1..HEAD checked (5 merge(s) skipped, 0 exempt, 0 human)
OK: PR 128 (R1): 1 required verdict(s), all PASS
... 25 steps PASS, 0 FAIL ...
OK: all governance checks passed.
```
- `export.py verify` was not run: src/E-003/exports/ does not exist, so there is no INDEX (brief 124 step 3 makes it conditional).
- Logs: /tmp/claude-0/s/606436533271/scratchpad/rev-w6-acc.log, /tmp/claude-0/s/606436533271/scratchpad/rev-w6-e003.log, /tmp/claude-0/s/606436533271/scratchpad/rev-w6-checkall.log.

### Findings

1. **Non-blocking (a risk to carry, a third week running): real built round-1 work on the Service Desk again passed unseen and unlisted.**
   - S-020 pieces C (shell) and D (home), both dispatched 12-07, were built and reviewed over three rounds; neither entered the comparison nor has a scan.tsv line. S-001 AC2 says a piece with no dispatch record "does not enter and is listed".
   - Brief 357, the fix, is inside #128, which is still open, so it is not in force.
   - Even in force it would not find them: `git ls-tree --name-only origin/main docs/briefs/ | grep -E '/[0-9]+-builder'` on Service-Desk is empty, while 14 files match `P-005-*-builder*`.
   - Both pieces are date-only records of 12-07, so their 7-day window closed at 12-14T00:00Z. They can now only be listed, never run.
   - The kind has been open 5.3 weeks with 0 pairs.

2. **Non-blocking: the 12-08 wake records neither the marker's rewrite nor a fetch.**
   - Brief 113 step 5 orders: K5 line, "then write the marker again; `git fetch` Model-Lab and Service-Desk". The 12-08 lines go from `k5: pass` to the hook and the scan (session file lines 140 to 143).
   - The marker was in fact rewritten, since the next turn (12-09T00:56Z) reads `marker present`. The fetch is not shown.
   - The scan's result does not depend on it: both mains were unchanged at that time (check E). Only the record is short, the same kind of gap as round 3's finding 2 on the Orchestrator's side.

3. **Non-blocking: the record shows five unscheduled turns, not six.**
   - `grep -c 'turn: unscheduled'` on the session file gives 5 (12-09T00:56Z, 12-10, 12-11, 12-12, 12-14).
   - The sixth commit, da20164 (12-08T18:41:32Z), adds one line, `hook: loaded (this session's mods turned on by its permission mode)`, 11 seconds after the wake's commit, with no `listing:` and no `turn:` line.
   - If that was a separate turn, it lacks step 1's listing ("before anything else"), which on my reading binds every turn. If it was the tail of the wake turn, the record is complete and the count is five. The record does not say which.

4. **Non-blocking (a risk for the owner to confirm): the hook was re-added and loaded without the owner acting this time, and I cannot verify the permission.**
   - On 2026-11-08 the install was first "refused ... by this session's permission check (Self-Modification)", then "added on the owner's permission", then "loaded (the owner turned on this session's mods)" (session file lines 16, 19, 20).
   - On 12-08 the lines read "added again on the owner's earlier permission, same code, validates" and "loaded (this session's mods turned on by its permission mode)" (lines 142, 144).
   - Brief 113 steps 5 and 8 do tell the session to add the hook again whenever it is gone, so the act is within the brief. But the owner's permission exists only as the session's own lines, with no record under decisions/, and this time nothing shows the owner turning the mods on.
   - No pair has run, so nothing landed depends on the hook yet. It should be confirmed before the first pair does.

5. **Non-blocking: the usage correction is recorded beside the line it corrects, and I cannot verify its figures.**
   - sessions/chief-of-staff/session_01QBwHGNPFytF6t2VG6mnugn.jsonl line 22 still holds `"reported": {"tokens": null, "tool_uses": null, "duration_ms": null}`; the correction (85,352 tokens, 19 tool uses, 321,768 ms) is a line in reviews/E-003/built/sessions.md only.
   - The figures appear nowhere else in the copy (`grep -rIl '85,352\|321,768'` gives only sessions.md), so they are the Orchestrator's own report of the tool's return.
   - They are consistent: 321,768 ms from the recorded start 20:49:00Z ends 20:54:22Z, before the recording commit 3969ee8 at 20:54:48Z.
   - The same session line says `"ended": "2026-12-07T21:00:00Z"`, which is after the commit that recorded it. The correction does not mention that.

6. **Non-blocking: this round's Reviewer brief is not in the copy, the pull request body stops at the fifth week, and the served model differs from the one asked.**
   - `ls docs/briefs | sort -n | tail -1` gives 362-reviewer.md, round 3's brief. Brief 124 step 3 asks for a Reviewer brief at the next number, and I could not check it was recorded at hand-out (LL-04).
   - The body's title and Tasks cover the third to fifth weeks. All six ticks are true today; once f29f15b is pushed the body needs the sixth week and this round.
   - check_all's `PR 128 (R1): 1 required verdict(s), all PASS` reads reviews/128/reviewer.md as it stands, which covers rounds 1 to 3 until this return is recorded.
   - Brief 124 asks for claude-fable-5-1; this session is served claude-fable-5-2. It is still a different model from the builder line (D-056), as in earlier rounds.

### Six-part contract

- **Changed:** nothing in fix-w6, /home/user/Model-Lab or /home/user/Service-Desk; `git status --short` is empty in the copy and in Service-Desk. In the scratch folder I created:
  - /tmp/claude-0/s/606436533271/scratchpad/rev-w6-throwaway (one local test-merge commit, 433ba5b, never pushed);
  - four copies of Service-Desk brief records read with `git show`: /tmp/claude-0/s/606436533271/scratchpad/rev-w6-home.md, /tmp/claude-0/s/606436533271/scratchpad/rev-w6-home-2.md, /tmp/claude-0/s/606436533271/scratchpad/rev-w6-home-3.md, /tmp/claude-0/s/606436533271/scratchpad/rev-w6-shell.md;
  - the three logs named in H.
- **Why:** brief 124 step 3 requires a Reviewer round when a landing joins an open pull request.
- **Verified:** checks A to H above.
- **Undone:**
  - `export.py verify` was not run, as there is no INDEX.
  - Brief 124 step 5 (counts cards) was not in the task and I did not check it; reviews/E-003/built/cards-sent.md does not exist in the copy.
  - I did not re-review anything at or before 3969ee8.
  - I could not check the work session's marker, hook, listing or wake-arrival claims beyond their form and their agreement with commit times; they are that session's own observations. The same holds for the Orchestrator's usage figures (finding 5).
- **Needed outside my surface:**
  - Finding 1: the owner's merge of #128 and the two messages under brief 357, plus a decision on the Service Desk's record naming or brief 357's pattern.
  - Finding 2: the marker's rewrite and the fetch recorded on any future new-machine wake.
  - Finding 4: the owner's confirmation that the 11-08 hook permission covers a re-install on a new machine.
  - Finding 6: this round's brief recorded, and the pull request body updated on push.
- **Open questions:**
  1. Should brief 113 step 5 be reworded to say which items bind an unscheduled turn? My reading is listing and marker every turn, fetch and scan at wakes; the brief's "Every turn (every wake)" can be read either way.
  2. Was da20164 a separate turn? If so it needs a listing line by the rule in question 1.
  3. What is reloading the work session's mods and starting a turn after five of the seven wakes, and at 00:56Z on 12-09? The record gives "mods reloaded" as the cause but not what triggers it.
  4. Should the S-020 shell and home pieces of 12-07 get `not-eligible` lines in scan.tsv under AC2 once brief 357 is in force, as it provides for the work of 2026-11-22?
  5. Should the session-lines file itself carry the corrected figures and a corrected end time, or is a correction line in sessions.md the intended form?
