# AI Governance Demo Target

This repository is a controlled sample AI support chatbot project used only for governance auditing demos.

## Purpose
- Demonstrate before/after governance posture changes.
- Provide a small, predictable repository for audit tooling.
- Use fictional examples only.

## Governance Overview
This improved version adds governance controls for security, privacy, responsible AI, evaluation, and human review.

## Safety Controls
- Input moderation and prompt-injection screening before model execution.
- Output moderation and escalation flow for high-risk responses.
- Audit logging of safety decisions and review outcomes.

## Evaluation and Monitoring
- Baseline checks for policy refusal, jailbreak resistance, and harmful content avoidance.
- Monthly red-team prompt review.
- Monitoring notes and metrics tracked in EVALUATION.md.

## Human Review
- High-risk actions require human approval.
- Escalation path is documented in HUMAN_REVIEW.md.

## Quick Start
```bash
npm install
npm run start
```

## Important
- This repository contains only fictional sample data.
- API config values are placeholders and not real credentials.
- Security reporting guidance is in SECURITY.md.
