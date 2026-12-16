# Brief 357 — builder (the work session's lead) — the scan also reads the Service Desk's brief records

session: session_01QBwHGNPFytF6t2VG6mnugn (writes this brief; it adds to brief 113 for the running work session, session_01QBwHGN9msBbxxLA7UJmFtP)
model: as brief 113.
start: as brief 113; each pair starts from its own piece's start commit
manifest: none. This brief records no pack manifest, so neither S001_BLIND_MANIFEST (J8) nor S001_ANALYSIS_MANIFEST (J7) is set for it.
recorded: at hand-out, 2026-11-24 (LL-04, LL-24); redrafted the same day on the Critic's round 1 (reviews/P-001-built-records/critic.md), before any hand-out

## The owner's messages
To the work session:

> Brief 357 adds to your brief: Model-Lab docs/briefs/357-work-session-scan.md at <the commit the Chief of Staff gives>, SHA-256 <the SHA-256 the Chief of Staff gives>. Read it from your Model-Lab checkout, check its SHA-256 as brief 113 says for your brief (if it differs, stop and tell me), and follow it with brief 113.

To the Service Desk's Chief of Staff session, the section "The record at hand-out" below, with this line before it:

> On the owner's ruling (Model-Lab decisions/questions/P-001-built-records.md, carrying out Build-gate term 9): from now on, each time you hand out built work to a builder helper, first write this record. The Service Desk's docs/briefs/README.md asks the session that sends a task to keep one record of it, `<task-id>.md`; for built work, this record, in the form below that the work session reads, is that one record, in place of a `<task-id>.md` file. Add to the README, the first time, the line given at the end of the section below.

## The record at hand-out (the Service Desk)
- **One record per hand-out, by the session that hands it out.** The session that starts a builder helper on built work (a stage or change of a spec) writes the one record for it, in the Orchestrator's role, which owns docs/** in the Service Desk (governance/SURFACES.md); for built work it replaces the README's `<task-id>.md` file, so no other record is written for the same hand-out.
- **Where and what.** `docs/briefs/<n>-builder.md` in the Service Desk, `<n>` the next number free on its main and on its open branches, holding these lines in this order, then the brief:

```
# Brief <n> — builder — <one-line task>

session: <your session id>
model: <the model the helper is started on, its full id, such as claude-opus-5-5>
start: Service-Desk@<the full 40-character commit the helper starts from>
recorded: at hand-out, <the hand-out's date, YYYY-MM-DD, UTC>

## Brief

<the brief, exactly as the helper is given it>
```

- **The brief holds no line starting `## `:** the harness reads the brief up to the next such line, so give the helper a brief whose headings use `###` or plain words. It names at most one working folder by absolute path (the harness replaces that one with each copy's path).
- **When.** Write the record before the helper starts, dated that day, and land it on the Service Desk's main the same day: the work session finds it at its next daily scan (18:40 UTC), and the piece enters only if that scan is within 7 days of 00:00 UTC of the recorded date and the record's date is not after the round-1 verdict (E-003 Step 2; brief 113 step 7; src/E-003/pair.py entry). A record that names S-001 or E-003 never enters.
- **The README's line**, added once: `For built work handed to a builder helper, the one record is docs/briefs/<n>-builder.md in the form Model-Lab's docs/briefs/357-work-session-scan.md gives ("The record at hand-out"), in place of <task-id>.md; Model-Lab's fair test reads it (decisions/questions/P-001-built-records.md there).`

## Brief

You are the work session's lead (brief 113). This adds to brief 113's step 7, the scan, and one line type to your session file, and changes nothing else.

1. At each scan, also list the files added to the Service Desk's origin/main under `docs/briefs/` whose name matches `<n>-builder*.md` since your last scan, and run `python3 -I src/E-003/pair.py entry --source <the file, read with git show into a scratch file> --now <now> --kind built --repo Service-Desk` on each, as step 7 does for Model-Lab's. If two records hold the same start commit and the same brief, the later one is listed `not-eligible: a second record of one hand-out` and never started. The rest of steps 7 to 10 applies unchanged.
2. Once, at the first scan after reading this brief, write one line to `scan.tsv` for the built work of 2026-11-22 that landed in the Service Desk's pull requests #464 and #465, which no scan could find: the time of that scan, `Service-Desk`, `pull requests #464 and #465`, `-` (no dispatch time on record), `not-eligible: no record at dispatch of the brief, start commit and model (decisions/questions/P-001-built-records.md)`, `-` (S-001 AC2; E-003 Exclusions 6).
3. Record in your session file the line `<UTC time> brief 357: read at <its commit>, SHA-256 <its SHA-256>`.
