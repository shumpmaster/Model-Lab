Verdict: FAIL

*The Critic on docs/briefs/357-work-session-scan.md and decisions/questions/P-001-built-records.md, brief 358 (docs/briefs/358-critic.md, on branch claude/p-001-model-lab-continue-ohykg9) for round 1; a session on a different model from the writer. Recorded verbatim by the Orchestrator, 2026-11-24. The first line is the latest round's verdict, and each round's verdict line is given here rather than in its section (LL-68).*

## Round 1 (commit 91241a2)

I read brief 357 against pair.py `entry` (read in full), brief 113, S-001, E-003 Step 2 and Exclusions 6, term 9, and reviews/128. All paths are in the fix-357 copy. I could not run the script, because I have no shell. I read `parse_brief_record`, `record_entry` and `cmd_entry` instead. The Service Desk checkout under /home/user has no docs/briefs builder files, so I could not look at its README or its existing records.

What holds up:
- The record form is one `entry` accepts, and it holds all three things E-003 Step 2 needs. `session`, `model`, `start` and `recorded` are parsed from the head, and `## Brief` gives the brief.
- `start: Service-Desk@<40 hex>` resolves with `--repo Service-Desk`.
- A full model id passes the MODEL pattern.
- `recorded: at hand-out, <date>` sets `recorded_at_handout`, and the dispatch time falls back to the recorded date. That matches the Orchestrator's sample run.
- Term 9 and E-003 Step 2 line 48 allow a Chief of Staff record that holds all three.
- "Names S-001 or E-003 never enters" is brief 113 step 7's rule.
- "Pieces handed out before the first record stay out" is supported by E-003 Step 2.

Findings:

1. **Blocking: the 7-day rule is stated differently from the script.**
   - Brief 357 says the record must "land on the Service Desk's main within 7 days of the hand-out".
   - The script, spec and brief 113 count it differently:
     - `entry` fails a piece when `--now` (the scan time) minus the dispatch time is more than 7 days (pair.py 187).
     - A date-only record counts as dispatched at 00:00 UTC of its date (e3lib `parse_time`; brief 113 step 7).
     - A record is "found" when the scan sees it, up to a day after it lands (brief 113 step 7; S-001 line 160).
   - A record handed out at 15:00 on day D and landed late on D+6 can be "late". So 7 days from the hand-out is not what is enforced.
   - Suggested fix: say "found by a scan within 7 days of the start of the recorded date (UTC), so land it the same day".

2. **Blocking: the round-1 rule is stated differently from the spec and script.**
   - Brief 357 says the record must be "committed before the helper's round-1 submission is checked".
   - E-003 line 48 and S-001 J2 say "before the piece's round-1 verdict".
   - The script compares only the recorded date, and the dispatch time, with the verdict time. It never looks at commit time.
   - Brief 113 step 8's audit uses `--round-1-verdict-at`, the committer date of the verdict record's first commit.
   - The brief's version is stricter than the spec, and it names a test no script runs. Restate it as the spec and brief 113 have it. The record is dated at hand-out and is not later than the verdict.

3. **Blocking: the form cuts the brief short.**
   - `parse_brief_record` reads the brief as the `## Brief` section, up to the next line that starts `## ` (regex `(?=^## |\Z)`).
   - The form says the brief goes in "exactly as the helper is given it". A builder brief with any `## ` heading is silently cut at that heading. Both arms then get a partial brief, and J2's "recorded brief text" is not met.
   - Briefs 113 and 357 happen to hold no inner `## `, so the sample would not show it.
   - Fix: tell the writer to keep `## ` headings out of the brief, or to put the brief in a form `entry` reads whole.

4. **Blocking: the listing of the 2026-11-22 pieces is not supported as written.**
   - Brief 357 calls the S-014 card fix, pull requests #464 and #465, "the one piece found without a record".
   - reviews/128 finding 1 lists six builder commits on 2026-11-22. Two are named "the baseline adapter" and "the card fix's handover package". They landed as #465 ("P-003: the card fix built (S-014)") and #464.
   - Open question 1 of that review asks whether "the S-014 card fix, the baseline adapter" are separate pieces. Nothing there shows one piece.
   - The `2026-11-22T00:00:00Z` dispatched-at time is an invented stand-in for a time nobody recorded.
   - The reason "no record at dispatch of the brief, start commit and model" rests on the Chief of Staff's own account in P-001-built-records.md. That file cites finding 1 for it, but finding 1 says (line 74) "I did not check whether some other record … qualifies".
   - Fix: list the work as the Reviewer found it, one line per piece or one line stated as "the built work of 2026-11-22, #464 and #465", with no "one piece" claim. Word the reason as the owner's ruling states it. Also correct the ruling's citation of finding 1.

5. **Blocking: two writers share one namespace, and the brief does not say what happens.**
   - You report the Service Desk's docs/briefs/README.md as holding "One file per builder dispatch … written by the orchestrator when the task is sent".
   - Brief 357 has the Chief of Staff write `docs/briefs/<n>-builder.md` there, take "the next free number", and the scan glob `<n>-builder*.md` picks up both writers' files.
   - If an Orchestrator record and a Chief of Staff record exist for one dispatch, the same piece enters twice.
   - If the Orchestrator's record has no start commit or model, it appears as a spurious not-eligible line.
   - Reviewer finding 1 says no such file was added in that window, so the README is not followed in practice.
   - The brief needs a rule: one record per dispatch, who writes it, and what the scan does if two share a start commit. The README or the ruling needs a matching line.

6. **Non-blocking: step 3 adds a session-file line type brief 113 does not list.**
   - Brief 113's session file holds `listing`, K lines and `k5` to `k7`.
   - Brief 357 item 3 adds a `brief 357: read at …` line, so "changes nothing else" is slightly off.
   - The owner's message also lacks brief 113's "if the SHA-256 differs, stop" instruction. Either state both or say "as brief 113".

7. **Non-blocking: scan.tsv line wording.** In item 2, "found-at" is a column name, not a value. Say "the time of that scan".

8. **Non-blocking: absolute paths in the brief.** Service Desk builder briefs often name absolute paths. `plan` refuses more than one folder unless `real_path` is given (brief 113 step 8). A short note to the Chief of Staff, to name one working folder at most, would prevent set-up faults.

Contract (six parts):
1. Goal: brief 357 makes the work session's scan read Service Desk builder-brief records, and fixes a form the Chief of Staff writes at hand-out.
2. Scope: the scan step, the record form, the 2026-11-22 listing and the session-file line.
3. Not changed: brief 113 apart from step 7 (finding 6 aside).
4. Evidence: the form passes `entry` (read, not run) and holds all three things. The timing rules (findings 1 and 2) and the listing (finding 4) do not match their sources.
5. Risks: a truncated brief (3), a duplicate piece (5), and a wrongly late or early record (1 and 2).
6. Result: FAIL on findings 1 to 5; findings 6 to 8 do not block.
