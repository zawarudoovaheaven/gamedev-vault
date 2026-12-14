# Game-dev vault (Roblox, Blender, VFX, animation) for Claude Code

A curated, public Obsidian vault of reusable game-development notes: Roblox/Luau recipes, VFX layering and effect breakdowns, animation guides, UI research, Blender and Studio tricks, and two multi-agent workflows (critic loop, parallel research). It is also a worked example of using a vault as **long-term memory for Claude Code**.

Everything is plain Markdown. Private project notes, designs, economy numbers, ids and session logs from the original vault were left out.

## Who it is for
- Roblox and game developers who want concrete numbers and recipes (VFX property tricks, gait and mount physics, katana animation, ViewportFrame masks).
- Anyone who wants a ready structure for giving Claude Code (or another coding assistant) persistent memory.

## Download
- **ZIP:** on GitHub choose **Code > Download ZIP**, then unzip it.
- **Git:** `git clone <this repository URL>`

## Open it in Obsidian
1. Install Obsidian (free).
2. **Open folder as vault** and pick the unzipped folder.
3. Start at `00 Home.md`, then browse `Reference Index.md`. Plain Markdown editors also work.

## Use it as Claude Code memory
Put the vault in a stable folder, for example `C:\dev\gamedev-vault`, and add this to your project's `CLAUDE.md` (or your global `~/.claude/CLAUDE.md`):

```
## Memory
- The Obsidian vault at <path to vault> is long-term memory. At session start read only `00 Home.md`; open other notes when a task needs them (index: `Reference Index.md`). Log each session in `04 Sessions/` using `99 Templates/Session.md`.
```

Claude then reads one small file per session and pulls in technique notes on demand instead of loading everything.

## Status of the notes
Workflow notes say whether they were **Tested**, **Used but unverified** or an **Idea**. Breakdown notes are the author's own-words studies of third-party community files and public references (how they work, with measurements); no code, assets or file names from those files are included, and sources are described generically. Recipes and guides were built and tried in the author's own projects. Check everything against your own Studio version before relying on it. Market, DevEx and player-count figures are as researched in December 2026; verify current figures. Public modules (for example VFX Forge) are mentioned by name for context and are not redistributed here.

## License
CC BY 4.0, see `LICENSE`. Credit the author when you reuse or adapt the notes.
