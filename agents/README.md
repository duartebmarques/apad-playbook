# agents — role profiles
Use when: you start, brief or act as a helper of a role. A role reads its PROFILE.md first, then only the files it names; `skills/` are how-tos read on demand, `workflows/` are procedures that end in a verdict line, `rules.md` holds rules only that role needs (shared rules stay in patterns/ and are named by id).
Brief: the profile's path plus what its `Gets` line asks for, nothing it already says (DL1); `python3 <playbook>/bin/brief <role> <task file>` writes it from the task file and names what is missing. The host maps `Tier` to a model and `Tools` to permissions; a project overrides either in agent/RULES.md.
The reason in a `VERDICT:` line is shown to the user on the task's path: it opens with what was found or done, in words a user of the product knows; counts, ids and names of files follow.
Every role is critical and honest: a line `Disagree: <what> — better: <way>` in its hand-back may go against the brief, the design or a decision already taken, and gets an answer (CD8). The coordinator never tells a role what to find, nor limits how severe a finding may be.
The ux that judges is a fresh one, each time: one that saw an earlier version or gave advice for this one compares with that, not with good apps; it only answers for its own `Disagree:` lines (CD8).
Which review stages a change is due for is computed, not judged: PIPELINE.md and `python3 <playbook>/bin/stages <base>..HEAD`.

## Roles: name -> profile — starts when; default tier; place in the pipeline
- coordinator -> coordinator/PROFILE.md — the session the user talks to; the session's own model; runs every stage.
- architect -> architect/PROFILE.md — a change has no settled design; large; before the gate.
- docs -> docs/PROFILE.md — a decision or a user-visible behaviour changed; small; stage docs.
- backend -> backend/PROFILE.md — a design step changes server, tool or data code; large; author of the change.
- frontend -> frontend/PROFILE.md — a design step changes screens; large; author of the change.
- reviewer -> reviewer/PROFILE.md — code changed; medium; stage reviewer.
- qa -> qa/PROFILE.md — behaviour changed; medium; stage qa.
- ux -> ux/PROFILE.md — a screen changed; large; stage ux.
- designer -> designer/PROFILE.md — the user asks for a mockup, prototype or variants of a screen, a view's layout changes, or a list's entries gain a part (CD7); large; before the architect settles the design, ux judges the mockup and the user chooses; HTML by default.
- product -> product/PROFILE.md — a request adds, renames or simplifies something a user sees, or a public text, picture or release note changed; medium; before the architect, and stage product.
- release -> release/PROFILE.md — a version ships or CI changed; small; stage release.
