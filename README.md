# git-workflow

Claude Code plugin with the Git workflow rules Claude follows in every repo.

## Install

```
/plugin marketplace add Duon0402/git-workflow
/plugin install git-workflow@git-workflow-marketplace
```

## Skills

| Skill | Use |
|-------|-----|
| `git-workflow:git-workflow` | Loaded automatically before git operations: action scope (commit / push / reply review), pre-push review, secrets & local/test config guard, branch naming, rebase, MR, execution report |
| `git-workflow:commit` | `/git-workflow:commit <JIRA-ID> [--quick]` — Conventional Commits, Jira ID at end of subject |

## Per-repo config

Optional `.git-workflow.md` at repo root: main branch, feature prefix, platform, checks before push,
extra local-config cases. If it is missing, Claude detects the values and offers to create it.
Template: `plugins/git-workflow/skills/git-workflow/references/config-template.md`.

Optional `.commit-scopes` at repo root: scope allowlist for the commit skill.
