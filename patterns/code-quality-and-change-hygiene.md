# code-quality-and-change-hygiene (CQ)
- CQ1 WHEN you fix a bug -> change the code that produces the wrong value and handle the general case instead of special-casing one input. Why: symptom patches come back.
- CQ2 WHEN you edit code -> change only what the task needs; include a refactor only if the fix would be wrong or duplicated without it, and log other ideas in agent/ideas/BACKLOG.md. Why: unrelated edits hide the real change.
- CQ3 WHEN you fix a value produced in one place and used in others -> read the producer and every consumer, and delete code the fix makes obsolete in the same commit. Why: leftovers become the next bug.
- CQ4 WHEN several places need the same data or resource -> give it one owning module that parses and normalises it once where it enters; others call it. Why: copies disagree eventually.
- CQ5 WHEN a value cannot be determined -> represent it as an explicit unknown, not empty, zero or a default. Why: defaults read as real data.
- CQ6 WHEN you add complexity or an abstraction -> name the observed failure it prevents or the existing duplication it removes; if you cannot, leave it out. Why: speculative code costs more than it saves.
- CQ7 WHEN input is invalid -> reject it with a plain message naming the offending part rather than change or drop it. Why: silent fixes do what nobody asked for.
  Check: a test sends each entry point, read from the source, empty and malformed input.
- CQ9 WHEN a capability is not implemented -> leave it out and say so; ship no stub that pretends to work. Why: fake success misleads users.
- CQ11 WHEN software must run on several operating systems -> write the logic once and put system-specific calls (processes, URLs, dialogs, permissions, shortcuts, quoting, cross-drive moves, path limits) in one small module per system. Why: scattered system checks break silently.
  Check: a test comparing file content pins the checkout's line endings (`core.autocrlf=false` or `.gitattributes`).
- CQ12 WHEN you start a subprocess -> pass an argument list, not a shell string, and an environment copy, one key per variable (Windows: `Path`); show commands built from user input first; test another program's command string in its shells. Why: quoting and names differ per system.
  Ex: on Windows name `tool.exe` in command strings and launcher searches: Git Bash runs another system's `tool` lying in the same folder.
- CQ13 WHEN you write a tool that publishes, pushes or deletes -> refuse every argument it does not know, and an option missing its value, before any step runs. Why: a `--help` or a typo otherwise runs the real action.
- CQ14 WHEN you need a capability a standard or maintained library may already give -> check the standard library, the project's dependencies, then published standards and maintained libraries, before writing your own; list those options. Why: own code for a solved problem is upkeep forever.
- CQ15 WHEN a process shows a window while it runs -> keep one window for its life: no action re-shows it, it opens nothing by itself, it ends with the process. Why: re-shown in front with focus, each Enter repeats it.
- CQ16 WHEN the same lines need a third fix -> stop patching: list every state and order of steps they must handle, restructure so that each has one place, and test by walking the whole list. Why: each patch breaks a case nobody listed.
- CQ17 WHEN code acts on a stored process id -> check that the process is still the one meant (start time, command line, folder), and treat "cannot tell" as a third answer beside yes and no. Why: ids are reused, so a live one may be another program.
- CQ18 WHEN another process picks up a file you write, in a test too -> write it whole under a name the reader skips, in the same folder, then rename it into place. Why: a reader between two writes takes half a file for all of it.
- CQ19 WHEN a program replaces a file that may be in use (its own binary) -> put the new file beside it, rename it over the old, retrying 10 s; if refused, first move the old aside, back on failure; record why. Why: Windows refuses to rename held files.
