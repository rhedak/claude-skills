---
name: minimax-h3-local
description: >-
  Run MiniMax H3 video+stereo-audio generation (FL2VA) and MiniMax-H3-Image
  generation/editing locally on Apple Silicon via mlx-serve (no Python, CUDA,
  or cloud credits). Use when the user asks to generate videos or images with
  local MiniMax H3, mlx-serve, or H3 on this Mac. For Google Colab ComfyUI
  workflows, use minimax-h3-colab instead.
---

# MiniMax H3 Local (`mlx-serve` on Apple Silicon)

Run **MiniMax H3** locally on this Mac using **`mlx-serve`** (native MLX + Metal 4.0 + M5 neural accelerators `nax on`).

## Installed Setup

- **CLI / Server:** `mlx-serve` (Homebrew tap `ddalcu/mlx-serve`)
- **Models dir:** `~/.mlx-serve/models/`
- **FFmpeg:** `/opt/homebrew/opt/ffmpeg-full/bin/ffmpeg`
- **Local repo doc:** `/Users/henrik/git/local_models/docs/minimax-h3-local.md`

| Model ID | Size | Use |
|---|---:|---|
| `ddalcu/MiniMax-H3-FL2VA-MLX-Serve-4bit` | ~39.2 GB | T2VA, `first_frame_image`, `last_frame_image` + 32 kHz stereo audio (`turbo_lora.safetensors` included) |
| `ddalcu/MiniMax-H3-Image-MLX-Serve-4bit` | ~36.9 GB | Text-to-image + multi-reference image edits (6-step PDD, up to 16 refs) |

*(8-bit packs also exist: `ddalcu/MiniMax-H3-FL2VA-MLX-Serve-8bit` ~69 GB, `ddalcu/MiniMax-H3-Image-MLX-Serve-8bit` ~65.8 GB.)*

## Start / Check Server

```bash
mlx-serve serve --port 11234          # run as daemon; loads models on demand
curl -s http://127.0.0.1:11234/v1/models
```

- Built-in web UI: `http://127.0.0.1:11234/`
- If running inside a sandbox, `mlx-serve` requires Metal GPU access, `~/.mlx-serve/`, and localhost port `11234`.
- Unload a resident model via `POST /v1/unload-model` with `{"model": "<id>"}`.

## Video Generation (`POST /v1/video/generations`)

Use `"stream": true` for an SSE stream. Every line is a `data:` line with a JSON `"type"` field (there are no named `event:` lines): `"progress"` events (`stage`, `step`, `total`), then one `"complete"` event, or an `"error"` event on failure.

Key request fields:
- `model`: `"ddalcu/MiniMax-H3-FL2VA-MLX-Serve-4bit"`
- `prompt`: string (quote spoken lines for accurate lip sync)
- `width`, `height`: multiples of 32 (default trained `1344×768`)
- `num_frames`: snapped UP to `17k + 5` at 24 fps (`39`=1.6s, `56`=2.3s, `73`=3.0s, `90`=3.8s, `107`=4.5s, `124`=5.2s, `141`=5.9s)
- `steps`: `>= 4` when `turbo: true` (`6` is a strong speed/quality default)
- `turbo`: `true`, `fast`: `true`, `seed`: integer
- `first_frame_image`: optional base64 PNG/JPEG (cover-cropped to canvas)
- `last_frame_image`: optional base64 PNG/JPEG (cover-cropped to canvas)

Exact `complete` event schema (`"type": "complete"`; important — `frames` is an **int**, not the bytes!):
- `frames` (int), `width` (int), `height` (int), `fps` (24)
- `format`: `"rgb8"`, `data`: base64 raw `rgb24` bytes (`width * height * 3 * frames`)
- `audio_sample_rate`: `32000`, `audio_channels`: `2`, `audio_format`: `"pcm_s16le"`
- `audio_data`: base64 raw `s16le` stereo PCM bytes

Mux to MP4 with `ffmpeg`:
```bash
# With audio
/opt/homebrew/opt/ffmpeg-full/bin/ffmpeg -y \
  -f rawvideo -pix_fmt rgb24 -s ${W}x${H} -r 24 -i clip.rgb24 \
  -f s16le -ar 32000 -ac 2 -i clip.pcm \
  -c:v libx264 -pix_fmt yuv420p -crf 18 \
  -c:a aac -b:a 192k -shortest clip.mp4

# Silent (omit audio stream)
/opt/homebrew/opt/ffmpeg-full/bin/ffmpeg -y \
  -f rawvideo -pix_fmt rgb24 -s ${W}x${H} -r 24 -i clip.rgb24 \
  -c:v libx264 -pix_fmt yuv420p -crf 18 clip_silent.mp4
```

### Measured Speeds (M5 Max 128 GB, 4-bit Turbo)
- `512×320`, `39f`, 4 steps: **20.7 s** cold / **5.8 s** warm
- `768×512`, `107f`, 6 steps (I2VA): **~106 s**
- `896×512`, `107f`, 6 steps (I2VA / FL2VA): **~135–212 s**
- `896×512`, `141f`, 6 steps (I2VA dialogue): **~263 s**

## Image Generation & Editing (`MiniMax-H3-Image`)

- Model: `ddalcu/MiniMax-H3-Image-MLX-Serve-4bit`
- Endpoints:
  - `POST /v1/images/generations` (`mode: "edit"` + `image` + `ref_images`, up to 16; named `Picture 1`, `Picture 2`, … in prompt)
  - `POST /v1/images/edits` (OpenAI-compatible multipart form)
- Key fields: `prompt`, `size` (each side `16–6272`), `seed`, `steps` (omit for 6-step PDD student default), `min_generation_area` (default `2048²`). No `guidance_scale`.
- Measured M5 Max (128 GB, 4-bit): **`1280×720` t2i in 13.6 s** (`~0.5 s/step`), **`896×512` edit in 35.7 s** (`~3.7 s/step`). `complete` SSE event contains `data` (base64 PNG).

## Gotchas

- **No `audio: false` flag:** H3 always jointly denoises video + audio. Audio decode is `< 1%` of runtime (~0.3–1.8 s); simply omit `clip.pcm` when muxing silent clips.
- **Silent shots hallucinate speech/music:** Strip H3's audio on non-speaking shots.
- **Open-mouth anime grins trigger singing/shouting:** Both the visual prior (open mouth on a flying/action anime shot) and negative words (`"no singing"`, `"no shouting"`, `"anime opening"`) drive vocalization and mouth motion. Use **closed-mouth keyframes** for silent shots and avoid vocal words completely.
- **License reminder:** MiniMax H3 / H3-Image Community Licenses exclude the **US, EU, UK, and South Korea** without separate written authorization, cap annual revenue ($20M video / $1M image), disallow hosted APIs, and disallow training other AI models on outputs.
