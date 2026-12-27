# user-outcome — product workflow
Use when: the coordinator asks what a requested change must give its users, before design (coordinator rule CD6).
1. Read the request, the product's purpose and audience, and the rulings file if there is one; read no code.
2. Name the user: which part of the audience, in what situation, trying to get what done; in their words.
3. State the outcome as a job story: `When <situation>, <who> wants to <do what>, so they can <result>`; then how they notice it (what they see, and where).
4. Write 3 to 5 acceptance checks as `Given <state>, when <action>, then <what the user sees>`, each one a tester can run on the product's surface, first use and one failure included; they become the task's Done-when and what qa probes (`Probe:`).
5. Name the smallest version that gives the outcome, what it leaves out and why. Count the choices and presses it needs from the user; where the product can do the step itself (a backup, a conversion, a default), the press goes and the step still happens. Keep a confirmation for what cannot be undone, costs money or sends data. Steps the request or the present screens list are no given: ask whether each should exist.
6. Write what it is called on screen and its one release-note line; if neither can be said plainly, say what is unclear in the request.
7. List what could make it feel broken, slow, surprising or untrustworthy (data, cost, privacy, a changed habit), each with the check that guards it.
8. List the questions only the user can answer (priority, audience, a public claim); the other steps go on without them.
9. Write the note to the file the brief names (default: the task file under `## User outcome`).
Verdict: last line `VERDICT: pass — <what users will get>; <n> acceptance checks, <q> open questions` or `VERDICT: fail — <why the request names no user outcome>`.
