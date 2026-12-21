# Project context

Persistent project instructions help Claude Code learn conventions that are not obvious from source files. The main project-level entry point is `CLAUDE.md`; see the [official memory guide](https://code.claude.com/docs/en/memory) for current behavior and supported organization patterns.

## Write instructions people can follow

Keep the root `CLAUDE.md` concise and actionable. Useful sections often include:

- A short description of the system and important directories.
- Setup, test, lint, and build commands that are known to work.
- Architectural constraints and conventions that are easy to miss.
- How to verify changes and any areas that need extra care.
- Links to narrower instructions for specialized parts of a large repository.

For example:

```markdown
# Project guide

## Verify changes
- Run `npm test -- --runInBand` for the focused test suite.
- Run `npm run lint` before submitting changes.

## Conventions
- Keep API response shapes backward compatible.
- Add regression tests for bug fixes.
```

Replace sample commands with commands verified in your own project. Avoid generic rules that add noise or duplicate what the code already makes clear.

## Keep context scoped and safe

- Put instructions close to the code they describe when the tooling supports scoped rules.
- Prefer concise pointers over copying large documents into every session.
- Treat instructions as maintained project documentation: update them when commands or architecture change.
- Do not put credentials, personal data, or sensitive operational details in instruction files.
- Review repository instructions before trusting them, especially in unfamiliar or externally supplied projects.

A useful instruction file tells the agent what to do and how to check the result. It should not be used as a substitute for tests, code review, or access controls.
