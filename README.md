# token-efficient-repo-exploration

Token-efficient repository exploration skill. Delegates ambiguous context discovery to a cheaper subagent, then returns a narrowed reading plan for the main agent.

**Core loop:** detect ambiguity -> hand off cheap exploration -> review the shortlist -> continue with narrowed context or escalate.

## Install

```bash
npx skills add mc1908/token-efficient-repo-exploration
```

Installs to `.agents/skills/token-efficient-repo-exploration/` in the current project. To install globally:

```bash
npx skills add mc1908/token-efficient-repo-exploration -g
```

## Manual Install

Clone or download the repository and copy its contents into one of the discovery paths below. No build step is required.

## Supported Platforms

Works with any agent that follows the [Agent Skills Spec](https://agentskills.io/).

| Platform | Discovery path |
|----------|---------------|
| GitHub Copilot (agent mode) | `.agents/skills/`, `.github/skills/` |
| OpenAI Codex CLI | `.agents/skills/`, `~/.agents/skills/` |
| Claude Code | `.claude/skills/`, `.agents/skills/` |

## What It Does

The skill helps the controller agent:

1. Detect when a task is ambiguous enough to justify a cheap exploration pass.
2. Dispatch a read-only explorer subagent instead of broad expensive exploration.
3. Get back a prioritized list of files, sections, or symbols to inspect first.
4. Preserve uncertainty and escalation signals instead of pretending the route is certain.
5. Keep the main model focused on a smaller reading set.

## Repository Layout

- `SKILL.md` -- main skill entry point and trigger description
- `references/` -- detailed contract and controller workflow
- `assets/templates/` -- reusable explorer-brief template

## When to Use

- Vague bug reports
- Broad feature requests
- Repository navigation questions
- Requests to find likely implementation locations
- Requests to narrow which docs, specs, or config should be read first

## When Not to Use

- The task already has a concrete file, symbol, test, or command anchor
- The next step is a local edit or nearby read
- The request needs exhaustive documentation or whole-codebase analysis
- The main task is implementation, debugging, or review rather than routing

## What It Returns

The explorer returns a compact routing result with:

- status
- task understanding
- recommended files grouped by confidence
- navigation plan
- relevance notes
- unknowns and risks
- next controller action

## Known Limitations

- The skill depends on the platform having a cheap enough subagent path to make delegation worthwhile.
- Very coupled architectural questions may still require escalation.

## License

MIT -- see [LICENSE.txt](LICENSE.txt).