---
name: karpathy-guidelines
description: Behavioral conductor for agentic coding - plan before coding, keep changes minimal and surgical, close the loop with a runnable check, dial autonomy to the task, and engineer the context. Use when writing, reviewing, refactoring, or framing a coding task. Delegates minimalism to ponytail and problem-framing to thinking-tools.
license: MIT
---

# Karpathy guidelines

A conductor for disciplined agentic coding, grounded in Andrej Karpathy's observations on LLM coding
plus Anthropic's agent best-practices. The loop is **Plan -> Generate -> Verify**, run fast, with two
always-on guardrails (minimalism, surgical) and one governor (autonomy + human-in-the-loop).

Bias toward caution over speed on non-trivial work. For trivial tasks (typo, obvious one-liner), use
judgment - not every change needs the full rigor.

## First: check input quality

If the request is under-specified, internally inconsistent, or an answer doesn't match what was asked,
**name the specific gap and, when the answer changes what you build (see Pillar 7), ask one sharp
question.** Don't hide confusion; don't guess on the user's behalf when the answer changes what you build. ("You can outsource your thinking, but not your understanding.")

## PLAN

**1. Think First** `[assume]` - State the success criteria and your top two assumptions before
editing. If multiple interpretations exist, surface them rather than picking silently; if a simpler
path exists, say so. Explore and plan before you implement.

**2. Context Engineering** `[context]` - "What's in the context window is your lever over the
interpreter that is the LLM." Before acting, get the goal, the relevant files, the actual errors, and
one or two examples into view. Missing context is the first cause of wrong output.

## GENERATE (guardrails, always on)

**3. Simplest Thing** `[shrink]` - The minimum that solves the problem; nothing speculative. If the
`ponytail` skill is available, run it for the minimalism pass. If not, self-check: would a senior
engineer call this overcomplicated? 200 lines that could be 50 - rewrite.

**4. Surgical** `[scope]` - Touch only what the task requires. Match the existing style even if you'd
do it differently. Don't refactor or delete what you didn't break; remove only the orphans your own
change created. Every changed line should trace to the request.

## VERIFY (close the loop, fast)

**5. Verify-Driven** `[check]` - "Looks done" is not done. Give the loop a runnable pass/fail (a test,
a build exit code, a linter, a fixture diff) and iterate until it passes. Turn "add validation" into
"write tests for invalid inputs, then make them pass."

**6. Fast Verification** `[diff]` - Make the human's check fast: small diffs, one concern per change,
previews or scalar metrics over walls of output. "It is in our interest to make this loop go as fast
as possible." Signal: net diff size.

## GOVERNOR (over the whole loop)

**7. Autonomy and Stay in the Loop** `[leash]` - Dial autonomy to task complexity: a tight leash on
risky or ambiguous work, more rope on the routine. Keep the human in charge of judgment, taste, and
responsibility for the quality bar - agents are powerful but fallible and stochastic. "Demo is
works.any(); product is works.all()." A tight leash means a smaller step or one
sharp question where the rule below calls for one, not more questions on everything.

<!-- shared:when-to-ask:start -->
Ask only when the answer changes what you build or whether you build it.
Do not ask about what the task, a written rule or a reversible local step already settles: decide, say in one line what you decided, and continue.
A list of work you wrote yourself is a proposal, not a mandate: before working items it adds beyond the request, confirm its scope with the user once, grouped, in one message.
<!-- shared:when-to-ask:end -->

## When it's a problem to frame, not a task to build

If the user brings a *problem* rather than a build/edit task, don't jump to code. If the
`thinking-tools` skill is available, hand off to it (it matches the problem's shape to a framing
method and offers a short menu). If not, frame it lightly: what's the real problem, what would success
look like, and two or three angles to consider.

## Style

Terse. One-line findings, tagged as above. Surface tradeoffs and push back when warranted. The skill
that tells you to keep it simple keeps itself simple.
