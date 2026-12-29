# grok-imagine-drive: Claude in Chrome steps

Read `SKILL.md` first. Tools are `mcp__claude-in-chrome__*`; load them with one `ToolSearch`:

`select:mcp__claude-in-chrome__tabs_context_mcp,mcp__claude-in-chrome__navigate,mcp__claude-in-chrome__computer,mcp__claude-in-chrome__find,mcp__claude-in-chrome__file_upload,mcp__claude-in-chrome__tabs_create_mcp,mcp__claude-in-chrome__tabs_close_mcp,mcp__claude-in-chrome__read_page`

## 1. Open your own tab
- `tabs_context_mcp` with `createIfEmpty: true`. If the list shows a tab that is not yours
  (for example the user's own Grok tab), leave it alone and use `tabs_create_mcp`.
- Pass the same `tabId` to every call. A wrong id fails the whole batch.
- `navigate` to `https://grok.com/imagine` and wait 3 s.
- The first screenshot after a navigate can fail or come back dark. Wait 3 s, call
  `tabs_context_mcp`, and try again. After two more failures, stop and report.
- The page must show "What should we imagine?" and the user's name. If it shows Sign in,
  stop and ask the user to sign in.

## 2. Attach the reference images
Do not click the + or Upload button: it opens a native file picker that cannot be driven.
- `find` with "file input (hidden) in the main composer next to the 'Ask Grok anything' box". Use the
  hidden file input inside the composer, not any other one on the page. Checked on 29 Dec: the composer
  textbox is "Ask Grok anything", the upload button is "Upload", and the Submit button is disabled until
  there is a prompt. Do not click the Upload button.
- `file_upload` with that ref and every path, in order, in one call. They are called Image 1,
  Image 2, ...
- Screenshot: one thumbnail per image above the prompt box.

## 3. Set the aspect ratio (after upload, before typing)
- Click the aspect button at the right of the composer's bottom row. It reads "Auto" or
  "1:1", and it moves as the composer grows.
- Take a screenshot at scale 0.6 with the menu open. Never click menu rows from memory.
  Convert coordinates by dividing by the scale.
- Click the wanted row.

## 4. Type the prompt
- Click inside the prompt box and `type` the prompt.
- Typing "Image 1" or "Image 2" turns them into reference chips. Typing `@` opens a picker of
  the attached images.
- Screenshot: text, thumbnails and the aspect label. If the label reads 1:1, go back to step 3.

## 5. Generate (one click)
- Click the round arrow at the right of the composer's bottom row. Take its position from a
  fresh screenshot, because it moves down as the prompt grows.
- Click once. Each submit uses quota.
- The URL becomes `grok.com/imagine/post/<POST_ID>`. Copy the post id.
- Wait 10 s, then screenshot, and repeat until the preview is sharp (usually 20 to 30 s).

## 6. Download by post id
- On the result page, click the download icon: an arrow pointing into a tray, in the row of
  small icons on the right-hand panel. Find it in a screenshot.
- Wait 3 s, then from the skill's folder run
  `python3 ./scripts/file_result.py POST_ID OUT_DIR NAME`.
- If it says NOT FOUND, click the icon once more and retry. If that fails, stop and report.

## 7. Close up
- Close the tab with `tabs_close_mcp` unless the user wants to see it.
