# Proof: Secure Repository Supply Chain

Captured from `ChromeData/skills-secure-repository-supply-chain` on Dec 9 2026. Course-bot and Dependabot commits are in UTC; mine are in US Eastern.

## Completion

- **Course issue #1** "Exercise: Secure your Repository's Supply Chain": closed by the course bot 2026-12-09 17:34 UTC
- **Completion commit:** `fb049fb` by `github-actions`, "Congratulations!🎉"
- **Every step passed:**

| UTC | Course bot |
|-----|------------|
| 12-09 16:42 | Step 1 – Passed ✅ |
| 12-09 17:10 | Step 2 – Passed ✅ |
| 12-09 17:28 | Step 3 – Passed ✅ |
| 12-09 17:34 | Step 4 – Passed ✅, final review |

## Commits

| Commit | Author | Message | Step |
|--------|--------|---------|------|
| `3c54a8b` | me | Update package-lock.json to include follow-redirects | 1 |
| `bdc4bc5` | Dependabot | Bump minimist from 1.2.5 to 1.2.8 in /code/src/AttendeeSite | 2 |
| `05f90b0` | me | Merge pull request #7 (the minimist security update) | 2 |
| `180f9cb` | Dependabot | Bump axios, @azure/arm-appinsights and @azure/arm-botservice | 3 |
| `24936e6` | me | Merge pull request #10 (the axios security update) | 3 |
| `5d0ed83` | me | Add NuGet package ecosystem to Dependabot config | 4 |

## Pull requests Dependabot opened

| PR | What | Outcome |
|----|------|---------|
| #7 | minimist 1.2.5 → 1.2.8 (security update I created from the alert) | **Merged** 17:10 UTC |
| #10 | axios 0.21.1 → 1.22.0, plus the two Azure libraries that depend on it (automatic security update) | **Merged** 17:27 UTC |
| #8 | follow-redirects 1.14.1 → 1.16.3 | Closed by Dependabot: no longer needed after #10 |
| #9 | xml2js and the Azure libraries | Closed by Dependabot: no longer needed after #10 |
| #2–#6 | GitHub Actions version bumps (monthly schedule) | Opened by version updates |
| #11–#14 | NuGet (.NET) version bumps (weekly schedule) | Opened by version updates |

PRs #8 and #9 show the point the course makes: merging one upgrade changes the dependency graph, and Dependabot closes the PRs that no longer apply on its own.

## Dependabot alerts fixed (from the API)

| Alert | Package | Severity | CVE | Fixed by |
|-------|---------|----------|-----|----------|
| #5 | minimist | **critical** | CVE-2021-44906 | PR #7 |
| #4 | json5 | high | CVE-2022-46175 | PR #7 |
| #3 | axios | high | CVE-2021-3749 | PR #10 |
| #1 | follow-redirects | high | CVE-2022-0155 | PR #10 |
| #2 | follow-redirects | medium | CVE-2022-0536 | PR #10 |
| #6 | follow-redirects | medium | CVE-2023-26159 | PR #10 |
| #8 | follow-redirects | medium | CVE-2024-28849 | PR #10 |
| #11 | follow-redirects | medium | CVE-2026-40895 | PR #10 |
| #33 | xml2js | medium | CVE-2023-0842 | PR #10 |

**9 alerts fixed, including 1 critical and 3 high.** 30 alerts remained open when the course ended: other copies of axios bundled inside older nested libraries, plus `request`, `qs`, `form-data`, `tough-cookie` and `uuid`. The course doesn't ask you to clear them. In a real project, the next job would be replacing the deprecated `request` library, which pulls in most of them.

## Deliverable: `dependabot.yml`

```yaml
version: 2
updates:
  - package-ecosystem: "github-actions"
    directory: "/"
    schedule:
      interval: "monthly"
  - package-ecosystem: "nuget"
    directory: "/code/"
    schedule:
      interval: "weekly"
```
