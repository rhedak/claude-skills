---
name: grok-imagine-drive
description: Drive Grok Imagine (grok.com/imagine) in the user's signed-in Chrome, with Claude in Chrome, to generate or edit one image with reference images, download it by post id, and file it. Use when generating or editing images on Grok Imagine, including multi-character group strips and quota checks.
---

# Driving Grok Imagine

Runbook for generating and editing images on `https://grok.com/imagine` through a
signed-in browser. Browser clicks are in `chrome-steps.md`; read that after this file.

## Rules

- Tell the user once that this uses their Grok allowance, and that the site's terms
  may restrict automated use.
- **One submit per attempt.** Never submit twice without telling the user. If a browser
  call drops mid-request, take a screenshot first: the generation is often still running.
- **Stop after 2 or 3 failures** on the same step. Report what you tried and saw.
- **Sign-in and CAPTCHAs:** if Grok asks you to sign in or prove you are human, stop and
  ask the user to do it in their browser.
- Do not download or file "the newest file". Always file by post id.

## Inputs

1. **Prompt**, used as written.
2. **Reference images**, in upload order (absolute paths): `Image 1`, `Image 2`, ...
   Grok takes about five reference slots.
3. **Aspect ratio:** `2:3`, `3:2`, `4:3`, `1:1`, `9:16`, `16:9`, `21:9` or `5:2`.
   Uploads reset it to Auto, so set it after uploading.
4. **Output folder and name**, e.g. `./outputs` and `shot_01`.
5. **Hold before generating?** If yes, stop before the submit and wait for the user.

## Prompting

- **Order inside the composer:** upload (wait about 6 s), click the prompt box, type the
  prompt, set the aspect ratio, submit. Setting the ratio before typing is often lost when
  the composer grows.
- Tie each subject to its image: "Image 1 shows the main character: keep their face, hair
  and outfit."
- Avoid famous or franchise character names. Describe the role and the reference details
  instead, or the model pulls in a film look over your references.
- Describe props with real sizes ("about as wide as a hand").
- Add "Draw each person only once." and "No text in the picture." when helpful.

## Edit passes on an existing image

Upload the base image as `Image 1` (plus an optional prop or sheet as `Image 2`), match the
original aspect ratio, and keep the prompt narrow:

> Edit Image 1. Keep everything else exactly as it is, with the same framing. Make 1 change
> only: <change>. No text.

Good for structural fixes (hidden hands, a detached object, a crowd facing the wrong way).
For tiny additions, a whole-picture edit can drift, so prefer a local crop edit (see
`qwen-crop-edit`). Always open the result: edits can shift framing or drop details that were
right before.

## Multi-character shots beyond the reference slots

When a scene needs more characters than there are slots:

1. Combine characters into **group strips**, one strip per group: side by side on white
   with about 20 px gutters, all scaled to the same height.
2. **Match each strip's view to the camera** (front, side or back).
3. In the prompt, describe each strip left to right by hair and outfit colours, say where
   each group stands, and finish with "Exactly N people in total."

## Filing the result

After the download (see `chrome-steps.md`), file it by post id:

```bash
python3 ./scripts/file_result.py POST_ID ./outputs shot_01
```

The helper moves `~/Downloads/grok-image-POST_ID.jpg` into the output folder, writes a PNG
copy and prints the size. Check the size: `4:3` is 1600x1200, `16:9` is 1792x1008.

## Inspect and report

- Open the filed image and compare it with `Image 1`: likeness, outfit, duplicated or missing
  people, framing drift, unwanted text. Report problems plainly. Do not approve anything.
- To check quota, open `https://grok.com/?_s=usage` and read the Imagine and total percentages
  and the reset time. Pause large batches near 95%.
- Close any tab you opened.
