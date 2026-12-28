# Favorite Workflow Skills

A collection of Claude Code skills I use in my workflow. I didn't write the originals — credit goes to the authors below. I have changed some of them to fit how I work, mainly so that plans, decisions and progress live in Notion and never in a project's repository.

## Credits

### Matt Pocock — [mattpocock/skills](https://github.com/mattpocock/skills)

- `grill-me`
- `grill-with-docs`
- `grilling`
- `domain-modeling` — changed: the glossary and decisions go on a Notion card instead of `CONTEXT.md` and `docs/adr/`

### clwillingham — [clwillingham/lean-dev-workflow](https://github.com/clwillingham/lean-dev-workflow)

Changed: the plan is a page inside the project's Notion card instead of a file in `docs/work/`, small clear requests skip the plan, and work ends in one pull request.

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
| `domain-modeling` | `dev-workflow`* | No |
| `codebase-recon` | — | Yes |
| `debug-rootcause` | `dev-workflow`*, only to log a cause on a plan | Yes |
| `grill-me` | `grilling` | No |
| `grill-with-docs` | `grilling`, `domain-modeling` | No |
| `dev-workflow` | `plan-work`, `implement-task`, `review-changes`, `codebase-recon`, `debug-rootcause` | No |
| `plan-work` | `dev-workflow`*, `codebase-recon` | No |
| `implement-task` | `dev-workflow`*, `plan-work`, `review-changes`, `codebase-recon` | No |
| `review-changes` | `implement-task` (to act on its findings) | Review only |

\* These read `../dev-workflow/references/*.md` directly, so `dev-workflow` must sit in the **same skills folder** as them, under its original folder name.

The dev workflow and `domain-modeling` also need a Notion connector that can read and edit pages.

So in practice there are two groups, and each should be installed whole:

- **Grilling:** `grilling`, `domain-modeling`, `grill-me`, `grill-with-docs` (`domain-modeling` and `grill-with-docs` also need the dev workflow group)
- **Dev workflow:** `dev-workflow`, `plan-work`, `implement-task`, `review-changes`, `codebase-recon`, `debug-rootcause`

## Settings

The skills find Notion through a small file on your own computer, `~/.claude/lean-dev-kit/config.md`. It is not in this repository, because the repository is public. It holds:

```markdown
- Projects database: <name>
- Data source: <collection:// address>
- Repository property: <the property that links a card to its repository>
```

If it is missing, the skills look for the database, check it with you and write the file. Plans that could not reach Notion wait in `~/.claude/lean-dev-kit/offline/`. Plans for projects where you did not want a card are kept in `~/.claude/lean-dev-kit/no-card/`.

## Changing the workflow

| To change | Edit |
|---|---|
| What counts as tiny, small or needing a plan, and the rules that always hold | `dev-workflow/SKILL.md` |
| What gets written on the Notion card, and when | `dev-workflow/references/notion.md` |
| What a plan page looks like | `dev-workflow/references/plan-page.md` |
| What always needs a plan and a full review | `dev-workflow/references/contract.md` |
| How questions are asked and approval is given | `plan-work/SKILL.md` |
| How work finishes | `implement-task/SKILL.md`, "Ship gate" |

Change it here first, then copy it to `~/.claude/skills/` as below.

## Usage

Copy skill folders into `~/.claude/skills/`, keeping the folder names. Copy a whole group from the list above, not a single dependent skill. When updating, delete the old copy of each folder first, so renamed files do not linger.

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
