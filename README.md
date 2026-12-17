# Claude Code + Obsidian: give your agent a long-term memory

![Give Claude Code a memory](images/cover.png)

A free starter vault that turns an [Obsidian](https://obsidian.md) folder into **long-term memory for [Claude Code](https://claude.com/claude-code)**. Plain Markdown, no plugins, no servers, about 5 minutes to set up.

**The problem:** every new Claude Code session starts from zero. You explain your project again, and the built-in memory files end up hidden, scattered and duplicated.

**The fix:** keep the agent's memory in a vault you can read, edit and search, with a few rules that keep it organised.

## How it works

1. **Master notes.** Each project gets a folder, and the main note inside has the **same name as the folder**. It links to every other note in that folder. Tell Claude "read the X note" and it follows the links until it's fully caught up.
2. **Jobs.** Work you repeat is written once as numbered steps in `Jobs/`. Say "let's do X" and Claude opens the matching job, reads every note it links to, and follows the steps the same way every time.
3. **Daily notes.** At the end of each session Claude logs what it did in `Daily/YYYY-MM-DD.md`, with a one-line index at the top so searching past work is fast. Parallel sessions read the same log, so they know what the others did.
4. **Anti-bloat.** One rule: append to an existing note before creating a new one. That alone keeps the memory small and the agent sharp.
5. **One global pointer.** `~/.claude/CLAUDE.md` tells every Claude Code session, in any project, to use the vault.

![A job: numbered steps Claude follows](images/job-example.png)

## What's in this repo

```
global-CLAUDE.md            → goes in ~/.claude/CLAUDE.md, points Claude at the vault
starter-vault/
  CLAUDE.md                 → the vault's rules (structure, anti-bloat, what needs your OK)
  Home.md                   → the hub
  Jobs/Jobs.md              → list of jobs
  Jobs/End of Session/      → a ready-to-use job: write the daily note, update the vault
  Daily/Daily Notes.md      → the daily log hub
  Templates/                → job and daily-note templates
```

## Setup (about 5 minutes)

1. **Copy `starter-vault`** somewhere permanent (a synced folder is a good idea) and rename it if you like.
2. **Open it in Obsidian:** vault switcher → *Open folder as vault*.
3. **Point Claude Code at it:** open `global-CLAUDE.md`, replace `PATH/TO/Agent Vault` with your vault's real path, and paste it into `~/.claude/CLAUDE.md` (Windows: `C:\Users\<you>\.claude\CLAUDE.md`). If that file exists already, add it at the end.
4. **Add your first project:** make a folder, put a note with the same name inside, and link it from `Home.md`. Or ask Claude: *"Add my project ___ to the vault. Make the master note and ask me what to put in it."*
5. **Write your first job:** *"Let's write a job for ___. Use the Job Template. Ask me how I do it, step by step."* Then try it: *"Let's do ___."*

At the end of a session, Claude runs **End of Session** by itself, or say "wrap up".

**Optional backup:** make the vault a git repo and push it to a **private** GitHub repo. The End of Session job pushes it for you after each session.

## Want the full kit?

This starter has the rules and one job. The **[AI Agent Vault Kit](https://vaultagent.gumroad.com/l/agent-vault-kit)** ($29) is the complete version:

- a full example business and product with master and detail notes (features, offer, customers) to copy
- 3 more example jobs (campaigns, emails, ads) showing how to break real work into steps
- a Memory section for facts about you and the rules you teach Claude
- templates for businesses and products
- a step-by-step *Start Here* guide, including how to move your existing Claude memories into the vault

Everything in this repo works on its own. The kit just saves you building the rest.

## License

[MIT](LICENSE). Use it, change it, share it.

Not affiliated with Anthropic or Obsidian. Claude and Claude Code are trademarks of Anthropic; Obsidian is a trademark of Dynalist Inc.
