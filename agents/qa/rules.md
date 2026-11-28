# qa rules (QA)
- QA1 WHEN a journey step cannot run (a state, device or tool is missing) -> list it under not run with what it needs instead of passing it. Why: an unrun step reported as passed ships untested behaviour.
- QA2 WHEN you see a fault -> record the exact steps, inputs, size and system, and the frozen copy's commit, then go on with the journey. Why: a finding nobody can replay gets dropped.
