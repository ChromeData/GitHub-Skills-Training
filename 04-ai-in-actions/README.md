# 4. AI in Actions

**Course:** [skills/ai-in-actions](https://github.com/skills/ai-in-actions)
**Status:** Complete

The course teaches calling an AI model from GitHub Actions with `actions/ai-inference`. It is written for v2 of that action, which no longer works, so I moved both workflows to v3 to finish it.

## In plain English

**Think of it like a front-desk receptionist for your help desk.** Every time a new ticket (issue) comes in, the receptionist reads it and replies to the customer: "To help you faster, can you tell me your device, browser and the steps to reproduce?" The technician then gets a complete ticket instead of chasing details. The workflow **gathers** the ticket, the **AI** reads it, and the **action** posts the reply.

**The broken lab, in the same terms:** the course told the receptionist to call an AI phone number that had been disconnected. Every call got back a dial tone ("OK") instead of an answer. The fix was updating to the new number (Copilot) and giving the receptionist a key to use it (the `COPILOT_PAT` secret).

## Step 1: Ask AI

[`ask-ai.yml`](ask-ai.yml) is a manually triggered workflow. It sends the prompt "Give me a programming joke" to a model and writes the reply to the run summary. The course's original version is [`ask-ai.v2-original.yml`](ask-ai.v2-original.yml).

### The problem

Every run of the course's version failed in the AI Inference step:

```
Error: simpleInference: Chat completion response was a string and not valid JSON (Unexpected token 'O', "OK" is not valid JSON)
```

### How I tracked it down

1. **Checked my workflow.** The YAML and the `models: read` permission matched the course instructions.
2. **Checked the action's defaults.** v2 sends requests to `https://models.github.ai/inference` with the model `openai/gpt-4o`.
3. **Called that endpoint directly** with a valid token. It returned `HTTP 200`, `Content-Type: text/plain`, and the body `OK`. The service no longer answers chat requests. The action expects JSON, gets `OK`, and fails.
4. **Read the action's releases.** [v3](https://github.com/actions/ai-inference/releases/tag/v3) (July 2026) says it will "remove github-models support and make copilot the only provider."

The cause was upstream: the course still points at a retired service.

### The fix

- Install the Copilot CLI on the runner (`npm install -g @github/copilot`), which v3 requires
- Change `actions/ai-inference@v2` to `@v3`
- Pass a Copilot token as `COPILOT_GITHUB_TOKEN`, stored in a repository secret (`COPILOT_PAT`). The built-in `GITHUB_TOKEN` can't call Copilot.
- Set `model: ''` so the Copilot CLI picks its default. The v3 default (`gpt-4.1`) is [no longer offered](https://github.com/actions/ai-inference/issues/271), and `claude-sonnet-4.5` failed with "Model is not available" on my plan. I found that error by rerunning with debug logging (`ACTIONS_STEP_DEBUG`), which shows the CLI's stderr.
- Swap `models: read` for `contents: read`, since GitHub Models is no longer used

## Step 2: Issue Completeness

[`issue-completeness.yml`](issue-completeness.yml) runs whenever an issue is opened. It follows a three-part pattern:

1. **Gather context:** the issue's author, title and body from `github.event.issue`
2. **AI processing:** `ai-inference` with a system prompt that tells the model to act as an issue reviewer and point out missing information
3. **Act on the result:** `peter-evans/create-or-update-comment` posts the model's reply on the issue

I applied the same v3 changes as in Step 1 and dropped the `max-tokens` input, which v3 doesn't take.

### Result

I opened a test issue, "Login form throwing 500 errors on mobile". The workflow commented with a checklist of missing details: device and OS, browser version, the failing URL, steps to reproduce, network type, login method, console and network output, and server logs with a request ID. It signed off as "AI assistant".

### A mistake I fixed along the way

My first commit had the old and new versions of the workflow pasted into one file. GitHub couldn't parse it, so the run failed instantly and the Actions tab showed the file path where the workflow's name should be. I replaced the file with a single clean copy and opened a new issue, since the first issue had already fired its `opened` event.

## What I learned

- When a workflow matches the docs and still fails, test the dependency on its own before changing your code
- How to read a major-version release note and plan the migration
- Why some actions need a personal access token stored as a secret instead of `GITHUB_TOKEN`
- Debug logging (`ACTIONS_STEP_DEBUG`) shows errors a step hides by default
- A workflow listed by its file path in the Actions tab means GitHub couldn't parse the YAML
- The gather → AI → act pattern for putting a model inside an automation
