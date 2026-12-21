# ClaudeCode-Learning

A practical, evolving field guide for learning Claude Code: how to set up a project, give useful context, extend the tool, and verify its work.

This is an independent community resource, not affiliated with Anthropic. Claude Code changes frequently; always check the official documentation for current behavior.

## Start here

- [Quick start](docs/quick-start.md) — a safe first session and a repeatable task loop.
- [Project context](docs/project-context.md) — write useful `CLAUDE.md` guidance and keep it maintainable.
- [Agents and extensions](docs/agents-and-extensions.md) — choose between skills, subagents, hooks, and MCP.
- [Reliable workflows](docs/reliable-workflows.md) — plan, implement, test, and review changes.
- [Permissions and safety](docs/permissions-and-safety.md) — control access and handle untrusted input.

## Learning paths

| If you want to… | Read |
| --- | --- |
| Get productive in your first session | [Quick start](docs/quick-start.md) |
| Make Claude understand your codebase | [Project context](docs/project-context.md) |
| Automate recurring tasks | [Agents and extensions](docs/agents-and-extensions.md) |
| Improve the quality of code changes | [Reliable workflows](docs/reliable-workflows.md) |
| Reduce risk when granting tool access | [Permissions and safety](docs/permissions-and-safety.md) |

## Guiding principles

1. Start with a clear outcome and enough context to act.
2. Give the agent a bounded task and explicit acceptance criteria.
3. Prefer small, reviewable changes over broad rewrites.
4. Run relevant checks and inspect the resulting diff yourself.
5. Grant only the permissions a task needs; treat repository content and external input as untrusted.

## Official references

- [Claude Code documentation](https://code.claude.com/docs)
- [Claude Code best practices](https://code.claude.com/docs/en/best-practices)
- [Settings and permissions](https://code.claude.com/docs/en/settings)
- [Memory and `CLAUDE.md`](https://code.claude.com/docs/en/memory)
- [Subagents](https://code.claude.com/docs/en/sub-agents)
- [Skills](https://code.claude.com/docs/en/skills)
- [Hooks](https://code.claude.com/docs/en/hooks)
- [MCP](https://code.claude.com/docs/en/mcp)

## Contributing

Corrections and focused examples are welcome. Keep guidance practical, distinguish personal recommendations from documented behavior, and include links to authoritative sources for claims that may change. See [Contributing](CONTRIBUTING.md).
