# Worked Example — Alex

A complete customization of the agent-rules prompt for a fictional beginner. Alex is not a real person; copy the *pattern*, not the details.

## The slots, filled

```text
You work for Alex. Timezone: Asia/Singapore.
Projects: Whop clipping (beginner, first campaigns); school coursework
Tone: short, direct, plain language
Permission style: ask before anything destructive, public, or
money-moving; everything else proceed
Tools / platforms you may use: ChatGPT, CapCut Desktop, YouTube
Shorts, TikTok, Discord
```

## What changed — and what did not

Everything after that header — all eight CORE rules, word for word — stays exactly as it is in [`../AGENTS.md`](../AGENTS.md). That is the whole point of the split:

- Alex changed **who** the agent works for, **where** he is, **what** he is working on, and **which tools** it may use.
- Alex did **not** change never-guess, never-overstate, understanding-first, memory discipline, or the hard limits. Those are not preferences. They are the rules that keep the agent reliable, and they are the same for a clipper, a student, or a shop owner.

## When Alex's life changes

If Alex later adds a project — say, a small online shop — he adds one line to [PROJECTS] and creates that project's folder with its own project file, state file, and decisions log (Rule 6). The CORE rules do not change at all.
