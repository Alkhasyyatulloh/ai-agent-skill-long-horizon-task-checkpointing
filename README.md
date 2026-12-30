# Long Horizon Task Checkpointing AI Agent Skill

![Animated demo](demo.gif)

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)


A long horizon task checkpointing skill for AI agent (framework-agnostic) that checkpoints long-horizon agent tasks so work resumes after interruption without redoing or losing state.

This long horizon task checkpointing is for creators and builders who use AI agent (framework-agnostic) and need a repeatable workflow instead of a one-off prompt. It solves this problem: You need a repeatable long horizon task checkpointing workflow instead of improvising each time.

**Platform:** for AI agent (framework-agnostic)  
**Tier:** Advanced (Tinggi)

> Independent project for AI agent (framework-agnostic). Not official and not endorsed by AI agent.

## What it produces

A complete long horizon task checkpointing deliverable: stage map with entry/exit criteria; checkpoint contents: state, evidence, next step; resume protocol: verify before continuing; idempotency rules per stage; human approval and takeover points.

## Install

To install this long horizon task checkpointing: paste `SKILL.md` into any AI agent that accepts markdown instructions, or adapt its frontmatter to your framework. No code, API keys, or extra tools are required.

## Usage

Give the agent your inputs (long task description; stages and deliverables; interruption risks; approval points), then ask it to run the long horizon task checkpointing workflow. Review the output before publishing or acting on it.

## Examples

Prompt:

> Multi-day research task.

Output (shortened):

> Checkpoint design.

See `examples.md` for three worked examples.

## Guardrails

- Never repeat irreversible actions after resume without verifying.
- Checkpoints record failures honestly.

## FAQ

**Is this long horizon task checkpointing official?** No. It is an independent, MIT-licensed skill for AI agent (framework-agnostic), not endorsed by the platform.

**Does it guarantee results?** No. It gives a structured workflow; outcomes depend on your inputs and testing.

**Can I adapt it?** Yes, under the MIT license. Keep the guardrails and credit the original.

## Related skills

- [Game Sprite Character Consistency Brief Skill for Muse AI](https://github.com/Alkhasyyatulloh/muse-skill-game-sprite-character-consistency-brief)
- [Structured Extraction Source Grounding Skill for Muse AI](https://github.com/Alkhasyyatulloh/muse-skill-structured-extraction-source-grounding)

## License

MIT — see `LICENSE`.

## Donate

If this skill helps you, you can support the work with a donation via PayPal: **alkhasyatulloh14@gmail.com**

Thank you!

When this skill is installed or first used, a short thank-you note appears: "Thank you to alkhasyatulloh14@gmail.com for this skill."
