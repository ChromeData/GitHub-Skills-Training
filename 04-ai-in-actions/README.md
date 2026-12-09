# 4. AI in Actions

**Course:** [skills/ai-in-actions](https://github.com/skills/ai-in-actions)
**Status:** In progress. Step 1 is waiting on a Copilot token.

## Step 1 as written

The course asks for an `Ask AI` workflow that sends a prompt to an AI model with `actions/ai-inference@v2` and writes the reply to the run summary. My version is [`ask-ai.v2-original.yml`](ask-ai.v2-original.yml).

## The problem

Every run failed in the AI Inference step:

```
Error: simpleInference: Chat completion response was a string and not valid JSON (Unexpected token 'O', "OK" is not valid JSON)
```

## How I tracked it down

1. **Checked my workflow.** The YAML and the `models: read` permission matched the course instructions.
2. **Checked the action's defaults.** v2 sends requests to `https://models.github.ai/inference` with the model `openai/gpt-4o`.
3. **Called that endpoint directly** with a valid token. It returned `HTTP 200`, `Content-Type: text/plain`, and the body `OK`. The service no longer answers chat requests. The action expects JSON, gets `OK`, and fails.
4. **Read the action's releases.** [v3](https://github.com/actions/ai-inference/releases/tag/v3) (July 2026) says it will "remove github-models support and make copilot the only provider."

The cause is upstream: the course still points at a retired service.

## The fix

I moved the workflow to v3. The updated file is [`ask-ai.yml`](ask-ai.yml).

- Install the Copilot CLI on the runner (`npm install -g @github/copilot`), which v3 requires
- Change `actions/ai-inference@v2` to `@v3`
- Pass a Copilot token as `COPILOT_GITHUB_TOKEN`, stored in a repository secret. The built-in `GITHUB_TOKEN` can't call Copilot.
- Set `model: ''` so the Copilot CLI picks its default. The v3 default (`gpt-4.1`) is [no longer offered](https://github.com/actions/ai-inference/issues/271), and `claude-sonnet-4.5` failed with "Model is not available" on my plan
- Swap `models: read` for `contents: read`, since GitHub Models is no longer used

## What I learned

- When a workflow matches the docs and still fails, test the dependency on its own before changing your code
- How to read a major-version release note and plan the migration
- Why some actions need a personal access token stored as a secret instead of `GITHUB_TOKEN`
