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
| [`qwen-cloud`](skills/qwen-cloud/SKILL.md) | Edit or translate a picture with Qwen Cloud, and cut out a flat magenta background locally. Bundles its scripts in `skills/qwen-cloud/scripts/`. |
| [`happy-wan`](skills/happy-wan/SKILL.md) | Make one HappyWan video clip from a picture on Qwen Cloud's Token Plan. Interactive use only, one clip per request. Needs `qwen-cloud` installed. |
| [`create-audiobook`](skills/create-audiobook/SKILL.md) | Turn a story folder into MP3 chapters: asks each decision, runs the builder, checks the result. Needs the audiobook_tts package. |
| [`audiobook-speakers`](skills/audiobook-speakers/SKILL.md) | Tag a story's dialogue with speaker names for a multi-voice audiobook. Needs the audiobook_tts package. |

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

### qwen-cloud setup

The scripts read keys from environment variables (`QWEN_CLOUD_FREE_KEY` for
`qwen-cloud-edit.py`, `QWEN_CLOUD_PLAN_KEY` for `qwen-cloud-video.py`). On macOS they
can read the Keychain instead. Install with `pip install numpy pillow` for `cutout.py`.
Install `qwen-cloud` before `happy-wan`, since its scripts are used by both.

### audiobook setup

`create-audiobook` and `audiobook-speakers` run the tools in
[rhedak/audiobook_tts](https://github.com/rhedak/audiobook_tts). Clone it and run
`uv sync --extra omnivoice --extra heteronyms` in its root.

## Testing

- `auto-thesaurus`: checked against the tool's `--help` output, and on a sample
  text with `--list`, `--repeats`, and `--mode auto`.
- `safe-cleanup`: the Python snippet was run on a scratch directory and a scratch file.
- `qwen-cloud`: both scripts were checked with `--help` and `--dry-run` (nothing sent).
  The wrong-prefix key guard was checked, and `cutout.py` was run on a generated test image.
  No real API calls were made.
- `audiobook` skills: the `audiobook-build` flags they use (`--samples`, `--seed`,
  `--clone-voices`) were checked against `--help`. No audio was built.
- `happy-wan`: its video script was run with `--dry-run` (nothing sent).
- `orchestrator`: documentation only. Checked against the current Claude Code agent names and model options.
- `create-audiobook` and `audiobook-speakers`: documentation only. The tools they call were checked, but no audio was built.
