---
name: token-efficient-repo-exploration
description: "Use when the task is ambiguous and you need a cheap subagent to narrow relevant files, docs, specs, config, or symbols before deeper reading. Triggers: vague bug report, broad feature request, find where something lives, narrow context first, repository exploration, token-efficient context retrieval."
---

# Token-Efficient Repo Exploration

Delegate ambiguous repository exploration to a cheaper read-only subagent, then continue with a narrowed reading plan instead of broad expensive exploration.

## When to Use

Use this skill when:

- the user request is broad or routing-heavy
- no concrete file, symbol, test, or command already anchors the work
- the likely next step is to identify the smallest useful reading set
- broad exploration by the main model would likely waste tokens or context window

Examples:

- "Find the most relevant files for this feature request."
- "Where is this behavior likely implemented?"
- "Narrow the docs and config I should read first."
- "This bug report is vague. Find the likely owning surfaces."

## When Not to Use

Do not use this skill when:

- a concrete file, symbol, test, or command is already known
- the main agent can make a grounded local read immediately
- the request is for exhaustive codebase knowledge
- the task is primarily implementation, debugging, or code review rather than narrowing context

## Core Pattern

1. The controller decides the task is ambiguous enough to justify a cheap exploration pass.
2. The controller prepares a short exploration brief.
3. The controller dispatches a read-only explorer subagent.
4. The explorer returns a compact narrowed reading plan.
5. The controller either proceeds locally, asks for one missing detail, or escalates.

## Reference Files

Load these supporting files when you need more detail than the main skill body provides:

- `references/skill-contract.md` -- trigger conditions, input contract, output contract, budgets, escalation rules
- `references/controller-workflow.md` -- step-by-step controller workflow and review checklist
- `assets/templates/explorer-brief.md` -- copyable cheap-explorer brief template

## Preferred Copilot Execution Pattern

If the platform supports subagents:

- Prefer a read-only exploration agent.
- In GitHub Copilot, prefer the `Explore` subagent when available.
- If model selection is supported, request `GPT-5 mini (copilot)`.

## Explorer Budget

The explorer should work within a narrow budget:

- Start with listing and targeted search before reading files.
- Use one to three targeted searches.
- Shortlist at most five candidate files.
- Read at most three files on the first pass.
- Keep first-pass reads short.
- Use at most one extra disambiguation read.
- Stop as soon as a useful narrowed reading plan exists.

## Explorer Prompt Template

```text
You are doing token-efficient, read-only repository exploration for a controller.

Objective:
<one concise sentence>

Scope:
<repo or folder boundary>

Known anchors:
<file names, terms, components, stack names, or "none">

Desired output:
<what the controller needs next>

Out of scope:
<optional>

Budget:
- Start with listing and targeted search before reading.
- Use one to three targeted searches.
- Build a shortlist of at most five candidate files.
- Read at most three files on the first pass.
- Keep first-pass reads short.
- Take at most one extra disambiguation read.
- Stop once you can produce a credible narrowed reading plan.

Return exactly these sections:
- Status: PROCEED | PROCEED_WITH_CONCERNS | NEEDS_TARGETED_CONTEXT | ESCALATE
- Task understanding
- Recommended files
- Navigation plan
- Relevance notes
- Unknowns and risks
- Next controller action
```

## Output Contract

The explorer must return:

1. `Status`
2. `Task understanding`
3. `Recommended files`
4. `Navigation plan`
5. `Relevance notes`
6. `Unknowns and risks`
7. `Next controller action`

### Status Meanings

- `PROCEED`: the reading plan is credible and tight enough to use.
- `PROCEED_WITH_CONCERNS`: there is a plausible route, but ambiguity remains.
- `NEEDS_TARGETED_CONTEXT`: one missing detail should be supplied before more exploration.
- `ESCALATE`: the problem is too broad, too coupled, or too judgment-heavy for the cheap budget.

## Review Checklist for the Controller

Before trusting the result, check whether:

- the first-read set is genuinely small
- the first file and section to inspect are explicit
- every recommended file has a short reason
- uncertainty is explicit rather than hidden
- the next controller action is obvious

If two or more of these fail, do not continue blindly.

## Red Flags

Never let the explorer:

- read large files in full on the first pass
- keep searching after it already has a usable shortlist
- drift into implementation advice when the task is routing
- claim confidence without evidence
- return a broad dump of files and call it narrowed context

## Expected Benefit

This skill should reduce expensive-model search and reading overhead while preserving or improving the quality of the controller's first grounded move.