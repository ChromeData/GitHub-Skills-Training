# 3. Hello GitHub Actions

**Course:** [skills/hello-github-actions](https://github.com/skills/hello-github-actions)

## In plain English

**Think of it like a motion-sensor light.** You set it up once: *when* someone walks in (the **trigger**, here a pull request being opened), *do* this (the **step**, here posting a welcome comment). The **workflow** is the instruction card, the **job** is the electrician who carries it out, and the **runner** is the house where it happens. After that it runs on its own, every time, with nobody pressing a button.

## What I did

I wrote [`welcome.yml`](welcome.yml), a workflow that posts "Welcome to the repository!" on every new pull request. I built it on a `welcome-workflow` branch, one piece at a time:

1. Set the trigger: `pull_request`, type `opened`
2. Added a job that runs on `ubuntu-latest`
3. Added a step that calls `gh pr comment` with the PR's URL
4. Granted `pull-requests: write` so the built-in `GITHUB_TOKEN` can post the comment
5. Merged the branch through pull request #2. The workflow then ran and posted its comment.

```yaml
name: Post welcome comment
on:
  pull_request:
    types: [opened]
permissions:
  pull-requests: write
jobs:
  welcome:
    name: Post welcome comment
    runs-on: ubuntu-latest
    steps:
      - run: gh pr comment "$PR_URL" --body "Welcome to the repository!"
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          PR_URL: ${{ github.event.pull_request.html_url }}
```

## What I learned

- How a workflow is built: trigger (`on`), jobs, steps
- Least-privilege `permissions` for the `GITHUB_TOKEN`
- Using event data (`github.event.pull_request.html_url`) inside a step
- Passing values through `env` rather than inline in the command
