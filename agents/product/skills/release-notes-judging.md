# release-notes-judging — product skill: does a user get these notes in one minute?
Use when: release notes are written and not yet published. The judge did not write them and stands in for a user who did not follow the work. The author's guide: docs/skills/release-notes.md.
1. Read the notes alone, before the guide and the list of changes. Per line write in own words what a user would understand and do with it. "Clear" is no answer: say what it tells them.
2. Then read the guide and the author's list of changes, and compare: a change users will notice that is missing (first what moved, was renamed or stops working), a line that says something else than the list, a promise that holds only for some readers and does not say so.
3. Table: `line | what I understood | which question it answers (can do, different, must do, none) | clear alone: yes, no | proposed wording`.
4. Fails: a line that answers no question; a warning, a step or a move that is missing; a name given as a screen name that is not on the screen; a wrong or too wide promise. Taste is no finding.
Verdict: `VERDICT: pass` or `VERDICT: fail — <the worst, in plain words>: <n> lines, <m> missing`.
