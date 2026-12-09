# Proof: AI in Actions

Captured from `ChromeData/skills-ai-in-actions` before the lab repository was deleted to keep the account tidy. Times are UTC unless marked otherwise.

## Completion

- **Course issue #1** "Exercise: AI in Actions": closed by the course bot 2026-12-09 03:08 UTC, with the final "Congratulations @ChromeData! You finished the exercise! 🎉" comment

## Workflow runs

| Run ID | Workflow | Result | Note |
|--------|----------|--------|------|
| 48211030854 | Ask AI | ❌ | Course's v2 code: `"OK" is not valid JSON` (retired GitHub Models endpoint) |
| 48211899972 | Ask AI | ❌ | Same error on rerun |
| 48215030870 | Ask AI | ❌ | v3: `Model "claude-sonnet-4.5" is not available` (found with debug logging) |
| 48215443091 | Ask AI | ✅ | v3 with Copilot's default model |
| 48215503509 | Step 1 (course check) | ✅ | Step 1 passed |
| 48217013542 | Issue Completeness | ❌ | Old and new YAML pasted into one file, so it couldn't be parsed |
| 48218437226 | Issue Completeness | ✅ | Triggered by test issue #3 |
| 48218494739 | Step 2 (course check) | ✅ | Step 2 passed |

## My commits

| Commit | Date (US Eastern) | Message |
|--------|-------------------|---------|
| `c46eb2f` | 2026-12-08 21:10 | Add GitHub Actions workflow for AI inference |
| `6ed4c2a` | 2026-12-08 21:28 | Switch Ask AI to ai-inference v3 (GitHub Models endpoint retired) |
| `1c0fb60` | 2026-12-08 | Let Copilot CLI pick its default model |

The Issue Completeness commits came after these. Their result is in the runs table above.

## Deliverable: the AI's comment on test issue #3

Issue: "Login form throwing 500 errors on mobile". The workflow replied:

> Hi @ChromeData, thanks for reporting this.
>
> Could you share the following details to help us narrow down the intermittent 500 responses?
>
> - Device manufacturer/model and operating system version
> - Mobile browser and browser version
> - The full URL or page where the error occurs
> - Steps to reproduce, including whether it happens on Wi-Fi, mobile data, or both
> - Approximate time and timezone when it last occurred
> - Whether you are using password login, social login, or another method
> - Browser console/network response details or screenshots, if available
> - Whether clearing cookies/cache or retrying from desktop has an effect
> - Server/application logs around the failing request, including the request ID or timestamp
>
> If possible, please test once in private/incognito mode and note whether the result changes.
>
> AI assistant

## Workflow files

- [`ask-ai.yml`](ask-ai.yml): Step 1, final v3 version
- [`ask-ai.v2-original.yml`](ask-ai.v2-original.yml): the course's original, which can no longer work
- [`issue-completeness.yml`](issue-completeness.yml): Step 2, final version
