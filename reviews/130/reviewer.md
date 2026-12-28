Verdict: PASS
Outcome: Model-Lab's list job is now Service-Desk's own, with only this project's check names different. It makes the smaller list and a small file of checks and deploys. It does not clear or hide the lists today's desk uses.

**Reviewed:** pull request #130 at 8549faef over main ddd904b8: the job's file, governance/checks/asks_merge.py, one sentence in docs/SETUP.md, L-0011 with its digests, and the pull request's text. This replaces the earlier review of the older job, kept as _reviewer-round1.md.

**Must fix:** nothing.

**What held**
- **The commit it names is right:** ff28a3efa09031262dd1237696e8a0f6feb2760b, Service-Desk's merge of #637, which I reviewed. The file and L-0011 name the same one.
- **Joining this branch's older commits brought nothing old back.** Since the version I read first, the job's file differs only in that one line.
- **Starts:** a push to main, each hour, by hand, and a failed or timed-out run of `governance` or `scrub-proof` on main.
- **Rights:** the first half only reads. It may now also read checks, statuses, deployments and runs, as L-0011 and the text say. The second half's right to write is unchanged, and it runs no project code.
- **Today's lists stay.** I ran the job's own clearing rule over 20 made-up merges, and no version 1 file was cleared.
- **asks_merge.py** takes model 3.11.0's own change to that file and nothing else. It does nothing until the owner grants asks-merge.
- **Public text:** I found nothing private in the entry, the sentence, the pull request's text or the commit messages.
- **The text** opens with "What this means for you" and leads with what falls short.

**Ran:** Service-Desk's locked job checks on this file. s033d-job: 7 of 7. s036-job: 7 of 7 with this project's check names, on the version before the one-line change. Also the ledger, digest and surface guard checks at this head; all pass.
**Not run:** the job on GitHub, or this project's full check suite here. GitHub's governance run on this head is red only because the two verdict files were missing.

**Waits on:** the owner's verdict, and Service-Desk's own one-line change, #638. The server reading that the first review waited for now comes after the preview's deploy, with the owner's yes (Service-Desk L-0263).

**Open questions:** none.
