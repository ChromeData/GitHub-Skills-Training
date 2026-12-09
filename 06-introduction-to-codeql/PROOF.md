# Proof: Introduction to CodeQL

Captured from `ChromeData/skills-introduction-to-codeql` on Dec 9 2026, before the lab repository was deleted to keep the account tidy. Hashes are short git SHAs. Course-bot commits are in UTC; mine are in US Eastern.

## Completion

- **Course issue #1:** closed by the course bot on 2026-12-09 15:35 UTC, after its final **Review** comment
- **Completion commit:** `c4a60d6` by `github-actions`, "Congratulations!🎉" (adds the completion banner to the lab README)

## My commits

| Commit | Date | Message | What it was |
|--------|------|---------|-------------|
| `7285f87` | 2026-12-08 | Fix SQL query to use wildcard search for book names | Vulnerable line committed to `main` by mistake |
| `994bec4` | 2026-12-08 | Fix SQL query syntax for book name search | Put the safe line back on `main` |
| `2788e19` | 2026-12-08 | Fix SQL query to use wildcard for name search | Vulnerable line on branch `ChromeData-patch-1` (Step 2) |
| `236282f` | 2026-12-08 | Trigger CodeQL scan | Empty commit to retrigger the PR scan |
| `e31aa48` | 2026-12-09 | Merge pull request #2 from ChromeData/ChromeData-patch-1 | Merged PR #2 (Step 3) |
| `793a889` | 2026-12-09 | Fix SQL query syntax for book name search | The fix (Step 4) |

## Pull request

- **PR #2 "learning-codeql"**, branch `ChromeData-patch-1` → `main`, **merged** 2026-12-09 15:05 UTC

## Code scanning alert (from the API)

| Field | Value |
|-------|-------|
| Alert | #1 |
| Rule | `py/sql-injection` |
| Severity | High |
| Tags | `security`, `external/cwe/cwe-089` |
| Location | `server/routes.py:16` |
| Opened | 2026-12-09 15:06 UTC, right after the PR merge |
| Final state | **fixed**, closed by the rescan after commit `793a889` |

The dismissal (**Used in tests**) and the reopen happened in the alert's audit trail. The API returns only an alert's current state, so those two events aren't in the table. The course bot confirmed them: I commented "Hey @professortocat, I've closed an reopened an alert. What is the next step?" at 15:31 UTC, and it posted Step 4 at 15:32 UTC.

## The fix (commit `793a889`)

```diff
-                       "SELECT * FROM books WHERE name LIKE '%" + name + "%'"
+                       "SELECT * FROM books WHERE name LIKE %s", name
```

## Course bot step timeline (issue #1)

| UTC | Event |
|-----|-------|
| 12-09 04:05 | Step 1 posted |
| 12-09 04:12 | Step 1 passed, Step 2 posted |
| 12-09 04:31 | Step 2 passed, Step 3 posted |
| 12-09 15:32 | Step 3 passed, Step 4 posted |
| 12-09 15:35 | Step 4 passed, final review posted, issue closed |
