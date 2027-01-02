# deploy-pipeline (DP)
- DP1 WHEN a file exists in several copies -> edit only its canonical source (the copy the others are generated from), then regenerate them. Why: hand-edited copies diverge.
- DP2 WHEN you deploy -> use one script that runs the tests, stops on failure, copies from the canonical source and installs on the target; list each artifact and target path in agent/TOOLS.md. Why: unnamed copy steps waste hours.
- DP3 WHEN the user starts the target the same way each time (app launch, virtual machine start) -> trigger the deploy from that start. Why: the user always runs the latest copy.
- DP4 WHEN you are about to say a fix is ready or ask the user to try it -> first ship it through the channel their installed copy updates from (release, pre-release, deploy). Why: users run the installed copy, which a pushed commit does not reach.
  Check: on the shipped copy, its version, a `diff` with the source, a smoke test and a real end-to-end test.
- DP5 WHEN the installed version is new but the behaviour is old -> check the other deployed pieces (launch settings, startup files, caches) before the binary. Why: a stale side file overrides the binary.
- DP6 WHEN you tag a release -> tag only a commit whose checks you saw pass: the whole local run and its hosted run where one exists; on a failed or missing status open the run, it may still be running. Why: a tag is permanent; a bad one burns the version.
- DP7 WHEN you write CI configuration -> first the reason and minutes TK11 asks for; pin runner images to a version (`ubuntu-24.04`) instead of `-latest`. Why: image updates break builds overnight.
- DP8 WHEN CI refuses a run for quota or billing -> stop all CI work and report it; change no billing setting. Why: continuing can cost money.
- DP9 WHEN you install third-party code that runs unattended on a target (service, scheduled job) -> test it with its input empty or failing; keep any fix as a versioned patch in the repository. Why: unhandled failures become busy loops.
- DP10 WHEN you start a hosted run while an earlier run of its branch is queued or running -> cancel the earlier one. Why: obsolete runs burn the plan's minutes.
- DP11 WHEN a change is to count as done -> its checks pass on the developer's machine, and its hosted run, if any, is green with no warning annotation. Why: deprecations and red runs that nobody reads pile up.
  Check: a tool, not a person, compares action majors and runner images with their latest releases.
- DP12 WHEN a hosted check fails after the same check passed locally -> first make the local run reproduce it (fresh clone, runner environment, load), then fix the product; push once, when it passes there. Why: patching by push turns CI into the experiment.
- DP13 WHEN a release carries a package installed copies update from -> also publish the archive people unpack by hand, holding the same identity file (source repository, version, hashes). Why: a generated source archive lacks it, so its copies find no update.
  Check: a copy unpacked from it, and an old copy updated from it, both find the next release.
- DP14 WHEN a change touches code for an operating system with no machine or virtual machine here (TE6 cannot apply) -> run that system's hosted job on its branch; fast-forward main only once it is green, and with no such job the Log says unproven. Why: otherwise red commits pile up on main.
  Check: DP12's local reproduction is then a run on that branch.
- DP15 WHEN a hosted CI job fails -> upload its logs and test output as a run artifact (Ex: `if: failure()` with actions/upload-artifact), redacting secrets first (CO8), so the failure reads without a rerun. Why: a runner-only log is lost at run end.
  Check: a job made to fail on purpose leaves its files in the run.
- DP16 WHEN a hosted run fails and its logs cannot show why -> start a run by hand (manual trigger only) that opens a live shell limited to the owner's account; end it after the look. Why: a push rerun repeats the guess; an open shell reaches secrets.
  Not when: the failure reproduces locally (DP12).
