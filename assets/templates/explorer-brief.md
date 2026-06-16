# Explorer Brief Template

Use this template when dispatching the cheap explorer.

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
