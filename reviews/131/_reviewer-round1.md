Verdict: FAIL

Reviewed: `origin/main..HEAD` at 5cc77fa. The job change is sound. The record has one thing to mend.

1. **To mend: L-0012 says the job "puts up the newest records as files of their own", and its title says the same. For Model-Lab it doesn't.** That file is made only when the packed records pass 1.5 MB; Model-Lab's are 1.18 MB. I ran the maker at the named commit on this project's main, and it made no such file. Service-Desk's S-038 says the same: the other two projects' "records aren't cut today". An earlier text of mine called this entry true. That was my mistake.

2. **What holds.**
   - The commit named is the merge commit of Service-Desk's #644.
   - Permissions, actions and starts don't change.
   - Half sets are refused, by reading.
   - The version 2 files today's desk reads are kept; I tried the clearing rule on this project's release.
   - A red end leaves the set up, by reading.

3. **Governance checks.** One is red, `record_checks merges`, because the Orchestrator's commit 5cc77fa changes the ledger and digest directly. Service-Desk's pull request has the same finding.

Not checked: the job's first real run on GitHub.
