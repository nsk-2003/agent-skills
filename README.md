# agent-skills

A collection of reusable [Agent Skills](https://agentskills.io) for coding agents such as Claude Code, Codex, Cursor, and Gemini CLI.

## Skills

| Skill | Version | What it does |
|---|---|---|
| [handoff](skills/handoff/SKILL.md) | 1.0.0 | Write, update, or resume a handoff document so a fresh session can continue work without repeating it. |

## Install

Using the [skills CLI](https://github.com/vercel-labs/skills):

```bash
npx skills add nsk-2003/agent-skills --skill handoff
```

Or copy manually:

```bash
cp -R skills/handoff ~/.claude/skills/handoff
```

## Usage

- `/handoff` writes (or updates) a handoff in `.handoffs/<task-slug>/handoff-NNN.md` at the project root. A `.gitignore` containing `*` keeps handoffs out of version control.
- `/handoff <notes>` does the same, using your notes to shape the objective and next step.
- `/handoff resume` loads the most relevant handoff, checks that the repo still matches it, and continues from the exact next step.

The skill is invoked only by you (`disable-model-invocation: true`), never automatically.

## Versioning

Each skill is versioned independently with [Semantic Versioning](https://semver.org/) in its `SKILL.md` frontmatter (`metadata.version`). Releases are tagged `<skill>-v<version>`, and changes are recorded in [CHANGELOG.md](CHANGELOG.md).

- **Major:** the handoff file format or commands change in a way that breaks existing handoffs.
- **Minor:** new modes, sections, or options that stay backward compatible.
- **Patch:** wording fixes and clarifications.

## Contributing

Issues and pull requests are welcome. Bump the skill's `metadata.version` and add a changelog entry with every change.

## License

[MIT](LICENSE)
