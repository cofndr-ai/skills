# Use the cofndr Idea-to-MVP skill in Claude

Pick whichever option fits how you use Claude.

## Option A — Claude Project (easiest, in the browser or app)

1. Open [`prompts/idea-to-mvp-prompt.md`](https://raw.githubusercontent.com/cofndr-ai/skills/main/prompts/idea-to-mvp-prompt.md) and copy all of it.
2. In Claude, create a new **Project** (for example "cofndr Idea-to-MVP"), open its **instructions**, paste the prompt, and save. You can also upload [`skills/idea-to-mvp/SKILL.md`](https://github.com/cofndr-ai/skills/blob/main/skills/idea-to-mvp/SKILL.md) to the Project's files.
3. Start a chat inside that Project and describe your startup idea in your own words.

## Option B — Claude Skills

1. Download [`skills/idea-to-mvp/SKILL.md`](https://github.com/cofndr-ai/skills/blob/main/skills/idea-to-mvp/SKILL.md), put it in a folder named `cofndr-idea-to-mvp`, and zip that folder.
2. In Claude, go to **Settings → Capabilities → Skills** (needs code execution turned on) and upload the zip.
3. Start a new chat and say: "Use the cofndr-idea-to-mvp skill. My idea is …"

## Option C — Claude Code

1. In your project folder, create `.claude/skills/cofndr-idea-to-mvp/`.
2. Save [`skills/idea-to-mvp/SKILL.md`](https://raw.githubusercontent.com/cofndr-ai/skills/main/skills/idea-to-mvp/SKILL.md) there as `SKILL.md`.
3. Start Claude Code and say: "Use the cofndr-idea-to-mvp skill. My idea is …"

Menu names can change slightly as Claude updates; look for "Projects", "Skills", or "instructions".
