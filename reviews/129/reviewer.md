Verdict: PASS
Outcome: The job is safe to run with its write key: nothing a person can write reached a command, it clears only its own kind of file, and a failed run leaves the older lists in place.

This covers .github/workflows/desk-ready-list.yml at **7542286c** (#129, base main 32f10109). It is the only file changed, and it is byte for byte the file reviewed in Service-Desk #612. The verdict is on that file. The pull request's body still needs the corrections below before it is marked ready.

# Fix in the body first (no new commit needed)

1. **GitHub's pr-body check is red.** Three Context bullets have no `(source: …)`: the one on the two halves, the one on the fixed commit, and "It has not run on GitHub yet".
2. **The opening should say plainly what is being approved.** The second half gets GitHub's right to write to this whole repository, its code included, because GitHub offers nothing narrower (Service-Desk's S-027, J3). "The half that writes" does not tell the owner that.
3. **Undoing leaves one thing behind.** Removing the file and the release leaves the tag `desk-ready-list`, so it means removing three things.

The rest of the body is true. "It costs nothing" holds: Actions runs are free for public repositories (Service-Desk's S-027, Facts), and the job uses no paid service.

# What I tried, and what held

- **Rights.**
  - The workflow as a whole has none. The first job may read contents and pull requests. The second may write contents and nothing else.
  - The second job checks out nothing and runs no project code. Neither job uses a stored secret, only GitHub's temporary key, and no key is left on disk.
- **Injection.**
  - No `${{ }}` value is placed inside a shell script.
  - Artifacts with commands, a line break or an extra dash in their names, two pairs, or a mismatched pair were each refused before any release was made.
- **Pins.**
  - All four actions' commits match their named tags on GitHub.
  - The desk's code is pinned to Service-Desk 9eb18f03, which is on its main and holds the code I passed in Service-Desk #611.
- **Other workflows.** What a job does with GitHub's own key starts no other workflow, except by hand or by dispatch, and this job does neither. So its tag does not start orchestrator.yml, which runs on pushes with no branch limit.
- **A tag at a commit that changes workflow files.** GitHub refuses this only when the target differs from the default branch, and the job targets main's own head. If main gained another workflow change in the middle of the very first run, that run would fail red and the next would succeed.
- **Failures,** run with the second job's real steps against a stand-in release:
  - The first run, with no release, works.
  - A failure between the two uploads leaves older sets in place and a half set the desk never offers. The next run replaces or clears it.
  - A refusal from GitHub ends the run red and deletes no set.
- **Two runs.** One runs and one waits; a run under way is never cut short.
- **Clearing.** It touches only files on this one release whose whole name fits `<version>-<commit>-list|reads.json.gz`. Five near-miss names were left alone.

# Not blocking

4. A withdrawal started by hand can be dropped while it waits, if a newer run arrives. Check that such a run finished.
5. Clearing does not check who uploaded a file. Only a file named exactly in the job's form is at risk, and only someone who can already write here could put one there.
6. Re-running only the failed half of an old run can put an older set up as the newest, until main moves. Start a fresh run instead.

# What I ran

- Service-Desk's locked s027-job tests with all three projects' files in place, this commit's among them: **9 of 9 passed.**
- The first job's real steps on this commit, with pull requests and `gh` stood in for: a set of 1,906 events was made in about a second.
- GitHub's checks on this commit: pr-body red, as above. Governance is red only for the two missing verdicts, the reviewer's and the owner's (class R3).

# What I could not check

- Anything on GitHub's own machines: the first real release, the real uploads, and reading pull requests with the job's own key, which has no right to read checks.
- The repository's own Actions settings. If they forbid workflows from writing, the second job fails red.

I changed nothing in the repository, and my scratch folder is removed.
