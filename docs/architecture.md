# Architecture (Baseline)

## Components
- Prompt file in prompts/support-agent-prompt.md
- Runtime logic in src/chatbot.ts
- Placeholder config in config/demo-config.example

## Flow
1. User message is appended to a system prompt string.
2. Prompt is sent to a model endpoint.
3. Model response is returned to the user.

## Current Gaps
- No formal governance process documented.
- No explicit moderation path documented.
- No evaluation framework documented.
