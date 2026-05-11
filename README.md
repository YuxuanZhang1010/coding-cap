# coding-cap

A Claude Code skill that analyzes **your own Claude Code transcripts** and produces a personalized report scoring your AI-collaboration skills across 7 dimensions — with verbatim evidence from your real sessions and concrete improvement templates.

Designed for people who want to stop being "someone who pastes prompts at Claude" and start being a **vibe coding power user** who can ship complex things with surgical precision.

## Why this exists

Most "how to write better prompts" advice is generic. This skill is different: it reads **your actual history** under `~/.claude/projects/`, finds the patterns you keep repeating, quotes your own words back at you, and tells you exactly what to change next time.

It scores you on 7 dimensions distilled from industry consensus (Anthropic's context-engineering guides, Red Hat's four-pillars framework, the "vibe coding doom loop" literature, and AI-pair-programming research):

1. **Specificity / spec-craft** — does your first prompt include goal + constraints + paths + acceptance criteria?
2. **Task decomposition** — single-target prompts, or "do A and B and also C"?
3. **Agent orchestration** — do you ask Claude to use Explore / Plan / Skill / parallel subagents?
4. **Context hygiene** — `/clear` between tasks, CLAUDE.md upkeep, no context snowballing
5. **🔑 Verification & diagnosis** — the dividing line between real power users and prompt-pasters: do you run tests, ask "why" before "fix it", check for hardcoded secrets, challenge the AI's answer?
6. **Correction quality** — "no, do X instead of Y because Z" beats "wrong, redo"
7. **Collaboration mode** — Claude as a senior engineer you discuss with, vs. a search engine you fight with

It also tracks progress across runs — every report gets archived under `~/.claude/vibe-reviews/`, and the next report diffs against the previous one so you can see which dimensions are improving.

## Install

This is a user-level Claude Code skill. Drop the two files into your skills directory:

```bash
mkdir -p ~/.claude/skills/coding-cap
cp SKILL.md reference.md ~/.claude/skills/coding-cap/
```

Then **restart Claude Code** (or open a new session). Claude Code scans `~/.claude/skills/` at startup.

No plugins, no marketplace, no settings.json edits — just two markdown files.

## Use

In a new Claude Code session:

```
/coding-cap              # default: last 30 days, all projects
/coding-cap 7d           # last 7 days only (faster, sharper signal)
/coding-cap all          # entire history
/coding-cap project=foo  # filter by project (substring match on cwd)
```

You can also trigger it with natural language:

> 分析一下我的 coding 习惯
> Analyze my Claude Code history
> Review my vibe coding

Claude reads candidate `.jsonl` transcripts under `~/.claude/projects/`, parses them with `jq`, scores each dimension against `reference.md`'s anchors, and writes a report to `~/.claude/vibe-reviews/coding-cap-<YYYY-MM-DD-HHMM>.md`.

The report includes:
- Total score (X / 35) with a one-line verdict
- 7 dimension scorecards, each with a verbatim quote from your actual transcript + a rewritten "do this instead" template
- Your top 3 recurring bad-prompt patterns
- Top 5 ROI-ranked improvements with copy-pastable replacement prompts
- 2-3 personalized prompt templates tuned to the kind of work you actually do
- 3 concrete practice tasks for next week
- Delta vs. your previous report (after the first run)

## What it does NOT do

- Send your transcripts anywhere. Everything is local; the report sits in `~/.claude/vibe-reviews/`.
- Modify your settings, hooks, or any existing files.
- Require API keys, network access, or external services.
- Sugarcoat. The scoring rubric in `reference.md` is deliberately strict — a 5/5 is hard to get.

## How the scoring rubric was built

`reference.md` consolidates evaluation criteria from:

- Anthropic Engineering — *Effective context engineering for AI agents*
- Anthropic Engineering — *Effective harnesses for long-running agents*
- Red Hat Developer — *Vibes, specs, skills, and agents: The four pillars of AI coding*
- Product Talk — *Vibe Coding Best Practices: Avoid the Doom Loop*
- Anthropic — *Claude Code Best Practices*
- HumanLayer — *Writing a good CLAUDE.md*
- arxiv 2509.19708 — empirical study on AI's effect on developer productivity
- HackerRank — *AI Pair Programming Interviews*

Full reference list at the bottom of `reference.md`.

## Limitations & known gaps

- Skill triggering relies on Claude reading the YAML frontmatter `description` field — if your invocation phrasing is very different from what's listed, fall back to typing `/coding-cap` explicitly.
- The 7-dimension framework reflects May 2026 community consensus. As agent harnesses evolve (longer-running autonomous agents, better persistent memory), dimensions like "context hygiene" may compress or split. Pull requests welcome.
- Evidence quotes are raw — they will contain your real file paths, project names, and business terms. Don't share the generated reports publicly without redacting.

## Customizing

Two main knobs in `reference.md`:

- **Scoring anchors per dimension** — edit the 1-5 descriptions if you disagree with the cutoffs.
- **Bad-pattern dictionary** — add/remove specific anti-patterns. The skill clusters your prompts against this dict to find your top 3 recurring mistakes, so adding patterns relevant to your stack (e.g. SQL injection prompts for backend devs) makes the report sharper.

If you change `SKILL.md`'s report template, the diff-vs-previous-report logic still works as long as the dimension headings (`### 1. ...` through `### 7. ...`) stay numbered.

## Contributing

PRs and issues welcome. Useful contributions:

- New evaluation dimensions backed by linkable references
- Better bad-pattern detection regexes
- Translations of the scoring rubric (currently mixed Chinese/English)
- Additional language detection so the report can speak the user's preferred language

## License

[MIT](./LICENSE) — use, modify, redistribute freely. Attribution appreciated but not required.

## Acknowledgements

Built collaboratively in Claude Code by [@YuxuanZhang1010](https://github.com/YuxuanZhang1010). The framework synthesis would not exist without Anthropic's engineering writeups, Red Hat's pillars framing, and the doom-loop analysis literature.
