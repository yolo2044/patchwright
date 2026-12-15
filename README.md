# patchWright

patchWright is a patch generation & checking agent workspace: a local CLI for generating unified diffs and checking patch files, plus an agent definition and system prompt drafts.

## Layout

- `patchwright.py` — local CLI: generate unified diffs, check patch files
- `agent/patchwright.yaml` — agent definition draft
- `prompts/system.md` — system prompt draft
- `examples/` — example files

## Usage

```bash
python3 patchwright.py diff examples/before.txt examples/after.txt
python3 patchwright.py check examples/example.patch
```

Status: starter skeleton, exploring deployment on AgentScope / QwenPaw.
