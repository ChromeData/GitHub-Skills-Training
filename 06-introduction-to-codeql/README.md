# 6. Introduction to CodeQL

**Course:** [skills/introduction-to-codeql](https://github.com/skills/introduction-to-codeql)
**Status:** Complete · [Proof](PROOF.md)

CodeQL is GitHub's code scanner. It reads source code without running it and flags security bugs before they ship. In this course I turned it on, planted a SQL injection bug, watched CodeQL catch it, triaged the alert, and fixed it.

## In plain English

**Think of CodeQL as a home inspector.** It walks through your code and reports "this door has no lock" before any burglar shows up. No attack has to happen for the weakness to be found; it's visible just by reading the code.

**The SQL injection bug, as a robot reading a note:** the database is a robot that does exactly what a written note says.
- **Unsafe (gluing):** you write "Find books named ___" and fill the blank with whatever the customer typed. If they type `Harry'; DELETE EVERYTHING --`, the note now reads "Find books named Harry. DELETE EVERYTHING." The robot can't tell your words from theirs, so it does both.
- **Safe (parameters):** you write "Find books named [what's in the envelope]" and put the customer's words in a sealed envelope. The robot only ever treats the envelope as a name to search for. Even "DELETE EVERYTHING" is just a strange book title.

**Bottom line:** customer words go in the envelope. Never write them onto the note.

## Key terms

| Term | Meaning |
|------|---------|
| **Code scanning** | GitHub's feature for finding security bugs in code. CodeQL is the built-in engine behind it. |
| **Static analysis** | Checking code by reading it, not running it. No attack has to happen for a bug to be found. |
| **Default setup** | One-click CodeQL: detects the languages in the repo and scans on pushes and pull requests to `main` |
| **Query suite** | The set of rules CodeQL checks. *Default* is high-confidence; *Extended* adds more. |
| **Alert** | A finding under **Security → Code scanning**, with a severity, the file and line, a description and a fix |
| **CWE** | Common Weakness Enumeration, a numbered catalog of every kind of software weakness. [CWE-89](https://cwe.mitre.org/data/definitions/89.html) is SQL injection. |
| **Source → sink** | The path from user input (*source*) to where it's used dangerously (*sink*). **Show paths** on an alert draws it. |

## What I did

| Step | Action | Result |
|------|--------|--------|
| 1 | **Settings → Advanced Security → CodeQL → Set up → Default** | First scan ran on `main` for Python and GitHub Actions code |
| 2 | Changed line 16 of `server/routes.py` to a vulnerable query, on a new branch, and opened PR #2 `learning-codeql` | PR created for CodeQL to scan |
| 3 | Merged the PR | CodeQL scanned `main` and opened **alert #1: `py/sql-injection`, severity High, CWE-89** |
| 3 | Dismissed the alert as **Used in tests** with a note, then reopened it | Both actions recorded in the alert's audit trail |
| 4 | Fixed line 16 on `main` | CodeQL rescanned and closed alert #1 as **Fixed** |

## The bug

```diff
# Safe: user input is passed separately, as a parameter
- "SELECT * FROM books WHERE name LIKE %s", name

# Vulnerable: user input is glued into the SQL text
+ "SELECT * FROM books WHERE name LIKE '%" + name + "%'"
```

Both lines are valid Python and valid SQL, and both run. The difference is **how the user's input reaches the database:**

- **Glued in:** the database gets one string and can't tell my SQL from the user's text. Typing `'; DROP TABLE books; --` into the search box would run as a command.
- **As a parameter (`%s`, name):** the query and the input travel separately. The database driver handles the input as data only, so `DROP TABLE` is just an odd book name.

The fix in Step 4 restored the parameterized version.

### The three cases from CodeQL's help page

| Code | Safe? | Why |
|------|-------|-----|
| `"... = '%s'" % username` | ❌ | Python formats the string first, so the input is glued in |
| `"... = %s", username` | ✅ | Query parameter. The driver escapes the input. |
| `"... = '%s'", username` | ❌ | Uses a parameter, but the extra quotes around `%s` break the escaping |

**Rule:** always use query parameters (prepared statements). Never build SQL by adding strings together.

## Problems I hit and fixed

- **Committed to `main` by mistake in Step 2.** I put the line back with a second commit, then redid the change on its own branch through a pull request.
- **CodeQL never scanned the pull request.** No check appeared, even after closing and reopening the PR and pushing a new commit. The default-setup API reported an empty language list. Switching CodeQL off and back on brought back `["actions","python"]` and moved the course forward. Step 3 has you merge the PR anyway, so the alert came from the scan of `main`. Lesson: when a scan is silently missing, check the configuration (`GET /repos/{owner}/{repo}/code-scanning/default-setup`) before blaming the code.

## IAM and security takeaways

- **Shift left:** finding a bug at the pull request costs minutes. Finding it in production costs an incident.
- **Triage is the job.** Read the alert, judge the real risk, then fix it or dismiss it with a reason. The audit trail records who did what and why, which auditors check.
- **Never dismiss to clear a dashboard.** A dismissal without a real reason is a false record.
- **AI-written code makes this exact mistake.** Knowing what a CodeQL alert means matters more than writing the SQL yourself.

## References

- [About code scanning with CodeQL](https://docs.github.com/en/code-security/code-scanning/automatically-scanning-your-code-for-vulnerabilities-and-errors/about-code-scanning-with-codeql)
- [Triaging code scanning alerts in pull requests](https://docs.github.com/en/code-security/code-scanning/automatically-scanning-your-code-for-vulnerabilities-and-errors/triaging-code-scanning-alerts-in-pull-requests)
- [CWE-89: SQL Injection](https://cwe.mitre.org/data/definitions/89.html)
- [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)
- [CodeQL query: py/sql-injection](https://codeql.github.com/codeql-query-help/python/py-sql-injection/)
