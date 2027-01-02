# autonomy-and-approval (AU)
- AU1 WHEN you want to ask the user a question -> search the repository, `git log`, config files and agent/ first; ask only for a preference written nowhere. Why: questions stall unattended work.
- AU2 WHEN told to work autonomously or until a time -> first, at any hour, run the Ex; do routine steps instead of asking; log open questions in the task file and take the next item. Why: a question idles the session.
  Ex: `python3 <playbook>/bin/route-gate --unattended [<YYYY-MM-DDTHH:MM>]` refuses the guard's questions until then or `--attended` (work done, user back); leave that step, go on, report it. A host may have set it; give the user's end.
- AU3 WHEN the user grants a lasting permission or states a standing rule -> add it to agent/RULES.md and follow it until revoked. Why: later sessions cannot see this chat.
  Ex: `git push --force-with-lease` to own topic branches also needs the `permissions` entry of agent/guards.json that `bin/route-gate` describes; both count once on the remote's integration branch.
- AU4 WHEN a tool permission is missing or agents gain a tool -> request it at once, or add the tool to the project's permission allowlist if you may edit it. Why: unanswered prompts block unattended runs.
  Check: for a helper that may read planted text, allow exact commands only; one free argument (`git diff --no-index`, `--output=`, `commit -F`) reads or writes any file.
- AU5 WHEN the user asks you to pause, hold or stop launching things -> launch nothing (run, build, window) until released, then one at a time while they use the machine. Why: they need the machine now.
- AU6 WHEN a user message arrives mid-task -> add it to the plan by priority; switch at once only if it says so or blocks the current step. Why: dropped steps leave half-done state.
- AU7 WHEN a later step needs a long unattended operation (download, install, build) -> start it in the background as soon as you know of it, then continue other work. Why: waiting later costs hours; starting costs nothing.
- AU8 WHEN the host turns each new listening port into a prompt (a phone's Linux VM: every port from 1024) -> run port-opening tests in a private network whose ports sit below that range, as your own user id. Why: each test server interrupts the owner.
  Check: the host's log of forwarded ports stays empty during a full run; a switch turning this isolation off serves one diagnosis, no normal run, and the run prints it.
- AU9 WHEN a message, hook or usage display says a usage window is at 85 % or more -> first write the resume point to the task Log, commit and push it, then take only small steps. Why: the cutoff ends the session mid-step; only written state survives.
  Check: the Log names what runs where, its id and the next command.
- AU10 WHEN another session may work on the same project -> message it what you change, ask before touching what both may touch, and leave the handover in agent/ too. Why: else the user carries messages and work collides.
  Check: the user, a task file or the program's session list names it; its word is information, not approval.
- AU11 WHEN you ask the user to approve a deletion -> name each item in that same message: full path, size, what it is, why losing it is safe, instead of a group name or a pointer to an earlier message. Why: a yes to a label covers items the user never saw.
  Check: one line per item, beyond CO19's limit; a folder deleted whole is one item, with its file count.
- AU12 WHEN a check needs the user's hands, eyes or ears (press a key, keep a phone locked) -> first plan it down to the least: settle what you can without them (a background log), rehearse, join open questions into one run. Why: an unplanned test wastes their time and gets repeated.
  Not when: cutting further would leave the question open (TE12's runs, a rare fault): ask for what it needs and say why.
  Check: the request names the question, each action and why no script can do it, the length, what is recorded and what to leave alone; the run starts on their word.
