---
name: git-workflow
description: >-
  Git workflow rules — exact scope of commit / push / reply-review requests,
  mandatory pre-push code review, never committing secrets or local/test config
  changes (env switch, dev URL, debug flags, version fields, lockfile noise),
  branch naming, rebase onto main, git safety, execution report.
  Use BEFORE any git operation beyond read-only — starting a task,
  creating/switching branch, committing, pushing, rebasing, opening an MR/PR,
  replying to review comments. Reads per-repo config from .git-workflow.md at repo root.
---

# Git Workflow Rules

Installed as a plugin — applies to every repo. Repo-specific values live in `.git-workflow.md` at repo root (template: `references/config-template.md`). Commit message format → skill `/git-workflow:commit` (not repeated here).

## 0. Load config

| Call | Purpose |
|------|---------|
| `cat "$(git rev-parse --show-toplevel)/.git-workflow.md"` | Main branch, branch prefixes, platform CLI, build/test commands, extra local-config cases |
| Missing file | Use defaults. Offer once to create it: detect values (below), fill `references/config-template.md`, show it, write only after user OK |

Detect when creating config:

| Value | How |
|-------|-----|
| Main branch | `git symbolic-ref --short refs/remotes/origin/HEAD` → strip `origin/`; fails (no origin/HEAD) → `git remote show origin \| sed -n 's/.*HEAD branch: //p'` |
| Feature prefix | Most common prefix in `git branch -a` / merge commits (`features/`, `feature/`, …) |
| Platform | `git remote -v` host |
| Merge strategy | `git log --merges --oneline -5 <main>` — merge commits present → merge; none → squash/rebase |
| Checks before push | `package.json` scripts (`lint`, `test`, `typecheck`), `tsconfig.json` → `tsc --noEmit`, `*.csproj` → `dotnet build`, `pom.xml`/`build.gradle` → build task |

Defaults: main branch = `main` · feature prefix = `features/` · platform = detect from `git remote -v` (`github.com` → `gh`, else GitLab → `glab`).

## 1. Action scope — do exactly what was asked

| User asks | Claude does | Stops before |
|-----------|-------------|--------------|
| **commit** | Pre-commit checks (section 3) → commit on local via `/git-workflow:commit` | Push |
| **push** | Pre-push review (section 2) → commit pending changes if needed → push | Opening MR |
| **tạo MR / PR** | Push if needed → create MR into main branch | Merge |
| **reply review** | Read review comments → fix code → `Commit → Push → Reply` each thread | Resolving threads (unless asked), merge |

| Without being asked | Rule |
|---------------------|------|
| Create / switch branch | ✅ Allowed (see section 4 switch guard) |
| Anything beyond the requested action | 🚫 No — e.g. "commit" never implies push, "push" never implies MR |
| `amend`, `rebase`, `reset`, `force push`, `stash`, `discard`, `branch -D`, `clean` | 🚫 Only on explicit request naming the action |
| Merge MR/PR, approve, push to main branch, `--no-verify`, edit git config | 🚫 Never |
| Release / version-bump commits | 🚫 Never — release owner does that |

> Approval for one push/MR does **not** carry over to the next one.

## 2. Mandatory pre-push review

Run before **every** push. Review all commits going up, not just the last one.

| # | Check |
|---|-------|
| 1 | `git status` — exact list of changed/untracked files |
| 2 | `git diff` + `git diff --cached` — every hunk read |
| 3 | `git log origin/<main>..HEAD --oneline` + `git diff origin/<main>...HEAD` — full content going up |
| 4 | No debug code, `console.log`, leftover TODO, commented-out experiments |
| 5 | Logic, null/undefined handling, error handling, edge cases of the change |
| 6 | Impact on API contracts, DB schema, shared components / callers |
| 7 | No secrets and no local/test config (section 3) |
| 8 | Build / typecheck / lint / related tests — commands from `.git-workflow.md` if env allows; otherwise say so |
| 9 | Current branch is the intended one; remote + upstream correct (`git branch -vv`, `git remote -v`) |

| Result | Action |
|--------|--------|
| Serious issue found | Fix before push, or STOP and report the risk clearly — never push silently |
| Minor / out-of-scope issue | Report it, don't fix unasked |

## 3. Never commit — secrets & local/test config

Detection is by **what the file / hunk is**, not a fixed file list → works in any repo. Developers switch config locally to run/test; those hunks must never reach a commit.

### 3a. Sensitive files (whole file)

| Category | Examples |
|----------|----------|
| Env files | `.env`, `.env.*`, `appsettings.Development.json`, `local.properties`, `*.local.*` |
| Secrets | Files with API keys, access tokens, passwords, connection strings |
| Keys / certs | `*.pem`, `*.key`, `*.p12`, `*.keystore`, `*.jks`, `*.mobileprovision`, service-account JSON (has `private_key`) |
| Personal / IDE | `.vscode/`, `.idea/`, local paths, personal settings outside the task |

| Nuance | Rule |
|--------|------|
| Don't blanket-exclude `.json` / `.yml` | Judge each file's purpose |
| Example/template files (`.env.example`, `appsettings.example.json`) | OK to commit once all real values are removed |
| File already tracked by git | `.gitignore` does **not** stop it being committed — check the diff |
| User's local config files | Never delete or modify them |
| Secret already staged | Unstage it before continuing; tell user. If it was ever pushed → warn: rotate the secret |

### 3b. Local / test config hunks (inside otherwise-normal files)

| Category | Signals in the diff |
|----------|---------------------|
| Build / env switch | Value flips `store`/`prod`/`release` ↔ `test`/`dev`/`staging`/`debug` (e.g. `BuildType.store → BuildType.test`, `IS_DEV = true`) |
| Endpoint / server | Base URL, host, port changed to dev/test/localhost/LAN IP |
| Debug flags | `debug`, `mock`, `bypass`, `skipAuth`, raised log level, forced feature flag |
| Test credentials | Test user, token, password hard-coded |
| Release / version fields | App version, build number, CodePush/OTA version, `versionCode`, `CFBundleVersion` |
| Tooling noise | Lockfile hash/checksum churn with no dependency change; auto-inserted `packageManager` |
| Repo-declared extras | `.git-workflow.md` → `## Extra local config` (optional) |

### 3c. Before any commit

| Check | Action |
|-------|--------|
| Scan staged + unstaged hunks against 3a/3b | Flagged → don't stage. Report file + line + category |
| File mixes real changes and flagged hunk | Stage only the real hunks (via patch) — confirm with user first |
| User already staged a flagged item | Propose `git restore --staged <file>`; act after confirmation |
| Unsure whether hunk is local config or real change | Ask — never guess |
| Task genuinely requires changing it | Ask user to confirm explicitly |
| Changes outside the task scope | Don't commit them; list them in the report |

## 4. Branch

| Case | Format | Example |
|------|--------|---------|
| Has Jira ticket | `<feature-prefix><JIRA-ID>` | `features/ABC-123` |
| Bug fix, no ticket | `fix/<mo-ta-ngan>` | `fix/quet-modal-ios-con-lai` |
| Maintenance / deps, no ticket | `chore/<mo-ta-ngan>` | `chore/nang-framework-1.4.0` |

| Rule | Detail |
|------|--------|
| Slug | lowercase, kebab-case, ASCII only (Vietnamese → bỏ dấu), ≤ 5 words |
| One ticket = one branch | New ticket → new branch |
| Create from | Fresh `origin/<main>`: `git fetch origin && git switch -c <branch> origin/<main>` — not from current HEAD unless user says it depends on it |
| Switch guard | Dirty worktree → STOP, ask (commit / stash / abort). Never carry or stash changes silently |

## 5. Sync with main — rebase (only when asked)

| Situation | Action |
|-----------|--------|
| Branch not pushed | `git fetch origin && git rebase origin/<main>` |
| Pushed, MR not reviewed | Rebase → `git push --force-with-lease` (force needs its own explicit OK) |
| MR already has review comments | Don't rebase — ask; prefer leaving sync to MR merge |
| Conflict | Stop mid-rebase, show conflicted files, evaluate. Never overwrite others' changes; resolve only if trivially obvious, else ask (continue / abort) |

> Never `git merge <main>` into feature branch. Never plain `--force`.

## 6. Push, MR, reply review

| Step | Rule |
|------|------|
| First push | `git push -u origin <branch>` |
| MR target | Main branch from config |
| MR title | `<JIRA-ID>: <tóm tắt>`; no ticket → `<type>: <tóm tắt>` (same type as the commit) |
| MR description | What changed · why · how to test · screenshots if UI |
| After create | Return MR URL. Never merge, never approve |
| Review fixes | **New commit** per round — never amend/squash reviewed commits. Message: `fix(<scope>): sửa theo review MR !<n> — <tóm tắt> (<JIRA-ID>)` (no ticket → drop `(<JIRA-ID>)`) |
| Reply | After push succeeds: reply **inside each thread** (not a new top-level comment) — what changed + commit hash, or why not changed |
| GitLab | List: `glab mr note list <mr>` → discussion id. Reply: `glab mr note create <mr> --reply <discussion-id> -m "<text>"` |
| GitHub | List: `gh api repos/{owner}/{repo}/pulls/<n>/comments` → comment id. Reply: `gh api repos/{owner}/{repo}/pulls/<n>/comments/<id>/replies -f body="<text>"` |

## 7. Execution report

After every git operation, report:

| Item | |
|------|-|
| Branch | Current branch (+ upstream) |
| Files | Main files changed |
| Commit | Hash + message (if committed) |
| Push | Status + remote branch (if pushed) |
| MR / review | URL, threads replied (if any) |
| Checks | Build/test/lint run + result, or "not run — why" |
| Excluded | Files/hunks left out of commit (section 3) |
| Open issues | Anything not done or risky |

> **Never claim** commit / push / MR / reply succeeded without confirming it from the tool output.
