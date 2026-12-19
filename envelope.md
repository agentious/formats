# The `--json` envelope

Every agentious command run with `--json` prints one JSON object on stdout. Schema: `schemas/envelope.schema.json`. All objects are strict: unknown fields are not allowed.

| Field | Type | Meaning |
| --- | --- | --- |
| `v` | `1` | envelope version |
| `status` | `ok`, `approval_required`, `conflict` or `error` | outcome |
| `warnings` | array of strings | notes that do not change the outcome |
| `data` | any, or the error object below | the command's result |
| `plan` | plan object | what the command would change; required for `approval_required`, optional otherwise (`schemas/plan.schema.json`) |

## Status and exit code

| `status` | Exit code | `data` |
| --- | --- | --- |
| `ok` | 0 | the command's result |
| `approval_required` | 3 | the result so far; `plan` lists what needs approval |
| `conflict` | 4 | the result so far |
| `error` | by `data.code`, see below | the error object |

## The error object

`code` (string) and `message` (string) are always present. Some codes add fields:

- `actions`: array of action names a policy denied (`source.add`, `install.external`, `install.generated`, `install.local`, `mcp.move`, `risk.high`, `run.ephemeral`, `scan.remote`).
- `paths`: array of paths involved.
- `candidates`: for `ambiguous_id`, objects `{id, owner, slug}` of every match.
- `versions`: for `sha256_required`, objects `{sha256, commit, published_at, yanked, yank_reason?}`, newest first.

Exit codes of `error` by `code`: `usage`, `invalid_repo`, `invalid_agent` and `relative_config_dir` exit 2; `validation_failed` exits 5; `policy_denied` exits 6; `interrupted` exits 130; every other code exits 1.
