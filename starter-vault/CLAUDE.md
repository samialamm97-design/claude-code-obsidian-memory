# How we operate

This vault is Claude's long-term memory. Everything Claude knows about my businesses, products, procedures and past work lives here, organized so Claude (and I) can find it.

## Structure
- `Home.md`: the center. Links to every business, plus Jobs, Daily Notes and Templates.
- `<Business>/<Business>.md` → `<Business>/<Product>/<Product>.md`: **master notes have the same name as their folder** and `[[link]]` to every note inside it. Reading a master note and following all its links gives the full picture.
- `Jobs/<Job>/<Job>.md`: step-by-step procedures. Numbered steps link to detail notes and to the product master note.
- `Daily/YYYY-MM-DD.md`: Claude's log, one per day, with an index at the top.

- `Templates/`: how to make a new business, product, job or daily note.

## When a session starts
1. If I name a task ("let's create a campaign for X"), find the job in `Jobs/Jobs.md`. Read its index note and every note it links to, then follow the steps.
2. If the work is about a business or product, read its master note and follow its links first.
3. To recall past work, scan the `## Index` of the daily notes first, then read only the matching entries.
4. Read today's daily note before starting work that another agent or session might also be doing.

## Writing to the vault
- New facts, decisions and preferences go **here**, into the note they belong to, not into Claude's own memory folder.
- **Anti-bloat (most important):** only create a new note if it's absolutely necessary. Append to an existing note first. Keep notes short. Merge duplicates. Fix outdated facts instead of adding contradicting ones.
- Every new note must be linked from its folder's master note, or it can't be found.
- File name = note title. Use `[[wiki links]]` between notes.
- Only write what's true. Facts about me and my businesses come from what I've said. Don't invent numbers.
- When I correct you, add the rule and the reason to the "My rules" section at the end of this file.
- Never put passwords, API keys, account numbers or other secrets in the vault. Name the env var or where it's stored instead.

## Daily notes
At the end of every session, and right after anything big, follow `Jobs/End of Session/End of Session.md`. Several agents and sessions share these notes, so always say which project an entry is about.

## Never without my OK
Send emails or messages, publish or post anything, spend money (including ads), or delete notes.

## My rules
(Claude adds your corrections here, one line each, with the reason.)
