# GitHub Skills Training

My work from four [GitHub Skills](https://skills.github.com/) courses, completed December 2026. Each course runs inside its own repository: a bot opens an issue, gives you a task, and uses GitHub Actions to check your work before moving you to the next step.

| # | Course | What I did | Status |
|---|--------|------------|--------|
| 1 | [Introduction to GitHub](01-introduction-to-github/) | Branch, commit, pull request, merge | Complete |
| 2 | [Review Pull Requests](02-review-pull-requests/) | Reviewed a PR, left a code suggestion, approved and merged | Complete |
| 3 | [Hello GitHub Actions](03-hello-github-actions/) | Wrote a workflow that posts a welcome comment on new PRs | Complete |
| 4 | [AI in Actions](04-ai-in-actions/) | Called an AI model from a workflow; found and fixed a retired API the course still depends on | In progress |

## Skills covered

- Git basics: branches, commits, merges
- Pull requests: opening them, code review, suggested changes, approvals
- GitHub Actions: triggers, jobs, steps, `permissions`, secrets, `GITHUB_TOKEN`, step outputs, job summaries
- Troubleshooting: reading run logs, testing an endpoint directly, checking an action's release notes, migrating to a new major version

## Highlight: debugging course 4

The course's `Ask AI` workflow failed with `Chat completion response was a string and not valid JSON (Unexpected token 'O', "OK")`. The workflow file matched the instructions, so I tested the API it calls on its own. `https://models.github.ai/inference` returned `200` with the plain text body `OK` instead of a model reply. The [v3 release notes](https://github.com/actions/ai-inference/releases/tag/v3) for `actions/ai-inference` confirm that GitHub Models support was removed and Copilot is now the only provider. I moved the workflow to v3. Details are in [04-ai-in-actions](04-ai-in-actions/).
