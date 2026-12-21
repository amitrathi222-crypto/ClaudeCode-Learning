# Reliable workflows

A reliable coding session is a short feedback loop: understand, plan, change, verify, and review. For Claude Code's current workflow features, see the [official documentation](https://code.claude.com/docs/en/common-workflows).

## Before editing

- State the desired behavior and relevant constraints.
- Point to known files, failing tests, or reproduction steps when available.
- Ask for repository exploration before implementation if the code path is unclear.
- For a multi-step or risky change, agree on a plan and acceptance criteria first.

## During implementation

- Keep changes focused and preserve unrelated behavior.
- Ask for tests that capture the intended behavior, not just the implementation details.
- For uncertain or high-impact decisions, pause and resolve the uncertainty before broad edits.
- If the agent discovers a larger issue, ask it to report the finding rather than silently expanding scope.

## Before accepting the result

1. Run targeted tests and relevant static checks.
2. Read the diff, including configuration and generated files.
3. Confirm tests cover the requested behavior and important edge cases.
4. Check for accidental changes, secrets, unsafe commands, or unsupported assumptions.
5. Record any checks that could not be run and why.

## Recovering a drifting session

When the conversation becomes long or the task changes, restate the goal, current findings, decisions, and next verification step. For work that no longer fits the current context, start a fresh session with a concise handoff and the relevant repository references. Follow the [official context-window guidance](https://code.claude.com/docs/en/context-window) for current session controls.
