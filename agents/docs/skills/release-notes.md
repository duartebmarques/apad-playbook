# release-notes — docs skill: write what changed so that a user gets it at once
Use when: you write the notes of a release (a changelog section, a release page, a "what is new" screen).
The reader uses the product, did not follow its making, and gives it one minute with three questions: what can I do now, what is different from what I knew, must I do something?

## Steps
1. List what changed since the last release from the diff and the task files, one line each; for a fix, what the user saw go wrong. Keep the list: the judge gets it.
2. Ask of each: what does the user see or do differently? No answer: leave it out (rework, tests, a fault that no release had), unless "Always say" covers it.
3. Merge what the user meets as one thing, though it was built in many steps; split a line that holds two.
4. Sort: sections After updating, Added, Changed, Removed, Fixed; inside each, what most readers meet first. An empty one is left out, except After updating ("Nothing to do.").
5. Write each line with a frame below; then the opening, at most two sentences: the two or three changes worth updating for, and whether anything moved or got a new name. It holds for every reader: a change only some have is named with its switch, or left out there.
6. Read each line alone. Unclear: rewrite. Clear without its second half: cut that half, unless it says that nothing is lost, how to get it back or say no, or what a protection misses. Run `<playbook>/bin/notes-check <file>` until OK; then somebody else judges them (product/skills/release-notes-judging.md).

## Frames
Every entry but those under After updating has one shape: `**<summary>:** <description>.` The summary, at most five words, tells someone who reads nothing else what it is about; the description says in one short sentence what is different.
| Kind | Summary | Example |
|---|---|---|
| Added | the new thing | **Entry menu:** the dots beside an entry rename or close it. You can reopen a closed one. |
| Changed | Improved, simpler or faster <thing or flow> | **Improved sync:** your other open devices now get changes by themselves. |
| Moved | <thing> moved | **Menu moved:** it is now at the bottom of the side panel. Never cut for length. |
| Renamed | New names | **New names:** *<old>* is now *<new>*. Three names to an entry at most. |
| Fixed | Fixed <thing or flow> | **Fixed export:** it failed when a name had a space. What went wrong, in the past tense. |
| Removed | <name> removed | **<Name> removed:** use <what instead>. |
| After updating | none | an order: Reload other open pages once. |
Moved and renamed things stand under Changed. A second sentence is only for a step, or a warning; a change that needs both may have three, twice in a release at most.

## Always say, even if it makes a line longer
What leaves the user's computer and where it goes, what becomes visible to others, what costs money or uses up a plan, what is deleted or stops working, a security fix, and how to say no. Name a protection's limit.

## Avoid
| Avoid | Why | Instead |
|---|---|---|
| how it works inside, timings, limits | the user cannot act on it | the effect |
| two conditions in a line | nobody holds both | the usual case |
| a slogan as the summary | says nothing | the thing or flow, by its name on the screen |
| "improved" or "better" with nothing after it, "various fixes" | nothing to expect | Improved <thing>: and what is different |
| the team's words, ids, file names | unknown to the reader | the word on the screen |
| picture language, things that act like people ("stands", "held", "keeps up") | the reader has to translate it | is, shows, moved, waits, you can |
| a benefit added at the end ("so you see which one") | doubles the line | the change alone |
| the story of the work | not theirs | what is different |
| the same change in two sections | reads as two | the section the user would look in |

## Before and after
- "**What you can do with an entry is one press away**, on the dots beside it: rename it, open its folder, or close it. An entry you close moves to the history, where you can open it again."
  -> "**Entry menu:** the dots beside an entry rename or close it. You can reopen a closed one."
- "Fixed a bug in the export module." -> "**Fixed export:** it failed when a name had a space."

## Size
Ten to fifteen lines, 18 at most, under 120 characters each where it goes. Too many: first cut small fixes (end with "**Also:** smaller fixes."). Never cut a warning, a move or a step, and never join two changes to save a line. A limit is a ceiling, no goal: a short line can still be unclear.
