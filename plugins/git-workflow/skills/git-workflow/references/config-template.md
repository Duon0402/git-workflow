# Template: `.git-workflow.md` (repo root, committed)

```markdown
# Git workflow config

- Main branch: main
- Feature prefix: features/
- Platform: gitlab (glab) | github (gh)
- Merge strategy: merge commit via MR (no squash)

## Checks before push
- <command, e.g. npx tsc --noEmit>
- <command, e.g. yarn lint>

## Extra local config
<!-- Optional. Only repo-specific cases the generic detection can't infer. -->
```
