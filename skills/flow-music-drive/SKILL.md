---
name: flow-music-drive
description: Drive Google Flow Music (flowmusic.app) in the user's signed-in Chrome, with Claude in Chrome, to generate instrumental background tracks and opening themes, capture the direct media stream URL when the menu download fails, and check loudness and spectrum with ffmpeg. Use when asked to generate music, themes, jingles or background tracks with Flow Music.
---

# Driving Google Flow Music

Generate original instrumental music through the signed-in web app at
`https://www.flowmusic.app`. Browser steps are in `chrome-steps.md`.

## Rules

- Never sign in, accept terms, buy credits, or click Publish or Share for the user.
- **Instrumental, original melody.** Avoid franchise, composer, film or character names in
  prompts. Describe mood, scene, tempo and instruments.
- **Ask before downloading** unless the user already asked for the file. State the track name,
  length and source.
- Check the credit balance in the account menu before a large batch.
- **Agents cannot judge the music by ear.** Check it structurally with `ffprobe` and `ffmpeg`,
  and leave the musical judgment to the user.

## Generating a track

1. **One chat per score.** Keep related cues (for example, all tracks for one video) in one
   session, so "the same score" or "quote the melody from the first track" keeps continuity.
2. **One message per track.** Generation takes about 40 to 60 s and produces a card with title,
   length and style. It is also saved to the Library.
3. **Pause autoplay at once.** Tracks often start playing through the user's speakers when the card
   appears.
4. **Iterate with a new message** that says what to change. Keep the older takes.
5. **Log each prompt** (filename, exact text, intended placement) when building a soundtrack.

Prompt templates:

Background underscore:
> A [follow-up] track for the same score, instrumental only, no vocals or choir, original
> melody. Scene: [brief scene]. [Mood]: [3 to 4 instruments], [meter and tempo], [drums or none].
> It plays under spoken dialogue, so keep it soft and uncluttered, and end quietly. About [N] seconds.

Opening theme or sting:
> Instrumental only, no vocals, no choir, no humming. Start immediately on the main hook with no
> slow intro. Lead instruments: [instruments]. The first 6 seconds should work alone as a title
> sting, and finish on a clear accented phrase. About 30 seconds.

Generated lengths usually match the requested duration closely.

## Downloading the audio

If the track menu's Download (M4A, WAV, MP3 or stems) does not start a file download, take the
direct stream URL instead. Play the track for about 4 seconds and pause it, then run this in the
page (`javascript_tool`):

```js
performance.getEntriesByType('resource')
  .map(r => r.name)
  .filter(n => /clips\/.*\.m4a/.test(n))
  .map(n => n.split('?')[0])
  .filter((v, i, a) => a.indexOf(v) === i);
```

The stream is usually AAC, 48 kHz stereo. Match each URL to a track by duration (`ffprobe`), then:

```bash
curl -sS -f -o ./outputs/track_name.m4a "<MEDIA_URL>"
```

## Technical check (without listening)

```bash
# Exact duration
ffprobe -v error -show_entries format=duration -of csv=p=0 ./outputs/track_name.m4a

# Integrated loudness and loudness range
ffmpeg -hide_banner -nostats -i ./outputs/track_name.m4a \
  -af ebur128=framelog=quiet -f null - 2>&1 | grep -E " I:|LRA:"

# Log-frequency spectrogram, for a visual check
ffmpeg -v error -y -i ./outputs/track_name.m4a \
  -lavfi showspectrumpic=s=1600x700:scale=log:fscale=log ./outputs/track_spec.png
```

Look for: leading silence or a very quiet intro; clear section changes (vertical steps in the
spectrogram); clean phrase ends that can be trimmed or faded under dialogue.

## Disclosure

Check the current Google and Flow Music terms before commercial use. Do not present AI-generated
music as human-made.
