# Favorite Workflow Skills

A collection of Claude Code skills I use in my workflow. I didn't write these — all credit goes to the original authors below.

## Credits

### Matt Pocock — [mattpocock/skills](https://github.com/mattpocock/skills)

- `grill-me`
- `grill-with-docs`
- `grilling`
- `domain-modeling`

### clwillingham — [clwillingham/lean-dev-workflow](https://github.com/clwillingham/lean-dev-workflow)

- `dev-workflow`
- `plan-work`
- `implement-task`
- `review-changes`
- `codebase-recon`
- `debug-rootcause` — specified in that repo's `PROPOSAL.md` but not shipped there; written here from that spec so `dev-workflow`'s "stuck" step has somewhere to go.

## Dependencies

Some skills are shortcuts to, or steps of, other skills and break if those aren't installed too. Each dependent skill now stops and says what's missing rather than improvising.

| Skill | Needs | Works alone? |
|---|---|---|
| `grilling` | — | Yes |
| `domain-modeling` | — | Yes |
| `codebase-recon` | — | Yes |
| `debug-rootcause` | — | Yes |
| `grill-me` | `grilling` | No |
| `grill-with-docs` | `grilling`, `domain-modeling` | No |
| `dev-workflow` | `plan-work`, `implement-task`, `review-changes`, `codebase-recon`, `debug-rootcause` | No |
| `plan-work` | `dev-workflow`*, `codebase-recon` | No |
| `implement-task` | `dev-workflow`*, `plan-work`, `review-changes`, `codebase-recon` | No |
| `review-changes` | `implement-task` (to act on its findings) | Review only |

\* `plan-work` and `implement-task` read `../dev-workflow/references/*.md` directly, so `dev-workflow` must sit in the **same skills folder** as them, under its original folder name.

So in practice there are two groups, and each should be installed whole:

- **Grilling:** `grilling`, `domain-modeling`, `grill-me`, `grill-with-docs`
- **Dev workflow:** `dev-workflow`, `plan-work`, `implement-task`, `review-changes`, `codebase-recon`, `debug-rootcause`

## Usage

Copy skill folders into `~/.claude/skills/`, keeping the folder names. Copy a whole group from the list above, not a single dependent skill.

Install everything:

```bash
cp -R grilling domain-modeling grill-me grill-with-docs dev-workflow plan-work implement-task review-changes codebase-recon debug-rootcause ~/.claude/skills/
```

Just the grilling group:

```bash
cp -R grilling domain-modeling grill-me grill-with-docs ~/.claude/skills/
```

Just the dev workflow group:

```bash
cp -R dev-workflow plan-work implement-task review-changes codebase-recon debug-rootcause ~/.claude/skills/
```
