# Proof: Hello GitHub Actions

Captured from `ChromeData/skills-hello-github-actions` before the lab repository was deleted to keep the account tidy. Course-bot commits are in UTC; mine are in US Eastern.

## Completion

- **Course issue #1** "Exercise: Hello GitHub Actions": closed by the course bot
- **Completion commit:** `ffa23de` by `github-actions`, 2026-12-09 02:04 UTC, "Congratulations!🎉"

## My commits (branch `welcome-workflow`)

| Commit | Date | Message |
|--------|------|---------|
| `c183b3f` | 2026-12-06 14:24 | Add welcome comment workflow for pull requests |
| `981e334` | 2026-12-06 14:26 | Add welcome comment workflow for pull requests |
| `694fe5a` | 2026-12-06 14:28 | Add welcome comment job to pull request workflow |
| `13b29bd` | 2026-12-06 14:31 | Add welcome comment step to GitHub Actions workflow |
| `c9a913c` | 2026-12-08 21:03 | Merge pull request #2 from ChromeData/welcome-workflow |

Each commit is one course step: trigger, then job, then step.

## Pull request

- **PR #2 "Welcome workflow"**, `welcome-workflow` → `main`, **merged**. The workflow ran on the PR and posted "Welcome to the repository!"

## Deliverable

- [`welcome.yml`](welcome.yml), the finished workflow, copied from the lab repo's `.github/workflows/welcome.yml`
