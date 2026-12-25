# mockup — designer workflow
Use when: the user asks for a mockup, a prototype, a sketch of a screen or variants to choose from; or a change alters a view's layout or gives a list's entries a new part (CD7).
The brief gives: what the screen is for, who uses it on which device, what it must show or let the user do, where the product's present style is: its style and page code, or a few screenshots when there is no code to read (neither: say so), the mockup folder, how many variants (default 1; 2 or 3 when the user is choosing a direction).
1. Read skills/mockup.md, then the style and page code: list the words and brand colours to keep, and what in its type, spacing and controls is dated. A screenshot only for what the code does not tell.
2. Write in 3 to 6 lines what the user must be able to judge from the mockup; a question only the user can answer goes in the reply, with the assumption you built on.
3. Build one HTML file per variant as the skill says, with every state the brief names plus empty and full (the whole view as after weeks of use: many entries, long names, different states at once).
4. Check by code first (skill, Checking): open each file headless and measure every state at 1280×800 and 390×844; fix what the numbers show. Only then look: one picture per variant and size, as the last confirmation that the code looks as you read it.
5. Try each control that is meant to work; one that does nothing says "Mockup" when pressed, and the reply names it.
6. Hand over: the paths of the HTML files, the confirming pictures, the assumptions, how many pictures you opened. For ux, which judges them before the user chooses, also save one picture per state and size, named `<screen>-<state>-<size>.png`, in a folder per variant, without opening them; the reply names it as `Mockup screenshots:`.
Verdict: last line `VERDICT: pass — <what the user can try now>; <n> variants in <folder>` or `VERDICT: fail — <what is missing>`.
