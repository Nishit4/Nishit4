# Skills for the Claude app

Upload-ready copies of the 55 skills in `.claude/skills/`, one `.zip` per skill.
`all-55-skills.zip` holds all of them, so you can download once; unzip it, then
upload the individual zips. Sources for every skill are in `.claude/SKILLS.md`.

## How to add them

1. On GitHub, open this folder and download the zips you want (or `all-55-skills.zip`).
2. In Claude (claude.ai or the desktop app): **Settings → Capabilities**, turn on
   **Code execution and file creation** if it's off.
3. In **Skills**, choose **Upload skill** and pick one `.zip`. Repeat for each.
4. Start a new chat. Claude uses a skill automatically when your request matches it.

On a Team or Enterprise plan an owner may need to allow skills first.

## Start with these

If you don't want all 55, these cover your business best:
`product-marketing`, `founder-board`, `founder-cfo`, `prospecting`, `cold-email`,
`lead-scoring`, `proposal-generation`, `founder-led-sales`, `offers`, `pricing`.

## Differences from the Claude Code versions

- Fields only Claude Code understands were removed from 15 skills so the uploader
  accepts them (`egm-*`, `founder-board/cfo/plan`, `lead-scoring`,
  `partnership-outreach`, `proposal-generation`, `startup-context`). The `egm-*` skills
  were "only when you call them" in Claude Code; in the app they can trigger on their own.
- `founder-plan`'s calculator loads `founder-cfo`'s from a neighbouring folder. Uploaded
  skills live apart, so `founder-plan` may skip that step in the app; it works fully in
  Claude Code.
- The `egm-*` skills work best with the full EGM plugin (reviewer prompts), which the
  app doesn't have.
- Skills that build or run code (`skill-creator`, `mcp-builder`) are far more useful in
  Claude Code than in chat.
- `evals/` test folders were left out to keep the zips small.
