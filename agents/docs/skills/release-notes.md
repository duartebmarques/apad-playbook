# release-notes — docs skill: write what changed so that a user gets it at once
Use when: you write or judge the notes of a release (a changelog section, a release page, a "what is new" screen).
The reader uses the product, did not follow its making, and gives it one minute with three questions: what can I do now, what is different from what I knew, must I do something?

## Steps
1. List what changed since the last release from the diff and the task files, one line each.
2. Ask of each: what does the user see or do differently? No answer: leave it out (rework, tests, a fault that no release had).
3. Merge what the user meets as one thing, though it was built in many steps; split a line that holds two.
4. Sort: most wanted first; sections Added, Changed, Fixed, Removed, After updating; an empty one is left out, except After updating ("Nothing to do.").
5. Write each line with a frame below; then the summary: one sentence, the two or three changes worth updating for.
6. Read each line alone, as someone who missed the last three months. Unclear what to expect or where: rewrite. Clear without its second half: cut that half.

## Frames
Every entry has one shape: `**<summary>:** <description>.` The summary, two to five words, tells someone who reads nothing else what the entry is about. The description says in one short sentence what is different for them.
| Kind | Summary | Example |
|---|---|---|
| Added | the new thing | **Entry menu:** rename, open the folder or close, behind the dots. |
| Changed | Improved, simpler or faster <thing or flow> | **Improved sync:** your other open devices get a change within about a minute. |
| Renamed | New names | **New names:** *<old>* is now *<new>*. All in one entry. |
| Fixed | the thing or flow | **Export:** works with spaces in names. Say the result: a fault read alone looks like one of this version. |
| Removed | <name> removed | **<Name> removed:** use <what instead>. |
| After updating | none: an order | Reload other open pages once. |
Add "before: <old>" only if the user must unlearn it. A second sentence is only for a step the user must take, or a warning.

## Always say, even if it makes a line longer
What leaves the user's computer or becomes visible to others, what costs money, what is deleted or cannot be undone, and how to say no. Name a protection's limit.

## Avoid
| Avoid | Why | Instead |
|---|---|---|
| how it works inside, timings, limits | the user cannot act on it | the effect |
| "if", "unless", "while", more than one in a line | nobody holds two conditions | the usual case; the rest in the help |
| a slogan as the summary ("A place to come back to") | says nothing, cannot be found | the thing or flow, by its name on the screen |
| "improved" or "better" with nothing after it, "various fixes" | nothing to expect | Improved <thing>: and what is different |
| the team's words, ids, file names | unknown to the reader | the word on the screen |
| the story of the fault or of the work | past, not theirs | the result |
| a tour of every button | that is the manual | the one thing it is for |
| the same change in two sections | reads as two | the section the user would look in |

## Before and after
- "**What you can do with an entry is one press away**, on the dots beside it: rename it, open its folder, or close it. An entry you close moves to the history, where you can open it again."
  -> "**Entry menu:** rename, open the folder or close, behind the dots."
- "**Your devices keep up with each other.** With sync on, a note is on the others within about a minute while the app is open there, and a new window waits up to 5 seconds for the latest."
  -> "**Improved sync:** your other open devices get a change within about a minute."
- "Fixed a bug where the export failed when a name had a space."
  -> "**Export:** works with spaces in names."

## Size
Ten to fifteen lines, read in a minute. More: merge, or cut from the end of each section. A tool's limit on length is the last net, no goal: a short line can still be unclear, so step 6 decides.

## Judging notes
Per line: `line | which question it answers (can do, different, must do, none) | clear alone: yes, no | proposed wording`. Fails: a line that answers none, a missing warning or step, a name that is not on the screen, a change users will notice that is not there.
Verdict: `VERDICT: pass` or `VERDICT: fail — <the worst, in plain words>`.
