# The lock file

`agentious.lock.json` records every agent agentious installed in a scope. Schema: `schemas/lock.schema.json`. The file is JSON, two-space indented, LF line endings, ending in a newline; `agents` keys are sorted. agentious refuses to overwrite a lock it cannot read.

Top level: `version` (`1`) and `agents`, an object from agent id to entry. A `sha256` value is `sha256:` followed by 64 lowercase hex digits.

## Entry fields

| Field | Type | Meaning |
| --- | --- | --- |
| `source` | string | id of the source the agent came from |
| `origin` | `local` or `generated`, optional | `local`: installed from a file on disk (`spec` is `file:<absolute path>`, `commit` is its sha256 hex, never fetched) |
| `spec` | string | the source spec the agent was fetched from |
| `path` | string | the agent's path inside the source |
| `record` | string, optional | the registry record id of a registry install |
| `commit` | 40 or 64 hex digits | the commit installed |
| `license` | string or null | the SPDX license found, if any |
| `base` | sha256 | hash of the file as fetched, after transforms |
| `installed` | sha256 | hash of the file on disk when installed |
| `file` | string | where the agent file was written |
| `transforms` | array of strings | transforms applied to the file |
| `mcpMoved` | array of `{name, from}` | MCP servers moved out of the agent file |
| `mcpInlined` | object, optional | MCP server definitions kept inline, by name |
| `mcpAuth` | object, optional | per-server auth metadata of a bundle install |
| `skills` | array of `{name, path, base}` | skills installed with the agent |
| `rules` | `{path, sha256, at}`, optional | the agent's rules file; `at` is `top` or `bottom` |
| `risk` | array of strings | risk findings approved at install |
| `approvedAt` | ISO 8601 date-time | when the install was approved |
| `status` | `clean`, `modified` or `conflict` | the file's state against `installed` and `base` |

An MCP server definition (`mcpInlined`) holds the optional keys `type` (`stdio`, `http`, `sse` or `ws`), `command`, `args`, `env`, `url`, `headers`, `headersHelper`, `oauth`, `timeout` and `alwaysLoad`.
