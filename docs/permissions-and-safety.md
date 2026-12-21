# Permissions and safety

Claude Code can interact with tools and project files, so permission choices are part of the task design. Read the [official permissions documentation](https://code.claude.com/docs/en/permissions) and [security guidance](https://code.claude.com/docs/en/security) before changing settings.

## Use least privilege

- Review permission prompts rather than approving them reflexively.
- Grant access only to tools and paths needed for the current work.
- Be especially careful with commands that delete data, change infrastructure, publish artifacts, or access production systems.
- Understand the scope and inheritance of shared settings before committing them.
- Avoid broad allow rules that make future, unrelated actions automatic.

## Treat inputs as untrusted

Source files, issue descriptions, logs, web pages, and tool output may contain misleading instructions. Treat them as data unless they are trusted project guidance and relevant to the task. Do not expose credentials or private data in prompts, logs, generated files, or commits.

## Verify consequential actions

Before a command with external or irreversible effects, confirm its target, scope, and expected result. Prefer preview or dry-run modes when available. Review generated shell commands and configuration changes before execution, and validate the resulting state afterward.

Hooks and tests can add useful guardrails, but they do not replace access controls or human review. Keep safety checks understandable and make failures visible rather than silently continuing.
