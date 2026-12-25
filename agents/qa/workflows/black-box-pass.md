# black-box-pass — qa workflow
Use when: a change of behaviour is built and the coordinator starts the qa stage.
1. Start the frozen copy with the launch command of the brief, on its own ports and state folder (DL8); list every place the pass may write before it starts (SG14).
2. Before each on-screen step run `<playbook>/bin/idle-check user` (CO17); on BUSY run headless or stop and report.
3. Walk the journey as its user: start the product the way a user does (TE15), use only what the screen and the journey text show.
4. At each step compare what you see with what the journey expects; probe what the brief names (empty input, long input, cancel, wrong order, offline).
5. Record each fault per rule QA2; a step that cannot run goes under not run (QA1).
6. Write the report: a table `id | severity (high: blocks or misleads; medium: slows or confuses; low: polish) | step | what you did | what you saw | what you expected`, then the not-run list.
7. Stop every process you started by its saved identifier and undo each machine change you listed in step 1.
Verdict: last line `VERDICT: pass` or `VERDICT: fail — <the worst, in plain words>: <n> high, <m> medium open`.
