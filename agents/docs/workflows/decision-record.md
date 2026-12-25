# decision-record — docs workflow
Use when: a decision was made or a user-visible behaviour changed and the spec must say so.
1. Read the brief's paragraph and the diff; list each decision and each behaviour change in it.
2. For each decision find the spec's existing record on the same question (search the spec for its key words); a new decision on an old question replaces that record and marks the old one superseded, never deletes it.
3. Write the record in MADR 4.0 sections: context and problem statement, decision drivers, considered options, decision outcome with why (one sentence each), consequences, and what would reopen it. Number it after the highest record in the spec.
4. For each behaviour change edit the spec section that describes it; state the behaviour, not the code.
5. Search the repository for every name the change moved or renamed (`git grep -n '<old name>'`) and fix each reference (BF8).
6. Run the project's lint or doc check, if agent/TOOLS.md lists one; fix what it flags.
7. Commit the spec change together with the change it describes, or hand the diff to the coordinator when the brief says so.
Verdict: last line `VERDICT: pass — <what the spec now says, in plain words>; <n> records, <m> sections` or `VERDICT: fail — <what is missing>`.
