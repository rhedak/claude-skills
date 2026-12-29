# claude-skills

Reusable skills for [Claude Code](https://claude.com/claude-code): short runbooks
that tell Claude how to handle a particular kind of task. Each skill is a folder
under `skills/` with a `SKILL.md` file.

For the Gemini / Antigravity versions (browser-driven image and music tools,
Colab helpers), see **[rhedak/gemini-skills](https://github.com/rhedak/gemini-skills)**
([site](https://rhedak.github.io/gemini-skills/)).

## Skills

| Skill | What it does |
|---|---|
| [`safe-cleanup`](skills/safe-cleanup/SKILL.md) | Delete temp and scratch files through Python instead of `rm -rf`, which avoids the Bash confirmation prompt. Guardrails stop it from touching anything that isn't scratch. |
| [`orchestrator`](skills/orchestrator/SKILL.md) | How to run a long multi-step investigation with subagents: choose the cheapest capable model, keep judgment in the main session, and measure against written predictions. |
| [`auto-thesaurus`](skills/auto-thesaurus/SKILL.md) | Find repeated words in a draft and suggest synonyms, using a local offline thesaurus tool. Needs the tool installed (see below). |

## Install

Link (or copy) a skill folder into your Claude Code skills directory.

Global, for all projects:

```bash
mkdir -p ~/.claude/skills
ln -s /path/to/claude-skills/skills/safe-cleanup ~/.claude/skills/safe-cleanup
```

Per project:

```bash
mkdir -p .claude/skills
ln -s /path/to/claude-skills/skills/orchestrator .claude/skills/orchestrator
```

### auto-thesaurus setup

The skill calls a local tool that is not bundled here:

1. Install [uv](https://docs.astral.sh/uv/).
2. Clone the tool: `git clone https://github.com/rhedak/auto-thesaurus ~/git/auto-thesaurus`
3. Point the skill at it: `export AUTO_THESAURUS_DIR=~/git/auto-thesaurus`

## Testing

- `auto-thesaurus`: checked against the tool's `--help` output, and on a sample
  text with `--list`, `--repeats`, and `--mode auto`.
- `safe-cleanup`: the Python snippet was run on a scratch directory and a scratch file.
- `orchestrator`: documentation only, so there is nothing to execute. Checked for
  consistency with the current Claude Code agent names and model options.

## License

MIT, see [LICENSE](LICENSE).
