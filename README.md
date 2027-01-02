# claude-skills

Reusable skills for [Claude Code](https://claude.com/claude-code): short runbooks
that tell Claude how to handle a particular kind of task. Each skill is a folder
under `skills/` with a `SKILL.md` file.

The browser skills use Claude in Chrome. Gemini and Antigravity versions of these skills, and the Gemini-only runbooks, are in **[rhedak/gemini-skills](https://github.com/rhedak/gemini-skills)**
([site](https://rhedak.github.io/gemini-skills/)).

## Skills

| Skill | What it does |
|---|---|
| [`safe-cleanup`](skills/safe-cleanup/SKILL.md) | Delete temp and scratch files through Python instead of `rm -rf`, which avoids the Bash confirmation prompt. Guardrails stop it from touching anything that isn't scratch. |
| [`orchestrator`](skills/orchestrator/SKILL.md) | How to run a long multi-step investigation with subagents: choose the cheapest capable model, keep judgment in the main session, and measure against written predictions. |
| [`auto-thesaurus`](skills/auto-thesaurus/SKILL.md) | Find repeated words in a draft and suggest synonyms, using a local offline thesaurus tool. Needs the tool installed (see below). |
| [`qwen-cloud`](skills/qwen-cloud/SKILL.md) | Edit or translate a picture with Qwen Cloud, and cut out a flat magenta background locally. Bundles its scripts in `skills/qwen-cloud/scripts/`. |
| [`happy-wan`](skills/happy-wan/SKILL.md) | Make one HappyWan video clip from a picture on Qwen Cloud's Token Plan. Interactive use only, one clip per request. Needs `qwen-cloud` installed. |
| [`omnivoice`](skills/omnivoice/SKILL.md) | Speech with the local OmniVoice model: design a voice from attributes, lock it, speak single lines or batches, and check takes by transcription. Apple Silicon; needs `audiobook_tts`. |
| [`create-audiobook`](skills/create-audiobook/SKILL.md) | Turn a story folder into MP3 chapters: asks each decision, runs the builder, checks the result. Needs the audiobook_tts package. |
| [`audiobook-speakers`](skills/audiobook-speakers/SKILL.md) | Tag a story's dialogue with speaker names for a multi-voice audiobook. Needs the audiobook_tts package. |
| [`grok-imagine-drive`](skills/grok-imagine-drive/SKILL.md) | Make or edit one Grok Imagine image in the user's Chrome with Claude in Chrome, download it by post id, and file it. |
| [`gemini-imagine-drive`](skills/gemini-imagine-drive/SKILL.md) | Generate or edit images in Gemini's Images mode with Claude in Chrome, file the download safely, and stitch two 3:4 halves into a 1600x1200 split panel. |
| [`flow-music-drive`](skills/flow-music-drive/SKILL.md) | Generate instrumental tracks in Google Flow Music with Claude in Chrome, and check them with ffmpeg. |
| [`colab-credits`](skills/colab-credits/SKILL.md) | Read remaining Google Colab compute units, burn rate and renewal date, read-only, in the user's Chrome. |
| [`qwen-crop-edit`](skills/qwen-crop-edit/SKILL.md) | Fix a small defect in an image: cut a crop, edit it with `qwen-cloud`, and paste it back with a feathered mask. |
| [`minimax-h3-colab`](skills/minimax-h3-colab/SKILL.md) | Generate video with audio on MiniMax H3 running on a Colab GPU, through the ComfyUI REST API. Includes the notebook and a CLI. |
| [`minimax-h3-local`](skills/minimax-h3-local/SKILL.md) | Run MiniMax H3 video+audio and image generation or editing locally on Apple Silicon with `mlx-serve`. No cloud credits; needs the models downloaded to `~/.mlx-serve/models/`. |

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

### omnivoice setup

Clone [rhedak/audiobook_tts](https://github.com/rhedak/audiobook_tts) into `~/git` and run `uv sync --extra omnivoice` in its root.

### audiobook setup

`create-audiobook` and `audiobook-speakers` run the tools in
[rhedak/audiobook_tts](https://github.com/rhedak/audiobook_tts). Clone it and run
`uv sync --extra omnivoice --extra heteronyms` in its root.

### Browser skills

The `grok-imagine-drive`, `gemini-imagine-drive`, `flow-music-drive` and `colab-credits` skills drive websites with
Claude in Chrome, so they need you to be signed in there. Load the tools with one `ToolSearch` call (the
`chrome-steps.md` file in each folder lists the exact names). The skills never submit or buy without you saying so.

## Testing

- `auto-thesaurus`: checked against the tool's `--help` output, and on a sample
  text with `--list`, `--repeats`, and `--mode auto`.
- `safe-cleanup`: the Python snippet was run on a scratch directory and a scratch file.
- `qwen-cloud`: both scripts were checked with `--help` and `--dry-run` (nothing sent).
  The wrong-prefix key guard was checked, and `cutout.py` was run on a generated test image.
  No real API calls were made.
- `audiobook` skills: the `audiobook-build` flags they use (`--samples`, `--seed`,
  `--clone-voices`) were checked against `--help`. No audio was built.
- `omnivoice`: on one Mac, a line was generated, its voice locked and reused, and both lines transcribed correctly. A fresh install was not tried.
- `happy-wan`: its video script was run with `--dry-run` (nothing sent).
- `grok-imagine-drive`, `gemini-imagine-drive`: the file helpers were run on synthetic images (filing by post id, and `stitch_split.py` gives 1600x1200). The Grok and Gemini pages were checked read-only in Chrome on 29 Dec. No image was generated.
- `qwen-crop-edit`: cut and paste round-trip on a synthetic image (the unchanged patch pastes back exactly).
- `flow-music-drive`, `colab-credits`, `minimax-h3-colab`: documentation and CLI help only. Live runs need your accounts and cost quota or compute units.
- `orchestrator`: documentation only. Checked against the current Claude Code agent names and model options.
- `create-audiobook` and `audiobook-speakers`: documentation only. The tools they call were checked, but no audio was built.
