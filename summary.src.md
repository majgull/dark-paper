# Letting an AI write code with nobody watching: a small experiment

*A plain-language summary of the paper [A model alone in a throwaway machine](paper.md). About three minutes to read.*

## The problem

AI models are more and more often allowed to write and run code by themselves. The usual safeguard is to have a rule set, or a person, approve each command the model wants to run. That is hard to get right: too strict, and the work stalls until someone looks; too loose, and the model finds a way around the rules.

This study tries the other approach. Each task gets a fresh, disposable computer. The model may do what it likes inside it, the computer is thrown away afterwards, and the work is judged only by tests the model never sees. Nobody approves anything and nobody watches. The question is what this approach costs, and what makes it work better.

## What was tested

{{num:models-in-the-rq3-round}} AI models attempted the same {{num:tasks-in-the-set}} small programming tasks, several hundred attempts in all, to answer three questions:

- Can the automatic grading be trusted?
- Does giving the model more tools, a command line and access to files, help it succeed?
- Does letting the model think before it answers help, and what does that cost?

## What we found

**The grader had to be checked before it judged anything, and it had holes.** Before any measurement, the tests were run against known-good solutions and against {{num:mutants-written}} deliberately broken ones. The tests as first written let {{num:mutants-the-suite-as-written-missed}} of them through. Both holes were fixed before any real measurement. *Takeaway: an automated evaluation is only as good as its tests, and the tests need testing too.*

**More tools did not mean more success.** With a command line and file tools, the model solved {{num:session-runs-solved-of-40}} of {{num:runs-per-arm-in-rq2}} attempts. Without them it solved {{num:pipeline-runs-solved-of-40}} of {{num:runs-per-arm-in-rq2}}, a difference too small to call. With tools it also made three and a half times as many calls to the model. *Takeaway: on small, well-defined tasks, the simpler setup did as well for a fraction of the cost.*

**Thinking helped every model, and a little thinking was usually faster than none.** All six models solved more tasks when they were allowed to reason before answering: {{num:tasks-solved-at-think-none-of-48}} of {{num:runs-per-think-level}} attempts with no thinking, {{num:tasks-solved-at-think-medium-of-48}} of {{num:runs-per-think-level}} with the largest budget. For {{num:families-whose-low-costs-less-wall-time-than-none-of-six}} of the six models, a moderate amount of thinking finished sooner than none at all. Without it, models often got stuck sending the same answer again and again until they ran out of attempts. *Takeaway: a modest thinking budget improved both quality and speed here. The extra cost appeared only at the largest budget.*

## How far this goes

This is a small study: eight small tasks and six models. When the thinking experiment was run a second time, the direction held but the result was less clear-cut. For {{num:models-served-here}} of the six models, turning thinking off also changed another setting at the same time, so part of that effect may come from the other setting. Nothing here speaks to large codebases or to other kinds of work. The security of the disposable computers was assumed, not tested. The paper lists every known weakness.

## How it was made

One person, majgull, designed the study, made every decision and reviewed every draft. AI models, working as a coordinated team of coding agents, built the pipeline, ran the experiments unattended and wrote the code and the paper; section 8 of the paper says who did what. The whole repository is dedicated to the public domain.

## For the technical reader

The [paper's abstract](paper.md#abstract) gives every count with its test, and the paper's figures show the setup and each run. Every number here and in the paper re-derives from the committed run log. With Python, git, jq and pytest, from the root of this repository:

```
python3 tools/fetch-evidence.py   # the run log, from the dataset, hashes checked
python3 appendix.py --check       # every number, re-derived
```

The [README](README.md) has the rest: the tool repository, the task set and the dataset.
