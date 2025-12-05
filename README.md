# GitHub Action Agent Playground

AI-powered support ticket responder using GitHub Actions and GitHub Models.

## How It Works

When a new issue is created, a GitHub Action automatically:
1. Reads the issue title and body
2. Sends it to an AI model (GPT-4o-mini via GitHub Models)
3. Posts a helpful response as a comment

## Setup

### Prerequisites
- GitHub account
- GitHub CLI (`gh`) installed and authenticated

### Steps

```bash
# 1. Create the repo (if not exists)
gh repo create github-action-agent-playground --public --source=. --push

# 2. That's it! The workflow is already configured.
```

### Workflow Permissions

The workflow requires these permissions (already configured in `.github/workflows/issue-responder.yml`):

```yaml
permissions:
  contents: read    # Read repo files
  issues: write     # Post comments
  models: read      # Access GitHub Models API
```

## Usage

1. Create a new issue in this repo
2. Wait ~30 seconds
3. AI responds with a comment

## Customization

Edit `.github/workflows/issue-responder.yml` to:

- **Change the AI model**: Modify `model: openai/gpt-4o-mini` to other available models
- **Customize the prompt**: Edit the `prompt` section to match your support style
- **Add labels filter**: Only respond to issues with specific labels
- **Add human escalation**: Route complex issues to maintainers

### Available Models (GitHub Models Free Tier)

- `openai/gpt-4o-mini` (default, fast)
- `openai/gpt-4o` (more capable)
- `meta/llama-3-70b-instruct`
- [Full list](https://github.com/marketplace/models)

### Example: Only Respond to "support" Label

```yaml
on:
  issues:
    types: [opened, labeled]

jobs:
  respond-to-issue:
    if: contains(github.event.issue.labels.*.name, 'support')
    # ...
```

## Architecture

```
Issue Created → GitHub Action Triggered → AI Inference → Comment Posted
```

## Limitations

- Free tier rate limits apply
- AI responses may need human review for accuracy
- Not suitable for sensitive/private support tickets

## Resources

- [GitHub Models Docs](https://docs.github.com/en/github-models)
- [AI Inference Action](https://github.com/actions/ai-inference)
- [GitHub Actions Docs](https://docs.github.com/en/actions)
