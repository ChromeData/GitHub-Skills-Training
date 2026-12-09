# Proof: Introduction to Secret Scanning

Captured from `ChromeData/skills-introduction-to-secret-scanning` before the lab repository was deleted to keep the account tidy. Course-bot commits are in UTC; mine are in US Eastern. The lab's sample credentials are inactive and are not reproduced here.

## Completion

- **Course issue #1** "Exercise: Introduction to Secret Scanning": closed by the course bot 2026-12-09 03:57 UTC
- **Completion commit:** `03e0236` by `github-actions`, "Congratulations!🎉", which adds "Congratulations ChromeData! You've successfully completed the exercise!" to the lab README

## My commits

| Commit | Date | Message |
|--------|------|---------|
| `edaa234` | 2026-12-08 22:45 | Add credentials to credentials.yml (Step 1: AWS key pair and MongoDB URI) |
| `1494d72` | 2026-12-08 22:57 | Add GitHub token to credentials.yml (Step 3: push protection test) |

## Secret scanning alerts (from the API)

| Alert | Secret type | Final state | Resolution |
|-------|-------------|-------------|------------|
| #1 | MongoDB Atlas Database URI with credentials | open | — |
| #2 | Amazon AWS Access Key ID | **resolved** 2026-12-09 03:53 UTC | **revoked** |
| #3 | Amazon AWS Secret Access Key | open | — |

**My resolution note on alert #2:**

> The secret owner was contacted. They provided proof that the exposed secret was replaced.

**My comment to the course bot (issue #1):** "Hello @professortocat, I've resolved the security alert. What's next?"

## Settings changed

- Repository made **public**, since secret protection is free only for public repos on a personal account
- **Settings → Advanced Security:** Secret Protection on, then Push Protection on (Step 3)
