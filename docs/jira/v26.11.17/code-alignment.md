# code-alignment — engineering-standards v26.11.17

Standing: PASS

## Identity
- Path: `/Users/sac/engineering-standards`
- Branch at generation: rfc/aloop-0005-autonomous-loop
- HEAD: c3918a408a2a487b1a275e1ccd71bd1e940a2c7d
- Tracked files: 112
- Tracked docs markdown: 19

## Build manifests (tracked at the commit above)
- `AGENTS.md`
- `README.md`

## Top-level layout (tracked file counts)
- `.`: 5
- `.claude`: 1
- `.github`: 3
- `agent-transcripts`: 4
- `ai`: 4
- `archive`: 4
- `code`: 5
- `docs`: 20
- `process`: 15
- `scripts`: 10
- `semantic`: 29
- `templates`: 12

## Prior doc waves
- `docs/jira/v26.11.16`

## Falsifiers
- Any tracked path above absent at HEAD, or a count differing from `git ls-files`.
- HEAD sha not equal to or an ancestor of the live HEAD.

## Acceptance
```bash
python3 ~/zcode-cli/scripts/docs_v261117.py validate /Users/sac/engineering-standards
```
Expected: exit 0 and `PASS`.

## See Also
- `~/zcode-cli/scripts/docs_v261117.py`
