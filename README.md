# GitHub Skills Training

My work from eight [GitHub Skills](https://skills.github.com/) courses, completed December 2026. Each course runs inside its own repository: a bot opens an issue, gives you a task, and uses GitHub Actions to check your work before moving you to the next step.

Every course has **notes** (what I did and learned) and **proof** (commit hashes, pull requests, workflow run IDs, alert records and the course bot's completion commit). I captured these before deleting each lab repository to keep my account tidy.

| # | Course | What I did | Notes | Proof |
|---|--------|------------|-------|-------|
| 1 | Introduction to GitHub | Branch, commit, pull request, merge | [Notes](01-introduction-to-github/) | [Proof](01-introduction-to-github/PROOF.md) |
| 2 | Review Pull Requests | Reviewed a PR, left a code suggestion, approved and merged | [Notes](02-review-pull-requests/) | [Proof](02-review-pull-requests/PROOF.md) |
| 3 | Hello GitHub Actions | Wrote a workflow that posts a welcome comment on new PRs | [Notes](03-hello-github-actions/) | [Proof](03-hello-github-actions/PROOF.md) |
| 4 | AI in Actions | Built an AI workflow that reviews new issues and comments with what is missing; migrated the course off a retired API | [Notes](04-ai-in-actions/) | [Proof](04-ai-in-actions/PROOF.md) |
| 5 | Introduction to Secret Scanning | Turned on secret scanning and push protection, triaged leaked-credential alerts, closed one as revoked | [Notes](05-introduction-to-secret-scanning/) | [Proof](05-introduction-to-secret-scanning/PROOF.md) |
| 6 | Introduction to CodeQL | Turned on CodeQL, planted a SQL injection bug, triaged the High alert (CWE-89), and fixed it | [Notes](06-introduction-to-codeql/) | [Proof](06-introduction-to-codeql/PROOF.md) |
| 7 | Secure Repository Supply Chain | Used the dependency graph and Dependabot to fix 9 vulnerable-library alerts (1 critical, 3 high) and scheduled automatic version updates | [Notes](07-secure-repository-supply-chain/) | [Proof](07-secure-repository-supply-chain/PROOF.md) |
| 8 | Create and Use Reusable Workflows | Built a reusable lint/test/e2e workflow, called it from CI on every PR, then deployed the game to GitHub Pages and auto-commented the live link; fixed a runner-image break and a misplaced job | [Notes](08-reusable-workflows/) | [Proof](08-reusable-workflows/PROOF.md) |

Each course's notes open with an **In plain English** section: a real-world analogy (a car recall, a home inspector, a metal detector) before the technical details.

## Skills covered

- **Git and pull requests:** branches, commits, merges, code review, suggested changes, approvals
- **GitHub Actions:** triggers, jobs, steps, `permissions`, secrets, `GITHUB_TOKEN`, step outputs, job summaries, debug logging
- **Reusable workflows and CI/CD:** `workflow_call`, inputs and outputs, `needs`, parallel jobs, per-job least-privilege permissions, OIDC `id-token`, GitHub Pages deployment, pinning runner versions
- **AI in automation:** `actions/ai-inference`, system prompts, the gather → AI → act pattern
- **Secrets security:** secret scanning, push protection, alert triage, revoke then close, bypass reasons for audit
- **Supply chain security:** dependency graph, direct vs transitive dependencies, Dependabot alerts, security updates, scheduled version updates (`dependabot.yml`)
- **Code security:** CodeQL static analysis, SQL injection (CWE-89), parameterized queries, alert dismissal and audit trails
- **Troubleshooting:** reading run logs, testing an endpoint directly, checking an action's release notes, migrating to a new major version, checking scanner configuration through the API

> The course exercises use inactive sample credentials, so none are reproduced here.
