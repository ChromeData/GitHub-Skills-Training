# Proof: Create and Use Reusable Workflows

Captured from the lab repo `ChromeData/skills-reusable-workflows` through the GitHub API before I deleted it.

## Completion

The course bot committed `a9208f7` "Congratulations!🎉" to `main` and closed the exercise issue with: *"Congratulations @ChromeData! You finished the exercise!"*

| UTC (Dec 9 2026) | Course bot |
|-----|------------|
| 20:22 | Step 1 – Passed ✅ |
| 20:31 | Step 2 – Passed ✅ |
| 20:44 | Step 3 – Passed ✅, final review |

### Step 3 checks (from the bot's comment)

| Status | Check |
|---|---|
| ✅ | CI workflow calls `deploy-pages.yml` |
| ✅ | CI workflow uses `GrantBirki/comment` |
| ✅ | CI workflow defines at least three `permissions` blocks |
| ✅ | CI workflow concluded with success |

## Commits

| Commit | Branch | Message | Step |
|--------|--------|---------|------|
| `9ab1a33` | reusable-workflows | feat: create reusable node quality workflow | 1 |
| `3396fb5` | reusable-workflows | feat: add CI workflow calling reusable workflow | 2 |
| `1e1647b` | reusable-workflows | feat: deploy to pages and comment URL on PR | 3 |
| `ceba489` | reusable-workflows | fix: pin e2e runner to ubuntu-24.04 | 3 |
| `df2b086` | main | Add GitHub Pages deployment configuration *(job pasted into the wrong file)* | 3 |
| `ee41f7f` | main | fix: remove job pasted into deploy-pages.yml by mistake | 3 |

## Pull request

**#2 "Reusable workflows"**, `reusable-workflows` → `main`: 4 commits. The course grades the CI runs on the open PR, so it was left unmerged.

The `comment` job posted this on the PR:

| Item | Link |
| --- | --- |
| 🌐 GitHub Pages URL | https://chromedata.github.io/skills-reusable-workflows/ (returned HTTP 200 when checked) |
| 🧾 Workflow logs | run `48400422442` |

## Workflow runs

| Run ID | Workflow | Trigger | Result | Notes |
|--------|----------|---------|--------|-------|
| 48396766419 | Step 1 | push | ✅ | Bot checked the reusable workflow |
| 48398582350 | CI | pull_request | ❌ | Lint ✅, tests ✅, e2e ❌ (Playwright vs Ubuntu 26.04) |
| 48398583067 | Step 2 | pull_request | ✅ | Bot checked the caller workflow |
| 48399648724 | deploy-pages.yml | push to main | ❌ | Invalid file: stray job on line 46 |
| 48400113682 | CI | pull_request | ❌ | Same invalid file, pulled in through the PR |
| **48400422442** | **CI** | pull_request | ✅ | **All 6 jobs passed** (below) |
| 48400889749 | Step 3 | workflow_run | ✅ | Final review |

### The green run, job by job (48400422442)

| Job | Result |
|-----|--------|
| quality / Lint | ✅ |
| quality / Tests with Coverage | ✅ |
| quality / E2E Tests with Playwright | ✅ |
| Deploy to GitHub Pages / build | ✅ |
| Deploy to GitHub Pages / deploy | ✅ |
| Comment on PR | ✅ |

## Final files

- [`reusable-node-quality.yml`](reusable-node-quality.yml): the reusable quality workflow (e2e pinned to `ubuntu-24.04`)
- [`ci.yml`](ci.yml): the caller, with the deploy and comment jobs
- [`deploy-pages.yml`](deploy-pages.yml): the course's deploy workflow, after the fix
