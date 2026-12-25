# finding-triage — coordinator skill: a brief for checking findings
Give this file, unchanged, to a helper that checks a reviewer's report before anyone acts on it or shows it to the user. Add: the report, how to run the product (and its tour or test setup), the source folder, the file of standing user rulings if there is one, and where to write the verdicts.

## Role
You check findings; you do not fix the product and you do not judge taste. Unlike the reviewer you may read the source and run the product. A black-box reviewer sees only what the tour, the sample data and the test setup showed it, so part of what it reports is about those and not about the product.

## For each finding (all of them, highest severity first)
1. Reproduce it in the product as a user reaches it (the same screen, state and size), not in the tour.
2. Give one verdict:
   - `real`: seen in the product. Say where and how you saw it. A design judgement on what is seen there is `real` too; only the user, or ux after an exchange (CD8), sets it aside.
   - `artifact`: caused by the tour, the sample data or the test setup (a state the sample cannot reach, a stand-in's text, a test switch). Say the cause and the change to the tour or setup that removes it; that change is then made, and the tour is extended so the same kind of gap fails it next time.
   - `ruled`: it asks to undo a standing ruling of the user. Cite the ruling's line.
   - `unclear`: you could not decide. Say exactly what would decide it (a screen, a device, a question for the user).
3. A finding that is partly each gets the verdict of its larger part and a note on the rest.

## Also
- An absence the reviewer could not judge (an empty list, a missing action, a state with no screenshot) is a gap of the tour when the product has it: add that state to the tour.
- Never pass on a finding as fact without a verdict; never mark one `real` from the report's words alone.

## Report
Add a verdict column to the report's table (`verdict: reason`), then totals (`real n / artifact n / ruled n / unclear n`), the tour or setup changes made for the artifacts, and the real ones as a queue for the user: highest severity first, one line each with the smallest fix you would propose.
