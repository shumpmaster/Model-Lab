Ruling: pause the built-work comparison's scheduled tasks, and the failing orchestrator workflow
Question: none filed (asked in conversation on 2026-12-14, when the Orchestrator offered a pause after six empty weeks; recorded here as an owner's ruling given in session)
Milestone: M4

Asked: 2026-12-14, in the Chief of Staff's session session_01QBwHGNPFytF6t2VG6mnugn, at the sixth weekly landing: the comparison had been open 5.3 weeks with no pair, and each week spent a Reviewer run on an empty landing (reviews/128/reviewer.md, round 4). Answered 2026-12-16. Reversible.

## The owner's words, verbatim
"Yeah put a pause on things I keep getting messages that runs are failing."

## How it is carried out (2026-12-16)
- The work session's daily wake, trig_01Ly4MwoSH8mmNUhcyLZigPj, and the Orchestrator's weekly landing, trig_01J5SiTVH9uNmSuUgsiuJsum, are disabled (update_trigger, enabled false). Both sessions stay as they are; nothing is deleted.
- The failing messages came from Model-Lab's GitHub workflow "orchestrator" (.github/workflows/orchestrator.yml), which runs every 30 minutes on main and has refused at every run seen: "the repository variable TOKEN_ENVIRONMENT is not set ... see docs/SETUP.md (model S-016 AC5)". It is not part of the fair test. It is disabled in the repository's Actions settings (`gh api -X PUT repos/shumpmaster/Model-Lab/actions/workflows/403719843/disable`); its file is unchanged.
- To resume: enable both scheduled tasks (update_trigger, enabled true); and, before enabling the workflow again (`.../actions/workflows/403719843/enable`), set the repository variable TOKEN_ENVIRONMENT as docs/SETUP.md says, or it fails again.
- While paused, built work handed out in either repository is not scanned, and a piece first found more than 7 days after its dispatch can no longer enter (E-003 Step 2). Pull request #128 (weeks 3 to 6 and brief 357) stays open for the owner.
