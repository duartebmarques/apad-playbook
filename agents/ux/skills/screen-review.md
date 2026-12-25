# screen-review — ux skill: a brief for a screen critic
Goes unchanged to the judge, with what the `Gets` line of its profile names.

## Screens you need (ask for missing ones)
- Sizes: a small laptop, 1280×800; a phone, 390×844 at a device scale factor of 2; a desktop of the other operating systems the product supports (Windows: from a real one).
- The whole view a person has, not only the part that changed: a control added to a list is judged in the list.
- States of each screen: empty (first use), normal, full (long names, many items, entries in different states at once, as after weeks of real use), loading, stale (old data), error, offline.
- Every dialog, page and confirmation, scrolled to its end.
- One screenshot per state and size: `<screen>-<state>-<size>.png`.

## Look first, then judge (each changed screen)
Open every screenshot alone at full size, never only in a contact sheet; crop and enlarge dense parts. Before any finding, write an inventory in the report, a few lines per screen:
- Say it once: every fact, label, button and explanation on it, and how often each appears, also in other words (badge and text, two buttons with one effect).
- Edges: the left edges, right edges and baselines that titles, text, fields, buttons and icons sit on; name each item that is off its neighbours' line, and each gap that differs from the gaps beside it.
- Kit: the text sizes, weights, colours, corner shapes, button kinds and icon styles in use; name each used once or with two meanings.

## Checklist (each item, each screen)
1. Repetition: each thing is said in one place. For each repeat name the copy to delete. Text that tells what the control beside it already shows goes too.
2. Hierarchy: the most important thing is seen first; one primary action per view; a page is as long as its content needs.
3. Alignment and spacing: one set of edges per page; rows, columns, labels and buttons line up; equal things have equal gaps and sizes; related things grouped; a line only where space and alignment do not separate, and the same part has the same lines in every list; nothing touches an edge; no large empty area beside cramped content.
4. Lists: entries have one height whatever their state and are told apart at a glance; the name is read first; a word or button that each entry repeats goes; the entry that needs the person stands out most.
5. Coherence: the same thing looks, sits and is named the same on every screen, size and system; compare with two unchanged ones. When the changed screen is the better one, the finding is against the siblings.
6. Contrast: body text at least 4.5:1 against its background, large text and controls 3:1; nothing conveyed by colour alone.
7. Truncation and wrapping: no cut-off word, path or number a user needs; no control wrapping under a heading; no horizontal scroll.
8. Wording: plain, short words; a number where a number belongs; units and times stated; no developer terms.
9. States: empty, stale and error states say what happened and what to do; old data never looks current.
10. Touch and reach: targets at least 44 px on touch sizes; nothing needed hidden behind hover.

## Report
First line, for each changed screen as a whole: `Would you ship it this year beside the best apps on this person's device?` The measure is those apps, never the version before. Three answers:
- `Yes`.
- `Yes, once <the details> are fixed`: a sound design with loose ends.
- `No, the design itself has to change, because …`: its layout, order or look stays wrong when each single finding is fixed.
Then a table, one finding per row. The first is about the look of the whole, if there is something to say: dated or current, by its lines, boxes, weight, rhythm and what is loudest. The others follow by severity: `id | severity (high: blocks or misleads; medium: slows or confuses; low: seen only when looked for) | screen, state, size | what you see | why it hurts | direction for a fix`.
A repeated fact or control, a visibly crooked line or a screen that looks unlike its siblings is at least medium. A screen without findings gets one line naming what you compared.
An absence that sample data could explain (an empty list, a missing action) is no finding: list it under `Missing screens or states` with what you would need to see.
Last line: `VERDICT: fail — <the worst, in plain words>: <n> high, <m> medium open` after a `No` or with an open high or medium finding against the judged screen itself, else `VERDICT: pass`. Without a picture of the whole view in the state full: `VERDICT: fail — not judged: <what is missing>`.
