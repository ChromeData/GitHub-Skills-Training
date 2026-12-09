# 8. Create and Use Reusable Workflows

**Course:** [skills/reusable-workflows](https://github.com/skills/reusable-workflows)
**Completed:** December 9, 2026 · **Proof:** [PROOF.md](PROOF.md)

The lab repo held a small memory-matching game (Octomatch). I built one reusable "quality check" workflow, called it from a CI workflow on every pull request, then added a deploy job that publishes the game to GitHub Pages and a comment job that posts the live link on the PR.

## In plain English

**A reusable workflow is a recipe card.** You write "check the code three ways" once. On its own, the card does nothing. Any workflow that wants those checks just says "use that card" in one line, instead of copying 50 lines into every project. Fix the card once and every project that uses it gets the fix.

**`jobs:` is the title of the book, and each job is a chapter.** Here the chapters are `lint`, `tests` and `e2e`. Each one gets **its own fresh virtual machine**, and they all run **at the same time**. That's why every job repeats checkout, Node setup and `npm ci`: each machine starts empty.

**The three checks, using a car:**

| Check | What it does | Car version |
|---|---|---|
| **Lint** | Reads the code *without running it* and flags mistakes (typos, unused variables, sloppy formatting) | The car looks right |
| **Unit tests + coverage** | Tests one small piece at a time, e.g. "the deck has 8 cards" or "shuffle keeps the same cards". Coverage = the % of code the tests touched. | Each part works on the bench |
| **End-to-end (Playwright)** | A robot opens a real browser and plays the game: page loads with 16 face-down cards, clicking flips a card, a full game matches every pair | An actual test drive |

One bug can fail more than one check. That's fine, because each one tells you something different.

**Order only when you say so.** Jobs run side by side by default. `needs:` makes a job wait: "don't deploy until the quality checks pass." Jobs on different machines pass data through **outputs**: the deploy job outputs the website's URL, and the comment job reads it and posts it on the PR.

## CI/CD in one picture

- **CI (continuous integration)** = check every change: lint, test, build, scan. It's the bulk of the pipeline.
- **CD (continuous delivery/deployment)** = ship the checked change: deploy to staging, approve, deploy to production.
- **GitHub Actions** is one tool for running CI/CD, the way Christianity is one religion. Others: Azure DevOps Pipelines, GitLab CI, Jenkins.

This course covered both: the `quality` job is CI, and `github-pages` is CD.

## What I built

```text
Pull request to main
        │
        ▼
ci.yml ──► quality  (calls reusable-node-quality.yml)
               ├─ Lint                 ┐
               ├─ Tests with Coverage  ├─ three machines, in parallel
               └─ E2E with Playwright  ┘
        │ needs: quality
        ▼
       github-pages  (calls deploy-pages.yml: build → deploy) ── outputs page_url
        │ needs: github-pages, if: always()
        ▼
       comment  ── posts the Pages URL + run log link on the PR
```

| File | Role |
|---|---|
| [`reusable-node-quality.yml`](reusable-node-quality.yml) | The recipe card. `on: workflow_call` with a `node-version` input (default 20). Runs lint, tests and e2e. |
| [`ci.yml`](ci.yml) | The caller. Runs on PRs to `main`, calls the recipe with Node 24, then deploys and comments. |
| [`deploy-pages.yml`](deploy-pages.yml) | A second reusable workflow, provided by the course. Builds the game and deploys it to GitHub Pages; outputs `page_url`. |

### The key lines

```yaml
on:
  workflow_call:          # "other workflows can call me": this is what makes it reusable
    inputs:
      node-version:       # a blank the caller can fill in
        default: "20"
```

```yaml
jobs:
  quality:
    uses: ./.github/workflows/reusable-node-quality.yml   # same repo: ./path
    with:
      node-version: 24
```

From another repo it would be `owner/repo/.github/workflows/file.yml@v1`. **Pin to a tag or commit SHA** so the shared workflow can't change under you.

### Permissions: least privilege per job

The workflow defaults to `contents: read`. Only the jobs that need more get more:

| Job | Extra permissions | Why |
|---|---|---|
| `github-pages` | `pages: write`, `id-token: write` | Publish the site; `id-token` lets the deploy log in with a short-lived OIDC token instead of a stored secret |
| `comment` | `pull-requests: write` | Post the link on the PR |

## What I did

1. **Step 1:** created branch `reusable-workflows` in a codespace, wrote `reusable-node-quality.yml`, then add → commit → push.
2. **Step 2:** wrote `ci.yml` to call it and opened PR #2. Lint and tests passed; e2e failed (see troubleshooting).
3. **Step 3:** made the repo public (free accounts can only use Pages on public repos), added the `github-pages` and `comment` jobs, fixed both problems, and got an all-green run: 6 of 6 jobs passed, the game went live, and the PR got its comment.

## Troubleshooting

**1. E2E failed: `Playwright does not support chromium on ubuntu26.04-x64`.**
`ubuntu-latest` had just moved to Ubuntu 26.04, which this Playwright version doesn't support yet. Fix: pin the e2e job to `runs-on: ubuntu-24.04`. Lesson: `latest` can move under you, so pin versions for predictable builds.

**2. "Invalid workflow file … Unexpected value 'github-pages'".**
I pasted the new job into `deploy-pages.yml` on `main` (through the website) instead of `ci.yml`. A PR runs against the merged result, so the stray lines broke the whole run. Fix: delete the 10 stray lines from `deploy-pages.yml`.

Because `github-pages` `needs: quality`, the deploy couldn't run until e2e was fixed too. Both had to be fixed before the run went green.

## Git basics I nailed down

**Git vs GitHub.** Git is the version-history tool on the machine you work on. GitHub is the website where the repo is stored and shared.

| Command | Plain English | Where |
|---|---|---|
| `git checkout -b <branch>` | Make a new branch and switch to it | local |
| `git add <file>` | Put this file in the box | local |
| `git commit -m "message"` | Seal the box and label it | local |
| `git push origin <branch>` | Ship the box to GitHub, onto that branch | **GitHub** |
| `git status` | What's changed? | local |
| `git pull` | Bring down changes made on GitHub | local |

- The template is always **add → commit → push**. Only the file name and message change.
- In the terminal you pick the branch **first**. On the website you pick it **at commit time**.
- Pushing a branch does not touch `main`. Only merging a PR does.
- A **branch is not a file**. It shows in the bottom-left corner of VS Code and in the terminal prompt, not in the Explorer.

**Codespace** = a VS Code computer in GitHub's cloud, running in a browser tab. The commands are identical on a local PC; locally you `git clone` once and install Git/Node yourself.

**Codespace gotchas:**
- A terminal running `npm run dev` is busy. Open a second terminal (**+**) for commands.
- A new codespace doesn't have unpushed work from the old one. Push early.
- If the Explorer's **New File** stops responding, `touch path/file && code path/file` makes and opens it from the terminal.

## References

- [Reusing workflows](https://docs.github.com/en/actions/sharing-automations/reusing-workflows)
- [Workflow syntax: `jobs.<job_id>.needs`](https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions#jobsjob_idneeds)
- [Defining outputs for jobs](https://docs.github.com/en/actions/writing-workflows/choosing-what-your-workflow-does/passing-information-between-jobs)
- [Using custom workflows with GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages)
- [actionlint](https://github.com/rhysd/actionlint)
