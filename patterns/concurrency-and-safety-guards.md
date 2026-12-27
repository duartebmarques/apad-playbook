# concurrency-and-safety-guards (SG)
- SG1 WHEN an operation must not run twice at once -> start it only through one guard script that refuses while a pending-restore marker exists and runs it under `python3 <playbook>/bin/lock take <name> --limit <seconds> -- <command>`. Why: double launches corrupt shared state.
  Check: `grep -rn '<launch command>' .` finds only the guard.
- SG2 WHEN you temporarily swap live files or settings -> first write a pending-restore marker and provide `status` and `restore` commands; restore in a cleanup block too; delete the marker once the restore worked. Why: kills and reboots skip cleanup blocks.
- SG3 WHEN you are about to change live user data -> back it up to a persistent folder, list it, write the marker, then change it; first try the tool and its undo on a copy, all paths in a throwaway folder. Why: typos destroy data; samples hide faults.
- SG4 WHEN you restore user data -> compare it with the backup (`diff -r <backup> <live>`) and keep the backup if they differ. Why: a broken restore destroys the only copy.
- SG6 WHEN a project handles user data -> give it a one-line data integrity check in agent/TOOLS.md, run at session start (CO1) and end. Why: damage is caught while fixable.
- SG7 WHEN you take a lock or the hold -> use `<playbook>/bin/lock` with `--owner <label>` (stale only past its limit with its PID dead); release only a lock you took. Why: a bare `flock` file names no owner; a delete-then-create takeover lets two in.
- SG8 WHEN you wait for a process, device, command -> see it start within 10 s, then wait on its PID, output or notice under `timeout 300 <command>`; cap retries; on long jobs sample bytes, CPU or log (children too) per minute; three flat = hung. Why: blind waits hang; a self-matching wait waits forever.
  Check: the wait matches no text of its own command line: `pgrep -f foo` finds the waiting shell, which holds `foo`; `pgrep -f '[f]oo'` does not (`bin/route-gate` refuses the first).
  Ex: a test awaiting another process lets it announce its state, not probe by changing what is under test.
- SG10 WHEN you stop processes, reach a stopping point or will say nothing runs -> run `python3 <playbook>/bin/strays`; stop what you or finished helpers started that nothing uses or awaits, unless the user asked to keep it or agent/STATUS.md names who needs it until when. Why: a look for expected commands misses strays.
  Not when: a running helper's or the coordinator's job: leave it. Tagged `orphan`, `left by an ended session` or `session unknown`, not yours: check who uses it, tell the user, recommend stopping it.
  Check: "another project might use it" is no reason to keep one. Stop by saved PID (`kill $!`), not name: `pkill -f foo` hits the user's programs and the caller's shell.
- SG12 WHEN idle-check prints BUSY -> wait with `--wait <seconds>` or run the step headless (`env -i`, empty `XDG_RUNTIME_DIR`); on UNSUPPORTED or ERROR, headless or postpone; report it. Why: only exit 0 proves safety.
- SG14 WHEN a test may change the machine -> list every place it may write (checkout, autostart, services, ports) before and after, undo every difference; each CI workflow ends on empty `git status --porcelain`. Why: leftovers outlive the test.
- SG15 WHEN you test on a machine with a desktop -> use a scratch copy, a temporary browser profile and stand-ins first on PATH (`kdialog`, `zenity`, `xdg-open` log; a call fails a headless suite); delete screenshots of the user's windows. Why: tests must not touch real use.
  Check: stand-ins time like the real one (an instant dialog reads as closed; an in-process server needs async child calls).
- SG19 WHEN you decide if a server stays up, even one started as a side effect -> keep it only for a client running now, named to the user, or a reason SG10 allows; else stop it by PID or its own stop command. Why: it outlives the session unseen.
  Not when: SG10 says to report or leave it; but one an ended session left, unused and restarting on demand (`adb`): stop it, say so.
  Check: ignore a note that keeps something open but names no end.
