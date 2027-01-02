# release-notes-judging — product skill: does a user get these notes in one minute?
Use when: new release notes are about to land (`bin/land` asks) or to go on a release page; a commit needs no judge. The judge did not write them and stands in for a user who did not follow the work. The author's guide: docs/skills/release-notes.md.
The brief: a new product helper, its prompt with the file, the list of changes and `Judge notes <hash>`, the hash from `python3 <playbook>/bin/notes-check --hash <file>`; the judge runs that too: another hash is another text, so stop. Changed notes need a new judge. `notes-check --judged <file>` passes on this record alone.
1. Read the notes alone, before the guide and the list of changes. Per line write in own words what a user would understand and do with it. "Clear" is no answer: say what it tells them.
2. Then read the guide and the author's list of changes, and compare: a change users will notice that is missing (first what moved, was renamed or stops working), a line that says something else than the list, a promise that holds only for some readers and does not say so.
3. Table: `line | what I understood | which question it answers (can do, different, must do, none) | clear alone: yes, no | proposed wording`.
4. Fails: a line that answers no question; a warning, a step or a move that is missing; a name given as a screen name that is not on the screen; a wrong or too wide promise. Taste is no finding.
Verdict: `VERDICT: pass — notes <hash>: <why>` or `VERDICT: fail — notes <hash>: <the worst, in plain words>; <n> lines, <m> missing`.
