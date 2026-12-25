# design — architect workflow
Use when: a change has no settled design, or the coordinator asks for one (coordinator rule CD3).
1. Read the goal, the constraints and only the modules and spec sections it names; follow a reference only when a step depends on it.
2. State the problem in two sentences and the done-when of the whole feature.
3. List two or three options with their cost, risk and what each leaves out; pick one and say why. A large refactor or migration first gets an adviser's step order (DL6).
4. Split the choice into steps, each small enough for one commit: what changes, which role does it (backend, frontend, docs), its done-when and the check that proves it (a test, a command and its expected line).
5. Mark each step's operating-system specific part (CQ11) and each place where data is parsed or owned (CQ4).
6. List the top risks with the step that retires each, and every question only the user can answer; a step blocked by a question waits, the others go on.
7. Write the design to the file the brief names (default: the task file under `## Design`), each step as `### Step <n>: <title>` with a line `Done-when:`, which `bin/brief` reads.
Verdict: last line `VERDICT: pass — <what was settled, in plain words>; <n> steps, <q> open questions` or `VERDICT: fail — <why no design settles>`.
