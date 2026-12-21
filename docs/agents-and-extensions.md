# Agents and extensions

Claude Code can be extended in several ways. The right choice depends on whether you need reusable guidance, delegated work, external tools, or an automated check. Names, file formats, and capabilities can evolve, so confirm details in the [official documentation](https://code.claude.com/docs).

| Mechanism | Good fit | Design advice |
| --- | --- | --- |
| [Skills](https://code.claude.com/docs/en/skills) | Reusable know-how or a repeatable procedure | Keep the scope clear; include concrete steps and expected outputs. |
| [Subagents](https://code.claude.com/docs/en/sub-agents) | A bounded investigation or task that benefits from a separate context | Define the task, permitted scope, and the evidence to return. |
| [Hooks](https://code.claude.com/docs/en/hooks) | A deterministic action tied to a lifecycle event | Make checks predictable, fast, and explicit about failures. |
| [MCP servers](https://code.claude.com/docs/en/mcp) | Access to an external service or data source | Connect only trusted servers and grant the minimum required access. |
| [Settings](https://code.claude.com/docs/en/settings) | User or project preferences and permissions | Understand project-wide effects before committing shared settings. |

## Choose the smallest useful extension

1. Start with a short instruction or example in `CLAUDE.md`.
2. If the procedure is reusable and self-contained, consider a skill.
3. If a distinct, bounded investigation can be performed independently, consider a subagent.
4. Use a hook when a deterministic action must run at a defined point; do not rely on a probabilistic instruction for a required safety check.
5. Connect an external service only when the task needs it, and review its permissions and data handling.

Avoid creating an extension for a one-off task. Extensions add maintenance cost: document their purpose, inputs, outputs, and how to test them.
