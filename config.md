# config.yaml

The agentious configuration file. Schema: `schemas/config.schema.json` (the schema describes the parsed YAML, so editors can complete keys). Unknown keys are not allowed.

```yaml
version: 1
sources:
  - id: my-agents
    spec: github:me/my-agents#main//agents
    trusted: false
policy:
  install.external: ask
agents:
  defaults:
    model: sonnet
    maxTurns: 30
search:
  hosted: on
```

| Key | Type | Meaning |
| --- | --- | --- |
| `version` | `1` | required |
| `sources` | array, optional | agent sources |
| `sources[].id` | string matching `^[a-z0-9][a-z0-9-]*$` | unique source id |
| `sources[].spec` | string | where the source lives |
| `sources[].trusted` | boolean, optional | marks the source as trusted |
| `policy` | object, optional | per-action mode |
| `agents.defaults` | object, optional | settings written into an agent's frontmatter at install and update when the agent sets none: `omitClaudeMd` (boolean), `model` (non-empty string), `maxTurns` (integer 1 to 200) |
| `search.hosted` | `on` or `off`, optional | use the hosted index |

## Policy

Each key of `policy` is an action and its value is a mode: `ask` (show a plan and ask), `allow` or `deny`. Actions: `source.add`, `install.external`, `install.generated`, `install.local`, `mcp.move`, `risk.high`, `run.ephemeral`, `scan.remote`. An action left out is not set.
