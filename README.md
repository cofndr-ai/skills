# cofndr Idea-to-MVP skill

Turn a rough startup idea into a locked MVP with any AI tool you already use — Claude, ChatGPT, Grok, Cursor, or anything else.

This is the **cofndr Idea-to-MVP playbook** packaged as a skill. If you would rather not use the [cofndr.ai](https://cofndr.ai) portal, import this skill into your own AI tool and it will walk you through the same flow:

1. **Idea Notes** — six framing questions (or mine real pains from Reddit if you don't have an idea yet).
2. **Startup idea or practice build?** — you choose the mode.
3. **Evaluation and MVP lock** — 3 rounds of Ruthless Mentor review for startup ideas, or a quick, friendly MVP lock for practice builds.
4. **Documents** — Idea Note, MVP Lock Notes, Detailed Project, Philosophy, and Constitution.

## Files

| File | What it is |
|---|---|
| [`skills/idea-to-mvp/SKILL.md`](skills/idea-to-mvp/SKILL.md) | The skill file. Use it with tools that support skills (Claude Skills, Claude Code, Cursor). |
| [`prompts/idea-to-mvp-prompt.md`](prompts/idea-to-mvp-prompt.md) | The same playbook as one copy-paste prompt. Works in any chat or Project instructions. |

## Quick start

| Your tool | How to use it | Guide |
|---|---|---|
| **Claude** | Add the skill to a Claude Project, or install it as a Claude Skill / in Claude Code | [guides/claude.md](guides/claude.md) |
| **ChatGPT** | Add the prompt to a ChatGPT Project or a Custom GPT, or paste it into a new chat | [guides/chatgpt.md](guides/chatgpt.md) |
| **Grok** | Add the prompt to a Grok Project, or paste it into a new chat | [guides/grok.md](guides/grok.md) |
| **Cursor** | Save the skill as `.cursor/skills/cofndr-idea-to-mvp/SKILL.md` in your project | [guides/cursor.md](guides/cursor.md) |
| **Any other AI tool** | Copy-paste [`prompts/idea-to-mvp-prompt.md`](prompts/idea-to-mvp-prompt.md) and describe your idea | See below |

**Any other AI tool, in 2 steps:**
1. Open [`prompts/idea-to-mvp-prompt.md`](https://raw.githubusercontent.com/cofndr-ai/skills/main/prompts/idea-to-mvp-prompt.md), copy everything, and paste it as your first message (or into the tool's instructions).
2. Describe your startup idea in your own words and follow the questions.

## Tip

Tools that can save files (Claude Code, Cursor) will write the documents to `docs/idea/` for you. In a plain chat (ChatGPT, Claude chat, Grok), the AI will show each document in the chat instead — just copy it into a file if you want to keep it.

---

Prefer a guided experience? Try the portal at [cofndr.ai](https://cofndr.ai). More about using these skills: [cofndr.ai/skills](https://cofndr.ai/skills).
