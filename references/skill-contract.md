# Skill Contract

## Purpose

`token-efficient-repo-exploration` reduces waste during ambiguous repository exploration by inserting a cheap, read-only narrowing pass before the main agent starts broader reading.

## Trigger Conditions

Use this skill when most of the following are true:

- the request is broad, vague, or routing-heavy
- no concrete file, symbol, test, or command already anchors the work
- the likely next step is to identify the smallest useful reading set
- the likely answer is a shortlist of files, sections, or symbols rather than a direct code change
- broad exploration by the main model would likely waste tokens or context window

Typical examples:

- "Where is this behavior implemented?"
- "What files should I read first for this feature?"
- "Narrow the docs and config I should inspect first."
- "This bug sounds vague. Find likely owning surfaces."

## Non-Trigger Conditions

Do not use this skill when any of the following are true:

- the user already named the file, symbol, test, or command to inspect
- the task is already local and actionable enough for a direct edit
- the request requires exhaustive documentation or whole-codebase understanding
- the task is primarily implementation, refactoring, debugging, or review rather than routing

## Controller Input Contract

Before dispatching the cheap explorer, provide:

### Required

- `task`: what needs to be located or narrowed
- `scope`: repository or folder boundary
- `known_anchors`: any existing clues such as filenames, terms, endpoints, stack names, or business concepts
- `desired_output`: what the controller needs back, such as likely files, first-read order, or likely owner module

### Optional

- `out_of_scope`: surfaces to avoid
- `budget_override`: tighter or looser read budget
- `question_to_answer`: the specific routing question the controller needs answered

## Explorer Output Contract

Every run should return:

1. `Status`
2. `Task understanding`
3. `Recommended files`
4. `Navigation plan`
5. `Relevance notes`
6. `Unknowns and risks`
7. `Next controller action`

### Allowed Status Values

- `PROCEED`
- `PROCEED_WITH_CONCERNS`
- `NEEDS_TARGETED_CONTEXT`
- `ESCALATE`

## Recommended Files Format

Group results by confidence:

- `High confidence`
- `Medium confidence`
- `Low confidence`

Each file recommendation should include:

- file path
- what to inspect there
- one-line reason it matters

## Default Exploration Budget

The cheap explorer should stay within this initial budget unless the controller overrides it:

- start with listing and targeted search before reading files
- use one to three targeted searches
- build a shortlist of at most five candidate files before reading
- read at most three files on the first pass
- keep first-pass reads short
- take at most one extra disambiguation read
- stop as soon as a useful narrowed reading plan can be produced

## Escalation Rules

Return `ESCALATE` when:

- the answer likely spans multiple subsystems with no clear owner
- the signal remains weak after the default budget is used
- the task depends on design judgment rather than discoverability
- the narrowing question cannot be answered without broader semantic understanding

Return `NEEDS_TARGETED_CONTEXT` when:

- one missing detail would likely collapse the search space
- the request contains a term that could refer to several unrelated concepts
- the controller can cheaply provide a better anchor than the explorer can infer

## Output Quality Gate

The controller should not trust a result unless it:

- keeps the first-read set small
- explains why each recommended file matters
- tells the controller exactly where to start reading
- names unresolved ambiguity instead of hiding it
- gives a clear next action rather than a vague summary
