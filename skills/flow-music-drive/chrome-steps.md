# flow-music-drive: Claude in Chrome steps

Read `SKILL.md` first. Load the tools with one `ToolSearch`:

`select:mcp__claude-in-chrome__tabs_context_mcp,mcp__claude-in-chrome__navigate,mcp__claude-in-chrome__computer,mcp__claude-in-chrome__find,mcp__claude-in-chrome__javascript_tool,mcp__claude-in-chrome__get_page_text,mcp__claude-in-chrome__tabs_create_mcp,mcp__claude-in-chrome__tabs_close_mcp`

1. `tabs_context_mcp` with `createIfEmpty: true`, or `tabs_create_mcp` for your own tab. Use that
   tab id in every call.
2. `navigate` to the Flow Music session URL and wait 6 s. Screenshot to confirm you are signed in.
3. Find the message box with `find` and click it. Then `type` the prompt, without line breaks,
   because Enter sends the message. Screenshot before clicking the send arrow, since the Library
   panel moves the composer.
4. Wait 40 to 60 s, screenshotting every 10 s, until the track card appears.
5. Pause autoplay with `javascript_tool`:
   `document.querySelector('button[aria-label^="Pause "]')?.click()`
   To play one track, click the button labelled "Play" with the track title.
6. Get the stream URL with the snippet in `SKILL.md` (Downloading the audio), using `javascript_tool`.
7. Close your tab unless the user wants to listen in it.
