# The consolidation playbook

The goal is fewer moving parts doing the same work. Every subagent adds two handoffs: the brief going in loses context the orchestrator had, and the summary coming back loses detail the subagent saw. Each handoff is a place where quality quietly leaks. When models were weaker, splitting work was worth that leak. Current models handle longer, more varied tasks in one loop, so the default flips: one agent, with skills carrying the specialized knowledge, and subagents only where they earn their seat.

Anthropic reports that a single agent loading skills on demand frequently beat both the one-giant-prompt design and the subagent design on quality, often at lower cost and latency, with one customer's single loop running about twice as fast as its multi-agent setup (reported by [The Decoder](https://the-decoder.com/anthropic-says-one-ai-agent-beats-many-subagents-now-that-models-can-handle-complexity-alone/)). Treat those as their numbers, not yours. The worksheet in this repo exists so you get your own.

## The rubric: fold or keep

Keep a subagent only if at least one of these holds. Each has a test you can actually run; do not keep an agent on a hunch.

1. **Context bloat measurably hurts the single loop.** Test: run your longest real task in one loop and score the output against the split version. Keep the subagent only if the single loop scores worse, not if it merely feels crowded.
2. **The work is genuinely parallel.** Independent pieces that each need a fresh context window, like scanning fifty repos or reviewing ten documents at once. Test: would the pieces block each other or share state? If they share state, they are not parallel, they are sequential with extra steps.
3. **Tool confusion is real.** The agent picks wrong among a large tool set. Test: count wrong-tool calls in your transcripts. If you cannot find any, this reason does not apply to you.
4. **Permission boundaries.** The subagent holds credentials or destructive tools you do not want present in the main loop, like a deploy key or a delete-capable API. Folding merges permissions, so an agent kept for this reason is a security decision, not a performance one.
5. **Model economics.** A cheap model doing high-volume reads or triage, feeding a stronger model that decides. Test: price the same month of work on the strong model alone. Keep the split only if the difference is real money.

If none of the five holds, fold it.

## What a folded subagent becomes

The subagent's prompt does not disappear, it changes form:

- Its instructions, checklists, and house rules become a **skill**: a short trigger description that always sits in context, and a full body that loads only when the task matches. This is progressive disclosure, and it is why the merged agent does not drown: the main loop carries one line per capability instead of every capability's full text.
- Its scripts stay scripts. A skill can point at them; nothing about consolidation requires rewriting working code.
- Its schedule, if it had one, moves to the single agent's schedule with the skill named in the job. One scheduled runner invoking different skills beats five runners with five prompts to maintain.

Write the trigger description carefully. It is the only part the agent always sees, so it has to say when to load the skill in terms of the task, not in terms of the skill's own vocabulary.

## Migration sequence

1. **Inventory.** One table, every agent: name, what it actually does (read the prompt, do not trust the name), tools and credentials it holds, schedule, last time its output mattered.
2. **Classify each row:** fold, keep (name which rubric reason), or delete. Expect deletes. A fleet that grew over a year carries agents nobody would rebuild today.
3. **Fold one at a time.** Never batch the migration. One subagent becomes one skill, then you measure before touching the next.
4. **Score after each fold.** Pick a handful of representative tasks, run each more than once on both versions, and compare with the worksheet. Single runs lie; agent output varies too much for one sample to settle anything.
5. **Keep rollback cheap.** The old subagent's prompt is already version controlled (if it is not, start there). Reverting a bad fold should be a checkout, not a rebuild.

## Failure modes

- **The generalist stops consulting the specialist.** The most reported failure: after folding, the main agent answers from its own judgment instead of loading the skill that holds the real process. If a skill exists to enforce a process, the trigger description must say the agent may not proceed without it.
- **Trigger too broad or too narrow.** Too broad and the skill loads constantly, recreating the bloat you were escaping. Too narrow and it never loads, which is the failure above with extra steps. Transcripts tell you which; read them.
- **Permission creep.** The merged agent inherits the union of every folded agent's credentials and tools. Nobody notices at fold time because each grant looked reasonable on its original agent. After the last fold, re-run a least-privilege review on the survivor as if it were new.
- **Context creep over months.** Skills accumulate. The one-line descriptions that made consolidation cheap stop being cheap at two hundred skills. Prune on a schedule, same as dependencies.

## The security review that has to happen

Consolidation concentrates access, so do this pass after each fold rather than at the end. By the last fold, one agent holds what the whole fleet used to, and its blast radius is your whole automation.

- List every credential, token, and destructive tool the merged agent can now reach. Compare against what each task actually needs, and cut the rest.
- Skills load into shared context. A secret pasted into a skill body is now present in every task that triggers the skill, including tasks that log or publish. Secrets stay in the environment or a secret store; skill files hold names of things, never values.
- If any skills will be published or shared, sanitize them first: no real hostnames, no queue names, no topic names, no internal URLs, no personal names, and nothing that maps your infrastructure for a stranger. Write the public version from scratch rather than redacting the private one; redaction misses things, a rewrite cannot leak what it never contained.

Consolidation is a good forcing function for this review. You were probably overdue anyway.
