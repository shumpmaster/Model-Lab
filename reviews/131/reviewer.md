Verdict: PASS

Reviewed: `origin/main..HEAD` at 5cc77fa, where main is f5a4306. It changes `.github/workflows/desk-ready-list.yml`, adds L-0012 and updates the digest's count.

1. **The commit named.** DESK_COMMIT moves from ff28a3ef to 1b7d12e9dc6ce42fb12fdf4720ac807a0b802ad2. That is the merge commit of Service-Desk's #644, and it is on that repository's main.

2. **The same job as Service-Desk's.** The file differs from Service-Desk's new one in a single line: the workflows whose failure on main starts it. Here they are `governance, scrub-proof`, as before. Both exist here; `desk-build` doesn't, and is rightly left out.

3. **Permissions, actions and starts.** None of them change. The first job may only read, and only the second may write to the repository. Every action is named by its full commit. I couldn't compare those commits with their release tags from here, but this change touches none of them.

4. **A wrong or half set.** By reading, the second job takes only files whose names and parts fit. The plain list goes up last, and the desk goes by that file, so an upload cut short isn't taken for a set. Today's desk asks for version 2 exactly and can't pick up a version 3 file.

5. **Files today's desk still reads.** I ran the job's own clearing rule on this project's release, with four made-up version 3 sets added. It kept the version 2 set (f5a4306) and both version 2 small files. Of the files there now, it cleared only the old version 1 set, which the desk no longer reads.

6. **A stale set.** After this merge no new version 2 files are made. Until the preview deploy, today's desk starts from a list that grows older and has more to read from GitHub itself. This is expected, and a reason not to leave the deploy long.

7. **A red end.** By reading, when the newest records fail their proof, the job turns red only after the files are handed over, and the second job still runs. The set stays up, as Service-Desk's S-038 asks in AC5.

8. **The record.** L-0012 is true: what changes, which commit it replaces (L-0011 names ff28a3ef), and that the rest of L-0011 stands. It cites Service-Desk's L-0313, which reaches that repository's main only with its own pull request, so that one should be merged first.

9. **Governance checks.** One is red, `record_checks merges`, because the Orchestrator's commit 5cc77fa changes the ledger and digest directly. Service-Desk's pull request has the same finding. Nothing else failed.

Not checked: the job's first real run on GitHub, the Builder's dry runs, and the pull request's text, which I haven't seen.

Open questions:
- None that stops the merge. Before the desk's preview deploy is approved, someone should see that the first run here ended green and that a full version 3 set and small file are on the release.
