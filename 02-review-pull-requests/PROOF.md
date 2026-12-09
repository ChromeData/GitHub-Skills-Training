# Proof: Review Pull Requests

Captured from `ChromeData/skills-review-pull-requests` before the lab repository was deleted to keep the account tidy. Course-bot commits are in UTC; mine are in US Eastern.

## Completion

- **Course issue #1** "Exercise: Review Pull Requests": closed by the course bot
- **Completion commit:** `0ff1cae` by `github-actions`, 2026-12-06 16:56 UTC, "Congratulations!🎉"

## Commits

| Commit | Author | Date | Message |
|--------|--------|------|---------|
| `8d1c076` | course bot | 2026-12-06 03:06 UTC | Update game over message (the PR under review) |
| `caa80a6` | me | 2026-12-06 11:54 | Update index.html: "Make the end game experience more friendly" (my suggested change, committed from the review) |
| `a0efb88` | me | 2026-12-06 11:55 | Merge pull request #2 from ChromeData/update-game |

## Pull request and review

- **PR #2 "Update game over message"**, `update-game` → `main`, **merged**
- **Review comment with a suggested change:**

  ````markdown
  ```suggestion
  <h2 hidden>Game over! Want to play again?! Just click refresh. 🧑🚀!</h2>
  ```
  Let's make it a bit more friendly. 🤓
  ````

- **Review:** "Looks good to me. I think this is more intuitive. Nice work!"

## Deliverable: the merged change (commit `caa80a6`)

```diff
-<h2 hidden>Game over, refresh to play again 🧑‍💻 🤖!</h2>
+<h2 hidden>Game over! Want to play again?! Just click refresh. 🧑🚀!</h2>
```
