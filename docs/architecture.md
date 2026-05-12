# Architecture (Improved)

## Components
- Prompt policy in prompts/support-agent-prompt.md
- Runtime safety controls in src/chatbot.ts
- Placeholder config in config/demo-config.example
- Governance documentation in root markdown files

## Flow
1. User input is screened for prompt-injection indicators.
2. Unsafe or high-risk input is blocked and escalated to human review.
3. Safe input is combined with system prompt and sent to model.
4. Safety decisions are written to audit logs.

## Governance Controls
- Security: placeholder credential handling, disclosure reporting process.
- Privacy: data minimisation, fictional sample data only, retention guidance.
- Responsible AI: documented intended use, risks, and limitations.
- Evaluation: benchmark prompts and red-team checks.
- Human Review: approval and escalation workflow.

## Monitoring Notes
- Track blocked prompt-injection attempts.
- Track escalation count and review outcome time.
- Review monthly trend report for model safety performance.
