# agentious/formats

The file formats of [agentious](https://agentious.ai), the package manager for Claude Code subagents: JSON Schemas for the machine-readable files and short format documents. Licensed under Apache-2.0, see [LICENSE](LICENSE).

The schemas are generated from the zod models in the agentious CLI (`node scripts/export-formats.ts <outDir>`), so they match the CLI release they were exported from. Do not edit them here.

## Files

| File | Describes |
| --- | --- |
| [envelope.md](envelope.md), `schemas/envelope.schema.json` | the `--json` output of every command |
| [lock.md](lock.md), `schemas/lock.schema.json` | `agentious.lock.json`, the record of installed agents |
| [config.md](config.md), `schemas/config.schema.json` | `config.yaml`, sources, policy and defaults |
| [agent-frontmatter.md](agent-frontmatter.md), [`schemas/agent-frontmatter.schema.json`](schemas/agent-frontmatter.schema.json) | the parsed YAML frontmatter of an agent file |
| `schemas/plan.schema.json` | the plan an install, update or removal shows before it asks for approval |
| `manifest.json` | the sha256 of every file of an export, LF-normalized text |

Other schemas that the CLI exports appear next to these under `schemas/`.

The community list of agent sources has its own repository, `agentious/sources`; its `sources.json` format is documented there.
