# Quick start

Claude Code works best when you give it a concrete goal, let it inspect the project, and verify the resulting changes. Exact commands and options can change; consult the [official documentation](https://code.claude.com/docs) for your installation.

## A first session

1. Open a terminal in the project you intend to work on and start Claude Code using the [current installation instructions](https://code.claude.com/docs/en/setup).
2. Ask it to summarize the repository structure, how the project is tested, and any relevant contributor guidance. Correct misunderstandings before asking for edits.
3. Choose a small task with a visible outcome. State what should change, what must stay unchanged, and how success will be checked.
4. Ask for a plan when the task spans multiple files or has meaningful design choices. Review that plan before implementation.
5. Have Claude make the change, then run the relevant tests, formatter, or type checker.
6. Inspect the diff and verify that the behavior matches your request before keeping the change.

## A useful task prompt

> In `src/search`, fix the empty-query behavior so it returns no results. Keep the existing API and formatting. Add a focused regression test, run the relevant test command, and summarize the files changed and any remaining uncertainty.

Adapt the file paths and acceptance criteria to your project. Avoid asking for a vague goal like “improve this code” when a specific outcome can be stated.

## Keep the loop tight

- Work on one coherent outcome at a time.
- Include reproduction steps or expected behavior for bugs.
- Ask for explanations when you need to understand an unfamiliar area before editing it.
- If the task changes direction, summarize the new goal and constraints explicitly.
- Review generated changes as you would a teammate's pull request; tool output is not proof of correctness.

For larger changes, see [Reliable workflows](reliable-workflows.md). For project-specific instructions, see [Project context](project-context.md).
