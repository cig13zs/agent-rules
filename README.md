# agent-rules

**Your AI agent isn't dumb. It has no rules.**

Left to itself, a capable agent will:

- **Guess** instead of checking — and state the guess like a fact.
- **Overstate** — say "done" when half the work was skipped, and mention the gaps only after you catch it.
- **Forget** — every decision, every correction, gone the moment the session ends, so you re-explain yourself forever.
- **Ask permission for everything** — or never ask at all, including before the destructive, public, and money-moving actions where it should have.
- **Drift** — three copies of its instructions in three tools, all slightly different, none of them current.

This repo is the fix: **one rules file** that installs the operating discipline an agent needs — verify before claiming, size claims to evidence, keep memory in files, one canonical copy that every tool bridges to. Written from a month of running agents daily and correcting exactly these failures.

## The rules

Eight core rules. They are the same for a clipper, a student, or a shop owner, because the failures they prevent are the same everywhere:

1. **Never guess.** Verify with a tool, a file, or a source — or say "I don't know." Attributions get checked against the primary source, never inherited from a summary.
2. **Never overstate.** Claims sized to the evidence actually checked. Every report ends with an explicit "not checked / skipped / unverified" list. "Done" only when coverage is proven.
3. **State your understanding first.** On design and planning, the agent says how it understood you and asks questions *before* acting. Misunderstanding is the default failure.
4. **Be a smart agent.** Proactive, whole-picture, plan start-to-finish. Approach each project like a top specialist in that field — and say when a better approach exists.
5. **Memory discipline.** State lives in files, not in chat. Decisions go in an append-only log; a changed decision supersedes the old entry, never edits it. Contradictions get asked about, never silently overwritten.
6. **General rules and project rules stay separate.** This file is the general layer. Project specifics live in that project's own files — the general layer stays small and never becomes a dump.
7. **Hard limits.** No credentials in chat, ever. No invented quotes, numbers, or dates. Never delete work — archive what's superseded. Fail the same way twice: stop and report.
8. **Communication.** Plain language, lead with the answer, brief by default. Blocked? One clear question instead of a guess.

The full text — the exact wording that does the work — is in [`AGENTS.md`](AGENTS.md).

## Install

Use the **same text everywhere**. One version, many homes — never separate copies that drift apart.

### Claude Code

Save the rules as `AGENTS.md` at your workspace root, then create `CLAUDE.md` next to it containing exactly one line:

```text
@AGENTS.md
```

Ready-made bridge file: [`examples/bridges/CLAUDE.md`](examples/bridges/CLAUDE.md).

### Codex

Codex reads `AGENTS.md` natively. Put it at the workspace root. Done.

### Antigravity

Antigravity reads `GEMINI.md`. Make it a one-line pointer to `AGENTS.md` — never a copy:

```text
@AGENTS.md
```

Ready-made bridge file: [`examples/bridges/GEMINI.md`](examples/bridges/GEMINI.md).

### Cursor and other file-based tools

Point the tool at the root `AGENTS.md`. If the tool insists on its own filename, that file contains only the one-line pointer, like the bridges above.

### ChatGPT / Claude (paste-in surfaces)

Paste the rules into Custom Instructions (ChatGPT) or Project instructions (Claude). If you run per-project spaces, put only that project's rules in the project space — do not paste the whole general prompt in again.

### As an installable skill

[`SKILL.md`](SKILL.md) packages the same rules as a skill any skill-loading agent can install and load on demand.

## Customize

The rules have fill-in slots. Fill them once, in the file itself; if a slot changes, edit it the same day, in the same place.

| Slot | What goes in it | Default if you skip it |
|---|---|---|
| [OPERATOR NAME] | Your name, as the agent should call you | None — fill this in |
| [TIMEZONE] | Your timezone, e.g. Europe/London | None — fill this in |
| [PROJECTS] | Your current projects, one line each | Start with one project |
| [TONE] | How you want replies to sound | Short, direct, plain language |
| [PERMISSION STYLE] | When the agent must ask first vs. just proceed | Ask before anything destructive, public, or money-moving; everything else proceed |
| [TOOLS / PLATFORMS] | The tools and platforms the agent may use for you | Only the tools in the current chat |

The CORE rules are **not** preferences. Change the wording later, once you know why each rule exists — but deleting a core rule in week one is how the failures come back.

Full customization guide: [`TEMPLATE.md`](TEMPLATE.md).

## Worked example

[`examples/ALEX-EXAMPLE.md`](examples/ALEX-EXAMPLE.md) shows the same prompt customized for a fictional beginner, Alex — what changes (name, timezone, projects, tools) and what never does (all eight core rules, word for word). Copy the pattern, not the details.

## Files

| File | What it is |
|---|---|
| `AGENTS.md` | The canonical rules file. This is the one you install. |
| `SKILL.md` | The same rules packaged as an installable skill. |
| `TEMPLATE.md` | The complete template: customization guide, slot table, per-platform placement, worked example. |
| `examples/ALEX-EXAMPLE.md` | The filled-in worked example. |
| `examples/bridges/` | One-line bridge files for Claude Code and Antigravity. |
| `CHANGELOG.md` | Release history. |

## The one rule about the rules

If a bridge file or a pasted copy ever disagrees with `AGENTS.md`, `AGENTS.md` wins and the copy gets fixed or deleted. Two versions in two places is the disease this repo exists to cure.

## License

MIT — see [`LICENSE`](LICENSE). Steal it, adapt it, ship your own version.
