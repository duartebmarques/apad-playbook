# screen-change — frontend workflow
Use when: a design step changes screens or interaction.
1. Read the step, its done-when and the screens it names; list each state of each changed screen (empty, normal, full, loading, stale, error, offline).
2. Write or extend the test that drives the screen as a user does (TE16); see it fail for the right reason (TE4). Where several systems show the screen in their own fonts, run the layout checks here with a font of the other system's letter widths and line height: a label that fits in one is cut or overlaps in another. A typeface shipped with the product ends the difference: propose it to the design (its licence must allow it), do not add it in a screen step.
3. Make the change; keep system-specific parts behind the per-system layer (CQ11); show an unknown value as unknown, not as zero or empty (CQ5).
4. Wire it into the interface users reach in the same change (TE14).
5. Run the self-test on a tree holding only your changes (CO13). If it takes over about 5 minutes, do not run it: run the suites of what you changed, commit as `wip:` on a topic branch and hand back its `run-checks` command (TK7).
6. Take one screenshot of the whole view, not only the part you changed, per state and size listed in ux/skills/screen-review.md, named `<screen>-<state>-<size>.png`, headless or after `<playbook>/bin/idle-check user` (CO17), in a scratch copy (SG15), then save them under agent/ (DL14), where ux will find them after a restart. The full state is filled as after weeks of use: many entries, long names, different states at once.
7. Commit and push; run `python3 <playbook>/bin/stages <base>..HEAD`.
Verdict: last line `VERDICT: pass — <what works now>; <commit ids>; screenshots: <folder>; due: <stages>; left: <run-checks command or none>` or `VERDICT: fail — <what is blocked>`.
