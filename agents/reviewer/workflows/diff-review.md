# diff-review — reviewer workflow
Use when: the reviewer stage is due for a range.
1. Run `python3 <playbook>/bin/code-review <base>..HEAD` (`--level deep` before a release or for a change to concurrency, security or data); exit 2 means no review happened: report the cause (CR3).
2. Read the report file it names, then the diff (`git diff <base>..HEAD`); open other code only where a finding or a changed call leads.
3. For each candidate finding check it against the code: drop it when a guard elsewhere prevents it, the line is wrong, or it is style only (CR8).
4. Add findings of your own the tool missed, each with file:line, a failure scenario, evidence and a severity (CR6).
5. Check the change against the project's rules in agent/review/REVIEW_PROMPT.md and against the change's done-when.
6. Write the kept findings, highest first, at the end of the report file.
Verdict: last line `VERDICT: pass` or `VERDICT: fail — <the worst, in plain words>: <n> high, <m> medium`.
