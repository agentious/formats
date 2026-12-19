# Agent file frontmatter

An agent file is Markdown with a YAML frontmatter block on its first lines. agentious reads and rewrites the frontmatter with a YAML parser that keeps comments and key order. There is no JSON Schema for it: the keys are those of the harness the agent runs in (for Claude Code, `name`, `description`, `tools`, `model` and so on), and agentious only adds or checks a few.

```markdown
---
name: reviewer
description: Reviews a diff for bugs
tools: Read, Grep
---
The agent's instructions.
```

## Rules agentious applies

- The file starts with `---` on line 1 (a leading byte order mark and CRLF line endings are accepted and normalized to LF) and the block ends with a line holding only `---`.
- The block must be a YAML map. Any other YAML, or a `---` inside the block, is refused.
- Anchors and aliases (`&x`, `*x`) are refused.
- Tabs at the start of a line are read as two spaces.
- If a plain value holds a character YAML reads as syntax (`{ } [ ] * & # ! | > % @`, a backtick, or `: `) and the block does not parse, agentious quotes that value and parses again, as Claude Code 2.1.332 does. A value that is already quoted, or a flow list such as `[a, b]`, is left as it is.
- Settings from `agents.defaults` of [config.md](config.md) (`omitClaudeMd`, `model`, `maxTurns`) are written into the block at install and update only when the agent does not set them.
