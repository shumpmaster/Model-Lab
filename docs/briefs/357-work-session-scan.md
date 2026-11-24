# Brief 357 — builder (the work session's lead) — the scan also reads the Service Desk's brief records

session: session_01QBwHGNPFytF6t2VG6mnugn (writes this brief; it adds to brief 113 for the running work session, session_01QBwHGN9msBbxxLA7UJmFtP)
model: as brief 113.
start: as brief 113; each pair starts from its own piece's start commit
manifest: none. This brief records no pack manifest, so neither S001_BLIND_MANIFEST (J8) nor S001_ANALYSIS_MANIFEST (J7) is set for it.
recorded: at hand-out, 2026-11-24 (LL-04, LL-24)

## The owner's messages
To the work session:

> Brief 357 adds to your brief: Model-Lab docs/briefs/357-work-session-scan.md at <the commit the Chief of Staff gives>, SHA-256 <the SHA-256 the Chief of Staff gives>. Read it from your Model-Lab checkout and follow it with brief 113.

To the Service Desk's Chief of Staff session, the section "The record at hand-out" below, with this line before it:

> On the owner's ruling (Model-Lab decisions/questions/P-001-built-records.md, carrying out Build-gate term 9): from now on, each time you hand out built work to a builder helper, first write this record and commit it to main's line as you land records.

## The record at hand-out (the Service Desk)
For each builder helper handed built work (a stage or change of a spec), before the helper starts, write `docs/briefs/<n>-builder.md` in the Service Desk (`<n>` the next free number there), holding these lines in this order, then the brief:

```
# Brief <n> — builder — <one-line task>

session: <your session id>
model: <the model the helper is started on, its full id, such as claude-opus-5-5>
start: Service-Desk@<the full 40-character commit the helper starts from>
recorded: at hand-out, <date, YYYY-MM-DD>

## Brief

<the brief, exactly as the helper is given it>
```

The record must be committed before the helper's round-1 submission is checked, and land on the Service Desk's main within 7 days of the hand-out, or the piece cannot enter (E-003 Step 2; brief 113 step 7). A record that names S-001 or E-003 never enters.

## Brief

You are the work session's lead (brief 113). This adds to brief 113's step 7, the scan, and changes nothing else.

1. At each scan, also list the files added to the Service Desk's origin/main under `docs/briefs/` whose name matches `<n>-builder*.md`, since your last scan, and run `python3 -I src/E-003/pair.py entry --source <the file, read with git show into a scratch file> --now <now> --kind built --repo Service-Desk` on each, as step 7 does for Model-Lab's. The rest of steps 7 to 10 applies unchanged.
2. Once, at the first scan after reading this brief, write a line to `scan.tsv` for the Service Desk's built work of 2026-11-22 (the S-014 card fix, Service-Desk pull requests #464 and #465): found-at, `Service-Desk`, `-`, `2026-11-22T00:00:00Z`, `not-eligible: no record at dispatch of the brief, start commit and model`, `-` (S-001 AC2; E-003 Exclusions 6). It is the one piece found without a record; list any other you are told of the same way.
3. Record in your session file the line `<UTC time> brief 357: read at <its commit>, SHA-256 <its SHA-256>`.
