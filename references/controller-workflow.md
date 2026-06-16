# Controller Workflow

## Goal

Use a cheap, read-only subagent to narrow ambiguous repository scope before the main agent commits more context budget.

## Steps

### 1. Decide Whether to Trigger the Skill

Trigger the skill if the next step would otherwise be broad search and exploratory reading without a strong anchor.

If a named file, symbol, test, command, or clearly owning module already exists, skip the skill and work locally.

### 2. Prepare the Exploration Brief

Prepare a short brief with only the context the cheap explorer actually needs:

- task
- scope
- known anchors
- desired output
- out-of-scope surfaces if relevant

Do not paste broad background or large files unless they are the actual anchor.

### 3. Dispatch the Cheap Explorer

Preferred pattern:

- use a read-only exploration subagent if the platform supports one
- if model selection is supported, request a cheaper capable model such as `GPT-5 mini (copilot)`
- keep the run read-only

Use the template in `assets/templates/explorer-brief.md`.

### 4. Review the Explorer Output

Check whether:

- the first-read set is small enough to save real context
- the explorer named concrete files rather than broad areas only
- it told the controller where to start inside the first file
- reasons for each file are evidence-based
- uncertainty and open questions are explicit
- the next controller action is obvious

If two or more of these are no, do not continue blindly. Ask for targeted context or escalate.

### 5. Continue, Ask, or Escalate

If `Status` is `PROCEED`:

- open the first recommended file
- follow the navigation plan
- stay local unless the route is falsified quickly

If `Status` is `PROCEED_WITH_CONCERNS`:

- open only the highest-confidence file first
- use one cheap discriminating read to confirm or falsify the route
- escalate if that read does not improve confidence

If `Status` is `NEEDS_TARGETED_CONTEXT`:

- gather the one missing detail
- re-dispatch with the refined brief

If `Status` is `ESCALATE`:

- move to a stronger model or a more local exploration strategy
- do not keep retrying the same cheap prompt without changing the search space

## Red Flags

Do not let the cheap explorer:

- read large files in full on the first pass
- keep searching after it already has a usable shortlist
- hide uncertainty behind generic summaries
- drift into design or implementation advice when the task is routing
- return ten or more files as a narrowed result
