---
name: qwen-crop-edit
description: Fix small localized defects in finished images with a tight enlarged crop, an edit pass with a Qwen image model, and a feathered paste-back mask, so the surrounding geometry stays untouched. Use when repairing a stray or missing prop, a hand, a small face, a texture, or a single-object swap without redrawing the whole image.
---

# Qwen crop edits (localized patch workflow)

When a finished image has a small fault, a whole-image edit tends to shift the geometry and wastes
quota. Instead: cut a tight crop, enlarge it, edit only that patch, and paste back just the changed
region with a feathered mask.

Helper: `scripts/crop_edit.py` (needs Pillow).

## Method

1. **Locate the fault** in full-size pixel coordinates. Never estimate a box from a scaled-down preview.
   Choose the smallest box that covers the fault plus a margin of plain surface (wall, cloth, sky, skin)
   to hide the seam.
2. **Cut and enlarge** so the model draws at a useful size, about 700 to 1000 px on the long side
   (`--scale 3` to `8`):
   ```bash
   python3 ./scripts/crop_edit.py cut BASE.png X0 Y0 X1 Y1 patch.png --scale 6
   ```
3. **Edit the patch** with a Qwen image-edit model. In this repo, `skills/qwen-cloud` provides
   `qwen-cloud-edit.py`:
   ```bash
   python3 ~/.claude/skills/qwen-cloud/scripts/qwen-cloud-edit.py patch.png "Remove the extra hand on the railing. Keep everything else the same."
   ```
   The bundled script takes one picture per call. It does not accept a second reference image or a seed,
   so for variations, run it again. Each run uses quota, so inspect the result before running again.
   A reference-image setup needs a different local tool.
4. **Paste back only the changed region** with a feathered mask:
   ```bash
   python3 ./scripts/crop_edit.py paste BASE.png edited.png X0 Y0 X1 Y1 OUT.png \
     --inner L T R B --feather 4
   ```
   - `--inner L T R B` is in **unscaled pixels relative to `X0, Y0`**, not the enlarged patch size.
     Values outside the box paste nothing, even though the script still prints "saved".
   - Add `--shift DX DY` if the edit drifted by a few pixels.
5. **Inspect at full size** next to the original: hands, counts, seams, colour and tone.

## Prompt rules

- **One change per pass.** Two changes together often fail.
- **Name the location and the fault:** "she has three hands: remove the extra hand on the railing"
  works; "make it better" does not.
- **Trace each arm to its shoulder** before removing a hand or changing a grip.
- **Describe hand orientation explicitly** ("the thumb is on the lower edge nearest the viewer").
- **Avoid franchise or character names.** Tie the description to the attached crop.
- **Describe visible shapes, not abstract feelings.**
- **Do not pass a multi-view reference sheet** as an extra image. Crop to one matching view, or the
  model copies the sheet layout.

## What works, and what does not

| Works well | Avoid (use a full redraw instead) |
| :--- | :--- |
| Removing or adding one stray or missing prop | Wide crops with several edits at once (geometry drifts) |
| Fixing one hand, grip, ear, scar or emblem | Moving a whole standing or seated figure across the frame |
| Swapping one small texture, material or view | Redesigning a layout with several objects |
| One patch per chair, rather than one wide strip | Small colour shifts that code can fix more reliably |

When the patch sits inside a structured scene (tables, frames, doorways), choose the result whose
horizon and edge heights match the original, even if another result has a nicer texture.

## Static video clips

For a defect in a mostly static clip, fix the patch on one representative frame, then composite the
same edited patch onto the affected frames. That avoids flicker.
