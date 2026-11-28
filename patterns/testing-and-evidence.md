# testing-and-evidence (TE)
- TE2 WHEN a check cannot run -> report a missing required test, result or report as FAIL, a missing optional tool or service as SKIP, naming it. Why: missing evidence reads as a pass.
- TE3 WHEN only mocks or simulated fixtures cover a behaviour -> run it once on the real target (a window: seen on a signed-in desktop; a remote shell has none), else report it unverified. Why: mocks prove logic, not integration.
- TE4 WHEN you add a check, or one passes too easily -> make it fail once on purpose (remove the fix, or plant the bug in a throwaway copy) and see it report that. Why: an unproven check may test nothing.
- TE5 WHEN a shell check reads a test's result through a pipe -> check its own exit status (`set -o pipefail`) and match captured output (`out=$(cmd)`), not `| grep -q`. Why: pipes hide failures and fake them.
- TE6 WHEN you support an operating system you have no machine for -> test on a virtual machine of it; run hosted CI by hand only to confirm a commit that already passed. Why: remote runs are slow; failed ones alert the owner.
  Check: a check written where it cannot run is marked unproven and run on the first machine that can.
- TE7 WHEN a failure looks transient -> retry once, keep the first failure's output, report a pass as not reproduced, not fixed; to reproduce, loop the trigger by script, stop at the first fault, save its logs. Why: a passing retry proves no cause; logs rotate.
- TE8 WHEN you remove or trim tests -> keep the cases for malformed input, cancellation, cleanup and permission errors. Why: these catch the worst regressions.
- TE9 WHEN you write notes or a report -> label each statement observed, derived, inferred or unknown; a log or success status proves its own event, not its effect or lasting past a restart; a reviewer's finding stays inferred until a run confirms. Why: guesses harden into facts.
- TE10 WHEN you call a user-reported bug fixed -> replay the user's failure end to end and see it pass; where logs or internal state disagree with the user, trust the user. Why: internal state can look right while it fails.
- TE11 WHEN a pipeline will consume scarce human time or input -> first push a toy input through every stage, warnings on, until the last consumer accepts it and rejects mismatched input loudly. Why: a silent stage can discard input.
- TE12 WHEN a fault is intermittent with failure rate p -> prove the fix by A/B/A (fault without the fix, gone with it, back without it) with at least 4.6 / p clean runs per clean arm. Why: a few clean runs pass by luck.
- TE14 WHEN you add a user-facing capability -> wire it into the interface users drive in the same change and verify it there as a user; a path that works only sometimes is broken. Why: a hidden feature is not delivered.
  Check: a test fails when a capability is in neither the interface nor a developer-only list.
- TE15 WHEN a test needs the real environment -> start it as a user does, with each kind of setting a user's copy holds (sign-in method, config folder) and once on an empty home; test the shipped copy; restore prior state. Why: other settings change the answer.
- TE16 WHEN a test checks a terminal program or screen -> drive it through a pseudo-terminal, send keys only at the expected prompt, assert on a file it writes; else capture the screen before it stops and diff with a reference. Why: screens re-render and clear on exit.
  Check: start with one-time notices dismissed and test them on their own; one shown mid-test resizes or refocuses the screen under test.
- TE17 WHEN a test harness starts processes -> stop them all in a cleanup block that runs on every exit path (`finally`, `trap cleanup EXIT`); state that must survive a kill also needs SG2's marker. Why: failed runs leave servers running.
- TE18 WHEN checks fail -> make each print why (state, timings, log tail); if different ones fail from run to run, look first for one shared cause, in harness or product. Why: one fault fails many checks.
  Check: a time limit is a floor measured in the same run plus a margin, net of harness stalls.
