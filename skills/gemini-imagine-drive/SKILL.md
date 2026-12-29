---
name: gemini-imagine-drive
description: Drive Gemini Image Mode (gemini.google.com) in the user's signed-in Chrome, with Claude in Chrome, to generate or edit images with optional reference images, download and file the result safely, and optionally crop and stitch two 3:4 halves into a split panel. Use for multi-reference shots, wide frames, or follow-up edits in an existing Gemini chat.
---

# Driving Gemini Image Mode

Generate or edit images through the signed-in Gemini web app. Browser steps are in
`chrome-steps.md`; read that after this file.

## Rules

- **One submit per attempt.** Submit once and wait for it to finish. Tell the user before a
  second submit.
- **Stop after two failures** on the same browser step. Report what you saw.
- **Web UI only.** Do not use a paid API unless the user asks for it.
- **Quota:** if Gemini reports a daily image limit, stop and tell the user.
- Remind the user that generation uses their account allowance and the site's terms may restrict
  automated use.

## Inputs

1. **Reference images** (optional, in order): absolute paths. Call them `Reference 1`, `Reference 2`,
   and so on. Multi-reference shots work well with up to about six images.
2. **Prompt:** the scene, the action, or the single edit, as written.
3. **Aspect ratio:** `1:1`, `9:16`, `3:4`, `4:3` or `16:9`. Gemini has no `2:3` or `3:2`.
   Native sizes: `4:3` is about 2336x1752, `16:9` about 2720x1530, `3:4` about 1752x2336.
4. **Output folder and name**, e.g. `./outputs` and `scene_01`.

## Prompting

- **Do not use famous or copyrighted character names.** Describe the role and tie it to a reference:
  "Reference 1 is the character sheet for the main subject: keep their hair, face and outfit." Known
  names pull in film or franchise likenesses.
- **Label each reference** by number and say what it is for: "use Reference 2 only for likeness and
  style, not its composition."
- For a borderless image, end with "Single full-frame illustration, no panel borders, no text."
- For riding or holding poses, say where each hand and body touches the object ("right hand gripping
  the handle") and check arm-to-shoulder continuity afterwards.
- Copy face, hair and outfit from the reference, and specify only what changes (pose, camera angle,
  light).
- For a composite reference sheet, name the figure: "the top figure on Reference 1."

## Filing downloads safely

Gemini names downloads `~/Downloads/Gemini_Generated_Image_<random>.jpeg`, with no post id. Run the
helper right after the download (wait about 5 s first), and before any new generation:

```bash
python3 ./scripts/file_result.py ./outputs scene_01 --within 120
```

It takes the newest `Gemini_Generated_Image_*` file from the last `--within` seconds, refuses to guess
if there is none, moves it to `./outputs/scene_01.jpeg`, and writes `./outputs/scene_01.png`.

## Split panels (two 3:4 halves into 1600x1200)

Gemini has no 2:3, so generate each half at `3:4`, each in its own fresh chat (the left half can be a
style reference for the right), with key subjects centred and some margin. Then stitch:

```bash
python3 ./scripts/stitch_split.py LEFT.jpeg RIGHT.jpeg OUT.png --left-x 97 --right-x 97
```

It crops each 1752x2336 half to 2:3 (1557x2336, horizontal offset 0 to 195 by default), resizes each to
792x1200, and joins them with a 16 px white gutter.

## Inspection checklist

Open the full-size file before accepting it:
- likeness, hair and outfit match the references
- hand and finger count, and left and right handedness
- props: size, count, placement, contact points
- background and light match the prompt
- no unwanted text, borders or speech bubbles

Close any tab you opened.
