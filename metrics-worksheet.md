# Fold metrics worksheet

One worksheet per fold. Fill the before column, fold the subagent into a skill, fill the after column, then apply the decision rule. Copy this file per fold and keep them in the repo; six months later the stack of worksheets is the case study.

## Setup

- **Subagent being folded:**
- **Skill it became:**
- **Date:**
- **Representative tasks:** pick 3 to 5 real tasks this agent handled, with the inputs they ran with. Same inputs on both sides, no fresh examples invented for the after run.
- **Runs per task:** 3 minimum. Agent output varies; one run proves nothing.

## Numbers

Score each task, then record the median across runs.

| Metric | Before (subagent) | After (skill in main loop) | Delta |
|---|---|---|---|
| Quality score, 1 to 5 |  |  |  |
| Latency per task, p50 |  |  |  |
| Cost per task |  |  |  |
| Tokens per task |  |  |  |
| Failures or retries, count |  |  |  |

Quality rubric, so the 1-to-5 means the same thing on both sides:

- 5: correct, complete, usable without edits
- 4: correct, needed minor edits
- 3: right direction, needed real rework
- 2: wrong in parts a reader might trust
- 1: unusable or a process violation (skipped a required step, touched something it should not have)

Any run that violates process scores 1 regardless of how good the text looks. The known failure mode after folding is the agent answering on its own instead of loading the skill, and this rubric line is how you catch it.

## Decision rule

- Quality holds or improves while cost or latency improves: **keep the fold.**
- Quality holds with cost and latency flat: keep the fold anyway; you removed a moving part for free.
- Quality drops at all: **revert**, then look at whether the skill trigger was too narrow or the brief lost something the subagent prompt carried. Fix and retry once. A second failure means this agent earned its seat; record which rubric reason it satisfies and move on.

## After the fold

- [ ] Least-privilege pass on the merged agent: list every credential and tool it now reaches, cut what the folded work does not need
- [ ] Old subagent prompt tagged in version control for rollback
- [ ] Schedule updated, old runner disabled
- [ ] Worksheet committed
