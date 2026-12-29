# gemini-imagine-drive: Claude in Chrome steps

Read `SKILL.md` first. Load the tools with one `ToolSearch`:

`select:mcp__claude-in-chrome__tabs_context_mcp,mcp__claude-in-chrome__navigate,mcp__claude-in-chrome__computer,mcp__claude-in-chrome__find,mcp__claude-in-chrome__file_upload,mcp__claude-in-chrome__tabs_create_mcp,mcp__claude-in-chrome__tabs_close_mcp`

## 1. Open a fresh chat
- `tabs_context_mcp` with `createIfEmpty: true`, or `tabs_create_mcp` for your own tab. Use that tab id
  in every call.
- `navigate` to `https://gemini.google.com/app`, start a new chat, and choose the "Images" link in the
  sidebar (checked on 29 Dec: the link is labelled "Images", and the prompt box is "Enter a prompt for
  Gemini"). The page should then show "Create or edit images". If you see a sign-in page, stop and ask the user.
- Use a new chat for each image. A fresh chat keeps one Download button on the page.

## 2. Attach the references (never click the + button)
- `find` "file input (hidden) in the prompt composer". Use the hidden file input that sits in the composer
  (checked on 29 Dec: there are two hidden file inputs; use the one in the composer, not the other).
- `file_upload` with that ref and all paths in one call, in Reference order.
- Screenshot: thumbnails above the prompt box, in that order.

## 3. Set the aspect ratio
- `find` "Aspect ratio button". It can be hidden for a moment after an upload, so wait 3 s and search again.
- Click it by ref, wait 1 s, then take a screenshot at scale 0.6 to see the menu (1:1, 9:16, 3:4, 4:3,
  16:9). Convert the coordinates by dividing by the scale.
- **Never click a menu row from memory.** If the menu has not opened, a click can land on a reference
  thumbnail and open an image editor that swallows the typed prompt. If that happens, press Escape. If the
  Aspect ratio row is gone, reload the chat and start again from step 2.
- After choosing, the button reads the ratio.

## 4. Type the prompt
- Click the prompt box, then `type` the prompt. Screenshot to check the thumbnails, the aspect label and the
  end of the text.

## 5. Generate (one click)
- Click the round arrow at the right of the composer's bottom row. Take its position from the screenshot. The
  URL changes to `gemini.google.com/app/<chat id>`.
- Wait for the image. Poll with `wait` 10 s and `find` "Download full-sized image button". The image is ready
  when that button exists and the picture shows. Generation can take 1 to 3 minutes, so do not resend while
  it is still working.

## 6. Download and file
- Click the "Download full-sized image" button (by ref). The file lands in `~/Downloads`.
- Wait 5 s, then from the skill folder run `python3 ./scripts/file_result.py OUT_DIR NAME --within 120`.
- If it reports NOT FOUND, the download did not happen. Click the button again. Chrome sometimes blocks a
  second download on the same page: reload the chat, scroll to the last Download button, and click it.

## 7. Follow-up edits
In the same chat, type the edit ("change only X; keep every other detail identical"), wait until a second
Download button appears, and download that one.

## 8. Close up
Close the tab with `tabs_close_mcp` unless the user wants to keep it.
