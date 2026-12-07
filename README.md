# Agent Consolidation Playbook

A working playbook for collapsing a fleet of subagents into one main agent that loads skills on demand. It covers when to fold a subagent, when to keep one, how to migrate without breaking what already works, and how to prove the change helped with numbers instead of vibes.

Anthropic's recent guidance points this direction: fold most subagents into a single agent loop that loads skills and tools only when it needs them, and keep subagents for a few specific jobs (reported by [The Decoder](https://the-decoder.com/anthropic-says-one-ai-agent-beats-many-subagents-now-that-models-can-handle-complexity-alone/)). Their [Claude Code best practices](https://www.anthropic.com/engineering/claude-code-best-practices) make the cost point plainly: subagents are still useful for parallel work and independent review, but they cost extra tokens, and handing the same task to a subagent does not make the answer better. The [Agent Skills post](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills) explains the mechanism that makes consolidation workable: skills keep a one-line description in context and load their full instructions only when the task triggers them.

I am consolidating my own scheduled agents the same way, and this playbook is the rubric I use while doing it. It is written for anyone running more than a handful of agents who suspects the orchestration is now costing more than it returns.

## What is in here

- [playbook.md](playbook.md): the fold-or-keep rubric, what a subagent becomes after folding, the migration sequence, and the failure modes to watch for
- [metrics-worksheet.md](metrics-worksheet.md): a before-and-after worksheet so each fold is a measured change, not a leap of faith

## Related repos

- [agent-state-handoff](https://github.com/avilaricardoe/agent-state-handoff): the state protocol that lets one agent pick up where another stopped, which matters even more once one agent owns several jobs
- [agent-guardrails-example](https://github.com/avilaricardoe/agent-guardrails-example): allowlist and checker patterns; consolidation widens an agent's reach, so the guardrails have to move with it

## License

MIT.

Maintained by Ricardo Avila. I work as an AI delivery lead and senior TPM in Austin, TX; more at [512ai.co](https://512ai.co).
