# Hyperresearch V8 — raising-agents fork

Fork of [jordan-gibbs/hyperresearch](https://github.com/jordan-gibbs/hyperresearch) v0.8.5.

These are the 17 Claude Code skill files (`SKILL.md`) that implement the V8 pipeline, plus a PostToolUse hook for Obsidian vault integration. Changes are described in [`CHANGELOG.md`](./CHANGELOG.md) and proposed upstream in [`UPSTREAM_CONTRIBUTION.md`](./UPSTREAM_CONTRIBUTION.md).

## Install

```bash
# Copy skills into your Claude Code skills directory
cp -r skills/hyperresearch* ~/.claude/skills/

# Optional: add the hook to your project
cp hooks/research_postprocess.py your-project/.claude/hooks/

# Register the hook in your project's .claude/settings.json:
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write",
        "hooks": [{ "type": "command", "command": "python3 .claude/hooks/research_postprocess.py" }]
      }
    ]
  }
}
```

## Usage

```
/hyperresearch <query>                          # full tier auto-classified
/hyperresearch light <query>                    # force light tier
/hyperresearch light research/briefs/brief.md   # query from file, light tier
/hyperresearch full <query>                     # force full tier
/hyperresearch light --polish <query>           # light tier + polish steps
```

## What changed vs upstream

See [`CHANGELOG.md`](./CHANGELOG.md) for full details. Summary:

| Change | Scope | Upstream-worthy? |
|---|---|---|
| File-path query resolution | Entry skill | Yes — proposed |
| Steps 15+16 opt-in for light tier | Entry + step 10 | Yes — proposed |
| Curation pass in step 16 | Step 16 | Yes — proposed |
| PostToolUse hook (Obsidian prep) | New file | No — project-specific |

## Upstream

- Repo: https://github.com/jordan-gibbs/hyperresearch
- Version forked: v0.8.5
- Proposed contribution: [`UPSTREAM_CONTRIBUTION.md`](./UPSTREAM_CONTRIBUTION.md)
