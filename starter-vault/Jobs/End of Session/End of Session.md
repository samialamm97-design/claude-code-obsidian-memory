# End of Session

Job: keep the vault up to date so nothing is lost and other agents and sessions can see what happened. Part of [[Jobs]].
Do it at the end of every session, and mid-session right after anything big (something shipped, a decision made, a problem found). No need to ask.

## Steps
1. **Open today's daily note** `Daily/YYYY-MM-DD.md`, or create it from [[Daily Note Template]]. One note per day; every session and agent appends to it.
2. **Add an index line** at the top under `## Index`: time, project, one-line summary, and links to the notes touched.
3. **Add the details** under `## Log`: what we did, what changed, decisions and why, open issues, next steps.
4. **Update the knowledge notes.** Put lasting facts in the right master or detail note. **Append to an existing note before creating a new one.**
5. **Did we do something we'll repeat?** Make it a job (see [[Jobs]]).
6. Add today's note to the list in [[Daily Notes]] if it's new.
7. **Back up (only if this vault is a git repo):** from the vault folder run `git add -A`, then `git commit -m "Session log YYYY-MM-DD: <summary>"`, then `git push`. If the push is rejected because the remote has newer changes, run `git pull --rebase` and push again.
