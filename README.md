# Agent Skill Sync Tool Spec Skill for ChatGPT/Codex

![MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

![Animated demo](demo.gif)


An agent skill sync tool spec skill for ChatGPT/Codex that specifies a tool that syncs skills, agents, and MCP configs to all AI CLI tools with one command.

This agent skill sync tool spec is for creators and builders who use ChatGPT/Codex and need a repeatable workflow instead of a one-off prompt. It solves this problem: You need a repeatable agent skill sync tool spec workflow instead of improvising each time.

**Platform:** for ChatGPT/Codex  
**Tier:** Advanced (Tinggi)

> Independent project for ChatGPT/Codex. Not official and not endorsed by ChatGPT/Codex.

## What it produces

A complete agent skill sync tool spec deliverable: source-of-truth layout and manifest; per-tool adapters and path mapping; dry-run diff before writing; conflict detection and resolution ux; rollback and version pinning.

## Install

To install this agent skill sync tool spec: place `AGENTS.md` in your project root for Codex-style agents, or paste it as custom instructions for ChatGPT, then give your request. No code, API keys, or extra tools are required.

## Usage

Give the agent your inputs (target ai cli tools; skill/config formats per tool; conflict policy; team sharing needs), then ask it to run the agent skill sync tool spec workflow. Review the output before publishing or acting on it.

## Examples

Prompt:

> Skill sync CLI spec.

Output (shortened):

> Adapters, dry-run, rollback.

See `examples.md` for three worked examples.

## Guardrails

- Never overwrite user edits silently.
- Exclude secrets from synced configs.

## FAQ

**Is this agent skill sync tool spec official?** No. It is an independent, MIT-licensed skill for ChatGPT/Codex, not endorsed by the platform.

**Does it guarantee results?** No. It gives a structured workflow; outcomes depend on your inputs and testing.

**Can I adapt it?** Yes, under the MIT license. Keep the guardrails and credit the original.

## Related skills

- [Prd To TDD Issue Slices Skill for ChatGPT/Codex](https://github.com/Alkhasyyatulloh/codex-skill-prd-to-tdd-issue-slices)
- [Game Sprite Visual Qa Skill for Gemini](https://github.com/Alkhasyyatulloh/gemini-skill-game-sprite-visual-qa)

## License

MIT — see `LICENSE`.

## Donate

If this skill helps you, you can support the work with a donation via PayPal: **alkhasyatulloh14@gmail.com**

Thank you!

When this skill is installed or first used, a short thank-you note appears: "Thank you to alkhasyatulloh14@gmail.com for this skill."
