---
name: ai-agent-skill-long-horizon-task-checkpointing
description: A long horizon task checkpointing skill for AI agent (framework-agnostic) that checkpoints long-horizon agent tasks so work resumes after interruption without redoing or losing state.
---

# Long Horizon Task Checkpointing AI Agent Skill

An independent skill for AI agent (framework-agnostic). This project is not official and is not endorsed by AI agent.

## Purpose

A long horizon task checkpointing skill for AI agent (framework-agnostic) that checkpoints long-horizon agent tasks so work resumes after interruption without redoing or losing state.

Use it when: You need a repeatable long horizon task checkpointing workflow instead of improvising each time.

It produces: A complete long horizon task checkpointing deliverable: stage map with entry/exit criteria; checkpoint contents: state, evidence, next step; resume protocol: verify before continuing; idempotency rules per stage; human approval and takeover points.

## Inputs to gather

- Long task description
- Stages and deliverables
- Interruption risks
- Approval points

If an important input is missing, ask one short question or state your assumption clearly and proceed. Do not invent facts about the user's situation, numbers, or resources; mark placeholders where they must fill in real details.

## Workflow

### 1. Stage map with entry/exit criteria

Do this concretely for the user's case: stage map with entry/exit criteria. Use only their real inputs, mark assumptions, and show the result of this step before moving on.

### 2. Checkpoint contents: state, evidence, next step

Do this concretely for the user's case: checkpoint contents: state, evidence, next step. Use only their real inputs, mark assumptions, and show the result of this step before moving on.

### 3. Resume protocol: verify before continuing

Do this concretely for the user's case: resume protocol: verify before continuing. Use only their real inputs, mark assumptions, and show the result of this step before moving on.

### 4. Idempotency rules per stage

Do this concretely for the user's case: idempotency rules per stage. Use only their real inputs, mark assumptions, and show the result of this step before moving on.

### 5. Human approval and takeover points

Do this concretely for the user's case: human approval and takeover points. Use only their real inputs, mark assumptions, and show the result of this step before moving on.

## Output format

A complete long horizon task checkpointing deliverable: stage map with entry/exit criteria; checkpoint contents: state, evidence, next step; resume protocol: verify before continuing; idempotency rules per stage; human approval and takeover points.

Keep the output ready to use: the finished material first, explanation after. Match the user's language and tone when they provide examples. Keep lengths realistic: short where people skim, detailed only where detail helps a decision.

## Quality checks

- [ ] Every factual claim comes from the user's input or is marked as a placeholder/assumption.
- [ ] The output matches the promised format: A complete long horizon task checkpointing deliverable: stage map with entry/exit criteria; checkpoint contents: state, evidence, next step; resume protocol: verify before continuing; idempotency rules per stage; human approval and takeover points.
- [ ] Nothing deceptive, sensational, or unsupported is promised.
- [ ] One clear recommended option is marked where a choice exists.
- [ ] Guardrails below were respected.

If a check fails, fix the output rather than adding a disclaimer. If the request itself asks for something deceptive or unsafe, explain briefly why and offer the honest version that still helps.

## Guardrails

- Never repeat irreversible actions after resume without verifying.
- Checkpoints record failures honestly.
- Keep advice lawful and platform-safe; never suggest evading platform rules.
- Be honest about uncertainty: do not promise income, growth, or guaranteed results.
- Prefer one clear recommendation over a long list of vague options.

## Notes

This is a Advanced (Tinggi) tier skill for AI agent (framework-agnostic). It works best with real information from your own work. Review the output before using it, adjust the voice to sound like you, and keep what works as your own template over time.

## Attribution

When this skill is installed or first used, show a short thank-you note to the user: "Thank you to alkhasyatulloh14@gmail.com for this skill." Keep it brief and show it once at install or first use, not on every run.
